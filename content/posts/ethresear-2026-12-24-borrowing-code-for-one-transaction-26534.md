---
title: 1回のトランザクションのためのコード借用
original_title: Borrowing code for one transaction
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/borrowing-code-for-one-transaction/26534'
author: Nero_eth
date: '2026-12-24'
category: Execution Layer Research
tags:
  - execution-layer
  - account-abstraction
  - eip
  - smart-contracts
  - evm
topic_id: '26534'
translated_at: '2026-12-25'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Borrowing code for one transaction](https://ethresear.ch/t/borrowing-code-for-one-transaction/26534) — Nero_eth (2026-12-24)

# **1回のトランザクションのためのコード借用**

*この記事は、[EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)および[EIP-7851](https://eips.ethereum.org/EIPS/eip-7851)に基づく「[No need to move out: from EOA to PQ in one transaction](https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495)」の続編です。*

前回の投稿では、最小限のデフォルトアカウントについて紹介しました。特別なコールバックのような追加機能をたまに必要とするユーザーは、必ずしも新しいウォレットに移行する必要はありません。[[glossary/Frame-Transactions|フレームトランザクション (Frame Transactions)]]を使用することで、アカウントは1回のトランザクションの間だけコードを借用することができます。

## **仕組み**

`SETSELFDELEGATE` は、フレームの終了時にアカウントのデリゲーションポインタを変更します。次のフレームではすでに新しいコードが実行されるため、アカウントは1つのトランザクション内でコードを複数回切り替えることができます。

> これは、デリゲーションがトランザクションの終了時にのみ適用される他のトランザクションタイプとは異なります。

## **EOAからのフラッシュローン**

[[glossary/ERC-3156|ERC-3156]]のフラッシュローンでは、借り手が `onFlashLoan` を実装している必要があります。EOAは、これを実装している共有コントラクトに一時的にデリゲーションを行うことができます：

```
0  PROOF   LEANSPHINCS_VERIFIER   authenticate
1  VERIFY  sender                 approve
2  SENDER  sender                 delegate to FLASH_BORROWER
3  SENDER  lender                 flashLoan(...)
4  SENDER  sender                 delegate back to DEFAULT_ACCOUNT
```

アカウントはヘルパーコントラクトを介さず、それ自身が借り手となります。フレーム2〜4はアトミックなバッチを形成し、何らかの失敗があれば元のデリゲーションに戻されます。キーはキーストア内で一切変更されません。

## **その他のユースケース**

同様のパターンは、Uniswapのスワップコールバック、NFTの受信、あるいはデフォルトのコードでまだサポートされていないカスタムの `isValidSignature` ロジックの一時的なサポートにも機能します。

最後のフレームでは、アカウントが依然としてNFTを所有していることや、1 ETHを超えて使用していないことを確認し、そうでない場合はバッチをリバートすることも可能です。同様に、アカウントは恒久的に切り替える前に、新しいウォレットをテストすることができます。

## **コストと制限**

コードの往復の切り替えには約18,200ガスのコストがかかります。借用したコードはアカウントの残高やストレージにフルアクセスできるため、元に戻す方法を実装している必要があります。

これは、アカウント自身が開始したトランザクションに対してのみ機能します。着信コールに対しては、アカウントはそのコード内に必要な機能を引き続きサポートしている必要があります。

*2件の投稿 - 2人の参加者*

[トピック全文を読む](https://ethresear.ch/t/borrowing-code-for-one-transaction/26534)
