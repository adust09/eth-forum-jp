---
title: Zero-DKG ハッシュベース耐量子閾値クォーラムを今日の EVM で実現する（469万ガス、t*=5 で損益分岐）
original_title: >-
  Zero-DKG Hash-Only Post-Quantum Threshold Quorums on Today's EVM (4.69M gas,
  t*=5 break-even)
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464
author: bernalli
date: '2026-12-17'
category: Cryptography
tags:
  - cryptography
  - zk
  - snarks
  - scaling
  - consensus
  - eip
  - evm
  - research
topic_id: '26464'
translated_at: '2026-12-18'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Zero-DKG Hash-Only Post-Quantum Threshold Quorums on Today's EVM (4.69M gas, t*=5 break-even)](https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464) — bernalli (2026-12-17)

Ethereum のスマートコントラクトにおいて、分散鍵生成 (DKG) やペアリング、あるいは [[glossary/EVM|EVM (イーサリアム仮想マシン)]] のハードフォークを使用せず、独立したステートレスなハッシュベースの署名鍵の閾値によって承認されたアクションを単一のトランザクションで実行できるでしょうか？

私は、ピュアな [FIPS 205 `SLH-DSA-SHA2-128s`](https://csrc.nist.gov/pubs/fips/205/final) 署名を対象とした透過的な再帰的 [[glossary/STARK|STARK]] クォーラム検証者（[`glaux-eth/pq-stark-prover/quorum`](https://github.com/glaux-eth/pq-stark-prover/tree/main/quorum)）を実装し、計測を行いました。各署名者は独自の独立した鍵を生成・ローテーションし、同じドメイン分離されたアクションダイジェストに非同期で署名します。コーディネーターはこれらの承認を折り畳み（fold）、署名の有効性、名簿のメンバーシップ、異なる署名者の識別情報、およびカウントまたはウェイトの閾値の満たし方を証明する 4 層の STARK 証明を生成します。オンチェーンの 6 つのコントラクトからなる Solidity 検証者は、ストレージも `CLZ`/`MODEXP` オペコードも使用せずに、Prague および Osaka アップグレード環境でその単一の証明を検証します。

* * *

### なぜ直接的な耐量子マルチシグは EVM の限界に直面するのか

ピュアな `SLH-DSA-SHA2-128s` を使用する場合、各署名のサイズは `7,856 B` であり、ピュアな Solidity 実装における実行ガスは `~827k–857k` です（[`glaux-eth/slh-dsa-verifier`](https://github.com/glaux-eth/slh-dsa-verifier)、[差分ベンチマーク](https://ethresear.ch/t/slh-dsa-sha2-128s-on-evm-conformance-negative-vectors-and-a-reproducible-differential-benchmark-pure-solidity-circle-arc-and-draft-eip-8538/26423) を参照）。閾値が増加するにつれて、直接的な $O(t)$ の検証は急速に破綻します。

-   **17 個の生署名**は、Geth のレガシーな txpool ゴシップ制限である `128 KiB` (`131,072 B`、フレーミング前は `133,552 B`) を超えます。
-   **18 個の生署名**は、[EIP-7825](https://eips.ethereum.org/EIPS/eip-7825) のトランザクションあたりのガス上限 `16,777,216` を超えます。
-   ドラフト段階の `leanSPHINCS` 160 ビット (`6,772 B`/署名) でさえ 20 署名で `128 KiB` (`135.4 KB`) を超え、ドラフトのクレーム専用 [EIP-8562](https://github.com/ethereum/EIPs/pull/12945) (`SLH-DSA-SHAKE-256s`、`29,792 B`/署名) は 5 署名で `128 KiB` (`149.0 KB`) を超え、コントラクトから呼び出すことができません（`STATICCALL` が停止します）。

* * *

### 承認ステートメントと 4 層の再帰

ドメイン分離された Keccak-256 の `actionDigest` は、チェーン ID、コントローラーアドレス、プログラム ID、アクティブな `rosterRoot`、`policyWord`、シーケンシャルな nonce、およびアクションパラメータ（実行用の宛先、値、calldata ハッシュ、コールガス制限、有効期間、キャンセル用の異なるタグ）をバインドします。

公開ステートメントのプレフィックスは 96 バイト (`rosterRoot || actionDigest || policyWord`) であり、オンチェーンで `keccak256(PROGRAM_ID || prefix)` を介してバインドされます。

-   **名簿（`128` リーフ、Goldilocks 上の `Poseidon2-W12`）：** 使用中のリーフは、パディング前に符号なし `keyId` の厳密な昇順でソートされた `(keyId, weight)` にコミットします。
-   **`L0` (`slh-air`)：** ピュアな `SLH-DSA-SHA2-128s` 署名を検証し、その公開鍵とダイジェストを認証します。
-   **`L1a` (`QuorumFoldAir`)：** グループあたり 4 つの子証明を検証し、各アクティブスロットのダイジェストを `actionDigest` にバインドし、名簿の [[glossary/Merkle-proof|マークル証明]]パスとウェイトをチェックし、グループ内で厳密な昇順の `keyId` 順序を強制し、認証されたグループのカウント、ウェイト、および最小/最大 ID エンドポイントを公開します。
-   **`L1b` (`QuorumL1bAir<M>`、容量 `16 / 64 / 128` に対し `M ∈ {4, 16, 32}`）：** 同じステートメントに対して `L1a` のグループ証明を検証し、グループ境界を跨いだプレフィックスの強制（`maxId(g) < minId(g+1)`）を行い、明示的な範囲チェックによりフィールドのラップアラウンドを防ぎ、グローバルなカウントまたはウェイトの閾値を強制します。
-   **`L2` (`QuorumWrapAir`) および 6 コントラクトの Solidity 検証者 (`K384` アウター・トランスクリプト)：** `L1b` を単一の `100,177 B` のワイヤ証明にラップし、`QuorumRecursiveVerifier` によって検証され、`ZeroDkgQuorumController` によってディスパッチされます（このコントローラーは検証者のコードハッシュをピン留めし、自己呼び出し/再入可能性を拒否し、[[glossary/EIP-150|EIP-150]] のガス転送を強制し、ターゲットがリバートした場合には nonce をロールバックします）。

* * *

### 計測された EVM ガスと損益分岐点 (Prague == Osaka)

Foundry の 24 個の E2E テストと 6 つの検証者ランタイムはすべて **Prague と Osaka でバイト単位で同一**であり、コミットされた `100,177 B` の 4 層証明（`quorum/vectors/quorum/controller-execute.bin`、容量 16、2 つのアクティブな承認）に対する常時稼働の Rust パリティとともに検証されています。

| メトリック | 計測値 / 計算値 | 根拠 |
| --- | --- | --- |
| verifyQuorumProof | 2,966,675 gas | 計測された EVM 実行（Prague == Osaka） |
| ZeroDkgQuorumController.execute | 3,095,101 gas | 計測された EVM 実行（検証 + ターゲットコール） |
| 計算されたトランザクションガス総量 | 4,692,557 gas | 返金後の実際の 100,580 B の calldata 混合 |
| ワーストケースのトランザクションガス | 4,725,381 gas | すべて非ゼロの calldata、返金なし（EIP-7825 の 28.2%） |
| ワイヤ証明 / 署名済み Type 2 RLP | 100,177 B / 100,696 B | `128 KiB` (`131,072 B`) の txpool 制限以下 |
| 古典的なジョンソンの健全性バウンド | 101.82 / 101.64 / 101.42 ビット | C = 16 / 64 / 128 で証明された古典的連合バウンド |

容量 16 のワーストケースの合計（`4,725,381` ガス）を、直接の `SLH-DSA-SHA2-128s`（`856,821` ガス/署名、すべて非ゼロの calldata）に対する固定参照として使用する場合：

-   **ガス総量の損益分岐点：** **`t* = 5` 人の署名者**（`4,725,381` vs 生の `4,933,585`）。
-   **calldata の損益分岐点：** **`t* = 13` 人の署名者**。
-   **`9-of-12`（L2 セキュリティ評議会の規模）：** `4.73M` ガス vs 生の `8.86M`（**`1.88x` 安価**；より大きなペイロード `100.7 KB` vs `70.7 KB`）。
-   **`20-of-32`：** 生の `SLH-DSA` は `128 KiB` (`157.2 KB`) と `EIP-7825` (`19.67M` ガス) の両方で失敗しますが、クォーラムは `4.73M` ガスと `100.7 KB` に維持されます。
-   **`100-of-100`（容量 128 でモデル化）：** `4.73M` ガス vs 生の `98.27M`（**`20.8x` 安価**であり、両方の制限内に収まる唯一のハッシュベースのパス）。

*(これまでに EVM で計測されたのは容量 16 のフィクスチャのみです。より大きな容量はその固定された証明エンベロープからモデル化されており、容量全体にわたるオフチェーン証明の壁時計時間とピーク RAM は個別にベンチマークされる予定です。)*

参考として、[`pq-stark-prover v0.3.1`](https://github.com/glaux-eth/pq-stark-prover/releases/tag/v0.3.1) のベースバッチ検証者は、すでに Ethereum [[glossary/mainnet|メインネット]]（ブロック `26640928`、tx [`0x7cd00245…0690a32`](https://etherscan.io/tx/0x7cd002451fa8a1f11860d078981096d83e86a76acc7f07d5939ed9c300690a32)）で稼働しており、128 個の `SLH-DSA-SHA2-128s` 署名を `4,899,342` ガス（`38,277` ガス/署名、`105,842 B` RLP）で検証しています。

* * *

### 関連する構成

| 構成 | 出力 / 信頼モデル | EVM クォーラムにおけるトレードオフ |
| --- | --- | --- |
| FROST / CGGMP21 | 共有鍵に基づく単一の Schnorr / ECDSA 署名 | コンパクトでインタラクティブだが、DKG や信頼できるディーラー、および古典的な離散対数の仮定が必要。 |
| Direct Safe SLH-DSA | 生の個別のコントラクトオーナー署名 | 独立したステートレス鍵とゼロの証明レイテンシを持つが、$O(t)$ のガスと calldata が $t = 17..18$ で `128 KiB` / `EIP-7825` に到達する。 |
| Semaphore | 匿名メンバーシップ証明 + スコープ付きナリファイア | 匿名シグナリング用。ここでは、単一の証明が異なる名簿メンバーを 1 つのアプリケーションアクションと閾値にバインドする。 |
| leanMultisig / leanVM | コンセンサスのためのステートレスな leanXMSS の再帰的集約 | バリデータコンセンサスの集約をターゲットとする。この設計は、今日の EVM におけるステートレスな FIPS 205 アプリケーションクォーラムをターゲットとする。 |

* * *

### 正直な制限事項

1.  **監査を受けていない研究プロトタイプ。** 実際の資金を保護するために使用しないでください。
2.  **透過的プロファイル（まだ署名者のプライバシーはありません）。** 公開入力から署名者の身元を省略しても、証明のオープンやトランスクリプトから参加が隠されるわけではありません。ゼロ知識トレース/マークル・ブライディングは別の後続トラックです。ブライディングを使用した場合でも、生署名を収集するコーディネーターは常に誰が署名したかを把握するため、この設計はコーディネーターのプライバシーも、強制耐性 / 領収書不要性も提供しません。
3.  **代数的インナーハッシュ（`Poseidon2-W12`）と古典的な `Fp3` バウンド。** 署名は SHA-256 を使用し、EVM ステートメントは Keccak-256 を使用する一方、再帰と名簿は Goldilocks `Fp3` 上の `Poseidon2-W12` に依存しています（ハッシュ攻撃と量子削減の損失を除外して `101.42–101.82` ビットの古典的ジョンソンバウンド。`>= 128` ビットをターゲットにするには、将来のプロファイルで四次拡大体 `Fp4 = Goldilocks^4` に移行する必要があります — [`docs/security-reduction.md`](https://github.com/glaux-eth/pq-stark-prover/blob/11c2f4029fb1ec7c79e9687ca2fd284d6099db59/docs/security-reduction.md) を参照）。
4.  **管理上のローテーション境界。** 現在のプロトタイプコントローラーでは、`ROSTER_ADMIN` はクォーラム証明なしで名簿ルートとポリシーを更新できるため（ワイヤタグ `ROTATE_TAG` は拒否されます）、クォーラム認証されたローテーションが有効になるまでは、`ROSTER_ADMIN` のカストディがコントローラーのセキュリティを制限します。
5.  **ライブネス。** 利用不可能なプルーバー/コーディネーターは実行を停止させます。デプロイには、再現可能なプルーバーインフラストラクチャと、明示的なキャンセル/リカバリ訓練が必要です。

* * *

### ローカルでの再現

```
git clone https://github.com/glaux-eth/pq-stark-prover.git
cd pq-stark-prover

# 1. コミットされた 100,177 B の証明に対する Rust パリティを検証する (0.02s)
cargo test --release --manifest-path quorum/Cargo.toml --test quorum_e2e verify_committed_controller_fixture

# 2. Prague & Osaka における 24 個の Foundry E2E テストとバイトコードパリティガードをすべて検証する
cargo run --release --manifest-path quorum/Cargo.toml -p quorum-prover -- generate --check
FOUNDRY_CONFIG=quorum/foundry.toml forge test --offline -vv
FOUNDRY_CONFIG=quorum/foundry.toml FOUNDRY_PROFILE=osaka forge test --offline -vv
python3 quorum/scripts/check_runtime.py

# 3. 損益分岐点と評議会の比較テーブルを再現する
python3 quorum/scripts/bench_quorum_comparison.py
```

リンク：[Quorum README](https://github.com/glaux-eth/pq-stark-prover/blob/11c2f4029fb1ec7c79e9687ca2fd284d6099db59/quorum/README.md) · [プロファイル仕様](https://github.com/glaux-eth/pq-stark-prover/blob/11c2f4029fb1ec7c79e9687ca2fd284d6099db59/quorum/PROFILE.md) · [セキュリティ削減](https://github.com/glaux-eth/pq-stark-prover/blob/11c2f4029fb1ec7c79e9687ca2fd284d6099db59/docs/security-reduction.md)

フィードバックを歓迎します。特に Safe/Zodiac や L2 セキュリティ評議会のメンテナーの皆様からの、最小限で証明システムに依存しない `IQuorumVerifier` インターフェース（`verifyQuorum(bytes32 rosterRoot, bytes32 actionDigest, uint256 policy, bytes calldata proof)`）の標準化に関するご意見をお待ちしております。

*2 投稿 - 参加者 1 名*

[トピック全文を読む](https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464)
