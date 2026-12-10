---
title: leanVMの耐量子安全性：2オラクルQROMにおける58ビットのバウンドと未解決の課題
original_title: >-
  Post-quantum soundness of leanVM: a 58-bit bound in a two-oracle QROM, and
  what is still open
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/post-quantum-soundness-of-leanvm-a-58-bit-bound-in-a-two-oracle-qrom-and-what-is-still-open/26382
author: arianaraghi
date: '2026-12-09'
category: Cryptography
tags:
  - cryptography
  - zk
  - snarks
  - research
  - evm
  - execution-layer
topic_id: '26382'
translated_at: '2026-12-10'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Post-quantum soundness of leanVM: a 58-bit bound in a two-oracle QROM, and what is still open](https://ethresear.ch/t/post-quantum-soundness-of-leanvm-a-58-bit-bound-in-a-two-oracle-qrom-and-what-is-still-open/26382) — arianaraghi (2026-12-09)

*フィードバック用のドラフト。分析時点の leanVM コミットは `ca09ce81`（2026-12-08）。完全な解説文書を準備中です。*  
ご確認やご批判をいただければ大変ありがたいです。  
cc [@tcoratger](https://ethresear.ch/u/tcoratger) [@b-wagn](https://ethresear.ch/u/b-wagn) [@WizardOfMenlo](https://ethresear.ch/u/wizardofmenlo) [@khovratovich](https://ethresear.ch/u/khovratovich)

[github.com](https://github.com/aryaethn/leanvm-pq-soundness)

![](https://ethresear.ch/uploads/default/optimized/3X/9/b/9bdb4f820e1c2c5631c7e618e8bd25667a789495_2_690x344.png)

### [GitHub - aryaethn/leanvm-pq-soundness: Post-quantum soundness of leanVM's Fiat-Shamir...](https://github.com/aryaethn/leanvm-pq-soundness)

leanVMの Fiat-Shamir トランスクリプトの耐量子安全性：ドラフト、バウンドスクリプト、コードレポート、Leanブリッジ

## TL;DR

-   leanVMの README には「125-bit ROM（62-bit QROM）安全性」と記載されている。125ビットについては Lean での古典的証明が存在する。筆者が調べた限り、62ビットの証明は存在しない。これは汎用的なGroverの上限（\\approx 125/2）に由来するものである。
-   筆者は、1つの leanVM 証明に対し、オラクルへの重ね合わせアクセスを持つ量子敵対者に対する、具体的な耐量子**知識健全性 (knowledge-soundness)** のバウンドを証明した。それは $$\\varepsilon(t) \\approx 320,t^2\\cdot 2^{-125}$$ であり、関連する t において $2^{-58}$ 以下となる項が加わる。このバウンドは $t = 2^{57.84}$ クエリまで $1/2$ 未満に収まる：**約58ビット**である。
-   **モデルは理想化されている。** Fiat-Shamir トランスクリプトと Keccak-256 は、2つの**独立した**[[glossary/Zero-Knowledge-Proof|ランダムオラクル]]である。これは leanVM 独自の Lean 証明の第1段階と同じモデルである。両者が単一の Keccak-f\[1600\] 順列から構築される現実の設定（量子ランダム順列モデル、QRPM）については、まだ何も証明されていない。
-   **攻撃とのギャップは 4.3 ビット。** Grover探索は $2^{62.15}$ クエリで成功確率 $1/2$ に達する。定数 320（\\approx 2^{8.3}）は、Chiesa、Di、Hu、Zheng（CDHZ、ePrint 2025/2166）による耐量子 Fiat-Shamir のメカニズムに由来する。
-   **証明の仕組み：**
    -   BCS変換に対する CDHZ のストレートライン知識健全性定理（彼らの定理 11.3）を適用する；
    -   leanVM の実際のトランスクリプトから CDHZ の理想化された構成へと繋ぐ5つのブリッジング補題を追加する；
    -   そのうちの1つは、leanVM 独自の古典的安全性証明書に対して Lean で機械検証されている。
-   **Merkleドメイン分離に関する発見。** leanVMの [[glossary/Merkle-proof|マークル木]]はツリーインデックスなしで1つのハッシュオラクルを共有しているが、CDHZはすべてのツリーに独自のオラクルを割り当てている。
-   -   私は単一の共有オラクル向けに CDHZ の該当部分（セクション 8.3、9、11.4）を再導出した。変更されるエラー項は正確に1つだけであり、オンライン抽出が係数 $(k\_c+2)/3$ だけ増加する。ここで $k\_c \\le 6$ は証明あたりのツリー数である。
    -   leanVM の場合、これは $2^{-72.1} \\to 2^{-70.7}$ となるため、ツリーインデックスは不要である。
-   **再帰。** 集約ツリー全体のユニオンバウンドを用いると、以下の1つのモデリング仮定のもとで、深さ 1、2、3 においてそれぞれ 56.3、54.3、52.3 ビットとなる。深さに依存しないバウンドは未解決である。
-   **未解決の課題：** 下記で説明する順列モデル向けの2つの補題、Q1 と Q2。助けを求めています。

## 1\. 設定

**トランスクリプト** [`ca09ce81` のコードで検証済み]：

-   これは Keccak-f\[1600\] 上の上書きモードデュプレックススポンジである：レートはレーン 0 から 15、容量はレーン 16 から 24（576ビット）。
-   プルーバーのスカラーは 128 ビット拡大体 E に属し、ドメインタグ（スカラー用は 1、[[glossary/VRF|プルーフ・オブ・ワーク]]のナンス用は 4）とともに吸収される。
-   各チャレンジは、自身の順列出力のレーン 0 および 1 である。グラインド（grind）により、同じ出力のレーン 2 の下位 b ビットがチェックされる。
-   スポンジは、$\\mathrm{IV} = \\text{Keccak-256}(\\texttt{"leanvm-v1"}\\,\\|\\,\\text{bytecode})$ と公開入力によってシードされる。

**Merkleツリー：**

-   これらは同じ順列上で Ethereum の Keccak-256 を使用する。ノードは 64 バイトをハッシュ化する；リーフはレベル 0 で 512 バイト、それより深いレベルで 256 バイトである。
-   ツリーインデックス、レベル、または位置がハッシュ入力に含まれることはない。
-   WHIR のレベルごとに 1 つのツリーが存在する：形状に応じて、1 証明あたり 3 から 6 個である。

**エラーバジェット：**

-   各チャレンジグループは、ラウンドごとのエラーに $2^{-b}$ を掛けた値が最大で $\\varepsilon^\\\* = 2^{-125}$ になるようにグラインドされる。これが `SECURITY_BITS = 125` であり、バスフィンガープリントグループがこれを正確に達成している。
-   WHIR は Johnson のリスト復号レジュームで実行され、レベル 0 でのリストサイズは最大 166 である。
-   測定された最大の証明には $k = 546$ 個のチャレンジグループが存在する；k がバウンドに与える影響は無視できるほど小さい。検証者は $q\_V \\le 13708$ 回のハッシュ呼び出しを行う（Lean の `leanVmQueryBound_eq`）。

**leanVMがすでに古典的に証明していること（Lean内、ツリー内）：**

-   2つのランダムオラクルと、最初のコミットメントをリスト復号するストレートラインエクストラクターを持つ知識健全性定理；
-   コスト $(Q + 13708\\cdot 2^{30})^2/2^{508}$ でのランダム順列モデルへの移行。

ここでの疑問は、量子敵対者に対して何が生き残るかである。

## 2\. モデル（モデル I）

-   **2つの独立したランダムオラクル**（どちらも量子クエリアクセスを持つ）：
    -   H: バイト文字列上のランダム関数としての Keccak-256（Merkleツリーおよび IV）；
    -   T: 吸収されたブロックシーケンスのランダム関数としてのトランスクリプト。各スクイーズは、これまでの履歴に対する T の適用である。
-   **t は**、敵対者による H および T へのすべての量子クエリをカウントする。
-   **このモデルの理由：** これは leanVM の古典的証明のステップ 1 のモデルであり、CDHZ の定理が記述されているモデルである。1つの共有順列へ移行することは未解決の部分である（§6）。

## 3\. 結果

**定理 A（モデル I、知識健全性）。** すべての t クエリ量子プルーバーに対し、leanVM のエクストラクターが有効な証人を出力するのに失敗する一方で検証者が受理してしまう確率は、高々

\\kappa(t) \\le 320(t+k+1)(t+k) \\varepsilon^\* + \\frac{4(t+k+1) k}{2^{128}}

\+ \\frac{32\\,\\ell\\\_{\\max} + 1280\\,t(2t+1)^2 + 128\\,(1+q\\\_\\Pi)\\log\_2\\ell\\\_{\\max}}{2^{256}}

\+ \\frac{320\\,(k\_c+2)(t+2)(t+2+q\_V+k)^2 + 160\\,q\_V^2\\,(k\_c + 2(t+1+k+q\_V) + 2)}{2^{256}}

である。4つの行はそれぞれ以下を表す：

1.  **Fiat-Shamir の状態復元。** CDHZ 定理 6.10、定理 11.3 からの係数 4 を伴う。
2.  **128 ビットチャレンジの推測。**
3.  **Merkle 抽出とオフラインバインディング。** この行には、IV を介したステートメントバインディングも含まれる。
4.  **Merkle のオンライン抽出と可換性**（§5 の共有オラクル定数を使用）。

**パラメータ：** $\\varepsilon^\\\* = 2^{-125}$、$k = 546$、$q\_V = 13708$、$k\_c = 6$、$q\\\_\\Pi \\le 1024$、$\\ell\\\_{\\max} \\le 2^{34}$（最後の2つは上方見積もり）。

| t | バウンド | 優勢な項 |
| --- | --- | --- |
| 2^{48} | 2^{-20.7} | Fiat-Shamir |
| 2^{56} | 2^{-4.7} | Fiat-Shamir |
| 2^{57.84} | 1/2 | Fiat-Shamir |
| 2^{58} | 2^{-0.68} | Fiat-Shamir。Merkle項は $\\le 2^{-69.7}$、推測は $2^{-58.9}$ |

適応的健全性の形式（CDHZ 定理 A.1）でも同じ数値が得られる。

**数値の解釈。** $t \\gg k$ の場合、バウンドは $t^2/2^{116.7}$ となる。汎用的な攻撃（$2^{-125}$ のイベントに対するGrover探索）は $2^{62.15}$ クエリで成功確率 $1/2$ に達するため、この種のステートメントが約 62 を超えることはできない。4.3 ビットのギャップは定数 320 に由来する。

## 4\. 証明の進め方

経路は CDHZ の定理 11.3 である：対話型オラクル削減に対する BCS のストレートライン知識健全性、緩和されたラウンドごとの知識健全性と量子 Merkle マルチ抽出を伴うもの。5つの要素がこれを leanVM に結びつけている。

**グラインディングはソルト付きランダムネスである（補題 G）。**

-   グループのランダム性が、検証者がゼロであることを要求する b 個の均一なビットによって拡張される場合、ラウンドごとの（知識）エラーはすべて $2^{-b}$ 倍される。
-   その後、ナンスは CDHZ のソルトスロットに収まる。
-   これは状態関数に関する簡潔で正確な議論である。CDHZ はグラインディングについて議論していない。

**複数回呼び出しグループの収縮（補題 C1）。**

-   一部のチャレンジグループは多数の順列呼び出しにまたがる：最大 38 回、最悪の形状では 45 回である。グループ内の後続の呼び出しは、すべてゼロのレートでスクイーズを行う。
-   T がブロックシーケンス上のランダム関数である場合、すべてのグループ開始が非ゼロブロックで終了するという条件の下で、セル $T(h), T(h\\|0), T(h\\|0\\|0), \\dots$ はグループの開始間で互いに素である。すべてのグループ開始はその条件を満たす（ドメインタグによる；後述の機械検証を参照）。
-   したがって、グループ全体が 1 つのオラクル呼び出しとなる。
-   1つの細かい点：
    -   *プロトコルメッセージ* あたり 1 つのグループという構成では、証明あたり 10 から 12 のメッセージがすべてゼロのブロックで始まる。これらは前のメッセージのセルを継続するため、独立したラウンドではない。
    -   leanVM の Lean 証明はすでにこれらのペアを統合しており、エラーは $4/|E|$ および $7/|E|$ であり、どちらも $2^{-125}$ 未満である。仕様書ではこれらを別々のステップとしてリストしている。

**ブリッジング義務 O1 から O5：**

-   **O1、プレーンメッセージ。** クリアテキストで吸収されたプルーバーのスカラーは、IDスキームの下でのコミットメントであり、Merkle と乗算される。その抽出エラーは Merkle のものである。
-   **O2、1つのトランスクリプトオラクル。** 履歴上の1つのオラクルは、CDHZ のラウンドごとのオラクルと同等である。証明は符号化の議論であり、Lean の補題である3つのレイアウトの事実（決定性、単射性、非ゼロのグループ開始ブロックによるラウンドの分離）を使用する。
-   **O3、ステートメントバインディング。** IV はまさに CDHZ の**コミットされた関係**である：バイトコードは暗黙的なインスタンスであり、自身の入力長クラス上の 1 リーフ Merkle ツリーによってコミットされる。別の議論は必要ない。
-   **O4、1つの共有 Merkle オラクル。** §5 を参照。
-   **O5、leanVM の証明書が CDHZ の仮説を与える。**
    -   leanVM の Lean 開発には古典的な「破滅 (doom)」証明書が存在する：すべての履歴に対して $\\varepsilon(h)$ が $2^{-125}$ である `anyCert_bound` を持つ、グループごとの脱出バウンドである。
    -   そこから知識状態関数 `KState` を定義し、CDHZ の緩和されたラウンドごとの知識健全性の3つの条件を Lean で機械検証した：
        -   プルーバーの移動は状態を維持する；
        -   グループは、証明書の $\\varepsilon(h)$ 以下の確率で状態を 0 から 1 に移行する；
        -   適切なリスト復号候補がない状態での受理は脱出である。
    -   これは 97 の定理からなり、`sorry` はなく、標準的な公理のみを使用している：[leanVM/formal/lean\_vm/LeanVM/Protocol/PQBridge.lean at fa8ac52eba602f13874bc84b629cae4094363dcb · leanEthereum/leanVM · GitHub](https://github.com/leanEthereum/leanVM/blob/fa8ac52eba602f13874bc84b629cae4094363dcb/formal/lean_vm/LeanVM/Protocol/PQBridge.lean)。
    -   形式化の過程で1つの修正が導き出された。証明書の破滅は最初のコミットメントで*常に*成立するため、エクストラクターの失敗は最初のグループではなく最後のグループを介して侵入する必要がある。

**機械検証されている部分と紙の上で証明されている部分：**

-   O5 および O2 のレイアウトに関する事実は Lean で記述されている。その他のステップは紙の上の証明である。
-   形式化の残りのステップは1つである：Lean のスポンジモデルから実際の実行へのシミュレーション定理であり、現在は条項ごとに成立している。

## 5\. 共有 Merkle オラクル：何が変化するか

-   **違い。** CDHZ はコミットメントオラクルをコミットメントごとに1つのオラクルへとドメイン分離し、各ルートにインデックスを付加して、繰り返されるインデックスを拒否する。彼らはこれが「より良いバウンドのため」であると述べている。leanVM はすべてのツリーを同じ Keccak-256 でハッシュ化し、ツリーインデックスを持たない。
-   **再導出。** 私は個別のオラクルや区別されたインデックスを使用する CDHZ セクション 8.3、9、および 11.4 のすべてのステップを確認した。完全なリストは解説文書にある。結果：
    -   バインディング、可換性、抽出の正確性、およびオフライン抽出可能性は CDHZ のバウンドを維持する。
        -   1つのデータベースの場合、Merkle バインディングは「共有データベース内に衝突がないこと」になる。ツリー間の衝突がカウントされ、不安定性 $t/2^{256}$ は変わらない。
        -   可換性エラーは $80(k\_c+2t+2)/2^{256}$ となり、$t \\ge k\_c$ である限り CDHZ の $240(t+1)/2^{256}$ よりも大きくならない。
    -   **オンライン抽出の変更。** 各 Fiat-Shamir クエリは、以前のコミットメントのタプル全体を記録する。
        -   個別のオラクルを使用する場合、タプルは各データベースに高々1つのルートを配置する。
        -   1つのオラクルを使用する場合、すべての $k\_c$ 個のルートを同じデータベースに配置する。
        -   したがって、オンラインエラーは $240\\,w\\,t^2/2^{256}$ から $80(k\_c+2)\\,w\\,t^2/2^{256}$ に増加する。
-   **leanVM のコスト：** 係数 $8/3$ により、$t = 2^{58}$ において $2^{-72.1} \\to 2^{-70.7}$ となる。無条件の $k\_c = 546$ であっても $2^{-64.6}$ となる。
-   **付帯条件。** CDHZ は各ツリーの長さを事前に固定するが、leanVM の深さは証明の形状に依存する（60種類の形状）。私はコードにおいて、各ツリーの深さとリーフサイズが、そのツリーのルートの前に吸収される以下の3つの要素のみに依存することを確認した：
    -   8つのアナウンスされたサイズ；
    -   バイトコードの長さ；
    -   定数。
-   証明フォーマットには長さフィールドがないため、プルーバーがチャレンジを確認した後に深さを選択することはできない。エクストラクターは IV の原像からバイトコードの長さを読み取る。CDHZ の証明はすでに他のオラクルのデータベースを固定しているため、これにコストはかからない。

## 6\. これが示していないこと

**現実の順列モデルは未解決である。** leanVM では、トランスクリプトと Keccak-256 が 1 つの Keccak-f\[1600\] 順列を共有しており、量子敵対者はそれを順方向と逆方向の両方でクエリできる。証明には、私が知る限り存在しない2つの補題が必要である：

-   **Q1、圧縮された順列オラクルに対するオンライン抽出。**
    -   CDHZ の Merkle メカニズムは Zhandry の圧縮*関数*オラクルを使用している。
    -   Carolan と Majenz による最近の双方向圧縮*順列*オラクル（arXiv 2609.28469）は、*増加する*データベースの性質に対してのみスパース性補題を持ち、オンライン抽出を持たない。
    -   Merkle 抽出は増加性を持たない：ルートが吸収された後にクエリされた原像はサブツリーを埋め、破滅したラウンドを脱出したラウンドに変える可能性がある。
    -   したがって、1つの不正なイベントに対するスパース性バウンドという「直接的な」経路は通用しない。
-   **Q2、順列モデルにおける複数回呼び出しグループ。**
    -   モデル I では、17回呼び出しのグループは 1回の呼び出しである（補題 C1）。現実の順列では、後続のリンクは前の容量によってキー付けされ、素朴なバウンドはチェーン長 m とともに悪化する。
    -   これを回避することはできない：$\\varepsilon^\\\* = 2^{-125}$ を達成するグループ（バスフィンガープリント）自体が 17回呼び出しのグループである。単一呼び出しグループに限定された順列モデルの定理は、leanVM の主たる項について何も語らない。
    -   古典的な複数回呼び出しの場合（マルチンゲールの議論）は持っているが、量場合は持っていない。
-   **無矛盾性チェック。** Q1 と Q2 が CDHZ の定数で成立する場合、順列固有の項（容量の推測、シミュレーション）は $t = 2^{58}$ で約 $2^{-335}$ となり、結果は依然として 58.3 ビットとなる。

**再帰はユニオンバウンドを使用する。**

-   CDHZ の抽出可能性の定義により、敵対者はエクストラクターを呼び出すことができるため、「敵対者およびノードへの経路上にあるエクストラクター」は正当な敵対者である。したがって、定理 11.3 は集約ツリーのすべてのノードで適用される。
-   $N\_d$ 個のノードがある場合（ノードあたり最大 16 個の子を仮定）、これにより深さ 1、2、3 においてそれぞれ 56.3、54.3、52.3 ビットが得られる。
-   2つの注意点：
    -   **AROMギャップ。** ノードの関係（「各子の証明が検証する」）は回路内で Keccak を計算するが、CDHZ の関係はオラクルをクエリする場合がある。私は相対化されたノード関係（H_rel）を**仮定する**；これが算術化ランダムオラクルギャップである。
    -   **深さに依存しないバウンド**を得るには、CDHZ の抽出項が大域的なイベントである必要がある。彼らの Fiat-Shamir 項はすでにそうであるが、Merkle 項はそうではない。

## 7\. READMEの推奨文言

次のような表現：

> ROMにおける125ビットの安全性（Lean）。耐量子：2オラクルモデル（トランスクリプトと Keccak-256 を独立したランダムオラクルとする）において量子敵対者に対して証明された約 58 ビットの知識健全性（[GitHub - aryaethn/leanvm-pq-soundness: Post-quantum soundness of leanVM's Fiat-Shamir transcript: drafts, bound scripts, code reports, Lean bridge · GitHub](https://github.com/aryaethn/leanvm-pq-soundness)）；62 ビットは汎用的な Grover の上限であり、証明されたバウンドではない。単一順列設定の証明は未解決である。

## 8\. 未解決の問題と、助けを求めたい領域

1.  **Q1：** 双方向圧縮順列オラクルに対するオンライン抽出（Don-Fehr-Majenz-Schaffner 流の転流子バウンド）であり、CDHZ の Merkle マルチ抽出を実行するのに十分なもの。
2.  **Q2：** 損失がチェーン長とともに増加しない、QRPM におけるチェーンスクイーズの状態復元バウンド。2つの候補となる経路：
    -   Carolan-Majenz スパース性補題のポテンシャル作用素バージョン；
    -   グループの最初の呼び出しに対してチェーン全体を返すオラクル。
3.  **深さに依存しない再帰バウンド。**
4.  **ノード関係に関する AROM ギャップの解消。**
5.  **より厳密な定数。** 58 と 62 の間の 4.3 ビットは CDHZ の係数 320 に由来する。これは量子クエリを用いた状態復元に固有のものか？

コメント、修正、協力者を大歓迎します。leanVM リポジトリにおける調整用イシューは [Post-quantum (QROM/QRPM) soundness of the Fiat-Shamir transcript · Issue #1056 · leanEthereum/leanVM · GitHub](https://github.com/leanEthereum/leanVM/issues/1056) です。

## 参考文献

-   How to Prove Post-Quantum Security for Succinct Non-Interactive Reductions (Chiesa, Di, Hu, Zheng): [How to Prove Post-Quantum Security for Succinct Non-Interactive Reductions](https://eprint.iacr.org/2025/2166)
-   Compressed Permutation Oracles Revisited (Carolan, Majenz): [\[2609.28469\] Compressed Permutation Oracles Revisited](https://arxiv.org/abs/2609.28469)
-   Compressed Permutation Oracles (Carolan): [Compressed Permutation Oracles](https://eprint.iacr.org/2025/1734)
-   Improved Soundness for Compressed Permutation Oracles and Tight Quantum Preimage and Collision Bounds for the Sponge (Kim): [Improved Soundness for Compressed Permutation Oracles and Tight Quantum Preimage and Collision Bounds for the Sponge](https://eprint.iacr.org/2026/2135)
-   Online-Extractability in the Quantum Random-Oracle Model (Don, Fehr, Majenz, Schaffner): [Online-Extractability in the Quantum Random-Oracle Model](https://eprint.iacr.org/2021/280)
-   On the Compressed-Oracle Technique, and Post-Quantum Security of Proofs of Sequential Work (Chung, Fehr, Huang, Liao): [On the Compressed-Oracle Technique, and Post-Quantum Security of Proofs of Sequential Work](https://eprint.iacr.org/2020/1305)
-   Succinct Arguments in the Quantum Random Oracle Model (Chiesa, Manohar, Spooner): [Succinct Arguments in the Quantum Random Oracle Model](https://eprint.iacr.org/2019/834)
-   A Fiat-Shamir Transformation From Duplex Sponges (Chiesa, Orrù): [A Fiat–Shamir Transformation From Duplex Sponges](https://eprint.iacr.org/2025/536)
-   The Sponge is Quantum Indifferentiable (Alagic, Carolan, Majenz, Tokat): [The Sponge is Quantum Indifferentiable](https://eprint.iacr.org/2025/731)
-   Proof-Carrying Data From Arithmetized Random Oracles: [Proof-Carrying Data From Arithmetized Random Oracles](https://eprint.iacr.org/2023/587)
-   leanVM repository: [GitHub - leanEthereum/leanVM: Minimal zkVM for Ethereum. · GitHub](https://github.com/leanEthereum/leanVM)
-   leanVM PR #760: [Quantum random-permutation model in Lean, toward post-quantum sponge security (draft, not for merge) by kevaundray · Pull Request #760 · leanEthereum/leanVM · GitHub](https://github.com/leanEthereum/leanVM/pull/760)

*1件の投稿 - 1人の参加者*

[トピック全体を読む](https://ethresear.ch/t/post-quantum-soundness-of-leanvm-a-58-bit-bound-in-a-two-oracle-qrom-and-what-is-still-open/26382)
