---
title: 'leanFAEST: leanVM 上での FAEST ポスト量子署名'
original_title: 'leanFAEST: FAEST Post-Quantum Signature in leanVM'
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/leanfaest-faest-post-quantum-signature-in-leanvm/26475'
author: adust09
date: '2026-12-18'
category: Cryptography
tags:
  - cryptography
  - zk
  - snarks
  - starks
  - post-quantum
  - signatures
  - eip
  - research
topic_id: '26475'
translated_at: '2026-12-19'
translator: gemini-2.5-flash
---

> [!note] 原文
> [leanFAEST: FAEST Post-Quantum Signature in leanVM](https://ethresear.ch/t/leanfaest-faest-post-quantum-signature-in-leanvm/26475) — adust09 (2026-12-18)

Author: [@adust09](https://ethresear.ch/u/adust09) ([Nyx Foundation](https://nyx.foundation/en/))

## 1. 概要 (TL;DR)

[leanFAEST](https://github.com/NyxFoundation/leanFAEST) は、**FAEST** 署名を [[glossary/leanVM|leanVM]] で検証するプロトタイプである。セキュリティ証明は行われておらず、FAEST チームや leanEthereum とは提携していない。

-   FAEST は、NIST の**ポスト量子暗号向け追加デジタル署名**プロセスの**ラウンド 3** 候補である。
    
-   実験的な `AES128_ENC` オペコードを使用することにより、leanFAEST は**完全な FAEST-EM-128f 署名検証 1 回分**のエンドツーエンドの証明を生成し、別の検証プロセスがその証明を受理した。
    
-   しかし、サイクル数は依然として多く、そのコストは**まだ実用的ではない**。セクション 4 では、測定された数値とボトルネックを示す。leanFAEST は実験的なプロトタイプである。
    

## 2. 背景

### 2.1 VOLE-in-the-Head

QuickSilver などの VOLE ベースの[[glossary/Zero-Knowledge-Proof|ゼロ知識証明]]は、プルーバーとベリファイアー間の**ベクトル線形相関 (vector oblivious linear evaluation: VOLE)** に依存している。

m = u\Delta + k

ここで、$u$ はプルーバーがコミットしたベクトル、$\Delta$ はベリファイアーのシークレットチャレンジ、$k$ はプルーバーのみが知るマスクである。この相関関係により、プルーバーは、例えば乗算ゲートが $w_a \cdot w_b = w_c$ を満たすことなどを、線形チェックのみを使用して証明できる。欠点は、このセットアップが**インタラクティブ**であり、かつ**指定検証者型 (designated-verifier)** である点である。つまり、2 つの特定のパーティ間の OT（Oblivious Transfer）ベースのセットアップに依存している。

**VOLE-in-the-Head (VOLEitH)** は、この両方の制限を取り除く。プルーバーは、コミットされたシードのセットから VOLE 相関を自ら導出し、[[glossary/ZK-SNARKs|Fiat-Shamir 変換]]を用いてプロトコルを非インタラクティブにする。結果として得られる証明は**公開検証可能 (publicly verifiable)** であり、これは署名に必要な要件である。

[![image](https://ethresear.ch/uploads/default/optimized/3X/b/b/bbac3f2a0f952e216ba9034f07d6598c3a85ad87_2_690x388.png)](https://ethresear.ch/uploads/default/original/3X/b/b/bbac3f2a0f952e216ba9034f07d6598c3a85ad87.png "image")

*図 1: インタラクティブな VOLE ベース ZK（QuickSilver スタイル）の概要。ステップ 1 では、$n$ 個の OT インスタンスを通じて VOLE 相関をセットアップする。ステップ 2〜5 では、witness $w$ にコミットし、それをオープンしてゲート関係をチェックする。VOLEitH はこのチェック機構を維持しつつ、コミットされたシードから VOLE を導出することで、証明を非インタラクティブかつ公開検証可能にする。*

### 2.2 FAEST

[FAEST](https://faest.info/) は、その安全性が**AES と Keccak (SHA3) のみに依存する**ポスト量子署名スキームである。秘密鍵は AES の鍵 $k$ である。公開鍵は、次を満たすペア $(x, y)$ である。

\mathrm{AES}_k(x) = y .

署名は、$k$ の知識に関する非インタラクティブなゼロ知識知識証明である。この証明は VOLE-in-the-Head と QuickSilver を用いて構築される。

**Even-Mansour (EM)** バリアントでは、ブロック暗号が公開置換 (public permutation) として使用され、秘密値がその入力となる。これにより、鍵スケジュール（key schedule）の証明が簡素化される。このプロトコルで使用される `FAEST-EM-128f` 署名は **4,170 バイト**である。

2026 年 5 月 14 日、NIST は、追加デジタル署名プロセスの**第 3 ラウンドに進出した 9 つの候補**を発表した ([NIST の発表](https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc)を参照)。FAEST は採用された標準ではなく、**ラウンド 3 の候補**である。

### 2.3 なぜ FAEST が構造的に leanVM に適合しているように見えたのか

プリミティブおよび体演算（field arithmetic）のレベルにおいて、2 つの構造的特性により、FAEST は leanVM に適合しているように見えた（ただし、セクション 4 が示すように、最終的には AES-PRG のボリュームがコストを支配することになる）。

-   **既存の Keccak-f サポート。** leanVMの[[glossary/Hash-based-signatures|ハッシュベース署名]]と同様に、FAEST は構造化された代数的仮定（格子など）を避け、対称暗号プリミティブ（AES と Keccak）のみに依存している。その SHAKE128 トランスクリプトは、VM の変更なしに leanVM の生（raw）の `KECCAK` 置換命令上で直接実行される。
-   **バイナリ体のみ。** FAEST は AES に $\mathbb{F}_{2^8}$ を、VOLE および QuickSilver に $\mathbb{F}_{2^{128}}$ を使用しており、素体や環の算術演算のエミュレーションを回避している。これらは leanVM のネイティブなバイナリ体演算（キャリーなし乗算と XOR）に自然にマッピングされ、FAEST の $\mathbb{F}_{2^{128}}$ の表現と leanVM のタワー体との間の線形基底変換のみを必要とする。

| コンポーネント | FAEST が使用するもの | leanVM で利用可能なもの |
| --- | --- | --- |
| トランスクリプト / XOF ハッシュ | SHAKE128 (Keccak-f) | 生の Keccak-f 置換命令 |
| 一方向関数 & PRG | $\mathbb{F}_{2^8}$ 上の AES-128 | バイナリ体演算。ベースラインではチェック付きテーブルルックアップで AES をエミュレートする |
| VOLE / QuickSilver チェック | $\mathbb{F}_{2^{128}}$ 上の算術演算 | キャリーなし MUL / XOR（線形基底変換の後） |

## 3. アーキテクチャ

### 3.1 ゲスト検証パイプライン

leanVM ゲストは、完全な `FAEST-EM-128f` 検証述語を再実行する。これには、パースおよび境界チェック、SHAKE128 トランスクリプト、BAVC 再構築、VOLE 再構築、整合性チェック、QuickSilver/EM チェック、および最終的な Fiat-Shamir の等価性チェックが含まれる。

[![image](https://ethresear.ch/uploads/default/optimized/3X/4/7/47bc74e456ccce510f2b043ebbec184e92be4acc_2_404x500.png)](https://ethresear.ch/uploads/default/original/3X/4/7/47bc74e456ccce510f2b043ebbec184e92be4acc.png "image")

*図 2: leanFAEST ゲスト内の検証フロー。3 つの AES-PRG 関数 `expand_node`、`commitment_leaf`、および `vole_leaf` がすべての AES-PRG 呼び出しを占める（セクション 4 を参照）。*

ゲストは、公開鍵、メッセージ、**および具体的な署名**をバインドするダイジェストを出力する。

\begin{aligned} &\text{SHAKE128-32}(\\texttt{"FAEST-EM-128f-v3:verification"} \\parallel \\texttt{0x00} \\\\ &\quad \\parallel \\operatorname{len}(\\text{msg})\_{\\text{le64}} \\parallel \\text{pk} \\parallel \\text{msg} \\parallel \\text{sig}) \end{aligned}

### 3.2 実験的な `AES128_ENC` オペコード

ベースラインのゲストは、未変更の leanVM [[glossary/EIP|ISA]] 上で**チェック付きペア行ルックアップ (checked paired-row lookups)** を使用してゲストコード内に AES を実装し（オラクルとして信頼されるのではなく、ゲストによって制約されるネイティブなアドバイスを使用）、検証 1 回あたり 44,310,496 ステップの VM を実行する（セクション 4）。このオーバーヘッドを削減するため、2 番目のバリアントでは、leanVM のローカルコピーに 1 つのゲスト命令を追加している。

\texttt{result} = \texttt{aes128\_enc}(\texttt{key}, \texttt{block})

この変更は **21 個のローカルパッチ**として適用されている。上流の leanVM のソースコードが変更または提出されることはない。安定版プルーバーおよびネイティブベリファイアーは、鍵スケジュールや VM メモリへのバインディングを含む**完全な AES-128 暗号化**を制約する。エグゼキューターには RustCrypto AES が使用されるが、代数証明はその結果をホストのアドバイスとして盲信せず、結果をチェックする。

## 4. ベンチマーク

### 4.1 主な結果

すべての測定は、ピン留めされた leanVM `05d8a464`、**安定版プルーバー**、および **1 スレッド**を使用し、FAEST 証明試行に対して 32 GiB の制限を設けた **AMD Ryzen 9 PRO 8945HS** 上で実行された。各行は、コンパイルを除外して記録された 1 回の実行を表しており、FAEST の実行と証明の生成は別々の実行で測定されている。

| ゲスト | 実行された VM ステップ数 | 実行時間 (秒) | 証明生成時間 (秒) | 保存された証明サイズ (バイト) | 検証時間 (秒) |
| --- | --- | --- | --- | --- | --- |
| FAEST（最適化されたペア行 AES） | 44,310,496 | 11.457025660 | OOM（メモリ不足）; 証明なし | — | — |
| FAEST (`AES128_ENC`) | 15,237,764 | 2.070892429 | 1,601.644901759 | 343,440 | 0.142623861 |
| leanXMSS（コントロール） | 18,056 | 0.007966355 | 4.652244349 | 223,872 | 0.028073654 |
| leanSPHINCS（コントロール） | 21,081 | 0.009130071 | 7.157277686 | 232,736 | 0.029520116 |

`AES128_ENC` の証明生成は、32 GiB の制限下でピーク RSS **17,695,096,832 バイト (16.48 GiB)** に達した。ペア行による試行は 32 GiB で OOM により強制終了したため、**完全な証明の高速化比率は確立されていない**。

実行のみの A/B テストでは、`AES128_ENC` は実行ステップ数を 29,072,732 ステップ削減し（44,310,496 から 15,237,764 へ、**65.61% の削減**）、そのすべてが 3 つの AES-PRG 関数に由来している。これらは依然として残りのステップ数の大半を占めている。

| 呼び出し元 | AES ブロック数 | ペア行のサイクル数 | `AES128_ENC` のサイクル数 |
| --- | --- | --- | --- |
| `vole_leaf` (VOLE シード展開) | 13,824 | 24,325,632 | 7,303,680 |
| `commitment_leaf` (BAVC リーフコミットメント) | 4,608 | 8,188,416 | 2,002,176 |
| `expand_node` (BAVC ツリー展開) | 4,370 | 7,757,987 | 1,893,447 |
| その他すべての関数 | 0 | 4,038,461 | 4,038,461 |
| 合計 | 22,802 | 44,310,496 | 15,237,764 |

各 `AES128_ENC` 命令はトレースに 10 個の AES ラウンド行と 6 個のパッキング行を追加するため、この実行ステップの比率は、証明生成時間、メモリ、または証明サイズに直接比例するわけではない。

### 4.2 証明生成時間の内訳

[![image](https://ethresear.ch/uploads/default/optimized/3X/8/f/8fbf3528eddb53bbf5ee837ec74afa5b60eb5575_2_690x427.png)](https://ethresear.ch/uploads/default/original/3X/8/f/8fbf3528eddb53bbf5ee837ec74afa5b60eb5575.png "image")

*図 3: 完全な `AES128_ENC` 証明の証明生成時間の内訳。バス証明、[[glossary/Polynomial-commitment|多項式コミットメント (PCS)]] オープン、およびコミットメントが大部分を占めている。Keccak の削減には約 1.45 秒かかっている。*

実行された行数も同様の傾向を示している。ゲストは、**809** 行の KECCAK 行を実行したのに対し、**22,802** 行の `AES128_ENC` 行、**228,020** 行の AES ラウンド行、および **136,812** 行の AES パッキング行を実行した。コストはハッシュ処理ではなく、AES ならびにプルーバーのバスおよびオープン作業に集中している。

### 4.3 leanXMSS および leanSPHINCS との比較

メインテーブルのコントロールは、同一のホスト、ピン留めされた leanVM リビジョン、安定版プルーバー、およびシングルスレッド設定を使用して、それぞれ 1 つの証明を生成・検証した。それにもかかわらず、これは**同一条件での比較 (like-for-like comparison) ではない**:

-   コントロールは**パッチ未適用**の leanVM上で実行されている。
-   それらは異なるハッシュ関数、ゲスト、およびパディングを使用している。
-   それらの公開クレームは `(pk, message)` のみをバインドするが、FAEST ゲストは具体的な署名もバインドする。
-   XMSS はベンチマーク用に枝刈りされた鍵を使用している。

これらの留保事項はあるものの、セクション 4.1 におけるギャップは依然として大きい。したがって、FAEST がもたらすトレードオフは、測定された優位性というよりも議論の余地があるテーマと言える。

-   **仮定の多様性。** FAEST は Keccak に加えて AES ベースの一方向関数を追加するが、現在の lean の署名候補はハッシュベースである。
-   **ステートレス性。** FAEST の署名生成は状態を管理しない。
-   **署名サイズ。** `FAEST-EM-128f` 署名は 4,170 バイトである。

これらに対して、zkVM 内で FAEST 検証を証明するコストは、現時点では数桁高い。

*1 投稿 - 1 参加者*

[トピック全文を読む](https://ethresear.ch/t/leanfaest-faest-post-quantum-signature-in-leanvm/26475)
