---
title: 実証済みビットのみを用いたバイナリフィールド再帰と2ハッシュ・トランスクリプト
original_title: Binary field recursion with proven bits only and a two hash transcript
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/binary-field-recursion-with-proven-bits-only-and-a-two-hash-transcript/26429
author: ReiSanrin
date: '2026-12-14'
category: 'zk-s[nt]arks'
tags:
  - snarks
  - cryptography
  - zk
  - proving
  - binary-field-arithmetic
topic_id: '26429'
translated_at: '2026-12-17'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Binary field recursion with proven bits only and a two hash transcript](https://ethresear.ch/t/binary-field-recursion-with-proven-bits-only-and-a-two-hash-transcript/26429) — ReiSanrin (2026-12-14)

バイナリフィールド（二元体）上の再帰的プルーバー（開発継続中、現在8ヶ月経過）。まだ独立したレビューは受けていません。

測定されたエンドtoエンドの1回の実行：**デスクトップCPU 1台で、129個のハッシュ・ワーク証明が58分で1つに折り畳まれました**。最上位の証明は 2.09 MB で、検証にかかる時間は 0.85 秒です。

**1. 実証済みビットのみ**

近接ギャップ（proximity-gap）予想からのビットは一切数えず、ジョンソン半径（Johnson-radius）のリストデコーディングのみを使用しています。それを可能にするために、チャレンジを $\mathbb{F}_{2^{256}}$ に引き上げ、ラウンドあたり 178 ビットを確保しています。回路内での1回の積和（multiply-add）のコストは 6,561 個の AND です。

**2. トランスクリプトとツリーにおける2つのハッシュ**

H(x) = \mathrm{SHA256}(Z_1 \| x) \oplus \mathrm{Keccak256}(Z_2 \| x), \quad |Z_1| = 64\,\text{B},\ |Z_2| = 136\,\text{B}

-   各ソルトはちょうど1ブロックを埋めるため、両方のハッシュとも定数のミッドステートから開始されます。
-   Merkleツリーのノードは 64 B でフル幅です。SHA-256 ハーフと Keccak ハーフからなり、それぞれが両方の全子ノードを読み取ります。
-   再帰的検証者は回路内で両方のハーフを検証するため、一方のファミリーだけを偽造しても失敗します。

**3. ブーリアン回路、ANDごとの課金**

XOR は無料で、ガジェットはバッチ処理され、[[glossary/GKR|GKR (Grand Product Argument)]] の積木で証明された置換引数（permutation argument）によってワイヤリングされます。

| ガジェット | AND数 |
| --- | --- |
| SHA-256 圧縮 | 22,116 |
| Keccak-f[1600] | ~37,000 |
| \mathbb{F}_{2^{256}} FMA | 6,561 |
| トランスクリプト呼び出し (2 × SHA-256 + Keccak-f) | 81,267 |

**4. ステートメントは回路内で再ハッシュされる**

アウター証明は、インナー証明のステートメント全体（回路ダイジェスト、配線キー、コミットメントのルートなど）を自分自身でハッシュ化します。ルートはプライベートであり、すり替えることができません。これにより、あらゆるレベルで Frozen-Heart クラスのバグが排除されます。

**ツリー** :deciduous_tree:

```
129 リーフ -> 33 -> 17 -> 9 -> 5 -> 3 -> 2 -> 1
           (4:1)  (ここから上は 2:1)
```

CPU 1台の場合、ツリー全体の処理に58分かかりますが、レベル2以上の各証明は約54秒で完了し、それらのレベルは順番に実行されるため、多数の機械を使用した場合のウォールクロック時間は大まかに以下のようになると推測されます：

t \approx t_{\text{leaf}} + t_{\text{L1}} + 6\,t_{\text{L}\geq 2} = 6 + 46 + 6 \cdot 54 \approx 376\ \text{s}

将来的にはこの数値をさらに下げたいと考えています。

バイナリフィールド上の「実証済みビットのみ」のパラメータに対して、何か別の方法でコストを支払ったことがある方はいらっしゃいますか？単なる興味本位です..

お読みいただきありがとうございます  
Rei

*1件の投稿 - 1人の参加者*

[トピック全文を読む](https://ethresear.ch/t/binary-field-recursion-with-proven-bits-only-and-a-two-hash-transcript/26429)
