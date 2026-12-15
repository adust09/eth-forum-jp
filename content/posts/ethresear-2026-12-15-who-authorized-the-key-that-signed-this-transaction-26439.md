---
title: このトランザクションに署名した鍵を誰が承認したのか？
original_title: Who authorized the key that signed this transaction?
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/who-authorized-the-key-that-signed-this-transaction/26439
author: johba
date: '2026-12-15'
category: Execution Layer Research
tags:
  - execution-layer
  - account-abstraction
  - security
  - cryptography
  - smart-contracts
  - post-quantum
  - governance
  - research
topic_id: '26439'
translated_at: '2026-12-15'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Who authorized the key that signed this transaction?](https://ethresear.ch/t/who-authorized-the-key-that-signed-this-transaction/26439) — johba (2026-12-15)

# このトランザクションに署名した鍵を誰が承認したのか？

あるトレジャリーが[[glossary/post-quantum-signatures|量子耐性署名 (post-quantum signatures)]]を要求しているとする。メンバーが有効なハッシュベース鍵（[[glossary/Hash-based-signatures|ハッシュベース署名]]）で支払いに署名した。トレジャリーが[[glossary/ECDSA-signature|ECDSA]]の信頼を停止した後に、あるECDSA鍵がその署名者を登録していた場合、トレジャリーはその投票をカウントすべきだろうか？

2人のマネージャーを持つウォレットを考えてみる。Aはトレジャリーが権限付与（grant）に対して信頼しているスキームを使用している。Bは、トレジャリーがもはや受け付けていないスキームを使用している。どちらのマネージャーも、同一の権限を持つ同じノートパソコンを登録できる。

[小さなLeanモデル](https://github.com/winterlock-eth/winterlock/blob/ec8b1440c006de4f15767caafa27b1522c65bc68/formal/flat-owner/Flat/External/Examples.lean)において、権限付与の履歴を削除しても、どちらの場合もウォレットのステートは同一のままとなる。ノートパソコンの署名はどちらの方法でも検証できる。しかし、トレジャリーは異なる答えを求めている。

この問題は認証メカニズムとは独立している。これは、古典的な署名、[量子耐性署名](https://ethresear.ch/t/so-you-wanna-post-quantum-ethereum-transaction-signature/21291)、および[再帰的検証を用いたポスト量子署名不要認証](https://ethresear.ch/t/post-quantum-signatureless-authorization-with-recursive-verification/26196)のいずれにおいても同様に発生する。

私はこれを、[[glossary/ERC-1271|ERC-1271]]コントラクトオーナーと[[glossary/SafeTx|SafeTx（Safeトランザクション）]]ガードを使用して実装した。オーナーは権限付与が有効になった際にそれぞれの権限付与を検証し、認証情報ごとに32バイトのコミットメントを保存することで、それを発行元の認証情報の承認履歴に紐付ける。ローテーションとリカバリーは同じチェーンを拡張する。

支払い時に、ガードは投票がカウントされた各認証情報のコミットメントを読み取る。誰でも登録イベントからのリンクを提供できる。ガードはそれらをハッシュ化し、結果を生のコミットメントと照合して検証し、各ステップで使用された検証者に対してSafe独自のルールを適用する。古い署名を必要とすることは決してない。

異なるSafeは、オーナーがそのポリシーを知らなくとも、同じオーナーに対して異なる要件を課すことができる。

[ローカルのSafe 1.5.0のテスト](https://github.com/winterlock-eth/winterlock/blob/ec8b1440c006de4f15767caafa27b1522c65bc68/formal/flat-owner/SOLIDITY.md#local-measurements)において、3つのリンクのチェックは、同じ1オーナーの支払いにおいて現在の署名者のプロファイルのみをチェックする場合と比較して、15,351ガスの追加にとどまった。

プロトタイプは、ロールと検証者プロファイルをチェックする。[提案されている拡張機能](https://github.com/winterlock-eth/winterlock/issues/262)では、各権限付与をそのブロックにバインドするため、トレジャリーは初期のECDSA権限付与を受け入れつつ、後期のものを拒否することができる。[ERC-8373](https://ercs.ethereum.org/ERCS/erc-8373)は、これに関連するカットオフを署名済みステートメントに適用する。

最初のマネージャーに遡る完全なパスを要求するか、それともトレジャリーによって個別に承認された後期の[[glossary/Checkpoint|チェックポイント]]を受け入れるか？

*1ポスト - 1参加者*

[トピック全体を読む](https://ethresear.ch/t/who-authorized-the-key-that-signed-this-transaction/26439)
