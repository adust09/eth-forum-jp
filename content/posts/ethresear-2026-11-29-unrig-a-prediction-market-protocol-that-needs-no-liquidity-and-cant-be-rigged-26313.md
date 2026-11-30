---
title: 'Unrig: 流動性を必要とせず、操作不可能な予測市場プロトコル'
original_title: >-
  Unrig: A Prediction Market Protocol That Needs No Liquidity and Can't Be
  Rigged
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26313
author: unrig
date: '2026-11-29'
category: Economics
tags:
  - economics
  - prediction-markets
  - mechanism-design
  - defi
  - smart-contracts
  - protocol-design
  - security
  - tokenomics
topic_id: '26313'
translated_at: '2026-11-30'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Unrig: A Prediction Market Protocol That Needs No Liquidity and Can't Be Rigged](https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26313) — unrig (2026-11-29)

## はじめに

Unrigは、イーサリアム上に構築された[[glossary/prediction-market|予測市場]]プロトコルです。これは、[[glossary/liquidity|流動性]]供給なしにカウンターパーティが自然に形成されることを可能にし、その取引メカニズム内での利益を伴う[[glossary/manipulation|操作]]の余地を排除します。前者は、[[glossary/prediction-market|予測市場]]がその誕生以来抱えてきた根本的な制約を取り除き、[[glossary/liquidity|流動性]]に縛られる製品から、人類の未来に関するあらゆる判断のための汎用インフラへと変貌させます。後者は、継続的に取引される市場が、外部規制当局による継続的な介入に頼ることなく、その数学的構造のみによって[[glossary/manipulation|操作]]を不採算にできることを証明します。

最も単純な[[glossary/prediction-market|予測市場]]を考えてみましょう。正しく予測した人が、誤って予測した人の資金を、投入した割合に応じて受け取るというものです。実際には、このようなモデルは全く機能しません。異なるタイミングで参加することは、非常に異なるレベルの[[glossary/risk|リスク]]を伴い、いつ参加しても全員が同じリターンを受け取るのであれば、全員が結果が確実になるまで参加を待つでしょう。カウンターパーティは形成されず、市場は存在できません。既存の設計では、価格変動によって駆動される[[glossary/arbitrage|裁定取引]]でこれを解決しますが、そのためには市場が十分な資本流入と取引活動を継続的に生み出す必要があり、その結果、[[glossary/liquidity|流動性]]の限界が[[glossary/prediction-market|予測市場]]が存在できる限界となります。Unrigはその道を選びません。各参加者が負う真の[[glossary/risk|リスク]]を直接測定し、リターンを[[glossary/risk|リスク]]に正確に見合うものにします。市場に最初から最後までごく少数の参加者しかおらず、価格がほとんど動かなくても、通常通り機能します。その結果、どんなトピックでも、どんな時でも、誰かが行動する意思さえあれば、[[glossary/prediction-market|予測市場]]は存在します。

[[glossary/manipulation|操作]]は金融市場が存在する限り存在してきました。なぜなら、あらゆる形態の[[glossary/manipulation|操作]]は同じ動機、すなわち[[glossary/manipulation|操作]]者がそれによって利益を得られるという動機を共有しているからです。既存の[[glossary/manipulation|操作]]対策の取り組みは、特定のテクニックの検出とブロックに焦点を当てていますが、根本的なジレンマに直面します。外部から見ると、[[glossary/manipulation|操作]]と通常の取引は同じに見えるのです。大量の買いの直後の売りは、ポンプ・アンド・ダンプである可能性もあれば、単なる心変わりである可能性もあります。外見上の行動は同じであり、動機だけが異なります。そして、いかなるシステムも動機を観察することはできません。[[glossary/manipulation|操作]]が利益を伴う限り、[[glossary/manipulation|操作]]対策ツールがどれほど進歩しても、それは続くでしょう。Unrigは特定のテクニックをブロックしようとはしません。代わりに、その数学的構造自体が利益の可能性を排除します。各参加者のリターンは、彼らが負う真の[[glossary/risk|リスク]]から厳密に計算式によって決定され、[[glossary/manipulation|操作]]者は計算式が与える以上のリターンを自分自身のために生み出すことはできず、[[glossary/manipulation|操作]]を実行するコストは厳密に正です。[[glossary/manipulation|操作]]者は依然としていかなる行動も取ることができますが、いかなる行動も彼らに利益をもたらすことはありません。これは[[glossary/manipulation|操作]]がブロックされるからではなく、誰もそれを行う理由がないからです。

