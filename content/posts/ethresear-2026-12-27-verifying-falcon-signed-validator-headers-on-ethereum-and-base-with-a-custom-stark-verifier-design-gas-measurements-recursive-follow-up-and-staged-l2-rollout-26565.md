---
title: >-
  カスタムSTARK検証者によるEthereumおよびBaseでのFalcon署名済みバリデータヘッダーの検証：設計、ガス計測、再帰的フォローアップ、および段階的L2ロールアウト
original_title: >-
  Verifying Falcon-signed validator headers on Ethereum and Base with a custom
  STARK verifier: design, gas measurements, recursive follow-up and staged L2
  rollout
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565
author: FalconLedger
date: '2026-12-27'
category: Cryptography
tags:
  - cryptography
  - scaling
  - layer2
  - zk
  - snarks
  - bridges
  - consensus
  - security
topic_id: '26565'
translated_at: '2026-12-28'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Verifying Falcon-signed validator headers on Ethereum and Base with a custom STARK verifier: design, gas measurements, recursive follow-up and staged L2 rollout](https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565) — FalconLedger (2026-12-27)

皆さんこんにちは、

私たちは、Falconテストネット向けの[[glossary/Post-Quantum|ポスト量子 (PQ)]]で信頼最小化されたブリッジの開発に取り組んでいます。これにより、Ethereum（および現在はBase）が、EVMサイドで追加の委員会やマルチシグ（マルチシグネチャ）を信頼することなく、Falconのブロックを認識できるようになります。[[glossary/STARK|STARK]]の健全性、Falcon/格子署名、ブリッジ設計に詳しい方々からのフィードバックをお待ちしています。以下の内容はすべてテストネット／ローカルEVMでの研究開発成果であり、未監査のものであり、ローカルEVM（anvil）で計測され、Ethereum Sepolia上でライブ稼働しています。ぜひ穴を突いて批判してください。

1. 証明される内容

-   Falconテストネットのバリデータは、各ブロックヘッダーにポスト量子でNIST選定の格子署名であるFalcon-512で署名を行います。
-   ステートメント：コミットされた委員会から選出された異なる署名者によって、6人の委員会のうち少なくとも4人がヘッダーのステートメントに署名していること。また、次の委員会のルートも含まれており、委員会のローテーションは署名済みヘッダーを経由して行われます。
-   プルーバーは、一連のヘッダーに対するそのステートメントのSTARKを生成します。その後、EVM側で独自のSolidity検証者を用いてSTARKをチェックします。[[glossary/Groth16-proof|Groth16]]のラップや[[glossary/trusted-setup|トラステッドセットアップ（信頼できる設定）]]はありません。

EVM側の信頼の前提は、「ジェネシス委員会のルートが正しいこと」、「STARKが健全であること」、そして「[[glossary/keccak256-hash|Keccak-256ハッシュ]]がランダムオラクルとして振る舞うこと」に帰着します。EVM側でヘッダーを保証する第三者は存在しません。

2. アーキテクチャ（2トランザクションのStark252検証者、Sepoliaでライブ稼働中）

2つのレイヤー：

-   内部証明（Inner proof）：N個のヘッダーにわたる集約AIR（ Algebraic Intermediate Representation）。証明内でPoseidonベースのハッシュを使用し、Falcon-512の検証ロジックと4-of-6委員会のロジックをチェックします。
-   外部証明（Outer proof）：Stark252体（$p = 2^{251} + 17 \times 2^{192} + 1$）上のSTARKであり、Keccak-256によるマークルコミットメントと[[glossary/Fast-Reed-Solomon-Interactive-Oracle-Proofs-of-Proximity|FRI]]を使用します。これはEVM上で検証されます。

EVM上でStark252 + Keccakを採用した理由：

-   すべての体要素（field element）が1つのEVMワードに収まるため、演算は拡張体なしのネイティブな `mulmod` / `addmod` となります。
-   この体の2-adicity（2冪の次数）は192です。
-   KeccakはEVM上で最もコストの低いハッシュであり、FalconのSHAKE256内部の順列（permutation）としても使用されています。

オンチェーンのフローはトランザクションに分割されており、それぞれがトランザクションごとのガス上限である $2^{24}$ の範囲内に収まるようになっています：

