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

Goランタイムが提供している機能の一つにGoroutineのスケジューリングが存在します。普段のコーディングにおいてはGoスケジューラーの挙動を意識したコードを書くことは無いと思います。ですが、実際にスケジューラーの挙動を読み進めていくとかなりおもしろいことをしているなと感じたため記事としてまとめていこうと思います。

## 注意

本記事は、調査時点での最新コミットである[0351fe5](https://github.com/golang/go/commit/0351fe5c9795a37afd08c3c7568abd3186c629b4)をもとにまとめています。
また、調査対象はdarwin/arm64環境を対象としています。
Goランタイムの内部実装、特にアセンブリで書かれている部分に関してはアーキテクチャやOSによる差異が大きく、Goがサポートしているすべての環境において同一の実装になっていることは確認していないためあらかじめご了承ください。

## Goの並行処理モデルとスケジューラー

Goは並行処理機構としてGoroutineを提供しています。GoのGoroutineはN:Mスレッドモデルを採用しており、N個のGoroutineをM個のOSスレッド上で実行するという形態を取っています。この際にGoroutineをどのようにOSスレッドに配置して実行するのかを管理しているのがGoのスケジューラーになります。

## GMPモデル

Goのスケジューラーを読み解いていくうえで重要となる概念の一つにGMPモデルがあります。GMPモデルのGMPはそれぞれ以下のように対応します。

- G ： Goroutine
- M ： Machine（OSスレッド）
- P ： Processor

このうちPが少しわかりにくいと思います。Processorと対応していますがここでいうProcessorとは実マシンのCPUのことではなくGoランタイム内におけるGoコードの実行権と考えるのが最も分かりやすいです。
GoランタイムにおいてMがGのGoコードを実行するためには、Pが必要です。ただし、Gがシステムコール中といった場面ではMにPが紐づいていないケースもあります。

## 分散スケジューラー

Goのスケジューラーは、Mが自律的に実行可能なGを探し出して実行する分散スケジューラーとして設計されています。スケジューリング等に必要なリソースの一部はPに紐づいて保持されています。これによりスケジューリング時の共有リソースへのアクセスを減らし、ロック競合を最小化してスケーラビリティを確保しています。
Goのスケジューラーが中央集権的なアプローチを取らなかった理由として`src/runtime/proc.go`のコメントに以下のように記述されています。

> 1. Centralize all scheduler state (would inhibit scalability).

Goスケジューラーの責務としてマシンの並列性を最大限に活用しつつCPUリソースや電力消費を節約するために不要なMを休止させる必要があります。この観点で見た際に、CPUの並列性を最大限に活用することが難しい（スケーラビリティが損なわれる）中央集権的なアプローチは取られませんでした。
一方で、マシンの並列性を最大限に活用しながら適切なMの管理を行うのは容易ではありません。Mの管理が難しくなる要因として以下の2つが挙げられています。

- 意図的にスケジューラーの状態が分散されている都合上、ファストパス（頻繁に実行される経路）においてスケジューラー全体の状態に基づく判断ができない
- 適切なMの管理を行うためには将来のタスク投入を予想しなければならない

Goのスケジューラーではこれらの課題に対してspinning Mの活用やMのpark/unparkによって対応しています。これらの概要については後で説明しようと思います。

## スケジューリングの流れ

まず、Mが新しいGを実行し、そのGが最後まで実行される場合を見てみます。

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

`schedule`は`findRunnable`を呼び出して実行可能なGを探します。実行可能なGが見つかった場合はそのGを利用して`execute`を呼び出します。
`execute`は渡されたGの状態を`_Grunning`に変更した後`gogo`を呼び出します。
`gogo`は実行コンテキストを設定した後に実行対象のGに制御を移します。
Gの処理終了後、`goexit`に入り、`goexit1`が呼び出されます。
そして`goexit1`から`mcall`経由で`goexit0`が呼び出され、`goexit0`の中で再度`schedule`が呼び出されるといった流れになっています。

## 戻らないスケジューラー

先程の図を見て、Gの処理が終わったら`gogo`の呼び出し元に戻るのでは、と思った方がいるかもしれません。
そこで、arm64の`gogo`の実装および`gogo`が呼び出している`gogo<>`の実装を見てみます。すると`gogo<>`の実装に以下のようなものがあることに気づきます。

```asm:asm_arm64.s
	MOVD	gobuf_lr(R5), LR
	// ...
	MOVD	gobuf_pc(R5), R6
	B	(R6)
```

ここでは、`gobuf_lr(R5)`の内容を`LR`レジスタに設定しているのが分かります。 そして`gobuf_pc(R5)`の内容を`R6`レジスタに入れて`B`命令により`R6`レジスタの指すアドレスにジャンプしているのが分かります。`LR`レジスタは`RET`命令などで呼び出し元へと戻る際のアドレスを格納しているレジスタですが、その値を`gobuf_lr(R5)`の内容に上書きしています。`B`命令は`LR`レジスタを自動で書き換えないため、Gは処理終了後に設定された`LR`のアドレスへと戻っているわけです。

なお、`gobuf_lr(R5)`に対応する`g.sched.lr`はGが作成された際に`gobufSetGoexit`が呼び出され、その内部で`g.sched.pc`に`abi.FuncPCABI0(goexit)+sys.PCQuantum`が設定されます。
その後、`gostartcallfn`が呼び出され`g.sched.pc`が`g.sched.lr`に設定されます。

## Goroutineの状態遷移

スケジューラーの動作を詳しく説明していく前にGが取りうる状態について軽くまとめておきます。

| 状態         | 意味                                                                                 |
| ------------ | ------------------------------------------------------------------------------------ |
| `_Gdead`     | 未使用のG。実行を終えたGや、再利用に向けて初期化中のGがこの状態になります。          |
| `_Grunnable` | 実行可能になり、実行を待っているG。                                                  |
| `_Grunning`  | Mに割り当てられ、Goコードを実行できる状態のG。                                       |
| `_Gwaiting`  | チャネルなど、ランタイム内で何らかのイベントを待っているG。                          |
| `_Gsyscall`  | システムコール中のG。Mとの関連付けは続き、そのMにPが結び付いたままの場合もあります。 |

状態変化を図で表すと以下のようになります。

![](/images/go-runtime-scheduler/g-life-cycle.png)

## 実行可能なGoroutineの管理

実行可能になったGはRun Queueに入ってスケジューリングされるのを待機します。GoのスケジューラーにはPごとに固有のLocal Run Queueとスケジューラー全体で利用するGlobal Run Queueの２つのRun Queueが存在します。通常のLocal Run QueueからのG取得では、排他ロックを取得する必要がないためスケジューラ全体の並行性が向上しています。

プログラム中で作成されたGoroutineは通常`runqput`を通してPの`runnext` もしくは Local Run Queueに追加されます。`runnext`にGがすでに入っている場合はLocal Run Queueに押し出されます。Local Run Queueには256個までのGを保存することができます。ただし、それ以上にGを追加しようとするとキューの先頭半分の要素と追加しようとしたGもしくは`runnext`から押し出されたGをまとめてGlobal Run Queueに移動します。そして、Local Run Queueで仕事を見つけることができなかったMがGlobal Run Queueを確認し、Gが存在する場合はGlobal Run QueueからGを取り出して1つを実行対象とし、複数取得できた場合の残りはLocal Run Queueに追加します。

## 実行可能なGoroutineの探索

Goのランタイムにおいて実行可能なGが存在する可能性がある場所はLocal Run QueueやGlobal Run Queueに限りません。例えば、別のPのLocal Run QueueにGがたくさん残っているかもしれません。I/O待機を終えたGがnetpollにある可能性もあります。そのため、実際にGを探索する`findRunnable`は以下の順番でGが存在する可能性のある箇所を確認していきます。

```mermaid
flowchart TD
  timers["自分のPのタイマーを処理"] --> special["Trace Reader・GC Mark Workerの候補を確認"]
  special --> fair["条件を満たせばGlobal Run Queueから1つ取得"]
  fair --> local["Local Run Queue"]
  local --> globalq["Global Run Queueを確認"]
  globalq --> poll["netpollを確認"]
  poll --> steal["条件を満たせばWork Stealing"]
  steal --> gc["GC Mark Workerを確認"]
  gc --> idle["Pを手放す経路へ"]
```

### スケジューリングの公平性を確保する

Local Run Queueに大量のGが作られて入っていると、Global Run Queueに入ったGの処理がいつまで経っても行われない可能性がある。公平なスケジューリングを実現するために、`findRunnable`は定期的にLocal Run Queueよりも先にGlobal Run Queueを確認し、Global Run QueueにGが入っている場合はそちらのGを実行するようにしています。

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

期限切れのタイマーが存在する場合、`findRunnable`によるスケジューリング中にタイマーに紐付けられた処理を実行します。例えば、タイマーが完了するまで待機していたGをRun Queueに追加する処理などです。

### netpoll

`findRunnable`は、I/O待機中のGがいるなどの条件を満たすと、Work Stealingの前に`netpoll(0)`を呼び出します。ここでは待機せず、I/O待機を解除できるGがいるかを確認します。
仕事が見つからなかった場合は、MがPを手放した後に`netpoll`でI/Oイベントや次のタイマー期限を待つこともあります。

### Work Stealing

現在のPのLocal Run QueueにGが存在しなくても、他のPのLocal Run QueueにはGがあるかもしれません。その場合`stealWork`は、他のPを確認してGを持ってこれないか試します。また、Local Run Queueに入っているG以外にも`runnext`という特殊な枠に入っているGや他Pのタイマーなども確認します。こうすることで仮に特定のPのLocal Run Queueに大量のGが入っていたとしても遊ぶMが発生しないようにしています。

### GC Mark Worker

GCがマークフェーズの場合、ユーザーコードを実行するGだけでなくGCのタスクを実行するGもスケジューリングされます。
GCによるマークが許可されている場合、他のGをスケジューリングする前にGCのタスクをスケジューリングできないか確認しています。また、他の箇所を一通り確認しても実行可能なGが見つからなかった場合、優先度の低いGCタスクをスケジューリングできないか確認するようになっています。

## Mの管理

これまでの章で解説した通り、実行可能なGはPごとのLocal Run QueueやGlobal Run Queue、netpollなど様々な場所に分散しています。仮に実行可能なGを見つけることのできなかった全てのMが見つけるまで探し続けているとCPUのリソースが無駄になってしまいます。そのためランタイムは、投入されたGがスケジューリングされない事態を防ぐために必要な数のMを待機させつつそれ以外の不要なMは休止させるといったMの制御を行っています。

### Spinning M

`spinning`とはMの状態の一つで、実行可能なGを見つけられず他のPのLocal Run Queueやタイマーなどから実行可能なGを探しているMの状態を表します。ランタイムはM自身の`spinning`というフラグで個々のMの状態を管理し、`runtime.sched.nmspinning`でspinning中のMの数を管理しています。仮に`findRunnable`内で新しくspinningになろうとしたMがあったとしてもその数が一定以上になった場合はspinningになるのを阻害して過剰なMがCPUを使い続けないようにしています。

ランタイムによってGが実行可能になると、Run Queueへの追加時に`wakep`が呼ばれます。`wakep`はspinning Mの数が0個かつMに割り当てるPを確保できた場合にMを起動します。また、spinningだったMが新しくGを発見しspinningを解除する場合にも、`wakep`を呼び出します。これにより、Run Queueに投入したGがいつまでもスケジューリングされないという事態を防いでいます。

### Mのparkとunpark

`findRunnable`内で実行可能なGを見つけることができなかった場合、Mは自分自身からPを切り離します。その後、再度実行可能なGが存在しないかを確認し、それでも実行可能なGを見つけることができなかった場合はMは自身をpark（休止）させます。
parkしたMは起床通知が届くまでOS側の機能を利用して休止するためCPUの利用も抑えられます。Mがunpark（起床）する際にはPと紐付けられたうえで再度実行可能なGの探索を行います。

### 実行可能なGの見落としを防ぐ（Delicate Dance）

`findRunnable`では直前までspinningだったMからPを切り離した場合、Pの切り離し後にスナップショットを用いて実行可能なGが存在しないかを再度確認しています。これはspinning Mの休止とGのRun Queueへの追加が競合した場合にGが実行されない事態を防ぐための処理です。

P解放後に実行可能なGが存在しないかを確認しない場合において、Mのspinning解除とLocal Run Queueへの追加が競合するとどうなるでしょうか？それを表したのが下の図になります。

```mermaid
sequenceDiagram
  participant A as 探索側のM
  participant B as 投入側のM

  Note over A,B: P解放後にGの探索を行わない場合

  A ->> A: 実行可能なGが存在しない
  B ->> B: GをLocal Run Queueに投入
  B ->> B: nmspinningを確認（nmspinning=1）
  Note right of B: nmspinning=1なので新しいMを起こさない
  A ->> A: Pを手放しnmspinningを減らす（nmspinning=0）

  Note over A,B: 投入されたGを探すMが存在せず<br/>スケジューリングされない
```

このように、spinningの解除とGの投入が競合すると実行可能なGがあるにもかかわらずMが休止しておりGがスケジューリングされないという事態が発生します。こういった事態を防ぐために、`findRunnable`ではPを解放し`nmspinning`を減らした後に再度実行可能なGが存在しないかを確認しています。ただし、この段階でGを見つけたとしてもMはPを解放しているためそのままでは実行することができません。そのため、Mはidle P ListからPを取得できないか確かめます。ここでPを取得できた場合は、そのまま実行に移るか再度探索を最初からやり直します。一方でPが取得できないケースも起こり得ます。その場合は、`runtime.sched.needspinning`フラグを立てて後続のMが実行可能なGがあるにもかかわらずMをparkさせないようにしています。後続の非spinning Mは`needspinning`を確認し、このフラグが立っている場合は、Pの解放を行わずにspinning状態へと移行し、実行可能なGの探索を再度実施します。

## sysmon

Goのスケジューラーにおいて個々のMが行うスケジューリングと同じくらい重要な役割を担っているのが`sysmon`です。`sysmon`はPを必要としないMの上で実行されます。Pを必要としないMのため他の全てのPが使用中、あるいは停止中であっても動作し続けますが一方でwritebarrierを必要とする処理が行えないなどの制約も抱えています。

`sysmon`の役割は「長く実行されているGにプリエンプション要求を出す」「システムコール中のGからPを回収する」「長時間確認されていないnetpollの確認」「時間ベースのGC起動」があります。また、`sysmon`自体も実行の必要性が薄いと判断した場合は自身を休止してCPUリソースを消費しないように動作します。

### Gへのプリエンプション要求

同一のタイムスライスを共有するGが長時間実行されている場合など条件を満たしたGおよびMに対してプリエンプション要求を行います。これによって特定のGがCPUを長時間占有することを防ぎ公平なスケジューリングを実現しています。ただし、`sysmon`が行うのはGとMへのプリエンプション要求だけであり、実際のプリエンプション処理は関数実行時のスタックチェックやセーフポイントで行われます。

### システムコール中のPの回収

`sysmon`は、`_Prunning`のPに紐づくGが`_Gsyscall`の場合、Pを回収する条件を満たすか確認します。回収したPを別のMが使えるようにすることで、システムコールの終了を待たずに他のGの実行を進められます。

### netpollの確認

`netpoll`の最終ポーリング時刻を確認し、最終ポーリング時刻から10ms経過しておりなおかつ条件を満たしている場合は、その時点でI/O待機状態を解除可能なGをnetpollから取り出しRun Queueに追加します。これにより、I/O待機を解除できるGがいつまでもnetpollに残存することを防いでいます。

### 時間ベースGCの起動

時間ベースの強制GCを起動する必要がある場合、GCタスクをRun Queueに追加しています。

## まとめ

普段はどのようにGoroutineがスケジューリングされているかを考えませんが、実際にソースコードを読んでみるとかなり面白いことをしていると感じました。特に、実行コンテキストをいじることでGoroutine終了後に`goexit`内へと戻るようにしているときはソースコードを読んでいるときに思わず声が出てしまいました。一通りGoのスケジューラーを読む中でGoランタイムの内部構造やGoroutineの状態遷移などGoの理解度を深めることができたと思うので読んでよかったと思います。
ほとんど調査記録のような記事となってしまいましたが最後まで読んでくださりありがとうございました。

明日は[@SRAUFactory](https://qiita.com/SRAUFactory)さんの **「Qiita連携を外部依存ゼロのGoバイナリに置き換えてサプライチェーン攻撃に備えた」** です。他の参加者の記事は[こちら](https://qiita.com/advent-calendar/2026/go)から読めます。引き続きGo Advent Calendar 2026を楽しんでいただければと思います。