市場が期限切れになった後、誰が勝ち、誰が負けたかを正確に決定する必要があります。これはすべてが依拠する前提であり、これが失敗すればすべてが崩壊します。[[glossary/liquidity|流動性]]の制約が取り除かれ、市場の数が上限なしになった場合、結果決定はその規模に対応する必要があります。Unrigは、無制限の市場数に対応し、既存のどの方法よりも信頼性の高い結果決定システムをゼロから再設計しました。

本稿では、[[glossary/risk|リスク]]価格設定の数学的構造と論理を完全に示し、[[glossary/manipulation|操作]]者が利益を得られないことを厳密に証明し、[[glossary/Settlement|決済]]プロセス、市場作成ルール、結果決定システム、コミュニティ主権投票 (Community Sovereign Voting) メカニズム、$UNRIGトークンの経済学、紹介配布ネットワーク (referral distribution network)、市場の倫理的境界、およびコントラクトセキュリティとパーミッションについて詳細に記述します。

## 第1章: カウンターパーティの形成

カウンターパーティが形成されるためには、誰かが最初に参入する意思がなければなりません。

人々は、最初に参入する[[glossary/risk|リスク]]がそれに見合ったリターンを得られるのであれば、最初に行動するでしょう。しかし、そのリターンが最初に行動した人々に届くためには、さらに2つの条件が満たされなければなりません。後から投入された資本が、最初に行動した人々のリターンに影響を与えないこと、そして敗者が勝者の資金を奪えないことです。

Unrigは、このために2つのメカニズムを設計しました。[[glossary/Risk-Duration-Integral|リスク期間積分 (T_acc)]]と、[[glossary/Early-Exit|早期退出]]のための[[glossary/Continuous-Integral-Pricing|連続積分価格設定]]です。どちらも同じ数値に依存しています。それは、オプションの[[glossary/market-probability|市場確率 (p)]]、つまり市場内の全資本のうち、そのオプションを支持する割合です。反対側を支持する割合 `1 - p` は、その瞬間に元本を失う確率、つまりあなたが負う[[glossary/risk|リスク]]です。[[glossary/Risk-Duration-Integral|T_acc]]は、その[[glossary/risk|リスク]]を秒ごとに合計し、リターンはその合計に応じて分配されます。最初に行動した人々が負った[[glossary/risk|リスク]]の毎秒はすでに記録されており、市場が期限切れになる前に結果がすでに決定されていても、後から投入された資本はそれに触れることはできません。[[glossary/Early-Exit|早期退出]]は`p`で[[glossary/Settlement|決済]]されます。退出する元本1単位につき、`p`だけを取り戻し、`1 - p`は残します。その瞬間の市場の判断により、その単位は確率`p`であなたのもとに留まり、確率`1 - p`で反対側に行きます。[[glossary/Early-Exit|早期退出]]は、あなたのものである部分のみを[[glossary/Settlement|決済]]します。残された`1 - p`はペナルティであり、すべての勝者に分配されます。敗者は勝者の資金を奪うことはできません。

本章の残りの部分では、これら2つのメカニズムを説明し、この構造内で[[glossary/manipulation|操作]]者が利益を得られない理由を示します。

### 1.1 リスク期間積分 (T_acc)

各オプションは、以下の割合で増加する変数[[glossary/Risk-Duration-Integral|T_acc]]を保持します。

```
T_acc increment per second = (1 − p) ÷ W
```

`W`はオプションにおけるすべての現在のポジションの総元本、`M`は市場におけるすべてのオプションの総現在の元本、`p = W ÷ M`はオプションの[[glossary/market-probability|市場確率]]です。`1 - p`は反対側を支持する資本の割合であり、反対側とは他のすべてのオプションを意味します。

毎秒、ポジションはそれが負う[[glossary/risk|リスク]]に等しい[[glossary/Allocation-Weight|配分ウェイト]]を蓄積します。分子の`1 - p`は[[glossary/risk|リスク]]であり、その側が毎秒発行するウェイトでもあります。分母の`W`は、そのウェイトがどのように分割されるかを決定します。特定の秒に発行されるウェイトは、その側のすべてのポジション間で元本に比例して共有されるため、共有する元本が多いほど、元本1単位あたりが受け取る量は少なくなります。

あなたが参入すると、[[glossary/Risk-Duration-Integral|T_acc]]の現在の値があなたの[[glossary/entry-snapshot|エントリースナップショット]]として記録されます。市場が期限切れになると、システムは各オプションの[[glossary/Risk-Duration-Integral|T_acc]]の最終値をロックします。最終値からあなたの[[glossary/entry-snapshot|エントリースナップショット]]を引いたものが、あなたが蓄積した[[glossary/Risk-Duration-Integral|リスク期間積分]]です。あなたの[[glossary/Allocation-Weight|配分ウェイト]]は次のとおりです。

