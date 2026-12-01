---
title: "Go runtime - スケジューラについて読み解いてみる"
emoji: "✨️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["go"]
published: false
---

:::message
この記事は[Go Advent Calendar 2026](https://qiita.com/advent-calendar/2026/go) 2日目の記事です。
:::

## はじめに

みなさんどうも、しろねです。

Goは並行処理機構としてGoroutineを提供しており、もちろんGoroutineのスケジューリング機能も提供しています。普段Goを書く際にスケジューラーの挙動を意識したコードを書くことは少ないと思いますが、実際にスケジューラーの挙動を読み進めていくと、「かなりおもしろいことをしているな」と感じたので、知見を共有したいと思います。

## 注意

本記事は、調査時点でのGoランタイムの最新コミットである[0351fe5](https://github.com/golang/go/commit/0351fe5c9795a37afd08c3c7568abd3186c629b4)の内容のうち、darwin/arm64を基にしています。
Goランタイムの内部実装でアセンブリで書かれている部分は、アーキテクチャやOSによる差異が特に大きく、Goがサポートするすべての環境において、同一の実装というわけではない可能性があることにご留意ください。

## Goの並行処理モデルとスケジューラー

Goroutineは、N:Mスレッドモデルを採用しており、N個のGoroutineをM個のOSスレッド上で実行します。この際に「Goroutineを、どのようにOSスレッドに配置して、実行するのか」を管理するのがスケジューラーです。

## GMPモデル

Goのスケジューラーを読み解いていくうえで、重要となる概念の一つに「GMPモデル」があります。GMPモデルのG,M,Pは、それぞれ以下の意味です。

- G ： Goroutine
- M ： Machine（OSスレッド）
- P ： Processor

このうち、"P"が少しわかりにくいと思います。Processorと対応していますが、ここでいうProcessorは、**実マシンのCPUのこと$\underline{ではなく}$**、Goランタイム内における、**Goコードの実行権**と考えるのが最も分かりやすいと思います。
GoランタイムにおいてMachineがGoroutineのコードを実行するためには、Processorが必要です。ただし、Goroutineがシステムコール中である、といった場面では、MachineにProcessorが紐づいていないケースもあります。

## 分散スケジューラー

Goのスケジューラーは、Machineが、自律的に実行可能なGoroutineを探し出して実行する、分散スケジューラーとして設計されています。スケジューリング等に必要なリソースの一部は、Processorに紐づいて保持されています。これによりスケジューリング時の共有リソースへのアクセスを減らし、ロック競合を最小化して、スケーラビリティを確保しています。
Goのスケジューラーが中央集権的なアプローチを取らなかった理由としては、`src/runtime/proc.go`のコメントに、以下のように記述されています。

> 1. Centralize all scheduler state (would inhibit scalability).


Goスケジューラーには、マシンの並列性を最大限に活用しつつ、CPUリソースや電力消費を節約するために、不要なMachineを休止させることが求められます。中央集権的なアプローチでは、CPUの並列性を最大限に活用することが難しい（スケーラビリティが損なわれる）ため、そのようなプローチは取られませんでした。
一方で、マシンの並列性を最大限に活用しながら適切なMachineの管理を行うのは、以下の2つの課題があり、難易度が高くなっています。

- 意図的にスケジューラーの状態が分散されている都合上、ファストパス（頻繁に実行される経路）において、スケジューラー全体の状態に基づく判断ができないこと
- 適切なMachineの管理を行うためには、将来のタスク投入を予想しなければならないこと

これらの課題に対して、Goのスケジューラーではspinning Machineの活用や、Machineのpark/unparkによって対応しています。これらの概要については、後述します。

## スケジューリングの流れ

まず、Machineが新しいGoroutineを実行し、そのGoroutineが最後まで実行される場合を見てみます。

```mermaid
flowchart LR
  schedule --> execute
  execute --> gogo
  gogo --> G
  G -.->|実行終了後に戻る| goexit
  goexit --> goexit1
  goexit1 --> mcall
  mcall --> goexit0
  goexit0 --> schedule
```

`schedule`は`findRunnable`を呼び出して、実行可能なGoroutineを探します。実行可能なGoroutineが見つかった場合は、そのGoroutineを利用して`execute`を呼び出します。
`execute`は、渡されたGの状態を`_Grunning`に変更した後、`gogo`を呼び出します。
`gogo`は、実行コンテキストを設定した後に、実行対象のGに制御を移します。
Goroutineの処理終了後、`goexit`に入り、`goexit1`が呼び出されます。
そして`goexit1`から`mcall`経由で`goexit0`が呼び出され、`goexit0`の中で再度`schedule`が呼び出される、といった流れになっています。

## 戻らないスケジューラー

先程の図を見て、「Goroutineの処理が終わったら、`gogo`の呼び出し元に戻るのでは？」と思われたかも知れません。
そこで、arm64の`gogo`の実装、および、`gogo`が呼び出している`gogo<>`の実装を見てみます。すると、`gogo<>`の実装には、以下のようなものがあることに気づきます。

```asm:asm_arm64.s
	MOVD	gobuf_lr(R5), LR
	// ...
	MOVD	gobuf_pc(R5), R6
	B	(R6)
```

ここでは、`gobuf_lr(R5)`の内容を、`LR`レジスタに設定しているのが分かります。 そして`gobuf_pc(R5)`の内容を`R6`レジスタに入れて、`B`命令により、`R6`レジスタの指すアドレスにジャンプしているのが分かります。`LR`レジスタは、`RET`命令などで呼び出し元へと戻る際のアドレスを格納しているレジスタですが、その値を`gobuf_lr(R5)`の内容に上書きしています。`B`命令は、`LR`レジスタを自動で書き換えないため、Gは処理終了後に設定された`LR`のアドレスへと戻っているわけです。

なお、`gobuf_lr(R5)`に対応する`g.sched.lr`はGoroutineが作成された際に`gobufSetGoexit`が呼び出され、その内部で`g.sched.pc`に`abi.FuncPCABI0(goexit)+sys.PCQuantum`が設定されます。
その後、`gostartcallfn`が呼び出され、`g.sched.pc`が`g.sched.lr`に設定されます。

## Goroutineの状態遷移

スケジューラーの動作を詳しく説明していく前に、Goroutineが取りうる状態について、簡単にまとめておきます。

| 状態         | 意味                                                                                 |
| ------------ | ------------------------------------------------------------------------------------ |
| `_Gdead`     | 未使用のGoroutine。実行を終えたGoroutineや、再利用に向けて初期化中のGがこの状態になります。          |
| `_Grunnable` | 実行可能になり、実行を待っているGoroutine。                                                  |
| `_Grunning`  | Mに割り当てられ、Goコードを実行できる状態のGoroutine。                                       |
| `_Gwaiting`  | チャネルなど、ランタイム内で何らかのイベントを待っているGoroutine。                          |
| `_Gsyscall`  | システムコール中のGoroutine。Machineとの関連付けは続き、そのMにPが結び付いたままの場合もあります。 |

状態変化を図で表すと、以下のようになります。

![](/images/go-runtime-scheduler/g-life-cycle.png)

## 実行可能なGoroutineの管理

実行可能になったGoroutineは、Run Queueに入り、スケジューリングされるのを待機します。Goのスケジューラーには、Processorごとに固有のLocal Run Queueと、スケジューラー全体で利用するGlobal Run Queueの２つのRun Queueが存在します。通常のLocal Run QueueからのGoroutine取得では、排他ロックを取得する必要がないため、スケジューラ全体の並行性が向上しています。

プログラム中で作成されたGoroutineは、通常、`runqput`を通してProcessorの`runnext`、もしくは Local Run Queueに追加されます。`runnext`にGoroutineがすでに入っている場合は、Local Run Queueに押し出されます。Local Run Queueには、256個までのGoroutineを保存することができます。ただし、それ以上にGoroutineを追加しようとすると、キューの先頭半分の要素と、追加しようとしたGoroutine、もしくは、`runnext`から押し出されたGoroutineをまとめて、Global Run Queueに移動します。そして、Local Run Queueで仕事を見つけることができなかったMachineは、Global Run Queueを確認し、Goroutineが存在する場合はGlobal Run Queueから、Goroutineを取り出して1つを実行対象とし、複数取得できた場合の残りは、Local Run Queueに追加します。

## 実行可能なGoroutineの探索

Goのランタイムにおいて、実行可能なGoroutineが存在する可能性がある場所は、Local Run Queueや、Global Run Queueに限りません。例えば、別のProcessorのLocal Run Queueに、Goroutineがたくさん残っている場合が考えられます。他にも、I/O待機を終えたGoroutineがnetpollにある可能性も考えられます。そのため、実際にGoroutineを探索する`findRunnable`は、以下の順番でGoroutineが存在する可能性のある箇所を確認していきます。

```mermaid
flowchart TD
  timers["自分のPのタイマーを処理"] --> special["Trace Reader・GC Mark Workerの候補を確認"]
  special --> fair["条件を満たせばGlobal Run Queueから1つ取得"]
  fair --> local["Local Run Queue"]
  local --> globalq["Global Run Queueを確認"]
  globalq --> poll["netpollを確認"]
  poll --> steal["条件を満たせばWork Stealing"]
  steal --> gc["GC Mark Workerを確認"]
  gc --> idle["Processorを手放す経路へ"]
```

### スケジューリングの公平性を確保する

Local Run Queueに大量のGoroutineが入っていると、Global Run Queueに入ったGoroutineの処理がいつまで経っても実行されない可能性があります。公平なスケジューリングを実現するために、`findRunnable`は定期的にLocal Run Queueよりも先に、Global Run Queueを確認し、Global Run QueueにGoroutineが入っている場合は、そちらのGoroutineを実行するようにしています。

```go:proc.go
if pp.schedtick%61 == 0 && !sched.runq.empty() {
	lock(&sched.lock)
	gp := globrunqget()
	unlock(&sched.lock)
	if gp != nil {
		return gp, false, false
	}
}
```

### タイマー

期限切れのタイマーが存在する場合は、`findRunnable`によるスケジューリング中にタイマーに紐付けられた処理を実行します。例えば、タイマーが完了するまで待機していたGoroutineを、Run Queueに追加する処理などが挙げられます。

### netpoll

`findRunnable`は、「I/O待機中のGoroutineがいる」などの条件を満たすと、Work Stealingの前に、`netpoll(0)`を呼び出します。ここでは待機せず、I/O待機を解除できるGoroutineがいるかを確認します。
仕事が見つからなかった場合は、MachineがProcessorを手放した後に、`netpoll`でI/Oイベントや、次のタイマー期限を待つこともあります。

### Work Stealing

現在のProcessorのLocal Run QueueにGoroutineが存在しなくても、他のProcessorのLocal Run QueueにはGoroutineがある場合があります。その場合`stealWork`は、他のProcessorを確認して、Goroutineを持ってこれないか試します。また、Local Run Queueに入っているGoroutine以外にも、`runnext`という特殊な枠に入っているGoroutineや、他Processorのタイマーなども確認します。こうすることで、仮に特定のProcessorのLocal Run Queueに大量のGoroutineが入っていたとしても、遊んでいるMachineが発生しないようにされています。

### GC Mark Worker

GCがマークフェーズの場合、ユーザーコードを実行するGoroutineだけでなく、GCのタスクを実行するGoroutineもスケジューリングされます。
GCによるマークが許可されている場合、他のGoroutineをスケジューリングする前に、GCのタスクをスケジューリングできないか確認します。また、他の箇所を一通り確認しても実行可能なGが見つからなかった場合、優先度の低いGCタスクをスケジューリングできないか確認するようになっています。

## Mの管理

これまでの章で解説した通り、実行可能なGoroutineは、ProcessorごとのLocal Run Queueや、Global Run Queue, netpollなど、様々な場所に分散して存在します。仮に、実行可能なGoroutineを見つけることのできなかった全てのMachineが見つけるまで探し続けていると、CPUのリソースが無駄になります。そのためランタイムは、投入されたGoroutineがスケジューリングされない事態を防ぐために、必要な数のMachineを待機させつつ、それ以外の不要なMachineは休止させる、といった、Machineの制御を行っています。

### Spinning M

`spinning`とはMachineの状態の一つで、実行可能なGoroutineを見つけられず、他のProcessorのLocal Run Queueや、タイマーなどから実行可能なGoroutineを探しているMachineの状態を表します。ランタイムはMachine自身の`spinning`というフラグで個々のMachineの状態を管理し、`runtime.sched.nmspinning`でspinning中のMachineの数を管理しています。仮に`findRunnable`内で新しくspinningになろうとしたMachineがあったとしても、その数が一定以上になった場合は、spinningになるのを阻害して、過剰なMachineがCPUを使い続けないようにしています。

ランタイムによってGoroutineが実行可能になると、Run Queueへの追加時に`wakep`が呼ばれます。`wakep`はspinning Machineの数が0個、かつ、Machineに割り当てるProcessorを確保できた場合に、Machineを起動します。また、spinningだったMachineが新しくGoroutineを発見しspinningを解除する場合にも、`wakep`を呼び出します。これにより、Run Queueに投入したGoroutineがいつまでもスケジューリングされない、という事態を防いでいます。

### Mのparkとunpark

`findRunnable`内で実行可能なGoroutineを見つけることができなかった場合、Machineは自分自身からProcessorを切り離します。その後、再度実行可能なGoroutineが存在しないかを確認し、それでも実行可能なGoroutineを見つけることができなかった場合は、Machineは自身をpark（休止）させます。
parkしたMachineは、起床通知が届くまでOS側の機能を利用して休止するため、CPUの利用も抑えられます。Machineがunpark（起床）する際には、Processorと紐付けられたうえで、再度実行可能なGoroutineの探索を行います。

### 実行可能なGoroutineの見落としを防ぐ（Delicate Dance）

`findRunnable`では、直前までspinningだったMachineからProcessorを切り離した場合、Processorの切り離し後に、スナップショットを用いて実行可能なGoroutineが存在しないかを再度確認しています。これは、spinning Mの休止と、GoroutineのRun Queueへの追加が競合した場合に、Goroutineが実行されない事態を防ぐための処理です。

Processor解放後に実行可能なGoroutineが存在しないかを確認しない場合において、Machineのspinning解除と、Local Run Queueへの追加が競合するとどうなるでしょうか？それを表したのが下の図です。

```mermaid
sequenceDiagram
  participant A as 探索側のM
  participant B as 投入側のM

  Note over A,B: P解放後にGの探索を行わない場合

  A ->> A: 実行可能なGが存在しない
  B ->> B: GoroutineをLocal Run Queueに投入
  B ->> B: nmspinningを確認（nmspinning=1）
  Note right of B: nmspinning=1なので新しいMachineを起こさない
  A ->> A: Pを手放しnmspinningを減らす（nmspinning=0）

  Note over A,B: 投入されたGを探すMが存在せず、<br/>スケジューリングされない
```

このように、spinningの解除と、Goroutineの投入が競合すると、**実行可能なGoroutineがあるにもかかわらず、Machineが休止しておりGoroutineがスケジューリングされない**、という状態に陥ります。これを防ぐために、`findRunnable`ではProcessorを解放し、`nmspinning`を減らした後に、再度実行可能なGoroutineが存在しないかを確認しています。ただし、この段階でGoroutineを見つけたとしても、MachineはProcessorを解放しているため、そのままでは実行することができません。そのため、Mはidle P ListからProcessorを取得できないか確かめます。ここでProcessorを取得できた場合は、そのまま実行に移るか、探索を最初から再度やり直します。一方で、Processorが取得できないケースも起こり得ます。その場合は、`runtime.sched.needspinning`フラグを立て、後続のMachineが実行可能なGoroutineがあるにもかかわらず、Machineをparkさせないようにしています。後続の非spinning Machineは`needspinning`を確認し、このフラグが立っている場合は、Processorの解放を行わずにspinning状態へと移行し、実行可能なGoroutineの探索を再度実施します。

## sysmon

Goのスケジューラーにおいて個々のMachineが行うスケジューリングと同じくらい重要な役割を担っているのが、`sysmon`です。`sysmon`は、Processorを必要としないMachineの上で実行されます。Processorを必要としないMachineであるため、他の全てのProcessorが使用中、あるいは停止中であっても動作し続けますが、一方でwritebarrierを必要とする処理が行えないなどの制約があります。

`sysmon`の役割としては、「長く実行されているGoroutineにプリエンプション要求を出す」、「システムコール中のGoroutineからProcessorを回収する」、「長時間確認されていないnetpollの確認をする」、「時間ベースでGCを起動する」などがあります。また、`sysmon`自体も、実行の必要性が薄いと判断した場合は、自身を休止してCPUリソースを消費しないようにします。

### Goroutineへのプリエンプション要求

同一のタイムスライスを共有するGoroutineが長時間実行されている場合などには、条件を満たしたGoroutineおよびMachineに対して、プリエンプション要求を行います。これによって、特定のGがCPUを長時間占有することを防ぎ、公平なスケジューリングを実現しています。ただし、`sysmon`が行うのはGoroutineとMachineへのプリエンプション要求だけであり、実際のプリエンプション処理は、関数実行時のスタックチェックやセーフポイントで行われます。

### システムコール中のPの回収

`sysmon`は、`_Prunning`のProcessorに紐づくGoroutineが`_Gsyscall`の場合、Processorを回収する条件を満たすか確認します。回収したProcessorを別のMachineが使えるようにすることで、システムコールの終了を待たずに他のGの実行を進められます。

### netpollの確認

`netpoll`の最終ポーリング時刻を確認し、最終ポーリング時刻から10ms経過しており、なおかつ、条件を満たしている場合は、その時点でI/O待機状態を解除可能なGoroutineをnetpollから取り出し、Run Queueに追加します。これにより、I/O待機を解除できるGoroutineがいつまでもnetpollに残存することを防いでいます。

### 時間ベースGCの起動

時間ベースの強制GCを起動する必要がある場合、GCタスクをRun Queueに追加します。

## まとめ

普段はGoroutineがどのようにスケジューリングされるかを考えませんが、実際にソースコードを読んでみると、かなり面白いことをしていると感じました。特に、実行コンテキストをいじることで、Goroutine終了後に`goexit`内へと戻るようにしているときは、ソースコードを読んでいるときに思わず声が出てしまいました。一通りGoroutineのスケジューラーを読むことで、Goランタイムの内部構造や、Goroutineの状態遷移など、Goに対する理解度を深めることができ、読んでみてよかったと感じています。
ほとんど調査記録のような記事となってしまいましたが、最後まで読んでくださりありがとうございました。

明日は[@SRAUFactory](https://qiita.com/SRAUFactory)さんの **「Qiita連携を外部依存ゼロのGoバイナリに置き換えてサプライチェーン攻撃に備えた」** です。他の参加者の記事は[こちら](https://qiita.com/advent-calendar/2026/go)から読めます。引き続きGo Advent Calendar 2026をお楽しみください。
