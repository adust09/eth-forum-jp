---
title: 正しい鍵を復元した。では、私のスマートアカウントはどこにある？
original_title: I restored the right key. Where is my smart account?
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/i-restored-the-right-key-where-is-my-smart-account/26469
author: johba
date: '2026-12-18'
category: Applications
tags:
  - applications
  - account-abstraction
  - smart-contracts
  - ux
  - wallet
  - research
  - protocol-design
topic_id: '26469'
translated_at: '2026-12-20'
translator: gemini-2.5-flash
---

> [!note] 原文
> [I restored the right key. Where is my smart account?](https://ethresear.ch/t/i-restored-the-right-key-where-is-my-smart-account/26469) — johba (2026-12-18)

アリスは友人に新しい[[glossary/Smart-Account|スマートアカウント]]アドレスを渡し、ETHを受け取る。しかし、アカウントコントラクトがデプロイされる前にスマートフォンを紛失してしまう。

彼女は別のウォレットでフレーズを復元する。正しい鍵が導出され、正しいチェーンを確認したが、残高はゼロと表示される。

スマートアカウントのアドレスは、それをデプロイするファクトリーに依存する場合がある。送金自体は確認できるが、そのアドレスとアリスの鍵を結びつけるデプロイイベントは存在しない。

**より多くのウォレットが独自のファクトリーを出荷し、既存のファクトリーが置き換えられていく中で、復元を行うウォレットはどれを試すべきかをどのように知るのだろうか？**

たった1つのプロジェクトであっても、その未来を垣間見ることができる。私は同じローカルチェーン上で、Lean Accountの2つの連続したコミットを[テストした](https://github.com/johba37/erc-8499-reference-account/tree/0eaac93eda1f0bc0932401c51b49fd7c94562433/experiments/lean-restore)。同一の鍵とアカウントインデックス0であるにもかかわらず、2つのビルドは異なるアドレスを予測した。私は1つ目に資金を送り、2つ目だけをチェックするウォレットには何も表示されない。

元のウォレットとそのサーバーが消滅した場合、その支払いを見つけるために、あなたのウォレットにはフレーズ以外に何が必要になるだろうか？ また、いつ検索を止めればよいとどうやって判断するのだろうか？

*5件の投稿 - 3名の参加者*

[トピック全文を読む](https://ethresear.ch/t/i-restored-the-right-key-where-is-my-smart-account/26469)
