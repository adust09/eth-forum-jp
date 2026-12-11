---
title: >-
  SHA3-384 vs. SHAKE256-384 および 40B vs.
  48B（100年イーサリアムステートツリーに向けて）：スポンジクリフ、EVMスピル、ベンチマーク
original_title: >-
  SHA3-384 vs. SHAKE256-384 and 40B vs. 48B for 100-Year Ethereum State Trees:
  Sponge Cliffs, EVM Spill, and Benchmarks
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/sha3-384-vs-shake256-384-and-40b-vs-48b-for-100-year-ethereum-state-trees-sponge-cliffs-evm-spill-and-benchmarks/26397
author: CruzMolina
date: '2026-12-10'
category: Cryptography
tags:
  - cryptography
  - research
  - protocol-design
  - zk
  - execution-layer
  - scaling
  - evm
  - gas
topic_id: '26397'
translated_at: '2026-12-11'
translator: gemini-2.5-flash
---

> [!note] 原文
> [SHA3-384 vs. SHAKE256-384 and 40B vs. 48B for 100-Year Ethereum State Trees: Sponge Cliffs, EVM Spill, and Benchmarks](https://ethresear.ch/t/sha3-384-vs-shake256-384-and-40b-vs-48b-for-100-year-ethereum-state-trees-sponge-cliffs-evm-spill-and-benchmarks/26397) — CruzMolina (2026-12-10)

[100年のブロックおよびステートツリーのハードニングに関する12月10日の投稿](https://x.com/VitalikButerin/status/2130830849767829834)の中で、Vitalik氏は、実行層 ([[glossary/execution-layer|EL]]：Keccak + RLP + MPT) とコンセンサス層 ([[glossary/Consensus-Layer|CL]]：SHA-256 + SSZ) の両方のステートツリーを **SHA3-384**（48バイト、または少なくとも40バイトのダイジェスト）に移行し、ステート構造を長期的に硬化（[[glossary/Ossification|オシフィケーション]]）させることを提案しました。また、**48B vs. 40B**、**ストレージキーハッシュ**、**EVMの影響**、そして**160ビットアドレス**を慎重に評価すべき選択肢として明示的に挙げています。

私は、FIPS-202/180-4のレートとセキュリティ境界に関する依存関係のない Lean 4 の算術証明、NIST KAT（既知回答テスト）を備えたネイティブな Apple M2 Pro（`aarch64`、`FEAT_SHA256=1`、`FEAT_SHA512=1`）の Rust ベンチマーク、および Foundry EVM ガスベンチマーク（`Solc 0.8.28`、Cancun）を組み合わせた、再現可能な小さなハーネス（[`CruzMolina/state-tree-hash-bench`](https://github.com/CruzMolina/state-tree-hash-bench)）を構築しました。

数値から、明確な3つのエンジニアリング上の発見が浮かび上がります。

1.  **48バイトの[[glossary/Merkle-proof|マークルツリー]]において、`SHA3-384`（`r = 104 B`、`c = 768`）には急峻な7バイトのクリフ（崖）が存在し、ドメインタグ付きノードでの Keccak / [[glossary/STARK|STARK]] コストが倍増します。一方、48B出力の `SHAKE256`（`r = 136 B`、`c = 512`）は、古典的、BHT、および CNS の衝突セキュリティ（および 170.7b 以上の量子原像セキュリティ）を完全に維持しながら、この問題を回避します。**
2.  **EVM および CL [[glossary/Simple-Serialize|SSZ]] において、40バイトのダイジェストは、すでに48バイトにおける2ワード/2スロットの移行コストの全額（純粋な `SSTORE` 実行ガスが `+99%`、コールド `SLOAD` が `+91%`、深度32の[[glossary/Merkle-proof|マークル証明]]検証が `+34%`、ルートあたり2つの SSZ チャンク）を支払う一方で、128ビットの BHT 量子衝突耐性には届きません。**
3.  **160ビットのイーサリアムアドレスは、48バイトのステートツリーよりも 75 〜 112 ビット脆弱であるため、そのまま放置した場合、アドレス幅 / `CREATE2` の衝突ルールが長期的な制限要因となります。**

[![state_tree_hash_bench](https://ethresear.ch/uploads/default/optimized/3X/2/e/2eee4b400d864309e2b6cf1adee2876e141153bd_2_690x271.png)](https://ethresear.ch/uploads/default/original/3X/2/e/2eee4b400d864309e2b6cf1adee2876e141153bd.png "state_tree_hash_bench")

* * *

### 1\. `SHA3-384` の7バイトのクリフ vs. `SHAKE256-384`

`SHA3-384` は、容量 c = 768 ビット（96\text{ B}）、レート r = 832 ビット（104\text{ B}）の `Keccak-f[1600]` を使用します。FIPS-202 の `pad10*1` では最低1つの末尾バイトが必要なため、1回の[[glossary/sponge-construction|スポンジ関数（スポンジ構造）]]の順列（permutation）が吸収できるのは最大 103\text{ B} です。

2つの48バイトの子からなる生の2-to-1圧縮は 96\text{ B} であり、残りの余裕はわずか **7バイト** しかありません。

-   任意のドメインタグ、ツリーインデックス調整、または EIP-7864 の 31 バイトのステム接頭辞（d \in [8, 39] バイト）に対して、`SHA3-384` は **2回分の順列** にスピル（溢れ出し）します（STARK Keccak コストが `+100%`。Apple M2 Pro で測定された値は、1Tレイヤーで `426.5 ns` vs `219.0 ns` = `1.95x`、16,384ノードをバッチ処理した場合は `433.7` vs `220.0 ns/node` = `1.97x`）。
-   バルクハッシュ（ステート差分、コードハッシュ、ブロックボディ）において、`SHA3-384` の 104\text{ B} レートは、17/13 = 1.308\times の順列オーバーヘッドを確実に発生させます（1 MiB において `463 MiB/s` vs `606 MiB/s`、`1.31x`）。

これを **48バイト出力の FIPS-202 `SHAKE256`**（n = 384、c = 512、r = 136\text{ B}）と比較します。

-   **衝突耐性は同一です**（c \ge n であり、出力幅が3つの指標すべてを束縛するため）。
    -   古典的衝突: \min(384/2, 512/2) = 192\text{ b}（`SHA3-384` と同一）
    -   理想的なクエリ限定量子 BHT 衝突: \min(384/3, 512/3) = 128\text{ b}（`SHA3-384` と同一）
    -   メモリ制限付き量子 CNS 衝突: \min(2\cdot 384/5, 2\cdot 512/5) = 153.6\text{ b}（`SHA3-384` と同一）
-   **原像耐性（FIPS 202 Table 4）の点において、`c = 768` と `512` は実際に異なります。**
    -   容量 c の[[glossary/sponge-construction|スポンジ関数]]は、古典的には $2^{c/2}$、クエリ限定 BHT では $2^{c/3}$、メモリ制限付き CNS では $2^{2c/5}$ でインサイドステート衝突原像攻撃を受け入れるため、以下のようになります。
        -   古典的原像 \min(n, c/2): **256\text{ b}**（`SHAKE256-384`）vs **384\text{ b}**（`SHA3-384`）
        -   クエリ限定量子 BHT 原像 \min(n/2, c/3): **170.7\text{ b}**（`SHAKE256-384`）vs **192\text{ b}**（`SHA3-384`）
        -   メモリ制限付き量子 CNS 原像 \min(n/2, 2c/5): **両方とも** **192\text{ b}**
    -   理想的なクエリ限定 BHT 原像においても、`SHAKE256-384` は **170.7\text{ b}（量子目標の128ビットを42ビット上回る）** を維持しつつ、単一順列による[[glossary/Merkle-proof|マークルツリー]]のヘッドルームを **39バイト** 確保し、完全な `Keccak-256` バルクスループット（`606 MiB/s`）を提供し、イーサリアムの STARK / EVM Keccak ガジェットの既存の 136\text{ B} レートと一致します。

#### ネイティブ Apple M2 Pro（`aarch64`、15試行中のp10、NIST KAT検証済み）

| ドメイン d (B) | Keccak-256 (64+d) | SHA-256 HW (64+d) | SHAKE256-320 (80+d) | SHA3-384t40 (80+d) | SHAKE256-384 (96+d) | SHA3-384 (96+d) | SHA-384 HW (96+d) | SHA3-384 / SHAKE256 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 217.1 ns | 46.0 ns | 214.6 ns | 216.3 ns | 215.7 ns (1p) | 217.3 ns (1p) | 101.1 ns (1b) | 1.01x |
| 1 | 215.4 ns | 44.9 ns | 218.3 ns | 215.5 ns | 216.8 ns (1p) | 217.5 ns (1p) | 101.9 ns (1b) | 1.00x |
| 7 | 212.0 ns | 45.7 ns | 216.5 ns | 213.9 ns | 213.9 ns (1p) | 212.7 ns (1p) | 102.3 ns (1b) | 0.99x |
| 8 | 215.5 ns | 45.6 ns | 218.5 ns | 212.7 ns | 219.0 ns (1p) | 426.5 ns (2p) | 101.8 ns (1b) | 1.95x |
| 15 | 216.0 ns | 45.1 ns | 213.5 ns | 214.9 ns | 211.8 ns (1p) | 425.2 ns (2p) | 101.8 ns (1b) | 2.01x |
| 24 | 223.2 ns | 46.0 ns | 220.6 ns | 431.2 ns | 226.6 ns (1p) | 432.2 ns (2p) | 197.3 ns (2b) | 1.91x |
| 31 | 217.6 ns | 45.5 ns | 216.9 ns | 428.6 ns | 217.9 ns (1p) | 430.1 ns (2p) | 199.6 ns (2b) | 1.97x |
| 39 | 218.0 ns | 47.5 ns | 218.6 ns | 431.1 ns | 217.9 ns (1p) | 432.0 ns (2p) | 199.6 ns (2b) | 1.98x |
| 40 | 212.7 ns | 44.6 ns | 219.0 ns | 426.1 ns | 427.4 ns (2p) | 420.8 ns (2p) | 196.3 ns (2b) | 0.98x |

8バイトのドメインタグ（`104 B`）を持つ 16,384 ノードのバッチ処理されたマークルレイヤーにおいて、`SHAKE256-384` は **220.0 ns/node (1T) / 34.9 ns/node (12T)** で動作するのに対し、`SHA3-384` は **433.7 ns/node (1T) / 61.0 ns/node (12T)** です。また、SHA-512 シリコンを搭載した ARMv8/x86 CPU では、**`SHA-384`** は d \le 15 バイトまでのノード（96B）を1回の圧縮に収めることができ（バッチ処理1Tで `101.1` 〜 `102.3 ns`、`103.6` 〜 `105.5 ns/node`、バルクで `1,269 MiB/s`）、Keccak / STARK の均一性を犠牲にする代償として、CPU上で `SHA3-384` を `2.1x` 〜 `4.2x` 上回ります。

* * *

### 2\. なぜ40Bは48Bの完全な EVM および SSZ 移行コストを支払うのか

[33, 64] バイトの範囲にあるすべてのダイジェスト幅は、**2つの EVM 32バイトスタックワード**、**2つの EVM ストレージスロット**、および **2つの CL SSZ 32バイトチャンク**（SSZ が `BYTES_PER_CHUNK` を 48B または 64B に変更しない限り）にまたがってスピルします。また、Solidity の `0x00..0x40` スクッチスペースからも溢れ出します（80 B と 96 B の両方で、フリーメモリポインタ `0x40` より上にアロケーションを行う必要があります）。

Foundry（`Solc 0.8.28`、Cancun、`9/9` テスト通過）において、基本トランザクション手数料 21,000 を除外し、**純粋な EVM 実行ガス**（`forge inspect MerkleBench gasEstimates` および `forge test -vvvv` を使用）で測定した結果は以下の通りです。

| 操作（純粋な EVM 実行ガス） | 32B (1 word/slot) | 40B (2 words/slots) | 48B (2 words/slots) | 40B vs 32B | 48B vs 40B |
| --- | --- | --- | --- | --- | --- |
| storeRoot (コールド SSTORE、実行)* | 22,492 gas | 44,811 gas | 44,739 gas | +99.2% (1.99x) | 同等 (<0.2%) |
| loadRoot (コールド SLOAD、実行) | 2,471 gas | 4,708 gas | 4,618 gas | +90.5% (1.91x) | 同等 (<2%) |
| verifyMerkle (深度 32、実行)** | 6,304 gas | 8,443 gas | 8,465 gas | +33.9% (+2,139) | 同等 (+0.26%) |
| 深度32の証明コールデータ | 1,024 B | 1,280 B | 1,536 B | +256 B | +256 B |
| EIP-7623 コールデータフロア (40 gas/B) | 40,960 gas | 51,200 gas | 61,440 gas | +10,240 gas | +10,240 gas |
| ルートあたりの CL SSZ チャンク (32B チャンク) | 1 チャンク | 2 チャンク | 2 チャンク | 2.00x | 1.00x |

*\*`storeRoot40/48` は、サブワードの `bytes8`/`bytes16` 構造体フィールドを書き込む前に `solc` が不必要な余分な `+2,100` のコールド `SLOAD` + マスクを発行しないよう、2つ目のワードを専用の完全な `bytes32` スロットに格納します（素朴にパッキングされた構造体は `46,956 / 46,872` ガスのコストがかかります）。トランザクション基本料金 21,000 とコールデータ手数料を含めると、`forge test --gas-report` は `44,208 / 66,751 / 66,775` ガスを報告します。*

*\*\*`verifyMerkle40/48` は、ネイティブの `keccak256`（`48` ガス vs `42` ガス）に加え、レベルごとに 6 ガス（合計 `192` ガス）の `shl + and` 末尾シミュレーションを使用しており、純粋な2ワードの EVM スタック、メモリ、コールデータコピー、およびワードハッシュのオーバーヘッドとして `~1,950` ガス（`+31%`）を残します。*

要するに、**40B は 48B と比較して、EVM スタックワードの削減ゼロ、ストレージスロットの削減ゼロ、SSZ チャンクの削減ゼロ**となります。48B から 40B に切り詰めることによる唯一の節約は、ツリーレベルあたり `8 bytes` のウィットネス帯域幅（深度32の証明で `256 B`）だけであり、その代償として、古典的衝突耐性が `192b` から `160b` へ、CNS 量子衝突耐性が `153.6b` から `128b` へ、理想的な BHT 量子衝突耐性が `128b` から `106.7b` へ低下します。イーサリアムがいずれにせよ一度限りの2ワード EVM および SSZ 移行コストを支払うのであれば、40バイトで止めるよりも、**`SHAKE256-384` による48バイト** の方がクリーンです。

* * *

### 3\. セキュリティティアと160ビットアドレスのギャップ

`StateTreeHash/SecurityBounds.lean` で証明済み（`0 sorry`、標準公理のみ、FIPS 202 Table 4）：

| ターゲット | 幅 | 古典的衝突 | 量子 BHT 衝突 | 量子 CNS 衝突 | 古典的原像 | BHT 原像 | CNS 原像 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| イーサリアムアドレス | 20 B (160 b) | 80 b | 53 b | 64 b | 160 b | 80 b | 80 b |
| 現在のステートツリー (Keccak-256) | 32 B (256 b) | 128 b | 85 b | 102 b | 256 b | 128 b | 128 b |
| 40B ステートツリー (SHAKE256-320) | 40 B (320 b) | 160 b | 106 b | 128 b | 256 b | 160 b | 160 b |
| 48B (SHAKE256-384, c=512) | 48 B (384 b) | 192 b | 128 b | 153 b | 256 b | 170 b | 192 b |
| 48B (SHA3-384, c=768) | 48 B (384 b) | 192 b | 128 b | 153 b | 384 b | 192 b | 192 b |

*(床関数により整数化された値は Lean 4 で証明済み。正確な端数は、それぞれ `320/3 = 106.7`、xcschemes は `768/5 = 153.6`、`512/3 = 170.7` です。)*

現在でも、20バイトのイーサリアムアドレスは 80 ビットの古典的衝突セキュリティ（`CREATE2` / バイトコード衝突リスク）と 53 ビットの BHT / 64 ビットの CNS 量子衝突セキュリティにとどまっており、48バイトのステートツリーよりも **古典的で 112 ビット、BHT で 75 ビット脆弱** です。ストレージキーハッシュ（`mapping` のスロット導出）の場合、32バイトキー + 32バイトスロット（`64 B`）や、48バイトキー + 32バイトスロット（`80 B`）であっても、`SHAKE256` と `SHA3-384` の両方で1順列の範囲内に収まりますが、20バイトのアドレスは 160 ビットのまま放置すれば真の長期的なボトルネックであり続けます。

* * *

### スコープと再現性

すべての Lean 4 証明（`lake build --wfail`）、依存関係のない ARMv8 Rust ベンチマーク + NIST KAT（`cargo test && cargo run --release --target aarch64-apple-darwin`）、および Foundry EVM ガス検定（`forge inspect MerkleBench gasEstimates && forge test --gas-report`）は、[`CruzMolina/state-tree-hash-bench`](https://github.com/CruzMolina/state-tree-hash-bench) でオープンソースとして公開されています。

*3 posts - 3 participants*

[トピック全文を読む](https://ethresear.ch/t/sha3-384-vs-shake256-384-and-40b-vs-48b-for-100-year-ethereum-state-trees-sponge-cliffs-evm-spill-and-benchmarks/26397)
