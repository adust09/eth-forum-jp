---
title: どのトランザクションを先にするか？EIP-7928下の並列実行スケジューリングとメインネットでの計測
original_title: >-
  Which transaction first? Ordering parallel execution under EIP-7928, measured
  on mainnet
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/which-transaction-first-ordering-parallel-execution-under-eip-7928-measured-on-mainnet/26399
author: naturalflavo
date: '2026-12-11'
category: Execution Layer Research
tags:
  - execution-layer
  - scaling
  - evm
  - gas
  - mempool
  - research
topic_id: '26399'
translated_at: '2026-12-11'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Which transaction first? Ordering parallel execution under EIP-7928, measured on mainnet](https://ethresear.ch/t/which-transaction-first-ordering-parallel-execution-under-eip-7928-measured-on-mainnet/26399) — naturalflavo (2026-12-11)

[[glossary/Block-Level-Access-Lists|ブロックレベルアクセスリスト (BAL)]] を使用すると、ブロック内のすべてのトランザクションが独自のプレステートから開始できるため、バリデータに残された問題はスケジューリング、つまりアイドル状態のコアが次にどのトランザクションを取り上げるべきかという点になります。クライアントの現在の実装はそれぞれ異なります（Reth、Geth、Besuはブロック順序をそのまま渡し、NethermindとEthrexはガス制限でソートし、BesuのPRでは4Mを超えるガス制限を先頭に移動させています）。以前のスレッドからの2つの疑問が未解決のままでした。Toni Wahrstätterが [Achieving 10GigaGas/s](https://ethresear.ch/t/23632) で提案したように、送信者の残高変化から使用ガスを推計する方法の精度はどれほどか、そして [Modeling the Worst-Case Parallel Execution](https://ethresear.ch/t/23418) で議論された集合的なワーストケースはどれほどの規模になるか、という点です。我々はこの両方を計測しました。

**データ:** 2026年9月から12月の間の4つの1時間ウィンドウからの1,199個のメインネットブロック（302,904件のtx）を、ガス＝時間シミュレーターで計測しました。ウォールクロック時間については、それらのブロックのうち300個（69,000件のtx）をrevm 43を用いてメモリ内で再実行し、各txは独自のプレステートから開始させ、スレッドは1つの共有キューから取得しました。再実行の結果は、69,213件中69,208件のtxでレシートの使用ガスと一致しました。ステートI/Oやマージステップはありません。Apple M3 Pro（6パフォーマンスコア ＋ 6効率コア）を使用し、約1GのブロックについてはRyzen 7 5700Xデスクトップ（8個の同一コア）でも計測しました。

**調査結果**

1.  **ブロック順序ではスループットが十分に活用されない。** メインネットサイズのブロックにおいて、どの重いトランザクションを優先する順序（heavy-first）も、ウォールクロック時間で8スレッドの場合にブロック順序よりも7〜12%高速でした（ガスモデルでは+19.6%であり、モデルは約2倍過大評価しています）。ガス制限、残高の差分、履歴ベースの予測器、およびオラクルによる使用ガスは、互いに区別がつきません。
2.  **残高の差分は、txの96.7%（ガスの91.5%）で正確に使用ガスを復元する。** 失敗の大半はガス制限にフォールバックするため、過小評価されるのはわずか0.2%のtxのみです。BALフォーマットの変更は必要ありません。
3.  **大規模なブロックにおいて、完全なソートが効果を発揮するかどうかはCPUに依存した。** 連続する8個または32個のブロックをマージした場合（約240Mおよび1Gガス）、モデルでは+5〜10%の改善が予測されるものの、M3 Proではガス制限でのソートによる利得は+0.9〜+2.0%、損失は−3.6〜−1.5%となりました。ソートされたキューでは数千件の小さなtxが最後に残り、そこで全スレッドが同時にそれらを実行することになります。そこでは、ブロック順序の約2倍に対してそれぞれ単一スレッド時間の約4倍かかり、最も遅いスレッドは6つのパフォーマンスコアを超えた部分のスレッドでした。1コアあたり1スレッドのRyzenでは、同じ1Gブロックがソートにより+4.0〜+4.1%高速に実行され、ソートによる小さなtxへの影響はわずか0–2%の遅延に留まりました（2回の実行）。txごとに1つ構築する代わりにスレッドあたり1つのEVMを再利用することも、M3での損失を縮小させます。
4.  **重いトランザクションと軽いトランザクションを交互に配置するのが、混在コアにおける安全な選択肢である。** ガス制限でソートした後、先頭と末尾から交互にtxを取り出します。M3 Proの8スレッドでの結果：メインネットサイズのブロックで+10.2〜+10.6%、240Mで+4.5〜+5.0%、1Gで−0.1〜+2.2%（3回のリピート）。1GのRyzenでは、フルソートと同等の性能を発揮しました（+3.9〜+4.1%）。
5.  **集合的なワーストケースはブロック順序によって上限が抑えられる。** プロデューサーがあらゆるシグナルを欺く合成ブロック（上限いっぱいのガス制限、誤解を招く履歴、使用ガスを隠す料金払戻し）において、heavy-firstキューは8コアでブロック順序の1.33倍の下限にフォールバックしますが、それを超えることはありません。予測されたガスによる静的配置は1.77倍にまで劣化します。

**注意点:** マージされたブロックはより大きなガス制限を近似しているものの、そのトランザクションミックスまでは再現していません。ウォールクロックの数値は、16以上のコアを持つサーバーCPUではなく、2台のデスクトップクラスのマシン上のrevmから得られたものです。他のクライアントでも小さなトランザクションが同様に減速するかどうかは不明です。敵対的ブロックは合成されたものです。

コード、データ、およびすべての結果ファイル：[GitHub - naturalflavo/garet-pevm: Which transaction first? Scheduling parallel EVM execution under block-level access lists (EIP-7928): gas simulator and revm wall-clock harness · GitHub](https://github.com/naturalflavo/garet-pevm)（docs/results.mdに完全なテーブルがあります）。すべての数値はリポジトリから再現可能です。

*2件の投稿 - 2人の参加者*

[トピック全文を読む](https://ethresear.ch/t/which-transaction-first-ordering-parallel-execution-under-eip-7928-measured-on-mainnet/26399)
