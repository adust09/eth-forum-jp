---
title: ポスト量子鍵によるノード識別
original_title: Identifying nodes with post-quantum keys
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/identifying-nodes-with-post-quantum-keys/26386'
author: adust09
date: '2026-12-09'
category: Networking
tags:
  - networking
  - consensus
  - p2p
  - cryptography
  - post-quantum
  - client-diversity
topic_id: '26386'
translated_at: '2026-12-10'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Identifying nodes with post-quantum keys](https://ethresear.ch/t/identifying-nodes-with-post-quantum-keys/26386) — adust09 (2026-12-09)

Author: [@adust09](https://ethresear.ch/u/adust09) from [Nyx Foundation](https://nyx.foundation/en/)  
Thank you to Felix Lange(EF) and Manu Sheel Gupta (libp2p) for their support.

## TL;DR

- この提案は、[[glossary/ENR|ENR]] から署名を削除し、代わりに専用の [[glossary/ML-DSA|ML-DSA]] ホスト鍵への 32 バイトのコミットメントを持つ署名なしレコードを使用するというものです。
- ピアの検証は、ダイヤル前にコミットメントから期待される [[glossary/libp2p-Peer-ID|libp2pピアID]] を導出し、提示されたホスト鍵の一致を確認し、[[glossary/libp2p|libp2p]] の [[glossary/TLS-CertificateVerify|TLSハンドシェイク]] 中に `CertificateVerify` によって所有権を確認することで行います。
- 置き換えは、アイデンティティ鍵 → TLS鍵 → ENR の順序で進められます。

## 1. 現在の仕様とポスト量子 (Post-Quantum) への移行が必要な部分

Ethereumの[[glossary/Consensus-Layer|コンセンサス層]] (CL) クライアントは、discv5 を通じてノードを発見し、[[glossary/libp2p|libp2p]] を介して接続します。まずは以前の[インベントリ](https://ethresear.ch/t/inventory-of-pq-p2p-migrations-in-the-consensus-layer/26183)を参照してください。

ENR を使用した現在のノード接続は、2 つの番号付きステージで機能します。

1. **ダイヤル前。** [[glossary/CL-networking-specification|CLネットワーク仕様]] で定義された v4 アイデンティティスキームは、[[glossary/ENR|Ethereumノードレコード]] (ENR) に圧縮された secp256k1 公開鍵を配置します。クライアントは、その鍵から期待される [[glossary/libp2p-Peer-ID|Peer ID]] を導出できます。
2. **接続時。** [[glossary/libp2p-TLS-specification|libp2p TLSハンドシェイク]] 中に、クライアントは証明書拡張で認可されたホスト鍵が証明書の鍵を承認していることを検証します。ホスト鍵から [[glossary/libp2p-Peer-ID|Peer ID]] を導出し、期待される ID と比較します。証明書のフィンガープリントは [[glossary/libp2p-Peer-ID|Peer ID]] ではありません。

[![pq-enr-owner-enr-limit](https://ethresear.ch/uploads/default/original/3X/d/1/d165cbbb2550481818a52411ee2b8d8322f072b3.png)](https://ethresear.ch/uploads/default/original/3X/d/1/d165cbbb2550481818a52411ee2b8d8322f072b3.png "pq-enr-owner-enr-limit")

> *図 1. ブートノード ENR から証明書チェックまでの 5 つのステップ。発見 (discv5) と [[glossary/libp2p|libp2p]] は、異なる鍵交換を行う別々のセッションです。*

現在でも、単一の secp256k1 ネットワーク鍵が 3 つの異なる役割を担っています（図 2）。

[![The beacon node's networking key determines its discovery and libp2p identities. Validator signing keys are separate.](https://ethresear.ch/uploads/default/optimized/3X/0/e/0e9a0e4d7bcd2634b8718474f82d24923379e54d_2_596x500.png)](https://ethresear.ch/uploads/default/original/3X/0/e/0e9a0e4d7bcd2634b8718474f82d24923379e54d.png "The beacon node's networking key determines its discovery and libp2p identities. Validator signing keys are separate.")

> *図 2. ビーコンノード ID と [[glossary/libp2p-Peer-ID|libp2pピアID]] は、同じ古典的鍵から導出される異なる識別子です。右側のバリデータ署名鍵は関与しません。*

1. **ENR 署名。** レコードが中継されて到着した場合でも、秘密鍵がレコードの内容に署名し、対応する公開鍵がそれを検証します。
2. **discv5 ノード ID。** discv5 ノード ID は公開鍵から導出され、ディスカバリーはこのノード ID によってノードを識別します。
3. **[[glossary/libp2p-Peer-ID|libp2p Peer ID]]。** ENR に含まれる同じ公開鍵から、[[glossary/libp2p|libp2p]] の導出規則に従って、クライアントは期待する [[glossary/libp2p-Peer-ID|Peer ID]] を導出します。ダイアラーは、アプリケーション接続を開く際に、認証されたピアをこの [[glossary/libp2p-Peer-ID|Peer ID]] と比較します。

ここで、ENR はノードの署名済み連絡先レコードであり、ノードのアイデンティティと連絡先アドレスを他のノードに伝えます。レコードを中継する者は、その内容を保証することを信頼されていません。しかし、[[glossary/EIP-778|EIP-778]] 仕様ではレコード全体が 300 バイトに制限されており、数キロバイトに及ぶポスト量子（[[glossary/Post-Quantum|PQ]]）署名を単純に現在の署名の代わりに用いることはできません。

[![pq-enr-owner-enr-limit](https://ethresear.ch/uploads/default/original/3X/d/1/d165cbbb2550481818a52411ee2b8d8322f072b3.png)](https://ethresear.ch/uploads/default/original/3X/d/1/d165cbbb2550481818a52411ee2b8d8322f072b3.png "pq-enr-owner-enr-limit")

## 2. 実行レイヤー (EL) 側のアプローチ

2026 年 11 月 20 日、[[glossary/EIP-778|EIP-778]] の作者である Felix Lange は、[署名を削除し](https://github.com/ethereum/devp2p/issues/294)、公開鍵をそのハッシュに置き換えることを提案しました。レコード内に公開鍵がない場合、discv5 はノード鍵に対して従来の [[glossary/ECDH|ECDH]] を実行できなくなります。その代わりに Felix は、[[glossary/ML-KEM-768|ML-KEM-768]] を使用する TLS ハンドシェイクを伴う QUIC データグラムを提案しています。鍵交換を変更するだけでは、ピアの認証にはなりません。

例えば、アリスがすでにキャロルの鍵を知っていると仮定します。ボブはアリスに、キャロルが新しいアドレスに移動したと伝えます。

[![pq-enr-fig3-sequence](https://ethresear.ch/uploads/default/optimized/3X/1/f/1fac181b50c65da67874265318c45c30e75c42f0_2_623x500.png)](https://ethresear.ch/uploads/default/original/3X/1/f/1fac181b50c65da67874265318c45c30e75c42f0.png "pq-enr-fig3-sequence")

> *図 3. シーケンス番号が高いことは、有効な署名済みレコードを順序付けるためのヒントにすぎず、キャロルが署名なしレコードを発行したことの証明ではありません。ピアはその認証された接続上で現在の ENR を返します。*

違いは、アリスがいつその更新を信頼できるかという点にあります。現在のスキームでは、アリスはキャロルがオフラインのままでもキャロルの署名を検証できます。この提案の下では、レコードを採用する前にキャロルに確認を取る必要があります。

## 3. コンセンサス層 (CL) への適用に向けた提案

ENR がパッキングするデータは異なりますが、[[glossary/EIP-778|EIP-778]] は CL にも適用されます。Felix の提案を基にして、[[glossary/Post-Quantum|PQ]] ENR を CL に適用する際には、3 つの注意点が生じます。

1. **ダイヤル前のピア選択。** CL のレコードには、`eth2` のフォーク情報と `attnets` のサブネットメンバーシップが含まれています。署名のない `attnets` を検索のヒントとして扱うと、間違ったサブネット上のピアにダイヤルしてしまう可能性があります。認証を待つと、そのダイヤル前のフィルタリングが失われます。したがって、CL には、これらのクレームをいつ使用するか、どのように保存するか、およびそれらを中継するかどうかに関するルールが必要です。
2. **接続時の認証メカニズム。** Felix は P2P 署名アルゴリズムを指定していません。投票用に設計された leanXMSS も検討されましたが、この提案は見送り、バリデータの投票と P2P のアイデンティティの目的を分離し、署名状態なしで動作させることを好んでいます。
3. **[[glossary/libp2p|libp2p]] 側。** Felix の提案は devp2p のレコードレイヤーをカバーしており、CL が接続するピアは [[glossary/libp2p|libp2p]] で検証されます。

したがって、この提案では、**ENR から署名を削除して専用の [[glossary/ML-DSA|ML-DSA]] ホスト鍵へのコミットメントを持つ署名なしレコードとし、接続時にホスト鍵がローテーション可能な [[glossary/ML-DSA|ML-DSA]] TLS鍵を認可していること、および `CertificateVerify` がエンドポイントに TLS鍵が保持されていることを示していることを確認します。**

使用する鍵は [[glossary/ML-DSA|ML-DSA]]（[[glossary/FIPS-204|FIPS 204]]）であり、[[glossary/libp2p|libp2p]] で検討されています。Felix の提案においても、証明書は [[glossary/ML-DSA|ML-DSA]] ノード鍵で署名されています（[felix-keys](https://github.com/ethereum/devp2p/issues/294#issuecomment-7374687194)）。

2 つの役割は以下の通りです。

1. **[[glossary/ML-DSA|ML-DSA]] ホスト鍵（アイデンティティ用途、長期）**
   - [[glossary/libp2p-Peer-ID|Peer ID]] はこの鍵から導出されるため、**「誰と話しているのか」を決定する鍵**となります。
   - ENR が持つコミットメントもこの鍵に対するものです。鍵が変更されると [[glossary/libp2p-Peer-ID|Peer ID]] もそれに伴って変更されるため、実質的に固定されます。
2. **[[glossary/ML-DSA|ML-DSA]] TLS鍵（接続用途、ローテーション可能）**
   - TLS ハンドシェイクの証明書に保持され、`CertificateVerify` に署名するため、**「その瞬間に所有していることを証明する」鍵**となります。
   - 証明書拡張内でホスト鍵によって認可されているため、**この鍵をローテーションしても [[glossary/libp2p-Peer-ID|Peer ID]] やコミットメントは変更されません。**

これらを分離する理由は、TLS 鍵の漏洩やローテーションがアイデンティティに波及しないようにするためです。接続鍵は使用の都度露出するため、短命で頻繁にローテーションすることに適しています。一方、アイデンティティ鍵は長寿命で安定していることが適しています。単一の鍵を使用する場合、チェーンの処理は「TLS 鍵の変更 → ENR の変更 → [[glossary/libp2p-Peer-ID|Peer ID]] の変更 → ネットワークアイデンティティの変更」となります。

プライマリ提案のフローは、以下のステップに従います。

1. アリスは、キャロルのホスト鍵に対する信頼されたコミットメント（32 バイトのダイジェスト）をあらかじめ保持しています。
2. discv5 ディスカバリーは、アドレスとヒントとしてのコミットメントを含む署名なし ENR を返します（この認証は [[glossary/libp2p|libp2p]] 接続でのチェックの代わりにはなりません）。
3. マルチハッシュのプレフィックスをコミットメントに追加することで、期待される [[glossary/libp2p-Peer-ID|Peer ID]] を導出します。
4. [[glossary/libp2p|libp2p]] の TLS ハンドシェイク中に、提示されたホスト鍵をコミットメントと照合します。
5. 証明書拡張を介して、ホスト鍵が TLS 鍵を認可していることを確認します。
6. `CertificateVerify` を通じて TLS 秘密鍵の所有を確認します。
7. 検証されたホスト鍵から [[glossary/libp2p-Peer-ID|Peer ID]] を導出し、一致を確認して接続を受け入れます。

コミットメントと [[glossary/libp2p-Peer-ID|Peer ID]] の関係：コミットメントがカニニカルな [[glossary/libp2p|libp2p]] エンコーディングのハッシュとして定義される場合、ダイヤル前に既存の導出ルールを使用して期待される [[glossary/libp2p-Peer-ID|Peer ID]] を構築できます。言い換えると、**クライアントは、[[glossary/Post-Quantum|PQ]] 鍵を維持したまま、[[glossary/libp2p|libp2p]] の既存のチェックを使用して、通信相手が発見したノードであることを確認できます。**

置き換えは以下の順序で進行します。

1. **[[glossary/libp2p|libp2p]] アイデンティティ鍵**: secp256k1 ホスト鍵 → 専用の [[glossary/ML-DSA|ML-DSA]] ホスト鍵。
2. **TLS 鍵**: 証明書鍵 → ローテーション可能な [[glossary/ML-DSA|ML-DSA]] TLS 鍵。
3. **ENR**: 署名済みレコード → ホスト鍵へのコミットメントを持つ署名なしレコード。

## 付録. 設計の比較

完全性を期すために、筆者が検討した他のアプローチを共有します。番号 2 がこの提案です。現時点では、AuthKEM を使用する番号 4 が最も有望に見えます。

| 番号 | 設計思想 | メリット | 残作業: Ethereum 側 | 残作業: [[glossary/libp2p|libp2p]] 側 | 課題 |
| --- | --- | --- | --- | --- | --- |
| 1 | TLS 鍵を信頼された鍵ハッシュと直接照合する（Felix の直接チェック） | ホスト鍵から接続鍵へのデリゲーションがない | TLS 鍵のエンコーディングとハッシュ、およびローテーションされた鍵を信頼する方法 | ディスカバリーに限定する場合は変更なし。CL 接続の場合は、既存のホスト鍵 / [[glossary/libp2p-Peer-ID|Peer ID]] チェックと併用する。[[glossary/Post-Quantum|PQ]] 署的の実装とテスト | 鍵をローテーションするとハッシュが変更されるため、新しい鍵を信頼する方法のルールが必要 |
| 2 | 専用の [[glossary/ML-DSA|ML-DSA]] ホスト鍵が別の [[glossary/ML-DSA|ML-DSA]] TLS 鍵を認可する | [[glossary/libp2p|libp2p]] のホスト/証明書の分離を維持する。TLS 鍵が CertificateVerify に署名し、ローテーション下でも [[glossary/libp2p-Peer-ID|Peer ID]] は変更されない | ENR 内のコミットメント、そのエンコーディング、ハッシュ、[[glossary/libp2p-Peer-ID|Peer ID]] との関係、および discv5 内の認可チェックの定義。TLS のみのローテーションでは ENR 鍵ハッシュは変更されない | 既存の拡張とチェックを維持し、[[glossary/ML-DSA|ML-DSA]] エンコーディング、検証、TLS サポートを追加する。追加のラウンドトリップはない | js-libp2p の提案はホストアイデンティティのみをカバーしている。TLS 署名サポートとクロスクライアント相互運用性は別個の要件 |
| 3 | 専用の leanXMSS ホスト鍵が [[glossary/ML-DSA|ML-DSA]] TLS 鍵を認可する | ホスト鍵の認可が [[glossary/ML-DSA|ML-DSA]] 単体に依存しない。[[glossary/ML-DSA|ML-DSA]] 署名の偽造を許す脆弱性が発生しても、新しい TLS 鍵は認可されない | XMSS 鍵のエンコーディングとデリゲーション署名のルールを同じバインディングに追加する。鍵レジストリは不要 | TLS 鍵と実装は番号 2 と同じ。ホスト鍵の検証と、リカバリーや同時実行性を含む永続的署名状態をカバーするテストを追加する | リカバリーおよび同時実行インスタンス間でリーフの再利用を防ぐ必要がある |
| 4 | ホスト署名鍵が KEM 認証鍵を認可する（付録 A） | すべての完全なハンドシェイクでの署名を回避できる | KEM 鍵をホストアイデンティティにバインドする。KEM 鍵は [[glossary/libp2p-Peer-ID|Peer ID]] へのバインディングが必要であり、ハンドシェイクはプロトコルサポートを必要とする。discv5 もそれを使用する場合は、ネゴシエーションと互換性を指定する | ドラフトのメッセージと鍵スケジュールを TLS に実装し、QUIC と統合し、相互認証と相互運用性をテストする | 通常の ML-KEM 鍵交換はピア認証ではない。鍵のバインディングとハンドシェイクプロトコルのサポートが前提条件となる |

## 参考文献

- [以前のインベントリ: コンセンサス層における [[glossary/Post-Quantum|PQ]] P2P 移行](https://ethresear.ch/t/inventory-of-pq-p2p-migrations-in-the-consensus-layer/26183)
- [[glossary/CL-networking-specification|CL ネットワーク仕様]]（ENR 構造）
- [[glossary/libp2p-TLS-specification|libp2p TLS 仕様]]（公開鍵拡張）
- [[glossary/EIP-778|EIP-778]]: [[glossary/ENR|Ethereum ノードレコード]]
- [devp2p #294: ポスト量子 ENR/discv5（Felix Lange の提案）](https://github.com/ethereum/devp2p/issues/294)
- [devp2p #294 コメント（[[glossary/ML-DSA|ML-DSA]] ノード鍵で署名された証明書）](https://github.com/ethereum/devp2p/issues/294#issuecomment-7374687194)
- [js-libp2p [[glossary/ML-DSA|ML-DSA]] 提案（ホストアイデンティティ）](https://github.com/ethereum/devp2p/issues/294#issuecomment-7374687194)
- [AuthKEM インターネットドラフト (TLS)](https://datatracker.ietf.org/doc/draft-celi-wiggers-tls-authkem/)
- [FIPS 204 ([[glossary/ML-DSA|ML-DSA]])](https://doi.org/10.6028/NIST.FIPS.204)

*1 post - 1 participant*

[トピック全文を読む](https://ethresear.ch/t/identifying-nodes-with-post-quantum-keys/26386)
