---
title: 'RPC標準 #39、2026年11月30日'
original_title: 'RPC Standards #39, November 30, 2026'
source: magicians
source_name: Ethereum Magicians
source_url: 'https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552'
author: system
date: '2026-11-29'
category: Protocol Calls & happenings
tags:
  - protocol-calls-and-happenings
  - execution-layer
  - networking
  - protocol-design
  - eip
  - gas
  - transactions
  - api-standards
  - debug-apis
topic_id: '30552'
translated_at: '2026-11-30'
translator: gemini-2.5-flash
---

> [!note] 原文
> [RPC Standards #39, November 30, 2026](https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552) — system (2026-11-29)

### 議題

承認されたクリーンアップ

-   [tcoratgerによる、引き出し額をuint64として型付けするプルリクエスト · Pull Request #1013 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1013)
-   [tcoratgerによる、承認chainIdと[[glossary/Async-nonce|Nonce]]をuint256とuint64として型付けするプルリクエスト · Pull Request #1015 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1015)
-   [tcoratgerによる、submit.yamlのトランザクションハッシュ例を修正するプルリクエスト · Pull Request #1016 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1016)
-   [tcoratgerによる、debug_getRawTransactionの要約を修正するプルリクエスト · Pull Request #1018 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1018)
-   [tcoratgerによる、[[glossary/getLogs|eth_getLogs]]の例を、そのフィルターと結果が一致するものに置き換えるプルリクエスト · Pull Request #1024 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1024)
-   [tcoratgerによる、engine_newPayloadV5の例の[[glossary/Block-Level-Access-Lists|ブロックアクセスリスト (BAL)]]を有効なエンコーディングに置き換えるプルリクエスト · Pull Request #1026 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1026)
-   [tcoratgerによる、バイトにおける偶数個の16進数字を要求するプルリクエスト · Pull Request #1023 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1023)
-   [tcoratgerによる、getPayloadV6の例で完全な[[glossary/blob|ブロブ]]とそのセル証明を使用するプルリクエスト · Pull Request #1029 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1029)
-   [tcoratgerによる、[[glossary/engineforkchoiceUpdated|forkchoiceUpdatedV4/V5]]およびengine_newPayloadV6の例を追加するプルリクエスト · Pull Request #1007 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1007)

小さなルールとスキーマの修正

-   [tcoratgerによる、カノニカルチェーン上でのみハッシュによるトランザクションを検索するプルリクエスト · Pull Request #1008 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1008)
-   [rorupuntouによる、[[glossary/ethsimulateV1|eth_simulateV1]]におけるプリコンパイルオーバーライドのブロックごとのスコープを明確にするプルリクエスト · Pull Request #981 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/981)
-   [Srizdebnathによる、失敗した[[glossary/ethsimulateV1|eth_simulateV1]]呼び出しでログを許可するプルリクエスト · Pull Request #1036 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1036)
-   [MysticRyuujinによる、ジェネシスブロック上での[[glossary/ethsimulateV1|eth_simulateV1]]ケースを追加するプルリクエスト · Pull Request #1009 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1009)
-   [rorupuntouによる、ethSimulate-move-to-address-itself-reference-38022を修正して実際のプリコンパイルを移動するプルリクエスト · Pull Request #984 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/984)
-   [ninglinLiuによる、[[glossary/txpool-namespace|txpool]]のcontent/inspectが[[glossary/blob|ブロブ]]トランザクションを省略する可能性があることを示すドキュメント修正 · Pull Request #965 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/965)
-   [magamongoによる、完全なuint64[[glossary/targetGasLimit|目標ガス制限]]デコーディングを明確にするプルリクエスト · Pull Request #898 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/898)
-   [LukaszRozmejによる、BadBlockにオプションの[[glossary/Block-Level-Access-Lists|ブロックアクセスリスト (BAL)]]を追加するプルリクエスト · Pull Request #955 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/955)

構造化ログとトレーサー

-   [MysticRyuujinによる、構造化ロガーで失敗ステップを定義するプルリクエスト · Pull Request #986 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/986)
-   [MysticRyuujinによる、[[glossary/callTracer|callTracer]]の出力と[[glossary/debugtraceCall|debug_traceCall]]を指定するプルリクエスト · Pull Request #855 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/855)
-   [MysticRyuujinによる、停止する構造化ログステップの[[glossary/debugtraceCall|debug_traceCall]]フィクスチャを追加するプルリクエスト · Pull Request #1040 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1040)
-   [qu0bによる、[[glossary/callTracer|callTracer]]とオペコードトレーサーに[[glossary/EIP-8037|EIP-8037]][[glossary/two-dimensional-gas|二次元ガス]]を追加するプルリクエスト · Pull Request #852 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/852)
-   [AnkushinDaniilによる、[[glossary/EIP-8141-frame-transactions|EIP-8141フレームトランザクション]]の[[glossary/callTracer|callTracer]]とtrace_*出力に関するドキュメント修正 · Pull Request #909 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/909)

eth_call、[[glossary/ethestimateGas|eth_estimateGas]]、[[glossary/ethsimulateV1|eth_simulateV1]]

-   [MysticRyuujinによる、宣言された箇所でのみエラーデータを許可するプルリクエスト · Pull Request #967 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/967)
-   [MysticRyuujinによる、[[glossary/ethestimateGas|eth_estimateGas]]と[[glossary/ethcreateAccessList|eth_createAccessList]]のデフォルトブロックとしてlatestを指定するプルリクエスト · Pull Request #921 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/921)
-   [MysticRyuujinによる、eth_call、[[glossary/ethestimateGas|eth_estimateGas]]、[[glossary/ethcreateAccessList|eth_createAccessList]]における[[glossary/state-override|ステートオーバーライド]]を指定するプルリクエスト · Pull Request #975 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/975)
-   [O1ahmadによる、[[glossary/ethestimateGas|eth_estimateGas]]における[[glossary/calldata-floor|EIP-7623コールデータフロア]]をカバーするテスト追加 · Pull Request #919 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/919)
-   [MysticRyuujinによる、[[glossary/ethsimulateV1|eth_simulateV1]]呼び出しのトランザクションタイプを指定するプルリクエスト · Pull Request #999 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/999)
-   [tcoratgerによる、eth_blobBaseFeeから次のブロックの[[glossary/blob|ブロブ]]ベースフィーを返すプルリクエスト · Pull Request #1004 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/1004)

新しいメソッドと提案

-   [bomanapsによる、[[glossary/ethgetLogsV2|eth_getLogsV2]]を追加するプルリクエスト · Pull Request #900 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/900)
-   [jxomによる、フレームトランザクション定義の機能追加 · Pull Request #907 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/907)
-   [ilitteriによる、[[glossary/EIP-8141-frame-transactions|EIP-8141フレームトランザクション]]シミュレーションメソッドを追加するプルリクエスト · Pull Request #894 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/894)
-   [manusw7による、[[glossary/ethgetRawTransactionBy-methods|eth_getRawTransactionBy* メソッド]]を仕様に追加するプルリクエスト · Pull Request #836 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/836)
-   [simsonrajによる、メソッドの仕様で義務付けられたエラーコードフィクスチャを追加するプルリクエスト · Pull Request #784 · ethereum/execution-apis · GitHub](https://github.com/ethereum/execution-apis/pull/784)

**会議時間:** 2026年11月30日月曜日 15:00 UTC (60分)

[GitHubイシュー](https://github.com/ethereum/pm/issues/2324)

*1投稿 - 1参加者*

[トピック全体を読む](https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552)