1.  `stageHeaders`：ヘッダーのバイト列、署名データ、委員会コミットメント。
2.  `stageInner`：内部証明のパブリックバインディング、OOD（Out-of-Domain）値、署名項。
3.  `verifyTx`：外部STARK（1トランザクション）。
4.  `submitHeaders`：ブリッジコントラクト（FalconStarkBridge）がバッチを受け入れ、高さ、ネットワーク、委員会のオープニングをチェックし、ローテーションを適用します。

検証者コントラクトのサイズは24,567バイトであり、[[glossary/EIP-170-deployed-contract-code-size-limit|EIP-170 デプロイ済みコントラクトコードサイズ制限]]の直下に収まっています。

3. Ethereum L1 / Sepoliaにおけるガスの変遷（実測値、提出分を含むヘッダーあたり）

-   最初の完全な検証者：14.09M ガス/ヘッダー
-   その後のラウンド：8.05M → 4.11M → 3.78M ガス/ヘッダー
-   証明あたり6ヘッダーのバッチ処理（ローカルテストチェーン）：2,536,967 ガス/ヘッダー

バッチサイズのスイープ（ローカルテストチェーン、提出分を含む）：

-   $N = 2$：3,950,662 ガス/ヘッダー
-   $N = 3$：3,227,267 ガス/ヘッダー
-   $N = 4$：2,905,333 ガス/ヘッダー
-   $N = 6$（選択）：2,536,967 ガス/ヘッダー
-   $N = 11$：2,225,046 ガス/ヘッダー

トレードオフ：$N$ を大きくするとヘッダーあたりのガスは下がりますが、レイテンシとプルーバーのメモリが増加します。$N=6$ の場合、1つのバッチの証明生成には、120 GBのユニファイドメモリを搭載した単一の AMD Ryzen AI MAX+ 395 マシン（CPUのみ）で約10分、約35 GBのRAMを消費します。証明サイズは約 124 KB であり、単一の検証トランザクションに収まります。

Sepoliaでのライブコスト：検証者とブリッジをSepoliaにデプロイし、実際の $N=6$ の証明を提出しました。レシートから計測した結果、現地（ローカル）での 2,536,967 ガスに対し、同じ4つのステップでヘッダーあたり 3,083,983 ガスかかりました。実測によりそのギャップの原因を追跡しました：Sepoliaの現在のフォークでは、コールデータの下限コストが 64 ガス/バイト（ローカルは 40）、デプロイされるコードバイトあたり約 1,543 ガス（ローカルは約200）、新しいストレージスロットあたり約 111,000 ガス（ローカルは約 22,100）となっています。`verifyTx` は Sepoliaのフロア価格によって正確に価格設定されています（$15,000 + 64 \times 96,196 = 6,171,544$）。`stageInner` を先に実行させ、`stageHeaders` と `verifyTx` を1つのトランザクションにマージすることで、すべてのチェックを同一に保ちながら、計算によってフロアコストをカバーすることができます。Sepoliaでライブ計測したところ、これによりコストはヘッダーあたり 2,777,325 ガスに削減されました（`stageInner` が 2,143,128、マージされたトランザクションが 13,044,595、`submitHeaders` が 1,476,228、6分割）。マージされたトランザクションは 123,876 バイト（約 128 KB のトランザクションサイズ制限以下）、13.04M ガス（$2^{24}$ 以下）です。

4. Sepolia検証者のセキュリティパラメータ（正直な記載）

-   外部レイヤー：推測値 104 ビット、証明可能値 68 ビット
-   内部レイヤー：推測値 101 ビット、証明可能値 61 ビット

推測値には ethSTARKスタイルの推測を使用しており、その強力な形式は特定の [[glossary/ReedSolomon-codes|リード・ソロモン符号]] パラメータにおいて失敗することが最近示されています。そのため、私たちは現在重要視される数値として証明可能な下限（61〜68ビット）を採用しています。（内部の数値は、ハッシュ出力の上位5ビットが常にゼロになる Stark252上の Poseidonのグリディングを考慮しているため、kビットのグリディングは k-5 ビット分の効果しか持ちません。）

