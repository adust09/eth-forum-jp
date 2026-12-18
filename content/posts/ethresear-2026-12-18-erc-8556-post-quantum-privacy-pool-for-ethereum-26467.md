---
title: ERC-8556：Ethereum 向け耐量子プライバシープール
original_title: 'ERC-8556: Post-Quantum Privacy Pool for Ethereum'
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/erc-8556-post-quantum-privacy-pool-for-ethereum/26467'
author: JiangXb-son
date: '2026-12-18'
category: Privacy
tags:
  - privacy
  - cryptography
  - zk
  - starks
  - eip
  - layer2
  - research
topic_id: '26467'
translated_at: '2026-12-18'
translator: gemini-2.5-flash
---

> [!note] 原文
> [ERC-8556: Post-Quantum Privacy Pool for Ethereum](https://ethresear.ch/t/erc-8556-post-quantum-privacy-pool-for-ethereum/26467) — JiangXb-son (2026-12-18)

**著者:** PLabs ([@PLabs4](https://github.com/PLabs4)), Cyimon ([@Cyimon](https://github.com/Cyimon)) · **ステータス:** [[glossary/Draft|ドラフト]] · **タイプ:** [[glossary/Standards-Track-proposal|標準トラック]] · **カテゴリ:** [[glossary/Core|Core]] · **作成日:** 2026-12-09 · **依存:** [[glossary/EIP-8288|EIP-8288]]

**概要:** ハッシュベース鍵、[[glossary/STARK|STARK]]証明、ハッシュベースコミットメント、および格子ベースの共有鍵生成によるポスト量子シールドプール。

**関連:** [EIP-8288 Magicians](https://ethereum-magicians.org/t/eip-8288-frame-type-for-pq-sig-and-stark-aggregation/28723) · [EIP-8288](https://eips.ethereum.org/EIPS/eip-8288) · 論文（情報提供指標）: [Post-Quantum Privacy Protocols on Ethereum](https://github.com/PLabs4/AwesomePrivacyOnEthereum/blob/9c700973956e7f579eff5f3e9e23a30960507618/pq-privacy-protocol-on-ethereum-en.pdf)

* * *

このドラフトでは、Ethereum [[glossary/shielded-pool|シールドプール]]に対する**ポスト量子アップグレード**を規定します。これは [[glossary/EIP-8288|EIP-8288]] [[glossary/leanpcs|leanPCS]]（STARK検証）および [[glossary/leanSPHINCS|leanSPHINCS]]（アウター・トランザクション認証）を利用します。プールコントラクトはそれらのインターフェースを使用しますが、再定義はしません。

* * *

## 抽象 (Abstract)

このEIPは、Ethereum シールドプールの**ポスト量子 (PQ) アップグレード**を規定します。BN254 Groth16、曲線 Pedersen コミットメント、Schnorr 支出承認、および ECDH ノート暗号化を以下に置き換えます。

1.  **ハッシュベース鍵** — 離散対数スカラーではなく、Cairo Poseidon (`ak`, `ivk`, `pk_d`) を用いて導出される支出およびビューのマテリアル。
2.  **STARKベースの証明** — Stwoで証明され、[[glossary/EIP-8288|EIP-8288]] leanPCSを介してオンチェーンで検証される Cairo オーナー文。
3.  **ハッシュベースのコミットメント** — Cairo Poseidon 上のノートコミットメント、[[glossary/nullifier|ナリファイア]]、およびマークルツリー / [[glossary/compliance-frozen-root|凍結ツリー]]。
4.  **格子ベースの共有鍵生成** — ノート暗号化のための ML-KEM-768 カプセル化。プレーンテキストは ChaCha20-Poly1305 で保護されます。

このEIPは [[glossary/EIP-8288|EIP-8288]] を**要求**します。**leanPCS** は支出およびルート更新 STARK を検証し、**leanSPHINCS** はプライバシータランザクションが Ethereum上でどのように送信されるかを認証します。プールコントラクトはこれらのインターフェースを利用し、再定義はしません。

## 動機 (Motivation)

シールドプールは歴史的に、Zcash Orchard を EVM に適応させてきました（BN254 [[glossary/Groth16-proof|Groth16証明]]、埋め込み曲線 Pedersen コミットメント、Schnorr 支出承認、ECDH ノート暗号化など）。[[glossary/Shors-algorithm|ショアのアルゴリズム]]は、離散対数およびペアリングの前提を破壊します。個別に、Ethereum Foundation による BN254 のセキュリティ警告（2026年12月6日）は、BN254上の Groth16 に関する古典的な健全性の懸念を引き起こしています。約 1 億ドルのプライベート活動の規模において、健全な BN254 ベースの選択肢はもはや残されていません。

Ethereum は、プライバシプロトコルを主要な原動力として、STARK検証をオンチェーンで利用できるようにするため [[glossary/EIP-8288|EIP-8288]] [[glossary/leanpcs|leanPCS]] を優先しています（[ディスカッション](https://x.com/VitalikButerin/status/2130159061694119978)）。leanPCS は、[[glossary/trusted-setup|トラステッドセットアップ]]が不要であること、ペアリングスタックよりもクライアント側の証明生成が高速であること、そしてコンセンサス層と暗号技術および[[glossary/Formal-Verification|形式検証]]のツールチェーンを共有できるという利点をもたらします。

プライバシープールは、そのインターフェースを**使用しなければなりません（MUST）**。ペアリングおよび離散対数に基づく支出パスを削除し、ハッシュベースの所有権と ML-KEM ノート暗号化を標準化し、支出およびルート更新文を並行委員会や [[glossary/leanSPHINCS|leanXMSS]] [[glossary/Attestation|アテステーション]]レイヤーではなく、**[[glossary/EIP-8288|EIP-8288]] leanPCS** で検証します。このEIPは、ターゲットとなる暗号技術、オーナー文、暗号文フォーマット、およびプールが leanPCS および leanSPHINCS にどのようにバインドするかを定義します。

[ERC-8556- Draft](https://github.com/ethereum/ERCs/pull/2362)  
[EthMag:Post-Quantum Privacy Pool for Ethereum](https://ethereum-magicians.org/t/eip-8556-post-quantum-privacy-pool-for-ethereum/30705)

#### 更新履歴 (Update Log)

-   2026-12-09: 初期ドラフト、[Add ERC: Post-Quantum Privacy Pool (EIP-8288)](https://github.com/ethereum/ERCs/pull/2362)
-   2026-12-17: 証明システムを Cairo から Plonky3 に移行、コミット \[< [f9aae06](https://github.com/ethereum/ERCs/pull/2362/commits/f9aae0634d402d92e0e8defcdf37afbc64a61567)\>\]([https://github.com/ethereum/ERCs/pull/2362#pullrequestreview-6385378979](https://github.com/ethereum/ERCs/pull/2362#pullrequestreview-6385378979))
-   2026-12-17: ターゲットセキュリティレベルを 160 ビット超に引き上げ、コミット \[< [f9aae06](https://github.com/ethereum/ERCs/pull/2362/commits/f9aae0634d402d92e0e8defcdf37afbc64a61567)\>\]([https://github.com/ethereum/ERCs/pull/2362#pullrequestreview-6385378979](https://github.com/ethereum/ERCs/pull/2362#pullrequestreview-6385378979))

*1件の投稿 - 参加者 1 名*

[トピック全文を読む](https://ethresear.ch/t/erc-8556-post-quantum-privacy-pool-for-ethereum/26467)