```
Allocation Weight = Principal × Risk Duration Integral
```

市場が期限切れになる前に結果がすでに決定されているが、取引がまだ開いている場合を考えてみましょう。この時点で勝ちオプションに殺到する資本は、既知の結果を支持しています。それでも、最初に行動した人々がすでに蓄積したウェイトに触れることはできません。過去の毎秒のウェイトはすでに記録されています。新しい資本は、それが到着した瞬間からのみ蓄積でき、いかなる金額もすでに過ぎ去った秒を買うことはできません。さらに、その流入自体が、到着後の毎秒に発行されるウェイトをゼロに近づけます。それは自らの側の`p`を1に近づけるため、`1 - p`はゼロに近づき、`W`に加算されるため、より多くの元本がそのウェイトを共有することになります。流入がどれほど大きくても、それが全体として獲得できるシェアには上限があり、流入が増え続けるにつれてそのシェアはゼロに縮小します。

[[glossary/Allocation-Weight|配分ウェイト]]は、市場が期限切れになったときにのみ決定できます。あなたが購入したときにあなたの[[glossary/entry-snapshot|エントリースナップショット]]はロックされますが、あなたが保有している間に[[glossary/Risk-Duration-Integral|T_acc]]がどれだけ速く成長するかは、あなたの側と反対側のすべての参加者の参入と退出に依存します。

### 1.2 早期退出とペナルティ価格設定

市場が期限切れになる前に、いつでも任意のポジションを[[glossary/Early-Exit|早期退出]]できます。退出する元本1単位につき、`p`を取り戻し、`1 - p`を残します。その瞬間の市場の判断により、その単位は確率`p`であなたのもとに留まり、確率`1 - p`で反対側に行きます。[[glossary/Early-Exit|早期退出]]は、あなたのものである部分のみを[[glossary/Settlement|決済]]します。残された`1 - p`はペナルティであり、すべての勝者に分配されます。

Unrigは、[[glossary/Early-Exit|早期退出]]ペナルティに[[glossary/Continuous-Integral-Pricing|連続積分価格設定]]を適用します。退出額は無限に多くの微小要素として扱われ、それぞれがその瞬間の確率で価格設定されます。退出される各部分はオプションの確率を低下させるため、残りを退出するにはより多くのコストがかかります。

退出額を`h`とします。退出前、オプションの元本を`W`、市場の総元本を`M`、反対側の元本を`B = M - W`とします。`s`が退出された後の瞬間確率は次のとおりです。

```
p(s) = (W − s) ÷ (M − s)
```

各微小要素`ds`からの純収益は`p(s)・ds`です。`0`から`h`まで積分すると：

```
Net Proceeds = h − B · ln(M ÷ (M − h))
Total Penalty = B · ln(M ÷ (M − h))
```

経路独立性 (Path independence)。総ペナルティは、退出がどのように分割されるかに依存しません。`h`を2つの退出に分割し、連続して実行します。2番目の退出が開始されるとき、`W`と`M`はそれぞれ最初の退出量だけ減少していますが、`B`は変化していません。したがって、その積分区間は最初の退出が終了したところから正確に始まり、2つを合わせると`0`から`h`までの単一の積分に等しくなります。一度にすべて退出しても、10回に分けて退出しても、10の異なるアドレスから退出しても、総ペナルティは同じです。

敗者のロックイン (Loser lock-in)。オプションの確率がゼロに近づくと、ペナルティ率は100%に近づきます。

### 1.3 操作者が利益を得られない理由

[[glossary/risk|リスク]]価格設定メカニズムと[[glossary/Early-Exit|早期退出]]ペナルティメカニズムは、資本の各単位に対するリターンがそれが負う[[glossary/risk|リスク]]によって厳密に決定され、各[[glossary/Early-Exit|早期退出]]のコストが市場の状態によって厳密に決定されることを保証します。どちらも客観的変数のみを入力として受け取ります。参加者を特定したり、意図を判断したりすることはありません。

