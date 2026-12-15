---
title: >-
  今日のEVMにおけるポスト量子ERC-4337スマートアカウント向けの透明なハッシュベースSTARK集約（ゼロ依存Rustプルーバー＋Solidityベリファイアー）
original_title: >-
  Transparent hash-based STARK aggregation for post-quantum ERC-4337 smart
  accounts on today's EVM (zero-dependency Rust prover + Solidity verifier)
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/transparent-hash-based-stark-aggregation-for-post-quantum-erc-4337-smart-accounts-on-todays-evm-zero-dependency-rust-prover-solidity-verifier/26431
author: bernalli
date: '2026-12-14'
category: Cryptography
tags:
  - cryptography
  - consensus
  - zk
  - starks
  - post-quantum
  - execution-layer
  - account-abstraction
  - eip
topic_id: '26431'
translated_at: '2026-12-15'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Transparent hash-based STARK aggregation for post-quantum ERC-4337 smart accounts on today's EVM (zero-dependency Rust prover + Solidity verifier)](https://ethresear.ch/t/transparent-hash-based-stark-aggregation-for-post-quantum-erc-4337-smart-accounts-on-todays-evm-zero-dependency-rust-prover-solidity-verifier/26431) — bernalli (2026-12-14)

Ethereumにおけるポスト量子トランザクション集約に関する議論の多くは、将来のプロトコル変更（[[glossary/EIP-8288|EIP-8288]]でのインメンプール[[glossary/Stark|STARK]]集約、[[glossary/Frame-Transactions|EIP-8141フレームトランザクション]]、またはコンセンサス層の[[glossary/Post-Quantum|PQ]]検証）か、あるいは外部の証明に量子破壊された信頼の仮定を再び持ち込む、ペアリングフレンドリー曲線上の[[glossary/ZK-SNARKs|SNARK]]ラッパー（Groth16/KZG）のいずれかを前提としています。

私は、完全に[[glossary/Zero-Knowledge-Proof|透明な（transparent）]]ハッシュベースのSTARKプルーバーと[[glossary/EVM|EVM]]ベリファイアーが、ペアリングの仮定なし、かつRustまたはSolidityにおける外部依存関係ゼロで、今日のEVM（PragueおよびOsaka）上で[[glossary/Account-Abstraction|ERC-4337]]の `IAggregator` と[[glossary/Modular-smart-accounts|ERC-7579]]モジュールのみを使用してどこまで到達できるかを検証したいと考えました。

稼働中のコード、決定論的証明ベクトル、およびFoundry/Rustベンチマークは、2つのMITライセンスのリポジトリで公開されています。

