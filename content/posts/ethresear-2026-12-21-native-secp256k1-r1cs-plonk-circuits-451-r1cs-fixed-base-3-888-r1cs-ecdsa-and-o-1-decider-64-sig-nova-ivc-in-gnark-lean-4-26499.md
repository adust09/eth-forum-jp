---
title: >-
  gnark + Lean 4 によるネイティブ secp256k1 R1CS/Plonk 回路（451-R1CS 固定ベース、3,888-R1CS
  [[glossary/ECDSA-signature|ECDSA]]）と O(1) デサイダー 64-sig Nova IVC
original_title: >-
  Native secp256k1 R1CS/Plonk Circuits (451-R1CS Fixed-Base, 3,888-R1CS ECDSA)
  and O(1)-Decider 64-Sig Nova IVC in gnark + Lean 4
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/native-secp256k1-r1cs-plonk-circuits-451-r1cs-fixed-base-3-888-r1cs-ecdsa-and-o-1-decider-64-sig-nova-ivc-in-gnark-lean-4/26499
author: enessubass
date: '2026-12-21'
category: 'zk-s[nt]arks'
tags:
  - snarks
  - cryptography
  - zk
  - scaling
  - layer2
  - research
  - smart-contracts
topic_id: '26499'
translated_at: '2026-12-22'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Native secp256k1 R1CS/Plonk Circuits (451-R1CS Fixed-Base, 3,888-R1CS ECDSA) and O(1)-Decider 64-Sig Nova IVC in gnark + Lean 4](https://ethresear.ch/t/native-secp256k1-r1cs-plonk-circuits-451-r1cs-fixed-base-3-888-r1cs-ecdsa-and-o-1-decider-64-sig-nova-ivc-in-gnark-lean-4/26499) — enessubass (2026-12-21)

### 概要

スタンドアロンの `consensys/gnark v0.16.5` の実装と、Mathlib を使用しない `Lean 4.36.0` による、ネイティブフィールドの `secp256k1` [[glossary/Arithmetic-Circuit|算術回路]]および `O(1)` BN254 デサイダーを備えた `secp256k1 <-> secq256k1` [[glossary/Rollup|Nova]] [[glossary/Zero-Knowledge-Proof|IVC]] バッチ [[glossary/ECDSA-signature|ECDSA]] 検証器の形式化をリリースした。

-   **コード & 論文 (MIT):** [GitHub - enessubass/secp256k1-zk-gnark-ivc: Native secp256k1 R1CS/Plonk circuits (451-R1CS Eisenstein tower, Karatsuba divisor ECDSA), secp256k1<->secq256k1 Nova IVC + O(1) BN254 Decider, and Lean 4 proofs · GitHub](https://github.com/enessubass/secp256k1-zk-gnark-ivc)
-   **アーカイブ版リリース / DOI:** [https://doi.org/10.5281/zenodo.25203344](https://doi.org/10.5281/zenodo.25203344)
-   **構築中に報告されたアップストリーム `gnark` のバグ:** [groth16.Setup panics (index out of range \[4294967295\]) when BlueprintGenericR1C receives constant terms from Compiler.ToCanonicalVariable · Issue #1983 · Consensys-Incorporated/gnark · GitHub](https://github.com/Consensys-Incorporated/gnark/issues/1983) (`groth16.Setup` における `BlueprintGenericR1C` / `ToCanonicalVariable` の定数ワイヤー `VID = math.MaxUint32` パニック)

### 1\. ネイティブ `secp256k1` ($\mathbb{F}_p$) の制約結果

| 操作 | 本研究 (R1CS) | 本研究 (Plonk SCS) | ネイティブ参照 (spartan-ecdsa) |
| --- | --- | --- | --- |
| 固定ベース [d]G ($\pi_{37}^{47}\cdot 5^3 + \mu_6, 1 \le d < n$) | 451 | 1,199 | テンプレート境界: 444 R1CS |
| 可変ベース [k]P (コア / パブリック 256-bit / ELM-6) | 1,519 / 1,877 / 1,981 | 3,943 / 5,082 / 5,173 | ~3,011 (Secp256k1Mul) |
| 単一 [[glossary/ECDSA-signature|ECDSA]] (6D コア / フル パブリック 256-bit) | 2,852 / 3,888 | 9,040 / 11,089 | ~3,039 (eff-ecdsa) / ~14,533 (フル) |

主要な代数的手テクニック：

-   **混合アイゼンシュタイン・タワー ($\pi_{37}^{47}\cdot 5^3 + \mu_6$):** 素数 $\pi_{37} = 7 + 3\omega$ ($N(\pi_{37}) = 37$、$6 \mu_6$ 軌道) に分割することで、不活性 5 の 1.74483 に対し、1.74084 R1CS/ユニットビットを達成。例外のない $\mathbb{Z}[\omega]$ ノルム優勢・衝突フリー証明（$\max N(S_{48})/n = 0.06449 < 1$）を伴う。
-   **カラツバ主因子圧縮:** 3 乗算のカラツバ交差項と共有 $(x_0^3 + b)$ 因数分解により、Eagen の因子枠組みにおけるウィンドウごとの対数微分検証を 10 から 6 R1CS へ削減。

### 2\. Apple-to-Apple の BN254 バッチ `secp256k1` [[glossary/ECDSA-signature|ECDSA]] 検証

BN254上で検証される正当な `secp256k1` 署名の場合（Grumpkin置換なし）：

-   友好サイクル `secp256k1 <-> secq256k1` 内：$F_1 = 7{,}776$ R1CS、$F_2 = 3{,}828$ R1CS、非ネイティブ算術なし、Apple Silicon `arm64` で `34.24 ms/sig` の [[glossary/folding|folding]]。
-   単一 `O(1)` BN254 デサイダー：**600,738 R1CS** / **2,090,555 SCS**（`196 B` の [[glossary/Groth16-proof|Groth16証明]]、`2.00 ms` 検証）。
-   **公式 `gnark` のエミュレートされた [[glossary/ECDSA-signature|ECDSA]] on BN254 との損益分岐点：**
    -   K = 1：エミュレートされた `gnark` (`183,544` R1CS) の方が小さい。
    -   K = 4：IVC + デサイダー (`600,738` R1CS) がエミュレートされた `gnark` (`657,845` R1CS) と同等になる。
    -   K = 16：`600,738` R1CS (合計 `3.25 s`) vs `2,434,328` R1CS (合計 `13.23 s`、`17.68 GB` RAM) —— **BN254 制約数が 4.05 倍少なく、4.07 倍高速**。
    -   K = 64：依然として `600,738` R1CS、**合計 `5.41 s`** (`84.5 ms/sig`)、`2.00 ms` の Groth16 検証（`1.52 ms` の Plonk KZG 検証）。

### 3\. Lean 4 の形式化と再現性

すべての代数的恒等式（ノルム優勢、444-R1CS テンプレート境界、双方向の `6 <-> 10` R1CS 因子同値性、ELM-6、および K ステップの Relaxed-R1CS [[glossary/folding|folding]]）は、25 個のスタンドアロンな `Lean 4.36.0` 定理（`0 sorry`、カスタム公理 `0`）として機械化されており、毎回の CI 実行で Go の非健全性テスト（negative-soundness tests）とともに検証される。

フィードバック、批判、およびベンチマークの再現は大歓迎である。

*1 投稿 - 1 参加者*

[トピック全文を読む](https://ethresear.ch/t/native-secp256k1-r1cs-plonk-circuits-451-r1cs-fixed-base-3-888-r1cs-ecdsa-and-o-1-decider-64-sig-nova-ivc-in-gnark-lean-4/26499)
