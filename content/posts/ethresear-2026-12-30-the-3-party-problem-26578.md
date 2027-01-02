---
title: 3者間の問題
original_title: The 3 party problem
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/the-3-party-problem/26578'
author: johba
date: '2026-12-30'
category: Applications
tags:
  - applications
  - protocol-design
  - smart-contracts
  - security
  - research
topic_id: '26578'
translated_at: '2027-01-02'
translator: gemini-2.5-flash
---

> [!note] 原文
> [The 3 party problem](https://ethresear.ch/t/the-3-party-problem/26578) — johba (2026-12-30)

**TLDR**: 独立した開発者のコードを実行するプラットフォームは、許可リストの代わりに機械検証可能なルールを公開できる。開発者は自身のコードがそのルールを満たしていることを証明し、誰でも数秒でその証明を検証できる。

## 問題点

プラットフォームがルールを定め、独立した開発者がコードを書き、ユーザーがその結果を被る。

例：Morpho Blueでは、誰でも新しいトークンのマーケットを作成できる。そのトークンに関するある前提条件は、[Solidityコメント](https://github.com/morpho-org/morpho-blue/blob/019087435a57416792e0d6f074f65ca01c394a90/src/interfaces/IMorpho.sol#L104-L128)に記載されている。「トークンは、`transfer`や`transferFrom`の実行時にMorphoへリアントラクト（再入）してはならない」マーケット作成時はこれをチェックしないため、リスクを負うのは預託者である（ここでMorphoとの特段の関係はなく、単なる分かりやすい例である）。

他の場所でも同じ構図が見られる：

-   フック（Uniswap v4のトレード内で実行されるコントラクト）：0xはレビューの依頼を月に[何十件も受けている](https://0x.org/post/uniswap-v4-hooks-were-a-mistake)。
-   スマートアカウント：ウォレットのドラフト規格である[ERC-7902](https://eips.ethereum.org/EIPS/eip-7902)は、監査済みのアカウントコントラクトのショートリストに依存している。

現在、これに対する答えは2つある。全員に参加を許可してリスクをユーザーに委ねるか、許可リストを維持して各開発者を人手でレビューするかだ。前者は保護を提供せず、後者はスケーラビリティがなく、プラットフォームをゲートキーパーにしてしまう。

## 構築

必要なもの：小さく信頼されたチェッカーを備えた、証明のための言語。以下の内容は、どの言語を使用するかには依存しない。

[![1つのフォームを3ステップで。プラットフォームがルールと環境を入力する。開発者がコントラクトと証明を追加する。誰でもそれを検証できる。](https://ethresear.ch/uploads/default/optimized/3X/f/d/fdcf90b5ea647fc0f73e81dac1b968e77d461aa8_2_690x345.png)](https://ethresear.ch/uploads/default/original/3X/f/d/fdcf90b5ea647fc0f73e81dac1b968e77d461aa8.png "1つのフォームを3ステップで。プラットフォームがルールと環境を入力する。開発者がコントラクトと証明を追加する。誰でもそれを検証できる。")

-   **ルール（Rule）。** コードに関する述語であり、その言語で書かれ、プラットフォームによって公開される。
-   **環境（Environment）。** コードを実行するマシンの正確な記述であり、同じ言語で記述される。ルールは1つの環境上で定義される。両方ともハッシュによって命名され、1つのIDを共有する。
-   **ステートメント（Statement）。** 1つのプログラムの正確なバイト列に適用されたルール。1つの文であり、誰もその文言を選択することはできない。
-   **証明（Proof）。** 開発者、監査人、LLMエージェントなど、誰でも作成できるその文の証明。
-   **チェック（Check）。** 読み手はハッシュによってルールを取得し、自身のソースからコードを取得して、ステートメント自体を記述し、チェッカーに判定を委ねる：PASS（合格）、FAIL（反対のことが証明されている）、またはUNKNOWN（その他すべて）。

## プロパティ

-   **開発者やプルーバーに対する信頼は不要。** 間違った証明は拒否される。ルールが満たされていない場合、証明は存在しない。
-   **すべての入力、正確なバイト列。** テストではいくつかのケースを試行し、監査ではソースを読み込む。
-   **配信方法は問題にならない。** すべてがハッシュによって命名される。証明をリストする者は一部を省略できるが、偽の証明を通過させることはできない。
-   **双方におけるパーミッション（許可）は不要。** プラットフォームと開発者が対話する必要は一切ない。
-   **依然として信頼が必要なもの：** チェッカー、環境が現実のマシンの動作を記述しているという事実、ルールがプラットフォームの意図を正確に表しているという事実、およびコードのソース。
-   **判定によって言及されないもの：** ルールの範囲外にあるものすべて。UNKNOWNはコードが安全ではないことを意味するのではなく、証明が見つからなかったことを意味する。
-   **コスト：** チェックは安価である。証明の生成は高価であり、開発者の負担となる。

## なぜ今なのか

[証明付きコード (proof-carrying code)](https://www.usenix.org/legacy/publications/library/proceedings/osdi96/full_papers/necula/html/index.html)の歴史は1996年に遡る：システムがポリシーを宣言し、見知らぬプログラムが証明を伴って持ち込まれるというものだ。しかし、その証明のコストを負担できる人はほとんどいなかった。2009年のseL4では、C言語の8,700行に対して[約20人年を要した](https://www.sigops.org/s/conferences/sosp/2009/papers/klein-sosp09.pdf)。

今年、LLMエージェントは35件の本番用コントラクトが仕様に従っていることを[証明した](https://arxiv.org/abs/2607.26306)。最も困難な9件の証明には、月額200ドルのサブスクリプション2枠を使用して、それぞれ6時間から35時間が費やされた。一方で、エージェントは人間がレビューする以上のコードを生成している。エージェントによる33,596件のプルリクエストに関する[調査](https://arxiv.org/abs/2605.02273)では、84%に人間によるレビューの記録が見られなかった。

証明が安価になる一方で、レビューは希少な資源となった。欠けていたのは、固定化されたフォーム、すなわちすべての開発者が取得できる場所に公開されたルールとその環境であった。

## Ethotype

[Ethotype](https://github.com/ethotype/protocol)は、Leanを言語として採用し、IPFS上のオープンプロトコルとして実装されたこの構築の実例である。

-   **Ethereum向け環境：** EVMの[Jaune](https://github.com/skbaek/jaune)モデル。
-   **ルールとしてのMorphoのコメント：** `quiet-transfer`。`transfer`または`transferFrom`の実行中、トークンはいかなる呼び出しも開始せず、コントラクトも作成しない。DAIおよびWETHについて証明されており、チェックにかかる時間は約4秒である。
-   **フック：** [$1100万規模のCorkハック](https://dedaub.com/blog/the-11m-cork-protocol-hack-a-critical-lesson-in-uniswap-v4-hook-security/)を引き起こした単一の欠陥を除外するルール。メインネット上の[フック](https://etherscan.io/address/0x57991106cb7aa27e2771beda0d6522f68524a888)に対して証明されている。
-   **公開：** プラットフォームのENS名またはDNSドメイン内の1つのレコードが、IPFS上のルールを指定する。誰でも証明を公開することができ、誰でも実行可能な[インデクサー](https://github.com/ethotype/indexer)がそれらをリストする。
-   **読み手（リーダー）：** 同様にLeanで定義されており、証明なしの判定を行わないといった[6つの証明済みプロパティ](https://github.com/ethotype/protocol/blob/b79129cf76a9d4c87f39c98b63847aecb4c0fe42/PROTOCOL.md#what-is-promised)を備えている。

[公開されているルール、環境、および証明](https://ethotype.eth.limo/#explore)。

オープンな問い：どのような許可リストがルールとして記述可能だろうか？

*1 post - 1 participant*

[トピック全文を読む](https://ethresear.ch/t/the-3-party-problem/26578)