-   プルーバー、AIR、xtaskコード生成、オンチェーンベリファイアー：[GitHub - glaux-eth/pq-stark-prover: Transparent hash-based post-quantum STARK signature-batch prover in Rust and EVM verifier — zero pairings, zero trusted setup · GitHub](https://github.com/glaux-eth/pq-stark-prover) (`0e2558a`)
-   スマートアカウント、`StarkBatchAggregator`、`GlauxStarkDailyValidator`：[GitHub - glaux-eth/glaux: Personal 2-of-3/2-of-4 EVM smart account with sovereign cross-chain recovery, opt-in ERC-7579 modules, and FIPS 205 SLH-DSA post-quantum reserve or native birth · GitHub](https://github.com/glaux-eth/glaux) (`7e2bf432`)

以下の内容はすべて未監査の実験的ソフトウェアです。今これを公開する目的は、見積もりではなく、実際の計測されたバイト数、証明時間、およびEVMガス数値を提供することです。

### v1でSHA-256 SLH-DSAを直接証明しなかった理由

Glauxのコールドリザーブは、純粋なSolidityでネイティブ検証されるNIST FIPS 205 `SLH-DSA-SHA2-128s` を使用しています（ランタイム `2,058 B`、`glaux-eth/slh-dsa-verifier` 経由で約827kガス）。生のSHA-256 SLH-DSAを単一のフラットなSTARK内で直接証明しようとすると、すぐに壁にぶつかります。最悪の場合の検証は3,999回のSHA-256圧縮（署名あたり約256k行 × 約290列 = 約7600万セル）となり、`N = 4` 周辺でラップトップのRAMを圧迫し、オンチェーンでの検証コストもネイティブのSLH-DSA検証より高くなります。

そのため、デイリー/バッチ署名者のパス（`scheme_id = 3`）では、`P2SPX-C-GL8-128s` を定義しました。これは、ステートレスなSPHINCS+C（ターゲットサム240のWOTS+C、13個のアクティブツリー＋14番目の強制ゼロを持つFORS+C、`h = 63, d = 7, h' = 9`）を、Goldilocks Poseidon2幅8の置換（`Plonky3@4faefa94` 定数、ダイジェスト `034e21c8...`）上でインスタンス化したものです。すべての有効な署名は、正確に固定された形状の `2,042` 回のPoseidon2置換を実行します（`7,368 B` の署名、`33 B` のタグ付き公開鍵 `0xA2 || seed || root`）。

これにより、署名スロットあたり `65,536` 行を持つ **62列のAIR**（署名あたり `4.06M` セル、SHA-256 SLH-DSAの約18分の1のセル数）、最大制約次数7（`7` 個の商チャンク）、および実行時分岐ゼロに収まります。

### インサーキットでのKeccakなしでの `StarkBatchAggregator` へのバインディング

ERC-4337では、`StarkBatchAggregator` は `publicInputsHash = keccak256(abi.encode(PROGRAM_ID, keccak256(abi.encode(header))))` を計算し、オペレーションごとのマークルオープニングを `header.merkleBatchRoot` と照合します。

STARK内でKeccakを証明すると、何千もの列が追加され、証明サイズが128 KiBの[[glossary/Mempool|メムプール]]制限を超えてしまいます。代わりに、`P2SpxBatchVerifier.sol` は、コンパクトなプレフィックス（`header[352] || packed_records`）上でオンチェーンのKeccakステートメントブリッジを実行します。

1.  `publicInputsHash` がヘッダーおよび `PROGRAM_ID` と一致することを確認する。
2.  各 `keyId = keccak256(pk)`、`keySetHash`、`opDigest`、`opLeaf`（`LEAF_SCHEME_ID = 3`）、およびゼロパディングされた `merkleBatchRoot` を再計算する。
3.  結果の `(pk_seed, pk_root, op_digest)` スロットを、次数 `N` の部分群上のバリセントリック評価を介してAIRにフィードし、プルーバーのコミットメントの前に `statementHash = keccak256(bridge_bytes)` をFiat-Shamirトランスクリプトに吸収させる。

### 38個の固定プログラム列をオンチェーンで O(1) にする

マイクロプログラムスケジュールには、周期 `65,536` の38個の固定列があります。オンチェーンで38個の65535次多項式を評価することは、EVMガス的に不可能に近いです。

代わりに、38個の固定列はオフチェーンで決定論的な前処理済みKeccak[[glossary/Merkle-proof|マークルツリー]]（レイヤー `255`、`SLOT * B = 1,048,576` リーフ、コセットシフトは `N in {1, 2, 4}` に対して `7^N`）にコミットされます。ベリファイアーは結果の3つの `PREPROCESSED_ROOT_V1_N{1,2,4}` ハッシュをコンストラクタに直接ピン留めし、OODポイントで `fixed(z^N)` を O(1) でチェックし、38個すべての前処理済み多項式を DEEP-ALI（`rho^(131..168)`）にバッチ処理します。これにより、ネイティブRustの検証時間も約8.2 msから約0.7 msへと短縮されました。

EIP-170（`24,576 B`）を十分に下回るため、AIR制約エバリュエーターはステートレスなヘルパーコントラクト（`P2SpxAirEval.sol`、`9,482 B`）に分割されています。そのバイトコードは、`xtask` 内で `air::evaluate` をトレースすることによって直接生成され（プロトコル順に `242` 個の制約が出力される）、`P2SpxBatchVerifier.sol` 内で `extcodehash` を介してピン留めされます（`14,264 B`）。ベース体上の逆元計算にはYulのフェルマー加算チェーンを使用しているため（`MODEXP` なし、`CLZ` なし）、デプロイされるランタイムとガスコストはPragueとOsakaでバイト単位で完全に一致します。

### 実測結果（`V1`: `B = 16, q = 19, g = 24`, FRI-16）

以下の数値はすべてオフラインで再現可能です（PragueおよびOsakaでの `cargo test --workspace --release --offline`、`forge test --offline`、両方で70/70テスト通過）。ネイティブの測定値は、arm64 macOS、8コア、Rust `1.100.1` によるものです。ダイレクトTxガスには、EIP-7623のフロア計算（`21,000 + max(10T, 4T + exec)`）が含まれています。

| バッチ | オペ数 | 署名者数 | 証明バイト数 | 証明時間 (s) | ネイティブ検証 (us) | verifyProof ガス | ダイレクトTxガス | ERC-4337 E2E (`submitBatch + handleAggregatedOps`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| n1_single_op | 1 | 1 | 76,026 | 4.11 | 675.7 | 6,220,586 | 7,441,518 | 6,369,343 (6,301,970 + 67,373) |
| n2_two_signer_op | 1 | 2 | 81,279 | 4.02 | 747.5 | 6,618,247 | 7,923,903 | 6,770,056 (6,702,222 + 67,834) |
| n3_non_pow2 | 3 | 3 | 82,538 | 9.33 | 749.6 | 6,814,177 | 8,148,305 | 7,097,775 (6,898,800 + 198,975) |
| n4_four_ops | 4 | 4 | 85,088 | 8.79 | 731.2 | 6,904,322 | 8,278,742 | 7,254,432 (6,990,243 + 264,189) |

データから2つの点が際立っています。

-   UserOpあたりのオンチェーン `handleAggregatedOps` 実行コストはわずか約66kガス（4オペで `264,189`）であり、ベリファイアーのコストは `N = 1`（`6.22M`）から `N = 4`（`6.90M`、すでに署名者あたり約1.73Mガス）へほとんど増加していません。
-   初期の解析モデルとは異なり、実際のSolidity実行ガス（`6.2M-6.9M`）が、EIP-7623の[[glossary/calldata-floor|コールデータフロア]]（`3.0M-3.4M`）を約2倍上回って支配的です。それでもなお、どのケースもOsakaのトランザクションあたり `16.77M` のガス上限の半分を快適に下回り、`128 KiB` のメムプール制限も十分に下回っています。

### セキュリティパラメータと正直な制限事項

`V1` が現在提供するものと提供しないものについて明示しておきます。

-   **FRIクエリの健全性:** `B = 16, q = 19, g = 24` は、有限体上の損失を除外して、おおよそ**予想100ビット**（`19 * 4 + 24`、容量上限のヒューリスティック）およびおおよそ**証明されたジョンソン束縛で62ビット**（`19 * 2 + 24`）を提供します。`P2SpxBatchVerifier` はコンストラクタで `queries >= 19` および `grindingBits >= 24` を受け取るため、より厳格なクエリプロファイルであってもベリファイアーの書き換えは不要ですが、`B = 16` で `q` を38に引き上げると、再帰や `B = 32` なしでは `N = 4` の証明が128 KiBを超えてしまいます。
-   **量子衝突耐性:** 256ビットのKeccakコミットメントは約85ビットの一般的な量子衝突耐性を提供し、`F_{p^2}` はDEEPの健全性を約100ビットに制限します。完全な128ビットのPQ健全性に到達するには、より広いダイジェストを持つ `F_{p^3}` に移行する必要があります。
-   **ZKなし:** 署名検証はパブリックインプット（公開鍵、メッセージダイジェスト、署名）に対してのみ動作し、証明は意図的にマスクされていません。
-   **`N = 16-64` を超えるスケーリング:** `N = 256` でのフラット証明は、ラップトップのRAMおよび128 KiBのメムプール制限を超過します。次のマイルストーン（マイルストーン2）は、Poseidon2でコミットされた内部セグメント証明を固定サイズの外部証明に折り込み、`N = 100..500` の署名を単一の約6〜7Mガスの呼び出しでオンチェーン検証できるようにすることです（署名あたりのコストを約15〜60kガスの範囲に押し下げます）。
-   **暗号解読:** `P2SPX-C-GL8-128s` は切り詰められたPoseidon2-8調整可能ハッシュを使用しています。その形式的削減や、それらのパラメータが凍結された段階での `leanSPHINCS` との整合性は、今後の課題として残されています。

AIRレイアウト、Solidityベリファイアーのガス上のボトルネック（特にFRI-16の畳み込みとマルチプルーフのデコード周辺）、または `leanSPHINCS` / EIP-8288との整合性に関するフィードバックを大歓迎します。

*2件の投稿 - 1人の参加者*

[トピック全文を読む](https://ethresear.ch/t/transparent-hash-based-stark-aggregation-for-post-quantum-erc-4337-smart-accounts-on-todays-evm-zero-dependency-rust-prover-solidity-verifier/26431)
