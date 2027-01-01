---
title: PQ-Orbitのネットワーキング：Gossipsub-PlusとGossipsub-PushPullによる大型メッセージへの対応
original_title: >-
  PQ-Orbit networking: making room for larger messages with Gossipsub-Plus and
  Gossipsub-PushPull
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull/26582
author: cskiraly
date: '2026-12-31'
category: Networking
tags:
  - networking
  - scaling
  - proof-of-stake
  - research
  - protocol-design
topic_id: '26582'
translated_at: '2027-01-01'
translator: gemini-2.5-flash
---

> [!note] 原文
> [PQ-Orbit networking: making room for larger messages with Gossipsub-Plus and Gossipsub-PushPull](https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull/26582) — cskiraly (2026-12-31)

## TL;DR

-   Gossipsub では、複数のピアが同じメッセージをノードにプッシュ（push）します。ノードは要求していないのにメッセージを受け取り、**余分なコピーの受信によってそのコストを支払います**。小さなメッセージであれば、このコストは無視できるほど微小でした。しかし、[[glossary/Post-Quantum|ポスト量子 (PQ)]]署名を用いると、そうはいかなくなります。
-   **[Gossipsub-Plus](https://github.com/ethereum/network-specs/pull/345)** は、ノードがメッセージを要求・アナウンスするタイミングを変更します。これは下位互換性があり、**任意のノードが単独で有効化できます**。ポスト量子開発ネットである orb-devnet-1 では、25/10 Mbps の回線を使用するホームノードが**平均して 36% 〜 58% 少ないブロックのコピーを受信**しました。
-   **[Gossipsub-PushPull](https://github.com/ethereum/network-specs/pull/346)** は、大部分のプッシュをアナウンスに置き換えます。**最小限のプロトコル拡張が必要**ですが、それをサポートするピア間で機能し、サポートしていないピアとも下位互換性を保ちます。同じ開発ネットにおいて、これをサポートする 4 つのピアを使用した場合、すでに Plus を実行しているホームノードは**57% 少ないコピーを受信**しました。
-   1,000 すべてのノードが切り替えるシミュレーションでは、50/25 Mbps の回線を使用する中央値のホームノードは、現在の go-libp2p-pubsub による **75 MB から、Plus では 25 MB、PushPull ではメッセージごとに 5 MB** のダウンロードへと削減されました。
-   **PushPullにはラウンドトリップ（往復遅延）のコストがかかります。** 高速なノードはこの遅延に気づく可能性がありますが、プッシュを受け取り続けることを選択すれば、その大部分を解消できます。

**引用表記:** Csaba Kiraly, “PQ-Orbit networking: making room for larger messages with Gossipsub-Plus and Gossipsub-PushPull”, ethresear.ch, 31 December 2026, [https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull](https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull). データとコード: [https://github.com/cskiraly/eth-networking-studies](https://github.com/cskiraly/eth-networking-studies), タグ gossipsub-levels-9.

BibTeX [（詳細はこちらをクリック）](https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull/26582/1)

## なぜ今なのか

Ethereum の [[glossary/Mempool|メムプール (Mempool)]] における Gossipsub は、**元々、大きなメッセージを効率的に分散配信するように設計されていませんでした**。ビーコンチェーンに導入された当初、メッセージは小さく、帯域幅は主要なボトルネックではありませんでした。チェーンが開始された 2020 年 12 月時点では、標準的なブロックのサイズは非圧縮で約 2.4 kB でした。マージ（The Merge）後は約 100 kB になり、現在は約 174 kB です。

**ポスト量子署名を使用すると、この非効率性が現実的なブロック要因となります。** 投票数が増加し、それらの署名を運ぶビーコンブロックも巨大化します。[PQ-Orbit](https://eips.ethereum.org/EIPS/eip-8558) では、1 スロット分の署名を含むブロックのサイズは[約 0.44 MB](https://github.com/ethereum/consensus-specs/pull/6137) となり、トランザクションを含まない現在のブロックの約 60 倍に達します。グラムステルダム（Glamsterdam）以降では、ペイロードには[[glossary/Block-Access-List-Byte-Floor|ブロックアクセスリストのバイトフロア]]である[[glossary/Block-Level-Access-Lists|ブロックレベルアクセスリスト (BAL)]]も含まれ、トランザクションがポスト量子署名を持つようになればさらに肥大化する可能性があります。[以前の投稿](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527)では、両者がどれほど大きくなり得るかを検証しています。

Gossipsub ノードは、複数のピアから同じメッセージを複数回受信します。なぜなら、ピアのそれぞれがメッセージをプッシュするためです。プッシュが到着する前にノードがメッセージの存在を検知した場合、ノード側からもリクエストの送信が開始されます。ほとんどの実装におけるリクエストロジックは単純であり、大きなメッセージに対してはあまり効率的ではありません。メッセージをアナウンスするすべてのピアにリクエストを送る実装もあれば、1〜2 つのピアにだけ尋ねて残りを無視する実装もあります。

これはホームノードだけの問題ではありません（もっとも、ホームノードをネットワーク内に維持することは、Ethereum の分散性を保つ上で重要な目標ですが）。どのノードであっても、経路の混雑、複数の大きなメッセージの同時到着、あるいは攻撃を受けている状況などによって、一時的に帯域幅が不足する事態に陥る可能性があります。**少ない帯域幅でも動作するプロトコルは、すべての参加者にとってより堅牢なものとなります。** 現在の go-libp2p-pubsub は、帯域幅が制限されている状況下でむしろ多くの帯域幅を消費してしまう傾向があります。メッセージの到着に時間がかかるほど、より多くのピアに対してリクエストを送信してしまうためです。ポスト量子開発ネットにおいて、リンクに制限を設けない状態でこのプロトコルを実行しているノードは、ゴシップ経由でブロックあたり約 2 MB をダウンロードし、50/25 Mbps の制限下では 3〜4 MB、25/10 Mbps の制限下では 6〜10 MB をダウンロードしていました。

この問題に対処するため、[SEACAST](https://ethresear.ch/t/informed-diffusion-making-home-builders-publish-fast/26151) や [Waggle](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/broadcast/waggle.md) といった、より深い変更を伴うアプローチが開発されました。しかし、フォークスケジュールはタイトであり、コミュニティのコンセンサスとしては、より小規模なネットワーキングの変更のみを許容する余地があるという見方が大勢を占めています。それでも、**小さな変更であっても十分に高い効果を発揮し得ます**。

ここではそのうちの 2 つを紹介します。**Gossipsub-Plus** は完全に透過的かつ下位互換性があり、あるノードが単独で有効化すれば、ピア側は何も変更する必要がありません。**Gossipsub-PushPull** も下位互換性を備えていますが、機能するために最小限のプロトコル拡張を必要とし、より大幅な帯域幅の節約を実現します。どちらも 1 ノードずつ段階的に導入することが可能です。我々は両者を go-libp2p と Prysm に実装し、**パブリックな PQ-Orbit テストネットである orb-devnet-1 上で直接テストを行いました**。

## Gossipsub-Plus：一度に 1 つのピアにのみ要求する

各トピックについて、ノードは新しいメッセージを約 8 つのピア（*メッシュ（mesh）*）にプッシュします。また、毎ハートビート時に、最近のメッセージの ID を他のいくつかのピアに*アナウンス*し (`IHAVE`)、これを受け取ったピアはメッセージを*要求* (`IWANT`) します。

600 kB のブロックは、回線を独占している状態であっても 25 Mbps の回線上で 0.2 秒を要します。もし 6 つのピアが同時にそのブロックをプッシュした場合、6 つのコピーが回線を奪い合い、1 秒以上かかります。その間に、他のピアからもブロックのアナウンスが行われます。それらのピアのそれぞれに対してノードが要求を出すと、同じ回線上にさらに多くのコピーが流れることになります。結果として最初のコピーの到着がさらに遅れ、それがさらなるアナウンスを誘発する時間を与えてしまいます。

Plus は、以下の 3 つのルールによってこの悪循環を断ち切ります：

1.  **一度に 1 つのピアにのみ要求する。** ノードはメッセージをアナウンスしたピアを記憶し、そのうちの 1 つにのみ要求を出します。そのピアには応答のための決められた時間（*リクエストウィンドウ（request window）*）が与えられます。その時間内にメッセージが届かない場合、ノードはすぐに次のピアに要求を出すことができます。
2.  **アナウンスを分散させる。** ノードはハートビート全体にわたってアナウンスを分散して送信し、要求が一度に集中しないようにします。
3.  **まずプッシュし、その後にアナウンスする。** メッセージを発行するノードは、プッシュが十分に送信される時間を確保できるまで、そのメッセージをアナウンス対象から除外します。アップリンクが遅い環境では、要求への応答処理がそれらのプッシュの送信を滞らせてしまうためです。

これらのルールのいずれもメッセージの変更を伴わず、他のピア側からの対応も一切必要としないため、**ノードは単独で Plus を有効化できます**。

## Gossipsub-PushPull：少数のピアにプッシュし、残りにアナウンスする

Plus を導入しても、残存するコピーの大部分はプッシュによるものです。ノードはピアに対してすでにメッセージを保持していることを伝える (`IDONTWANT`) ことができますが、その時点ではすでに一部のプッシュが送信中の状態にあります。

PushPull では、メッセージを中継するノードは**最大 2 つのメッシュピアにのみプッシュし、残りのピアには即座にアナウンスを行います**。依然としてメッセージを必要とするピアは、Plus と同様に、一度に 1 つのピアに対してメッセージを要求します。なお、メッセージを最初にパブリッシュするノードは、従来通りメッシュ全体に対してプッシュを行います。

[![Three drawings show how pushes and answers to requests reach a home node. In the simulations, the node receives an average of 40 copies of the block with plain gossipsub, 9 with Gossipsub-Plus and 1.5 with Gossipsub-PushPull for every message.](https://ethresear.ch/uploads/default/optimized/3X/1/0/10e53c4ab372643da189de10e3efad47fece3f98_2_690x371.png)](https://ethresear.ch/uploads/default/original/3X/1/0/10e53c4ab372643da189de10e3efad47fece3f98.png "Three drawings show how pushes and answers to requests reach a home node. In the simulations, the node receives an average of 40 copies of the block with plain gossipsub, 9 with Gossipsub-Plus and 1.5 with Gossipsub-PushPull for every message.")

**図 1. ブロックのコピーがホームノードに到達する仕組み。** この図は模式的なものです。数値は、図 3 のシミュレートされたスロットにおける平均コピー数を示しており、すべてのノードが同じルールに従い、すべてのメッセージに対して PushPull が使用されています。

**この拡張は単一のフィールドであり**、これを用いることで、ノードはピアに対してプッシュの代わりにアナウンスを受け入れることを伝えます。このフィールドを設定したノードは、Plus のリクエストルールに従い、十分な量のアナウンスを読み取る必要があります。このフィールドを設定しないノードは、メッシュピアからのプッシュを従来通り受信し続けます（たとえそれが 2 つを超える場合であっても同様です）。また、このフィールドを認識しないピアは従来通りプッシュを続行します。したがって、クライアントはまずアナウンスを受け入れる機能を実装し、その後に転送方法を変更するという段階的なアプローチを取ることができます。

## デーネット上での測定結果

orb-devnet-1 には約 50 のノードがあり、ブロックサイズは約 600 kB です。我々は 2 台のサーバー上で独自の Prysm ノードをこのネットワークに参加させました。ノードを*ホームノード*化するために、**独自のソフトウェアールーターの配下に配置し**、Linux のトラフィックシェーピング機能を使用して回線を下り 25 Mbps、上り 10 Mbps に制限しました。実行クライアントのトラフィックも含め、ノードが送受信するすべてのデータがこの回線を共有します。

回線が上限に達すると、パケットはルーター内で待機状態になります。ある時間帯ではすべての接続が単一のキューで処理され、最大 100 ms 分のトラフィックが保持されました。別の時間帯では、各接続に平等な帯域を割り当てる公平キューイング（FQ-CoDel）が使用されました。また、50/25 Mbps の制限下や、制限を設けない状態でのノードのテストも行いました。どのテスト用ノードもバリデータを保持していないため、メッセージの転送は行いますが新規発行は行いません。[データリポジトリ](https://github.com/cskiraly/eth-networking-studies/blob/9158ead667ff2e008a7d34271ed2522a942e2c3e/gossipsub-levels/RESULTS.md#on-a-live-devnet)に完全なセットアップが記載されています。

[![Mean copies of a block received by a home node at 25/10 Mbps. Left, plain gossipsub and Plus respectively bring 9.1 and 5.8 copies with one queue, and 17.3 and 7.3 with fair queues. Right, with Plus at both nodes and four peers each, pushes and announcements respectively bring 2.36 and 1.01 copies over TCP, and 2.61 and 1.17 over QUIC.](https://ethresear.ch/uploads/default/optimized/3X/9/f/9f0d12c8419e4a014470f77ddbb96e5dbb6d0631_2_690x278.png)](https://ethresear.ch/uploads/default/original/3X/9/f/9f0d12c8419e4a014470f77ddbb96e5dbb6d0631.png "Mean copies of a block received by a home node at 25/10 Mbps. Left, plain gossipsub and Plus respectively bring 9.1 and 5.8 copies with one queue, and 17.3 and 7.3 with fair queues. Right, with Plus at both nodes and four peers each, pushes and announcements respectively bring 2.36 and 1.01 copies over TCP, and 2.61 and 1.17 over QUIC.")

**図 2. ホームノードが受信する同一ブロックのコピー数。** 各バーの濃い部分はプッシュされたコピー、薄い部分はノードが要求（リクエスト）して取得したコピーを表しています。左右のパネルは、異なるピアを使用した個別のテスト結果を示しています。

**デーブネット上の通常のノード間に Plus を導入した場合。** Plus を有効にしたノードを標準的な Gossipsub（そのままの go-libp2p-pubsub）を実行するノードの隣に配置し、それぞれ同等のリンクの背後に置いてデーブネットの通常のノードに接続しました。接続されているピアが異なるため、両者は毎時間役割を交替しました。メッシュピアから両者へプッシュされるコピーの数はほぼ同等でした。接続がリンクを公平に共有している環境では、標準ノードが要求によって受信したコピー数は 11.3 個であったのに対し、Plus を有効にしたノードでは 1.8 個でした。**すべてのコピーをカウントすると、Plus は 58% の削減を達成し**、最初のコピーの到着は平均して 1.4 秒早くなりました。**すべての接続が単一のキューを共有している場合、Plus は 36% の削減を達成しましたが**、最初のコピーの到着が早くなったことを明確に示すことはできませんでした。この 2 つのケースは異なるピアを用いて異なる時間帯に実行されたため、キューの違いだけで全体の差を説明できるとは限りません。

**50/25 Mbps の環境では、3 時間のうち明確な削減が見られたのは 1 時間のみ**であり、リンクに制限を設けなかった場合には明確な差異は確認されませんでした。

**独自の 4 つのピア間での PushPull のテスト。** デーブネットの他のノードは通常のクライアントを実行しているため、ホームノードに対して PushPull をサポートする 4 つのピアを用意しました。これらはリンクに制限のない同一サーバー上で実行され、デーブネットに追従してブロックを中継しました。遠隔地のピアを模倣するため、6 ms から 175 ms のラウンドトリップ遅延を追加し、各ピアはホームノードにブロックを転送する前に 0.03 秒から 4.2 秒の間待機しました。4 つのピアからプッシュされるコピーは最大で 4 つであり、ブロックをアナウンスする他のピアは存在しません。これが、このテストにおいて Plus を使用したノードが受信したコピー数が、通常のノード間の 7.3 個と比較してわずか 2.4 個にとどまった理由です。**ホームノードがアナウンスを受け入れる設定にした場合、2.4 個のコピーは 1.0 個に減少しました。** ブロックの到着が以前より遅延したケースが増えることはなく、バリデータが最終的な投票を行うスロット開始から 3 秒経過時点において、ゴシップ経由で配信されたブロック数は 448 個中 390 個であり、ピアがプッシュを行っていた場合の 371 個を上回りました。

## ネットワーク全体が切り替わった場合

デーブネット上では、新しいルールに従っていたのは我々のノードのみでした。全員が新しいルールに移行した挙動を検証するため、[Wavetank](https://github.com/cskiraly/wavetank-simulator) を用いて 1,000 ノード規模の PQ-Orbit スロットをシミュレートしました。これらの実行において異なるのはルールのみであるため、標準的な Gossipsub、Plus、および PushPull を直接比較することができます。ここでのホームノードの帯域幅は 50/25 Mbps であり、10 Gbps の回線を持つノードである*オペレーター*がブロックを提案します。ブロックには 256 個の投票が含まれ、サイズは 587 kB です。仕様は[その後変更され](https://github.com/ethereum/consensus-specs/pull/6137)、1 スロットあたりの投票数は 192 個に削減されたため、ブロックサイズは約 4分の1 小さくなっています。

[![The median home node receives 74.6 MB per slot with plain gossipsub, 25.0 MB with Plus, 10.5 MB with push-pull for the block and payload, 4.8 MB with push-pull for every message and 3.7 MB when fast nodes also ask for pushes.](https://ethresear.ch/uploads/default/optimized/3X/0/b/0bf587a8ea89e1f8197e122819b3d3fd6ec630f7_2_690x274.png)](https://ethresear.ch/uploads/default/original/3X/0/b/0bf587a8ea89e1f8197e122819b3d3fd6ec630f7.png "The median home node receives 74.6 MB per slot with plain gossipsub, 25.0 MB with Plus, 10.5 MB with push-pull for the block and payload, 4.8 MB with push-pull for every message and 3.7 MB when fast nodes also ask for pushes.")

**図 3. シミュレートされたスロットにおいてホームノードがダウンロードするデータ量。** ノードが必要とするすべてのデータのコピーを 1 部ずつ合計すると 2.7 MB になります。リンクは 1 スロットあたり 75 MB を処理可能です。左側のパネルは全トラフィックを示し、右側のパネルはメッセージの種類ごとの総量を表しています。なお、10 ノード中 1 ノードの割合でプッシュを受信しない設定にしており、それらのノードはこの集計から除外しています。

標準的な Gossipsub は、ホームノードの下り帯域幅をほぼ埋め尽くします。**Plus を導入するとトラフィックは 3分の1 に削減され、ホームノードの 99% においてブロックの受信完了時間が 6.55 秒から 2.73 秒に短縮されます。** **すべてのメッセージに PushPull を適用した場合のデータ量は 5 MB** となり、ノードが必要とする最低限の量の 2 倍未満に抑えられます。

[![Arrival curves for home nodes and operators. By 3 s, 9.3% of home nodes have the block with plain gossipsub, 99.7% with Plus, 98.3% with PushPull for the block and payload, and 100% with PushPull for every message, whether or not fast nodes keep their pushes. Operators get both messages later with PushPull than with Plus, unless they keep their pushes.](https://ethresear.ch/uploads/default/optimized/3X/b/4/b473e95909f6cebfc6ac77c6da7d44d283884bce_2_690x464.png)](https://ethresear.ch/uploads/default/original/3X/b/4/b473e95909f6cebfc6ac77c6da7d44d283884bce.png "Arrival curves for home nodes and operators. By 3 s, 9.3% of home nodes have the block with plain gossipsub, 99.7% with Plus, 98.3% with PushPull for the block and payload, and 100% with PushPull for every message, whether or not fast nodes keep their pushes. Operators get both messages later with PushPull than with Plus, unless they keep their pushes.")

**図 4. シミュレートされたスロットにおいて、ノードがブロックとペイロードを受信するタイミング。** Plus および PushPull を使用した場合、ホームノードは両方を大幅に早く受信できます。一方、オペレーターは、プッシュを維持しない限り、PushPull では Plus よりも両方のメッセージの受信が遅くなります。

キューの構成を変更し、ノードに転送前の待機時間を設けた場合でも、**トラフィックの削減効果は維持されました**。ただし、**時間的な優位性は常に維持されるわけではありません**。単一のキューと短い待機時間を組み合わせた場合、PushPull ではホームノードへのブロック到達が Plus と比較して平均で 0.17 秒遅くなりました。すでに一度に 1 つのピアへ要求を行うクライアントでは、Plus から得られる恩恵は小さくなります。[ある比較](https://github.com/cskiraly/eth-networking-studies/blob/bda2c8dcf271b08217d229d884d4c86b2d54fb0a/gossipsub-levels/RESULTS.md#differences-from-anton-nashatyrevs-simulations)では、ホームノードのトラフィックを 13% 削減する結果となりました。

**他のノードの対応を待つ必要はありません。** [ノードの 10%](https://github.com/cskiraly/eth-networking-studies/blob/bda2c8dcf271b08217d229d884d4c86b2d54fb0a/gossipsub-levels/RESULTS.md#when-push-pull-comes-in-step-by-step) が PushPull に切り替え、残りが標準的な Gossipsub のままである場合、**切り替えたホームノードのダウンロード量は 75 MB から 25 MB/スロットに減少します**。ノードの半分が PushPull を実行し、残りが Plus を実行、そして 500 Mbps 未満のすべてのノードがアナウンスを受信する設定の場合、中央値のホームノードのダウンロード量は 25 MB から 13 MB に減少します。

## PushPull がもたらすコスト

アナウンスと要求のプロセスは、プッシュと比較して 1 回分のラウンドトリップ（往復）を追加で消費します。低速な回線においては、キュー内のコピー数が減少することによるメリットがこのコストを相殺しますが、高速な回線ではその恩恵は得られません。そのため、この拡張機能では各ノードに選択権が委ねられています。つまり、**高速なノードはフィールドを設定しないことでプッシュを維持することができます**。

| 全ノードが切り替え済み | Plus | PushPull（全ノードがアナウンスを受信） | PushPull（高速ノードがプッシュを維持） |
| --- | --- | --- | --- |
| 中央値のホームノードのダウンロード量 | 25.0 MB | 4.7 MB | 3.8 MB |
| ホームノードの 99% がブロックを受信する時間 | 2.74 s | 2.36 s | 2.11 s |
| オペレーターの 99% がブロックを受信する時間 | 0.67 s | 1.95 s | 0.66 s |

ここでの高速ノードとは 500 Mbps以上の環境を持つものを指します。最後の列では、オペレーターにおける消費量はスロットあたり 45 MB となり、Plus と同等レベルになります。この表および上記の最後の比較では、図 3 および図 4 とは異なる 12 のネットワークを使用しているため、数値には若干の差異があります。

**中間の性能を持つノードは、トラフィックの削減と引き換えに時間を失います。** 200/100 Mbps の環境では、ダウンロード量は 16.5 MB から 3.8 MB に減少しますが、これらのノードの 99% においてブロックの受信完了時間が 0.79 秒から 1.76 秒に遅れます。100/50 Mbps の環境では 1.17 秒から 1.87 秒になります。時間を優先するノードは、同様にプッシュを維持する選択が可能です。

**ホームプロポーザーの場合には注意が必要です。** ホームノードがブロックを提案する場合、最初のコピーは低速な上り回線を経由して送出され、PushPull を使用している環境では、最初にブロックを受信する少数のピアがさらに少ないピアへと転送します。すべてのノードがアナウンスを受信する設定にした場合、ブロックを受信できないまま期限を迎えてしまったバリデータの割合が増加し、**Plus の場合の 2.0% と比較して、8.6% の投票が古いブロックに投じられました**。高速なノードがプッシュを維持した個別の実行では、Plus と同等の割合でホームノードが新しいブロックに対する投票を期限内に間に合わせることができました。これはバリデータを誰が運用しているかに依存しており、シミュレーションではオペレーターが全体の 87.5% の投票を行いました。

現在のメッセージサイズとホームプロポーザーの条件下であっても、PushPull は Plus と比較してホームノードのトラフィックを半分に削減しますが、**ノードの 99% がブロックを受信するまでに 0.25 秒余分にかかり、ペイロードについては 0.51 秒長くかかります**。

## 我々の提案

**Gossipsub-Plus を有効化する。** 各クライアントは単独でこれを実行できます。現在のメッセージサイズ環境ではリクエストウィンドウを 200 ms に設定し、PQ-Orbit のような負荷環境では 800 ms を使用することを想定しています。go-libp2p-pubsub に対しては、これら 3 つのルールがプルリクエストとして公開されており、デフォルトでは無効になっています：[一度に 1 つのピアにのみ要求する](https://github.com/libp2p/go-libp2p-pubsub/pull/758)（ドラフト段階であり、[過去の作業](https://github.com/libp2p/go-libp2p-pubsub/pull/730)および[バグ修正](https://github.com/libp2p/go-libp2p-pubsub/pull/755)に基づいています）、[まずプッシュし、その後にアナウンスする](https://github.com/libp2p/go-libp2p-pubsub/pull/756)、および[アナウンスを分散させる](https://github.com/libp2p/go-libp2p-pubsub/pull/757)。

**Gossipsub-PushPull について合意を形成する。** クライアント開発チームは以下の 3 点を解決する必要があります：

-   gossipsub の `Extensions` メッセージにおける**フィールドとその数値**
-   **フィールドを設定した際にノードが保証する内容**（例えば、読み取るアナウンスメッセージの数など）。その数を超えた場合、ピア側は再度プッシュを行う必要があります。ゴシッププロポーザルではピアおよびハートビートあたり 512 を使用しましたが、go-libp2p-pubsub のデフォルトの読み取り数は 10 です。
-   **ピアのスコアリング。** 現状ではアナウンスは配信としてカウントされないため、主にアナウンスを行っているピアはスコアが低下する可能性があります。我々は、アナウンスを要求したノードについては、タイムリーなアナウンスをメッシュ配信（P₃）としてカウントすることを提案します。これは、[Choke 提案](https://github.com/libp2p/specs/pull/681)が制限されたピアに対して行っているのと同様です。その見返りとして、要求に対して時間内に応答しなかったピアは、ノード側が要求をキャンセルしていなかった限り、別のピアがメッセージを配信した場合であってもスコアが低下（P⁷）するべきです。また、ノード自身のリンクにおける一時的な遅延によって多数の応答が遅れるケースがあるため、ピアおよびハートビートあたり最大 1 つの遅延応答のみをカウントすることを提案します。なお、本シミュレーションはピアスコアリングを無効にした状態で実行したため、**これらのルールは依然としてテストが必要です**。

仕様については、[Gossipsub-Plus](https://github.com/ethereum/network-specs/pull/345) および [Gossipsub-PushPull](https://github.com/ethereum/network-specs/pull/346) のプルリクエストとして公開されています。go-libp2p-pubsub の最小限の実装として、[Plus 用のブランチ](https://github.com/cskiraly/go-libp2p-pubsub/compare/0d9b5e5e0d420078241eafb7eff67a2d0e9cf5ea...gossipsub-plus)およびその上に構築された [PushPull 用のブランチ](https://github.com/cskiraly/go-libp2p-pubsub/compare/gossipsub-plus...gossipsub-pushpull)が用意されています。[シミュレーションのノート](https://notes.ethereum.org/@cskiraly/gossipsub-plus-pushpull)に詳細が記載されており、[データリポジトリ](https://github.com/cskiraly/eth-networking-studies/tree/gossipsub-levels-9/gossipsub-levels)には測定データと実験用の Prysm パッチが格納されています。

## Q&A

### なぜノードはすでに到着しつつあるメッセージを要求するのか？

どのメッセージが到着しているのかを事前に判別できないためです。Ethereum では、メッセージの ID はその内容のハッシュであり、メッセージと一緒に送信されるわけではありません。**メッセージ全体が到着して初めて、ノードはその ID を計算することができます。** 小さなメッセージであればほとんど時間はかかりません。しかし、負荷の高いホームリンク上で 600 kB のブロックを受信する場合、1 秒以上かかることがあり、それまでの間ノードは他のピアに対してそのブロックのプッシュを停止するよう指示することができません。

Plus と PushPull はこの非効率性を軽減します。ノードは 1 つのピアからの応答を待ってから次のピアに要求を出すため、プッシュの重複が減少します。**事前に ID を送信することが、根本的な解決策となります。** [gossipsub v1.4](https://github.com/libp2p/specs/pull/654) のドラフトでは、ID と長さを運ぶ `PREAMBLE` や、メッセージが輸送中であることを他のピアに伝える `IMRECEIVING` を用いることでこれに対処しています。これは Plus や PushPull と組み合わせることが可能です。また、このドラフトでは、ピアが ID をアナウンスした後に処理を停止（ストール）させるケースを防ぐため、時間制限も設けています。ただし、到着したメッセージがアナウンスされた ID と一致しない場合の挙動については明記されていません。我々は、これをプロトコル違反として扱うことを提案しています。この方向性の変更に関する詳細は現在策定および評価が進められています。

### なぜ大きなメッセージをセグメントに分割しないのか？

それが**高パフォーマンスを実現するための本質的なアプローチです**。Plus や PushPull を使用する場合でも、ノードはメッセージ全体を受信してからでなければ転送できないため、ホップごとに完全な転送時間が加算されます。セグメント化を行えば、他の部分がまだ到着している最中でもノードは最初のセグメントを転送でき、異なるピアから異なる部分を受信することが可能になります。

しかし、これはより大規模な変更を伴うため、**次のフォークには大きすぎるという見方が多く存在します**。そのため、我々はよりシンプルな一時的な解決策として Plus と PushPull を提案しています。なぜ大規模な変更になるかというと、**セグメント検証可能でなければならないため**です。ノードは自身が検証した部分のみを転送すべきであるため、各セグメントを単独で検証できる必要があります。後述の EIP では、入札またはブロックがそのためのセグメントに対してコミットを行うことで実現していますが、これはコンセンサスオブジェクトを変更するためフォークを必要とします。

**[SEACAST](https://ethresear.ch/t/seacast-fast-lean-broadcast-for-ethereum-with-an-executable-spec-and-a-formal-model/26167) はすでにこの課題を解決しており**、[実行可能な仕様](https://github.com/cskiraly/seacast-spec)が用意されています。[以前の投稿](https://ethresear.ch/t/wen-fast-payload-broadcast-segment-code-push-pull-and-everything-in-between/25913)では、セグメントの導入に関する論拠が示されています。また、ポスト量子スロット全体を扱った別の 2 つの投稿として、SEACAST と Gossipsub / Gossipsub-Plus を比較した[Efficient networking for a post-quantum slot](https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514)や、ノードが受信しなければならないデータ量を算出した[Post-quantum blocks and payloads](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527)があります。

大きなメッセージをセグメント（これらは*チャンク（chunks）*と呼ばれます）に分割するための EIP も存在します：

-   **ペイロードに関しては、** [EIP-8411](https://eips.ethereum.org/EIPS/eip-8411) が存在し、[我々が提案するその更新案](https://github.com/ethereum/EIPs/pull/12674)があります。[Pre-seeded Encrypted Execution Payloads](https://github.com/ethereum/EIPs/pull/12706) は EIP-8411 を基盤としており、ビルダーが公開前にペイロードを暗号化して送信し、公開時には 32 バイトの鍵のみを渡す仕組みにすることで、ペイロードの拡散により多くの時間を確保できるようにします。
-   **ビーコンブロックに関しては、** [Fast Beacon Block Broadcast](https://github.com/ethereum/EIPs/pull/12890) が存在します。[Bitmap-Based Chunk Broadcast](https://github.com/ethereum/EIPs/pull/13020) はこれを基盤としており、ノード同士がどのチャンクを保持しているかを伝え合えるようにします。

### これは Waggle とどのように関係していますか？

[Waggle](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/broadcast/waggle.md) は、新しいブロードキャストプロトコルを構築するためのメッセージングレイヤーです。何をプッシュし、アナウンスし、要求するか、そしてピアをどのようにスコアリングするかは、その上のレイヤーであるプロトコル側に委ねられています。Plus と PushPull はまさにこれらの選択を扱うものであるため、**Waggle と競合するものではありません**。クライアントがすでに Gossipsub を実行している一方で、Waggle はすべてのクライアントが最初に追加しなければならない新しいレイヤーであるため、我々は Gossipsub を対象としてこれらを実装しました。

**同様のアイデアは Waggle 上でも機能します。** SEACAST はこれらとセグメントを組み合わせており、[ペイロード](https://notes.ethereum.org/@cskiraly/eip-8411-wildcomb)および[集約証明](https://notes.ethereum.org/@cskiraly/woof-protocol-variants)を対象として Waggle 上でのシミュレーションを行っています。上記の EIP のうち、[EIP-8411 に対する我々の更新案](https://github.com/ethereum/EIPs/pull/12674)、[Pre-seeded Encrypted Execution Payloads](https://github.com/ethereum/EIPs/pull/12706)、および [Bitmap-Based Chunk Broadcast](https://github.com/ethereum/EIPs/pull/13020) は Waggle を使用しています。

*1 投稿 - 1 参加者*

[トピックの全文を読む](https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull/26582)
