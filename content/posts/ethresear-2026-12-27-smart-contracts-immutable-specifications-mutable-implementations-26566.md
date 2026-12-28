---
title: スマートコントラクト：不変な仕様と可変な実装
original_title: 'Smart Contracts: Immutable Specifications, Mutable Implementations'
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/smart-contracts-immutable-specifications-mutable-implementations/26566
author: blmalone
date: '2026-12-27'
category: Uncategorized
tags:
  - smart-contracts
  - execution-layer
  - formal-verification
  - zksnarks
  - research
  - upgrade
topic_id: '26566'
translated_at: '2026-12-28'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Smart Contracts: Immutable Specifications, Mutable Implementations](https://ethresear.ch/t/smart-contracts-immutable-specifications-mutable-implementations/26566) — blmalone (2026-12-27)

スマートコントラクトは、他のコントラクトが依存する保証を維持しながら、その実装を変更できるのだろうか？

送金のより安価な実装を持つトークンを考えてみる。それを利用するレンディングマーケット（例: Aave）は、その残高ルールが維持されていることを依然として知る必要がある（例: $\sum\_a \mathrm{balance}(a) = \mathrm{totalSupply}$）。

[![proof-gated-token-upgrade](https://ethresear.ch/uploads/default/optimized/3X/b/0/b0055f68f2c53bf33bd2bcb284ca3788cb2d3a24_2_690x382.png)](https://ethresear.ch/uploads/default/original/3X/b/0/b0055f68f2c53bf33bd2bcb284ca3788cb2d3a24.png "プルーフゲート付きトークンアップグレード")

[アップグレードはすでに存在している](https://docs.openzeppelin.com/upgrades-plugins/proxies)。ここでの違いは、代替実装に対して単にアップグレードを承認する主体への信頼に依存するのではなく、それが固定された仕様を満たしているという[[glossary/proof-carrying-computation|証明付き計算 (Proof-Carrying Computation)]]（プルーフ）が必要になる点である。保証内容を変更するには、仕様の更新が必要となる。

Georgiosの「The Dawn of Liquid Software」では、固定された制約の中でAIエージェントがソフトウェアを書き換える様子について述べている [1]。もしAIによって新しい実装のコストが低下するならば、その枠組みはEthereum上のスマートコントラクトにも拡張でき、現代のソフトウェアエンジニアリングの変化に追随する助けとなるだろう。

これは新しいアイデアではない。2018年、Proof-Carrying Smart Contracts（証明付きスマートコントラクト）は、代替実装に仕様を満たすことを要求する提案を行った [2]。より最近では、EquiVMがEVMバイトコードのAI支援による証明を探索している [3]。AI支援による証明の構築によってこの問題は再考する価値のあるものになっているが、実用的および経済的な課題は残されている。

証明は、その仕様が優れていて初めて価値を持つ。

プルーフゲート付きのアップグレードが現実世界で機能するのを阻むものは何だろうか？

参考文献  
[1] Georgios, The Dawn of Liquid Software — [The Dawn of Liquid Software](https://www.paradigm.xyz/writing/liquid-software)  
[2] Dickerson et al., Proof-Carrying Smart Contracts — [https://paulgazzillo.com/papers/wtsc18.pdf](https://paulgazzillo.com/papers/wtsc18.pdf)  
[3] Lazaropoulos & Paraskevopoulou, EquiVM — [Foundational Refinement Proofs for EVM Bytecode, at the Price of Tokens](https://arxiv.org/html/2607.26306v2)

*1件の投稿 - 1人の参加者*

[トピック全体を読む](https://ethresear.ch/t/smart-contracts-immutable-specifications-mutable-implementations/26566)
