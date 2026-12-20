---
title: Ethereumのステートをライブ移行：午後のひとときで、推奨ハードウェアの半分を使って
original_title: >-
  Migrating Ethereum's state live, in an afternoon, on half the recommended
  hardware
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/migrating-ethereums-state-live-in-an-afternoon-on-half-the-recommended-hardware/26447
author: misilva73
date: '2026-12-16'
category: Execution Layer Research
tags:
  - execution-layer
  - consensus
  - scaling
  - state-management
  - research
  - protocol-design
topic_id: '26447'
translated_at: '2026-12-20'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Migrating Ethereum's state live, in an afternoon, on half the recommended hardware](https://ethresear.ch/t/migrating-ethereums-state-live-in-an-afternoon-on-half-the-recommended-hardware/26447) — misilva73 (2026-12-16)

*Co-authored with [@CPerezz](https://ethresear.ch/u/cperezz)*

Ethereumのマークルパトリシアトライ ([[glossary/Merkle-Patricia-Trie|MPT]]) を[[glossary/Unified-Binary-Tree|統合バイナリツリー (UBT)]]（Partitioned Binary Tree: PBT）に置き換える作業が進められています。[EIP-8297](https://eips.ethereum.org/EIPS/eip-8297)で説明されているこの新しい構造は、[[glossary/Zero-Knowledge-Proof|ゼロ知識証明]]のwitness（証人）サイズを縮小し、将来のアップグレードを容易にすることを目的としています。しかし、この変更にはステート移行が必要です。既存のアカウント、ストレージ、コードのすべてを新しいツリーに移動させなければなりません。

これに向けて、我々は[EIP-8347](https://eips.ethereum.org/EIPS/eip-8347)で規定されているオフライン移行を提案します。ノードがPBTツリーを構築している間も、チェーンはブロック生成を続け、MPTに対してそれらの検証を行います。ノードはこれらの変更を新しいツリーに適用し、ヘッド（先端）に追いつく必要があります。そして、新しいコミットメントが有効になるまで両方のツリーを維持します。ここに「オフライン」という概念の由来があります。ノードはMPTを通常通り使い続けながら、PBTをオフラインで維持するのです。

本レポートでは、2026年10月22日から30日まで稼働した[[glossary/devnet|開発ネットワーク (devnet)]]の分析を行います。このデネネットでは[[glossary/Glamsterdam|グラムステルダム]]仕様と[[glossary/mainnet|メインネット]]から派生したステートを使用しました。デネットには、Geth、Besu、Nethermind、Erigonの4つの[[glossary/Execution-Client|実行クライアント]]が含まれていました。我々は新しいツリーを準備する2つの方法をテストし、その後に長期間のデュアルツリー処理を行いました。結果と図表は、[こちらのリポジトリから再現可能](https://github.com/CPerezz/pbt-devnet-1-data/blob/main/report/README.md)です。

### TL;DR

-   PBTへの変換にかかった時間は**おおむね3〜6時間**であり、これには新しいステートをチェーンのヘッドまで更新する処理が含まれます。
-   ノードが両方のツリーを構築・維持する間も、チェーンはブロック生成を続けました。PBTフォーク有効化の前の時点で、ノードごとの中央値 `engine_newPayload` 応答時間は、`VALID` 応答に対して**34〜180 ms**でした。
-   クライアントは、**1,128個のサンプリングされたブロック高で一致するステート根（state roots）**を生成しました。9台すべてのノードがPBTフォークを正常に通過しました。

このリハーサルにより、**低リソースなノードや、平均的なメインネットよりもわずかに高いトランザクション負荷の下でも、メインネットでPBTへの移行が可能である**ことが示されました。**ハードニングとテスト作業**は残されていますが、チェーンを停止させることなくライブで移行を実行できることを示す**非常に肯定的な結果**です。

## オフライン移行の仕組みとは？

Partitioned Binary Tree (PBT) は、Ethereumのマークルパトリシアトライ（MPT）を、アカウント、ストレージ、およびチャンク化されたコードを含むバイナリツリーに置き換えるものです。このレイアウトは、witnessサイズと証明コストを削減することを目的としています。[EIP-8297](https://eips.ethereum.org/EIPS/eip-8297)はツリーについて記述しており、[EIP-8347](https://eips.ethereum.org/EIPS/eip-8347)は移行について記述しています。

移行は、MPTのコミットメントが既知である、ファイナライズされたアンカーブロックから始まります。その後、ノードは以下のステップを実行します。

1.  **PBTを準備する。** 元のアカウントおよびストレージのキー（または[[glossary/preimage|原像]]) を取得します。その後、ローカルステートを変換するか、提供されたスナップショットをインポートします。
2.  **結果を検証する。** PBTの内部一貫性をチェックし、アンカーのMPTコミットメントを再構築します。2番目のチェックによって、変換されたステートがノード自身のチェーンに接続されます。PBTルートを再計算して提供された値と一致させるだけでは、内部一貫性の確認にしかなりません。
3.  **追いつく（Catch up）。** ノードがMPTを用いてライブブロックの処理を続ける間、アンカー以降のブロックアクセスリスト ([[glossary/Runtime-block-level-access-lists|BAL]]) を新しいツリーに適用します。
4.  **両方のツリーを維持する。** PBTがヘッドに到達したら、両方のツリーを更新し、クライアント間でシャドウPBTルートを比較します。フォークまでの間、ブロック検証には引き続きMPTが使用されます。
5.  **PBTを有効化する。** フォーク時にカノニカルなコミットメントを切り替えます。ノードが有効化を跨いだ[[glossary/slot-0-reorg|リorg]]を処理できるようにするため、ファイナライズされるまでMPTを保持します。

[![Live processing alongside PBT preparation and activation](https://ethresear.ch/uploads/default/optimized/3X/2/2/22375c0de062239afd84f800923d979b3ce65e6f_2_690x260.png)](https://ethresear.ch/uploads/default/original/3X/2/2/22375c0de062239afd84f800923d979b3ce65e6f.png "Live processing alongside PBT preparation and activation")

## デネットはどのように構築されたか？

この[実験](https://github.com/ethpandaops/glamsterdam-devnets/blob/ffa525d66772c9e80dfa44b664a7d29da9d828b3/md/pbt-1-experiment.md)では、チェーンを稼働させた状態のまま、PBTの準備、キャッチアップ、ルート合意、およびアクティベーションをテストしました。Gethノードが3台、Nethermind、Besu、Erigonの各ノードが2台ずつ参加しました。すべてのノードがLighthouseを実行し、1ノードあたり256バリデータ、合計2,304バリデータが参加しました。

すべてのホストは、16 vCPUとXeon Gold 6548Nを搭載した同一のDigitalOcean製マシンでした。それぞれ約125.8 GiBのRAMと2.31 TiBのext4ディスクを搭載していました。各ELコンテナは、**8つのCPU**と**16または32 GiB**のメモリに制限されていました。[デプロイ設定](https://github.com/ethpandaops/glamsterdam-devnets/tree/ffa525d66772c9e80dfa44b664a7d29da9d828b3/ansible/inventories/pbt-1)とアーカイブされたコンテナレコードにこれらの設定が記載されています。

リハーサルでは、スナップショットのインポートは同じアンカーブロックである **N = 24,453,558** から開始されました。自己変換（Self-conversions）には、各ノードですでに利用可能なより新しいステートを使用しました。これにより、新しいツリーがヘッドに到達するまでにリプレイしなければならないブロック数が変わります。

| ノード | 初期ELメモリ制限 | 準備経路 | リハーサル中の変更 |
| --- | --- | --- | --- |
| geth-1 | 16 GiB | Nでのインポート | フォーク後のリカバリビルドおよびメモリ制限の引き上げ |
| geth-2 | 32 GiB | Nでのインポート | 再ビルドされた起動パスおよび有効化後のメモリ制限引き上げ |
| geth-3 | 16 GiB | 24,503,830での自己変換 | フォーク後のリカバリビルドおよびメモリ制限の引き上げ |
| nethermind-1 | 16 GiB | Nでのインポートと24,534,182での自己変換 | インポートのリトライおよびその後のビルド変更 |
| nethermind-2 | 32 GiB | Nでのインポート | その後のビルド変更 |
| besu-1 | 16 GiB | Nでのインポートと24,535,469での自己変換 | インポート失敗と自己変換前のdatadir復元 |
| besu-2 | 32 GiB | Nでのインポート | 古いビルドでの実行に続く再実行 |
| erigon-1 | 32 GiB | hex+bin | フォーク後のリカバリおよび不完全な準備履歴 |
| erigon-2 | 16 GiB | hex+bin | 試行の中断とフォーク後のリカバリ |

Erigonは `hex+bin` モードで実行され、両方のコミットメントを維持しました。ブロック処理とリソースの比較にはErigonも含めています。ただし、その準備履歴が不完全であるため、比較可能な変換時間を報告することはできません。

### ライブチェーンのワークロード

[ネットワーク構成](https://github.com/ethpandaops/glamsterdam-devnets/tree/ffa525d66772c9e80dfa44b664a7d29da9d828b3/network-configs/pbt-1/metadata)では、12秒スロットと200 Mgasの制限（ターゲットは100 Mgas）が使用されました。これは、今後予定されているグラムステルダムフォークのデフォルト設定です。

チェーンはブロック24,350,000までのメインネット履歴を引き継ぎました。そのステートは、この移行リハーサルが始まる前に、以前のグラムステルダムのベンチマーク用に肥大化（bloated）させられていました。したがって、この肥大化はリハーサル用に特別に作成された作業ではなく、引き継がれたテストステートです。

アンカーの直後、50,400ブロックにわたる重いI/Oウィンドウが発生しました。これが、スナップショットをインポートするノードがリプレイしなければならなかった範囲です。その後、コンセンサスジェネシスが続き、ノードが両方のツリーを維持しながら処理する必要がある2つの異なるウィンドウがありました。最初に平均的なメインネットの運用をターゲットにした通常の負荷が来り、その後にステートツリーに負荷をかけるXENスタイルの負荷が続きました。これはステートアクセスに関してメインネットで知られているストレステストケースです。

[![Chain eras and measured workload intensity](https://ethresear.ch/uploads/default/optimized/3X/4/0/40dff80b4a5f9b2ccfa6595aa221533c1eef0bd5_2_690x331.png)](https://ethresear.ch/uploads/default/original/3X/4/0/40dff80b4a5f9b2ccfa6595aa221533c1eef0bd5.png "Chain eras and measured workload intensity")

## PBT変換時間はアンカーとリプレイのワークロードに依存する

PBTの変換には主に2つのパートがあります。第一に、ノードがアンカーから新しいツリーを構築し、それが正しいことを検証します。これには自己変換またはスナップショットのインポートを用いることができます。我々はこれを**ビルド (build)** フェーズと呼びます。第二に、ノードがチェーンのヘッドに達するまで、新しいツリーにブロックアクセスリスト（BAL）を適用します。我々はこれを**リプレイ (replay)** フェーズと呼びます。以下のプロットは、各実行におけるビルド時間とリプレイ時間を示しています。

[![Build and replay times for PBT conversion runs](https://ethresear.ch/uploads/default/optimized/3X/e/0/e03e5ca3585780814fb26eefa0a89432032d9ad0_2_690x499.png)](https://ethresear.ch/uploads/default/original/3X/e/0/e03e5ca3585780814fb26eefa0a89432032d9ad0.png "Build and replay times for PBT conversion runs")

自己変換は、最初に予想されていたよりもはるかに優れたパフォーマンスを示しました。GethとBesuにおいて、自己変換にかかった総時間はインポート経路よりも短くなりました。リプレイはこの変動の大部分を説明します。Geth-1はアンカーブロックでインポートを行い、ストレージの負荷が高い合成範囲のリプレイに3.80時間を費やしました。一方、Geth-3はブロック24,503,830というはるかに遅い段階で開始し、ビルド作業はわずかに長かったものの、約3分で追いつきました。Besuも大まかなパターンは同様でしたが、Nethermindは異なりました。したがって、アンカーの古さとその間のワークロードは、ビルド速度単体よりも重要になる場合があります。

いくつかの完了した実行は、不成功に終わった試行の後に続いたものです。Nethermindはメモリ障害の後にリプレイを再開し、Besuの以前のインポートにはJavaヒープ枯渇が含まれていました。クライアントは稼働中に修正をデプロイする必要があり、それが最終的な変換成功につながりました。図3には、これらの成功した変換のみを示しています。

## 移行中のライブブロック処理

もう一つの重要な疑問は、移行の全過程においてチェーンがブロックを生成し続け、ノードがそれらを検証できるかという点です。これに答えるため、我々は正常な `engine_newPayload` 応答に対して、ELがコンセンサスクライアントに `VALID` を返すまでに要した時間を測定しました。

以下のプロットは、少なくとも50 Mgasを使用するブロックの中央値と95パーセンタイルを示しています。

[![Successful payload processing by node, conversion route and workload](https://ethresear.ch/uploads/default/optimized/3X/5/a/5a29d6703dd537d381784c2e11df78a0c7390cab_2_597x500.png)](https://ethresear.ch/uploads/default/original/3X/5/a/5a29d6703dd537d381784c2e11df78a0c7390cab.png "Successful payload processing by node, conversion route and workload")

PBTを構築し、より重いXEN負荷の下を含めて両方のツリーを維持している間も、チェーンはブロック生成を続け、ノードはそれらを検証し続けました。プロットされたすべてのノードとフェーズにわたって、中央値およびp95の処理時間はいずれも1秒未満に収まりました。

平均的なメインネット負荷のもとでは、デュアルツリー処理は概ね変換フェーズと同等であり、多くの場合それよりも高速でした。XEN負荷により、平均負荷時のデュアルツリー期間と比較してすべてのノードで処理時間が長くなりましたが、p95は600 ms未満に維持されました。ビルド、ワークロード、変換経路がそれぞれ異なるため、これらの傾向から2つのツリーを維持することのオーバーヘッドを切り分けることはできません。

詳細な結果は[サポートテーブル](https://github.com/CPerezz/pbt-devnet-1-data/blob/main/report/README.md#payload-processing-results)に記載されています。

## CPUとメモリの使用量

リソースはどうでしょうか？以下のプロットは、移行およびアクティベーション全体でのCPUおよびメモリの使用量を示しています。CPUはコア換算で測定されており、メモリはコンテナ制限に対する総使用量です。

[![Execution CPU and memory with phase boundaries and incidents](https://ethresear.ch/uploads/default/optimized/3X/7/9/7900cae420546cceae555d68152e06ac56f8fbd6_2_214x500.png)](https://ethresear.ch/uploads/default/original/3X/7/9/7900cae420546cceae555d68152e06ac56f8fbd6.png "Execution CPU and memory with phase boundaries and incidents")

変換およびキャッチアップの間、CPUが主要な制約になることはありませんでした。ノードは8コアの割り当てのうち、**平均して2.05〜3.85コア**を使用しました。需要はフェーズによって異なり、変換とリプレイが完了すると一般に低下しました。

メモリはより厳しいものでした。いくつかの実行ではコンテナ制限に達し、Nethermind-1は16 GiBの上限で稼働している最中にホスト側でのOOMキルの増加を記録しました。これは後にクライアントのリリースで修正されました。

Gethのトレースはアクティベーション後に変化します。3つのノードすべてが、最初の16または32 GiBの制限の下でOOMキルに見舞われました。リカバリの際、我々は新しいGethビルドをデプロイし、メモリ制限を64 GiBに引き上げました。これが、プロットされた上限およびメモリ使用量が初期制限を超えて上昇している理由です。このインシデントについては後述します。

## PBT変換に追加で必要なディスク容量

ノードには、新しいツリーおよび中間ファイルのための追加の空き容量が必要です。実行の直前に利用可能だった最後のデータディレクトリサイズを、移行中に観測された最大のサイズと比較します。以下のプロットは、このベースラインと増加分を示しており、変換の入力データは別の軸に示しています。

[![Datadir baseline and additional peak space through PBT conversion](https://ethresear.ch/uploads/default/optimized/3X/d/5/d560ae5ad779f14fd086dbe1e8c13d15ba32afd0_2_690x375.png)](https://ethresear.ch/uploads/default/original/3X/d/5/d560ae5ad779f14fd086dbe1e8c13d15ba32afd0.png "Datadir baseline and additional peak space through PBT conversion")

主要な実行全体で、データディレクトリは **196〜684 GiB** 増加しました。スナップショットのインポートでも、別途約 **163 GiB** の入力ストレージが使用されました。ここから得られる主な教訓は、オペレーターが移行のために既存のデータディレクトリを超えて数百GiBのヘッドルーム（余裕）を必要とするということです。

これらの値は観測されたピークであり、最小ハードウェア要件ではありません。一部の実行ではすでに以前のPBTが含まれていたか、入力ファイルが保持されており、また約30分のサンプリング間隔では短時間のスパイクを捉えきれない場合があります。

## ルート合意、アクティベーション、およびリカバリ

パフォーマンスと並行して、共有ブロックハッシュにおけるPBTルートの比較を行いました。歴史的リプレイおよびライブブロック全体で、**1,128個の異なる高さにわたる1,478個の比較サンプルにおいて、ルートの乖離は一切ありませんでした**。各サンプルには2〜9台のノードが含まれていました。参加状況はさまざまであり、監視のギャップがあるため、この結果をすべてのブロックにおけるすべてのクライアントに拡張することはできません。

9台すべてのノードが、10月29日 09:00 UTCにおける最初のPBTペイロードに対して `VALID` を返しました。その後、16 GiBのGethノード2台が約4分以内にOOMキルに見舞われ、少し遅れて32 GiBのノードも同様に見舞われました。リカバリでは変更されたビルドが使用され、最終的には3台すべてで64 GiBの制限が測定されました。BesuおよびNethermindの各ノードがフォーク後の成功したペイロードを7,278件処理したのに対し、Geth-2は994件でした。[インシデントレポート](https://github.com/ethpandaops/glamsterdam-devnets/blob/ffa525d66772c9e80dfa44b664a7d29da9d828b3/md/pbt-1-activation-incident-2026-10-29.md)には、Gethの起動およびErigonのコミットメントステップにおけるリカバリの問題が記載されています。

## 前提条件と制限事項

-   **これは1回限りのリハーサルです。** ビルドが変更され、オペレーターが試行を再起動し、一部のノードがステートを復元しました。これらの結果は、クライアントのランキングや最小ハードウェア要件を確立するものではありません。
-   **ワークロードはこのデネットに固有のものである。** 合成リプレイおよびXENストレステストは、通常のメインネットトラフィックとは異なるステートアクセスパターンを発生させます。個別の8コア/32 GiBメインネットベンチマークは除外されています。
-   **テレメトリが不完全である。** コンテナメトリクスが遅れて開始し、実行メトリクスには停止があり、モニターには約39時間のギャップがあります。BALはサンプリングされ、Nethermindの自己キャッチアップは推測によるものであり、Erigonの準備状況のドキュメントは不完全です。RPCヘッダーはアクティベーション前に終了しています。その後の処理にはXatuとログを使用しています。

## 分析の再現

チェーンは2026年10月30日 14:11:48 UTCにブロック24,558,379で終了し、その後もテレメトリの取得が続けられました。この分析は接続された実行チェーンに追従し、ノードおよびブロックハッシュごとの最初の成功した応答を採用しています。[コードと方法論](https://github.com/CPerezz/pbt-devnet-1-data/blob/main/report/README.md)には、選択基準、カバレッジ、およびフェーズの境界が文書化されています。コードはアーカイブから6つの図表および比較テーブルをすべて再生成します。

*1 post - 1 participant*

[Read full topic](https://ethresear.ch/t/migrating-ethereums-state-live-in-an-afternoon-on-half-the-recommended-hardware/26447)
