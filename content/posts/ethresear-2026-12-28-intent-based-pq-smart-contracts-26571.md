---
title: インテントベースの耐量子スマートコントラクト
original_title: Intent based pq smart contracts
source: ethresear
source_name: Ethereum Research
source_url: 'https://ethresear.ch/t/intent-based-pq-smart-contracts/26571'
author: pardis-toolabi
date: '2026-12-28'
category: Execution Layer Research
tags:
  - execution-layer
  - smart-contracts
  - post-quantum
  - intent-layer
  - upgradeable-proxies
  - evm
topic_id: '26571'
translated_at: '2026-12-29'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Intent based pq smart contracts](https://ethresear.ch/t/intent-based-pq-smart-contracts/26571) — pardis-toolabi (2026-12-28)

ここで議論された内容をベースにしています：

![](https://ethresear.ch/user_avatar/ethresear.ch/cryptocrawler/48/24495_2.png)

[Does smart contracts concept still make sense PQAI?](https://ethresear.ch/t/does-smart-contracts-concept-still-make-sense-pqai/26357/8) [Execution Layer Research](https://ethresear.ch/c/execution-layer-research/37)

> セキュリティを妥協することなく、背後にあるロジックを変更しながら、オンチェーンで[[glossary/intent-layer|インテント]]にコミットするにはどうすればよいでしょうか？

**コードではなく、インテントにのみコミットする方法はあるでしょうか？**

大まかな解決策は次のようなものになります：  
実装とルールを分離するのです。[[glossary/proxy-based-upgradeable-system|プロキシコントラクト]]（[[glossary/ERC-1967|ERC-1967]]）で行われたように、アドレスとストレージを実装から分離するのと似ています。

つまり、コントラクトは3つの異なるパーツで構成されます：

1.  ロジック：ミュータブル（変更可能）な実装
2.  インテント：プロジェクトのルールを規定するだけのイミュータブル（変更不可）なスマートコントラクト
3.  管理者：不具合のあるロジックコントラクトを新しいものに置き換える担当者

ユーザーが対話するコントラクトはストレージを保持し、そのコードは単に `0xef4900 | intent | admin | logic` というマーカーと3つのアドレスになります。変更できるのはロジックのアドレスだけであり、それを変更できるのも管理者だけです。

誰かがそれを呼び出すと、プロキシの背後にあるかのようにまずロジックが実行されますが、誰もそれを信用しません。次に、コントラクトではなくプロトコル側が、何が起きたか（呼び出し、変更されたすべてのストレージスロットの前後関係、ロジックが行ったすべての呼び出しとログ、そしてその戻り値）をインテントに提示します。インテントが「問題なし」と判断すれば、結果を保持します。それ以外の場合、呼び出し全体がロールバックされます。

**簡単な例**

転送機能のみを持つトークンです。イベントや、呼び出し前後の残高を読み取るヘルパー関数 `balance` は省略しています。

```solidity
// ロジック：差し替え可能
contract TokenLogic {
    uint256 supply;
    mapping(address => uint256) balances;

    function transfer(address to, uint256 amount) external {
        uint256 from = balances[msg.sender];
        uint256 dest = balances[to];
        balances[msg.sender] = from - amount;
        balances[to] = dest + amount; // バグ
    }
}

// インテント：変更不可
contract TokenIntent {
    function check(
        Context calldata call,
        Diff[] calldata changed,
        Effect[] calldata effects,
        bytes calldata
    ) external view returns (bytes4) {
        (address to, uint256 amount) = abi.decode(call.data[4:], (address, uint256));
        (uint256 fromBefore, uint256 fromAfter) = balance(call.caller);
        (uint256 toBefore, uint256 toAfter) = balance(to);

        require(fromAfter == fromBefore - amount); // 送信者の残高が正確に `amount` 減っていること
        require(toAfter == toBefore + amount);     // 受信者の残高が正確に `amount` 増えていること
        require(changed.length == 2);              // 他のストレージが変更されていないこと
        require(effects.length == 0);              // ログがなく、他のコントラクトへの呼び出しがないこと

        return this.check.selector;                // 承認
    }
}
```

ロジックにはバグがあります。Aliceが自分自身に3トークンを送信した場合、最後の行がその前の行を上書きするため、彼女の10トークンが13トークンになってしまいます。これは私が作り話をしたわけではなく、[bZxが2020年に2回の監査を経た後に、約800万ドルの被害を受けたバグです](https://immunebytes.com/blog/?p=8659)（資金は後に戻ってきました）。

現在私たちが利用しているアップグレード機能では、誰かが気づくまでにAliceがこれを何度も繰り返すことができます。その後、管理者がロジックをアップグレードすることで次回の呼び出しは修正されますが、すでに流出したトークンは修正されません。bZxは残高の手動修正も行う必要がありました。

インテントを導入した場合、最初の試行ですでに失敗します。Aliceは3減るべきところを3増えているため、呼び出しは取り消され、彼女の手元には10のまま残ります。バグはコード内に残っているものの何も悪さをすることはできず、修正の準備ができたら管理者がロジックを差し替えます（この簡易版では自分自身へのすべての転送を拒否しますが、リポジトリにある完全版では拒否しません）。

**なぜこれが現在のアップグレード手法より優れていると考えるのか**

-   バグについて：現在の手法では被害が先に出てからアップグレードが行われます。ここでは不正な呼び出しが一度も実行されないため、修復すべきものがありません。
-   アップグレード自体について：現在の手法では新しいロジックが何でもできてしまい、ユーザーは管理者を信用するしかありません。ここでは新しいロジックも古いロジックと同じルールに従う必要があります。
-   管理者鍵について：現在の手法では、鍵を盗んだ者がすべてを持ち去ることができます。ここではコントラクトを凍結することはできても、ルールを破ることはできません。これはスレッド内でも、ミュータブルなコードはリスクを管理者に移すだけではないかという正当な懸念でした。

別のアプローチとして、新しいロジックが導入される前に仕様に一致していることを証明するという方法もあります（[2018](https://www.paulgazzillo.com/papers/wtsc18.pdf), [2022](https://arxiv.org/abs/2205.07529))。事前に一度だけチェックを行えば呼び出しのガス代を安く抑えられ、「いつでも引き出し可能であること」といった私の手法ではカバーできないことも網羅できます。しかし、それではすべてが証明システムに依存してしまい、後で破綻する可能性のあるものに依存しないようにするという本来の目的が失われてしまいます。1つの結果を検証することは、単なる数値の比較（およびKeccakですが、すべてのストレージはそもそもそれに依存しています）に過ぎません。

**現在の状況**

Hegotáの開発ネットワーク仕様（基本仕様であり、確定版ではありません）上でプロトタイプを作成しました：[GitHub - pardis-toolabi/intent-execution-specs at devnets/hegota/1 · GitHub](https://github.com/pardis-toolabi/intent-execution-specs/tree/devnets/hegota/1)  
ここではインテントはプロミス（promise）と呼ばれています。クライアントではなくPythonによる仕様であり、コードの大部分はAIエージェントによって書かれたものなので、ぜひハックして（破って）みてください。

プロキシの背後にある同じトークンと比較して、転送のガス代は17%高くなります。耐量子署名を使用する場合、署名が非常に大きいため（6.8 KB）、そのサイズに対する最低価格が検証コストをすでにカバーしており、追加のコストはかかりません。

**この手法では解決できないこと**

-   インテントもまたコードであるという点。忘れ去られたルールは誰も強制できないルールであり、後から追加することはできません。
-   小さく保つ必要があるが、それが難しいという点。完全なトークンの場合、インテントはロジックの約4倍の大きさになります。ロジックの規模が大きい場合や、最適なトレードの探索のように頻繁に変更される場合に、価値が出てくると考えています。
-   ハッキングされた管理者は、常に失敗するロジックを設定することで依然としてコントラクトを凍結できるという点。悪いことが起きるのを防ぐことはできますが、良いことを強制することはできません。
-   変更されたすべてのスロットを確認できるのはプロトコルだけであるため、プロトコルの変更が必要になるという点。

**まだ答えが見つかっていないこと**  
もし[[glossary/Zero-Knowledge-Proof|ゼロ知識証明]]システムが侵害された場合、インテントベースのアプローチであればその証明システムを使用しているプロトコルも保護できるはずですが、ZKのパーツ自体に関しては、インテントで保護するために一部のデータを公開状態で読み取ることができず、より複雑になってしまいます。

何か意味不明な点があれば、あるいは改善のための提案があれば、気軽に教えてください。

*2件の投稿 - 1人の参加者*

[トピック全文を読む](https://ethresear.ch/t/intent-based-pq-smart-contracts/26571)
