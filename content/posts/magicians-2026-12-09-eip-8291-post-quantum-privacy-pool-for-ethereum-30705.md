---
title: 'EIP-8291: イーサリアム向けポスト量子プライバシープール'
original_title: 'EIP-8291: Post-Quantum Privacy Pool for Ethereum'
source: magicians
source_name: Ethereum Magicians
source_url: >-
  https://ethereum-magicians.org/t/eip-8291-post-quantum-privacy-pool-for-ethereum/30705
author: Cyimon
date: '2026-12-09'
category: EIPs
tags:
  - eips
  - erc
  - eip
  - privacy
  - cryptography
  - zk
  - starks
  - layer2
  - smart-contracts
topic_id: '30705'
translated_at: '2026-12-10'
translator: gemini-2.5-flash
---

> [!note] 原文
> [EIP-8291: Post-Quantum Privacy Pool for Ethereum](https://ethereum-magicians.org/t/eip-8291-post-quantum-privacy-pool-for-ethereum/30705) — Cyimon (2026-12-09)

**Author:** PLabs ([@PLabs4](https://github.com/PLabs4)), Cyimon ([@Cyimon](https://github.com/Cyimon)) · **Status:** [[glossary/Draft|Draft]] · **Type:** [[glossary/Standards-Track-proposal|Standards Track]] · **Category:** [[glossary/EIP-Editor|Core]] · **Created:** 2026-12-09 · **Requires:** [[glossary/EIP-8288|EIP-8288]]

**Description:** ハッシュベース鍵、STARK証明、ハッシュベースコミットメント、格子ベース共有鍵生成によるポスト量子シールドプール。

**Related:** [EIP-8288 Magicians](https://ethereum-magicians.org/t/eip-8288-frame-type-for-pq-sig-and-stark-aggregation/28723) · [[glossary/EIP-8288|EIP-8288]] · Paper (informative metrics): [Post-Quantum Privacy Protocols on Ethereum](https://github.com/PLabs4/AwesomePrivacyOnEthereum/blob/main/pq-privacy-protocol-on-ethereum-en.pdf)

* * *

このドラフトでは、イーサリアムのシールドプールに向けた**ポスト量子アップグレード (Post-quantum switch)**を規定します。これは [[glossary/EIP-8288|EIP-8288]] の `leanPCS`（STARK検証）および `leanSPHINCS`（外部トランザクション認証）を利用します。プールコントラクトはそれらのインターフェースを利用するものであり、再定義するものではありません。

* * *

## 概要 (Abstract)

この [[glossary/EIP|EIP]] は、イーサリアムのシールドプールに向けた**ポスト量子 (PQ) アップグレード**を規定します。BN254 Groth16、曲線 Pedersen コミットメント、Schnorr 支出承認、ECDH [[glossary/ZK-UTXO-note|ノート]]暗号化を以下の方式に置き換えます。

1.  **ハッシュベース鍵** — [[glossary/ZK-UTXO-note|ノート]]の支出およびビュー用のマテリアルは、離散対数スカラーではなく、Cairo Poseidon (`ak`, `ivk`, `pk_d`) を用いて導出されます。
2.  **STARKベースの証明** — Stwo で証明され、[[glossary/EIP-8288|EIP-8288]] `leanPCS` を通じてオンチェーンで検証される Cairo 所有者ステートメント。
3.  **ハッシュベースのコミットメント** — Cairo Poseidon 上の[[glossary/ZK-UTXO-note|ノート]]コミットメント、[[glossary/nullifier|ナリファイア]]、および [[glossary/Merkle-Patricia-Trie|Merkle]] / 凍結ツリー。
4.  **格子ベースの共有鍵生成** — [[glossary/ZK-UTXO-note|ノート]]暗号化のための ML-KEM-768 [[glossary/key-encapsulation-mechanism|KEM]] カプセル化。平文の保護には ChaCha20-Poly1305 が使用されます。

この EIP は [[glossary/EIP-8288|EIP-8288]] を**必要とします**。`leanPCS` は支出およびルート更新の STARK を検証し、`leanSPHINCS` はプライバシータランザクションがイーサリアム上でどのように提出されるかを認証します。プールコントラクトはこれらのインターフェースを利用するものであり、再定義するものではありません。

## 動機 (Motivation)

シールドプールはこれまで、Zcash Orchard を [[glossary/EVM|EVM]] に適応させてきました：BN254 [[glossary/Groth16-proof|Groth16]] 証明、埋め込み曲線 Pedersen コミットメント、Schnorr 支出承認、ECDH [[glossary/ZK-UTXO-note|ノート]]暗号化です。[[glossary/Shors-algorithm|ショアのアルゴリズム]]は離散対数およびペアリングの仮定を破ります。個別に、イーサリアム財団による BN254 のセキュリティ警告（2026年12月6日）は、BN254 上の Groth16 に関する古典的な健全性の懸念を提起しています。約 1 億ドルのプライベートアクティビティの規模において、健全な BN254 ベースの選択肢はもはや残されていません。

イーサリアムは [[glossary/EIP-8288|EIP-8288]] `leanPCS` を優先しており、プライバシープロトコルを主要な原動力としてオンチェーンで STARK 検証を利用できるようにしています（[ディスカッション](https://x.com/VitalikButerin/status/2130159061694119978)）。`leanPCS` が提供する利点は以下の通りです：[[glossary/trusted-setup|トラステッドセットアップ]]が不要、ペアリングスタックよりもクライアント側の証明生成が高速、そしてコンセンサス層と共通の暗号および[[glossary/Formal-Verification|形式検証]]ツールチェーンを持つことです。

プライバシープールは、そのインターフェースを**使用しなければなりません（MUST）**: ペアリングおよび離散対数ベースの支出パスを削除し、ハッシュベースの所有権と ML-KEM [[glossary/ZK-UTXO-note|ノート]]暗号化を標準化し、支出およびルート更新のステートメントを、並行する委員会や leanXMSS アテステーションレイヤーではなく、**[[glossary/EIP-8288|EIP-8288]] `leanPCS`** で検証します。この EIP は、ターゲットとなる暗号、所有者ステートメント、暗号文のフォーマット、およびプールが `leanPCS` や `leanSPHINCS` とどのように結びつくかを定義します。

[EIP-8291- Draft](https://github.com/ethereum/EIPs/pull/12878)

*3 posts - 3 participants*

[Read full topic](https://ethereum-magicians.org/t/eip-8291-post-quantum-privacy-pool-for-ethereum/30705)
