---
title: L1のどれくらいがペアリングプリコンパイルに到達しているか？：1週間のサンプル調査
original_title: How much of L1 reaches the pairing precompiles? A one-week sample
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/how-much-of-l1-reaches-the-pairing-precompiles-a-one-week-sample/26586
author: andreolf
date: '2027-01-01'
category: Cryptography
tags:
  - cryptography
  - research
  - protocol-design
  - eip
  - zk
  - execution-layer
topic_id: '26586'
translated_at: '2027-01-01'
translator: gemini-2.5-flash
---

> [!note] 原文
> [How much of L1 reaches the pairing precompiles? A one-week sample](https://ethresear.ch/t/how-much-of-l1-reaches-the-pairing-precompiles-a-one-week-sample/26586) — andreolf (2027-01-01)

12月6日の[[glossary/BN254|BN254]]に関するEF（Ethereum Foundation）の警告と、12月30日の米機関による追随声明はいずれも、ペアリングベース暗号（pairing-based cryptography）を置き換えの筆頭に挙げています。しかし、現在の [[glossary/Layer-1|L1]]（レイヤー1）のどれくらいが実際にそれを使用しているかについてはどちらも言及しておらず、ここや Ethereum Magicians でも数値を見つけることができませんでした。本稿は、その小さな試みとして、どのトランザクションがペアリングプリコンパイルに到達し、いくつのコントラクトを経由しているかを調査したものです。

**方法：** 26,750,000ブロックまでの50,400ブロックのうち50ブロックごとに（2026年12月24日から31日頃）、それぞれ504ブロックずつの2つの独立したサンプル（オフセット0および100刻みで50）を抽出し検証しました。各ブロックは `debug_traceBlockByNumber` と [[glossary/callTracer|コールトレーサー]]を用いて読み取られ、任意の深さにおけるプリコンパイルアドレスへのすべての呼び出しがカウントされています。行は、両方のサンプルの結果が約10%以内で一致した場合のみ記載しています。[[glossary/ECRECOVER|ECRECOVER]]は基準値として掲載しています。

| プリコンパイル | 1,008ブロック中のトランザクション数 | 全トランザクションに占める割合 | 1ブロックあたり | それらのトランザクションの宛先アドレス数 | 上位5 / 上位20のシェア | サンプルの一致精度 |
| --- | --- | --- | --- | --- | --- | --- |
| ECRECOVER (0x01) | 20,832 | 8.5% | 20.7 | 3,710 | 28% / 50% | 1% |
| [[glossary/BN254|BN254]] pairing (0x08) | 415 | 0.17% | 0.41 | 61 | 42% / 80% | 5% |
| [[glossary/KZG-commitment|KZG]] point evaluation (0x0a) | 188 | 0.08% | 0.19 | 10 | 89% / 100% | 2% |

- **BN254は、約600件に1件のトランザクション**、すなわち2.5ブロックに1件の割合で使用されています。1週間分に換算すると約20,700件のトランザクションとなります（サンプル数は415件であるため、19,000〜23,000件程度と読み替えてください）。
- **集中しているものの、単一の場所に偏っているわけではありません。** 415件のトランザクションは61個の宛先アドレスに向かい、35個の[[glossary/Verifier|検証者]]コントラクトを介してプリコンパイルに到達しています。最大の宛先が11%、上位20個で80%を占めています。34個の宛先が両方のサンプルに現れ、それぞれでトランザクション全体の91%を占めているため、1週間のリストであれば大半を網羅しつつ、テール部分が不完全になる程度にとどまります。
- **すべてのペアリング呼び出しは2組または4組のペアを運んでおり**、それぞれ247回と216回でした。415件のトランザクションのうち397件はペアリング呼び出しを1回行い、残りは2回、4回、または8回行っています。
- **BN254の加算および乗算（0x06, 0x07）はこのサンプル内では単体では使用されておらず**、それらを呼び出すすべてのトランザクションがペアリングチェックも呼び出しています。中央値のトランザクションは15回の乗算を行い、最大で504回のものもありました。
- **BLS12-381 pairing (0x0f)** は、BN254の約5分の1の規模であり、さらに限定的です：90件のトランザクションが3つの宛先アドレスに向けられており、そのうちの1つが96%を占めています。2つのサンプルの間で24%の乖離（51件と39件）があるため、表には掲載していません。
- 415件のBN254トランザクションのうち51件は、KZGポイント評価プリコンパイルも呼び出しています。

移行の問題に関してこれが示唆することは、L1における露出は幅広いユーザーベースが直接プリコンパイルを呼び出しているのではなく、数十個程度の少数の検証者コントラクトのリストに限定されているということです。それらのうちいくつがアップグレード可能であるか、そしてその背後に何があるのかはこのデータには含まれていません。

コントラクトアドレスは意図的に除外しました。現在「安全ではない」と評されている曲線に依存するコントラクトのランキングリストはターゲットリストのように見えてしまうためであり、ラベルは各プロジェクト自身から提供されるべきだからです。スキャナーはリポジトリ内に公開されているため、誰でもリストを再構築することができます。

計測していないもの：これらのコントラクトによって保護されている価値、消費されたガス、L2、プリコンパイルを使用せずにコントラクトコード内で実行されたBN254算術演算、[[glossary/Consensus-Layer|コンセンサス層]]自身のBLS12-381署名、および1週間を超える期間。サンプルは1週間のブロックの2%であり、パブリックRPCエンドポイントから読み取ったものです。

スキャナーと分析スクリプト：[GitHub - andreolf/pairing-precompile-census: Sampled count of Ethereum L1 transactions that reach the BN254, KZG and BLS12-381 pairing precompiles · GitHub](https://github.com/andreolf/pairing-precompile-census)

開示：私はMetaMask（Consensys）に勤務しています。これは私個人の計測であり、所属企業の立場を表明するものではありません。

*1 post - 1 participant*

[Read full topic](https://ethresear.ch/t/how-much-of-l1-reaches-the-pairing-precompiles-a-one-week-sample/26586)
