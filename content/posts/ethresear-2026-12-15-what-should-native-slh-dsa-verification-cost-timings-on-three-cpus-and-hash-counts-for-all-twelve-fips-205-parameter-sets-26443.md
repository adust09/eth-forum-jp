---
title: >-
  ネイティブな SLH-DSA 検証のコストはどうあるべきか？ 3 つの CPU における実行時間と 12 通りの FIPS 205
  パラメータセットにおけるハッシュ回数
original_title: >-
  What should native SLH-DSA verification cost? Timings on three CPUs and hash
  counts for all twelve FIPS 205 parameter sets
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/what-should-native-slh-dsa-verification-cost-timings-on-three-cpus-and-hash-counts-for-all-twelve-fips-205-parameter-sets/26443
author: andreolf
date: '2026-12-15'
category: Cryptography
tags:
  - cryptography
  - post-quantum
  - gas
  - eip
  - benchmarking
topic_id: '26443'
translated_at: '2026-12-16'
translator: gemini-2.5-flash
---

> [!note] 原文
> [What should native SLH-DSA verification cost? Timings on three CPUs and hash counts for all twelve FIPS 205 parameter sets](https://ethresear.ch/t/what-should-native-slh-dsa-verification-cost-timings-on-three-cpus-and-hash-counts-for-all-twelve-fips-205-parameter-sets/26443) — andreolf (2026-12-15)

12月15日の PQAI コミュニティコールにおいて、[[glossary/SLH-DSA|SLH-DSA]] は NIST 方式を必要とするチーム向けの選択肢として挙げられた。すでに 2 つの事実が判明している。SLH-DSA-SHA2-128s のコントラクト検証者は約 76 万〜 88 万ガスを消費し（[bernalli および siriusthemaster の測定値](https://ethresear.ch/t/26423)による）、[[glossary/EIP-8141|EIP-8141]] における 100,000 `MAX_VERIFY_GAS` をはるかに上回っている。そしてそのスレッドでは、ネイティブな価格設定が依然として未解決であることが指摘されている。本稿は 2 つ目のポイントについてのものである。

私は 12 通りのパラメータセットすべてについてネイティブ検証を測定し、以下の 2 つの方法で価格を算出した：

1.  **時間による算出**：同一マシン上の `ECRECOVER` と比較：暗示されるガス = 3000 × t(検証) / t(ECRECOVER, C libsecp256k1)
2.  **ハッシュ回数による算出**：[[glossary/EIP-8141|EIP-8141]] が [[glossary/leanSPHINCS|leanSPHINCS]] 検証者に対して用いているルール（830 回の [[glossary/Keccak-f|Keccak-f]] パーミューテーション × 25.5 ガス = 21,200）：検証内の圧縮回数をカウントし、それぞれのハッシュに対する EVM のレートに従って課金する。SHA-256 については、プリコンパイルの 12 ガス/ワード（1 ブロックあたり 24 ガス）を使用した。

時間による暗示されるガス（最速のライブラリである RustCrypto slh-dsa 0.2.0 を使用）、3 つのマシンにおける測定結果：

| パラメータセット | 署名サイズ (バイト) | ハッシュ呼び出し回数（中央値） | Apple M5 Max | Intel Sapphire Rapids (SHA-NI) | Intel Skylake (SHA-NI なし) | ハッシュ回数によるガス |
| --- | --- | --- | --- | --- | --- | --- |
| SHA2-128s | 7,856 | 2,130 | 55 µs, ~10,800 | 190 µs, ~14,900 | 936 µs, ~52,200 | 52,800 〜 103,800 |
| SHA2-192s | 16,224 | 3,073 | 103 µs, ~20,200 | 353 µs, ~27,800 | 1,357 µs, ~75,600 | 84,400 〜 165,600 |
| SHA2-256s | 29,792 | 4,470 | 146 µs, ~28,600 | 511 µs, ~40,300 | 2,014 µs, ~112,000 | 123,300 〜 239,700 |
| SHA2-128f | 17,088 | 6,173 | 158 µs, ~31,000 | 547 µs, ~43,100 | 2,736 µs, ~152,000 | 153,200 〜 301,200 |
| SHA2-192f | 35,664 | 8,923 | 273 µs, ~53,600 | 918 µs, ~72,300 | 3,960 µs, ~221,000 | 232,500 〜 455,100 |
| SHA2-256f | 49,856 | 8,973 | 291 µs, ~57,100 | 967 µs, ~76,200 | 4,067 µs, ~227,000 | 239,400 〜 464,400 |
| SHAKE-128s | 7,856 | 2,159 | 290 µs, ~57,000 | 763 µs, ~60,100 | 829 µs, ~46,200 | ~55,800 |
| SHAKE-192s | 16,224 | 3,102 | 416 µs, ~81,600 | 1,125 µs, ~88,600 | 1,218 µs, ~67,900 | ~80,800 |
| SHAKE-256s | 29,792 | 4,469 | 593 µs, ~116,000 | 1,648 µs, ~130,000 | 1,784 µs, ~99,400 | ~117,400 |
| SHAKE-128f | 17,088 | 6,201 | 808 µs, ~158,000 | 2,241 µs, ~177,000 | 2,413 µs, ~134,000 | ~160,500 |
| SHAKE-192f | 35,664 | 9,057 | 1,210 µs, ~237,000 | 3,252 µs, ~256,000 | 3,557 µs, ~198,000 | ~236,200 |
| SHAKE-256f | 49,856 | 8,912 | 1,203 µs, ~236,000 | 3,254 µs, ~256,000 | 実行結果が不一致 | ~234,400 |

`ECRECOVER`：15.3 µs (M5 Max), 38 µs (Sapphire Rapids), 54 µs (Skylake)。最後の列における 2 つの SHA2 の数値は、固定された最初のブロックをキャッシュする場合としない場合のもの。他の 2 つのライブラリ（Go の circl、fips205）は、マシンに応じて 1.6 倍から 9 倍低速である。すべての測定結果の行はリポジトリに掲載している。

ここから得られる知見：

-   **SLH-DSA-SHA2 の価格は、CPU が SHA-2 命令をサポートしているかどうかに依存する。** 128s は、M5 Max では約 10,800 ガス、Sapphire Rapids では 14,900 ガス、SHA-NI を持たない Skylake では 52,200 ガスとなる。ハードウェア支援がある場合は [[glossary/EIP-8141|EIP-8141]] が [[glossary/leanSPHINCS|leanSPHINCS]] に課す 21,200 ガスを下回り、支援がない場合はその 2.5 倍となる。
-   **SHAKE セットはマシン間でのブレが少なく**（128s で 46,000 〜 60,000）、SHA-NI を持たないマシンにおいてはより安価なファミリとなる。
-   **ハッシュ回数によるルールは、Keccak の場合は時間と一致するが、SHA-2 の場合は一致しない。** パーミューテーションあたり 25.5 ガスとした場合、SHAKE セットは 3 つすべてのマシンにおいて時間ベースの数値の約 20% 以内に収まる。一方、SHA-256 プリコンパイルのレートを適用した場合、SHA2 セットのコストは SHA-NI なしのコストと同等かそれ以上になり、SHA-2 命令を持つ CPU における時間ベースの数値の 3.5 倍から 10 倍に達する。
-   **したがって、SLH-DSA-SHA2 検証者の価格設定とは、バリデータのハードウェアに関する前提の表明に他ならない。** SHA-NI 向けに価格設定した場合、128s セットは [[glossary/leanSPHINCS|leanSPHINCS]] の価格を下回るが、最も低速な CPU 向けに価格設定すると、SHAKE セットよりも高価になる。
-   **コストは署名によって変動し**、私のベクター上ではハッシュ回数において約 ±7% の変動がある。価格設定は最大値をカバーする必要があるが、セットあたり 10〜20 個のベクターではそれを確定できない。

制約事項：3 台のマシン（ラップトップ 1 台と、4 vCPU のクラウド VM 2 台）、AMD および arm64 サーバーは含まれていない。特記されている場合を除き、実行結果は 7% 以内で一致している。クライアント内プリコンパイルではなくライブラリ呼び出しによる測定である。テストベクターはテストハーネス（署名者としての fips205）によって生成されており、すべてのライブラリおよび自前のカウント用検証者がそれらを受け入れ、改ざんされたコピーを拒否することを確認している。事前ハッシュ版や空ではないコンテキストは使用していない。署名データのバイト数に対する課金は行っていない。

コード、ベクター、生データ：[GitHub - andreolf/mldsa-gas-bench: Gas benchmark for the EIP-8051 ML-DSA verification precompile: Go and Rust libraries vs ECRECOVER, on x86-64 and Apple Silicon · GitHub](https://github.com/andreolf/mldsa-gas-bench)

*3 投稿 - 2 名の参加者*

[トピック全文を読む](https://ethresear.ch/t/what-should-native-slh-dsa-verification-cost-timings-on-three-cpus-and-hash-counts-for-all-twelve-fips-205-parameter-sets/26443)
