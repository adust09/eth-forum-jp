---
title: 順次ラップ解除型置換コンバイナー対ソルト付きXOR（ポスト量子ハッシュ署名向け）：Lean 4証明とARMv8ハードウェアベンチマーク
original_title: >-
  Sequential Unwrapped Permutation Combiners vs. Salted XOR for Post-Quantum
  Hash Signatures: Lean 4 Proofs and ARMv8 Hardware Benchmarks
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/sequential-unwrapped-permutation-combiners-vs-salted-xor-for-post-quantum-hash-signatures-lean-4-proofs-and-armv8-hardware-benchmarks/26389
author: CruzMolina
date: '2026-12-10'
category: Cryptography
tags:
  - cryptography
  - post-quantum
  - zk
  - research
  - smart-contracts
topic_id: '26389'
translated_at: '2026-12-10'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Sequential Unwrapped Permutation Combiners vs. Salted XOR for Post-Quantum Hash Signatures: Lean 4 Proofs and ARMv8 Hardware Benchmarks](https://ethresear.ch/t/sequential-unwrapped-permutation-combiners-vs-salted-xor-for-post-quantum-hash-signatures-lean-4-proofs-and-armv8-hardware-benchmarks/26389) — CruzMolina (2026-12-10)

### モチベーション

単一ファミリーの暗号解読によるブレイクやトラップドアに対して、将来のポスト量子[[glossary/Hash-based-signatures|ハッシュベース署名]]（SLH-DSA、leanSPHINCS、leanXMSSなど）の耐性を高める（将来の耐性を持たせる）ことに関する最近の議論の中で、[Arthur Breitmanは](https://x.com/ArthurB/status/2130432851917013170)、なぜソルト付きXORコンバイナーを使用しないのかと問いかけました：

H\_{\\text{XOR}}(x) = \\text{SHA2}(x \\parallel \\text{"sha2"}) \\oplus \\text{SHA3}(x \\parallel \\text{"sha3"}) \\oplus \\text{BLAKE2b}(x \\parallel \\text{"blake2b"}) \\oplus \\text{Skein}(x \\parallel \\text{"skein"}).

ヴィタリック・ブテリン (Vitalik Buterin) は[代替案を提案しました](https://x.com/VitalikButerin/status/2130492648834441356)：ハッシュのラップを外して背後にある内部置換（inner permutations）を取り出し、単一の外部ラッパーの内部でそれらの置換を順次合成することで、[4つの置換のうち3つにトラップドアが仕掛けられていたとしても4つ目の置換が依然として状態をランダム化するようにし](https://x.com/VitalikButerin/status/2130568948102123814)、ハードウェアアクセラレーションを維持し（ハードウェア暗号命令は外部ハッシュではなく内部のラウンドステップを露出させるため）、少なくとも1つの置換が安全であることを条件としてラッパーの形式検証を行うというものです。

形式的なセキュリティ境界と実際のシリコンにおけるトレードオフの両方をテストするため、私は **[perm-combiner](https://github.com/CruzMolina/perm-combiner)** を構築しました。これは、依存関係がゼロのLean 4による形式化（`0 sorry`、標準公理のみ、`bv_decide`や`native_decide`は不使用）であり、ネイティブのApple Silicon ARMv8ハードウェア（`Apple M2 Pro`、`FEAT_SHA256=1`、`FEAT_SHA512=1`、`FEAT_SHA3=1`）上でKAT検証されたRustベンチマークと組み合わせています。

### 調査結果の要約

1.  **コアとなる1-of-kセキュリティが損失ゼロで移行する（同一幅かつ独立な全単射の場合）：**  
    $P_1, \dots, P_k$ が同一の状態空間上の全単射であり、少なくとも1つの $P_i$ が他の $k - 1$ 個の全単射とは独立に選ばれた理想的なランダム置換である場合（それらの $k - 1$ 個が任意の適応的でないトラップドアを保持していたとしても）、$Q = P_k \circ \dots \circ P_1$ は完全な一様理想置換分布を持ち、$(Q, Q^{-1})$ に対する任意の適応的両側オラクル敵対者は、追加のクエリやアドバンテージの損失なしで、$(P_i, P_i^{-1})$ に1対1で還元されます。
2.  **実ARMv8シリコン上でラップ解除された状態でもハードウェアアクセラレーションが機能する：**  
    ARMv8の `vsha256hq_u32` / `vsha256h2q_u32` および ARMv8.2 の `vsha512hq_u64` / `vsha512h2q_u64` は、Davies-Meyerのフィードフォワードなしで内部ラウンドステップを直接露出させます。ラップ解除された `SHA-256` は **29.5 ns**（ポータブル版の **9.01倍** 高速）、ラップ解除された `SHA-512` は **99.3 ns**（ポータブル版の **3.76倍** 高速）で実行されます。
3.  **罠 A（XORとは異なり、全単射性が必須）：**  
    ソルト付きXORでは、完全に定数を出力する壊れたコンポーネント（$H_1 \equiv c_0$）が存在していても、番地ごとの $H_1 \oplus H_2$ は依然として一様ランダムのままです。一方、順次合成においては、非全単射または衝突を起こす単一のステップ $f$ が、その衝突（または定数への収縮）を周囲のすべての理想置換を通じて決定論的に伝播させます。したがって、形式検証は外部の [[glossary/Sponge|Sponge]] やフィードフォワード・ラッパーで止まることはできず、ラップ解除されたすべての内部置換の厳密な全単射性をも検証しなければなりません。
4.  **罠 B（異種混合の置換幅こそが実用上の真のコスト要因）：**  
    `SHA-256`（256ビット）、`SHA-512` / `Threefish-512`（512ビット）、`BLAKE2b`（1,024-bit）、および `Keccak-f[1600]`（1,600-bit）の4つは、それぞれ異なるネイティブ幅を持っています。より広い状態の内部で、より狭い置換を並列レーンで実行することは、幅の広いトラップドア層が剥ぎ取られた瞬間に、フル幅の無区別性（indifferentiability）を破綻させます（これは2クエリの識別器および完全なSpongeレート/容量の分離として決定論的に証明されています）。一方で、より広い置換を切り詰める（truncateする）ことは罠 Aに抵触します。
    -   キーを持たないFeistel-512を介して異種混合の幅を安全に橋渡しするには、SPRP（疑似ランダム置換、逆方向クエリに対する耐性）のために最低でも **4ラウンド**（Luby-Rackoff 1988）、5ラウンドの無区別性攻撃をクリアするために **6ラウンド**（Coron-Patarin-Seurin）、そして証明可能な完全な無区別性のために **8〜10+ラウンド**（Dai-Steinberger 2016；Holenstein-Kunzler-Tessaro 2011では元々14ラウンド）が必要です。
    -   **64バイトの[[glossary/Merkle-tree|PQ Merkleツリー]]ノード**（単一置換フィードフォワード、DM/MMOスタイル）において、幅を安全にした4ファミリーの合成には、**1,615.0 ns**（4r SPRP、ソルト付きXOR4の **1.80倍** 低速）または **2,285.8 ns**（6r閾値、ソルト付きXOR4の **2.55倍** 低速）のコストがかかります。
    -   対照的に、幅が一致した（width-matched）ラップ解除済みの512ビット置換（`SHA-512 perm` + `Threefish-512`）を単一の512ビット・フィードフォワード・ラッパーの内部で合成する場合、かかる時間は **285.9 ns**（XOR4の **0.32倍** であり、Skeinの2番目のUBI出力ブロックを省略する効果がHW `SHA-512` 置換のコストを上回るため、スタンドアロンの `Skein-512-256` の **311.7 ns** よりも高速です）。

### Lean 4による形式化のスコープ

すべての証明は Lean `v4.36.0` および `lake build --wfail` を用いて、外部依存関係なし（Mathlibのダウンロードなし）、かつ標準公理のみ（`propext`、`Quot.sound`、および `List.filter` / `List.map` が使用される場合の `Classical.choice`）で、約3秒でコンパイルされます：

| モジュール | 主な定理 / 構築 | 何を確立するか |
| --- | --- | --- |
| PermCombiner/Composition.lean | Bijection.composeList_isolate, uniform_chain_preserves_event_count, evalTree_reduce_exact, queryCount_reduce_exact | 1-of-k 一様理想置換の正確な保存、および1対1の損失ゼロの適応的両側オラクル移転 |
| PermCombiner/FailureModes.lean | non_bijective_collision_propagates, constant_component_collapses_chain, xor_combiner_survives_constant_trapdoor, peeled_lane_parallel_distinguisher, lane_parallel_sponge_rate_independent, feistelRound, feistel1_fst_independent, feistelChain, adaptive_trapdoor_breaks_sequential, adaptive_trapdoor_breaks_xor | 罠 A（非全単射による崩壊対XOR）、罠 B（レーン並列の幅の不一致 ＋ Spongeのレートと容量の分離 ＋ 1ラウンドFeistelの分離可能性）、および罠 C（適応的トラップドアの対称性）の正確な対比 |
| PermCombiner/UnwrappedBijections.lean | sha256PermBij (256b), sha512PermBij (512b), blake2bRoundBij / blake2bPermBij (1024b), threefish512RoundBij / threefish512PermBij (512b), keccakChiRowBij, keccakThetaM_192, keccakThetaBij, keccakRoundBij, keccakFPermBij (1600b) | 全4ファミリーに関する明示的な逆関数とフルステート多ラウンド全単射性の証明（Keccak-f[1600]の場合：あらゆるレーン幅において $\chi^4 = \text{id}$、および GF(2) のフロベニウス倍算 $M^{64} = N, N^3 = \text{id}$ を経由して 320ビット $\theta$ 列パリティマップ上で $M^{192} = \text{id}$） |

**明示的なスコープの注記：** Lean 4による形式化では、正確な 1-of-k 理想置換還元、ラップ解除されたプリミティブのフルステート全単射性、および3つの形式的な失敗モードが証明されています。外部ラッパーの理想置換セキュリティ（Spongeの無区別性に関する Bertoni-Daemen-Peeters-Van Assche、理想置換からの切り詰められた単一置換フィードフォワード圧縮に関する Rogaway-Steinberger 2008 / Stam 2008、FeistelのSPRPおよび無区別性の境界に関する Luby-Rackoff / Dai-Steinberger / HKT）については、Spongeの無区別性をゼロから再証明するのではなく、標準的な外部の定理に依存しています。

### ハードウェアベンチマーク（Apple M2 Pro, `aarch64`）

[![perm_combiner_bench](https://ethresear.ch/uploads/default/optimized/3X/4/2/421a0992f512fc283c2cf774970f3d1744ab01a4_2_690x284.png)](https://ethresear.ch/uploads/default/original/3X/4/2/421a0992f512fc283c2cf774970f3d1744ab01a4.png "perm_combiner_bench")

`bench/` 内の5つのプリミティブはすべて、公式の NIST FIPS 180-4（`SHA-256`, `SHA-512`）、FIPS 202（`SHA3-256`）、RFC 7693（`BLAKE2b-256`）、および Skein 1.3（`Skein-512-256`）の KAT ベクターに対してビット単位で検証された依存関係ゼロの Rust 実装であり、さらに4つの置換のうち3つを恒等写像に置き換えた場合でも64バイトの入力全体が完全に伝播することを確認する単体テスト（`6/6` テスト通過）が含まれています。すべての計測値は、250 ms の CPU 周波数ウォームアップ後の **7回試行の中央値** です。

#### 1. 生のラップ解除済み内部置換（ns / 呼び出し）

| 内部置換 | 幅 | ポータブル | ARMv8 HW | 高速化倍率 |
| --- | --- | --- | --- | --- |
| SHA-256 64ラウンド内部置換 | 256 bit | 266.2 ns | 29.5 ns | 9.01x |
| SHA-512 80ラウンド内部置換 | 512 bit | 373.1 ns | 99.3 ns | 3.76x |
| BLAKE2b 12ラウンド内部置換 | 1024 bit | 123.1 ns | n/a | 1.00x |
| Threefish-512 72ラウンド置換 | 512 bit | 151.7 ns | n/a | 1.00x |
| Keccak-f[1600] 24ラウンド置換 | 1600 bit | 209.6 ns | 444.1 ns* | 0.47x* |

\* Apple M2 Pro では、ARMv8.2-SHA3（`EOR3`/`RAX1`/`BCAX`）は 128ビットの NEON レジスタで実行されるため、バッチ処理されていない単一の Keccak 状態は、GP（汎用）ドメインと NEON ドメインをまたぐよりも、64ビットのスカラー GPR に保持する方が高速です（209.6 ns）。2ウェイレジスタバッチ処理による Merkle ハッシングでは NEON SHA3 が優位を発揮しますが、エンドツーエンドのベンチマークでは Keccak に対してより高速な 209.6 ns のパスを使用しています。

#### 2. 固定サイズ 64バイト PQ Merkle ツリーノード（1コール・フィードフォワード対 ソルト付きXOR4）

単一置換フィードフォワード（DM/MMOスタイル：$\text{Trunc}_{256}(Q(\text{IV} \oplus m) \oplus m)$）を使用し、キーなしの順次チェーン $Q$ を呼び出す前に全 64 バイトが 512ビット状態に XOR されるため、$k - 1$ 個の置換が恒等写像に置き換えられた場合でも、すべてのコンポーネントが入力全体を観測します。

| 構成（64バイト Merkle ノード、HW 有効） | レイテンシ | XOR4（SHA-256）比 |
| --- | --- | --- |
| ソルト付き XOR4（SHA-256 + SHA3 + BLAKE2b + Skein） | 896.6 ns | 1.00x |
| ソルト付き XOR4（SHA-512 + SHA3 + BLAKE2b + Skein） | 997.7 ns | 1.11x |
| Seq4 1x/ファミリー Sponge（幅の不一致）* | 642.2 ns | 0.72x |
| Seq512 フィードフォワード ＋ 4r Feistel（Luby-Rackoff SPRP） | 1,615.0 ns | 1.80x |
| Seq512 フィードフォワード ＋ 6r Feistel（5r無区別性攻撃を回避；証明可能には8-10r） | 2,285.8 ns | 2.55x |
| Seq512 フィードフォワード ネイティブ 2x512b（SHA-512 + Threefish-512） | 285.9 ns | 0.32x |

*2ファミリーの行に関する注記：`Seq512 Feed-Forward Native 2x512b` は4つではなく2つの512ビットファミリーを組み合わせます。64 Bにおける公平な2ファミリーのベースラインとして、スタンドアロンの `SHA-512`（115.9 ns）と `Skein-512-256`（311.7 ns）の合計は 427.6 ns であるため、ラップ解除された2ファミリー・コンバイナーは、2ファミリーのXORよりも約1.50倍高速であり、単体の `Skein-512-256` 単体よりも高速です。*

#### 3. 可変長ハッシュコンバイナー（Sponge-512 `r=32B / c=32B` 対 ソルト付きXOR4、ns / ハッシュ）

| 入力 | SHA-256 | SHA-512 | SHA3-256 | BLAKE2b | Skein-256 | XOR4 (S256) | Seq4 (1x Raw)* | Sponge512 (F4) | Sponge512 (F6) | Sponge512 (2Nat) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 32 B | 21.9 | 102.2 | 219.5 | 129.3 | 312.7 | 700.0 | 633.1 | 3,227.6 | 4,565.9 | 559.3 |
| 64 B | 47.4 | 115.9 | 216.7 | 122.4 | 311.7 | 885.7 | 629.7 | 4,830.8 | 6,826.1 | 836.0 |
| 128 B | 71.5 | 196.9 | 222.6 | 125.6 | 472.7 | 1,198.7 | 1,262.3 | 8,280.5 | 11,390.6 | 1,379.7 |
| 1024 B | 457.6 | 868.2 | 1,717.0 | 983.7 | 2,614.2 | 6,120.7 | 5,587.5 | 52,815.2 | 74,615.1 | 9,066.3 |

\* `Seq4 (1x Raw)` は、単一の 1,600ビット Sponge（レート 128 B）内で、ラップ解除された各置換を1回ずつ適用します：余分な3つのラッパーを排除することで 64 Bで `XOR4` よりも 28% 高速になりますが、1,600ビット状態の部分スライスに対して 512ビット/1,024ビットの置換を適用すると、`Keccak-f[1600]` にトラップドアがあった場合に罠 B に抵触します。

### ポスト量子ハッシュベース署名への実用上の示唆

順次ラップ解除型置換合成は、PQ Merkle ハッシングにとって非常に魅力的です。**ただし、それは組み合わされるファミリーがネイティブの置換幅を共有しており**（例えば、512ビットまたは1,024ビットの内部置換）、ラップ解除された各置換の全単射性が形式的にチェックされている場合に限ります。もし `SHA-256`、`SHA-3`、`BLAKE2b`、`Skein` の間で異種混合の幅を組み合わせなければならない場合、Feistelの幅を橋渡しする乗数（64バイトの Merkle ノードで **1.80倍** から **2.55倍以上**、`r = 32 B` の可変長 Sponge 吸収ではさらに増加）により、Arthur のソルト付き XOR コンバイナーの方が実用上はシンプルかつ高速になります。

### 再現方法

```
git clone https://github.com/CruzMolina/perm-combiner
cd perm-combiner
lake build --wfail
cargo test --release --manifest-path bench/Cargo.toml
cargo run --release --manifest-path bench/Cargo.toml
```

*2 投稿 - 2 参加者*

[トピック全体を読む](https://ethresear.ch/t/sequential-unwrapped-permutation-combiners-vs-salted-xor-for-post-quantum-hash-signatures-lean-4-proofs-and-armv8-hardware-benchmarks/26389)
