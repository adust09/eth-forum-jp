---
title: ステートフルな leanXMSS バリデータの二軸直交フェンス付き高可用性（TLA+/TLC 証明付き）
original_title: >-
  Two-Axis Orthogonal Fenced High Availability for Stateful leanXMSS Validators
  (with TLA+/TLC Proof)
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/two-axis-orthogonal-fenced-high-availability-for-stateful-leanxmss-validators-with-tla-tlc-proof/26574
author: kannon007
date: '2026-12-29'
category: Proof-of-Stake
tags:
  - proof-of-stake
  - consensus
  - staking
  - validators
  - post-quantum
  - cryptography
  - security
  - research
topic_id: '26574'
translated_at: '2026-12-30'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Two-Axis Orthogonal Fenced High Availability for Stateful leanXMSS Validators (with TLA+/TLC Proof)](https://ethresear.ch/t/two-axis-orthogonal-fenced-high-availability-for-stateful-leanxmss-validators-with-tla-tlc-proof/26574) — kannon007 (2026-12-29)

# 原文タイトル
Two-Axis Orthogonal Fenced High Availability for Stateful leanXMSS Validators (with TLA+/TLC Proof)

# 原文 Markdown

## TL;DR

ポスト量子 [[glossary/Ethereum|イーサリアム]] [[glossary/Consensus-Layer|コンセンサス]]（`EIP-8483` / `EIP-8530` / `EIP-8558`）は、BLS署名をステートフルなハッシュベースの **`leanXMSS`** 署名に置き換えます。`EIP-8558`（コアバリデータあたり最大 `8,192 ETH`）の下では、機関投資家ステーカーは無人ハードウェアフェイルオーバーを必要としますが、ナイーブなアクティブ-スタンディ構成では壊滅的な障害が発生します。

1.  **単一軸の非交差リーフパーティション（`L_A ∩ L_B = ∅`）は [[glossary/Winternitz-One-Time-Signatures|WOTS+]]+C リーフの再利用を防ぐが、イーサリアムコンセンサスのスラッシングは防がない**（スプリットブレインのボードは、異なるリーフを使用して二重提案や二重投票を行うことができます）。
2.  **交差しないエポック上限であっても（`target_A <= E_1 < target_B`）、短い正当化の分裂時には Casper FFG のサラウンド投票スラッシングを引き起こす**（`s_B = 104 < s_A = 105 < t_A = 108 < t_B = 111`）。
3.  **スタンディ B がフロアを耐久的に進める前にプライマリ A のリースを延長すると**、オーバーラップするスプリットブレインウィンドウが作成されます。

本稿では、ハードウェアによって強制され DVT 不要のアクティブ-スタンディアーキテクチャである **二軸直交フェンス付き HA (Two-Axis Orthogonal Fenced HA)** を提案します。これは、**非交差リーフパーティション**、**ソースフロア・エポック・フェンシング**、および **スタンディ優先 2 フェーズリースハンドシェイク** を組み合わせたものであり、網羅的な有界 **TLA+/TLC モデル（`527,972` 個の明確な状態、`8` 個の安全不変条件、`6/6` の到達可能性プローブ、`5/5` の障害混入反例）** および正直な **CAP 非ファイナリティ定理** に裏付けられています。

-   **完全な RFC**: [`docs/rfc/TWO-AXIS-FENCED-HA-LEANXMSS-RFC.md`](https://github.com/kannon007/tz-eth-signer/blob/rfc/eip8559-ext-and-fenced-ha/docs/rfc/TWO-AXIS-FENCED-HA-LEANXMSS-RFC.md)
-   **実行可能な TLA+ / TLC 検証スイート**: [`formal/rfc/FencedHA.tla`](https://github.com/kannon007/tz-eth-signer/blob/rfc/eip8559-ext-and-fenced-ha/formal/rfc/FencedHA.tla)（`bash ./formal/rfc/check_rfc.sh`、`12/12` チェック）
-   **関連するハードウェア非依存の EIP-8559 拡張**: [ethereum/EIPs#13059](https://github.com/ethereum/EIPs/pull/13059) / [`docs/rfc/EIP-8559-HARDWARE-HANDOVER-EXTENSION.md`](https://github.com/kannon007/tz-eth-signer/blob/rfc/eip8559-ext-and-fenced-ha/docs/rfc/EIP-8559-HARDWARE-HANDOVER-EXTENSION.md)

* * *

## 1\. 二軸直交フェンシングとソースフロア規則 `(A1)–(B3)`

各ハードウェア署名者ペア（プライマリボード A + スタンディボード B。例: Arm TrustZone OP-TEE + eMMC RPMB またはセキュアエレメント）は、ロールバック耐性のある Secure World ストレージ内に 2 つの直交する境界を強制します。

-   **軸 1（暗号学的リーフパーティション）**: `L_A ∩ L_B = ∅`（`EIP-8558` 任意リーフモード下。例: パリティストライピング `2k` 対 `2k+1`、またはハーフルーム分割。各ボードにボード間のリーフ調整なしで `2^31` 個の独立したリーフを与えます）。
-   **軸 2（時間的コンセンサスフェンス + ソースフロア・フェンシング）**: プライマリ A は耐久性のある包含的上限エポック `lease_max_A` を保持し、スタンディ B は耐久性のある下限フロア `floor_B` を保持して、`(~a_revoked) => (lease_max_A < floor_B)` を維持します。
    -   **(A1)** プライマリ A は、`0 <= s_A < t_A <= lease_max_A`（およびローカルの EIP-3076 単調性）を満たす場合にのみ、アテステーション `(s_A, t_A)` に署名する。
    -   **(A2)** プライマリ A は、`sl_A <= (lease_max_A + 1) * SPE - 1` を満たす場合にのみ、スロット `sl_A` でブロックを提案する。
    -   **(B1)** スタンディ B（`role_state_B == ActiveFailover`）は、**`s_B >= source_floor_B`** かつ `t_B >= target_floor_B` である場合にのみ、アテステーション `(s_B, t_B)` に署名する（タイムアウトフェイルオーバー: `source_floor_B = target_floor_B = floor_B`）。
    -   **(B2)** スタンディ B（`ActiveFailover`）は、`sl_B >= block_slot_floor_B`（タイムアウトフェイルオーバー時は `floor_B * SPE`）である場合にのみ、スロット `sl_B` でブロックを提案する。
    -   **(B3)** **一方向アクティベーションミューテックス**: `Standby -> ActiveFailover` への遷移は、管理者による再ペアリングセレモニーなしでは不可逆であり、**冪等なレシートの再送出を永続的にオーバーライド**します。一度アクティブになると、B はすべての `LeaseRenewRequest`（すでにコミットされた `lease_seq` のリプレイを含む）を拒否し、`floor_B` を永遠に凍結します。

**定理 2（スラッシングの不可能性）**: `(A1)–(B3)` および `lease_max_A < floor_B = F` の下で、A が署名したすべてのスロットは `sl_A <= F * SPE - 1 < F * SPE <= sl_B` を満たし（二重提案なし）、すべてのアテステーションは `s_A < t_A <= F - 1 < F <= s_B < t_B` を満たします（任意のパーティションおよびクラッシュにわたって、二重投票、A による B の包囲、および B による A の包囲を同時に阻止します）。

* * *

## 2\. スタンディ優先 2 フェーズリースハンドシェイク

重複するウィンドウを一切作成せずに `lease_max_A` を前方に進める（`E_1 -> E_2`、`0 < E_2 - E_1 <= MAX_STEP_W`）ため：

1.  **フェーズ 0（アンチ DoS 署名付きリクエスト）**: プライマリ A は、信頼できないホストのウォールクロックではなく、Secure World 内の信頼されたローカル単調ソースからトリガーエポックを導出し、`LeaseRenewRequest(pair_id, seq = a_seq + 1, E_2)` に署名します。
2.  **フェーズ 1（スタンディ先行書き込み + 読み戻しファースト）**: スタンディ B は `(B3)`（`role_state_B == Standby`）、`sig_A`、`seq == b_seq + 1`、およびステップ境界を検証し、**`floor_B' = E_2 + 1` を RPMB にコミットしてバイト単位の読み戻しを検証し**（書き込みまたは読み戻しエラー時はクローズド障害 / `poison_f3`）、その上で初めて `(pair_id, gvr, uint16_be(len)||pubkey, pk_A, pk_B, seq, new_floor_B)` に対して `D_receipt` に署名します。
3.  **フェーズ 2（プライマリコミット）**: プライマリ A は `~a_revoked`、`sig_B`、`seq == a_seq + 1`、および `new_floor_B - 1 > lease_max_A` を検証し、その後 `lease_max_A' = E_2` をコミットします。

フェーズ 1 とフェーズ 2 の間の過渡的な瞬間において、安全性ギャップは一時的に*拡大*します（`E_1 < E_2 + 1`）。B がまだ `Standby` である間に `D_receipt` がドロップされた場合、B は RPMB からそれを冪等に再構築します。B がすでに `ActiveFailover` に遷移している場合、`(B3)` はキャッシュされた再送出さえもブロックします。

* * *

## 3\. 正直な CAP 境界、任意リーフ対固定リーフ引き継ぎと経済学

-   **定理 3（非同期非ファイナリティ CAP 境界）**: 取り消しトゥームストーンなしでプライマリ A が到達不能になり、最新の正当化されたチェックポイント `J <= E_1 - 2` でコンセンサスが非ファイナリティに陥った場合、**どのような決定論的プロトコルも、スラッシングゼロのサラウンド投票と B における中断のないアテステーションライブネスを同時に保証することはできません**（`(J + 1, E_1)` に正直に投票しているパーティション化された A と区別がつかないため）。したがって、スタンディ B は、`J >= floor_B` になるまで（またはトゥームストーンが届くまで）**アテステーションをクローズド障害で一時停止**しますが、**`slot >= floor_B * SPE` でブロックの提案は安全に継続します**！*（また、`J = E_1 - 1` と規則 `(B1)` の保守的な `floor_B` マージンとの境界についても明示的に文書化しています。）*
-   **任意リーフ（`EIP-8558`）対固定リーフ（`EIP-8303`）のトゥームストーン規則**: `EIP-8559`（L237）は非提案の義務（PTC 投票、プロポーザーの好み、ペイロードエンベロープ）を移行しないため、固定リーフモードでは、スタンディ B は `block_slot_floor_B` を `max_blk_A + 1` に引き下げることのみによって非提案の固定リーフ義務のロックを解除してはなりません。プライマリ A がすべての固定マッピングにわたってアテストした完全な `used_leaf_ranges` をアトミックにマージするか、アテストされていない義務クラスに対して持続的な `floor_B * SPE` を維持する必要があります。
-   **トゥームストーンなしのデッドボード復帰**: チェーンのテレメトリ + マージンは、未ブロードキャストの署名やローカルで事前予約されたリーフに対する暗号学的な上限ではなく、M-of-N の管理者クォーラムは認可/監査のみを提供する旨を明示しています。信頼できる保守的な上限をもってすべての潜在的なライターが完全に停止したことを証明できない場合、交換用の署名者はロックされた状態を維持するか、鍵をローテーション/イグジットさせる必要があります。
-   **経済学と 10 年間の RPMB カウンター空間（`Δ = W/2` の早期更新ケイデンス）**:
    -   **コアバリデータ（`8,192 ETH`）、推奨 `W = 4` エポック（`Δ = 2`）**: `4..5` エポック（`<= 32.0 分`）のブロック / `5..6` エポック（`<= 38.4 分`）の通常ファイナリティアテステーションフェイルオーバー; シナリオ平均の直接損失 `0.0332 ETH`（Electra の最小初期スラッシングペナルティ `2.0 ETH` の `60.25 倍` 小さく、相関的な総ステーク損失に対して最大 `246,791 倍`）；10 年間で `410,907` 回の更新（提案された 3 フレームの `LeaseV5` を使用した場合、`u32::MAX` の RPMB カウンター空間の `300.96 MiB` / `0.02870%`。既存の 19 フレームのフルテーブルコミットの場合は `1,906.06 MiB`）。
    -   **オービットバリデータ、推奨 `W = 8` エポック（`Δ = 4`）**: `<= 57.6 分` のブロック / `<= 64.0 分` の通常ファイナリティアテステーションフェイルオーバー; 10 年間で `150.48 MiB`（`u32::MAX` の `0.01435%`）。

* * *

## 4\. 機械検証済みの TLA+ / TLC 検証（`formal/rfc/FencedHA.tla`）

`bash ./formal/rfc/check_rfc.sh`（`tla2tools.jar v1.7.4`、SHA-256 ピン留め）で再現可能:

-   **正の網羅的実行（`FaultMode = "None"`）**: `exit 0`、**生成された状態数 `2,099,241` / 区別される状態数 `527,972`**（深度 `25`）、**8 個すべての不変条件**（`TypeOK`, `NoLeafReuse`, `NoDoubleProposal`, `NoDoubleVote`, `NoSurroundVote`, `DisjointActiveEpochLeases`, `MonotonicLeaseHandshake`, `NoResendAfterActivation`）にわたって **違反 0**、カバーされた 17/17 の通常アクション（`> 0`）。
-   **6/6 の到達可能性プローブ（`Reach1..6`, `exit 12`）**: リース更新、タイムアウトフェイルオーバーアテステーション、非ファイナリティアテステーション拒否、非ファイナリティブロック提案、非同期トゥームストーン凍結の分裂 → クラッシュ → 適用、およびレシートドロップ → B のクラッシュ/再起動 → RPMB 再送のすべてが到達可能であることを証明。
-   **5/5 の障害混入ネガティブコントロール（`Fault1..5`, `exit 12`）**:
    1.  `Fault1_NoSourceFloor` → `NoSurroundVote` をキャッチ（B が A の `(1, 2)` を包囲する `(0, 3)` に署名）
    2.  `Fault2_RenewPrimaryBeforeStandbyAdvance` → `DisjointActiveEpochLeases` をキャッチ
    3.  `Fault3_OverlappingLeafPartitions` → `NoLeafReuse` をキャッチ
    4.  `Fault4_ReplayStaleLeaseReceipt` → `MonotonicLeaseHandshake` をキャッチ
    5.  `Fault5_SlotBoundaryOffByOne` → `NoDoubleProposal` をキャッチ

*（スコープ外の非主張事項: 有界有限状態の任意リーフ `EIP-8558` 検証のみ。無界の時間的ライブネス、固定リーフの非提案義務、デッドボードのトゥームストーンなし復旧、物理シリコン eMMC の耐久性は主張しません。これらはすべて RFC のセクション 5.4 に明示的に文書化されています。）*

コンセンサス研究者、クライアントチーム、および機関ノードオペレーターからの敵対的レビュー、反例、フィードバックを歓迎します！

*1 投稿 - 1 参加者*

[トピック全文を読む](https://ethresear.ch/t/two-axis-orthogonal-fenced-high-availability-for-stateful-leanxmss-validators-with-tla-tlc-proof/26574)