5. 破壊の試み：不正チェックマトリックス

プルーバーを改造して実際のFalconテストネットヘッダー上で $N=6$ の不正なフルサイズ証明を14個生成し、正直なステージングを行った後にそれぞれをローカルチェーンに提出しました：

-   配線（wiring）における不正なオープン済みリーフ値
-   反転されたマークル方向
-   トランスクリプトに吸収された誤った内部OOD値
-   サーキット内の誤ったチャレンジ（$Z + 1$）
-   $y$ 積における誤った方向ビット
-   誤ったパブリックな内部「fin」係数
-   誤った逆元ヒント（inverse hint）
-   誤ったフォールドウェイトヒント（fold-weight hint）
-   持ち越された誤ったレジスタ
-   誤った Kz 値
-   有効なマークルパスを持つ誤ったリーフ
-   誤った内部logupチャレンジ
-   誤った内部OODコピーバインディング
-   正直な外部証明を持ちながらAIRを破る内部トレース

14個すべてが拒否され、正直な証明は受け入れられました（2チャンクのバリエーションを含む）。追加の検証者およびブリッジのテスト（変更／スワップ／ドロップ／重複されたヘッダー、反転されたノンス／公開鍵、スワップされた署名者、改ざんされた署名項、リプレイ、誤ったジェネシス委員会、偽造された次期委員会のオープニング、スキップされた高さ、誤ったネットワークID）もすべて拒否されました。Foundryのテストスイートは 142/142 のテストを通過しています。

6. フォローアップ：再帰的Plonky3検証者となぜ段階的なBaseロールアウトへ移行したのか

Sepoliaへのデプロイ後、高ローテーションL1における根本的な経済的制約に直面しました：Falconはブロックごとに（ブロックタイム約5〜6秒、1日あたり約14,000〜17,000ブロック）宝くじ方式で新しい6人のバリデーター委員会を抽選します。Ethereum L1上で直接6個のバッチですべてのブロックを検証することは、ガスの観点から非常に高価です。

そのため、私たちはローカルで次の2つのステップを構築し計測しました（パブリックテストネットにはまだデプロイしていません）：

6a. 再帰的Plonky3 + Keccak Solidity検証者（ローカルEVM）  
Falconのブロックごとの委員会宝くじに触れることなく、1日1回または2回の更新でチェーン全体を一度にチェックするため、Plonky3で再帰的チェーンプルーバーを構築しました。これにはKeccakファイナルレイヤーと、独自のSolidity検証者（`AirConstraintVerifier` + 3つの `extcodehash-pinned SSTORE2 DAG contracts` + `FriVerifier` + `FalconChainSessionVerifier`、総デプロイガス 16.70M）が備わっています。

ローカルのAnvilで計測（`--hardfork osaka`、$16.77\text{M gas/tx}$、$131\text{ KB/tx}$）、12時間の再帰的証明（$\text{lb}=8, Q=15, \text{pow}=20, \text{mla}=3$、証明サイズ 228.5 KB）：

-   5つのトランザクションにわたる総ガス：63,255,073 ガス（316,788 バイトのコールデータ；最大のトランザクションは 15.02M ガス / 72.2 KB）。
-   セキュリティ：推測値 128 ビット（Keccak-256で頭打ち）および証明可能値約 76〜79 ビット（公称80.0のJohnsonバウンドから BCIKS20 のログ損失を引いたもの）。
-   テスト：27/27 の Forge テストが通過、2つの直接対決の偽造品拒否テストを含む。
-   CPU証明ベンチマーク（Ryzen AI MAX+ 395, 16c/32t, 120 GB RAM）：約 4.8 秒/リーフ + 8.9 秒/2対1集約（合計約 10.7 秒/ブロック、5〜6秒のブロックに対して約2倍遅い、CPUのみの場合）。

最近のL1ガス価格において、1日あたり約63.3MガスはEthereum L1上で約 10.50ポンド/日（約317ポンド/月）であり、Base上での約 0.48ポンド/日（約14ポンド/月）と比較されます。

