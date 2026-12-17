---
title: Verus (Z3/SMT) による leanVM の Rust 検証器の検証
original_title: Verifying leanVM's Rust Verifier in Verus (Z3/SMT)
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/verifying-leanvms-rust-verifier-in-verus-z3-smt/26444'
author: CruzMolina
date: '2026-12-15'
category: Cryptography
tags:
  - cryptography
  - research
  - protocol-design
  - zk
  - scaling
  - formal-verification
  - evm
topic_id: '26444'
translated_at: '2026-12-17'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Verifying leanVM's Rust Verifier in Verus (Z3/SMT)](https://ethresear.ch/t/verifying-leanvms-rust-verifier-in-verus-z3-smt/26444) — CruzMolina (2026-12-15)

`leanEthereum/leanVM` の `formal/LIMITATIONS.md` は、その実装のギャップを率直にこう述べている。*「Rust の検証器およびプルーバーは Lean に対してテストされているが、Lean と等価であることは証明されていない。」* これにより、デプロイされる Rust 検証器は未検証のまま残り、決定論的な検証チェックは [[glossary/Lean-4|Lean 4]] カーネルとテストのみに依存していた。

私は、`leanVM` の Rust 検証器の全 13 モジュール（コミット `c2212e53be` に固定、上流の LOC は 3,673）を、`#![forbid(unsafe_code)]` を用いた依存関係ゼロの [[glossary/Verus|Verus]] クレート（検証済み LOC `27,452`）として再構築した。これは [[glossary/Z3|Verus/Z3]] のチェックを**「検証済み 1,405、エラー 0」**で通過し、証明のエスケープなし、100% の終了性を持ち、`verus --compile -O` でネイティブコンパイルされ、上流の `leanvm-rust-verify` と **1,704/1,704** のテストケースで完全に一致する。

