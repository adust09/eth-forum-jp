---
title: 使用時バーン決済と、貢献に対する報酬付与のための検証可能なAIジャッジ
original_title: Burn-on-use payments and a verifiable AI judge for rewarding contributions
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412
author: rafajaw
date: '2026-12-12'
category: Economics
tags:
  - economics
  - mechanism-design
  - ai-agents
  - governance
  - research
topic_id: '26412'
translated_at: '2026-12-13'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Burn-on-use payments and a verifiable AI judge for rewarding contributions](https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412) — rafajaw (2026-12-12)

Public goods are underfunded because nobody can charge for them, and every seller has an incentive to push, lock in and build things to break. I’ve been working on a design that attacks both.

パブリックグッズ（公共財）は、誰も料金を徴収できず、すべての売り手が押し付け、ロックインし、壊れるようなものを構築するインセンティブを持つため、資金不足に陥っています。私は、その両方の課題に対処する設計に取り組んできました。

**Mechanism.** Contributors to a network service (code, design, capital) receive newly minted coins in proportion to the value their contribution adds, net of harm. Contributions are committed with [[glossary/commitreveal-step|コミット・リビール方式（コミット・リビールステップ）]], so nobody can front-run an idea. Prices of services are set by holders. Services are paid only in that coin, and **every payment is burned**. Nobody receives revenue, so nobody profits from persuasion, lock-in or planned obsolescence. The only reason to use a service is that it’s useful.

**メカニズム:** ネットワークサービスへのコントリューター（コード、デザイン、資本の提供者）は、その貢献がもたらした付加価値（害悪を差し引いた純額）に比例して、新しくミントされたコインを受け取ります。貢献内容はコミット＆リビール方式でコミットされるため、誰もアイデアをフロントランニング（先回り）することはできません。サービスの価格は保有者によって設定されます。サービスの支払いはそのコインのみで行われ、**すべての支払いはバーン（焼却）されます**。誰も収益を受け取らないため、説得、ロックイン、計画的陳腐化によって利益を得る者はいません。サービスを利用する唯一の理由は、それが有用であるからです。

**Valuation.** The bottleneck has always been valuing contributions: committees are slow and votes turn into politics. An AI model can compare a contribution against everything that exists, detect plagiarism and estimate value and harm. But an AI judge only works if anyone can rerun its decision and prove it wrong. I’m building that piece: Kanonic runs a frontier open-weights model (Kimi K3.1) deterministically, so any output can be challenged with a [[glossary/dispute-game|紛争解決ゲーム]] and settled by a referee that never holds the weights.

**評価:** ボトルネックは常に貢献の評価にありました。委員会は動きが遅く、投票は政治的なものになってしまいます。AIモデルを使用すれば、既存のあらゆるものと貢献を比較し、盗作を検出し、価値と害悪を推定することができます。しかし、AIジャッジが機能するのは、誰もがその決定を再実行し、誤りを証明できる場合のみです。私はそのパーツを構築しています。Kanonicは、フロンティアオープンウェイトモデル（Kimi K3.1）を決定論的に実行するため、どのような出力に対しても[[glossary/ZK-Fraud-Proof|ZK不正証明]]で異議を申し立て、ウェイトを一切保持しないレフェリーによって決着させることができます。

**Open questions I’d like input on:**

**意見を募りたい未解決の課題:**

1.  Mint/burn equilibrium: what rule ties issuance to consumption so the coin doesn’t inflate away?
2.  Gaming the judge: is a sampled human jury plus bonded challenges enough to bound manipulation?
3.  Delayed value: pay part now and the rest later based on measured use?

1. ミントとバーンの均衡: コインがインフレによって価値を失わないように、発行量を消費量に結びつけるルールとはどのようなものか？
2. ジャッジのゲーミング: サンプリングされた人間の陪審員とボンド付きのチャレンジの組み合わせで、不正操作を抑えるのに十分か？
3. 遅延価値: 測定された利用状況に基づき、一部を今支払い、残りを後で支払うべきか？

Closest related work I know: Deep Funding (AI-assisted allocation with human spot checks, scoped to Ethereum’s own dependency graph), Optimism RetroPGF, burn-and-mint designs. The differences here: it’s general-purpose (any service, any kind of contribution, not one ecosystem’s dependencies), it’s paid by newly minted coins rather than a fixed pool, and burning payments removes the incentive to sell at all.

私が知る中で最も関連性の高い先行研究には、Deep Funding（人間のスポットチェックを伴うAI支援型配分。イーサリアム自身の依存関係グラフにスコープを限定）、Optimism RetroPGF、バーン・アンド・ミント設計があります。本アプローチの違いは、汎用的である点（特定の生態系の依存関係にとどまらず、あらゆるサービス、あらゆる種類の貢献を対象とする）、固定プールではなく新しくミントされたコインによって支払われる点、そして支払いをバーンすることで売却するインセンティブが完全になくなる点にあります。

Longer write-up: [An economy where nobody profits from selling you anything — Rafael Werlang](https://rafaelwerlang.com/posts/nobody-profits/)

詳細な解説: [誰もあなたに何かを売ることで利益を得ない経済 — Rafael Werlang](https://rafaelwerlang.com/posts/nobody-profits/)

*1 post - 1 participant*

*1投稿 - 1参加者*

[Read full topic](https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412)

[トピック全文を読む](https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412)