6b. 段階的な Falcon → Base ブリッジ（ステージ1はローカルで構築・テスト済み、次はBase Sepolia）  
初日から多額のL1ガス手数料や継続的なリアルタイムの再帰的証明を回避しつつ、メインネットの価値が正当化する段階で完全な再帰的セキュリティへの明確なパスを維持するため、Base上に2段階のブリッジを設計しました：

-   すべてのFalconブロックにおけるヘッダーMMR（有効化ガード付きv5シール）：アクティベーション後のすべてのFalconヘッダーは、ジェネシス以降のすべてのブロックをカバーする稼働中の[[glossary/Rollup|Merkle Mountain Range]]（`header_mmr_root`）をシールします。141万個のヘッダーのバックフィルには 3.2〜4.3 秒（約90 MB）かかり、ブロックあたりのオーバーヘッドは 2〜3 マイクロ秒（ブロック受付時間の 0.5% 未満）です。
-   ステージ1の日次チェックポイント委員会：個別の決定的6議席の日次チェックポイント委員会（4-of-6 Falcon-512、ブロックごとのコンセンサスローテーションはそのまま維持）が、高度、エポック、`header_mmr_root` をコミットする1つの日次チェックポイントに署名します。その単一の $N=1$ チェックポイントは、クリーンな `ICheckpointVerifier` アダプターの背後にある既存の2トランザクションのSolidity STARK検証者によってBase上で検証されます。
-   6時間のチャレンジウィンドウ + 2つの実際の不正証明：すべてのチェックポイントはファイナライズされる前に6時間待機します。誰でも、二重署名プルーフ（同じ委員会によって署名された競合するチェックポイント）または歴史書き換えプルーフ（同じ過去のブロックを異なるハッシュにオープンする2つの有効なMMRプルーフ、84kガス）のいずれかを使用して、オンチェーンで不正なチェックポイントを凍結できます。
-   ローカルのエンドツーエンドBaseエミュレートAnvil計測（2つのローテーションエポックにわたる10バリデータのFalcon-512チェーンからの、アクティベーション後の新しいv5証明）：
    -   日次更新（4トランザクション）：6.28M〜6.30M ガスおよび合計 100〜101 KB のコールデータ（最大のトランザクションは 5.45M ガス / 91.8 KB で、Baseの $16.77\text{M gas/tx}$ および 128 KiB の上限内に十分に収まる） - Base上で約 5ペンス/日（約 1.40ポンド/月）。
    -   ローテーションをまたいだキーの再利用：バリデータの公開鍵はオンチェーンで一度登録され（約 689k ガス/キー）、将来の抽選で再利用されます（エポック2で6キー中3キーを再利用することで 2.07M ガスを節約）。
    -   ユーザーの出金証明：ファイナライズされたチェックポイントに対して任意の過去のFalconブロックを証明するために 74k〜112k ガス（484 B〜1,380 B）。
-   ステージ2のアップグレードシーム：ステージ1の2トランザクションチェックポイント検証者から再帰的Plonky3検証者へ `ICheckpointVerifier` を切り替えることで、`CheckpointBridge`、`header_mmr_root`、またはユーザーの出金に変更を加えることなく、ブリッジを完全なブロックごとのチェーン証明へとアップグレードできます。

7. 制限事項

-   未監査です。これはテストネット／ローカルの研究用コードです。
-   ステージ1のセキュリティ下限と信頼のトレードオフ：2トランザクションのStark252検証者は 61〜68 の証明可能なビット数に位置しています（再帰的Plonky3検証者はこれを約 76〜79 の証明可能 / 128 の推測ビットに引き上げます）。また、ステージ1は、ステージ2がブロックごとの完全な再帰的検証に切り替わるまで、個別のデイリーチェックポイント委員会 + 6時間の不正証明ウィンドウに依存しています。
-   証明コスト：2トランザクションの検証者において、$N=6$ のバッチはCPU上で約10分 / 35 GB RAM を消費します（iGPU上では外部証明が約7.5分；証明可能なビット数が80ビットの場合は約17分 / 62 GB となり、157 KB の外部証明が単一の約 128 KB のトランザクションを超過します）。$N=1$ のデイリーv5チェックポイントは標準的なクラウドCPU上で約10〜15分 / 約 7.1 GB RAM を消費し、日次ベースでは容易ですが、ステージ2の再帰的検証（CPU上で約 10.7秒/ブロック）は、実用的な5〜6秒のブロックに対してGPUアクセラレーションやマルチマシンの並列処理を必要とします。
-   Base Sepoliaへのデプロイはまだこれから：Sepolia L1検証者はライブ稼働中ですが、再帰的Plonky3検証者とステージ1 BaseブリッジはこれまでのところローカルAnvilでテストされており、次はBase Sepoliaテストネットへのデプロイを予定しています。

