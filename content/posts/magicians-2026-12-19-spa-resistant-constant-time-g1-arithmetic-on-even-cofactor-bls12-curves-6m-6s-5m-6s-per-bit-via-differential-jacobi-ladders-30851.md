---
title: 偶数コファクター BLS12 曲線における SPA 耐性定数時間 G1 演算（微分ジャコビ・ラダーによる 1bit 当たり 6M+6S / 5M+6S）
original_title: >-
  SPA-Resistant Constant-Time G1 Arithmetic on Even-Cofactor BLS12 Curves (6M+6S
  / 5M+6S per bit via Differential Jacobi Ladders)
source: magicians
source_name: Ethereum Magicians
source_url: >-
  https://ethereum-magicians.org/t/spa-resistant-constant-time-g1-arithmetic-on-even-cofactor-bls12-curves-6m-6s-5m-6s-per-bit-via-differential-jacobi-ladders/30851
author: Andrey_Chmora
date: '2026-12-19'
category: Uncategorized
tags:
  - cryptography
  - pairing
  - consensus
  - security
  - research
topic_id: '30851'
translated_at: '2026-12-21'
translator: gemini-2.5-flash
---

> [!note] 原文
> [SPA-Resistant Constant-Time G1 Arithmetic on Even-Cofactor BLS12 Curves (6M+6S / 5M+6S per bit via Differential Jacobi Ladders)](https://ethereum-magicians.org/t/spa-resistant-constant-time-g1-arithmetic-on-even-cofactor-bls12-curves-6m-6s-5m-6s-per-bit-via-differential-jacobi-ladders/30851) — Andrey_Chmora (2026-12-19)

### 背景: ハードウェア BLS 署名者向けの定数時間 G1 演算

HSM、リモートバリデータ署名者、および BLS12 曲線上で [[glossary/BLS-keys|BLS鍵]]を用いた署名を実行するスマートカードにおいて、素数位数の部分群 **G1 = E(𝔽p)\[q\]** でのスカラー乗算は、単純電力解析 (Simple Power Analysis: SPA) やタイミングサイドチャネル攻撃を防ぐため、厳格な定数時間（分岐なし、秘密にインデックス付けされたテーブル参照なし）で実行されなければなりません：

-   ***minimal-pubkey-size*（イーサリアムコンセンサス / [[glossary/Beacon-Chain|ビーコンチェーン]]）：** 長期的なバリデータ鍵 $pk = [sk]G1$ がセキュリティ境界内で一度だけ生成される場合でも、SPA やローカルの電磁波/キャッシュ漏洩は、単一の実行から `sk` を復元可能な**シングル・トレース攻撃**です。また、固定ベースの $[sk]G1$ / $[r]G1$ 演算は、シードベースの鍵再導出、[[glossary/Zero-DKG|分散鍵生成]]、およびしきい値 BLS の際にも繰り返し発生します。
-   ***minimal-signature-size* のデプロイメント：** 署名 $\sigma = [sk]H(m)$ は G1 上に存在するため、すべてのオンライン署名操作は変動するポイント上で実行され、リモートのタイミング攻撃や SPA 攻撃に直接晒されます。
-   **定数時間高速コファクタークリアリング (FCC):** Elligator Squared [[glossary/stealth-address|ステルスアドレス]]ポイント逆難読化パイプラインにおいて、受信側でのコファクタークリアリングは、敵対的なコファクター入力に対しても定数時間で実行される必要があります。

標準的な奇数コファクターを持つ **BLS12-381** では、定数時間 G1 ラダーは Renes–Costello–Batina の完全な $a = 0$ ワイエルシュトラス公式（**RCB**: 12**M** 加算 + 6**M**+2**S** 2倍算 = **18M + 2S / bit**）を使用します。

本稿では、ステeganographically（ステeganography的に）最適化された偶数コファクター曲線である **BLS12-479+**（~160ビットセキュリティ、479ビット $p \equiv 7 \pmod{12}$）および **BLS12-539+**（~192ビットセキュリティ、539ビット $p \equiv 1 \pmod{12}$）における SPA 耐性 G1 スカラー乗算を分析し、従来の高次元 $\mathbb{P}^2$ ジャコビ・ラダーの約 3 倍の定数時間ペナルティを解消し、コンパイルされた C/Rust で予測される **1.86倍〜2.05倍**（実測では **1.53倍〜1.69倍**）のパフォーマンス向上を RCB ラダーに対して達成します。

* * *

### 主要な技術的結果

BLS12-479+ と BLS12-539+ はどちらも $b = 1$ と奇数のシード $z$ を固定し、$4 \mid h_1(z)$ および有理 2-torsion ポイント $(-1, 0) \in E(\mathbb{F}_p)$ を保証します。これにより、次数 2 の Vélu アイソジェニーブリッジ $E_{\text{isog}}: y_W^2 = x_W^3 - 15x_W + 22$ および、拡張ジャコビ四次曲線（Extended Jacobi Quartic）への双有理同値が誘導されます：

> **J:** $Y^2 = 3X^4 - 3X^2Z^2 + Z^4$   （小さな定数 $d = 3, a_2 = -3$）

1.  **圧縮された 2-Isogeny 射影 (J → E):** 逆 Billet–Joye マップ `J2W` と双対 2-isogeny $\phi_{\text{dual}}$ を合成することで、中間的な有理項がすべて同一に相殺されます：
    
    > $x_E = 1/x_J^2 - 1$,     $y_E = Y_J / x_J^3$
    
2.  **2座標微分ラダー & ゼロ平方根アフィン復元:** $x_E$ は $w = x_J^2$ のみに依存するため、Kummer 直線 $J/\langle\pm 1, +T_2\rangle \cong \mathbb{P}^1$ 上で 2 座標のモンゴメリラダーを実行します：
    
    -   **汎用 $w = x_J^2$ ラダー（任意の $p$）：** **6M + 6S / bit**（1レジスタあたり 2 フィールド要素）。
    -   **再スケーリングされた $w' = \sqrt{3} \cdot x_J^2$ ラダー（ルジャンドル記号 $(3/p) = +1$ の場合、すなわち BLS12-539+）：** Montgomery の $(W_1 \pm Z_1)(W_2 \mp Z_2)$ 因数分解を通じた **5M + 6S / bit**。
    -   **出口におけるゼロ平方根:** 通常、$w$ を $J$ にリフトするには、P と P + T2 を分離するために平方根 $\pm\sqrt{w_k}$ が必要です。しかし、$T_2 = (0, -1)$ は $\ker(\phi_{\text{dual}})$ に写像されるため、圧縮された 2-isogeny が $\pm\sqrt{w_k}$ の曖昧さを**無料で吸収**し、**ゼロ平方根と単一の共有フィールド逆元**によって正確なアフィン座標 $(x_E, y_E) \in E(\mathbb{F}_p)$ を復元します。
    -   任意の G1 スカラー乗算 $[k]P$ は、半減されたスカラー $k' = k \cdot 2^{-1} \pmod{q}$（$\phi_{\text{dual}} \circ \phi = [2]$ であるため）を使用して計算され、一方 FCC は $|z - 1|$ に対して直接実行されます。
3.  **$(3/p)$ による完全性の二分法:**
    
    -   **BLS12-479+ ($p \equiv 7 \pmod{12}, (3/p) = -1$):** 例外的な分母が一切なく、**$J(\mathbb{F}_p)$ 全体で厳格に完全**—FCC における敵対的なコファクター入力に対しても安全です。
    -   **BLS12-539+ ($p \equiv 1 \pmod{12}, (3/p) = +1$):** 奇数位数の部分群 G1 上で例外なし。フルコファクターの完全性を犠牲にして、より高速な $5\mathbf{M}+6\mathbf{S}$ の $w'$-ラダーを実現します。

* * *

### 分析的 1bit 当たりのコスト（コンパイル済み C/Rust の予測値）

定数時間のビット単位 `cswap`（$< 0.5\mathbf{M}$）と $\mathbf{S} = 0.75\mathbf{M}$（小さな定数の乗算を加算としてカウント）を仮定した場合：

| SPA 耐性ラダー | レジスタ幅 | 公式 / bit | S = 1.0M | S = 0.8M | S = 0.75M | 対 RCB ($a = 0$) |
| --- | --- | --- | --- | --- | --- | --- |
| ジャコビ $\mathbb{P}^2$ | $3 \mathbb{F}_p$ | 12M + 11S | 23.00M | 20.80M | 20.25M | 0.96× (+3.8%) |
| RCB ($a = 0$) | $3 \mathbb{F}_p$ | 18M + 2S | 20.00M | 19.60M | 19.50M | 1.00× (基準) |
| ジャコビ XXYZZR | $6 \mathbb{F}_p$ | 10M + 9S | 19.00M | 17.20M | 16.75M | 1.16× (−14.1%) |
| ジャコビ $w = x_J^2$ diff. | $2 \mathbb{F}_p$ | 6M + 6S | 12.00M | 10.80M | 10.50M | 1.86× (−46.2%) |
| ジャコビ $w' = \sqrt{3}\cdot x_J^2$ diff. | $2 \mathbb{F}_p$ | 5M + 6S | 11.00M | 9.80M | 9.50M | 2.05× (−51.3%) |

1レジスタあたり**わずか 2 つのフィールド要素**（合計 4 つ）しか保持しないため、分岐なし `cswap` の状態量を RCB/$\mathbb{P}^2$（6要素）と比較して **33%**、`XXYZZR`（12要素）と比較して **67%** 削減します。

* * *

### 実証的ベンチマーク (Magma V2.29-6, 100,000 イテレーション)

`ClockCycles()`（M cyc = $10^6$ CPU クロックサイクル）を介してローカルで測定され、Magma の内蔵コンパイル済み $[k]P$ に対するライブポイントアサーションを行っています。*（注意: Magma のインタープリタでは、分岐なし `cswap` は $\mathbb{F}_p$ 乗算（$w/w'$ では $4\mathbf{M}/\text{bit}$、RCB/$\mathbb{P}^2$ では $6\mathbf{M}/\text{bit}$、`XXYZZR` では $12\mathbf{M}/\text{bit}$）によってエミュレートされるため、C/Rust での分析的予測で優位であるにもかかわらず、Magma において `XXYZZR` が RCB に遅れをとる理由となっています。）*

**BLS12-479+**（479ビット $p \equiv 7 \pmod{12}$、$J(\mathbb{F}_p)$ 上で厳格に完全）：

| 実装 | フル G1 (321-bit) M cyc | RCB に対する高速化 (↑) | wNAF に対するコスト (↓) | FCC $|z-1|$ (81-bit) M cyc | RCB に対する FCC 高速化 (↑) |
| --- | --- | --- | --- | --- | --- |
| Magma 組み込み [k]P (非CT, Cコア) | 7.82 | — | — | — | — |
| ジャコビ wNAF (非CT, インタープリタ) | 10.22 | 1.88× | 1.00× | 2.27 | 2.08× |
| RCB ($a = 0$) CT (18M+2S) | 19.21 | 1.00× | 1.88× | 4.73 | 1.00× |
| ジャコビ $\mathbb{P}^2$ CT (12M+11S) | 29.99 | 0.64× | 2.93× | 7.51 | 0.63× |
| XXYZZR CT (10M+9S) | 25.69 | 0.75× | 2.51× | 6.26 | 0.76× |
| $w = x_J^2$ CT diff. (6M+6S) | 12.59 | 1.53× | 1.23× | 3.13 | 1.51× |

**BLS12-539+**（539ビット $p \equiv 1 \pmod{12}$、G1 上で例外なし）：

| 実装 | フル G1 (361-bit) M cyc | RCB に対する高速化 (↑) | wNAF に対するコスト (↓) | FCC $|z-1|$ (91-bit) M cyc | RCB に対する FCC 高速化 (↑) |
| --- | --- | --- | --- | --- | --- |
| Magma 組み込み [k]P (非CT, Cコア) | 9.90 | — | — | — | — |
| ジャコビ wNAF (非CT, インタープリタ) | 12.13 | 1.94× | 1.00× | 2.68 | 2.15× |
| RCB ($a = 0$) CT (18M+2S) | 23.54 | 1.00× | 1.94× | 5.76 | 1.00× |
| ジャコビ $\mathbb{P}^2$ CT (12M+11S) | 36.23 | 0.65× | 2.99× | 8.94 | 0.64× |
| XXYZZR CT (10M+9S) | 30.16 | 0.78× | 2.49× | 7.35 | 0.78× |
| $w = x_J^2$ CT diff. (6M+6S) | 14.99 | 1.57× | 1.24× | 3.75 | 1.54× |
| $w' = \sqrt{3}\cdot x_J^2$ CT (5M+6S) | 13.96 | 1.69× | 1.15× | 3.47 | 1.66× |

**BLS12-479+** において、非定数時間 $w$NAF に対する SPA 耐性のプレミアムは 2.93 倍から **1.23 倍（+23.2%）** にまで低下し、81 ビットの CT FCC カーネルは 7.51M から 3.13M サイクルに短縮され（**2.40 倍**高速化）、エンドツーエンドの CT Elligator Squared 受信側逆難読化を、直接ハッシュ・トゥ・カーブ + RCB と比較して 1.25 倍から **約 2.6 倍** に向上させます。**BLS12-539+** では、$w'$-ラダーにより SPA オーバーヘッドがわずか **1.15 倍（+15.1%）** にまで削減されます。

* * *

### イーサリアムに向けた実用的スコープと注意点

-   **なぜ G2 が構造的に除外されるのか：** *どの* BLS12 曲線においても、6次ツイストコファクター $h_2(z)$ の分子は、すべての整数 $z$ に対して $z^8 + z^6 + 1 \equiv 1 \pmod{2}$ と合同になります。したがって、$\# E'(\mathbb{F}_{p^2})$ は常に奇数となります。G2 には $\mathbb{F}_{p^2}$ 上で有理な 2-torsion が存在しないため、ジャコビ四次曲線のアクセラレーションは厳密に G1 特有のものとなります。
-   **BLS12-381 との比較：** ステeganography的難読化の文脈を外れた単体の $[sk]G1$ の場合、BLS12-479+ および BLS12-539+ は、128ビットではなく 160ビットおよび 192ビットセキュリティをターゲットにしているため、多倍長フィールドのスケーリングコストを依然として支払うことになります。それらのより高いセキュリティ階層内、あるいはプライバシー/難読化パイプラインおよび *minimal-signature-size* の署名者においては、圧縮された $w/w'$-ラダーにより、定数時間の G1 演算が可変時間の $w$NAF とほぼ同等の速さになります。

* * *

### リンク & ディスカッション

-   **フルペーパー:** [https://doi.org/10.5281/zenodo.25387624](https://doi.org/10.5281/zenodo.25387624)
-   **Magma 検証およびベンチマークスクリプト (`dual-curve-SPA-resistant-benchmark.m`):** [https://doi.org/10.5281/zenodo.25388673](https://doi.org/10.5281/zenodo.25388673)

暗号エンジニア、ハードウェア/リモート署名者のメンテナーからのフィードバックを心よりお待ちしております。特に、低レベルの C/Rust/アセンブリ実装（例: ビット単位 `cswap` を持つ `blst` スタイルのフィールドバックエンド）や、将来の 128ビット超のペアリングフレンドリー曲線プロファイルに対するサイドチャネル要件についてのご意見を歓迎します。

*1 post - 1 participant*

[トピック全文を読む](https://ethereum-magicians.org/t/spa-resistant-constant-time-g1-arithmetic-on-even-cofactor-bls12-curves-6m-6s-5m-6s-per-bit-via-differential-jacobi-ladders/30851)
