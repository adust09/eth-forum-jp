---
title: 最近の格子暗号のニュースを踏まえたFHE（および難読化）の将来に関する非コンセンサス的な楽観的予測
original_title: >-
  Some non-consensus optimistic predictions on the future of FHE (and
  obfuscation) given recent lattice news
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316
author: vbuterin
date: '2026-12-01'
category: Cryptography
tags:
  - cryptography
  - zk
  - post-quantum
  - research
  - protocol-design
  - ai-agents
  - lattice-cryptography
  - obfuscation
topic_id: '26316'
translated_at: '2026-12-01'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Some non-consensus optimistic predictions on the future of FHE (and obfuscation) given recent lattice news](https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316) — vbuterin (2026-12-01)

昨日、[多くの種類の格子仮定に対する、現時点では銀河系規模だが、それでも深刻な量子攻撃](https://github.com/anthropics/formal-math/tree/main/lattices)が確認されました。具体的には、リングLWE (ring LWE) とその一般化であるモジュールLWE (module LWE) が影響を受けましたが、通常のLWEは手つかずのままです。[[glossary/Fully-Homomorphic-Encryption|完全準同型暗号 (FHE)]]の観点からは、効率的なアルゴリズム（BFV、CKKSなど）はすべて影響を受けますが、超非効率なGSW (GSW) はプレーンLWEのみに依存するため、まだ手つかずです。

将来、一部またはすべての格子暗号がさらに崩壊する可能性もあります。私には分かりません。しかし、少なくともバックアップとして、構築するための代替となるプログラマブル暗号に優しいプリミティブが緊急に必要であることは十分に理解しています。この投稿では、それらがどのようなものになるかについての私の考えを共有します。私は本能的にかなり楽観的です。

### 新しい[[glossary/Cryptography|暗号プリミティブ]]の発明について、もっとオープンマインドになるべきです

暗号スキーム (cryptographic scheme) の発明は、形式化可能な数学の問題です。望むことを実行するスキームを構築し、そのスキームを破ることができれば、広く受け入れられている何らかの暗号仮定が偽でなければならないという形式的な数学的証明を作成します。

しかし、これらの仮定が基づいている新しい[[glossary/Cryptography|暗号プリミティブ]]を作成することは科学ではなく芸術です。基本的に、誰かが「この問題は難しいと思う」と主張します。もしその問題が本当に難しいのであれば、興味深いことができると人々が納得すれば、彼らはそれを攻撃しようとします。その際、既知の既存ツールや問題に特有の直感を総動員します。そして、十分な数の人々が十分な期間試行し、失敗すれば、それはおそらく本当に難しいと信じ始めるのです。この信頼を得るには数十年かかります。

最近のAIの発展はこれを変えます。

-   現代のAIを使えば、[[glossary/Cryptanalysis|暗号分析]]パイプラインの多くを高速化できます。
-   どのような種類の問題がまだ難しい可能性があるかをより良く狙うのに役立つ、より抽象的な複雑性理論の洞察がますます得られています。
-   問題の[[glossary/Computational-complexity|計算複雑性]]の下限を実際に証明する方法を見つけ出す可能性があります。FFT (FFT) / 整数乗算の[[glossary/Arithmetic-Circuit|算術回路]]に対する下限 ([https://binaryverseai.com/fft-complexity-openai-proof/](https://binaryverseai.com/fft-complexity-openai-proof/)) や行列乗算 ([https://www.alphaxiv.org/abs/2611.matrix-multiplication-exponent-lower-bound](https://www.alphaxiv.org/abs/2611.matrix-multiplication-exponent-lower-bound)) で下限が確認されました。これはさらに加速する可能性があります。

これらすべては、新しい暗号仮定に取り組むことが以前よりも実現可能になったことを意味します。おおよそ、2027年に新しい暗号仮定ファミリーに取り組むことは、[[Voyager 2](https://en.wikipedia.org/wiki/Voyager_2)がすでにヘリオポーズを通過しているときに新しいボイジャー3を打ち上げるようなものです...ただし、今度は10倍速く飛行できる原子力エンジンを搭載している、という違いがあります。

### 私が楽観視している特定の[[glossary/Cryptography|暗号プリミティブ]]の領域：巨大なオブジェクト内でのバッチ処理された隠蔽

ここに、[[glossary/Fully-Homomorphic-Encryption|完全準同型暗号 (FHE)]]だけでなく、難読化（iO (indistinguishability obfuscation) とは言いません。一部には、不可分性が正しい定義であるかどうかも私には明らかではないためです。VBB-lite (virtual black-box lite) のようなフレーバーとは対照的に）も実現可能で安全なものにするための解決策の道筋があります。

1.  算術ゲートまたは論理ゲートを巨大な（1GBを想像してください）数学的オブジェクトの内部に、計算可能な方法で隠す方法を見つける。\\le O(N^4) の攻撃者から防御できる限り、問題ありません。
2.  (1) をバッチ処理する方法を見つける。これにより、多数のオブジェクトに対してこの隠蔽を並行して実行できます。本質的に、それらすべてが互いを隠すノイズに分解されます。

この方向性で既存の例として思い浮かぶ2つの構成は次のとおりです。

-   ローカルミキシング: [Obfuscation (Part III): Local Mixing](https://vitalik.eth.limo/general/2026/08/21/obfuscation_part_iii_local_mixing.html)
-   テンソル積を使用した難読化 (2018): [Obfuscation Using Tensor Products](https://eprint.iacr.org/2018/756)

これらのスキームが従う一般的なパターンは、おおよそ次のとおりです。

-   より大きなオブジェクトYの中に、あるオブジェクトXを隠しています。
-   k番目のステップで、状態Y\_k = enc\_k(X\_k) となります。
-   k番目のステップでの基礎となる命令が f\_k(X\_k) = X\_{k+1} であるとします。次に、enc\_{k+1}(f\_k(enc^{-1}\_k(X))) という命令を、これらの3つの部分を「もつれさせ」、実現可能な方法で分離できない形式で、クリアに公開します。

Yの合計サイズが巨大で、隠蔽方法が合理的に保護的であれば、それはおそらく安全です。**私たちは「ビッグキー暗号」の設定にいます**。Yのサイズが2^{30}の場合、計算能力が \\le |Y|^{4} の攻撃者に対してのみ安全である必要があります。Yの2番目のテンソル積に対するガウス消去法でさえ、これ以上の計算を必要とします。**セキュリティは「深さ」ではなく「幅」から来ます。**

次のステップは、Yの中に膨大な数のX値を同時に隠し、Yに対する単一の「ステップ」が多くの隠された計算を並行して進めるようにすることです。2^{30}の「カバー作業」の中に1単位の「平文作業」を隠す代わりに、例えば2^{20}単位の平文作業を隠し、それらすべてが互いをカバーするのに役立ち、オーバーヘッドは2^{10}倍だけです。

テンソル積難読化は、隠しているX自体がベクトルであるため、これを実現します。ローカルミキシングは、エンコードされた変換が数百のステップを要し、相互に干渉しないすべての平文ゲートに対応するステップを互いに「塗り広げる」ことで、どれがどれに属するかを判別しにくくするため、これを実現します。同様の特性を持つ構成は他にもあるかもしれません。私たちはそれらすべてを見つけるために懸命に努力すべきです。

## なぜ難読化を直接のターゲットにするのか

難読化は、もし機能させることができれば、強力な暗号アプリケーションを構築するための最も自然な[[glossary/Cryptography|暗号プリミティブ]]です。[[glossary/Trusted-Execution-Environment|トラステッド実行環境 (TEE)]]ベースのアプリケーションを構築している既存のエコシステムを見ると、その証拠がいくつかあります。なぜなら、[[glossary/Trusted-Execution-Environment|TEE]]は基本的にハードウェア信頼仮定に基づく難読化（およびクローン禁止）だからです（繰り返しますが、これらの開発者は暗黙的にiOではなくVBB-liteを「仮定」しています）。

一方、20年間[[glossary/Fully-Homomorphic-Encryption|FHE]]のような[[glossary/Cryptography|暗号プリミティブ]]の上にiOを構築しようと試みてきましたが、銀河系規模のオーバーヘッドにぶつかり続け、それを解消するのは非常に困難であることが判明しています。私の仮説では、これは「[[glossary/Fully-Homomorphic-Encryption|FHE]]の上にiO」という経路の副産物であり、根本的なものではないということです。

そして、もう一方では、難読化に到達するための根本的な困難、つまり、特定のプログラムを実行した後にのみ復号化を可能にし、他のプログラムでは不可能にするラッチを作成することは、格子設定に特有のものであるという私の直感があります。格子設定では、「暗号文内」と「平文内」の間に明確な二元性があり、どちらのドメイン内でも移動が極めて容易であり（そしてそのような移動を防ぐのは難しい）、制限できるのは2つのドメイン間の移動だけです。

難読化は、他のすべての暗号化の**極めて**効率的な形式も提供します。特に：

-   署名と同じくらい小さな[[glossary/ZK-SNARKs|ZK-SNARKs (ゼロ知識簡潔非対話型知識証明)]]（ただし、これには[[glossary/trusted-setup|トラステッドセットアップ（信頼できる設定）]]が必要です）
-   対称暗号文と同じくらい小さく、復号化が容易な暗号文を持つ公開鍵暗号
-   現在[[glossary/Threshold-Exclusion|閾値除外]]委員会に依存しているすべての[[glossary/Fully-Homomorphic-Encryption|FHE]]アプリケーションを、閾値委員会なしで実現

したがって、私は直接「金メダルを狙う」べきであり、難読化を最終目標とする[[glossary/Cryptography|暗号プリミティブ]]を設計しようとすべきだと考えます。

セキュリティをより現実的に達成するために受け入れるべき主要な課題は、大規模な（〜1GB）難読化されたプログラムと、同様に大規模なランタイムです。これは実際には全く問題ないと思います。なぜなら、(i) ネットワーク上を移動するのはほとんどプログラムではなく、その入力と出力であり、それらは引き続き小さいままだからです。そして (ii) ローカルAI推論の需要もあって、集中的な計算をローカルで実行する能力が向上しているからです。

*3件の投稿 - 2名の参加者*

[トピック全文を読む](https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316)
