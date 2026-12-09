---
title: >-
  ワンタイム・ステルスアドレスの事前登録済み耐量子 (Post-Quantum)
  コミットメントへのバインディング：2つの構築手法と、7702デリゲートにおけるSLH-DSAバックアップパスのコスト
original_title: >-
  Binding a one-time stealth address to a pre-registered PQ commitment: two
  constructions, and what an SLH-DSA backup path costs on a 7702 delegate
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/binding-a-one-time-stealth-address-to-a-pre-registered-pq-commitment-two-constructions-and-what-an-slh-dsa-backup-path-costs-on-a-7702-delegate/26353
author: siriusthemaster
date: '2026-12-06'
category: Privacy
tags:
  - privacy
  - cryptography
  - post-quantum
  - smart-contracts
  - eip
  - account-abstraction
  - layer2
topic_id: '26353'
translated_at: '2026-12-09'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Binding a one-time stealth address to a pre-registered PQ commitment: two constructions, and what an SLH-DSA backup path costs on a 7702 delegate](https://ethresear.ch/t/binding-a-one-time-stealth-address-to-a-pre-registered-pq-commitment-two-constructions-and-what-an-slh-dsa-backup-path-costs-on-a-7702-delegate/26353) — siriusthemaster (2026-12-06)

以下の議論や数値を確認してくださる方々に、あらかじめ感謝いたします。誤りは私自身の責任であり、日付とともに公開の場で訂正します。

ここにある内容は完成した仕様ではなく、セクション4や5の内容についても、セクション2で報告した範囲を超えた実装は行われていません。

**開示 (Disclosure)。** [[glossary/ERC-8441|ERC-8441]]（スキームID 3）は namnc によるものです。私は著者ではありません。これの独立した TypeScript 実装（`erc8441-ts`）を保守しており、セクション2のガス実験を作成しました。[[glossary/ERC-8810|ERC-8810]] は z0r0z によるものです。私が測定した [[glossary/SLH-DSA|SLH-DSA (SPHINCS+)]] 検証者は、bernali による `glaux` です。`erc8441-ts` も実験も、独立したレビューを受けていません。

**TL;DR**

-   [[glossary/ERC-8441|ERC-8441]] の出力は、鍵 `k_spend + t` を持つ通常の [[glossary/EOA|EOA]] です。[[glossary/ERC-8810|ERC-8810]] を読み取るリカバリールールには、各出力にバインドされた [[glossary/Post-Quantum|耐量子 (PQ)]] コミットメントが必要であり、これはあらゆる破綻の前に固定されている必要があり、出力自身の `secp256k1` 鍵で後から書き換えることはできません。出力にはストレージもレジストリのエントリもないため、バインドする対象が存在しません。
-   明白な修正案（各出力を [[glossary/ERC-8810|ERC-8810]] に登録する、または [[glossary/EIP-7702|EIP-7702]] デリゲートにコミットメントを書き込む）はどちらも、破綻前に出力からの [[glossary/ECDSA-signature|ECDSA署名]] を必要とします。その署名はワンタイム公開鍵を露呈させ、スキーム3が未使出力に与えるハッシュバリアを無効化してしまいます。
-   これを回避する2つの構築手法を提示します。A：受給者ごとに1つの [[glossary/ERC-8810|ERC-8810]] エントリと、リカバリ時の証明。B：出力がカウンターファクチュアル・コントラクト・アカウント（反実仮想コントラクトアカウント）である新しいスキームID。アドレス自体が [[glossary/Post-Quantum|PQ]] 鍵をコミットします。
-   ローカルフォークでの測定結果：`SLH-DSA-SHA2-128s` 検証者には約 0.80M 〜 0.89M ガスがかかり、[[glossary/EIP-7702|7702]] デリゲートを介したスイープは、[[glossary/ECDSA-signature|ECDSA]] の 42.6k ガスに対し約 1.01M ガスかかります。7,856バイトの署名は `glaux` が引用する [[glossary/Account-Abstraction|ERC-4337]] の制限に収まらないため、これは日常的なパスではなく救出（レスキュー）パスとなります。

**1. 問題**

表記法は [[glossary/ERC-8441|ERC-8441]] に従います。`K = k_spend G`、`ek` は [[glossary/ML-KEM|ML-KEM-768]] カプセル化鍵、`ss` はハイブリッド決済シークレット、ティック `t` は `ss` から導出され、出力アドレスは `A = addr(K + tG)` で秘密鍵は `k_spend + t mod n` です。パブリックチェーンのリーダーには、`A`、アナウンスメント、および登録されたメタアドレスが見えます。支払者（Payer）と委任されたスキャナーは `ss` を知っているため、`t` も知っています。

[[glossary/Post-Quantum|PQ]] リカバリールールとは、`secp256k1` が破綻した後に、[[glossary/ECDSA-signature|ECDSA]] がもはや保護しなくなった資金を [[glossary/Post-Quantum|PQ]] 鍵で移動できるようにするあらゆるルールのことです。例としては [[glossary/EIP-8425|EIP-8425]] 周辺で議論されているようなフォーク規則、[[glossary/Post-Quantum|PQ]] アカウントコントラクト、あるいは [[glossary/Account-Abstraction|4337]] バリデータがあります。[[glossary/ERC-8810|ERC-8810]] は、このようなルールが読み取れるもの、すなわちアカウントごとに1つのエントリを提供します。最初の書き込みが [[glossary/ECDSA-signature|ECDSA]] に対して確定（final）となり、ローテーションはハッシュシークレットによってのみ行われます。

ステルス出力において、以下の特性を持つバインディングを望みます：

1.  破綻前に、受給者のみによって固定されること。支払者とスキャナーは `t` を知っていますが `k_spend` は知らないため、今日時点で `A` として署名することはできず、バインディングによって彼らに設定を許可してはなりません。
2.  破綻前に `A` からの [[glossary/ECDSA-signature|ECDSA署名]] がないこと。[[glossary/ERC-8810|ERC-8810]] の `registerFor` やコミットメントを保存するセルフコールなど、`A` によるいかなる署名も、コールデータ内で `A` の公開鍵を露呈させます。スキーム3の未使出力は、ワンタイム鍵が `ss_pq` に依存しているため、それ以外の場合は160ビットのアドレスハッシュの背後に隠されています。
3.  `secp256k1` を破る攻撃者が自身の [[glossary/Post-Quantum|PQ]] 鍵に置き換えることができないこと。
4.  出力が使われる前に、`A` と受給者のメタアドレスの間に新しいパブリックなリンクが存在しないこと。
5.  理想的には、出力ごとのレジストリ書き込みがないこと。

**2. `glaux` の測定が示していること、示していないこと**

私はプロトタイプの [[glossary/EIP-7702|7702]] デリゲートの背後で `glaux` の `SLH-DSA-SHA2-128s` 検証者（[[glossary/SLH-DSA|FIPS 205]]、32バイトの公開鍵、7,856バイトの署名）を実行しました。これは、Sepolia のステートを読み取り専用とし、チェーンIDを 31337 に強制したローカルの Anvil フォークです。パブリックネットワークのトランザクションはなく、実際の鍵もありません。Prague ルール、Osaka の実行はありません。

| 項目 | ガス |
| --- | --- |
| `verifyPure` 実行、12のダイジェストに対する有効な署名、2回実行 | 約 0.80M 〜 0.89M（中央値約 0.85M） |
| コールデータ付きのプレゆりトランザクションとしての `verifyPure` | 約 0.96M 〜 1.00M |
| [[glossary/EIP-7702|7702]] デリゲートを介した `pqSweep`、1トランザクション、8,068バイトのコールデータ | 1,016,297 および 1,006,717 |
| 同一デリゲートでの `ecdsaSweep` ベースライン | 42,583（つまり [[glossary/Post-Quantum|PQ]] スイープは約24倍） |
| ワンタイムコミットメントの書き込み（`setReserve`）、自己スポンサー型タイプ4トランザクション | 56,442 |

標準価格でのコールデータは 126,736 ガスです。そのコールデータに対する [[glossary/EIP-7623|EIP-7623]] の下限は 337,840 であり、実行コストを下回るため、実行がバインドされます。実行ガスは署名されたダイジェストによって約10パーセント変動し、誤ったメッセージのコストは正しいメッセージと同程度になります。

`glaux` の記事では、[[glossary/Account-Abstraction|ERC-7562]] の制限として、パックされたユーザーオペレーション全体で 500,000 の検証ガスと 8,192 バイトが引用されています。ここでの署名は1つあたり 7,856 バイトであり、検証は 500,000 ガスを超えているため、これは [[glossary/Account-Abstraction|4337]] フロー内に収めることができません。任意のレイヤーによって送信される、デリゲートへの通常のトランザクションとなります。規模感として、Vitalik の 12月4日の記事における数値は、集約なしの `leanSPHINCS` で約 100k 〜 300k ガス、[[glossary/EIP-8288|EIP-8288]] のターゲットで 25k 未満、後には約 4k となっています。[[glossary/EIP-8288|EIP-8288]] は [[glossary/Draft|ドラフト]] です。この検証者は、その価値が「別のハッシュ専用の前提」と「今日存在していること」にある、より重量級のツールです。`glaux` 自身も実際の資金を保持しないよう警告しており、独立したレビューを受けていません。

何を示していないかについて：プロトタイプは、アカウントの鍵によって承認されたセルフコールを使用して、コミットメントをデリゲートに保存します。それはまさに、特性2が排除する、破綻前の [[glossary/ECDSA-signature|ECDSA署名]] です。また、破綻した鍵を保持する攻撃者は `ecdsaSweep` を送信するか、デリゲートを置き換える新しい [[glossary/EIP-7702|7702]] 承認に署名することができます。したがって、このプロトタイプは1回の [[glossary/Post-Quantum|PQ]] 検証のコストを測定しているに過ぎません。それはリカバリーの設計ではなく、アカウント外のルールが [[glossary/ECDSA-signature|ECDSA]] をオフにしない限り、[[glossary/ECDSA-signature|ECDSA]] 攻撃者を阻止するものは何もありません。

**3. なぜ2つの直接的な修正が失敗するのか**

-   すべての出力を [[glossary/ERC-8810|ERC-8810]] に登録する。`A` からの署名または直接のトランザクション（特性2）、出力ごとのレジストリ書き込み（特性5）、および `A` が登録者であるというパブリックなマーカーが必要になります。
-   出力ごとの [[glossary/EIP-7702|7702]] デリゲートにコミットメントを保存する。同様の署名の問題があり、[[glossary/EIP-7702|7702]] の承認自体が攻撃者が再現可能な [[glossary/ECDSA-signature|ECDSA署名]] です。

**4. 候補 A：受給者ごとに1つのエントリ、リカバリ時にバインドする**

受給者は、例えばメインアカウントの下に、`commitment = keccak256(alg || pk_R)` として1つの [[glossary/ERC-8810|ERC-8810]] エントリを登録します。`erc8441-ts` を使用すると、[[glossary/Post-Quantum|PQ]] 鍵とスキーム3の鍵は、個別のドメイン分離された導出を介して1つの32バイトのシード `E` から生成されるため、1つのバックアップで両方をカバーできます。どの出力に対しても書き込みは行われません。

リカバリ時に、請求者は `A`、`t`、および以下の証明を提供します：シード `E` から導出された `pk_R` が登録されたコミットメントと一致すること、`E` から導出された `K` が登録されたメタアドレス内の支出鍵であること、そして `A = addr(K + tG)` であること。宛先は `pk_R` の下の署名によって承認されます。`t` をパブリック入力にすることで、[[glossary/ML-KEM|ML-KEM]] のカプセル化解除がステートメントから排除されます。これにより、リカバリ時に `A` と `K` の間のリンクが明らかになりますが、それこそがリカバリの目的です。これは、以前の投稿における `R_stealth` ステートメントの簡略化であり、私はそれを慎重に分析していません。

トレードオフ：

-   新しいスキームIDを必要とせず、すでにチェーン上にあるスキーム3の出力に対して機能し、レジストリの書き込みは受給者あたり1回です。
-   破綻前に特性1から5を満たします。リンクはリカバリ時にのみ作成されます。
-   証明を消費し、[[glossary/ECDSA-signature|ECDSA]] を無効にするルールが必要であるため、ウォレット機能として出荷できません。また、証人（witness）に `E` が含まれるためゼロ知識証明システムが必要ですが、私はそれを構築も測定もしていません。さらに、[[glossary/ERC-8810|ERC-8810]] が述べるように、`registeredAt` に対する信頼できるカットオフが必要です。

**5. 候補 B：アドレスが [[glossary/Post-Quantum|PQ]] 鍵をコミットする**

ここでは議論のためだけに B と呼ぶ、新しいスキームIDのスケッチ。メタアドレスは、[[glossary/Post-Quantum|PQ]] 公開鍵（例えば受給者の [[glossary/ERC-8810|ERC-8810]] コミットメント）に対する32バイトのコミットメント `c` を保持します。出力は、`F` が固定ファクトリー、番地 `s` が `ss` から導出され、`h` がアカウントコードと `c` をハッシュ化する `CREATE2(F, s, h)` におけるカウンターファクチュアル・コントラクト・アカウントです。送信者とスキャナーは同じアドレスを計算します。アカウントは最初の支出時にデプロイされます。

検証、2つのバリエーション：

-   B1、[[glossary/Post-Quantum|PQ]] のみ。支出には、`c` によってコミットされた鍵の下での有効な [[glossary/Post-Quantum|PQ]] 署名が必要です。
-   B2、AND ハイブリッド。支出には、ワンタイム鍵による [[glossary/ECDSA-signature|ECDSA署名]] と [[glossary/Post-Quantum|PQ]] 署名の両方が必要です。どちらかのスキームの単一の破綻では資金は移動せず、外部ルールが何かをオフにする必要もありません。コストはライブネスです：どちらかの鍵を失うと資金が失われるため、両方の鍵は1つのシードから生成されるべきです。

なぜこれが特性を満たすのか：

-   [[glossary/Post-Quantum|PQ]] 鍵を置き換えるとアドレスが変化するため、`secp256k1` 攻撃者はそれを行うことができません（特性3）。
-   破綻前に何も保存も署名もされません（特性2および5）。
-   支払者は `c` と `s` を知っていますが、署名鍵を保持していません（特性1）。
-   `s` は `ss` から導出されるため、パブリックリーダーは出力が使われる前に、既知の `c` の値に対してアドレスをテストすることはできません（特性4）。

トレードオフ：

-   [[glossary/EOA|EOA]] ではなく、新しいスキームIDとコントラクトアカウントが必要です。カウンターファクチュアル・コントラクトアドレスへの送信に対するウォレットと取引所のサポートを確認する必要があります。
-   支出によってアカウントがデプロイされます。デプロイコストは測定されていません。[[glossary/ERC-20|ERC-20]] 専用の出力はガスのための ETH を保持していないため、最初の支出には、署名されたメッセージ内に料金が含まれる、スイープされた資産から支払われるレイヤーが必要です。[[glossary/Account-Abstraction|4337]] は適合しないため（セクション2）、これは直接のトランザクションになります。
-   今日の [[glossary/SLH-DSA|SLH-DSA]] 検証者では、支出あたり約 0.8M 〜 0.9M ガスの検証コストがかかります。より安価な検証者であればこれが変わります。私は [[glossary/ML-KEM|ML-KEM]] のプリコンパイルやフレームパスを測定していません。
-   デプロイ時に `c` が露呈し、最初の支出時に出力と受給者の登録済みコミットメントがリンクされます。スキーム3の [[glossary/EOA|EOA]] を使っても `K` は露呈しません。支払者に導出を許可することなく出力ごとに [[glossary/Post-Quantum|PQ]] 鍵を多様化する方法を私は持っていません。
-   `c` はアドレスによって固定されているため、[[glossary/Post-Quantum|PQ]] 鍵をローテーションするということは、まず古い出力をスイープすることを意味します。

|  | A：リカバリ時の証明 | B：アドレスバインド | 出力ごとの [[glossary/EIP-7702|7702]] デリゲート（プロトタイプ） |
| --- | --- | --- | --- |
| 新しいスキームID | いいえ | はい | いいえ |
| すでにチェーン上にある出力で機能する | はい | いいえ | `A` からの [[glossary/ECDSA-signature|ECDSA署名]] がある場合のみ |
| 破綻前に `A` からの [[glossary/ECDSA-signature|ECDSA署名]] が必要か | いいえ | いいえ | はい |
| 外部ルールなしで [[glossary/ECDSA-signature|ECDSA]] 攻撃者を阻止する | いいえ | はい（B1 および B2） | いいえ |
| 出力ごとのステートまたは書き込み | なし | なし | 1回の書き込み |
| 支出前にチェーン上でマークされる出力 | いいえ | いいえ | はい（デリゲートとストレージ書き込み） |
| 受給者のコミットメントへのリンク | リカバリ時 | 初回支出時（デプロイメント） | なし |
| 構築または測定されたか | いいえ | いいえ | 検証者のガスのみ |

**6. 未解決の質問**

1.  署名できずにパブリックデータから支払者が計算可能であり、現在の [[glossary/SLH-DSA|FIPS 204]] または [[glossary/SLH-DSA|FIPS 205]] の検証とそのまま動作する、公開鍵導出（キーブラインディング）を持つ [[glossary/Post-Quantum|PQ]] 署名は存在するか？私は知りません。もし存在すれば、B はデプロイ時に `c` を露呈する必要がなくなります。
2.  A について：リカバリ時に `t` を公開することは許容されるか、また、実用的となる最小限のステートメントと証明システムは何か？
3.  B について：アカウントは [[glossary/ERC-8810|ERC-8810]] エントリを参照すべきか（ローテーションと紛争のセマンティクスが得られるが、レジストリの読み取りと目に見えるリンクが発生する）、あるいは `c` をイミュータブルに保持すべきか？
4.  [[glossary/ERC-20|ERC-20]] 専用出力の最初の支出の費用は誰が支払うのか、またその出力自身の残高から支払われる [[glossary/EIP-8141|EIP-8141]] フレームはリレイヤーを不要にするか？
5.  [[glossary/Account-Abstraction|ERC-7562]] の 8,192 バイトおよび 500,000 ガスの形状は、あらゆる [[glossary/Post-Quantum|PQ]] パスにとって重要か、あるいは単純に「[[glossary/Post-Quantum|PQ]] 検証は [[glossary/Account-Abstraction|4337]] を経由しない」という答えになるのか？
6.  どちらかの鍵を失うライブネスコストを考慮すると、ANDハイブリッド（B2）が正しいデフォルトか？
7.  [[glossary/ERC-6538|ERC-6538]] の登録（現在 1,250 バイトに 32 バイトを追加）を壊さずに B をサポートするために、メタアドレスフォーマットからウォレットは何を必要とするか？

訂正や反例、特に特性2および4について、また7702プロトタイプがリカバリ設計ではないという主張について、大歓迎です。

**リンク**

-   実験、ノート、および生の結果：[7702-receive/experiments/glaux-slh-gas at glaux-slh-gas-0612 · siriusthemaster/7702-receive · GitHub](https://github.com/siriusthemaster/7702-receive/tree/glaux-slh-gas-0612/experiments/glaux-slh-gas)
-   `erc8441-ts`、[[glossary/ERC-8810|ERC-8810]] バックアップモジュールを持つ独立した実装：[GitHub - siriusthemaster/erc8441-ts · GitHub](https://github.com/siriusthemaster/erc8441-ts)
-   namnc による [[glossary/ERC-8441|ERC-8441]]：[ERC-8441: Hybrid post-quantum stealth address scheme](https://eips.ethereum.org/EIPS/eip-8441) および議論 [https://ethereum-magicians.org/t/erc-8441-hybrid-post-quantum-stealth-address-scheme/29923](https://ethereum-magicians.org/t/erc-8441-hybrid-post-quantum-stealth-address-scheme/29923)
-   z0r0z による [[glossary/ERC-8810|ERC-8810]]、議論：[https://ethereum-magicians.org/t/erc-8810-post-quantum-recovery-registry/30626](https://ethereum-magicians.org/t/erc-8810-post-quantum-recovery-registry/30626)
-   bernali による [[glossary/SLH-DSA|EVM用SLH-DSA検証者 `glaux`]]：[GitHub - bernalli/glaux: Personal 2-of-3/2-of-4 EVM smart account with independent recovery, deterministic cross-chain address, and dormant SLH-DSA post-quantum reserve · GitHub](https://github.com/bernalli/glaux)
-   支払者のクローバックと [[glossary/ERC-8441|ERC-8441]] 出力のリカバリステートメントに関する私の以前の投稿：[Stealth addresses after secp256k1 falls: payer clawback, signature-derived keys, and a recovery statement for ERC-8441 outputs](https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305)

*3 posts - 1 participant*

[トピック全文を読む](https://ethresear.ch/t/binding-a-one-time-stealth-address-to-a-pre-registered-pq-commitment-two-constructions-and-what-an-slh-dsa-backup-path-costs-on-a-7702-delegate/26353)
