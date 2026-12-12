---
title: 順序の重要性：セキュリティトークンにおける規制アクションの形式検証
original_title: 'Order Matters: Formal Verification of Regulatory Actions on Security Tokens'
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/order-matters-formal-verification-of-regulatory-actions-on-security-tokens/26406
author: jay-oraclizer
date: '2026-12-12'
category: Applications
tags:
  - applications
  - smart-contracts
  - eip
  - security
  - formal-verification
  - economics
topic_id: '26406'
translated_at: '2026-12-12'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Order Matters: Formal Verification of Regulatory Actions on Security Tokens](https://ethresear.ch/t/order-matters-formal-verification-of-regulatory-actions-on-security-tokens/26406) — jay-oraclizer (2026-12-12)

2025年6月、米司法省 (DOJ) は投資詐欺に関連する約2億2,500万ドルのステーブルコインを押収するため動き出した（[発表](https://www.justice.gov/usao-dc/pr/largest-ever-seizure-funds-related-crypto-confidence-scams)）。発行体は当該トークンを凍結し、バーン（焼却）した上で、その価値を米国政府に再発行した（[分析](https://www.trmlabs.com/resources/blog/us-doj-announces-largest-ever-seizure-of-funds-related-to-crypto-scams)）。法的な観点では、トークンは差し押さえられたものの、没収（フォーフェイト）自体はまだ決定されていなかった。一方、オンチェーン上の記録は、償還と売却と同様に、単なるバーンと新しい発行に過ぎない。**トークンの記録には、差し押さえが行われたこと、どの命令に基づくものだったのか、あるいはそれがどのように取り消されるのかについては一切記されていない**。

2つのプロセスが1つの残高に到達するとき、順序が重要になる。2023年のブリッジハックで流出した約6,300万ドルの資金は司法省の指示で凍結されたが、2025年にはシンガポールの清算人の要請によりニューヨークの破産裁判所がその凍結継続を命じ、一方で米国の集団訴訟でも同じ資金が要求された（[報道](https://finance.yahoo.com/news/multichain-liquidators-win-key-ruling-205321890.html)）。トークンはこれら3つの事象すべてに対して、1つのアドレスにつき1つのフラグを保持している。**そのため、1つのためにフラグを解除すれば、すべてのために解除されてしまう**。

[[glossary/RWA-platforms|RWAプラットフォーム]]や[[glossary/Tokenized-investment-funds|トークン化投資ファンド]]の標準規格は、こうしたプリミティブを意図的に汎用的なままにしている。[[glossary/ERC-7943|ERC-7943]]は設計上最小限である。すなわち、1アカウントあたり1つの凍結額を持ち、「中立性のため」に名付けられた `forcedTransfer` を備え（[命名の背景](https://eips.ethereum.org/EIPS/eip-7943#notes-on-naming)）、さらなる機能は[[glossary/extensions|拡張機能]]に委ねられている（[拡張性](https://eips.ethereum.org/EIPS/eip-7943#extensibility)）。[[glossary/ERC-3643|ERC-3643]]も同様のペアを提供しているため、差押え、没収、清算、リカバリーのすべてを1回の関数呼び出しで実行できる。この抑制された設計によって優れたベースレイヤーとなっているが同時に、上位レイヤーに対して**「各法的行為が何を意味するか」**と**「行為同士が交差したときに何が起きるか」**という2つの疑問を残している。[[glossary/ERC-8546|ERC-8546]]はそのレイヤーとして記述されている。

我々は、Isabelle/HOLによる機械検証済み証明を用いて、その両方を[[glossary/Formal-Verification|形式検証]]した。[[glossary/ERC-8319|ERC-8319]]の6つの規制アクションを出発点としてその型を修正し、それらの型が引き起こすダイナミクスを分類した。その結果、**21ペア中9ペアにおいて、順序によって結果が変わる**ことが判明した。各事実は、すべてのセキュリティ・トークン標準が下さなければならない決定事項を示している。本稿では、提案され議論が公開されている[[glossary/ERC-8546|ERC-8546 (TRUST)]]がどのようにそれぞれの決定を下しているか、その選択について何が証明されているか、証明がコードのどこまで到達しているか、そして定理が何を未解決のままにしているかを示す。[以前の記事](https://ethresear.ch/t/can-we-verify-an-erc-not-just-its-code/25926)では、コードだけでなく[[glossary/ERC|ERC]]自体を検証できるかという問いを投げかけたが、本稿はその約束の成果である。

要約：

-   6つのアクションには6つのペアワイズで異なる法的効力シグネチャがあり、そのうち4つは現在1回の呼び出しでチェーンに到達する。
-   21ペア中9ペアが可換ではなく（順序に依存し）、すべてのコマンドシーケンスは60個の標準形のいずれかに帰着し、1つの効果を解除すると別の効果が暗黙的に解除される可能性がある。
-   したがって、いかなる標準も、アクションの型付け、コマンドが作用するステート、ライブな命令が共存する方法、終了が終了するもの、そしてレコードが保持するものを決定しなければならない。
-   ERC-8546は、型付きコマンド、命令ごとの1つのケース、および16の遷移ルールによってこれを決定し、到達可能なすべてのステートに対して形式検証されている。モデルをコードに結びつけることで、モデルに関する証明だけでは発見できなかったギャップが見つかった。
-   初期のリリースにおいて、FREEZEの証明はコンパイルされたバイトコードにまで到達していた。そのバイトコード上では、どのような整形式の入力であっても、モデルが示す以外の動作をさせることは不可能である。
-   我々の最初の選択肢のいくつかは、すべての証明を通過したにもかかわらず間違っていた。パブリックレビューによってそれが発見され、その修正は現在定理となっている。

## 1\. ダイナミクスより前の型

ERC-8319は、可逆性、所有権、ファイナリティという3つの座標に沿って、各アクションに法的効力を与えている。我々はこれらを型付きディスクリプタとし、アクションからディスクリプタへの写像が[単射](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L423)であることを証明した。

\\delta(a) = \\bigl(\\mathrm{rev}(a),\\ \\mathrm{own}(a),\\ \\mathrm{fin}(a)\\bigr), \\qquad \\delta(a) = \\delta(b) \\;\\Longrightarrow\\; a = b

**同じシグネチャを持つ2つのアクションは存在しない**ため、任意の2つを1つの操作として扱うと法的区別が失われる。

[![図1](https://ethresear.ch/uploads/default/optimized/3X/a/f/afbd08ea1e188f42463a382ea919da58839aacad_2_690x241.png)](https://ethresear.ch/uploads/default/original/3X/a/f/afbd08ea1e188f42463a382ea919da58839aacad.png "図1")

*図1：6つのアクションとそれらの法的効力シグネチャ。どの2つの行も等しくなく、CONFISCATEとLIQUIDATEは所有権のみが異なる。6つのうち4つは、現在1回の強制移転呼び出しを通じてチェーンに到達する。*

型はステートマシンも駆動する。遷移は[そのディスクリプタが名付けるステートに着地し](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L445)、LIQUIDATEとRECOVERは[ステートを変更せずに資産を移動させ](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L452)、執行移転は[独自のゲート上で実行される](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L519)。これがTRUSTにおける「型付き (typed)」の意味である。ERC-8546は、すべてのアクションとその取り消しを独自のコマンドとし、そのイベントとレシートで名前を明記し、異なる効果を持つ操作に対するアクション名の使用を禁止している（[仕様](https://github.com/jay-oraclizer/ERCs/blob/1ad5b773428de31d9c48a6d142e7bdc0d27cdd46/ERCS/erc-8546.md#scope-and-conformance)）。共有呼び出しにおける理由引数は、ラベルが何も制約しないため[却下された](https://github.com/jay-oraclizer/ERCs/blob/1ad5b773428de31d9c48a6d142e7bdc0d27cdd46/ERCS/erc-8546.md#typed-commands-over-a-reason-argument)。なぜなら、値の減少が依然として凍結として記録される可能性があるからである。

## 2\. 21のペア

ヴィタリックによる[形式検証に関する投稿](https://vitalik.eth.limo/general/2026/05/18/fv.html)では、「最も厄介なバグはインタラクションバグである」と述べられている。規制アクションにおいて、まさにインタラクションこそが主題である。ERC-8319の資産ごとのモデルには、5つのステートと7つの遷移ラベル（4つのアクションと、 UNFREEZE、UNRESTRICT、RELEASEの取り消し）がある。我々は[Isabelle/HOL](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L189)において、すべての順序なしペアを分類し、可換ではない各ペアに対する[証拠ステート (witness state)](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L195)を用意した上で、すべてのコマンドシーケンスを[標準形に縮約した](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L1115)：

```
theorem pair_classification_cardinality:
  "length commuting_pairs = 12 ∧
   length noncommuting_pairs = 9 ∧
   length all_unordered_pairs = 21"

theorem normal_forms_cardinality: "length normal_forms = 60"
theorem every_word_has_normal_form: "state_vector as ∈ set normal_forms"
```

[![図2](https://ethresear.ch/uploads/default/optimized/3X/1/6/16712010477666eae4450e6f6b5eae3d4cce89b8_2_690x351.png)](https://ethresear.ch/uploads/default/original/3X/1/6/16712010477666eae4450e6f6b5eae3d4cce89b8.png "図2")

*図2：21のペア。網掛けされた9つのセルは、順序によって最終ステートが変化する場所であり、それぞれが2つの順序によって異なる結果で終了する開始ステートを表している。*

キューがどれほど長くなろうとも、60個の短いキューのいずれかのように振る舞うため、モデル全体を網羅的に検証できる。さらに3つの結果がマップを完成させる：

-   **[[glossary/input-provenance|来歴 (Provenance)]]**: FROZEN、SEIZED、またはCONFISCATEDに到達するには、[その名前を持つアクションが必要である](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L265)。
-   **終了時吸収 (Terminal absorption)**: CONFISCATEDの後では、すべてのコマンドが[拒否され、拒否として記録される](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L229)。
-   **履歴の損失 (History loss)**: RESTRICTEDの状態からFREEZEを行い、その後にUNFREEZEを行うと、[ACTIVEで終了する](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L571)。つまり、凍結の解除によって、誰も解除していない制限までもが解除されてしまう。

*k*個の特権アクションを持ついかなる標準にとっても、*k(k − 1)/2*個のペアは、それが満たさなければならない主張の機械的なリストとなる。可換ではないすべてのペアは、標準が動作を定義しない限り、2つの実装が分岐してしまうポイントである。

## 3\. 事実から義務へ

機械検証された結果は、いずれかを選択させることなくすべての設計を制約するため、我々は**4つの要素を切り離して維持している**：事実、それが任意の標準に課す義務、ERC-8546の選択、そして事実が未解決のまま残す事項である。

| 機械検証された事実 | あらゆる標準に対する義務 | ERC-8546の選択 | 定理によって未解決のまま残された事項 |
| --- | --- | --- | --- |
| 6つの法的効力シグネチャはペアワイズで異なり、そのうち4つは1つの呼び出しを共有する | 各行為を区別可能で観測可能な操作にする | アクションおよび取り消しごとの型付きコマンド、すべてのイベントとレシートで名前を明記 | 共有呼び出し上の理由引数、トークンの横にあるレジストリ |
| 21ペア中9ペアで順序が結果を変更する | コマンドがどのステートに対して解釈されるかを明記する | コマンドはケースにバインドされる。取り消しは取り消すアクションを指定する。16のルールがケース内の2番目のコマンドをすべて固定する | グローバルな正準順序、権限の優先順位、調停キュー |
| 資産ごとの1つのステートではライブな命令が失われる | 1つの命令の解除が別の命令に触れるかどうかを明記する | 命令ごとに1つのケース。凍結額はオープンな凍結ケースの合計 | 権限ごとのスロット、明示的な復元ターゲット、文書化されたスタック |
| 終了状態はその後のすべてを吸収する。強いステートには1つの起源がある | 終了が何を終了させ、効果がどこから来たのかを明記する | 終了はその自身のケースのみを閉じる。すべてのコマンドはその来歴をコミットする | 保有者全体またはグローバルな終了 |
| 繰り返しコマンドはステートを変更せずに記録を追加する。拒否と失敗は同じステートを残す | ステートからレコードを導出せず、失敗を区別可能な状態に保つ | 適用されたコマンドごとの再計算可能なレシート。区別可能な拒否エラーと失敗エラー。すべてのリバートは何も変更しない | 個別に認証された試行のログ |

## 4\. コマンドはどのステートに対して作用するか？

9つのペアのうち3つはアクションとその自体の取り消しを対置し、残りの6つは差押えと制限などの異なる2つのアクションを対置する。資産ごとのステートが1つだけの場合、2つの順序のうち一方は、本来有効になるべきコマンドを常に拒否してしまう。

ERC-8546は、**ステートの単位を資産からケースへと移行させる**。つまり、最初の適用されたコマンドによって開始され、そのコマンドファミリに生涯バインドされる1つの規制上の案件とする。FREEZEとRESTRICTは、取り消しによって削除されるオーバーレイケースを開き、SEIZEはCUSTODY（カストディ）ケースを開き、CONFISCATE、LIQUIDATE、RECOVERはDISPOSITION（処分）ケースを開く。[16の番号付きルール](https://github.com/jay-oraclizer/ERCs/blob/1ad5b773428de31d9c48a6d142e7bdc0d27cdd46/ERCS/erc-8546.md#actions-cases-and-transitions)は、ケース内の2番目のコマンドの動作を規定する。そのうちの3つは、到着順序を結果から排除する：

-   取り消しは、取り消すアクションを指定し、その効果が有効な間のみ適用される。早く送信された場合は保持されずに拒否される。
-   コマンドは、それが作成されたコンテキスト、すなわち権限のエポックとエンドポイントの依存関係に関する1つのルートをコミットする。再バインドが行われると、古いコマンドは失効する。
-   検証は固定された順序で実行され、最初の失敗を報告するため、リプレイされたコマンドや失効したコマンドは、ルールがケースステートを読み取る前に失敗する。

異なる案件からのコマンドは、現在では異なるケースに対して作用する。保有者の残高は共有しているものの、一方が他方をブロックしたり消去したりすることはない。グローバルな順序や権限の優先順位も義務を満たすことはできる。我々は順序付けよりもバインディングを選択した。エンドポイントはどの命令が勝つべきかを知ることはできないが、コマンドはそれがどの状態を前提に準備されたかを運ぶことができ、その状態が変化したときに失敗させることができる。

## 5\. 複数のライブな命令はどのように共存するか？

履歴の損失は、資産ごとのモデルが1つのライブな命令を保持していることを表す方法である。オープニングケースが示すように、実際の保有は複数の命令を伴う。2つの権限が別々の命令で1つのアカウントを凍結する場合（100トークンと200トークン）、最初の命令が解除されても、200トークンは凍結されたままであるべきである。ERC-7943トークンでは、両方の書き込みが1つの金額に反映され、結果は最後に書き込んだ人と各書き手が知っていたことに依存する。

議論を開始した当時、我々のケーステーブルは保有者ごとに1つのライブな凍結を保持していた。つまり、2番目の凍結は最初のケースを修正することしかできず、最初の命令を単独で解除することはできなかった。**ルールの記述通り、すべての定理が成り立った。** 設計記録には、それを再開すべきタイミングすら記されていた。すなわち、[「規制上のワークフローにおいて、同一人物に対して同じオーバーレイファミリのライブなヘッドを保持するために2つのオープンケースが必要になったとき」](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/spec/decisions/02-case-transitions.md#reopen-when)である。[ERC-7943の作者の1人によるレビュー](https://ethereum-magicians.org/t/erc-8546-typed-regulatory-uniformity-for-security-tokens/30634/12)により、そのワークフローが2つの命令のシーケンスとして提供された。

[![図3](https://ethresear.ch/uploads/default/optimized/3X/6/8/68d70becf61de9856f76445cb6ec518dbd7b8a51_2_690x269.png)](https://ethresear.ch/uploads/default/original/3X/6/8/68d70becf61de9856f76445cb6ec518dbd7b8a51.png "図3")

*図3：3つの設計における1つの保有者に対する2つの凍結命令。命令ごとに1つのケースを持つ設計のみが、他の命令について知る必要なしに、命令が要求する答えを導き出すことができる。*

現在、カーネルは[命令ごとに1つのケースを保持する](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/spec/decisions/17-case-scoped-overlays.md)。凍結額はオープンな凍結ケースの合計であり、制限ケースが開いている間は保有者は制限されたままであり、そのケースに登録された権限のみがそれを修正または解除できる。競合する残高がどのように分割されるか、また権限間の法的優先順位は、コマンドを承認するプロセスに委ねられている。レビュアーのシーケンスは現在[検証済みのインスタンス](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/formal/isabelle/ERC_TRUST/TRUST_Kernel_V4_Transaction.thy#L413)となっており、その一般形は任意のケースにおける任意のステップで成り立つ：

```
theorem v4_step_preserves_other_case:
  assumes "v4_overlay_step max_word core sender ref epoch key operation ledger
             = Some (post, before, after)"
      "other ≠ key"
  shows "v4_cases post other = v4_cases ledger other"
```

**証明はこの問題を発見できなかった。なぜなら、それは我々が書いたルールを検証していたからである。** ペアの分類により疑問が提起され、最初の回答は異なるファミリの命令には対応したものの、同一ファミリの2つの命令には対応していなかった。レビューにより欠落していたケースが提供され、ルールが変更されると、証明によって到達可能なすべてのステートでその回答が成り立つようになった。

## 6\. 終了は何を終わらせるのか？

資産ごとのモデルでは、没収はその後のすべてを吸収してしまう。複数のライブな案件が存在する場合、1つの没収が他のすべてを暗黙的に終了させてしまうことになる。ERC-8546では、**没収、清算、またはリカバリーはその自身のケースを永続的に閉じ**、他のケースは実行し続ける。トークンを返還するその後の転送は新しい行為であり、決して取り消し（リバース）ではない。SEIZEはカストディアン、申告された元保有者、および金額を記録し、RELEASEは正確にその金額を返し、通常の転送はカストディの裏付けを費やすことはできない。また、すべてのコマンドはその来歴（命令やその背後にある証拠）をコミットする。

## 7\. レコードは何を含まなければならないか？

同じコマンドを2回送信するとステートは変更されずに記録が2倍の長さになり（[定理](https://github.com/Oraclizer/formal-verification/blob/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition/Regulatory_Action_Composition.thy#L698)）、拒否と操作上の失敗は異なる結果を持ちながら同じステートを残す。したがって、**レコードをステートから導出することはできない**。

ERC-8546は、適用されたすべてのコマンドに対して1つのレシートを保存する。これは17のフィールドからなり、保存されたフィールドのみから再計算可能であり、1つのハッシュが返され、保存され、発行される。ポリシー拒否は `TrustRejected` でリバートし、障害は `TrustOperationalFailure` でリバートする。すべてのリバートはナンスも含めて何も変更しないため、適用されたイベントは、それ以前のすべてのチェックが通過したことを証明する。リバートされた呼び出しは自身のログを保持できない。失敗した試行の履歴を必要とするデプロイはそれを外部に保持することになり、それこそが定理が未解決のまま残している代替案である。

## 8\. 選択に関して何が証明されているか？

我々は、ERC-8319の検証済みステートマシンの上にIsabelle/HOLでカーネルをモデル化し、**到達可能なすべてのステートとすべてのコマンドシーケンスに対して**以下を証明した：

1.  差押えは正確に差し押さえられた金額をカストディに移動し、リリースは正確にその金額を返し、没収または清算はそのケースを[総供給量を変更することなく閉じる](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/formal/isabelle/ERC_TRUST/TRUST_Kernel_V4_Transaction.thy#L290)。
2.  あるケースに対するコマンドは[他のケースを変更せず](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/formal/isabelle/ERC_TRUST/TRUST_Kernel_V4_Overlays.thy#L187)、命令の解除は[凍結額を増加させない](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/formal/isabelle/ERC_TRUST/TRUST_Kernel_V4_Overlays.thy#L311)。
3.  通常の転送は凍結または差押えられたトークンを費やすことができず、オープンな制限は[保有者の転送を停止する](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/formal/isabelle/ERC_TRUST/TRUST_Kernel_V4_Overlays.thy#L370)。
4.  ネイティブトークン上では、`balance - getFrozenTokens`（ゼロをフロアとする）が[アカウントが動かせる正確な量である](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/formal/isabelle/ERC_TRUST/TRUST_Kernel_V4_Overlays.thy#L358)（カストディアンを含む）。
5.  ケースに登録された権限のみがそれを修正または解除でき、各コマンドは1回適用され、拒否されたまたは失敗したコマンドは何も変更しない。
6.  封印されたERC-3643スイートにおいては、アダプターまたはルール承認された転送のみが残高や凍結を変更できる。

数式で表現すると、アカウント *a* に対して：

F(a) = \sum_{c \in \mathrm{open}_{\mathsf{FREEZE}}(a)} t_c

\mathrm{movable}(a) = \max\bigl(0,\; \mathrm{balance}(a) - F(a) - \mathrm{custody}(a)\bigr)

ステップ定理は、[到達可能なすべてのステートに対して証明された](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/formal/isabelle/ERC_TRUST/TRUST_Kernel_V4_Runs.thy#L308)不変条件に基づき、セッションは未証明のステップなしで構築される（オラクル依存関係ゼロ）。モデルは権限、アイデンティティ、ポリシーの決定を入力として受け取る。つまり、レシートはコマンドが与えられたコミットメントを実行したことを示すものであり、その背後にある命令が真実であることを示すものではない。我々の知る限り、ERC-8546は**規制アクションの実行に形式検証済みのモデルが付属する最初のセキュリティ・トークン標準**であると思われる。ERC-3643、ERC-1400、ERC-1404、ERC-7943の仕様やリファレンス実装において、規制アクションの形式検証は公開されていない。

## 9\. モデルからバイトコードへ、ERCプロセスに合わせたタイミング

ヴィタリックの投稿は、「ユーザーが実行する特定のコード片」に到達する証明を主張している。アセンブリで書かれ、読みやすい実装と等価であることが証明されたEVMのようなものである。ERCにとって、その接続こそが定理を用い可能なものにする。我々のアプローチは、証明が依存する92の条件の[[glossary/Obligation-ledger|義務台帳 (obligation ledger)]]である。**87個はそれらを満たすソース、それらを検証するテスト、およびそれらがないと失敗するネガティブチェックを指しており**、4個はこのプロファイルに適用されず、1個（ランタイムリンク）はバイトコードステップに委ねられている。台帳はIsabelleセッション内でソースツリーに対して検証される。コードは109個のFoundryテストを通過し、名前付きテストを伴う106個の注入された障害のキャンペーンがCIで実行され、実装なしでカーネル定義とベクトルのみから書かれたプログラムは703個のチェックで適合性ベクトルを再現する。

その接続の構築こそが、モデルがコードと出会う場所であった。仕様と証明に対して従来の実装の条文ごとをチェックすることで、モデルに関する証明では示すことのできない8つのギャップが露わになった。その一部と、それらがどう変化したか：

-   準備されたコマンドが依存関係の変化よりも長く生存していたため、コマンドは依存関係ルートをバインドするようになった。
-   ケースが終了した後に取り消しが受け入れられていたため、閉じられたケースは閉じたままになるようになった。
-   アクションと取り消しが種類を共有し、レシートがそのポリシーをコミットしていなかったため、すべての種類が明確に区別され、レシートがコンテキストをコミットするようになった。

すべての定理が成り立ち、すべてのテストが合格したにもかかわらず、個々のパーツは仕様が記述した実装へと統合されていなかった。それがERCにおけるリファinement（導出・厳密化）の課題である。すなわち、**標準に関する定理は、それが消費する各条件が実際に実行されるコードで成り立つことが示されるまでは、実装について何も語らない**。

パッケージの初期リリース（コミット [`af5a5c6`](https://github.com/Oraclizer/erc-trust/tree/af5a5c6ff96b6f41f6d5d232b9822840a8dc9da8)）において、我はその接続をコンパイルされたバイトコードまで拡張した。バイト単位で同一の決定論的ビルド、3つのコンパイルされたランタイムからIsabelleおよびKEVMへのランタイムブリッジ、それらの正確なランタイム上で検証された96回の実行、バイトコード上の有界Kontrol証明、およびアダプター上のCertoraルールである。

ネイティブトークン上のFREEZEは最も深く到達しており、そこでは**証明がコンパイルされたバイトコード自体に到達している**。バイトコード証明とモデルは1つの機械検証済みの系（コララリー）を構成する。すなわち、それらの正確なバイト上で、すべての整形式の入力に対して、受け入れられたFREEZEは正確に指定された金額を設定し、適用できない可能性のあるFREEZEは資産を一切変更しない。テストは、コードが試行された入力に対してどのように振る舞ったかを示すものであり、**これは、いかなる入力に対してもバイトがそれ以外の振る舞いをすることが不可能であることを示している**。もしテキストがそのリリースの段階で変更を停止していれば、それらのバイトが最終的な証拠となっていたはずである。

[![図4](https://ethresear.ch/uploads/default/optimized/3X/b/b/bbaed3ad78b302c6bc94f2657e6eef180ae1a847_2_690x295.png)](https://ethresear.ch/uploads/default/original/3X/b/b/bbaed3ad78b302c6bc94f2657e6eef180ae1a847.png "図4")

*図4：各チェックの到達範囲と実行タイミング。バイトコードとKontrolの結果は初期リリースのものであり、Last Call（最終コール）のフリーズ時に再ビルドされる。破線は未解決の定理を示している。*

ERCプロセスが予期している通り、テキストは変更され続けた。パブリックレビューによりセクション5のケースルールが変更された。それ以降のすべての変更は、仕様が変更される前に、モデル、台帳、テスト、障害キャンペーン、および仕様のみの再現を通過している。我々は、初期リリースですでにエンドツーエンドで実行されたパイプラインを用いて、Last Callに向けてフリーズされたソース上で、バイトコードの接続をもう一度構築する。ERCのステータスは、テキストがまだ変更可能な間はモデルと適合性の証拠を携え、変更不可能になった後は正確なバイトを携えるというように、そのエビデンスレベルを表現できる。未解決のまま残されているのは、コンパイルされたコードのすべての実行がモデルのステップに対応するという一般的な定理である。リポジトリではこれを[未解決の義務](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/evidence/known-limitations.md)として記載しており、バイトコードのエビデンスは登録された実行のみをカバーしている。

## 10\. これが向かう先

利息を支払い、満期時に償還され、発行者が運営していない場所で取引されつつも執行の対象であり続ける資産は、すべての会場で同じステートを読み取る必要がある。誰でも再計算できるレシートを備えた**規制アクションに対する共通の実行意味論**は、それらの資産がパブリックチェーン上で金融業務を行うための前提条件である。

この手法はこのドメインを超えて適用できる。ある当事者の資産に対して別の当事者に権力与えるいかなるERCも、同じカラムを公開することができる。特権アクションの型、それらがどのように構成されるかについての機械検証された事実、それらの事実が課す義務、自身の選択、そして未解決として残す事項である。これにより、レビュアーは事実を再発見する代わりに選択について議論することができるようになる。

## 11\. 未解決の疑問

1.  **チェック可能な入力としての優先順位。** カーネルは各命令を独自のケースに保持し、法的な優先順位および競合する残高の分割を、コマンドを承認するプロセスに委ねている。優先順位のルールを証明がチェックできる型付きの入力として記述し、承認自体を検証可能にすることはできるか？
2.  **規約としてのカラム。** 権限を持つERCは自身の型、ペアの分類、義務テーブルを公開すべきか？ また、それはどのような機械可読形式であるべきか？
3.  **ステータスによるエビデンス。** 「Draft時点ではモデルと適合性、Last Call時点では正確なバイトコード」という切り分けが正しいのか、またFinalなERCは何を担うべきか？

ERC-8546の設計に関する議論は[Ethereum Magicians](https://ethereum-magicians.org/t/erc-8546-typed-regulatory-uniformity-for-security-tokens/30634)で継続中である。ルールが誤った結果をもたらす場合、最も有益な返答は、それを示すコマンドのシーケンスを提示することである。**直近の議論によって標準が変更された。**

**リンク**

-   仕様：[ERC-8546](https://github.com/jay-oraclizer/ERCs/blob/1ad5b773428de31d9c48a6d142e7bdc0d27cdd46/ERCS/erc-8546.md)、法的意味：[ERC-8319](https://eips.ethereum.org/EIPS/eip-8319)
-   リファレンス実装、適合性ベクトル、およびエビデンス：[Oraclizer/erc-trust](https://github.com/Oraclizer/erc-trust)（本稿で使用されたコミット時点の[検証マップ](https://github.com/Oraclizer/erc-trust/blob/ff7774a5d0b2906d526b7c911b3100e902572822/FORMAL_VERIFICATION.md)を含む）
-   議論：[ERC-8546のスレッド](https://ethereum-magicians.org/t/erc-8546-typed-regulatory-uniformity-for-security-tokens/30634)、[ERC-8319のスレッド](https://ethereum-magicians.org/t/erc-8319-regulatory-compliance-protocol/28917)
-   合成理論：[Regulatory\_Action\_Composition](https://github.com/Oraclizer/formal-verification/tree/52d5db81705b922ed9d23b34d54cbf0ef3221df3/Regulatory_Action_Composition)、論文：[arXiv:2608.29134](https://arxiv.org/abs/2608.29134)

*未監査。本番環境用ではない。デプロイ、プロキシ、移行、外部の法的または事実上の真実は検証されていない。*

*1投稿 - 1参加者*

[トピック全体を読む](https://ethresear.ch/t/order-matters-formal-verification-of-regulatory-actions-on-security-tokens/26406)
