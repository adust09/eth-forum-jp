---
title: 'EIP-8530: ポスト量子コンセンサス署名'
original_title: 'EIP-8530: Post-Quantum Consensus Signatures'
source: magicians
source_name: Ethereum Magicians
source_url: >-
  https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592
author: jtraglia
date: '2026-12-03'
category: EIPs
tags:
  - eips
  - consensus
  - cryptography
  - post-quantum
  - signatures
  - staking
  - validators
topic_id: '30592'
translated_at: '2026-12-04'
translator: gemini-2.5-flash
---

> [!note] 原文
> [EIP-8530: Post-Quantum Consensus Signatures](https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592) — jtraglia (2026-12-03)

This [[glossary/EIP|EIP]] replaces the Boneh-Lynn-Shacham (BLS) signature scheme with the [[glossary/eXtended-Merkle-Signature-Scheme|eXtended Merkle Signature Scheme (XMSS)]] for consensus signatures. XMSS is a [[glossary/Hash-based-signatures|ハッシュベース署名]] that is believed to be [[glossary/Post-Quantum|ポスト量子 (PQ)]] secure. Because XMSS has no native aggregation, [[glossary/STARK|scalable transparent argument of knowledge (STARK)]] proofs replace [[glossary/aggregate-signatures|集約署名]]. Before the fork, validators and builders submit their XMSS keys through EIP-8483 post-quantum material registration. At the fork, those that registered switch to their XMSS keys, and those that did not are exited.

![](https://eips.ethereum.org/assets/images/favicon.png) [Ethereum Improvement Proposals](https://eips.ethereum.org/EIPS/eip-8530)

![](https://eips.ethereum.org/assets/images/eip-og-image.png)

### [EIP-8530: ポスト量子コンセンサス署名](https://eips.ethereum.org/EIPS/eip-8530)

BLSをXMSSに置き換える

*3 posts - 3 participants*

[Read full topic](https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592)
