---
title: Execution Chain Proofs
aliases:
  - 実行チェーン証明 (Execution Chain Proofs)
tags:
  - glossary
date: '2026-12-25'
---

**実行チェーン証明 (Execution Chain Proofs)**

EIP-8440で提案されている、実行レイヤーのチェーン同期を定数時間で行うための仕組みです。ノードは単一の再帰的証明を検証することで、ヘッドビーコンブロックから証明の起点までの全てのペイロードの有効な実行と、それらのビーコンチェーンへのバインディングを確立できます。これにより、過去のブロックの再実行が不要になります。

## 関連用語

- [[glossary/recursive-proof|recursive proof]]
- [[glossary/execution-layer|execution layer]]
- [[glossary/beacon-chain|beacon chain]]

## この用語を使っている記事

- [[posts/ethresear-2026-12-22-light-clients-after-the-sync-committee-verifying-pq-orbit-core-votes-directly-26515|同期委員会以降のライトクライアント：PQ Orbitのコア投票を直接検証する]]（2026-12-22）

## 元の表記（英語）

(なし)