8. 未解決の質問、ご意見をお待ちしている点
    
9.  パラメータ：価値を保護するブリッジにおいて、どの程度の証明可能ビット数を維持すべきですか？また、そこに到達するために、グリディング、より多くのクエリ、あるいは異なる爆発係数（blowup）のどれを使用しますか？
    
10.  段階的なL2セキュリティ：Base上の初期メインネットブリッジにおいて、個別のデイリーチェックポイント委員会 + MMR履歴書き換え不正証明 + 完全な再帰的検証に切り替える前の6時間のウィンドウを採用する上での、微妙な落とし穴はありますか？
     
11.  サーキット内のFalcon：AIR内での Falcon-512検証の証明において、明示的にテストすべき既知の落とし穴（ハッシュツウポイント、ノルムバウンド、デコードのエッジケースなど）はありますか？
     
12.  プリコンパイル：EIP-8052のようなFalcon検証のプリコンパイルが導入された場合、このような設計はどう変更されるべきですか？少数の委員会サイズにおいて、少数の署名のネイティブ検証はSTARKよりも優れていますか？
     
13.  コールデータの価格設定：L1上でコールデータのフロア価格が上昇している中、STARK検証をBaseのようなL2に移行すること（またはブロブ／複数トランザクションのステージングを使用すること）は、実用的な正しいトレードオフですか？
     
14.  不正のカバレッジ：マトリックスに追加すべき他のプルーバー側の不正やブリッジの不正ケースは何がありますか？
     

関連研究：[Ethereumメインネット上で1つのSTARK証明で128個のFIPS 205 SLH-DSA署名をバッチ検証する（38.3k ガス/署名）](https://ethresear.ch/t/26431) は、スマートアカウントでの署名バッチ処理に対して同様の透明な STARK + Solidity検証者のアプローチを採用しています。私たちのターゲットは異なるステートメントであり、ブリッジ向けのチェーンヘッダーに対する Falcon-512 の 4-of-6 委員会です。コールデータの制限について意見交換ができれば幸いです。

リンク：

-   コード（Sepolia 2-tx検証者ドラフトPR）：[PQ STARK verifier M1: Stark252/Keccak FRI verifier, design doc, AMD GPU trial (draft) by ScottDog-dev · Pull Request #85 · ScottDog-dev/Falcon-PL · GitHub](https://github.com/ScottDog-dev/Falcon-PL/pull/85)
-   コード（ステージ1 BaseブリッジドラフトPR）：[FM-36 Stage 1 Base bridge: v5 header MMR, daily checkpoint committee, CheckpointBridge by ScottDog-dev · Pull Request #88 · ScottDog-dev/Falcon-PL · GitHub](https://github.com/ScottDog-dev/Falcon-PL/pull/88)
-   テストレポート（Sepolia $N=6$）：[https://falcon-fpl.com/Docs/FALCON-PQ-BRIDGE-N6-TEST-REPORT.md](https://falcon-fpl.com/Docs/FALCON-PQ-BRIDGE-N6-TEST-REPORT.md)
-   Sepoliaデモトランザクション（`stageHeaders` と `verifyTx` をマージ）：[Sepolia Transaction Hash: 0xd24d507779... | Etherscan Sepolia](https://sepolia.etherscan.io/tx/0xd24d50777908a0a712003a73e183aebaf4e646fda20f5b416aabc0461c98faa2)
-   Falcon：[https://falcon-fpl.com](https://falcon-fpl.com)
-   Discord：[Falcon's server](https://discord.gg/rP7M5fG9ja)

お読みいただきありがとうございます。批判的なフィードバックを最も歓迎します。

*1 post - 1 participant*

[トピック全文を読む](https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565)
