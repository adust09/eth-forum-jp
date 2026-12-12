---
title: 分散型バリデータミドルウェアとポスト量子署名
original_title: Distributed validator middlewares and post-quantum signatures
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/distributed-validator-middlewares-and-post-quantum-signatures/26391
author: OisinKyne
date: '2026-12-10'
category: Proof-of-Stake
tags:
  - proof-of-stake
  - consensus
  - staking
  - validators
  - cryptography
  - scaling
  - post-quantum
  - research
topic_id: '26391'
translated_at: '2026-12-12'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Distributed validator middlewares and post-quantum signatures](https://ethresear.ch/t/distributed-validator-middlewares-and-post-quantum-signatures/26391) — OisinKyne (2026-12-10)

# Distributed validator middlewares and post-quantum signatures

*Manu Nalepa、Han Jin、Dan Boneh、Ben Edgington、Kaloyan Tanev、ならびに Project Eleven および Ethereum Foundation チームの貢献、フィードバック、およびこの探索的リサーチのレビューに感謝します。*

4つのオペレーターが共同で標準的な [[glossary/leanXMSS|leanXMSS]] アテステーション署名を生成しながら、各[[glossary/Ethereum-validator|イーサリアムバリデータ]]（VC: Validator Client）は秘密のシェアを1つずつ保持します。私たちはこれを3-of-4のインプロセステストで稼働させています。この記事では、[[glossary/Liquid-Staking|分散型バリデータ]]（DV: Distributed Validator）の**ミドルウェア**をハッシュベース署名にどのように移行できるか、それを実現するためにVCや[[glossary/Engine-API|ビーコンAPI]]に何が求められるか、そして何が依然として困難であるかについて解説します。

## TL;DR

-   [PRAWNS](https://eprint.iacr.org/2026/2142) のハッシュ専用インスタンス化を用いた閾値署名により、未変更の検証者が受け入れる**標準的な leanXMSS 署名**が生成されるため、コンセンサス層を変更する必要はありません。
-   VCは鍵シェアとリーフ記録を保持します。ミドルウェア（私たちの場合は charon）は鍵シェアを一切保持しません。パブリックデータと、準備段階からコンセンサスまで保持する自身のVCのランダムネスシェアを組み合わせるだけであり、これらはクォーラムのシェアがなければ $\rho$ を形成できません。
-   VCの義務は、[2022年のセレクション修正](https://ethresear.ch/t/distributed-validator-middlewares-and-the-aggregation-duty/13044)の精神を受け継ぎ、3つの項目からなるクライアントコントラクトに収まります。
-   鍵生成が最も高コストな部分であり、測定されたリーフあたりのトラフィックから外挿すると、3年間の鍵に対してオペレーターあたり約 347 GB のトラフィックが必要です。

## 分散型バリデータの概要

通常、バリデータは1つのBLS鍵を持つ1台のマシン上で動作します。DVは、その鍵を（例えば4つの）独立したオペレーターが保持するシェアに分割し、その任意の閾値（3-of-4）が協調して署名を行います。各オペレーターは、自身のVCとコンセンサスクライアントの間にミドルウェア（charon、またはNethermindのRust製実装であるPluto）を実行します。ミドルウェアは署名対象について合意し、オペレーターたちの部分署名を1つの標準的な署名に統合します。

[![現在の分散型バリデータ：4つのオペレーター、それぞれが自身のクライアントとミドルウェアを持ち、1つの標準署名を生成する](https://ethresear.ch/uploads/default/optimized/3X/6/1/61a6e8aeef77c55e52c567d2a12c9c4d3395cce7_2_690x442.png)](https://ethresear.ch/uploads/default/original/3X/6/1/61a6e8aeef77c55e52c567d2a12c9c4d3395cce7.png "現在の分散型バリデータ：4つのオペレーター、それぞれが自身のクライアントとミドルウェアを持ち、1つの標準署名を生成する")

これにより、単一のマシンでは実現できないいくつかの特性がもたらされます。

-   単一のマシンや個人が秘密鍵全体を保有せず、1台のマシンが侵害されても単独で署名することはできません。
-   1つのオペレーターのマシンが故障したりオフラインになったりしても、バリデータは停止しません。
-   スラッシング防御が強化されます。オペレーターは自身のスラッシングデータベースを確認するだけでなく、クラスターが合意した内容にのみ署名します。
-   オペレーターごとに異なるクライアントやインフラを実行できるため、特定のクライアントのバグやホスティングの障害の影響は1つのシェアに限定されます。
-   ステーキングプールや機関は、信頼を1社ではなく複数のオペレーターに分散させることができます。

オペレーターは既存のVCとビーコンノードをそのまま使用できます。ミドルウェアは秘密鍵を保持しないためネットワークに対するリスクが低く、DVの機能がバリデータクライアントに直接組み込まれている場合よりも、柔軟に改善、競合、進化、置換を行うことができます。[[glossary/MPC|MPC（マルチパーティ計算）]]ステーキングは、[2019年](https://ethresear.ch/t/using-the-legendre-symbol-as-a-prf-for-the-proof-of-custody/5169)以前からイーサリアムの設計目標となっていました。

## 2022年の状況

BLSの部分署名は加算可能であるため、ミドルウェアはそれらを統合できました。唯一のギャップはアグリゲーター選択であり、VCは自身のシェアを用いてこれを計算していました。[その修正として、VCが自身の入力をAPIに渡すように変更され](https://ethresear.ch/t/distributed-validator-middlewares-and-the-aggregation-duty/13044)、これが `beacon_committee_selections`、`sync_committee_selections`、および `--distributed` フラグとなりました。今回も同じアプローチが通用します。

## ポスト量子署名で何が変わるか

leanXMSS はステートフルなハッシュベース署名です。鍵はワンタイム鍵（「リーフ」）の[[glossary/Merkle-proof|マークルツリー]]であり、各署名は1つのリーフにおけるハッシュチェーンを開示します。部分署名を足し合わせるような代数演算は存在せず、1つのリーフで2つのメッセージに署名すると、誰でも3つ目の署名を偽造できるようになります。

標準的なハッシュベース署名の閾値署名は、[ブラックボックスとして行うことはできません](https://eprint.iacr.org/2026/2194)。PRAWNS は、鍵生成時に困難な処理を行うことでこれを回避します。すべてのチェーン値が共同で計算され、閾値 PRF によって*マスク*された状態で公開されるため、署名は安価に行われます。署名は2つのステップで行われます。

1.  **ランダムネス:** オペレーターたちのシェアが結合して値 $\rho$ を形成し、これが署名のランダムマイザーを決定し、それを通じてどのチェーン位置のメッセージを開示するかを定めます。$\rho$ はメッセージが固定される前に存在してはなりません。
2.  **開示 (Opening):** 各オペレーターは、まさにそれらの位置に対する非マスク化のシェアを解放します。これらをパブリックキャッシュと組み合わせることで、標準的な署名が完成します。

## 現在と今後

|  | 現在の BLS DV | 今後の leanXMSS DV |
| --- | --- | --- |
| 各VCが保持するもの | BLS鍵シェア | leanXMSS鍵シェア |
| 部分署名の結合方法 | 署名の加算 | マスクされたハッシュチェーン値の開示 |
| 鍵生成 | DKG: 数秒、少量のトラフィック | ワンタイム鍵ごとのMPC: 数時間、数百GB |
| ステート | スラッシングデータベース | スラッシングデータベースに加え、各ワンタイム鍵が一度だけ署名するためリーフ記録が必要 |
| ミドルウェアの追加機能 | コンセンサスとアグリゲーション | 上記に加え、コンセンサス時のランダムネスシェア |
| ビーコンノードが見るもの | 標準的なBLS署名 | 標準的なleanXMSS署名 |

[![ポスト量子鍵で何が変わるか](https://ethresear.ch/uploads/default/optimized/3X/3/2/323fa606abee14871bb8108bc643b032cf14b9a2_2_662x500.png)](https://ethresear.ch/uploads/default/original/3X/3/2/323fa606abee14871bb8108bc643b032cf14b9a2.png "ポスト量子鍵で何が変わるか")

## 再び、ミドルウェアについて

[![準備、承認、公開：3ステップのアテステーション](https://ethresear.ch/uploads/default/optimized/3X/7/4/74d189daa56cbedbb89843349bf8ec9404154b52_2_400x500.png)](https://ethresear.ch/uploads/default/original/3X/7/4/74d189daa56cbedbb89843349bf8ec9404154b52.png "準備、承認、公開：3ステップのアテステーション")

アテステーションにおける、あるオペレーターの視点：

1.  **準備（1エポック前）:** VCはエポックから次エポックのアテステーションリーフを導出し（レイアウトは決定的です）、自身のランダムネスシェアを `POST /eth/v1/validator/distributed_validator_selections` に投稿します。
2.  **承認（スロット内）:** ミドルウェアは従来通りアテステーションデータについてコンセンサスを実行します。シェアは `COMMIT` メッセージに相乗りするため、コンセンサスがデューティをロックして初めて $\rho$ が利用可能になります。VCの通常の `attestation_data` レスポンスには、リーフ、$\rho$、および署名クォーラムを含む1つの追加ヘッダーが運ばれます。VCはステップ1ですでにリーフを導出しており、リーフが異なるヘッダーは拒否します。
3.  **公開:** VCはリーフと $\rho$ をチェックし、リーフと署名ルートを耐久ストレージに記録した上で、通常の `POST …/attestations` を通じて部分署名を提出します。ミドルウェアはこれらを結合、検証し、標準的な署名をブロードキャストします。

> **クライアントコントラクト:** DV対応VCは以下を行います：

> 1.  次エポックのランダムネスシェアを**準備**し、投稿する。
> 2.  **バインドと永続化:** 決定されたルートをそのリーフにバインドし、開示する前にリーフを記録する。
> 3.  既存のエンドポイントを通じて部分署名を**提出**する、あるいはリトライ時に別のクォーラムのためにそれを補完する。

> ビーコンノードが見る署名や、それを検証する検証者は標準的なままです。

実装者向けの完全なシーケンス：

[![DVにおけるleanXMSSアテステーションのオペレーター側からの視点](https://ethresear.ch/uploads/default/optimized/3X/0/c/0cca9e043b894435b98ce429ed23d38b0131abfd_2_600x500.png)](https://ethresear.ch/uploads/default/original/3X/0/c/0cca9e043b894435b98ce429ed23d38b0131abfd.png "DVにおけるleanXMSSアテステーションのオペレーター側からの視点")

## タイミング

[PQバリデータガイド](https://github.com/ethereum/consensus-specs/blob/pq/specs/_features/pq/validator.md)によると、アテステーションはスロット開始から3秒以内に提出し、アグリゲーターは4.8秒（最初の一団）から6.6秒（最後の一団）までの段階的なカットオフまで収集を行います。私たちはDVの経路を3秒の期限に合わせます。コンセンサスは通常スロットの初期（ラウンド1）に早期に決定され、その決定とともに $\rho$ が形成されます。コンセンサスにより遅いラウンドが必要な場合でも、アテステーションは最後のカットオフまでにより後ろの席のアグリゲーターに到達可能です。

| 種類 | 内容 |
| --- | --- |
| 測定値 | インプロセス署名: 3-of-4テストでは、コンセンサス、$\rho$、部分署名、結合署名を1つのプロセスで実行 |
| モデル化 | セレモニー転送（後述の課題を参照） |
| 計画 | 実際のVC、ビーコンノード、および欠落オペレーターを用いたdevnetへの組み込み。WANレイテンシーの測定はまだ未実施 |

## フォールトモデル

|  | v1 |
| --- | --- |
| フォールトドメイン | 各オペレーターの charon、VC、およびサイナーの組み合わせ |
| 1つの侵害されたシェア | 有効な leanXMSS 署名を生成することはできない |
| VRF出力（RANDAOリビール） | VRFシードがグループ間で共有されているため、任意の1オペレーターが計算可能 |
| 悪意あるまたは利用不可のオペレーター | デューティの欠落を引き起こす可能性がある |
| ビーコンノード | 未変更の検証者 |

各オペレーターは、1台または2台のマシン上で実行クライアント、コンセンサスクライアント、charon、およびVC（オプションでサイナー）を実行します。charonは鍵シェアを一切保持せず、VCがシェアとリーフ記録を保持します。[Validator Beatの用語](https://validatorbeat.com/methodology/)におけるステージ1のDVモデルです。当初、VCは現在のBLS DVsと同様に、クラスターが何を決定したかについて自身の charon を信頼します。より詳細な脅威モデルはドキュメントで追って公開予定です。

## 鍵とリーフのステート

-   **キーストア:** [ドラフトERC](https://github.com/ObolNetwork/ERCs/pull/1)は、1つのオペレーターのシェアのためのERC-8519キーストアスキームと、すべてのオペレーターで同一であるパブリックキャッシュファイルを追加します。
-   **リーフステート:** ERC-8519と同様に、キーストアはステートを保持しません。レイアウトのすべての領域は前進するのみであるため、VCの記録は各領域のウォーターマーク（最高到達点）に加え、その上の小さなウィンドウ内における最近の各リーフで署名されたルートとなります。これにより、同じルートによる同じリーフでの再試行（別のクォーラム向けの部分署名など）を許可し、それ以外のものは拒否します。この記録は、キーストア内ではなくスラッシング保護（EIP-3076）の隣に標準化したいと考えています。
-   **リカバリ（計画中）:** 記録が intact（無傷）であれば、VCは再開します。紛失した場合、VCはクラスターのクォーラムによって署名されたカーソルからカウンターを復元します。それができない場合、アテステーションのリーフはエポックによって固定されているため、アテステーションは2エポックの待機後に再開されます。

## 課題

**鍵生成:** ワンタイム鍵ごとのMPCです。3-of-4の場合、オペレーターあたりリーフごとに約 1.11 MB のトラフィックが測定されました。`dv-v1` レイアウトは約 312k のリーフを持つため、3年間の鍵に外挿するとオペレーターあたり約 347 GB となります。これは 1 Gbps の持続的通信速度でもアップロードだけで約46分に相当します。これはバックグラウンドで一度だけ実行され、どのマシンも鍵全体を保持することはありません。帯域幅だけが制限要因ではなく、実際のクラスラRTT（往復遅延）では、ラウンドトリップの回数がペースを決定づけます。

> 信頼できるディーラー（Trusted Dealer）が同じキーストアとキャッシュを生成することも可能です（例えば、既存のバリデータをDVに移行する所有者の場合など）。バリデータクライアント側には何も変更は必要ありません。トレードオフとして、ディーラーを実行した人物がバリデータの完全な秘密鍵を保持していたことになります。

[![回線ごとの3年間の鍵生成時間](https://ethresear.ch/uploads/default/optimized/3X/b/3/b3bb694e8954690d5e36881068b9ba91f03a1b95_2_690x289.png)](https://ethresear.ch/uploads/default/original/3X/b/3/b3bb694e8954690d5e36881068b9ba91f03a1b95.png "回線ごとの3年間の鍵生成時間")

*測定されたリーフあたりのコスト。3-of-4 `dv-v1` 鍵での予測値: 約312kリーフ、1.11 MB/リーフでオペレーターあたり約347 GB。*

-   **リーフステートとリカバリ**は、VC側でのインテグレーション作業（耐久性のある記録、およびデータ紛失時の定義された復旧パス）が必要です。
-   **閾値再試行**には、同じリーフとルートにおける、別クォーラム向け補足部分署名のハンドリング定義が必要です。
-   **トランスポート:** charon の通信はハイブリッドポスト量子鍵交換をネゴシエートし、記録されたトラフィックを保護しますが、ピア認証はまだポスト量子ではありません。

## セレクションからの教訓

セレクションエンドポイントでは、仕様化されていない部分が多くありました（VCが呼び出すタイミング、待機時間、タイムアウト時の挙動など）。クライアントごとに実装が異なり、問題の洗い出しに長い時間がかかりました。今回は、仕様においてスケジュール、エラー、再起動時の挙動を明確にし、テストを同梱する予定です。どちらも**計画されています**：

-   VC側のための `consensus-spec-tests` 形式の**テストベクター**。
-   ミドルウェアをエミュレートし、エポックバッチ、再起動、データディレクトリの消去、不良な $\rho$ を通してVCを駆動する**適合性ハーネス (Conformance Harness)**。

## ステータスと要求事項

-   3-of-4は単一障害耐性のターゲットです。2-of-3はテスト用であり、5-of-7はまだサポートされていません。
-   [Goミドルウェアのブランチ](https://github.com/ObolNetwork/charon/tree/oisin/pqdv)では、libp2pを介したディーラーレスの鍵生成が実行されており、アテステータのパスは3-of-4のインプロセステストでエンドツーエンドで署名を行っています。ブロックとペイロードエンベロープ、PTC投票、プロポーザーの好み、およびアグリゲーションはそれぞれレイアウト内に独自のリーフ領域を持ち、それらの署名パスが次に続きます。その背後にある閾値 leanXMSS ライブラリである [tlxmss](https://github.com/ObolNetwork/tlxmss) は、実験的なオープンソースのリサーチ実装です。本番運用に向けては、Project Elevenの近日公開予定の [Strongpoint MPC](https://research.projecteleven.com/articles/introducing-strongpoint-mpc) も探索中です。詳細な文章は [pqdv](https://github.com/ObolNetwork/pqdv) にあります。
-   **ビーコンAPIメンテナーへ:** セレクションヘッダーは、エポックワイドなデューティ呼び出しではなく、`attestation_data` のようなスロットごとのデューティデータレスポンスに相乗りします。そのスロットでアテストするバリデータあたり約123 Bが必要です。ノードのバリデータはスロットに均等に分散しないため、ビジーなスロットに合わせてサイジングします。4 KiBの予算があれば、ノードあたり約700バリデータ（2,048 ETH換算で約140万 ETH）に対して99%のスロットをカバーでき、8 KiBであれば約1,550バリデータ（約320万 ETH）までカバーできます。私たちの見解では、データがデューティデータと一緒に正確に到着するため、追加のエンドポイントや呼び出しを作るよりもスリムでシンプルです。これは許容可能でしょうか（CLサーバーは実装すら不要です）、またどの程度のバイト予算になりますか？
-   **VCチームへ:** この計画についてのフィードバック、およびDVTがオプションとしてすべてのクライアントによって今すぐ簡単に置換・採用可能であることの重要性、そして完全なテストハーネスを共有した際の重要性についての見解をお聞かせください。
-   **Devnets:** pq-devnet-3（単一レイヤー鍵を持つもの）が稼働し次第、スロットをリクエストする予定です。

お読みいただきありがとうございます。

## 参考文献

-   Boneh, Bünz, Justin D., Litchev, Nazirkhanova. [*PRAWNS: Threshold Hash-Based Signatures from Threshold PRFs*](https://eprint.iacr.org/2026/2142). IACR ePrint 2026/2142.
-   Kondi, Kumar. [*A Black-Box Impossibility Result for Threshold Signing Standard Hash-Based Signatures*](https://eprint.iacr.org/2026/2194). IACR ePrint 2026/2194.
-   [Distributed validator middlewares and the aggregation duty](https://ethresear.ch/t/distributed-validator-middlewares-and-the-aggregation-duty/13044) (2022).
-   [PQ validator guide](https://github.com/ethereum/consensus-specs/blob/pq/specs/_features/pq/validator.md), consensus-specs `pq` branch.
-   [Validator Beat methodology](https://validatorbeat.com/methodology/).
-   [Threshold post-quantum validator keystore, draft ERC](https://github.com/ObolNetwork/ERCs/pull/1).

*3件の投稿 - 2人の参加者*

[トピック全文を読む](https://ethresear.ch/t/distributed-validator-middlewares-and-post-quantum-signatures/26391)
