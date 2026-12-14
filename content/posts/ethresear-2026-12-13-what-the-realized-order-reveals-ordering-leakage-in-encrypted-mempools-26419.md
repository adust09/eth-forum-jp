---
title: 確定した順序が明かすもの：暗号化メムプールにおける順序リーク
original_title: 'What the realized order reveals: ordering leakage in encrypted mempools'
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/what-the-realized-order-reveals-ordering-leakage-in-encrypted-mempools/26419
author: arianaraghi
date: '2026-12-13'
category: Cryptography
tags:
  - cryptography
  - mempool
  - privacy
  - censorship-resistance
  - economics
  - mechanism-design
  - pbs
  - research
topic_id: '26419'
translated_at: '2026-12-14'
translator: gemini-2.5-flash
---

> [!note] 原文
> [What the realized order reveals: ordering leakage in encrypted mempools](https://ethresear.ch/t/what-the-realized-order-reveals-ordering-leakage-in-encrypted-mempools/26419) — arianaraghi (2026-12-13)

皆さん、こんにちは。

これは、WPPT 2026（Asiacrypt 2026併催の第1回プライバシー保護技術ワークショップ）で行ったトークの完全版です。あらゆる[[glossary/Encrypted-Mempool|暗号化メムプール]]設計が共有している「ギャップ」について扱っています。内容は順序が固定されるまで隠されたままであり、私の知る限り、あらゆるプライバシーの定義はその時点で止まっています。中身が何も公開される前の段階で、**包含セットと順序そのもの**が一体何を明らかにしているのかについて、誰も問うていません。

論文 (PDF):  
[olr-eprint.pdf](https://ethresear.ch/uploads/short-url/9jnFk3c11u6oZK6mZeilwcJPHPt.pdf) (447.4 KB)

コード、データ処理、数値チェック、Lean 4の形式化、および両方の論文：[GitHub - aryaethn/ordering-leakage · GitHub](https://github.com/aryaethn/ordering-leakage)

**TL;DR（要約）**

-   **順序リーク耐性 (OLR)** という[[glossary/Zero-Knowledge-Proof|不当性（あるいは識別不可能性）ゲーム]]を定義します。アドバーサリは、ターゲットスロットの順序が固定される瞬間までのパブリックトランスクリプトを観測し、この時点ではまだ何も公開されていません。
-   包含および順序付けが公開データのみを読み取る場合（私はこのようなプロトコルを**ブラインド**と呼びます）、OLRは正確にコンテンツ秘匿性と一致し、順序は何も追加情報を与えません。これら2つが乖離するのは、プロトコルが例えばシールドされた手数料のソートなど、シールドデータに対して計算を行う場合に限られます。
-   手数料に対してスワップギャップ $\Delta$ で応答する包含ルールは、少なくとも $\Delta$ をリークします。**完全ブロックを伴う検閲証拠付きの手数料優先順位付けは、限界における手数料ランキングを完全にリークします**（アドバンテージ 1）。包含が公開計算可能な場合、ラッパー自体がランキングを明かす必要があるため、手数料の秘匿化は不可能です。**ペーストプライス（定額提示価格）なら回避できます**：ゼロ知識で検証される公開ベースフィーのチェックにはコストがかかりません。
-   単一スロットについて、**正確なプライバシー・厚生フロンティア**を示します：与えられたリーク量に対して、どれだけの配分厚生を諦めなければならないかを示しています。
-   順序は、リリーサー（送信者、鍵パブリッシャー、委員会メンバーなど）が情報を公開する前に条件付けに使える情報でもあります。順序が $\varepsilon$ リークする場合、それはリリーサーにとって高々 $\varepsilon \min(\mathbb{E}[D^+], \mathbb{E}[D^-])$ の価値があり、この境界はタイトです。
-   **メインネット**において、今日の割当ポリシーから order-before-opening 設計が継承するリークとして解釈すると：順序は2人の支払い者のうち高い方をアドバンテージ 0.79（2024年）および 0.61（2025年）で特定します。市場レートの2倍および半分の選ばれたペアは、手数料ブラインドの帰無仮説下での 0.003 に対し、0.84および 0.89 で特定されます。
-   有限ケースの結果は Lean 4 で機械検証済みです：標準公理のみを使用し、`sorry` はありません。

**1. ギャップ**

各スロットには4つのイベントがあります：可用性の固定、包含の固定、順序の固定、コンテンツの公開。既存の定義は包含の時点（またはそれ以前）で止まっています：

-   MCPの秘匿ゲームは、トランザクションがバレンシーに入る時に停止します。
-   バッチ処理された[[glossary/Threshold-Encryption|閾値暗号]]の定義は復号まで保持され、最終的な順序については明示的にアグノスティック（無関係）です。
-   封印入札オークション（sealed-bid auction）のゲームは公開（リビール）で停止します。

「順序の固定」と「コンテンツの公開」の間の区間は空白のまま残されています。

重要な違いは、**order-before-opening (OBO)** と **open-then-order (OTO)** の対比です：

-   **OBO:** 鍵がリリースされる前に暗号文を順序付ける[[glossary/Encrypted-Mempool|暗号化メムプール]]、LUCID方式のコミット・リビール、およびチケットファーストの閾値[[glossary/Key-Encapsulation-Mechanism|IBE]]設計。ここでは、コンテンツがまだシールドされている間に順序が公開されます。
-   **OTO:** MCP。デコードされたバッチに対して決定論的ルールで順序付けを行うため、公開前にリークする順序が存在しません。

**2. 順序がリークする場合としない場合**

このゲームはアドミッシビリティ述語によってパラメータ化されます。最も弱い述語は、2人のユーザー間で手数料をスワップし、他の何も変更しません。ここから3つの事実が導かれます：

-   **ブラインドプロトコル**（公開フィールド、有効性ビット、およびパブリックランダムネスから包含と順序が計算される場合）：OLRは可用性時点のコンテンツ秘匿性と等価になります。順序は、ラッパーがすでに示していること以上の情報を追加しません。
-   **シールドデータの順序付け**：委員会（または[[glossary/Trusted-Execution-Environment|TEE]]、あるいは閾値[[glossary/Fully-Homomorphic-Encryption|FHE]]）が暗号化された手数料をソートし、復号前に順定置換のみを公開する[[glossary/Encrypted-Mempool|暗号化メムプール]]を考えます。これは標準的な仮定の下ではコンテンツを秘匿しますが、2ユーザーの手数料スワップに対してアドバンテージ 1 で OLR を失います。OBOプロトコルにおけるシールド手数料の優先順位付けは、プライベートなコンテンツとパブリックな入札を意味します。
-   **ランダムネス・フェアな順序付け**（EIP-7956スタイル、パブリックなラッパーフィールド上）：順序は包含セットに何も追加しません。手数料に依存するすべての要素は、どのトランザクションがインクルージョンされたかという点に移行します。

**3. 手数料応答型の包含はリークし、検閲証拠によって状況は悪化する**

ユーザー $u$ が $f$ を支払い、別の指定されたユーザーが $f'$ を支払うとき、ユーザー $u$ が包含される確率を $q_u(f, f')$ とします。$\Delta_{\mathrm{swap}} = \sup |q_u(f,f') - q_u(f',f)|$ を**スワップギャップ**と呼びます。

-   **定理:** アトリビューラブルなラッパーを持つ任意のプロトコルは、少なくとも $\Delta_{\mathrm{swap}}$ の OLR アドバンテージを持ちます。証明は1行ですが、何が不要であるかに注意してください：検閲証拠も、ランダムネス・フェアな順序付けも不要であり、これは OBO と OTO の両方に当てはまります。
-   **系 (Corollary):** 検閲証拠付きの包含と、バインドされたキャパシティの下での手数料優先ルールを用いると、アドバイザーは上位の入札で $B-1$ 個の場所を埋めるため、ターゲットのペアは1つの場所を競い合うことになります。このとき $\Delta_{\mathrm{swap}} = 1$ となり、順序のプライバシーは一切なくなります。
-   **補題:** 包含が**公開計算可能**である場合（利用可能なラッパーのパブリック部分から誰でも $I_s$ を再計算できる。これは[[glossary/Inclusion-List|インクルージョンリスト]]が目指すところです）、ラッパーフォーマット自体が手数料の比較を明かす必要があります。シールドされた手数料を用いた公開計算可能な手数料優先順位付けは不可能です。
-   **ペーストプライス（定額提示価格）は問題ありません:** 包含が有効性ビット（公開リザーブ以上の手数料、ZKで証明済み）に加えて到着順序または宝くじのみを読み取る場合、プロトコルはブラインドであり、有効なラッパーの間では何もリークしません。失われるのは、支払い意欲による稀少な空間の配分です。

Ethereumにとってこれは何を意味するかというと：[[glossary/Encrypted-Mempool|暗号化メムプール]]を、公開検証可能な包含および完全ブロック下の手数料優先順位付けと組み合わせた場合、手数料がどのようにシールドされていようとも、限界における手数料ランキングを隠すことはできないということです。ペーストプライス、ランダム化された優先順位（次節）、または送信者の匿名性のいずれかを選ぶことになりますが、それぞれにコストがかかります。

**4. プライバシーのコスト：1スロットのフロンティア**

$n$ 人の入札者、1つの利用可能な場所、そして手数料のうち $m$ 個を置換する可能性のあるアドバーサリを考えます。リーク量 $\varepsilon$ における最適な期待厚生は、以下のポイントの上部凹包（upper concave envelope）となります：

$$\Big(\ell_j, \bar f_{(j)}\Big),\qquad \ell_j = \frac{\min(j, \lfloor m/2 \rfloor, n-j)}{j},$$

ここで $\bar f_{(j)}$ は上位 $j$ 個の手数料の平均です。最適解は、「上位 $j$ 人の入札者から一様にランダムに1人選ぶ」という形式のルールを最大2つまで混合します。

10人の入札者と指数分布する手数料を想定し、第一ベスト（first-best）厚生の割合として表した例：

| リーク量 $\varepsilon$ | 0 | 0.25 | 0.5 | 1 |
| --- | --- | --- | --- | --- |
| ペアワイズ・アドバーサリ ($m = 2$) | 0.34 | 0.64 | 0.83 | 1.00 |
| すべての手数料を置換するアドバーサリ ($m = 10$) | 0.34 | 0.51 | 0.67 | 1.00 |

すべての手数料を置換する可能性のあるアドバーサリに対して、低額の入札者を切り捨てる宝くじ方式は、切り捨てる割合に比例してリークします。少数の上位セットに集中させると、第一ベストと同じくらい多くの情報がリークします。

**5. 順序とリリース決定（BSRへのリンク）**

LUCIDでは送信者がリリースするかどうかを決定し、閾値設計では委員会のメンバーがシェアをリリースするかどうかを決定します。プロトコルが OBO である場合、これらの決定の前に順序は公開されます。

順序決定後のビューがコンテンツプロファイル間で $\varepsilon$-近傍（全変動距離において）である場合、それに基づく条件付けは高々 $\varepsilon \min(\mathbb{E}[D^+],\mathbb{E}[D^-]) \le \varepsilon,\mathrm{osc}(D)/4$ の価値を持ちます。ここで $D$ は、保留することによる利得からリリースすることによる利得を引いたものです。2状態の例はこの限界を正確に達成します。

これは[[glossary/Blind-Simultaneous-Release|Blind Simultaneous Release (BSR)]]（私の過去の投稿）を補完するものです。BSRは、他者のリリース値に対するオプションを排除します。チケットファーストのインスタンス化では、チケットは $B[n]$ に入り、エスクローは $B[n+1]$ の後に開始されます。したがって、実行順序が $B[n]$ で固定される場合、それはすべてのエスクロー決定の前に公開され、以下の2つのケースが生じます：

-   チケットがパブリックなフィールドのみから順序付けられる場合、順序はブラインドであり、この追加のオプションは無視できるほど小さくなります。
-   順序がシールドデータから計算される場合、それは $\mathrm{osc}(D)/4$ までの価値を持つ可能性があります。BSRはその部分を排除しません。

同じメカニズムから1つの建設的な設計が導かれます：ペーストプライスによる包含、強制オープン（タイムロックまたは鍵シェアに対するBSR）、そして公開された手数料による順序付けです。これにより、順序リークなしで手数料に応じたポジション販売が可能になります。強制オープンは、送信者が安価にインクルージョンを獲得した後にリリースするかどうかを決定するのを防ぐものです。

**6. 今日のビルダーが公開しているもの**

メインネットでは手数料が公開されているため、これは現在のEthereumに対するプライバシー攻撃ではありません。私が測定しているのは、**今日の割当ポリシーのリーク関数**です：手数料がシールドされている一方で空間を割り当てるパーティが今日のポリシーを維持した場合（エンベロープビルダー、シールドされた手数料をソートする委員会、あるいは早期復号を行う連合体によってインフォームドされたビルダー）、OBO設計が何をリークするかを示しています。

データ：2024年3月19日から21日、および2025年11月4日から6日までの2つの3日間ウィンドウ、それぞれ約21kブロック、400万〜500万件のトランザクション。パブリックメムプールは Flashbots mempool dumpster から、ポジションは Blockchair から取得し、95%ブロックブートストラップ区間を算出しています。

|  | 2024年 | 2025年 | 帰無仮説 (null) |
| --- | --- | --- | --- |
| 順序が高額な支払い者を特定する（両方包含された場合） | 0.79 | 0.61 | 0.0004 / 0.002 |
| 選ばれたペア（市場レートの $\ge 2\times$ vs $\le \frac{1}{2}\times$）、包含と順序 | 0.84 | 0.89 | 0.002 / 0.003 |
| 選ばれたペア、包含のみ | 0.20 | 0.06 | 0.002 / 0.003 |

予想外だった2つの事象があり、そのまま報告します：

-   包含の応答性は混雑とともに上昇すると予想していました。しかし実際は**U字型**でした：ほぼ空のブロックで最も高く、ターゲット付近で最も低くなり、1.5×ターゲットを超えると再び上昇します。ほぼ空のブロックでの急上昇は説明がついていません。私の仮説（ほぼゼロの支払い者の非価格的排除）は未検証です。
-   ブロックの約73%にゼロチップのトランザクションが含まれており、これは今日の限界において包含が手数料オークションではないことの十分な証拠となります。

今日のメインネットには公開検証可能な包含ルールがないため、これらの数値は系を検証するものではありません。しかし、導入されたポリシーの下でチャネルが十分に大きいことを立証し、強制インクルージョンリストが到着した際の基準値（ベースライン）を提供します。

**私の仮定と、未解決の問題**

-   **アトリビューラビリティ（帰属可能性）。** この境界には、送信者がラッパー内で可視であることが必要であり、これは私の知る限りのすべての設計に当てはまります。送信者の匿名性のもとではリーク量は定量化されておらず、苦情を申し立てることで苦情者が省略されたトランザクションにリンクされてしまうため、検閲証拠と非リンク性が共存できるかどうかは不明です。
-   **キャパシティが1より大きい場合。** フロンティアが正確なのは単一の場所の場合のみです。$B$ トランザクションのブロックの場合、結果はセットになり、勝者間の相関関係が重要になり、重要な補題の代替案は知られていません。これはプロトコルデザイナーが実際に使うべき結果ですが、未解決です。
-   最適プライベートルールの**インセンティブ整合性**は未解決です。
-   **多くのスロット。** あるスロットで除外されたトランザクションは次のスロットで再出現するため、リークはスロット間で合成されます。まだ分析されていません。
-   **未形式化:** 暗号学的還元（閾値暗号とZKハイブリッド）はペーパー上で証明されていますが、機械チェックはされていません。Lean はそれらの統計的スケルトンをカバーしています。

特に以下の2点についてフィードバックをいただきたいです：

1.  現在のインクルージョンリストおよび[[glossary/Encrypted-Mempool|暗号化メムプール]]の設計は、ブロックがいっぱいのときに手数料で優先順位付けを行うことを意図していますか？ もしそうなら、系が直接適用されます。
2.  検閲の苦情を依然として許可しつつ、送信者匿名のサブミッションに取り組んでいる人はいますか？

**参考文献**

-   Multiple Concurrent Proposers: Why and How: [Multiple Concurrent Proposers: Why and How](https://eprint.iacr.org/2025/1772)
-   Mempool Privacy via Batched Threshold Encryption: [Mempool Privacy via Batched Threshold Encryption: Attacks and Defenses](https://eprint.iacr.org/2024/669)
-   Censorship-Resistant Sealed-Bid Auctions on Blockchains: [Censorship-Resistant Sealed-Bid Auctions on Blockchains](https://eprint.iacr.org/2025/2127)
-   EIP-8184, LUCID encrypted mempool: [EIP-8184: LUCID encrypted mempool](https://eips.ethereum.org/EIPS/eip-8184)
-   Towards Encrypted Mempools from Threshold IBE without Batching: [Towards Encrypted Mempools from Threshold IBE without Batching](https://ethresear.ch/t/towards-encrypted-mempools-from-threshold-ibe-without-batching/26040)
-   Reveal optionality in encrypted mempools (BSR): [Reveal optionality in encrypted mempools: how big is the sender’s free option, and a post-quantum way to remove it](https://ethresear.ch/t/reveal-optionality-in-encrypted-mempools-how-big-is-the-sender-s-free-option-and-a-post-quantum-way-to-remove-it/26169)
-   EIP-7805, fork-choice enforced inclusion lists: [EIP-7805: Fork-choice enforced Inclusion Lists (FOCIL)](https://eips.ethereum.org/EIPS/eip-7805)
-   EIP-7956 discussion: [https://ethereum-magicians.org/t/eip-7956-tx-ordering-via-block-level-randomness/24084](https://ethereum-magicians.org/t/eip-7956-tx-ordering-via-block-level-randomness/24084)
-   The Illusion of Payload Blindness: Why MEV Mitigations Fail in Practice: [The Illusion of Payload Blindness: Why MEV Mitigations Fail in Practice](https://eprint.iacr.org/2026/2265)
-   Flashbots Mempool Dumpster: [https://mempool-dumpster.flashbots.net/](https://mempool-dumpster.flashbots.net/)

*2 posts - 2 participants*

[Read full topic](https://ethresear.ch/t/what-the-realized-order-reveals-ordering-leakage-in-encrypted-mempools/26419)