このシステムでは、すべての参加者が保有するすべてのポジションには、[[glossary/Early-Exit|早期退出]]と[[glossary/Settlement|決済]]まで保有するという2つの可能な結末しかありません。[[glossary/Early-Exit|早期退出]]はペナルティを支払うことを意味するため、純収益は投入額よりも厳密に少なく、確実な損失となります。[[glossary/Settlement|決済]]まで保有することは、リターンが予測が正しかったかどうか、およびどれだけの[[glossary/risk|リスク]]を負ったかによって完全に決定されることを意味します。これは正直な参加です。第三の道はありません。従来の市場で最も典型的な[[glossary/manipulation|操作]]を、このシステムでどのように展開するか考えてみましょう。確率が低いときに大量に購入し、その後確率を上げてフォロワーを引き込むというものです。[[glossary/manipulation|操作]]者も、最終的にはこれら2つの退出のいずれかを通じて市場を去らなければならず、どちらも過剰なリターンを提供しません。

これらのルールは[[glossary/manipulation|操作]]の検出に依存しません。なぜなら、[[glossary/manipulation|操作]]と通常の行動は外部から区別できないからです。また、いかなる中央当局による監視や執行にも依存しません。すべてのルールは[[glossary/blockchain|ブロックチェーン]]上の[[glossary/immutable-code|不変コード]]に記述され、すべての参加者に対して自動的、平等に、例外なく執行され、誰も誰かのために裏口を開けることはできません。この構造内では、[[glossary/manipulation|操作]]は不採算です。これはそれがブロックされるからではなく、誰もそれを行う理由がないからです。

## 第2章: 決済

市場が期限切れになり、結果が判明すると、[[glossary/Settlement|決済]]が開始されます。[[glossary/Allocation-Weight|配分ウェイト]]は市場が開いている間リアルタイムで蓄積され、期限切れになった瞬間にロックされます。結果が判明すると、各人が受け取る金額は完全に決定されます。

[[glossary/Settlement|決済]]は厳格な資金の流れに従います。資金プールを合計し、まず勝ち側の元本をすべて返還し、残りを利益プールとして扱い、利益プールから15%の[[glossary/Protocol-fee|プロトコル手数料]]を徴収し、最後に残りの利益を[[glossary/Allocation-Weight|配分ウェイト]]に応じて勝ち側に分配します。これらの段階は逆転できない固定順序で実行され、資金は段階間で混ざることはありません。勝ち側の元本は、手数料が徴収される前に完全に確保されます。正しい結果を支持し、[[glossary/Settlement|決済]]まで保有した参加者は、参加によって損失を被ることはありません。

ユーザーが投入した全額はオプションのプールに入り、参入時に手数料は差し引かれません。市場が期限切れになると、各オプションに残っている元本と、市場が開いている間にすべての[[glossary/Early-Exit|早期退出]]者が支払った総ペナルティが、総資金プール、つまり分配可能なすべての資金を構成します。

```
Total Fund Pool = sum of all options' current remaining principal + Penalty Pool
```

[[glossary/Settlement|決済]]の最初のステップは、勝ち側の元本を返還することです。各勝者は、勝ちオプションにおける自分のポジションの現在の元本全額を取り戻します。負けオプションの元本は返還されません。それはペナルティプールと合わせて利益プールを構成します。

```
Profit Pool = Total Fund Pool − all winning-side principal
Protocol Fee = Profit Pool × 15%
```

[[glossary/Protocol-fee|プロトコル手数料]]は、クリエイター (creator) 40%、ステーキングプール (staking pool) 40%、プロトコル財務 (Protocol Treasury) 20%という固定比率で3者に分割されます。市場にプロモーターがいる場合、プロモーターはプロトコル手数料の10%とミントされた$UNRIGの2.5%を、第7章で定義されたプロモーターウェイト比率に比例して受け取り、クリエイターの対応するシェアはそれに応じて減少します。

[[glossary/Protocol-fee|プロトコル手数料]]が徴収された後、残りの利益は、勝ちオプションのすべての保有者に[[glossary/Allocation-Weight|配分ウェイト]]に応じて分配されます。

```
Distributable Profit = Profit Pool − Protocol Fee
Individual Profit Distribution = individual allocation weight ÷ total allocation weight of all winners × Distributable Profit
```

[[glossary/Allocation-Weight|配分ウェイト]]は、第1章で元本と[[glossary/Risk-Duration-Integral|リスク期間積分]]の積として完全に定義されました。[[glossary/Settlement|決済]]時、このウェイトは利益を分配するために直接使用されます。各勝者の純支払い (net payout) は、元本返済 (principal repayment) と利益分配 (profit distribution) の合計です。

```
Individual Net Payout = Principal Repayment + Profit Distribution
```

各ユーザーは、市場ごとに1回のみ請求できます。支払われるべきものはすべて無期限に請求可能です。

*3件の投稿 - 1人の参加者*

[トピック全文を読む](https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26313)
