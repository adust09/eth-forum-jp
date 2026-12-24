---
title: 耐量子ブロックとペイロード：どのくらい巨大になり得るか、ホームノードは追いつけるか？
original_title: >-
  Post-quantum blocks and payloads: how large can they get, and can home nodes
  keep up?
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527
author: cskiraly
date: '2026-12-23'
category: Networking
tags:
  - networking
  - post-quantum
  - consensus
  - scaling
  - layer2
  - eip
  - validators
topic_id: '26527'
translated_at: '2026-12-24'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Post-quantum blocks and payloads: how large can they get, and can home nodes keep up?](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527) — cskiraly (2026-12-23)

Author: [@cskiraly](https://ethresear.ch/u/cskiraly)

コンセンサス用に予定されているポスト量子署名 (Post-Quantum Signature) は、BLS署名 (BLS signatures)の約24倍の大きさがあり、無料では集約されません。ポスト量子コンセンサスの設計はこれに対処する方法が異なるため、ノードに要求するデータ量も大きく異なります。本稿では、1スロットあたりノードが受信しなければならないバイト数という一つの指標でこれらを比較します。次に、Izar向けに予定されている設計である PQ-Orbit におけるワーストケースを見ていきます。

完全な計算については、[*What a node must receive in a post-quantum slot*](https://notes.ethereum.org/@cskiraly/pq-slot-bytes) を参照してください。

**TL;DR**

-   **PQ-Orbitは通常のスロットを軽量に保つ。** ノードが1スロットあたりに受信しなければならないデータ量は約 2.7 MB であり、PQ-Gasperの 9.5 MB や、PQデカップルドコンセンサスの少なくとも 19 MB と比較して少なくなっています。
-   **ワーストケースはその3倍以上になる。** スロットの取りこぼしが発生すると[[glossary/Beacon-Block|ビーコンブロック]]が肥大化し、ペイロードは意図的に満杯にすることが可能です。両方が重なると、ノードは約 9 MB を受信する必要があります。
-   **現在の[[glossary/gossipsub|ゴシップサブ]]の下では、最も低速なホームノードはそれよりはるか以前に遅れをとる。** 通常の PQ-Orbit スロットのシミュレーションでは、こうしたノード100台のうち、第2スロット以降に時間通りブロックを受信できたのは最大26台でした。
-   **ブロックとペイロードをチャンクに分割して送信することで、これが緩和される。** いくつかの [[glossary/EIP|EIP (Ethereum 改善提案)]] がこれを扱っており、最後にそれらをリストアップしています。

## ノードが受信しなければならないデータ量

ノードの役割によってどのトピックを追跡するか決まり、ノードはそれらのトピック上のすべてのメッセージのコピーを少なくとも1つ受信する必要があります。私はこの合計を**受信フロア (receive floor)** と呼びます。ノードは重複、アナウンス、リクエストも受信するため、実際のトラフィックはそれよりも数倍多くなります。

[![Stacked bars of the receive floor by traffic type for a node that samples 8 columns. Today 1.3 MB, PQ-Gasper 9.5 MB, EIP-8453 19.0 MB, PQ-Orbit 2.7 MB.](https://ethresear.ch/uploads/default/optimized/3X/e/a/eafe3ae75a0b39cce4c3eabb8a5f9a12f768b91c_2_690x266.png)](https://ethresear.ch/uploads/default/original/3X/e/a/eafe3ae75a0b39cce4c3eabb8a5f9a12f768b91c.png "Stacked bars of the receive floor by traffic type for a node that samples 8 columns. Today 1.3 MB, PQ-Gasper 9.5 MB, EIP-8453 19.0 MB, PQ-Orbit 2.7 MB.")

*図1. 8つのデータカラムをサンプリングし、[[glossary/mainnet|メインネット]]のバリデータ数を持つノードの受信フロア。ポスト量子設計では、200Mのガス制限における中央値のペイロードを運ぶ。EIP-8453のバーは、ファイナリティ集約がノードに到達しないことを仮定している。*

## 各投票は誰が受信するのか？

設計間の違いの大部分は、投票とその集約、およびそれらを誰が受信するかから生じています。

**PQ-Gasper** ([EIP-8530](https://eips.ethereum.org/EIPS/eip-8530)) は、32スロットごとに各バリデータにつき1つの投票を維持します。各委員会には[[glossary/Aggregator|アグリゲーター]]があり、投票を収集して署名に対する1つの証明を作成します。単一の投票を必要とするのはアグリゲーターだけですが、他のノードもそれらを受信します。バリデータを持たないノードであっても、すべてのノードが16個の投票サブネットのいずれかを維持し、その上のすべての投票を受信します。これにより、投票者はアグリゲーターの場所を知らなくても彼らに到達できます。また、すべてのノードが全委員会の集約も受信します。ここでは委員会ごとに1つの集約をカウントしています。各委員会の4人のアグリゲーター全員が送信する場合、フロアは 9.5 MB から 22 MB に上昇します。

**PQデカップルドコンセンサス** ([EIP-8453](https://github.com/ethereum/EIPs/pull/12566)、オープンなプルリクエスト) は、ヘッド投票とファイナリティ投票を分離します。すべてのバリデータは、32スロットごとではなく8スロットごとにファイナリティ投票を行います。これにより、ノードのサブネット上の投票数が4倍になり、それがフロアの大部分を占めることになります。仕様書では、ファイナリティ集約がどこを伝搬するのかについては言及されていません。

**PQ-Orbit** ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)) は何も集約しません。1エポックあたり最大8,192のバリデータ（各スロット256）にのみ投票を許可します。投票サブネットは1つであり、すべてのノードがそれを追跡するため、すべてのノードがすべての投票を受信します。後続のブロックが再び署名を運ぶため、投票を逃したノードでもブロックを確認できます。投票者セットが埋まると、それ以上バリデータを追加しても投票は増えません。

PQ-Orbitのフロアが低いのは、投票するバリデータが少ないためです。同じ8,192人の投票者の場合、PQ-Gasperでは1スロットあたり約 2.4 MB が必要になります。

## PQ-Orbitにおけるワーストケースを引き起こす要因

投票数が少なくなると、1つのスロットが運べるデータ量を決定するのはビーコンブロックと[[glossary/Execution-Payload|実行ペイロード]]になります。

**スロットの取りこぼし後にブロックが成長する。** 取り逃がしたスロットの投票は、次のブロックでまとめて処理されます。そのブロックは、4スロット分に相当する最大1,024個の署名を運ぶことができます。その結果、重量は 0.59 MB ではなく 2.33 MB になります。

**誰かがペイロードを埋めると、ペイロードが成長する。** 200Mガス制限での通常のペイロードは約 1.1 MB です。圧縮で縮小できない最大のペイロードは約 5.6 MB と見積もっています。コールデータが詰まったトランザクションはそのバイト数に対してベースプライスを支払い、その価格には追加の料金なしでコードを実行する余裕が残されています。コードはストレージを読み取ることができ、読み取られたすべてのキーはブロックアクセスリスト ([EIP-7928](https://eips.ethereum.org/EIPS/eip-7928)) に入り、ペイロードと一緒に伝搬します。これは、グラムステルダム (Glamsterdam) 向けに予定されているガスルールから私が独自に導き出したものです。ポスト量子トランザクションを必要としないため、他の設計でも同様の問題に直面します。

[![Left: PQ-Orbit's floor is 2.7 MB in a usual slot, 4.4 MB with the largest block, 7.2 MB with the largest payload and 9.0 MB with both. Right: how many of 100 home nodes had a message in time under gossipsub, Gossipsub-Plus and SEACAST, for a 0.59 MB block and payloads of 1.05, 1.68 and 5.58 MB.](https://ethresear.ch/uploads/default/optimized/3X/b/9/b9afc186f7690bb256246a3dcffe194cc501f1d1_2_690x269.png)](https://ethresear.ch/uploads/default/original/3X/b/9/b9afc186f7690bb256246a3dcffe194cc501f1d1.png "Left: PQ-Orbit's floor is 2.7 MB in a usual slot, 4.4 MB with the largest block, 7.2 MB with the largest payload and 9.0 MB with both. Right: how many of 100 home nodes had a message in time under gossipsub, Gossipsub-Plus and SEACAST, for a 0.59 MB block and payloads of 1.05, 1.68 and 5.58 MB.")

*図2. 左：通常のスロットおよびワーストケースにおけるPQ-Orbitの受信フロア。右：公開されたシミュレーションにおいて、50/25 Mbpsの回線を持つホームノードのうち、第2スロット以降に時間通りメッセージを受信できたものの数。すべての実行でステーキングオペレーターがブロックを公開し、ブロックは1スロット分の署名を運んだ。Gossipsub-Plusは12秒時点で遅延した投票をドロップした。*

## サイズが問題になるのはいつか？

12秒のスロットにおける 9 MB は、重複を除いた各メッセージの1コピーあたり平均 6 Mbps に相当します。期限はさらに厳しくなります。ブロックは3秒時点での投票の前に到着する必要があり、ペイロードはそのリリースから数秒以内に到着しなければなりません。

[*Efficient networking for a post-quantum slot*](https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514) では、肥大化するメッセージがどのようにこれらの期限を満たすかをシミュレーションしました。図2の右側は、[完全なレポート](https://notes.ethereum.org/@cskiraly/pq-slot-over-seacast) から取得したPQ-Orbitの結果を示しています。

-   **通常のゴシップサブ** は、すでに通常のスロットで遅れをとっています。
-   **Gossipsub-Plus** は、ノードがメッセージを要求およびアナウンスする方法を変更する一時的な対策であり、通常のスロットを処理できます。しかし、5.6 MBのペイロードについては、第2スロット以降に最も低速なホームノードのいずれに対しても時間通りに届けることができませんでした。
-   **SEACAST** は符号化されたチャンクを送信するため、これらの実行においてすべてのメッセージをすべてのノードに時間通りに届けました。

**パブリッシャーが低速な場合、事態はさらに困難になる。** ゴシップサブはメッセージ全体を約8個のピアに送信します。シミュレーションのように 25 Mbps のアップリンクが8つのコピーを並行して提供する場合、約 1.2 MB までしか3秒以内に完了しません。これはPQ-Orbitの最大ブロックの半分であり、それまでは他のどのノードもそれを転送できません。シミュレーションでは、そのような回線から公開された 1.68 MB のペイロードは、ゴシップサブまたはGossipsub-Plusの下ではどのノードにも時間通りに到達せず、SEACASTの下ではすべてのノードに到達しました。

チャンクを使用することで、この制限が緩和されます。パブリッシャーは異なるチャンクを異なるピアに送信し、各ノードは確認が完了次第すぐにチャンクを転送します。

また、ノードは投票やパブリックトランザクションなど、これらのバイトの一部をすでに保持しています。[*Rebuilding Ethereum blocks and payloads from data the network already holds*](https://ethresear.ch/t/rebuilding-ethereum-blocks-and-payloads-from-data-the-network-already-holds/26525) では、それらへの参照を送信することについて検討しています。これは通常のスロットでは役立ちますが、誰も見たことのないペイロードは依然として完全に伝送される必要があります。

## これに対処するEIP

大型メッセージの種類ごとに提案が存在します。それらのほとんどはまだオープンなプルリクエストまたはドラフトの段階です。

**ビーコンブロック**

-   [EIP-8554, *Fast Beacon Block Broadcast*](https://github.com/ethereum/EIPs/pull/12890) (オープンなプルリクエスト) は、ブロックをノードが1つずつ検証できるチャンクに分割します。シミュレーションでは、すべてのスロットにおいて、99%のノードがホームプロポーザーから 1.16 MB のブロックを3秒以内に受信しました。
-   [*Bitmap-Based Chunk Broadcast*](https://github.com/ethereum/EIPs/pull/13020) (オープンなプルリクエスト) はEIP-8554を基に構築されています。ノード同士で保持しているチャンクを伝え合い、制限された数だけをプッシュし、残りを要求します。シミュレーションでは、これによりPQ-Orbitの最大ブロックが、ホームプロポーザーからの場合も含めて、すべてのスロットで3秒以内に99%のノードに届けられました。

**実行ペイロード**

-   [EIP-8411, *Fast Execution Payload Broadcast*](https://eips.ethereum.org/EIPS/eip-8411) (ドラフト) はペイロードに対しても同様のことを行います。[オープンなアップデート](https://github.com/ethereum/EIPs/pull/12674) では、リード・ソロモン符号とSEACASTのチャンク拡散方法が追加されています。
-   [EIP-8513, *Pre-seeded Encrypted Execution Payloads*](https://github.com/ethereum/EIPs/pull/12706) (オープンなプルリクエスト) は、公開前にペイロードを暗号化して送信し、公開時には鍵とマークル証明のみが伝送されるようにします。
-   [EIP-8288, *In-mempool signature and proof aggregation*](https://eips.ethereum.org/EIPS/eip-8288) (ドラフト) は、トランザクションのポスト量子署名をペイロードの外に保持します。これにより、そのようなトランザクションを含むペイロードが小さくなりますが、最大ペイロード自体が小さくなるわけではありません。

**データカラム**

-   [EIP-8479, *Post-Quantum PeerDAS*](https://github.com/ethereum/EIPs/pull/12604) (オープンなプルリクエスト、Francesco Risitanoらによる) は、カラムのKZGコミットメントをマークルパスとSTARK証明に置き換えます。これは [EIP-8136](https://eips.ethereum.org/EIPS/eip-8136) (ラストコール) を基にしており、ピア同士が欠けているセルのみを交換できるようにします。私のノート [*PQ-PeerDAS over SEACAST*](https://notes.ethereum.org/@cskiraly/pq-das-over-seacast) では、それらのセルをブロードキャストする方法について検討しています。

**集約**

-   [EIP-8529, *Fast leanVM Proof Broadcast (WOOF)*](https://github.com/ethereum/EIPs/pull/12792) (オープンなプルリクエスト、Kamil SalakhievとDaniel Knopikによる) は、集約を行う設計の大規模な証明を拡散します。PQ-Orbitには集約がありません。[*SEACAST for WOOF*](https://notes.ethereum.org/@cskiraly/seacast-for-woof-sw-pull2) は、同じ問題に対する私の代替案です。

PQ-Orbitは通常のスロットを軽量に保つため、コンセンサス側で時間を稼ぐことができます。**ブロックの署名制限とペイロードのガス制限は依然としてワーストケースを決定づける要因であり**、どちらもブロードキャストの方法と合わせて選択されるべきだと私は考えています。

**引用元 (Cite as).** Csaba Kiraly, “Post-quantum blocks and payloads: how large can they get, and can home nodes keep up?”, ethresear.ch, 23 December 2026, [Post-quantum blocks and payloads: how large can they get, and can home nodes keep up?](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527). Data and code: [GitHub - cskiraly/eth-networking-studies: The code behind each published networking study, one tag of submodule pins per publication · GitHub](https://github.com/cskiraly/eth-networking-studies), tag `bytes-a-slot-6`.

BibTeX [(詳細はこちらをクリック)](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527/1)

*1件の投稿 - 1人の参加者*

[トピック全体を読む](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527)
