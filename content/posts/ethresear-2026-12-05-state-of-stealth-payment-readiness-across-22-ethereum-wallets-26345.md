---
title: 22種類のイーサリアムウォレットにおけるステルス決済の対応状況
original_title: State of stealth payment readiness across 22 Ethereum wallets
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/state-of-stealth-payment-readiness-across-22-ethereum-wallets/26345
author: siriusthemaster
date: '2026-12-05'
category: Privacy
tags:
  - privacy
  - wallet
  - eip
  - smart-contracts
  - security
  - research
topic_id: '26345'
translated_at: '2026-12-06'
translator: gemini-2.5-flash
---

> [!note] 原文
> [State of stealth payment readiness across 22 Ethereum wallets](https://ethresear.ch/t/state-of-stealth-payment-readiness-across-22-ethereum-wallets/26345) — siriusthemaster (2026-12-05)

スナップショット日: 2026年12月5日

以下のデータを確認してくださる方々にあらかじめ感謝いたします。誤りがあれば私の責任であり、日付とともに公開の場で訂正いたします。

**開示事項**

私は ephemeral Snap を開発しており、これは22行あるエントリの1つです。自分でスコアを付けたため、あらゆる場所で「自己リスト掲載 (self-listed)」とマークされており、同点は自己リスト掲載エントリを他のものの後ろに配置することで順位を分けています。また、このテーブルの行に関連する3つの項目も公開しました。ethereum/kohaku に ERC-5564 スキーム 1 と [[glossary/ERC-6538|ERC-6538]] ヘルパーを追加するプルリクエスト（プルリクエスト #459、オープン）、Rabby での ERC-5564 メタアドレスへの送金機能リクエスト（イシュー #4343、2026年12月5日時点の Rabby チームからの返信なし）、そして Walletbeat 向けの基準提案（イシュー #1863）です。さらに、0xbow の privacy-pools-core におけるステルス出金のプルリクエスト（プルリクエスト #141、オープン）もオープンにしました。これによりこのテーブルの行が変更されることはありません。以前、ここで [[glossary/ERC-8441|ERC-8441]] のアウトプットについて投稿しました。その点を念頭に置いて自己リスト掲載の行を読み、順位ではなく証拠のリンクを確認してください。

**TL;DR（要約）**

-   22のウォレットとアプリを6つの基準（各0〜3、合計最大18点）で評価し、すべてのセルの後ろに公開の証拠リンクを添えました。検証できなかった項目は「不明 (unknown)」とし、合計では0点としてカウントしています。
-   テーブルの上位: ephemeral Snap 10（自己リスト掲載）、次に SPECTER 8、kohaku-cli 7、Umbra 6 です。メインストリームウォレットの最高位は Ambire の 5 です。中央値のエントリのスコアは 3 で、12のメインストリームソフトウェアウォレットの中央値は 2 です。
-   メインネットで一般ユーザー向けにポスト量子ステルス（[[glossary/Post-Quantum|ポスト量子 (PQ)]]ステルス）を出荷しているウォレットは22中0個です。2つのエントリには、今日実行できる公開された動作実装がありますが（SPECTER と、MetaMask Flask経由の Snap）、どちらもメインネットで一般ユーザー向けには出荷されていません。
-   22中13個のエントリで [[glossary/ERC-5564|ERC-5564]] のサポートが確認できません（スコア0）。これには12すべてのメインストリームソフトウェアウォレットと Ledger が含まれます。Walletbeat では、ERC-5564 をサポートするソフトウェアウォレットは 28 中 0 個となっています。
-   プロダクト内でカノニカルな [[glossary/ERC-6538|ERC-6538]] レジストリへのキーの登録またはルックアップを行っているのは、22中わずか 2 個です: kohaku-cli（メインネット非推奨とマークされた未監査の CLI）と ephemeral Snap（自己リスト掲載、Snap 0.5.0、Snaps Directoryに掲載されるまで MetaMask Flask で動作）です。
-   22中12個のエントリには、ステルスフローに関する [[glossary/Execution-APIs|RPC]] およびネットワークプライバシーの公開された評価がありません。

**1\. なぜこれを測定するのか**

ERC-5564 はウォレットに [[glossary/stealth-payments|ワンタイムアドレス]]への受取方法を提供し、ERC-6538 はメタアドレス用のレジストリを提供します。ERC-8441 はスキーム ID 3（[[glossary/ML-KEM|ML-KEM-768]] と secp256k1 [[glossary/ECDH|ECDH]] のハイブリッド）を追加し、将来量子コンピュータを手に入れた攻撃者に対してもアナウンスメント層のプライバシーが保たれるようにします。ERC が直接述べているように、アナウンスメントは公開かつ永続的であり、スキーム ID 1 のもとではそのプライバシーは secp256k1 ECDH に依存しているため、プライバシーの喪失は[[glossary/Recovery-protocol|遡及的]]です。ERC が保護するのはアナウンスメント層のみであり、送金（ステーキング）は secp256k1 のままです。

ウォレットが基本的な ERC-5564 や ERC-6538 フローを実装していなければ、スキーム ID 3 にアップグレードしようがありません。そのため、最初の PQ ステルス決済が `pq-devnet-2`（2026年12月8日ローンチ予定）で開始される前に、現在ウォレットが置かれている状況についての、日付付きで公開され、訂正可能な全体像を把握したいと考えました。

**2\. 手法**

エントリ: 5つのグループに分かれた22のウォレットとアプリ。12のメインストリームソフトウェアウォレット、2つのハードウェアウォレット、2つの EF リファレンススタックエントリ（Kohaku SDK および拡張機能、kohaku-cli）、5つのステルスネイティブアプリ（SPECTER、Umbra、Cloaked、Fluidkey、ZenWallet）、および 1 つの MetaMask Snap（ephemeral Snap、自己リスト掲載）。

6つの基準（0〜3点で評価）:

1.  ERC-5564 のステルス送受信。0: なし、または未サポートとして記載。1: ライブラリ、プロポーザル、ロードマップ、またはパブリックコードのないベンダーの主張。2: 送信および/または受信を実装しているが、実験的、未監査、またはカノニカルな[[glossary/Block-Building|アナウンサー]]を使用していない。3: 一般ユーザー向けに送受信を実装し、カノニカルなアナウンサーを使用している。
2.  ERC-6538 レジストリのサポート。0: なし。1: ライブラリヘルパー、独自の事前標準レジストリ、またはロードマップ。2: プロダクト内でカノニカルなレジストリへの登録またはルックアップを行う（実験的でも可）。3: 一般ユーザー向けに登録とルックアップを出荷済み。
3.  ERC-8441 またはその他のポスト量子ステルススキーム。0: 見つからない。1: ユーザーが実行するプロダクトに含まれていない SDK、プロトコル、または仕様作業。2: テストネットやベータ版で、今日実行できる公開された動作実装。3: メインネットで一般ユーザー向けに出荷済み。
4.  デフォルトでの新しいアドレスへの受取。0: 固定のアドレス 1 つ。1: アカウントごとに 1 つのアドレス、新しいアカウントは手動。2: リクエスト時またはオプトインモードでの新しいアドレス。3: デフォルトですべての支払いに新しいアドレスを使用。
5.  RPC およびネットワークのプライバシー。0: 緩和策のない、文書化されたリーク。1: Walletbeat がアドレスプライバシーを PARTIAL（部分的一致）と評価するがマルチアドレスプライバシーは FAIL（不合格）とするもの、あるいはデフォルトが評価されていない状態でカスタム RPC や自前ノードをサポートしているもの。2: デフォルトのトラフィックがプロキシ経由で行われるか、IPアドレスがアドレスにリンクしないことが文書化されているもの、またはマルチアドレスの失敗を伴わない Walletbeat の PARTIAL。3: 多数のアドレス間を含め、どのプロバイダーも IP アドレスをユーザーのアドレスにリンクできないデフォルト設定。
6.  ハードウェアおよび PQ 署名のロードマップ。0: 公開情報なし。1: スケジュールや機能のない公開声明またはコミットメント。2: 具体的な計画、またはトランザクション署名以外の出荷済み PQ 機能、あるいはプロトコルアカウント。3: ユーザーのトランザクションの PQ 署名が出荷済み。

ルール: 不明なセルは合計で 0 点としてカウントされフラグが付けられるため、不明な項目はスコアを下げることしかありません。見つからない場合も 0 点です。同点は、自己リスト掲載エントリを他のものの後ろに配置し、次に不明なセルが少ないもの、最後に名前順で解決します。情報源はパブリックリポジトリ、公式ドキュメント、リリースノート、および Walletbeat（リポジトリのコミット 008bef1、日付 2026年12月3日、閲覧日 2026年12月4日）です。ベンダーの主張やニュースレポートのみが存在する場合は、その旨をセルに記載し低いスコアとしています。

セルごとのデータと証拠リンク: [Stealth payments readiness leaderboard](https://ephemeral.money/readiness/) 。このページには JSON エクスポートもあります。

**3\. 調査結果**

合計点、高い順（最大18）:

| エントリ | グループ | スコア | 不明なセル数 |
| --- | --- | --- | --- |
| ephemeral Snap (self-listed) | Snap | 10 | 0 |
| SPECTER | stealth native | 8 | 1 |
| kohaku-cli | EF reference | 7 | 0 |
| Umbra | stealth native | 6 | 1 |
| Ambire | software | 5 | 0 |
| Cloaked | stealth native | 5 | 1 |
| Fluidkey | stealth native | 5 | 1 |
| Kohaku SDK and extension | EF reference | 5 | 1 |
| Trezor | hardware | 4 | 1 |
| Brave Wallet | software | 3 | 0 |
| MetaMask | software | 3 | 0 |
| Ledger | hardware | 3 | 1 |
| Safe | software | 3 | 1 |
| ZenWallet | stealth native | 3 | 1 |
| Frame | software | 2 | 0 |
| Rabby | software | 2 | 0 |
| Rainbow | software | 2 | 0 |
| Uniswap Wallet | software | 2 | 0 |
| Coinbase Wallet (Base App) | software | 2 | 1 |
| OKX Wallet | software | 2 | 1 |
| Trust Wallet | software | 1 | 1 |
| Zerion | software | 1 | 1 |

グループ別の分布（合計点の中央値）: メインストリームソフトウェア 2（12エントリ）、ハードウェア 3.5（2エントリ）、ステルスネイティブ 5（5エントリ）、EF リファレンス 6（2エントリ）、Snap 10（1エントリ）。全22のエントリの中央値は 3、平均は 3.8 です。

基準別（22中の数）:

| 基準 | 0 | 1 | 2 | 3 | 不明 |
| --- | --- | --- | --- | --- | --- |
| ERC-5564 | 13 | 3 | 6 | 0 | 0 |
| ERC-6538 | 17 | 3 | 2 | 0 | 0 |
| ポスト量子ステルス | 20 | 0 | 2 | 0 | 0 |
| 新しいアドレス | 0 | 14 | 2 | 5 | 1 |
| RPC のプライバシー | 0 | 9 | 1 | 0 | 12 |
| PQ 署名ロードマップ | 14 | 3 | 4 | 1 | 0 |

目立つ点:

-   ERC-5564 はメインストリームウォレットには含まれていません。スコア 2 の 6 つのエントリは SPECTER、kohaku-cli、Snap、Umbra、Cloaked、Fluidkey であり、すべてステルスネイティブアプリ、リファレンスツール、または Snap です。スコア 3 のものはありません。Umbra、Cloaked、Fluidkey、SPECTER は、私が検証できたフローにおいてカノニカルなアナウンサーを使用しておらず、kohaku-cli は未監査かつメインネット非推奨であり、Snap は受信専用かつ MetaMask Flask で動作するため、スコアが 3 ではなく 2 になっています。Walletbeat も基本事項については同様の見解を示しており、28のソフトウェアウォレットのうち ERC-5564 をサポートしているものは 0 個です。
-   新しいアドレスはステルスネイティブアプリでのみ一般的です。5 つのエントリがスコア 3（SPECTER、Snap、Umbra、Cloaked、Fluidkey）を獲得し、22中14個が 1（1アカウントにつき 1 アドレス）にとどまっています。
-   最も強力なメインストリームの結果はステルスに関するものではありません。Ambire は 5 点を獲得しており、そのうち 3 点は [[glossary/PQ1|PQ1]] ハードウェアウォレットのサポート出荷に由来するものであり、[[glossary/ERC-4337|ERC-4337]] アカウントを通じて SPHINCS+ で署名を行います（リーダーボードの証拠によると、プルリクエスト #36、2026年11月24日マージ）。残りは 1 アカウントにつき 1 アドレスで 1 点、RPC で 1 点です。Ambire の ERC-5564 スコアは 0 であり、2026年12月1日に出荷された [[glossary/Privacy-Pools|プライバシープール]]の送金は、ステルスアドレスとはカウントしなかった別のメカニズムです。
-   PQ 署名の作業はハードウェアおよびスマートアカウントのプロジェクト（Trezor、Ledger、Safe、Kohaku pq-account はスコア 2）に存在しますが、ステルスに関連するものはなく、トランザクション署名を出荷しているのは Ambire のみです。
-   ポスト量子ステルス: 22中20個のエントリがスコア 0 です。SPECTER は独自の [[glossary/ML-KEM-768|ML-KEM-768]] ディスカバリーレイヤー（ERC-8441ではなく、テストネット優先）でスコア 2 を獲得し、Snap もスコア 2 を獲得しています。2026年12月4日に npm に公開された Snap 0.3.0 で ERC-8441 スキーム 3 の受信が追加されました。2026年12月5日に公開された Snap 0.5.0 はその受信パスを維持しつつ、カノニカルな ERC-6538 レジストリへの登録とルックアップ、および Sepolia での ERC-8441 スキーム 3 コミットメントを追加しています。この Snap は自己リスト掲載であり、Snaps Directoryに掲載されるまでは引き続き MetaMask Flask で動作します。スコア 3 のエントリはありません。

**4\. ギャップ**

レジストリの採用。プロダクト内でカノニカルな ERC-6538 レジストリへのキーの登録またはルックアップを行っているのは、22中わずか 2 個のエントリのみです: kohaku-cli（メインネット非推奨の未監査 CLI）と ephemeral Snap（自己リスト掲載、Snap 0.5.0、Snaps Directoryに掲載されるまで MetaMask Flask で動作）。SPECTER（バックエンドレジストリ）、Umbra（独自の事前標準レジストリ）、Kohaku SDK（オープンなプルリクエスト内のヘルパー）はスコア 1 です。共有レジストリがなければ、送信者は名前から受信者をルックアップできず、すべてのアプリが独自のリンクフォーマットを必要とします。ERC-8441 はデプロイ済みの ERC-5564 アナウンサーと ERC-6538 レジストリをそのまま再利用するため、現在のコントラクトとの相互運用性が最もコストをかけずに修正でき、将来のアップグレードを可能にする鍵となります。

受信者リンクに対する[[glossary/harvest-now-decrypt-later-attacks|今すぐ収集し、後で解読する攻撃 (HNDL攻撃)]]。このセクションは測定データではなく ERC からの推論です。レジストリレコード、ENS レコード、またはペイリンクで公開されるメタアドレスは、設計上公開されています。スキーム ID 1 のもとではアナウンスメントは公開かつ永続的であり、そのプライバシーは secp256k1 ECDH に依存しています。現在アナウンスメントログを記録し、後に[[glossary/discrete-logarithm|離散対数]]を解読する攻撃者は、共有秘密を再計算し、各支払いがどの受信者に行われたかを学習できます。この損失は[[glossary/Recovery-protocol|遡及的]]であるため、送金（ステーキング）を別のステップまで待たせるとしても、アナウンスメント層の移行は今重要となります。ERC-8441 はこの層に対処しており、当サイトでの私の以前の投稿では、その残された課題（ペイパーの[[glossary/Payer-clawback|ークローバック]]と署名由来鍵）について説明しています。22のエントリのうち、メインネットで一般ユーザー向けにスキーム ID 3 を出荷しているものは 1 つもありません。

RPC リンク。22中12個のエントリには、デフォルトの RPC がユーザーのアドレス同士や IP とアドレスをリンクできるかどうかについての公開された評価がありません。スコアを持つ 10 個のうち、9 個が 1、1 個（Brave Wallet）が 2 です。Walletbeat は、このテーブル内のメインストリームウォレットの 5 つ（Ambire、MetaMask、Rabby、Rainbow、Uniswap Wallet）について、マルチアドレスプライバシーを FAIL と評価しています。ステルスの場合は通常のアドレスよりもこれが重要になります。なぜなら、スキャンや残高チェックが多くのワンタイムアドレスに触れるためです。kohaku-cli の監査では、ステルスアドレスと通常アドレスの残高が 1 つの RPC を介して一緒にクエリされることが未解決の課題として挙げられており、プロバイダーがそれらをリンクすることが可能になっています。オンチェーンでプライベートなステルス決済も、RPC レベルでリンクされてしまう可能性があります。

**5\. カテゴリ別の推奨事項**

メインストリームソフトウェアウォレット（スコア 1 〜 5）。最もコストがかからないステップはステルス送信です: ERC-5564 メタアドレスを貼り付けられた文字列または ERC-6538 ルックアップから解決し、クライアント側でワンタイムアドレスを導出し、カノニカルなアナウンサーを通じたアナウンスメントを伴う通常のトランザクションを送信します。これには受信インフラも新しいコントラクトも必要なく、評価基準によれば実験的な送信フローによって ERC-5564 のスコアは 0 から 2 に上がります。その後のステップとして、新しいアドレスを使用するオプトインの受信モード、次にデフォルトの RPC が何を確認しているかの公開があります。Walletbeat でマルチアドレスが FAIL となっているウォレットは、それをどのように解決する予定であるかを公表すべきです。

ハードウェアウォレット（Trezor 4、Ledger 3）。私の見解では、ワンタイムアドレスへの送信はホストが計算するアドレスへの通常のトランザクションであるため、最初のステップはコンパニオンアプリ側で行われ、デバイスの変更は必要ありません。ステルス出力の受信と利用には、微調整されたキーのためのキー導出と署名が必要であり、これはデバイスレベルのデザイン上の問題であるため、まずは送信から始めることをお勧めします。両者の PQ 署名作業（両者ともスコア 2）は別のものであり、分離しておくべきです。

ステルスネイティブアプリ（SPECTER、Umbra、Cloaked、Fluidkey、ZenWallet）。カノニカルなアナウンサーとカノニカルな ERC-6538 レジストリを使用することで、あるアプリのユーザーが別のアプリから支払いを受けられるようにします。スキャンパスに関する RPC およびネットワークプライバシーの声明を公開してください。ZenWallet については、セルがベンダーの主張に基づいているため、Stealth Send の背後にある仕様やコードを公開してください。ポスト量子パスを望むアプリは、テストネットフラグの背後で ERC-8441 スキーム ID 3 を実装することができ、その基準でスコア 2 を獲得できます。

EF リファレンススタック（Kohaku SDK および拡張機能、kohaku-cli）。オープンになっている ERC-5564 および ERC-6538 のヘルパープルリクエスト（前述の通り私のものです）のレビューは、SDK を基盤に構築するウォレットのブロックを解除するステップとなります。kohaku-cli と Snap はどちらも ERC-6538 でスコア 2 を獲得しています。kohaku-cli でテストネット上のスキーム 3 フラグを有効にすればスコアは 9 に上がり、他の実装との相互運用が可能になります。現在不明となっている拡張機能のデフォルトの受信アドレスの挙動を文書化してください。

MetaMask Snaps。Snap はコアウォレットを変更することなくステルス受信を追加でき、ephemeral Snap（自己リスト掲載）はその一例です。ライブの Snaps Directory をスクリプトで検索することはできませんでしたが、他にステルス Snap は見つかりませんでした。そのカテゴリの証拠が単一の Snap だけにならないよう、複数の Snap が登場することを期待しています。

**6\. 制限事項と訂正**

-   これは 2026年12月5日時点の 1 つのスナップショットです。行の状況は急速に変化し、いくつかのチームが過去 1 週間で新機能を出荷しています。
-   評価基準は私のものであり、重み付けは均等かつ粗いものです。RPC のプライバシーや PQ 署名に対して異なる重み付けをする合理的な意見もあるでしょう。
-   ステルスネイティブアプリと一般的なウォレットは単純に比較できるものではありません。テーブルは、エントリがライブラリ、CLI、またはアプリのどれであるかを示しています。
-   不明は 0 点としてカウントされるため、公開ドキュメントの少ないエントリがペナルティを受けます。13 個のセルが不明です（RPC 12、新しいアドレス 1）。
-   一部のセルはベンダーの主張や二次レポートに基づいています（例: ZenWallet の主張や、Trust Wallet、Coinbase、OKX について引用されている独立した IP 露出スキャン）。
-   Walletbeat のデータはリポジトリのコミットから読み取られたものであり、ライブサイトとは異なる場合があります。
-   ephemeral Snap の行は私のものであるため、順位を過信せずその証拠を確認してください。

あなたの行に誤りがある場合は、ここで指摘するか、[Sign in to GitHub · GitHub](https://github.com/siriusthemaster/ephemeral/issues/new?title=Readiness%20correction&labels=readiness) で訂正をオープンしてください。修正し、変更日を記載します。一般ユーザー向けに ERC-5564 または ERC-6538 を出荷している、私が見落としたウォレットをご存知であれば、お伝えいただければ追加いたします。

**情報源**

-   リーダーボード、評価基準、JSON: [Stealth payments readiness leaderboard](https://ephemeral.money/readiness/)
-   ERC-8441 ドラフト: [Hybrid post-quantum stealth address scheme | Ethereum Improvement Proposals](https://ercs.ethereum.org/ERCS/erc-8441)
-   以前の投稿: [Stealth addresses after secp256k1 falls: payer clawback, signature-derived keys, and a recovery statement for ERC-8441 outputs](https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305)
-   Walletbeat: [https://walletbeat.eth.limo/](https://walletbeat.eth.limo/) および基準提案 [Proposal: add post-quantum stealth receive to the PQAI tracker and private transfers data · Issue #1863 · walletbeat/walletbeat · GitHub](https://github.com/walletbeat/walletbeat/issues/1863)
-   Kohaku ヘルパーのプルリクエスト: [stealth: add ERC-5564 scheme 1 and ERC-6538 helpers package (refs #324) by siriusthemaster · Pull Request #459 · ethereum/kohaku · GitHub](https://github.com/ethereum/kohaku/pull/459)
-   Rabby 機能リクエスト: [https://github.com/RabbyHub/Rabby/issues/4343](https://github.com/RabbyHub/Rabby/issues/4343)
-   Ambire PQ1 プルリクエスト: [Add: PQ1 hardware wallet (post-quantum, SPHINCS+) by markusbug · Pull Request #36 · AmbireTech/extension · GitHub](https://github.com/AmbireTech/extension/pull/36)
-   ステルス出金のプルリクエスト（0xbow、どの行も変更しません）: [Stealth withdrawals: pay a one-time ERC-5564 address and announce it in the same tx (unaudited) by siriusthemaster · Pull Request #141 · 0xbow-io/privacy-pools-core · GitHub](https://github.com/0xbow-io/privacy-pools-core/pull/141)
-   npm 上の Snap: [https://www.npmjs.com/package/eph-private-receive-snap](https://www.npmjs.com/package/eph-private-receive-snap)

*1 ポスト - 参加者 1 名*

[トピック全体を読む](https://ethresear.ch/t/state-of-stealth-payment-readiness-across-22-ethereum-wallets/26345)
