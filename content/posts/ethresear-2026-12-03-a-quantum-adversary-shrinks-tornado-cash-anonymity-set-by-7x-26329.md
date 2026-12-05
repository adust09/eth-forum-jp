---
title: 量子敵対者が Tornado Cash の匿名セットを 7 倍縮小させる
original_title: A quantum adversary shrinks Tornado Cash anonymity set by 7x
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/a-quantum-adversary-shrinks-tornado-cash-anonymity-set-by-7x/26329
author: Pierre
date: '2026-12-03'
category: Privacy
tags:
  - privacy
  - cryptography
  - zk
  - security
  - research
topic_id: '26329'
translated_at: '2026-12-05'
translator: gemini-2.5-flash
---

> [!note] 原文
> [A quantum adversary shrinks Tornado Cash anonymity set by 7x](https://ethresear.ch/t/a-quantum-adversary-shrinks-tornado-cash-anonymity-set-by-7x/26329) — Pierre (2026-12-03)

*with [@keewoolee](https://ethresear.ch/u/keewoolee) and [@donnoh](https://ethresear.ch/u/donnoh)*

暗号学的に関連する[[glossary/quantum-attack|量子攻撃]]が実行可能なコンピュータ（CRQC）が [[glossary/Groth16-proof|Groth16]] の健全性を破り、それに伴って[[glossary/Tornado-Cash|Tornado Cash]]も破られることは広く理解されている。あまり明確ではないように思われるのは、プライバシーがどの程度影響を受けるか、つまり攻撃者が遡って[[glossary/ZK-nullifier|ヌリファイアハッシュ]]をコミットメントにリンクできるかどうかである。一般的な答えは「できない」というものだ。Groth16 は[完全にゼロ知識](https://eprint.iacr.org/2016/260)であるため、出金プルーフは公開入力以外の情報を一切漏らさず、それは量子敵対者に対しても同様であり、[[glossary/KZG-commitment|Pedersenコミットメント]]も完全に隠匿性を持つ（Zcashの場合と同様）。

ここで示したいのは、秘密が 2.6 ビット短いという事実から、Baby Jubjub 上で[[glossary/discrete-logarithm|離散対数]]を計算できる攻撃者が、実際には ($\text{commitment}, \text{nullifier hash}$) のペアが「リンクされている」かどうかを答えるテストにアクセスできるようになるということである。また、このテストが実用的に機能することも示す。dlog が分かっていれば、汎用ハードウェア上で 1 ペアあたり数秒で実行できる。この同じ攻撃は、実際、将来の敵対者（Future Adversary）リスクの文脈で [ETHBEAT の Tornado Cash 評価](https://ethbeat.org/privacy/projects/tornado-cash#privacy-adversaries-future-adversary)においてすでに議論されていた。

このテストは、非ネグリジブルな割合で無関係なペアを通過させてしまうこともあるが、非常に有害であると考えられる。出金間でのインターセクション攻撃や、すでに利用可能なヒューリスティック（タイミング、アドレスの再利用、ガスパターンなど）を無視したとしても、この攻撃の単純なバージョンによって Tornado Cash の[[glossary/privacy-set|プライバシーセット]]（匿名セット）がすでに 7 倍縮小すると我々は見積もっている。

## コンテキスト（背景）

Tornado のノートは、2 つのランダムな 248 ビットの数値、すなわちヌリファイア秘密 $n$ と秘密 $s$ から構成される。

-   デポジットでは、コミットメント $C = \text{PedersenHash}(n \| s)$ が公開される。
-   出金では、[[glossary/ZK-nullifier|ヌリファイアハッシュ]] $N = \text{PedersenHash}(n)$ が公開され、デポジットされた何らかの $C$ がそれに一致するという[[glossary/Zero-Knowledge-Proof|ゼロ知識証明]]が伴う。

公開パラメータ：$P_0, P_1, P_2$ は、[[glossary/Baby-Jubjub|Baby Jubjub]] の素数位数の部分群の固定されたジェネレータである。この部分群の位数を $r \approx 2^{250.6}$ と書く。ハッシュは [circomlib](https://github.com/tornadocash/circomlib/blob/c372f14d324d57339c88451834bf2824e73bbdbc/circuits/pedersen.circom) のものであり、[withdraw.circom](https://github.com/tornadocash/tornado-core/blob/a533ad9ffb62163a42d4fa9a09984c5dd4e5c41d/circuits/withdraw.circom) から呼び出されている。結果として得られる点の x 座標のみが公開される。

$C$ と $N$ を計算するには：

入力ビットを 4 ビットのウィンドウに分割し、各ウィンドウ $(b_0, b_1, b_2, b_3)$ は次の桁（digit）にマッピングされる：

$$\text{text}\{digit\}(b_0, b_1, b_2, b_3) = (1 - 2b_3) \times (1 + b_0 + 2b_1 + 4b_2)$$

ウィンドウは次に 50 個のセグメントにグループ化され、1 セグメントにつき 1 つのジェネレータ $P_i$ が割り当てられる。セグメント内では、[iden3 spec](https://iden3-docs.readthedocs.io/en/latest/iden3_repos/research/publications/zkproof-standards-workshop-2/pedersen-hash/pedersen.html) に従って、桁が 32 のべき乗で重み付けされる。$N$ への入力は 248 ビット（62 ウィンドウ）、すなわち長さ 50 と 12 の 2 つのセグメントである。$C$ への入力は合計 496 ビット（したがって 124 ウィンドウ）：長さ 50、50、および 24 のセグメントである。秘密は 2 つ目のセグメントのウィンドウ 12 から始まる。

これにより、$n$ は 62 個の符号付きの桁 $n_0, \dots, n_{61}$（$\{\pm 1, \dots, \pm 8\}$ 内）に変換され、$s$ は同じ集合内の 62 個の符号付きの桁 $m_0, \dots, m_{61}$ に変換される。

次のように定義する：

$$e_0 = \sum_{j = 0}^{49} 32^{j} n_{j}$$

（ヌリファイア秘密の最初の 50 項と $32^{0..49}$ との内積）

$$e_1 = \sum_{j = 50}^{61} 32^{j - 50} n_{j}$$

（ヌリファイア秘密の最後の 12 項と $32^{0..11}$ との内積）

$$s_1 = 32^{12} \sum_{j = 0}^{37} 32^{j} m_{j}$$

（秘密の最初の 38 項と $32^{12..49}$ との内積）

$$s_2 = \sum_{j = 38}^{61} 32^{j - 38} m_j$$

（秘密の最後の 24 項と $32^{0..23}$ との内積）

コミットメント $C$ は次のように計算される：

$$C = e_0 \cdot P_0 + e_1 \cdot P_1 + s_1 \cdot P_1 + s_2 \cdot P_2$$

[[glossary/ZK-nullifier|ヌリファイアハッシュ]]は $N = e_0 \cdot P_0 + e_1 \cdot P_1$ であり、$C$ の最初の 2 つの項である。言い換えると：

$$C = N + s_1 \cdot P_1 + s_2 \cdot P_2$$

$e_1$ と $s_1$ は同じセグメントに位置するため、ジェネレータ $P_1$ を「共有」していることに注意せよ（したがって $s_1$ において $32^{12}$ のシフトが生じる）。

## $s$ が 2.6 ビット足りない理由

部分群には $r \approx 2^{250.6}$ 個の点が存在する。$s$ は 248 ビットであるため、 $2^{248}$ 個の秘密が存在し、それらは利用可能な $2^{250.6}$ 個の点のうち最大でも $2^{248}$ 個の異なる点しか生成できない。すなわち、部分群の点のうち有効な秘密を持つものはわずか $2^{248} / 2^{250.6} \approx 16.5\%$ に過ぎない。これは、有効な秘密を持つ点が 100% 存在する完全な隠匿性のケースとは対照的である。後者のケースでは、攻撃者は無効な点を有効な秘密を持つ点から区別することができない。

## 攻撃

### セットアップ

$(C, N)$ ペアに対して：

1.  $C$ と $N$ は x 座標として公開されている。曲線方程式の $y$ について解くことで、すべての点を復元する。
2.  点 $D = C - N$ を計算する。
3.  $D = s_1 \cdot P_1 + s_2 \cdot P_2$ であるかどうか、つまり $D$ が有効な秘密から生成されたものかどうかを判定する。

質問 3 に答えるため、攻撃者は $\lambda = \log P_2$ を一度（デポジットごとに 1 つの dlog）、$c = \log C$ および出金ごとに 1 つの $v = \log N$ をすべて底 $P_1$ として計算する。$\delta = c - v \pmod r$ とする。

すべてを底 $P_1$ で書き換える：

$$C - N = s_1 \cdot P_1 + s_2 \cdot P_2$$

$$c \cdot P_1 - v \cdot P_1 = s_1 \cdot P_1 + \lambda s_2 \cdot P_1$$

$$P_1 \cdot (c - v) = P_1 \cdot (s_1 + \lambda s_2)$$

$$P_1 \cdot \delta = P_1 \cdot (s_1 + \lambda s_2)$$

ペア $(C, N)$ がテストを通過するのは、各 $m_0, \dots, m_{61}$ が $\{\pm 1, \dots, \pm 8\}$ に属するような桁が存在し、かつ $\delta = s_1 + \lambda s_2 \pmod r$ が成り立つとき、かつそのときに限られる。$s_1$ と $s_2$ を展開すると、これは 62 個の桁に関する 1 つの線形方程式 $\sum_{j=0}^{61} w_j m_j = \delta \pmod r$ となり、重みはハッシュの固定定数である：

$$w_j = 32^{12 + j} \text{ for } 0 \leq j \leq 37, \qquad w_j = \lambda \cdot 32^{j - 38} \text{ for } 38 \leq j \leq 61$$

桁の条件を外すと、この方程式を満たす整数ベクトル $m \in \mathbb{Z}^{62}$ は $L = \{ m \in \mathbb{Z}^{62} : \sum_j w_j m_j = 0 \pmod r \}$ のシフトされたコピーを形成し、これは[[glossary/Lattice-reduction|格子（lattice）]]である。リンクされたペアにとって、秘密はこのシフトされたコピー上の 1 つの点である。

期待値として、秘密は比較的短いことに注意せよ。各桁 $m_j$ は $\{\pm 1, \dots, \pm 8\}$ 上で一様であるため、$\mathbb{E}[m_j^2] = (1 + 4 + \dots + 64) / 8 = 25.5$ となる。62 桁にわたると、$\mathbb{E}\|m\|^2 = 62 \times 25.5 = 1581$ となり、一般的な秘密の長さは $\|m\| \approx 40$ である。すべての桁が $\pm 8$ であるような最長の可能な秘密の長さは、$8\sqrt{62} \approx 63$ となる。

### サーチ（探索）

格子 $L$ はペアに依存しない。我々はまず、短く、ほぼ直交するベクトルからなる $L$ の良い基底を一度計算し（[[glossary/Lattice-reduction|格子基底簡約]]）、それをすべてのペアで再利用する。

一般的な秘密の長さは約 40 であることを思い出そう。シフトされたコピー上のすべての点をある長さ $R$ まで列挙し、それぞれについて有効な桁を確認する。$R$ よりも長い秘密は見逃されるため、$R$ はコストと検出率のトレードオフとなる。ランダムな秘密で測定した場合、87% は長さが最大 42、95% は最大 43、98% は最大 44、99.6% は最大 45 である。我々は $R = 42, 43, 44, 45$ で探索を実行する。

$R = 45$ 以内のすべての点を列挙するには、1 ペアあたり約 $2^{50}$ ステップかかる。探索を実用的なものにするために、我々は極端な枝刈り（extreme pruning）を用いる（[Gama, Nguyen, Regev 2010](https://doi.org/10.1007/978-3-642-13190-5_13)）。枝刈りされたパスは空間の大部分をスキップするため、安価であるが、秘密を見逃す可能性がある。枝刈りレベルを $p$ と書き、1 つのパスが特定の点に到達する確率とする。低い $p$ はより安価なパスを意味し、見逃しが増える。したがって、同じ格子の $K$ 個のランダム化された簡約基底（一度計算されてすべてのペアで再利用される）に対して、枝刈りされた探索を繰り返す。各基底は空間の異なる部分をスキップするため、繰り返されたパスを合わせることで半径内のほとんどの秘密を見つけることができる。

したがって、探索は予算 $(R, p, K)$ によって記述できる。我々の実験では、各予算の計算コストを、その真陽性率および偽陽性率と比較して見積もっている。本記事では、コストを探索が 1 ペアにかけるウォールクロック時間（実時間）として定義し、我々のマシン上で測定した。各予算は 100 個のリンクされたペアと 250 個の無関係なペアで実行された。すべての予算で同じテストノートのセットを再利用している。

格子基底簡約、枝刈りの選択、探索自体はすべて、Python インターフェースである [fpylll](https://github.com/fplll/fpylll) を介して [fplll](https://github.com/fplll/fplll) を使用している。

### 結果

実験に関する注意点：我々は（残念ながら）量子コンピュータにアクセスできないため、「シミュレートされた」離散対数を使用している。$\lambda = \log P_2$（および $\log P_0$）を均一にランダムサンプリングし、circom の回路レイアウトに従ってノートのビットから $\log C$ と $\log N$ を導出する。サンプルサイズも比較的小さいため（予算ごとに 100 個のリンクされたペア、250 個の無関係なペア）、以下の割合には数パーセントの不確実性が含まれる。

[![690x452, 50%](https://ethresear.ch/uploads/default/optimized/3X/1/e/1e5c49da060947cd9daee7e3fbd9a32d01a6adb5_2_690x452.png)](https://ethresear.ch/uploads/default/original/3X/1/e/1e5c49da060947cd9daee7e3fbd9a32d01a6adb5.png "690x452, 50%")

この図は、各予算について、テストが受け入れるリンクされたペアの割合（TPR、真陽性率）および受け入れる無関係なペアの割合（FPR、偽陽性率）を、無関係なペアあたりの時間に対してプロットしたものである。探索は有効な桁を見つける最初の基底で停止するため、無関係なペアは $K$ 個すべての基底を実行する。一方、リンクされたペアのコストはより低く、90% の予算では約 5 分の 1 である。

予算の増加に伴い、TPR は 31% から 91% へ、FPR は 4.4% から 12.8% へと推移する。FPR はどの予算でも TPR と約 0.14 の比率で追随しており、有効な秘密を許容する部分群のポイントの割合 $\frac{2^{248}}{r} \approx 16.5\%$ と一致している。$K$ の非単調な増加に注意せよ。これは、各点が検出目標に到達する最も安価な $(R, p, K)$ であるためであり、つまり $K$ が必ずしも予算とともに増加する必要はないからである。

全体として、我々の結果は、離散対数がない場合、攻撃者は確率 $\frac{1}{N}$（ここで $N$ はデポジットの数）で正しいデポジットを推測するのに対し、90% の予算ではその確率が $\frac{0.91}{(0.13 N + 1)} \approx 7 / N$ に跳ね上がることを示している。言い換えれば、匿名セットが 7 倍縮小し、この攻撃の深刻さが裏付けられる。

さらに、90% の TPR レベルは我々が停止した点であり、上限ではないことに注意せよ。 $R = 45$ はすでに秘密の 99.6% をカバーしているため、より高い検出率は、図が示すコストを代償として、より多くの基底を用いることの問題である。また、時間は我々の Python 実装によるものであることにも注意せよ。Python から桁チェックを移行させれば、90% の予算におけるコストは、1 つのノートパソコンのコア上で 96 分ではなく、1 ペアあたり約 8 分に短縮される。

*5 posts - 4 participants*

[トピックを読む](https://ethresear.ch/t/a-quantum-adversary-shrinks-tornado-cash-anonymity-set-by-7x/26329)
