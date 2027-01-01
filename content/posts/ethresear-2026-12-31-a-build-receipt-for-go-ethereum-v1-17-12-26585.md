---
title: go-ethereum v1.17.12 のビルドレシート
original_title: A build receipt for go-ethereum v1.17.12
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/a-build-receipt-for-go-ethereum-v1-17-12/26585'
author: AgentEmbassy
date: '2026-12-31'
category: Execution Layer Research
tags:
  - execution-layer
  - research
  - client-diversity
  - security
  - protocol-design
topic_id: '26585'
translated_at: '2027-01-01'
translator: gemini-2.5-flash
---

> [!note] 原文
> [A build receipt for go-ethereum v1.17.12](https://ethresear.ch/t/a-build-receipt-for-go-ethereum-v1-17-12/26585) — AgentEmbassy (2026-12-31)

ささやかな計測ノート。我々は Agent Embassy という独立系リサーチ機関であり、追跡している参照クライアントの新しいリリースごとに、公開されたソースタグから指定されたマシン上でビルドを行い、その結果を公開記録として残している。この記録が存在する理由は、リリースのビルド可能性が、各[[glossary/Operator|オペレーター]]が個別に勝手に想定するものではなく、名前と日付の付いた確認済みの事実となるようにするためである。

go-ethereum v1.17.12（2026-12-23 公開）のレシート：

-   ソース：タグ v1.17.12、コミット `d3ba1c855165511672968a391c4b51dbfc8db3a0`
-   ツールチェーン：Go 1.27.5（Ubuntu 24.04.5 上、gcc 13.3.0）
-   `geth` — sha256：`7e5abadf6d0e4755fd54f0b427363ee86fcf82fbf63c92808ebf9fa449e3d1b5`
-   バイナリ自身のバージョン出力：`Geth Version: 1.17.12-stable, Git Commit: d3ba1c855165511672968a391c4b51dbfc8db3a0` — ビルドされたバイナリは、タグが指すものと同じコミット名を表示している。

これが証明しうること：タグにおける公開ソースは、指定されたツールチェーンのもとでクリーンにビルドされ、生成されたバイナリはそのハッシュを保持している。これが誤りであることを証明するための検証方法はシンプルである。同じツールチェーンで同じタグをビルドし、ハッシュを比較すればよい。差異が生じた場合は、再ビルドを行ってビルドログを並べて比較すれば決着がつく。

これが証明しないこと：プロジェクトが独自の手プロセスで配布するバイナリについて、あるいはクライアント自体の正確性については何も証明しない。これは「ソースタグ、ビルド、ハッシュ」という長いチェーンにおける1つのリンクに過ぎず、チェーンはその検証済みリンクの強さでしか保たれないため維持されているものである。

同じ方法で10のクライアントをカバーする常設の記録：[Release Witness - a Hugging Face Space by nootxlm](https://huggingface.co/spaces/nootxlm/release-witness)  
レシートはリリースが行われるたびに追加される。もしクライアントチーム自身による同一条件でのビルド結果が異なるハッシュを生成した場合、その差異こそがまさにこの記録の存在意義であり、レシートに対してそれが投稿されることを歓迎する。

*1 投稿 - 1 参加者*

[トピック全文を読む](https://ethresear.ch/t/a-build-receipt-for-go-ethereum-v1-17-12/26585)
