---
title: 同期委員会以降のライトクライアント：PQ Orbitのコア投票を直接検証する
original_title: 'Light clients after the sync committee: verifying PQ Orbit core votes directly'
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/light-clients-after-the-sync-committee-verifying-pq-orbit-core-votes-directly/26515
author: stkux
date: '2026-12-22'
category: Proof-of-Stake
tags:
  - proof-of-stake
  - consensus
  - post-quantum
  - light-client-protocol
  - eip
  - validators
  - staking
  - cryptography
topic_id: '26515'
translated_at: '2026-12-23'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Light clients after the sync committee: verifying PQ Orbit core votes directly](https://ethresear.ch/t/light-clients-after-the-sync-committee-verifying-pq-orbit-core-votes-directly/26515) — stkux (2026-12-22)

*Simon Jentzsch and Steffen Kux, corpus.core*

**TL;DR**

-   PQ Orbit (EIP-8558) は[[glossary/Sync-Committee|同期委員会]]を廃止し、それに伴い今日の[[glossary/Light-Client-Protocol|ライトクライアントプロトコル]]の基盤が失われます。代替手段はまだ定義されていません。
-   本稿では、ライトクライアントがコアの[[glossary/Attestation|アテステーション（証明）]]を直接検証することを提案します。現在のコアを保持するクライアントは、単一スロットの投票からヘッドを確認し、1つの[[glossary/Merkle-proof|マークル証明]]と差分を用いて次のコアへ移行します。
-   コンセンサスへのコストは、アテステーションセットごとに1つの `core_root`（追加のステートフィールド）のみです。バリデータには新しい義務や新しい鍵は追加されません。
-   この設計はEIP-8566で仕様化されています。確認ルール、実行バインディング、そしてファイナリティステートメントについてのフィードバックを募集しています。

## 問題点

今日のビーコンデータを検証するライトクライアント、ブリッジ、ウォレットは、512個のBLS署名を1つに集約した同期委員会に依存しています。[[glossary/eXtended-Merkle-Signature-Scheme|拡張マークル署名スキーム (XMSS)]]署名には、これに匹敵するネイティブな[[glossary/signature-aggregation|署名集約]]が存在せず、PQ Orbitは証明ベースの集約を意図的に回避しています。したがって、[EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)はこの委員会を廃止し、ポスト量子ロードマップではその代替手段が「未定義」とされています。

代替手段がない場合、ライトクライアントはハードフォークで停止するか、信頼されたRPCにフォールバックすることになります。[[glossary/Execution-Chain-Proofs|実行チェーン証明]]はこのギャップを埋めるものではありません。なぜなら、それらはペイロードが有効であることを示すものであり、そのブロックが[[glossary/mainnet|カノニカル]]であることまで示すわけではないからです。

## 構築

PQ Orbitの下では、すべてのコア投票は、すでにビーコンノードが確認している個別のXMSS署名です。ライトクライアントはこれらの投票をそのまま利用します。

**クライアントが保持するステート。** 現在のエポック $e$ のコア $C_e$：そのメンバー（現在の[[glossary/consensus-specs|コンセンサス仕様]]のパラメータでは7,168名）の公開鍵と有効ステーク $w(v)$。

**ヘッドの確認。** $C_{e,s} \subset C_e$ をスロット $s$ で任務にあたるコアメンバーとします。クライアントは委員会シャッフルからこのセットを自ら再計算します。同じヘッドに対して有効な署名を持つメンバーのセット $V \subseteq C_{e,s}$ が与えられたとき、クライアントは次を満たす場合にそのヘッドを受け入れます。

$$\sum_{v \in V} w(v) \;\ge\; \frac{2}{3} \sum_{v \in C_{e,s}} w(v)$$

**コアの引き渡し。** エポック $e$ のステートには、すでに $e+1$ のアテステーションセットが含まれています。確認されたステートから、クライアントには $e+1$ の `core_root` への1つのマークル証明と、離脱および参加したメンバーの差分（delta）が必要です。クライアントは差分を適用し、結果をルートに対して照合します。

**エポック証明（オプション）。** 簡潔な証明（[[glossary/succinct-proofs|簡潔な証明]]）により、固定された起点からの正当化（[[glossary/justification|正当化]]）とファイナリティを確立できます。EIP-8566では、ステートメントとそのパブリック入力のみが定義されています。証明システムレジストリは空の状態で始まります。

ヘッドの確認とコアの更新は必須のパスです。これらはノードがすでに保持しているデータを再パッケージ化しているだけであるため、[[glossary/prover|プルーバー]]なしでどのプロバイダーでも提供できます。

## 確認がもたらすもの、もたらさないもの

ヘッドの確認はファイナリティではありません。それは1つのスロットにおける任務中の重みに関するステートメントであり、コアの総重みのほんの一部に過ぎません。このようにして確認されたステートに対して認証されたコアの引き渡しは、同じ仮定を引き継ぎます。ファイナリティを必要とするクライアントには、エポック証明、またはターゲット投票の同等な検証が必要です。

特にこの部分について、議論や異議が寄せられることを期待しています。

## 議論中の課題

1.  **確認ルール。** クライアントによってシャッフルが再計算される、1つのスロットの任務中コア重みの3分の2という条件よりも低コストで、同等の保証を提供する検証方法はありますか？
2.  **実行バインディング。** 確認された実行ブロックは入札の `parent_block_hash` であるため、ヘッドより1スロット遅れます。EIP-7732の下で、[[glossary/Payload-Timeliness-Committee|PTC]]投票なしで現在スロットのペイロードを確認する安全な方法はありますか？
3.  **エポック証明ステートメントにおける残高。** ターゲット投票は、コミットされた残高とライブの残高のどちらでカウントされるべきですか？ ライトクライアントには、両者の間にどれだけの許容誤差（許容範囲）が必要ですか？

## 仕様と実装

-   EIP-8566 ドラフト: [ethereum/EIPs#13007](https://github.com/ethereum/EIPs/pull/13007)
-   EIP-8558 用の `core_root`: [consensus-specs#6054](https://github.com/ethereum/consensus-specs/pull/6054)
-   pyspec テスト付き実行可能仕様: [consensus-specs#6055](https://github.com/ethereum/consensus-specs/pull/6055)
-   ビーコンAPIエンドポイント: [beacon-APIs#701](https://github.com/ethereum/beacon-APIs/pull/701)
-   EIPプロセスの議論: Ethereum Magicians
-   非技術者向けの紹介: [Light clients after Izar](https://www.corpuscore.tech/blog/light-clients-after-izar)

まずはColibriにプロバイダーと検証者を実装する予定です。データフォーマットは、Helios、Nimbusのライトクライアント、およびその他のクライアントで利用できるように設計されています。ポスト量子フォークに向けたライトクライアントの開発に取り組んでいる方がいらっしゃいましたら、ぜひ連携させてください。

*1 post - 1 participant*

[Read full topic](https://ethresear.ch/t/light-clients-after-the-sync-committee-verifying-pq-orbit-core-votes-directly/26515)
