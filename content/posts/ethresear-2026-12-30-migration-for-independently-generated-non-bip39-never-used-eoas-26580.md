---
title: BIP39非依存かつ未使用のEOAに対する移行について
original_title: Migration for Independently-Generated Non-BIP39 & Never Used EOAs
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/migration-for-independently-generated-non-bip39-never-used-eoas/26580
author: MaverickChow
date: '2026-12-30'
category: Uncategorized
tags:
  - post-quantum
  - cryptography
  - validators
  - eip
  - security
topic_id: '26580'
translated_at: '2026-12-31'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Migration for Independently-Generated Non-BIP39 & Never Used EOAs](https://ethresear.ch/t/migration-for-independently-generated-non-bip39-never-used-eoas/26580) — MaverickChow (2026-12-30)

以下の特徴をすべて満たすアドレスについて：

1. ニーモニックフレーズを使用せず単体で生成された秘密鍵＋パブリックアドレス（非BIP39）。
2. 生のデータであり、独立かつCSPRNG（暗号学的疑似乱数生成器）によって生成されたもの。
3. 出金トランザクションに一度も使用されていない（nonceが0）。

**ECDSA凍結（極端な事態）が発生した場合、このようなアドレスを[[glossary/Post-Quantum|ポスト量子（PQ）]]アドレスに移行することは可能でしょうか？**

**言い換えれば、そのような非ニーモニックアドレスが一度も使用されていない場合、それらを対象とした[[glossary/STARK|STARK]]プルーバー／回路は用意されるのでしょうか？**

もし所有権がBIP39またはニーモニックベースの構造に完全に強制される場合、ECDSAが陳腐化したポスト量子未来において、もしBIP39自体も最終的に突破された場合（ハッキングされたニーモニックベースのマスターシードによって、リンクまたは派生した何十億ものアドレスへのアクセスが一網打尽に奪われる場合）、ブロックチェーンはどうなってしまうのでしょうか？

生の、独立して生成された、非BIP39かつ未使用のアドレスに対してもポスト量子保護を許可することは極めて重要である可能性があります。それにより、将来的な量子ベースのハッキングが発生した場合でも、数え切れないほどの何十億ものアドレスが一網打尽に危険に晒されることを防ぐことができます。また、他のすべてが突破された際にも、独立して非BIP39で生成されたアドレスは救済のチャンスを維持でき、被害や損失を何十億、何兆、何京ものアドレスにわたるのではなく、単一のアドレスへと厳格にコンパートメント化（区画化）することが可能になります。

*1 post - 1 participant*

[Read full topic](https://ethresear.ch/t/migration-for-independently-generated-non-bip39-never-used-eoas/26580)