コード（CI は [`2c0ad4e`](https://github.com/CruzMolina/leanvm-verifier-verus/commit/2c0ad4e) でグリーン）: [GitHub - CruzMolina/leanvm-verifier-verus: leanEthereum/leanVMのRust検証器（crates/verifier）のVerus（Z3/SMT）による独立した形式検証 · GitHub](https://github.com/CruzMolina/leanvm-verifier-verus)

### 証明される内容

`src/lib.rs` 内の両方のエントリーポイントは、プロトコルモジュールからの実行コードやインポートを持たない [[glossary/leanSpec|leanVM/formal/Statement/Verifier/*.lean]] のクリーンルームによる宣言的ミラーである `src/protocol_spec.rs`（3,777 LOC）に対して、正確な双方向含意（`<==>`）を証明している：

```
pub fn verify_execution(
    bytecode: &Bytecode,
    public_input: &[u8; 32],
    proof: &[u8],
) -> (res: Result<Summary, VerifierError>)
    requires bytecode.wf(),
    ensures  res is Ok <==> spec_verify_execution(bytecode.raw_words_spec(), public_input@, proof@),
```

```
pub fn verify_keccak_batch(
    fiat_shamir_iv: &[u8; 32],
    log_steps: usize,
    depth: usize,
    log_inv_rate: usize,
    proof: &[u8],
) -> (res: Result<(), VerifierError>)
    ensures res is Ok <==> spec_verify_keccak_batch(
        fiat_shamir_iv@, log_steps as nat, depth as nat, log_inv_rate as nat, proof@
    ),
```

双方向の `<==>` ルールにより、誤った受入（false accept）と誤った拒否（false reject）の両方が排除される。[[glossary/Fiat-Shamir]] 吸収の脱落、グランディングマスクのシフト、または制約のスキップはいずれも検証失敗となる。すべての境界チェック、桁上がりなし体演算（carry-less field reduction）、およびループ終了の測定は、Lean 4 カーネルのオーバーラップなしで、Z3 内のすべての入力に対して証明されている。

### 4つの証明層

実装と証明の 23,625 LOC は 4 つの層で構成されている（さらに `src/protocol_spec.rs` の 3,777 LOC と `src/error.rs` の 50 LOC が加わる。15 ファイルの完全な内訳はリポジトリの README を参照）：

| 層 | 検証済み LOC | Verus / Z3 において普遍的に証明される内容 |
| --- | --- | --- |
| フィールドとハッシュ (field, hash, merkle) | 4,290 | $x^{64}+x^4+x^3+x+1$ 法でのビット精度の 0x1B 縮約、ニブルの `clmul_low`、Karatsuba による $\mathrm{GF}(2^{128})$ 演算、Itoh-Tsujii 逆元計算、Frobenius の $K$ におけるノルム、E::GEN $\in K$ に関するフェルマーの小定理（$g^{2^{64}} = g$）、および完全な FIPS 202 `keccak_f` スポンジ全単射。 |
| [[glossary/Keccak]] RMFE と伴営性 (keccak) | 3,180 | 普遍的な RMFE 乗算準同型（すべての $2^{32}$ 個の `u16` ペアにわたる `project(carryless(embed(a), embed(b))) == a & b`）、線形層の伴営性（$E^{1600}$ 上での $\langle w, L(a)\rangle = \langle L^T(w), a\rangle$）、および 24 ラウンドの `verify_keccak` の `<==>` リファインメント。 |
| PCS, トランスクリプト & リングスイッチ (whir, transcript, ring_switch, multilinear, da) | 8,712 | デュプレックス・スポンジのカーソル枯渇（`finish`）、普遍的なグランディングビットの境界、プルーニングされたバッチ [[glossary/Merkle-proof|マークル証明]]の健全性、Frobenius の Phi/W/ring_target 恒等式、WHIR ラダーの幾何学（`derive_config`）、および具体的な `GluedWeight`/`StackClaim`（不透明な `Box<dyn Fn>` を置き換える）。 |
| レイアウト, バス & エントリーポイント (layout, bus, bytecode, lib) | 7,443 | スパースバケットのバイトコード [[glossary/zkEVM|MLE]] 等価性、全 6 つの [[glossary/eISA|LeanISA]] テーブル（XOR, MUL, SET, DEREF, JUMP, KECCAK）にわたる記号的次数 2 の [[glossary/Arithmetic-Circuit|Form]] 線形性、3 ツリー [[glossary/GKR|GKR]] グランドプロダクトのバスバランス、およびランタイムのレイアウト深度ガードの無条件の満たし。 |

### CI ゲートと差分パリティ

-   **GitHub Actions ([`.github/workflows/ci.yml`](https://github.com/CruzMolina/leanvm-verifier-verus/blob/2c0ad4e/.github/workflows/ci.yml), `verus 0.2026.12.06.d8ac11a`, `ubuntu-latest` で `1m57s`, 実行 ID `49065916235`):** `src/` 全体におけるすべての Verus 証明のエスケープ、`unsafe`、パニックプリミティブを禁止する厳格な grep ゲートを強制し、`-O` 付きで検証およびコンパイルし（16 コア x86-64 Linux で `~29s`）、5 つのリファレンス・ベクター・スイートすべてを実行し、`leanvm-verus-verify` CLI のスモークテストを行う。
-   **上流パリティ (`tests/diff_check.py --seed 20261211`, 16 コア Linux 上で上流の `leanvm-rust-verify` と比較して実行):** すべての 12 の実エクスポートフィクスチャ（PCS インバースレート 1〜4）に加え、1,692 件の構造化・ランダム変異（`accept=17`, `reject=1687`）にわたり、判定の不一致 0 件、25 通りの拒否理由全体での正確なエラーメッセージの差異 0 件、パニック 0 件を達成。全 1,704 ケースのウォールタイムは上流の `1.83s` に対し `2.70s`（この差異は、`#![forbid(unsafe_code)]`、外部クレートの不使用、ポータブルなソフトウェア `clmul`/Keccak によるもの）。

### 信頼境界 (Trust Boundary)

1.  **決定論的検証器のリファインメントであり、[[glossary/STARK|IOP]] の健全性ではない:** これは、実行可能な Rust 検証器が、決定論的な検証器の仕様が受理する場合およびその場合にのみ受理することを証明している。知識抽出、WHIR 近近接性、Schwartz-Zippel、および Fiat-Shamir [[glossary/Random-oracle-model|ROM]] の健全性は `leanVM` の Lean 4 の証明内に残る（クロスプルーバーの健全性には、RocqやIsabelleのような2つ目の高階プルーバーが必要となる）。
2.  **仕様の翻訳とツールチェーンの TCB:** `src/protocol_spec.rs` は `c2212e53be` 時点の `formal/Statement/Verifier/*.lean` のクリーンルームによる Verus 翻訳であり、Lean 4 から機械的に抽出されたものではなく、1行ずつ監査され 1,704/1,704 の上流パリティによってチェックされている。`verus`、Z3、および `rustc` のコード生成も TCB に含まれる。
3.  **上流のピン留め (`c2212e53be`):** このピン留め以降、`leanVM` の `main` には `#1076`（144 ビットの `leanXMSS`/`leanSPHINCS`、36 バイトメッセージ）、#1160（192 ビットフィールド、プレーン WHIR、128 ビットセキュリティ）、および `#1182`（160 ビットの `leanXMSS`/`leanSPHINCS`）がマージされている。

`leanVM` / leanEthereum メンテナーの皆様へ：[[glossary/Hegot|グラムステルダム (Hegota)]]の 2027 年第 1 四半期の準備に向けて、この Verus 検証器を `main`（`#1160` 以降）に移植することは有用でしょうか、あるいは別の検証器クレートが先に安定化する段階でしょうか？

*1 投稿 - 1 参加者*

[トピック全文を読む](https://ethresear.ch/t/verifying-leanvms-rust-verifier-in-verus-z3-smt/26444)
