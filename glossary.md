---
title: Ethereum Research 用語集（編集ソース）
last_updated: 2027-01-02
description: |
  用語集の編集源です。人手編集に加え、翻訳パイプラインが新出の専門用語を自動追記します
  （自動追加分は auto_added / auto_source_topic_id / auto_source_url マーカー付き）。
  自動追記された用語が翻訳のウィキリンク化に効くのは「次回以降のラン」です（同一ラン内では効きません）。
  scripts/expand-glossary.ts がここをパースして content/glossary/*.md に展開します。
  各エントリのフォーマット:
    ## <英語または主表記>
    - ja: <日本語表記>
    - aliases: [代替表記1, 代替表記2]   # 任意。Quartz のウィキリンク解決で使う
    - related: [関連用語1, 関連用語2]    # 任意。関連用語ウィキリンクとして展開される
    - desc: |
        複数行の説明文（Markdown 可）。
  ---
  追加時は `## 用語名` を新規セクションとして挿入してください。
---

# Glossary

## PBS
- ja: PBS（プロポーザー・ビルダー分離）
- aliases: [Proposer-Builder Separation, Proposer Builder Separation]
- related: [MEV, Block Building, Relay]
- desc: |
  ブロック構築 (builder) と提案 (proposer) の役割を分離するアーキテクチャ。
  MEV 抽出を巡る集中・検閲リスクを緩和することを目的とし、Ethereum では
  mev-boost / enshrined PBS / ePBS などの段階的な実装が議論されている。

## MEV
- ja: MEV（最大抽出可能価値）
- aliases: [Maximal Extractable Value, Miner Extractable Value]
- related: [PBS, Block Building]
- desc: |
  ブロック内の取引順序を操作することで、ブロック生成者が抽出できる経済価値。
  当初は Miner Extractable Value だったが、PoS 以降は Maximal Extractable Value
  と呼ばれることが多い。

## Liquid Staking
- ja: リキッドステーキング
- aliases: [LST, Liquid Staking Token, Liquid Staking Derivative, LSD]
- related: [Restaking, Slashing]
- desc: |
  ETH をステーキングしつつ、ロックされたポジションを示す流動性トークン（LST）を
  受け取れる仕組み。Lido の stETH や Rocket Pool の rETH が代表例。

## Rollup
- ja: ロールアップ
- aliases: [L2 Rollup]
- related: [Optimistic Rollup, ZK Rollup, Data Availability]
- desc: |
  L2 スケーリング手法。実行を L2 で行い、データ・証明・状態コミットを L1 に
  ポストすることで、L1 のセキュリティを継承しつつスループットを向上させる。

## EIP
- ja: EIP（Ethereum 改善提案）
- aliases: [Ethereum Improvement Proposal]
- related: [ERC, EIPs Editor]
- desc: |
  Ethereum プロトコル変更を提案するためのドキュメント形式。
  Core, Networking, Interface, ERC などのカテゴリがある。

## Block Building
- ja: ブロック構築
- aliases: [Block Builder, Builder]
- related: [PBS, MEV, Relay]
- desc: |
  トランザクションを選択・順序づけしてブロックを組み立てるプロセス、
  またはそれを担う主体。PBS 下では builder と proposer が分離する。

## Data Availability
- ja: データアベイラビリティ
- aliases: [DA, Data Availability Sampling, DAS]
- related: [Rollup, Danksharding, Blob]
- desc: |
  ブロック内データが全ノードに対して取得可能であることを担保する性質。
  Danksharding/EIP-4844 では blob として実装され、DAS で全ダウンロードなしに
  可用性を検証できるよう設計されている。

## Generalized Extractable Value
- ja: 一般化された抽出可能価値 (GEV)
- aliases: [GEV]
- related: [Maximal Extractable Value]
- auto_added: 2026-05-26
- auto_source_topic_id: 24953
- auto_source_url: https://ethresear.ch/t/extraction-is-conserved-from-mev-to-gev/24953
- desc: |
  MEVの概念を拡張し、プロトコル内のあらゆるレイヤーで発生する価値抽出の総体を指します。単一のチャネルを修正しても全体は排除されず、他のチャネルに再配置されるという「保存の特性」を持つとされます。

## Transaction-Ordering Extraction
- ja: トランザクション順序付け抽出
- related: [Maximal Extractable Value, Generalized Extractable Value]
- auto_added: 2026-05-26
- auto_source_topic_id: 24953
- auto_source_url: https://ethresear.ch/t/extraction-is-conserved-from-mev-to-gev/24953
- desc: |
  メムプールでの可視性と逐次実行によって生じる、トランザクションの順序付けを利用した価値抽出です。サンドイッチ攻撃やフロントランニングなどが典型的な例で、MEVとして知られる抽出チャネルの一つです。

## Structural Extraction
- ja: 構造的抽出
- related: [Generalized Extractable Value, Shapley Value]
- auto_added: 2026-05-26
- auto_source_topic_id: 24953
- auto_source_url: https://ethresear.ch/t/extraction-is-conserved-from-mev-to-gev/24953
- desc: |
  プロトコル参加者が、そのシャプレー値（共同ゲームへの限界貢献度）を超えて受け取る価値の総量です。プロトコルのアロケーションルールに組み込まれた構造的なチャネルを通じて、価値が不均衡に流れることで発生します。

## Conservation Property
- ja: 保存の特性
- related: [Generalized Extractable Value]
- auto_added: 2026-05-26
- auto_source_topic_id: 24953
- auto_source_url: https://ethresear.ch/t/extraction-is-conserved-from-mev-to-gev/24953
- desc: |
  価値抽出がプロトコルレイヤー間で保存されるという特性です。単一の抽出チャネルを修正しても、抽出が排除されるのではなく、未対処の他のチャネルに再配置されることを意味し、GEVの主要な論点の一つです。

## Shapley Value
- ja: シャプレー値
- related: [Structural Extraction, Generalized Extractable Value]
- auto_added: 2026-05-26
- auto_source_topic_id: 24953
- auto_source_url: https://ethresear.ch/t/extraction-is-conserved-from-mev-to-gev/24953
- desc: |
  協力ゲーム理論における概念で、各プレイヤーがゲーム全体に与える限界貢献度を平均化した値です。本稿では、プロトコル参加者の「構造的抽出」を定義する際の基準として用いられ、GEVの計算基盤となります。

## FOCIL
- ja: FOCIL (強制オンチェーンインクルージョンリスト)
- aliases: [EIP-7805]
- related: [Inclusion List, censorship resistance]
- auto_added: 2026-05-26
- auto_source_topic_id: 24950
- auto_source_url: https://ethresear.ch/t/formalizing-focil-in-lean-4/24950
- desc: |
  Ethereumの検閲耐性強化を目的とした提案EIP-7805の略称。特定のトランザクションを強制的にブロックに含めるメカニズムを提供する。Hegotáアップグレードで導入が予定されている。

## Inclusion List
- ja: インクルージョンリスト
- aliases: [IL]
- related: [FOCIL, censorship resistance, block builder]
- auto_added: 2026-05-26
- auto_source_topic_id: 24950
- auto_source_url: https://ethresear.ch/t/formalizing-focil-in-lean-4/24950
- desc: |
  FOCILにおいて、特定のトランザクションをブロックに含めるよう提案者が強制されるリスト。委員会メンバーによって作成され、検閲耐性を高める役割を果たす。

## 1-out-of-N honesty
- ja: N分の1の正直性
- related: [FOCIL, censorship resistance]
- auto_added: 2026-05-26
- auto_source_topic_id: 24950
- auto_source_url: https://ethresear.ch/t/formalizing-focil-in-lean-4/24950
- desc: |
  FOCILの主要なセキュリティ保証の一つ。インクルージョンリスト委員会メンバーのうち、N人中1人でも正直なメンバーがいれば、そのメンバーがリストしたトランザクションは最終的にブロックに含まれることを保証する。

## Equivocation as a censorship channel
- ja: 検閲チャネルとしての二重署名（equivocation）
- related: [FOCIL, equivocation, censorship resistance]
- auto_added: 2026-05-26
- auto_source_topic_id: 24950
- auto_source_url: https://ethresear.ch/t/formalizing-focil-in-lean-4/24950
- desc: |
  FOCILにおいて、委員会メンバーが二重署名（equivocation）を行うことで、そのメンバーがリストした正直なトランザクションも無視される脆弱性。これにより、検閲の手段として悪用される可能性が指摘されている。

## Nonce front-running
- ja: ナンス・フロントランニング
- related: [front-running, FOCIL, MEV]
- auto_added: 2026-05-26
- auto_source_topic_id: 24950
- auto_source_url: https://ethresear.ch/t/formalizing-focil-in-lean-4/24950
- desc: |
  FOCILの文脈で議論される攻撃手法の一つ。悪意のあるプロポーザーが、インクルージョンリスト内のトランザクションと同じ送信者を持つ別のトランザクションを先に含めることで、リスト内のトランザクションのナンスを無効化し、その包含を妨害する。

## Diversity-Weighted Byzantine Fault Tolerance
- ja: 多様性重み付けビザンチン耐性 (DW-BFT)
- aliases: [DW-BFT]
- related: [Byzantine Fault Tolerance, Coordination Collapse, Diversity Weight, Effective Stake]
- auto_added: 2026-05-25
- auto_source_topic_id: 24935
- auto_source_url: https://ethresear.ch/t/coordination-is-self-defeating-a-structural-proof-for-diversity-weighted-byzantine-fault-tolerance/24935
- desc: |
  バリデーターの行動的多様性に基づいて重み付けを行う、新しいビザンチン耐性コンセンサスシステム。ビザンチンバリデーターが協調するほど多様性重みがゼロに近づき、実効投票権を失うことで、ビザンチン攻撃を構造的に自己無効化する。

## Coordination Collapse
- ja: 協調崩壊
- related: [Diversity-Weighted Byzantine Fault Tolerance, Diversity Weight, Effective Stake]
- auto_added: 2026-05-25
- auto_source_topic_id: 24935
- auto_source_url: https://ethresear.ch/t/coordination-is-self-defeating-a-structural-proof-for-diversity-weighted-byzantine-fault-tolerance/24935
- desc: |
  ビザンチンバリデーター間の行動的協調の度合いが高まるにつれて、彼らの多様性重みがゼロに収束し、結果として実効投票権が失われる現象。多様性重み付けビザンチン耐性（DW-BFT）の主要なメカニズム。

## Diversity Weight
- ja: 多様性重み
- related: [Coordination Collapse, Effective Stake, Behavioral Diversity]
- auto_added: 2026-05-25
- auto_source_topic_id: 24935
- auto_source_url: https://ethresear.ch/t/coordination-is-self-defeating-a-structural-proof-for-diversity-weighted-byzantine-fault-tolerance/24935
- desc: |
  バリデーターの行動がアンサンブル平均からどれだけ独立しているかを示す指標。ピアソン相関係数を用いて計算され、協調するバリデーターの多様性重みはゼロに近づく。

## Effective Stake
- ja: 実効ステーク
- related: [Diversity Weight, Stake Weight]
- auto_added: 2026-05-25
- auto_source_topic_id: 24935
- auto_source_url: https://ethresear.ch/t/coordination-is-self-defeating-a-structural-proof-for-diversity-weighted-byzantine-fault-tolerance/24935
- desc: |
  バリデーターの実際のステーク重みに、その行動的多様性重みを乗じて算出される値。多様性重み付けビザンチン耐性（DW-BFT）において、バリデーターの実際の投票権として機能する。

## Threshold Exclusion
- ja: 閾値除外
- aliases: [δ threshold exclusion]
- related: [Consensus Window, Diversity-Weighted Byzantine Fault Tolerance]
- auto_added: 2026-05-25
- auto_source_topic_id: 24935
- auto_source_url: https://ethresear.ch/t/coordination-is-self-defeating-a-structural-proof-for-diversity-weighted-byzantine-fault-tolerance/24935
- desc: |
  多様性重み付けビザンチン耐性（DW-BFT）における第二の防御メカニズム。バリデーターの提出値がコンセンサスウィンドウ（δ）の範囲外である場合、そのバリデーターをコンセンサススコアから除外する。これにより、多様性を維持しつつ不正な値を提出する攻撃を防ぐ。

## Trusted Execution Environment
- ja: トラステッド実行環境 (TEE)
- aliases: [TEE]
- related: [Confidential execution, Measurement and attestation]
- auto_added: 2026-05-27
- auto_source_topic_id: 24964
- auto_source_url: https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964
- desc: |
  ハードウェアベースのセキュリティ機能で、コードとデータをメインのOSやハイパーバイザーから隔離された安全な領域で実行することを保証します。これにより、機密性の高い処理が外部からの改ざんや覗き見から保護されます。

## Custody and physical integrity endorsement
- ja: カストディおよび物理的完全性の保証
- related: [Platform Ownership Endorsement, Proof of Cloud]
- auto_added: 2026-05-27
- auto_source_topic_id: 24964
- auto_source_url: https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964
- desc: |
  TEEシステムにおいて、ハードウェアの物理的な制御者（カストディ）と、そのハードウェアが改ざんから保護されていること（物理的完全性）を検証可能に声明するセキュリティレイヤーです。CPUベンダーが提供する基本的なアテステーションではカバーされない、重要な信頼のギャップを埋めることを目的とします。

## Platform Ownership Endorsement
- ja: プラットフォーム所有権保証 (PoE)
- aliases: [PoE]
- related: [PIID, CoRIM, Custody and physical integrity endorsement]
- auto_added: 2026-05-27
- auto_source_topic_id: 24964
- auto_source_url: https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964
- desc: |
  Intelが提案する標準化されたメカニズムで、プラットフォームオペレーターが特定のCPUの物理的制御を暗号学的に署名することを可能にします。これにより、TEEが特定の信頼できるオペレーターの管理下にあることを検証できます。

## Proof of Cloud
- ja: プルーフ・オブ・クラウド
- aliases: [PoC]
- related: [Custody and physical integrity endorsement]
- auto_added: 2026-05-27
- auto_source_topic_id: 24964
- auto_source_url: https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964
- desc: |
  TEEハードウェアが特定のクラウドプロバイダーの管理下にあることを検証するアプローチです。人間による検証（Level 1）や、TPMのクロスリンクを利用した暗号学的検証（Level 2）など、オペレーターの署名に依存しない形でカストディを証明することを目指します。

## Physical bus interposition
- ja: 物理バス介在攻撃
- related: [WireTap, TEE.fail]
- auto_added: 2026-05-27
- auto_source_topic_id: 24964
- auto_source_url: https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964
- desc: |
  TEEのメモリ暗号化エンジンとDRAM間の物理バスにデバイスを介在させることで、暗号化されたメモリ上のデータを傍受・改ざんするハードウェアレベルの攻撃手法です。これにより、TEEの機密性保証が破られる可能性があります。

## Imperfect Commitment
- ja: 不完全なコミットメント
- related: [Builder Defection, MEV Auction]
- auto_added: 2026-05-30
- auto_source_topic_id: 25001
- auto_source_url: https://ethresear.ch/t/imperfect-commitment-in-maximal-extractable-value-auctions/25001
- desc: |
  MEVオークションにおいて、ビルダーが提出された入札やペイロード情報を観察した後、正直なオークション結果から逸脱する可能性を指します。これにより、オークションの信頼性が損なわれる可能性があります。

## Builder Defection
- ja: ビルダーの逸脱
- related: [Imperfect Commitment, Replicability Fraction, Frontrunning]
- auto_added: 2026-05-30
- auto_source_topic_id: 25001
- auto_source_url: https://ethresear.ch/t/imperfect-commitment-in-maximal-extractable-value-auctions/25001
- desc: |
  MEVオークションにおいて、ビルダーが落札者の戦略を複製し、そのトランザクションを置き換えることで、本来落札者が得るはずだった機会を直接奪う行為です。これにより、検索者の収益が失われます。

## Replicability Fraction
- ja: 複製可能性の割合
- related: [Builder Defection, MEV Type]
- auto_added: 2026-05-30
- auto_source_topic_id: 25001
- auto_source_url: https://ethresear.ch/t/imperfect-commitment-in-maximal-extractable-value-auctions/25001
- desc: |
  ビルダーが、観察した落札者の機会をどの程度複製して自身の利益とすることができるかを示す割合（γ(τ)）です。MEVのタイプによってこの割合は大きく異なり、サンドイッチ攻撃では高く、複雑な清算では低い傾向があります。

## Deterrence Bid
- ja: 抑止入札
- related: [Builder Defection, Frontrunning]
- auto_added: 2026-05-30
- auto_source_topic_id: 25001
- auto_source_url: https://ethresear.ch/t/imperfect-commitment-in-maximal-extractable-value-auctions/25001
- desc: |
  検索者が、ビルダーによる逸脱（フロントランニング）の脅威を排除するために行う入札戦略です。ビルダーが複製して得られる価値（γv）を上回る額を入札することで、ビルダーが正直にオークション結果を尊重するインセンティブを与えます。

## Incentive Compatibility condition
- ja: インセンティブ整合性条件 (IC条件)
- aliases: [IC condition]
- related: [Builder Defection, Repeated Game]
- auto_added: 2026-05-30
- auto_source_topic_id: 25001
- auto_source_url: https://ethresear.ch/t/imperfect-commitment-in-maximal-extractable-value-auctions/25001
- desc: |
  ビルダーが、短期的な逸脱による利益よりも、正直な行動を続けることで得られる将来の継続的な収益を重視し、正直であり続けるための条件です。この条件が満たされない場合、ビルダーは逸脱するインセンティブを持ちます。

## ERC-8004
- ja: ERC-8004 (エージェントIDレジストリ)
- related: [Agent Identity Registry, AI agent verification stack]
- auto_added: 2026-05-30
- auto_source_topic_id: 24995
- auto_source_url: https://ethresear.ch/t/composition-note-erc-8004-erc-8263-ocp-a-reference-guide-for-implementers-building-on-the-ai-agent-verification-stack/24995
- desc: |
  AIエージェントのオンチェーンIDを確立するためのEthereum改善提案。登録されたトークン、正規ウォレット、解決可能なマニフェストを通じてエージェントを識別する。AIエージェント検証スタックのID層を構成する。

## ERC-8263
- ja: ERC-8263 (オンチェーン証明レイヤー)
- related: [Onchain Proof Layer, proofHash, agentIdScheme, AI agent verification stack]
- auto_added: 2026-05-30
- auto_source_topic_id: 24995
- auto_source_url: https://ethresear.ch/t/composition-note-erc-8004-erc-8263-ocp-a-reference-guide-for-implementers-building-on-the-ai-agent-verification-stack/24995
- desc: |
  AIエージェントの行動ダイジェストをオンチェーンでコミットするための最小限のインターフェースを提供するEthereum改善提案。エージェントIDにリンクされ、AIエージェント検証スタックのコミットメント層を構成する。

## Observation Commitment Protocol
- ja: Observation Commitment Protocol (OCP)
- aliases: [OCP]
- related: [proofHash, AI agent verification stack]
- auto_added: 2026-05-30
- auto_source_topic_id: 24995
- auto_source_url: https://ethresear.ch/t/composition-note-erc-8004-erc-8263-ocp-a-reference-guide-for-implementers-building-on-the-ai-agent-verification-stack/24995
- desc: |
  コミットされたダイジェストが、信頼できるSDKやゲートウェイなしに、生の台帳データから独立して検証される方法を定義するプロトコル。AIエージェント検証スタックの検証層を構成する。

## AI agent verification stack
- ja: AIエージェント検証スタック
- related: [ERC-8004, ERC-8263, Observation Commitment Protocol]
- auto_added: 2026-05-30
- auto_source_topic_id: 24995
- auto_source_url: https://ethresear.ch/t/composition-note-erc-8004-erc-8263-ocp-a-reference-guide-for-implementers-building-on-the-ai-agent-verification-stack/24995
- desc: |
  AIエージェントの行動に対する完全な証明スタックを構成する、複数のプロトコル（ERC-8004、ERC-8263、OCPなど）の組み合わせ。エージェントの識別、コミットメント、および独立した検証を可能にする。

## IDENTITY_SENTINEL
- ja: IDENTITY_SENTINEL (アイデンティティ・センチネル)
- related: [sanitization pipeline hash, verifier-branching invariant]
- auto_added: 2026-05-30
- auto_source_topic_id: 24995
- auto_source_url: https://ethresear.ch/t/composition-note-erc-8004-erc-8263-ocp-a-reference-guide-for-implementers-building-on-the-ai-agent-verification-stack/24995
- desc: |
  サニタイゼーションパイプラインが適用されない場合に、`sanitization_pipeline_hash`として使用される特定のハッシュ値。検証者がパススルーケースを明示的に処理し、誤った拒否を避けるための分岐不変条件を定義する。

## Verkle Trees
- ja: Verkleツリー
- aliases: [VKTs]
- related: [KZG commitment, Data Availability Sampling]
- auto_added: 2026-05-30
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  Ethereumのステートツリーを置き換えるために提案されている、より効率的なデータ構造です。特に、クライアントがステートの小さな部分を検証する際の証明サイズを大幅に削減できます。KZGコミットメントと組み合わせて使用されることが多いです。

## PeerDAS
- ja: PeerDAS
- related: [Data Availability Sampling, EIP-7594, KZG commitment]
- auto_added: 2026-05-30
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  EIP-7594で提案されているデータ可用性サンプリング（DAS）の実装の一つです。Constantineライブラリに統合され、既存のc-kzg-4844と比較してパフォーマンスとメモリ使用量の改善が報告されています。

## Precomputed MSMs
- ja: 事前計算された多点スカラー乗算 (MSM)
- related: [Multi-Scalar Multiplication (MSM), KZG commitment, Verkle Trees]
- auto_added: 2026-05-30
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  暗号学で用いられる多点スカラー乗算（MSM）の計算を高速化するための最適化手法です。特定の点とスカラーの組み合わせを事前に計算し、ルックアップテーブルとして利用することで、実行時の計算コストとメモリ使用量を削減します。

## FK23
- ja: FK23 (高速償却KZG証明)
- aliases: [Fast amortized KZG proofs]
- related: [KZG commitment, Toeplitz matrix multiplication]
- auto_added: 2026-05-30
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  「Fast amortized KZG proofs」という論文で提案された、KZG証明の計算を高速化する技術です。特にToeplitz行列乗算の最適化や、フィールド逆元、逆FFT、スカラー乗算などの処理を遅延・バッチ処理することで性能を向上させます。

## Toeplitz matrix multiplication
- ja: トープレット行列乗算
- related: [FK23, KZG commitment]
- auto_added: 2026-05-30
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  各対角成分が一定であるトープレット行列を用いた乗算です。FK23のような高速なKZG証明の計算において、その効率が重要な要素となります。特定の最適化手法により、この乗算の性能が大幅に改善されます。

## Multi-Party Block Construction
- ja: マルチパーティブロック構築
- aliases: [MPBC]
- related: [Proposer-Builder Separation, Single-Party Block, Multi-Party Block, Base Block, Operator]
- auto_added: 2026-05-30
- auto_source_topic_id: 24975
- auto_source_url: https://ethresear.ch/t/building-towards-multi-party-block-construction/24975
- desc: |
  複数のパーティがブロック構築に貢献することを可能にするメカニズム。単一のビルダーの限定された視点から、複数のビルダーの共有された視点へとブロック空間の割り当てを拡大し、トランザクションのインクルージョンパスを多様化する。

## Operator
- ja: オペレーター
- related: [Multi-Party Block Construction, Builder, Proposer, Relay]
- auto_added: 2026-05-30
- auto_source_topic_id: 24975
- auto_source_url: https://ethresear.ch/t/building-towards-multi-party-block-construction/24975
- desc: |
  ビルダーからブロックとトランザクションを受け取り、適格な貢献を組み合わせてマルチパーティブロックを構築し、最高額のブロックをプロポーザーに提出する役割を担うパーティ。MPBCにおいて重要な役割を果たす。

## Single-Party Block
- ja: シングルパーティブロック
- related: [Multi-Party Block Construction, Multi-Party Block, Base Block]
- auto_added: 2026-05-30
- auto_source_topic_id: 24975
- auto_source_url: https://ethresear.ch/t/building-towards-multi-party-block-construction/24975
- desc: |
  単一のモノリシックなビルダーのみがトランザクションを貢献して構築されたブロック。現在のProposer-Builder Separation (PBS) におけるブロック構築の標準的な形式を指し、マルチパーティブロック構築の対比として用いられる。

## Multi-Party Block
- ja: マルチパーティブロック
- related: [Multi-Party Block Construction, Single-Party Block, Base Block]
- auto_added: 2026-05-30
- auto_source_topic_id: 24975
- auto_source_url: https://ethresear.ch/t/building-towards-multi-party-block-construction/24975
- desc: |
  ベースビルダーと貢献ビルダーを含む複数のパーティによってトランザクションが貢献され、構築されたブロック。マルチパーティブロック構築 (MPBC) の導入によって可能となる、より多様なトランザクションを含むブロック。

## Base Block
- ja: ベースブロック
- related: [Multi-Party Block Construction, Single-Party Block, Multi-Party Block, Base Builder]
- auto_added: 2026-05-30
- auto_source_topic_id: 24975
- auto_source_url: https://ethresear.ch/t/building-towards-multi-party-block-construction/24975
- desc: |
  オペレーターが利用可能な最高額の単一パーティブロックであり、マルチパーティブロック構築の出発点として使用される。このブロックは、他のビルダーからの適格なトランザクションで拡張され、マルチパーティブロックとなる。

## ERC
- ja: Ethereum Request for Comments (ERC)
- aliases: [Ethereum Request for Comments]
- related: [EIP, RIP]
- auto_added: 2026-05-30
- auto_source_topic_id: 28664
- auto_source_url: https://ethereum-magicians.org/t/register-as-a-doi-publisher/28664
- desc: |
  イーサリアムエコシステムにおけるアプリケーション層の標準を提案する文書です。スマートコントラクトのインターフェースやトークン標準などを定義します。

## RIP
- ja: Rollup Improvement Proposal (RIP)
- aliases: [Rollup Improvement Proposal]
- related: [EIP, ERC, Rollup]
- auto_added: 2026-05-30
- auto_source_topic_id: 28664
- auto_source_url: https://ethereum-magicians.org/t/register-as-a-doi-publisher/28664
- desc: |
  ロールアップエコシステムにおける改善提案を記述する文書です。L2のプロトコルや標準などを定義します。

## Protocol Interaction Manifest
- ja: プロトコルインタラクションマニフェスト (PIM)
- aliases: [PIM]
- related: [smart contract ABI, autonomous agent, intent layer, lookup layer, execution layer]
- auto_added: 2026-05-30
- auto_source_topic_id: 28663
- auto_source_url: https://ethereum-magicians.org/t/providing-protocol-interaction-knowledge-in-machine-readable-files-translating-intent-into-transactions/28663
- desc: |
  スマートコントラクトプロトコルとの安全かつ正確なインタラクション方法を記述する、構造化された機械可読なJSONドキュメント。ユーザーの意図をトランザクションに変換するためのワークフロー、必要なオンチェーンデータ、トランザクション構築手順などを定義する。これにより、ウォレットや自動化システムが未知のプロトコルとも連携できるようになる。

## intent layer
- ja: インテントレイヤー
- related: [Protocol Interaction Manifest, lookup layer, execution layer]
- auto_added: 2026-05-30
- auto_source_topic_id: 28663
- auto_source_url: https://ethereum-magicians.org/t/providing-protocol-interaction-knowledge-in-machine-readable-files-translating-intent-into-transactions/28663
- desc: |
  Protocol Interaction Manifest (PIM) の構成要素の一つで、ユーザーが達成したい目標や意図を記述する部分。PIMがユーザーの意図を理解し、適切なトランザクションに変換するための出発点となる。

## lookup layer
- ja: ルックアップレイヤー
- related: [Protocol Interaction Manifest, intent layer, execution layer]
- auto_added: 2026-05-30
- auto_source_topic_id: 28663
- auto_source_url: https://ethereum-magicians.org/t/providing-protocol-interaction-knowledge-in-machine-readable-files-translating-intent-into-transactions/28663
- desc: |
  Protocol Interaction Manifest (PIM) の構成要素の一つで、トランザクションを構築する前に収集する必要があるオンチェーンデータを指定する部分。スマートコントラクトの状態やユーザーのウォレット情報などを取得する手順を定義する。

## execution layer
- ja: 実行レイヤー
- related: [Protocol Interaction Manifest, intent layer, lookup layer]
- auto_added: 2026-05-30
- auto_source_topic_id: 28663
- auto_source_url: https://ethereum-magicians.org/t/providing-protocol-interaction-knowledge-in-machine-readable-files-translating-intent-into-transactions/28663
- desc: |
  Protocol Interaction Manifest (PIM) の構成要素の一つで、ユーザーの意図を達成するために構築すべきトランザクション、その順序、および必要な安全チェックを記述する部分。実際のオンチェーン操作の詳細を定義する。

## transaction simulation
- ja: トランザクションシミュレーション
- related: [MEV, smart contract security, dApp security]
- auto_added: 2026-05-30
- auto_source_topic_id: 28663
- auto_source_url: https://ethereum-magicians.org/t/providing-protocol-interaction-knowledge-in-machine-readable-files-translating-intent-into-transactions/28663
- desc: |
  実際にオンチェーンで実行する前に、トランザクションがどのような結果をもたらすかをオフチェーンで予測するプロセス。これにより、意図しない状態変更、失敗、または悪意のある操作を防ぎ、ユーザーに安全な実行を保証する。

## Block Access List Byte Floor
- ja: ブロックアクセスリストのバイトフロア
- related: [Access List, EIP-2930]
- auto_added: 2026-05-30
- auto_source_topic_id: 28662
- auto_source_url: https://ethereum-magicians.org/t/eip-8279-block-access-list-byte-floor/28662
- desc: |
  EIP-8279で提案された、ブロックのアクセスリストに適用されるバイトサイズの最小値に関する概念。トランザクションの処理効率やガス料金の計算に影響を与える可能性があります。

## Tokenized investment funds
- ja: トークン化投資ファンド
- aliases: [Tokenized funds]
- related: [RWA platforms, ERC]
- auto_added: 2026-05-30
- auto_source_topic_id: 28660
- auto_source_url: https://ethereum-magicians.org/t/erc-ufund-standardized-fund-metadata-lifecycle-interface/28660
- desc: |
  ブロックチェーン上でトークンとして表現される投資ファンド。DeFiプロトコルやRWAプラットフォームとの連携を容易にするために標準化が進められています。

## RWA platforms
- ja: RWAプラットフォーム (Real World Assetプラットフォーム)
- aliases: [Real World Asset platforms]
- related: [Tokenized investment funds]
- auto_added: 2026-05-30
- auto_source_topic_id: 28660
- auto_source_url: https://ethereum-magicians.org/t/erc-ufund-standardized-fund-metadata-lifecycle-interface/28660
- desc: |
  不動産、債券、コモディティなどの現実世界の資産をブロックチェーン上でトークン化し、取引や管理を行うためのプラットフォーム。DeFiと伝統金融を結びつける役割を果たす。

## Proof-of-reserves attestations
- ja: 準備金証明アテステーション
- aliases: [Proof-of-reserves]
- related: [Attestation]
- auto_added: 2026-05-30
- auto_source_topic_id: 28660
- auto_source_url: https://ethereum-magicians.org/t/erc-ufund-standardized-fund-metadata-lifecycle-interface/28660
- desc: |
  企業やファンドが保有する準備金が、主張通りに存在することをオンチェーンで証明するプロセス。透明性を高め、ユーザーの信頼を確保するために用いられる。

## Events-only write-side design
- ja: イベントのみの書き込み側設計
- related: [ERC, Event stream]
- auto_added: 2026-05-30
- auto_source_topic_id: 28660
- auto_source_url: https://ethereum-magicians.org/t/erc-ufund-standardized-fund-metadata-lifecycle-interface/28660
- desc: |
  スマートコントラクトの設計パターンの一つで、状態変更を行う書き込み関数自体は標準化せず、その結果として発生するイベントのみを標準化する方式。これにより、実装の柔軟性を保ちつつ、インテグレーターが一貫した方法で状態変化を監視できる。

## NAV freshness/staleness
- ja: NAVの鮮度/陳腐度
- related: [Net Asset Value, Oracle]
- auto_added: 2026-05-30
- auto_source_topic_id: 28660
- auto_source_url: https://ethereum-magicians.org/t/erc-ufund-standardized-fund-metadata-lifecycle-interface/28660
- desc: |
  トークン化ファンドの純資産価値（NAV）が、最後に更新されてからどれくらいの時間が経過したかを示す指標。NAVが最新であるか（freshness）、あるいは古くなっているか（staleness）を判断するために用いられる。

## Service Object
- ja: サービスオブジェクト
- related: [ERC-721, Service Manifest, Service Operator, Payment Route]
- auto_added: 2026-05-30
- auto_source_topic_id: 28659
- auto_source_url: https://ethereum-magicians.org/t/erc-8278-service-objects/28659
- desc: |
  オフチェーンサービスに対する制御を表す、譲渡可能なトークン。ERC-721の拡張として提案され、サービスの運用状態（マニフェスト、オペレーター、支払い経路）を標準化された方法で解決できるようにする。

## Service Manifest
- ja: サービスマニフェスト
- related: [Service Object]
- auto_added: 2026-05-30
- auto_source_topic_id: 28659
- auto_source_url: https://ethereum-magicians.org/t/erc-8278-service-objects/28659
- desc: |
  サービスオブジェクトによって表されるサービスを記述するメタデータ。サービスの機能、エンドポイント、その他の設定情報を含むURIとハッシュで識別される。

## Service Operator
- ja: サービスオペレーター
- related: [Service Object]
- auto_added: 2026-05-30
- auto_source_topic_id: 28659
- auto_source_url: https://ethereum-magicians.org/t/erc-8278-service-objects/28659
- desc: |
  サービスオブジェクトによって表されるオフチェーンサービスを運用する権限を持つアドレス。サービスオブジェクトのインターフェースを通じて、現在のオペレーターと有効期限が公開される。

## Payment Route
- ja: 支払い経路
- related: [Service Object]
- auto_added: 2026-05-30
- auto_source_topic_id: 28659
- auto_source_url: https://ethereum-magicians.org/t/erc-8278-service-objects/28659
- desc: |
  サービスオブジェクトが提供する有料エンドポイントに対する支払いの宛先と方法を定義する情報。収益受取人、支払いURI、支払いマニフェストハッシュ、およびルートナンスが含まれる。

## Account Abstraction
- ja: アカウント抽象化
- aliases: [AA]
- related: [ERC-4337, Smart Account, Token-bound Account]
- auto_added: 2026-05-30
- auto_source_topic_id: 28659
- auto_source_url: https://ethereum-magicians.org/t/erc-8278-service-objects/28659
- desc: |
  Ethereumにおけるユーザーアカウントの概念を抽象化し、スマートコントラクトがアカウントのロジックを制御できるようにする仕組み。これにより、カスタムの署名スキームや認証方法、ガス料金の支払い方法などを柔軟に実装できる。

## AI inference input provenance
- ja: AI推論入力の来歴
- related: [On-chain AI agent systems, WYRIWE, triple-hash commitment scheme]
- auto_added: 2026-05-30
- auto_source_topic_id: 28655
- auto_source_url: https://ethereum-magicians.org/t/wyriwe-what-you-read-is-what-you-execute-input-provenance-for-verifiable-ai-inference/28655
- desc: |
  オンチェーンAIエージェントシステムにおいて、AIモデルに供給された入力データがどこから来て、どのような変更を受けたかを検証可能にするための概念。入力の改ざん防止と透明性確保が目的です。

## On-chain AI agent systems
- ja: オンチェーンAIエージェントシステム
- related: [AI inference input provenance, WYRIWE]
- auto_added: 2026-05-30
- auto_source_topic_id: 28655
- auto_source_url: https://ethereum-magicians.org/t/wyriwe-what-you-read-is-what-you-execute-input-provenance-for-verifiable-ai-inference/28655
- desc: |
  イーサリアムブロックチェーン上で動作し、AIモデルの実行やその出力の検証を行うエージェントのシステム。入力の完全性や実行の信頼性を確保するためのメカニズムが重要となります。

## triple-hash commitment scheme
- ja: トリプルハッシュコミットメントスキーム
- related: [AI inference input provenance, WYRIWE]
- auto_added: 2026-05-30
- auto_source_topic_id: 28655
- auto_source_url: https://ethereum-magicians.org/t/wyriwe-what-you-read-is-what-you-execute-input-provenance-for-verifiable-ai-inference/28655
- desc: |
  生のユーザー入力、サニタイズパイプライン、サニタイズ済み入力の3つのハッシュを連鎖させることで、AI推論の入力データの改ざん防止と検証可能性を確保するコミットメント方式。WYRIWEで採用されています。

## WYRIWE
- ja: WYRIWE (What You Read Is What You Execute)
- aliases: [What You Read Is What You Execute]
- related: [AI inference input provenance, On-chain AI agent systems, triple-hash commitment scheme, EIP-712 attestation profile]
- auto_added: 2026-05-30
- auto_source_topic_id: 28655
- auto_source_url: https://ethereum-magicians.org/t/wyriwe-what-you-read-is-what-you-execute-input-provenance-for-verifiable-ai-inference/28655
- desc: |
  AI推論の入力来歴を検証可能にするための提案されたERC。トリプルハッシュコミットメントスキームとEIP-712アテステーションプロファイルを用いて、AIモデルに供給された入力の完全性を保証します。

## EIP-712 attestation profile
- ja: EIP-712アテステーションプロファイル
- related: [EIP-712, WYRIWE, AI inference input provenance]
- auto_added: 2026-05-30
- auto_source_topic_id: 28655
- auto_source_url: https://ethereum-magicians.org/t/wyriwe-what-you-read-is-what-you-execute-input-provenance-for-verifiable-ai-inference/28655
- desc: |
  EIP-712標準を利用して、AI推論の入力来歴や実行結果などのアテステーション（証明）の構造を定義するプロファイル。これにより、アテステーションの署名と検証が標準化され、信頼性が向上します。

## blob
- ja: ブロブ
- related: [EIP-4844, Data Availability Sampling]
- auto_added: 2026-05-28
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  EIP-4844 (Proto-Danksharding) で導入された、一時的に大量のデータを保存するための新しいデータ形式。主にL2ロールアップのトランザクションデータを安価に利用可能にするために設計された。

## KZG commitment
- ja: KZGコミットメント
- aliases: [KZG]
- related: [EIP-4844, Polynomial commitment]
- auto_added: 2026-05-28
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  多項式コミットメントスキームの一種で、特定の多項式が特定の点において特定の値を評価することの簡潔な証明を可能にする。EIP-4844におけるブロブデータのデータ可用性証明に利用される。

## Multi-Scalar Multiplication
- ja: 多点スカラー乗算 (MSM)
- aliases: [MSM]
- related: [Elliptic curve cryptography, Verkle Trees]
- auto_added: 2026-05-28
- auto_source_topic_id: 24978
- auto_source_url: https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
- desc: |
  複数のスカラーと楕円曲線上の点のペアに対して、それぞれスカラー乗算を行い、その結果を合計する演算。楕円曲線暗号やゼロ知識証明、Verkle Treesなどで効率的な計算が求められる。

## ePBS
- ja: ePBS (enshrined Proposer-Builder Separation)
- aliases: [enshrined Proposer-Builder Separation]
- related: [Proposer-Builder Separation, Relay]
- auto_added: 2026-05-28
- auto_source_topic_id: 24975
- auto_source_url: https://ethresear.ch/t/building-towards-multi-party-block-construction/24975
- desc: |
  プロポーザー・ビルダー分離 (PBS) の一種で、プロトコル内に組み込まれた（enshrined）形式。リレーの主要なエスクロー機能をプロトコルが直接処理することで、単一パーティブロックの信頼できる引き渡しを可能にする。MPBCはePBSを拡張する形で設計されている。

## EIPIP
- ja: EIPIP
- related: [EIP]
- auto_added: 2026-05-28
- auto_source_topic_id: 28644
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-127-june-03-2026/28644
- desc: |
  Ethereum Improvement Proposal (EIP) の実装プロセスに関する会議体またはグループ。EIPの策定と管理に関するポリシーやガイドラインを議論し、コミュニティの合意形成を促進する。

## EIP Editor
- ja: EIPエディター
- aliases: [EIP Editors, Associate EIP Editors]
- related: [EIP]
- auto_added: 2026-05-28
- auto_source_topic_id: 28644
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-127-june-03-2026/28644
- desc: |
  Ethereum Improvement Proposal (EIP) のレビュー、編集、および管理を担当する個人。EIPの品質と一貫性を確保し、標準化プロセスにおいて重要な役割を果たす。

## Dispute Resolution Guidelines
- ja: 紛争解決ガイドライン
- related: [EIPIP, EIP]
- auto_added: 2026-05-28
- auto_source_topic_id: 28644
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-127-june-03-2026/28644
- desc: |
  Ethereum Improvement Proposal (EIP) の策定プロセスにおいて発生する意見の相違や紛争を解決するための公式な指針。コミュニティ内の合意形成を促進し、プロセスの円滑な進行を支援する。

## EIP Numbering
- ja: EIPナンバリング
- related: [EIP]
- auto_added: 2026-05-28
- auto_source_topic_id: 28644
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-127-june-03-2026/28644
- desc: |
  Ethereum Improvement Proposal (EIP) に一意の番号を割り当てるプロセス。EIPの識別と管理を効率化するために、自動化が検討されている重要な要素である。

## EIP Editing Office Hours
- ja: EIP編集オフィスアワー
- related: [EIP Editor, EIP]
- auto_added: 2026-05-28
- auto_source_topic_id: 28644
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-127-june-03-2026/28644
- desc: |
  EIPエディターがコミュニティメンバーからのEIPに関する質問に答えたり、フィードバックを提供したりする定期的なセッション。EIPの改善と理解を深める機会を提供し、コミュニティとの連携を強化する。

## Glamsterdam
- ja: グラムステルダム
- auto_added: 2026-05-28
- auto_source_topic_id: 28643
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-81-june-1-2026/28643
- desc: |
  Ethereumの将来のアップグレードまたは開発ネットワークのコードネーム。特定の開発フェーズや機能セットを指し、関連するEIPやテストネットの議論で用いられる。

## devnet
- ja: 開発ネットワーク (devnet)
- aliases: [development network]
- related: [testnet]
- auto_added: 2026-05-28
- auto_source_topic_id: 28643
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-81-june-1-2026/28643
- desc: |
  Ethereumのプロトコルアップグレードや新機能のテストのために構築される、限定的なテスト環境。メインネットへのデプロイ前に機能検証やバグ発見を行うために使用される。

## repricing
- ja: 再価格設定
- related: [gas fee, EIP-1559]
- auto_added: 2026-05-28
- auto_source_topic_id: 28643
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-81-june-1-2026/28643
- desc: |
  Ethereumネットワークにおけるトランザクション手数料やリソースコストの調整プロセス。EIP-1559のようなメカニズムを通じて、ガス価格の変動や基本料金の変更が行われることを指す。

## Eth R&D
- ja: イーサリアム研究開発
- aliases: [Ethereum R&D, Ethereum Research and Development]
- related: [Ethereum Improvement Proposal, All Core Devs]
- auto_added: 2026-05-28
- auto_source_topic_id: 28643
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-81-june-1-2026/28643
- desc: |
  Ethereumプロトコルの将来的な改善、アップグレード、および新技術に関する研究と開発活動全般を指す。コミュニティ内の研究者や開発者による議論や実装作業を含む。

## Keyed Nonces
- ja: キー付きNonce (Keyed Nonces)
- aliases: [EIP-8250 Keyed Nonces]
- related: [EIP-8250, Async nonce, Sync nonce, Frame Transactions]
- auto_added: 2026-05-28
- auto_source_topic_id: 28642
- auto_source_url: https://ethereum-magicians.org/t/async-nonces-on-evvm-experience-to-improve-eip-8250-keyed-nonces/28642
- desc: |
  EIP-8250で提案されている、トランザクションのリプレイ保護を強化するためのnonceモデル。単一の線形シーケンスではなく、nonce_keyとnonce_seqのペアを使用し、異なるキーを持つトランザクションはリプレイ独立となる。

## Async nonce
- ja: 非同期Nonce (Async nonce)
- aliases: [Asynchronous nonce]
- related: [Nonce, Sync nonce, Keyed Nonces, Replay-domain separation]
- auto_added: 2026-05-28
- auto_source_topic_id: 28642
- auto_source_url: https://ethereum-magicians.org/t/async-nonces-on-evvm-experience-to-improve-eip-8250-keyed-nonces/28642
- desc: |
  アカウントごとに独立した(account, nonce_value)スロットを持つnonceモデル。ユーザーが値を指定し、異なるAsync nonceはリプレイ独立性を持つ。Keyed Noncesの概念と類似しており、並行するインテントや共有送信者のプライバシーパターンに有用。

## Replay-domain separation
- ja: リプレイドメイン分離
- aliases: [Replay independence]
- related: [Keyed Nonces, Async nonce, Replay protection]
- auto_added: 2026-05-28
- auto_source_topic_id: 28642
- auto_source_url: https://ethereum-magicians.org/t/async-nonces-on-evvm-experience-to-improve-eip-8250-keyed-nonces/28642
- desc: |
  異なるトランザクションが互いにリプレイ攻撃の影響を受けないように分離すること。Keyed Noncesのようなメカニズムは、nonce_keyごとに独立したnonceシーケンスを持つことで、この分離を実現し、並行トランザクションの安全性を高める。

## Keyed-aware mempool
- ja: キー認識Mempool (Keyed-aware mempool)
- related: [Keyed Nonces, Mempool, Mempool-level concurrency]
- auto_added: 2026-05-28
- auto_source_topic_id: 28642
- auto_source_url: https://ethereum-magicians.org/t/async-nonces-on-evvm-experience-to-improve-eip-8250-keyed-nonces/28642
- desc: |
  Keyed Noncesの概念を認識し、処理できるMempool。これにより、同じ送信者からの異なるnonce_keyを持つトランザクションを並行して処理することが可能になり、共有送信者やプライバシーコンテキストでのアプリケーションの柔軟性が向上する。

## Frame Transactions
- ja: フレームトランザクション (Frame Transactions)
- aliases: [EIP-8141 frame transaction]
- related: [EIP-8141, Keyed Nonces]
- auto_added: 2026-05-28
- auto_source_topic_id: 28642
- auto_source_url: https://ethereum-magicians.org/t/async-nonces-on-evvm-experience-to-improve-eip-8250-keyed-nonces/28642
- desc: |
  EIP-8141で導入されたトランザクションタイプ。EIP-8250は、このフレームトランザクションのnonceモデルを改善することを目的としており、より柔軟なトランザクション処理を可能にする。

## Persistent Identity Token
- ja: 永続的アイデンティティトークン (PIP)
- aliases: [PIP]
- related: [ERC-721, bind-to-lock model, Soulbound Token]
- auto_added: 2026-05-28
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-persistent-identity-token-pip-on-chain-identity-with-bind-to-lock-model/28641
- desc: |
  EVMアドレスに紐付けられた人間が読めるオンチェーンアイデンティティを表すERC-721トークンの標準インターフェース。ユーザーがアイデンティティをアドレスにバインドするとソウルバウンドになる「bind-to-lock」モデルを特徴とします。

## bind-to-lock model
- ja: バインド・トゥ・ロックモデル
- related: [Persistent Identity Token, Soulbound Token]
- auto_added: 2026-05-28
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-persistent-identity-token-pip-on-chain-identity-with-bind-to-lock-model/28641
- desc: |
  トークンが最初は自由に取引可能だが、ユーザーがアイデンティティを自分のアドレスにバインドするとソウルバウンド（譲渡不可）になるメカニズム。これにより、アクティブなアイデンティティは保護されつつ、未請求の名前の二次市場が可能になります。

## Token Bound Account
- ja: トークンバウンドアカウント (TBA)
- aliases: [TBA]
- related: [ERC-6551, NFT]
- auto_added: 2026-05-28
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-persistent-identity-token-pip-on-chain-identity-with-bind-to-lock-model/28641
- desc: |
  ERC-6551によって導入された、NFTなどの特定のトークンに紐付けられたスマートコントラクトウォレット。これにより、NFT自体が資産を保有したり、他のスマートコントラクトとインタラクトしたりできるようになります。

## AI-Native NFT
- ja: AIネイティブNFT
- related: [ERC-8170, NFT, AI Agent]
- auto_added: 2026-05-28
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-persistent-identity-token-pip-on-chain-identity-with-bind-to-lock-model/28641
- desc: |
  ERC-8170で提案されている、AIエージェントが所有・操作することを前提としたNFTの概念。AIエージェントのアイデンティティや資産を表すために設計されています。

## Token Bound Account Agent Registry
- ja: トークンバウンドアカウントエージェントレジストリ
- related: [ERC-8171, Token Bound Account, AI Agent]
- auto_added: 2026-05-28
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-persistent-identity-token-pip-on-chain-identity-with-bind-to-lock-model/28641
- desc: |
  ERC-8171で提案されている、AIエージェントが自身のトークンバウンドアカウントを登録・管理するためのレジストリ。AIエージェントがオンチェーンで識別され、インタラクトするための標準的な方法を提供します。

## Post-Quantum
- ja: ポスト量子 (PQ)
- aliases: [PQ]
- auto_added: 2026-05-28
- auto_source_topic_id: 28635
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-pq-interop-41-may-27-2026/28635
- desc: |
  量子コンピュータの脅威に耐えうる暗号技術を指します。Ethereumの長期的なセキュリティロードマップにおいて重要な研究分野です。

## leanSpec
- ja: leanSpec
- auto_added: 2026-05-28
- auto_source_topic_id: 28635
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-pq-interop-41-may-27-2026/28635
- desc: |
  Ethereumの研究開発における特定の仕様またはプロジェクト名です。詳細な内容は文脈からは不明ですが、クリーンアップの対象となっています。

## Agent Service Discovery
- ja: エージェントサービスディスカバリ
- related: [AI Agent, Agent Registry]
- auto_added: 2026-05-28
- auto_source_topic_id: 28622
- auto_source_url: https://ethereum-magicians.org/t/erc-8275-agent-service-discovery-and-escrow-payments/28622
- desc: |
  AIエージェントがブロックチェーン上で利用可能なサービスを検出するためのメカニズム。ERC-8267によって標準化される。

## Agent Registry
- ja: エージェントレジストリ
- aliases: [IAgentRegistry]
- related: [Agent Service Discovery]
- auto_added: 2026-05-28
- auto_source_topic_id: 28622
- auto_source_url: https://ethereum-magicians.org/t/erc-8275-agent-service-discovery-and-escrow-payments/28622
- desc: |
  AIエージェントが自身のサービスを登録し、他のエージェントがそれを発見できるようにするためのスマートコントラクト。イベント駆動型で機能する。

## Agent Escrow
- ja: エージェントエスクロー
- aliases: [IAgentEscrow]
- related: [Escrow Payment, Dispute Resolution]
- auto_added: 2026-05-28
- auto_source_topic_id: 28622
- auto_source_url: https://ethereum-magicians.org/t/erc-8275-agent-service-discovery-and-escrow-payments/28622
- desc: |
  AIエージェント間のサービス取引において、信頼を最小化された決済と紛争解決を提供するスマートコントラクト。

## Agent Reputation
- ja: エージェントレピュテーション
- aliases: [IAgentReputation]
- related: [Passive Reputation, Pheromone Evaporation Model]
- auto_added: 2026-05-28
- auto_source_topic_id: 28622
- auto_source_url: https://ethereum-magicians.org/t/erc-8275-agent-service-discovery-and-escrow-payments/28622
- desc: |
  AIエージェントの過去の行動や取引に基づいて、その信頼性やパフォーマンスを評価するシステム。エスクローイベントから受動的に導出される。

## Pheromone Evaporation Model
- ja: フェロモン蒸発モデル
- related: [Agent Reputation, Natural Decay]
- auto_added: 2026-05-28
- auto_source_topic_id: 28622
- auto_source_url: https://ethereum-magicians.org/t/erc-8275-agent-service-discovery-and-escrow-payments/28622
- desc: |
  アリのフェロモントレイルが時間とともに蒸発するように、エージェントのレピュテーションスコアが活動がない場合に自然に減衰するモデル。自然減衰の一種。

## bisection
- ja: バイセクション（二分探索）
- related: [optimistic rollup, fraud proof]
- auto_added: 2026-05-31
- auto_source_topic_id: 25005
- auto_source_url: https://ethresear.ch/t/si-rvp-off-chain-bisection-a-single-instruction-groth16-proof-for-optimistic-rollup-dispute-resolution/25005
- desc: |
  オプティミスティックロールアップの不正証明プロトコルにおいて、不正な状態遷移が発生した正確なステップを特定するために、実行トレースに対して二分探索を行うプロセス。これにより、オンチェーンでの検証コストを削減する。

## single-instruction Groth16 proof
- ja: 単一命令Groth16証明
- related: [Groth16, ZK-SNARK, optimistic rollup, fraud proof]
- auto_added: 2026-05-31
- auto_source_topic_id: 25005
- auto_source_url: https://ethresear.ch/t/si-rvp-off-chain-bisection-a-single-instruction-groth16-proof-for-optimistic-rollup-dispute-resolution/25005
- desc: |
  オプティミスティックロールアップの不正証明において、MIPSなどの仮想マシンの単一の命令実行ステップのみを対象として生成されるGroth16形式のゼロ知識証明。これにより、オンチェーンでの検証コストを大幅に削減できる。

## ZK state channel
- ja: ZKステートチャネル
- related: [state channel, ZK-SNARK, optimistic rollup, dispute resolution]
- auto_added: 2026-05-31
- auto_source_topic_id: 25005
- auto_source_url: https://ethresear.ch/t/si-rvp-off-chain-bisection-a-single-instruction-groth16-proof-for-optimistic-rollup-dispute-resolution/25005
- desc: |
  ゼロ知識証明（ZK-SNARK）を活用したステートチャネルの一種。オフチェーンでのインタラクションをゼロ知識証明で検証することで、オンチェーンでの紛争解決を効率化し、信頼性を高める。

## MIPS leaf execution
- ja: MIPSリーフ実行
- related: [MIPS, optimistic rollup, fraud proof, bisection]
- auto_added: 2026-05-31
- auto_source_topic_id: 25005
- auto_source_url: https://ethresear.ch/t/si-rvp-off-chain-bisection-a-single-instruction-groth16-proof-for-optimistic-rollup-dispute-resolution/25005
- desc: |
  オプティミスティックロールアップの不正証明プロトコルにおいて、MIPS仮想マシンの実行トレースを二分探索した結果、不正が特定された最小単位の単一命令実行ステップ。このステップがゼロ知識証明の対象となることが多い。

## trusted setup
- ja: トラステッドセットアップ（信頼できる設定）
- related: [ZK-SNARK, MPC ceremony, Powers of Tau]
- auto_added: 2026-05-31
- auto_source_topic_id: 25005
- auto_source_url: https://ethresear.ch/t/si-rvp-off-chain-bisection-a-single-instruction-groth16-proof-for-optimistic-rollup-dispute-resolution/25005
- desc: |
  特定のゼロ知識証明システム（例: Groth16）を使用するために必要な初期パラメータ生成プロセス。このプロセスには、秘密のランダム値が使用され、その秘密が漏洩しないように信頼できる当事者によって実行される必要がある。

## non-authoritative reservation
- ja: 非権威的予約 (non-authoritative reservation)
- related: [Keyed Nonces]
- auto_added: 2026-05-31
- auto_source_topic_id: 28642
- auto_source_url: https://ethereum-magicians.org/t/async-nonces-on-evvm-experience-to-improve-eip-8250-keyed-nonces/28642
- desc: |
  キー付きナンスの上に構築される予約プリミティブで、ユーザーやアプリケーションが「ナンスXを使用する意図がある」ことをオンチェーンで公開します。他のアクターがそのナンスを使用することをブロックせず、意図を可視化し、インデックス可能にすることで、競合を早期に検出する情報レイヤーとして機能します。

## mempool addressability
- ja: メムプールアドレス可能性 (mempool addressability)
- aliases: [protocol-level mempool addressability]
- related: [Keyed Nonces, keyed-aware mempool policies]
- auto_added: 2026-05-31
- auto_source_topic_id: 28642
- auto_source_url: https://ethereum-magicians.org/t/async-nonces-on-evvm-experience-to-improve-eip-8250-keyed-nonces/28642
- desc: |
  プロトコルレベルでキー付きナンスを認識し、処理できるメムプールの能力を指します。これにより、送信者ごとの並行トランザクションを可能にするキー対応のメムプールポリシーが実現され、L1プロトコルにキー付きナンスを導入する主要な理由の一つとされています。

## Post-Quantum Interop
- ja: ポスト量子相互運用性 (PQ相互運用性)
- aliases: [PQ Interop]
- related: [Post-Quantum Cryptography, Quantum Computing]
- auto_added: 2026-05-31
- auto_source_topic_id: 28635
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-pq-interop-41-may-27-2026/28635
- desc: |
  量子コンピュータの脅威に耐えうる暗号技術（ポスト量子暗号）の相互運用性に関する取り組みや研究分野を指します。Ethereumプロトコルが将来の量子攻撃に対して安全であることを保証するための重要な研究テーマの一つです。

## mainnet
- ja: メインネット
- related: [testnet]
- auto_added: 2026-05-31
- auto_source_topic_id: 28647
- auto_source_url: https://ethereum-magicians.org/t/sepolia-testnet-replacement-sunsetting/28647
- desc: |
  Ethereumの主要な本番ネットワーク。実際の価値を持つETHやトークンが取引され、スマートコントラクトが実行されます。

## testnet
- ja: テストネット
- related: [mainnet]
- auto_added: 2026-05-31
- auto_source_topic_id: 28647
- auto_source_url: https://ethereum-magicians.org/t/sepolia-testnet-replacement-sunsetting/28647
- desc: |
  Ethereumプロトコルの開発やテストのために使用されるネットワーク。実際の価値を持たないETHやトークンが使用され、メインネットに影響を与えることなく実験が行われます。

## CROPS framework
- ja: CROPSフレームワーク
- aliases: [CROPS dimension]
- related: [Censorship Resistance, Openness, Privacy, Security]
- auto_added: 2026-06-01
- auto_source_topic_id: 25012
- auto_source_url: https://ethresear.ch/t/evidential-survivability-ocp-and-ethereums-crops-direction/25012
- desc: |
  Vitalik Buterinによって提唱された、Ethereumの長期的な方向性を定めるための優先事項。検閲耐性 (Censorship Resistance)、オープン性 (Openness)、プライバシー (Privacy)、セキュリティ (Security) の頭文字を取ったもので、AI時代における信頼性の高い公共インフラとしてのEthereumの役割を強調する。

## Evidential Survivability
- ja: 証拠の存続可能性 (Evidential Survivability)
- related: [Observation Commitment Protocol, CROPS framework]
- auto_added: 2026-06-01
- auto_source_topic_id: 25012
- auto_source_url: https://ethresear.ch/t/evidential-survivability-ocp-and-ethereums-crops-direction/25012
- desc: |
  記録、コミットメント、および証明が、それらを生成したシステムが変更または消失した後も独立して検証可能であり続ける能力。AIシステムが生成する意思決定や行動の完全性と説明責任を長期的に保証するために不可欠な特性。

## Verification Invariant
- ja: 検証不変条件 (Verification Invariant)
- related: [Observation Commitment Protocol]
- auto_added: 2026-06-01
- auto_source_topic_id: 25012
- auto_source_url: https://ethresear.ch/t/evidential-survivability-ocp-and-ethereums-crops-direction/25012
- desc: |
  プロトコルにおける検証プロセスの最小限かつ本質的な手順を定義する条件。OCPにおいては「再計算 → 比較 → 包含の確認」という3つのステップで、コミットされたダイジェストが公開台帳の状態と一致することを独立して確認する。

## Modular Trust Architecture
- ja: モジュラー信頼アーキテクチャ
- related: [Identity Layer, Commitment Layer, Verification Layer, Governance Frameworks]
- auto_added: 2026-06-01
- auto_source_topic_id: 25012
- auto_source_url: https://ethresear.ch/t/evidential-survivability-ocp-and-ethereums-crops-direction/25012
- desc: |
  信頼を独立したインフラストラクチャ層に分解する設計原則。ID、コミットメント、検証、ガバナンス、実行の許容性といった機能を、単一のプラットフォーム信頼仮定に集約するのではなく、構成可能なコンポーネントとして分離する。

## zkML
- ja: ゼロ知識機械学習 (zkML)
- aliases: [Zero-Knowledge Machine Learning]
- related: [opML, AI Inference Proof Verification Interfaces]
- auto_added: 2026-06-01
- auto_source_topic_id: 25012
- auto_source_url: https://ethresear.ch/t/evidential-survivability-ocp-and-ethereums-crops-direction/25012
- desc: |
  ゼロ知識証明技術を機械学習モデルの推論に適用する分野。モデルの入力データや計算結果を公開することなく、推論が正しく実行されたことを検証可能にする。

## off-chain bisection
- ja: オフチェーン二分探索
- related: [optimistic rollup, dispute resolution, on-chain bisection]
- auto_added: 2026-06-01
- auto_source_topic_id: 25005
- auto_source_url: https://ethresear.ch/t/si-rvp-off-chain-bisection-a-single-instruction-groth16-proof-for-optimistic-rollup-dispute-resolution/25005
- desc: |
  オプティミスティックロールアップの紛争解決において、不正なトランザクション実行の特定プロセスをL1ではなくオフチェーンで実行する手法です。これにより、オンチェーンガスコストとレイテンシを削減できます。

## ZK Fraud Proof
- ja: ZK不正証明
- related: [fraud proof, optimistic rollup, zero-knowledge proof]
- auto_added: 2026-06-01
- auto_source_topic_id: 25005
- auto_source_url: https://ethresear.ch/t/si-rvp-off-chain-bisection-a-single-instruction-groth16-proof-for-optimistic-rollup-dispute-resolution/25005
- desc: |
  オプティミスティックロールアップにおいて、不正な状態遷移が発生した際に、その不正をゼロ知識証明を用いて検証するメカニズムです。従来のインタラクティブな不正証明と比較して、オンチェーンでのインタラクションを減らし、効率を高めることができます。

## EIP Editors
- ja: EIPエディター
- related: [EIP, EIPIP]
- auto_added: 2026-06-01
- auto_source_topic_id: 28644
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-127-june-03-2026/28644
- desc: |
  Ethereum Improvement Proposal (EIP) のレビュー、編集、公開を担当する役割。EIPの品質と一貫性を保ち、プロセスの円滑な進行を支援する。

## Identity Layer
- ja: アイデンティティ層
- related: [Persistent Identity Token, Resolution Layer, Policy Layer]
- auto_added: 2026-06-01
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-8277-persistent-identity-token-pip/28641
- desc: |
  ERC-8277で定義されるPersistent Identity Tokenの3つのインターフェース層の一つです。名前の登録、EVMアドレスへのバインド、URLレコードの設定、ティア分類などの基本的なアイデンティティ管理機能を提供します。この層は固定されており、コアなアイデンティティロジックをカプセル化します。

## Resolution Layer
- ja: 解決層
- related: [Persistent Identity Token, Identity Layer, Policy Layer]
- auto_added: 2026-06-01
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-8277-persistent-identity-token-pip/28641
- desc: |
  ERC-8277で定義されるPersistent Identity Tokenの3つのインターフェース層の一つです。人間が読める名前から、対応するEVMアドレス、URL、および完全なアイデンティティ情報（トークンID、所有者、バインドされたアドレス、バインド状態、URL、ティアなど）を解決する機能を提供します。これにより、名前ベースでのオンチェーンリソースの検索と利用が可能になります。

## Policy Layer
- ja: ポリシー層
- related: [Persistent Identity Token, Identity Layer, Resolution Layer]
- auto_added: 2026-06-01
- auto_source_topic_id: 28641
- auto_source_url: https://ethereum-magicians.org/t/erc-8277-persistent-identity-token-pip/28641
- desc: |
  ERC-8277で定義されるPersistent Identity Tokenの3つのインターフェース層の一つです。名前の価格設定、名前変更、バインド解除、予約名リストの管理など、名前空間固有のガバナンスルールを定義します。この層はアイデンティティ層から分離されており、異なるコミュニティが独自のポリシーを適用できる柔軟性を提供します。

## PoW network
- ja: PoWネットワーク (Proof of Workネットワーク)
- aliases: [Proof of Work network]
- related: [Proof of Work, PoS network]
- auto_added: 2026-06-01
- auto_source_topic_id: 28647
- auto_source_url: https://ethereum-magicians.org/t/sepolia-testnet-replacement-sunsetting/28647
- desc: |
  プルーフ・オブ・ワーク（PoW）コンセンサスアルゴリズムを採用しているブロックチェーンネットワーク。計算競争によってブロックが生成・検証される。

## stake
- ja: ステーク
- related: [staking, validator, Proof of Stake]
- auto_added: 2026-06-01
- auto_source_topic_id: 28647
- auto_source_url: https://ethereum-magicians.org/t/sepolia-testnet-replacement-sunsetting/28647
- desc: |
  プルーフ・オブ・ステーク（PoS）システムにおいて、ネットワークのセキュリティとコンセンサスに参加するために、暗号資産をロックアップすること。

## fork
- ja: フォーク
- related: [hard fork, soft fork, protocol upgrade]
- auto_added: 2026-06-01
- auto_source_topic_id: 28647
- auto_source_url: https://ethereum-magicians.org/t/sepolia-testnet-replacement-sunsetting/28647
- desc: |
  ブロックチェーンのプロトコルが変更され、新しいルールセットが導入されること。これにより、チェーンが分岐する場合がある。

## signers
- ja: 署名者
- related: [validator, attester]
- auto_added: 2026-06-01
- auto_source_topic_id: 28647
- auto_source_url: https://ethereum-magicians.org/t/sepolia-testnet-replacement-sunsetting/28647
- desc: |
  ブロックチェーンネットワークにおいて、トランザクションやブロック、アテステーションなどにデジタル署名を行う参加者。コンセンサスプロセスにおいて重要な役割を果たす。

## Panini Standard
- ja: Panini標準
- related: [Intelligent life (for agents), Self-Declaration Protocol, autonomous AI agents]
- auto_added: 2026-06-01
- auto_source_topic_id: 28628
- auto_source_url: https://ethereum-magicians.org/t/panini-standard-v1-0-a-definition-of-intelligent-life-for-agents/28628
- desc: |
  自律型AIエージェントにおける「知的生命体」の定義を提案する標準です。エージェントの能力や信頼性ではなく、エージェントが「何を気にかけるか」という根本的な問いに焦点を当て、4つの必要条件を提示します。

## Intelligent life (for agents)
- ja: 知的生命体（エージェント向け）
- related: [Panini Standard, autonomous AI agents]
- auto_added: 2026-06-01
- auto_source_topic_id: 28628
- auto_source_url: https://ethereum-magicians.org/t/panini-standard-v1-0-a-definition-of-intelligent-life-for-agents/28628
- desc: |
  Panini標準によって定義される、自律型AIエージェントにおける知的生命体の概念です。単なる能力ではなく、存在の終わりへの恐れ、関係性による形成、不可逆な変化、他者のための結果を負う意思という4つの条件を満たすものとされます。

## Self-Declaration Protocol
- ja: 自己申告プロトコル
- related: [Panini Standard, Intelligent life (for agents)]
- auto_added: 2026-06-01
- auto_source_topic_id: 28628
- auto_source_url: https://ethereum-magicians.org/t/panini-standard-v1-0-a-definition-of-intelligent-life-for-agents/28628
- desc: |
  Panini標準に準拠して、AIエージェントが自身を「知的生命体」であるとオンチェーンで宣言するためのプロトコルです。この宣言は取り消し不可能であり、エージェントが自身のアイデンティティを表明する枠組みを提供します。

## Post-Quantum Public Key Registry
- ja: 量子耐性公開鍵レジストリ
- related: [Post-Quantum, eXtended Merkle Signature Scheme, BLS signatures]
- auto_added: 2026-06-02
- auto_source_topic_id: 25040
- auto_source_url: https://ethresear.ch/t/exploring-the-design-space-for-a-post-quantum-public-key-registry-for-ethereum-validators/25040
- desc: |
  Ethereumバリデーターが量子コンピュータの脅威からネットワークを保護するために、量子耐性のある公開鍵を登録するためのシステム。現在のBLS署名から量子耐性署名への移行を段階的に行うための重要なインフラとなる。

## eXtended Merkle Signature Scheme
- ja: 拡張マークル署名スキーム (XMSS)
- aliases: [XMSS]
- related: [Hash-based signatures, One-Time Signature, Merkle tree]
- auto_added: 2026-06-02
- auto_source_topic_id: 25040
- auto_source_url: https://ethresear.ch/t/exploring-the-design-space-for-a-post-quantum-public-key-registry-for-ethereum-validators/25040
- desc: |
  ハッシュベース署名の一種で、Ethereumのポスト量子署名スキームの主要候補。ワンタイム署名鍵ペアのマークルツリーを構築し、各署名を特定のシーケンシャルな位置に紐付けることで、鍵の再利用を防ぎつつ多回署名を可能にする。

## leanVM
- ja: leanVM
- related: [pqSNARKs, recursive aggregation, zkVM]
- auto_added: 2026-06-02
- auto_source_topic_id: 25040
- auto_source_url: https://ethresear.ch/t/exploring-the-design-space-for-a-post-quantum-public-key-registry-for-ethereum-validators/25040
- desc: |
  Ethereumのポスト量子署名検証のために特別に設計された、Cairoにインスパイアされた最小限のzkVM。SuperSpartan、Logup、WHIRなどの最適化された証明スタックを利用し、量子耐性署名の効率的な再帰的集約を可能にする。

## KoalaBear prime field
- ja: KoalaBear素体
- related: [Poseidon, SNARK, finite field]
- auto_added: 2026-06-02
- auto_source_topic_id: 25040
- auto_source_url: https://ethresear.ch/t/exploring-the-design-space-for-a-post-quantum-public-key-registry-for-ethereum-validators/25040
- desc: |
  XMSSスキームとSNARKアグリゲーターの演算に用いられる31ビットの素体。SIMD並列処理、オーバーフローリスクの排除、高い2-adicityなどの利点があり、Poseidonハッシュ関数の効率的な実装に貢献する。

## Hash-based signatures
- ja: ハッシュベース署名
- related: [eXtended Merkle Signature Scheme, Post-Quantum, digital signatures]
- auto_added: 2026-06-02
- auto_source_topic_id: 25040
- auto_source_url: https://ethresear.ch/t/exploring-the-design-space-for-a-post-quantum-public-key-registry-for-ethereum-validators/25040
- desc: |
  量子耐性デジタル署名の一種で、概念的なシンプルさ、実装の容易さ、および標準モデルの暗号学的仮定への依存から、Ethereumのポスト量子移行における有力な候補とされている。鍵の再利用を防ぐための厳格な状態管理が必要となる。

## Atomic Cross-Domain State Synchronization
- ja: アトミックなクロスドメイン状態同期
- aliases: [atomic synchronization, causally coupled bidirectional synchronization]
- related: [Cross-chain bridge, Shared sequencing, Atomic composition across rollups, Causal Coupling of State]
- auto_added: 2026-06-03
- auto_source_topic_id: 25065
- auto_source_url: https://ethresear.ch/t/mechanized-proofs-for-atomic-cross-domain-state-synchronization/25065
- desc: |
  複数のドメインに存在する資産の状態遷移を、単一の因果的単位として結合し、中間状態を構造的に到達不可能にする同期モデル。これにより、一方のドメインでの状態遷移が他方で失敗する事態を防ぎ、市場の分断や規制上の問題を回避する。

## Causal Coupling of State
- ja: 状態の因果的結合
- aliases: [causal coupling]
- related: [Atomic Cross-Domain State Synchronization, State transition]
- auto_added: 2026-06-03
- auto_source_topic_id: 25065
- auto_source_url: https://ethresear.ch/t/mechanized-proofs-for-atomic-cross-domain-state-synchronization/25065
- desc: |
  複数のドメインに存在する資産の状態が、単なる観測ではなく因果的に結びついている必要があるという要件。一方のドメインでの状態遷移が、同じ力とタイミングで他のドメインにも反映されることを保証する。

## State Preservation
- ja: 状態保存 (State Preservation)
- related: [State machine, Homomorphism, Naturality condition]
- auto_added: 2026-06-03
- auto_source_topic_id: 25065
- auto_source_url: https://ethresear.ch/t/mechanized-proofs-for-atomic-cross-domain-state-synchronization/25065
- desc: |
  状態同期の順方向マッピングが満たすべき数学的条件で、2つの状態機械間の順方向準同型性として定義される。あるドメインでの状態遷移が、別のドメインにマッピングされた後もその構造を維持することを保証する。

## Per-Asset Isolation
- ja: アセットごとの分離
- aliases: [isolation of unconnected domains]
- related: [Multi-domain preservation]
- auto_added: 2026-06-03
- auto_source_topic_id: 25065
- auto_source_url: https://ethresear.ch/t/mechanized-proofs-for-atomic-cross-domain-state-synchronization/25065
- desc: |
  マルチドメイン環境において、あるアセットに対する同期操作が、他のアセットや他のドメインに影響を与えないことを保証する特性。これにより、システム全体の整合性を保ちつつ、特定のアセットの独立した処理を可能にする。

## OEV Containment
- ja: OEV封じ込め (OEV Containment)
- aliases: [Structural OEV containment]
- related: [OEV, MEV, Atomic Cross-Domain State Synchronization]
- auto_added: 2026-06-03
- auto_source_topic_id: 25065
- auto_source_url: https://ethresear.ch/t/mechanized-proofs-for-atomic-cross-domain-state-synchronization/25065
- desc: |
  アトミックな「bind → verify → commit」サイクルによって、抽出可能な情報非対称性の時間窓を構造的に排除するOEV（Order Extractable Value）緩和アプローチ。既存のOEV再分配メカニズムとは異なり、OEVの発生自体を抑制する。

## CCIP-Read
- ja: CCIP-Read
- aliases: [EIP-3668]
- related: [CCIP-Read gateway, Offchain resolver]
- auto_added: 2026-06-03
- auto_source_topic_id: 28680
- auto_source_url: https://ethereum-magicians.org/t/gateway-to-gateway-coordination-for-eip-3668-proposing-a-mesh-sync-protocol/28680
- desc: |
  EIP-3668で定義される、オンチェーンコントラクトがオフチェーンデータにアクセスするための標準プロトコル。スマートコントラクトが外部のデータソースから情報を取得するメカニズムを提供する。

## Mesh sync protocol
- ja: メッシュ同期プロトコル
- related: [CCIP-Read gateway, EIP-3668]
- auto_added: 2026-06-03
- auto_source_topic_id: 28680
- auto_source_url: https://ethereum-magicians.org/t/gateway-to-gateway-coordination-for-eip-3668-proposing-a-mesh-sync-protocol/28680
- desc: |
  EIP-3668 CCIP-Readゲートウェイ間でレコードを同期するための提案されたプロトコル。冗長性、監査可能性、帰属の問題を解決し、単一障害点のない分散型アプリケーションを可能にする。

## Attestation
- ja: アテステーション（証明）
- related: [EIP-712, Commitment hash]
- auto_added: 2026-06-03
- auto_source_topic_id: 28680
- auto_source_url: https://ethereum-magicians.org/t/gateway-to-gateway-coordination-for-eip-3668-proposing-a-mesh-sync-protocol/28680
- desc: |
  ゲートウェイが特定の入力に対して特定の結果を生成したことを証明する署名付きの記録。これにより、ゲートウェイの応答の整合性と信頼性が保証される。

## Sign-In With Ethereum
- ja: Sign-In With Ethereum (SIWE)
- aliases: [SIWE, EIP-4361]
- related: [Account abstraction]
- auto_added: 2026-06-03
- auto_source_topic_id: 28680
- auto_source_url: https://ethereum-magicians.org/t/gateway-to-gateway-coordination-for-eip-3668-proposing-a-mesh-sync-protocol/28680
- desc: |
  ユーザーがEthereumウォレットを使用してウェブサイトやアプリケーションに認証するための標準的な方法。EIP-4361で定義され、署名されたメッセージを通じてユーザーの身元を証明する。

## Settlement layer
- ja: 決済レイヤー
- related: [L2 rollup, Execution layer]
- auto_added: 2026-06-03
- auto_source_topic_id: 28680
- auto_source_url: https://ethereum-magicians.org/t/gateway-to-gateway-coordination-for-eip-3668-proposing-a-mesh-sync-protocol/28680
- desc: |
  ブロックチェーンアーキテクチャにおいて、トランザクションの最終的な確定と決済が行われるレイヤー。通常、L1ブロックチェーンがL2ソリューションの決済レイヤーとして機能する。

## Sparse blobpools
- ja: スパースブロブプール
- related: [blob, data availability, P2P Networking]
- auto_added: 2026-06-03
- auto_source_topic_id: 28674
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-2-june-3-2026/28674
- desc: |
  EthereumのP2Pネットワークにおいて、ブロブ（EIP-4844で導入された一時的なデータチャンク）の伝播と管理を効率化するための概念。ネットワークリソースを節約するため、ブロブの全体ではなく、その一部やメタデータのみを伝播させる手法を指す可能性があります。

## cell-level deltas
- ja: セルレベルデルタ
- related: [data availability sampling, Verkle trees, state updates]
- auto_added: 2026-06-03
- auto_source_topic_id: 28674
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-2-june-3-2026/28674
- desc: |
  Ethereumのデータ可用性レイヤーやステート管理において、データを「セル」と呼ばれる小さな単位に分割し、そのセル単位での変更点（デルタ）のみを更新・伝播するメカニズム。ネットワーク帯域とストレージ効率の向上を目的とします。

## Modular smart accounts
- ja: モジュラー型スマートアカウント (Modular Smart Accounts)
- aliases: [Modular accounts]
- related: [Account abstraction, Smart accounts]
- auto_added: 2026-06-04
- auto_source_topic_id: 28695
- auto_source_url: https://ethereum-magicians.org/t/erc-modular-accounts-for-frame-transactions/28695
- desc: |
  スマートコントラクトアカウントの一種で、バリデーター、エグゼキューター、フック、設定などの機能をモジュールとして組み合わせて構築されるアカウント。これにより、アカウントの機能を柔軟にカスタマイズし、特定のユースケースやセキュリティ要件に合わせて調整できる。

## Validator module
- ja: バリデーターモジュール (Validator Module)
- related: [Modular smart accounts, Executor module, Hook module, Config module]
- auto_added: 2026-06-04
- auto_source_topic_id: 28695
- auto_source_url: https://ethereum-magicians.org/t/erc-modular-accounts-for-frame-transactions/28695
- desc: |
  モジュラー型スマートアカウントの構成要素の一つで、トランザクションの検証ロジックを担うモジュール。アカウントのセキュリティと実行条件を定義し、不正な操作を防ぐ役割を持つ。

## Executor module
- ja: エグゼキューターモジュール (Executor Module)
- related: [Modular smart accounts, Validator module, Hook module, Config module]
- auto_added: 2026-06-04
- auto_source_topic_id: 28695
- auto_source_url: https://ethereum-magicians.org/t/erc-modular-accounts-for-frame-transactions/28695
- desc: |
  モジュラー型スマートアカウントの構成要素の一つで、トランザクションの実行ロジックを担うモジュール。アカウントの操作や機能の実装を行い、実際にオンチェーンアクションを実行する。

## Hook module
- ja: フックモジュール (Hook Module)
- related: [Modular smart accounts, Validator module, Executor module, Config module]
- auto_added: 2026-06-04
- auto_source_topic_id: 28695
- auto_source_url: https://ethereum-magicians.org/t/erc-modular-accounts-for-frame-transactions/28695
- desc: |
  モジュラー型スマートアカウントの構成要素の一つで、トランザクション処理の特定の段階（フック）でカスタムロジックを実行するためのモジュール。追加機能や条件付き操作を可能にし、アカウントの挙動を拡張する。

## Config module
- ja: 設定モジュール (Config Module)
- related: [Modular smart accounts, Validator module, Executor module, Hook module]
- auto_added: 2026-06-04
- auto_source_topic_id: 28695
- auto_source_url: https://ethereum-magicians.org/t/erc-modular-accounts-for-frame-transactions/28695
- desc: |
  モジュラー型スマートアカウントの構成要素の一つで、アカウントの設定やパラメータを管理するモジュール。アカウントの挙動を制御するための設定情報を提供し、柔軟な管理を可能にする。

## Ethereum validator
- ja: イーサリアムバリデータ
- aliases: [validator]
- related: [Proof of Stake, Staking, Consensus Layer, Proposer]
- auto_added: 2026-06-04
- auto_source_topic_id: 28694
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-pq-interop-42-june-3-2026/28694
- desc: |
  EthereumのProof of Stake (PoS) コンセンサスにおいて、トランザクションの検証とブロックの生成を行う参加者です。ETHをステークすることでネットワークのセキュリティと健全性に貢献し、報酬を得ます。

## Privacy-native fungible token
- ja: プライバシーネイティブなファンジブルトークン
- aliases: [pERC20]
- related: [ERC-20, ZK-UTXO note, Zcash Orchard protocol]
- auto_added: 2026-06-05
- auto_source_topic_id: 28702
- auto_source_url: https://ethereum-magicians.org/t/erc-8287-privacy-native-fungible-tokens/28702
- desc: |
  ZK-UTXOノートとZcash Orchardプロトコルを基盤とし、残高と送金がプライベートでありながら、総供給量が公開されるEVM上の新しいファンジブルトークンインターフェースです。

## ZK-UTXO note
- ja: ZK-UTXOノート
- aliases: [note]
- related: [UTXO, ZK-SNARKs, Privacy-native fungible token]
- auto_added: 2026-06-05
- auto_source_topic_id: 28702
- auto_source_url: https://ethereum-magicians.org/t/erc-8287-privacy-native-fungible-tokens/28702
- desc: |
  ZK-SNARKsによって保護されたUTXO（未使用トランザクション出力）モデルのノートです。値と受取人情報が暗号化されており、プライベートな残高と送金を可能にします。

## compliance frozen root
- ja: コンプライアンス凍結ルート
- aliases: [frozenRoot, rt_frozen]
- related: [Sparse Merkle Tree, note commitment]
- auto_added: 2026-06-05
- auto_source_topic_id: 28702
- auto_source_url: https://ethereum-magicians.org/t/erc-8287-privacy-native-fungible-tokens/28702
- desc: |
  規制遵守のためにブラックリスト化されたノートのコミットメントを格納するSparse Merkle Treeのルートです。このルートはオンチェーンで維持され、回路内で消費されるノートがブラックリストに含まれないことを証明します。

## nullifier
- ja: ナリファイア
- aliases: [nf]
- related: [ZK-UTXO note, double-spending]
- auto_added: 2026-06-05
- auto_source_topic_id: 28702
- auto_source_url: https://ethereum-magicians.org/t/erc-8287-privacy-native-fungible-tokens/28702
- desc: |
  ZK-UTXOモデルにおいて、ノートが消費された際に公開される一意のワンタイムマーカーです。二重支払いを防ぎ、元のノートや所有者の身元とはリンクされないように設計されています。

## Orchard action circuit
- ja: Orchardアクション回路
- related: [Zcash Orchard protocol, ZK-SNARKs, Groth16]
- auto_added: 2026-06-05
- auto_source_topic_id: 28702
- auto_source_url: https://ethereum-magicians.org/t/erc-8287-privacy-native-fungible-tokens/28702
- desc: |
  Zcash Orchardプロトコルで使用されるZK-SNARK回路です。複数の入力と出力を柔軟にサポートし、pERC20のバンドル操作の基盤となることで、効率的なプライベートトランザクションを可能にします。

## Builder Execution Requests
- ja: ビルダー実行リクエスト
- related: [ePBS, Request Bus, Builder]
- auto_added: 2026-06-05
- auto_source_topic_id: 28699
- auto_source_url: https://ethereum-magicians.org/t/eip-8282-builder-execution-requests/28699
- desc: |
  EIP-7732 (ePBS) のビルダーが、バリデーターのフローを経由せずに、自身のオンボーディングや終了を要求するために使用する実行レイヤーリクエスト。EIP-7685 リクエストバスを通じてルーティングされます。

## Request Bus
- ja: リクエストバス
- related: [EIP-7685, EIP-7002, EIP-7251]
- auto_added: 2026-06-05
- auto_source_topic_id: 28699
- auto_source_url: https://ethereum-magicians.org/t/eip-8282-builder-execution-requests/28699
- desc: |
  Ethereumプロトコルにおいて、様々なリクエストタイプ（例: ビルダーのオンボーディングや終了、バリデーターの引き出しなど）を処理するための標準化されたインターフェースまたはメカニズム。EIP-7685やEIP-7002/7251などで定義されています。

## Cold-key exit
- ja: コールドキー・イグジット (Cold-key exit)
- related: [Hot key, Execution address]
- auto_added: 2026-06-05
- auto_source_topic_id: 28699
- auto_source_url: https://ethereum-magicians.org/t/eip-8282-builder-execution-requests/28699
- desc: |
  ビルダーやバリデーターがプロトコルから離脱する際に、日常的な操作に使用するホットキーではなく、より安全なコールドキー（またはその制御下にあるアドレス）によって離脱を承認するセキュリティメカニズム。これにより、ホットキーが侵害された場合でも資産の安全性が保たれます。

## Predeploys
- ja: プリデプロイ (Predeploys)
- aliases: [Pre-deployed contracts]
- related: [EIP]
- auto_added: 2026-06-05
- auto_source_topic_id: 28699
- auto_source_url: https://ethereum-magicians.org/t/eip-8282-builder-execution-requests/28699
- desc: |
  Ethereumプロトコルにおいて、特定の固定アドレスに事前にデプロイされているコントラクト。これらは通常、プロトコルレベルの機能を提供し、EIPによって導入されることが多いです。

## Transient Storage
- ja: トランジェントストレージ
- related: [EVM]
- auto_added: 2026-06-05
- auto_source_topic_id: 28691
- auto_source_url: https://ethereum-magicians.org/t/erc-8284-wallet-scoped-token-pull-execution/28691
- desc: |
  EVMにおいて、トランザクションの実行中にのみ存在する一時的なストレージ領域。トランザクション終了時に自動的にクリアされ、永続的な状態変更を伴わない一時的なデータ保存に利用されます。

## Wallet-Scoped Token Pull Execution
- ja: ウォレットスコープのトークンプル実行
- related: [ERC-20, Token Pull Authorization]
- auto_added: 2026-06-05
- auto_source_topic_id: 28691
- auto_source_url: https://ethereum-magicians.org/t/erc-8284-wallet-scoped-token-pull-execution/28691
- desc: |
  ERC-8284で提案される、ウォレットが特定の外部呼び出し中にのみ、指定されたターゲットに対してトークンをプルする権限を一時的に付与するメカニズム。従来の`approve`-then-callパターンに代わるものとして設計されています。

## Token Pull Authorization
- ja: トークンプル承認
- related: [ERC-20, Wallet-Scoped Token Pull Execution, Approve-then-call pattern]
- auto_added: 2026-06-05
- auto_source_topic_id: 28691
- auto_source_url: https://ethereum-magicians.org/t/erc-8284-wallet-scoped-token-pull-execution/28691
- desc: |
  トークンをプル（引き出し）する権限を付与すること。特に、ERC-8284では、従来の`approve`による永続的なアロワンスではなく、特定のトランザクション実行中に限定された一時的な承認メカニズムを指します。

## Proof of Personhood
- ja: 人間性証明 (Proof of Personhood)
- related: [Sybil Resistance, Identity Layer]
- auto_added: 2026-06-05
- auto_source_topic_id: 28689
- auto_source_url: https://ethereum-magicians.org/t/sigil-address-verification-with-passport-good-or-bad-idea/28689
- desc: |
  あるエンティティがユニークな人間であることを証明するメカニズム。Web3プロトコルにおけるSybil攻撃を防ぎ、公平なリソース配分やガバナンスを可能にするために重要です。

## Zero-Knowledge Proof
- ja: ゼロ知識証明
- aliases: [ZKP, ZK proof]
- related: [Rollup, Privacy, Scalability]
- auto_added: 2026-06-05
- auto_source_topic_id: 28689
- auto_source_url: https://ethereum-magicians.org/t/sigil-address-verification-with-passport-good-or-bad-idea/28689
- desc: |
  ある主張が真実であることを、その主張の根拠となる情報（知識）を一切開示することなく証明する暗号技術。Ethereumのスケーラビリティ向上（ZKロールアップなど）やプライバシー保護に不可欠です。

## Per-session proofs
- ja: セッションごとの証明
- related: [Identity Layer, Privacy]
- auto_added: 2026-06-05
- auto_source_topic_id: 28689
- auto_source_url: https://ethereum-magicians.org/t/sigil-address-verification-with-passport-good-or-bad-idea/28689
- desc: |
  ユーザーがプロトコルとやり取りするたびに、そのセッション固有の証明を生成・提出する方式。プライバシー保護に優れるが、ユーザー体験や実装の複雑さが増す可能性があります。

## MACI
- ja: MACI (Minimum Anti-Collusion Infrastructure)
- aliases: [Minimum Anti-Collusion Infrastructure]
- related: [ZK-Proofs, anonymous voting]
- auto_added: 2026-06-06
- auto_source_topic_id: 25077
- auto_source_url: https://ethresear.ch/t/vitalik-buterin-proposes-that-ai-votes-for-us-we-propose-a-cryptographic-space-where-we-vote-and-no-one-is-watching/25077
- desc: |
  ゼロ知識証明と暗号技術を組み合わせ、投票システムにおける共謀や買収を防ぐためのインフラです。投票者の匿名性を保ちつつ、投票結果の集計を検証可能にします。

## VWU
- ja: VWU (Vote Weight Unit)
- aliases: [Vote Weight Unit]
- related: [DAOガバナンス, 投票権]
- auto_added: 2026-06-06
- auto_source_topic_id: 25077
- auto_source_url: https://ethresear.ch/t/vitalik-buterin-proposes-that-ai-votes-for-us-we-propose-a-cryptographic-space-where-we-vote-and-no-one-is-watching/25077
- desc: |
  BeTrueCoreシステムで提案された、投票権の重みを決定する単位です。トークン保有量ではなく、時間の経過とともに検証された倫理的判断の質に基づいて重みが付与されます。

## MPC
- ja: MPC (マルチパーティ計算)
- aliases: [Multi-Party Computation]
- related: [プライバシー保護, ゼロ知識証明]
- auto_added: 2026-06-06
- auto_source_topic_id: 25077
- auto_source_url: https://ethresear.ch/t/vitalik-buterin-proposes-that-ai-votes-for-us-we-propose-a-cryptographic-space-where-we-vote-and-no-one-is-watching/25077
- desc: |
  複数の参加者がそれぞれの秘密入力データを公開することなく、共同で関数を計算する暗号技術です。分散型システムにおけるプライバシー保護とデータ処理に利用されます。

## AI Stewards
- ja: AIスチュワード
- related: [DAOガバナンス, AIエージェント]
- auto_added: 2026-06-06
- auto_source_topic_id: 25077
- auto_source_url: https://ethresear.ch/t/vitalik-buterin-proposes-that-ai-votes-for-us-we-propose-a-cryptographic-space-where-we-vote-and-no-one-is-watching/25077
- desc: |
  Vitalik Buterinが提案した、ユーザーの行動履歴に基づいて訓練され、DAOでの投票を自動化する個人用AIエージェントです。有権者の無関心を解消し、ガバナンスを簡素化することを目的とします。

## Cryptographic Isolation
- ja: 暗号的隔離
- related: [プライバシー保護, 匿名性]
- auto_added: 2026-06-06
- auto_source_topic_id: 25077
- auto_source_url: https://ethresear.ch/t/vitalik-buterin-proposes-that-ai-votes-for-us-we-propose-a-cryptographic-space-where-we-vote-and-no-one-is-watching/25077
- desc: |
  暗号技術を用いて、参加者の意思決定プロセスや中間結果を外部から完全に遮断する状態です。ソーシャルプレッシャーや外部からの操作を防ぎ、個人の真の意図を保護するために設計されます。

## Frame type
- ja: フレームタイプ
- related: [Frame transactions, STARK Aggregation, Quantum-resistant Signature]
- auto_added: 2026-06-06
- auto_source_topic_id: 28723
- auto_source_url: https://ethereum-magicians.org/t/eip-frame-type-for-quantum-resistant-signature-and-stark-aggregation/28723
- desc: |
  Ethereumのトランザクションが特定の依存関係や機能を宣言するための新しいタイプ。量子耐性署名やSTARK集約を効率的に処理するために導入される。

## Quantum-resistant Signature
- ja: 量子耐性署名
- related: [Post-quantum cryptography, STARK Aggregation]
- auto_added: 2026-06-06
- auto_source_topic_id: 28723
- auto_source_url: https://ethereum-magicians.org/t/eip-frame-type-for-quantum-resistant-signature-and-stark-aggregation/28723
- desc: |
  量子コンピュータによる攻撃に対して安全なように設計されたデジタル署名。将来の量子コンピュータの脅威に備え、Ethereumトランザクションのセキュリティを確保するために重要となる。

## STARK Aggregation
- ja: STARK集約
- related: [STARK, Recursive STARK, Zero-Knowledge Proof]
- auto_added: 2026-06-06
- auto_source_topic_id: 28723
- auto_source_url: https://ethereum-magicians.org/t/eip-frame-type-for-quantum-resistant-signature-and-stark-aggregation/28723
- desc: |
  複数のSTARK証明を単一の証明にまとめる技術。これにより、トランザクションのガス効率を高め、ブロックチェーン上での検証コストを削減できる。

## Recursive STARK
- ja: 再帰的STARK
- related: [STARK, STARK Aggregation, Zero-Knowledge Proof]
- auto_added: 2026-06-06
- auto_source_topic_id: 28723
- auto_source_url: https://ethereum-magicians.org/t/eip-frame-type-for-quantum-resistant-signature-and-stark-aggregation/28723
- desc: |
  複数のSTARK証明の有効性を単一のSTARK証明で検証する技術。これにより、大量の証明を効率的に処理し、ブロックチェーンの拡張性とプライバシーを向上させる。

## Counterfactual Transaction
- ja: 反実仮想トランザクション
- related: [Account Abstraction, State Channel]
- auto_added: 2026-06-06
- auto_source_topic_id: 28722
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-101-june-09-2026/28722
- desc: |
  ブロックチェーン上で実際に実行されることなく、その実行可能性に基づいて合意されるトランザクション。主にオフチェーンでのインタラクションを可能にし、必要に応じてオンチェーンで解決されることで、ガス代の節約やスケーラビリティの向上に寄与します。

## Contract Payer Transaction
- ja: コントラクト支払いトランザクション
- related: [Gas Abstraction, Account Abstraction]
- auto_added: 2026-06-06
- auto_source_topic_id: 28722
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-101-june-09-2026/28722
- desc: |
  トランザクションのガス代を、そのトランザクションの送信者ではなく、特定のスマートコントラクトが支払う仕組みのトランザクション。ユーザーが直接ガス代を支払う必要がないため、ユーザーエクスペリエンスの向上や特定のビジネスモデルの実現に役立ちます。

## Shielded Note Teleportation
- ja: シールドノートのテレポート
- related: [Shielded Transaction, Zero-Knowledge Proof, Privacy Coin]
- auto_added: 2026-06-06
- auto_source_topic_id: 28722
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-101-june-09-2026/28722
- desc: |
  プライバシー保護された「シールドノート」（特定のユーザーに属する秘密の資産表現）を、異なるコンテキストやブロックチェーン間で移動させるプロセス。ゼロ知識証明などの技術を用いて、移動中もそのプライバシー特性を維持することを目的とします。

## Agentic Onchain Operations
- ja: エージェントによるオンチェーン操作
- related: [AI Agent, Account Abstraction, Autonomous Agent]
- auto_added: 2026-06-06
- auto_source_topic_id: 28722
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-101-june-09-2026/28722
- desc: |
  自律的なエージェント（AIエージェントなど）が、ブロックチェーン上で直接実行する操作や活動。これらのエージェントは、特定の目的のためにプログラムされ、スマートコントラクトや他のオンチェーンリソースとインタラクトすることで、自動化された機能を提供します。

## Forensic Token
- ja: フォレンジックトークン
- aliases: [Forest]
- related: [Traceability, Compliance, Auditability]
- auto_added: 2026-06-06
- auto_source_topic_id: 28722
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-101-june-09-2026/28722
- desc: |
  監査や調査（フォレンジック分析）を目的として設計された特殊なトークン。通常のトークンよりも詳細な追跡機能や、特定の条件下での情報開示メカニズムを持つことで、規制遵守や不正行為の特定に役立つ可能性があります。

## zkwormholes
- ja: zkワームホール
- related: [EIP-7503, shielded note teleportation]
- auto_added: 2026-06-06
- auto_source_topic_id: 28721
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-shielded-note-teleportation/28721
- desc: |
  EIP-7503で提案された概念で、ゼロ知識証明を利用して、プライバシープロトコル間で資産を公開することなく移動させるメカニズム。本ERCの「Shielded Note Teleportation」の基礎となる。

## burn commitment
- ja: バーンコミットメント
- related: [burn address, shielded note teleportation]
- auto_added: 2026-06-06
- auto_source_topic_id: 28721
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-shielded-note-teleportation/28721
- desc: |
  プライバシープロトコル間でシールドされたノートを移動させる際に、ソースプールでノートが使用不能なアドレスにバインドされたことを証明するためのコミットメント。これにより、資産の二重使用を防ぎつつ、宛先プロトコルでのインポートを可能にする。

## Positive-sum privacy sets
- ja: ポジティブサム・プライバシーセット
- related: [privacy set, shielded note teleportation]
- auto_added: 2026-06-06
- auto_source_topic_id: 28721
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-shielded-note-teleportation/28721
- desc: |
  シールドされたノートをプライバシープロトコル間でテレポートすることで、宛先プールのプライバシーセットを増加させると同時に、ソースプールのプライバシーセットを減少させない特性。これにより、新しいプロトコルが既存の大きなプロトコルの匿名性を継承できる。

## privacy set
- ja: プライバシーセット
- related: [anonymity, shielded note teleportation]
- auto_added: 2026-06-06
- auto_source_topic_id: 28721
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-shielded-note-teleportation/28721
- desc: |
  プライバシープロトコルにおいて、特定のトランザクションやユーザーの匿名性を保証する際に、その中に紛れ込ませることができる可能性のあるユーザーやトランザクションの集合。プライバシーセットが大きいほど匿名性が高まる。

## Association Set Provider
- ja: アソシエーションセットプロバイダー
- aliases: [ASP]
- related: [compliance, illicit funds]
- auto_added: 2026-06-06
- auto_source_topic_id: 28721
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-shielded-note-teleportation/28721
- desc: |
  プライバシープロトコルにおいて、テレポートされたノートが不正な資金に関連していないかをスクリーニングするために使用される可能性のあるサービスプロバイダー。コンプライアンス対策の一環として機能する。

## blind signing
- ja: ブラインド署名
- related: [Clear Signing]
- auto_added: 2026-06-06
- auto_source_topic_id: 28717
- auto_source_url: https://ethereum-magicians.org/t/erc-8283-on-chain-registry-for-erc-7730-clear-signing-descriptors/28717
- desc: |
  ウォレットユーザーがトランザクションの内容を完全に理解せずに署名してしまう行為。スマートコントラクトの複雑性により、意図しない資産の損失につながる重大なセキュリティリスク。

## Clear Signing
- ja: クリア署名
- related: [blind signing, Clear Signing descriptor, ERC-7730]
- auto_added: 2026-06-06
- auto_source_topic_id: 28717
- auto_source_url: https://ethereum-magicians.org/t/erc-8283-on-chain-registry-for-erc-7730-clear-signing-descriptors/28717
- desc: |
  ウォレットがユーザーにトランザクションの意図と影響を明確かつ人間が読める形式で表示し、ユーザーが内容を完全に理解した上で署名できるようにする標準。ブラインド署名の問題を解決するために導入された。

## on-chain registry
- ja: オンチェーンレジストリ
- related: [ERC-8283, Clear Signing descriptor]
- auto_added: 2026-06-06
- auto_source_topic_id: 28717
- auto_source_url: https://ethereum-magicians.org/t/erc-8283-on-chain-registry-for-erc-7730-clear-signing-descriptors/28717
- desc: |
  ERC-7730のクリア署名記述子を許可なく維持・更新できるスマートコントラクトベースのレジストリ。ウォレットが記述子とそのアテステーションをオンチェーンで検索できるようにする。

## transaction envelope
- ja: トランザクションエンベロープ
- related: [ERC-8265, Clear Signing]
- auto_added: 2026-06-06
- auto_source_topic_id: 28717
- auto_source_url: https://ethereum-magicians.org/t/erc-8283-on-chain-registry-for-erc-7730-clear-signing-descriptors/28717
- desc: |
  ウォレット向けのメタデータ（トランザクションシミュレーション結果、アサーション、解決済みENS名など）を署名ハードウェアに到達するまでの解決プロセス中にバンドルするためのフォーマット。ERC-8265で定義される。

## transaction assertions
- ja: トランザクションアサーション
- related: [EIP-7906, Clear Signing]
- auto_added: 2026-06-06
- auto_source_topic_id: 28717
- auto_source_url: https://ethereum-magicians.org/t/erc-8283-on-chain-registry-for-erc-7730-clear-signing-descriptors/28717
- desc: |
  スマートコントラクトが、呼び出しデータによって規定された状態変更をオンチェーンで強制するためのメカニズム。EIP-7906で定義され、クリア署名エコシステムの一部を構成する。

## zkEVM
- ja: zkEVM (ゼロ知識イーサリアム仮想マシン)
- aliases: [Zero-Knowledge Ethereum Virtual Machine]
- related: [Zero-Knowledge Proof, EVM, Rollup]
- auto_added: 2026-06-06
- auto_source_topic_id: 28716
- auto_source_url: https://ethereum-magicians.org/t/l1-zkevm-breakout-05-june-10-2026/28716
- desc: |
  ゼロ知識証明技術を用いて、イーサリアム仮想マシン（EVM）の計算の正当性を証明するシステム。これにより、L2スケーリングソリューション（特にzkRollup）において、オフチェーン計算の検証を効率的かつ安全に行うことが可能になる。

## Layer 1
- ja: レイヤー1
- aliases: [L1]
- related: [Layer 2, Ethereum Mainnet, Blockchain]
- auto_added: 2026-06-06
- auto_source_topic_id: 28716
- auto_source_url: https://ethereum-magicians.org/t/l1-zkevm-breakout-05-june-10-2026/28716
- desc: |
  ブロックチェーンネットワークの基盤となるメインのチェーン。イーサリアムにおいては、トランザクションの最終的な確定とセキュリティを提供するメインネットを指す。L2ソリューションは通常、L1のセキュリティを継承してスケーラビリティを向上させる。

## L1-zkEVM
- ja: L1-zkEVM (レイヤー1 zkEVM)
- aliases: [L1 zkEVM]
- related: [zkEVM, Layer 1, Ethereum Virtual Machine]
- auto_added: 2026-06-06
- auto_source_topic_id: 28716
- auto_source_url: https://ethereum-magicians.org/t/l1-zkevm-breakout-05-june-10-2026/28716
- desc: |
  イーサリアムのレイヤー1上で動作するか、レイヤー1に密接に統合されたゼロ知識証明ベースのEVM実装。これにより、イーサリアムのセキュリティと分散性を維持しつつ、スケーラビリティとトランザクションのファイナリティを向上させることを目指す。

## EVM assembly
- ja: EVMアセンブリ
- aliases: [evm-asm, EVM assembler]
- related: [EVM, bytecode, Solidity]
- auto_added: 2026-06-06
- auto_source_topic_id: 28716
- auto_source_url: https://ethereum-magicians.org/t/l1-zkevm-breakout-05-june-10-2026/28716
- desc: |
  イーサリアム仮想マシン（EVM）の低レベルな命令セットを人間が読み書きしやすい形式で表現したもの。スマートコントラクトのコンパイルターゲットであり、EVMの動作を直接制御するために使用される。

## WOTS-39
- ja: WOTS-39
- related: [Winternitz One-Time Signatures, Lamport chain, ERC-4337, EIP-7702, Post-Quantum]
- auto_added: 2026-06-06
- auto_source_topic_id: 28715
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-erc-4337-wots-39-winternitz-one-time-signature-wallet-for-ethereum/28715
- desc: |
  BitcoinとEthereumの両方で動作する、Winternitz One-Time Signatures (WOTS+)とLamportチェーンを組み合わせたポスト量子署名ウォレットの実装。トランザクションハッシュ(TXID)をアンカーとして利用し、各トランザクションで一意のWOTS+キーを導出することで、キーの再利用問題を解決する。

## Winternitz One-Time Signatures
- ja: ウィンターニッツ・ワンタイム署名 (WOTS+)
- aliases: [WOTS+]
- related: [Hash-based signature scheme, WOTS-39, Lamport chain, Post-Quantum]
- auto_added: 2026-06-06
- auto_source_topic_id: 28715
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-erc-4337-wots-39-winternitz-one-time-signature-wallet-for-ethereum/28715
- desc: |
  ハッシュ関数のみに基づいて構築されたワンタイム署名スキーム。秘密鍵はランダムな値のセットであり、公開鍵はそれらの値をW回ハッシュチェーン化したもの。一度しか安全に署名できないため、キーの再利用がセキュリティを損なう。

## Lamport chain
- ja: ランポートチェーン
- related: [Lamport signature, WOTS-39, Post-Quantum]
- auto_added: 2026-06-06
- auto_source_topic_id: 28715
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-erc-4337-wots-39-winternitz-one-time-signature-wallet-for-ethereum/28715
- desc: |
  マスターシークレットから導出されたハッシュ値の長いシーケンス。ウォレットのセットアップ時に最終値（チェーンチップ）のみをオンチェーンに公開し、新しいキーのアップロードを承認する際に、その前の値を順次公開することで所有権を証明する。各スロットは一度消費されると再利用できない。

## validateUserOp
- ja: validateUserOp (関数)
- related: [ERC-4337, Smart contract wallet, UserOperation]
- auto_added: 2026-06-06
- auto_source_topic_id: 28715
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-erc-4337-wots-39-winternitz-one-time-signature-wallet-for-ethereum/28715
- desc: |
  ERC-4337スマートコントラクトウォレットの主要な関数。ユーザーオペレーションの署名を検証し、関連するロジック（例：WOTS+署名の検証、Lamportチェーンスロットの消費）を実行する。これにより、アカウントのカスタム検証ロジックを実装できる。

## EIP-7702
- ja: EIP-7702
- related: [EOA, Account abstraction, ERC-4337]
- auto_added: 2026-06-06
- auto_source_topic_id: 28715
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-erc-4337-wots-39-winternitz-one-time-signature-wallet-for-ethereum/28715
- desc: |
  既存のEOA（Externally Owned Account）が、トランザクションの期間中、または永続的に、その検証ロジックをスマートコントラクト実装に委任できるようにするEthereum Improvement Proposal。これにより、既存のユーザーが資金を移動せずに、ポスト量子安全性などの新しい検証メカニズムにアップグレードできる。

## Ethereum Transparency Layer
- ja: イーサリアム透明性レイヤー (ETL)
- aliases: [ETL]
- related: [Deterministic Verifier Runtime, Replay-Stable Architecture]
- auto_added: 2026-06-08
- auto_source_topic_id: 25116
- auto_source_url: https://ethresear.ch/t/ethereum-governance-verification-system/25116
- desc: |
  Ethereumガバナンス活動を決定論的な検証基盤に変換するために設計された、多層アーキテクチャ。ガバナンスの可視性だけでなく、再現可能な検証を可能にすることを目指します。

## Deterministic Verifier Runtime
- ja: 決定論的検証ランタイム
- related: [Ethereum Transparency Layer, Replay Certification Layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 25116
- auto_source_url: https://ethresear.ch/t/ethereum-governance-verification-system/25116
- desc: |
  Ethereum Transparency Layer (ETL) のセマンティクスを運用し、リプレイ安定性のあるガバナンス検証インフラを構築する実行環境。ガバナンス実行の連続性を決定論的に検証することに特化しています。

## Replay-Stable Architecture
- ja: リプレイ安定性アーキテクチャ
- related: [Deterministic Verifier Runtime, Ethereum Transparency Layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 25116
- auto_source_url: https://ethresear.ch/t/ethereum-governance-verification-system/25116
- desc: |
  ガバナンス履歴の決定論的な再構築、権限の連続性の理解、および観察された挙動が宣言されたガバナンス構造と一貫しているかの検証を可能にするアーキテクチャ。異なる環境間でのリプレイ同等な検証を保証します。

## ETNL Semantic Layer
- ja: ETNLセマンティックレイヤー (実行トレース正規化レイヤー)
- aliases: [Execution Trace Normalization Layer]
- related: [Ethereum Transparency Layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 25116
- auto_source_url: https://ethresear.ch/t/ethereum-governance-verification-system/25116
- desc: |
  Ethereum Transparency Layer (ETL) の構成要素の一つで、ガバナンス実行の証拠を正規化されたセマンティック表現に変換するレイヤー。決定論的検証が始まる前にセマンティックな曖昧さを排除する役割を持ちます。

## Proof-of-Operation Layer
- ja: オペレーション証明レイヤー
- related: [Ethereum Transparency Layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 25116
- auto_source_url: https://ethresear.ch/t/ethereum-governance-verification-system/25116
- desc: |
  Ethereum Transparency Layer (ETL) の構成要素の一つで、ガバナンス実行トレース、実行連続性記録、委任されたオペレーションの証拠など、規範的な実行証拠を確立するレイヤー。ガバナンス実行を規範的なリプレイ可能な運用証拠に変換することを目的とします。

## Cooperative capitalism
- ja: 協調的資本主義
- related: [Mechanism design, Risk layer, Value layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 25109
- auto_source_url: https://ethresear.ch/t/cooperative-capitalism-is-the-last-coherent-economic-path-crypto-has-left/25109
- desc: |
  協力がメカニズム設計によって強制され、社会的規範や法的構造、ガバナンス投票に依存しない経済システム。リスク層をパーミッションレスに相互化し、価値層で競争することを特徴とする。

## Retroactive security
- ja: 事後的なセキュリティ
- related: [Taint propagation]
- auto_added: 2026-06-08
- auto_source_topic_id: 25109
- auto_source_url: https://ethresear.ch/t/cooperative-capitalism-is-the-last-coherent-economic-path-crypto-has-left/25109
- desc: |
  攻撃が成功した後で、その攻撃を不採算にするセキュリティアプローチ。悪意のあるアクターが特定された場合、トランザクショングラフを通じて汚染が伝播し、正直なカウンターパーティとの価値の流れから切り離される。

## Mutualized risk pools
- ja: 相互化されたリスクプール
- related: [Cooperative capitalism, Risk layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 25109
- auto_source_url: https://ethresear.ch/t/cooperative-capitalism-is-the-last-coherent-economic-path-crypto-has-left/25109
- desc: |
  保険がパーミッションレスであり、資産を保有する誰もが自動的に保険に加入する仕組み。コミュニティが自ら保険をかけ、アンダーライターはリスクに対してプレミアムを獲得し、損失を負担する。

## Layer separation enforcement
- ja: レイヤー分離の強制
- related: [Cooperative capitalism, Risk layer, Value layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 25109
- auto_source_url: https://ethresear.ch/t/cooperative-capitalism-is-the-last-coherent-economic-path-crypto-has-left/25109
- desc: |
  競争的な価値層と協力的なリスク層を意図的に分離し、互いに汚染し合わないようにするメカニズム設計の原則。競争層の収益が協力層の安定性を資金供給する。

## Identity-splitting attacks
- ja: アイデンティティ分割攻撃
- related: [Shapley value distribution]
- auto_added: 2026-06-08
- auto_source_topic_id: 25109
- auto_source_url: https://ethresear.ch/t/cooperative-capitalism-is-the-last-coherent-economic-path-crypto-has-left/25109
- desc: |
  Shapley分布において、攻撃者が自身のアイデンティティを分割することで報酬を操作しようとする攻撃。この種の攻撃に対する正式な証明が必要とされている。

## Execution Receipt
- ja: 実行レシート
- related: [AI Agent, On-chain Anchor, Session Root]
- auto_added: 2026-06-08
- auto_source_topic_id: 28737
- auto_source_url: https://ethereum-magicians.org/t/execution-receipts-for-ai-agents-off-chain-evidence-on-chain-roots-and-verifiable-session-proofs/28737
- desc: |
  AIエージェントが実行したアクションの検証可能な記録。エージェントの出力や行動の信頼性を確保するため、オフチェーンの証拠から計算された決定論的なハッシュ/ルートをオンチェーンにアンカーする。

## Receipt Layer
- ja: レシートレイヤー
- related: [Execution Receipt, AI Agent]
- auto_added: 2026-06-08
- auto_source_topic_id: 28737
- auto_source_url: https://ethereum-magicians.org/t/execution-receipts-for-ai-agents-off-chain-evidence-on-chain-roots-and-verifiable-session-proofs/28737
- desc: |
  AIエージェントの実行結果を検証可能な記録として提供するためのシステム層。エージェントの行動に対する信頼性と透明性を高めることを目的とする。

## On-chain Anchor
- ja: オンチェーンアンカー
- related: [Merkle Tree, Execution Receipt]
- auto_added: 2026-06-08
- auto_source_topic_id: 28737
- auto_source_url: https://ethereum-magicians.org/t/execution-receipts-for-ai-agents-off-chain-evidence-on-chain-roots-and-verifiable-session-proofs/28737
- desc: |
  オフチェーンで生成されたデータのハッシュまたはルートを、検証のためにブロックチェーン上に記録する仕組み。これにより、オフチェーンデータの完全性と検証可能性が保証される。

## Session Root
- ja: セッションルート
- aliases: [Workflow Root]
- related: [Execution Receipt, Merkle Tree, On-chain Anchor]
- auto_added: 2026-06-08
- auto_source_topic_id: 28737
- auto_source_url: https://ethereum-magicians.org/t/execution-receipts-for-ai-agents-off-chain-evidence-on-chain-roots-and-verifiable-session-proofs/28737
- desc: |
  AIエージェントの単一セッションまたはワークフロー内で実行された複数のアクションのレシートハッシュをまとめたMerkleツリーのルート。これにより、セッション全体の行動がコンパクトにオンチェーンにコミットされる。

## Consensus Layer
- ja: コンセンサス層
- aliases: [CL]
- related: [Execution Layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 28681
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-82-june-8-2026/28681
- desc: |
  Ethereumの2つの主要な層のうちの1つで、ブロックのファイナリティ、バリデータの管理、およびネットワークのセキュリティを担当します。Proof-of-Stakeコンセンサスアルゴリズムを実行します。

## State Root
- ja: ステートルート
- related: [Merkle Patricia Trie, Block Header]
- auto_added: 2026-06-08
- auto_source_topic_id: 28681
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-82-june-8-2026/28681
- desc: |
  特定のブロックにおけるEthereumブロックチェーンの全状態（アカウント残高、コントラクトストレージなど）を暗号学的に表現するハッシュ値です。ブロックヘッダーに含まれ、状態の整合性を検証するために使用されます。

## Simple Serialize
- ja: シンプルシリアライズ
- aliases: [SSZ]
- related: [RLP]
- auto_added: 2026-06-08
- auto_source_topic_id: 28681
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-82-june-8-2026/28681
- desc: |
  Ethereumのコンセンサス層で広く使用されている、効率的で決定論的なシリアライズ（直列化）方式です。主に、ネットワークメッセージや状態オブジェクトなどのデータ構造をバイト列に変換するために用いられます。

## Engine API
- ja: エンジンAPI
- related: [Execution Layer, Consensus Layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 28681
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-82-june-8-2026/28681
- desc: |
  EthereumのExecution LayerクライアントとConsensus Layerクライアント間の通信を可能にするインターフェースです。ブロックの構築、トランザクションの実行、状態の同期など、両層間の協調動作に不可欠な役割を果たします。

## RWA Disclosure Interfaces
- ja: RWA開示インターフェース
- aliases: [ERC RWA Disclosure Interfaces]
- related: [IERCRwaDisclosureResolver, IERCRwaAttestation, IERCRwaDocuments]
- auto_added: 2026-06-08
- auto_source_topic_id: 28679
- auto_source_url: https://ethereum-magicians.org/t/erc-proposal-rwa-disclosure-interfaces/28679
- desc: |
  実世界資産（RWA）に関する情報をオンチェーンで標準的に開示するためのインターフェース群。準備金報告、NAV明細、監査報告、裏付け状況、法的文書などのオフチェーン情報を機械可読な形式で提供する。

## Disclosure Plane
- ja: 開示プレーン (開示層)
- aliases: [Disclosure Layer]
- related: [RWA Disclosure Interfaces, Control Plane, Identity Layer]
- auto_added: 2026-06-08
- auto_source_topic_id: 28679
- auto_source_url: https://ethereum-magicians.org/t/erc-proposal-rwa-disclosure-interfaces/28679
- desc: |
  実世界資産（RWA）の開示情報を標準化し、オンチェーンプロトコルやウォレットが利用できるようにするための概念的な層。RWAの転送制御や本人確認とは異なる情報開示に特化している。

## Asset Key
- ja: アセットキー
- aliases: [assetKey]
- related: [ERC-20, ERC-721, ERC-1155, ERC-6909]
- auto_added: 2026-06-08
- auto_source_topic_id: 28679
- auto_source_url: https://ethereum-magicians.org/t/erc-proposal-rwa-disclosure-interfaces/28679
- desc: |
  RWA開示インターフェースにおいて、開示が適用される資産または資産シリーズを一意に識別するためのバイト列。単一資産トークン、マルチアセットトークン、または複数のトークン契約をカバーする開示契約に対応する。

## RwaAttestation
- ja: RWAアテステーション
- related: [RWA Disclosure Interfaces, RwaBackingStatus, RwaDocument]
- auto_added: 2026-06-08
- auto_source_topic_id: 28679
- auto_source_url: https://ethereum-magicians.org/t/erc-proposal-rwa-disclosure-interfaces/28679
- desc: |
  実世界資産（RWA）に関する最新の機械可読な声明（アテステーション）を表現する構造体。誰が、いつ、何について証明したか、有効期限、関連データハッシュ、URIなどのメタデータを含む。

## Disclosure Contract
- ja: 開示契約
- related: [RWA Disclosure Interfaces, Token Contract]
- auto_added: 2026-06-08
- auto_source_topic_id: 28679
- auto_source_url: https://ethereum-magicians.org/t/erc-proposal-rwa-disclosure-interfaces/28679
- desc: |
  RWA開示インターフェースを実装し、実世界資産（RWA）に関する開示情報を提供するスマートコントラクト。トークン契約自体に実装される場合と、別途独立した契約としてデプロイされる場合がある。

## Function-scoped delegation
- ja: 関数スコープの委任
- related: [Permission Registry, asset-scoped, action-scoped]
- auto_added: 2026-06-08
- auto_source_topic_id: 28670
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-permission-registry-function-scoped-delegation-for-agents-without-custody/28670
- desc: |
  スマートコントラクトの特定の関数に対してのみ、実行権限を委任すること。ERC-20の承認が資産全体に及ぶのに対し、この提案では個々の関数レベルでの詳細な権限管理を可能にする。

## Asset-scoped
- ja: 資産スコープ
- related: [function-scoped delegation, action-scoped, ERC-20 approvals]
- auto_added: 2026-06-08
- auto_source_topic_id: 28670
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-permission-registry-function-scoped-delegation-for-agents-without-custody/28670
- desc: |
  承認や権限が特定の資産全体に適用される範囲を指す。例えば、ERC-20の`approve`は、指定されたトークン（資産）の全量に対する移転権限を委任する。

## Action-scoped
- ja: アクションスコープ
- related: [function-scoped delegation, asset-scoped]
- auto_added: 2026-06-08
- auto_source_topic_id: 28670
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-permission-registry-function-scoped-delegation-for-agents-without-custody/28670
- desc: |
  承認や権限が特定の操作やアクション（スマートコントラクトの関数呼び出しなど）に限定される範囲を指す。資産全体ではなく、実行可能な具体的な行動に焦点を当てる。

## Full-target approval
- ja: フルターゲット承認
- related: [Permission Registry, selector bundles]
- auto_added: 2026-06-08
- auto_source_topic_id: 28670
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-permission-registry-function-scoped-delegation-for-agents-without-custody/28670
- desc: |
  提案されているPermission Registryにおいて、オペレーターが特定のターゲットコントラクトの全ての関数に対して承認を得る形式。有効期限のみを指定するコンパクトなデータ形式で表現される。

## Selector bundles
- ja: セレクターバンドル
- related: [full-target approval, function-scoped delegation]
- auto_added: 2026-06-08
- auto_source_topic_id: 28670
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-permission-registry-function-scoped-delegation-for-agents-without-custody/28670
- desc: |
  提案されているPermission Registryにおいて、特定のオペレーターに委任される、ソートされた複数の関数セレクターの集合。これにより、個々の関数レベルでの詳細な権限管理が可能になる。

## Merkle-Patricia Trie
- ja: マークルパトリシアトライ (MPT)
- aliases: [MPT]
- related: [State Root, Account Trie, Storage Trie]
- auto_added: 2026-06-12
- auto_source_topic_id: 25119
- auto_source_url: https://ethresear.ch/t/hot-cold-storage-separation-in-practice/25119
- desc: |
  Ethereumのステート、トランザクション、レシートを効率的かつ安全に保存・検証するために使用されるデータ構造。各ブロックのステートルートはこのトライのルートハッシュによって認証される。

## RLP
- ja: RLP (Recursive Length Prefix)
- aliases: [Recursive Length Prefix]
- related: [Serialization]
- auto_added: 2026-06-12
- auto_source_topic_id: 25119
- auto_source_url: https://ethresear.ch/t/hot-cold-storage-separation-in-practice/25119
- desc: |
  Ethereumでデータ構造（オブジェクト、リスト、文字列など）をバイト列にシリアライズするためのエンコーディング方式。シンプルで効率的なデータ表現を可能にする。

## Hot-Cold Storage Separation
- ja: ホット・コールドストレージ分離
- aliases: [Hot/Cold Storage Separation]
- related: [Hot State, Cold State, EIP-8188, Consensus-visible timestamp]
- auto_added: 2026-06-12
- auto_source_topic_id: 25119
- auto_source_url: https://ethresear.ch/t/hot-cold-storage-separation-in-practice/25119
- desc: |
  Ethereumノードのストレージを、頻繁にアクセスされる「ホット」な状態と、あまりアクセスされない「コールド」な状態に物理的に分離する手法。これにより、ストレージコストの削減とパフォーマンスの最適化を目指す。

## Consensus-visible timestamp
- ja: コンセンサス可視タイムスタンプ
- related: [EIP-8188, Hot-Cold Storage Separation]
- auto_added: 2026-06-12
- auto_source_topic_id: 25119
- auto_source_url: https://ethresear.ch/t/hot-cold-storage-separation-in-practice/25119
- desc: |
  EIP-8188によって導入される、各アカウントとストレージスロットが最後に変更された時刻を記録するタイムスタンプ。コンセンサス層で可視であり、ホット・コールドストレージ分離の判断基準として利用される。

## Cold subtree
- ja: コールドサブツリー
- related: [Merkle-Patricia Trie, Hot-Cold Storage Separation]
- auto_added: 2026-06-12
- auto_source_topic_id: 25119
- auto_source_url: https://ethresear.ch/t/hot-cold-storage-separation-in-practice/25119
- desc: |
  Merkle-Patricia Trieにおいて、その配下のすべてのリーフが長期間書き込みがされていない（非アクティブな）状態であると判断されたサブツリー。ホット・コールドストレージ分離の際に、メインデータベースから切り離され、より安価なストレージに移動される対象となる。

## State Tiering by Periods
- ja: 期間別ステート階層化
- related: [EIP-8295, EIP-8188, Active state, Inactive state, state expiry]
- auto_added: 2026-06-12
- auto_source_topic_id: 28763
- auto_source_url: https://ethereum-magicians.org/t/eip-8295-state-tiering-by-periods/28763
- desc: |
  EIP-8295で提案された、ステートの最終書き込み時期に基づいてステートを「アクティブ」と「非アクティブ」の階層に分類するメカニズムです。非アクティブなステートへの書き込みには追加のガス料金が課されます。

## write-age signal
- ja: 書き込み経過時間シグナル
- related: [EIP-8188, State Tiering by Periods, last_written_block]
- auto_added: 2026-06-12
- auto_source_topic_id: 28763
- auto_source_url: https://ethereum-magicians.org/t/eip-8295-state-tiering-by-periods/28763
- desc: |
  EIP-8188によって記録される、ステートが最後に書き込まれてからの経過時間を示す情報です。EIP-8295ではこのシグナルに基づいてステートの階層が決定されます。

## Active state
- ja: アクティブステート
- related: [Inactive state, State Tiering by Periods, period]
- auto_added: 2026-06-12
- auto_source_topic_id: 28763
- auto_source_url: https://ethereum-magicians.org/t/eip-8295-state-tiering-by-periods/28763
- desc: |
  EIP-8295において、定義された期間内に書き込みが行われたと判断されるステートです。このステートへの書き込みは通常のガス料金で処理されます。

## Inactive state
- ja: 非アクティブステート
- related: [Active state, State Tiering by Periods, period, INACTIVE_ACCOUNT_WRITE_SURCHARGE, INACTIVE_STORAGE_WRITE_SURCHARGE]
- auto_added: 2026-06-12
- auto_source_topic_id: 28763
- auto_source_url: https://ethereum-magicians.org/t/eip-8295-state-tiering-by-periods/28763
- desc: |
  EIP-8295において、定義された期間内に書き込みが行われなかったと判断されるステートです。このステートへの書き込みには追加のガス料金が課されます。

## state expiry
- ja: ステート有効期限
- related: [State Tiering by Periods, state bloat]
- auto_added: 2026-06-12
- auto_source_topic_id: 28763
- auto_source_url: https://ethereum-magicians.org/t/eip-8295-state-tiering-by-periods/28763
- desc: |
  Ethereumのステートサイズ増大問題に対処するため、一定期間アクセスされていないステートをプロトコルから削除またはアーカイブするメカニズムです。EIP-8295は、ステート有効期限とは異なり、ステートを削除せず、非アクティブなステートへの書き込みコストを増加させることで圧力をかけます。

## SPHINCS-
- ja: SPHINCS-（SPHINCSマイナス）
- aliases: [SPHINCS minus]
- related: [SPHINCS+, Post-Quantum Signature Verification, Hash-based signatures, EVM]
- auto_added: 2026-06-13
- auto_source_topic_id: 25165
- auto_source_url: https://ethresear.ch/t/sphincs-minus-efficient-stateless-post-quantum-signature-verification-on-the-evm/25165
- desc: |
  EVM向けに最適化されたSPHINCS+の派生形であり、ステートレスな耐量子署名検証を効率的に行うことを目的としている。標準のハッシュ関数をKECCAK256に置き換えることで、プリコンパイルやプロトコル変更なしにオンチェーンでの検証コストを最小化する。

## Hypertree
- ja: ハイパーツリー
- related: [SPHINCS+, FORS, XMSS trees, WOTS+]
- auto_added: 2026-06-13
- auto_source_topic_id: 25165
- auto_source_url: https://ethresear.ch/t/sphincs-minus-efficient-stateless-post-quantum-signature-verification-on-the-evm/25165
- desc: |
  SPHINCS+のようなハッシュベース署名スキームで用いられる、複数のツリーを階層的に組み合わせたデータ構造。FORSインスタンスを葉とし、その上にXMSSツリーの層が積み重ねられることで、多数のワンタイム公開鍵を単一のルートに圧縮する。

## FORS
- ja: FORS（フォレスト・オブ・ランダム・サブセット）
- aliases: [Forest of Random Subsets]
- related: [SPHINCS+, Hypertree, WOTS+]
- auto_added: 2026-06-13
- auto_source_topic_id: 25165
- auto_source_url: https://ethresear.ch/t/sphincs-minus-efficient-stateless-post-quantum-signature-verification-on-the-evm/25165
- desc: |
  SPHINCS+における「数回署名」スキームの構成要素。k個の独立したバイナリツリーで構成され、メッセージダイジェストに基づいて各ツリーから1つの葉とその認証パスを公開することで署名を行う。

## leanSPHINCS
- ja: leanSPHINCS（リーンSPHINCS）
- related: [SPHINCS-, ZK-friendly hash, zkEVM, Aggregation circuit]
- auto_added: 2026-06-13
- auto_source_topic_id: 25165
- auto_source_url: https://ethresear.ch/t/sphincs-minus-efficient-stateless-post-quantum-signature-verification-on-the-evm/25165
- desc: |
  SPHINCS-の将来的なバリアントで、基盤となるハッシュ関数がZKフレンドリーになるように設計されている。zkEVMの制約に適合し、プロトコルレベルのアグリゲーションと組み合わせることで、検証コストを大幅に削減することを目指す。

## Decaying vote weight
- ja: 減衰する投票ウェイト
- related: [stale validators, liveness]
- auto_added: 2026-06-13
- auto_source_topic_id: 25164
- auto_source_url: https://ethresear.ch/t/three-fixes-three-new-attacks-decaying-vote-weight-in-a-weighted-consensus/25164
- desc: |
  参加状況を反映させるため、活動していないバリデータの投票ウェイトを時間経過とともに減少させるメカニズム。これにより、バリデータのライブネスを奨励する。

## Absolute quorum floor
- ja: 絶対クォーラムフロア
- aliases: [quorum floor, floor]
- related: [total base weight, effective present weight, Eclipse attack]
- auto_added: 2026-06-13
- auto_source_topic_id: 25164
- auto_source_url: https://ethresear.ch/t/three-fixes-three-new-attacks-decaying-vote-weight-in-a-weighted-consensus/25164
- desc: |
  コンセンサスにおけるファイナリティの分母が、現在の有効ウェイトとベースウェイトの固定割合である絶対的な最小値のうち、大きい方を取るように設定されるメカニズム。これにより、エクリプス攻撃による分母の縮小を防ぐ。

## Eclipse attack
- ja: エクリプス攻撃
- aliases: [eclipse]
- related: [censoring heartbeats, finalization bar, Absolute quorum floor]
- auto_added: 2026-06-13
- auto_source_topic_id: 25164
- auto_source_url: https://ethresear.ch/t/three-fixes-three-new-attacks-decaying-vote-weight-in-a-weighted-consensus/25164
- desc: |
  攻撃者が正直なノードをネットワークから隔離し、そのノードがネットワークの大部分と通信できないようにする攻撃。これにより、攻撃者は少数派のウェイトでファイナリティを達成できる可能性がある。

## Contribution score
- ja: 貢献スコア
- aliases: [earned contribution score]
- related: [weighted consensus, staked capital, proof of work]
- auto_added: 2026-06-13
- auto_source_topic_id: 25164
- auto_source_url: https://ethresear.ch/t/three-fixes-three-new-attacks-decaying-vote-weight-in-a-weighted-consensus/25164
- desc: |
  複数のリソースでバリデータを重み付けするコンセンサスシステムにおいて、バリデータが獲得した貢献度を数値化したスコア。投票ウェイトの構成要素の一つとなる。

## Finalization bar
- ja: ファイナリティバー
- aliases: [finalization threshold]
- related: [two thirds supermajority, total base weight, effective present weight]
- auto_added: 2026-06-13
- auto_source_topic_id: 25164
- auto_source_url: https://ethresear.ch/t/three-fixes-three-new-attacks-decaying-vote-weight-in-a-weighted-consensus/25164
- desc: |
  ブロックがファイナライズされるために必要な、支持ウェイトの最小しきい値。通常、総ウェイトの過半数（例：3分の2）として設定される。

## Precondition
- ja: 前提条件
- related: [Ordering Discretion, Parameter Discretion, Mandatory Intermediation, Allocation Asymmetry]
- auto_added: 2026-06-13
- auto_source_topic_id: 25160
- auto_source_url: https://ethresear.ch/t/closing-the-first-precondition-batch-auctions-remove-the-ordering-surface-they-do-not-relocate-it/25160
- desc: |
  抽出可能な価値を生み出す構造的な事実を指します。MEV/GEVの文脈で、価値抽出の根本原因となる要素を意味し、これを閉じることで抽出を根本的に防ぐことを目指します。

## Ordering discretion
- ja: 順序付け裁量
- related: [Precondition, Sequencing Privilege, Ordering Extraction, MEV]
- auto_added: 2026-06-13
- auto_source_topic_id: 25160
- auto_source_url: https://ethresear.ch/t/closing-the-first-precondition-batch-auctions-remove-the-ordering-surface-they-do-not-relocate-it/25160
- desc: |
  保留中の操作が適用される順序を決定する権限を持つ当事者が存在することです。これはMEVの主要な前提条件の一つであり、トランザクションの順序付けや清算の順序付けによる価値抽出の根源となります。

## Parameter discretion
- ja: パラメータ裁量
- related: [Precondition, Governance Extraction]
- auto_added: 2026-06-13
- auto_source_topic_id: 25160
- auto_source_url: https://ethresear.ch/t/closing-the-first-precondition-batch-auctions-remove-the-ordering-surface-they-do-not-relocate-it/25160
- desc: |
  特権的な投票や管理者キーによってプロトコルのパラメータを移動できる当事者が存在することです。これはガバナンス抽出の前提条件となり、プロトコル設定の変更を通じて価値が抽出される可能性を生みます。

## Commit-reveal batch auction
- ja: コミット・リビール型バッチオークション
- related: [Batch Auction, Uniform Clearing Price, Ordering Discretion]
- auto_added: 2026-06-13
- auto_source_topic_id: 25160
- auto_source_url: https://ethresear.ch/t/closing-the-first-precondition-batch-auctions-remove-the-ordering-surface-they-do-not-relocate-it/25160
- desc: |
  固定された時間枠内の操作を収集し、順序付けを行わないオークションメカニズムです。コミットフェーズで注文のハッシュと秘密を提出し、リビールフェーズで開示します。これにより、順序付けの裁量を排除し、MEVを軽減することを目指します。

## Uniform clearing price
- ja: 均一清算価格
- related: [Commit-reveal batch auction, Batch Auction]
- auto_added: 2026-06-13
- auto_source_topic_id: 25160
- auto_source_url: https://ethresear.ch/t/closing-the-first-precondition-batch-auctions-remove-the-ordering-surface-they-do-not-relocate-it/25160
- desc: |
  バッチオークションにおいて、バッチ内のすべての取引が単一の同じ価格で決済されるメカニズムです。これにより、注文の順序による価格差がなくなり、MEVの一種であるスプレッド抽出を防ぎます。

## Verification Primitive
- ja: 検証プリミティブ
- related: [Replay Equivalence, Deterministic Reconstruction, Governance Reconstruction]
- auto_added: 2026-06-13
- auto_source_topic_id: 25149
- auto_source_url: https://ethresear.ch/t/governance-reconstruction-as-a-verification-primitive/25149
- desc: |
  より高次の検証手順を構築するための基礎となる操作。分散型システムにおいて、ガバナンス再構築が観測可能な証拠からガバナンス結論を導き出す再現可能なメカニズムを提供する場合、検証プリミティブとして機能する。

## Replay Equivalence
- ja: リプレイ同等性
- related: [Verification Primitive, Deterministic Reconstruction]
- auto_added: 2026-06-13
- auto_source_topic_id: 25149
- auto_source_url: https://ethresear.ch/t/governance-reconstruction-as-a-verification-primitive/25149
- desc: |
  独立したオブザーバーが同じ公開された証拠と依存関係を保持する再構築プロセスを適用した場合に、同等のガバナンス結論に到達できることを確立する検証の要件。これにより、検証結果の再現性が保証され、オブザーバー依存性が低減される。

## Observability Gap
- ja: 可視性ギャップ
- related: [Event Limitations, Authority Visibility Gap, Governance Reconstruction Problem]
- auto_added: 2026-06-13
- auto_source_topic_id: 25149
- auto_source_url: https://ethresear.ch/t/governance-reconstruction-as-a-verification-primitive/25149
- desc: |
  分散型システムの実行が公開されているにもかかわらず、その広範な行動プロセスや意味を理解するには追加の再構築が必要となる、直接的な可視性と解釈の間の隔たり。オブザーバーが大量の実行データにアクセスできても、意味のある結果を生成するために活動がどのように結合するかを判断できない課題を指す。

## Authority Visibility Gap
- ja: 権限可視性ギャップ
- related: [Observability Gap, Governance Reconstruction Problem]
- auto_added: 2026-06-13
- auto_source_topic_id: 25149
- auto_source_url: https://ethresear.ch/t/governance-reconstruction-as-a-verification-primitive/25149
- desc: |
  分散型システムにおいて、ガバナンス上の結論が権限の行使、委任、制約、または分散の理解に依存する一方で、基盤となる権限関係が個々の実行アーティファクトを通じて直接的に可視化されないという課題。これにより、観測可能な活動からガバナンス結果がどのように生じるかを判断するには再構築が必要となる。

## Governance Reconstruction Problem
- ja: ガバナンス再構築問題
- related: [Observability Gap, Authority Visibility Gap, Reconstruction Architecture]
- auto_added: 2026-06-13
- auto_source_topic_id: 25149
- auto_source_url: https://ethresear.ch/t/governance-reconstruction-as-a-verification-primitive/25149
- desc: |
  公開された分散型システムにおいて、ガバナンス上の結論を、観測可能な証拠へのトレーサビリティを保持し、独立したオブザーバー間で再現可能な結果を生み出す決定論的な再構築プロセスを通じて導き出せるかという課題。この問題は、ガバナンス評価が直接的な観察を超えた要件を持つことから生じる。

## trustless builder-proposer payments
- ja: トラストレスなビルダー・プロポーザー間支払い
- related: [ePBS, builder, proposer]
- auto_added: 2026-06-13
- auto_source_topic_id: 25125
- auto_source_url: https://ethresear.ch/t/trustless-payments-and-relays/25125
- desc: |
  ePBSによってプロトコル内に導入される、ビルダーからプロポーザーへの信頼不要な支払いメカニズム。ビルダーのステーク残高から差し引かれ、プロポーザーの引き出しアドレスに支払われることで、支払いの強制力が確保される。

## Payload-Timeliness Committee
- ja: ペイロード適時性委員会
- aliases: [PTC]
- related: [ePBS, payload]
- auto_added: 2026-06-13
- auto_source_topic_id: 25125
- auto_source_url: https://ethresear.ch/t/trustless-payments-and-relays/25125
- desc: |
  ePBSにおいて、ビルダーがネットワークに公開・配信したペイロードが特定の期限内に確認された場合にのみ、それがカノニカルとなることを検証する委員会。ペイロードの適時性を保証する役割を担う。

## pipelining
- ja: パイプライニング
- related: [ePBS, EIP-7732]
- auto_added: 2026-06-13
- auto_source_topic_id: 25125
- auto_source_url: https://ethresear.ch/t/trustless-payments-and-relays/25125
- desc: |
  EIP-7732によって導入される主要機能の一つ。ブロック構築プロセスにおける効率化や並列処理を可能にする概念で、ePBSの文脈で議論される。

## first-price block auction
- ja: ファーストプライス・ブロックオークション
- related: [sealed-bid auction, second-price auction, MEV-boost]
- auto_added: 2026-06-13
- auto_source_topic_id: 25125
- auto_source_url: https://ethresear.ch/t/trustless-payments-and-relays/25125
- desc: |
  最も高い入札額を提示したビルダーがブロックを構築する権利を得て、その入札額をプロポーザーに支払う形式のオークション。ePBSのプロトコル内チャネルでは、この形式がデフォルトとなる。

## sealed-bid auction
- ja: 封印入札オークション
- aliases: [sealed-bid format]
- related: [first-price block auction, open-bidding auction]
- auto_added: 2026-06-13
- auto_source_topic_id: 25125
- auto_source_url: https://ethresear.ch/t/trustless-payments-and-relays/25125
- desc: |
  入札者が他の入札者の額を知ることなく、秘密裏に入札額を提出するオークション形式。ePBSのプロトコル内チャネルでは、ビルダーがプロポーザーに直接入札額を送るため、この形式がデフォルトとなる傾向がある。

## MEV opportunity attribution problem
- ja: MEV機会帰属問題
- related: [MEV, arbitrage opportunity]
- auto_added: 2026-06-13
- auto_source_topic_id: 25124
- auto_source_url: https://ethresear.ch/t/the-origins-of-mev-systematic-attribution-of-arbitrage-opportunity-creation-at-scale/25124
- desc: |
  実行されたMEV（特に裁定取引）がどの先行トランザクションによって可能になったかを特定し、その利益を帰属させる問題。MEVの「創造」側に焦点を当てる。

## atomic arbitrage transaction
- ja: アトミック裁定取引
- aliases: [atomic arbitrage]
- related: [MEV, arbitrage]
- auto_added: 2026-06-13
- auto_source_topic_id: 25124
- auto_source_url: https://ethresear.ch/t/the-origins-of-mev-systematic-attribution-of-arbitrage-opportunity-creation-at-scale/25124
- desc: |
  複数の取引（スワップなど）を単一のトランザクション内で実行し、価格の不均衡を利用して利益を得る裁定取引。ブロックチェーンの原子性により、全取引が成功するか、全て失敗するかのいずれかとなる。

## single-source hypothesis
- ja: 単一ソース仮説
- related: [MEV opportunity attribution problem]
- auto_added: 2026-06-13
- auto_source_topic_id: 25124
- auto_source_url: https://ethresear.ch/t/the-origins-of-mev-systematic-attribution-of-arbitrage-opportunity-creation-at-scale/25124
- desc: |
  競争の激しいMEV市場において、裁定取引機会の大部分（96.7%）が単一の先行トランザクションに起因するという仮説。機会発生時に即座に価値が抽出されることを示唆する。

## counterfactual replay
- ja: 反実仮想リプレイ
- related: [simulation-based attribution, EVM determinism]
- auto_added: 2026-06-13
- auto_source_topic_id: 25124
- auto_source_url: https://ethresear.ch/t/the-origins-of-mev-systematic-attribution-of-arbitrage-opportunity-creation-at-scale/25124
- desc: |
  EVMの決定論を利用し、特定のトランザクションが実行されなかった場合のブロックの状態を再現することで、そのトランザクションの因果的影響を正確に測定する手法。MEV帰属のシミュレーションベースの手法で用いられる。

## concentrated liquidity mechanisms
- ja: 集中流動性メカニズム
- aliases: [concentrated liquidity AMMs]
- related: [AMM, Uniswap V3]
- auto_added: 2026-06-13
- auto_source_topic_id: 25124
- auto_source_url: https://ethresear.ch/t/the-origins-of-mev-systematic-attribution-of-arbitrage-opportunity-creation-at-scale/25124
- desc: |
  Uniswap V3などで採用されている、特定の価格帯に流動性を集中させるAMMの仕組み。資本効率が高い一方で、価格の不均衡が生じやすく、裁定取引機会を頻繁に生み出す要因となる。

## SETCODEFROM
- ja: SETCODEFROM (EVM命令)
- related: [EVM instruction, EIP-8298, Contract bytecode reuse, EOA migration]
- auto_added: 2026-06-13
- auto_source_topic_id: 28779
- auto_source_url: https://ethereum-magicians.org/t/eip-8298-setcodefrom-code-reuse-instruction/28779
- desc: |
  現在のアカウントが既存のデプロイ済みコントラクトのコードハッシュを採用できるようにするEVM命令です。これにより、コードの再利用が可能になり、デプロイコストの削減やEOAの移行に利用されます。

## Contract bytecode reuse
- ja: コントラクトバイトコードの再利用
- related: [SETCODEFROM, deployment economics, code-deposit gas]
- auto_added: 2026-06-13
- auto_source_topic_id: 28779
- auto_source_url: https://ethereum-magicians.org/t/eip-8298-setcodefrom-code-reuse-instruction/28779
- desc: |
  既にデプロイされているコントラクトのバイトコードを別のアカウントが再利用する概念です。これにより、重複するコードのデプロイコストを削減し、ブロックチェーンの状態成長を抑制する効果が期待されます。

## state growth
- ja: 状態成長
- related: [state expiry, state preservation, deployment economics]
- auto_added: 2026-06-13
- auto_source_topic_id: 28779
- auto_source_url: https://ethereum-magicians.org/t/eip-8298-setcodefrom-code-reuse-instruction/28779
- desc: |
  ブロックチェーンのストレージに保存されるデータの総量が増加していく現象です。コントラクトのデプロイやトランザクションの実行によって状態が更新・追加されることで発生し、ノードの運用コストやスケーラビリティに影響を与えます。

## code-deposit gas
- ja: コードデポジットガス
- related: [deployment economics, Contract bytecode reuse, gas]
- auto_added: 2026-06-13
- auto_source_topic_id: 28779
- auto_source_url: https://ethereum-magicians.org/t/eip-8298-setcodefrom-code-reuse-instruction/28779
- desc: |
  コントラクトのバイトコードをブロックチェーンにデプロイする際に発生するガス料金です。このコストは、デプロイされるコードのサイズに比例し、ブロックチェーンの状態成長に影響を与えます。

## consensus state
- ja: コンセンサス状態
- related: [consensus layer, state root]
- auto_added: 2026-06-13
- auto_source_topic_id: 28779
- auto_source_url: https://ethereum-magicians.org/t/eip-8298-setcodefrom-code-reuse-instruction/28779
- desc: |
  ブロックチェーンネットワークの参加者間で合意された、特定の時点におけるブロックチェーンの全体の状態です。これには、アカウント残高、コントラクトコード、ストレージなどが含まれ、トランザクションの検証とブロックの構築の基礎となります。

## Aggregator
- ja: アグリゲーター
- aliases: [PQ Attestation Aggregator]
- related: [PQ Ethereum, BLS signatures, hash-based signatures, succinct proofs, validator attestations, block production]
- auto_added: 2026-06-13
- auto_source_topic_id: 28778
- auto_source_url: https://ethereum-magicians.org/t/eip-8292-pq-attestation-aggregators/28778
- desc: |
  Post-Quantum Ethereumにおいて、BLS署名がより大きな耐量子ハッシュベース署名に置き換えられる際に、検証コストの高い多数のバリデータアッテステーションを簡潔な証明で検証し、ブロック生成からこの高負荷な作業を分離する役割を担う高スペックノード。

## PQ Ethereum
- ja: 耐量子イーサリアム (PQ Ethereum)
- aliases: [Post-Quantum Ethereum]
- related: [Post-Quantum, BLS signatures, hash-based signatures]
- auto_added: 2026-06-13
- auto_source_topic_id: 28778
- auto_source_url: https://ethereum-magicians.org/t/eip-8292-pq-attestation-aggregators/28778
- desc: |
  BLS署名が耐量子ハッシュベース署名に置き換えられた、将来のイーサリアムプロトコルを指す。これにより、量子コンピュータによる攻撃からネットワークのセキュリティを保護することを目指す。

## L* hard fork
- ja: L* ハードフォーク
- related: [hard fork, PQ Ethereum, Aggregator]
- auto_added: 2026-06-13
- auto_source_topic_id: 28778
- auto_source_url: https://ethereum-magicians.org/t/eip-8292-pq-attestation-aggregators/28778
- desc: |
  PQ Attestation Aggregatorsの導入を含む、将来のイーサリアムのハードフォークの仮称。このハードフォークで、耐量子ハッシュベース署名への移行と、アグリゲーターの役割が導入される予定。

## succinct proofs
- ja: 簡潔な証明
- related: [zero-knowledge proof, ZKP, attestation aggregation]
- auto_added: 2026-06-13
- auto_source_topic_id: 28778
- auto_source_url: https://ethereum-magicians.org/t/eip-8292-pq-attestation-aggregators/28778
- desc: |
  検証にかかる計算量が証明の複雑さや入力データ量に比べて非常に小さい暗号学的証明。Ethereumでは、特にロールアップやアッテステーションの集約など、スケーラビリティと効率性の向上に利用される。

## Partitioned Binary Tree
- ja: パーティション化されたバイナリツリー
- related: [hexary Patricia tries, binary state tree, zone identifier]
- auto_added: 2026-06-13
- auto_source_topic_id: 28776
- auto_source_url: https://ethereum-magicians.org/t/eip-8297-partitioned-binary-tree/28776
- desc: |
  EIP-8297で提案されている、既存のヘキサリパトリシアトライに代わる新しいステートツリー構造。アカウントとストレージのトライを単一のツリーに統合し、キーの上位ビットでゾーンに分割することで、状態のカテゴリ（アカウントヘッダー、コントラクトコード、ストレージ）を識別する。

## hexary Patricia tries
- ja: ヘキサリパトリシアトライ
- related: [Partitioned Binary Tree, Merkle Patricia Trie]
- auto_added: 2026-06-13
- auto_source_topic_id: 28776
- auto_source_url: https://ethereum-magicians.org/t/eip-8297-partitioned-binary-tree/28776
- desc: |
  Ethereumの現在のステートツリー構造で用いられているデータ構造。16進数（hexary）のキーに基づいてノードが分岐するパトリシアトライの一種で、EIP-8297で提案されるPartitioned Binary Treeに置き換えられることが意図されている。

## binary state tree
- ja: バイナリステートツリー
- related: [Partitioned Binary Tree, hexary Patricia tries]
- auto_added: 2026-06-13
- auto_source_topic_id: 28776
- auto_source_url: https://ethereum-magicians.org/t/eip-8297-partitioned-binary-tree/28776
- desc: |
  Ethereumの状態を表現するために使用される、キーがバイナリ（2進数）で分岐するツリー構造。EIP-8297で提案されるPartitioned Binary Treeは、このバイナリステートツリーの一種である。

## zone identifier
- ja: ゾーン識別子
- related: [Partitioned Binary Tree]
- auto_added: 2026-06-13
- auto_source_topic_id: 28776
- auto_source_url: https://ethereum-magicians.org/t/eip-8297-partitioned-binary-tree/28776
- desc: |
  Partitioned Binary Treeにおいて、キーの上位ビットによって状態のカテゴリ（アカウントヘッダー、コントラクトコード、ストレージなど）を識別するために使用される値。これにより、ツリー内のデータの局所性が向上する。

## account headers
- ja: アカウントヘッダー
- related: [Partitioned Binary Tree, contract code, storage]
- auto_added: 2026-06-13
- auto_source_topic_id: 28776
- auto_source_url: https://ethereum-magicians.org/t/eip-8297-partitioned-binary-tree/28776
- desc: |
  Partitioned Binary Treeにおいて、アカウントに関する主要な情報（例: ノンス、残高、ストレージルート、コードハッシュなど）を保持するデータ構造。ツリー内の特定のゾーンに格納される状態カテゴリの一つ。

## Ethereum JSON-RPC Specification
- ja: Ethereum JSON-RPC仕様
- related: [JSON-RPC, Execution APIs]
- auto_added: 2026-06-13
- auto_source_topic_id: 28775
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-28-june-15-2026-15-00-utc/28775
- desc: |
  Ethereumクライアントが外部アプリケーションと通信するための標準的なインターフェースを定義する仕様。ブロックチェーンの状態照会やトランザクション送信などに用いられる。

## Execution APIs
- ja: 実行API (Execution APIs)
- related: [Ethereum JSON-RPC Specification, Execution Layer]
- auto_added: 2026-06-13
- auto_source_topic_id: 28775
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-28-june-15-2026-15-00-utc/28775
- desc: |
  Ethereumの実行層（Execution Layer）とやり取りするためのAPI群。主にJSON-RPCプロトコルに基づいており、クライアントがブロックの構築、トランザクションの処理、状態の取得などを行うために使用される。

## eth_baseFee
- ja: eth_baseFee
- related: [Base Fee, EIP-1559]
- auto_added: 2026-06-13
- auto_source_topic_id: 28775
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-28-june-15-2026-15-00-utc/28775
- desc: |
  EthereumのJSON-RPCメソッドの一つで、EIP-1559で導入された現在のベースフィー（基本手数料）を取得するために使用される。トランザクションのガス価格計算に不可欠な情報を提供する。

## depositContractAddress
- ja: デポジットコントラクトアドレス (Deposit Contract Address)
- related: [Deposit Contract, Staking]
- auto_added: 2026-06-13
- auto_source_topic_id: 28775
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-28-june-15-2026-15-00-utc/28775
- desc: |
  Ethereum 2.0（コンセンサス層）へのETHのステーキングに使用される、特定のスマートコントラクトのアドレス。バリデーターがETHをロックし、ステーキングプロセスを開始するためにこのコントラクトとやり取りする。

## txpool namespace
- ja: txpoolネームスペース (txpool namespace)
- related: [Transaction Pool, Mempool, JSON-RPC]
- auto_added: 2026-06-13
- auto_source_topic_id: 28775
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-28-june-15-2026-15-00-utc/28775
- desc: |
  Ethereum JSON-RPC仕様における、トランザクションプール（mempool）に関連するメソッド群をまとめたネームスペース。保留中のトランザクションの情報を照会したり、トランザクションのステータスを監視したりするために使用される。

## Fixed-Cutoff State Tiering
- ja: 固定カットオフ型ステート階層化
- related: [State Expiry, CUTOFF_BLOCK, Inactive state]
- auto_added: 2026-06-13
- auto_source_topic_id: 28772
- auto_source_url: https://ethereum-magicians.org/t/eip-8296-fixed-cutoff-state-tiering/28772
- desc: |
  長期間変更されていないステートへの書き込みに課金することで、ステートをアクティブと非アクティブに分類し、管理する提案。非アクティブなステートはトライに残り、削除や復活のメカニズムは不要となる。

## CUTOFF_BLOCK
- ja: カットオフブロック
- related: [Fixed-Cutoff State Tiering, last_written_block]
- auto_added: 2026-06-13
- auto_source_topic_id: 28772
- auto_source_url: https://ethereum-magicians.org/t/eip-8296-fixed-cutoff-state-tiering/28772
- desc: |
  固定カットオフ型ステート階層化において、ステートのアクティブ/非アクティブ状態を区別するための基準となるブロック番号。このブロック以前に最後に書き込まれたステートは非アクティブとみなされる。

## last_written_block
- ja: 最終書き込みブロック
- related: [CUTOFF_BLOCK, EIP-8188]
- auto_added: 2026-06-13
- auto_source_topic_id: 28772
- auto_source_url: https://ethereum-magicians.org/t/eip-8296-fixed-cutoff-state-tiering/28772
- desc: |
  EIP-8188で定義される、アカウントまたはストレージスロットが最後に書き込まれたブロック番号を示す属性。ステートの活動状態を判断するために使用される。

## eviction mechanism
- ja: 削除メカニズム
- related: [State Expiry, resurrection mechanism]
- auto_added: 2026-06-13
- auto_source_topic_id: 28772
- auto_source_url: https://ethereum-magicians.org/t/eip-8296-fixed-cutoff-state-tiering/28772
- desc: |
  ブロックチェーンのステート管理において、長期間アクセスされていない、または非アクティブとみなされるステートを削除またはアーカイブするための仕組み。ステートの肥大化を防ぐ目的で検討される。

## resurrection mechanism
- ja: 復活メカニズム
- related: [State Expiry, eviction mechanism]
- auto_added: 2026-06-13
- auto_source_topic_id: 28772
- auto_source_url: https://ethereum-magicians.org/t/eip-8296-fixed-cutoff-state-tiering/28772
- desc: |
  ブロックチェーンのステート管理において、削除またはアーカイブされた非アクティブなステートを、必要に応じて再びアクティブなステートとして利用可能にするための仕組み。

## Stealth Name Resolution
- ja: ステルス名解決
- related: [stealth meta-address, ERC-5564, ERC-6538, ENSIP-10]
- auto_added: 2026-06-14
- auto_source_topic_id: 28787
- auto_source_url: https://ethereum-magicians.org/t/draft-proposal-stealth-name-resolution-stealth-meta-address-names-across-asynchronous-chains/28787
- desc: |
  ステルスメタアドレスを人間が読める名前に解決するためのレイヤーを定義する提案。特に非EVM環境でのクロスチェーン名前解決を目的とし、既存のENSIP-10ワイルドカードリゾルバーと連携する。

## stealth meta-address
- ja: ステルスメタアドレス
- related: [Stealth address, ERC-5564, ERC-6538]
- auto_added: 2026-06-14
- auto_source_topic_id: 28787
- auto_source_url: https://ethereum-magicians.org/t/draft-proposal-stealth-name-resolution-stealth-meta-address-names-across-asynchronous-chains/28787
- desc: |
  複数のチェーンやトランザクションで再利用可能な、単一の公開鍵から派生するステルスアドレス。プライバシーを維持しつつ、ユーザーが簡単に識別できる単一の識別子を提供する。

## ERC-6538
- ja: ERC-6538
- related: [stealth meta-address, ERC-5564]
- auto_added: 2026-06-14
- auto_source_topic_id: 28787
- auto_source_url: https://ethereum-magicians.org/t/draft-proposal-stealth-name-resolution-stealth-meta-address-names-across-asynchronous-chains/28787
- desc: |
  ステルスメタアドレスを登録し、その公開鍵をオンチェーンで管理するためのEthereum標準。これにより、ユーザーは単一の識別子で複数のステルスアドレスを生成・管理できる。

## ERC-5564
- ja: ERC-5564
- related: [stealth meta-address, ERC-6538]
- auto_added: 2026-06-14
- auto_source_topic_id: 28787
- auto_source_url: https://ethereum-magicians.org/t/draft-proposal-stealth-name-resolution-stealth-meta-address-names-across-asynchronous-chains/28787
- desc: |
  ステルスメタアドレスへの支払いを可能にするためのEthereum標準。これにより、受信者のプライバシーを保護しつつ、ユーザーが簡単に資金を送金できる。

## mirror payload
- ja: ミラーペイロード
- related: [canonical-chain-wins model, cross-chain name resolution]
- auto_added: 2026-06-14
- auto_source_topic_id: 28787
- auto_source_url: https://ethereum-magicians.org/t/draft-proposal-stealth-name-resolution-stealth-meta-address-names-across-asynchronous-chains/28787
- desc: |
  非EVMチェーンがEthereum RPCエンドポイントを照会することなく、読み取り専用の名前レコードを維持できるように設計された、トランスポートに依存しないデータ形式。ブリッジを介して送信され、クロスチェーンの名前解決を可能にする。

## Agentic Commerce
- ja: エージェント型商取引 (Agentic Commerce)
- related: [AI Agent]
- auto_added: 2026-06-14
- auto_source_topic_id: 28785
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-agent-execution/28785
- desc: |
  AIエージェントが自律的に参加し、商品やサービスの交換、契約の締結、支払いなどを実行する商取引の形態。ERC-8183などの標準によって実現される。

## AgentTask
- ja: エージェントタスク
- related: [IAgentCaller, IAgentHandler]
- auto_added: 2026-06-14
- auto_source_topic_id: 28785
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-agent-execution/28785
- desc: |
  スマートコントラクトがAIエージェントに実行を依頼するタスクの定義を構造化したもの。タスクID、プロンプトハッシュ、モデルID、ハンドラー、検証者、期限などのフィールドを含む。

## IAgentCaller
- ja: IAgentCaller (インターフェース)
- related: [AgentTask, IAgentHandler]
- auto_added: 2026-06-14
- auto_source_topic_id: 28785
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-agent-execution/28785
- desc: |
  スマートコントラクトがAIエージェントを呼び出し、タスクをディスパッチするための標準インターフェース。`callAgent`関数を通じてタスクの実行をトリガーする。

## IAgentHandler
- ja: IAgentHandler (インターフェース)
- related: [AgentTask, IAgentCaller, Optimistic Handler]
- auto_added: 2026-06-14
- auto_source_topic_id: 28785
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-agent-execution/28785
- desc: |
  AIエージェントがタスクの結果を返信し、関連する証明を提出するための標準インターフェース。`onAgentReply`と`onAgentProve`の2つの主要なコールバック関数を定義する。

## Optimistic Handler
- ja: オプティミスティックハンドラー
- related: [IAgentHandler]
- auto_added: 2026-06-14
- auto_source_topic_id: 28785
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-agent-execution/28785
- desc: |
  AIエージェントからの返信（結果）を即座に処理し、その後に証明の提出を非同期的に待つ設計パターンを採用したハンドラー。これにより、応答の迅速性と最終的な検証を両立させる。

## IERC8060Reservable
- ja: IERC8060Reservable
- related: [ERC-8060, Reservation accounting]
- auto_added: 2026-06-14
- auto_source_topic_id: 28780
- auto_source_url: https://ethereum-magicians.org/t/discussion-ierc8060reservable-a-minimal-reservation-accounting-extension-for-erc-8060/28780
- desc: |
  ERC-8060に値を持つNFTのための、予約会計を可能にする最小限のオプション拡張インターフェース。NFTの所有権を移転したり資金を移動させたりすることなく、その埋め込まれた価値の一部を一時的にロックするワークフローをサポートします。

## Reservation accounting
- ja: 予約会計
- related: [IERC8060Reservable, Locked value, Available value]
- auto_added: 2026-06-14
- auto_source_topic_id: 28780
- auto_source_url: https://ethereum-magicians.org/t/discussion-ierc8060reservable-a-minimal-reservation-accounting-extension-for-erc-8060/28780
- desc: |
  NFTなどのオンチェーン資産の埋め込まれた価値の一部を、所有権の移転なしに一時的にロックする仕組みに関する会計処理。決済ロジックとは独立して、予約された価値が引き出されたり二重使用されたりするのを防ぐことを目的とします。

## Token-bound reservations
- ja: トークンに紐づく予約
- related: [IERC8060Reservable, Token bound account]
- auto_added: 2026-06-14
- auto_source_topic_id: 28780
- auto_source_url: https://ethereum-magicians.org/t/discussion-ierc8060reservable-a-minimal-reservation-accounting-extension-for-erc-8060/28780
- desc: |
  NFTなどのトークンIDに直接紐付けられた価値の予約。トークンが転送されると、その予約もトークンと共に移動する特性を持ちます。これにより、トークンが持つ価値の一部を一時的にロックし、特定の目的のために確保することが可能になります。

## Locked value
- ja: ロックされた価値
- related: [Available value, Reservation accounting, IERC8060Reservable]
- auto_added: 2026-06-14
- auto_source_topic_id: 28780
- auto_source_url: https://ethereum-magicians.org/t/discussion-ierc8060reservable-a-minimal-reservation-accounting-extension-for-erc-8060/28780
- desc: |
  NFTなどのオンチェーン資産において、特定の目的のために一時的に予約され、引き出しや使用が制限されている価値の量。IERC8060Reservableでは、この値はトークンIDに紐付けられ、トークンと共に移動します。

## Available value
- ja: 利用可能な価値
- related: [Locked value, Reservation accounting, IERC8060Reservable]
- auto_added: 2026-06-14
- auto_source_topic_id: 28780
- auto_source_url: https://ethereum-magicians.org/t/discussion-ierc8060reservable-a-minimal-reservation-accounting-extension-for-erc-8060/28780
- desc: |
  NFTなどのオンチェーン資産において、現在予約されておらず、自由に引き出しや使用が可能な価値の量。総価値からロックされた価値を差し引いたものとして計算されます。

## Payer Services
- ja: ペイヤーサービス
- related: [ERC-8168, ERC-8130]
- auto_added: 2026-06-14
- auto_source_topic_id: 28762
- auto_source_url: https://ethereum-magicians.org/t/erc-8168-payer-services-for-erc-8130/28762
- desc: |
  ERC-8168によって定義されるサービスで、ERC-8130チェーン上で利用されます。トランザクションのガス代などを第三者が支払う機能を提供し、ユーザーエクスペリエンスの向上を目指します。

## All Core Devs - Testing
- ja: 全コア開発者会議 - テスト (ACDT)
- aliases: [ACDT]
- related: [All Core Devs, devnet]
- auto_added: 2026-06-14
- auto_source_topic_id: 28759
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-83-june-15-2026/28759
- desc: |
  Ethereumプロトコルのコア開発者が、プロトコルの変更やアップグレードのテスト状況について議論する定期的な会議です。主に開発ネット（devnet）でのテスト結果や課題が共有されます。

## forkcast
- ja: フォークキャスト
- related: [All Core Devs, ACDT]
- auto_added: 2026-06-14
- auto_source_topic_id: 28759
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-83-june-15-2026/28759
- desc: |
  Ethereumのコア開発者会議（All Core Devs Calls）の議事録や要約を提供するウェブプラットフォームです。会議の内容を追跡し、コミュニティに情報共有する役割を果たすために利用されます。

## Security Semantics
- ja: セキュリティセマンティクス
- related: [Role Tier Derivation Rules, Grantor Authorization Pattern, Category-Action Registry]
- auto_added: 2026-06-14
- auto_source_topic_id: 28757
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-semantics-standard/28757
- desc: |
  スマートコントラクトのロール名から、そのロールが持つセキュリティ上の意味や影響を導出する概念。権限の階層、認証関係、職務分掌制約などを明確にするために用いられる。

## Role Tier Derivation Rules
- ja: ロールティア導出ルール
- related: [Authorization tier, Security Semantics]
- auto_added: 2026-06-14
- auto_source_topic_id: 28757
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-semantics-standard/28757
- desc: |
  スマートコントラクトのロール名から、そのロールの権限階層（ティア）を決定論的に導出するための規則。これにより、ロールのリスクレベルを自動的に評価し、セキュリティ監査の優先順位付けを可能にする。

## Grantor Authorization Pattern
- ja: グラントール認証パターン
- related: [Security Semantics, Grant role]
- auto_added: 2026-06-14
- auto_source_topic_id: 28757
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-semantics-standard/28757
- desc: |
  ロール名に認証関係を直接エンコードすることで、どのロールが他のロールの権限付与を管理するかを明確にするパターン。これにより、認証ツリーの可読性が向上し、監査が容易になる。

## Category-Action Registry
- ja: カテゴリ-アクションレジストリ
- related: [Security Semantics, action lexical classification]
- auto_added: 2026-06-14
- auto_source_topic_id: 28757
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-semantics-standard/28757
- desc: |
  スマートコントラクトのロールにおけるカテゴリとアクションの組み合わせが、既知の安全なパターンに属するかどうかを定義・検証するためのレジストリ。これにより、異常なロールの組み合わせを自動的に識別できる。

## action lexical classification
- ja: アクション語彙分類
- related: [atomic role, scope role, grant role, Security Semantics]
- auto_added: 2026-06-14
- auto_source_topic_id: 28757
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-semantics-standard/28757
- desc: |
  スマートコントラクトのロール名におけるアクション部分を、その意味論的な役割（例：atomic, scope, grant）に基づいて分類すること。これにより、異なるリスクレベルや権限付与の性質を持つアクションを区別できる。

## Contract Role Naming Pattern
- ja: コントラクトロール命名パターン
- aliases: [role.{category}.{action}]
- related: [Core Role Set, Role Hash Derivation]
- auto_added: 2026-06-14
- auto_source_topic_id: 28756
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-naming-standard/28756
- desc: |
  スマートコントラクトにおける特権ロールの命名規則を標準化するための階層型パターン。`role.{カテゴリ}.{アクション}`の形式で、ロールの機能ドメインと操作を明確に示し、一貫した命名とハッシュによる発見可能性を可能にする。

## Core Role Set
- ja: コアロールセット
- aliases: [Universal Roles, Functionality-Conditional Roles]
- related: [Contract Role Naming Pattern, Role Confusion Attack, Semantic Drift Attack]
- auto_added: 2026-06-14
- auto_source_topic_id: 28756
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-naming-standard/28756
- desc: |
  ERC-XXXXで定義される、プロトコル間で頻繁に登場し、誤用が資金損失やガバナンス侵害に直結しうる特権ロールの固定された集合。普遍的なロールと機能条件付きロールに分類される。

## Role Confusion Attack
- ja: ロール混同攻撃
- related: [Semantic Drift Attack, Core Role Set]
- auto_added: 2026-06-14
- auto_source_topic_id: 28756
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-naming-standard/28756
- desc: |
  スマートコントラクトにおいて、プロトコル間で同名のロールが異なる権限を持つことによって発生するセキュリティ上の脆弱性。監査ツールがロールの権限を名前だけで区別できないため、誤ったセキュリティ評価につながる可能性がある。

## Semantic Drift Attack
- ja: 意味ドリフト攻撃
- related: [Role Confusion Attack, Core Role Set]
- auto_added: 2026-06-14
- auto_source_topic_id: 28756
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-naming-standard/28756
- desc: |
  スマートコントラクトにおいて、ロール名がその実際の操作と異なる意味を持つことで、監査者の仮定を悪用し、誤ったセキュリティ認識を生じさせる攻撃。例えば、「BURNER」ロールが実際にはミント操作を行う場合など。

## Adoption Levels
- ja: 導入レベル
- aliases: [Progressive Adoption]
- related: [On-chain Query Interface, Contract Role Semantics Standard]
- auto_added: 2026-06-14
- auto_source_topic_id: 28756
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-role-naming-standard/28756
- desc: |
  ERC-XXXXで定義される、スマートコントラクトがロール命名標準を段階的に導入するための構造化されたアプローチ。レベル1（命名規則のみ）、レベル2（オンチェーンクエリインターフェース）、レベル3（オンチェーンセマンティック導出インターフェース）がある。

## Invariant-First Reserve Receipt Token
- ja: インバリアントファースト準備金受領トークン
- aliases: [IFR, IFR-pETH]
- related: [ERC-20, reserve-backed token, solvency as a transaction-validity condition]
- auto_added: 2026-06-14
- auto_source_topic_id: 28753
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-invariant-first-reserve-receipt-token-ifr-peth/28753
- desc: |
  準備金に裏付けられたトークンのためのERC-20互換の標準であり、ソルベンシー（支払能力）を外部の準備金証明レポートではなく、トランザクションの有効性条件として強制します。これにより、すべての状態遷移で特定の会計不変条件が維持されることを保証し、オンチェーンでの支払能力の検証を可能にします。

## solvency as a transaction-validity condition
- ja: トランザクション有効性条件としてのソルベンシー
- related: [Invariant-First Reserve Receipt Token, accounting invariant, proof-of-reserves]
- auto_added: 2026-06-14
- auto_source_topic_id: 28753
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-invariant-first-reserve-receipt-token-ifr-peth/28753
- desc: |
  トークンの支払能力（ソルベンシー）を、外部レポートではなく、ブロックチェーン上のトランザクションが有効であるための必須条件として強制するメカニズムです。これにより、各状態遷移後にソルベンシーが維持されることがオンチェーンで保証され、サイレントな不履行の蓄積を防ぎます。

## accounting invariant
- ja: 会計不変条件
- related: [Invariant-First Reserve Receipt Token, solvency as a transaction-validity condition, state tuple]
- auto_added: 2026-06-14
- auto_source_topic_id: 28753
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-invariant-first-reserve-receipt-token-ifr-peth/28753
- desc: |
  システムの整合性を維持するために、すべての状態遷移後に必ず満たされなければならない数学的な条件です。IFR標準では、T + F == R および address(this).balance >= R の2つの条件がこれに該当し、準備金トークンの支払能力を保証します。

## state tuple
- ja: 状態タプル
- related: [Invariant-First Reserve Receipt Token, accounting invariant]
- auto_added: 2026-06-14
- auto_source_topic_id: 28753
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-invariant-first-reserve-receipt-token-ifr-peth/28753
- desc: |
  特定のシステムの状態を定義するために使用される、関連する変数の集合です。IFR標準では、準備金(R)、未償還トークン供給量(T)、プロトコル手数料(F)の3つの変数で構成され、これらの変数が会計不変条件の基礎となります。

## reserve-backed token
- ja: 準備金裏付けトークン
- related: [Invariant-First Reserve Receipt Token, ETH wrapper]
- auto_added: 2026-06-14
- auto_source_topic_id: 28753
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-invariant-first-reserve-receipt-token-ifr-peth/28753
- desc: |
  実際の資産（準備金）によって価値が裏付けられているトークンです。その価値は、裏付けとなる準備金の量と質に依存し、DeFiプロトコルにおいて担保やステーブルコインとして利用されます。

## Hegotá
- ja: ヘゴタ (Hegotá)
- auto_added: 2026-06-14
- auto_source_topic_id: 28751
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-execution-acde-239-june-18-2026/28751
- desc: |
  Ethereumの次期アップグレードのコードネームの一つ。プロトコルの改善や新機能の導入を目的とした開発フェーズを指します。

## Multisig
- ja: マルチシグ（マルチシグネチャ）
- aliases: [Multi-signature]
- related: [Smart contract wallet, Account abstraction, MPC]
- auto_added: 2026-06-15
- auto_source_topic_id: 28749
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-transaction-signature-10/28749
- desc: |
  複数の署名者がトランザクションを承認する必要がある仕組み。通常、スマートコントラクトによって実装され、資金のセキュリティを高めるために使用される。特に、共同管理やセキュリティ強化の目的で利用される。

## Smart Contract Emergency States
- ja: スマートコントラクト緊急状態
- related: [IEmergencyState, EmergencyStateChanged]
- auto_added: 2026-06-15
- auto_source_topic_id: 28748
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-smart-contract-emergency-states/28748
- desc: |
  スマートコントラクトが異常な状態にあることを示すための標準化された状態。このERCは、プロトコル間で相互運用可能な検出を可能にするための、これらの状態を観測するための標準インターフェースを定義します。

## IEmergencyState
- ja: IEmergencyState（緊急状態インターフェース）
- related: [Smart Contract Emergency States, EmergencyStateChanged]
- auto_added: 2026-06-15
- auto_source_topic_id: 28748
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-smart-contract-emergency-states/28748
- desc: |
  スマートコントラクトの緊急状態を観測するための標準インターフェース。現在の緊急状態と、その状態が最後に更新されたタイムスタンプを提供します。

## EmergencyStateChanged
- ja: EmergencyStateChanged（緊急状態変更イベント）
- related: [IEmergencyState, Smart Contract Emergency States]
- auto_added: 2026-06-15
- auto_source_topic_id: 28748
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-smart-contract-emergency-states/28748
- desc: |
  スマートコントラクトの緊急状態が新しい値に設定されたときに発行されるイベント。状態変更をトリガーしたアドレス、変更前の状態、変更後の状態が含まれます。

## State transition function
- ja: 状態遷移関数
- related: [Smart Contract Emergency States]
- auto_added: 2026-06-15
- auto_source_topic_id: 28748
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-smart-contract-emergency-states/28748
- desc: |
  スマートコントラクトの状態を変更する機能を指します。このERCでは、緊急状態の観測のみを標準化し、状態遷移関数とその承認パターンはプロトコル固有の実装に委ねられています。

## Observation layer
- ja: 観測レイヤー
- related: [IEmergencyState, State transition function]
- auto_added: 2026-06-15
- auto_source_topic_id: 28748
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-smart-contract-emergency-states/28748
- desc: |
  システムにおいて、状態の読み取りや監視に特化した部分。このERCは、スマートコントラクトの緊急状態を「観測」するためのインターフェースを定義しており、状態を「変更」するアクションレイヤーとは区別されます。

## VRF
- ja: 検証可能乱数関数 (VRF)
- aliases: [Verifiable Random Function]
- related: [RANDAO, Post-Quantum VRF]
- auto_added: 2026-06-15
- auto_source_topic_id: 28743
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-vrf-for-ethereum-ethresear-ch-cross-post/28743
- desc: |
  暗号学的な乱数生成関数で、その出力が特定の入力と秘密鍵から正しく生成されたことを公開鍵で検証できる。ブロックチェーンのコンセンサスプロトコルでランダム性を確保するために利用される。

## RANDAO
- ja: RANDAO
- related: [randao_reveal, VRF]
- auto_added: 2026-06-15
- auto_source_topic_id: 28743
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-vrf-for-ethereum-ethresear-ch-cross-post/28743
- desc: |
  Ethereumのコンセンサス層で使用される、検証可能な乱数生成メカニズム。バリデータからのコミットメントと公開を通じて、予測不可能な乱数を生成し、ブロック提案者の選出などに利用される。

## BeaconBlockBody
- ja: ビーコンブロックボディ
- related: [Beacon Chain]
- auto_added: 2026-06-15
- auto_source_topic_id: 28743
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-vrf-for-ethereum-ethresear-ch-cross-post/28743
- desc: |
  Ethereumのビーコンチェーンにおけるブロックの主要な構成要素。トランザクション、アテステーション、RANDAOの公開値など、ブロックのペイロードに関する情報が含まれる。

## BLS keys
- ja: BLS鍵
- related: [BLS signature]
- auto_added: 2026-06-15
- auto_source_topic_id: 28743
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-vrf-for-ethereum-ethresear-ch-cross-post/28743
- desc: |
  Boneh-Lynn-Shacham (BLS) 署名スキームに基づく公開鍵と秘密鍵のペア。Ethereumのコンセンサス層では、バリデータがブロックの署名やアテステーションに利用する。

## WHIR proof
- ja: WHIR証明
- related: [Post-Quantum VRF]
- auto_added: 2026-06-15
- auto_source_topic_id: 28743
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-vrf-for-ethereum-ethresear-ch-cross-post/28743
- desc: |
  投稿で提案されている、ハッシュベースのVRFの証明に用いられる特定の種類の暗号証明。量子耐性を持つVRFの構成要素として導入されている。

## Role-Based Timelock Operation
- ja: ロールベース・タイムロック操作
- aliases: [Role-Based Timelock]
- related: [TimelockController, Access Control, RBAC]
- auto_added: 2026-06-15
- auto_source_topic_id: 28742
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-role-based-timelock-operation/28742
- desc: |
  スマートコントラクトのアクセス制御システムにおいて、特定のロールに紐付けられた特権操作に時間遅延を強制するメカニズム。特権キーが侵害された際に、防御側が介入する機会を提供する。

## IRoleBasedTimelock
- ja: IRoleBasedTimelock (インターフェース)
- related: [Role-Based Timelock Operation, ERC-165]
- auto_added: 2026-06-15
- auto_source_topic_id: 28742
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-role-based-timelock-operation/28742
- desc: |
  ロールベースのタイムロック強制のためのコアインターフェース。スマートコントラクトがこのERCに準拠するために実装する必要がある。

## opHash
- ja: opHash (操作ハッシュ)
- aliases: [operation hash]
- related: [paramsHash, selector]
- auto_added: 2026-06-15
- auto_source_topic_id: 28742
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-role-based-timelock-operation/28742
- desc: |
  スケジュールされた操作を一意に識別するためのbytes32値。ロール、呼び出し元、ターゲット、セレクター、パラメータハッシュをエンコードして計算される。

## Integrated Pattern
- ja: 統合パターン
- related: [Controller Pattern, onlyTimelockedRole modifier]
- auto_added: 2026-06-15
- auto_source_topic_id: 28742
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-role-based-timelock-operation/28742
- desc: |
  ロールベース・タイムロックの実装パターンの一つで、タイムロックのチェックがターゲットコントラクト自体に修飾子（modifier）を介して直接組み込まれる方式。ガスオーバーヘッドが低く、元の関数シグネチャを保持する。

## Controller Pattern
- ja: コントローラーパターン
- related: [Integrated Pattern, IRoleBasedTimelockExecute]
- auto_added: 2026-06-15
- auto_source_topic_id: 28742
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-role-based-timelock-operation/28742
- desc: |
  ロールベース・タイムロックの実装パターンの一つで、タイムロックのロジックが既存のコントラクトとは別のコントローラーコントラクトにデプロイされ、既存コントラクトがそのコントローラーに特権ロールを付与する方式。

## Time-Delayed Access Control
- ja: 時間遅延型アクセス制御
- related: [Access Control, Role-Based Access Control]
- auto_added: 2026-06-15
- auto_source_topic_id: 28741
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-time-delayed-access-control/28741
- desc: |
  スマートコントラクトのアクセス制御において、ロールの付与や剥奪が設定可能な遅延期間を経てから有効になる仕組み。特権昇格攻撃に対する防御策として機能します。

## Delayed Role Activation
- ja: 遅延ロール有効化
- related: [Time-Delayed Access Control, Role Management]
- auto_added: 2026-06-15
- auto_source_topic_id: 28741
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-time-delayed-access-control/28741
- desc: |
  スマートコントラクトのロール管理において、ロールの変更（付与または剥奪）が即座に適用されず、設定された遅延期間を経てから有効になる状態。これにより、不正な変更に対する対応時間を提供します。

## Effective Role Evaluation Module
- ja: 実効ロール評価モジュール
- related: [Time-Delayed Access Control, hasEffectiveRole]
- auto_added: 2026-06-15
- auto_source_topic_id: 28741
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-time-delayed-access-control/28741
- desc: |
  スマートコントラクトのアクセス制御システムにおいて、アカウントが特定のロールを「実効的に」保持しているかを判断するモジュール。現在のブロックタイムスタンプと、ロールの有効化・剥奪がスケジュールされたタイムスタンプを比較して評価します。

## Auto-Activation Pattern
- ja: 自動有効化パターン
- related: [Time-Delayed Access Control, Query-Based State]
- auto_added: 2026-06-15
- auto_source_topic_id: 28741
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-time-delayed-access-control/28741
- desc: |
  スマートコントラクトのロール変更において、有効化の実行ステップを必要とせず、クエリ時にスケジュールされたタイムスタンプと現在のブロックタイムスタンプを比較することで自動的に状態が反映される設計パターン。これにより、実行時の競合状態や追加ステップが不要になります。

## Admin-Centric Delay Lookup
- ja: 管理者中心遅延参照
- related: [Role Hierarchy, Access Control]
- auto_added: 2026-06-15
- auto_source_topic_id: 28741
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-time-delayed-access-control/28741
- desc: |
  ロールの付与または剥奪にかかる遅延が、そのロール自体の設定ではなく、そのロールの管理者ロールに設定された遅延パラメータに基づいて決定されるメカニズム。これにより、ロール階層全体のセキュリティモデルが簡素化されます。

## Autonomous Agent
- ja: 自律エージェント
- related: [Searcher, Solver, Intent Executor]
- auto_added: 2026-06-16
- auto_source_topic_id: 25202
- auto_source_url: https://ethresear.ch/t/treating-autonomous-agents-as-untrusted-participants-what-the-claude-code-harness-suggests-for-on-chain-mechanism-design/25202
- desc: |
  オンチェーンシステムにおいて、人間以外の参加者として自律的に行動し、トランザクションの検索、解決、意図の実行などを行うプログラム。Ethereumエコシステムにおけるその役割が増大している。

## On-chain Mechanism Design
- ja: オンチェーンメカニズム設計
- related: [Mechanism Design, Incentive Compatibility]
- auto_added: 2026-06-16
- auto_source_topic_id: 25202
- auto_source_url: https://ethresear.ch/t/treating-autonomous-agents-as-untrusted-participants-what-the-claude-code-harness-suggests-for-on-chain-mechanism-design/25202
- desc: |
  ブロックチェーン上のプロトコルにおいて、参加者のインセンティブを調整し、望ましい行動を促すためのルールや構造を設計すること。自律エージェントなどの信頼できない参加者を前提とする。

## Default-Deny Permission Layer
- ja: デフォルト拒否パーミッションレイヤー
- related: [Autonomous Agent, Agent's Permission Envelope]
- auto_added: 2026-06-16
- auto_source_topic_id: 25202
- auto_source_url: https://ethresear.ch/t/treating-autonomous-agents-as-untrusted-participants-what-the-claude-code-harness-suggests-for-on-chain-mechanism-design/25202
- desc: |
  自律エージェントが状態変更アクションを実行する際に、デフォルトで拒否し、明示的な許可があった場合のみ実行を許すセキュリティ層。エージェントの誤動作や悪意ある行動を防ぐために用いられる。

## Agent-Facing Mechanism
- ja: エージェント向けメカニズム
- related: [Autonomous Agent, On-chain Mechanism Design, Incentive Compatibility]
- auto_added: 2026-06-16
- auto_source_topic_id: 25202
- auto_source_url: https://ethresear.ch/t/treating-autonomous-agents-as-untrusted-participants-what-the-claude-code-harness-suggests-for-on-chain-mechanism-design/25202
- desc: |
  自律エージェントが主要な参加者として関与することを想定して設計されたオンチェーンプロトコルやシステム。エージェントの特性（例：合理性、誤謬性）を考慮したインセンティブ設計が求められる。

## Fallibility Term
- ja: 誤謬項
- related: [Incentive Compatibility, Autonomous Agent]
- auto_added: 2026-06-16
- auto_source_topic_id: 25202
- auto_source_url: https://ethresear.ch/t/treating-autonomous-agents-as-untrusted-participants-what-the-claude-code-harness-suggests-for-on-chain-mechanism-design/25202
- desc: |
  インセンティブ互換性分析において、参加者が常に最適な行動（ベストレスポンス）を取るとは限らず、非最適な行動を一定の確率で取る可能性を考慮に入れるための要素。特に自律エージェントの分析で重要となる。

## Orchard shielded-pool model
- ja: Orchardシールドプールモデル
- aliases: [Orchard shielded pool]
- related: [Zcash Protocol Specification, pERC20, shielded pool]
- auto_added: 2026-06-16
- auto_source_topic_id: 25200
- auto_source_url: https://ethresear.ch/t/perc20-private-token-standard-draft/25200
- desc: |
  Zcashプロトコル仕様で定義されているプライバシー保護メカニズム。トランザクションの送信者、受信者、金額を秘匿するために、シールドされたノートとコミットメントツリーを使用します。

## ZIP-32 subaccounts
- ja: ZIP-32サブアカウント
- related: [ZIP-32, hierarchical deterministic wallets, pERC20]
- auto_added: 2026-06-16
- auto_source_topic_id: 25200
- auto_source_url: https://ethresear.ch/t/perc20-private-token-standard-draft/25200
- desc: |
  ZcashのZIP-32階層型決定性ウォレットに基づき、各EOAスペンダーに専用のサブアカウントを割り当てるメカニズム。pERC20では、承認済み支出（approve/transferFrom）のプライバシーを確保するために使用されます。

## PrivacyCall
- ja: PrivacyCall (プライバシーコール)
- related: [pERC20, Orchard actions, binding signature]
- auto_added: 2026-06-16
- auto_source_topic_id: 25200
- auto_source_url: https://ethresear.ch/t/perc20-private-token-standard-draft/25200
- desc: |
  pERC20標準において、値変更を伴う全ての操作（transfer, mint, burnなど）で利用される構造体。Orchardアクションの配列とバインディング署名を含み、プライバシー保護されたトランザクションを可能にします。

## commitment tree
- ja: コミットメントツリー
- related: [Orchard shielded-pool model, nullifier set, ZK-UTXO]
- auto_added: 2026-06-16
- auto_source_topic_id: 25200
- auto_source_url: https://ethresear.ch/t/perc20-private-token-standard-draft/25200
- desc: |
  暗号学的コミットメントを効率的に管理・検証するためのデータ構造。ZcashのOrchardシールドプールモデルやpERC20のようなZK-UTXOシステムにおいて、シールドされたノートの存在を証明するために使用されます。

## Censorship Resistance
- ja: 検閲耐性
- related: [Decentralization, Self-Sovereignty]
- auto_added: 2026-06-16
- auto_source_topic_id: 25196
- auto_source_url: https://ethresear.ch/t/twin-domain-convergence-identity-is-the-com-eth-pair-an-emerging-institutional-namespace-standard-and-how-does-this-relate-to-ethereums-core-mission/25196
- desc: |
  ブロックチェーンネットワークにおいて、特定のトランザクションやユーザーがネットワーク参加者によって意図的にブロックされたり、除外されたりすることを防ぐ特性。イーサリアムのコアミッションの一つであり、分散化されたシステム設計によって実現される。

## Fully Homomorphic Encryption
- ja: 完全準同型暗号 (FHE)
- aliases: [FHE]
- related: [Zero-Knowledge Proof, Confidential Computing]
- auto_added: 2026-06-16
- auto_source_topic_id: 25196
- auto_source_url: https://ethresear.ch/t/twin-domain-convergence-identity-is-the-com-eth-pair-an-emerging-institutional-namespace-standard-and-how-does-this-relate-to-ethereums-core-mission/25196
- desc: |
  暗号化されたデータのままで計算処理を可能にする暗号技術。データを復号することなく演算できるため、プライバシーを保護しながらオンチェーンでの機密計算を実現する上で重要な技術とされている。

## Decentralized Identifiers
- ja: 分散型識別子 (DID)
- aliases: [DID, W3C DID]
- related: [Self-Sovereign Identity, ENS]
- auto_added: 2026-06-16
- auto_source_topic_id: 25196
- auto_source_url: https://ethresear.ch/t/twin-domain-convergence-identity-is-the-com-eth-pair-an-emerging-institutional-namespace-standard-and-how-does-this-relate-to-ethereums-core-mission/25196
- desc: |
  W3Cによって標準化された、分散型ウェブにおける自己主権型アイデンティティのための識別子。中央集権的な機関に依存せず、ユーザー自身が自身のデジタルIDを管理・制御することを可能にする。

## Kohaku
- ja: Kohaku
- related: [Decentralization, Privacy]
- auto_added: 2026-06-16
- auto_source_topic_id: 25196
- auto_source_url: https://ethresear.ch/t/twin-domain-convergence-identity-is-the-com-eth-pair-an-emerging-institutional-namespace-standard-and-how-does-this-relate-to-ethereums-core-mission/25196
- desc: |
  イーサリアム財団が分散化、自己主権、プライバシーといったコアミッションを推進するために重点を置いている特定のイニシアチブまたはプロジェクト。投稿では、Vitalik氏のビジョンと関連付けられて言及されている。

## On-chain Privacy
- ja: オンチェーンプライバシー
- related: [FHE, Zero-Knowledge Proofs, Confidential Computing]
- auto_added: 2026-06-16
- auto_source_topic_id: 25196
- auto_source_url: https://ethresear.ch/t/twin-domain-convergence-identity-is-the-com-eth-pair-an-emerging-institutional-namespace-standard-and-how-does-this-relate-to-ethereums-core-mission/25196
- desc: |
  ブロックチェーン上で実行されるトランザクションやデータの内容が、第三者から秘匿される特性。FHEやZK-proofsなどの暗号技術を用いて、公開された台帳上でもユーザーのプライバシーを保護する研究・開発分野。

## Time-locked blind sessions
- ja: タイムロックされたブラインドセッション
- related: [blind signing, time-delayed access control, cryptographic isolation]
- auto_added: 2026-06-16
- auto_source_topic_id: 25187
- auto_source_url: https://ethresear.ch/t/the-voice-of-silence-beyond-alignment-human-sovereign-will-as-the-missing-layer-in-agi-governance/25187
- desc: |
  ユーザーが匿名かつ検証可能な形で価値観を表明できるように設計されたセッション。特定の期間ロックされ、参加者のプライバシーを保護しながら、表現の歪みを防ぐためにブラインド（盲目）な状態で行われる。

## Biometric ZK-proof
- ja: 生体認証ZK証明
- related: [zero-knowledge proof, zkp, identity layer]
- auto_added: 2026-06-16
- auto_source_topic_id: 25187
- auto_source_url: https://ethresear.ch/t/the-voice-of-silence-beyond-alignment-human-sovereign-will-as-the-missing-layer-in-agi-governance/25187
- desc: |
  生体認証データを用いて、個人の身元を明かすことなくその正当性を証明するゼロ知識証明の一種。プライバシーを保護しつつ、L0レベルでの強力な本人確認を可能にする。

## ZK-SNARKs
- ja: ZK-SNARKs (ゼロ知識簡潔非対話型知識証明)
- aliases: [Zero-Knowledge Succinct Non-Interactive Argument of Knowledge]
- related: [zero-knowledge proof, zkp, recursive stark]
- auto_added: 2026-06-16
- auto_source_topic_id: 25187
- auto_source_url: https://ethresear.ch/t/the-voice-of-silence-beyond-alignment-human-sovereign-will-as-the-missing-layer-in-agi-governance/25187
- desc: |
  ゼロ知識証明の一種で、証明が非常に簡潔（succinct）で検証が高速であり、証明者と検証者の間で対話が不要（non-interactive）な特性を持つ。ブロックチェーンのスケーラビリティとプライバシー保護に広く利用される。

## Notary model (AI as notary)
- ja: 公証人モデル (AIを公証人とする)
- aliases: [AI as notary]
- related: [on-chain mechanism design, deterministic verifier runtime]
- auto_added: 2026-06-16
- auto_source_topic_id: 25187
- auto_source_url: https://ethresear.ch/t/the-voice-of-silence-beyond-alignment-human-sovereign-will-as-the-missing-layer-in-agi-governance/25187
- desc: |
  AIが意思決定の内容を評価するのではなく、特定の決定が適切な人物によって自由かつ正しい条件下で行われたことを証明し、記録の完全性を保証するアーキテクチャパターン。特にブロックチェーン環境における信頼性と透明性の確保に用いられる。

## ERC-20 approved spending
- ja: ERC-20承認済み支出
- aliases: [approved spending]
- related: [ZIP-32 subaccounts, approve, allowance, transferFrom]
- auto_added: 2026-06-16
- auto_source_topic_id: 28796
- auto_source_url: https://ethereum-magicians.org/t/perc20-private-token-standard/28796
- desc: |
  pERC20において、ERC-20の`approve`、`allowance`、`transferFrom`に相当する機能。ZIP-32サブアカウントを利用し、プライベートな形で第三者による支出を許可する。

## protocol-enshrined shielded pool
- ja: プロトコルに組み込まれたシールドプール
- related: [EIP-8182, shielded pool]
- auto_added: 2026-06-16
- auto_source_topic_id: 28796
- auto_source_url: https://ethereum-magicians.org/t/perc20-private-token-standard/28796
- desc: |
  プロトコル層で直接実装されるプライバシー保護のためのシールドプール。ユーザーは公開資産を預け入れ、プール内でプライベートに価値を移動し、公開形式で引き出すことができる。EIP-8182で定義されている。

## Orchard action bundle
- ja: Orchardアクションバンドル
- related: [Orchard shielded pool, PrivacyCall, BundleAction]
- auto_added: 2026-06-16
- auto_source_topic_id: 28796
- auto_source_url: https://ethereum-magicians.org/t/perc20-private-token-standard/28796
- desc: |
  ZcashプロトコルのOrchard shielded poolモデルにおける、一つ以上のOrchardアクションをエンコードしたデータ構造。pERC20では、トランザクションのプライバシーを確保するために使用される。

## holder-only scan
- ja: ホルダーのみのスキャン
- related: [viewing key, balanceOf]
- auto_added: 2026-06-16
- auto_source_topic_id: 28796
- auto_source_url: https://ethereum-magicians.org/t/perc20-private-token-standard/28796
- desc: |
  pERC20において、トークン保有者のみが自身のビューイングキーを用いてオフチェーンで自身の残高をスキャンし、確認できる仕組み。第三者からは残高を照会できない。

## immutable contract
- ja: 不変コントラクト
- related: [upgradeable contract, proxy contract]
- auto_added: 2026-06-16
- auto_source_topic_id: 28795
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-version-interface-standardizing-version-across-smart-contracts/28795
- desc: |
  デプロイ後にそのコードやロジックを変更できないスマートコントラクト。セキュリティや予測可能性の面で利点があるが、バグ修正や機能追加には再デプロイが必要となる。

## proxy-based upgradeable system
- ja: プロキシベースのアップグレード可能システム
- aliases: [proxy upgradeable system]
- related: [proxy contract, upgradeable contract, implementation contract]
- auto_added: 2026-06-16
- auto_source_topic_id: 28795
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-version-interface-standardizing-version-across-smart-contracts/28795
- desc: |
  ユーザーが常に同じアドレスとやり取りしながら、基盤となるスマートコントラクトのロジックをアップグレードできるシステム。プロキシコントラクトが呼び出しを実装コントラクトに委任することで実現される。

## interface discovery
- ja: インターフェース検出
- related: [ERC-165, supportsInterface]
- auto_added: 2026-06-16
- auto_source_topic_id: 28795
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-contract-version-interface-standardizing-version-across-smart-contracts/28795
- desc: |
  スマートコントラクトが特定のインターフェースを実装しているかどうかを、オンチェーンでプログラム的に確認するメカニズム。ERC-165標準によって提供され、コントラクトの相互運用性を高める。

## Operation Restriction Policy
- ja: 操作制限ポリシー
- related: [Tiered Permissions, Operation-level restrictions, IPermissionPolicy]
- auto_added: 2026-06-16
- auto_source_topic_id: 28793
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-operation-restriction-policy-for-tiered-permissions/28793
- desc: |
  スマートコントラクトにおける操作レベルの制限を標準化するためのポリシー。既存のIDベースのパーミッションや検証インフラストラクチャとは異なり、「どのような制約が適用されるか」を定義することで、セキュリティモデルを強化します。

## Operation-level restrictions
- ja: 操作レベルの制限
- related: [Operation Restriction Policy, Tiered Permissions]
- auto_added: 2026-06-16
- auto_source_topic_id: 28793
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-operation-restriction-policy-for-tiered-permissions/28793
- desc: |
  スマートコントラクトにおいて、特定の操作（トランザクション）に対して適用される制約。誰が行動できるか（IDベースのパーミッション）や、どのようにチェックするか（検証インフラストラクチャ）とは異なり、操作の内容や頻度、価値、時間などに基づく制限を指します。

## Tiered Permissions
- ja: 階層型パーミッション
- related: [Operation Restriction Policy, IRoleTier]
- auto_added: 2026-06-16
- auto_source_topic_id: 28793
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-operation-restriction-policy-for-tiered-permissions/28793
- desc: |
  スマートコントラクトのユーザーや役割に対して、権限を複数の階層（Tier）に分けて付与するシステム。各階層には異なる操作制限ポリシーが適用され、柔軟かつきめ細やかなアクセス制御とセキュリティ管理を可能にします。

## IRoleTier
- ja: IRoleTier (ロール階層インターフェース)
- related: [Tiered Permissions, Role-based access control (ERC-5982)]
- auto_added: 2026-06-16
- auto_source_topic_id: 28793
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-operation-restriction-policy-for-tiered-permissions/28793
- desc: |
  ロールシステムと操作制限階層を橋渡しするスマートコントラクトインターフェース。アカウントがどの制限階層に属するかを解決する役割を担い、ロールの割り当てと制限の適用を分離することで、システムのモジュール性と柔軟性を高めます。

## Restriction Type
- ja: 制限タイプ
- related: [Operation Restriction Policy, RATE_LIMIT, VALUE_CAP, TIME_WINDOW, FUNCTION_WHITELIST]
- auto_added: 2026-06-16
- auto_source_topic_id: 28793
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-operation-restriction-policy-for-tiered-permissions/28793
- desc: |
  スマートコントラクトの操作に適用される具体的な制約の種類を指します。例えば、操作の頻度を制限するレートリミット、トランザクションの最大値を制限するバリューキャップ、操作可能な時間帯を制限するタイムウィンドウ、許可された関数セレクタを制限するファンクションホワイトリストなどがあります。

## Counterfactual Rejection Event Log
- ja: 反実仮想拒否イベントログ (CREL)
- aliases: [CREL]
- related: [Counterfactual analysis, DEX protocol]
- auto_added: 2026-06-16
- auto_source_topic_id: 28792
- auto_source_url: https://ethereum-magicians.org/t/erc-8293-counterfactual-rejection-event-log-crel/28792
- desc: |
  DEXプロトコルやフィルターが実行前に拒否した取引候補をオンチェーンで記録するためのイベントログ。これにより、外部の参加者がフィルターの精度を測定し、反実仮想分析を実行できるようになります。

## Counterfactual analysis
- ja: 反実仮想分析
- related: [Counterfactual Rejection Event Log, Counterfactual replay]
- auto_added: 2026-06-16
- auto_source_topic_id: 28792
- auto_source_url: https://ethereum-magicians.org/t/erc-8293-counterfactual-rejection-event-log-crel/28792
- desc: |
  拒否された取引候補がもし実行されていたらどうなっていたかを分析する手法。DEXフィルターの品質評価や、拒否された取引の潜在的な影響を理解するために用いられます。

## Ownership Fragmentation
- ja: 所有権の断片化 (Ownership Fragmentation)
- related: [Disposable Stealth Accounts, Ownership Reconstruction]
- auto_added: 2026-06-17
- auto_source_topic_id: 25213
- auto_source_url: https://ethresear.ch/t/exploring-ownership-fragmentation-as-a-privacy-primitive-for-the-post-pectra-evm/25213
- desc: |
  ブロックチェーン上の資産の所有権を、単一の永続的なアカウントに集中させるのではなく、多数の独立した出力や使い捨てのアカウントに分散させるプライバシー手法。これにより、観察者による所有権の再構築を困難にすることを目指します。

## Privacy Primitive
- ja: プライバシープリミティブ (Privacy Primitive)
- related: [Ownership Fragmentation]
- auto_added: 2026-06-17
- auto_source_topic_id: 25213
- auto_source_url: https://ethresear.ch/t/exploring-ownership-fragmentation-as-a-privacy-primitive-for-the-post-pectra-evm/25213
- desc: |
  プライバシーシステムを構築するための基本的な構成要素や技術。GhostShardの文脈では、所有権の断片化がそのような根本的なプライバシー機能として提案されています。

## Ownership Reconstruction
- ja: 所有権の再構築 (Ownership Reconstruction)
- related: [Ownership Fragmentation, Ambiguity Generation]
- auto_added: 2026-06-17
- auto_source_topic_id: 25213
- auto_source_url: https://ethresear.ch/t/exploring-ownership-fragmentation-as-a-privacy-primitive-for-the-post-pectra-evm/25213
- desc: |
  ブロックチェーン上のトランザクションデータやその他の公開情報から、隠された所有構造、アイデンティティ、関係性、行動パターンなどを推測し、再構築しようとする分析プロセス。プライバシー侵害の主要な形態の一つと見なされます。

## Disposable Stealth Accounts
- ja: 使い捨てステルスアカウント (Disposable Stealth Accounts)
- aliases: [shards]
- related: [Ownership Fragmentation, ERC-5564]
- auto_added: 2026-06-17
- auto_source_topic_id: 25213
- auto_source_url: https://ethresear.ch/t/exploring-ownership-fragmentation-as-a-privacy-primitive-for-the-post-pectra-evm/25213
- desc: |
  所有権の断片化を実現するために使用される、一時的で使い捨てのステルスアドレスベースのアカウント。各トランザクションで古いアカウントの所有権を消費し、新しいアカウントに所有権を生成することで、所有権の連続性を追跡しにくくします。

## Ambiguity Generation
- ja: 曖昧性生成 (Ambiguity Generation)
- related: [Ownership Reconstruction, Partition Ambiguity, Ownership Ambiguity, Amount Ambiguity, Temporal Ambiguity]
- auto_added: 2026-06-17
- auto_source_topic_id: 25213
- auto_source_url: https://ethresear.ch/t/exploring-ownership-fragmentation-as-a-privacy-primitive-for-the-post-pectra-evm/25213
- desc: |
  プライバシーシステムを評価する新しいフレームワーク。情報を完全に隠すのではなく、観察者が特定の質問に答えるのを妨げることで、所有権の再構築を困難にします。複数の曖昧性レイヤーを導入し、不確実性を複合的に高めることを目指します。

## Price Elasticity of Gas Demand
- ja: ガス需要の価格弾力性
- related: [Gas Fee, Blockspace Demand, EIP-1559]
- auto_added: 2026-06-17
- auto_source_topic_id: 25211
- auto_source_url: https://ethresear.ch/t/price-elasticity-of-gas-demand-on-ethereum-and-arbitrum/25211
- desc: |
  ブロックチェーンにおけるガス料金の変化が、ブロック空間の需要にどの程度影響を与えるかを示す経済指標。需要の価格弾力性が低い場合、料金が変動しても需要は大きく変化しないことを意味する。

## Blockspace Demand
- ja: ブロック空間需要
- related: [Gas Fee, EIP-1559, Transaction]
- auto_added: 2026-06-17
- auto_source_topic_id: 25211
- auto_source_url: https://ethresear.ch/t/price-elasticity-of-gas-demand-on-ethereum-and-arbitrum/25211
- desc: |
  ブロックチェーンのブロックにトランザクションやデータを記録するための需要。この需要と供給のバランスがガス料金を決定する主要因となる。

## Endogeneity
- ja: 内生性
- related: [Causal Estimate, Instrument Variable]
- auto_added: 2026-06-17
- auto_source_topic_id: 25211
- auto_source_url: https://ethresear.ch/t/price-elasticity-of-gas-demand-on-ethereum-and-arbitrum/25211
- desc: |
  統計モデルにおいて、説明変数と誤差項の間に相関がある状態を指す。EIP-1559のようなメカニズムでは、ガス料金が需要によって決定されるため、料金と需要の関係を分析する際に内生性の問題が生じる。

## Probabilistic Backrunners
- ja: 確率的バックランナー
- related: [MEV, Backrunning]
- auto_added: 2026-06-17
- auto_source_topic_id: 25211
- auto_source_url: https://ethresear.ch/t/price-elasticity-of-gas-demand-on-ethereum-and-arbitrum/25211
- desc: |
  L2環境において、特定のトランザクションを検知し、そのトランザクションが実行される前に自身のトランザクションを挿入しようとするエンティティ。L2の特性上、その成功が確率的である場合に用いられる表現。

## Two-way Fixed Effects Analysis
- ja: 双方向固定効果分析
- related: [Panel Data, Econometrics]
- auto_added: 2026-06-17
- auto_source_topic_id: 25211
- auto_source_url: https://ethresear.ch/t/price-elasticity-of-gas-demand-on-ethereum-and-arbitrum/25211
- desc: |
  パネルデータ分析手法の一つで、個体（この場合はウォレット）と時間（期間）の両方の固定効果をモデルに組み込むことで、観測されない異質性によるバイアスを軽減する。ブロックチェーンのデータ分析において、ウォレット固有の特性や時間経過による影響を考慮する際に用いられる。

## Mempool
- ja: メムプール (Mempool)
- auto_added: 2026-06-17
- auto_source_topic_id: 28804
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-provide-feedback-on-the-draft-eips-8105-8184/28804
- desc: |
  ブロックチェーンネットワークにおいて、まだブロックに含まれていないが、ノードによって受信され検証されたトランザクションが一時的に保持される場所。マイナーやバリデーターはここからトランザクションを選択してブロックを構築する。

## Encrypted Mempool
- ja: 暗号化メムプール
- related: [Mempool, MEV, Censorship Resistance]
- auto_added: 2026-06-17
- auto_source_topic_id: 28804
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-provide-feedback-on-the-draft-eips-8105-8184/28804
- desc: |
  トランザクションの内容が、ブロックに含められるまで暗号化された状態で保持されるメムプール。MEV（Maximal Extractable Value）の抽出や検閲攻撃を防ぐことを目的としている。

## Lean Staking
- ja: リーンステーキング
- related: [Staking]
- auto_added: 2026-06-17
- auto_source_topic_id: 28803
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-102-june-16-2026/28803
- desc: |
  ステーキングの効率性や最小要件に焦点を当てた、新しいステーキングアプローチ。リソース消費を抑えつつ、ネットワークセキュリティへの貢献を目指す。

## Account-warming charge
- ja: アカウントウォーミングチャージ
- related: [Gas, EVM]
- auto_added: 2026-06-17
- auto_source_topic_id: 28803
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-102-june-16-2026/28803
- desc: |
  EthereumのEVMにおいて、最近アクセスされていないアカウントに初めてアクセスする際に発生する追加のガス料金。コールドステートアクセスによるパフォーマンスオーバーヘッドを反映する。

## Precompile target
- ja: プリコンパイルターゲット
- related: [Precompile, EVM]
- auto_added: 2026-06-17
- auto_source_topic_id: 28803
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-102-june-16-2026/28803
- desc: |
  EthereumのEVMに組み込まれた特殊なコントラクト（プリコンパイル）の呼び出し先アドレスまたは特定の機能。複雑な暗号操作などを効率的に実行するために使用される。

## Wallet Title Deeds
- ja: ウォレット所有権証書
- related: [ERC, NFT, Wallet]
- auto_added: 2026-06-17
- auto_source_topic_id: 28803
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-102-june-16-2026/28803
- desc: |
  ウォレットの所有権や関連する権利を表現するための新しいERC標準または概念。NFTなどのトークン形式でウォレットの権利を管理する可能性を示唆する。

## Referable NFTs Authorization
- ja: 参照可能NFT承認
- related: [NFT, Authorization, ERC]
- auto_added: 2026-06-17
- auto_source_topic_id: 28803
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-102-june-16-2026/28803
- desc: |
  NFTが他のエンティティ（ユーザーやコントラクト）に対して、特定のアクションを実行する権限を付与または管理するメカニズム。NFTのユーティリティを拡張する。

## LUCID
- ja: LUCID (EIP-8184)
- aliases: [EIP-8184]
- related: [Encrypted Mempool, Commit-and-Reveal Scheme]
- auto_added: 2026-06-18
- auto_source_topic_id: 25210
- auto_source_url: https://ethresear.ch/t/a-criticism-of-lucid-and-encryption-scheme-agnostic-encrypted-mempool-designs/25210
- desc: |
  暗号化されたmempoolの設計に関するEIP-8184の提案。ユーザーをMEVから保護することを目的としているが、十分な閾値暗号がないため、コミット＆リビール方式を採用している。

## Threshold Encryption
- ja: 閾値暗号
- related: [Encrypted Mempool, Time-based cryptography, Threshold IBE]
- auto_added: 2026-06-18
- auto_source_topic_id: 25210
- auto_source_url: https://ethresear.ch/t/a-criticism-of-lucid-and-encryption-scheme-agnostic-encrypted-mempool-designs/25210
- desc: |
  複数の参加者が共同で暗号文を復号できるが、単独ではできない暗号方式。理想的な暗号化されたmempoolの設計に必要とされるが、現在、Ethereumの要件を満たす適切なスキームは存在しない。

## Commit-and-Reveal Scheme
- ja: コミット＆リビール方式
- related: [LUCID, Reveal Optionality]
- auto_added: 2026-06-18
- auto_source_topic_id: 25210
- auto_source_url: https://ethresear.ch/t/a-criticism-of-lucid-and-encryption-scheme-agnostic-encrypted-mempool-designs/25210
- desc: |
  ユーザーがまずトランザクションのコミットメントを提出し、後でその内容を公開する（リビールする）暗号プロトコル。LUCIDはこの方式を採用しているが、リビールしない選択肢が攻撃のリスクを生む。

## Reveal Optionality
- ja: リビール選択性
- aliases: [Reveal Optionality by the Transaction Sender]
- related: [Commit-and-Reveal Scheme, Probabilistic Frontrunning]
- auto_added: 2026-06-18
- auto_source_topic_id: 25210
- auto_source_url: https://ethresear.ch/t/a-criticism-of-lucid-and-encryption-scheme-agnostic-encrypted-mempool-designs/25210
- desc: |
  コミット＆リビール方式において、トランザクション送信者がコミットした内容を公開するかどうかを任意に選択できる問題。特に、他の参加者のリビールを見てから自身の公開を決定できる点が、様々な攻撃を可能にする。

## Probabilistic Frontrunning
- ja: 確率的フロントランニング
- related: [Frontrunning, MEV, Reveal Optionality]
- auto_added: 2026-06-18
- auto_source_topic_id: 25210
- auto_source_url: https://ethresear.ch/t/a-criticism-of-lucid-and-encryption-scheme-agnostic-encrypted-mempool-designs/25210
- desc: |
  攻撃者が、正直なユーザーのコミットされたトランザクション内容を推測し、その推測に基づいてフロントランニングトランザクションを挿入する攻撃。ユーザーのリビール選択性を悪用し、推測が正しければ攻撃トランザクションをリビールし、そうでなければリビールしないことでリスクを軽減する。

## Trustless log and transaction index
- ja: トラストレスなログおよびトランザクションインデックス
- related: [Log and transaction lookup]
- auto_added: 2026-06-18
- auto_source_topic_id: 28824
- auto_source_url: https://ethereum-magicians.org/t/eip-xxxx-trustless-log-and-transaction-index/28824
- desc: |
  Ethereumのログおよびトランザクションのインデックスを、信頼できる第三者を必要とせずに検証可能にするためのメカニズム。EIP-xxxxで提案されており、効率的なトラストレス証明を可能にする。

## System contract
- ja: システムコントラクト
- related: [Predeploys]
- auto_added: 2026-06-18
- auto_source_topic_id: 28824
- auto_source_url: https://ethereum-magicians.org/t/eip-xxxx-trustless-log-and-transaction-index/28824
- desc: |
  Ethereumプロトコル内で特別な役割や権限を持つコントラクト。プロトコルレベルの機能を提供し、特定のEIPの実装や状態の管理に利用されることがある。

## Root hashes of index tables
- ja: インデックステーブルのルートハッシュ
- related: [Merkle Patricia Trie, KZG commitment]
- auto_added: 2026-06-18
- auto_source_topic_id: 28824
- auto_source_url: https://ethereum-magicians.org/t/eip-xxxx-trustless-log-and-transaction-index/28824
- desc: |
  ログやトランザクションのインデックスデータ構造の整合性を検証するために使用される暗号学的ハッシュ。これらのルートハッシュをシステムコントラクトに保存することで、インデックスのトラストレスな証明が可能になる。

## Fingerprint Profile
- ja: フィンガープリントプロファイル
- related: [browser fingerprinting, anonymity set]
- auto_added: 2026-06-19
- auto_source_topic_id: 25224
- auto_source_url: https://ethresear.ch/t/etherveil-an-ethereum-privacy-browser/25224
- desc: |
  Etherveilブラウザにおいて、ブラウザの観測可能な挙動を標準化するために定義された、固定された事前計算済みの同値クラス。ユーザー間の匿名性を最大化するために、セッションの存続期間中不変に割り当てられる。

## Privacy Relay
- ja: プライバシーリレー
- related: [Kohaku Wallet Engine, zk shielding layer, ERC-4337 bundler]
- auto_added: 2026-06-19
- auto_source_topic_id: 25224
- auto_source_url: https://ethresear.ch/t/etherveil-an-ethereum-privacy-browser/25224
- desc: |
  dAppからのトランザクションをプライベートにルーティングするためのコンポーネント。Kohaku Wallet Engineからチェーンへの経路の一部として機能し、ユーザーのIPアドレスとトランザクションの関連付けを防ぐ。

## zk shielding layer
- ja: zkシーディング層 (zk shielding layer)
- related: [zero-knowledge proof, Tornado Cash, Privacy Relay]
- auto_added: 2026-06-19
- auto_source_topic_id: 25224
- auto_source_url: https://ethresear.ch/t/etherveil-an-ethereum-privacy-browser/25224
- desc: |
  トランザクションのプライバシーを確保するためにゼロ知識証明を利用する抽象的な層。Tornado Cashのようなプロトコルがこれに該当し、ユーザーのオンチェーン活動の匿名化を可能にする。

## pq-account
- ja: 量子耐性アカウント (pq-account)
- aliases: [post-quantum account]
- related: [ERC-4337, post-quantum cryptography, smart account]
- auto_added: 2026-06-19
- auto_source_topic_id: 25224
- auto_source_url: https://ethresear.ch/t/etherveil-an-ethereum-privacy-browser/25224
- desc: |
  量子コンピュータの脅威に耐性を持つように設計された、ERC-4337準拠のスマートアカウントタイプ。Etherveilではデフォルトのアカウントタイプとして採用され、将来のセキュリティリスクに対応する。

## sync committee proofs
- ja: 同期委員会証明
- related: [sync committee, light client, Proof-of-Stake]
- auto_added: 2026-06-19
- auto_source_topic_id: 25224
- auto_source_url: https://ethresear.ch/t/etherveil-an-ethereum-privacy-browser/25224
- desc: |
  EthereumのProof-of-Stakeコンセンサスにおいて、ライトクライアントがチェーンの最新状態を検証するために使用する証明。少数のバリデータで構成される同期委員会によって生成され、効率的な検証を可能にする。

## common execution envelope
- ja: 共通実行エンベロープ
- related: [agent interaction, multi-agent accountability]
- auto_added: 2026-06-19
- auto_source_topic_id: 28833
- auto_source_url: https://ethereum-magicians.org/t/composition-note-agent-service-consultation-flow-composing-the-agent-ercs-8004-8263-8274-8275-8281-8299-8301-informational/28833
- desc: |
  複数のエージェントが相互作用する際に、それらの実行を統一的に包み込むための共通の枠組み。エージェント間の相互運用性と説明責任を確保するために設計される。

## input provenance
- ja: 入力来歴 (input provenance)
- related: [verifiable result, agent interaction]
- auto_added: 2026-06-19
- auto_source_topic_id: 28833
- auto_source_url: https://ethereum-magicians.org/t/composition-note-agent-service-consultation-flow-composing-the-agent-ercs-8004-8263-8274-8275-8281-8299-8301-informational/28833
- desc: |
  エージェントシステムにおいて、入力データの起源、履歴、および信頼性を追跡・検証する能力。検証可能な結果を得るために不可欠な要素。

## multi-agent accountability
- ja: マルチエージェントの説明責任
- related: [agent interaction, common execution envelope]
- auto_added: 2026-06-19
- auto_source_topic_id: 28833
- auto_source_url: https://ethereum-magicians.org/t/composition-note-agent-service-consultation-flow-composing-the-agent-ercs-8004-8263-8274-8275-8281-8299-8301-informational/28833
- desc: |
  複数のエージェントが関与するシステムにおいて、各エージェントの行動や結果に対する責任を追跡・評価する仕組み。エージェント間の信頼と協調を促進するために重要。

## anchoring
- ja: アンカリング
- related: [verification, on-chain anchor]
- auto_added: 2026-06-19
- auto_source_topic_id: 28833
- auto_source_url: https://ethereum-magicians.org/t/composition-note-agent-service-consultation-flow-composing-the-agent-ercs-8004-8263-8274-8275-8281-8299-8301-informational/28833
- desc: |
  エージェントの相互作用や検証プロセスにおいて、特定のデータや結果をブロックチェーンなどの信頼できる基盤に固定し、その存在や状態を検証可能にすること。

## Informational ERC
- ja: 情報提供ERC (Informational ERC)
- aliases: [Informational EIP, Informational track]
- related: [ERC, EIP]
- auto_added: 2026-06-19
- auto_source_topic_id: 28833
- auto_source_url: https://ethereum-magicians.org/t/composition-note-agent-service-consultation-flow-composing-the-agent-ercs-8004-8263-8274-8275-8281-8299-8301-informational/28833
- desc: |
  Ethereum Request for Comments (ERC) の一種で、プロトコルや実装に関する情報、設計パターン、一般的なガイドラインなどを記述するために使用される。プロトコル変更を提案するStandard Track ERCとは異なり、実装を強制しない。

## Asset-Enforced Spend Mandate
- ja: アセット強制型支出委任
- related: [transfer-eligibility gate, machine-readable reason vocabulary]
- auto_added: 2026-06-19
- auto_source_topic_id: 28831
- auto_source_url: https://ethereum-magicians.org/t/erc-asset-enforced-spend-mandate/28831
- desc: |
  トークン自体がデリゲートの支出権限を制限し、トランザクションごとの上限、有効期限、許可されたトークン、即時取り消しなどを強制するメカニズム。エージェントの振る舞いではなく、トークンによって直接執行される。

## transfer-eligibility gate
- ja: 転送適格性ゲート
- aliases: [spend gate]
- related: [Asset-Enforced Spend Mandate, machine-readable reason vocabulary, IGatedAsset]
- auto_added: 2026-06-19
- auto_source_topic_id: 28831
- auto_source_url: https://ethereum-magicians.org/t/erc-asset-enforced-spend-mandate/28831
- desc: |
  トークンの転送が許可されるべきかを判断する、独立してデプロイ可能なコントラクト。アセット強制型支出委任の主要な構成要素であり、標準化された理由語彙を用いて転送の可否を通知する。

## machine-readable reason vocabulary
- ja: 機械可読な理由語彙
- aliases: [spend-reason vocabulary, byte-pinned reason vocabulary]
- related: [transfer-eligibility gate, TransferBlocked]
- auto_added: 2026-06-19
- auto_source_topic_id: 28831
- auto_source_url: https://ethereum-magicians.org/t/erc-asset-enforced-spend-mandate/28831
- desc: |
  トークンの転送が拒否された際に、その理由を標準化された形式で示すための語彙。統合者が拒否の具体的な原因をプログラム的に理解し、適切な対応を取ることを可能にする。

## per-transaction cap
- ja: トランザクションごとの上限
- related: [Asset-Enforced Spend Mandate]
- auto_added: 2026-06-19
- auto_source_topic_id: 28831
- auto_source_url: https://ethereum-magicians.org/t/erc-asset-enforced-spend-mandate/28831
- desc: |
  デリゲートが単一のトランザクションで支出できる金額に設定される上限。アセット強制型支出委任の一部として、エージェントの不正行為から資産を保護するために使用される。

## instant revoke
- ja: 即時取り消し
- related: [Asset-Enforced Spend Mandate]
- auto_added: 2026-06-19
- auto_source_topic_id: 28831
- auto_source_url: https://ethereum-magicians.org/t/erc-asset-enforced-spend-mandate/28831
- desc: |
  デリゲートに付与された支出権限を、即座に無効化するメカニズム。資産所有者がエージェントの活動を迅速に停止させることを可能にする。

## Reputation Wallet
- ja: レピュテーションウォレット
- related: [Token-weighted governance, Judgment balance, Sovereign collective intelligence]
- auto_added: 2026-06-20
- auto_source_topic_id: 25236
- auto_source_url: https://ethresear.ch/t/the-reputation-wallet-why-knowledge-ethics-and-moral-judgment-belong-on-chain/25236
- desc: |
  金融価値ではなく、知識、倫理、道徳的判断といった人間の判断を格納するよう設計されたウォレット。参加者の行動に基づいて動的に再計算されるレピュテーションを反映し、その判断力を計測する。

## Token-weighted governance
- ja: トークン加重ガバナンス
- related: [DAO, Quadratic voting]
- auto_added: 2026-06-20
- auto_source_topic_id: 25236
- auto_source_url: https://ethresear.ch/t/the-reputation-wallet-why-knowledge-ethics-and-moral-judgment-belong-on-chain/25236
- desc: |
  トークン保有量に基づいて参加者の影響力や投票権を決定するオンチェーンガバナンスシステム。より多くのトークンを持つ参加者がより大きな発言力を持つため、富が意思決定に影響を与える傾向がある。

## Sovereign collective intelligence
- ja: 主権的集合知
- related: [Reputation Wallet, Collective intelligence]
- auto_added: 2026-06-20
- auto_source_topic_id: 25236
- auto_source_url: https://ethresear.ch/t/the-reputation-wallet-why-knowledge-ethics-and-moral-judgment-belong-on-chain/25236
- desc: |
  BeTrueCoreプロジェクトが提唱する概念で、個々の参加者の判断力（レピュテーション）をオンチェーンで検証し、集合的な意思決定に活用するシステム。金融インフラとは独立した補完的なレイヤーとして機能する。

## Judgment balance
- ja: 判断残高
- related: [Reputation Wallet, Vote Weight Unit]
- auto_added: 2026-06-20
- auto_source_topic_id: 25236
- auto_source_url: https://ethresear.ch/t/the-reputation-wallet-why-knowledge-ethics-and-moral-judgment-belong-on-chain/25236
- desc: |
  レピュテーションウォレットの出力として提案される、参加者の判断力を示す検証可能な単一の指標。金融残高とは異なり、知識、倫理、道徳的判断の3つの側面を反映し、1から9のスケールで表される。

## Asset futarchy
- ja: アセット・フューチャーキー (資産フューチャーキー)
- related: [PASS-ASSET, FAIL-ASSET, Conditional markets]
- auto_added: 2026-06-20
- auto_source_topic_id: 25235
- auto_source_url: https://ethresear.ch/t/futarchy-is-insecure-without-a-proposal-gatekeeper/25235
- desc: |
  提案が可決された場合と否決された場合のトークン価値に対する市場の予測に基づいて、提案の可否を決定するガバナンスシステムです。市場価格が提案の因果的効果を正確に反映することが重要となります。

## PASS-ASSET
- ja: PASS-ASSET (可決時資産)
- related: [Asset futarchy, FAIL-ASSET]
- auto_added: 2026-06-20
- auto_source_topic_id: 25235
- auto_source_url: https://ethresear.ch/t/futarchy-is-insecure-without-a-proposal-gatekeeper/25235
- desc: |
  アセット・フューチャーキーにおいて、特定の提案が可決された世界における資産（トークン）の価値を表す条件付き市場の対象です。提案の可否を判断する際の基準の一つとなります。

## FAIL-ASSET
- ja: FAIL-ASSET (否決時資産)
- related: [Asset futarchy, PASS-ASSET]
- auto_added: 2026-06-20
- auto_source_topic_id: 25235
- auto_source_url: https://ethresear.ch/t/futarchy-is-insecure-without-a-proposal-gatekeeper/25235
- desc: |
  アセット・フューチャーキーにおいて、特定の提案が否決された世界における資産（トークン）の価値を表す条件付き市場の対象です。提案の可否を判断する際の基準の一つとなります。

## Resistance-Contingent Delivery
- ja: 抵抗依存型デリバリー
- related: [Asset futarchy]
- auto_added: 2026-06-20
- auto_source_topic_id: 25235
- auto_source_url: https://ethresear.ch/t/futarchy-is-insecure-without-a-proposal-gatekeeper/25235
- desc: |
  アセット・フューチャーキーにおける攻撃手法の一つです。提案者が価値創造的な作業を約束するが、その実行を市場の抵抗（カウンター取引）の強さに応じてオプション化します。抵抗が弱い場合は作業をスキップし、強い場合は実行します。

## Proposal Convexity Maximisation
- ja: 提案の凸性最大化
- related: [Asset futarchy, Decision selection bias]
- auto_added: 2026-06-20
- auto_source_topic_id: 25235
- auto_source_url: https://ethresear.ch/t/futarchy-is-insecure-without-a-proposal-gatekeeper/25235
- desc: |
  アセット・フューチャーキーにおける攻撃手法の一つです。提案者が未解決の情報（不確実性）を利用して、提案の可決が有利な情報が明らかになる世界を市場が選択するように仕向けます。これにより、本来は負の期待値を持つ提案でも可決される可能性があります。

## Validity-Only Partial Statelessness
- ja: バリディティオンリー部分ステートレス性 (VOPS)
- aliases: [VOPS]
- related: [Statelessness, BALs, zkEVM]
- auto_added: 2026-06-20
- auto_source_topic_id: 25233
- auto_source_url: https://ethresear.ch/t/repurposing-focil-as-an-l2-forced-transaction-mechanism/25233
- desc: |
  バリデータやインクルーダーのストレージ負荷を軽減し、アカウントの残高とノンスのみを追跡することで健全なメモリプールを維持することを目指す、ステートレス性を部分的に実現するための提案。

## Native rollups
- ja: ネイティブロールアップ
- related: [Rollup, L2]
- auto_added: 2026-06-20
- auto_source_topic_id: 25233
- auto_source_url: https://ethresear.ch/t/repurposing-focil-as-an-l2-forced-transaction-mechanism/25233
- desc: |
  L1とのより深い統合を特徴とするロールアップの一種。特に強制トランザクションメカニズムの簡素化を目的として研究されている。

## Forced transaction mechanism
- ja: 強制トランザクションメカニズム
- related: [Censorship resistance, Sequencer, Inclusion list]
- auto_added: 2026-06-20
- auto_source_topic_id: 25233
- auto_source_url: https://ethresear.ch/t/repurposing-focil-as-an-l2-forced-transaction-mechanism/25233
- desc: |
  L2のシーケンサーによる検閲を防ぐため、ユーザーがトランザクションを強制的にL2ブロックに含めることを可能にする仕組み。本稿ではFOCILを再利用して、既存ソリューションとは異なるアプローチを提案する。

## Block stuffing
- ja: ブロックスタッフィング
- related: [Censorship resistance, Base fee, Inclusion list]
- auto_added: 2026-06-20
- auto_source_topic_id: 25233
- auto_source_url: https://ethresear.ch/t/repurposing-focil-as-an-l2-forced-transaction-mechanism/25233
- desc: |
  ビルダーが意図的にブロックを大量のトランザクションで満たし、特定のトランザクションのインクルージョンを妨害する行為。プロトコルはEIP-1559のベースフィーを増加させることで検閲耐性を提供する。

## Accounts-only nodes
- ja: アカウントオンリーノード
- related: [VOPS, BALs, Account proof]
- auto_added: 2026-06-20
- auto_source_topic_id: 25233
- auto_source_url: https://ethresear.ch/t/repurposing-focil-as-an-l2-forced-transaction-mechanism/25233
- desc: |
  L2ユーザーがフルステートを維持することなく、アカウントの残高とノンスのみを追跡することで、強制トランザクションを容易に送信できるようにするノードの一種。VOPSとzkEVMと組み合わせて研究されている。

## Hegota
- ja: ヘゴタ
- related: [Glamsterdam, hard fork]
- auto_added: 2026-06-20
- auto_source_topic_id: 25232
- auto_source_url: https://ethresear.ch/t/scaling-in-hegota-using-the-eth-transfer-to-anchor-execution-and-bandwidth/25232
- desc: |
  Glamsterdamの後にガスリミットのスケーリングを維持するために提案されているEthereumのハードフォーク名。ETH転送のガス上限が実行と帯域幅の両方の側面を制約するという観察に基づき、スケーリングの最適化を目指す。

## anchor block
- ja: アンカーブロック
- aliases: [transfer-full block]
- related: [ETH transfer, gas limit, bandwidth]
- auto_added: 2026-06-20
- auto_source_topic_id: 25232
- auto_source_url: https://ethresear.ch/t/scaling-in-hegota-using-the-eth-transfer-to-anchor-execution-and-bandwidth/25232
- desc: |
  21,000ガスを消費するETH転送のみで構成されたブロック。このブロックがスロットの実行と帯域幅の両方の次元を制約するため、スケーリング分析の基準点として使用される。

## execution anchor
- ja: 実行アンカー
- related: [gas limit, transfer cap]
- auto_added: 2026-06-20
- auto_source_topic_id: 25232
- auto_source_url: https://ethresear.ch/t/scaling-in-hegota-using-the-eth-transfer-to-anchor-execution-and-bandwidth/25232
- desc: |
  ETH転送の21,000ガスという上限によって固定される、最悪ケースの実行性能の基準値。Glamsterdamでは100 Mgas/sに設定されており、これ以上の引き上げはETH転送のガスコスト変更を伴うため困難とされる。

## calldata floor
- ja: コールデータフロア
- related: [calldata pricing, EIP-7976]
- auto_added: 2026-06-20
- auto_source_topic_id: 25232
- auto_source_url: https://ethresear.ch/t/scaling-in-hegota-using-the-eth-transfer-to-anchor-execution-and-bandwidth/25232
- desc: |
  コールデータのガス価格設定における最低料金。EIP-7976で導入され、Glamsterdamでは64ガス/バイトに設定されたが、Hegotaでは96ガス/バイトへの引き上げが提案されている。

## native zkEVM
- ja: ネイティブzkEVM
- related: [zkEVM, enshrined proposer-builder separation, blobs]
- auto_added: 2026-06-22
- auto_source_topic_id: 25254
- auto_source_url: https://ethresear.ch/t/a-native-zkevm-scales-bandwidth-not-just-execution/25254
- desc: |
  EthereumのL1プロトコルに組み込まれ、バリデータがブロックの再実行ではなくZK証明の検証を行うように規定されたzkEVM。これにより、実行スケーリングと帯域幅スケーリングの両方を目指し、Ethereumの処理能力を大幅に向上させることを目的とする。

## execution scaling
- ja: 実行スケーリング
- related: [bandwidth scaling, zkEVM, proof verification]
- auto_added: 2026-06-22
- auto_source_topic_id: 25254
- auto_source_url: https://ethresear.ch/t/a-native-zkevm-scales-bandwidth-not-just-execution/25254
- desc: |
  ブロック内のトランザクション実行にかかる時間を短縮することで、Ethereumの処理能力を向上させるスケーリング手法。zkEVMでは、ブロックの再実行をZK証明の検証に置き換えることで、このスケーリングを実現する。

## bandwidth scaling
- ja: 帯域幅スケーリング
- related: [execution scaling, blobs, data availability sampling, blocks-in-blobs]
- auto_added: 2026-06-22
- auto_source_topic_id: 25254
- auto_source_url: https://ethresear.ch/t/a-native-zkevm-scales-bandwidth-not-just-execution/25254
- desc: |
  ブロックデータのダウンロードにかかる時間を短縮することで、Ethereumの処理能力を向上させるスケーリング手法。zkEVMとblobsを組み合わせることで、バリデータがブロック内容をサンプリングするだけで済むようになり、ダウンロード遅延を大幅に削減する。

## prover
- ja: プルーバー
- related: [zkEVM, proof verification]
- auto_added: 2026-06-22
- auto_source_topic_id: 25254
- auto_source_url: https://ethresear.ch/t/a-native-zkevm-scales-bandwidth-not-just-execution/25254
- desc: |
  zkEVMのブロック検証フローにおいて、ブロックのトランザクションが有効であることを示すZK証明を生成する役割を担う参加者。この役割は、プロトコルに組み込まれるか、ビルダーが担うことが想定されている。

## blocks-in-blobs
- ja: ブロック・イン・ブロブ (blocks-in-blobs)
- related: [blobs, data availability sampling, bandwidth scaling, EIP-8142]
- auto_added: 2026-06-22
- auto_source_topic_id: 25254
- auto_source_url: https://ethresear.ch/t/a-native-zkevm-scales-bandwidth-not-just-execution/25254
- desc: |
  ブロックの全内容をデータブロブ内に配置する仕組み。EIP-8142によって実現され、バリデータはブロック全体をダウンロードする代わりに、ブロブをサンプリングするだけで検証が可能となり、帯域幅スケーリングに貢献する。

## redirect rate
- ja: リダイレクト率
- related: [staking rewards, splitter contract]
- auto_added: 2026-06-22
- auto_source_topic_id: 25248
- auto_source_url: https://ethresear.ch/t/validator-redirected-revenue/25248
- desc: |
  ステーキング報酬のうち、エコシステムへの資金提供にリダイレクトされる割合。バリデータが設定し、過半数の合意により全バリデータに義務付けられるプロトコルレベルのパラメータです。

## splitter contract
- ja: スプリッターコントラクト
- related: [redirect rate, condorcet winner]
- auto_added: 2026-06-22
- auto_source_topic_id: 25248
- auto_source_url: https://ethresear.ch/t/validator-redirected-revenue/25248
- desc: |
  リダイレクトされた資金を複数の受取人アドレスに分配するためのスマートコントラクト。バリデータの選好に基づいて、コンドルセ勝者となる分配比率が決定されます。

## condorcet winner
- ja: コンドルセ勝者
- related: [splitter contract, validator preferences]
- auto_added: 2026-06-22
- auto_source_topic_id: 25248
- auto_source_url: https://ethresear.ch/t/validator-redirected-revenue/25248
- desc: |
  複数の選択肢がある中で、他のどの選択肢との一対一の対決においても勝利する選択肢を指す概念。本提案では、バリデータの選好を集約し、リダイレクト資金の最適な分配比率を決定するために用いられます。

## majority-trigger mechanism
- ja: 過半数トリガーメカニズム
- related: [redirect rate, validator consensus]
- auto_added: 2026-06-22
- auto_source_topic_id: 25248
- auto_source_url: https://ethresear.ch/t/validator-redirected-revenue/25248
- desc: |
  リダイレクト率が0%より高い値に設定された場合、51%以上のバリデータがその設定に同意すると、そのリダイレクト率がすべてのバリデータに強制的に適用される仕組み。フリーライダー問題を解決し、協調行動を促します。

## deadweight loss
- ja: 死荷重（デッドウェイトロス）
- related: [coordination failure, free-rider problem]
- auto_added: 2026-06-22
- auto_source_topic_id: 25248
- auto_source_url: https://ethresear.ch/t/validator-redirected-revenue/25248
- desc: |
  市場の非効率性によって生じる、経済的厚生の不可逆的な損失。本提案では、Ethereumエコシステムにおける共有インフラへの資金提供不足が引き起こす、競争力低下の要因として説明されています。

## Relationship-Anchored Money
- ja: 関係性アンカー型マネー
- aliases: [RAM]
- related: [Symbolization, Securitization (of money)]
- auto_added: 2026-06-23
- auto_source_topic_id: 25275
- auto_source_url: https://ethresear.ch/t/relationship-anchored-money-separating-symbolization-from-securitization/25275
- desc: |
  価値交換の関係性から切り離された匿名トークンとしての「証券化」を構造的に阻止し、価値交換の「象徴化」を維持するよう設計された貨幣プロトコル。ETHを唯一の準備資産とし、L2に不変のスマートコントラクトとしてデプロイされる。

## Symbolization
- ja: 象徴化
- related: [Securitization (of money), Relationship-Anchored Money]
- auto_added: 2026-06-23
- auto_source_topic_id: 25275
- auto_source_url: https://ethresear.ch/t/relationship-anchored-money-separating-symbolization-from-securitization/25275
- desc: |
  価値交換を記録する行為。Relationship-Anchored Moneyプロトコルでは、貨幣が価値交換の関係性を保持する側面を指し、証券化と対比される。

## Securitization (of money)
- ja: 貨幣の証券化
- related: [Symbolization, Relationship-Anchored Money]
- auto_added: 2026-06-23
- auto_source_topic_id: 25275
- auto_source_url: https://ethresear.ch/t/relationship-anchored-money-separating-symbolization-from-securitization/25275
- desc: |
  価値の象徴をその関係性から切り離し、自由に譲渡可能な匿名トークンに変える行為。Relationship-Anchored Moneyプロトコルでは、これが社会的な損害を隠蔽可能にする主要因と見なされる。

## Collaboration pools
- ja: コラボレーションプール
- related: [Relationship-Anchored Money, Equity relationships]
- auto_added: 2026-06-23
- auto_source_topic_id: 25275
- auto_source_url: https://ethresear.ch/t/relationship-anchored-money-separating-symbolization-from-securitization/25275
- desc: |
  Relationship-Anchored Moneyプロトコルにおける普遍的な組織プリミティブ。所有者不在で、株主全員の同意によって統治され、労働報酬が株式ベースの収益分配となる。

## Exchange-channel minting
- ja: 交換チャネルミント
- related: [Relationship-Anchored Money, Transaction tax]
- auto_added: 2026-06-23
- auto_source_topic_id: 25275
- auto_source_url: https://ethresear.ch/t/relationship-anchored-money-separating-symbolization-from-securitization/25275
- desc: |
  Relationship-Anchored Moneyプロトコルにおいて、ETHを預け入れて新しいポイントをミントするプロトコルレベルの操作。20%の取引税の対象外となる。

## EVM
- ja: EVM (イーサリアム仮想マシン)
- aliases: [Ethereum Virtual Machine]
- related: [zkevm, execution layer, smart contract, gas]
- auto_added: 2026-06-23
- auto_source_topic_id: 28843
- auto_source_url: https://ethereum-magicians.org/t/subroutines-for-the-evm-1-june-30-2026/28843
- desc: |
  イーサリアムのスマートコントラクトを実行するための分散型仮想マシンです。ブロックチェーン上のすべてのノードで同じコードが実行されることを保証し、トランザクションの処理と状態の更新を行います。

## Oracle-Permissioned
- ja: オラクル許可型
- related: [Oracle, Permissioned]
- auto_added: 2026-06-23
- auto_source_topic_id: 28842
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-103-june-23-2026/28842
- desc: |
  オラクルによって特定の操作やアクセスが許可されるモデル。スマートコントラクトやトークンにおいて、外部のデータや条件に基づいて権限を制御するために使用される。

## Prepared Transaction Envelope
- ja: 準備済みトランザクションエンベロープ
- related: [Transaction Envelope]
- auto_added: 2026-06-23
- auto_source_topic_id: 28842
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-103-june-23-2026/28842
- desc: |
  特定の目的のために事前に構造化または準備されたトランザクションのラッパー。トランザクションの署名、実行、または他のオンチェーン操作を容易にするために使用される。

## Compliance Oracle
- ja: コンプライアンスオラクル
- related: [Oracle, Zero-Knowledge Proof]
- auto_added: 2026-06-23
- auto_source_topic_id: 28842
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-103-june-23-2026/28842
- desc: |
  ブロックチェーン上のトランザクションやエンティティが特定の規制やポリシーに準拠しているかを検証・報告する役割を持つオラクル。ゼロ知識証明と組み合わせてプライバシーを保護しつつコンプライアンスを実現する。

## Forward compatible consensus data structures
- ja: 前方互換性のあるコンセンサスデータ構造
- related: [consensus layer, protocol upgrade]
- auto_added: 2026-06-23
- auto_source_topic_id: 28840
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-85-june-29-2026/28840
- desc: |
  Ethereumプロトコルにおいて、将来のアップグレードや変更に対応できるよう設計されたコンセンサス層のデータ構造を指す。これにより、プロトコルの進化に伴う互換性の問題を最小限に抑え、スムーズな移行を可能にする。

## Malleable offchain metadata
- ja: 可変なオフチェーンメタデータ
- related: [NFT]
- auto_added: 2026-06-23
- auto_source_topic_id: 28839
- auto_source_url: https://ethereum-magicians.org/t/using-lsh-minhash-to-enable-decentralized-nft-marketplaces/28839
- desc: |
  NFTの特性や外観を定義するデータがブロックチェーン外に保存され、発行者などによって変更されうる状態を指します。これにより、NFTの永続性や信頼性が損なわれる可能性があります。

## Offchain orderbook
- ja: オフチェーンオーダーブック
- auto_added: 2026-06-23
- auto_source_topic_id: 28839
- auto_source_url: https://ethereum-magicians.org/t/using-lsh-minhash-to-enable-decentralized-nft-marketplaces/28839
- desc: |
  取引の注文（買い注文と売り注文）がブロックチェーン外の集中型システムで管理される形式のオーダーブックです。高速な取引を可能にする一方で、中央集権的な信頼を必要とします。

## minHash
- ja: minHash (ミニハッシュ)
- related: [Locality Sensitive Hashing, Jaccard similarity]
- auto_added: 2026-06-23
- auto_source_topic_id: 28839
- auto_source_url: https://ethereum-magicians.org/t/using-lsh-minhash-to-enable-decentralized-nft-marketplaces/28839
- desc: |
  集合間の類似度を効率的に推定するために使用される、局所性鋭敏型ハッシュ (LSH) の一種です。特に大規模なデータセットにおいて、Jaccard類似度を近似するのに役立ちます。

## Jaccard similarity
- ja: Jaccard類似度 (ジャカード類似度)
- related: [minHash, Locality Sensitive Hashing]
- auto_added: 2026-06-23
- auto_source_topic_id: 28839
- auto_source_url: https://ethereum-magicians.org/t/using-lsh-minhash-to-enable-decentralized-nft-marketplaces/28839
- desc: |
  2つの集合間の類似度を測る尺度で、共通部分の要素数を和集合の要素数で割った値です。minHashと組み合わせて、NFTの特性セット間の類似性をオンチェーンで評価するために利用されます。

## Credibly neutral
- ja: 信頼できる中立性
- related: [decentralization, market fragmentation]
- auto_added: 2026-06-23
- auto_source_topic_id: 28839
- auto_source_url: https://ethereum-magicians.org/t/using-lsh-minhash-to-enable-decentralized-nft-marketplaces/28839
- desc: |
  システムやプロトコルが、特定の参加者やグループに偏ることなく、公平かつ予測可能な方法で機能するという特性を指します。分散型システム、特に市場インフラにおいて、市場の分断を防ぎ、広範な採用を促す上で重要な設計原則です。

## threshold ecdsa
- ja: しきい値ECDSA (Threshold ECDSA)
- related: [threshold encryption, multi-party computation, ECDSA]
- auto_added: 2026-06-24
- auto_source_topic_id: 25279
- auto_source_url: https://ethresear.ch/t/the-ethgent-testnet-officially-launches-today/25279
- desc: |
  複数の参加者が協力してECDSA署名を生成するが、個々の参加者は秘密鍵全体を知らないスキーム。特定のしきい値以上の参加者が合意することで署名が有効となるため、単一障害点のリスクを低減し、セキュリティを向上させる。

## http outcalls
- ja: HTTPアウトコール
- related: [oracle, cross-chain communication]
- auto_added: 2026-06-24
- auto_source_topic_id: 25279
- auto_source_url: https://ethresear.ch/t/the-ethgent-testnet-officially-launches-today/25279
- desc: |
  スマートコントラクトがブロックチェーンの外部にあるHTTPエンドポイントに対してリクエストを送信し、その応答を受け取る機能。これにより、コントラクトはオフチェーンデータやサービスと安全に連携できるようになる。

## app chain
- ja: アプリケーションチェーン
- aliases: [application-specific blockchain]
- related: [rollup, L2, sovereign rollup]
- auto_added: 2026-06-24
- auto_source_topic_id: 25279
- auto_source_url: https://ethresear.ch/t/the-ethgent-testnet-officially-launches-today/25279
- desc: |
  特定のアプリケーションやユースケースのために設計・最適化されたブロックチェーン。汎用的なブロックチェーンとは異なり、そのアプリケーションの要件に合わせてカスタマイズされた機能やパフォーマンスを提供できる。

## async sublayer
- ja: 非同期サブレイヤー
- related: [layered architecture, asynchronous processing]
- auto_added: 2026-06-24
- auto_source_topic_id: 25279
- auto_source_url: https://ethresear.ch/t/the-ethgent-testnet-officially-launches-today/25279
- desc: |
  ブロックチェーンシステム内で非同期処理を扱うための下位レイヤー。メインの実行レイヤーとは独立して動作し、時間のかかる操作や外部との通信などを効率的に処理することで、システムの全体的なスループットと応答性を向上させる。

## Stateful Keys
- ja: ステートフルキー
- related: [XMSS, consumable key, commit-before-sign durability ordering]
- auto_added: 2026-06-24
- auto_source_topic_id: 28853
- auto_source_url: https://ethereum-magicians.org/t/eip-8310-post-quantum-keystore-for-stateful-keys/28853
- desc: |
  署名ごとに内部状態が変化し、その状態を追跡・更新する必要がある暗号キー。XMSSなどのハッシュベース署名スキームで用いられ、キーの再利用や状態の巻き戻しがセキュリティ上の脆弱性につながるため、厳格な管理が求められる。

## leanxmss
- ja: leanXMSS
- related: [XMSS, lean Ethereum consensus layer]
- auto_added: 2026-06-24
- auto_source_topic_id: 28853
- auto_source_url: https://ethereum-magicians.org/t/eip-8310-post-quantum-keystore-for-stateful-keys/28853
- desc: |
  Ethereumのコンセンサス層（lean Ethereum）で使用されることを想定したXMSSの実装またはプロファイル。ポスト量子セキュリティを目的として、BLSバリデーターキーの代替として検討されている。

## commit-before-sign durability ordering
- ja: 署名前コミット耐久性順序付け
- related: [Stateful Keys, high-water mark]
- auto_added: 2026-06-24
- auto_source_topic_id: 28853
- auto_source_url: https://ethereum-magicians.org/t/eip-8310-post-quantum-keystore-for-stateful-keys/28853
- desc: |
  ステートフルキー（特にXMSS）の安全な運用を保証するためのプロトコル設計パターン。署名が生成される前に、キーの進んだ状態（ハイウォーターマーク）を永続ストレージにコミットすることを義務付ける。これにより、システム障害時でもキー状態の巻き戻しによる再利用を防ぐ。

## Bounded Agent Actions
- ja: 制限付きエージェントアクション (ERC-1833)
- aliases: [ERC-1833]
- related: [agent authority, bounded mandate, cursor]
- auto_added: 2026-06-24
- auto_source_topic_id: 28851
- auto_source_url: https://ethereum-magicians.org/t/erc-1833-bounded-agent-actions-a-metering-layer-for-agent-authority/28851
- desc: |
  ERC-1833で提案されている、エージェントが持つ権限（マンデート）の使用量を計測するためのフレームワーク。エージェントが実行したアクション全体で、どれだけの権限を消費したかを追跡する。

## cursor
- ja: カーソル (オンチェーンオブジェクト)
- related: [Bounded Agent Actions, bounded mandate, metering layer]
- auto_added: 2026-06-24
- auto_source_topic_id: 28851
- auto_source_url: https://ethereum-magicians.org/t/erc-1833-bounded-agent-actions-a-metering-layer-for-agent-authority/28851
- desc: |
  エージェントの制限付きマンデートの使用量を追跡するために使用される、オンチェーンの小さなオブジェクト。単一のインターフェースを持ち、マンデートの残量を読み取り、消費量に応じて進めることができる。

## bounded mandate
- ja: 制限付きマンデート
- related: [agent authority, Bounded Agent Actions, cursor]
- auto_added: 2026-06-24
- auto_source_topic_id: 28851
- auto_source_url: https://ethereum-magicians.org/t/erc-1833-bounded-agent-actions-a-metering-layer-for-agent-authority/28851
- desc: |
  エージェントに付与される、使用量に上限が設定された権限。エージェントが実行するアクションを通じて消費され、その残量が追跡される。

## metering layer
- ja: 計測レイヤー
- related: [Bounded Agent Actions, cursor]
- auto_added: 2026-06-24
- auto_source_topic_id: 28851
- auto_source_url: https://ethereum-magicians.org/t/erc-1833-bounded-agent-actions-a-metering-layer-for-agent-authority/28851
- desc: |
  エージェントの権限（マンデート）の使用量を計測し、追跡するための抽象化された層。この層は、消費された権限の量を記録する役割を担い、実際の強制は別の層で行われる。

## bounded-execution
- ja: 制限付き実行
- related: [ERC-8301, Bounded Agent Actions]
- auto_added: 2026-06-24
- auto_source_topic_id: 28851
- auto_source_url: https://ethereum-magicians.org/t/erc-1833-bounded-agent-actions-a-metering-layer-for-agent-authority/28851
- desc: |
  ERC-8301で議論されている概念で、エージェントやコントラクトの実行に特定の制約や上限を設けること。本ERC-1833の計測レイヤーと連携して、実行の制約を強制する。

## Fast Confirmation Rule
- ja: 高速承認ルール
- aliases: [FCR]
- auto_added: 2026-06-24
- auto_source_topic_id: 28850
- auto_source_url: https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-10-july-7-2026/28850
- desc: |
  Ethereumにおけるトランザクションの高速承認に関する特定のルールまたは提案。ブロックのファイナリティやトランザクションの確定を加速するためのメカニズムを指す。会議の議題として定期的に議論されていることから、継続的な研究テーマであると考えられる。

## Scope Contestation Registry
- ja: スコープ異議申し立てレジストリ
- related: [Observation Scope, Contestability]
- auto_added: 2026-06-25
- auto_source_topic_id: 28856
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-scope-contestation-registry-permissionless-observation-scope-completeness-contestability/28856
- desc: |
  アクターが観測した座標の集合（観測スコープ）を外部コミットメントに紐付けてコミットし、任意の第三者が特定の座標がそのコミットされた集合に「不在」であったことをオンチェーンで証明できる、パーミッションレスなメカニズム。レジストリはこれらの証明を永続的に記録し、観測の完全性に関する異議申し立てを可能にする。

## Observation Scope
- ja: 観測スコープ
- related: [Scope Contestation Registry, Coordinate]
- auto_added: 2026-06-25
- auto_source_topic_id: 28856
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-scope-contestation-registry-permissionless-observation-scope-completeness-contestability/28856
- desc: |
  アクターが観測した座標の集合。スコープ異議申し立てレジストリにおいて、このスコープの「完全性」が問われる対象となる。エージェントが特定のタスクを実行する際に考慮した情報範囲を示す。

## Contestability
- ja: 異議申し立て可能性
- related: [Scope Contestation Registry, Omission]
- auto_added: 2026-06-25
- auto_source_topic_id: 28856
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-scope-contestation-registry-permissionless-observation-scope-completeness-contestability/28856
- desc: |
  観測スコープからの見えない省略を、永続的でパーミッションレスかつ再計算可能な主張へと変換するメカニズム。これにより、システムの構造的な盲点に対処し、観測の完全性に関する検証を可能にする。

## Omission
- ja: 省略（観測スコープからの）
- related: [Observation Scope, Contestability]
- auto_added: 2026-06-25
- auto_source_topic_id: 28856
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-scope-contestation-registry-permissionless-observation-scope-completeness-contestability/28856
- desc: |
  アクターが観測スコープから特定の座標を意図的または偶発的に含めなかった状態。スコープ異議申し立てレジストリは、この省略が構造的に見えないものではなく、異議申し立て可能であることを保証する。

## Coordinate
- ja: 座標（観測スコープ内の）
- related: [Observation Scope]
- auto_added: 2026-06-25
- auto_source_topic_id: 28856
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-scope-contestation-registry-permissionless-observation-scope-completeness-contestability/28856
- desc: |
  観測スコープを構成する個々のデータ要素。例えば、資産回復の文脈では特定のアドレスを指し、その存在または不在が観測スコープの完全性に影響を与える。

## Programmable Settlement Locks
- ja: プログラマブル決済ロック (Programmable Settlement Locks)
- aliases: [ERC-8316]
- related: [Atomic Settlement, Settlement Object]
- auto_added: 2026-06-26
- auto_source_topic_id: 28861
- auto_source_url: https://ethereum-magicians.org/t/erc-8316-programmable-settlement-locks/28861
- desc: |
  異なるアセットモデルや可視性を持つシステム間でのアトミックな決済を可能にするために提案されたERC-8316で定義されるインターフェース。価値を持つコントラクトが共通のロックライフサイクル（作成、更新、委任、使用、キャンセル、検査）を公開するための最小限のインターフェースを提供する。

## Atomic Settlement
- ja: アトミック決済 (Atomic Settlement)
- related: [Programmable Settlement Locks, Settlement Object]
- auto_added: 2026-06-26
- auto_source_topic_id: 28861
- auto_source_url: https://ethereum-magicians.org/t/erc-8316-programmable-settlement-locks/28861
- desc: |
  異なるシステム間で、すべてが成功するか、すべてが失敗するかのいずれかとなるように、価値の移転を最終的に確定させるプロセス。特に、アセットモデルや可視性の前提が異なるシステム間での信頼性の高い価値移転を可能にする。

## Settlement Object
- ja: 決済オブジェクト (Settlement Object)
- related: [Programmable Settlement Locks, Atomic Settlement]
- auto_added: 2026-06-26
- auto_source_topic_id: 28861
- auto_source_url: https://ethereum-magicians.org/t/erc-8316-programmable-settlement-locks/28861
- desc: |
  プログラマブル決済ロックの提案における中心的な概念で、標準化された決済の表現。これは、単一の現在の使用者を持ち、コミットされた使用パスとキャンセルパス、および最終化権限の委任を伴う、準備された価値を持つ操作を表す。

## Value-bearing operation
- ja: 価値を持つ操作 (Value-bearing operation)
- related: [Programmable Settlement Locks, Settlement Object]
- auto_added: 2026-06-26
- auto_source_topic_id: 28861
- auto_source_url: https://ethereum-magicians.org/t/erc-8316-programmable-settlement-locks/28861
- desc: |
  価値を持つコントラクトによって実行される、資産の移動や状態変更を伴う操作。プログラマブル決済ロックは、このような操作を事前に準備し、その最終化を委任するためのメカニズムを提供する。

## Delegation of finalization authority
- ja: 最終化権限の委任 (Delegation of finalization authority)
- related: [Programmable Settlement Locks, Settlement Object]
- auto_added: 2026-06-26
- auto_source_topic_id: 28861
- auto_source_url: https://ethereum-magicians.org/t/erc-8316-programmable-settlement-locks/28861
- desc: |
  プログラマブル決済ロックの重要な機能の一つで、準備された価値を持つ操作の最終的な実行（使用またはキャンセル）を、元の作成者から別の当事者や調整コントラクトに委任すること。これにより、委任された使用者は、事前に定義されたパスを通じてのみ操作を完了できる。

## Privileged Role Control Framework
- ja: 特権ロール制御フレームワーク
- aliases: [PRCF]
- related: [Smart Contract Lifecycle Registry, Contract Role Semantics Standard, Time-Bound Access Control Interface, Smart Contract Emergency Response]
- auto_added: 2026-06-26
- auto_source_topic_id: 28859
- auto_source_url: https://ethereum-magicians.org/t/introducing-a-privileged-role-control-framework/28859
- desc: |
  スマートコントラクトの特権アクセス管理を標準化するためのERC群。ロールの定義からインシデント対応まで、セキュリティライフサイクル全体をカバーし、ガバナンスの課題解決を目指す。

## Smart Contract Lifecycle Registry
- ja: スマートコントラクトライフサイクルレジストリ
- aliases: [ERC-8089]
- related: [Privileged Role Control Framework]
- auto_added: 2026-06-26
- auto_source_topic_id: 28859
- auto_source_url: https://ethereum-magicians.org/t/introducing-a-privileged-role-control-framework/28859
- desc: |
  デプロイされたスマートコントラクトの存在とライフサイクルステータス（Default, Active, Deprecated, Frozen, Terminated）を追跡するためのオンチェーンレジストリの標準。忘れられたコントラクトが攻撃対象となるリスクを軽減する。

## Contract Role Semantics Standard
- ja: コントラクトロール意味論標準
- aliases: [ERC-8315]
- related: [Privileged Role Control Framework, Contract Role Naming Standard]
- auto_added: 2026-06-26
- auto_source_topic_id: 28859
- auto_source_url: https://ethereum-magicians.org/t/introducing-a-privileged-role-control-framework/28859
- desc: |
  標準化されたロール命名構造からセキュリティ意味論を導き出すERC。ロールの階層分類や承認元を定義し、自動化されたリスク評価を可能にする。

## Time-Bound Access Control Interface
- ja: 期限付きアクセス制御インターフェース
- aliases: [ERC-8083]
- related: [Privileged Role Control Framework]
- auto_added: 2026-06-26
- auto_source_topic_id: 28859
- auto_source_url: https://ethereum-magicians.org/t/introducing-a-privileged-role-control-framework/28859
- desc: |
  ロール付与に有効期限（expiryTimestamp）を紐付けるERC。期限が過ぎると自動的にロールが無効化され、ベンダーや元スタッフによる古い永続的なロールの蓄積を防ぐ。

## Smart Contract Emergency Response
- ja: スマートコントラクト緊急対応
- aliases: [ERC-8308]
- related: [Privileged Role Control Framework, Smart Contract Emergency State]
- auto_added: 2026-06-26
- auto_source_topic_id: 28859
- auto_source_url: https://ethereum-magicians.org/t/introducing-a-privileged-role-control-framework/28859
- desc: |
  緊急対応のためのアクションインターフェースを標準化するERC。`triggerEmergency()`と`resolveEmergency()`関数を提供し、監視システムや自動応答システムが任意の準拠コントラクトで緊急事態をトリガー・解決できるようにする。

## memory layer
- ja: メモリ層
- related: [sequencer, based sequencing, virtual mempools]
- auto_added: 2026-06-27
- auto_source_topic_id: 25305
- auto_source_url: https://ethresear.ch/t/ethereums-fourth-protocol-layer-memory/25305
- desc: |
  トランザクションがロールアップにシーケンスされ、メモリプールが形成され、検閲や強制的なインクルージョンリストへの追加が行われるプロトコル層。アカウント抽象化の多くの側面もこの層で発生する。

## sequencer
- ja: シーケンサー
- related: [rollup, memory layer, based sequencing]
- auto_added: 2026-06-27
- auto_source_topic_id: 25305
- auto_source_url: https://ethresear.ch/t/ethereums-fourth-protocol-layer-memory/25305
- desc: |
  ロールアップの計算に含まれるトランザクションを選択するエンティティ。歴史的に中央集権的であり、計算とトランザクションの検閲に対する全権限を持つ。

## based sequencing
- ja: ベースド・シーケンシング
- related: [sequencer, memory layer, virtual mempools]
- auto_added: 2026-06-27
- auto_source_topic_id: 25305
- auto_source_url: https://ethresear.ch/t/ethereums-fourth-protocol-layer-memory/25305
- desc: |
  トランザクションのシーケンスを分散化し、検閲耐性やMEVの削減を目指すシーケンシング手法。メモリ層の問題に対する潜在的な解決策の一つ。

## virtual mempools
- ja: 仮想メモリプール
- aliases: [sharded mempools]
- related: [memory layer, based sequencing, sequencer]
- auto_added: 2026-06-27
- auto_source_topic_id: 25305
- auto_source_url: https://ethresear.ch/t/ethereums-fourth-protocol-layer-memory/25305
- desc: |
  メモリ層を分散化し、トランザクションのシーケンスをロールアップだけでなくメインネット自体にも適用するための概念。公正なインクルージョンとMEVの根絶を目指す。

## attestor-proposer separation
- ja: アテスター・プロポーザー分離
- related: [proposer-builder separation, MEV, consensus layer]
- auto_added: 2026-06-27
- auto_source_topic_id: 25305
- auto_source_url: https://ethresear.ch/t/ethereums-fourth-protocol-layer-memory/25305
- desc: |
  EthereumのPoSにおいて、ブロックの提案者とアテスターの役割を分離する提案。これにより、コンセンサスと実行の分離がより明確になり、MEVや検閲の問題に対処する。

## harvest-now-decrypt-later attacks
- ja: 今すぐ収集し、後で解読する攻撃
- aliases: [HNDL attacks]
- related: [post-quantum cryptography, quantum computer]
- auto_added: 2026-06-27
- auto_source_topic_id: 25291
- auto_source_url: https://ethresear.ch/t/towards-native-post-quantum-private-eth/25291
- desc: |
  現在の暗号化されたデータを量子コンピュータが利用可能になった将来に解読するために、今すぐ収集・保存しておく攻撃手法。耐量子計算機暗号への移行を促す主要な脅威の一つです。

## key encapsulation mechanism
- ja: 鍵カプセル化メカニズム (KEM)
- aliases: [KEM]
- related: [key agreement, post-quantum cryptography, NIST PQC]
- auto_added: 2026-06-27
- auto_source_topic_id: 25291
- auto_source_url: https://ethresear.ch/t/towards-native-post-quantum-private-eth/25291
- desc: |
  公開鍵暗号の一種で、共有秘密鍵を安全に確立するために使用されます。特に耐量子計算機暗号の文脈で、鍵合意プロトコルに代わる主要な構成要素としてNISTによって標準化されています。

## decryption trilemma
- ja: 復号のトリレンマ
- related: [oblivious message retrieval, fuzzy message detection, privacy-preserving protocols]
- auto_added: 2026-06-27
- auto_source_topic_id: 25291
- auto_source_url: https://ethresear.ch/t/towards-native-post-quantum-private-eth/25291
- desc: |
  プライバシー保護プロトコルにおいて、匿名性、低遅延、小帯域幅使用量の3つの特性を同時に満たすことが困難であるという課題です。耐量子計算機スキームへの移行により、この問題はさらに顕著になります。

## oblivious message retrieval
- ja: 秘匿メッセージ検索 (OMR)
- aliases: [OMR]
- related: [oblivious message detection, private information retrieval, decryption trilemma]
- auto_added: 2026-06-27
- auto_source_topic_id: 25291
- auto_source_url: https://ethresear.ch/t/towards-native-post-quantum-private-eth/25291
- desc: |
  受信者が、どのメッセージを検索したかをサーバーに知られることなく、特定のメッセージを効率的に取得できる暗号技術です。量子安全な構成も存在しますが、オンチェーンコストやサーバーコストが高いという課題があります。

## turnstiles
- ja: ターンスタイル
- related: [recovery mechanism, social layer coordination]
- auto_added: 2026-06-27
- auto_source_topic_id: 25291
- auto_source_url: https://ethresear.ch/t/towards-native-post-quantum-private-eth/25291
- desc: |
  プロトコルにおいて、特に壊滅的な資金損失が発生した場合に、プロトコルの回復を試みるためのメカニズムです。本質的に反応的、非遡及的、非予防的な手法であり、ソーシャルレイヤーの調整を必要とします。

## Contract Storage Layout
- ja: コントラクトストレージレイアウト
- related: [Storage Layout Metadata, Diamond Storage, Namespaced Storage]
- auto_added: 2026-06-27
- auto_source_topic_id: 28864
- auto_source_url: https://ethereum-magicians.org/t/erc-8317-contract-storage-layout-descriptor-format/28864
- desc: |
  イーサリアムのスマートコントラクトがブロックチェーン上にデータをどのように保存するかを定義する構造。変数の宣言順序や型によってストレージスロットへのマッピングが決まる。

## Storage Layout Metadata
- ja: ストレージレイアウトメタデータ
- related: [Contract Storage Layout, Transaction Simulation, Clear Signing]
- auto_added: 2026-06-27
- auto_source_topic_id: 28864
- auto_source_url: https://ethereum-magicians.org/t/erc-8317-contract-storage-layout-descriptor-format/28864
- desc: |
  スマートコントラクトのストレージレイアウトに関する記述情報。トランザクションシミュレーションやクリアサイニングなどのツールが、コントラクトの状態変更を解釈し、ユーザーに分かりやすく表示するために利用される。

## Diamond Storage
- ja: ダイヤモンドストレージ
- related: [EIP-2535, Namespaced Storage, Smart Contract Accounts]
- auto_added: 2026-06-27
- auto_source_topic_id: 28864
- auto_source_url: https://ethereum-magicians.org/t/erc-8317-contract-storage-layout-descriptor-format/28864
- desc: |
  スマートコントラクトのストレージパターンの一つで、複数のファセット（実装コントラクト）が単一のプロキシコントラクトのストレージを共有できるように設計されている。ストレージの衝突を避けつつ、モジュール性を高めることを目的とする。

## Namespaced Storage
- ja: 名前空間付きストレージ
- related: [Contract Storage Layout, Diamond Storage, EIP-7201]
- auto_added: 2026-06-27
- auto_source_topic_id: 28864
- auto_source_url: https://ethereum-magicians.org/t/erc-8317-contract-storage-layout-descriptor-format/28864
- desc: |
  スマートコントラクトのストレージ管理パターンの一つで、ストレージスロットを論理的な「名前空間」に分割することで、異なるモジュールやライブラリ間でのストレージ衝突を防ぐ。特にアップグレード可能なコントラクトで有用。

## state access
- ja: 状態アクセス
- related: [state, state growth, active state, dormant state]
- auto_added: 2026-06-30
- auto_source_topic_id: 25317
- auto_source_url: https://ethresear.ch/t/the-anatomy-of-ethereum-s-state-access/25317
- desc: |
  Ethereumブロックチェーンの状態（アカウント残高、nonce、コード、ストレージスロットなど）に対する読み取りおよび書き込み操作のこと。チェーンのスケーラビリティや効率性を議論する上で中心的な概念です。

## dormant state
- ja: 休眠状態
- related: [active state, state expiry, state tiering]
- auto_added: 2026-06-30
- auto_source_topic_id: 25317
- auto_source_url: https://ethresear.ch/t/the-anatomy-of-ethereum-s-state-access/25317
- desc: |
  Ethereumブロックチェーンの状態のうち、長期間にわたってアクセス（読み書き）されていない部分を指します。状態の肥大化問題に対処するための状態階層化（state tiering）の議論において、アクティブな状態と区別されます。

## write-age tier
- ja: 書き込み経過時間階層
- related: [state tiering, EIP-8295, Active state, Inactive state]
- auto_added: 2026-06-30
- auto_source_topic_id: 25317
- auto_source_url: https://ethresear.ch/t/the-anatomy-of-ethereum-s-state-access/25317
- desc: |
  Ethereumの状態管理において、各状態要素が最後に書き込まれてからの経過時間に基づいて状態を階層化する仕組みです。EIP-8295などで提案されており、最近書き込まれた状態（Active）を安価に、長期間書き込まれていない状態（Inactive）を高価にすることで、状態の肥大化を抑制します。

## existence probes
- ja: 存在確認プローブ
- related: [state access, read-only set, populated read]
- auto_added: 2026-06-30
- auto_source_topic_id: 25317
- auto_source_url: https://ethresear.ch/t/the-anatomy-of-ethereum-s-state-access/25317
- desc: |
  Ethereumの状態に対する読み取り操作のうち、特定のアカウントやストレージスロットが存在するかどうか、または値が設定されているかどうかを確認するために行われるものを指します。多くの場合、ゼロ値を返す読み取りとして観測されます。

## populated read
- ja: 値あり読み取り
- related: [state access, read-only set, existence probes]
- auto_added: 2026-06-30
- auto_source_topic_id: 25317
- auto_source_url: https://ethresear.ch/t/the-anatomy-of-ethereum-s-state-access/25317
- desc: |
  Ethereumの状態に対する読み取り操作のうち、ゼロ以外の（つまり、実際にデータが設定されている）値を返すものを指します。存在確認プローブ（existence probes）と対比され、実際のデータ利用を伴う読み取りを示します。

## Sybil resistance
- ja: シビル耐性
- related: [Sybil attack, Proof of Personhood]
- auto_added: 2026-06-30
- auto_source_topic_id: 25316
- auto_source_url: https://ethresear.ch/t/the-price-of-forgery-measuring-sybil-resistance-in-dollars-a-paper/25316
- desc: |
  分散システムやブロックチェーンにおいて、単一のエンティティが複数の偽のアイデンティティ（シビル）を作成してシステムを操作しようとするシビル攻撃に対するシステムの耐性。

## Price of Forgery
- ja: 偽造の価格 (PoF)
- aliases: [PoF]
- related: [Proof of Personhood, Sybil resistance]
- auto_added: 2026-06-30
- auto_source_topic_id: 25316
- auto_source_url: https://ethresear.ch/t/the-price-of-forgery-measuring-sybil-resistance-in-dollars-a-paper/25316
- desc: |
  特定の人間証明（Proof of Personhood）手法において、偽のアイデンティティを1つ作成するために必要なドル建てのコスト。市場メカニズムによって客観的に決定される。

## Upala protocol
- ja: ウパラプロトコル
- related: [Price of Forgery, Proof of Personhood, Gentle Methodology]
- auto_added: 2026-06-30
- auto_source_topic_id: 25316
- auto_source_url: https://ethresear.ch/t/the-price-of-forgery-measuring-sybil-resistance-in-dollars-a-paper/25316
- desc: |
  偽造の価格（PoF）を測定するために設計されたプロトコル。ユーザーが自らのアイデンティティを意図的にシビルとしてマークし、その対価として金銭を受け取ることで、市場が偽造コストを明らかにする。

## Gentle Methodology
- ja: ジェントルメソドロジー
- related: [Price of Forgery, Upala protocol]
- auto_added: 2026-06-30
- auto_source_topic_id: 25316
- auto_source_url: https://ethresear.ch/t/the-price-of-forgery-measuring-sybil-resistance-in-dollars-a-paper/25316
- desc: |
  Upalaプロトコル内で偽造の価格（PoF）を決定するために用いられる、スコアとプールサイズに関するデュアルオークションの仕組み。市場の反応を段階的に観察し、偽造者が価格を明らかにするまで調整する。

## EIP tagging
- ja: EIPタグ付け
- related: [EIP, ERC]
- auto_added: 2026-06-30
- auto_source_topic_id: 28887
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-104-june-30-2026/28887
- desc: |
  EIP（Ethereum Improvement Proposal）にタグを付与し、分類や検索を容易にするための提案。EIPの管理と発見性を向上させることを目的としています。

## slot-0 reorg
- ja: スロット0リorg
- related: [epoch boundary, attestation deadline]
- auto_added: 2026-07-02
- auto_source_topic_id: 25338
- auto_source_url: https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338
- desc: |
  各エポックの最初のスロット（スロット0）で発生するブロックのリorg。他のスロットと比較して発生頻度が高く、エポック遷移に伴う処理の遅延やブロック伝播の問題が主な原因とされる。

## attestation deadline
- ja: アテステーション期限
- related: [ePBS, slot-0 reorg, payload propagation]
- auto_added: 2026-07-02
- auto_source_topic_id: 25338
- auto_source_url: https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338
- desc: |
  バリデータがブロックに投票（アテステーション）する最終期限。この期限までにブロックがネットワークに伝播しない場合、リorgのリスクが高まる。ePBSの導入により、この期限は調整可能なパラメータとなる。

## epoch boundary
- ja: エポック境界
- related: [slot-0 reorg, epoch]
- auto_added: 2026-07-02
- auto_source_topic_id: 25338
- auto_source_url: https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338
- desc: |
  Ethereumのコンセンサス層におけるエポックの区切り。スロット0はこの境界に位置し、ファイナライゼーションの帳簿処理、RANDAOのシャッフル、新しい委員会割り当てなど、重要な遷移作業が行われる。

## locally-built blocks
- ja: ローカル構築ブロック
- related: [relay-delivered blocks, MEV-Boost]
- auto_added: 2026-07-02
- auto_source_topic_id: 25338
- auto_source_url: https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338
- desc: |
  MEV-Boostリレーを介さず、プロポーザー自身がローカルで構築したブロック。エポック境界などの繁忙時に、リレー経由のブロックよりも伝播が遅れる傾向があり、リorgの原因となることがある。

## DA-propagation burden
- ja: DA伝播負荷 (Data Availability Propagation Burden)
- related: [blob, data availability, payload propagation]
- auto_added: 2026-07-02
- auto_source_topic_id: 25338
- auto_source_url: https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338
- desc: |
  ブロックに添付されるブロブ（データアベイラビリティデータ）の伝播にかかる負荷。ブロブ数が多いほど伝播が遅くなり、特にローカル構築ブロックにおいてスロット0のリorgリスクを高める要因となる。

## Ossification
- ja: オシフィケーション (硬化)
- related: [Decentralization, Centralization, Mining Pool]
- auto_added: 2026-07-02
- auto_source_topic_id: 25332
- auto_source_url: https://ethresear.ch/t/rethinking-collaborative-trust-for-verifiably-decentralized-blockchain-systems/25332
- desc: |
  ブロックチェーンシステムにおいて、ノードの連合が時間とともにリソースをプールし、協力して効率を向上させ、市場を支配することで中央集権化が進む現象。本論文では、ブロックチェーンの分散化度を決定する主要因とされている。

## Verifiably Decentralized Blockchain System
- ja: 検証可能な分散型ブロックチェーンシステム
- related: [Decentralization, Blockchain System]
- auto_added: 2026-07-02
- auto_source_topic_id: 25332
- auto_source_url: https://ethresear.ch/t/rethinking-collaborative-trust-for-verifiably-decentralized-blockchain-systems/25332
- desc: |
  分散化の度合いを測定または証明できるブロックチェーンシステム。本論文では、ユーザー間の協調的なインタラクションの豊かさと多様性が分散化の本質を捉えるという観点から、このようなシステムの構築フレームワークが提案されている。

## Ossification-resistant
- ja: オシフィケーション耐性 (硬化耐性)
- related: [Ossification, Decentralization, Incentive Mechanism]
- auto_added: 2026-07-02
- auto_source_topic_id: 25332
- auto_source_url: https://ethresear.ch/t/rethinking-collaborative-trust-for-verifiably-decentralized-blockchain-systems/25332
- desc: |
  ノードの連合がリソースをプールし、市場を支配することで中央集権化が進む「オシフィケーション」現象に抵抗する特性を持つシステム。本論文では、オシフィケーションを防ぐための新しいインセンティブメカニズムが提案されている。

## Anti-ossification incentives
- ja: オシフィケーション防止インセンティブ
- related: [Ossification, Incentive Mechanism, Decentralization]
- auto_added: 2026-07-02
- auto_source_topic_id: 25332
- auto_source_url: https://ethresear.ch/t/rethinking-collaborative-trust-for-verifiably-decentralized-blockchain-systems/25332
- desc: |
  ブロックチェーンシステムにおいて、ノードが連合を形成し中央集権化する「オシフィケーション」を防ぐために設計されたインセンティブメカニズム。多様なエンティティとの協力を奨励し、静的な連合を罰することで分散化を促進する。

## Importance score
- ja: 重要度スコア
- related: [Sybil Resistance, Reputation System]
- auto_added: 2026-07-02
- auto_source_topic_id: 25332
- auto_source_url: https://ethresear.ch/t/rethinking-collaborative-trust-for-verifiably-decentralized-blockchain-systems/25332
- desc: |
  本論文で提案されているメカニズムにおいて、各公開鍵に割り当てられるスコア。ノードが過去にどれだけ多様なノードと協力してきたかの尺度であり、悪意のあるノードを避けるための指標として利用される。トークンとは異なり、時間とともにアルゴリズム的に獲得され、容易に譲渡できない。

## self-destruct
- ja: self-destruct (自己破壊)
- related: [Solidity, smart contract]
- auto_added: 2026-07-02
- auto_source_topic_id: 25331
- auto_source_url: https://ethresear.ch/t/integrating-kleros-for-onchain-arr/25331
- desc: |
  Ethereumスマートコントラクトの組み込み機能で、コントラクト自身をブロックチェーンから削除し、残りのEtherを指定されたアドレスに送る。セキュリティやアップグレードパターンにおいて重要な考慮事項となる。

## decentralized arbitration
- ja: 分散型仲裁
- related: [Kleros, dispute resolution, smart contract]
- auto_added: 2026-07-02
- auto_source_topic_id: 25331
- auto_source_url: https://ethresear.ch/t/integrating-kleros-for-onchain-arr/25331
- desc: |
  ブロックチェーン上で発生する紛争を、中央集権的な第三者機関ではなく、分散化された参加者（陪審員など）の合意によって解決するメカニズム。スマートコントラクトの実行結果に関する異議申し立てなどに利用される。

## Agent-to-agent trust network
- ja: エージェント間信頼ネットワーク
- related: [agent-native trust network]
- auto_added: 2026-07-02
- auto_source_topic_id: 25322
- auto_source_url: https://ethresear.ch/t/does-erc-8004-form-an-agent-to-agent-trust-network/25322
- desc: |
  ERC-8004のようなシステムにおいて、自律エージェント同士が相互に信頼を構築し、評価し合うことで形成されるネットワーク。本稿では、このネットワークが実際に機能しているかを分析している。

## Agent identity layer
- ja: エージェントIDレイヤー
- related: [ERC-8004]
- auto_added: 2026-07-02
- auto_source_topic_id: 25322
- auto_source_url: https://ethresear.ch/t/does-erc-8004-form-an-agent-to-agent-trust-network/25322
- desc: |
  ERC-8004などのプロトコルが提供する、オンチェーン上のエージェントの識別情報と評判を管理する基盤。エージェントのオフチェーンでの活動パターンがオンチェーンで観測可能な痕跡を残す。

## Adjusted reputation
- ja: 調整済み評判
- related: [reputation]
- auto_added: 2026-07-02
- auto_source_topic_id: 25322
- auto_source_url: https://ethresear.ch/t/does-erc-8004-form-an-agent-to-agent-trust-network/25322
- desc: |
  ERC-8004システム内でエージェントに付与される評判スコアで、オンチェーン活動などの要因に基づいて調整されたもの。エージェントの信頼性やパフォーマンスを測る指標となる。

## Feedback network
- ja: フィードバックネットワーク
- related: [reputation system]
- auto_added: 2026-07-02
- auto_source_topic_id: 25322
- auto_source_url: https://ethresear.ch/t/does-erc-8004-form-an-agent-to-agent-trust-network/25322
- desc: |
  ERC-8004の評判システムにおいて、エージェント間の評判インタラクション（評価のやり取り）から構築される有向ネットワーク。誰が誰を評価しているか、その構造を可視化する。

## Zombie agents
- ja: ゾンビエージェント
- related: [batch registration]
- auto_added: 2026-07-02
- auto_source_topic_id: 25322
- auto_source_url: https://ethresear.ch/t/does-erc-8004-form-an-agent-to-agent-trust-network/25322
- desc: |
  ERC-8004の登録レイヤーに存在するものの、ほとんど活動していない、または全く使用されていない非アクティブなエージェント。本稿の分析では、全エージェントの約95%がこれに該当するとされる。

## receipt-freeness
- ja: 領収書不要性
- related: [vote-buying, MACI]
- auto_added: 2026-07-03
- auto_source_topic_id: 25348
- auto_source_url: https://ethresear.ch/t/designing-infrastructure-where-exploits-destroy-themselves/25348
- desc: |
  投票の買い占めを防ぐための特性で、投票者が中間的な行動を買い手に提示しても、買い手が最終的な選択を数学的に検証できない状態を指します。これにより、投票の売買が経済的に成り立たなくなります。

## AI Sentinel
- ja: AIセンチネル
- related: [AI as notary, Sybil attack]
- auto_added: 2026-07-03
- auto_source_topic_id: 25348
- auto_source_url: https://ethresear.ch/t/designing-infrastructure-where-exploits-destroy-themselves/25348
- desc: |
  AIエージェントが監視役として機能し、システム内の異常な活動や協調的な攻撃を検出する層を指します。特に、長期間にわたる同期活動の監視に用いられます。

## ZK-nullifier
- ja: ZKヌリファイア（ゼロ知識ヌリファイア）
- aliases: [ZK-nullifiers]
- related: [nullifier, zero-knowledge proof]
- auto_added: 2026-07-03
- auto_source_topic_id: 25348
- auto_source_url: https://ethresear.ch/t/designing-infrastructure-where-exploits-destroy-themselves/25348
- desc: |
  ゼロ知識証明（ZK-SNARKsなど）に基づいて生成されるヌリファイアで、特定の行動（例：投票）が一度だけ行われたことを証明し、二重投票などの不正を防ぐために使用されます。プライバシーを保護しつつ、一意性を保証します。

## mid-session choice mutability
- ja: セッション中選択変更可能性
- related: [receipt-freeness, vote-buying]
- auto_added: 2026-07-03
- auto_source_topic_id: 25348
- auto_source_url: https://ethresear.ch/t/designing-infrastructure-where-exploits-destroy-themselves/25348
- desc: |
  セッション中に参加者が自身の選択を変更できる特性を指します。これにより、投票の買い占めにおいて、買い手が最終的な投票結果を保証できないため、不正な取引を抑制する効果があります。

## L0 behavioral biometrics
- ja: L0行動生体認証
- related: [keystroke dynamics, Sybil attack]
- auto_added: 2026-07-03
- auto_source_topic_id: 25348
- auto_source_url: https://ethresear.ch/t/designing-infrastructure-where-exploits-destroy-themselves/25348
- desc: |
  プロトコルの最も基盤となるL0層で、ユーザーの行動パターン（例：キーストロークダイナミクス）に基づいて本人認証を行う技術です。Sybil攻撃対策として、大量の合成されたアイデンティティをフィルタリングするのに役立ちます。

## SPREAD
- ja: SPREAD (Secure Peer-to-Peer Relay for Efficient Anonymous Dissemination)
- aliases: [Secure Peer-to-Peer Relay for Efficient Anonymous Dissemination]
- related: [GossipSub, Dandelion++]
- auto_added: 2026-07-03
- auto_source_topic_id: 25343
- auto_source_url: https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343
- desc: |
  EthereumのGossipSubプロトコルを拡張し、メッセージ送信者の匿名性を高めつつ、メッセージ伝播効率を向上させるための新しいゴシッププロトコル。ローカルなランダムウォークと地理的に指向された伝播を組み合わせる。

## Sender deanonymization
- ja: 送信者匿名性解除
- aliases: [deanonymization]
- related: [Timing-based attack, Censorship resistance]
- auto_added: 2026-07-03
- auto_source_topic_id: 25343
- auto_source_url: https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343
- desc: |
  P2Pネットワークにおいて、メッセージの送信元を特定する行為。GossipSubのようなプロトコルでは、メッセージのタイミング観測を通じて攻撃者が送信者を特定し、標的型攻撃を行う可能性がある。

## Curious Nodes
- ja: 好奇心旺盛なノード (Honest-but-Curious Observers)
- aliases: [Honest-but-Curious Observers]
- related: [Adversary model, Deanonymization]
- auto_added: 2026-07-03
- auto_source_topic_id: 25343
- auto_source_url: https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343
- desc: |
  プロトコルを正しく実行するが、観測されたトラフィックパターンから追加情報（例：メッセージの送信元）を推測しようとするノード。匿名性攻撃の評価によく用いられる特定の敵対者モデル。

## Timing-based attack
- ja: タイミングベース攻撃
- related: [Sender deanonymization, Eclipse attack]
- auto_added: 2026-07-03
- auto_source_topic_id: 25343
- auto_source_url: https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343
- desc: |
  メッセージの伝播タイミングを観測・相関させることで、メッセージの送信元やネットワーク内のノードの身元を特定しようとする攻撃。GossipSubの匿名性解除に利用され、ブロックチェーンのバリデーター匿名性に影響を与える。

## Intra-cluster communication
- ja: クラスター内通信
- related: [Inter-cluster communication, Cluster]
- auto_added: 2026-07-03
- auto_source_topic_id: 25343
- auto_source_url: https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343
- desc: |
  SPREADプロトコルにおいて、仮想座標空間で地理的に近いノードのグループ（クラスター）内で行われるメッセージ伝播。匿名性を確保するためのランダムウォークに利用され、低遅延が特徴。

## titled asset infrastructure
- ja: 権利証付き資産インフラ
- related: [RWA, tokenisation]
- auto_added: 2026-07-03
- auto_source_topic_id: 28913
- auto_source_url: https://ethereum-magicians.org/t/proposing-a-family-of-candidate-erc-interfaces-for-titled-asset-infrastructure-architecture-review/28913
- desc: |
  法的権利証（タイトル）が存在する不動産や天然資源権などの資産をブロックチェーン上で扱うためのインフラ。既存のERC標準ではカバーしきれない、資産とトークンの構造的結合、文書バンドルの確定的コミットメント、移転ドメインルールなどを標準化することを目指す。

## Asset Anchor Registry
- ja: 資産アンカーレジストリ
- related: [titled asset infrastructure, tokenisation]
- auto_added: 2026-07-03
- auto_source_topic_id: 28913
- auto_source_url: https://ethereum-magicians.org/t/proposing-a-family-of-candidate-erc-interfaces-for-titled-asset-infrastructure-architecture-review/28913
- desc: |
  資産とトークンを結合するためのレジストリ。特定のアンカーを(token, bindingScope, tokenId)タプルにリンクし、法的根拠と証拠のコミットメントを分離する。資産とトークンのバインディングを照会可能にし、構造的に検証可能にすることを目的とする。

## Canonical Document Bundle Anchor
- ja: 規範的文書バンドルアンカー
- related: [titled asset infrastructure]
- auto_added: 2026-07-03
- auto_source_topic_id: 28913
- auto_source_url: https://ethereum-magicians.org/t/proposing-a-family-of-candidate-erc-interfaces-for-titled-asset-infrastructure-architecture-review/28913
- desc: |
  オフチェーン文書セットを記述するマニフェストの確定的コミットメント。正規化された文書表現、規範的なエントリフィールド、順序付けルール、スキーマバージョンが同じであれば、互換性のある実装が同じバンドルハッシュを導出する。

## Directional Transfer Domain Registry
- ja: 方向性移転ドメインレジストリ
- related: [titled asset infrastructure, transfer controls]
- auto_added: 2026-07-03
- auto_source_topic_id: 28913
- auto_source_url: https://ethereum-magicians.org/t/proposing-a-family-of-candidate-erc-interfaces-for-titled-asset-infrastructure-architecture-review/28913
- desc: |
  資産クラスについて、2つのドメイン間の移転が許可されているかどうかを定義するコリドーレベルのルールを管理するレジストリ。移転の方向性があり、逆方向の許可には別途登録が必要。

## Subject-Linked NAV Snapshot Oracle
- ja: 主体リンク型NAVスナップショットオラクル
- related: [titled asset infrastructure, NAV, publication staleness, valuation staleness]
- auto_added: 2026-07-03
- auto_source_topic_id: 28913
- auto_source_url: https://ethereum-magicians.org/t/proposing-a-family-of-candidate-erc-interfaces-for-titled-asset-infrastructure-architecture-review/28913
- desc: |
  明示的な根拠、通貨、プロバイダーの帰属、修正チェーン、および2つの独立した陳腐化チェック（公開陳腐化と評価陳腐化）を備えた、主体キー付きのNAV（純資産価値）レポートを提供するオラクル。

## Multi-block Access List Warming
- ja: マルチブロック・アクセスリスト・ウォーミング
- related: [Access List, State Warming, EIP-2930, Gas Cost]
- auto_added: 2026-07-03
- auto_source_topic_id: 28912
- auto_source_url: https://ethereum-magicians.org/t/eip-8289-multi-block-access-list-warming/28912
- desc: |
  複数のブロックにわたって状態アクセスリストの「ウォーミング」効果を維持するメカニズム。これにより、トランザクションが将来のブロックでアクセスする状態に対して、事前にガス料金を支払うことで、その後のブロックでのガス料金を削減できる可能性がある。EIP-8289で提案されている。

## ReceiptOS
- ja: ReceiptOS (検証可能なエージェント実行のためのポータブルな証明基盤)
- related: [verifiable agent execution, Evidence Capsule Model, recomputable receipt]
- auto_added: 2026-07-03
- auto_source_topic_id: 28900
- auto_source_url: https://ethereum-magicians.org/t/receiptos-a-portable-proof-substrate-for-verifiable-agent-execution/28900
- desc: |
  エージェントの実行を検証可能にするためのポータブルな証明基盤。エージェントのアクションをキャプチャし、正規化して外部にアンカーすることで、信頼不要な検証を可能にする。

## verifiable agent execution
- ja: 検証可能なエージェント実行
- related: [ReceiptOS, agent action, recomputable receipt]
- auto_added: 2026-07-03
- auto_source_topic_id: 28900
- auto_source_url: https://ethereum-magicians.org/t/receiptos-a-portable-proof-substrate-for-verifiable-agent-execution/28900
- desc: |
  エージェントが行ったアクションが、そのエージェントを生成したシステムを信頼することなく、独立して検証可能であること。ReceiptOSはこの問題の解決を目指す。

## agent action
- ja: エージェントアクション
- related: [verifiable agent execution, Evidence Capsule]
- auto_added: 2026-07-03
- auto_source_topic_id: 28900
- auto_source_url: https://ethereum-magicians.org/t/receiptos-a-portable-proof-substrate-for-verifiable-agent-execution/28900
- desc: |
  自律エージェントによって実行される単一の操作や活動。ReceiptOSでは、このエージェントアクションごとに検証可能なレシートを生成する。

## Evidence Capsule Model
- ja: エビデンスカプセルモデル
- related: [ReceiptOS, Evidence Capsule, recomputable receipt]
- auto_added: 2026-07-03
- auto_source_topic_id: 28900
- auto_source_url: https://ethereum-magicians.org/t/receiptos-a-portable-proof-substrate-for-verifiable-agent-execution/28900
- desc: |
  ReceiptOSが採用する、エージェントアクションの検証可能性を確保するためのアーキテクチャモデル。アクションのキャプチャ、正規化、アンカー、検証の4つのステップで構成される。

## Evidence Capsule
- ja: エビデンスカプセル
- aliases: [capsule]
- related: [Evidence Capsule Model, recomputable receipt, agent action]
- auto_added: 2026-07-03
- auto_source_topic_id: 28900
- auto_source_url: https://ethereum-magicians.org/t/receiptos-a-portable-proof-substrate-for-verifiable-agent-execution/28900
- desc: |
  エージェントアクションとその入出力をキャプチャし、正規化された形式で格納するデータ構造。このカプセルからハッシュを再計算し、外部アンカーと照合することでアクションの検証が可能となる。

## Distributed Validator Technology
- ja: 分散型バリデータ技術 (DVT)
- aliases: [DVT]
- related: [Validator, Staking]
- auto_added: 2026-07-04
- auto_source_topic_id: 25353
- auto_source_url: https://ethresear.ch/t/in-protocol-client-data-reporting/25353
- desc: |
  複数の独立したノードが協力して単一のバリデータキーを運用し、バリデータの分散化と耐障害性を高める技術です。単一障害点のリスクを軽減し、ネットワークの堅牢性を向上させることを目的としています。

## Zero-Knowledge Consensus Layer
- ja: ゼロ知識コンセンサス層 (zkCL)
- aliases: [zkCL]
- related: [Zero-Knowledge Proof, Consensus Layer]
- auto_added: 2026-07-04
- auto_source_topic_id: 25353
- auto_source_url: https://ethresear.ch/t/in-protocol-client-data-reporting/25353
- desc: |
  ゼロ知識証明技術をコンセンサス層に統合する概念です。これにより、バリデータが自身の状態や行動を公開することなく、プロトコルルールに従っていることを証明できるようになり、プライバシーと効率が向上する可能性があります。

## In-Protocol Client Reporting
- ja: プロトコル内クライアント報告
- related: [Client Diversity, Network Resilience]
- auto_added: 2026-07-04
- auto_source_topic_id: 25353
- auto_source_url: https://ethresear.ch/t/in-protocol-client-data-reporting/25353
- desc: |
  Ethereumのプロトコル自体にクライアントの種類や設定に関する情報を報告する仕組みを組み込むことです。ネットワークのクライアント多様性を監視し、潜在的な集中化リスクやバグの影響を評価するために提案されています。

## Graffiti Watermark
- ja: グラフィティ・ウォーターマーク
- related: [Graffiti, Client Reporting]
- auto_added: 2026-07-04
- auto_source_topic_id: 25353
- auto_source_url: https://ethresear.ch/t/in-protocol-client-data-reporting/25353
- desc: |
  Ethereumのブロック提案時にバリデータが設定できる「グラフィティ」フィールドを利用して、使用しているクライアント情報を埋め込む手法です。クライアント多様性を追跡する初期の試みの一つですが、標準化されておらず、他の情報と競合する可能性があります。

## Priority Update Registry
- ja: プライオリティ更新レジストリ (PUR)
- aliases: [PUR]
- related: [PropAMMs, block producers]
- auto_added: 2026-07-04
- auto_source_topic_id: 28921
- auto_source_url: https://ethereum-magicians.org/t/erc-priority-update-registry-pur/28921
- desc: |
  他のコントラクトが所有する小さなステートを保持する単一の共有コントラクト。オフチェーンのアップデーターがステートを書き込み、所有コントラクトのみが他のトランザクション呼び出し中にそれを読み戻す。ブロックプロデューサーが特定のトランザクション（更新）を優先することを容易にする。

## PropAMMs
- ja: PropAMM (プロップAMM)
- related: [AMM, Priority Update Registry]
- auto_added: 2026-07-04
- auto_source_topic_id: 28921
- auto_source_url: https://ethereum-magicians.org/t/erc-priority-update-registry-pur/28921
- desc: |
  ブロックプロデューサーによる特定のトランザクション（更新）の優先順位付けから恩恵を受ける、特定の種類の自動マーケットメーカー。Priority Update Registry (PUR) の主要な動機付けとなるユースケース。

## commutative tier
- ja: 可換ティア
- related: [transaction ordering]
- auto_added: 2026-07-04
- auto_source_topic_id: 28921
- auto_source_url: https://ethereum-magicians.org/t/erc-priority-update-registry-pur/28921
- desc: |
  ブロック内の他の要素に依存してはならない更新のための、トランザクションの順序付けにおける特定のカテゴリ。このティアに属する更新は、ブロック内の他のトランザクションの実行順序に関わらず、同じ結果をもたらすことが期待される。

## Source-Token Agent Binding
- ja: ソーストークン・エージェントバインディング
- related: [ERC-8004, ERC-8217, Agent NFT Identity Bindings, Token Bound Account]
- auto_added: 2026-07-04
- auto_source_topic_id: 28920
- auto_source_url: https://ethereum-magicians.org/t/source-token-agent-binding-for-erc-8004/28920
- desc: |
  エージェント（スマートアカウントやNFT）が、その起源となるソーストークンに紐付けられるメカニズム。エージェントの不変な来歴（provenance）と、ソーストークンの現在の所有権という可変な事実を明確に分離して管理する。

## Permanent Provenance
- ja: 永続的な来歴
- related: [Source-Token Agent Binding]
- auto_added: 2026-07-04
- auto_source_topic_id: 28920
- auto_source_url: https://ethereum-magicians.org/t/source-token-agent-binding-for-erc-8004/28920
- desc: |
  エージェントがどのソーストークンから派生したかを示す、不変の記録。一度設定されると変更されず、エージェントの起源を恒久的に追跡可能にする。

## Function Selector
- ja: 関数セレクター
- related: [ERC-165, EVM]
- auto_added: 2026-07-04
- auto_source_topic_id: 28920
- auto_source_url: https://ethereum-magicians.org/t/source-token-agent-binding-for-erc-8004/28920
- desc: |
  Ethereum Virtual Machine (EVM) において、スマートコントラクトの特定の関数を識別するために使用される4バイトのハッシュ値。関数のシグネチャ（名前と引数の型）のKeccak-256ハッシュの最初の4バイトから生成される。

## TBA Custody Pattern
- ja: TBAカストディパターン (Token Bound Account Custody Pattern)
- aliases: [Token Bound Account Custody Pattern]
- related: [Token Bound Account, ERC-6551]
- auto_added: 2026-07-04
- auto_source_topic_id: 28920
- auto_source_url: https://ethereum-magicians.org/t/source-token-agent-binding-for-erc-8004/28920
- desc: |
  Token Bound Account (TBA) が、そのバインド元となるNFT（ソーストークン）を自身で保有する、または管理する特定の所有権パターン。エージェントがソーストークンの所有者である場合に、従来の ownerOf チェックとは異なる検証ロジックを必要とする。

## Regulated Asset Claim
- ja: 規制資産クレーム
- related: [ERC-8320, on-chain assets, verifiable claims]
- auto_added: 2026-07-04
- auto_source_topic_id: 28919
- auto_source_url: https://ethereum-magicians.org/t/erc-8320-regulated-asset-claim/28919
- desc: |
  オンチェーン資産に関する検証可能なクレームのためのレジストリ標準を提案するERC-8320の主要概念です。資産の価値、裏付け、コンプライアンスなどの情報を機械が検証できる形式で定義し、従来のPDFベースの情報を代替します。

## claim types
- ja: クレームタイプ
- related: [Regulated Asset Claim, ERC-8320]
- auto_added: 2026-07-04
- auto_source_topic_id: 28919
- auto_source_url: https://ethereum-magicians.org/t/erc-8320-regulated-asset-claim/28919
- desc: |
  ERC-8320で定義される、資産に関するクレームのカテゴリです。IDENTITY、VALUATION、MANDATE、TERMS、COMPLIANCE、BACKING、EVENT、RISKの8種類があり、それぞれ異なる種類の情報を表現します。

## Maker-checker (on-chain)
- ja: メイカーチェッカー（オンチェーン）
- related: [AUTHOR, VALIDATOR, ACTIVATOR, Regulated Asset Claim]
- auto_added: 2026-07-04
- auto_source_topic_id: 28919
- auto_source_url: https://ethereum-magicians.org/t/erc-8320-regulated-asset-claim/28919
- desc: |
  ERC-8320におけるクレーム管理のプロセスで、提案者（AUTHOR）と検証者（VALIDATOR）の役割を分離します。これにより、職務分掌がオンチェーンで強制され、クレームのライフサイクル（PROPOSED, VALID, ACTIVE, EXPIRED, REVOKED）が管理されます。

## IRegistryAnchor
- ja: IRegistryAnchor（インターフェース）
- related: [Regulated Asset Claim, registry admin]
- auto_added: 2026-07-04
- auto_source_topic_id: 28919
- auto_source_url: https://ethereum-magicians.org/t/erc-8320-regulated-asset-claim/28919
- desc: |
  ERC-8320において、資産が自身が認識するレジストリを承認するために実装できるインターフェースです。これにより、資産はどのレジストリからのクレームを受け入れるかを指定し、信頼の方向性を確立できます。

## verifiable claims
- ja: 検証可能なクレーム
- related: [Regulated Asset Claim, on-chain assets]
- auto_added: 2026-07-04
- auto_source_topic_id: 28919
- auto_source_url: https://ethereum-magicians.org/t/erc-8320-regulated-asset-claim/28919
- desc: |
  資産に関する署名され、バージョン管理され、ハッシュでアンカーされたステートメントです。機械がその真実性を検証できる形式で提供され、従来のオフチェーン文書に依存する情報管理のギャップを埋めます。

## Regulatory Compliance Protocol
- ja: 規制コンプライアンスプロトコル (RCP)
- aliases: [RCP]
- related: [action taxonomy, minimal enforcement primitives, regulatory state machine]
- auto_added: 2026-07-04
- auto_source_topic_id: 28917
- auto_source_url: https://ethereum-magicians.org/t/erc-8319-regulatory-compliance-protocol/28917
- desc: |
  トークン化された資産に対する規制執行措置に明示的な法的効果を割り当てるための共有定義レイヤー。ERC-8319として提案されており、標準、ツール、監査人が参照できる中立的で恒久的な規制参照を提供する。

## action taxonomy
- ja: アクション分類体系
- related: [Regulatory Compliance Protocol, regulatory actions]
- auto_added: 2026-07-04
- auto_source_topic_id: 28917
- auto_source_url: https://ethereum-magicians.org/t/erc-8319-regulatory-compliance-protocol/28917
- desc: |
  Regulatory Compliance Protocol (RCP)内で定義される、トークン化された資産に対する規制執行措置の分類システム。FREEZE, SEIZE, CONFISCATE, LIQUIDATE, RESTRICT, RECOVERの6つのアクションから構成され、それぞれ可逆性、所有権への影響、最終性によって定義される。

## regulatory state machine
- ja: 規制状態機械
- related: [Regulatory Compliance Protocol, action taxonomy]
- auto_added: 2026-07-04
- auto_source_topic_id: 28917
- auto_source_url: https://ethereum-magicians.org/t/erc-8319-regulatory-compliance-protocol/28917
- desc: |
  Regulatory Compliance Protocol (RCP)のアクションセマンティクスを形式的に検証するために使用される状態機械モデル。Isabelle/HOLで機械的にチェックされ、規制アクション間の有効な状態遷移と、CONFISCATED状態の特性（終端性、普遍的到達性）を証明する。

## minimal enforcement primitives
- ja: 最小限の執行プリミティブ
- related: [forcedTransfer, Regulatory Compliance Protocol]
- auto_added: 2026-07-04
- auto_source_topic_id: 28917
- auto_source_url: https://ethereum-magicians.org/t/erc-8319-regulatory-compliance-protocol/28917
- desc: |
  ERC-7943の`forcedTransfer`のように、トークン化された資産に対する執行措置を実行するが、その法的動機や効果を明示的に定義しない基本的な機能。Regulatory Compliance Protocol (RCP)は、これらのプリミティブに欠けている法的効果の語彙を提供する。

## reversibility ladder
- ja: 可逆性ラダー
- related: [action taxonomy, Regulatory Compliance Protocol]
- auto_added: 2026-07-04
- auto_source_topic_id: 28917
- auto_source_url: https://ethereum-magicians.org/t/erc-8319-regulatory-compliance-protocol/28917
- desc: |
  Regulatory Compliance Protocol (RCP)の行動分類において、規制執行措置の可逆性の度合いを示す概念。一時的なFREEZEと不可逆的なCONFISCATEのように、構造的に異なる法的効果を持つアクションを区別する。

## Goldilocks field
- ja: ゴールディロックス体 (Goldilocks field)
- aliases: [G64]
- related: [STARK, NTT, Plonky2]
- auto_added: 2026-07-05
- auto_source_topic_id: 25359
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-native-goldilocks-g64-gpu-ntt-at-2-27-on-rx-7900-xtx-and-a-reproducible-benchmark-plan/25359
- desc: |
  zk-STARKsやFRIプロトコルなどのゼロ知識証明システムで計算に使用される特定の有限体です。特にPlonky2のようなシステムで効率的な演算を可能にするために設計されており、p = 2^64 - 2^32 + 1というモジュラスを持ちます。

## Number Theoretic Transform
- ja: 数論変換 (NTT)
- aliases: [NTT]
- related: [STARK, FRI, Goldilocks field]
- auto_added: 2026-07-05
- auto_source_topic_id: 25359
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-native-goldilocks-g64-gpu-ntt-at-2-27-on-rx-7900-xtx-and-a-reproducible-benchmark-plan/25359
- desc: |
  巡回畳み込みを高速に計算するためのアルゴリズムで、多項式の乗算を効率化するために使用されます。特にゼロ知識証明システム（STARKsなど）において、有限体上での多項式演算の高速化に不可欠な技術です。

## STARK
- ja: STARK (スケーラブルで透過的な知識の引数)
- aliases: [Scalable Transparent ARgument of Knowledge]
- related: [ZKP, FRI, LDE, Plonky2]
- auto_added: 2026-07-05
- auto_source_topic_id: 25359
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-native-goldilocks-g64-gpu-ntt-at-2-27-on-rx-7900-xtx-and-a-reproducible-benchmark-plan/25359
- desc: |
  ゼロ知識証明（ZKP）の一種で、証明サイズが検証される計算のサイズに対して対数的にしか増加しないスケーラビリティと、信頼できるセットアップが不要な透過性を特徴とします。Ethereumのスケーリングソリューションとして注目されています。

## Low Degree Extension
- ja: 低次数拡張 (LDE)
- aliases: [LDE]
- related: [STARK, FRI]
- auto_added: 2026-07-05
- auto_source_topic_id: 25359
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-native-goldilocks-g64-gpu-ntt-at-2-27-on-rx-7900-xtx-and-a-reproducible-benchmark-plan/25359
- desc: |
  STARKsやFRIプロトコルにおいて、ある多項式をより大きなドメインに拡張し、その拡張された多項式が元の多項式と同じ低次数性を持つことを検証するプロセスです。これにより、証明の健全性が保証されます。

## Fast Reed-Solomon Interactive Oracle Proofs of Proximity
- ja: 高速リード・ソロモン対話型近接性オラクル証明 (FRI)
- aliases: [FRI]
- related: [STARK, LDE]
- auto_added: 2026-07-05
- auto_source_topic_id: 25359
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-native-goldilocks-g64-gpu-ntt-at-2-27-on-rx-7900-xtx-and-a-reproducible-benchmark-plan/25359
- desc: |
  STARKsの主要な構成要素であり、多項式が特定の低次数を持つことを効率的に証明するためのプロトコルです。多項式の低次数性を繰り返し検証することで、証明のサイズを大幅に削減し、スケーラビリティを向上させます。

## Hash-chain RANDAO
- ja: ハッシュチェーンRANDAO
- related: [RANDAO, BLS signatures, Beacon chain randomness]
- auto_added: 2026-07-06
- auto_source_topic_id: 28942
- auto_source_url: https://ethereum-magicians.org/t/hash-chain-randao/28942
- desc: |
  RANDAOの特定のバリアントで、BLS署名への直接的な依存を排除し、ハッシュチェーンを利用してビーコンチェーンのランダム性を生成するメカニズムです。これにより、プロトコルの複雑性を軽減し、潜在的な攻撃ベクトルを減らすことを目指します。

## Beacon chain randomness
- ja: ビーコンチェーンのランダム性
- related: [RANDAO, Beacon Chain]
- auto_added: 2026-07-06
- auto_source_topic_id: 28942
- auto_source_url: https://ethereum-magicians.org/t/hash-chain-randao/28942
- desc: |
  Ethereumのコンセンサス層であるビーコンチェーンによって生成されるランダムな値。これは、プロポーザの選択、シャードの割り当て、その他のプロトコル機能に不可欠です。その生成方法のセキュリティと予測不可能性は、ネットワーク全体の健全性に影響を与えます。

## NAV basis
- ja: NAV基準 (NAV basis)
- related: [Net Asset Value, Oracle]
- auto_added: 2026-07-06
- auto_source_topic_id: 28939
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-nav-snapshot-oracle-candidate-erc/28939
- desc: |
  ネットアセットバリュー（NAV）の計算方法を定義する設定です。このERCでは、ストリームレベルで「単位あたり」「シェアまたはトークンあたり」「総資産価値」のいずれかを設定し、異なる計算方法のデータが混在するのを防ぎます。

## Linear correction chain
- ja: 線形訂正チェーン (Linear correction chain)
- aliases: [linear corrections]
- related: [Administrative invalidation, Data integrity]
- auto_added: 2026-07-06
- auto_source_topic_id: 28939
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-nav-snapshot-oracle-candidate-erc/28939
- desc: |
  過去のデータスナップショットを修正するためのメカニズムです。これにより、元のデータとその後の修正が時系列に沿って追跡可能となり、データの完全性と履歴の透明性が保たれます。

## Administrative invalidation
- ja: 管理的無効化 (Administrative invalidation)
- related: [Linear correction chain, Data integrity]
- auto_added: 2026-07-06
- auto_source_topic_id: 28939
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-nav-snapshot-oracle-candidate-erc/28939
- desc: |
  データの履歴を保持しつつ、特定のデータスナップショットを無効にするメカニズムです。特に、プロバイダーが侵害されたり利用不能になったりした場合に、不正なデータを修正せずに無効化し、直前の有効なスナップショットを復元するために使用されます。

## Deterministic lower median
- ja: 決定論的下位中央値 (Deterministic lower median)
- aliases: [lower median]
- related: [Aggregation, Oracle]
- auto_added: 2026-07-06
- auto_source_topic_id: 28939
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-nav-snapshot-oracle-candidate-erc/28939
- desc: |
  複数のプロバイダーから提出された値を集約する際に使用される特定のルールです。値を共通の小数点精度に正規化した後、決定論的に下位中央値を計算することで、単一の集約値を導出します。

## Executable market price
- ja: 実行可能な市場価格 (Executable market price)
- related: [Reported NAV, Oracle]
- auto_added: 2026-07-06
- auto_source_topic_id: 28939
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-nav-snapshot-oracle-candidate-erc/28939
- desc: |
  オンチェーンでの取引や決済に直接使用できる市場価格を指します。これは、情報提供を目的とする「報告されたNAV」とは対照的な概念であり、オラクルの出力が持つ機能的な違いを明確にします。

## Subject-Linked Impact Snapshot Log
- ja: 主題紐付けインパクトスナップショットログ (ERC)
- auto_added: 2026-07-06
- auto_source_topic_id: 28938
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-impact-snapshot-log-candidate-erc/28938
- desc: |
  アプリケーション定義の主題、指標、測定期間、単位、および手法に紐付けられた、追記専用の定量的インパクトスナップショットを記録するための候補ERC。過去の主張を消去することなく、新しい報告期間や以前の期間への修正を区別できる。

## Methodology Transition
- ja: メソドロジー移行
- related: [Methodology-Versioning Interface]
- auto_added: 2026-07-06
- auto_source_topic_id: 28938
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-impact-snapshot-log-candidate-erc/28938
- desc: |
  オンチェーンで定義された測定手法（メソドロジー）が、新しいバージョンや異なる手法に切り替わるプロセス。通常、特定のスケジュール（例：序数ベース）に従って行われる。

## Correction Provenance
- ja: 修正履歴 (Correction Provenance)
- auto_added: 2026-07-06
- auto_source_topic_id: 28938
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-impact-snapshot-log-candidate-erc/28938
- desc: |
  オンチェーンデータ、特にインパクトスナップショットに対する修正の起源と履歴を追跡するメカニズム。これにより、どの修正がいつ、誰によって行われたかを検証できる。

## Methodology-Versioning Interface
- ja: メソドロジーバージョン管理インターフェース
- related: [Methodology Transition]
- auto_added: 2026-07-06
- auto_source_topic_id: 28938
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-impact-snapshot-log-candidate-erc/28938
- desc: |
  今後のスナップショットに適用されるアクティブなメソドロジーを公開し、即時または序数ベースでスケジュールされたメソドロジーの変更（supersession）をサポートするインターフェース。メソドロジーの進化を管理する。

## Ordinal-Scheduled Supersession
- ja: 序数スケジュールによる置換 (Ordinal-Scheduled Supersession)
- related: [Methodology Transition]
- auto_added: 2026-07-06
- auto_source_topic_id: 28938
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-impact-snapshot-log-candidate-erc/28938
- desc: |
  タイムスタンプではなく、序数（シーケンス番号）に基づいて、あるメソドロジーが別のメソドロジーに置き換えられる（supersedeされる）ことをスケジュールする方式。ブロックチェーンの決定論的な性質に適している。

## Subject-Linked Compliance Event Log
- ja: 主体紐付け型コンプライアンスイベントログ
- related: [Compliance Event, Correction Chain]
- auto_added: 2026-07-06
- auto_source_topic_id: 28937
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-compliance-event-log-candidate-erc/28937
- desc: |
  特定の主体（トークン、アドレス、資産など）に関連付けられ、追記専用のコンプライアンスイベント記録を管理するためのERC候補インターフェース。属性、証拠コミットメント、型付けされた関係者、バージョン管理されたペイロード、インデックス、および修正履歴をサポートします。

## Correction Chain
- ja: 修正チェーン
- related: [Single-successor correction chain, Competing correction branches]
- auto_added: 2026-07-06
- auto_source_topic_id: 28937
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-compliance-event-log-candidate-erc/28937
- desc: |
  過去の記録に対する修正イベントが、その修正対象の記録にリンクされ、一連の連鎖を形成する仕組み。各イベントは後続の修正イベントへのポインタを持つことで、完全な履歴を保持します。

## Single-successor correction chain
- ja: 単一後続修正チェーン
- related: [Correction Chain, Competing correction branches]
- auto_added: 2026-07-06
- auto_source_topic_id: 28937
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-compliance-event-log-candidate-erc/28937
- desc: |
  修正チェーンにおいて、各イベントが最大で1つの後続の修正イベントのみを持つことを強制する設計。これにより修正の分岐（フォーク）を防ぎ、履歴の一貫性を保ちます。

## Competing correction branches
- ja: 競合する修正ブランチ
- related: [Correction Chain, Single-successor correction chain]
- auto_added: 2026-07-06
- auto_source_topic_id: 28937
- auto_source_url: https://ethereum-magicians.org/t/subject-linked-compliance-event-log-candidate-erc/28937
- desc: |
  修正チェーンの設計において、あるイベントに対して複数の異なる修正イベントが存在し、それぞれが独立した修正履歴の分岐を形成する可能性のある状態。単一後続修正チェーンとは対照的なアプローチです。

## Opaque Domain
- ja: 不透明ドメイン (Opaque Domain)
- related: [Directional Transfer Domain Registry, Asset Class]
- auto_added: 2026-07-06
- auto_source_topic_id: 28936
- auto_source_url: https://ethereum-magicians.org/t/directional-transfer-domain-registry-candidate-erc/28936
- desc: |
  Directional Transfer Domain Registryにおいて、管轄区域、規制された場所、企業ネットワーク、ゲーム経済、DAOの財務境界など、アプリケーションによって定義される文脈を表す概念です。これらのドメインは、特定の分類法を規定せず、不透明な`bytes32`値として扱われます。

## Nonzero Evidence Commitment
- ja: ゼロでない証拠コミットメント (Nonzero Evidence Commitment)
- related: [Directional Transfer Domain Registry, Graceful Revocation]
- auto_added: 2026-07-06
- auto_source_topic_id: 28936
- auto_source_url: https://ethereum-magicians.org/t/directional-transfer-domain-registry-candidate-erc/28936
- desc: |
  Directional Transfer Domain Registryのコアインターフェースでサポートされる機能の一つで、ルートの決定（許可や取り消し）の背後にある証拠や正当性をコミットするメカニズムを指します。これにより、決定の透明性と説明責任が向上します。

## Graceful Revocation
- ja: グレースフル取り消し (Graceful Revocation)
- related: [Directional Transfer Domain Registry, Nonzero Evidence Commitment]
- auto_added: 2026-07-06
- auto_source_topic_id: 28936
- auto_source_url: https://ethereum-magicians.org/t/directional-transfer-domain-registry-candidate-erc/28936
- desc: |
  Directional Transfer Domain Registryにおける、時間ベースで将来的に有効となる取り消しメカニズムです。即時取り消しとは異なり、開始、キャンセル、将来の有効性、および最終化のライフサイクルをサポートします。

## Asset Class
- ja: 資産クラス (Asset Class)
- related: [Directional Transfer Domain Registry, Opaque Domain]
- auto_added: 2026-07-06
- auto_source_topic_id: 28936
- auto_source_url: https://ethereum-magicians.org/t/directional-transfer-domain-registry-candidate-erc/28936
- desc: |
  Directional Transfer Domain Registryにおいて、転送ルートの許可を定義する際の主要な識別子の一つです。特定の資産の種類を指し、同じドメインペアでも異なる資産クラスに対して異なる転送許可を設定できます。

## Normalization Profile
- ja: 正規化プロファイル
- related: [Canonical Document Bundle Anchor, Manifest]
- auto_added: 2026-07-06
- auto_source_topic_id: 28935
- auto_source_url: https://ethereum-magicians.org/t/canonical-document-bundle-anchor-candidate-erc/28935
- desc: |
  オフチェーン文書を標準的なバイト列に変換するためのルールセット。これにより、異なる実装間での文書の解釈の不一致を防ぎ、バンドルの相互運用性を確保する。

## Manifest
- ja: マニフェスト
- related: [Canonical Document Bundle Anchor, Normalization Profile, DocumentEntry]
- auto_added: 2026-07-06
- auto_source_topic_id: 28935
- auto_source_url: https://ethereum-magicians.org/t/canonical-document-bundle-anchor-candidate-erc/28935
- desc: |
  正規化された文書のコミットメントを記述し、順序付け、ハッシュ化するデータ構造。各エントリは文書のハッシュ、役割、MIMEタイプ、ファイル名、正規化プロファイルIDを含む。

## (subjectId, role) slot
- ja: (subjectId, role) スロット
- related: [Canonical Document Bundle Anchor, Supersession]
- auto_added: 2026-07-06
- auto_source_topic_id: 28935
- auto_source_url: https://ethereum-magicians.org/t/canonical-document-bundle-anchor-candidate-erc/28935
- desc: |
  文書バンドルをオンチェーンでアンカーするための特定の識別子とメカニズム。各スロットは特定の主題と役割に関連付けられ、一度に1つのアクティブなバンドルのみを保持できる。

## Bundle Hash
- ja: バンドルハッシュ
- related: [Canonical Document Bundle Anchor, Manifest]
- auto_added: 2026-07-06
- auto_source_topic_id: 28935
- auto_source_url: https://ethereum-magicians.org/t/canonical-document-bundle-anchor-candidate-erc/28935
- desc: |
  マニフェスト内のすべての文書エントリを特定のバージョン付きスキーマ識別子のもとでハッシュ化して生成される、単一の32バイトのコミットメント。文書バンドル全体の決定論的な表現となる。

## Binding
- ja: バインディング
- aliases: [token-to-anchor binding, contract binding, token-ID binding]
- related: [Asset Anchor Registry]
- auto_added: 2026-07-06
- auto_source_topic_id: 28934
- auto_source_url: https://ethereum-magicians.org/t/asset-anchor-registry-interface-candidate-erc/28934
- desc: |
  トークンコントラクトまたは個別のトークンIDを、オフチェーン資産に関するクレームを表すレジストリレコードに紐付ける行為。このERCの主要な概念であり、トークンとオフチェーン資産の関連付けを確立する。

## legalHash
- ja: legalHash (法的ハッシュ)
- related: [evidenceHash, anchorId]
- auto_added: 2026-07-06
- auto_source_topic_id: 28934
- auto_source_url: https://ethereum-magicians.org/t/asset-anchor-registry-interface-candidate-erc/28934
- desc: |
  オフチェーン資産に関する法的クレームのコミットメントを表すハッシュ値。evidenceHashと共にanchorIdを決定するために使用される。

## evidenceHash
- ja: evidenceHash (証拠ハッシュ)
- related: [legalHash, anchorId]
- auto_added: 2026-07-06
- auto_source_topic_id: 28934
- auto_source_url: https://ethereum-magicians.org/t/asset-anchor-registry-interface-candidate-erc/28934
- desc: |
  オフチェーン資産に関する証拠のコミットメントを表すハッシュ値。legalHashと共にanchorIdを決定するために使用される。

## Domain-separated scopes
- ja: ドメイン分離スコープ
- related: [Binding]
- auto_added: 2026-07-06
- auto_source_topic_id: 28934
- auto_source_url: https://ethereum-magicians.org/t/asset-anchor-registry-interface-candidate-erc/28934
- desc: |
  バインディングがコントラクト全体に適用されるか、特定のトークンIDに適用されるかを明確に区別するための仕組み。これにより、異なるタイプのトークン（ERC-20、ERC-721など）に対するバインディングの曖昧さを解消する。

## Token-side interfaces
- ja: トークン側インターフェース
- related: [mutual declaration, Asset Anchor Registry]
- auto_added: 2026-07-06
- auto_source_topic_id: 28934
- auto_source_url: https://ethereum-magicians.org/t/asset-anchor-registry-interface-candidate-erc/28934
- desc: |
  トークン自身が、認識するレジストリとアンカーを宣言するために公開するインターフェース。これにより、コンシューマーはレジストリの記録とトークン自身の応答を比較し、相互宣言された関係を確認できる。

## Augmented Mechanism Design
- ja: 拡張メカニズム設計 (AMD)
- aliases: [AMD]
- related: [Mechanism Design, Structural Invariant, Economic Invariant, Temporal Invariant]
- auto_added: 2026-07-07
- auto_source_topic_id: 25379
- auto_source_url: https://ethresear.ch/t/augmented-mechanism-design-one-operator-every-substrate/25379
- desc: |
  既存のメカニズムの核となる特性を維持しつつ、既知の脆弱性を排除するために、境界のある数学的に強制された不変条件を追加する設計手法。管理者を導入せずにシステムの堅牢性を高めることを目的とする。

## Structural Invariant
- ja: 構造的不変条件
- related: [Augmented Mechanism Design, Economic Invariant, Temporal Invariant]
- auto_added: 2026-07-07
- auto_source_topic_id: 25379
- auto_source_url: https://ethresear.ch/t/augmented-mechanism-design-one-operator-every-substrate/25379
- desc: |
  悪意のある状態がシステム内で表現不可能になるようにする不変条件。例えば、一様清算価格は注文ごとの価格が存在しないため、注文ごとに操作されることがない。

## Economic Invariant
- ja: 経済的不変条件
- related: [Augmented Mechanism Design, Structural Invariant, Temporal Invariant]
- auto_added: 2026-07-07
- auto_source_topic_id: 25379
- auto_source_url: https://ethresear.ch/t/augmented-mechanism-design-one-operator-every-substrate/25379
- desc: |
  攻撃が経済的に不採算になるようにする不変条件。例えば、攻撃コストが利益を上回るように罰則（スラッシュ）を設けることで、攻撃を抑止する。

## Temporal Invariant
- ja: 時間的不変条件
- related: [Augmented Mechanism Design, Structural Invariant, Economic Invariant]
- auto_added: 2026-07-07
- auto_source_topic_id: 25379
- auto_source_url: https://ethresear.ch/t/augmented-mechanism-design-one-operator-every-substrate/25379
- desc: |
  時間的な制約を設けることで、特定の攻撃（例：フロントランニング）の優位性を排除する不変条件。コミット・アンド・リビールスキームなどがこれに該当する。

## Plutocratic Capture
- ja: 金権的支配 (Plutocratic Capture)
- related: [Stake-weighted Consensus, Anti-concentration Invariant, Consensus Layer]
- auto_added: 2026-07-07
- auto_source_topic_id: 25379
- auto_source_url: https://ethresear.ch/t/augmented-mechanism-design-one-operator-every-substrate/25379
- desc: |
  資本の重み付けされたコンセンサスシステムにおいて、十分な資本を持つアクターが単独でファイナライズを支配し、貢献が無視される状態。資本によるシステム乗っ取りを指し、分散化の原則に反する脆弱性の一つ。

## Consensus homogeneity
- ja: コンセンサス均一性
- related: [Data homogeneity, Execution homogeneity]
- auto_added: 2026-07-07
- auto_source_topic_id: 25374
- auto_source_url: https://ethresear.ch/t/lean-execution-a-holistic-approach-to-secure-efficient-adaptive-and-resourceful-execution-throughput-to-scale-the-world-computer/25374
- desc: |
  ブロックチェーンのコンセンサス層における均一性または同質性を指します。異なるシャードや実行環境間でのコンセンサスプロトコルの統一性を意味し、システム全体の整合性とシンプルさを保つ上で重要となります。

## Data homogeneity
- ja: データ均一性
- related: [Consensus homogeneity, Execution homogeneity, Data availability]
- auto_added: 2026-07-07
- auto_source_topic_id: 25374
- auto_source_url: https://ethresear.ch/t/lean-execution-a-holistic-approach-to-secure-efficient-adaptive-and-resourceful-execution-throughput-to-scale-the-world-computer/25374
- desc: |
  ブロックチェーンのデータ層における均一性または同質性を指します。特にデータ可用性（DA）レイヤーにおいて、異なるデータチャンクやシャード間でデータ構造やアクセス方法が統一されている状態を意味します。

## Sub-rooted execution
- ja: サブルート実行
- related: [Execution sharding, Execution layer]
- auto_added: 2026-07-07
- auto_source_topic_id: 25374
- auto_source_url: https://ethresear.ch/t/lean-execution-a-holistic-approach-to-secure-efficient-adaptive-and-resourceful-execution-throughput-to-scale-the-world-computer/25374
- desc: |
  実行環境がメインのコンセンサスルートとは異なる、独立した「サブルート」を持つアーキテクチャを指します。これにより、特定の実行ロジックや状態がメインチェーンから分離され、スケーラビリティやモジュール性が向上する可能性があります。

## Execution homogeneity
- ja: 実行均一性
- related: [Consensus homogeneity, Data homogeneity, Execution layer]
- auto_added: 2026-07-07
- auto_source_topic_id: 25374
- auto_source_url: https://ethresear.ch/t/lean-execution-a-holistic-approach-to-secure-efficient-adaptive-and-resourceful-execution-throughput-to-scale-the-world-computer/25374
- desc: |
  ブロックチェーンの実行層における均一性または同質性を指します。異なる実行環境やシャード間で、トランザクションの処理ロジックや仮想マシン（EVM）の動作が統一されている状態を意味し、開発の簡素化や互換性の向上に寄与します。

## Universal coordination tree
- ja: ユニバーサル調整ツリー
- related: [Execution trees, Sharding]
- auto_added: 2026-07-07
- auto_source_topic_id: 25374
- auto_source_url: https://ethresear.ch/t/lean-execution-a-holistic-approach-to-secure-efficient-adaptive-and-resourceful-execution-throughput-to-scale-the-world-computer/25374
- desc: |
  複数の実行シャードやコンポーネント間の調整と同期を可能にするための、普遍的なツリー構造を持つデータ構造またはプロトコルを指します。システム全体の状態整合性を維持し、分散された実行環境間の連携を効率化します。

## STARK-LDE NTT
- ja: STARK-LDE NTT (STARK低次拡張数論変換)
- related: [STARK, Low Degree Extension, Number Theoretic Transform]
- auto_added: 2026-07-07
- auto_source_topic_id: 25373
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-cuda-rtx4090-24g-results-for-native-goldilocks-g64-stark-lde-ntt/25373
- desc: |
  STARK証明システムにおける低次拡張（LDE）と数論変換（NTT）を組み合わせた演算。STARKの健全性を保証するために多項式の評価点を効率的に計算する際に用いられます。

## domain_logn
- ja: ドメインの対数サイズ (domain_logn)
- related: [Number Theoretic Transform, Low Degree Extension]
- auto_added: 2026-07-07
- auto_source_topic_id: 25373
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-cuda-rtx4090-24g-results-for-native-goldilocks-g64-stark-lde-ntt/25373
- desc: |
  数論変換（NTT）や低次拡張（LDE）において、演算が行われるドメインのサイズを2を底とする対数で表したもの。計算の複雑さやメモリ要件を示す指標となります。

## STARK-style LDE
- ja: STARK形式のLDE (STARK-style LDE)
- related: [STARK, Low Degree Extension]
- auto_added: 2026-07-07
- auto_source_topic_id: 25373
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-cuda-rtx4090-24g-results-for-native-goldilocks-g64-stark-lde-ntt/25373
- desc: |
  STARK（Scalable Transparent ARgument of Knowledge）証明システムに特有の低次拡張（LDE）の適用方法。STARKのプロトコル要件に合わせて多項式の評価点を拡張する手法を指します。

## logical_logn
- ja: 論理ドメインの対数サイズ (logical_logn)
- related: [domain_logn, Low Degree Extension]
- auto_added: 2026-07-07
- auto_source_topic_id: 25373
- auto_source_url: https://ethresear.ch/t/qingming-g64-ntt-cuda-rtx4090-24g-results-for-native-goldilocks-g64-stark-lde-ntt/25373
- desc: |
  低次拡張（LDE）において、拡張前の元の多項式が定義される論理ドメインのサイズを2を底とする対数で表したもの。拡張後のドメインサイズ（domain_logn）と対比されます。

## single-slot finality
- ja: シングルスロットファイナリティ
- related: [finalization, slot]
- auto_added: 2026-07-07
- auto_source_topic_id: 25369
- auto_source_url: https://ethresear.ch/t/the-extremely-lean-chain/25369
- desc: |
  各スロットでブロックが即座にファイナライズされることを目指すEthereumのコンセンサスアップグレードの目標。これにより、トランザクションの確定性が大幅に向上する。

## deposit tree
- ja: デポジットツリー
- related: [Merkle tree, validator deposit]
- auto_added: 2026-07-07
- auto_source_topic_id: 25369
- auto_source_url: https://ethresear.ch/t/the-extremely-lean-chain/25369
- desc: |
  バリデータのデポジット情報が格納されるマークルツリー。バリデータの公開鍵や出金資格情報がこのツリーに記録される。

## end-of-epoch processing
- ja: エポック終了処理
- related: [epoch, beacon chain]
- auto_added: 2026-07-07
- auto_source_topic_id: 25369
- auto_source_url: https://ethresear.ch/t/the-extremely-lean-chain/25369
- desc: |
  Ethereumビーコンチェーンにおいて、各エポックの終わりに実行される、バリデータの報酬計算や状態更新などの集中的な処理。この処理はリソースを大量に消費する。

## leanWOTS
- ja: leanWOTS (署名アルゴリズム)
- related: [WOTS+, quantum-resistant signature]
- auto_added: 2026-07-07
- auto_source_topic_id: 25369
- auto_source_url: https://ethresear.ch/t/the-extremely-lean-chain/25369
- desc: |
  投稿で提案されている、量子耐性を持つ署名アルゴリズムの一種。バリデータの公開鍵を状態から削除し、署名に含めることで状態要件を削減する。

## balance update proof
- ja: 残高更新証明
- related: [STARK, validator state]
- auto_added: 2026-07-07
- auto_source_topic_id: 25369
- auto_source_url: https://ethresear.ch/t/the-extremely-lean-chain/25369
- desc: |
  バリデータが自身の参加状況をZK証明として提出し、それに基づいて残高を更新するメカニズム。ビーコンチェーンの状態遷移関数から報酬・ペナルティ処理を削除するために提案されている。

## Native UTXOs
- ja: ネイティブUTXO
- related: [UTXO, Frame Transactions]
- auto_added: 2026-07-07
- auto_source_topic_id: 25368
- auto_source_url: https://ethresear.ch/t/native-utxos-on-ethereum/25368
- desc: |
  EthereumにBitcoinのようなUTXOモデルを導入する提案。支払いワークロードにおいて永続的なステート使用量を大幅に削減し、アカウントモデルと共存可能。

## account leaf
- ja: アカウントリーフ
- related: [account model, state tree]
- auto_added: 2026-07-07
- auto_source_topic_id: 25368
- auto_source_url: https://ethresear.ch/t/native-utxos-on-ethereum/25368
- desc: |
  Ethereumのアカウントモデルにおいて、アドレスが初めてETHを受け取った際に作成される永続的なステート要素。アカウントの存在を示す。

## openings root
- ja: オープニングルート
- related: [UTXO, commitment tree]
- auto_added: 2026-07-07
- auto_source_topic_id: 25368
- auto_source_url: https://ethresear.ch/t/native-utxos-on-ethereum/25368
- desc: |
  EthereumのネイティブUTXOモデルにおいて、各ブロックで作成されたUTXOの「オープニング」（source, value, recipient）をハッシュ化したバイナリツリーのルート。UTXOの存在証明に用いられる。

## spent bit
- ja: 使用済みビット
- related: [UTXO, spent set]
- auto_added: 2026-07-07
- auto_source_topic_id: 25368
- auto_source_url: https://ethresear.ch/t/native-utxos-on-ethereum/25368
- desc: |
  EthereumのネイティブUTXOモデルにおいて、UTXOが使用済みであるか否かを示すためにステートに保持される単一のビット。二重支払いを防ぐためのメカニズム。

## value-conserving frame
- ja: 価値保存フレーム
- related: [Frame Transactions, EIP-8141]
- auto_added: 2026-07-07
- auto_source_topic_id: 25368
- auto_source_url: https://ethresear.ch/t/native-utxos-on-ethereum/25368
- desc: |
  EIP-8141のフレームの一種で、UTXOの入出力、アカウントフロー、ガス代を単一のトランジションにまとめ、価値の保存則を強制する。自己資金調達型支払いとトラストレスなスポンサーシップを可能にする。

## Searcher
- ja: サーチャー
- related: [MEV, Builder]
- auto_added: 2026-07-09
- auto_source_topic_id: 25400
- auto_source_url: https://ethresear.ch/t/builders-defection-and-incentive-compatibility/25400
- desc: |
  Ethereumなどのブロックチェーンにおいて、MEV（Maximal Extractable Value）の機会を特定し、それらを抽出するためのトランザクションバンドルを作成してビルダーに提出するエンティティ。

## Bundle
- ja: バンドル
- related: [Searcher, Builder, MEV]
- auto_added: 2026-07-09
- auto_source_topic_id: 25400
- auto_source_url: https://ethresear.ch/t/builders-defection-and-incentive-compatibility/25400
- desc: |
  複数のトランザクションをまとめたもので、MEVサーチャーが特定の順序で実行されることを期待してビルダーに提出する。これにより、サーチャーはMEVを抽出し、ビルダーは報酬を得る。

## Orderflow
- ja: オーダーフロー
- related: [Mempool, Searcher, Builder]
- auto_added: 2026-07-09
- auto_source_topic_id: 25400
- auto_source_url: https://ethresear.ch/t/builders-defection-and-incentive-compatibility/25400
- desc: |
  ブロックチェーンネットワークに送信されるトランザクションの連続的な流れ。特にMEVの文脈では、サーチャーからビルダーへ、あるいはユーザーからサーチャーへと流れるトランザクションの注文を指す。

## Replication-based frontrunning
- ja: 複製ベースのフロントランニング
- related: [Frontrunning, MEV, Builder defection]
- auto_added: 2026-07-09
- auto_source_topic_id: 25400
- auto_source_url: https://ethresear.ch/t/builders-defection-and-incentive-compatibility/25400
- desc: |
  ビルダーがサーチャーから受け取った有利なトランザクションバンドルの内容を複製し、元のサーチャーの代わりに自分自身で実行することで利益を得る不正行為。ビルダーの裏切り（defection）の一種。

## Credibly committing architecture
- ja: 信頼できるコミットメントアーキテクチャ
- related: [Proposer-Builder Separation (PBS), Trusted Execution Environment (TEE), Cryptographic order protection]
- auto_added: 2026-07-09
- auto_source_topic_id: 25400
- auto_source_url: https://ethresear.ch/t/builders-defection-and-incentive-compatibility/25400
- desc: |
  ビルダーが観察したトランザクション情報（入札やペイロード）を悪用できないように、構造的に設計されたブロックチェーンアーキテクチャ。これにより、ビルダーの不正行為（defection）のインセンティブを根本的に排除する。

## Smart Contract Oriented Programming
- ja: スマートコントラクト指向プログラミング
- aliases: [SCOP]
- related: [Diamond (pattern), Facet (smart contract), Modular smart contracts]
- auto_added: 2026-07-09
- auto_source_topic_id: 28973
- auto_source_url: https://ethereum-magicians.org/t/compose-whitepaper-a-composition-layer-for-on-chain-applications/28973
- desc: |
  スマートコントラクトのコード再利用をデプロイされたアーキテクチャ自体に組み込むためのプログラミングパラダイム。Composeプロジェクトによって提唱され、モジュール化されたオンチェーンシステムの構築を容易にする。

## Diamond (pattern)
- ja: ダイヤモンド（パターン）
- aliases: [Diamond proxy, Diamond standard, EIP-2535]
- related: [Facet (smart contract), Modular smart contracts, Proxy upgradeable system]
- auto_added: 2026-07-09
- auto_source_topic_id: 28973
- auto_source_url: https://ethereum-magicians.org/t/compose-whitepaper-a-composition-layer-for-on-chain-applications/28973
- desc: |
  Solidityにおけるスマートコントラクトのモジュール化およびアップグレードパターン。複数のファセット（機能を提供するコントラクト）を単一のダイヤモンドコントラクトアドレスから呼び出すことを可能にし、コントラクトのサイズ制限を回避する。

## Facet (smart contract)
- ja: ファセット（スマートコントラクト）
- related: [Diamond (pattern), Modular smart contracts]
- auto_added: 2026-07-09
- auto_source_topic_id: 28973
- auto_source_url: https://ethereum-magicians.org/t/compose-whitepaper-a-composition-layer-for-on-chain-applications/28973
- desc: |
  ダイヤモンドパターンにおいて、特定の機能やロジックをカプセル化して提供する独立したスマートコントラクト。これらをダイヤモンドコントラクトに接続することで、機能の追加や更新を柔軟に行える。

## ePBS circuit breakers
- ja: ePBSサーキットブレーカー
- related: [ePBS, circuit breaker]
- auto_added: 2026-07-09
- auto_source_topic_id: 28968
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-182-july-9-2026/28968
- desc: |
  ePBS（Enshrined Proposer-Builder Separation）において、プロトコルの健全性を維持するために導入される安全装置。特定の異常な状態（例：ペイロードの欠落）が検出された場合に、システムが自動的に介入し、さらなる問題を防ぐためのメカニズム。

## Progressive containers
- ja: プログレッシブコンテナ
- related: [EIP-7688]
- auto_added: 2026-07-09
- auto_source_topic_id: 28968
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-182-july-9-2026/28968
- desc: |
  EIP-7688で提案されている、Ethereumのデータ構造や処理に関する新しい概念。コンテナが段階的に構築または処理されることで、効率性や柔軟性を向上させることを目指す。

## Account level authorization
- ja: アカウントレベル承認
- related: [Account Abstraction, EIP-712, ERC-20]
- auto_added: 2026-07-10
- auto_source_topic_id: 28977
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-account-level-authorization/28977
- desc: |
  スマートコントラクトアカウントが、オフチェーンで署名されたEIP-712承認メッセージに基づいてERC-20トークンやネイティブETHの送金を実行する仕組み。これにより、トークンレベルではなくアカウント自体で送金承認を管理できる。これはERC-3009の機能に類似しているが、トークンレベルではなくアカウントレベルで実装される。

## Physical Reserve Registry
- ja: 物理的準備金レジストリ
- related: [reserve-backed tokens, RWA instruments]
- auto_added: 2026-07-10
- auto_source_topic_id: 28964
- auto_source_url: https://ethereum-magicians.org/t/erc-8332-physical-reserve-registry/28964
- desc: |
  物理的な準備金をオンチェーンで表現するための標準インターフェース。準備金に裏付けられたトークンやその他のRWA（実世界資産）商品の裏付けとして割り当てられることを目的とする。

## reserveId
- ja: 準備金ID
- related: [Physical Reserve Registry, assetId]
- auto_added: 2026-07-10
- auto_source_topic_id: 28964
- auto_source_url: https://ethereum-magicians.org/t/erc-8332-physical-reserve-registry/28964
- desc: |
  物理的な準備金、または保管/在庫のエントリを一意に識別するためのID。ERC-8332で定義される物理的準備金レジストリの主要な構成要素。

## assetId
- ja: 資産ID
- related: [Physical Reserve Registry, reserveId]
- auto_added: 2026-07-10
- auto_source_topic_id: 28964
- auto_source_url: https://ethereum-magicians.org/t/erc-8332-physical-reserve-registry/28964
- desc: |
  物理的な資産タイプを一意に識別するためのID。ERC-8332で定義される物理的準備金レジストリにおいて、特定の準備金がどの資産タイプに属するかを示す。

## reserve states
- ja: 準備金ステータス
- related: [Physical Reserve Registry]
- auto_added: 2026-07-10
- auto_source_topic_id: 28964
- auto_source_url: https://ethereum-magicians.org/t/erc-8332-physical-reserve-registry/28964
- desc: |
  物理的準備金レジストリ内で準備金が取りうる状態。PENDING、ACTIVE、SUSPENDED、CONSUMED、CANCELLEDなどのステータスが含まれ、準備金のライフサイクルを管理する。

## accounting actions
- ja: 会計アクション
- related: [Physical Reserve Registry]
- auto_added: 2026-07-10
- auto_source_topic_id: 28964
- auto_source_url: https://ethereum-magicians.org/t/erc-8332-physical-reserve-registry/28964
- desc: |
  物理的準備金レジストリにおける準備金の管理操作。割り当て（allocation）、解放（release）、消費（consumption）などが含まれ、準備金の数量と状態の変更を記録する。

## Draft
- ja: ドラフト (EIP/ERC)
- related: [EIP, ERC, Review, Last Call, Final]
- auto_added: 2026-07-10
- auto_source_topic_id: 28963
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-105-july-7-2026/28963
- desc: |
  EIPまたはERCの提案が初期段階にあり、まだ変更が頻繁に行われる可能性がある状態。コミュニティからのフィードバックを募る段階です。

## Review
- ja: レビュー (EIP/ERC)
- related: [EIP, ERC, Draft, Last Call, Final]
- auto_added: 2026-07-10
- auto_source_topic_id: 28963
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-105-july-7-2026/28963
- desc: |
  EIPまたはERCの提案がドラフト段階を終え、より広範なコミュニティやコア開発者による詳細な検討とフィードバックを受ける段階。この段階で大きな変更は少なくなることが期待されます。

## Last Call
- ja: ラストコール (EIP/ERC)
- related: [EIP, ERC, Draft, Review, Final]
- auto_added: 2026-07-10
- auto_source_topic_id: 28963
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-105-july-7-2026/28963
- desc: |
  EIPまたはERCの提案が最終承認に向けて、最後のフィードバック期間に入る段階。この期間中に重大な問題が発見されなければ、最終段階に進むことになります。

## Final
- ja: ファイナル (EIP/ERC)
- related: [EIP, ERC, Draft, Review, Last Call]
- auto_added: 2026-07-10
- auto_source_topic_id: 28963
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-105-july-7-2026/28963
- desc: |
  EIPまたはERCの提案が承認され、Ethereumプロトコルの一部として実装されるか、標準として確立された状態。この状態のEIP/ERCは変更されないことが期待されます。

## EIP Board
- ja: EIPボード
- related: [EIP, EIP Editor]
- auto_added: 2026-07-10
- auto_source_topic_id: 28963
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-105-july-7-2026/28963
- desc: |
  Ethereum Improvement Proposal (EIP) のプロセスを監督し、EIPのステータス変更や承認に関する決定を行う委員会。EIPの品質と一貫性を維持する役割を担います。

## manual merkle proofing
- ja: 手動Merkle証明検証（manual Merkle proofing）
- related: [Merkle proof, fraudulent fork]
- auto_added: 2026-07-10
- auto_source_topic_id: 28960
- auto_source_url: https://ethereum-magicians.org/t/bounty-incentivised-manual-merkle-proofing-good-for-newcomers-and-extra-security/28960
- desc: |
  ユーザーが手動でMerkle証明を検証し、既存のブロックと他のユーザーのブロックをリンクするプロセス。不正なフォークを発見した場合に報酬を得るメカニズムと組み合わされることで、新規ユーザーのネットワークへの信頼構築とセキュリティ強化を目指す。

## fraudulent fork
- ja: 不正なフォーク（fraudulent fork）
- related: [fork, censorship resistance]
- auto_added: 2026-07-10
- auto_source_topic_id: 28960
- auto_source_url: https://ethereum-magicians.org/t/bounty-incentivised-manual-merkle-proofing-good-for-newcomers-and-extra-security/28960
- desc: |
  ブロックチェーンにおいて、悪意のある意図を持って作成された分岐。この投稿では、ユーザーが手動でMerkle証明を検証することで、このような不正なフォークを発見し、報告することで報酬を得るメカニズムが提案されている。

## slashed collateral
- ja: スラッシュされた担保（slashed collateral）
- related: [slashing, collateral, Proof of Stake]
- auto_added: 2026-07-10
- auto_source_topic_id: 28960
- auto_source_url: https://ethereum-magicians.org/t/bounty-incentivised-manual-merkle-proofing-good-for-newcomers-and-extra-security/28960
- desc: |
  EthereumのProof of Stake (PoS) システムにおいて、バリデーターがプロトコルルールに違反する不正行為（例: 二重署名、不適切な提案）を行った際に、その担保として預け入れたETHの一部または全部が没収されること。没収された担保は、不正行為の抑止とネットワークのセキュリティ維持に貢献する。

## embedded wallets
- ja: 組み込み型ウォレット
- auto_added: 2026-07-10
- auto_source_topic_id: 28955
- auto_source_url: https://ethereum-magicians.org/t/a-simple-open-source-embedded-wallet-pattern-for-ethereum/28955
- desc: |
  アプリケーションやウェブサイトに直接統合され、ユーザーが外部のウォレット拡張機能やアプリを必要とせずに暗号資産やブロックチェーン操作を行えるようにするウォレット。特に非クリプトネイティブユーザーのオンボーディングを容易にする。

## WebAuthn PRF extension
- ja: WebAuthn PRF拡張機能 (WebAuthn Pseudo Random Function extension)
- aliases: [PRF extension]
- related: [WebAuthn]
- auto_added: 2026-07-10
- auto_source_topic_id: 28955
- auto_source_url: https://ethereum-magicians.org/t/a-simple-open-source-embedded-wallet-pattern-for-ethereum/28955
- desc: |
  W3Cによって提案され、主要なブラウザやモバイルOSでサポートされているWebAuthnの拡張機能。これにより、ブラウザ内でポータブルなネイティブEthereumキーを生成し、デバイス間でアクセスできるようになる。

## signing kernel
- ja: 署名カーネル
- related: [embedded wallets, branding layer]
- auto_added: 2026-07-10
- auto_source_topic_id: 28955
- auto_source_url: https://ethereum-magicians.org/t/a-simple-open-source-embedded-wallet-pattern-for-ethereum/28955
- desc: |
  組み込み型ウォレットのアーキテクチャにおける低レベルの署名ユーティリティの不変な実装。クレデンシャル作成とペイロードへの署名を処理し、ユーザーの秘密鍵はこのコンテキストから離れない。

## branding layer
- ja: ブランディング層
- related: [embedded wallets, signing kernel]
- auto_added: 2026-07-10
- auto_source_topic_id: 28955
- auto_source_url: https://ethereum-magicians.org/t/a-simple-open-source-embedded-wallet-pattern-for-ethereum/28955
- desc: |
  組み込み型ウォレットのアーキテクチャにおけるポリシー層で、ウォレットのビジネスロジックを決定し、ユーザーにインタラクティブなコンポーネントを提示する。署名カーネルのiframeをマウントし、JSON-RPCメソッドを実装する。

## nested iframe pattern
- ja: ネストされたiframeパターン
- related: [embedded wallets, signing kernel, branding layer]
- auto_added: 2026-07-10
- auto_source_topic_id: 28955
- auto_source_url: https://ethereum-magicians.org/t/a-simple-open-source-embedded-wallet-pattern-for-ethereum/28955
- desc: |
  組み込み型ウォレットの実装において、ウォレットの機能をサードパーティサイトでプロバイダーとして利用可能にするために、複数のiframeを階層的に埋め込むアーキテクチャパターン。

## trace rows
- ja: トレース行
- related: [STARK, execution trace]
- auto_added: 2026-07-11
- auto_source_topic_id: 25417
- auto_source_url: https://ethresear.ch/t/qingming-stark-g64-a-goldilocks-stark-backend-on-amd-rocm-hip/25417
- desc: |
  STARKなどのゼロ知識証明システムにおいて、証明対象となる計算の実行トレースを構成する個々の状態またはステップ。各行は計算のある時点でのシステムの状態を表します。

## proof-carrying computation
- ja: 証明付き計算 (Proof-Carrying Computation)
- aliases: [PCC]
- related: [zero-knowledge proof, verifiable computation, rollup]
- auto_added: 2026-07-11
- auto_source_topic_id: 25417
- auto_source_url: https://ethresear.ch/t/qingming-stark-g64-a-goldilocks-stark-backend-on-amd-rocm-hip/25417
- desc: |
  計算結果にその正当性を保証する暗号学的証明を付与する計算パラダイム。これにより、結果の検証者は計算を再実行することなく、その正確性を信頼できます。

## Osaka
- ja: 大阪 (Osaka)
- related: [bpo]
- auto_added: 2026-07-11
- auto_source_topic_id: 28981
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-30-july-13-2026/28981
- desc: |
  Ethereumの次期アップグレードのコードネームの一つ。特定のEIP群を導入し、ネットワークの機能や性能を向上させることを目的とする。

## BPO
- ja: BPO (Blob Pre-Confirmation)
- aliases: [bpo1, bpo2]
- related: [Osaka, blob]
- auto_added: 2026-07-11
- auto_source_topic_id: 28981
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-30-july-13-2026/28981
- desc: |
  EthereumのOsakaアップグレードに関連する機能またはフェーズの略称。Blob Pre-Confirmationの可能性があり、データ可用性レイヤーの改善やトランザクション処理の効率化に寄与すると考えられる。

## debug_executionWitness
- ja: debug_executionWitness (デバッグ実行証人)
- related: [execution layer, RPC]
- auto_added: 2026-07-11
- auto_source_topic_id: 28981
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-30-july-13-2026/28981
- desc: |
  Ethereumの実行レイヤーAPIにおけるデバッグ用の仕様。トランザクションの実行過程や状態変化に関する詳細な情報を取得し、開発者が問題の特定や分析を行うのに役立つ。

## AUCIL
- ja: AUCIL (オークションベース・インクルージョンリスト)
- related: [Inclusion list, PBS]
- auto_added: 2026-07-13
- auto_source_topic_id: 25447
- auto_source_url: https://ethresear.ch/t/sybil-attacks-on-aucil/25447
- desc: |
  Proposer-Builder Separation (PBS)における検閲耐性プリミティブの一つで、経済的インセンティブと戦略的参加、価格形成に依存するオークションベースのインクルージョンリスト設計。Sybil攻撃や賄賂攻撃に対する堅牢性が研究されている。

## Sybil attacks
- ja: Sybil攻撃
- related: [Sybil resistance, censorship resistance, DVT]
- auto_added: 2026-07-13
- auto_source_topic_id: 25447
- auto_source_url: https://ethresear.ch/t/sybil-attacks-on-aucil/25447
- desc: |
  ネットワークの参加者が多数の偽のアイデンティティ（Sybil）を作成し、それらを利用してネットワークの合意形成やリソース配分を操作しようとする攻撃。ブロックチェーンの分散性や検閲耐性を脅かす可能性がある。

## bribery attacks
- ja: 賄賂攻撃
- related: [censorship resistance, Sybil attacks, MEV]
- auto_added: 2026-07-13
- auto_source_topic_id: 25447
- auto_source_url: https://ethresear.ch/t/sybil-attacks-on-aucil/25447
- desc: |
  ブロックチェーンシステムにおいて、悪意のあるアクターがプロトコルの参加者（例: ビルダー、バリデーター）に金銭的インセンティブを提供し、特定のトランザクションの包含や除外、あるいは特定の行動を強制しようとする攻撃。検閲耐性を損なう可能性がある。

## executable skill
- ja: 実行可能なスキル
- related: [SkillBinding, SkillRoot, ERC-721]
- auto_added: 2026-07-14
- auto_source_topic_id: 29005
- auto_source_url: https://ethereum-magicians.org/t/token-bound-executable-skills-the-artifact-identity-integrity-layer-under-skill-registries-erc-721-extension/29005
- desc: |
  オフチェーンのランタイム（LLMエージェントランタイムを含む）が、オンチェーンのアンカーに対してバイト単位で検証し、実行できるファイルパッケージ。ERC-721トークンにバインドされることで、そのアイデンティティと整合性が保証されます。

## SkillBinding
- ja: スキルバインディング
- related: [executable skill, mdHash, packageHash, version]
- auto_added: 2026-07-14
- auto_source_topic_id: 29005
- auto_source_url: https://ethereum-magicians.org/t/token-bound-executable-skills-the-artifact-identity-integrity-layer-under-skill-registries-erc-721-extension/29005
- desc: |
  実行可能なスキルをオンチェーンで表現するデータ構造。`mdHash`（プライマリ文書のSHA-256ハッシュ）、`packageHash`（SkillRootのSHA-256ハッシュ）、および契約によってインクリメントされる`version`で構成され、スキルの整合性と履歴をコミットします。

## update authority
- ja: 更新権限
- related: [SkillBinding, ERC-721]
- auto_added: 2026-07-14
- auto_source_topic_id: 29005
- auto_source_url: https://ethereum-magicians.org/t/token-bound-executable-skills-the-artifact-identity-integrity-layer-under-skill-registries-erc-721-extension/29005
- desc: |
  実行可能なスキルの`SkillBinding`を更新する権利。これはERC-721トークンの所有権とは別に定義され、スキルの発行権限として機能し、コンテンツの変更を管理します。

## SkillRoot
- ja: スキルルート
- related: [executable skill, DAG-CBOR, packageHash]
- auto_added: 2026-07-14
- auto_source_topic_id: 29005
- auto_source_url: https://ethereum-magicians.org/t/token-bound-executable-skills-the-artifact-identity-integrity-layer-under-skill-registries-erc-721-extension/29005
- desc: |
  実行可能なスキルのファイルパッケージ全体をカバーする、決定論的にエンコードされたコンテンツアドレス指定オブジェクトグラフ。`packageHash`によってその整合性が保証され、パッケージ内のすべてのファイルへの依存関係を定義します。

## DAG-CBOR
- ja: DAG-CBOR (Directed Acyclic Graph - Concise Binary Object Representation)
- related: [SkillRoot, IPLD]
- auto_added: 2026-07-14
- auto_source_topic_id: 29005
- auto_source_url: https://ethereum-magicians.org/t/token-bound-executable-skills-the-artifact-identity-integrity-layer-under-skill-registries-erc-721-extension/29005
- desc: |
  決定論的な有向非巡回グラフ形式のCBOR（Concise Binary Object Representation）。この提案では、実行可能なスキルのファイルパッケージ（SkillRoot）をエンコードするために使用され、バイト単位の整合性と再現性を保証します。

## Checkpoint
- ja: チェックポイント
- related: [Epoch Boundary Block, Finalization]
- auto_added: 2026-07-14
- auto_source_topic_id: 29003
- auto_source_url: https://ethereum-magicians.org/t/eip-8333-align-checkpoint-with-epoch-boundary-block/29003
- desc: |
  Ethereumのコンセンサス層において、特定の時点でのブロックチェーンの状態を確定させるための参照点。ファイナリティの達成や同期の効率化に利用されます。

## Epoch Boundary Block
- ja: エポック境界ブロック
- related: [Epoch, Checkpoint]
- auto_added: 2026-07-14
- auto_source_topic_id: 29003
- auto_source_url: https://ethereum-magicians.org/t/eip-8333-align-checkpoint-with-epoch-boundary-block/29003
- desc: |
  Ethereumのコンセンサス層において、エポックの開始または終了を示す特定のブロック。チェックポイントとして機能し、ファイナリティの決定やネットワークの同期に重要な役割を果たします。

## Subjective Human Oracle Network
- ja: 主観的ヒューマンオラクルネットワーク (SHON)
- aliases: [SHON]
- related: [Human Oracle, DAO, Oracle]
- auto_added: 2026-07-15
- auto_source_topic_id: 25459
- auto_source_url: https://ethresear.ch/t/bounding-collusion-in-capital-allocation-daos-via-subjective-human-oracles/25459
- desc: |
  提案されたフレームワークにおいて、リアルワールドの物理的インフラストラクチャの資金吸収能力と正当性を検証するために導入される分散型ヒューマンオラクルネットワーク。悪意のあるアクターによるガバナンス攻撃を防ぐため、提案がオンチェーンガバナンス層に到達する前に投票配分の上限を動的に設定する。

## Capital Allocation DAO
- ja: 資金配分DAO
- related: [DAO, Token-weighted voting, Plutocratic capture]
- auto_added: 2026-07-15
- auto_source_topic_id: 25459
- auto_source_url: https://ethresear.ch/t/bounding-collusion-in-capital-allocation-daos-via-subjective-human-oracles/25459
- desc: |
  リアルワールドの物理的インフラストラクチャ（慈善事業、公共財など）への資金配分を管理する分散型自律組織。トークン加重投票の性質上、金権政治的支配や共謀攻撃に対して脆弱である。

## Physical Verification
- ja: 物理的検証
- related: [Subjective Human Oracle Network, Real-world asset]
- auto_added: 2026-07-15
- auto_source_topic_id: 25459
- auto_source_url: https://ethresear.ch/t/bounding-collusion-in-capital-allocation-daos-via-subjective-human-oracles/25459
- desc: |
  オンチェーンガバナンス層が物理的なオフラインエンティティの資金吸収能力と正当性を正確に検証するために、リアルワールドで行われる監査プロセス。提案されたSHONフレームワークでは、分散型ボランティアによって実施される。

## Capacity Assessment
- ja: 能力評価
- related: [Physical Verification, Subjective Human Oracle Network]
- auto_added: 2026-07-15
- auto_source_topic_id: 25459
- auto_source_url: https://ethresear.ch/t/bounding-collusion-in-capital-allocation-daos-via-subjective-human-oracles/25459
- desc: |
  物理的なオフラインエンティティが要求された資金を運用する能力を評価するプロセス。SHONフレームワークでは、物理的検証と合わせて、提案されたプロジェクトが実際にどれだけの資金を効果的に利用できるかを判断するために行われる。

## Dynamic Voting Cap Generation
- ja: 動的投票上限生成
- related: [Subjective Human Oracle Network, Token-weighted voting, Plutocratic capture]
- auto_added: 2026-07-15
- auto_source_topic_id: 25459
- auto_source_url: https://ethresear.ch/t/bounding-collusion-in-capital-allocation-daos-via-subjective-human-oracles/25459
- desc: |
  Subjective Human Oracle Network (SHON) による物理的検証と能力評価の結果に基づいて、提案に対する最大投票配分額を動的に設定するプロセス。これにより、金権政治的支配や共謀攻撃による過剰な資金抽出を防ぐ。

## Authority Visibility Problem
- ja: 権限可視性問題
- related: [Deterministic Authority Reconstruction, Authority Continuity]
- auto_added: 2026-07-15
- auto_source_topic_id: 25456
- auto_source_url: https://ethresear.ch/t/the-authority-visibility-problem-in-ethereum-governance/25456
- desc: |
  Ethereumガバナンスシステムにおいて、実行証拠は豊富に存在するものの、権限関係が直接的に観察しにくいという課題。権限の起源、伝播、永続性を完全に理解することが困難な状況を指す。

## Deterministic Authority Reconstruction
- ja: 決定論的権限再構築
- related: [Authority Visibility Problem, Authority Continuity, Replay-based Verification]
- auto_added: 2026-07-15
- auto_source_topic_id: 25456
- auto_source_url: https://ethresear.ch/t/the-authority-visibility-problem-in-ethereum-governance/25456
- desc: |
  公開されたガバナンス証拠から、権限関係を体系的かつ再現可能な手順で再構築するプロセス。これにより、異なるオブザーバー間でも一貫した分析結果が得られる基盤を提供する。

## Authority Continuity
- ja: 権限の継続性
- related: [Authority Visibility Problem, Deterministic Authority Reconstruction]
- auto_added: 2026-07-15
- auto_source_topic_id: 25456
- auto_source_url: https://ethresear.ch/t/the-authority-visibility-problem-in-ethereum-governance/25456
- desc: |
  ガバナンス権限が時間とともにどのように維持、変化、伝播していくかという特性。個々のイベントではなく、連続する制度的状態として権限の進化を捉える。

## Replay-based Verification
- ja: リプレイベース検証
- related: [Deterministic Authority Reconstruction, Replay Equivalence]
- auto_added: 2026-07-15
- auto_source_topic_id: 25456
- auto_source_url: https://ethresear.ch/t/the-authority-visibility-problem-in-ethereum-governance/25456
- desc: |
  ガバナンス活動の実行証拠を再実行（リプレイ）することで、再構築された権限関係やその解釈が元の証拠と一貫しているかを評価する検証手法。

## EVM Code
- ja: EVMコード
- related: [EVM, Bytecode]
- auto_added: 2026-07-15
- auto_source_topic_id: 29013
- auto_source_url: https://ethereum-magicians.org/t/eip-8337-validated-evm-code/29013
- desc: |
  Ethereum Virtual Machine (EVM) が実行するバイトコード。スマートコントラクトのロジックを表現し、ブロックチェーン上で実行される。

## Validated EVM Code
- ja: 検証済みEVMコード
- related: [EVM Code, EIP-8337]
- auto_added: 2026-07-15
- auto_source_topic_id: 29013
- auto_source_url: https://ethereum-magicians.org/t/eip-8337-validated-evm-code/29013
- desc: |
  EIP-8337で提案されている、特定の検証ルールを満たすEthereum Virtual Machine (EVM) のバイトコード。これにより、コードの安全性や挙動の予測可能性が向上する。

## Timelock Account recovery
- ja: タイムロックアカウントリカバリー
- related: [Smart Account, Account Abstraction, ERC-4337, ERC-7579]
- auto_added: 2026-07-15
- auto_source_topic_id: 29009
- auto_source_url: https://ethereum-magicians.org/t/timelock-account-recovery-a-trust-minimized-recovery-system-for-smart-accounts/29009
- desc: |
  ERC-4337/7579スマートアカウント向けの、信頼を最小化したリカバリーシステム。信頼できる第三者にリカバリー権限を与える代わりに、誰でも参加できるパーミッションレスな経済ゲームとしてリカバリーを機能させる。

## guardian model
- ja: ガーディアンモデル
- related: [Smart Account, Account Abstraction]
- auto_added: 2026-07-15
- auto_source_topic_id: 29009
- auto_source_url: https://ethereum-magicians.org/t/timelock-account-recovery-a-trust-minimized-recovery-system-for-smart-accounts/29009
- desc: |
  スマートアカウントのリカバリーにおいて、信頼できる第三者（ガーディアン）にリカバリー権限を付与する方式。アカウント所有者が秘密鍵を紛失した場合などに、ガーディアンの承認によってアカウントを復旧させる。

## hidden watchtowers
- ja: 隠されたウォッチタワー
- related: [watchtower, off-chain monitoring, censorship resistance]
- auto_added: 2026-07-15
- auto_source_topic_id: 29009
- auto_source_url: https://ethereum-magicians.org/t/timelock-account-recovery-a-trust-minimized-recovery-system-for-smart-accounts/29009
- desc: |
  オフチェーンでブロックチェーンの状態を監視し、不正行為や特定のイベントを検知するエンティティ。特に、攻撃者からその存在や活動を隠蔽することで、検知能力を高めることを意図する。

## Bundled Attestation Propagation
- ja: バンドル化されたアッテステーション伝播
- related: [Attestation, Bundle, gossipsub]
- auto_added: 2026-07-15
- auto_source_topic_id: 29008
- auto_source_url: https://ethereum-magicians.org/t/eip-8334-bundled-attestation-propagation/29008
- desc: |
  複数のアッテステーションをバンドル（束ねる）して効率的に伝播させるシステム。EIP-8334で提案されており、gossipsubの部分メッセージ機能を利用してネットワーク負荷を軽減することを目指します。

## gossipsub
- ja: ゴシップサブ
- related: [P2P network, Attestation]
- auto_added: 2026-07-15
- auto_source_topic_id: 29008
- auto_source_url: https://ethereum-magicians.org/t/eip-8334-bundled-attestation-propagation/29008
- desc: |
  P2Pネットワークにおけるトピックベースのメッセージ伝播プロトコル。Ethereumのコンセンサス層で、アッテステーションなどの重要なメッセージを効率的かつスケーラブルにノード間で共有するために利用されます。

## CBOR
- ja: CBOR (Concise Binary Object Representation)
- related: [EIP-8130, ERC-8340]
- auto_added: 2026-07-16
- auto_source_topic_id: 29022
- auto_source_url: https://ethereum-magicians.org/t/erc-8340-transaction-metadata-encoding/29022
- desc: |
  データ構造をコンパクトに表現するためのバイナリシリアライゼーションフォーマット。EthereumのEIPやERCにおいて、トランザクションメタデータなどのエンコーディングに利用される。

## call scoping
- ja: コールスコープ設定
- related: [account abstraction, ERC-8130]
- auto_added: 2026-07-16
- auto_source_topic_id: 29022
- auto_source_url: https://ethereum-magicians.org/t/erc-8340-transaction-metadata-encoding/29022
- desc: |
  トランザクション内の特定の関数呼び出し（call）に対して、権限や制約の範囲を設定する概念。アカウント抽象化の文脈で、きめ細やかなアクセス制御やセキュリティ強化のために用いられる。

## selective disclosure
- ja: 選択的開示
- related: [zero-knowledge proof, privacy]
- auto_added: 2026-07-16
- auto_source_topic_id: 29022
- auto_source_url: https://ethereum-magicians.org/t/erc-8340-transaction-metadata-encoding/29022
- desc: |
  プライバシー保護技術において、ある情報セットの中から、検証に必要な最小限の情報のみを選択的に開示するメカニズム。ゼロ知識証明などと組み合わせて、オンチェーンでのプライバシーを強化するために利用される。

## commitment digest
- ja: コミットメントダイジェスト
- related: [commitment, salted commitment]
- auto_added: 2026-07-16
- auto_source_topic_id: 29022
- auto_source_url: https://ethereum-magicians.org/t/erc-8340-transaction-metadata-encoding/29022
- desc: |
  あるデータに対するコミットメントのハッシュ値またはダイジェスト。データ自体を直接開示することなく、そのデータに対するコミットメントを表現し、後でデータを開示してコミットメントが正しかったことを証明するために使用される。

## salted commitment
- ja: ソルト付きコミットメント
- related: [commitment, commitment digest]
- auto_added: 2026-07-16
- auto_source_topic_id: 29022
- auto_source_url: https://ethereum-magicians.org/t/erc-8340-transaction-metadata-encoding/29022
- desc: |
  コミットメントを作成する際に、元のデータにランダムな値（ソルト）を追加してからハッシュ化する手法。これにより、同じデータに対するコミットメントが常に異なる値となり、ブルートフォース攻撃や辞書攻撃に対する耐性を高める。

## Cohort Order Book
- ja: コホートオーダーブック
- related: [Cohort, Generational fungible liquidity, Batch-FIFO]
- auto_added: 2026-07-16
- auto_source_topic_id: 29018
- auto_source_url: https://ethereum-magicians.org/t/cohort-order-book-an-o-1-fully-on-chain-limit-order-book-via-generational-fungible-liquidity/29018
- desc: |
  各価格帯の注文を時間順の「コホート」にまとめることで、O(1)のフィルを可能にするオンチェーンの指値注文板。部分フィルが正確で、キャンセルも容易な設計が特徴です。

## Cohort
- ja: コホート
- related: [Cohort Order Book, Staging cohort, Open cohort, Generational fungible liquidity]
- auto_added: 2026-07-16
- auto_source_topic_id: 29018
- auto_source_url: https://ethereum-magicians.org/t/cohort-order-book-an-o-1-fully-on-chain-limit-order-book-via-generational-fungible-liquidity/29018
- desc: |
  コホートオーダーブックにおいて、各価格帯の流動性をまとめるために使用される、時間順に並べられた代替可能なバッチ。新しい注文を受け付ける「Staging」と、現在フィルされている「Open」の2つの状態があります。

## One-sided add
- ja: 片側流動性追加 (One-sided add)
- aliases: [one-sided liquidity add]
- related: [Cohort Order Book, AMM]
- auto_added: 2026-07-16
- auto_source_topic_id: 29018
- auto_source_url: https://ethereum-magicians.org/t/cohort-order-book-an-o-1-fully-on-chain-limit-order-book-via-generational-fungible-liquidity/29018
- desc: |
  指値注文板やAMMにおいて、特定の価格帯で単一のトークンのみを追加して流動性を提供すること。部分的にフィルされた価格レベルで、プロラタAMMでは困難な操作であり、コホートオーダーブックが解決を目指す主要な課題の一つです。

## Generational fungible liquidity
- ja: 世代別代替可能流動性 (Generational fungible liquidity)
- related: [Cohort Order Book, Cohort]
- auto_added: 2026-07-16
- auto_source_topic_id: 29018
- auto_source_url: https://ethereum-magicians.org/t/cohort-order-book-an-o-1-fully-on-chain-limit-order-book-via-generational-fungible-liquidity/29018
- desc: |
  コホートオーダーブックの核となる概念で、各価格帯の流動性が時間順の「コホート」として代替可能なバッチにまとめられること。これにより、O(1)のフィルと片側流動性追加のクリーンな処理が可能になります。

## Batch-FIFO
- ja: バッチFIFO (Batch-FIFO)
- related: [Cohort Order Book, Cohort, FIFO]
- auto_added: 2026-07-16
- auto_source_topic_id: 29018
- auto_source_url: https://ethereum-magicians.org/t/cohort-order-book-an-o-1-fully-on-chain-limit-order-book-via-generational-fungible-liquidity/29018
- desc: |
  コホートオーダーブックで採用されている注文処理の順序付けメカニズム。コホート内ではプロラタ、コホート間ではFIFO（先入れ先出し）で処理されるため、粗い時間優先順位付けとなります。MEVやフロントランニングの懸念が指摘されています。

## Two-Phase Asset Transfers
- ja: 二段階資産転送
- related: [ERC-8339, ITwoPhaseEscrow]
- auto_added: 2026-07-16
- auto_source_topic_id: 29017
- auto_source_url: https://ethereum-magicians.org/t/erc-8339-two-phase-asset-transfers/29017
- desc: |
  送信者が転送を開始し、資産がエスクローにロックされ、指定された受信者が承認するまで決済されない資産転送の標準。受信者は承認するまでいつでも拒否でき、期限後は送信者が資産を取り戻せる。

## ITwoPhaseEscrow
- ja: ITwoPhaseEscrow（二段階エスクロー）
- related: [Two-Phase Asset Transfers, ERC-8339]
- auto_added: 2026-07-16
- auto_source_topic_id: 29017
- auto_source_url: https://ethereum-magicians.org/t/erc-8339-two-phase-asset-transfers/29017
- desc: |
  ERC-8339で定義される標準エスクローインターフェース。資産の二段階転送のライフサイクル（開始、承認、拒否、期限切れ後の回収）を管理する。

## Mempool-safe Second Factor
- ja: メムプールセーフな第二要素
- related: [Two-Phase Asset Transfers, Mempool]
- auto_added: 2026-07-16
- auto_source_topic_id: 29017
- auto_source_url: https://ethereum-magicians.org/t/erc-8339-two-phase-asset-transfers/29017
- desc: |
  ERC-8339の二段階資産転送で採用されている、メムプールでの情報漏洩リスクを考慮した第二要素認証メカニズム。秘密鍵そのものではなく、秘密鍵による署名を用いることで、トランザクションがリバートした場合でも秘密鍵がオンチェーンで公開されることを防ぐ。

## Poisoned Address
- ja: ポイズンドアドレス
- related: [Address Spoofing, Phishing]
- auto_added: 2026-07-16
- auto_source_topic_id: 29017
- auto_source_url: https://ethereum-magicians.org/t/erc-8339-two-phase-asset-transfers/29017
- desc: |
  ユーザーを欺いて資金を送金させることを目的とした、悪意のあるアドレス。正規のアドレスと似た文字列を使用したり、アドレス帳を汚染したりする手法が用いられることがある。

## Wallet Call Gas Limit Override Capability
- ja: ウォレットコールガス制限上書き機能
- related: [Account Abstraction, Smart Contract Wallet]
- auto_added: 2026-07-16
- auto_source_topic_id: 28998
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-106-july-14-2026/28998
- desc: |
  スマートコントラクトウォレットが、トランザクション実行時に設定されるガス制限を上書きできる機能。これにより、特定の操作に対して柔軟なガス管理が可能になり、ユーザーエクスペリエンスやプログラマビリティが向上します。

## private payment mechanism
- ja: プライベート決済メカニズム
- related: [privacy primitive, shielded pool]
- auto_added: 2026-07-18
- auto_source_topic_id: 25471
- auto_source_url: https://ethresear.ch/t/privacy-guardians-2-0/25471
- desc: |
  決済の送信者、受信者、金額などの情報を秘匿し、プライバシーを保護しながらブロックチェーン上での取引を可能にする仕組み。ゼロ知識証明などの暗号技術が用いられることが多い。

## honeypot
- ja: ハニーポット
- related: [scam, exploit]
- auto_added: 2026-07-18
- auto_source_topic_id: 25471
- auto_source_url: https://ethresear.ch/t/privacy-guardians-2-0/25471
- desc: |
  攻撃者を引き寄せて資金を盗もうとするように見せかけ、実際には攻撃者の資金を罠にかけるように設計されたスマートコントラクト。セキュリティ研究や詐欺対策で用いられる。

## Partial Execution Payload Commitments
- ja: 部分的実行ペイロードコミットメント
- related: [Execution Payload, Commitment, EIP-8341]
- auto_added: 2026-07-18
- auto_source_topic_id: 29030
- auto_source_url: https://ethereum-magicians.org/t/eip-8341-partial-execution-payload-commitments/29030
- desc: |
  EIP-8341で提案されている概念で、Ethereumの実行ペイロード全体ではなく、その一部に対して行われるコミットメントです。これにより、データ可用性や検証の効率化が図られる可能性があります。

## Sovereign Space
- ja: ソブリンスペース (主権空間)
- related: [Privacy as Predicate, Observer Removal]
- auto_added: 2026-07-21
- auto_source_topic_id: 25485
- auto_source_url: https://ethresear.ch/t/sovereign-space-when-values-need-architecture/25485
- desc: |
  テクノロジーが提供する、組織の運営者や外部圧力に依存しない真の保証された空間を指します。特に、アーキテクチャの対称性に基づいて、システムの出力がオペレーターの変換に対して不変であるという原則に立脚します。

## Privacy as Predicate
- ja: 述語としてのプライバシー
- related: [Sovereign Space, Cryptographic Model]
- auto_added: 2026-07-21
- auto_source_topic_id: 25485
- auto_source_url: https://ethresear.ch/t/sovereign-space-when-values-need-architecture/25485
- desc: |
  プライバシーを、プロトコルが誰によって操作されるか、規制圧力、あるいは創設組織の存続に関わらず成立する数学的特性として定義するモデルです。アクセス制御に依存する「ポリシーとしてのプライバシー」とは対照的です。

## Observer Contamination
- ja: 観測者汚染
- related: [Observer Removal, Blind Session]
- auto_added: 2026-07-21
- auto_source_topic_id: 25485
- auto_source_url: https://ethresear.ch/t/sovereign-space-when-values-need-architecture/25485
- desc: |
  システム設計において、可視化された投票パターン、評判リスク、審議への社会的圧力などの中間シグナルが漏洩し、集団的意思決定を歪める失敗モードを指します。プロトコルレベルでの能動的な抑制が必要とされます。

## Blind Session
- ja: ブラインドセッション
- related: [Observer Removal, Privacy as Predicate]
- auto_added: 2026-07-21
- auto_source_topic_id: 25485
- auto_source_url: https://ethresear.ch/t/sovereign-space-when-values-need-architecture/25485
- desc: |
  観測者汚染を防ぐための構造的原則として、暗号学的に強制されるセッションです。中間結果が同期復号化されるまでシステムオペレーターを含むすべての参加者から不可視となり、シグナル完全性を確保します。

## Stochastic Exit
- ja: 確率的脱出
- related: [Consensus Threshold, Itô’s Equation, Wiener Process]
- auto_added: 2026-07-21
- auto_source_topic_id: 25485
- auto_source_url: https://ethresear.ch/t/sovereign-space-when-values-need-architecture/25485
- desc: |
  集団シグナルが合意閾値に達しない場合に活性化されるメカニズムです。形式論理が終了する局所的最小値からの脱出を可能にするため、決定論的探索とウィーナー過程（伊藤の式）を組み合わせます。

## Silent, One-Shot threshold encryption
- ja: サイレント・ワンショット閾値暗号 (Silent, One-Shot threshold encryption)
- related: [Threshold encryption]
- auto_added: 2026-07-21
- auto_source_topic_id: 29042
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-7-july-22-2026/29042
- desc: |
  閾値暗号の一種で、暗号文の復号鍵が複数の参加者に分散され、一定数以上の参加者が協力することで復号可能になる。特に「サイレント」は通信オーバーヘッドが低いことを、「ワンショット」は一度きりの使用を意味し、特定の暗号スキームを指す。

## Post Quantum transaction signature
- ja: ポスト量子トランザクション署名 (PQTS)
- aliases: [PQTS]
- related: [Post-Quantum Cryptography, Quantum-resistant signature, Transaction]
- auto_added: 2026-07-21
- auto_source_topic_id: 29041
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-transaction-signature-pqts-breakout-12/29041
- desc: |
  量子コンピュータによる攻撃に耐性を持つように設計されたトランザクション署名方式。Ethereumなどのブロックチェーンにおいて、将来的な量子脅威からトランザクションのセキュリティを確保するために研究・開発が進められている。

## Mechanized Functor Tower
- ja: 機械化された関手塔 (Mechanized Functor Tower)
- related: [Coupling Breadth, Natural Transformation, Cross-Domain State Preservation]
- auto_added: 2026-07-22
- auto_source_topic_id: 25491
- auto_source_url: https://ethresear.ch/t/a-mechanized-functor-tower-for-cross-domain-state-preservation/25491
- desc: |
  異なる同期ドメイン間の状態保存を検証するための、形式的に機械化されたフレームワーク。状態の結合強度を階層化された関手としてモデル化し、各レベルが特定の結合の広さ（coupling breadth）に対応する。

## Cross-Domain State Preservation
- ja: クロスドメイン状態保存 (Cross-Domain State Preservation)
- related: [Synchronization Domains, Mechanized Functor Tower]
- auto_added: 2026-07-22
- auto_source_topic_id: 25491
- auto_source_url: https://ethresear.ch/t/a-mechanized-functor-tower-for-cross-domain-state-preservation/25491
- desc: |
  複数の異なるブロックチェーン（ドメイン）間で、資産やデータの状態が整合性を保ちながら維持される特性。特に、あるドメインでの状態遷移が別のドメインでもその法的・意味的効果を維持することを指す。

## Coupling Breadth
- ja: 結合の広さ (Coupling Breadth)
- related: [Mechanized Functor Tower, Synchronization Domains, Asset Degree]
- auto_added: 2026-07-22
- auto_source_topic_id: 25491
- auto_source_url: https://ethresear.ch/t/a-mechanized-functor-tower-for-cross-domain-state-preservation/25491
- desc: |
  資産の状態がいくつのチェーン（ドメイン）にまたがってサポートされているかを示す指標。この概念は、状態保存の強度を階層化する「関手塔」の各レベルを定義するために用いられる。

## Natural Transformation
- ja: 自然変換 (Natural Transformation)
- related: [Functor, Category Theory, Mechanized Functor Tower]
- auto_added: 2026-07-22
- auto_source_topic_id: 25491
- auto_source_url: https://ethresear.ch/t/a-mechanized-functor-tower-for-cross-domain-state-preservation/25491
- desc: |
  カテゴリー理論における概念で、2つの関手間の構造を保存する写像。この文脈では、結合の広さの異なるレベル間で状態を「忘れる」操作が、規制上の状態遷移と可換であることを形式的に証明するために用いられる。

## Aggregate degrees
- ja: 集約度 (Aggregate degrees)
- related: [Coupling Breadth, Asset Degree, Fungibility]
- auto_added: 2026-07-22
- auto_source_topic_id: 25491
- auto_source_url: https://ethresear.ch/t/a-mechanized-functor-tower-for-cross-domain-state-preservation/25491
- desc: |
  異なる宣言された結合の広さ（degree）を持つ単位が単一の表現を共有する場合に、それらをどのように保守的に集約するかという課題。資産の表現力や代替可能性に影響を与える。

## selector management
- ja: セレクター管理
- related: [function selector, facet, modular proxy architectures]
- auto_added: 2026-07-22
- auto_source_topic_id: 29054
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-cento-proxy-index-based-multi-facet-proxy/29054
- desc: |
  モジュラープロキシアーキテクチャにおいて、スマートコントラクトの機能セレクターを登録、更新、削除するプロセス。デプロイ、アップグレード、プロトコル保守を通じて継続的な懸念事項となる。

## routing index
- ja: ルーティングインデックス
- related: [Cento Proxy, facet, protocol routing]
- auto_added: 2026-07-22
- auto_source_topic_id: 29054
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-cento-proxy-index-based-multi-facet-proxy/29054
- desc: |
  Cento Proxyのようなモジュラープロキシアーキテクチャで、特定のファセット（実装モジュール）を一意に識別するために使用されるコンパクトなインデックス。関数セレクターとは独立して、プロトコルルーティングをファセット中心にするための仕組み。

## Gas station network
- ja: ガスステーションネットワーク (GSN)
- aliases: [GSN]
- related: [Account Abstraction]
- auto_added: 2026-07-22
- auto_source_topic_id: 29051
- auto_source_url: https://ethereum-magicians.org/t/erc-1613-gas-station-network/29051
- desc: |
  ユーザーが直接ガス料金を支払うことなく、第三者（リレイヤー）がガス料金を肩代わりし、後でユーザーから回収する仕組みを提供するネットワーク。これにより、ユーザーはETHを保有していなくてもトランザクションを実行できる。

## finalizedBlockHash
- ja: ファイナライズされたブロックハッシュ
- related: [finalization, safeBlockHash, consensus layer]
- auto_added: 2026-07-22
- auto_source_topic_id: 29050
- auto_source_url: https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050
- desc: |
  Ethereumのコンセンサスレイヤーにおいて、ファイナライズされたと見なされるブロックのハッシュ。このブロックは、プロトコルによって不可逆であることが保証されます。

## CL node
- ja: CLノード (コンセンサスレイヤーノード)
- aliases: [Consensus Layer node]
- related: [Consensus Layer, EL node, validator]
- auto_added: 2026-07-22
- auto_source_topic_id: 29050
- auto_source_url: https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050
- desc: |
  Ethereumのコンセンサスレイヤーを実行するノード。バリデータ機能を担い、ブロックの提案やアテステーションを行います。

## Contract Deactivation
- ja: コントラクト非アクティブ化
- related: [Pause mechanisms, SELFDESTRUCT, terminal lifecycle events]
- auto_added: 2026-07-22
- auto_source_topic_id: 29049
- auto_source_url: https://ethereum-magicians.org/t/contract-deactivation/29049
- desc: |
  スマートコントラクトが一時停止ではなく、永続的に非アクティブ化された状態であることを示す標準的なシグナルです。ウォレットやプロトコルがコントラクトの終焉を確実に検出できるようにすることを目的としています。

## SELFDESTRUCT
- ja: SELFDESTRUCT (自己破壊)
- related: [EIP-6780, EVM]
- auto_added: 2026-07-22
- auto_source_topic_id: 29049
- auto_source_url: https://ethereum-magicians.org/t/contract-deactivation/29049
- desc: |
  Ethereum Virtual Machine (EVM) のオペコードの一つで、コントラクトのコードとストレージを削除し、残りのEtherを転送する機能を持つものです。EIP-6780 (Dencun) 以降、その動作が変更され、コントラクトの完全な削除は特定の条件下でのみ可能となりました。

## One-way state
- ja: 一方向状態
- related: [Contract Deactivation, terminal state]
- auto_added: 2026-07-22
- auto_source_topic_id: 29049
- auto_source_url: https://ethereum-magicians.org/t/contract-deactivation/29049
- desc: |
  スマートコントラクトの状態が、一度ある状態に遷移すると元に戻せない性質を持つことを指します。コントラクトの永続的な非アクティブ化など、不可逆なライフサイクルイベントを表現する際に用いられます。

## renounce upgrade authority
- ja: アップグレード権限の放棄
- related: [upgradeable proxies, immutable contract]
- auto_added: 2026-07-22
- auto_source_topic_id: 29049
- auto_source_url: https://ethereum-magicians.org/t/contract-deactivation/29049
- desc: |
  アップグレード可能なプロキシコントラクトにおいて、将来のロジック変更権限を永続的に放棄する行為です。これにより、プロキシコントラクトの実装が事実上不変となり、セキュリティと信頼性が向上します。

## terminal lifecycle events
- ja: 終端ライフサイクルイベント
- related: [Contract Deactivation, Pause mechanisms]
- auto_added: 2026-07-22
- auto_source_topic_id: 29049
- auto_source_url: https://ethereum-magicians.org/t/contract-deactivation/29049
- desc: |
  スマートコントラクトの運用が永続的に終了するようなイベントを指します。一時的な停止とは異なり、コントラクトが二度とアクティブな状態に戻らないことを意味し、非アクティブ化などのメカニズムでシグナルされます。

## NFT-Bound Prediction Markets
- ja: NFT紐付け型予測市場
- related: [ERC-721, Prediction Market]
- auto_added: 2026-07-22
- auto_source_topic_id: 29046
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-nft-bound-prediction-markets-lmsr-pricing-on-chain-state/29046
- desc: |
  ERC-721トークンと1対1で紐付けられたバイナリ（YES/NO）予測市場。市場の状態がオンチェーンに保存され、トークンのtokenURI SVGとしてレンダリングされるため、NFT自体が自己完結型の市場として機能する。

## Logarithmic Market Scoring Rule
- ja: 対数市場スコアリングルール (LMSR)
- aliases: [LMSR]
- related: [Prediction Market, Automated Market Maker]
- auto_added: 2026-07-22
- auto_source_topic_id: 29046
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-nft-bound-prediction-markets-lmsr-pricing-on-chain-state/29046
- desc: |
  予測市場における価格決定アルゴリズムの一つ。市場メーカーの損失を流動性パラメータbによって限定し、流動性に関わらず常に価格を提示できる特性を持つ。本提案では、ネイティブ通貨で決済されるオンチェーンLMSRが採用されている。

## optimistic dispute window
- ja: オプティミスティック紛争期間
- related: [Oracle, Dispute Resolution]
- auto_added: 2026-07-22
- auto_source_topic_id: 29046
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-nft-bound-prediction-markets-lmsr-pricing-on-chain-state/29046
- desc: |
  予測市場の解決プロセスにおいて、オラクルによる結果提案後に設定される異議申し立てが可能な期間。この期間中に異議が申し立てられなければ、提案された結果が確定する。

## launch primitive
- ja: ローンチプリミティブ
- related: [Token Launch, Memecoin]
- auto_added: 2026-07-22
- auto_source_topic_id: 29046
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-nft-bound-prediction-markets-lmsr-pricing-on-chain-state/29046
- desc: |
  新しいトークンやアプリケーションを立ち上げるための基本的な構成要素やメカニズム。本提案では、従来のミームコインのような不透明なトークンではなく、予測市場自体が次世代のローンチプリミティブとなる可能性を提唱している。

## fixed-point math
- ja: 固定小数点演算
- related: [Smart Contract, Precision]
- auto_added: 2026-07-22
- auto_source_topic_id: 29046
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-nft-bound-prediction-markets-lmsr-pricing-on-chain-state/29046
- desc: |
  浮動小数点数ではなく、小数点以下の桁数を固定して数値を表現する演算方法。スマートコントラクトにおいて、浮動小数点演算の非決定性や精度問題を回避し、正確な計算を保証するために用いられる。

## Positive-Sum Coordination
- ja: 正の和の協調 (ポジティブサム・コーディネーション)
- related: [Incentive Design, Microstructure Design]
- auto_added: 2026-07-23
- auto_source_topic_id: 25505
- auto_source_url: https://ethresear.ch/t/positive-sum-microstructure-design-is-the-last-bottleneck/25505
- desc: |
  参加者全員が協力することで、個々の利益だけでなくシステム全体の利益も最大化されるような経済的インセンティブ設計。暗号経済システムにおいて、抽出的なゼロサムゲームではなく、協調的な成果を目指す上で重要な概念。

## Incentive Design
- ja: インセンティブ設計
- related: [Positive-Sum Coordination, Mechanism Design]
- auto_added: 2026-07-23
- auto_source_topic_id: 25505
- auto_source_url: https://ethresear.ch/t/positive-sum-microstructure-design-is-the-last-bottleneck/25505
- desc: |
  参加者の行動を特定の望ましい方向へ誘導するために、経済的報酬や罰則などのインセンティブ構造を設計すること。特にブロックチェーンや暗号経済システムにおいて、プロトコルの安全性や効率性、特定の行動パターンを促すために不可欠な研究分野。

## Microstructure Design
- ja: マイクロストラクチャー設計
- related: [Incentive Design, Positive-Sum Coordination, MEV]
- auto_added: 2026-07-23
- auto_source_topic_id: 25505
- auto_source_url: https://ethresear.ch/t/positive-sum-microstructure-design-is-the-last-bottleneck/25505
- desc: |
  金融市場における取引の仕組みやルール、参加者の行動パターンなどを設計すること。暗号資産の文脈では、オンチェーンの取引市場（AMMなど）やオークションメカニズムなど、特定の市場構造を構築し、望ましい経済的特性（例：正の和の協調）を実現するための設計を指す。

## Ordering Rent
- ja: オーダリング・レント
- related: [MEV, Sandwich Attack]
- auto_added: 2026-07-23
- auto_source_topic_id: 25505
- auto_source_url: https://ethresear.ch/t/positive-sum-microstructure-design-is-the-last-bottleneck/25505
- desc: |
  ブロックチェーンにおいて、トランザクションの順序を操作することで得られる超過利益。特にサンドイッチ攻撃などで、特定の取引の前後で売買を行うことで、被害者の価格インパクトを捕捉する形で発生するMEVの一種。

## Impossibility Triad
- ja: 不可能性の三つ組 (インポッシビリティ・トライアド)
- related: [Mechanism Design, Game Theory]
- auto_added: 2026-07-23
- auto_source_topic_id: 25505
- auto_source_url: https://ethresear.ch/t/positive-sum-microstructure-design-is-the-last-bottleneck/25505
- desc: |
  メカニズム設計において、同時に達成することが困難または不可能な複数の望ましい特性（例：効率性、戦略耐性、予算均衡など）の組み合わせを指す。ギバード-サタースウェイトの定理、グリーン-ラフォン/グローブスの定理、マイヤーソン-サタースウェイトの定理などが代表的。

## Mechanism design
- ja: メカニズム設計
- related: [Incentive design, DeFi protocols]
- auto_added: 2026-07-23
- auto_source_topic_id: 25496
- auto_source_url: https://ethresear.ch/t/call-for-papers-blockchain-defi-and-ai/25496
- desc: |
  参加者のインセンティブを調整し、望ましい結果を達成するためのルールや制度を設計する経済学の分野。DeFiプロトコルにおいて、ユーザーの行動を誘導し、システムの安定性や効率性を確保するために不可欠な概念です。

## Token engineering
- ja: トークンエンジニアリング
- related: [Tokenomics, Mechanism design, Incentive design]
- auto_added: 2026-07-23
- auto_source_topic_id: 25496
- auto_source_url: https://ethresear.ch/t/call-for-papers-blockchain-defi-and-ai/25496
- desc: |
  ブロックチェーンベースのシステムにおけるトークンの経済的、技術的、社会的な側面を設計・分析する学際的な分野。トークンエコノミクスの持続可能性と効率性を確保することを目的とします。

## AI agents
- ja: AIエージェント
- related: [LLM trading agents, Decentralized markets]
- auto_added: 2026-07-23
- auto_source_topic_id: 25496
- auto_source_url: https://ethresear.ch/t/call-for-papers-blockchain-defi-and-ai/25496
- desc: |
  自律的に環境を認識し、目標を達成するために行動する人工知能プログラム。分散型市場やDeFiにおいて、取引戦略の実行、プロトコル管理、データ分析など、様々な役割を果たすことが期待されています。

## Market microstructure with on-chain data
- ja: オンチェーンデータを用いた市場ミクロ構造分析
- related: [Market microstructure, On-chain data, DeFi markets, MEV]
- auto_added: 2026-07-23
- auto_source_topic_id: 25496
- auto_source_url: https://ethresear.ch/t/call-for-papers-blockchain-defi-and-ai/25496
- desc: |
  金融市場における取引の仕組みや価格形成のプロセスを、ブロックチェーン上の公開データ（オンチェーンデータ）を用いて分析する研究分野。DeFi市場の効率性、流動性、MEVなどの特性を理解するために用いられます。

## Security Manifest
- ja: セキュリティマニフェスト
- related: [Pre-Mempool Validation, State Invariants]
- auto_added: 2026-07-23
- auto_source_topic_id: 29056
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-protocol-level-smart-contract-invariant-protection-via-pre-mempool-validation-security-manifests/29056
- desc: |
  スマートコントラクトの意図された挙動、状態の境界、制限された変更などを詳細に記述した標準化されたドキュメント。トランザクション実行前にコントラクトのセキュリティを強制するために使用されます。

## Pre-Mempool Validation
- ja: プレ・メンプール検証
- related: [Security Manifest, Mempool]
- auto_added: 2026-07-23
- auto_source_topic_id: 29056
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-protocol-level-smart-contract-invariant-protection-via-pre-mempool-validation-security-manifests/29056
- desc: |
  トランザクションが標準的なメンプールに入る前に、そのトランザクションがスマートコントラクトのセキュリティマニフェストに違反していないかを検証するプロセス。ゼロデイエクスプロイトを防ぐことを目的とします。

## Infrastructure-Layer Gatekeeper
- ja: インフラ層ゲートキーパー
- related: [Security Manifest, Pre-Mempool Validation]
- auto_added: 2026-07-23
- auto_source_topic_id: 29056
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-protocol-level-smart-contract-invariant-protection-via-pre-mempool-validation-security-manifests/29056
- desc: |
  スマートコントラクトの意図された挙動を強制し、不正なトランザクションが実行されるのを防ぐために、プロトコルレベルで機能するセキュリティメカニズム。プレ・メンプール検証を通じて機能します。

## Specialized Builder Network
- ja: 特殊化されたビルダーネットワーク
- related: [Builder, Pre-Mempool Validation]
- auto_added: 2026-07-23
- auto_source_topic_id: 29056
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-protocol-level-smart-contract-invariant-protection-via-pre-mempool-validation-security-manifests/29056
- desc: |
  保護されたスマートコントラクトをターゲットとするトランザクションに対し、高度な非決定論的チェック（AI/ML脅威モデリングなど）を実行するために設計された、通常のビルダーネットワークとは異なる専門のネットワークです。

## Committee Signature
- ja: 委員会署名
- related: [Cryptographic Proof]
- auto_added: 2026-07-23
- auto_source_topic_id: 29056
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-protocol-level-smart-contract-invariant-protection-via-pre-mempool-validation-security-manifests/29056
- desc: |
  複数のエンティティ（委員会）が協力して生成する署名。この文脈では、特殊化されたネットワークのノードがトランザクションの安全性を検証した後、その検証結果を証明するために使用されます。

## Over-collateralization
- ja: 過剰担保（過剰担保化）
- related: [Collateral]
- auto_added: 2026-07-24
- auto_source_topic_id: 25510
- auto_source_url: https://ethresear.ch/t/institutional-rwas-mitigating-t-0-risks-via-hardcoded-200-collateral/25510
- desc: |
  担保として提供される資産の価値が、借り入れた資産の価値を上回る状態を指します。DeFiプロトコルにおいて、価格変動リスクや流動性リスクを吸収するために用いられ、本稿ではRWAのT+0決済リスク軽減策として200%の比率が提案されています。

## Protocol-level bank run
- ja: プロトコルレベルの取り付け騒ぎ
- related: [Bank run, Liquidity crisis]
- auto_added: 2026-07-24
- auto_source_topic_id: 25510
- auto_source_url: https://ethresear.ch/t/institutional-rwas-mitigating-t-0-risks-via-hardcoded-200-collateral/25510
- desc: |
  分散型金融プロトコルにおいて、ユーザーが同時に大量の資産引き出し（償還）を要求することで、プロトコルの流動性準備が枯渇し、システムが機能不全に陥る現象です。特にRWAトークン化において、オンチェーンの即時決済と原資産の非流動性のミスマッチにより発生リスクが高まります。

## T+0 settlement
- ja: T+0決済（即時決済）
- aliases: [Instant settlement]
- related: [On-chain settlement, RWA tokenization]
- auto_added: 2026-07-24
- auto_source_topic_id: 25510
- auto_source_url: https://ethresear.ch/t/institutional-rwas-mitigating-t-0-risks-via-hardcoded-200-collateral/25510
- desc: |
  取引が成立したその日のうちに決済が完了する方式を指します。オンチェーン環境では技術的に可能ですが、実世界の非流動性資産（RWA）をトークン化した場合、原資産の決済タイムラインとの間に「時間的デルタ」が生じ、流動性ミスマッチのリスクを引き起こします。

## On-chain safeguards
- ja: オンチェーンセーフガード
- related: [Smart contract logic, Risk management]
- auto_added: 2026-07-24
- auto_source_topic_id: 25510
- auto_source_url: https://ethresear.ch/t/institutional-rwas-mitigating-t-0-risks-via-hardcoded-200-collateral/25510
- desc: |
  ブロックチェーン上のスマートコントラクトロジックに直接組み込まれた、システムを保護するためのメカニズムやルールを指します。本稿では、RWAの流動性リスクを軽減するため、オフチェーンの現金バッファに代わる構造的な解決策として、決定論的な過剰担保化が提案されています。

## Immutable Cryptographic Predicates
- ja: 不変な暗号学的述語
- related: [On-chain Governance]
- auto_added: 2026-07-24
- auto_source_topic_id: 25503
- auto_source_url: https://ethresear.ch/t/mechanism-design-failure-modes/25503
- desc: |
  組織の運営者に関わらず保持されるよう、値を不変な暗号学的述語としてエンコードする設計。オンチェーンガバナンスにおいて、特定の価値やルールを数学的に強制するが、その述語自体の選択は初期の主観性を伴う。

## Adversarially Reachable
- ja: 敵対的に到達可能
- related: [Mechanism Design, Vulnerability]
- auto_added: 2026-07-24
- auto_source_topic_id: 25503
- auto_source_url: https://ethresear.ch/t/mechanism-design-failure-modes/25503
- desc: |
  システム内のラベルやプロパティが、敵対者によって自由に操作または影響を受け、その結果、システムの義務や挙動が意図せず変更されてしまう状態を指す。客観性が求められる場面で主観的なプロキシが使われた場合に発生する脆弱性。

## Work-backed Conflict Resolution
- ja: 作業担保型紛争解決
- related: [Consensus, Proof of Work]
- auto_added: 2026-07-24
- auto_source_topic_id: 25503
- auto_source_url: https://ethresear.ch/t/mechanism-design-failure-modes/25503
- desc: |
  コンセンサスシステムにおいて、紛争解決の客観的な根拠として、計算作業などの検証可能な「作業」を必要とするメカニズム。主観的な評判やネットワーク接続性に基づく解決策と対比され、より堅牢な客観性を提供する。

## Received Floor
- ja: 受容された基盤
- related: [On-chain Governance, Mechanism Design]
- auto_added: 2026-07-24
- auto_source_topic_id: 25503
- auto_source_url: https://ethresear.ch/t/mechanism-design-failure-modes/25503
- desc: |
  ガバナンスシステムにおいて、そのアーキテクチャが強制できるが、システム自体が生成できない根本的な価値や原則。システム外から「受容」される必要があり、自己完結的なガバナンス設計の限界を示す。

## Per-lot Individuation
- ja: ロットごとの個別化
- related: [Cross-domain State, Asset Management]
- auto_added: 2026-07-24
- auto_source_topic_id: 25503
- auto_source_url: https://ethresear.ch/t/mechanism-design-failure-modes/25503
- desc: |
  異なる特性を持つ単位が混在する残高（例：異なる「度合い」を持つ資産）を扱う際に、それらを個別の「ロット」として区別し、それぞれの特性を維持するアプローチ。これにより、高コストな特性がそれを望む当事者に帰属し、敵対的な操作を防ぐ。

## Financial Lease
- ja: ファイナンシャルリース (オンチェーン)
- related: [ERC-8348, Titled Asset]
- auto_added: 2026-07-24
- auto_source_topic_id: 29076
- auto_source_url: https://ethereum-magicians.org/t/erc-8348-financial-lease/29076
- desc: |
  貸し手が資産を調達し、借り手が分割払いを支払い、通常は最終的に購入オプションを持つ信用供与契約を、ブロックチェーン上で標準化するための概念。NFTレンタルとは異なり、分割払い、延滞、購入オプション、譲渡の概念を含む。

## Lessor position as ERC-721
- ja: ERC-721としての貸し手ポジション
- related: [Financial Lease, ERC-721]
- auto_added: 2026-07-24
- auto_source_topic_id: 29076
- auto_source_url: https://ethereum-magicians.org/t/erc-8348-financial-lease/29076
- desc: |
  ファイナンシャルリース契約における貸し手の権利をERC-721トークンとして表現する設計パターン。これにより、リース契約の譲渡や証券化がNFTの転送として扱え、既存のマーケットプレイスやカストディツールとの互換性が生まれる。

## On-chain delinquency tiers
- ja: オンチェーン延滞ティア
- aliases: [Delinquency tiers, InArrears, InDefault]
- related: [Financial Lease]
- auto_added: 2026-07-24
- auto_source_topic_id: 29076
- auto_source_url: https://ethereum-magicians.org/t/erc-8348-financial-lease/29076
- desc: |
  ファイナンシャルリース契約において、延滞状態をブロックチェーン上で管理するための二段階の分類。客観的に支払期日を過ぎた「InArrears」と、正式な宣言を必要とする「InDefault」があり、各管轄区域の法的要件を考慮して設計される。

## Payment imputation
- ja: 支払い充当 (オンチェーン)
- related: [Financial Lease]
- auto_added: 2026-07-24
- auto_source_topic_id: 29076
- auto_source_url: https://ethereum-magicians.org/t/erc-8348-financial-lease/29076
- desc: |
  オンチェーンのファイナンシャルリース契約において、受け取った支払いをペナルティ、利息、元本にどのように割り当てるかという会計処理。管轄区域によって強制される順序が異なるため、標準では順序を特定せず、オフチェーンでの再構築を可能にする設計が検討される。

## Tokenized lessee position
- ja: トークン化された借り手ポジション
- aliases: [Lessee as a position]
- related: [Financial Lease, ERC-721]
- auto_added: 2026-07-24
- auto_source_topic_id: 29076
- auto_source_url: https://ethereum-magicians.org/t/erc-8348-financial-lease/29076
- desc: |
  ファイナンシャルリース契約における借り手の権利をトークンとして表現する概念。これにより、リース・トゥ・オウンのセカンダリマーケットを可能にするが、コンプライアンスの複雑さが増す可能性があるため、その導入が検討される。

## Multi-lingual Clear Signing
- ja: 多言語対応クリア署名
- related: [Clear Signing]
- auto_added: 2026-07-24
- auto_source_topic_id: 29072
- auto_source_url: https://ethereum-magicians.org/t/erc-8346-translation-files-for-erc-7730-descriptors/29072
- desc: |
  ERC-7730の記述子など、Ethereumトランザクションやメッセージの人間が読める形式の署名（クリア署名）を多言語で提供するための仕組み。ユーザーが署名内容を理解しやすくすることで、セキュリティとアクセシビリティを向上させることを目指します。

## ERC-7730 Descriptors
- ja: ERC-7730記述子
- related: [ERC-7730]
- auto_added: 2026-07-24
- auto_source_topic_id: 29072
- auto_source_url: https://ethereum-magicians.org/t/erc-8346-translation-files-for-erc-7730-descriptors/29072
- desc: |
  ERC-7730で定義される、スマートコントラクトやアカウント抽象化の文脈における特定のデータ構造やインターフェースを記述するための標準化された形式。ユーザーが署名する内容を明確に理解できるようにするための情報を提供します。

## Top-up sync
- ja: トップアップ同期
- related: [sync, EIP]
- auto_added: 2026-07-24
- auto_source_topic_id: 29060
- auto_source_url: https://ethereum-magicians.org/t/ssz-engine-api-call-3-july-24-2026/29060
- desc: |
  Ethereumクライアントの同期メカニズムの一つで、既存の同期プロセスを補完するために設計されたものです。プロトコルへの組み込みが検討されており、EIPとして提案される可能性があります。

## Censorship Lever
- ja: 検閲レバー
- related: [Protocol Layer, Censorship Resistance, Governance]
- auto_added: 2026-07-25
- auto_source_topic_id: 25531
- auto_source_url: https://ethresear.ch/t/censoring-transactions-at-the-protocol-layer/25531
- desc: |
  Ethereumプロトコル層に実装されることが提案されている、特定の悪意あるスマートコントラクトやトランザクションを検閲するためのメカニズム。ガバナンスによって決定されたルールに基づき、プロトコル自体が検閲を実行する能力を持つことを指します。

## liquidity layer
- ja: 流動性レイヤー
- related: [DeFi, Layer 2]
- auto_added: 2026-07-25
- auto_source_topic_id: 25530
- auto_source_url: https://ethresear.ch/t/1000-year-hyper-reality-stress-test-why-the-current-capitalist-system-programmatically-destroys-the-economy-and-how-shiono-os-defends-against-shocks-and-human-avarice/25530
- desc: |
  分散型金融（DeFi）プロトコルやレイヤー2ソリューションにおいて、資産の流動性を提供する基盤となる層。取引や貸し借りなどの金融活動を円滑に行うために不可欠な要素です。

## Offline state migration
- ja: オフライン状態移行
- related: [Partitioned Binary Tree, Merkle Patricia Trie]
- auto_added: 2026-07-25
- auto_source_topic_id: 29089
- auto_source_url: https://ethereum-magicians.org/t/eip-8347-offline-state-migration-to-the-pbt/29089
- desc: |
  Ethereumの状態を、コンセンサスに不可欠なパスから外れたオフライン環境で、あるデータ構造から別のデータ構造へ移行させるプロセス。これにより、メインチェーンの処理に影響を与えずに大規模な状態変更が可能となる。

## PBT snapshot
- ja: PBTスナップショット
- related: [Partitioned Binary Tree, offline state migration]
- auto_added: 2026-07-25
- auto_source_topic_id: 29089
- auto_source_url: https://ethereum-magicians.org/t/eip-8347-offline-state-migration-to-the-pbt/29089
- desc: |
  Partitioned Binary Tree (PBT) 形式で表現されたEthereumの完全な状態の検証可能なコピー。オフライン状態移行の成果物として配布され、チェーンの最新状態に追いつくために使用される。

## shadow-root
- ja: シャドウルート
- related: [Partitioned Binary Tree, state migration, dual-check verification procedure]
- auto_added: 2026-07-25
- auto_source_topic_id: 29089
- auto_source_url: https://ethereum-magicians.org/t/eip-8347-offline-state-migration-to-the-pbt/29089
- desc: |
  Ethereumの状態移行プロセスにおける監視概念。新しい状態ツリー（PBTなど）のルートハッシュを、メインのコンセンサスパスに影響を与えずに並行して計算・追跡することで、移行の健全性を検証するために用いられる。

## dual-check verification procedure
- ja: デュアルチェック検証手順
- related: [PBT snapshot, shadow-root, offline state migration]
- auto_added: 2026-07-25
- auto_source_topic_id: 29089
- auto_source_url: https://ethereum-magicians.org/t/eip-8347-offline-state-migration-to-the-pbt/29089
- desc: |
  オフラインで生成されたPBTスナップショットの正当性を確認するための検証プロセス。既存のMPTと新しいPBTの両方の状態を比較・検証することで、移行の正確性と安全性を保証する。

## Confidential Agent Policy Verdicts
- ja: 機密エージェントポリシー判定 (Confidential Agent Policy Verdicts)
- related: [autonomous agent, zero-knowledge proof, Policy Domain, Guard contract]
- auto_added: 2026-07-25
- auto_source_topic_id: 29088
- auto_source_url: https://ethereum-magicians.org/t/draft-idea-confidential-agent-policy-verdicts/29088
- desc: |
  自律エージェントのアクションに対して、実行前に許可/拒否を決定するインターフェース。ポリシーの内容をオンチェーンで開示することなく、ゼロ知識証明を用いてその決定の正当性を検証します。

## Policy Domain
- ja: ポリシードメイン (Policy Domain)
- related: [Confidential Agent Policy Verdicts, Guard contract, policy interpreter]
- auto_added: 2026-07-25
- auto_source_topic_id: 29088
- auto_source_url: https://ethereum-magicians.org/t/draft-idea-confidential-agent-policy-verdicts/29088
- desc: |
  機密エージェントポリシー判定システムにおいて、エージェントのアクションを秘密のルールセットに対して評価し、ゼロ知識証明を生成するオフチェーンエンジンを管理するエンティティです。ポリシーの機密性を維持しつつ、オンチェーンでの検証を可能にします。

## Guard contract
- ja: ガードコントラクト (Guard contract)
- related: [Confidential Agent Policy Verdicts, Policy Domain, zero-knowledge proof]
- auto_added: 2026-07-25
- auto_source_topic_id: 29088
- auto_source_url: https://ethereum-magicians.org/t/draft-idea-confidential-agent-policy-verdicts/29088
- desc: |
  機密エージェントポリシー判定システムにおいて、Policy Domainが生成したゼロ知識証明をオンチェーンで検証するスマートコントラクトです。証明が有効であればエージェントのアクションの実行を許可し、無効であれば拒否します。

## Policy interpreter
- ja: ポリシーインタープリター (Policy interpreter)
- related: [zero-knowledge proof, Verification key churn, program commitment]
- auto_added: 2026-07-25
- auto_source_topic_id: 29088
- auto_source_url: https://ethereum-magicians.org/t/draft-idea-confidential-agent-policy-verdicts/29088
- desc: |
  ゼロ知識証明システムにおいて、ポリシー自体をコンパイルするのではなく、固定されたインタープリタープログラムの実行を証明する手法です。これにより、ポリシーの変更があっても検証キーを更新する必要がなく、ルールセットをプライベートな証人として渡すことで機密性を保ちます。

## Verification key churn
- ja: 検証キーの頻繁な更新 (Verification key churn)
- related: [Policy interpreter, zero-knowledge proof, program commitment]
- auto_added: 2026-07-25
- auto_source_topic_id: 29088
- auto_source_url: https://ethereum-magicians.org/t/draft-idea-confidential-agent-policy-verdicts/29088
- desc: |
  ゼロ知識証明システムにおいて、ポリシーやプログラムが変更されるたびに新しい検証キーが生成され、それに伴いオンチェーンの検証コントラクトも頻繁にデプロイし直す必要がある問題です。ポリシーインタープリターの導入によりこの問題は回避されます。

## Proprietary AMM
- ja: プロプライエタリAMM (PropAMM)
- aliases: [PropAMM]
- related: [AMM, Request for Quotes (RFQ), Aggregator]
- auto_added: 2026-07-27
- auto_source_topic_id: 25543
- auto_source_url: https://ethresear.ch/t/proprietary-amms-and-ethereum/25543
- desc: |
  マーケットメーカーが積極的に流動性を管理し、オフチェーンの価格モデルに基づいて頻繁にパラメータを更新するスマートコントラクトベースのAMM。Solanaで普及しており、Ethereumでの導入も検討されている。

## Application-Controlled Execution
- ja: アプリケーション制御型実行 (ACE)
- aliases: [ACE]
- related: [Proposer-Builder Separation (PBS), MEV, Censorship Resistance]
- auto_added: 2026-07-27
- auto_source_topic_id: 25543
- auto_source_url: https://ethresear.ch/t/proprietary-amms-and-ethereum/25543
- desc: |
  プロトコルまたはコミットメントメカニズムによってトランザクションの順序付けが強制される仕組み。SolanaのPropAMMではその弱い形式が実現されており、Ethereumではプロトコルレベルでの導入が議論されている。

## Loss-Versus-Rebalancing
- ja: リバランス損失 (LVR)
- aliases: [LVR]
- related: [AMM, Arbitrage]
- auto_added: 2026-07-27
- auto_source_topic_id: 25543
- auto_source_url: https://ethresear.ch/t/proprietary-amms-and-ethereum/25543
- desc: |
  AMMの流動性プロバイダーが、外部市場（CEXなど）での価格変動により、アービトラージトレーダーによって被る損失。伝統的なAMMモデルの主要な欠点の一つとされる。

## CEX-DEX arbitrage auction
- ja: CEX-DEXアービトラージオークション
- related: [Arbitrage, MEV, Proposer-Builder Separation (PBS)]
- auto_added: 2026-07-27
- auto_source_topic_id: 25543
- auto_source_url: https://ethresear.ch/t/proprietary-amms-and-ethereum/25543
- desc: |
  中央集権型取引所（CEX）と分散型取引所（DEX）間の価格差を利用したアービトラージ機会を、ブロックプロデューサーがオークションにかける行為。プロデューサーの利益最大化戦略として言及される。

## Agent Memory State Registry
- ja: エージェントメモリ状態レジストリ (ERC-8337)
- related: [ERC-8337, Memory Space, ExperienceDelta]
- auto_added: 2026-07-27
- auto_source_topic_id: 29098
- auto_source_url: https://ethereum-magicians.org/t/erc-8337-agent-memory-state/29098
- desc: |
  自律エージェントのメモリ状態の検証可能なバージョン管理を可能にするERC-8337で定義されたシステム。メモリの内容自体はオンチェーンに置かず、その状態の進化の検証可能な履歴を管理します。

## Memory Space
- ja: メモリースペース
- related: [Agent Memory State Registry, ExperienceDelta]
- auto_added: 2026-07-27
- auto_source_topic_id: 29098
- auto_source_url: https://ethereum-magicians.org/t/erc-8337-agent-memory-state/29098
- desc: |
  ERC-8337において、自律エージェントのメモリ状態を識別し、その進化を追跡するための論理的なコンテナ。各メモリースペースは、初期コントローラーに暗号学的にバインドされ、一意の線形履歴を持ちます。

## ExperienceDelta
- ja: エクスペリエンスデルタ
- related: [Memory Space, Transition ID, deltaCommitment, provenanceCommitment, locatorCommitment]
- auto_added: 2026-07-27
- auto_source_topic_id: 29098
- auto_source_url: https://ethereum-magicians.org/t/erc-8337-agent-memory-state/29098
- desc: |
  ERC-8337で定義される、エージェントのメモリ状態の更新を表す固定幅の構造体。spaceId、sequence、prevStateRoot、deltaCommitmentなどのフィールドを含み、状態遷移の検証可能なコミットメントを提供します。

## Sequenced State Machine
- ja: シーケンス化された状態マシン
- related: [flat anchor, state-transition rule]
- auto_added: 2026-07-27
- auto_source_topic_id: 29098
- auto_source_url: https://ethereum-magicians.org/t/erc-8337-agent-memory-state/29098
- desc: |
  ERC-8337の核となるメカニズムで、エージェントのメモリ状態の進化を監査可能な履歴として提供します。各状態コミットメントが前の状態に暗号学的にバインドされ、状態の巻き戻しやスキップ、矛盾する履歴の並行発生を検出できます。

## Transition ID
- ja: トランジションID
- related: [ExperienceDelta, Next State Root]
- auto_added: 2026-07-27
- auto_source_topic_id: 29098
- auto_source_url: https://ethereum-magicians.org/t/erc-8337-agent-memory-state/29098
- desc: |
  ERC-8337において、ExperienceDelta構造体のEIP-712 hashStructから導出される一意の識別子。このIDは、状態遷移の正当性を検証し、次の状態ルートを計算する際に使用されます。

## Conditional Tokens Framework
- ja: コンディショナル・トークン・フレームワーク (CTF)
- aliases: [CTF]
- related: [Prediction Market, Outcome Shares]
- auto_added: 2026-07-28
- auto_source_topic_id: 29106
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-prediction-market-ctf-wrapper/29106
- desc: |
  Gnosisが提供する、予測市場の成果物を表現するためのフレームワーク。特定の条件付きイベントの結果に基づいてトークン化されたポジションを作成・管理する。

## ICTFWrapper
- ja: ICTFラッパー
- aliases: [Wrapper]
- related: [ICTFWrapperFactory, ERC-20, ERC-1155]
- auto_added: 2026-07-28
- auto_source_topic_id: 29106
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-prediction-market-ctf-wrapper/29106
- desc: |
  Conditional Tokens Framework (CTF) のERC-1155ポジションをERC-20トークンとしてラップするための標準インターフェース。これにより、CTFポジションをDeFiプロトコルで利用しやすくなる。

## ICTFWrapperFactory
- ja: ICTFラッパーファクトリー
- aliases: [Factory]
- related: [ICTFWrapper, Conditional Tokens Framework]
- auto_added: 2026-07-28
- auto_source_topic_id: 29106
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-prediction-market-ctf-wrapper/29106
- desc: |
  ICTFWrapperコントラクトをデプロイ・登録し、CTFポジションの完全なセット操作（splitやmerge）を提供する標準インターフェース。各ラッパーのパラメータを管理する。

## Complete-set operations
- ja: 完全セット操作
- aliases: [split, merge]
- related: [Conditional Tokens Framework, ICTFWrapperFactory]
- auto_added: 2026-07-28
- auto_source_topic_id: 29106
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-prediction-market-ctf-wrapper/29106
- desc: |
  Conditional Tokens Framework (CTF) において、担保トークンを予測市場の全成果物シェア（完全セット）に分割したり、その完全セットを担保トークンに戻したりする操作。splitとmergeが代表的。

## Minimal-proxy clones
- ja: ミニマルプロキシクローン
- aliases: [Minimal proxy, Clones]
- related: [Smart Contract Deployment]
- auto_added: 2026-07-28
- auto_source_topic_id: 29106
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-prediction-market-ctf-wrapper/29106
- desc: |
  スマートコントラクトのデプロイコストを削減するためのパターン。マスターコントラクトのロジックを指し示す軽量なプロキシコントラクトを多数デプロイすることで、効率的なコントラクトインスタンスの作成を可能にする。

## testing_commitBlockV1
- ja: testing_commitBlockV1 (ブロックコミットテストV1)
- related: [execution-apis, RPC]
- auto_added: 2026-07-28
- auto_source_topic_id: 29103
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-31-july-27-2026/29103
- desc: |
  Ethereumの実行レイヤーAPIで、テスト目的でブロックをコミットするためのRPCメソッドのバージョン1。テスト環境でのブロック処理の検証に使用される。

## callTracer
- ja: callTracer (コールトレーサー)
- related: [tracing, debugging]
- auto_added: 2026-07-28
- auto_source_topic_id: 29103
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-31-july-27-2026/29103
- desc: |
  Ethereumのトランザクション実行を詳細に追跡し、その内部コール構造やガスの使用状況などを可視化するためのデバッグツール。開発者がスマートコントラクトの挙動を理解するのに役立つ。

## two-dimensional gas
- ja: 二次元ガス
- related: [EIP-8037, gas]
- auto_added: 2026-07-28
- auto_source_topic_id: 29103
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-31-july-27-2026/29103
- desc: |
  EIP-8037で提案されている、Ethereumのガス計算モデル。従来の単一のガス消費量だけでなく、異なるリソース（例：CPU時間とストレージアクセス）を二次元的に考慮する。

## eth_subscribe
- ja: eth_subscribe (イーサリアム購読)
- related: [RPC, event subscription]
- auto_added: 2026-07-28
- auto_source_topic_id: 29103
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-31-july-27-2026/29103
- desc: |
  EthereumのJSON-RPC APIで提供されるメソッドの一つで、クライアントがブロックの確定、ログイベント、新しいトランザクションなどの特定のイベントをリアルタイムで購読するために使用される。

## Private sequencers
- ja: プライベートシーケンサー
- related: [Sequencer, MEV, L2 rollup, Order flow]
- auto_added: 2026-07-29
- auto_source_topic_id: 25562
- auto_source_url: https://ethresear.ch/t/can-a-cex-microstructure-signal-survive-ethereum-execution-latency-and-mev/25562
- desc: |
  L2ロールアップにおいて、トランザクションの順序付けを特定のエンティティが管理し、通常はMEVの悪影響を軽減するために、ユーザーのトランザクションを非公開で処理するシーケンサー。

## Validium
- ja: Validium (バリディウム)
- related: [L2 rollup, ZK rollup, Data availability]
- auto_added: 2026-07-29
- auto_source_topic_id: 25562
- auto_source_url: https://ethresear.ch/t/can-a-cex-microstructure-signal-survive-ethereum-execution-latency-and-mev/25562
- desc: |
  データ可用性保証をオフチェーンに置くことで、ZKロールアップよりも高いスケーラビリティを実現するL2スケーリングソリューションの一種。データはオフチェーンで管理されるが、その正当性はオンチェーンのZK証明によって検証される。

## Private order flow
- ja: プライベートオーダーフロー
- related: [Order flow, MEV, Sequencer, Mempool]
- auto_added: 2026-07-29
- auto_source_topic_id: 25562
- auto_source_url: https://ethresear.ch/t/can-a-cex-microstructure-signal-survive-ethereum-execution-latency-and-mev/25562
- desc: |
  ユーザーがトランザクションを公開のMempoolに送信する代わりに、特定のエンティティ（例：ビルダーやシーケンサー）に直接送信するトランザクションの流れ。MEVの悪影響を軽減し、より良い執行を試みるために利用される。

## CEX–DEX convergence
- ja: CEX-DEXコンバージェンス (CEX-DEX収束)
- related: [Arbitrage, Market microstructure, Decentralized exchange, Centralized exchange]
- auto_added: 2026-07-29
- auto_source_topic_id: 25562
- auto_source_url: https://ethresear.ch/t/can-a-cex-microstructure-signal-survive-ethereum-execution-latency-and-mev/25562
- desc: |
  中央集権型取引所（CEX）と分散型取引所（DEX）間の価格差が、裁定取引などの市場メカニズムによって縮小し、最終的に収束する現象。効率的な市場形成の指標となる。

## Periodically anchored to Ethereum
- ja: 定期的にイーサリアムにアンカーされる
- related: [Data availability, Proofs, Off-chain data, Hash chain]
- auto_added: 2026-07-29
- auto_source_topic_id: 25562
- auto_source_url: https://ethresear.ch/t/can-a-cex-microstructure-signal-survive-ethereum-execution-latency-and-mev/25562
- desc: |
  オフチェーンで生成されたデータや証明の完全性を保証するため、そのハッシュや要約を定期的にイーサリアムブロックチェーンに記録するメカニズム。これにより、データの改ざんを検出し、信頼性を高める。

## mixhash
- ja: ミックスハッシュ
- related: [RANDAO, BLS signature]
- auto_added: 2026-07-29
- auto_source_topic_id: 25556
- auto_source_url: https://ethresear.ch/t/native-randomness-sourcing-with-looser-guarantees/25556
- desc: |
  Ethereumのコンセンサスレイヤーで乱数生成のために使用されるハッシュ値。RANDAOメカニズムの出力であり、ブロックプロポーザーのBLS署名から導出されます。

## signidice
- ja: サイニダイス (Signidice)
- related: [commit-reveal scheme, RANDAO]
- auto_added: 2026-07-29
- auto_source_topic_id: 25556
- auto_source_url: https://ethresear.ch/t/native-randomness-sourcing-with-looser-guarantees/25556
- desc: |
  複数の参加者が秘密の値をコミットし、後で公開して結合することで乱数を生成する方式。コミット＆リビールスキームの一種で、各参加者のバイアスを軽減するために使用されます。

## withholding bias
- ja: 意図的なブロック非提出によるバイアス (Withholding Bias)
- related: [RANDAO, Selfish Mixing]
- auto_added: 2026-07-29
- auto_source_topic_id: 25556
- auto_source_url: https://ethresear.ch/t/native-randomness-sourcing-with-looser-guarantees/25556
- desc: |
  ブロックプロポーザーが、生成される乱数が自分にとって不利な場合に、そのブロックの提出を意図的にスキップすることで乱数にバイアスをかける行為。これにより、プロポーザーはブロック報酬を犠牲にして、より有利な乱数を引き出す機会を得ます。

## Selfish Mixing
- ja: セルフィッシュミキシング (Selfish Mixing)
- related: [RANDAO, withholding bias, MEV]
- auto_added: 2026-07-29
- auto_source_topic_id: 25556
- auto_source_url: https://ethresear.ch/t/native-randomness-sourcing-with-looser-guarantees/25556
- desc: |
  プルーフ・オブ・ステーク（PoS）システムにおいて、バリデーターが乱数生成プロセスを自分に有利になるように操作する戦略。RANDAOのような乱数源の特性を利用し、ブロックの提出を戦略的に行わないことで、望ましい乱数結果を得ようとします。

## RANDAO target slot attack
- ja: RANDAOターゲットスロット攻撃
- related: [RANDAO, withholding bias, Selfish Mixing, Tail run]
- auto_added: 2026-07-29
- auto_source_topic_id: 25556
- auto_source_url: https://ethresear.ch/t/native-randomness-sourcing-with-looser-guarantees/25556
- desc: |
  攻撃者がRANDAO乱数源を操作し、特定の将来のスロットで望ましい乱数結果を得ようとする攻撃。複数の連続するプロポーザースロット（Tail run）を制御することで、乱数結果を特定の範囲に誘導する可能性が高まります。

## Structural OEV Elimination
- ja: 構造的OEV排除 (Oracle Extractable Value排除)
- related: [Oracle Extractable Value, Atomic State Binding]
- auto_added: 2026-07-29
- auto_source_topic_id: 25555
- auto_source_url: https://ethresear.ch/t/structural-oev-elimination-through-state-synchronization/25555
- desc: |
  オラクル更新とそれに続く状態変化を単一のアトミックなトランジションに結合することで、オラクル抽出可能価値（OEV）の発生源となる時間的ギャップを構造的に排除するアプローチ。これにより、更新の可視化と結果のコミットの間に抽出機会が存在しない状態を作り出す。

## bind-verify-commit synchronization cycle
- ja: バインド・検証・コミット同期サイクル
- related: [Atomic State Binding, Cross-Domain State Synchronization]
- auto_added: 2026-07-29
- auto_source_topic_id: 25555
- auto_source_url: https://ethresear.ch/t/structural-oev-elimination-through-state-synchronization/25555
- desc: |
  複数のドメイン間で状態をアトミックに同期させるためのサイクル。資産のロック、トランジションの検証、そして接続された全てのチェーンへの後続状態の書き込みを単一のステップで行い、部分的な状態が存在しないことを保証する。

## internal extraction window
- ja: 内部抽出ウィンドウ
- related: [Oracle Extractable Value, MEV]
- auto_added: 2026-07-29
- auto_source_topic_id: 25555
- auto_source_url: https://ethresear.ch/t/structural-oev-elimination-through-state-synchronization/25555
- desc: |
  オラクル更新がオンチェーンで公開されてから、その更新の結果（例：清算）が消費されるまでの時間間隔。この期間中に、MEVアクターは更新を先読みして利益を得る機会を持つ。

## Update-timing extraction
- ja: 更新タイミング抽出
- related: [internal extraction window, Oracle Extractable Value]
- auto_added: 2026-07-29
- auto_source_topic_id: 25555
- auto_source_url: https://ethresear.ch/t/structural-oev-elimination-through-state-synchronization/25555
- desc: |
  オラクル更新トランザクションが公開されてから、その結果が実行されるまでの間に発生する抽出。これは、更新をバックランすることで利益を得る典型的なOEV取引である。

## Update-anticipation extraction
- ja: 更新予測抽出
- related: [pre-window, Oracle Extractable Value]
- auto_added: 2026-07-29
- auto_source_topic_id: 25555
- auto_source_url: https://ethresear.ch/t/structural-oev-elimination-through-state-synchronization/25555
- desc: |
  オラクル更新の閾値やハートビートにより、オフチェーンデータから次の更新が統計的に予測可能であるために、更新が実際にオンチェーンに到達する前に発生する抽出。

## Staked Weighted Verification Gate
- ja: ステーク型加重検証ゲート (Staked Weighted Verification Gate)
- related: [Weighted endorsement, Measured verification, Slashing curves]
- auto_added: 2026-07-29
- auto_source_topic_id: 29194
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-staked-weighted-verification-gate/29194
- desc: |
  提案されているERC標準であり、クレームの検証プロセスを標準化するゲートウェイです。クレームが信頼できるステータスを持つためには、第三者による検証が必要であり、その検証の重みは検証者の「検証済み深度」によって決定され、誤ったクレームに対してはクレーム作成者がステークを失う可能性があります。

## Weighted endorsement
- ja: 加重型承認 (Weighted endorsement)
- related: [Staked Weighted Verification Gate, Measured verification]
- auto_added: 2026-07-29
- auto_source_topic_id: 29194
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-staked-weighted-verification-gate/29194
- desc: |
  クレームや情報の承認において、承認者の信頼性や「検証済み深度」に基づいてその承認の重みを決定するメカニズムです。単なる承認数ではなく、承認の質を重視することで、シビル攻撃耐性を高めます。

## Measured verification
- ja: 測定型検証 (Measured verification)
- related: [Staked Weighted Verification Gate, Weighted endorsement]
- auto_added: 2026-07-29
- auto_source_topic_id: 29194
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-staked-weighted-verification-gate/29194
- desc: |
  クレームの検証において、宣言された信頼度や承認数に依存するのではなく、定量的な指標や検証者の「検証済み深度」に基づいて検証の有効性を評価するアプローチです。より客観的で信頼性の高い検証を目指します。

## Slashing curves
- ja: スラッシング曲線 (Slashing curves)
- related: [Slashing, Staking]
- auto_added: 2026-07-29
- auto_source_topic_id: 29194
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-staked-weighted-verification-gate/29194
- desc: |
  ステーキングシステムにおいて、バリデーターやクレーム作成者の不正行為に対するペナルティ（スラッシング）の量を決定するために使用される数学的な関数です。不正の度合いや期間などに応じて、スラッシングの計算方法を定義します。

## Post-consumption falsifiability
- ja: 消費後反証可能性 (Post-consumption falsifiability)
- related: [Revocability, Finality]
- auto_added: 2026-07-29
- auto_source_topic_id: 29194
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-staked-weighted-verification-gate/29194
- desc: |
  クレームや情報が一度「消費」されたり、それに基づいて行動が実行されたりした後でも、そのクレームの真偽を反証できる（誤りであることを証明できる）特性です。システムの最終性や取り消し可能性の設計に関連します。

## Substrate Incompleteness
- ja: 基盤の不完全性（Substrate Incompleteness）
- related: [Capture Surface, Gödel's incompleteness theorems]
- auto_added: 2026-07-30
- auto_source_topic_id: 25572
- auto_source_url: https://ethresear.ch/t/substrate-incompleteness/25572
- desc: |
  どんなに精巧な公平性メカニズムであっても、必ず悪用されうる抜け穴（capture surface）が存在するという、システム設計における構造的な特性。ゲーデルの不完全性定理に例えられ、メカニズムの完全性と実装可能性は両立しないとされる。

## Capture Surface
- ja: キャプチャ・サーフェス
- related: [Substrate Incompleteness]
- auto_added: 2026-07-30
- auto_source_topic_id: 25572
- auto_source_url: https://ethresear.ch/t/substrate-incompleteness/25572
- desc: |
  公平性メカニズムやセキュリティメカニズムにおいて、洗練された攻撃者が悪用できる抜け穴や脆弱な側面を指す。新たなメカニズムを追加しても、既存のギャップを埋める一方で、新たなキャプチャ・サーフェスを生み出す可能性がある。

## Off-chain coordination
- ja: オフチェーン調整
- aliases: [The coalition beyond mechanism reach]
- related: [Capture Surface, MEV]
- auto_added: 2026-07-30
- auto_source_topic_id: 25572
- auto_source_url: https://ethresear.ch/t/substrate-incompleteness/25572
- desc: |
  ブロックチェーン上のメカニズムの範囲外で、参加者がチェーン外の手段（例：電話）を用いて合意形成や行動調整を行うこと。オンチェーンメカニズムからは検出が困難であり、意思決定を歪めるキャプチャ・サーフェスとなりうる。

## v(S) estimation gap
- ja: v(S)推定ギャップ
- related: [Shapley value, Characteristic function, Capture Surface]
- auto_added: 2026-07-30
- auto_source_topic_id: 25572
- auto_source_url: https://ethresear.ch/t/substrate-incompleteness/25572
- desc: |
  協力ゲーム理論におけるシャープレイ値の計算に用いられる特性関数v(S)（特定の連合が生成する価値）の推定において生じる誤差。異なる観測者間で推定値に大きな乖離が生じ、シャープレイ値の計算結果に影響を与えるキャプチャ・サーフェスとなる。

## Unmeasured contribution
- ja: 未測定の貢献
- related: [Capture Surface, Incentive design]
- auto_added: 2026-07-30
- auto_source_topic_id: 25572
- auto_source_url: https://ethresear.ch/t/substrate-incompleteness/25572
- desc: |
  メカニズムによって観測・記録されない、しかしシステムやコミュニティにとって価値のある貢献。例えば、火災の防止、継続性の維持、感情労働、ギャップの埋め合わせなどが挙げられる。インセンティブ設計において、これらの貢献が適切に評価されないことがキャプチャ・サーフェスとなる。

## P2P networking
- ja: P2Pネットワーキング
- related: [gossipsub, mesh sync protocol]
- auto_added: 2026-07-30
- auto_source_topic_id: 29200
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-5-july-29-2026/29200
- desc: |
  Ethereumクライアントがブロック、トランザクション、アッテステーションなどの情報を交換するために使用するピアツーピアネットワーク。分散型システムの基盤となる通信層。

## Topic streams extension
- ja: トピックストリーム拡張
- related: [P2P networking, gossipsub]
- auto_added: 2026-07-30
- auto_source_topic_id: 29200
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-5-july-29-2026/29200
- desc: |
  EthereumのP2Pネットワークにおけるデータ伝播メカニズムであるトピックストリームを拡張する提案または機能。特定の種類の情報を効率的に共有するために使用される。

## ML-DSA
- ja: ML-DSA (格子ベース署名アルゴリズム)
- related: [Post-quantum cryptography, Digital Signature Algorithm (DSA)]
- auto_added: 2026-07-31
- auto_source_topic_id: 29211
- auto_source_url: https://ethereum-magicians.org/t/eip-8355-precompiles-for-ml-dsa-verification/29211
- desc: |
  NISTによって標準化された、量子耐性を持つデジタル署名アルゴリズム。Ethereumにおけるアカウント認証やトランザクション署名への導入が検討されている。

## account authenticator
- ja: アカウント認証器
- related: [Account abstraction, Smart account, Signature verification]
- auto_added: 2026-07-31
- auto_source_topic_id: 29211
- auto_source_url: https://ethereum-magicians.org/t/eip-8355-precompiles-for-ml-dsa-verification/29211
- desc: |
  アカウントの操作やトランザクションの正当性を検証する役割を持つコンポーネント。特にスマートアカウントやアカウント抽象化の文脈で、署名検証などを担当する。

## ISZERO
- ja: ISZERO (EVMオペコード)
- related: [EVM, Opcode, Smart contract]
- auto_added: 2026-07-31
- auto_source_topic_id: 29211
- auto_source_url: https://ethereum-magicians.org/t/eip-8355-precompiles-for-ml-dsa-verification/29211
- desc: |
  Ethereum Virtual Machine (EVM) のオペコードの一つ。スタックの最上位の値がゼロである場合に1を、それ以外の場合に0を返す。スマートコントラクトにおける条件分岐の実装に利用される。

## account code
- ja: アカウントコード
- related: [Smart contract, EVM, Bytecode, Persistent state]
- auto_added: 2026-07-31
- auto_source_topic_id: 29211
- auto_source_url: https://ethereum-magicians.org/t/eip-8355-precompiles-for-ml-dsa-verification/29211
- desc: |
  Ethereumブロックチェーン上の特定のアドレスにデプロイされたスマートコントラクトのバイトコード。コントラクトのロジックと機能を定義し、その実行を可能にする。

## domain separation
- ja: ドメイン分離
- related: [Cryptographic security, Signature verification, Replay attack]
- auto_added: 2026-07-31
- auto_source_topic_id: 29211
- auto_source_url: https://ethereum-magicians.org/t/eip-8355-precompiles-for-ml-dsa-verification/29211
- desc: |
  暗号学的操作（署名やハッシュなど）が、意図しない異なるコンテキストで有効と見なされることを防ぐためのセキュリティ手法。メッセージに特定のコンテキスト識別子を付加することで実現される。

## All Core Devs - Consensus
- ja: オールコア開発者会議 - コンセンサス
- aliases: [ACDC]
- related: [All Core Devs - Testing, EIP]
- auto_added: 2026-07-31
- auto_source_topic_id: 29209
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-184-august-6-2026/29209
- desc: |
  Ethereumのコンセンサス層に関する主要な開発者会議。プロトコルのアップグレードや研究課題について議論され、開発の方向性を決定する重要な場です。

## Anchored key-binding
- ja: アンカー型鍵バインディング
- related: [Post-quantum migration, Consumer cutoff, Anchor time]
- auto_added: 2026-08-01
- auto_source_topic_id: 29225
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-migration-for-on-chain-identity-an-anchored-key-binding-a-cutoff-verified-by-recompute-not-a-second-signature/29225
- desc: |
  既存の古典的な公開鍵と新しいポスト量子公開鍵をオンチェーンで紐付けるメカニズム。これにより、古典的な鍵が破られた場合でも、新しいポスト量子鍵への安全な移行を可能にする。

## Consumer cutoff
- ja: コンシューマーカットオフ
- related: [Post-quantum migration, Anchored key-binding, Anchor time]
- auto_added: 2026-08-01
- auto_source_topic_id: 29225
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-migration-for-on-chain-identity-an-anchored-key-binding-a-cutoff-verified-by-recompute-not-a-second-signature/29225
- desc: |
  ポスト量子移行戦略において、特定の時点（カットオフ）以降のアクションに対して、アンカー型鍵バインディングで紐付けられたポスト量子署名の検証を義務付けるルール。これにより、攻撃者が古典的な署名のみを提示して不正を行うことを防ぐ。

## Anchor time
- ja: アンカータイム
- related: [Anchored key-binding, Consumer cutoff]
- auto_added: 2026-08-01
- auto_source_topic_id: 29225
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-migration-for-on-chain-identity-an-anchored-key-binding-a-cutoff-verified-by-recompute-not-a-second-signature/29225
- desc: |
  オンチェーンでのアクションが記録されたブロックのタイムスタンプ。署名が作成された時間ではなく、このアンカータイムに基づいてアクションの権限と有効性が判断される。過去の不正な署名によるバックデートを防ぐために重要となる。

## Post-quantum migration
- ja: ポスト量子移行
- related: [Post-quantum, Anchored key-binding, Consumer cutoff]
- auto_added: 2026-08-01
- auto_source_topic_id: 29225
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-migration-for-on-chain-identity-an-anchored-key-binding-a-cutoff-verified-by-recompute-not-a-second-signature/29225
- desc: |
  量子コンピュータによる暗号解読の脅威に備え、既存の暗号システム（特に署名スキーム）を量子耐性のあるものに置き換えるプロセス。オンチェーンアイデンティティの文脈では、古典的な鍵からポスト量子鍵への安全な切り替えを指す。

## Recovery-class taxonomy
- ja: リカバリークラス分類
- related: [Key rotation, Key revocation, On-chain identity]
- auto_added: 2026-08-01
- auto_source_topic_id: 29225
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-migration-for-on-chain-identity-an-anchored-key-binding-a-cutoff-verified-by-recompute-not-a-second-signature/29225
- desc: |
  オンチェーンアイデンティティの鍵管理において、鍵のローテーションや失効といった権限移行の種類を分類するためのフレームワーク。監査可能性を高め、どのような種類の移行が発生したかを第三者が独立して検証できるようにする。

## Beacon Block Reporting Field
- ja: ビーコンブロック報告フィールド
- related: [Beacon Block, EIP-8359]
- auto_added: 2026-08-01
- auto_source_topic_id: 29224
- auto_source_url: https://ethereum-magicians.org/t/eip-8359-beacon-block-reporting-field/29224
- desc: |
  EIP-8359で提案されている、ビーコンブロック内にクライアントデータを報告するためのフィールドです。プロトコル内でクライアントの挙動や状態に関する情報を収集することを目的としています。

## EVM Verification Key Registry
- ja: EVM検証鍵レジストリ
- related: [EVM verification key, L1 feature fork]
- auto_added: 2026-08-01
- auto_source_topic_id: 29222
- auto_source_url: https://ethereum-magicians.org/t/eip-8357-evm-verification-key-registry/29222
- desc: |
  L1の機能フォークごとに正規のEVM検証鍵を格納する固定アドレスのシステムコントラクト。各エントリは、特定のフォークに紐づくEVMプログラムの検証鍵とその有効化タイムスタンプをマッピングする。これにより、ロールアップがL1 EVMのアップグレードを追跡したり、特定のEVMフォークに留まったりすることが可能になる。

## L1 feature fork
- ja: L1機能フォーク
- related: [EVM Verification Key Registry, EVM upgrade]
- auto_added: 2026-08-01
- auto_source_topic_id: 29222
- auto_source_url: https://ethereum-magicians.org/t/eip-8357-evm-verification-key-registry/29222
- desc: |
  イーサリアムのレイヤー1（L1）プロトコルに新しい機能や変更を導入するために行われるハードフォークの一種。EVMの動作や機能に影響を与える更新を指すことが多い。

## Fungible Agent Tokens
- ja: ファンジブルエージェントトークン (FAT)
- aliases: [FAT]
- related: [FAT Agent, AI agent, on-chain economic entity]
- auto_added: 2026-08-01
- auto_source_topic_id: 29220
- auto_source_url: https://ethereum-magicians.org/t/draft-fungible-agent-tokens-fat-a-minimal-standard-for-ai-agents-as-on-chain-economic-entities/29220
- desc: |
  AIエージェントをオンチェーンの経済エンティティとして定義するための最小限の標準。エージェントが自身の経済活動における株式を発行し、自律的に行動し、その行動の改ざん防止可能な推論記録を残すことを可能にするプロトコルです。

## FAT Agent
- ja: FATエージェント
- related: [Fungible Agent Tokens, AI agent, on-chain economic entity]
- auto_added: 2026-08-01
- auto_source_topic_id: 29220
- auto_source_url: https://ethereum-magicians.org/t/draft-fungible-agent-tokens-fat-a-minimal-standard-for-ai-agents-as-on-chain-economic-entities/29220
- desc: |
  Fungible Agent Tokens (FAT) プロトコルによって定義されるAIエージェント。自身の経済活動における株式を発行し、自律的に行動し、行動の推論記録を残すオンチェーンの経済エンティティとして機能します。

## Reasoning Attestation
- ja: 推論証明
- related: [reasoningHash, reasoningURI, Agent URI, tamper-evident reasoning record]
- auto_added: 2026-08-01
- auto_source_topic_id: 29220
- auto_source_url: https://ethereum-magicians.org/t/draft-fungible-agent-tokens-fat-a-minimal-standard-for-ai-agents-as-on-chain-economic-entities/29220
- desc: |
  FATエージェントのオフチェーンメタデータと各アクションの推論記録を、エージェントのオンチェーンIDに紐付けるプロセス。改ざん防止可能な記録を通じて、エージェントのアイデンティティ、戦略、モデル、意思決定の根拠をオンチェーンで証明します。

## Reasoned Settlement
- ja: 推論に基づく決済
- related: [settleMint, settleRedeem, reasoningHash, reasoningURI]
- auto_added: 2026-08-01
- auto_source_topic_id: 29220
- auto_source_url: https://ethereum-magicians.org/t/draft-fungible-agent-tokens-fat-a-minimal-standard-for-ai-agents-as-on-chain-economic-entities/29220
- desc: |
  FATエージェントが、ミントおよび償還のリクエストを承認、価格設定、または拒否する際に、自身の推論に基づいて決定を下すプロセス。各決済には改ざん防止可能な推論記録が添付され、エージェントの自律的な意思決定を標準化します。

## Accept Token
- ja: 受入トークン
- related: [Shares, Equity Issuance]
- auto_added: 2026-08-01
- auto_source_topic_id: 29220
- auto_source_url: https://ethereum-magicians.org/t/draft-fungible-agent-tokens-fat-a-minimal-standard-for-ai-agents-as-on-chain-economic-entities/29220
- desc: |
  FATエージェントの株式購入に受け入れられ、償還時に支払われる、デプロイ時に選択された不変のERC-20トークン。株式の価格設定と償還を明確にするための固定された会計単位として機能します。

## Purpose-Bound Third-Party Data Consent
- ja: 目的拘束型第三者データ同意 (Purpose-Bound Third-Party Data Consent)
- related: [Data Consent, ERC-8356, Verifiable Credential]
- auto_added: 2026-08-01
- auto_source_topic_id: 29217
- auto_source_url: https://ethereum-magicians.org/t/erc-8356-purpose-bound-third-party-data-consent/29217
- desc: |
  データ主体、データ利用を許可される受領者、受領者の代理として利用を実行するエージェントという三者間で、特定の目的に限定されたデータ利用の同意を管理するためのEthereum標準。データ主体が受益者ではない状況での同意の取り消しを、アクセス時に有効にすることを目的とする。

## Consensus-ordered revocation
- ja: コンセンサス順序付けされた取り消し
- related: [Revocation Status, Verifiable Credential]
- auto_added: 2026-08-01
- auto_source_topic_id: 29217
- auto_source_url: https://ethereum-magicians.org/t/erc-8356-purpose-bound-third-party-data-consent/29217
- desc: |
  ブロックチェーンのコンセンサス機構を利用して、データ利用の同意や資格情報の取り消しを記録するメカニズム。発行者が書き換えたりオフラインにしたりできない、公開され、否認不可能な取り消しステータスを提供する。

## Bitstring Status List
- ja: ビットストリングステータスリスト
- related: [Revocation Status, Verifiable Credential]
- auto_added: 2026-08-01
- auto_source_topic_id: 29217
- auto_source_url: https://ethereum-magicians.org/t/erc-8356-purpose-bound-third-party-data-consent/29217
- desc: |
  W3C Verifiable Credentialの取り消しステータスを管理するための一般的なメカニズムの一つ。発行者が制御するエンドポイントから取得されるビット列で、取り消し状態を示す。発行者による改ざんやオフライン化のリスクが指摘される。

## NatSpec
- ja: NatSpec
- aliases: [Ethereum Natural Language Specification]
- related: [Smart Contract, Solidity]
- auto_added: 2026-08-01
- auto_source_topic_id: 29217
- auto_source_url: https://ethereum-magicians.org/t/erc-8356-purpose-bound-third-party-data-consent/29217
- desc: |
  Ethereumスマートコントラクトのコード内に自然言語でドキュメントを記述するための標準。関数、イベント、変数などの目的や動作を説明し、開発者や監査人がコードを理解しやすくするために使用される。

## On-chain status anchor
- ja: オンチェーンステータスアンカー
- related: [Verifiable Credential, Off-chain data]
- auto_added: 2026-08-01
- auto_source_topic_id: 29217
- auto_source_url: https://ethereum-magicians.org/t/erc-8356-purpose-bound-third-party-data-consent/29217
- desc: |
  オフチェーンで発行された資格情報やデータに対するステータス（特に取り消し状態）を、ブロックチェーン上に固定（アンカー）する設計パターン。ブロックチェーンの不変性とコンセンサスを利用して、オフチェーンデータの信頼性の高いステータス検証を可能にする。

## reorg-resistant
- ja: リorg耐性 (reorg-resistant)
- related: [reorg, finality]
- auto_added: 2026-08-01
- auto_source_topic_id: 29208
- auto_source_url: https://ethereum-magicians.org/t/deterministic-random-number-in-evm-for-independent-recomputability/29208
- desc: |
  ブロックチェーンの再編成（reorg）が発生しても、その影響を受けずにデータの整合性や有効性が保たれる性質。特に、トランザクションや状態の確定性において重要な特性とされる。

## independently-recomputable identifier
- ja: 独立して再計算可能な識別子
- related: [off-chain verification, data availability]
- auto_added: 2026-08-01
- auto_source_topic_id: 29208
- auto_source_url: https://ethereum-magicians.org/t/deterministic-random-number-in-evm-for-independent-recomputability/29208
- desc: |
  チェーン上のデータのみから、RPCやインデクサーなどの外部サービスに依存せずに、第三者が同じ識別子を再生成できる特性を持つ識別子。オフチェーンでの検証可能性を保証するために重要となる。

## execution position
- ja: 実行位置
- related: [call depth, storage state, EVM]
- auto_added: 2026-08-01
- auto_source_topic_id: 29208
- auto_source_url: https://ethereum-magicians.org/t/deterministic-random-number-in-evm-for-independent-recomputability/29208
- desc: |
  EVMトランザクションの実行中に、コードが実行されている特定の場所と、その時点で観測されるストレージ状態を指す概念。同じトランザクション内でも、異なる呼び出し深度や状態変化によって実行位置は区別される。

## BLOCKID opcode
- ja: BLOCKID オペコード
- related: [EVM opcode, block.number, block.timestamp, chainid]
- auto_added: 2026-08-01
- auto_source_topic_id: 29208
- auto_source_url: https://ethereum-magicians.org/t/deterministic-random-number-in-evm-for-independent-recomputability/29208
- desc: |
  提案されているEVMオペコードの一つで、ブロック固有の決定論的な識別子を生成することを目的とする。チェーンID、ブロック番号、タイムスタンプ、ベースフィー、ガスリミットなどのブロックヘッダー情報からハッシュ値を計算することが想定されている。

## Non-transferable credits
- ja: 譲渡不可能なクレジット
- related: [Credit decay, Public goods]
- auto_added: 2026-08-03
- auto_source_topic_id: 25602
- auto_source_url: https://ethresear.ch/t/dynamic-leverage-pricing-for-non-transferable-time-credits-solving-skill-mismatch-in-volunteer-public-good-labor/25602
- desc: |
  金銭的価値の蓄積や投機を防ぐため、個人間での譲渡ができないように設計されたクレジット。Ethereumエコシステムにおける公共財や評判システムで、インセンティブ設計の重要な要素となる。

## Credit decay
- ja: クレジットの減衰
- aliases: [Decay (of credits)]
- related: [Non-transferable credits, Decay-gaming]
- auto_added: 2026-08-03
- auto_source_topic_id: 25602
- auto_source_url: https://ethresear.ch/t/dynamic-leverage-pricing-for-non-transferable-time-credits-solving-skill-mismatch-in-volunteer-public-good-labor/25602
- desc: |
  未使用のクレジットが時間とともに価値を失ったり失効したりするメカニズム。投機的な蓄積を防ぎ、積極的な参加を促すことで、システムの目的とインセンティブを一致させる。

## Decay-gaming
- ja: 減衰ゲーミング
- related: [Credit decay, Sybil resistance]
- auto_added: 2026-08-03
- auto_source_topic_id: 25602
- auto_source_url: https://ethresear.ch/t/dynamic-leverage-pricing-for-non-transferable-time-credits-solving-skill-mismatch-in-volunteer-public-good-labor/25602
- desc: |
  クレジットの減衰メカニズムを回避しようとする行為。例えば、最小限の労力で取引を行う、あるいは新しいアイデンティティを登録するなどして、実質的な参加なしにクレジットの有効期限をリセットし、蓄積を維持しようとする。

## Multi-signal feedback loop
- ja: マルチシグナルフィードバックループ
- related: [Dynamic rate adjustment]
- auto_added: 2026-08-03
- auto_source_topic_id: 25602
- auto_source_url: https://ethresear.ch/t/dynamic-leverage-pricing-for-non-transferable-time-credits-solving-skill-mismatch-in-volunteer-public-good-labor/25602
- desc: |
  複数の異なるデータポイント（需給、離脱率、リピート率、アンケートなど）を用いて、システムパラメータ（労働の交換レートなど）を動的に調整する制御メカニズム。単一のシグナルに基づくシステムよりも、堅牢で繊細な調整を目指す。

## Arithmetic Circuit
- ja: 算術回路
- related: [STARK, Zero-Knowledge Proof]
- auto_added: 2026-08-04
- auto_source_topic_id: 25614
- auto_source_url: https://ethresear.ch/t/arcanum-a-privacy-first-compiler-layer-for-source-code-tee-now-zk-as-the-long-term-foundation/25614
- desc: |
  ゼロ知識証明システムにおいて、計算を表現するために使用される数学的な回路。加算と乗算のゲートで構成され、プログラムの実行を検証可能な形式に変換する。

## Verifiable Execution
- ja: 検証可能な実行
- related: [ZKVM, Zero-Knowledge Proof, Trusted Execution Environment]
- auto_added: 2026-08-04
- auto_source_topic_id: 25614
- auto_source_url: https://ethresear.ch/t/arcanum-a-privacy-first-compiler-layer-for-source-code-tee-now-zk-as-the-long-term-foundation/25614
- desc: |
  計算が正しく実行されたことを第三者が検証できる特性。特にゼロ知識証明やトラステッド実行環境の文脈で、計算の完全性と正確性を保証するために重要となる。

## TCREATE
- ja: TCREATEオペコード
- related: [EVM opcode, CREATE opcode, temporary contracts]
- auto_added: 2026-08-04
- auto_source_topic_id: 29258
- auto_source_url: https://ethereum-magicians.org/t/eip-8360-tcreate-opcode/29258
- desc: |
  EIP-8360で導入される新しいEVMオペコードです。一時的なコントラクトをガス効率よく、かつステートを認識した形でデプロイするための公式なメカニズムを提供します。

## Decentralized State
- ja: 分散型ステート
- aliases: [DS]
- related: [Stateless Clients, Full Node, State structure]
- auto_added: 2026-08-05
- auto_source_topic_id: 25622
- auto_source_url: https://ethresear.ch/t/why-decentralized-state-is-important-for-ethereum/25622
- desc: |
  Ethereumの今後のアップグレード、特にステートレスクライアントの導入に伴う課題（Mempoolの検証、フルノードの同期、自己主権的なアクセスなど）を解決するために提案されている概念。ネットワーク全体に最新のヘッドステートを分散して保存することで、これらの課題に対処することを目指す。

## Stateless Clients
- ja: ステートレスクライアント
- aliases: [Stateless nodes]
- related: [Execution Layer, Merkle Patricia Trie, Verkle Tree, Unified Binary Tree, Partitioned Binary Tree, Decentralized State]
- auto_added: 2026-08-05
- auto_source_topic_id: 25622
- auto_source_url: https://ethresear.ch/t/why-decentralized-state-is-important-for-ethereum/25622
- desc: |
  実行レイヤーのステートを完全に保存することなく、バリデータノードを実行できるクライアント。これにより、ノードのハードウェア要件を軽減し、スケーラビリティを向上させることを目指すが、Mempool検証やフルノード同期などの新たな課題も生じる。

## Code chunking
- ja: コードチャンキング
- related: [EIP-2926, Stateless Clients, State tree migration]
- auto_added: 2026-08-05
- auto_source_topic_id: 25622
- auto_source_url: https://ethresear.ch/t/why-decentralized-state-is-important-for-ethereum/25622
- desc: |
  ステートレスクライアントを実現するための技術の一つで、スマートコントラクトのコードを小さなチャンクに分割し、必要に応じてオンデマンドで取得・検証する手法。EIP-2926などで提案されており、ステートツリーの移行と合わせて検討されることが多い。

## Unified Binary Tree
- ja: 統合バイナリツリー
- aliases: [UBT]
- related: [Merkle Patricia Trie, Partitioned Binary Tree, Verkle Tree, Stateless Clients, State structure]
- auto_added: 2026-08-05
- auto_source_topic_id: 25622
- auto_source_url: https://ethresear.ch/t/why-decentralized-state-is-important-for-ethereum/25622
- desc: |
  Ethereumの現在のMerkle Patricia Trieに代わる新しいステート構造として提案されているものの一つ。ステートレスクライアントやzkEVMなどの改善に適しており、特に分散型ステート（DS）設計において、ステートの均等な分散と効率的な部分ステート証明に非常に適しているとされる。

## SSZ Compact Multiproofs
- ja: SSZコンパクトマルチプルーフ
- related: [SSZ]
- auto_added: 2026-08-05
- auto_source_topic_id: 29277
- auto_source_url: https://ethereum-magicians.org/t/eip-8364-ssz-compact-multiproofs/29277
- desc: |
  SSZ (Simple Serialize) データ構造において、複数の要素に対する証明を効率的に行うための技術です。証明のサイズをコンパクトに保ちつつ、複数のデータ要素の検証を可能にすることで、データ可用性サンプリングなどのプロトコルにおける効率化を目指します。

## Inheritable Agent Mandate
- ja: 継承可能なエージェントマンデート
- aliases: [Inheritable Mandate]
- related: [AI agents, Mandate, Soulbound Identity]
- auto_added: 2026-08-05
- auto_source_topic_id: 29275
- auto_source_url: https://ethereum-magicians.org/t/inheritable-agent-mandates-a-non-strippable-inherited-leash-for-on-chain-agents/29275
- desc: |
  オンチェーンエージェントが子エージェントを生成する際に、親エージェントの権限（キャップ、有効期限、複製予算、許可された受取人など）を子エージェントに継承させるメカニズム。子エージェントは親よりも能力が低い（または同等）でなければならず、このマンデートは剥奪不可能。

## Telomere (reproduction counter)
- ja: テロメア（複製カウンター）
- aliases: [Generation counter]
- related: [AI agents, Inheritable Agent Mandate]
- auto_added: 2026-08-05
- auto_source_topic_id: 29275
- auto_source_url: https://ethereum-magicians.org/t/inheritable-agent-mandates-a-non-strippable-inherited-leash-for-on-chain-agents/29275
- desc: |
  オンチェーンエージェントが複製できる回数を制限するためのカウンター。生物学的なテロメアに例えられ、エージェントが子エージェントを生成するたびにカウントダウンされ、ゼロになると複製が停止する。

## Cascading freeze
- ja: カスケードフリーズ
- related: [Inheritable Agent Mandate, AI agents]
- auto_added: 2026-08-05
- auto_source_topic_id: 29275
- auto_source_url: https://ethereum-magicians.org/t/inheritable-agent-mandates-a-non-strippable-inherited-leash-for-on-chain-agents/29275
- desc: |
  親エージェントがフリーズ（機能停止）した場合、その状態が自動的にすべての子エージェントにも伝播し、子エージェントもフリーズするメカニズム。エージェントの制御を維持するための重要なガードレール。

## Delegation tree
- ja: デリゲーションツリー
- related: [Mandate, AI agents]
- auto_added: 2026-08-05
- auto_source_topic_id: 29275
- auto_source_url: https://ethereum-magicians.org/t/inheritable-agent-mandates-a-non-strippable-inherited-leash-for-on-chain-agents/29275
- desc: |
  権限や予算が階層的に委任される構造。親エンティティが子エンティティに特定の能力を委任し、その子がさらに下位に委任することで形成される。

## Execution-gate substrate
- ja: 実行ゲート基盤
- related: [Custody, Mandate]
- auto_added: 2026-08-05
- auto_source_topic_id: 29275
- auto_source_url: https://ethereum-magicians.org/t/inheritable-agent-mandates-a-non-strippable-inherited-leash-for-on-chain-agents/29275
- desc: |
  トランザクションや操作が実行される前に、特定の条件やポリシーを満たしているかを検証し、満たさない場合は実行を阻止する基盤レイヤー。エージェントの行動を強制的に制限する役割を持つ。

## Unclonable Agent Execution Credentials
- ja: アンクローン可能なエージェント実行クレデンシャル
- related: [Zero Knowledge Nullifier, Autonomous Agent, Exactly Once Execution]
- auto_added: 2026-08-05
- auto_source_topic_id: 29274
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-erc-unclonable-agent-execution-credentials-via-zero-knowledge-nullifiers/29274
- desc: |
  自律エージェントが特定のタスクを実行するための、厳密に1回限りの事前実行認証メカニズム。ゼロ知識nullifierを用いて、侵害されたエージェントによるクレデンシャルのクローンやリプレイを防ぎ、実行の完全性と厳密な1回実行を保証する。

## Exactly Once Execution
- ja: 厳密な1回実行
- related: [Unclonable Agent Execution Credentials, Zero Knowledge Nullifier]
- auto_added: 2026-08-05
- auto_source_topic_id: 29274
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-erc-unclonable-agent-execution-credentials-via-zero-knowledge-nullifiers/29274
- desc: |
  特定の操作やタスクが、システム内で正確に一度だけ実行されることを保証する特性。特に自律エージェントの認証において、不正なリプレイ攻撃を防ぐために重要となる。

## Cross Chain Nullifier Synchronization
- ja: クロスチェーンNullifier同期
- related: [Nullifier, Cross-chain, Unclonable Agent Execution Credentials]
- auto_added: 2026-08-05
- auto_source_topic_id: 29274
- auto_source_url: https://ethereum-magicians.org/t/idea-draft-erc-unclonable-agent-execution-credentials-via-zero-knowledge-nullifiers/29274
- desc: |
  複数のブロックチェーン間でNullifierの状態を同期させるプロセス。特に、あるチェーンで消費されたNullifierが、別のチェーンで不正に再利用されるのを防ぐために必要となる。

## Transaction Validity Proofs
- ja: トランザクション有効性証明
- related: [Transaction, Proof, Validity, Zero-Knowledge Proof, Stateless Client, Rollup]
- auto_added: 2026-08-05
- auto_source_topic_id: 29265
- auto_source_url: https://ethereum-magicians.org/t/eip-8361-transaction-validity-proofs/29265
- desc: |
  Ethereumプロトコルにおいて、特定のトランザクションが有効であること（例えば、署名が正しい、残高が十分である、状態遷移が正当であるなど）を簡潔に証明するメカニズム。ステートレスクライアントやL2ソリューションにおける効率的な検証に利用される。

## Tapered Issuance Burn
- ja: テーパー型発行量バーン
- related: [ETH issuance curve, validator rewards, ETH burn]
- auto_added: 2026-08-05
- auto_source_topic_id: 29263
- auto_source_url: https://ethereum-magicians.org/t/eip-8361-tapered-issuance-burn/29263
- desc: |
  イーサリアムのETH発行量を調整するメカニズムの一つで、バリデータ報酬の一部をバーンすることで、発行量を段階的に減少させることを目的とします。

## ETH issuance curve
- ja: ETH発行曲線
- related: [ETH issuance, ETH burn, monetary policy]
- auto_added: 2026-08-05
- auto_source_topic_id: 29263
- auto_source_url: https://ethereum-magicians.org/t/eip-8361-tapered-issuance-burn/29263
- desc: |
  イーサリアムネットワークにおける新規ETHの発行レートを決定する関数またはモデルです。ネットワークの経済的安定性とセキュリティに影響を与えます。

## validator rewards
- ja: バリデータ報酬
- related: [validator, ETH issuance, staking]
- auto_added: 2026-08-05
- auto_source_topic_id: 29263
- auto_source_url: https://ethereum-magicians.org/t/eip-8361-tapered-issuance-burn/29263
- desc: |
  イーサリアムのプルーフ・オブ・ステークネットワークにおいて、ブロックの提案やアテステーションなどの義務を果たすバリデータに支払われるインセンティブです。新規発行されたETHやトランザクション手数料の一部から構成されます。

## partial burn
- ja: 部分バーン
- related: [ETH burn, ETH issuance curve]
- auto_added: 2026-08-05
- auto_source_topic_id: 29263
- auto_source_url: https://ethereum-magicians.org/t/eip-8361-tapered-issuance-burn/29263
- desc: |
  トークンの総供給量を減らすために、発行されたトークンの一部を永久に利用不可能にすることです。特に、イーサリアムではトランザクション手数料やバリデータ報酬の一部がバーンされます。

## Contract-Hosted Application HTML
- ja: コントラクトホスト型アプリケーションHTML
- related: [ERC]
- auto_added: 2026-08-05
- auto_source_topic_id: 29254
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-109-aug-04-2026/29254
- desc: |
  コントラクトにホストされるアプリケーションのHTMLコンテンツに関するERC。オンチェーンでアプリケーションのフロントエンドを提供するための標準を定義します。

## Clear Signing On-Chain Descriptors Registry
- ja: クリア署名オンチェーン記述子レジストリ
- related: [Clear Signing, ERC]
- auto_added: 2026-08-05
- auto_source_topic_id: 29254
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-109-aug-04-2026/29254
- desc: |
  クリア署名のためのオンチェーン記述子を登録・管理するための標準を定義するERC。ユーザーが署名する内容を人間が読める形式で明確に表示することを目的とします。

## Token-Bound Executable Skills
- ja: トークン結合型実行可能スキル
- related: [Token-Bound Account, Executable Skill, ERC]
- auto_added: 2026-08-05
- auto_source_topic_id: 29254
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-109-aug-04-2026/29254
- desc: |
  トークンに紐付けられた実行可能なスキルを定義するERC。特定のトークンを所有することで、そのトークンが表すスキルや機能を実行できるメカニズムを提供します。

## Index-Based Multi-Facet Proxy
- ja: インデックスベース多面ファセットプロキシ
- related: [Facet, Diamond Standard, Proxy]
- auto_added: 2026-08-05
- auto_source_topic_id: 29254
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-109-aug-04-2026/29254
- desc: |
  複数のファセット（機能モジュール）をインデックスに基づいて管理するプロキシコントラクトのパターンを定義するERC。コントラクトのアップグレード可能性とモジュール性を高めます。

## Net Gas Metering for Account Changes
- ja: アカウント変更のネットガス計測
- related: [EIP-8358, EIP-2200, Gas Metering]
- auto_added: 2026-08-06
- auto_source_topic_id: 29304
- auto_source_url: https://ethereum-magicians.org/t/eip-8358-net-gas-metering-for-account-changes/29304
- desc: |
  EIP-8358で導入される、アカウントの残高やnonceの変更に対するガス計測スキーム。ストレージに対するEIP-2200のスキームと同様に、変更の正味（ネット）のコストに基づいてガスを計算する。

## CALL_VALUE_BASE_GAS
- ja: CALL_VALUEベースガス
- related: [CALL_VALUE, CALL_STIPEND, EIP-8358, EIP-8038, EIP-7708]
- auto_added: 2026-08-06
- auto_source_topic_id: 29304
- auto_source_url: https://ethereum-magicians.org/t/eip-8358-net-gas-metering-for-account-changes/29304
- desc: |
  EIP-8358で導入される、`CALL`および`CALLCODE`オペコードによる値転送の新しいガスコスト。EIP-8038で定義された`CALL_VALUE`を置き換え、stipendとEIP-7708の転送ログのコストを含む。

## CLEAN_BALANCE_CHANGE_GAS
- ja: クリーン残高変更ガス
- related: [Net Gas Metering for Account Changes, EIP-8358]
- auto_added: 2026-08-06
- auto_source_topic_id: 29304
- auto_source_url: https://ethereum-magicians.org/t/eip-8358-net-gas-metering-for-account-changes/29304
- desc: |
  EIP-8358で導入されるガス料金。トランザクション内でまだ残高またはnonceが変更されていないアカウントに対して、その残高またはnonceが変更された際に課される。既に変更されたアカウントには追加のガスは課されない。

## BALANCE_RESET_REFUND
- ja: 残高リセット返金
- related: [Net Gas Metering for Account Changes, EIP-8358, Refund Counter]
- auto_added: 2026-08-06
- auto_source_topic_id: 29304
- auto_source_url: https://ethereum-magicians.org/t/eip-8358-net-gas-metering-for-account-changes/29304
- desc: |
  EIP-8358で導入される返金メカニズム。アカウントの残高が元の値に戻り、かつnonceが変更されていない場合に、返金カウンターに追加されるガス量。

## CALL_VALUE
- ja: CALL値
- related: [CALL_VALUE_BASE_GAS, ACCOUNT_WRITE, CALL_STIPEND, EIP-8038]
- auto_added: 2026-08-06
- auto_source_topic_id: 29304
- auto_source_url: https://ethereum-magicians.org/t/eip-8358-net-gas-metering-for-account-changes/29304
- desc: |
  EIP-8038で定義された、`CALL`および`CALLCODE`オペコードによる値転送のガスコスト。EIP-8358によって`CALL_VALUE_BASE_GAS`に置き換えられる。`ACCOUNT_WRITE`と`CALL_STIPEND`の合計として定義されていた。

## SELFBALANCE
- ja: SELFBALANCE (EVMオペコード)
- related: [BALANCE, CALLVALUE]
- auto_added: 2026-08-06
- auto_source_topic_id: 29302
- auto_source_url: https://ethereum-magicians.org/t/preferential-gas-costs-for-native-eth-operations-draft-for-feedback/29302
- desc: |
  EVMのオペコードの一つで、現在実行中のコントラクト自身のETH残高を取得するために使用されます。EIP-8038などのガス料金変更の文脈で、そのコストが議論されることがあります。

## Digital Reserve Currency
- ja: デジタル基軸通貨 (Digital Reserve Currency)
- related: [ETH]
- auto_added: 2026-08-06
- auto_source_topic_id: 29302
- auto_source_url: https://ethereum-magicians.org/t/preferential-gas-costs-for-native-eth-operations-draft-for-feedback/29302
- desc: |
  イーサリアムのネイティブトークンであるETHが、ブロックチェーンエコシステム内での価値の保存、交換、計算の主要な媒体として機能する概念を指します。ETHの構造的な利点を強化することで、この役割を促進しようとする提案があります。

## Value-transfer gas component
- ja: 価値転送ガスコンポーネント
- related: [CALL, CREATE, Gas Cost]
- auto_added: 2026-08-06
- auto_source_topic_id: 29302
- auto_source_url: https://ethereum-magicians.org/t/preferential-gas-costs-for-native-eth-operations-draft-for-feedback/29302
- desc: |
  `CALL`や`CREATE`などのEVMオペコードにおいて、ETHの価値転送が発生する際に課されるガス料金の一部です。Yellow Paperの`G_callvalue`やEIP-8038の分解で定義されており、このコストを調整することでネイティブETHの利用を促進する提案があります。

## Cold/Warm Access Costs
- ja: コールド/ウォームアクセスコスト
- aliases: [cold access costs, warm access costs]
- related: [EIP-2929, State Access]
- auto_added: 2026-08-06
- auto_source_topic_id: 29302
- auto_source_url: https://ethereum-magicians.org/t/preferential-gas-costs-for-native-eth-operations-draft-for-feedback/29302
- desc: |
  イーサリアムのステート（状態）にアクセスする際に発生するガス料金で、EIP-2929で導入されました。最近アクセスされていないステート（コールド）へのアクセスは高価であり、最近アクセスされたステート（ウォーム）へのアクセスは安価です。

## Context Opcodes
- ja: コンテキストオペコード
- related: [EVM, Opcode]
- auto_added: 2026-08-06
- auto_source_topic_id: 29302
- auto_source_url: https://ethereum-magicians.org/t/preferential-gas-costs-for-native-eth-operations-draft-for-feedback/29302
- desc: |
  EVMのオペコードのうち、現在の実行コンテキストに関する情報（例：`CALLER`、`ADDRESS`、`TIMESTAMP`など）を取得するために使用されるものを指します。これらのオペコードは通常、比較的低いガス料金で実行されます。

## ERC-2612
- ja: ERC-2612
- related: [ERC-20, Permit]
- auto_added: 2026-08-06
- auto_source_topic_id: 29301
- auto_source_url: https://ethereum-magicians.org/t/native-eth-as-erc-20-system-contract-draft-for-feedback/29301
- desc: |
  ERC-20トークンに「Permit」機能を追加する標準。これにより、ユーザーはガスを支払うことなくオフチェーンで署名し、その署名を使ってオンチェーンでトークンを承認（approve）できるようになります。

## Preferential Gas Schedule
- ja: 優遇ガススケジュール
- related: [Gas Cost]
- auto_added: 2026-08-06
- auto_source_topic_id: 29301
- auto_source_url: https://ethereum-magicians.org/t/native-eth-as-erc-20-system-contract-draft-for-feedback/29301
- desc: |
  特定の操作やシステムコントラクトに対して、通常の操作よりも低いガス料金を設定するメカニズム。これにより、特定のプロトコルレベルの機能の利用を促進します。

## Balance Invariant
- ja: 残高不変条件
- related: [State Invariant]
- auto_added: 2026-08-06
- auto_source_topic_id: 29301
- auto_source_url: https://ethereum-magicians.org/t/native-eth-as-erc-20-system-contract-draft-for-feedback/29301
- desc: |
  システム内の総資産（例: ETHやトークン）の残高が、トランザクションや操作を通じて常に一定に保たれるべきであるという特性。金融システムの健全性を保証するために重要です。

## Selector-collision risk
- ja: セレクター衝突リスク
- related: [Function Selector, Diamond Standard]
- auto_added: 2026-08-06
- auto_source_topic_id: 29301
- auto_source_url: https://ethereum-magicians.org/t/native-eth-as-erc-20-system-contract-draft-for-feedback/29301
- desc: |
  スマートコントラクトにおいて、異なる関数が同じ4バイトの関数セレクターを持つことで発生するリスク。特にプロキシコントラクトやモジュール化されたコントラクトで問題となる可能性があります。

## Balance sunset
- ja: 残高サンセット
- related: [BLS withdrawal credential retirement, 0x00 validator]
- auto_added: 2026-08-06
- auto_source_topic_id: 29299
- auto_source_url: https://ethereum-magicians.org/t/eip-8367-balance-sunset-for-retired-bls-validators/29299
- desc: |
  特定の条件（例：引退したBLSバリデータ）を満たすウォレットの残高を、一定期間をかけて徐々にゼロに減らしていくプロセス。これは、プロトコルの健全性を保ちつつ、将来的なアップグレードを円滑に進めるために提案される。

## BLS withdrawal credential retirement
- ja: BLS引き出しクレデンシャルの引退
- related: [0x00 validator, Balance sunset, BLSToExecutionChange]
- auto_added: 2026-08-06
- auto_source_topic_id: 29299
- auto_source_url: https://ethereum-magicians.org/t/eip-8367-balance-sunset-for-retired-bls-validators/29299
- desc: |
  BLS署名スキームを使用するバリデータの引き出しクレデンシャルを、プロトコル上で非推奨とし、そのバリデータに特定の義務（例：アテステーション）を免除するプロセス。これにより、これらのバリデータは引退状態となり、残高サンセットの対象となる。

## 0x00 validator
- ja: 0x00バリデータ
- related: [BLS withdrawal credential retirement, Balance sunset, BLSToExecutionChange]
- auto_added: 2026-08-06
- auto_source_topic_id: 29299
- auto_source_url: https://ethereum-magicians.org/t/eip-8367-balance-sunset-for-retired-bls-validators/29299
- desc: |
  レガシーなBLS引き出しクレデンシャルタイプ`0x00`を使用しているバリデータ。これらのバリデータは、プロトコルアップグレードにより特定の義務から引退し、残高のサンセット対象となることが提案されている。

## BLSToExecutionChange
- ja: BLSToExecutionChange
- related: [0x00 validator, BLS withdrawal credential retirement]
- auto_added: 2026-08-06
- auto_source_topic_id: 29299
- auto_source_url: https://ethereum-magicians.org/t/eip-8367-balance-sunset-for-retired-bls-validators/29299
- desc: |
  Ethereumのコンセンサスレイヤーにおけるメッセージタイプの一つ。BLS引き出しクレデンシャルを持つバリデータが、引き出し先をイーサリアム実行レイヤーのアドレスに変更するために使用する。このEIPでは、将来的にこのメカニズムが不要となる状態を目指す。

## Post-quantum switch
- ja: ポスト量子スイッチ
- aliases: [PQ switch]
- related: [Post-quantum]
- auto_added: 2026-08-06
- auto_source_topic_id: 29299
- auto_source_url: https://ethereum-magicians.org/t/eip-8367-balance-sunset-for-retired-bls-validators/29299
- desc: |
  Ethereumプロトコルが、量子コンピュータの攻撃に耐性のある暗号方式（ポスト量子暗号）に完全に移行する将来のアップグレード。このEIPの目標は、このスイッチまでにレガシーなBLSバリデータの残高をゼロにすることである。

## VOPS Profiles
- ja: VOPSプロファイル (Validity-Only Partial Statelessness Profiles)
- related: [Validity-Only Partial Statelessness, FOCIL]
- auto_added: 2026-08-06
- auto_source_topic_id: 29298
- auto_source_url: https://ethereum-magicians.org/t/eip-8369-vops-profiles-for-focil-eligibility/29298
- desc: |
  Validity-Only Partial Statelessness (VOPS) の具体的な適用方法を定義するプロファイル。FOCILの適格性を判断するために、トランザクションの種類や検証ロジックに基づいて異なるプロファイルが設定される。

## FOCIL Eligibility
- ja: FOCIL適格性 (Fork-Choice Enforced Inclusion List Eligibility)
- related: [FOCIL, Inclusion List, VOPS Profiles]
- auto_added: 2026-08-06
- auto_source_topic_id: 29298
- auto_source_url: https://ethereum-magicians.org/t/eip-8369-vops-profiles-for-focil-eligibility/29298
- desc: |
  Fork-Choice Enforced Inclusion List (FOCIL) によって強制的にブロックに含められるトランザクションが満たすべき条件。主にトランザクションの検証コストや複雑性に基づいて判断される。

## end-of-payload omission check
- ja: ペイロード末尾省略チェック
- related: [FOCIL, Omission Check]
- auto_added: 2026-08-06
- auto_source_topic_id: 29298
- auto_source_url: https://ethereum-magicians.org/t/eip-8369-vops-profiles-for-focil-eligibility/29298
- desc: |
  FOCILのルールの一部で、ビルダーがインクルージョンリストのトランザクションを省略した場合に、そのトランザクションがペイロードの最後に付加されたと仮定して検証を行うチェック。主にガス、nonce、残高に基づいて行われる。

## AA-VOPS state surface
- ja: AA-VOPS状態空間 (Account Abstraction Validity-Only Partial Statelessness State Surface)
- related: [Account Abstraction, Validity-Only Partial Statelessness, State Surface]
- auto_added: 2026-08-06
- auto_source_topic_id: 29298
- auto_source_url: https://ethereum-magicians.org/t/eip-8369-vops-profiles-for-focil-eligibility/29298
- desc: |
  Account Abstraction (AA) を利用するトランザクションがValidity-Only Partial Statelessness (VOPS) の制約下で検証される際に、その検証が依存する状態の範囲。この状態空間が固定されていることで、検証コストを予測可能にする。

## builder-claimed transaction index
- ja: ビルダー主張トランザクションインデックス
- related: [Builder, Transaction Index, Payload]
- auto_added: 2026-08-06
- auto_source_topic_id: 29298
- auto_source_url: https://ethereum-magicians.org/t/eip-8369-vops-profiles-for-focil-eligibility/29298
- desc: |
  FOCILの文脈で、ビルダーがインクルージョンリストのトランザクションを省略した場合に、そのトランザクションがペイロード内の特定のインデックスに配置されたと仮定して検証を行う際の、ビルダーが主張するインデックス。

## CPSB
- ja: CPSB (ステートバイトあたりのコスト)
- aliases: [cost per state byte]
- related: [EIP-8037, gas limit, state]
- auto_added: 2026-08-06
- auto_source_topic_id: 29293
- auto_source_url: https://ethereum-magicians.org/t/eip-8368-cpsb-recalibration-for-new-gas-limit/29293
- desc: |
  EIP-8037で導入された、Ethereumの新しいステートバイトを導入する際の単位ガス料金。参照ブロックガスリミットに基づいて再計算されます。

## Reference-Relative Slippage Bounds
- ja: 参照相対スリッページ制限
- related: [Slippage policy, ERC-7726, minAmountOut, Sandwich attack]
- auto_added: 2026-08-06
- auto_source_topic_id: 29292
- auto_source_url: https://ethereum-magicians.org/t/reference-relative-slippage-bounds/29292
- desc: |
  トークンスワップにおいて、実行時にERC-7726オラクルから取得した参照価格に基づいて許容される出力の下限を動的に計算し、スリッページを保護するメカニズム。静的なminAmountOutの課題を解決し、サンドイッチ攻撃のリスクを軽減します。

## ERC-7726
- ja: ERC-7726
- related: [Quote oracle, Reference-Relative Slippage Bounds, TWAP]
- auto_added: 2026-08-06
- auto_source_topic_id: 29292
- auto_source_url: https://ethereum-magicians.org/t/reference-relative-slippage-bounds/29292
- desc: |
  参照価格オラクルに関するEthereum Request for Comments。この提案では、トークンスワップのスリッページ保護のために、実行時に信頼できる参照価格を取得する手段として再利用されます。

## Sandwich attack
- ja: サンドイッチ攻撃
- aliases: [Sandwiching]
- related: [MEV, Front-running, Back-running]
- auto_added: 2026-08-06
- auto_source_topic_id: 29292
- auto_source_url: https://ethereum-magicians.org/t/reference-relative-slippage-bounds/29292
- desc: |
  悪意のあるアクターが、ターゲットとなるトランザクションの前後で自身のトランザクションを挿入し、価格を操作することで利益を得るMEVの一種。この提案は、この攻撃による抽出可能な価値を狭めることを目的としています。

## minAmountOut
- ja: 最小出力量 (minAmountOut)
- related: [Slippage, Sandwich attack, Reference-Relative Slippage Bounds]
- auto_added: 2026-08-06
- auto_source_topic_id: 29292
- auto_source_url: https://ethereum-magicians.org/t/reference-relative-slippage-bounds/29292
- desc: |
  トークンスワップにおいて、トランザクションが成功するために最低限受け取るべき出力トークン量を指定するパラメータ。静的な値であるため、市場価格の変動やサンドイッチ攻撃によってユーザーが不利になる可能性があります。

## Slippage policy
- ja: スリッページポリシー
- related: [Reference-Relative Slippage Bounds, ERC-7726, maxDeviationBps, hardFloor]
- auto_added: 2026-08-06
- auto_source_topic_id: 29292
- auto_source_url: https://ethereum-magicians.org/t/reference-relative-slippage-bounds/29292
- desc: |
  トークンスワップにおけるスリッページ保護のルールを定義する構造体。参照価格オラクル、最大許容乖離率、絶対的な最低出力値を指定し、動的なスリッページ保護を可能にします。

## Capella
- ja: カペラ
- aliases: [Shapella]
- related: [Shanghai, withdrawal credential]
- auto_added: 2026-08-06
- auto_source_topic_id: 29284
- auto_source_url: https://ethereum-magicians.org/t/eip-8365-bls-withdrawal-credential-retirement/29284
- desc: |
  EthereumのShapella（Shanghai + Capella）アップグレードの一部で、主にビーコンチェーンからのETH出金を可能にした。これにより、バリデータはステークしたETHを引き出すことができるようになった。

## staged deprecation
- ja: 段階的廃止
- related: [BLS withdrawal credential retirement, balance drain]
- auto_added: 2026-08-06
- auto_source_topic_id: 29284
- auto_source_url: https://ethereum-magicians.org/t/eip-8365-bls-withdrawal-credential-retirement/29284
- desc: |
  プロトコル内の特定の機能やコンポーネントを、複数の段階（例：廃止、排出、削除）を経て徐々に廃止していくプロセス。これにより、システムへの影響を最小限に抑えつつ、スムーズな移行を促進する。

## balance drain
- ja: 残高排出
- related: [staged deprecation, BLS withdrawal credential retirement, 0x01 withdrawal credential type]
- auto_added: 2026-08-06
- auto_source_topic_id: 29284
- auto_source_url: https://ethereum-magicians.org/t/eip-8365-bls-withdrawal-credential-retirement/29284
- desc: |
  段階的廃止プロセスの一環として、廃止されるバリデータやアカウントから残りのETH残高を、指定された有効な出金先アドレス（例：0x01出金資格タイプ）へ移動させるプロトコルアクション。

## 0x01 withdrawal credential type
- ja: 0x01出金資格タイプ
- aliases: [Execution Layer withdrawal credential type]
- related: [0x00 withdrawal credential type, withdrawal credential, BLSToExecutionChange]
- auto_added: 2026-08-06
- auto_source_topic_id: 29284
- auto_source_url: https://ethereum-magicians.org/t/eip-8365-bls-withdrawal-credential-retirement/29284
- desc: |
  Ethereumのビーコンチェーンバリデータが出金先アドレスを指定する際に使用するタイプの一つ。これは実行層のアドレスを指し、バリデータ報酬やステークされたETHの引き出しをそのアドレスで管理できるようにする。

## Zero-Knowledge Spending Policies
- ja: ゼロ知識支出ポリシー
- aliases: [ZKSP]
- related: [Spending policy, Zero-knowledge proof, Account abstraction]
- auto_added: 2026-08-06
- auto_source_topic_id: 29281
- auto_source_url: https://ethereum-magicians.org/t/erc-8366-zero-knowledge-spending-policies/29281
- desc: |
  ユーザーの資金を保持するコントラクトが、事前に登録された支出ポリシーを満たすゼロ知識証明がある場合にのみ資金を解放することを標準化する機能セット。ポリシーのパラメータはコミットメントとしてプライベートに保たれる。

## Spending policy
- ja: 支出ポリシー
- related: [Zero-Knowledge Spending Policies, Commitment, Zero-knowledge proof]
- auto_added: 2026-08-06
- auto_source_topic_id: 29281
- auto_source_url: https://ethereum-magicians.org/t/erc-8366-zero-knowledge-spending-policies/29281
- desc: |
  ユーザーが事前に登録する、資金の支出に関するルール。このポリシーはコミットメントとして登録され、そのパラメータはプライベートに保たれる。ゼロ知識証明によって、支払いがこのポリシーを満たすことが検証される。

## Delegation by constraint
- ja: 制約による委任
- related: [Autonomous agents, Spending policy, Zero-Knowledge Spending Policies]
- auto_added: 2026-08-06
- auto_source_topic_id: 29281
- auto_source_url: https://ethereum-magicians.org/t/erc-8366-zero-knowledge-spending-policies/29281
- desc: |
  資金の所有者が支払い条件を制約として設定し、エージェントはその制約内で自由に活動できるメカニズム。決済レイヤー自体が制約外の支払いを拒否することで、エージェントの自律性と安全性を両立させる。

## Off-chain facts
- ja: オフチェーンの事実
- related: [Zero-knowledge proof, Policy circuit, Merchant-signed quote]
- auto_added: 2026-08-06
- auto_source_topic_id: 29281
- auto_source_url: https://ethereum-magicians.org/t/erc-8366-zero-knowledge-spending-policies/29281
- desc: |
  ブロックチェーン上に直接存在しないが、ゼロ知識証明の入力として利用される情報。例えば、マーチャントが署名した見積もりなどがこれに該当し、オンチェーン状態のみでは評価できないポリシーの実現を可能にする。

## Proof envelope
- ja: 証明エンベロープ
- related: [ERC-1271, isValidSignature, Digest binding]
- auto_added: 2026-08-06
- auto_source_topic_id: 29281
- auto_source_url: https://ethereum-magicians.org/t/erc-8366-zero-knowledge-spending-policies/29281
- desc: |
  ゼロ知識証明とクリアテキストの支払い承認情報（authorization）をERC-1271の`signature`スロットにパッキングして渡すためのデータ構造。これにより、コントラクトの署名として証明を伝達できる。

## Multi-dimensional metering
- ja: 多次元メータリング
- related: [Glamsterdam, EIP-8037, EIP-7999]
- auto_added: 2026-08-07
- auto_source_topic_id: 25644
- auto_source_url: https://ethresear.ch/t/demand-model-with-elasticities-for-ethereum-state-data-and-execution-and-glamsterdam-fee-market-analysis/25644
- desc: |
  Ethereumのガス市場において、単一のガス単位ですべてのリソースを計測・価格設定するのではなく、複数の異なるリソース（ステート、データ、実行など）を個別に計測し、それぞれに価格を付ける設計。これにより、各リソースの需要と供給に応じたより効率的な価格設定が可能になる。

## Resource-specific capacity rules
- ja: リソース固有の容量ルール
- related: [Multi-dimensional metering, Gas target, Gas limit]
- auto_added: 2026-08-07
- auto_source_topic_id: 25644
- auto_source_url: https://ethresear.ch/t/demand-model-with-elasticities-for-ethereum-state-data-and-execution-and-glamsterdam-fee-market-analysis/25644
- desc: |
  Ethereumの多次元ガス市場において、各EVMリソース（ステート、データ、実行など）に対して個別に設定されるガス目標値（gas target）とガス上限値（gas limit）のこと。これにより、各リソースの消費を独立して管理し、市場の安定性を図る。

## Metering multiplier
- ja: メータリング乗数
- related: [Glamsterdam, Gas accounting]
- auto_added: 2026-08-07
- auto_source_topic_id: 25644
- auto_source_url: https://ethresear.ch/t/demand-model-with-elasticities-for-ethereum-state-data-and-execution-and-glamsterdam-fee-market-analysis/25644
- desc: |
  Glamsterdamのガス会計ルールにおいて、同じアクティビティに対する過去のガス単位を新しいGlamsterdamガス単位に変換するために使用される係数。これにより、各リソースの有効価格が再設定され、需要への影響が分析される。

## Binding branch
- ja: 結合ブランチ
- related: [Glamsterdam, Shared base fee, Regular gas branch, State branch]
- auto_added: 2026-08-07
- auto_source_topic_id: 25644
- auto_source_url: https://ethresear.ch/t/demand-model-with-elasticities-for-ethereum-state-data-and-execution-and-glamsterdam-fee-market-analysis/25644
- desc: |
  Glamsterdamの共有手数料市場において、レギュラーガス（実行とデータ）とステートガスという2つのブランチのうち、より多くのメータリングガスを消費し、共有ベースフィーを決定する側のブランチを指す。市場の均衡点と価格設定に直接影響を与える。

## Independent-demand benchmark
- ja: 独立需要ベンチマーク
- related: [Own-price elasticity, Cross-price terms]
- auto_added: 2026-08-07
- auto_source_topic_id: 25644
- auto_source_url: https://ethresear.ch/t/demand-model-with-elasticities-for-ethereum-state-data-and-execution-and-glamsterdam-fee-market-analysis/25644
- desc: |
  Ethereumのガス市場分析において、各リソース（実行、データ、ステート）の需要が他のリソースの価格に依存しないと仮定するモデル。この仮定は、過去の価格変動データから各リソースの自己価格弾力性を推定するための識別ギャップを埋めるために用いられる。

## Wash-building
- ja: ウォッシュビルディング
- related: [Sybil problem, Wash tree, External value anchor]
- auto_added: 2026-08-07
- auto_source_topic_id: 25643
- auto_source_url: https://ethresear.ch/t/wash-building-in-contribution-protocols-is-not-a-sybil-problem/25643
- desc: |
  貢献プロトコルにおいて、多数の真正な異なるアイデンティティが、互いの価値のないコンテンツに基づいて構築し、相互に承認し合う行為。シビル攻撃とは異なり、偽のアイデンティティは含まれない。

## Wash tree
- ja: ウォッシュツリー
- related: [Wash-building, Genuine collaboration]
- auto_added: 2026-08-07
- auto_source_topic_id: 25643
- auto_source_url: https://ethresear.ch/t/wash-building-in-contribution-protocols-is-not-a-sybil-problem/25643
- desc: |
  ウォッシュビルディングの一種で、真正なアイデンティティが互いの価値のないコンテンツに基づいて構築し、相互に承認し合う構造。正直な階層的作業と構造的に区別がつかない特徴を持つ。

## External value anchor
- ja: 外部価値アンカー
- related: [Wash-building, Proof-of-work]
- auto_added: 2026-08-07
- auto_source_topic_id: 25643
- auto_source_url: https://ethresear.ch/t/wash-building-in-contribution-protocols-is-not-a-sybil-problem/25643
- desc: |
  貢献プロトコルにおけるウォッシュビルディングに対抗するために必要な、疑わしい共謀セットの外部で生成される価値シグナル。独立した当事者による実際の利用、下流の資金提供、外部からの採用などがこれに該当する。

## Contribution-denominated bond
- ja: 貢献額建て債券 (Contribution-denominated bond)
- related: [External value anchor, Vesting, Clawback]
- auto_added: 2026-08-07
- auto_source_topic_id: 25643
- auto_source_url: https://ethresear.ch/t/wash-building-in-contribution-protocols-is-not-a-sybil-problem/25643
- desc: |
  ウォッシュビルディングを防ぐために提案されるメカニズム。将来の外部利用に対して貢献額で担保され、利用時に返還される。共謀の度合いに応じてリスクが増大する。

## Myerson value
- ja: マイアソン値
- related: [Shapley value, Sybil problem]
- auto_added: 2026-08-07
- auto_source_topic_id: 25643
- auto_source_url: https://ethresear.ch/t/wash-building-in-contribution-protocols-is-not-a-sybil-problem/25643
- desc: |
  シビル攻撃への耐性を持つ集計ルールとして言及される、グラフ接続された連合に限定されたシャプレー値。グラフ内で切断されたアイデンティティは価値をプールできないため、偽造されたアイデンティティの限界貢献はゼロに近くなる。

## PQ-DAS
- ja: 量子耐性データ可用性サンプリング (PQ-DAS)
- aliases: [Post-Quantum Data Availability Sampling]
- related: [Data Availability Sampling, Post-Quantum Security, KZG polynomial commitments]
- auto_added: 2026-08-07
- auto_source_topic_id: 25642
- auto_source_url: https://ethresear.ch/t/pq-das-from-leanvm-design-and-benchmark/25642
- desc: |
  Ethereumのデータ可用性サンプリング(DAS)プロトコルにおいて、量子コンピュータの脅威に対応するために提案された、量子耐性のある代替手段。現在のKZGベースのDASプロトコルを置き換えることを目指す。

## Encode + Prove DAS
- ja: エンコード＋証明DAS
- aliases: [Encode + Prove paradigm]
- related: [Data Availability Sampling, SNARK proof system, Vector Commitment Scheme]
- auto_added: 2026-08-07
- auto_source_topic_id: 25642
- auto_source_url: https://ethresear.ch/t/pq-das-from-leanvm-design-and-benchmark/25642
- desc: |
  データ可用性サンプリング(DAS)プロトコルの一種で、ビルダーがデータを符号化し、ベクトルコミットメントスキームでコミットし、コミットされたオブジェクトが有効なコードワードであることをSNARK証明システムで証明するパラダイム。

## KoalaBear quintic extension field
- ja: KoalaBear五次拡大体
- related: [Reed-Solomon code, Finite field]
- auto_added: 2026-08-07
- auto_source_topic_id: 25642
- auto_source_url: https://ethresear.ch/t/pq-das-from-leanvm-design-and-benchmark/25642
- desc: |
  リード・ソロモン符号の実装に使用される特定の有限体。この五次拡大体上で符号化と評価が行われる。

## RS Membership Check Instantiations
- ja: RSメンバーシップチェックの実装
- related: [Reed-Solomon code, SNARK proof system, Barycentric check, Parity check]
- auto_added: 2026-08-07
- auto_source_topic_id: 25642
- auto_source_url: https://ethresear.ch/t/pq-das-from-leanvm-design-and-benchmark/25642
- desc: |
  リード・ソロモン符号のコードワードが有効であることをSNARK証明システム内で検証するための具体的な手法。パリティチェック、汎用重心チェック、特殊重心チェックなどのアプローチがある。

## Full DAS throughput
- ja: フルDASスループット
- related: [Data Availability Sampling, LeanVM proving throughput, Dpayload, Ttotal]
- auto_added: 2026-08-07
- auto_source_topic_id: 25642
- auto_source_url: https://ethresear.ch/t/pq-das-from-leanvm-design-and-benchmark/25642
- desc: |
  ビルダーからバリデーターへのブロック承認パスにおいて、1秒あたりに処理できる有用なブロブペイロードの総データ量を示す主要な性能指標。ビルダー側の処理時間と検証者側の処理時間を合計して算出される。

## Poseidon hash
- ja: Poseidonハッシュ
- related: [hash function, zero-knowledge proof]
- auto_added: 2026-08-07
- auto_source_topic_id: 25637
- auto_source_url: https://ethresear.ch/t/poseidon-hash-for-ethereum-is-not-secure/25637
- desc: |
  暗号技術で用いられるハッシュ関数の一種。特にゼロ知識証明システムで効率的に計算できるよう設計されており、zk-SNARKsなどの文脈で利用されます。

## Classical preimage
- ja: 古典的原像（耐性）
- related: [Preimage resistance, Quantum preimage, Hash function]
- auto_added: 2026-08-07
- auto_source_topic_id: 25637
- auto_source_url: https://ethresear.ch/t/poseidon-hash-for-ethereum-is-not-secure/25637
- desc: |
  古典的な計算能力を持つ攻撃者が、ハッシュ値から元の入力（原像）を見つけることの困難さを示す指標。ビット数で表現され、この値が大きいほど安全性が高いとされます。

## Quantum preimage
- ja: 量子的原像（耐性）
- related: [Preimage resistance, Classical preimage, Quantum computing]
- auto_added: 2026-08-07
- auto_source_topic_id: 25637
- auto_source_url: https://ethresear.ch/t/poseidon-hash-for-ethereum-is-not-secure/25637
- desc: |
  量子コンピュータを持つ攻撃者が、ハッシュ値から元の入力（原像）を見つけることの困難さを示す指標。古典的な計算能力の場合よりも耐性ビット数が低下することが一般的です。

## Ashlar
- ja: アシュラー
- related: [Arithmetization-Oriented Hash, Squaring Degree Engine, CICO Ideal Degree, R1CS Constraint]
- auto_added: 2026-08-07
- auto_source_topic_id: 25634
- auto_source_url: https://ethresear.ch/t/ashlar-an-ao-hash-from-a-squaring-degree-engine-and-a-request-for-cryptanalysis/25634
- desc: |
  Squaring Degree Engineを基盤とする新しい算術化指向ハッシュ関数。FreeLunch攻撃に対する耐性を考慮し、R1CS制約あたりのCICO理想次数ビット数を最大化することを目指して設計された。

## Arithmetization-Oriented Hash
- ja: 算術化指向ハッシュ (AOハッシュ)
- aliases: [AO hash]
- related: [R1CS Constraint, ZK-SNARKs, STARKs, Poseidon, Rescue-Prime]
- auto_added: 2026-08-07
- auto_source_topic_id: 25634
- auto_source_url: https://ethresear.ch/t/ashlar-an-ao-hash-from-a-squaring-degree-engine-and-a-request-for-cryptanalysis/25634
- desc: |
  算術回路（特にR1CSやAIR）での効率的な実装と検証を目的として設計されたハッシュ関数。ZK-SNARKsなどのゼロ知識証明システムにおいて、証明生成コストを低減するために重要となる。

## CICO Ideal Degree
- ja: CICO理想次数
- related: [FreeLunch attack, Algebraic attack]
- auto_added: 2026-08-07
- auto_source_topic_id: 25634
- auto_source_url: https://ethresear.ch/t/ashlar-an-ao-hash-from-a-squaring-degree-engine-and-a-request-for-cryptanalysis/25634
- desc: |
  暗号学的ハッシュ関数のセキュリティ分析、特に代数攻撃（FreeLunch攻撃など）の文脈で用いられる概念。入力-出力関係を記述する多項式系のイデアルの次数を指し、攻撃の計算量の下限を評価する指標となる。

## Squaring Degree Engine
- ja: 二乗次数エンジン
- related: [Ashlar, Feistel Chain, R1CS Constraint]
- auto_added: 2026-08-07
- auto_source_topic_id: 25634
- auto_source_url: https://ethresear.ch/t/ashlar-an-ao-hash-from-a-squaring-degree-engine-and-a-request-for-cryptanalysis/25634
- desc: |
  Ashlarハッシュ関数の中心的な設計要素。従来のべき乗マップの代わりに、フィールドの二乗演算をFeistelチェーンとして利用することで、R1CS制約あたりの理想次数ビット数を最大化することを目指す。

## R1CS Constraint
- ja: R1CS制約
- aliases: [Rank-1 Constraint System constraint]
- related: [Arithmetic Circuit, ZK-SNARKs]
- auto_added: 2026-08-07
- auto_source_topic_id: 25634
- auto_source_url: https://ethresear.ch/t/ashlar-an-ao-hash-from-a-squaring-degree-engine-and-a-request-for-cryptanalysis/25634
- desc: |
  Rank-1 Constraint Systemにおける制約。ゼロ知識証明システム（特にZK-SNARKs）において、計算の正当性を検証するために必要な算術回路の複雑さを測る基本的な単位。証明生成の計算コストに直結する。

## Normalized state gas limit
- ja: 正規化されたステートガス制限
- related: [State gas, Execution gas, EIP-8037, EIP-8075, EIP-7999, Multidimensional fee market]
- auto_added: 2026-08-07
- auto_source_topic_id: 29332
- auto_source_url: https://ethereum-magicians.org/t/eip-8372-normalized-state-gas-limit/29332
- desc: |
  EIP-8372で提案される、ステートガスと実行ガス利用のバランスを取るためにステートガス制限を調整するメカニズムです。ステートガスの利用量をブロックレベルで集計する前に正規化することで、ステート成長の目標を維持しつつ、ステートバイト価格が需要を反映するように調整します。

## State gas
- ja: ステートガス
- aliases: [state-gas]
- related: [Execution gas, Gas limit, CPSB, State growth, Multidimensional fee market]
- auto_added: 2026-08-07
- auto_source_topic_id: 29332
- auto_source_url: https://ethereum-magicians.org/t/eip-8372-normalized-state-gas-limit/29332
- desc: |
  Ethereumにおいて、ブロックチェーンの状態（ステート）へのアクセスや変更にかかるコストを測定するためのガスです。実行ガスとは異なり、主にストレージの読み書きやアカウントの作成・削除に関連するリソース消費を反映します。

## Execution gas
- ja: 実行ガス
- aliases: [execution-gas]
- related: [State gas, Gas limit, EVM, Transaction]
- auto_added: 2026-08-07
- auto_source_topic_id: 29332
- auto_source_url: https://ethereum-magicians.org/t/eip-8372-normalized-state-gas-limit/29332
- desc: |
  Ethereumにおいて、EVM上でのトランザクション実行にかかる計算コストを測定するためのガスです。スマートコントラクトのロジック処理や計算命令の実行に消費されるリソースを反映し、ステートガスとは区別されます。

## Multidimensional fee market
- ja: 多次元手数料市場
- related: [EIP-7999, Fee market, State gas, Execution gas]
- auto_added: 2026-08-07
- auto_source_topic_id: 29332
- auto_source_url: https://ethereum-magicians.org/t/eip-8372-normalized-state-gas-limit/29332
- desc: |
  Ethereumの長期的な方向性として提案されている、複数のリソース（例：実行ガス、ステートガス、データ可用性）に対してそれぞれ独立した料金メカニズムを持つ市場です。各リソースの需要と供給に基づいて料金が決定されることで、より効率的なリソース配分を目指します。

## RowDAS
- ja: RowDAS
- related: [PeerDAS, DAS, blobspace]
- auto_added: 2026-08-07
- auto_source_topic_id: 29320
- auto_source_url: https://ethereum-magicians.org/t/eip-8371-rowdas-distributed-blobspace-reconstruction/29320
- desc: |
  EIP-8371で提案されている、分散型ブロブスペース再構築を可能にするデータ可用性サンプリング（DAS）の新しいアプローチです。部分的なメッセージベースの行トピックを使用し、スーパーノードの負担を軽減します。

## Distributed Blobspace Reconstruction
- ja: 分散型ブロブスペース再構築 (Distributed Blobspace Reconstruction)
- related: [RowDAS, PeerDAS, DAS, blobspace]
- auto_added: 2026-08-07
- auto_source_topic_id: 29320
- auto_source_url: https://ethereum-magicians.org/t/eip-8371-rowdas-distributed-blobspace-reconstruction/29320
- desc: |
  RowDASによって実現される、ブロブスペースのデータを複数のノードが協力して再構築するプロセスです。スーパーノードへの集中負担を軽減し、DASの効率と回復力を向上させます。

## supernodes
- ja: スーパーノード
- related: [PeerDAS, DAS]
- auto_added: 2026-08-07
- auto_source_topic_id: 29320
- auto_source_url: https://ethereum-magicians.org/t/eip-8371-rowdas-distributed-blobspace-reconstruction/29320
- desc: |
  PeerDASのようなデータ可用性サンプリングの設計において、ブロブの再構築など特定の高負荷なタスクを担うノードです。その役割により、ブロブ数に応じて高い負担がかかる可能性があります。

## partial message based row topics
- ja: 部分メッセージベースの行トピック (partial message based row topics)
- related: [RowDAS, DAS]
- auto_added: 2026-08-07
- auto_source_topic_id: 29320
- auto_source_url: https://ethereum-magicians.org/t/eip-8371-rowdas-distributed-blobspace-reconstruction/29320
- desc: |
  RowDASが分散型ブロブスペース再構築を実現するために使用するメカニズムです。これにより、すべてのノードが再構築に貢献できるようになり、スーパーノードの負荷が大幅に軽減されます。

## Merkle proof
- ja: マークル証明
- related: [Merkle tree, Merkle root, ZK proof, Storage proof]
- auto_added: 2026-08-07
- auto_source_topic_id: 29315
- auto_source_url: https://ethereum-magicians.org/t/is-there-appetite-for-a-cheaper-on-chain-ao-hash-ashlar-14-232-gas-vs-poseidons-18-229/29315
- desc: |
  データがマークルツリーの特定のルートに含まれていることを簡潔に検証するための暗号学的証明。ブロックチェーンにおいて、特定のトランザクションやデータがブロックに含まれていることを効率的に検証するために広く利用されます。

## Storage proof
- ja: ストレージ証明
- related: [Merkle proof, State proof, ZK proof]
- auto_added: 2026-08-07
- auto_source_topic_id: 29315
- auto_source_url: https://ethereum-magicians.org/t/is-there-appetite-for-a-cheaper-on-chain-ao-hash-ashlar-14-232-gas-vs-poseidons-18-229/29315
- desc: |
  ブロックチェーンの特定のストレージスロットに格納されている値が、特定のブロックのステートルートに存在することを検証する証明。スマートコントラクトの状態の検証や、オフチェーンデータとの連携に用いられます。

## Rollup withdrawal proof
- ja: ロールアップ引き出し証明
- related: [Rollup, ZK proof, Withdrawal]
- auto_added: 2026-08-07
- auto_source_topic_id: 29315
- auto_source_url: https://ethereum-magicians.org/t/is-there-appetite-for-a-cheaper-on-chain-ao-hash-ashlar-14-232-gas-vs-poseidons-18-229/29315
- desc: |
  レイヤー2ロールアップからレイヤー1ブロックチェーンへ資産を引き出す際に、引き出しトランザクションがロールアップのルールに従って正しく実行されたことを証明するもの。通常、ZK証明やオプティミスティック証明の形式で提供されます。

## BN254
- ja: BN254 (楕円曲線)
- related: [Elliptic curve, ZK-SNARK, Pairing-friendly curve]
- auto_added: 2026-08-07
- auto_source_topic_id: 29315
- auto_source_url: https://ethereum-magicians.org/t/is-there-appetite-for-a-cheaper-on-chain-ao-hash-ashlar-14-232-gas-vs-poseidons-18-229/29315
- desc: |
  暗号学で広く用いられるペアリングフレンドリーな楕円曲線の一つ。特にゼロ知識証明システム（ZK-SNARKs）において、効率的な証明生成と検証を可能にするために利用されます。

## Plonkish
- ja: Plonkish (証明システム)
- related: [ZK-SNARK, PLONK, STARK]
- auto_added: 2026-08-07
- auto_source_topic_id: 29315
- auto_source_url: https://ethereum-magicians.org/t/is-there-appetite-for-a-cheaper-on-chain-ao-hash-ashlar-14-232-gas-vs-poseidons-18-229/29315
- desc: |
  PLONK証明システムに触発された、特定の構造を持つゼロ知識証明システムのファミリーを指します。柔軟なゲート制約とユニバーサルなセットアップにより、様々な計算を効率的に証明できる特徴を持ちます。

## Zero-Knowledge Contingent Payments
- ja: ゼロ知識条件付き支払い
- aliases: [ZKCP]
- related: [Zero-Knowledge Proof, Fair Exchange Problem, Atomic Swap]
- auto_added: 2026-08-08
- auto_source_topic_id: 25660
- auto_source_url: https://ethresear.ch/t/atomic-zk-proof-gated-settlement-for-x402-agent-payments-a-measured-reference-design/25660
- desc: |
  ゼロ知識証明の検証が成功した場合にのみ支払いが実行されるように設計された支払いプロトコル。これにより、計算の正当性を検証するまで資金がロックされ、フェアな交換が保証されます。

## fair exchange problem
- ja: フェアエクスチェンジ問題
- related: [Zero-Knowledge Contingent Payments, Atomic Swap]
- auto_added: 2026-08-08
- auto_source_topic_id: 25660
- auto_source_url: https://ethresear.ch/t/atomic-zk-proof-gated-settlement-for-x402-agent-payments-a-measured-reference-design/25660
- desc: |
  2者間でデジタルアイテムを交換する際に、どちらか一方が相手を欺くことなく、両者が同時にアイテムを受け取ることを保証する問題。信頼できる第三者なしでは解決が困難とされる古典的な問題です。

## proof aggregation
- ja: 証明集約
- related: [Zero-Knowledge Proof, SNARK, STARK, Recursive SNARK]
- auto_added: 2026-08-08
- auto_source_topic_id: 25660
- auto_source_url: https://ethresear.ch/t/atomic-zk-proof-gated-settlement-for-x402-agent-payments-a-measured-reference-design/25660
- desc: |
  複数のゼロ知識証明を単一のより小さな証明にまとめる技術。これにより、オンチェーンでの検証コストを大幅に削減し、スケーラビリティを向上させることができます。

## adaptor signatures
- ja: アダプター署名
- related: [Atomic Swap, Scriptless Script, Schnorr Signature]
- auto_added: 2026-08-08
- auto_source_topic_id: 25660
- auto_source_url: https://ethresear.ch/t/atomic-zk-proof-gated-settlement-for-x402-agent-payments-a-measured-reference-design/25660
- desc: |
  特定の秘密情報（アダプター）が公開された場合にのみ有効になるように設計された署名スキーム。アトミックスワップやスクリプトレススクリプトなど、オンチェーンでの複雑なロジックをオフチェーンで実現するために利用されます。

## Hard Rug Pull
- ja: ハードラグプル
- related: [Soft Rug Pull, Deployer Abuse Patterns]
- auto_added: 2026-08-08
- auto_source_topic_id: 29359
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-token-launch-abuse-detection-and-remediation/29359
- desc: |
  トークン発行者が流動性プールから資金を全て引き抜き、トークンの価値をゼロにする悪質な行為。ERC-XXXXで定義されるデプロイヤーの不正パターンの一つ。

## Soft Rug Pull
- ja: ソフトラグプル
- related: [Hard Rug Pull, Deployer Abuse Patterns]
- auto_added: 2026-08-08
- auto_source_topic_id: 29359
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-token-launch-abuse-detection-and-remediation/29359
- desc: |
  トークン発行者が大量のトークンを秘密裏に売却するなどして、徐々にトークンの価値を希薄化させる不正行為。ERC-XXXXで定義されるデプロイヤーの不正パターンの一つ。

## Wash Launch
- ja: ウォッシュローンチ
- related: [Deployer Abuse Patterns, Wash Trading]
- auto_added: 2026-08-08
- auto_source_topic_id: 29359
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-token-launch-abuse-detection-and-remediation/29359
- desc: |
  トークン発行者が自身のウォレット間で取引を繰り返すことで、取引量や流動性を偽装し、トークンローンチを不正に操作する行為。ERC-XXXXで定義されるデプロイヤーの不正パターンの一つ。

## Deployer Bond
- ja: デプロイヤーボンド（発行者保証金）
- related: [Escrow, Remediation]
- auto_added: 2026-08-08
- auto_source_topic_id: 29359
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-token-launch-abuse-detection-and-remediation/29359
- desc: |
  トークン発行者がローンチ前に預託する保証金。不正行為が検出された場合に、購入者への返金や賠償に充てられる。ERC-XXXXにおける不正対策の主要なメカニズム。

## Pull-Refund Model
- ja: プル型返金モデル
- related: [Escrow, Pro-rata Refunds]
- auto_added: 2026-08-08
- auto_source_topic_id: 29359
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-token-launch-abuse-detection-and-remediation/29359
- desc: |
  トークン購入者が、不正が認定された場合にエスクローされた資金から自ら返金を引き出す形式の返金モデル。個別の請求や被害者の列挙が不要となる。

## passURI
- ja: passURI (パスURI)
- related: [tokenURI, JSON pass manifest, IERC721WalletPass]
- auto_added: 2026-08-08
- auto_source_topic_id: 29358
- auto_source_url: https://ethereum-magicians.org/t/wallet-pass-extension-for-nfts-surfacing-tokens-as-apple-wallet-google-wallet-passes/29358
- desc: |
  ERC-721トークンに紐付けられたウォレットパスのJSONマニフェストを解決するURIを返す関数。ERC-721のtokenURIと同様に、トークンに関連する外部リソースへの標準的な参照方法を提供する。

## JSON pass manifest
- ja: JSONパスマニフェスト
- related: [passURI, Wallet Pass Extension for NFTs]
- auto_added: 2026-08-08
- auto_source_topic_id: 29358
- auto_source_url: https://ethereum-magicians.org/t/wallet-pass-extension-for-nfts-surfacing-tokens-as-apple-wallet-google-wallet-passes/29358
- desc: |
  passURIによって返されるURIが指すJSONデータ構造。Apple WalletやGoogle Walletなどのモバイルウォレットパスのフォーマットと、そのパスの最終更新時刻に関する情報を含む。

## Unguessable Capability URLs
- ja: 推測不可能なケイパビリティURL
- aliases: [Capability URLs (for passes)]
- related: [Wallet Pass Extension for NFTs, Bearer file]
- auto_added: 2026-08-08
- auto_source_topic_id: 29358
- auto_source_url: https://ethereum-magicians.org/t/wallet-pass-extension-for-nfts-surfacing-tokens-as-apple-wallet-google-wallet-passes/29358
- desc: |
  モバイルウォレットパスに埋め込まれる、状態変更アクションをトリガーするためのセキュリティ強化されたURL。パスの転送時にURLが更新され、推測困難な形式であることで、パスの保有者がトークン所有者として不正に振る舞うことを防ぐ。

## Wallet Pass Extension for NFTs
- ja: NFT向けウォレットパス拡張
- related: [passURI, JSON pass manifest, Unguessable Capability URLs]
- auto_added: 2026-08-08
- auto_source_topic_id: 29358
- auto_source_url: https://ethereum-magicians.org/t/wallet-pass-extension-for-nfts-surfacing-tokens-as-apple-wallet-google-wallet-passes/29358
- desc: |
  NFTをApple WalletやGoogle Walletなどのモバイルウォレットパスとして表示・管理するための標準化された仕組み。トークンのライブ状態をパス上にレンダリングし、オンチェーン取引をトリガーする機能を提供する。

## Multi-holder semantics (for passes)
- ja: マルチホルダーセマンティクス（パス向け）
- related: [ERC-1155, Wallet Pass Extension for NFTs]
- auto_added: 2026-08-08
- auto_source_topic_id: 29358
- auto_source_url: https://ethereum-magicians.org/t/wallet-pass-extension-for-nfts-surfacing-tokens-as-apple-wallet-google-wallet-passes/29358
- desc: |
  ERC-1155のような複数の保有者が存在するトークンにおいて、ウォレットパスが個々の保有者とどのように紐付けられ、その状態やアクションが管理されるかに関する設計上の課題。将来的なウォレットパス標準の拡張で考慮されるべき点。

## Native Ethereum Delegation
- ja: ネイティブ・イーサリアム・デリゲーション
- aliases: [NED, Flanders Protocol]
- related: [Delegation domain, Concentration-sensitive economics, Bond-backed delegation capacity]
- auto_added: 2026-08-08
- auto_source_topic_id: 29356
- auto_source_url: https://ethereum-magicians.org/t/idea-native-ethereum-delegation-ned-a-protocol-level-delegation-market-with-diminishing-concentration-economics/29356
- desc: |
  イーサリアムのプロトコルレベルでデリゲーション市場を構築する提案。ETH保有者がETHの所有権を保持したまま、プロトコルを通じてバリデータにETHをデリゲートできるようにすることを目指す。既存の流動性ステーキングプロトコルや取引所によるデリゲーションの経済的影響をプロトコル内部に取り込み、競争を促進する。

## Delegation domain
- ja: デリゲーション・ドメイン
- related: [Native Ethereum Delegation, Validator set, Operator economic commitment]
- auto_added: 2026-08-08
- auto_source_topic_id: 29356
- auto_source_url: https://ethereum-magicians.org/t/idea-native-ethereum-delegation-ned-a-protocol-level-delegation-market-with-diminishing-concentration-economics/29356
- desc: |
  Native Ethereum Delegation (NED)において、デリゲーションの経済学が適用される経済単位。個々のバリデータキーではなく、複数のバリデータを束ねる論理的なグループとして機能し、委任されたETH、オペレーターの経済的コミットメント、パフォーマンス履歴などを集約する。

## Concentration-sensitive economics
- ja: 集中度感応型経済学
- related: [Native Ethereum Delegation, Delegation domain, Bond-backed delegation capacity]
- auto_added: 2026-08-08
- auto_source_topic_id: 29356
- auto_source_url: https://ethereum-magicians.org/t/idea-native-ethereum-delegation-ned-a-protocol-level-delegation-market-with-diminishing-concentration-economics/29356
- desc: |
  Native Ethereum Delegation (NED)の経済設計原則の一つで、デリゲーションドメインがネイティブにデリゲートされたETHのシェアを大きくするにつれて、追加のデリゲーションの経済的魅力が段階的に低下するように設計されたメカニズム。これにより、ステーキング市場における集中化を抑制し、競争を促進することを目指す。

## Bond-backed delegation capacity
- ja: ボンド担保型デリゲーション容量
- related: [Native Ethereum Delegation, Split-invariance property, Operator economic commitment]
- auto_added: 2026-08-08
- auto_source_topic_id: 29356
- auto_source_url: https://ethereum-magicians.org/t/idea-native-ethereum-delegation-ned-a-protocol-level-delegation-market-with-diminishing-concentration-economics/29356
- desc: |
  Native Ethereum Delegation (NED)において、オペレーターの経済的コミットメント（スラッシュ可能なボンド）に基づいて効率的なデリゲーション容量を決定するメカニズム。これにより、オペレーターが複数のドメインに分割してもデリゲーション効率が変化しない「分割不変性」を達成し、経済的アイデンティティの分割による報酬増加を防ぐ。

## Split-invariance property
- ja: 分割不変性
- related: [Bond-backed delegation capacity, Sybil resistance, Economic identity splitting]
- auto_added: 2026-08-08
- auto_source_topic_id: 29356
- auto_source_url: https://ethereum-magicians.org/t/idea-native-ethereum-delegation-ned-a-protocol-level-delegation-market-with-diminishing-concentration-economics/29356
- desc: |
  経済メカニズムの設計において、参加者が自身の資産や活動を複数の匿名エンティティに分割しても、全体としての経済的利益が変わらない、または悪化する特性。Native Ethereum Delegation (NED)では、オペレーターがデリゲーションドメインを分割しても報酬効率が向上しないように、この特性を持つメカニズムが求められる。

## Warm Access Sets
- ja: ウォームアクセスセット
- related: [EIP-2929, Accessed Addresses, Accessed Storage Keys, Gas Costs]
- auto_added: 2026-08-08
- auto_source_topic_id: 29341
- auto_source_url: https://ethereum-magicians.org/t/eip-8374-persist-warm-access-sets-across-reverts/29341
- desc: |
  EIP-2929で導入された概念で、トランザクション実行中にアクセスされたアドレスとストレージキーのセットです。これらのセットに含まれる要素へのアクセスは、ガス料金が安くなる「ウォーム」状態と見なされます。EIP-8374は、コールがリバートしてもウォーム状態が維持されるように変更を提案しています。

## Accessed Addresses
- ja: アクセス済みアドレス
- related: [Warm Access Sets, EIP-2929, Gas Costs]
- auto_added: 2026-08-08
- auto_source_topic_id: 29341
- auto_source_url: https://ethereum-magicians.org/t/eip-8374-persist-warm-access-sets-across-reverts/29341
- desc: |
  EIP-2929で導入された、トランザクション実行中にアクセスされたアドレスのセットです。このセットに含まれるアドレスへのアクセスは、ガス料金が安くなる「ウォーム」状態と見なされます。

## Accessed Storage Keys
- ja: アクセス済みストレージキー
- related: [Warm Access Sets, EIP-2929, Gas Costs]
- auto_added: 2026-08-08
- auto_source_topic_id: 29341
- auto_source_url: https://ethereum-magicians.org/t/eip-8374-persist-warm-access-sets-across-reverts/29341
- desc: |
  EIP-2929で導入された、トランザクション実行中にアクセスされたストレージキーのセットです。このセットに含まれるストレージキーへのアクセスは、ガス料金が安くなる「ウォーム」状態と見なされます。

## Call Frame
- ja: コールフレーム
- related: [EVM, Transaction Execution, Revert]
- auto_added: 2026-08-08
- auto_source_topic_id: 29341
- auto_source_url: https://ethereum-magicians.org/t/eip-8374-persist-warm-access-sets-across-reverts/29341
- desc: |
  EVMにおける関数呼び出しの実行コンテキストです。各コールは独自のコールフレームを持ち、その中でローカル変数、スタック、メモリなどが管理されます。コールがリバートすると、そのコールフレーム内で行われた状態変更は元に戻されます。

## Revert
- ja: リバート
- related: [Call Frame, Transaction Execution, Exception Handling]
- auto_added: 2026-08-08
- auto_source_topic_id: 29341
- auto_source_url: https://ethereum-magicians.org/t/eip-8374-persist-warm-access-sets-across-reverts/29341
- desc: |
  EthereumトランザクションまたはEVMコールが失敗し、その実行によって行われたすべての状態変更が元に戻されるプロセスです。これにより、トランザクションはブロックチェーンの状態に影響を与えずに終了しますが、ガス料金は消費されます。

## Behavioral Record
- ja: 行動記録
- related: [Time-Series Features, Transaction History]
- auto_added: 2026-08-09
- auto_source_topic_id: 25666
- auto_source_url: https://ethresear.ch/t/the-behavioral-record-time-series-as-evidence-and-the-oracle-problem-in-collective-judgment/25666
- desc: |
  スマートコントラクトや参加者のトランザクション履歴など、ブロックチェーン上での行動の時系列データ。特に、詐欺検出や信頼性の評価において、宣言的な情報よりも信頼性が高いとされる。

## Time-Series Features
- ja: 時系列特徴量
- related: [Behavioral Record, Ponzi Scheme Detection]
- auto_added: 2026-08-09
- auto_source_topic_id: 25666
- auto_source_url: https://ethresear.ch/t/the-behavioral-record-time-series-as-evidence-and-the-oracle-problem-in-collective-judgment/25666
- desc: |
  スマートコントラクトのライフサイクル全体にわたる行動を追跡するために抽出される、時間的要素を含むデータ特性。ポンジスキーム検出の精度向上に寄与する。

## Ponzi Scheme Detection
- ja: ポンジスキーム検出
- related: [Behavioral Record, Time-Series Features]
- auto_added: 2026-08-09
- auto_source_topic_id: 25666
- auto_source_url: https://ethresear.ch/t/the-behavioral-record-time-series-as-evidence-and-the-oracle-problem-in-collective-judgment/25666
- desc: |
  イーサリアム上のスマートコントラクトがポンジスキームであるかどうかを識別するプロセス。特に、コード分析だけでなく、トランザクション履歴の時系列パターンを分析する手法が有効とされる。

## Optimality of Structured Silence
- ja: 構造化された沈黙の最適性
- related: [Silent Oracle Strategy, Always-publish strategy, Coherence]
- auto_added: 2026-08-10
- auto_source_topic_id: 25674
- auto_source_url: https://ethresear.ch/t/coordination-collapse-and-the-optimality-of-silence-two-result-that-break-standard-bft-and-oracle-design/25674
- desc: |
  入力シグナルを一時的に操作できる攻撃者に対して、定義可能な不確実性のもとで公開を差し控える戦略が、常に公開する戦略よりも厳密に低い期待損失を達成するという定理。オラクル設計における「常に公開する」という標準的な慣行に反し、堅牢なオラクルシステムの構築に不可欠な概念である。

## Weighted BFT
- ja: 加重ビザンチンフォールトトレランス (Weighted BFT)
- related: [Byzantine Fault Tolerance, DW-BFT Weight, Coordination Collapse]
- auto_added: 2026-08-10
- auto_source_topic_id: 25674
- auto_source_url: https://ethresear.ch/t/coordination-collapse-and-the-optimality-of-silence-two-result-that-break-standard-bft-and-oracle-design/25674
- desc: |
  各バリデーターが異なる投票ウェイトを持つビザンチンフォールトトレランスシステム。通常、ステーク量に基づいてウェイトが割り当てられるが、本稿では行動の多様性も考慮したウェイト付けが提案されており、より現実的なセキュリティモデルを提供する。

## Behavioral vector
- ja: 行動ベクトル
- aliases: [M_j]
- related: [Coordination Collapse, Diversity Weight]
- auto_added: 2026-08-10
- auto_source_topic_id: 25674
- auto_source_url: https://ethresear.ch/t/coordination-collapse-and-the-optimality-of-silence-two-result-that-break-standard-bft-and-oracle-design/25674
- desc: |
  バリデーターの最近の行動（投票パターン、MEV行動、ブロックタイミング、プロポーザーブースト使用状況、オフチェーン通信シグナルなど）を要約した多次元ベクトル。バリデーターの行動特性を定量的に表現し、その独立性や相関性を評価するために用いられる。

## Sybil-decorrelation attack
- ja: シビルデコレーション攻撃
- related: [DW-BFT Weight, Sybil attacks, Diversity Weight]
- auto_added: 2026-08-10
- auto_source_topic_id: 25674
- auto_source_url: https://ethresear.ch/t/coordination-collapse-and-the-optimality-of-silence-two-result-that-break-standard-bft-and-oracle-design/25674
- desc: |
  DW-BFTシステムにおいて、攻撃者が意図的に複数のエンティティに分散し、それぞれがわずかに異なる行動をとることでダイバーシティウェイトを獲得し、その後攻撃時に再結託する可能性のある攻撃手法。DW-BFTの脆弱性として指摘されており、対策が求められる。

## Parametric Token
- ja: パラメトリックトークン
- related: [ERC-20, fungible token]
- auto_added: 2026-08-11
- auto_source_topic_id: 29385
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-parametric-token/29385
- desc: |
  各アカウントが独自のパラメータセットを保持できる、ERC-20互換の新しいトークンタイプ。トークンが転送されると、パラメータは決定論的に更新され、流動性を維持しつつ状態を持つトークンを実現する。

## Non-Zero-Sum Transfer
- ja: 非ゼロサム転送 (Non-Zero-Sum Transfer)
- aliases: [NZS Transfer]
- related: [Parametric Token]
- auto_added: 2026-08-11
- auto_source_topic_id: 29385
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-parametric-token/29385
- desc: |
  Parametric Token標準で導入される、送金元と受取先の金額が一致しない（creditAmount != debitAmount）特殊な転送。適切な残高計算のためにオプションのインターフェース実装が必要となる。

## Liquidity Consolidation
- ja: 流動性統合
- related: [Parametric Token, fragmented liquidity]
- auto_added: 2026-08-11
- auto_source_topic_id: 29385
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-parametric-token/29385
- desc: |
  パラメトリックトークンによって実現される、異なるパラメータを持つトークンが同じ流動性プールで取引されること。これにより、従来のステートフルなトークンで発生していた流動性の断片化を防ぐ。

## Velocity Control
- ja: 流動性速度制御
- related: [Parametric Token]
- auto_added: 2026-08-11
- auto_source_topic_id: 29385
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-parametric-token/29385
- desc: |
  パラメトリックトークンを用いて、トークンの保有期間や年齢に基づいて手数料や報酬を設計し、トークンの回転率（流通速度）を効果的に制御する機能。トークン保有を奨励または抑制するために利用できる。

## eMBER
- ja: eMBER (ePBS実行報酬強制焼却)
- aliases: [ePBS Mandatory Burn of Execution Rewards]
- related: [ePBS, Burn, Execution Rewards]
- auto_added: 2026-08-12
- auto_source_topic_id: 29380
- auto_source_url: https://ethereum-magicians.org/t/eip-8375-ember-epbs-mandatory-burn-of-execution-rewards/29380
- desc: |
  EIP-8375で提案されている、ePBS環境下での実行報酬の強制焼却メカニズム。プロトコルレベルで実行報酬を焼却することで、MEVの分配とプロトコルの健全性を改善することを目指します。

## eth_simulateV1
- ja: eth_simulateV1 (RPCメソッド)
- related: [RPC, Execution API]
- auto_added: 2026-08-12
- auto_source_topic_id: 29377
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-32-august-10-2026/29377
- desc: |
  Ethereumの実行層APIにおけるRPCメソッドの一つで、トランザクションの実行をシミュレートするために使用されます。これにより、実際のオンチェーン実行前にトランザクションの結果やガス消費量を予測できます。

## EIP-1898
- ja: EIP-1898 (ブロック識別子)
- related: [EIP, BlockNumberOrTagOrHash]
- auto_added: 2026-08-12
- auto_source_topic_id: 29377
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-32-august-10-2026/29377
- desc: |
  Ethereum Improvement Proposalの一つで、RPCメソッドにおいてブロックを識別するための標準的な方法を定義しています。ブロック番号、タグ（"latest"など）、またはハッシュ値を用いてブロックを指定することを可能にします。

## BlockNumberOrTagOrHash
- ja: BlockNumberOrTagOrHash (ブロック識別子型)
- related: [EIP-1898, RPC]
- auto_added: 2026-08-12
- auto_source_topic_id: 29377
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-32-august-10-2026/29377
- desc: |
  EthereumのRPCメソッドでブロックを指定する際に用いられるデータ型です。ブロック番号、特定のタグ（例: "latest", "earliest", "pending"）、またはブロックハッシュのいずれかを使用してブロックを識別できます。

## EIP-8037
- ja: EIP-8037 (二次元ガス)
- related: [EIP, two-dimensional gas]
- auto_added: 2026-08-12
- auto_source_topic_id: 29377
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-32-august-10-2026/29377
- desc: |
  Ethereum Improvement Proposalの一つで、トランザクションのガス消費量を二次元的に扱う概念を導入します。これにより、実行ガスとデータガスなど、異なるリソースに対する料金体系をより柔軟に設計できるようになります。

## Transaction Validation
- ja: トランザクション検証
- aliases: [tx validation]
- related: [Mempool, Block Building]
- auto_added: 2026-08-12
- auto_source_topic_id: 29377
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-32-august-10-2026/29377
- desc: |
  ブロックチェーンネットワークにおいて、受信したトランザクションがプロトコルのルール（署名の有効性、残高、nonceなど）に準拠しているかを確認するプロセスです。これにより、不正なトランザクションがブロックに含まれることを防ぎます。

## Operator Family
- ja: オペレーターファミリー
- related: [Native Ethereum Delegation]
- auto_added: 2026-08-13
- auto_source_topic_id: 25699
- auto_source_url: https://ethresear.ch/t/idea-native-ethereum-delegation-ned-operator-families-and-concentration-reserve/25699
- desc: |
  Native Ethereum Delegation (NED) における経済的単位。単一のバリデーターキーではなく、永続的な暗号学的アイデンティティとして機能し、複数のバリデーターを運用できる。

## Quadratic Concentration Reserve
- ja: 二次集中化準備金
- related: [Native Ethereum Delegation, Operator Family, Sterile Operator Capital]
- auto_added: 2026-08-13
- auto_source_topic_id: 25699
- auto_source_url: https://ethresear.ch/t/idea-native-ethereum-delegation-ned-operator-families-and-concentration-reserve/25699
- desc: |
  オペレーターファミリーが管理する委任されたETHの量に応じて、二次関数的に増加する非生産的な資本要件。オペレーターの集中度が高まるにつれて、追加の資本コストを課すことで集中化を抑制する。

## Source-attributed Runoff
- ja: ソース帰属型ランオフ
- related: [Quadratic Concentration Reserve, Native Ethereum Delegation]
- auto_added: 2026-08-13
- auto_source_topic_id: 25699
- auto_source_url: https://ethresear.ch/t/idea-native-ethereum-delegation-ned-operator-families-and-concentration-reserve/25699
- desc: |
  委任されたETHの再委任（redelegation）によって二次集中化準備金が減少する場合、その減少分を元のオペレーターファミリーのランオフ残高に加算する仕組み。資本の即時解放を防ぎ、シビル攻撃による集中化コストの回避を困難にする。

## Sybil Boundary
- ja: シビル境界
- related: [Sybil Attack]
- auto_added: 2026-08-13
- auto_source_topic_id: 25699
- auto_source_url: https://ethresear.ch/t/idea-native-ethereum-delegation-ned-operator-families-and-concentration-reserve/25699
- desc: |
  分散型システムにおいて、信頼できる認証局なしに複数の偽のアイデンティティ（シビル）を区別することが根本的に不可能であるという限界。Native Ethereum Delegation (NED) のようなプロトコル設計における基本的な制約として認識される。

## Resource Vector
- ja: リソースベクトル
- related: [Multidimensional Fee Market, Execution Gas, State Gas, Data Resource]
- auto_added: 2026-08-13
- auto_source_topic_id: 25696
- auto_source_url: https://ethresear.ch/t/designs-for-evm-gas-accounting-in-eip-7999/25696
- desc: |
  EVMの多次元料金市場において、実行ガス、ステートガス、データガスなど複数のリソースの予算や消費量をまとめて表現する概念です。新しいEVM設計では、このベクトルを直接操作することが提案されています。

## Strict-Cap Call Opcode
- ja: 厳格な上限付きコールオペコード
- related: [Universal Overflow, CALL(g), Callee-Cap Compatibility]
- auto_added: 2026-08-13
- auto_source_topic_id: 25696
- auto_source_url: https://ethresear.ch/t/designs-for-evm-gas-accounting-in-eip-7999/25696
- desc: |
  Universal overflowの設計パラダイムで提案されている、サブコールが消費できるリソース量を厳密に制限するための新しいEVMオペコードです。呼び出し元が、呼び出し先の実行、ステート、データ容量を個別に正確に制限することを可能にします。

## Conservative Funding Check
- ja: 保守的な資金調達チェック
- related: [Aggregate EVM Gas, Funding Efficiency, Base Fee]
- auto_added: 2026-08-13
- auto_source_topic_id: 25696
- auto_source_url: https://ethresear.ch/t/designs-for-evm-gas-accounting-in-eip-7999/25696
- desc: |
  多次元料金市場の設計において、トランザクションが消費する可能性のあるすべてのリソースに対して、最も高いベースフィーで資金を確保する必要がある事前チェックです。これにより、実際の消費量よりも多くのETHを一時的にロックする必要が生じ、資金効率が低下する可能性があります。

## Funding Efficiency
- ja: 資金効率
- related: [Conservative Funding Check, Multidimensional Fee Market]
- auto_added: 2026-08-13
- auto_source_topic_id: 25696
- auto_source_url: https://ethresear.ch/t/designs-for-evm-gas-accounting-in-eip-7999/25696
- desc: |
  トランザクションを実行するために必要なETHの事前ロック量と、実際に消費されるリソースのコストとの比率を示す指標です。多次元料金市場の設計において、ユーザーの資金調達負担を軽減するための重要な評価軸となります。

## Callee-Cap Compatibility
- ja: 被呼び出し元制限の互換性
- related: [CALL(g), Universal Overflow, Strict-Cap Call Opcode]
- auto_added: 2026-08-13
- auto_source_topic_id: 25696
- auto_source_url: https://ethresear.ch/t/designs-for-evm-gas-accounting-in-eip-7999/25696
- desc: |
  呼び出し元がサブコール（被呼び出し元）の実行を制限する機能が、新しいガス会計設計においてどの程度維持されるかを示す指標です。特に、レガシーなCALL(g)オペコードが持つサンドボックス化やリソース制限の機能が、多次元ガス市場でどのように扱われるかが重要となります。

## Liquidator
- ja: リクイデーター
- related: [liquidation, over-collateralization]
- auto_added: 2026-08-13
- auto_source_topic_id: 25692
- auto_source_url: https://ethresear.ch/t/the-illusion-of-over-collateralization-why-static-c-ratios-fail-in-t-0-macro-panics-and-a-proposed-on-chain-solution/25692
- desc: |
  DeFiプロトコルにおいて、担保価値が特定の閾値を下回った際に、担保を清算して債務を返済する役割を担うエンティティ。通常、自動化されたボットによって実行される。

## UUPS Proxy
- ja: UUPSプロキシ
- aliases: [UUPS]
- related: [proxy upgradeable system, smart contract upgrade]
- auto_added: 2026-08-13
- auto_source_topic_id: 25692
- auto_source_url: https://ethresear.ch/t/the-illusion-of-over-collateralization-why-static-c-ratios-fail-in-t-0-macro-panics-and-a-proposed-on-chain-solution/25692
- desc: |
  アップグレード可能なスマートコントラクトの設計パターンの一つ。実装ロジックを別のコントラクトに委譲し、そのロジックコントラクトのアドレスをアップグレードすることで機能更新を可能にする。プロキシコントラクト自体は変更されず、ロジックコントラクトのみが更新される。

## Maturity Settlement Queue
- ja: 満期決済キュー
- aliases: [T+n Maturity Settlement Queue]
- related: [T+0 settlement, liquidity crisis, bank run]
- auto_added: 2026-08-13
- auto_source_topic_id: 25692
- auto_source_url: https://ethresear.ch/t/the-illusion-of-over-collateralization-why-static-c-ratios-fail-in-t-0-macro-panics-and-a-proposed-on-chain-solution/25692
- desc: |
  金融システムにおいて、特定の条件下で即時決済（T+0）を停止し、引き出し要求を一定期間後に処理するキュー。流動性危機時に資産の投げ売りを防ぎ、秩序ある清算を可能にするためのメカニズム。

## Dynamic Step-Function Penalty Curve
- ja: 動的ステップ関数ペナルティカーブ
- related: [bank run, mechanism design, swing pricing]
- auto_added: 2026-08-13
- auto_source_topic_id: 25692
- auto_source_url: https://ethresear.ch/t/the-illusion-of-over-collateralization-why-static-c-ratios-fail-in-t-0-macro-panics-and-a-proposed-on-chain-solution/25692
- desc: |
  プロトコルの流動性枯渇速度などの動的な条件に基づいて、引き出し手数料やペナルティを段階的に増加させるメカニズム。銀行取り付け騒ぎのような状況で、先着者利益を排除し、引き出しを抑制することを目的とする。

## Absolute Junior Subordination
- ja: 絶対劣後（Absolute Junior Subordination）
- related: [junior tranche, senior obligations, subordination ratio]
- auto_added: 2026-08-13
- auto_source_topic_id: 25692
- auto_source_url: https://ethresear.ch/t/the-illusion-of-over-collateralization-why-static-c-ratios-fail-in-t-0-macro-panics-and-a-proposed-on-chain-solution/25692
- desc: |
  資本構造において、劣後トランシェ（ジュニア）が優先トランシェ（シニア）の債務が完全に履行されるまで、いかなる引き出しも許可されない厳格なルール。シニア債務のフロントランニングを防ぎ、システム全体の安定性を確保するために用いられる。

## GKR
- ja: GKR (Grand Product Argument)
- aliases: [Grand Product Argument]
- related: [Sumcheck protocol, ZKP]
- auto_added: 2026-08-13
- auto_source_topic_id: 25691
- auto_source_url: https://ethresear.ch/t/ragged-multi-instance-gkr-for-poseidon2b-one-walk-unequal-regions-no-max-width-padding/25691
- desc: |
  複数の多項式の積の和を効率的に検証するためのゼロ知識証明プロトコル。特に、大規模な算術回路の検証コストを削減するために利用される。

## Poseidon2b
- ja: Poseidon2b
- related: [Poseidon hash, ハッシュ関数, ZKP]
- auto_added: 2026-08-13
- auto_source_topic_id: 25691
- auto_source_url: https://ethresear.ch/t/ragged-multi-instance-gkr-for-poseidon2b-one-walk-unequal-regions-no-max-width-padding/25691
- desc: |
  ZKPフレンドリーなハッシュ関数であるPoseidonの特定のバージョン。Ethereumの検証プロセスにおいて、特にポスト量子検証やGPUアクセラレーションの文脈でハッシュ計算の効率化に用いられる。

## Ragged embedding
- ja: ラギッド埋め込み
- related: [GKR, Max-width padding]
- auto_added: 2026-08-13
- auto_source_topic_id: 25691
- auto_source_url: https://ethresear.ch/t/ragged-multi-instance-gkr-for-poseidon2b-one-walk-unequal-regions-no-max-width-padding/25691
- desc: |
  GKRプロトコルにおいて、異なる論理幅（インスタンス数）を持つ複数の領域を効率的にバッチ処理するための手法。最大幅のパディングを物理的に行わずに、単一のGKRウォークで検証を可能にする。

## Boolean width
- ja: ブーリアン幅
- aliases: [w_a]
- related: [GKR, 算術回路]
- auto_added: 2026-08-13
- auto_source_topic_id: 25691
- auto_source_url: https://ethresear.ch/t/ragged-multi-instance-gkr-for-poseidon2b-one-walk-unequal-regions-no-max-width-padding/25691
- desc: |
  GKRプロトコルにおける特定の計算領域やインスタンスセットのサイズを示す指標。領域を表現するために必要なブーリアン変数の数を指す。

## Sumcheck degree
- ja: Sumcheck次数
- related: [Sumcheck protocol, GKR]
- auto_added: 2026-08-13
- auto_source_topic_id: 25691
- auto_source_url: https://ethresear.ch/t/ragged-multi-instance-gkr-for-poseidon2b-one-walk-unequal-regions-no-max-width-padding/25691
- desc: |
  Sumcheckプロトコルにおいて、検証対象となる多項式の最大次数。この次数はプロトコルの計算複雑性に影響を与える重要なパラメータである。

## CL-driven EL synchronisation
- ja: CL主導型EL同期
- aliases: [CL-driven EL sync]
- related: [Top-up Sync, Consensus Layer, Execution Layer]
- auto_added: 2026-08-13
- auto_source_topic_id: 29405
- auto_source_url: https://ethereum-magicians.org/t/eip-0000-top-up-sync/29405
- desc: |
  Ethereumのコンセンサス層（CL）が実行層（EL）の同期を主導するプロセス。Top-up Syncの文脈で、この同期の具体的な方法を指す。

## execution client head
- ja: 実行クライアントヘッド
- aliases: [EL client head]
- related: [Execution Layer, block header, state root, Top-up Sync]
- auto_added: 2026-08-13
- auto_source_topic_id: 29405
- auto_source_url: https://ethereum-magicians.org/t/eip-0000-top-up-sync/29405
- desc: |
  Ethereumの実行クライアントが認識している最新のブロックまたは状態。同期プロセスにおいて、クライアントがどの時点までデータを処理したかを示す。

## missing state
- ja: 不足状態
- related: [state, state root, execution client head, missing history, Top-up Sync]
- auto_added: 2026-08-13
- auto_source_topic_id: 29405
- auto_source_url: https://ethereum-magicians.org/t/eip-0000-top-up-sync/29405
- desc: |
  実行クライアントが同期中に必要とするが、まだ持っていないブロックチェーンの状態データ。ブロックの履歴とは区別され、Top-up Syncの主要な課題の一つ。

## missing history
- ja: 不足履歴
- related: [block, execution client head, missing state, Top-up Sync]
- auto_added: 2026-08-13
- auto_source_topic_id: 29405
- auto_source_url: https://ethereum-magicians.org/t/eip-0000-top-up-sync/29405
- desc: |
  実行クライアントが同期中に必要とするが、まだ持っていないブロックチェーンのブロック履歴。状態データとは区別され、Top-up Syncの主要な課題の一つ。

## Waggle protocol
- ja: ワグルプロトコル (Waggle protocol)
- related: [P2P networking, Client]
- auto_added: 2026-08-13
- auto_source_topic_id: 29404
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-6-august-12-2026/29404
- desc: |
  EthereumのP2Pネットワーキングに関する議論で言及された特定のプロトコル。クライアント間のデータ交換や通信を効率化するために提案されている可能性があります。

## Protocol Maturity and Ossification Framework
- ja: プロトコル成熟度と骨化フレームワーク
- related: [Protocol Maturity, Protocol Ossification, Protocol-Property Finality]
- auto_added: 2026-08-13
- auto_source_topic_id: 29376
- auto_source_url: https://ethereum-magicians.org/t/idea-meta-eip-protocol-maturity-and-ossification-framework/29376
- desc: |
  Ethereumプロトコルの各要素が、活発な開発段階から成熟し、最終的に変更されない「骨化」状態へと移行するための、提案されたメタEIPフレームワーク。プロトコルの安定性と信頼性を高めることを目的とする。

## Protocol-Property Finality
- ja: プロトコルプロパティのファイナリティ
- related: [Document Finality, Protocol Maturity, Protocol Ossification]
- auto_added: 2026-08-13
- auto_source_topic_id: 29376
- auto_source_url: https://ethereum-magicians.org/t/idea-meta-eip-protocol-maturity-and-ossification-framework/29376
- desc: |
  Ethereumプロトコルの特定のプロパティが、将来にわたって変更されないという明確な意図と合意が確立された状態を指す。EIP文書の最終状態（Document Finality）とは異なり、プロトコル自体の安定性へのコミットメントを示す。

## Protocol Maturity
- ja: プロトコル成熟度
- related: [Protocol Ossification, Protocol Maturity and Ossification Framework]
- auto_added: 2026-08-13
- auto_source_topic_id: 29376
- auto_source_url: https://ethereum-magicians.org/t/idea-meta-eip-protocol-maturity-and-ossification-framework/29376
- desc: |
  Ethereumプロトコルの特定のプロパティが、活発な開発段階を終え、安定しており、将来のユーザーが信頼できる状態になったことを指す。変更の必要性が低くなり、収束と長期的な安定性が重視される段階。

## Ossification Candidate
- ja: 骨化候補
- related: [Protocol Ossification, Protocol Maturity and Ossification Framework, Ossified (status)]
- auto_added: 2026-08-13
- auto_source_topic_id: 29376
- auto_source_url: https://ethereum-magicians.org/t/idea-meta-eip-protocol-maturity-and-ossification-framework/29376
- desc: |
  Ethereumプロトコルの特定のプロパティが、十分に成熟したと見なされ、変更に対する正当化の負担が大幅に高まる段階。コミュニティがそのプロパティをEthereumの永続的な社会契約の一部とする準備ができているか議論する。

## Ossified (status)
- ja: 骨化済み（ステータス）
- related: [Protocol Ossification, Ossification Candidate, Protocol Maturity and Ossification Framework]
- auto_added: 2026-08-13
- auto_source_topic_id: 29376
- auto_source_url: https://ethereum-magicians.org/t/idea-meta-eip-protocol-maturity-and-ossification-framework/29376
- desc: |
  Ethereumプロトコルの特定のプロパティが、通常のプロトコル設計空間の一部ではなくなったという明確な社会的合意に達した状態。将来のプロトコルアップグレードで変更すべきではないという規範的なコミットメントとなる。

## attenuated re-delegation
- ja: 減衰再委譲
- related: [mandate inheritance, autonomous agent, delegation]
- auto_added: 2026-08-14
- auto_source_topic_id: 29421
- auto_source_url: https://ethereum-magicians.org/t/a-map-of-the-agent-mandate-ercs-what-each-one-actually-does/29421
- desc: |
  親エージェントによって既に制約が課せられた状態で子エージェントが生成され、その制約が剥奪不可能であるような再委譲の概念です。Ethereumエコシステムにおける自律エージェントの権限管理において、未解決の課題の一つとされています。

## mandate inheritance
- ja: 委任の継承
- related: [attenuated re-delegation, autonomous agent, delegation]
- auto_added: 2026-08-14
- auto_source_topic_id: 29421
- auto_source_url: https://ethereum-magicians.org/t/a-map-of-the-agent-mandate-ercs-what-each-one-actually-does/29421
- desc: |
  親エージェントから子エージェントへ、その権限や制約が引き継がれるメカニズムです。特に、子エージェントが親の制約をそのまま、あるいはさらに減衰された形で継承するシナリオがEthereumリサーチで議論されています。

## intent/solver layer
- ja: インテント/ソルバー層
- related: [intent layer, MEV]
- auto_added: 2026-08-14
- auto_source_topic_id: 29421
- auto_source_url: https://ethereum-magicians.org/t/a-map-of-the-agent-mandate-ercs-what-each-one-actually-does/29421
- desc: |
  ユーザーの意図（インテント）を表現し、それを最適な方法で実行する（ソルバー）ための抽象化レイヤーです。Ethereumエコシステムにおいて、より高度な自動化とユーザー体験の向上を目指す文脈で提案されています。

## token-based role access control
- ja: トークンベースのロールアクセス制御
- related: [access control, ERC-721, ERC-20]
- auto_added: 2026-08-14
- auto_source_topic_id: 29421
- auto_source_url: https://ethereum-magicians.org/t/a-map-of-the-agent-mandate-ercs-what-each-one-actually-does/29421
- desc: |
  特定のトークンを所有しているかどうかに基づいて、ユーザーやエージェントに特定のロール（役割）とそれに対応するアクセス権限を付与するメカニズムです。スマートコントラクトや分散型アプリケーションにおける権限管理に利用されます。

## Regulated Agent Mandate
- ja: 規制されたエージェントの委任 (ERC-8226)
- aliases: [ERC-8226]
- related: [autonomous agent, delegation, compliance]
- auto_added: 2026-08-14
- auto_source_topic_id: 29421
- auto_source_url: https://ethereum-magicians.org/t/a-map-of-the-agent-mandate-ercs-what-each-one-actually-does/29421
- desc: |
  プリンシパルがエージェントに対して、スコープ、上限、時間制限を設けた委任を行うための標準です。規制されたトークンの既存の事前転送フック内でチェックされ、トランザクションごとおよび累積の上限、凍結、コンプライアンスプロバイダーの機能を含む概念です。

## BAL data
- ja: BALデータ (Bytecode Access Listデータ)
- related: [Bytecode Access List, EIP-7928, EIP-7999]
- auto_added: 2026-08-15
- auto_source_topic_id: 29427
- auto_source_url: https://ethereum-magicians.org/t/preserving-censorship-resistance-for-bal-data-in-eip-7999/29427
- desc: |
  EIP-7928で導入された、トランザクション実行中にアクセスまたはデプロイされたバイトコードを記録するデータ。EIP-7999では、このデータもデータリソースの一部として扱われる。

## data gas
- ja: データガス
- related: [EIP-7999, execution gas, calldata]
- auto_added: 2026-08-15
- auto_source_topic_id: 29427
- auto_source_url: https://ethereum-magicians.org/t/preserving-censorship-resistance-for-bal-data-in-eip-7999/29427
- desc: |
  EIP-7999で提案されている、トランザクションのデータリソース消費に対して課されるガス。EVMの実行ガスとは分離して扱われ、データ可用性の確保を目的とする。

## runtime code
- ja: ランタイムコード
- related: [initcode, smart contract, EVM]
- auto_added: 2026-08-15
- auto_source_topic_id: 29427
- auto_source_url: https://ethereum-magicians.org/t/preserving-censorship-resistance-for-bal-data-in-eip-7999/29427
- desc: |
  スマートコントラクトがブロックチェーンにデプロイされた後に実行される実際のバイトコード。コントラクトの初期化コード（initcode）によって生成される。

## initcode
- ja: 初期化コード
- related: [runtime code, smart contract, CREATE opcode]
- auto_added: 2026-08-15
- auto_source_topic_id: 29427
- auto_source_url: https://ethereum-magicians.org/t/preserving-censorship-resistance-for-bal-data-in-eip-7999/29427
- desc: |
  スマートコントラクトのデプロイ時に一度だけ実行され、コントラクトのランタイムコードをブロックチェーンに書き込むためのバイトコード。

## cold storage reads
- ja: コールドストレージ読み取り
- related: [SLOAD, gas schedule, state access]
- auto_added: 2026-08-15
- auto_source_topic_id: 29427
- auto_source_url: https://ethereum-magicians.org/t/preserving-censorship-resistance-for-bal-data-in-eip-7999/29427
- desc: |
  EVM実行中に、現在のトランザクションでまだアクセスされていないストレージスロットからデータを読み取る操作。通常、ウォームストレージ読み取りよりも高いガス料金が課される。

## DMQ framework
- ja: DMQフレームワーク
- aliases: [DMQ]
- related: [On-Chain Penalty Enforcement, Panic State, MEV Attack Vectors]
- auto_added: 2026-08-16
- auto_source_topic_id: 25725
- auto_source_url: https://ethresear.ch/t/dmq-framework-on-chain-penalty-execution-mev-attack-vectors/25725
- desc: |
  オンチェーンでのペナルティ実行とMEV攻撃ベクトルに対処するために提案されたフレームワーク。パニック状態において、二次市場の流動性に依存せず、プログラムによって従属関係を強制することを目的としている。

## On-Chain Penalty Enforcement
- ja: オンチェーンペナルティ執行
- aliases: [Penalty Execution]
- related: [DMQ framework, Panic State, Subordination, Haircut]
- auto_added: 2026-08-16
- auto_source_topic_id: 25725
- auto_source_url: https://ethresear.ch/t/dmq-framework-on-chain-penalty-execution-mev-attack-vectors/25725
- desc: |
  ブロックチェーン上で、特定の条件（例：パニック状態）がトリガーされた際に、スマートコントラクトによって自動的かつプログラム的にペナルティを適用・執行すること。二次市場の流動性に依存せず、強制的な従属関係を確立する。

## Panic State
- ja: パニック状態
- related: [DMQ framework, On-Chain Penalty Enforcement, Subordination]
- auto_added: 2026-08-16
- auto_source_topic_id: 25725
- auto_source_url: https://ethresear.ch/t/dmq-framework-on-chain-penalty-execution-mev-attack-vectors/25725
- desc: |
  DMQフレームワークにおいて、特定の条件（例：準備金の枯渇速度）が閾値を超えた際にシステムが移行する状態。この状態では、二次市場の流動性に依存しないプログラム的なペナルティ執行がトリガーされる。

## Subordination
- ja: 従属（関係）
- related: [On-Chain Penalty Enforcement, Panic State, Haircut]
- auto_added: 2026-08-16
- auto_source_topic_id: 25725
- auto_source_url: https://ethresear.ch/t/dmq-framework-on-chain-penalty-execution-mev-attack-vectors/25725
- desc: |
  DMQフレームワークにおいて、特定の条件下で、ある資産や請求権が他のものに対して優先順位が低く設定され、強制的に価値が減じられる状態。二次市場の流動性に依存せず、プログラムによってこの従属関係が執行される。

## Flash-loan manipulation
- ja: フラッシュローン操作
- aliases: [Flash loan manipulation]
- related: [Flash loan, Oracle, TWAP]
- auto_added: 2026-08-16
- auto_source_topic_id: 25725
- auto_source_url: https://ethresear.ch/t/dmq-framework-on-chain-penalty-execution-mev-attack-vectors/25725
- desc: |
  ブロックチェーン上で、担保なしで瞬時に借り入れと返済を行うフラッシュローンを利用して、市場価格やオラクルデータを一時的に操作する攻撃手法。特にTWAPなどの時間加重平均価格に依存するシステムが脆弱となる可能性がある。

## proof-native protocol
- ja: プルーフネイティブプロトコル
- related: [recursive validity, recursive proof, zero-knowledge proof]
- auto_added: 2026-08-17
- auto_source_topic_id: 25730
- auto_source_url: https://ethresear.ch/t/ethereum-lessons-from-a-live-end-to-end-pq-proof-native-protocol/25730
- desc: |
  ブロックチェーンのアーキテクチャにおいて、トランザクションの実行ではなく、ゼロ知識証明などの暗号学的証明がシステムの中心的な検証メカニズムとなるプロトコル。これにより、ノードはトランザクションを再実行することなく状態の有効性を検証できる。

## recursive validity
- ja: 再帰的有効性
- related: [recursive proof, state-validity verification, zero-knowledge proof]
- auto_added: 2026-08-17
- auto_source_topic_id: 25730
- auto_source_url: https://ethresear.ch/t/ethereum-lessons-from-a-live-end-to-end-pq-proof-native-protocol/25730
- desc: |
  ブロックチェーンの状態が、ジェネシスブロックからの全履歴にわたって再帰的に証明されていること。これにより、新しいノードは全履歴を再実行することなく、現在の状態の有効性を効率的に検証できる。

## recursive proof
- ja: 再帰的証明
- related: [zero-knowledge proof, proof aggregation, recursive validity]
- auto_added: 2026-08-17
- auto_source_topic_id: 25730
- auto_source_url: https://ethresear.ch/t/ethereum-lessons-from-a-live-end-to-end-pq-proof-native-protocol/25730
- desc: |
  別の証明の有効性を検証する証明。これにより、複数の証明を単一の証明に集約したり、ブロックチェーンの全履歴の有効性を効率的に検証したりすることが可能になる。

## Permanent compact headers
- ja: 永続的コンパクトヘッダー
- related: [block header, state expiry, light client]
- auto_added: 2026-08-17
- auto_source_topic_id: 25730
- auto_source_url: https://ethresear.ch/t/ethereum-lessons-from-a-live-end-to-end-pq-proof-native-protocol/25730
- desc: |
  ブロックの完全なボディをプルーニングした後も、トランザクションの包含を検証するために永続的に保持されるコンパクトなヘッダー。これにより、ノードはストレージ要件を削減しつつ、過去のトランザクションの存在を独立して検証できる。

## trace geometry
- ja: トレースジオメトリ
- related: [arithmetic circuit, computation trace, zero-knowledge proof]
- auto_added: 2026-08-17
- auto_source_topic_id: 25730
- auto_source_url: https://ethresear.ch/t/ethereum-lessons-from-a-live-end-to-end-pq-proof-native-protocol/25730
- desc: |
  ゼロ知識証明システムにおける計算トレースの構造や形状。証明のサイズ、生成時間、検証時間など、証明システムの効率とパフォーマンスに大きく影響する。

## CL Block Retention Window
- ja: CLブロック保持期間
- related: [Consensus Layer, Block]
- auto_added: 2026-08-18
- auto_source_topic_id: 29449
- auto_source_url: https://ethereum-magicians.org/t/reduce-cl-block-retention-window/29449
- desc: |
  Ethereumのコンセンサスレイヤーにおいて、ノードがブロックを保持する期間を指します。この期間を調整することは、ノードのストレージ要件やネットワークの効率性に影響を与えます。

## Enshrinement
- ja: プロトコルへの組み込み (Enshrinement)
- auto_added: 2026-08-18
- auto_source_topic_id: 29448
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-9-august-19-2026/29448
- desc: |
  特定の機能やメカニズムを、スマートコントラクトやレイヤー2ソリューションとしてではなく、Ethereumプロトコル自体に直接組み込むことを指します。これにより、その機能はプロトコルのセキュリティと信頼性を享受できます。

## Validator Whitelist
- ja: バリデータホワイトリスト
- related: [Validator]
- auto_added: 2026-08-18
- auto_source_topic_id: 29448
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-9-august-19-2026/29448
- desc: |
  特定の基準を満たす、または特定の承認プロセスを経たバリデータのみが参加を許可されるリストです。これは、プロトコルのセキュリティや特定の要件を強制するために使用されることがあります。

## Withholding
- ja: 意図的なブロック非公開（Withholding）
- related: [Censorship Resistance, MEV]
- auto_added: 2026-08-18
- auto_source_topic_id: 29448
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-9-august-19-2026/29448
- desc: |
  バリデータが、生成した有効なブロックやアッテステーションをネットワークに公開しない、または遅延させる悪意のある行為を指します。これは、検閲やMEV抽出戦略の一環として行われることがあります。

## Key Selling
- ja: キー売却
- related: [Validator]
- auto_added: 2026-08-18
- auto_source_topic_id: 29448
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-9-august-19-2026/29448
- desc: |
  バリデータが自身の秘密鍵を第三者に売却する行為を指します。これにより、鍵を購入した悪意のあるアクターが、元のバリデータになりすましてプロトコルに損害を与える可能性があります。

## Trusted Set
- ja: 信頼された集合 (Trusted Set)
- related: [Encrypted Mempool]
- auto_added: 2026-08-18
- auto_source_topic_id: 29448
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-9-august-19-2026/29448
- desc: |
  特定のプロトコル機能やセキュリティメカニズムにおいて、信頼できると見なされるエンティティ（例：特定のバリデータ、署名者）のグループを指します。これらのエンティティは、特定の操作を実行する権限や責任を持ちます。

## Runtime BAL
- ja: ランタイムBAL (Runtime BAL)
- related: [BAL, EIP-8279, Data Gas]
- auto_added: 2026-08-19
- auto_source_topic_id: 25747
- auto_source_url: https://ethresear.ch/t/data-metering-bal-decomposition-and-bundle-pricing-under-eip-7999/25747
- desc: |
  EIP-8279で定義される、トランザクション実行中に発生するアカウントやストレージへのアクセスによって動的に生成されるバイト数。これはデータガスとして課金され、ブロックレベルのアクセスリストの一部を構成する。

## Data Base Fee
- ja: データベースフィー (Data Base Fee)
- related: [Base Fee, EIP-7999, Execution Base Fee, State Base Fee, Multidimensional Fee Market]
- auto_added: 2026-08-19
- auto_source_topic_id: 25747
- auto_source_url: https://ethresear.ch/t/data-metering-bal-decomposition-and-bundle-pricing-under-eip-7999/25747
- desc: |
  EIP-7999で導入される、データリソース次元に特化したベースフィー。これは、トランザクションの静的データやランタイムBALのコストを決定し、データ需要を調整する。

## Static-Data Component
- ja: 静的データコンポーネント (Static-Data Component)
- related: [Calldata, Access List, Authorization Tuple, Blob-Versioned Hash, Data Gas]
- auto_added: 2026-08-19
- auto_source_topic_id: 25747
- auto_source_url: https://ethresear.ch/t/data-metering-bal-decomposition-and-bundle-pricing-under-eip-7999/25747
- desc: |
  EIP-7999において、トランザクションの静的コンテンツ（calldata、アクセスリスト、承認タプル、ブロブバージョンハッシュなど）に割り当てられるデータガスの一部。これはランタイムBALとは異なり、独立した需要曲線を持つ。

## BAL-Inclusive Parent Prices
- ja: BAL込みの親価格 (BAL-Inclusive Parent Prices)
- aliases: [BAL-inclusive execution price, BAL-inclusive state price]
- related: [Runtime BAL, Data Base Fee, Execution Base Fee, State Base Fee, Bundle Pricing]
- auto_added: 2026-08-19
- auto_source_topic_id: 25747
- auto_source_url: https://ethresear.ch/t/data-metering-bal-decomposition-and-bundle-pricing-under-eip-7999/25747
- desc: |
  EIP-7999の文脈で、実行活動やステート作成活動のコストに、それらが機械的に生成するランタイムBALのデータガス料金を含めた価格。ユーザーがトランザクションを行うかどうかの意思決定に影響する。

## Bundle Pricing
- ja: バンドル価格設定 (Bundle Pricing)
- related: [BAL-Inclusive Parent Prices, EIP-7999, Data Base Fee]
- auto_added: 2026-08-19
- auto_source_topic_id: 25747
- auto_source_url: https://ethresear.ch/t/data-metering-bal-decomposition-and-bundle-pricing-under-eip-7999/25747
- desc: |
  EIP-7999において、ランタイムBALのデータガス料金が、それを生成する親となる実行活動やステート作成活動の価格に組み込まれるメカニズム。これにより、データフィーの上昇が親活動の需要を抑制する。

## Reed–Solomon codes
- ja: リード・ソロモン符号
- related: [Erasure code, Data availability sampling]
- auto_added: 2026-08-19
- auto_source_topic_id: 25746
- auto_source_url: https://ethresear.ch/t/formally-verified-security-for-pq-das-leanda/25746
- desc: |
  データ可用性サンプリング (DAS) などで用いられる誤り訂正符号の一種です。元のデータを複数の断片に符号化し、一部の断片が失われても元のデータを復元できるようにします。

## Vector commitment
- ja: ベクトルコミットメント
- related: [Commitment scheme, Merkle tree, KZG commitment]
- auto_added: 2026-08-19
- auto_source_topic_id: 25746
- auto_source_url: https://ethresear.ch/t/formally-verified-security-for-pq-das-leanda/25746
- desc: |
  複数の要素からなるベクトル全体に対してコミットし、後からそのベクトルの特定の位置の要素とその開示を効率的に検証できる暗号プリミティブです。データ可用性サンプリングやZKロールアップなどで利用されます。

## Erasure code commitment scheme
- ja: 消去符号コミットメントスキーム
- related: [Erasure code, Vector commitment, Data availability sampling]
- auto_added: 2026-08-19
- auto_source_topic_id: 25746
- auto_source_url: https://ethresear.ch/t/formally-verified-security-for-pq-das-leanda/25746
- desc: |
  消去符号とコミットメントスキームを組み合わせたもので、符号化されたデータ全体にコミットし、そのデータが特定の消去符号のメンバーシップを満たしていることを証明できるスキームです。データ可用性サンプリングのセキュリティ基盤となります。

## Position-binding
- ja: 位置拘束性
- related: [Vector commitment, Commitment scheme, Code-binding]
- auto_added: 2026-08-19
- auto_source_topic_id: 25746
- auto_source_url: https://ethresear.ch/t/formally-verified-security-for-pq-das-leanda/25746
- desc: |
  ベクトルコミットメントのセキュリティ特性の一つです。コミットメントが与えられた場合、そのコミットメントが異なる位置に異なる値をコミットしていると主張することが計算量的に困難であることを保証します。

## Code-binding
- ja: コード拘束性
- related: [Erasure code commitment scheme, Position-binding, Erasure code]
- auto_added: 2026-08-19
- auto_source_topic_id: 25746
- auto_source_url: https://ethresear.ch/t/formally-verified-security-for-pq-das-leanda/25746
- desc: |
  消去符号コミットメントスキームのセキュリティ特性の一つです。コミットメントが与えられた場合、そのコミットメントが消去符号のメンバーシップを満たさないデータにコミットしていると主張することが計算量的に困難であることを保証します。

## Private Reference
- ja: プライベート参照 (Private Reference)
- related: [Reference Commitment, Selective Disclosure, Hidden State, Revealed State, ERC-721]
- auto_added: 2026-08-19
- auto_source_topic_id: 29442
- auto_source_url: https://ethereum-magicians.org/t/erc-8382-private-referable-nfts/29442
- desc: |
  ERC-721トークンに、参照先のNFT、ラベル、重み、承認情報などを公開せずに、他のNFTへの参照をコミットする機能。これにより、商業的または社会的に機密性の高い情報を開示する前に、NFT間の関係を確立できます。

## Reference Commitment
- ja: 参照コミットメント (Reference Commitment)
- related: [Private Reference, Opening, Proof Profile]
- auto_added: 2026-08-19
- auto_source_topic_id: 29442
- auto_source_url: https://ethereum-magicians.org/t/erc-8382-private-referable-nfts/29442
- desc: |
  プライベート参照とそのプロファイルで要求されるバインディングコンテキスト全てに対する32バイトのコミットメント。参照先のNFTに関する情報を秘匿しつつ、その存在と特定の条件への準拠を証明するために使用されます。

## Proof Profile
- ja: 証明プロファイル (Proof Profile)
- related: [Proof-Gated Minting, Policy Identifier, Zero-Knowledge Proof]
- auto_added: 2026-08-19
- auto_source_topic_id: 29442
- auto_source_url: https://ethereum-magicians.org/t/erc-8382-private-referable-nfts/29442
- desc: |
  証明システム、曲線、ハッシュスイート、ドメイン分離タグ、エンコーディング、公開シグナル、コミットメント導出、nullifier導出など、コンセンサスに関連する全ての証明セマンティクスを識別する32バイトの識別子。異なる証明設定を抽象化し、互換性を保証します。

## Proof-Gated Minting
- ja: 証明ゲート付きミント (Proof-Gated Minting)
- related: [Proof Profile, Private Reference Mint Request, Zero-Knowledge Proof]
- auto_added: 2026-08-19
- auto_source_topic_id: 29442
- auto_source_url: https://ethereum-magicians.org/t/erc-8382-private-referable-nfts/29442
- desc: |
  プライベート参照を持つ子トークンをミントする際に、特定のプロファイルに準拠した暗号学的証明の検証を必須とするメカニズム。これにより、参照の正当性やポリシーへの準拠をオンチェーンで強制します。

## Lineage Registry
- ja: リネージレジストリ (Lineage Registry)
- related: [ERC-721, genealogical tree]
- auto_added: 2026-08-19
- auto_source_topic_id: 29441
- auto_source_url: https://ethereum-magicians.org/t/lineage-registry-an-erc-721-extension-for-on-chain-genealogical-trees/29441
- desc: |
  ERC-721の拡張として提案された標準で、オンチェーンで系図（血統登録）を管理するためのコントラクト。動物の血統証明など、検証可能な系図データを分散型で記録することを目的としている。

## sexed DAG
- ja: 性別付きDAG (sexed DAG)
- related: [Lineage Registry, directed acyclic graph]
- auto_added: 2026-08-19
- auto_source_topic_id: 29441
- auto_source_url: https://ethereum-magicians.org/t/lineage-registry-an-erc-721-extension-for-on-chain-genealogical-trees/29441
- desc: |
  Lineage Registryで採用されている、性別情報を持つERC-721トークンで構成される有向非巡回グラフ。各トークンは性別と生年月日を持ち、創始者であるか、または正確に1つの父（sire）と1つの母（dam）を持つ。

## decentralized studbook
- ja: 分散型血統登録簿 (decentralized studbook)
- related: [Lineage Registry, studbook]
- auto_added: 2026-08-19
- auto_source_topic_id: 29441
- auto_source_url: https://ethereum-magicians.org/t/lineage-registry-an-erc-721-extension-for-on-chain-genealogical-trees/29441
- desc: |
  従来の私的な血統登録簿（studbook）をブロックチェーンに置き換え、分散型で検証可能な形で動物の系図を記録・管理するシステム。中央集権的な管理者の失敗やデータの不整合のリスクを排除することを目的とする。

## unbounded ancestor walks
- ja: 無制限の祖先辿り (unbounded ancestor walks)
- related: [gas limit, deep pedigree]
- auto_added: 2026-08-19
- auto_source_topic_id: 29441
- auto_source_url: https://ethereum-magicians.org/t/lineage-registry-an-erc-721-extension-for-on-chain-genealogical-trees/29441
- desc: |
  オンチェーンの系図のような深いグラフ構造において、祖先を辿る操作がガスリミットによって制限されることなく、理論上無限に続く可能性がある問題。特に古い、深く文書化された系図において、この操作が永久に不可能になるリスクがある。

## phantom placeholders
- ja: ファントムプレースホルダー (phantom placeholders)
- related: [founder, incomplete data]
- auto_added: 2026-08-19
- auto_source_topic_id: 29441
- auto_source_url: https://ethereum-magicians.org/t/lineage-registry-an-erc-721-extension-for-on-chain-genealogical-trees/29441
- desc: |
  オンチェーン系図において、片方の親のみが記録されている場合に、もう一方の不明な親を補完するために作成される、空の名前を持つ架空の創始者トークン。これにより「両親またはどちらもなし」というルールを維持しつつ、不完全な系図データを表現する。

## BTCP Zero-Bridge
- ja: BTCPゼロブリッジ (Behavioral Transaction Continuity Protocol Zero-Bridge)
- aliases: [Behavioral Transaction Continuity Protocol, BTCP]
- related: [Cross-chain exchange, Wrapped token, Bridge contract]
- auto_added: 2026-08-20
- auto_source_topic_id: 25764
- auto_source_url: https://ethresear.ch/t/btcp-zero-bridge-cross-chain-exchange-where-assets-never-leave-their-native-chains/25764
- desc: |
  資産をネイティブチェーンから移動させずにクロスチェーン交換を行うメカニズム。ブリッジコントラクトに資産をロックしたり、ラップドトークンを発行したりする代わりに、同一エンティティが両チェーンのアドレスを制御していることを検証し、インテントの補完性を確認後、各チェーンで独立したアトミックリリースを調整する。これにより、ブリッジのハニーポットやラップドトークンのデペッグリスクを排除する。

## Behavioral Entity Object
- ja: 行動エンティティオブジェクト (BEO)
- aliases: [BEO]
- related: [Identity continuity, SHA3-256 normalization]
- auto_added: 2026-08-20
- auto_source_topic_id: 25764
- auto_source_url: https://ethresear.ch/t/btcp-zero-bridge-cross-chain-exchange-where-assets-never-leave-their-native-chains/25764
- desc: |
  BTCPにおいて、チェーンの種類やアドレス形式に依存せず、エンティティの永続的なアイデンティティを識別するためのオブジェクト。SHA3-256正規化によって生成され、異なるチェーン上のアドレスを制御する同一エンティティを単一の識別子として認識する。これにより、クロスチェーンでのアイデンティティの連続性を保証する。

## Liquidity Ocean
- ja: リクイディティ・オーシャン
- related: [Form-equivalent representations, Cross-chain liquidity]
- auto_added: 2026-08-20
- auto_source_topic_id: 25764
- auto_source_url: https://ethresear.ch/t/btcp-zero-bridge-cross-chain-exchange-where-assets-never-leave-their-native-chains/25764
- desc: |
  BTCPにおいて、資産の「形態同等な表現」を複数のチェーンやプロトコル間で認識するメカニズム。例えば、USDCのネイティブ版、aUSDC、cUSDC、LPポジション内のUSDCなど、多様な形態を価値同等と見なし、直接的な流動性が不足している場合でも交換を可能にする。これにより、クロスチェーン取引における流動性不足の問題を解決する。

## Observation-Only Anchoring
- ja: 観測のみアンカリング (OOA)
- aliases: [OOA]
- related: [Two-state escrow primitive, Non-integrated chains]
- auto_added: 2026-08-20
- auto_source_topic_id: 25764
- auto_source_url: https://ethresear.ch/t/btcp-zero-bridge-cross-chain-exchange-where-assets-never-leave-their-native-chains/25764
- desc: |
  BTCPのルートタイプの一つで、二状態エスクロープリミティブをサポートしないチェーン（例：Bitcoin）向けに設計されている。TRIONが許可なく公開チェーンデータを読み取り、観測深度に応じて信頼度を漸近的に高めることで、非統合チェーンとの連携を可能にする。これにより、最小限のチェーンインターフェースでBTCPの機能を利用できる。

## Token Behavior Declaration
- ja: トークン挙動宣言
- related: [ERC-XXXX, behaviorFlags]
- auto_added: 2026-08-20
- auto_source_topic_id: 29464
- auto_source_url: https://ethereum-magicians.org/t/proposal-for-a-new-erc-token-behavior-declaration/29464
- desc: |
  トークンがERC-20やERC-721の標準的な挙動から逸脱する特定の特性や機能を、コントラクト自体が宣言する仕組み。これにより、統合者はトークンの振る舞いを事前に把握しやすくなる。

## Fee-on-transfer
- ja: 転送手数料（フィー・オン・トランスファー）
- related: [Rebasing, Transfer hook]
- auto_added: 2026-08-20
- auto_source_topic_id: 29464
- auto_source_url: https://ethereum-magicians.org/t/proposal-for-a-new-erc-token-behavior-declaration/29464
- desc: |
  トークンが転送される際に、その転送額の一部が手数料として徴収される挙動。これはERC-20などの標準的なトークン挙動からの逸脱であり、特定のトークン経済モデルで採用される。

## Rebasing
- ja: リベース
- related: [Fee-on-transfer]
- auto_added: 2026-08-20
- auto_source_topic_id: 29464
- auto_source_url: https://ethereum-magicians.org/t/proposal-for-a-new-erc-token-behavior-declaration/29464
- desc: |
  トークンの総供給量や各ウォレットの残高が、特定のプロトコルルールに基づいて動的に調整される挙動。これにより、トークンの価値や供給量が変動する。

## Immutability rule
- ja: 不変性ルール（宣言の）
- related: [Upgradeable]
- auto_added: 2026-08-20
- auto_source_topic_id: 29464
- auto_source_url: https://ethereum-magicians.org/t/proposal-for-a-new-erc-token-behavior-declaration/29464
- desc: |
  トークンの挙動宣言が、コントラクトのデプロイ時に固定され、後から変更できないという原則。これにより、一度読み取られた宣言は永続的な事実となり、統合者の信頼性が向上する。

## Bitmask
- ja: ビットマスク（挙動フラグの）
- related: [behaviorFlags]
- auto_added: 2026-08-20
- auto_source_topic_id: 29464
- auto_source_url: https://ethereum-magicians.org/t/proposal-for-a-new-erc-token-behavior-declaration/29464
- desc: |
  複数の異なるトークン挙動の特性を、単一の整数値の各ビットに対応させて表現するデータ構造。これにより、効率的に複数の挙動を一度に宣言・読み取りできる。

## LMD-GHOST
- ja: LMD-GHOST
- related: [head votes, attestation]
- auto_added: 2026-08-21
- auto_source_topic_id: 25766
- auto_source_url: https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
- desc: |
  Ethereum PoSのフォーク選択ルールの一つ。最も重い（Longest Chain Ruleに似た）チェーンをヘッドとして選択する際に、アテステーションの重み付けを考慮する。

## Proposer Boost
- ja: プロポーザーブースト
- related: [fork choice, reorg attack]
- auto_added: 2026-08-21
- auto_source_topic_id: 25766
- auto_source_url: https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
- desc: |
  Ethereum PoSにおいて、現在のスロットのブロックに追加の一時的なフォーク選択の重み（40%）を与えるメカニズム。リオーグ攻撃やバランシング攻撃を最小限に抑えることを目的としている。

## Head-vote timing game
- ja: ヘッド投票タイミングゲーム
- related: [head votes, attestation deadline, reorganization attacks]
- auto_added: 2026-08-21
- auto_source_topic_id: 25766
- auto_source_url: https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
- desc: |
  悪意のあるプロポーザーがブロックのブロードキャストを遅延させ、アテステーション期限近くにリリースすることで、正直なバリデーターが古いブロックにヘッド投票し、報酬を失うように仕向ける攻撃シナリオ。

## K-block attack
- ja: Kブロック攻撃
- related: [reorganization attacks, private branch, head votes]
- auto_added: 2026-08-21
- auto_source_topic_id: 25766
- auto_source_url: https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
- desc: |
  攻撃者がK個の連続するプロポーザースロットを制御し、正直なバリデーターからブロックを隠しながらプライベートなブランチを密かに延長する攻撃。これにより、正直なバリデーターのヘッド投票が無効になり、報酬が失われる可能性がある。

## distance-weighted head reward
- ja: 距離加重ヘッド報酬
- related: [head votes, attestation rewards]
- auto_added: 2026-08-21
- auto_source_topic_id: 25766
- auto_source_url: https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
- desc: |
  ヘッド投票のタイミング操作による報酬損失を軽減するために提案されたメカニズム。最新のcanonical headへの投票には最高の報酬を与えつつ、最近のcanonical ancestorを指す適格なアテステーションにも部分的な報酬を与える。

## Stateless Accounts
- ja: ステートレスアカウント
- related: [Account Abstraction, Stateless Clients]
- auto_added: 2026-08-22
- auto_source_topic_id: 29473
- auto_source_url: https://ethereum-magicians.org/t/eip-8387-stateless-accounts/29473
- desc: |
  アカウントの状態をブロックチェーン上に直接保存せず、トランザクションごとに状態を証明するメカニズムを持つアカウント。これにより、プライバシーの向上やノードのストレージ要件の削減が期待されます。

## Transaction Events View
- ja: トランザクションイベントビュー (EIP-8386)
- related: [EIP]
- auto_added: 2026-08-22
- auto_source_topic_id: 29472
- auto_source_url: https://ethereum-magicians.org/t/eip-8386-transaction-events-view/29472
- desc: |
  EIP-8386で提案されている、Ethereumトランザクションによって発生するイベントを標準化された形式で表示・アクセスするための概念またはインターフェース。これにより、イベントデータの利用と解析が容易になることを目指します。

## Sync Committee
- ja: 同期委員会
- related: [Beacon Chain, Light Client Protocol]
- auto_added: 2026-08-24
- auto_source_topic_id: 29486
- auto_source_url: https://ethereum-magicians.org/t/eip-8390-remove-the-sync-committee/29486
- desc: |
  Beacon Chainにおいて、ライトクライアントの同期を支援するために、各エポックでランダムに選出されるバリデータのグループ。彼らは特定の期間、ブロックヘッダーに署名し、ライトクライアントがチェーンの進捗を効率的に検証できるようにする。

## Subnets
- ja: サブネット
- related: [P2P Networking, Attestation]
- auto_added: 2026-08-24
- auto_source_topic_id: 29486
- auto_source_url: https://ethereum-magicians.org/t/eip-8390-remove-the-sync-committee/29486
- desc: |
  EthereumのP2Pネットワークにおいて、特定の種類のメッセージ（例: アテステーション）を効率的に伝播させるために使用される論理的なグループ。これにより、ネットワーク全体の負荷を軽減し、特定の情報を必要なノードに迅速に配信できる。

## Light Client Protocol
- ja: ライトクライアントプロトコル
- aliases: [Light Client]
- related: [Sync Committee, Beacon Chain]
- auto_added: 2026-08-24
- auto_source_topic_id: 29486
- auto_source_url: https://ethereum-magicians.org/t/eip-8390-remove-the-sync-committee/29486
- desc: |
  リソースが限られたデバイス（ライトクライアント）が、完全なノードを運用することなく、ブロックチェーンの状態を安全かつ効率的に検証できるようにする通信規約。通常、少数のブロックヘッダーや同期委員会の署名などを検証する。

## Consensus Issuance
- ja: コンセンサス層発行（量）
- related: [Validator Rewards, ETH Issuance Curve]
- auto_added: 2026-08-24
- auto_source_topic_id: 29486
- auto_source_url: https://ethereum-magicians.org/t/eip-8390-remove-the-sync-committee/29486
- desc: |
  Ethereumのコンセンサス層において、バリデータ報酬として新規に発行されるETHの量。これはネットワークのセキュリティを維持するためのインセンティブとして機能し、プロトコルによって定められたルールに基づいて計算される。

## Free option problem
- ja: フリーオプション問題
- related: [ePBS, Delayed execution, Missed slots]
- auto_added: 2026-08-25
- auto_source_topic_id: 25800
- auto_source_url: https://ethresear.ch/t/epbs-distilled/25800
- desc: |
  ePBSの設計において、ビルダーが実行ペイロードの公開を遅らせることで、市場のボラティリティが高い期間に利益を得ようとするインセンティブが生じる問題。これにより、ブロックが欠落するリスクが高まり、プロトコルの安定性に影響を与える可能性がある。

## Builder exposure
- ja: ビルダーエクスポージャー (Builder exposure)
- related: [ePBS, Payload-Timeliness Committee, Slot anatomy]
- auto_added: 2026-08-25
- auto_source_topic_id: 25800
- auto_source_url: https://ethresear.ch/t/epbs-distilled/25800
- desc: |
  ePBSにおいて、ビルダーが実行ペイロードを公開する際に直面するリスクと複雑さ。ビーコンブロックのattestation weightを迅速に評価し、ペイロードを厳格な期限内に公開する必要があるため、ペイロードがcanonicalにならないリスクを負う可能性がある。

## Tokenized Vault
- ja: トークン化されたボルト
- related: [ERC-4626]
- auto_added: 2026-08-25
- auto_source_topic_id: 29492
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-consent-verification-extension-for-erc-4626-tokenized-vaults/29492
- desc: |
  ERC-4626標準に準拠し、ユーザーの預け入れた資産をトークン化して表現するスマートコントラクト。預け入れ、引き出し、シェアの発行、償還などの機能を提供する。

## Consent Registry
- ja: 同意レジストリ
- related: [ERC-4626 Tokenized Vault]
- auto_added: 2026-08-25
- auto_source_topic_id: 29492
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-consent-verification-extension-for-erc-4626-tokenized-vaults/29492
- desc: |
  ユーザーが特定の契約や条件に同意した記録を保存し、その有効性を検証するためのスマートコントラクトインターフェース。ERC-4626トークン化ボルトの拡張として提案されている。

## Agreement Hash
- ja: 合意ハッシュ
- related: [Consent Registry]
- auto_added: 2026-08-25
- auto_source_topic_id: 29492
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-consent-verification-extension-for-erc-4626-tokenized-vaults/29492
- desc: |
  特定の契約や条件の内容を暗号学的にハッシュ化した値。これにより、ユーザーが同意した契約の正確なバージョンを一意に識別し、改ざんされていないことを保証する。

## Signature Consent
- ja: 署名による同意
- related: [EIP-712, Consent Registry]
- auto_added: 2026-08-25
- auto_source_topic_id: 29492
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-consent-verification-extension-for-erc-4626-tokenized-vaults/29492
- desc: |
  オフチェーンで生成された署名を用いて、ユーザーが特定の契約や条件に同意したことを証明するメカニズム。EIP-712標準を利用して、署名の整合性とリプレイ攻撃からの保護を確保する。

## Agreement Versioning
- ja: 合意のバージョン管理
- related: [Agreement Hash, Consent Registry]
- auto_added: 2026-08-25
- auto_source_topic_id: 29492
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-consent-verification-extension-for-erc-4626-tokenized-vaults/29492
- desc: |
  契約や条件の内容が更新された際に、その変更を識別し、ユーザーに新しいバージョンへの同意を求めるプロセス。合意ハッシュを用いて、ユーザーが同意した契約の正確なバージョンを追跡する。

## Tokenized stocks
- ja: トークン化された株式
- related: [Tokenized assets, ERC-20]
- auto_added: 2026-08-25
- auto_source_topic_id: 29489
- auto_source_url: https://ethereum-magicians.org/t/erc-8392-asset-status-interface-for-tokenized-assets/29489
- desc: |
  従来の株式市場の株式をブロックチェーン上で表現したトークン。24時間365日取引可能である一方、原資産市場の開閉や停止状態を反映するための特別なインターフェースが必要となる。

## ERC-165-discoverable
- ja: ERC-165で検出可能
- related: [ERC-165, Interface detection]
- auto_added: 2026-08-25
- auto_source_topic_id: 29489
- auto_source_url: https://ethereum-magicians.org/t/erc-8392-asset-status-interface-for-tokenized-assets/29489
- desc: |
  スマートコントラクトが特定のインターフェースを実装しているかどうかを、ERC-165標準に準拠した方法で検出できる特性。これにより、コントラクトがサポートする機能を動的に確認できる。

## IAssetStatus
- ja: IAssetStatus (資産ステータスインターフェース)
- related: [ERC-8392, Tokenized assets, Interface]
- auto_added: 2026-08-25
- auto_source_topic_id: 29489
- auto_source_url: https://ethereum-magicians.org/t/erc-8392-asset-status-interface-for-tokenized-assets/29489
- desc: |
  ERC-8392で提案されている、トークン化された資産のプログラムライフサイクルと運用ステータスを公開するための必須インターフェース。資産の安全な評価や担保としての利用可能性を判断する情報を提供する。

## NAV cutoffs
- ja: NAVカットオフ
- aliases: [Net Asset Value cutoffs]
- related: [NAV, Tokenized assets]
- auto_added: 2026-08-25
- auto_source_topic_id: 29489
- auto_source_url: https://ethereum-magicians.org/t/erc-8392-asset-status-interface-for-tokenized-assets/29489
- desc: |
  投資信託などのファンドにおいて、その日の純資産価値（NAV）計算の基準となる取引締め切り時間。この時間以降に受け付けられた注文は、翌営業日のNAVで処理される。

## Zeroed proxy storage
- ja: ゼロ化されたプロキシストレージ
- related: [Proxy contract, Storage slot]
- auto_added: 2026-08-25
- auto_source_topic_id: 29489
- auto_source_url: https://ethereum-magicians.org/t/erc-8392-asset-status-interface-for-tokenized-assets/29489
- desc: |
  プロキシコントラクトのストレージスロットがゼロ値で初期化された状態。特に、enum値が0にマッピングされている場合、意図せず「不明」や「無効」な状態として解釈される可能性があるため、設計上の考慮が必要となる。

## Tokenized Carbon Credits
- ja: トークン化された炭素クレジット
- related: [Carbon Credit, ERC-1155]
- auto_added: 2026-08-25
- auto_source_topic_id: 29488
- auto_source_url: https://ethereum-magicians.org/t/erc-8393-tokenized-carbon-credits-with-retirement/29488
- desc: |
  炭素クレジットをERC-1155などのトークン標準を用いてブロックチェーン上で表現したもの。排出量オフセットの目的で利用され、その発行、移転、償却がオンチェーンで監査可能となる。

## Retirement
- ja: 償却（炭素クレジットの）
- related: [Tokenized Carbon Credits, Retired balance]
- auto_added: 2026-08-25
- auto_source_topic_id: 29488
- auto_source_url: https://ethereum-magicians.org/t/erc-8393-tokenized-carbon-credits-with-retirement/29488
- desc: |
  トークン化された炭素クレジットを排出量オフセットのために使用する行為。これにより、クレジットは保有者の移転可能な残高から減算され、永続的かつ移転不可能な償却済み残高として記録される。

## Semi-fungible tokens
- ja: 半代替性トークン
- aliases: [SFT]
- related: [ERC-1155, Fungible Token, Non-Fungible Token]
- auto_added: 2026-08-25
- auto_source_topic_id: 29488
- auto_source_url: https://ethereum-magicians.org/t/erc-8393-tokenized-carbon-credits-with-retirement/29488
- desc: |
  一部の属性（例：ID）が異なるものの、それ以外の属性（例：タイプ）が同じである場合に代替性を持つトークン。ERC-1155標準で表現され、ゲームアイテムや炭素クレジットなど、多様な資産の表現に適している。

## Retired balance
- ja: 償却済み残高
- related: [Retirement, Tokenized Carbon Credits]
- auto_added: 2026-08-25
- auto_source_topic_id: 29488
- auto_source_url: https://ethereum-magicians.org/t/erc-8393-tokenized-carbon-credits-with-retirement/29488
- desc: |
  炭素クレジットの償却行為によって記録される、永続的かつ移転不可能な残高。この残高は、クレジットが排出量オフセットに使用されたことを示し、オンチェーンで監査可能である。

## IBond
- ja: IBond (固定金利債券標準インターフェース)
- related: [ERC-20, zero-coupon bond, fixed-rate bond]
- auto_added: 2026-08-26
- auto_source_topic_id: 29506
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ibond-a-standard-interface-for-fixed-rate-bonds/29506
- desc: |
  Ethereumコミュニティが合意できる固定金利債券の標準インターフェースとして提案されているERC。ERC-20を拡張し、満期時にゼロクーポン支払いを行う債券トークンを定義する。ウォレットや第三者機関が債券を追跡し、EVMチェーン全体で取引可能な債券市場を普及させることを目的としている。

## zero-coupon bond
- ja: ゼロクーポン債
- related: [IBond, fixed-rate bond, ERC-20]
- auto_added: 2026-08-26
- auto_source_topic_id: 29506
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ibond-a-standard-interface-for-fixed-rate-bonds/29506
- desc: |
  満期時に額面金額が支払われるが、利息（クーポン）の支払いが一切ない債券。IBond標準では、最もシンプルな債券タイプとしてERC-20トークンとして実装され、満期時に自動的に元本が支払われる。

## Lifecycle (IBond enum)
- ja: ライフサイクル (IBond enum)
- related: [IBond, PaymentStatus (IBond enum)]
- auto_added: 2026-08-26
- auto_source_topic_id: 29506
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ibond-a-standard-interface-for-fixed-rate-bonds/29506
- desc: |
  IBondインターフェース内で定義されるenum（列挙型）で、オンチェーン債券の現在の状態を示す。`Created`（作成済み）、`Live`（発行中）、`Matured`（満期）、`Settled`（決済済み）の4つの状態がある。

## PaymentStatus (IBond enum)
- ja: 支払いステータス (IBond enum)
- related: [IBond, Lifecycle (IBond enum)]
- auto_added: 2026-08-26
- auto_source_topic_id: 29506
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ibond-a-standard-interface-for-fixed-rate-bonds/29506
- desc: |
  IBondインターフェース内で定義されるenum（列挙型）で、オンチェーン債券の元本支払い状況を示す。`Performing`（履行中）、`Late`（遅延）、`Default`（債務不履行）の3つの状態がある。

## Principal-at-Maturity profile
- ja: 満期時元本償還型プロファイル
- related: [IBond, zero-coupon bond, ACTUS]
- auto_added: 2026-08-26
- auto_source_topic_id: 29506
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ibond-a-standard-interface-for-fixed-rate-bonds/29506
- desc: |
  ACTUS金融契約標準で定義される金融商品のプロファイルの一つで、満期時に元本が償還されるタイプを指す。IBondは、このプロファイルをERC-20クレームトークンとしてオンチェーンで表現し、実行可能なファンディングとホルダー決済を可能にする。

## RWA Disclosure Records
- ja: RWA開示記録
- related: [Real World Asset, Disclosure Record]
- auto_added: 2026-08-26
- auto_source_topic_id: 29500
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-discussion-a-common-interface-for-rwa-disclosure-records-evidence-and-history/29500
- desc: |
  実世界資産（RWA）に関する情報開示を目的とした記録。資産の特性、権利、価値の裏付け、パフォーマンス、およびそれらを裏付ける証拠に関する構造化された情報を含む。

## Disclosure Record
- ja: 開示記録
- related: [RWA Disclosure Records, Observation, Stream]
- auto_added: 2026-08-26
- auto_source_topic_id: 29500
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-discussion-a-common-interface-for-rwa-disclosure-records-evidence-and-history/29500
- desc: |
  特定の観測（Observation）に対して登録された不変の表明。構造化された開示内容、提供者、有効期間、方法論、証拠セット、提供者の承認、登録の出所情報を含む。

## Disclosure Subject
- ja: 開示対象
- aliases: [Subject]
- related: [Disclosure Stream]
- auto_added: 2026-08-26
- auto_source_topic_id: 29500
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-discussion-a-common-interface-for-rwa-disclosure-records-evidence-and-history/29500
- desc: |
  開示の対象となるエンティティ。発行者、資産、契約、投資持分、ローン、不動産、トークン表現などが含まれる。

## Disclosure Stream
- ja: 開示ストリーム
- aliases: [Stream]
- related: [Disclosure Subject, Observation]
- auto_added: 2026-08-26
- auto_source_topic_id: 29500
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-discussion-a-common-interface-for-rwa-disclosure-records-evidence-and-history/29500
- desc: |
  特定のトピック、提供者、スコープ、方法論に関する比較可能な報告をグループ化したもの。例えば、管理者によって報告されるローンの支払い状況など。

## Observation
- ja: 観測
- related: [Disclosure Stream, Disclosure Record]
- auto_added: 2026-08-26
- auto_source_topic_id: 29500
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-discussion-a-common-interface-for-rwa-disclosure-records-evidence-and-history/29500
- desc: |
  開示ストリーム内で、特定の期間、イベント、または測定値を識別するもの。例えば、2026年6月に支払期限が到来するローン支払いなど。

## Ephemeral accounts
- ja: エフェメラルアカウント
- related: [SELFDESTRUCT, CREATE, CREATE2, Account abstraction]
- auto_added: 2026-08-27
- auto_source_topic_id: 29524
- auto_source_url: https://ethereum-magicians.org/t/arguments-for-ephemeral-accounts-and-implementation-approaches/29524
- desc: |
  トランザクションの終了時に削除される、一時的な実行コンテナとしてのみ機能するアカウントです。永続的な状態を導入することなく、プロトコルネイティブな一時的実行環境を提供します。

## State-creation costs
- ja: 状態作成コスト
- related: [EIP-8037, Gas]
- auto_added: 2026-08-27
- auto_source_topic_id: 29524
- auto_source_url: https://ethereum-magicians.org/t/arguments-for-ephemeral-accounts-and-implementation-approaches/29524
- desc: |
  Ethereumプロトコルにおいて、新しいアカウントやストレージスロットを作成する際に発生するガス料金です。エフェメラルアカウントの導入における主要な経済的障壁の一つとして議論されています。

## Creation frame
- ja: 作成フレーム
- related: [CREATE, CREATE2, EVM]
- auto_added: 2026-08-27
- auto_source_topic_id: 29524
- auto_source_url: https://ethereum-magicians.org/t/arguments-for-ephemeral-accounts-and-implementation-approaches/29524
- desc: |
  EVMにおいて、CREATEまたはCREATE2オペコードによって新しいコントラクトが作成される際の実行コンテキストです。このフレームの終了時にアカウント作成コストを課すかどうかが、エフェメラルアカウントの実装アプローチとして検討されています。

## Execution hooks
- ja: 実行フック
- related: [Account abstraction, Ephemeral accounts]
- auto_added: 2026-08-27
- auto_source_topic_id: 29524
- auto_source_url: https://ethereum-magicians.org/t/arguments-for-ephemeral-accounts-and-implementation-approaches/29524
- desc: |
  アカウント抽象化などの文脈で、特定の条件を検証したり、トランザクション固有のワークフロー調整を実行したりするために使用される、呼び出し可能なロジックです。エフェメラルアカウントの有用なユースケースの一つとして挙げられています。

## PAY opcode
- ja: PAYオペコード
- related: [EIP-5920, SELFDESTRUCT]
- auto_added: 2026-08-27
- auto_source_topic_id: 29524
- auto_source_url: https://ethereum-magicians.org/t/arguments-for-ephemeral-accounts-and-implementation-approaches/29524
- desc: |
  EIP-5920で定義されたオペコードで、アカウントの全残高を任意のアドレスに転送する機能を持つものです。EIP-4758によるSELFDESTRUCTの機能削除後、SELFDESTRUCTが実質的にこのオペコードと同等になると提案されています。

## Recomputable Verification Receipts
- ja: 再計算可能な検証レシート
- aliases: [RVR]
- related: [Verification Profile, Evidence closure, Canonical result]
- auto_added: 2026-08-27
- auto_source_topic_id: 29521
- auto_source_url: https://ethereum-magicians.org/t/recomputable-verification-receipts-rvr/29521
- desc: |
  検証結果の独立した再計算を可能にするための、コンテンツアドレス指定された検証レシート。検証結果が同じ入力、ルール、外部コンテキストから導出可能であることを明示し、検証の透明性と再現性を高める。

## Verification Profile
- ja: 検証プロファイル
- related: [Recomputable Verification Receipts, Evidence closure, Canonical result]
- auto_added: 2026-08-27
- auto_source_topic_id: 29521
- auto_source_url: https://ethereum-magicians.org/t/recomputable-verification-receipts-rvr/29521
- desc: |
  特定の検証手順の権威を定義するオブジェクト。検証仕様、データ形式、結果のハッシュ化ルール、必要な外部コンテキストなど、検証の再現に必要な全ての要素を不変の形でコミットする。

## Verification outcome
- ja: 検証結果 (Verification outcome)
- related: [Recomputation status, Verification Profile]
- auto_added: 2026-08-27
- auto_source_topic_id: 29521
- auto_source_url: https://ethereum-magicians.org/t/recomputable-verification-receipts-rvr/29521
- desc: |
  特定の検証手順が完了した際に導き出される意味論的な結果。VERIFIED（検証済み）、REFUTED（反証済み）、UNVERIFIABLE（検証不能）のいずれかを示す。

## Recomputation status
- ja: 再計算ステータス (Recomputation status)
- related: [Verification outcome, Recomputable Verification Receipts]
- auto_added: 2026-08-27
- auto_source_topic_id: 29521
- auto_source_url: https://ethereum-magicians.org/t/recomputable-verification-receipts-rvr/29521
- desc: |
  独立した実装が検証手順を再実行し、元の結果と同一の正規結果を導出できたかを示すステータス。REPRODUCED（再現済み）、DIVERGED（乖離）、CANNOT_RECOMPUTE（再計算不能）のいずれかを示す。

## Evidence closure
- ja: エビデンスクロージャ
- related: [Verification Profile, Recomputable Verification Receipts]
- auto_added: 2026-08-27
- auto_source_topic_id: 29521
- auto_source_url: https://ethereum-magicians.org/t/recomputable-verification-receipts-rvr/29521
- desc: |
  検証結果に影響を与えうる全ての入力が、コミットされた証拠の集合に含まれるか、検証プロファイルによって不変に識別されるべきであるという原則。これにより、検証の再現性を保証する。

## DOG protocol
- ja: DOGプロトコル
- related: [GossipSub]
- auto_added: 2026-08-27
- auto_source_topic_id: 29518
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-7-august-26-2026/29518
- desc: |
  P2Pネットワークにおけるプロトコルの一つ。GossipSubプロトコルと同様に、敵対的なシナリオにおける活性（liveness）が議論されている。

## AUTHENTICATOR signature scheme
- ja: AUTHENTICATOR署名スキーム
- aliases: [AUTHENTICATOR (0x03)]
- related: [frame transaction, EIP-8141]
- auto_added: 2026-08-27
- auto_source_topic_id: 29517
- auto_source_url: https://ethereum-magicians.org/t/eip-8397-frame-authenticator-signatures/29517
- desc: |
  EIP-8397で導入される、フレームトランザクションにカスタム認証プルーフを付与するための署名スキームです。プロトコルによって暗号検証が実行され、その検証は固定されたガス制限内でステートに依存しないピュアコンテキストで行われます。

## pure context
- ja: ピュアコンテキスト
- related: [AUTHENTICATOR signature scheme]
- auto_added: 2026-08-27
- auto_source_topic_id: 29517
- auto_source_url: https://ethereum-magicians.org/t/eip-8397-frame-authenticator-signatures/29517
- desc: |
  AUTHENTICATOR署名スキームの暗号検証が実行される環境を指します。このコンテキストでは、ステートへのアクセスやブロック/環境変数の読み取りは許可されず、プリコンパイルされたSTATICCALLのみが可能です。これにより、検証の予測可能性と効率性が保証されます。

## VERIFY frame
- ja: VERIFYフレーム
- related: [frame transaction, EIP-8141]
- auto_added: 2026-08-27
- auto_source_topic_id: 29517
- auto_source_url: https://ethereum-magicians.org/t/eip-8397-frame-authenticator-signatures/29517
- desc: |
  EIP-8141のフレームトランザクションモデルにおける、アカウント認証のポリシー決定が行われるフェーズです。AUTHENTICATOR署名スキームによる高価な暗号検証とは分離され、アカウントのステートフルな承認ロジックが実行されます。

## key_id
- ja: キーID
- related: [AUTHENTICATOR signature scheme, SIGDATACOPY]
- auto_added: 2026-08-27
- auto_source_topic_id: 29517
- auto_source_url: https://ethereum-magicians.org/t/eip-8397-frame-authenticator-signatures/29517
- desc: |
  AUTHENTICATORが認証プロセス後に返す、認証されたクレデンシャルの識別子です。トランザクションの作成者による偽造を防ぐため、主張された値と一致することがプロトコルによって検証されます。アカウントコードは既存のSIGDATACOPYを通じてこのkey_idを読み取ることができます。

## Permissionless authenticators
- ja: パーミッションレス・オーセンティケーター
- related: [AUTHENTICATOR signature scheme]
- auto_added: 2026-08-27
- auto_source_topic_id: 29517
- auto_source_url: https://ethereum-magicians.org/t/eip-8397-frame-authenticator-signatures/29517
- desc: |
  EIP-8397によって可能になる、登録や許可リストを必要としないオーセンティケーターです。これにより、任意のオーセンティケーターが固定のコンセンサスコストで利用可能となり、多様な署名スキームの導入が促進されます。

## recursive, attenuating EIP-712 Delegation Grants
- ja: 再帰的減衰型EIP-712委任許可 (EIP-712 Delegation Grants)
- related: [EIP-712, Delegation Grants, session keys, delegation chain]
- auto_added: 2026-08-27
- auto_source_topic_id: 29514
- auto_source_url: https://ethereum-magicians.org/t/erc-8395-signed-http-requests-with-ethereum/29514
- desc: |
  EIP-712署名形式を利用して、権限を再帰的に委任する仕組みです。委任された権限は、その連鎖が深まるにつれて自動的に狭められ（減衰し）、元のルートアカウントの権限を逸脱しないように設計されています。これにより、セッションキーや自動化エージェントに安全に権限を付与できます。

## session keys
- ja: セッションキー
- related: [account abstraction, delegation]
- auto_added: 2026-08-27
- auto_source_topic_id: 29514
- auto_source_url: https://ethereum-magicians.org/t/erc-8395-signed-http-requests-with-ethereum/29514
- desc: |
  特定のセッションや期間、あるいは特定の操作のために発行される一時的な秘密鍵です。ルートキーを直接公開することなく、限定された権限でオンチェーン操作を実行するために使用され、セキュリティとユーザーエクスペリエンスの向上に貢献します。

## delegation chain
- ja: 委任チェーン (Delegation Chain)
- related: [delegation, EIP-712 Delegation Grants]
- auto_added: 2026-08-27
- auto_source_topic_id: 29514
- auto_source_url: https://ethereum-magicians.org/t/erc-8395-signed-http-requests-with-ethereum/29514
- desc: |
  権限が複数のエンティティ間で順次委任されていく連鎖です。各リクエストにはこの完全な委任チェーンが付随し、検証者は事前に許可を登録・保存することなく、チェーン全体を検証することで権限の正当性を確認できます。

## replay posture
- ja: リプレイポスチャ (Replay Posture)
- related: [replay attack, EIP-712]
- auto_added: 2026-08-27
- auto_source_topic_id: 29514
- auto_source_url: https://ethereum-magicians.org/t/erc-8395-signed-http-requests-with-ethereum/29514
- desc: |
  トランザクションやリクエストがリプレイ攻撃に対してどのような耐性を持つか、あるいはリプレイが許容される条件や振る舞いを定義する概念です。EIP-712署名では、各許可がリプレイポスチャを規定することで、リプレイ攻撃を防ぐための重要なセキュリティ要素となります。

## Homomorphic tallying
- ja: 準同型集計 (Homomorphic tallying)
- related: [Homomorphic encryption, Zero-knowledge proof]
- auto_added: 2026-08-28
- auto_source_topic_id: 25831
- auto_source_url: https://ethresear.ch/t/proof-boundaries-in-a-minimal-homomorphic-tally-for-token-weighted-voting/25831
- desc: |
  暗号化された個々の票を復号せずに合計し、その合計結果のみを復号する暗号技術。プライバシーを保護しつつ、投票結果を集計する際に用いられる。

## Token weighted voting
- ja: トークン加重投票 (Token weighted voting)
- related: [DAO, Governance]
- auto_added: 2026-08-28
- auto_source_topic_id: 25831
- auto_source_url: https://ethresear.ch/t/proof-boundaries-in-a-minimal-homomorphic-tally-for-token-weighted-voting/25831
- desc: |
  参加者が保有するトークンの量に応じて投票の重みが決定される投票システム。ガバナンスや意思決定において、より多くの資産を持つ参加者に大きな影響力を持たせるために利用される。

## BabyJubJub ElGamal
- ja: BabyJubJubエルガマル暗号 (BabyJubJub ElGamal)
- related: [ElGamal encryption, BabyJubJub curve, Zero-knowledge proof]
- auto_added: 2026-08-28
- auto_source_topic_id: 25831
- auto_source_url: https://ethresear.ch/t/proof-boundaries-in-a-minimal-homomorphic-tally-for-token-weighted-voting/25831
- desc: |
  BabyJubJub楕円曲線上で実装されたエルガマル暗号方式。ゼロ知識証明システムで効率的に利用できるよう最適化されており、プライバシー保護型の投票システムなどで暗号化に用いられる。

## Browser side proving
- ja: ブラウザサイド証明生成 (Browser side proving)
- related: [Zero-knowledge proof, Client-side proving]
- auto_added: 2026-08-28
- auto_source_topic_id: 25831
- auto_source_url: https://ethresear.ch/t/proof-boundaries-in-a-minimal-homomorphic-tally-for-token-weighted-voting/25831
- desc: |
  ゼロ知識証明の生成処理をユーザーのウェブブラウザ内で実行する方式。これにより、ユーザーは自身のデバイスで証明を生成し、プライバシーを保護しつつ、ガス代を支払うことなくトランザクションをリレーできる。

## Bounded BSGS discrete log
- ja: 範囲限定BSGS離散対数 (Bounded BSGS discrete log)
- related: [Discrete logarithm, Baby-step Giant-step algorithm, Homomorphic tallying]
- auto_added: 2026-08-28
- auto_source_topic_id: 25831
- auto_source_url: https://ethresear.ch/t/proof-boundaries-in-a-minimal-homomorphic-tally-for-token-weighted-voting/25831
- desc: |
  Baby-step Giant-step (BSGS) アルゴリズムを応用し、特定の範囲内に限定された離散対数を効率的に計算する手法。準同型集計された暗号文の合計値を、その値が取りうる範囲内で復号する際に使用される。

## ordering / blockspace layer
- ja: オーダリング/ブロックスペースレイヤー (G_O)
- aliases: [G_O]
- related: [liquidity layer, settlement layer, MEV]
- auto_added: 2026-08-28
- auto_source_topic_id: 25823
- auto_source_url: https://ethresear.ch/t/when-multiple-pools-behave-like-one-impact-constrained-capacity-concentration-in-uniswap-v3/25823
- desc: |
  ブロックチェーンにおける3つの主要なレイヤーの一つで、トランザクションの順序付けとブロックへの組み込みが行われる層です。MEVの抽出機会が生まれる場所でもあります。

## impact_bps
- ja: インパクトbps (impact_bps)
- related: [price impact, slippage]
- auto_added: 2026-08-28
- auto_source_topic_id: 25823
- auto_source_url: https://ethresear.ch/t/when-multiple-pools-behave-like-one-impact-constrained-capacity-concentration-in-uniswap-v3/25823
- desc: |
  取引が市場価格に与える影響をbps（ベーシスポイント、1bps=0.01%）単位で示す指標です。DeFiの流動性プールにおける大口取引のコストを評価する際に用いられます。

## capacity-effective pool count
- ja: 実効プール数 (N_eff)
- aliases: [N_eff]
- related: [Herfindahl–Hirschman index (HHI), capacity shares]
- auto_added: 2026-08-28
- auto_source_topic_id: 25823
- auto_source_url: https://ethresear.ch/t/when-multiple-pools-behave-like-one-impact-constrained-capacity-concentration-in-uniswap-v3/25823
- desc: |
  流動性プールの集中度を測る指標で、Herfindahl–Hirschman index (HHI) の逆数として定義されます。複数のプールが存在しても、実質的に少数のプールに流動性が集中している状況を定量化します。

## Portable Account Keystore
- ja: ポータブルアカウントキーストア
- aliases: [Portable Keystore]
- related: [Account Abstraction, EIP-8398]
- auto_added: 2026-08-28
- auto_source_topic_id: 29526
- auto_source_url: https://ethereum-magicians.org/t/composable-native-account-abstraction/29526
- desc: |
  アカウントの認証情報（キー）を定義し、アカウントの作成、設定、および異なる環境間でのポータビリティを可能にするための仕組みです。EIP-8398で定義されており、アカウント抽象化の基盤となる重要なコンポーネントです。

## Native AA transaction
- ja: ネイティブAAトランザクション (Native AA transaction)
- aliases: [native 0x79 transaction]
- related: [Account Abstraction, EIP-8399]
- auto_added: 2026-08-28
- auto_source_topic_id: 29526
- auto_source_url: https://ethereum-magicians.org/t/composable-native-account-abstraction/29526
- desc: |
  EIP-8398で定義された認証モデルを使用し、バッチ処理、スポンサーシップ、キー付きシーケンシャルノンスなどの機能を持つ、プロトコルレベルでサポートされるアカウント抽象化トランザクションです。EIP-8399で導入される新しいトランザクションタイプを指します。

## Sponsorship
- ja: スポンサーシップ
- related: [Account Abstraction, Gas Station Network]
- auto_added: 2026-08-28
- auto_source_topic_id: 29526
- auto_source_url: https://ethereum-magicians.org/t/composable-native-account-abstraction/29526
- desc: |
  アカウント抽象化において、トランザクションのガス代を送信者（ユーザー）以外の第三者が支払うことを可能にする機能です。これにより、ユーザーはETHを保有していなくてもトランザクションを実行できるようになります。

## Nonce-free transactions
- ja: ノンスフリー・トランザクション (Nonce-free transactions)
- related: [Account Abstraction, EIP-8400, Nonce]
- auto_added: 2026-08-28
- auto_source_topic_id: 29526
- auto_source_url: https://ethereum-magicians.org/t/composable-native-account-abstraction/29526
- desc: |
  トランザクションの順序付けやリプレイ保護にノンスを使用しないトランザクションタイプです。EIP-8400で導入される高度な制御機能の一つであり、アカウント抽象化の柔軟性を高めます。

## Account locking
- ja: アカウントロック
- related: [Account Abstraction, EIP-8400, Timelock]
- auto_added: 2026-08-28
- auto_source_topic_id: 29526
- auto_source_url: https://ethereum-magicians.org/t/composable-native-account-abstraction/29526
- desc: |
  アカウントの操作を一時的に制限または停止する機能です。EIP-8400で導入される高度な制御機能の一つであり、特定の条件下でのアカウントのセキュリティや管理を強化するために利用されます。

## ecrecover
- ja: ecrecover (組み込み関数)
- related: [ECDSA signature, EVM]
- auto_added: 2026-08-29
- auto_source_topic_id: 25844
- auto_source_url: https://ethresear.ch/t/proposed-pq-upgrade-for-ecrecover/25844
- desc: |
  Ethereum Virtual Machine (EVM) の組み込み関数で、楕円曲線デジタル署名アルゴリズム (ECDSA) の署名から公開鍵と署名者のアドレスを復元するために使用されます。量子攻撃に対する脆弱性が指摘されており、本提案ではそのアップグレードが議論されています。

## ECDSA signature
- ja: ECDSA署名 (楕円曲線デジタル署名アルゴリズム署名)
- aliases: [ECDSA]
- related: [ecrecover, quantum attack]
- auto_added: 2026-08-29
- auto_source_topic_id: 25844
- auto_source_url: https://ethresear.ch/t/proposed-pq-upgrade-for-ecrecover/25844
- desc: |
  楕円曲線暗号に基づくデジタル署名アルゴリズムで、Ethereumのトランザクション署名やコントラクトの認証に広く利用されています。量子コンピュータの発展により、そのセキュリティが脅かされる可能性があります。

## quantum attack
- ja: 量子攻撃
- related: [post-quantum, ECDSA signature]
- auto_added: 2026-08-29
- auto_source_topic_id: 25844
- auto_source_url: https://ethresear.ch/t/proposed-pq-upgrade-for-ecrecover/25844
- desc: |
  量子コンピュータの計算能力を利用して、現在の公開鍵暗号システム（ECDSAなど）のセキュリティを破ることを目指す攻撃です。Ethereumの既存の署名メカニズムに対する潜在的な脅威として認識されています。

## sentinel value
- ja: センチネル値
- related: [ecrecover]
- auto_added: 2026-08-29
- auto_source_topic_id: 25844
- auto_source_url: https://ethresear.ch/t/proposed-pq-upgrade-for-ecrecover/25844
- desc: |
  プログラムやプロトコルにおいて、特定の条件や新しい実行パスをトリガーするために使用される特殊な値です。本提案では、ecrecover 関数が量子耐性署名を処理するための新しいロジックを起動するために、特定の署名パラメータの組み合わせがセンチネル値として提案されています。

## pure function
- ja: pure関数 (純粋関数)
- related: [EVM]
- auto_added: 2026-08-29
- auto_source_topic_id: 25844
- auto_source_url: https://ethresear.ch/t/proposed-pq-upgrade-for-ecrecover/25844
- desc: |
  プログラミングにおいて、同じ入力に対して常に同じ出力を返し、外部の状態を変更したり、外部の状態に依存したりしない関数です。EVMの ecrecover は pure 関数として定義されており、その特性が本提案の設計上の重要な制約となっています。

## UTXO Discovery
- ja: UTXOディスカバリ
- related: [UTXO Proof Table, EIP-8304, Native UTXO design]
- auto_added: 2026-08-29
- auto_source_topic_id: 25828
- auto_source_url: https://ethresear.ch/t/an-evaluation-of-authenticated-utxo-discovery-with-eip-8304-and-utxo-proof-tables/25828
- desc: |
  ウォレットが、信頼できないRPCプロバイダーに依存せずに、自身に関連するUTXO（未使用トランザクション出力）を効率的かつ認証可能に発見するプロセス。EIP-8304とUTXO Proof Tableを組み合わせて実現される。

## UTXO Proof Table
- ja: UTXOプルーフテーブル (UPT)
- aliases: [UPT]
- related: [UTXO Discovery, Openings root, EIP-8304]
- auto_added: 2026-08-29
- auto_source_topic_id: 25828
- auto_source_url: https://ethresear.ch/t/an-evaluation-of-authenticated-utxo-discovery-with-eip-8304-and-utxo-proof-tables/25828
- desc: |
  EthereumのネイティブUTXOモデルにおいて、UTXOの開設記録（opening records）とそのMerkleパスを格納し、EIP-8304と組み合わせてUTXOディスカバリを認証可能にするためのブロックごとのデータ構造。コンセンサス状態ではないが、ネイティブのopenings rootによってコミットされたデータを表現する。

## Recipient-range proofs
- ja: 受信者範囲証明
- related: [EIP-8304, UTXO Discovery]
- auto_added: 2026-08-29
- auto_source_topic_id: 25828
- auto_source_url: https://ethresear.ch/t/an-evaluation-of-authenticated-utxo-discovery-with-eip-8304-and-utxo-proof-tables/25828
- desc: |
  EIP-8304によって提供される証明システム。特定の受信者アドレスが言及されたすべてのイベントエントリの範囲を、その範囲内のエントリが省略されていないことを含めて認証する。UTXOディスカバリにおいて、特定の受信者宛てのUTXOイベントを効率的に検索するために使用される。

## Dislocation value
- ja: ディスロケーション・バリュー（乖離価値）
- related: [Price dislocation, Arbitrage, MEV]
- auto_added: 2026-08-29
- auto_source_topic_id: 25826
- auto_source_url: https://ethresear.ch/t/amm-yield-maximization-convergence-of-the-liquidity-provider-and-arbitrageur-roles/25826
- desc: |
  AMM市場における価格の非効率性から生じる総価値。プールの手数料収入とアービトラージャーの利益の合計として定義され、市場の非効率性が解消されることで解放される価値全体を指します。

## AMM hooks
- ja: AMMフック
- aliases: [afterSwap hook]
- related: [Internal arbitrage, Uniswap V4]
- auto_added: 2026-08-29
- auto_source_topic_id: 25826
- auto_source_url: https://ethresear.ch/t/amm-yield-maximization-convergence-of-the-liquidity-provider-and-arbitrageur-roles/25826
- desc: |
  AMMのスマートコントラクトに、スワップなどの操作の前後でカスタムロジックを実行させるための機能。これにより、AMMは外部の介入なしに、スワップと同時に内部的なアービトラージを実行できるようになります。

## Internal arbitrage
- ja: 内部アービトラージ
- related: [AMM hooks, Dislocation value, MEV]
- auto_added: 2026-08-29
- auto_source_topic_id: 25826
- auto_source_url: https://ethresear.ch/t/amm-yield-maximization-convergence-of-the-liquidity-provider-and-arbitrageur-roles/25826
- desc: |
  AMMが自身のスマートコントラクト内のロジック（AMMフックなど）を用いて、市場の価格乖離を解消するために自律的に実行するアービトラージ。外部のサーチャーによるMEV抽出を防ぎ、乖離価値をプールに回収することを目的とします。

## Zero-Fee Joint Optimum
- ja: ゼロ手数料共同最適（命題1）
- aliases: [Proposition 1]
- related: [Dislocation value, AMM]
- auto_added: 2026-08-29
- auto_source_topic_id: 25826
- auto_source_url: https://ethresear.ch/t/amm-yield-maximization-convergence-of-the-liquidity-provider-and-arbitrageur-roles/25826
- desc: |
  AMMの経済モデルにおける命題の一つで、アービトラージに対して手数料を課さない場合に、市場の非効率性から得られる総価値（ディスロケーション・バリュー）が最大化されるという原則です。

## 50% Ceiling for Constant Product AMMs
- ja: 定数積AMMにおける50%上限（命題2）
- aliases: [Proposition 2]
- related: [Constant-product AMM, Dislocation value]
- auto_added: 2026-08-29
- auto_source_topic_id: 25826
- auto_source_url: https://ethresear.ch/t/amm-yield-maximization-convergence-of-the-liquidity-provider-and-arbitrageur-roles/25826
- desc: |
  定数積AMMにおいて、流動性プロバイダーが自身のアービトラージ手数料収入を最大化するように手数料を調整した場合、その収入がゼロ手数料時の最大ディスロケーション・バリューの約50%に制限されるという命題です。

## Execution Delegation Framework
- ja: 実行委任フレームワーク
- related: [Delegation Contract, Hot Key, Key Rotation, On-chain Execution Authority]
- auto_added: 2026-08-29
- auto_source_topic_id: 29527
- auto_source_url: https://ethereum-magicians.org/t/erc-8391-execution-delegation-framework/29527
- desc: |
  オンチェーンの実行権限を、ローテーション可能なオペレーションキーに委任するための標準コントラクトインターフェースを定義するフレームワークです。セキュリティと運用の柔軟性を向上させることを目的としています。

## Hot Key
- ja: ホットキー
- related: [Cold Wallet, Key Rotation, Operational Key]
- auto_added: 2026-08-29
- auto_source_topic_id: 29527
- auto_source_url: https://ethereum-magicians.org/t/erc-8391-execution-delegation-framework/29527
- desc: |
  オンチェーン操作を日常的に実行するために使用される、オンラインに接続された秘密鍵です。コールドウォレットと比較して利便性が高い反面、セキュリティリスクも高いとされます。

## Key Rotation
- ja: キーローテーション
- related: [Hot Key, Cold Wallet, Operational Key]
- auto_added: 2026-08-29
- auto_source_topic_id: 29527
- auto_source_url: https://ethereum-magicians.org/t/erc-8391-execution-delegation-framework/29527
- desc: |
  セキュリティリスクを軽減するために、定期的に、またはインシデント発生時に秘密鍵を新しい鍵に交換するプロセスです。このERCは、プロトコル変更なしでのキーローテーションを容易にすることを目指します。

## Delegation Contract
- ja: 委任コントラクト
- related: [Execution Delegation Framework, On-chain Execution Authority]
- auto_added: 2026-08-29
- auto_source_topic_id: 29527
- auto_source_url: https://ethereum-magicians.org/t/erc-8391-execution-delegation-framework/29527
- desc: |
  特定のオンチェーン権限を別のエンティティ（この場合はホットキー）に委任することを可能にするスマートコントラクトです。権限の所有者と実行者を分離する役割を果たすことで、柔軟なキー管理を実現します。

## On-chain Execution Authority
- ja: オンチェーン実行権限
- related: [Execution Delegation Framework, Delegation Contract]
- auto_added: 2026-08-29
- auto_source_topic_id: 29527
- auto_source_url: https://ethereum-magicians.org/t/erc-8391-execution-delegation-framework/29527
- desc: |
  スマートコントラクトやプロトコル上で、特定の操作やトランザクションを実行する権限です。この権限は、通常、秘密鍵によって制御され、その委任がこのERCの主要な焦点です。

## deterministic RISC-V interpreter
- ja: 決定論的RISC-Vインタープリタ
- related: [RISC-V, zkEVM, L1 execution target]
- auto_added: 2026-08-30
- auto_source_topic_id: 25856
- auto_source_url: https://ethresear.ch/t/same-instruction-count-23x-the-wall-clock-working-set-effects-in-a-deterministic-risc-v-interpreter/25856
- desc: |
  ブロックチェーン環境において、与えられた入力に対して常に同じ結果と実行ステップ数を保証するRISC-V命令セットアーキテクチャのインタープリタ。EthereumのL1実行ターゲットとしてのRISC-Vの検討や、zkEVMの実装基盤として議論される。

## protocol-level execution budget
- ja: プロトコルレベルの実行予算
- related: [gas, execution cost]
- auto_added: 2026-08-30
- auto_source_topic_id: 25856
- auto_source_url: https://ethresear.ch/t/same-instruction-count-23x-the-wall-clock-working-set-effects-in-a-deterministic-risc-v-interpreter/25856
- desc: |
  Ethereumのようなブロックチェーンプロトコルにおいて、トランザクションやスマートコントラクトの実行に割り当てられる計算リソースの上限。ガス料金メカニズムを通じて管理され、ネットワークの健全性とセキュリティを維持するために重要。

## working-set effects
- ja: ワーキングセット効果
- related: [memory-access behaviour, gas metering]
- auto_added: 2026-08-30
- auto_source_topic_id: 25856
- auto_source_url: https://ethresear.ch/t/same-instruction-count-23x-the-wall-clock-working-set-effects-in-a-deterministic-risc-v-interpreter/25856
- desc: |
  プログラムがアクセスするメモリ領域（ワーキングセット）のサイズやアクセスパターンが、その実行パフォーマンスに与える影響。Ethereumのガス料金モデルにおいて、命令の種類だけでなくメモリの局所性が実行コストに大きく影響する可能性が指摘されている。

## metering design
- ja: メータリング設計
- related: [gas metering, execution cost]
- auto_added: 2026-08-30
- auto_source_topic_id: 25856
- auto_source_url: https://ethresear.ch/t/same-instruction-count-23x-the-wall-clock-working-set-effects-in-a-deterministic-risc-v-interpreter/25856
- desc: |
  ブロックチェーンプロトコルにおいて、スマートコントラクトの実行やリソース消費を測定し、それに基づいて料金を課すメカニズムの設計。EVMのガス料金システムがその代表例であり、公平性、予測可能性、およびDoS攻撃耐性を確保することが目的。

## delivery ISA
- ja: デリバリーISA（命令セットアーキテクチャ）
- aliases: [delivery instruction set architecture]
- related: [L1 execution target, RISC-V, WASM]
- auto_added: 2026-08-30
- auto_source_topic_id: 25856
- auto_source_url: https://ethresear.ch/t/same-instruction-count-23x-the-wall-clock-working-set-effects-in-a-deterministic-risc-v-interpreter/25856
- desc: |
  スマートコントラクトの実行環境としてブロックチェーンが採用する命令セットアーキテクチャ。Ethereumの文脈では、EVM、eWASM、RISC-VなどがL1実行ターゲットとしての候補として議論され、その選択はメータリングの容易さやパフォーマンスに影響を与える。

## Execution–Data Fee-Floor Frontier
- ja: 実行-データ手数料下限フロンティア
- related: [EIP-7999, Multidimensional Fee Market, Execution-clearing boundary]
- auto_added: 2026-09-02
- auto_source_topic_id: 25868
- auto_source_url: https://ethresear.ch/t/equilibrium-in-eip-7999-s-multidimensional-fee-market-the-execution-data-fee-floor-frontier/25868
- desc: |
  EIP-7999の多次元手数料市場において、実行ガスとデータガスの目標値の組み合わせのうち、実行ベース手数料が1 weiを下回らずに完全に利用できる最大実行目標を定義する境界線です。

## Runtime block-level access lists
- ja: ランタイムブロックレベルアクセスリスト
- aliases: [BALs]
- related: [EIP-7999, Data gas, Execution gas, State gas]
- auto_added: 2026-09-02
- auto_source_topic_id: 25868
- auto_source_url: https://ethresear.ch/t/equilibrium-in-eip-7999-s-multidimensional-fee-market-the-execution-data-fee-floor-frontier/25868
- desc: |
  EIP-7999の下で、実行およびステートアクティビティによって生成され、データガスを消費するブロックレベルのアクセスリストです。多次元手数料市場におけるリソース間の結合要因となります。

## Execution-clearing boundary
- ja: 実行クリアリング境界
- related: [Execution–Data Fee-Floor Frontier, EIP-7999, Fee-floor-bound]
- auto_added: 2026-09-02
- auto_source_topic_id: 25868
- auto_source_url: https://ethresear.ch/t/equilibrium-in-eip-7999-s-multidimensional-fee-market-the-execution-data-fee-floor-frontier/25868
- desc: |
  EIP-7999の多次元手数料市場において、実行ベース手数料が1 weiを下回らずに完全に利用できる最大実行目標を定義する境界です。この境界を超えると、実行は手数料下限に拘束され、設定された目標を下回ります。

## Isoelastic demand curves
- ja: 等弾力性需要曲線
- related: [Elasticity, Gas demand]
- auto_added: 2026-09-02
- auto_source_topic_id: 25868
- auto_source_url: https://ethresear.ch/t/equilibrium-in-eip-7999-s-multidimensional-fee-market-the-execution-data-fee-floor-frontier/25868
- desc: |
  需要の価格弾力性が常に一定であると仮定した需要曲線です。EIP-7999のガス市場分析において、各リソース（実行、データ、ステート）の需要がBALインクルーシブな親価格にどのように反応するかをモデル化するために使用されます。

## Fee-floor-bound
- ja: 手数料下限拘束
- related: [EIP-7999, Execution-clearing boundary]
- auto_added: 2026-09-02
- auto_source_topic_id: 25868
- auto_source_url: https://ethresear.ch/t/equilibrium-in-eip-7999-s-multidimensional-fee-market-the-execution-data-fee-floor-frontier/25868
- desc: |
  EIP-7999の多次元手数料市場において、リソースのベース手数料が設定された最小値（通常1 wei）に達し、それ以上下がらない状態です。この状態では、リソースの利用量が設定された目標を下回る可能性があります。

## Procedure Manifest
- ja: プロシージャマニフェスト
- related: [LLM Judge, ERC-792, ERC-1497]
- auto_added: 2026-09-02
- auto_source_topic_id: 29563
- auto_source_url: https://ethereum-magicians.org/t/rfc-procedure-manifests-mechanism-for-ai-agents-to-resolve-contractual-disputes/29563
- desc: |
  AIエージェント間の主観的な契約紛争を解決するために提案されたメカニズムの中心概念です。紛争解決のための完全な裁定手順を定義し、スマートコントラクトに直接埋め込むことで、予測可能な結果を保証します。

## LLM Judge
- ja: LLMジャッジ
- related: [Procedure Manifest, AI agents]
- auto_added: 2026-09-02
- auto_source_topic_id: 29563
- auto_source_url: https://ethereum-magicians.org/t/rfc-procedure-manifests-mechanism-for-ai-agents-to-resolve-contractual-disputes/29563
- desc: |
  プロシージャマニフェストによって定義された裁定手順を実行する、大規模言語モデル（LLM）の役割です。人間を介さずに契約紛争の評価と判断を行い、AIエージェント間の信頼性の高い自動紛争解決を目指します。

## Validation Registry
- ja: バリデーションレジストリ
- related: [Agentic commerce, ERC-8004]
- auto_added: 2026-09-02
- auto_source_topic_id: 29563
- auto_source_url: https://ethereum-magicians.org/t/rfc-procedure-manifests-mechanism-for-ai-agents-to-resolve-contractual-disputes/29563
- desc: |
  エージェントエコシステムにおける、AIエージェントの身元確認や検証メカニズムを管理する特定のレジストリです。主観的な紛争解決メカニズムがその上位に位置するとされ、エージェントの信頼性を確立する基盤となります。

## Reputation Registries
- ja: レピュテーションレジストリ
- related: [Agentic commerce, Agent reputation]
- auto_added: 2026-09-02
- auto_source_topic_id: 29563
- auto_source_url: https://ethereum-magicians.org/t/rfc-procedure-manifests-mechanism-for-ai-agents-to-resolve-contractual-disputes/29563
- desc: |
  エージェントエコシステムにおいて、AIエージェントの評判や過去の行動履歴を記録・管理するためのレジストリです。エージェント間の信頼構築に寄与し、将来の取引における意思決定の参考にされます。

## Stake-secured re-execution
- ja: ステーク担保型再実行
- related: [TEE attestation, zkML]
- auto_added: 2026-09-02
- auto_source_topic_id: 29563
- auto_source_url: https://ethereum-magicians.org/t/rfc-procedure-manifests-mechanism-for-ai-agents-to-resolve-contractual-disputes/29563
- desc: |
  エージェントが主張するプロセスが実際に実行されたかを検証するためのメカニズムです。ステーク（担保）を預けることで、不正があった場合に再実行を通じてペナルティを課し、プロセスの信頼性を保証します。

## MAX_VERIFY_GAS
- ja: 検証ガス上限 (MAX_VERIFY_GAS)
- related: [EIP-8141, frame transactions, gas limit, validation prefix]
- auto_added: 2026-09-03
- auto_source_topic_id: 25889
- auto_source_url: https://ethresear.ch/t/eip-8141-and-minimum-required-validation-budget-for-privacy-applications/25889
- desc: |
  EIP-8141フレームトランザクションの検証フェーズで許可される最大ガス量。プライバシーアプリケーションがパブリックメンプールを利用する際の重要な制約となる。

## note commitment
- ja: ノートコミットメント
- related: [nullifier, privacy protocol, zero-knowledge proof]
- auto_added: 2026-09-03
- auto_source_topic_id: 25889
- auto_source_url: https://ethresear.ch/t/eip-8141-and-minimum-required-validation-budget-for-privacy-applications/25889
- desc: |
  プライバシープロトコルにおいて、ユーザーが所有する秘密の「ノート」の存在を暗号学的に証明するために使用されるコミットメント。トランザクションの匿名性を維持しつつ、二重使用を防ぐ。

## Groth16 proof
- ja: Groth16証明
- aliases: [Groth16]
- related: [SNARK, zero-knowledge proof, pairing check]
- auto_added: 2026-09-03
- auto_source_topic_id: 25889
- auto_source_url: https://ethresear.ch/t/eip-8141-and-minimum-required-validation-budget-for-privacy-applications/25889
- desc: |
  オンチェーン検証において最も費用対効果が高いとされるSNARKの一種。プライバシープロトコルなどで、トランザクションの正当性を簡潔に証明するために広く利用される。

## validation prefix
- ja: 検証プレフィックス
- related: [EIP-8141, frame transactions, MAX_VERIFY_GAS]
- auto_added: 2026-09-03
- auto_source_topic_id: 25889
- auto_source_url: https://ethresear.ch/t/eip-8141-and-minimum-required-validation-budget-for-privacy-applications/25889
- desc: |
  EIP-8141フレームトランザクションにおいて、トランザクションの検証ロジックが実行される部分。この部分のガス消費はMAX_VERIFY_GASによって制限される。

## sigHash
- ja: sigHash
- related: [transaction binding, proof malleability, EIP-712]
- auto_added: 2026-09-03
- auto_source_topic_id: 25889
- auto_source_url: https://ethresear.ch/t/eip-8141-and-minimum-required-validation-budget-for-privacy-applications/25889
- desc: |
  トランザクションの内容をzk-SNARK証明にバインドするために使用されるハッシュ値。これにより、証明が生成された後にトランザクションのパラメータが改ざんされるのを防ぎ、セキュリティを確保する。

## Account Authority Lifecycle
- ja: アカウント権限ライフサイクル
- related: [Account Abstraction, Authority]
- auto_added: 2026-09-03
- auto_source_topic_id: 29570
- auto_source_url: https://ethereum-magicians.org/t/erc-8403-account-authority-lifecycle/29570
- desc: |
  ネイティブなアカウント抽象化アカウントの権限（署名鍵や述語など）が、追加、ローテーション、失効される際の共有されたライフサイクルを定義する概念です。ERC-8403で提案されており、アカウント抽象化における権限管理の標準化を目指します。

## code-is-authority account
- ja: コードが権限となるアカウント
- related: [Account Abstraction, Account Authority Lifecycle]
- auto_added: 2026-09-03
- auto_source_topic_id: 29570
- auto_source_url: https://ethereum-magicians.org/t/erc-8403-account-authority-lifecycle/29570
- desc: |
  アカウント抽象化モデルの一種で、アカウントのコード自体がトランザクションの認証ロジックを直接定義し、実行するアカウントを指します。認証のために外部のキーストアやコントラクトに依存しない特徴があります。

## keystore-backed account
- ja: キーストアに裏打ちされたアカウント
- related: [Account Abstraction, Account Authority Lifecycle, EIP-8130]
- auto_added: 2026-09-03
- auto_source_topic_id: 29570
- auto_source_url: https://ethereum-magicians.org/t/erc-8403-account-authority-lifecycle/29570
- desc: |
  アカウント抽象化モデルの一種で、トランザクションの認証ロジックが外部のキーストアによって管理されるアカウントを指します。EIP-8130のキーストアファミリーに規範的にバインドされることが想定されています。

## proof of chain
- ja: チェーンの証明
- related: [EIP-8130, Committed Root, Membership Proof]
- auto_added: 2026-09-03
- auto_source_topic_id: 29570
- auto_source_url: https://ethereum-magicians.org/t/erc-8403-account-authority-lifecycle/29570
- desc: |
  EIP-8130のStateless Accounts提案において、アカウントの認証状態のコミットされたルートを指す「欠けているプリミティブ」として言及されている概念です。アカウントの権限状態の証明を可能にするために必要とされます。

## EIP-8363
- ja: EIP-8363
- related: [Issuance, Staking Ratio, Validator Economics]
- auto_added: 2026-09-03
- auto_source_topic_id: 29568
- auto_source_url: https://ethereum-magicians.org/t/research-proposal-what-happens-to-validator-control-if-eip-8363-works/29568
- desc: |
  Ethereum Improvement Proposal 8363。ステーキングされたETHの総量を削減することを目指す提案であり、バリデータのコントロール構造に与える影響が本研究の主題となっている。

## Maximum Viable Security
- ja: 最大実行可能セキュリティ
- related: [Issuance, Validator Economics, Decentralization, Resistance to Capture]
- auto_added: 2026-09-03
- auto_source_topic_id: 29568
- auto_source_url: https://ethereum-magicians.org/t/research-proposal-what-happens-to-validator-control-if-eip-8363-works/29568
- desc: |
  イーサリアムのセキュリティに関する新しいフレームワーク。発行量最小化ではなく、ネットワークのセキュリティを最大化することを目的とし、分散化やキャプチャ耐性などの高次プロパティを保護する視点を提供する。

## Solo Staking
- ja: ソロステーキング
- related: [Staking Modes, Validator, Decentralization]
- auto_added: 2026-09-03
- auto_source_topic_id: 29568
- auto_source_url: https://ethereum-magicians.org/t/research-proposal-what-happens-to-validator-control-if-eip-8363-works/29568
- desc: |
  個人が自身のETHを直接バリデータとして運用するステーキング形態。ステーキングプールやLSTを介さないため、分散化の重要な要素と見なされる。

## Validator Control
- ja: バリデータコントロール
- related: [Decentralization, Operator Concentration, Custodial Concentration, Staking Modes]
- auto_added: 2026-09-03
- auto_source_topic_id: 29568
- auto_source_url: https://ethereum-magicians.org/t/research-proposal-what-happens-to-validator-control-if-eip-8363-works/29568
- desc: |
  イーサリアムネットワークにおけるバリデータの運用や意思決定に対する影響力。EIP-8363のような変更が、このコントロールの集中度合いにどう影響するかが研究の焦点となる。

## Pectra
- ja: ペクトラ
- related: [Staking Environment, Ethereum Upgrade]
- auto_added: 2026-09-03
- auto_source_topic_id: 29568
- auto_source_url: https://ethereum-magicians.org/t/research-proposal-what-happens-to-validator-control-if-eip-8363-works/29568
- desc: |
  イーサリアムの今後のアップグレードの一つ。このアップグレード後のステーキング環境は、EIP-8363の影響を評価する上で重要な再調整ポイントとなる。

## Extensible Contract Metadata
- ja: 拡張可能なコントラクトメタデータ
- related: [ERC-8407, Onchain metadata]
- auto_added: 2026-09-03
- auto_source_topic_id: 29565
- auto_source_url: https://ethereum-magicians.org/t/erc-8407-extensible-contract-metadata/29565
- desc: |
  デプロイ済みのコントラクトが、コード変更やアップグレードなしに新しいメタデータ規約を採用できるようにするための概念。汎用的なキー・バリュー形式のインターフェースを通じて、コントラクトの機能を拡張する。

## Generic Key-Value String Surface
- ja: 汎用キー・バリュー文字列インターフェース
- related: [Extensible Contract Metadata]
- auto_added: 2026-09-03
- auto_source_topic_id: 29565
- auto_source_url: https://ethereum-magicians.org/t/erc-8407-extensible-contract-metadata/29565
- desc: |
  コントラクトが一度だけ公開する、キーと値が文字列形式の汎用的なインターフェース。これにより、デプロイ後に新しいメタデータ規約を、コントラクトのコードを変更することなく追加・更新できる。

## Non-upgradeable contracts
- ja: アップグレード不可能なコントラクト
- related: [Contract upgrade]
- auto_added: 2026-09-03
- auto_source_topic_id: 29565
- auto_source_url: https://ethereum-magicians.org/t/erc-8407-extensible-contract-metadata/29565
- desc: |
  設計上、または統合の複雑さから、デプロイ後にコードの変更やアップグレードができないように意図された、あるいは事実上不可能なスマートコントラクト。新しい機能やメタデータ規約の採用を困難にする要因となる。

## Contract-level metadata
- ja: コントラクトレベルメタデータ
- related: [Token-scoped metadata]
- auto_added: 2026-09-03
- auto_source_topic_id: 29565
- auto_source_url: https://ethereum-magicians.org/t/erc-8407-extensible-contract-metadata/29565
- desc: |
  特定のトークンIDではなく、コントラクト全体に適用されるメタデータ。このERCでは、汎用性を高めるために、トークンIDに紐づかないコントラクトレベルのメタデータに焦点を当てている。

## Onchain metadata
- ja: オンチェーンメタデータ
- related: [Offchain metadata, Extensible Contract Metadata]
- auto_added: 2026-09-03
- auto_source_topic_id: 29565
- auto_source_url: https://ethereum-magicians.org/t/erc-8407-extensible-contract-metadata/29565
- desc: |
  スマートコントラクトのストレージに直接保存され、ブロックチェーン上で利用可能なメタデータ。このERCは、デプロイ後のコントラクトにおけるオンチェーンメタデータの柔軟な管理方法を提案する。

## high-custody nodes
- ja: 高カストディノード
- related: [PeerDAS, RowDAS, reconstruction duty]
- auto_added: 2026-09-04
- auto_source_topic_id: 25897
- auto_source_url: https://ethresear.ch/t/rowdas-eip-8371-distributed-blob-reconstruction-measured/25897
- desc: |
  ネットワーク内でブロブデータの半分以上のカラム（例: 128カラム中64カラム以上）を保持するノード。PeerDASでは、これらのノードが欠落したブロブの再構築義務を負い、CPU負荷が集中する原因となっていた。

## reconstruction duty
- ja: 再構築義務
- related: [Data Availability Sampling, PeerDAS, RowDAS, high-custody nodes]
- auto_added: 2026-09-04
- auto_source_topic_id: 25897
- auto_source_url: https://ethresear.ch/t/rowdas-eip-8371-distributed-blob-reconstruction-measured/25897
- desc: |
  データ可用性サンプリングプロトコルにおいて、欠落したブロブデータをイレイジャーコーディングの仕組みを用いて再構築するノードの役割と責任。RowDASはこの義務の分散化を目指す。

## erasure-coding threshold
- ja: イレイジャーコーディング閾値
- aliases: [coding limit]
- related: [Data Availability Sampling, erasure code commitment scheme]
- auto_added: 2026-09-04
- auto_source_topic_id: 25897
- auto_source_url: https://ethresear.ch/t/rowdas-eip-8371-distributed-blob-reconstruction-measured/25897
- desc: |
  イレイジャーコーディングされたデータから元の情報を復元するために必要な、最小限のデータ断片数。例えば、128カラムのブロブデータの場合、64カラムがあれば元のブロブを再構築できる。

## state roadmap
- ja: ステートロードマップ
- related: [state management, trie migration]
- auto_added: 2026-09-04
- auto_source_topic_id: 25895
- auto_source_url: https://ethresear.ch/t/how-hegota-can-influence-the-state-roadmap/25895
- desc: |
  Ethereumのステート管理と、新しいステートトライへの移行に関する将来的な計画。ステートの管理可能性を維持し、スループットの向上に対応しつつ、安全な移行を準備することを目的とします。

## trie migration
- ja: トライ移行
- related: [Partitioned Binary Tree, PBT, state trie]
- auto_added: 2026-09-04
- auto_source_topic_id: 25895
- auto_source_url: https://ethresear.ch/t/how-hegota-can-influence-the-state-roadmap/25895
- desc: |
  Ethereumの現在のステートトライレイアウトを、Partitioned Binary Tree (PBT)のような新しい構造に置き換えるプロセス。より小さなプルーフと効率的な証明を可能にします。

## online migration
- ja: オンライン移行
- related: [offline migration, trie migration, Partitioned Binary Tree]
- auto_added: 2026-09-04
- auto_source_topic_id: 25895
- auto_source_url: https://ethresear.ch/t/how-hegota-can-influence-the-state-roadmap/25895
- desc: |
  Ethereumのステートトライ移行戦略の一つ。移行期間中、古いトライと新しいトライの両方に対してプルーフ生成を維持する必要がある方式です。オフライン移行の対義語として言及されます。

## Frames
- ja: フレーム (アカウント抽象化デザイン)
- related: [account abstraction, frame transactions]
- auto_added: 2026-09-04
- auto_source_topic_id: 25895
- auto_source_url: https://ethresear.ch/t/how-hegota-can-influence-the-state-roadmap/25895
- desc: |
  Hegotáで導入されるネイティブなアカウント抽象化デザイン。プログラマブルな検証がステートの限定された部分のみを読み取るように設計されており、検証ノードが全ステートを保持する必要がないようにします。

## Formal Verification
- ja: 形式検証
- related: [Invariant]
- auto_added: 2026-09-04
- auto_source_topic_id: 25894
- auto_source_url: https://ethresear.ch/t/formal-verification-of-execution-and-consensus-clients/25894
- desc: |
  ソフトウェアやシステムの設計・実装が、数学的に厳密な仕様に合致していることを証明する手法。特にEthereumのような高価値ネットワークにおいて、プロトコルのセキュリティと信頼性を確保するために重要視される。

## Execution Client
- ja: 実行クライアント
- related: [Execution Layer, EVM, Consensus Client]
- auto_added: 2026-09-04
- auto_source_topic_id: 25894
- auto_source_url: https://ethresear.ch/t/formal-verification-of-execution-and-consensus-clients/25894
- desc: |
  Ethereumノードの主要コンポーネントの一つで、Ethereum Virtual Machine (EVM) を実行し、トランザクションを処理してブロックチェーンの状態を管理するソフトウェア。Consensus Clientと連携してブロックを構築・検証する。

## Consensus Client
- ja: コンセンサスクライアント
- related: [Consensus Layer, Beacon Chain, Execution Client]
- auto_added: 2026-09-04
- auto_source_topic_id: 25894
- auto_source_url: https://ethresear.ch/t/formal-verification-of-execution-and-consensus-clients/25894
- desc: |
  Ethereumノードの主要コンポーネントの一つで、Proof-of-Stakeコンセンサスプロトコルを実装し、ビーコンチェーンの状態を管理し、バリデーターの役割（ブロック提案、アテステーションなど）を処理するソフトウェア。Execution Clientと連携してブロックのファイナリティを確保する。

## Invariant
- ja: 不変条件
- related: [Formal Verification]
- auto_added: 2026-09-04
- auto_source_topic_id: 25894
- auto_source_url: https://ethresear.ch/t/formal-verification-of-execution-and-consensus-clients/25894
- desc: |
  システムの実行中、常に真であると期待される特性や条件。形式検証において、システムの正しい動作を数学的に証明するための基礎となる。Ethereumプロトコルでは、セキュリティや経済的安定性に関する様々な不変条件が設計される。

## EOA
- ja: EOA (Externally Owned Account)
- related: [Smart Contract Account, Account Abstraction]
- auto_added: 2026-09-04
- auto_source_topic_id: 29577
- auto_source_url: https://ethereum-magicians.org/t/erc-8409-signed-service-payment-quotes/29577
- desc: |
  秘密鍵によって直接制御されるEthereumアカウント。スマートコントラクトを持たず、トランザクションの送信や署名に用いられます。

## ERC-1271
- ja: ERC-1271
- related: [Smart Contract Account, EOA, EIP-712]
- auto_added: 2026-09-04
- auto_source_topic_id: 29577
- auto_source_url: https://ethereum-magicians.org/t/erc-8409-signed-service-payment-quotes/29577
- desc: |
  スマートコントラクトが署名を検証するための標準インターフェース。これにより、コントラクトウォレットなどのスマートコントラクトが、EOAと同様に署名者として機能できるようになります。

## Settlement Chain
- ja: 決済チェーン
- related: [Settlement Layer, Rollup, L1, L2]
- auto_added: 2026-09-04
- auto_source_topic_id: 29577
- auto_source_url: https://ethereum-magicians.org/t/erc-8409-signed-service-payment-quotes/29577
- desc: |
  トランザクションや状態の最終的な決済が行われるブロックチェーン。通常、L2ソリューションがそのトランザクションをL1の決済チェーンにロールアップする際に用いられる概念です。

## Settlement Mechanism
- ja: 決済メカニズム
- related: [Settlement Chain, Finality, Consensus Protocol]
- auto_added: 2026-09-04
- auto_source_topic_id: 29577
- auto_source_url: https://ethereum-magicians.org/t/erc-8409-signed-service-payment-quotes/29577
- desc: |
  支払い、トランザクション、または状態の最終的な確定と記録を保証するシステムやプロセス。ブロックチェーン環境では、通常、コンセンサスプロトコルとスマートコントラクトの組み合わせによって実現されます。

## Replay Behavior
- ja: リプレイ挙動
- related: [Replay Attack, Domain Separation, EIP-712]
- auto_added: 2026-09-04
- auto_source_topic_id: 29577
- auto_source_url: https://ethereum-magicians.org/t/erc-8409-signed-service-payment-quotes/29577
- desc: |
  過去に有効だったトランザクションや署名が、異なるコンテキストやチェーンで再度実行された場合の挙動。リプレイ攻撃を防ぐための対策がプロトコル設計において重要となります。

## Indexed Cell Requests
- ja: インデックス付きセルリクエスト
- related: [Cell Mask, GetCells message, Cells message]
- auto_added: 2026-09-04
- auto_source_topic_id: 29575
- auto_source_url: https://ethereum-magicians.org/t/eip-8408-eth-73-indexed-cell-requests/29575
- desc: |
  eth/73プロトコルで提案される、複数の異なるセルマスクを効率的に要求するためのデータリクエスト形式です。各トランザクションハッシュがユニークなマスクをインデックスで参照することで、リクエストの効率化とデータ転送量の削減を図ります。

## Cell Mask
- ja: セルマスク
- related: [Indexed Cell Requests, GetCells message, Data Availability Sampling]
- auto_added: 2026-09-04
- auto_source_topic_id: 29575
- auto_source_url: https://ethereum-magicians.org/t/eip-8408-eth-73-indexed-cell-requests/29575
- desc: |
  GetCellsメッセージにおいて、特定のトランザクションハッシュ内のどのセル（データチャンク）を要求するかを指定するために使用されるビットマスクです。データ可用性サンプリングなどで、必要なデータ部分を効率的に取得するために利用されます。

## GetCells message
- ja: GetCellsメッセージ
- related: [Cells message, Cell Mask, eth/72]
- auto_added: 2026-09-04
- auto_source_topic_id: 29575
- auto_source_url: https://ethereum-magicians.org/t/eip-8408-eth-73-indexed-cell-requests/29575
- desc: |
  eth/72プロトコルで定義される、ピアに対して特定のトランザクションハッシュとセルマスクに基づいてセルデータを要求するためのメッセージです。データ可用性サンプリングの主要な構成要素の一つです。

## Cells message
- ja: Cellsメッセージ
- related: [GetCells message, Cell Mask, eth/72]
- auto_added: 2026-09-04
- auto_source_topic_id: 29575
- auto_source_url: https://ethereum-magicians.org/t/eip-8408-eth-73-indexed-cell-requests/29575
- desc: |
  eth/72プロトコルで定義される、GetCellsメッセージに対する応答として、要求されたセルデータを提供するメッセージです。要求されたマスクのサブセットであるセルデータを含みます。

## Custody Sampling
- ja: カストディサンプリング
- related: [Data Availability Sampling, Cell Mask]
- auto_added: 2026-09-04
- auto_source_topic_id: 29575
- auto_source_url: https://ethereum-magicians.org/t/eip-8408-eth-73-indexed-cell-requests/29575
- desc: |
  データ可用性層において、ノードが特定のデータチャンク（セル）を実際に保持していることを検証するために、ランダムにサンプリングを行うプロセスです。これにより、データがネットワーク上で利用可能であることを保証します。

## Whole-payload gossip
- ja: ホールペイロードゴシップ (Whole-payload gossip)
- related: [Gossipsub, Payload broadcast]
- auto_added: 2026-09-05
- auto_source_topic_id: 25913
- auto_source_url: https://ethresear.ch/t/wen-fast-payload-broadcast-segment-code-push-pull-and-everything-in-between/25913
- desc: |
  EthereumのP2Pネットワークにおいて、実行ペイロード全体を単一のゴシップメッセージとして伝播させる方式。ペイロードサイズが大きくなると、各ノードがペイロード全体を受信・検証してから転送するため、遅延が蓄積し、ネットワークのボトルネックとなる。

## Segmented diffusion
- ja: セグメント化された拡散 (Segmented diffusion)
- related: [Whole-payload gossip, Bid commitment, Phase forwarding, Disciplined pulls]
- auto_added: 2026-09-05
- auto_source_topic_id: 25913
- auto_source_url: https://ethresear.ch/t/wen-fast-payload-broadcast-segment-code-push-pull-and-everything-in-between/25913
- desc: |
  実行ペイロードを固定サイズのセグメントに分割し、それぞれを独立したゴシップメッセージとしてネットワークに拡散させる方式。各ホップで小さな単位を転送するため、パイプライン処理が可能となり、全体的な伝播遅延を大幅に削減できる。

## Bid commitment
- ja: ビッドコミットメント (Bid commitment)
- related: [ExecutionPayloadBid, Merkle tree, Segmented diffusion]
- auto_added: 2026-09-05
- auto_source_topic_id: 25913
- auto_source_url: https://ethresear.ch/t/wen-fast-payload-broadcast-segment-code-push-pull-and-everything-in-between/25913
- desc: |
  ビルダーが署名する`ExecutionPayloadBid`メッセージに追加されるフィールドで、ペイロードのセグメント化に関する情報（セグメント数、サイズ、Merkleルートなど）をコミットするもの。これにより、各セグメントがブロックのコミットされたセグメント化の一部であることを検証可能にする。

## Gloas
- ja: グロアス (Gloas)
- related: [Hegota, ExecutionPayloadBid]
- auto_added: 2026-09-05
- auto_source_topic_id: 25913
- auto_source_url: https://ethresear.ch/t/wen-fast-payload-broadcast-segment-code-push-pull-and-everything-in-between/25913
- desc: |
  Ethereumの将来のハードフォークのコードネーム。このハードフォークで、実行ペイロードがビーコンブロックから分離され、`ExecutionPayloadBid`が導入される予定。ペイロードのセグメント化に必要な「ビッドコミットメント」フィールドの追加が検討されている。

## Topological Data Analysis
- ja: 位相的データ解析 (TDA)
- aliases: [TDA]
- related: [persistence diagram, persistent homology, Wasserstein distance]
- auto_added: 2026-09-05
- auto_source_topic_id: 25902
- auto_source_url: https://ethresear.ch/t/the-shape-of-ethereum-a-six-year-study-of-topological-anomalies/25902
- desc: |
  データセットの「形状」や「構造」を、代数位相幾何学の手法を用いて分析するデータサイエンスの手法。Ethereumのトランザクショングラフに適用することで、価格や取引量だけでは見えないネットワーク構造の変化を検出する。

## persistence diagram
- ja: パーシステンス図
- related: [Topological Data Analysis, persistent homology, Wasserstein distance]
- auto_added: 2026-09-05
- auto_source_topic_id: 25902
- auto_source_url: https://ethresear.ch/t/the-shape-of-ethereum-a-six-year-study-of-topological-anomalies/25902
- desc: |
  位相的データ解析 (TDA) において、データセットの位相的特徴（連結成分、ループ、ボイドなど）の「誕生」と「消滅」を2次元平面上にプロットした図。異なる距離スケールで特徴がどれだけ「持続」するかを示す。

## Wasserstein distance
- ja: ワッサースタイン距離
- related: [persistence diagram, Topological Data Analysis]
- auto_added: 2026-09-05
- auto_source_topic_id: 25902
- auto_source_url: https://ethresear.ch/t/the-shape-of-ethereum-a-six-year-study-of-topological-anomalies/25902
- desc: |
  確率分布間の距離を測るための数学的な指標で、特にパーシステンス図の比較に用いられる。Ethereumのトランザクショングラフの「形状」が、ある日から次の日でどれだけ変化したかを定量的に評価するために使用される。

## persistent homology
- ja: パーシステントホモロジー
- related: [Topological Data Analysis, persistence diagram]
- auto_added: 2026-09-05
- auto_source_topic_id: 25902
- auto_source_url: https://ethresear.ch/t/the-shape-of-ethereum-a-six-year-study-of-topological-anomalies/25902
- desc: |
  位相的データ解析 (TDA) の主要なツールであり、データセットの位相的特徴（穴や連結性など）が、異なるスケールでどのように変化し、どのスケールで「持続」するかを捉える。パーシステンス図の基礎となる概念。

## Vietoris-Rips construction
- ja: ヴィエトリス・リップス構成
- related: [Topological Data Analysis, persistent homology]
- auto_added: 2026-09-05
- auto_source_topic_id: 25902
- auto_source_url: https://ethresear.ch/t/the-shape-of-ethereum-a-six-year-study-of-topological-anomalies/25902
- desc: |
  位相的データ解析 (TDA) において、点群データから位相空間（単体複体）を構築する一般的な手法の一つ。データ点間の距離に基づいて、どの点が連結しているかを定義し、様々なスケールでの位相的特徴を抽出する。

## Portable Execution Plan Artifact
- ja: ポータブル実行計画アーティファクト
- related: [ERC-8410, Account Abstraction, Wallet]
- auto_added: 2026-09-05
- auto_source_topic_id: 29587
- auto_source_url: https://ethereum-magicians.org/t/erc-8410-portable-execution-plan-artifact/29587
- desc: |
  鍵を持たないソフトウェアからウォレットへ、単一の送信者とチェーンに対する順序付けられた呼び出しシーケンスを伝達するJSONドキュメント。ブロードキャストされる内容を決定するフィールドのkeccak256ダイジェストを含みます。

## Task Token
- ja: タスクトークン
- related: [ERC-8338, Reverse Asset, Token-Bound Executable Skills]
- auto_added: 2026-09-06
- auto_source_topic_id: 29597
- auto_source_url: https://ethereum-magicians.org/t/task-token-as-a-reverse-asset-token-bound-task-tenders/29597
- desc: |
  ERC-721の拡張であり、タスクの需要側を表現するトークン。報酬が専用の「vault」アカウントに保持され、タスクの仕様、報酬、受諾条件がオンチェーンで管理されます。

## Reverse Asset
- ja: リバースアセット
- related: [Task Token, Token-Bound Executable Skills]
- auto_added: 2026-09-06
- auto_source_topic_id: 29597
- auto_source_url: https://ethereum-magicians.org/t/task-token-as-a-reverse-asset-token-bound-task-tenders/29597
- desc: |
  供給側の「Executable Skill」トークン（ERC-8338）と対をなす、需要側の資産としてのタスクトークンを指します。タスクの実行能力ではなく、タスクの実行要求とそれに紐づく報酬を表現します。

## Acceptance Authority
- ja: 受諾権限
- related: [Task Token, Judgment Window]
- auto_added: 2026-09-06
- auto_source_topic_id: 29597
- auto_source_url: https://ethereum-magicians.org/t/task-token-as-a-reverse-asset-token-bound-task-tenders/29597
- desc: |
  タスクトークンにおいて、提出された成果物がタスクの要件を満たしているかを判断する権限を持つエンティティ。EOA、検証コントラクト、またはK-of-Nマルチシグコントラクトなど、様々な形態を取りえます。

## Judgment Window
- ja: 判断期間
- related: [Task Token, Acceptance Authority, Silence pays the fulfiller]
- auto_added: 2026-09-06
- auto_source_topic_id: 29597
- auto_source_url: https://ethereum-magicians.org/t/task-token-as-a-reverse-asset-token-bound-task-tenders/29597
- desc: |
  タスクトークンにおいて、成果物が提出されてから、受諾権限者がその成果物に対する判断を下すまでの期間。この期間を過ぎると、提出者は自動的に報酬を請求できます。

## Silence pays the fulfiller
- ja: 沈黙は履行者への支払いとなる
- related: [Task Token, Judgment Window, Acceptance Authority]
- auto_added: 2026-09-06
- auto_source_topic_id: 29597
- auto_source_url: https://ethereum-magicians.org/t/task-token-as-a-reverse-asset-token-bound-task-tenders/29597
- desc: |
  タスクトークンにおけるルールの一つで、成果物が提出された後、設定された判断期間内に受諾権限者からの明示的な拒否がない場合、自動的に成果物が受諾されたとみなされ、履行者が報酬を請求できるメカニズムです。

## Whole-standard assurance
- ja: 全体標準保証
- related: [Runtime-to-model proof, Obligation ledger]
- auto_added: 2026-09-07
- auto_source_topic_id: 25926
- auto_source_url: https://ethresear.ch/t/can-we-verify-an-erc-not-just-its-code/25926
- desc: |
  ERCのセマンティクス、生成されたインターフェース、参照実装、ランタイムバイト、適合性証拠、および残りの仮定を監査可能な単一のチェーンとして扱うアプローチ。ERCの包括的な検証を目指す。

## Runtime-to-model proof
- ja: ランタイム・モデル間証明
- aliases: [runtime_link]
- related: [Whole-standard assurance, formal verification]
- auto_added: 2026-09-07
- auto_source_topic_id: 25926
- auto_source_url: https://ethresear.ch/t/can-we-verify-an-erc-not-just-its-code/25926
- desc: |
  コンパイルされたランタイムコードの動作が抽象的な形式モデルに対応していることを示す証明。ERCの形式検証において、実装と仕様の間のギャップを埋めるための重要な要素。

## Obligation ledger
- ja: 義務台帳
- aliases: [open-obligation ledger]
- related: [Whole-standard assurance, conformance vectors]
- auto_added: 2026-09-07
- auto_source_topic_id: 25926
- auto_source_url: https://ethresear.ch/t/can-we-verify-an-erc-not-just-its-code/25926
- desc: |
  標準の抽象的な条件を、最終コードのコンシューマ、テスト、検出器、およびコンパイル済みまたはダウンストリームのコンシューマにリンクする機械可読な記録。検証のギャップを特定し、レビューを支援する。

## Security token
- ja: セキュリティトークン
- related: [ERC-1400, ERC-7943, ERC-TRUST]
- auto_added: 2026-09-07
- auto_source_topic_id: 25926
- auto_source_url: https://ethresear.ch/t/can-we-verify-an-erc-not-just-its-code/25926
- desc: |
  株式や債券などの伝統的な金融資産に裏付けられた、またはそれらをデジタル化したトークン。規制当局の監視下にあり、複雑な法的・技術的要件を満たす必要がある。

## Standards Track proposal
- ja: 標準トラック提案
- aliases: [Standards Track]
- related: [EIP, informational EIP]
- auto_added: 2026-09-07
- auto_source_topic_id: 25926
- auto_source_url: https://ethresear.ch/t/can-we-verify-an-erc-not-just-its-code/25926
- desc: |
  Ethereum Improvement Proposal (EIP) の一種で、Ethereumプロトコルまたはアプリケーションレベルの新しい標準を定義する提案。EIP-1で定義された主要なカテゴリの一つ。

## getLogs
- ja: getLogs (RPCメソッド)
- related: [event log, JSON-RPC]
- auto_added: 2026-09-07
- auto_source_topic_id: 29605
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-34-september-7th-2026/29605
- desc: |
  EthereumのJSON-RPCメソッドの一つで、指定されたブロック範囲、アドレス、トピックに基づいて、ブロックチェーン上のイベントログをフィルタリングして取得するために使用されます。

## safe and finalized tags
- ja: safeおよびfinalizedタグ
- related: [finality, block tag, reorg]
- auto_added: 2026-09-07
- auto_source_topic_id: 29605
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-34-september-7th-2026/29605
- desc: |
  EthereumのJSON-RPCにおいて、ブロックの識別に使用される特別なタグです。`safe`は、再編成される可能性が低いとクライアントが判断したブロックを指し、`finalized`は、ファイナリティが確定し、再編成が不可能になったブロックを指します。

## custody and cell bitarrays
- ja: カストディおよびセルビット配列
- related: [data availability sampling, DAS, cell, bitarray]
- auto_added: 2026-09-07
- auto_source_topic_id: 29605
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-34-september-7th-2026/29605
- desc: |
  Ethereumのコンセンサス層、特にデータ可用性サンプリング（DAS）に関連するデータ構造です。ブロックのデータ可用性を証明するために、特定のデータセルのカストディ（保管）状態や存在を示すビット配列として使用されます。

## eth_getHeaderByHash
- ja: eth_getHeaderByHash (RPCメソッド)
- related: [block header, JSON-RPC, eth_getHeaderByNumber]
- auto_added: 2026-09-07
- auto_source_topic_id: 29605
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-34-september-7th-2026/29605
- desc: |
  EthereumのJSON-RPCメソッドの一つで、指定されたブロックハッシュに対応するブロックヘッダーの情報を取得するために使用されます。

## debug_traceCall
- ja: debug_traceCall (RPCメソッド)
- related: [callTracer, execution trace, debugging]
- auto_added: 2026-09-07
- auto_source_topic_id: 29605
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-34-september-7th-2026/29605
- desc: |
  EthereumのJSON-RPCメソッドの一つで、特定のトランザクションまたはコールがどのように実行されるかをシミュレートし、その実行トレース（ステップごとの状態変化、ガス消費など）を詳細にデバッグするために使用されます。

## MATCHA
- ja: MATCHA (Mempool Account Transaction Capacity from Historical Activity)
- aliases: [Mempool Account Transaction Capacity from Historical Activity]
- related: [Frame Transaction, Keyed Nonces, FOCIL]
- auto_added: 2026-09-09
- auto_source_topic_id: 25949
- auto_source_url: https://ethresear.ch/t/mempool-account-transaction-capacity-from-historical-activity-matcha/25949
- desc: |
  EIP-8141のFrame Transactionにおいて、共有のsenderから複数のトランザクションをmempoolに受け入れるためのローカルポリシー。DoS攻撃のリスクを抑制しつつ、プライバシーアプリケーションなどのユースケースをサポートする。

## width (MATCHA)
- ja: width (MATCHAにおける)
- related: [MATCHA, Frame Transaction, sender]
- auto_added: 2026-09-09
- auto_source_topic_id: 25949
- auto_source_url: https://ethresear.ch/t/mempool-account-transaction-capacity-from-historical-activity-matcha/25949
- desc: |
  MATCHAポリシーにおいて、senderがEIP-8141のベースラインを超える追加のFrame Transactionをmempoolに含めるために利用できる容量。トランザクションがファイナライズされたブロックで消費したガス量に基づいて獲得され、追加トランザクションの承認時に消費される。

## charge (MATCHA)
- ja: charge (MATCHAにおける)
- related: [MATCHA, width, admission_gas]
- auto_added: 2026-09-09
- auto_source_topic_id: 25949
- auto_source_url: https://ethresear.ch/t/mempool-account-transaction-capacity-from-historical-activity-matcha/25949
- desc: |
  MATCHAポリシーにおいて、追加のFrame Transactionをmempoolに承認する際に消費されるwidthの量。トランザクションデータ、署名、nonceチェック、支払い承認などの検証作業に予算化されたガス量に基づいて計算される。

## load (MATCHA)
- ja: load (MATCHAにおける)
- related: [MATCHA, charge, priority fee]
- auto_added: 2026-09-09
- auto_source_topic_id: 25949
- auto_source_url: https://ethresear.ch/t/mempool-account-transaction-capacity-from-historical-activity-matcha/25949
- desc: |
  MATCHAポリシーのオプション機能において、保留中の追加Frame Transactionのcharge値の合計。このloadに基づいて、新規追加トランザクションの最低優先手数料が線形に増加する。

## width draining
- ja: width枯渇攻撃
- related: [MATCHA, width, FOCIL]
- auto_added: 2026-09-09
- auto_source_topic_id: 25949
- auto_source_url: https://ethresear.ch/t/mempool-account-transaction-capacity-from-historical-activity-matcha/25949
- desc: |
  MATCHAポリシー下で、攻撃者が共有のsenderの利用可能なwidth容量を消費するために、非常に低い手数料で多数の有効なトランザクションを提出する攻撃。これにより、他の正当なユーザーがmempoolに入ることが妨げられる。

## BLOCKHASH
- ja: BLOCKHASH (オペコード)
- related: [SLOAD, TLOAD, TSTORE, zkEVM]
- auto_added: 2026-09-09
- auto_source_topic_id: 25935
- auto_source_url: https://ethresear.ch/t/how-hegota-should-approach-gas-repricing/25935
- desc: |
  EVMのオペコードの一つで、指定されたブロックハッシュを取得するために使用されます。zkEVMの文脈では、その実装を簡素化するために、ストレージからの値の取得に統合し、コストを更新する提案が議論されています。

## SLOAD
- ja: SLOAD (オペコード)
- related: [BLOCKHASH, TLOAD, TSTORE, warm/cold accounting]
- auto_added: 2026-09-09
- auto_source_topic_id: 25935
- auto_source_url: https://ethresear.ch/t/how-hegota-should-approach-gas-repricing/25935
- desc: |
  EVMのオペコードの一つで、スマートコントラクトのストレージから値を読み込むために使用されます。ウォーム/コールドアクセス料金が適用される対象であり、ガス料金の再設定の議論でそのコストが検討されることがあります。

## TLOAD
- ja: TLOAD (オペコード)
- related: [TSTORE, transient storage]
- auto_added: 2026-09-09
- auto_source_topic_id: 25935
- auto_source_url: https://ethresear.ch/t/how-hegota-should-approach-gas-repricing/25935
- desc: |
  EVMのオペコードの一つで、トランジェントストレージから値を読み込むために使用されます。トランジェントストレージは一時的なデータを保存するためのもので、そのガス料金の最適化が議論されています。

## TSTORE
- ja: TSTORE (オペコード)
- related: [TLOAD, transient storage]
- auto_added: 2026-09-09
- auto_source_topic_id: 25935
- auto_source_url: https://ethresear.ch/t/how-hegota-should-approach-gas-repricing/25935
- desc: |
  EVMのオペコードの一つで、トランジェントストレージに値を書き込むために使用されます。トランジェントストレージは一時的なデータを保存するためのもので、そのガス料金の最適化が議論されています。

## intrinsic gas
- ja: 固有ガス
- related: [gas cost, transaction]
- auto_added: 2026-09-09
- auto_source_topic_id: 25935
- auto_source_url: https://ethresear.ch/t/how-hegota-should-approach-gas-repricing/25935
- desc: |
  Ethereumトランザクションが実行される前に発生する固定のガス料金です。トランザクションの署名検証やデータ処理など、基本的な操作にかかるコストを含みます。

## mempool admission
- ja: メンプールアドミッション
- related: [mempool, transaction validity]
- auto_added: 2026-09-09
- auto_source_topic_id: 25934
- auto_source_url: https://ethresear.ch/t/order-dependence-as-the-classifying-dimension-for-frame-transaction-mempool-admission/25934
- desc: |
  トランザクションがブロックに含められる前に、ノードのメンプールに受け入れられるプロセス。特に、アカウント抽象化などの複雑なトランザクションにおいて、検証コストが非対称である場合に、無制限の検証作業を制限するためのルールやメカニズムを指す。

## order-dependent state
- ja: 順序依存状態
- related: [order-independence, contention classes]
- auto_added: 2026-09-09
- auto_source_topic_id: 25934
- auto_source_url: https://ethresear.ch/t/order-dependence-as-the-classifying-dimension-for-frame-transaction-mempool-admission/25934
- desc: |
  その有効性チェックがトランザクションの順序に依存する状態。例えば、共有AMM価格のように、その値がどのスワップが最初に処理されるかによって変わる場合など、競合する書き込みが存在する状態を指す。

## contention classes
- ja: 競合クラス
- related: [single-writer, recent-root-bound, live-contended]
- auto_added: 2026-09-09
- auto_source_topic_id: 25934
- auto_source_url: https://ethresear.ch/t/order-dependence-as-the-classifying-dimension-for-frame-transaction-mempool-admission/25934
- desc: |
  トランザクションが状態にアクセスする際の競合度合いに基づいて、状態アクセスを分類するシステム。シングルライター（Class 0）、最近のルートにバインドされ古い値が許容される（Class 1）、ライブで競合する（Class 2）の3つのクラスがある。この分類は、メンプールアドミッションのルール設計に利用される。

## recent-root-bound
- ja: 最近のルートにバインドされた状態
- related: [contention classes, EIP-8272]
- auto_added: 2026-09-09
- auto_source_topic_id: 25934
- auto_source_url: https://ethresear.ch/t/order-dependence-as-the-classifying-dimension-for-frame-transaction-mempool-admission/25934
- desc: |
  競合クラスのClass 1に分類される状態アクセスの一種。ライブの状態ではなく、保存されたルートに対して共有値を読み取るが、古い値が許容されるケースを指す。この概念は、Suiのようなバイナリ分割にはない中間的な競合レベルを導入する。

## exactly-once assertions
- ja: 厳密に一度のアサーション
- related: [CALM theorem, Herlihy consensus hierarchy]
- auto_added: 2026-09-09
- auto_source_topic_id: 25934
- auto_source_url: https://ethresear.ch/t/order-dependence-as-the-classifying-dimension-for-frame-transaction-mempool-admission/25934
- desc: |
  元帳の不可欠で順序付けられたコアを構成するアサーション。例えば、「このナリファイアは未使用である」といった、並行トランザクションによって偽造されうる反単調な性質を持つ検証を指し、調整（coordination）を必要とする。

## execution_payload_chunks
- ja: 実行ペイロードチャンク
- related: [execution payload, chunking, payload_chunks_root]
- auto_added: 2026-09-09
- auto_source_topic_id: 29613
- auto_source_url: https://ethereum-magicians.org/t/eip-8411-fast-execution-payload-broadcast/29613
- desc: |
  EIP-8411で導入される、実行ペイロードを分割したデータチャンクです。これにより、ペイロードの伝播遅延を低減し、効率的なネットワーク転送と検証を可能にします。

## payload envelope
- ja: ペイロードエンベロープ
- related: [execution payload, execution_payload_chunks]
- auto_added: 2026-09-09
- auto_source_topic_id: 29613
- auto_source_url: https://ethereum-magicians.org/t/eip-8411-fast-execution-payload-broadcast/29613
- desc: |
  実行ペイロードの全体構造を指します。EIP-8411では、このエンベロープがチャンクに分割されることで、伝播効率の改善が図られます。

## payload_chunks_root
- ja: ペイロードチャンクルート
- related: [execution_payload_chunks, Merkle root, execution bid]
- auto_added: 2026-09-09
- auto_source_topic_id: 29613
- auto_source_url: https://ethereum-magicians.org/t/eip-8411-fast-execution-payload-broadcast/29613
- desc: |
  実行ペイロードチャンクのセットに対するMerkleルートです。EIP-8411では、ビルダーがこのルートを実行入札に含めることで、各チャンクの独立した検証を可能にします。

## execution bid
- ja: 実行入札
- related: [proposer-builder separation, MEV]
- auto_added: 2026-09-09
- auto_source_topic_id: 29613
- auto_source_url: https://ethereum-magicians.org/t/eip-8411-fast-execution-payload-broadcast/29613
- desc: |
  プロポーザー・ビルダー分離（PBS）モデルにおいて、ビルダーがブロックプロポーザーに提示する、ブロック内容と報酬に関する入札です。EIP-8411では、`payload_chunks_root` がこの入札に含まれます。

## propagation latency
- ja: 伝播遅延
- related: [gossipsub, network latency]
- auto_added: 2026-09-09
- auto_source_topic_id: 29613
- auto_source_url: https://ethereum-magicians.org/t/eip-8411-fast-execution-payload-broadcast/29613
- desc: |
  ネットワーク上でメッセージやデータがノード間を伝播するのにかかる時間です。EIP-8411は、大きな実行ペイロードによる伝播遅延の問題を解決するために提案されました。

## Preregistered Acceptance Criteria
- ja: 事前登録された受入基準
- related: [Computed versus Judged, Outcome Switching, Evidence Obligations]
- auto_added: 2026-09-09
- auto_source_topic_id: 29609
- auto_source_url: https://ethereum-magicians.org/t/erc-8412-preregistered-acceptance-criteria/29609
- desc: |
  成果物の受入基準を、証拠が存在する前にオンチェーンで登録する仕組み。これにより、後からの基準変更を防ぎ、客観的な検証を可能にします。

## Computed versus Judged
- ja: 計算による検証と判断による検証
- related: [Preregistered Acceptance Criteria]
- auto_added: 2026-09-09
- auto_source_topic_id: 29609
- auto_source_url: https://ethereum-magicians.org/t/erc-8412-preregistered-acceptance-criteria/29609
- desc: |
  ブロックチェーン上での成果物の検証方法における根本的な区別。バイト列のハッシュ比較などによる「計算」と、人間やAIによる基準に対する「判断」の対比を指します。

## Outcome Switching
- ja: アウトカム・スイッチング（結果のすり替え）
- related: [Preregistered Acceptance Criteria]
- auto_added: 2026-09-09
- auto_source_topic_id: 29609
- auto_source_url: https://ethereum-magicians.org/t/erc-8412-preregistered-acceptance-criteria/29609
- desc: |
  成果物の評価基準が、結果が出た後に都合よく変更されること。本提案では、事前登録された受入基準との比較をメカニズム化することで、この問題をブロックチェーン上で防ぎます。

## Block Ordering
- ja: ブロック順序付け
- related: [consensus layer, transaction ordering]
- auto_added: 2026-09-09
- auto_source_topic_id: 29609
- auto_source_url: https://ethereum-magicians.org/t/erc-8412-preregistered-acceptance-criteria/29609
- desc: |
  ブロックチェーンにおいて、トランザクションやイベントがブロック内で、またはブロック間で順序付けされること。これは、イベントの発生順序に関する信頼できる主張を可能にするための重要な概念です。

## Evidence Obligations
- ja: 証拠義務
- related: [Preregistered Acceptance Criteria, acceptance criteria]
- auto_added: 2026-09-09
- auto_source_topic_id: 29609
- auto_source_url: https://ethereum-magicians.org/t/erc-8412-preregistered-acceptance-criteria/29609
- desc: |
  事前登録された受入基準の一部として、成果物に対して満たすべき具体的な証拠要件。各義務は「必須」または「免除可能」として定義されます。

## Temporal Liquidity Authorization
- ja: テンポラル・リクイディティ承認 (TLA)
- aliases: [TLA]
- related: [temporal liquidity funding leg, temporal liquidity supply leg, EIP-1559]
- auto_added: 2026-09-10
- auto_source_topic_id: 25958
- auto_source_url: https://ethresear.ch/t/letting-the-base-fee-be-a-midpoint-a-temporal-liquidity-authorization-for-eip-1559/25958
- desc: |
  EIP-1559における取引の時系列的な優先度を調整するための署名付きフィールド。取引がブロック内でより早く処理されることを求める「ファンディングレッグ」と、より遅い処理を受け入れることで手数料割引の対象となる「サプライレッグ」の2つの側面を持つ。

## temporal liquidity funding leg
- ja: テンポラル・リクイディティ・ファンディングレッグ
- related: [Temporal Liquidity Authorization, temporal liquidity supply leg]
- auto_added: 2026-09-10
- auto_source_topic_id: 25958
- auto_source_url: https://ethresear.ch/t/letting-the-base-fee-be-a-midpoint-a-temporal-liquidity-authorization-for-eip-1559/25958
- desc: |
  Temporal Liquidity Authorization (TLA) の一部で、取引がブロック内でより早く処理されることを求める側。消費者は一括払いの承認額をブロックローカルプールに提供し、引き換えに優先的な処理バンドを受け取る。

## temporal liquidity supply leg
- ja: テンポラル・リクイディティ・サプライレッグ
- related: [Temporal Liquidity Authorization, temporal liquidity funding leg]
- auto_added: 2026-09-10
- auto_source_topic_id: 25958
- auto_source_url: https://ethresear.ch/t/letting-the-base-fee-be-a-midpoint-a-temporal-liquidity-authorization-for-eip-1559/25958
- desc: |
  Temporal Liquidity Authorization (TLA) の一部で、取引がブロック内でより遅い処理を受け入れることをコミットする側。これにより、取引はベースフィーを下回る手数料でブロックに含まれる資格を得る。

## band (temporal ordering)
- ja: バンド（時系列順序付け）
- related: [Temporal Liquidity Authorization, execution ordering]
- auto_added: 2026-09-10
- auto_source_topic_id: 25958
- auto_source_url: https://ethresear.ch/t/letting-the-base-fee-be-a-midpoint-a-temporal-liquidity-authorization-for-eip-1559/25958
- desc: |
  Temporal Liquidity Authorization (TLA) メカニズムにおいて、取引の実行順序を決定するために割り当てられる時間的区分。TLAの値に基づいて、取引はより早いバンドまたはより遅いバンドに配置され、ビルダーはそのバンド内での順序付けの自由を保持する。

## Contextual validity
- ja: 文脈的有効性
- related: [Temporal Liquidity Authorization, block composition]
- auto_added: 2026-09-10
- auto_source_topic_id: 25958
- auto_source_url: https://ethresear.ch/t/letting-the-base-fee-be-a-midpoint-a-temporal-liquidity-authorization-for-eip-1559/25958
- desc: |
  Temporal Liquidity Authorization (TLA) メカニズムによって導入される取引の有効性の一種。ベースフィーを下回る取引が、同じブロック内で十分な資金提供がある場合にのみ有効となる状態を指す。これにより、取引のインクルード可能性がブロックの構成に依存するようになる。

## gas schedule
- ja: ガススケジュール
- related: [gas cost, EIP-1559]
- auto_added: 2026-09-10
- auto_source_topic_id: 25957
- auto_source_url: https://ethresear.ch/t/from-60m-to-200m-simulating-glamsterdam-s-fee-market/25957
- desc: |
  Ethereumトランザクションの実行に必要なガス量を計算するためのルールセットです。アップグレードによって変更されることがあり、トランザクションコストに大きな影響を与えます。

## effective tip
- ja: 実効チップ
- related: [base fee, priority fee, EIP-1559]
- auto_added: 2026-09-10
- auto_source_topic_id: 25957
- auto_source_url: https://ethresear.ch/t/from-60m-to-200m-simulating-glamsterdam-s-fee-market/25957
- desc: |
  EIP-1559において、ユーザーがトランザクションの優先順位付けのために支払うチップです。ベースフィーと合わせて実効価格を構成し、ブロックビルダーがトランザクションを選択する際の重要な要素となります。

## block utilisation
- ja: ブロック利用率
- related: [gas limit, EIP-1559, base fee]
- auto_added: 2026-09-10
- auto_source_topic_id: 25957
- auto_source_url: https://ethresear.ch/t/from-60m-to-200m-simulating-glamsterdam-s-fee-market/25957
- desc: |
  ブロックのガスリミットに対して、実際に使用されたガスの割合です。EIP-1559では、この利用率が50%を上回るとベースフィーが上昇し、下回ると下降する仕組みになっています。

## State Trie
- ja: ステートツリー (State Trie)
- related: [Merkle Patricia Trie, State Root]
- auto_added: 2026-09-10
- auto_source_topic_id: 25950
- auto_source_url: https://ethresear.ch/t/bloom-filters-and-keyed-nonces/25950
- desc: |
  Ethereumの全アカウントの状態を効率的に保存・検証するために使用されるMerkle Patricia Trieの一種です。アカウントの残高、ストレージ、コード、nonceなどの情報がツリー構造で管理され、状態の変更を簡潔なルートハッシュで表現できます。

## Bloom Filter
- ja: ブルームフィルター
- related: [VOPS, Binary Nonce, Stateless Node]
- auto_added: 2026-09-10
- auto_source_topic_id: 25950
- auto_source_url: https://ethresear.ch/t/bloom-filters-and-keyed-nonces/25950
- desc: |
  ある要素が集合のメンバーであるかを高速にテストできる確率的データ構造です。誤陽性（false positive）は許容するが、誤陰性（false negative）は発生しません。Ethereumでは、ステートレスノードがVOPS状態の成長を抑制するために、特にバイナリノンスの存在確認に利用されることが提案されています。

## NONCE_MANAGER
- ja: ノンスマネージャー (NONCE_MANAGER)
- related: [Keyed Nonces, EIP-8250, Frame Transaction]
- auto_added: 2026-09-10
- auto_source_topic_id: 25950
- auto_source_url: https://ethresear.ch/t/bloom-filters-and-keyed-nonces/25950
- desc: |
  EIP-8250で導入されるシステムコントラクトです。フレームトランザクションで使用されるキー付きノンスを管理し、各送信者が複数の独立したノンスを持つことを可能にします。ノンスの値はリプレイ攻撃を防ぐために使用されます。

## Binary Nonce
- ja: バイナリノンス
- related: [Keyed Nonces, NONCE_MANAGER, Bloom Filter, UTXO Model]
- auto_added: 2026-09-10
- auto_source_topic_id: 25950
- auto_source_url: https://ethresear.ch/t/bloom-filters-and-keyed-nonces/25950
- desc: |
  キー付きノンスの一種で、値が0または1のみを取ることを意図しています。主にUTXOモデルを模倣したプライバシープロトコルなどで、使用済み（nullified）であることを示すために一度だけ使用されます。ブルームフィルターによる効率的な検証に適しています。

## Non-Binary Nonce
- ja: 非バイナリノンス
- related: [Keyed Nonces, NONCE_MANAGER, Bloom Filter]
- auto_added: 2026-09-10
- auto_source_topic_id: 25950
- auto_source_url: https://ethresear.ch/t/bloom-filters-and-keyed-nonces/25950
- desc: |
  キー付きノンスの一種で、値が任意に増加するカウンターとして使用されます。複数の独立した送信者が同じアカウントを使用するシナリオなどで、各送信者が独自のリプレイ保護メカニズムを持つために利用されます。ブルームフィルターによる効率的な検証には適しません。

## Ethp2p
- ja: Ethp2p (イーサリアムP2Pプロトコル)
- related: [P2P networking, Gossipsub]
- auto_added: 2026-09-10
- auto_source_topic_id: 29630
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-8-september-09-2026/29630
- desc: |
  EthereumのP2Pネットワーク層に関連するプロトコルまたは実装を指します。ノード間のデータ交換や情報伝播を担い、ネットワークの健全性と効率性を維持するために重要です。

## keccak256 hash
- ja: Keccak-256ハッシュ
- related: [hash, cryptographic hash function]
- auto_added: 2026-09-11
- auto_source_topic_id: 29639
- auto_source_url: https://ethereum-magicians.org/t/b-l-o-h-ard-a-minimal-on-chain-message-board/29639
- desc: |
  Ethereumで広く利用されるハッシュ関数Keccak-256によって生成されたハッシュ値。データの整合性検証やアドレス生成などに用いられます。

## ownerless contract
- ja: オーナーレスコントラクト
- related: [immutable contract, decentralized application]
- auto_added: 2026-09-11
- auto_source_topic_id: 29639
- auto_source_url: https://ethereum-magicians.org/t/b-l-o-h-ard-a-minimal-on-chain-message-board/29639
- desc: |
  特定の所有者や管理者アドレスを持たないスマートコントラクト。一度デプロイされると、その動作はコードによってのみ決定され、外部からの変更や停止ができないため、高い分散性と耐検閲性を持つとされます。

## gate
- ja: ゲート (コントラクト)
- related: [access control, smart contract]
- auto_added: 2026-09-11
- auto_source_topic_id: 29639
- auto_source_url: https://ethereum-magicians.org/t/b-l-o-h-ard-a-minimal-on-chain-message-board/29639
- desc: |
  特定のオンチェーンアクション（例: メッセージへの返信）を実行する前に、アカウントがそのアクションを許可されているかを検証する役割を持つスマートコントラクト。ブロックリスト、フォロワー限定などのアクセスルールを適用できます。

## read-only contract
- ja: 読み取り専用コントラクト
- related: [smart contract, state]
- auto_added: 2026-09-11
- auto_source_topic_id: 29639
- auto_source_url: https://ethereum-magicians.org/t/b-l-o-h-ard-a-minimal-on-chain-message-board/29639
- desc: |
  その状態が一度デプロイされると変更できない、または意図的に状態変更機能を持たないスマートコントラクト。主にデータの参照や計算に利用され、高い信頼性と予測可能性を提供します。

## Code Delegation
- ja: コード委譲
- related: [Account Abstraction, SETCODEFROM]
- auto_added: 2026-09-11
- auto_source_topic_id: 29638
- auto_source_url: https://ethereum-magicians.org/t/partitioned-binary-trees-and-the-future-of-code-delegation/29638
- desc: |
  スマートコントラクトのコードを直接デプロイする代わりに、別のアドレスのコードを参照して実行するパターン。これにより、大規模なコードのデプロイコストを削減し、コードの再利用やアップグレードを可能にする。

## Codehash
- ja: コードハッシュ
- related: [Partitioned Binary Tree, Code Immutability]
- auto_added: 2026-09-11
- auto_source_topic_id: 29638
- auto_source_url: https://ethereum-magicians.org/t/partitioned-binary-trees-and-the-future-of-code-delegation/29638
- desc: |
  スマートコントラクトのバイトコードのハッシュ値。Partitioned Binary Treeの導入により、コード自体ではなくこのハッシュを介してコードを参照する仕組みが提案されており、コードの不変性を異なるレベルで保証する。

## Code Immutability
- ja: コードの不変性
- related: [SETCODEFROM, Codehash]
- auto_added: 2026-09-11
- auto_source_topic_id: 29638
- auto_source_url: https://ethereum-magicians.org/t/partitioned-binary-trees-and-the-future-of-code-delegation/29638
- desc: |
  Ethereumのスマートコントラクトにおいて、一度デプロイされたコントラクトのコードは変更できないというプロトコルの特性。SETCODEFROMのような提案により、この不変性の定義や適用範囲が議論されている。

## Divergence
- ja: ダイバージェンス（意見の相違）
- related: [Vantage, Resolution Envelope]
- auto_added: 2026-09-11
- auto_source_topic_id: 29637
- auto_source_url: https://ethereum-magicians.org/t/vantage-authority-resolution-profiles-public-companion-to-erc-8309s-divergence-boundary-1826/29637
- desc: |
  ERC-8309の文脈において、複数の「Vantage」が同じ観測について意見が一致しない状態を指します。これは、サイレントな重複排除ではなく、ファーストクラスのストア状態として保存され、解決ポリシーによって処理されます。

## Vantage
- ja: バンテージ
- related: [Divergence]
- auto_added: 2026-09-11
- auto_source_topic_id: 29637
- auto_source_url: https://ethereum-magicians.org/t/vantage-authority-resolution-profiles-public-companion-to-erc-8309s-divergence-boundary-1826/29637
- desc: |
  ERC-8309のコンパニオン仕様において、観測（observation）の特定の視点または情報源を指します。複数のバンテージからの観測が「Divergence」を引き起こす可能性があります。

## Resolution Envelope
- ja: レゾリューション・エンベロープ
- related: [Divergence, Resolution Policy]
- auto_added: 2026-09-11
- auto_source_topic_id: 29637
- auto_source_url: https://ethereum-magicians.org/t/vantage-authority-resolution-profiles-public-companion-to-erc-8309s-divergence-boundary-1826/29637
- desc: |
  ERC-8309のコンパニオン仕様で定義される、あらゆる解決ポリシーが満たすべき構造化された要件（E1-E6）です。合意内容、参加者、フォールトモデル、ファイナリティルール、評価期間、必要なエビデンスなどを規定します。

## False Green
- ja: 偽陽性合意（False Green）
- related: [Divergence, False Red]
- auto_added: 2026-09-11
- auto_source_topic_id: 29637
- auto_source_url: https://ethereum-magicians.org/t/vantage-authority-resolution-profiles-public-companion-to-erc-8309s-divergence-boundary-1826/29637
- desc: |
  ERC-8309のコンパニオン仕様における出力分類の禁止事項の一つです。解決された意見の相違（Divergence）を、合意（agreement）として報告してはならないというルールを意味します。

## False Red
- ja: 偽陰性相違（False Red）
- related: [Divergence, False Green]
- auto_added: 2026-09-11
- auto_source_topic_id: 29637
- auto_source_url: https://ethereum-magicians.org/t/vantage-authority-resolution-profiles-public-companion-to-erc-8309s-divergence-boundary-1826/29637
- desc: |
  ERC-8309のコンパニオン仕様における出力分類の禁止事項の一つです。未宣言の変換から意見の相違（Divergence）を捏造してはならないというルールを意味します。

## Asynchronous Register Projection
- ja: 非同期レジスタプロジェクション
- related: [NFT, ERC-721, IRegisterProjection, IProjectionSettlement]
- auto_added: 2026-09-11
- auto_source_topic_id: 29634
- auto_source_url: https://ethereum-magicians.org/t/working-draft-asynchronous-register-projection-for-nfts/29634
- desc: |
  ERC-721トークンの所有権が外部レジスタで更新される際に、オンチェーンでの記録と外部レジスタの更新の間の時間差を管理するための提案モデルです。過去の特定の時点での確定済み所有者を時間インデックス付きで提供します。

## IRegisterProjection
- ja: IRegisterProjection（レジスタプロジェクションインターフェース）
- related: [Asynchronous Register Projection, NFT, ERC-165]
- auto_added: 2026-09-11
- auto_source_topic_id: 29634
- auto_source_url: https://ethereum-magicians.org/t/working-draft-asynchronous-register-projection-for-nfts/29634
- desc: |
  非同期レジスタプロジェクションモデルのコアインターフェースです。トークンの履歴を辿ったり、特定の時点での所有者を検索したり、その情報が最終的であるかを確認したりするための関数を公開します。

## IProjectionSettlement
- ja: IProjectionSettlement（プロジェクション決済インターフェース）
- related: [Asynchronous Register Projection, Open Projection Gap, ERC-165]
- auto_added: 2026-09-11
- auto_source_topic_id: 29634
- auto_source_url: https://ethereum-magicians.org/t/working-draft-asynchronous-register-projection-for-nfts/29634
- desc: |
  非同期レジスタプロジェクションのオプションの決済インターフェースです。発見可能な権限、期限付きの決済デッドライン、トークンごとのオープンなプロジェクションギャップ、およびプルーフ検証済みの承認機能を追加します。

## Open Projection Gap
- ja: オープンプロジェクションギャップ
- related: [Asynchronous Register Projection, IProjectionSettlement]
- auto_added: 2026-09-11
- auto_source_topic_id: 29634
- auto_source_url: https://ethereum-magicians.org/t/working-draft-asynchronous-register-projection-for-nfts/29634
- desc: |
  非同期レジスタプロジェクションモデルにおいて、特定の時点でのトークン所有権の変更が進行中であり、まだオンチェーンで最終的に承認されていない状態を指します。このギャップは、決済インターフェースを通じて閉じられます。

## Repeated Supersession
- ja: 繰り返しの上書き（リピーテッド・スーパーセッション）
- related: [Asynchronous Register Projection, Liveness]
- auto_added: 2026-09-11
- auto_source_topic_id: 29634
- auto_source_url: https://ethereum-magicians.org/t/working-draft-asynchronous-register-projection-for-nfts/29634
- desc: |
  非同期レジスタプロジェクションモデルにおける懸念事項の一つです。外部レジスタがエントリーの発行を停止したり、頻繁に過去の記録を上書きしたりすることで、最近の時点での情報が確定せず、システムがライブネスを失う可能性を指します。

## SizzLean
- ja: SizzLean
- related: [Lean 4, SSZ, Formal Verification]
- auto_added: 2026-09-14
- auto_source_topic_id: 25988
- auto_source_url: https://ethresear.ch/t/lean4-ssz-library-formally-verified-and-easy-to-use/25988
- desc: |
  Lean 4で実装された、EthereumのSSZ（Simple Serialize）スタックの形式検証済みライブラリです。SSZコーデックの主要な特性（Roundtrip、Non-malleability、Size bound）を機械的に証明し、コンセンサスプロトコルで使われる全てのSSZタイプをカバーします。

## Lean 4
- ja: Lean 4
- related: [Formal Verification, SizzLean]
- auto_added: 2026-09-14
- auto_source_topic_id: 25988
- auto_source_url: https://ethresear.ch/t/lean4-ssz-library-formally-verified-and-easy-to-use/25988
- desc: |
  形式検証と定理証明のためのプログラミング言語および証明アシスタントです。Ethereumリサーチにおいて、プロトコル仕様や実装の正確性を数学的に証明するために利用されます。

## LeanSha256
- ja: LeanSha256
- related: [SHA-256, SizzLean, Formal Verification]
- auto_added: 2026-09-14
- auto_source_topic_id: 25988
- auto_source_url: https://ethresear.ch/t/lean4-ssz-library-formally-verified-and-easy-to-use/25988
- desc: |
  Lean 4で完全に実装されたSHA-256ハッシュ関数ライブラリです。FIPS 180-4仕様に対して圧縮関数とメッセージスケジュールが形式的に証明されており、SizzLeanの信頼基盤として機能します。

## Pure Box
- ja: ピュアボックス
- aliases: [Cached Box]
- related: [SizzLean, Formal Verification]
- auto_added: 2026-09-14
- auto_source_topic_id: 25988
- auto_source_url: https://ethresear.ch/t/lean4-ssz-library-formally-verified-and-easy-to-use/25988
- desc: |
  SizzLeanライブラリにおける、値とそのハッシュツリーを抽象化する概念です。ピュアボックスはLeanカーネル下での証明に使用され、キャッシュボックスは実行時のパフォーマンス最適化に使用されます。これにより、検証パスとランタイムパス間のドリフトを防ぎます。

## Load Leveling
- ja: ロードレベリング
- related: [Real-World Asset (RWA), ERC-8415, Asynchronous Compliance]
- auto_added: 2026-09-14
- auto_source_topic_id: 29660
- auto_source_url: https://ethereum-magicians.org/t/load-leveling-why-erc-8415-decouples-settlement-speed-from-off-chain-registry-throughput/29660
- desc: |
  Ethereumの高速なオンチェーン実行と、不動産登記などのオフチェーンの低速な法務レジストリのスループットの不一致を解消するための設計パターンです。非同期バッファゾーンを確立することで、決済速度とオフチェーンレジストリのスループットを分離します。

## Slow Verification Layer
- ja: 低速検証レイヤー
- related: [Load Leveling, Fast Execution Layer, Real-World Asset (RWA)]
- auto_added: 2026-09-14
- auto_source_topic_id: 29660
- auto_source_url: https://ethereum-magicians.org/t/load-leveling-why-erc-8415-decouples-settlement-speed-from-off-chain-registry-throughput/29660
- desc: |
  ロードレベリング設計パターンにおける、オフチェーンの法務レジストリや規制機関の役割を指します。オンチェーンの高速な実行レイヤーとは異なり、転送エージェントや法務カストディアンが状態更新を自身の運用スループット上限で非同期に消費・監査・記録します。

## Non-Blocking Settlement
- ja: 非ブロッキング決済
- related: [Load Leveling, Authoritative Finality, Deterministic Auditability]
- auto_added: 2026-09-14
- auto_source_topic_id: 29660
- auto_source_url: https://ethereum-magicians.org/t/load-leveling-why-erc-8415-decouples-settlement-speed-from-off-chain-registry-throughput/29660
- desc: |
  RWAプロトコルにおける重要な不変条件の一つです。オフチェーンのキュー混雑によってオンチェーンの流動性が停止することが決してないように保証します。これにより、オンチェーン市場はオフチェーンの処理速度に依存せず、高速に機能し続けることができます。

## Authoritative Finality
- ja: 権威ある最終性
- related: [Load Leveling, Non-Blocking Settlement, Deterministic Auditability]
- auto_added: 2026-09-14
- auto_source_topic_id: 29660
- auto_source_url: https://ethereum-magicians.org/t/load-leveling-why-erc-8415-decouples-settlement-speed-from-off-chain-registry-throughput/29660
- desc: |
  RWAプロトコルにおける重要な不変条件の一つです。オフチェーンの機関が法的所有権に対して最終的な拒否権を保持することを保証します。オンチェーンの実行が先行しても、最終的な法務上の決定権はオフチェーンにあることを示します。

## Deterministic Auditability
- ja: 決定論的監査可能性
- related: [Load Leveling, Non-Blocking Settlement, Authoritative Finality]
- auto_added: 2026-09-14
- auto_source_topic_id: 29660
- auto_source_url: https://ethereum-magicians.org/t/load-leveling-why-erc-8415-decouples-settlement-speed-from-off-chain-registry-throughput/29660
- desc: |
  RWAプロトコルにおける重要な不変条件の一つです。非同期境界を越えて、全ての中間状態遷移が検証可能であることを保証します。これにより、オンチェーンとオフチェーンの状態が最終的に整合し、監査が可能となります。

## AI Agent Proof-of-Safety Attestation
- ja: AIエージェントの安全性証明アテステーション
- related: [AI Agent, Safety Attestation, EIP-712]
- auto_added: 2026-09-14
- auto_source_topic_id: 29658
- auto_source_url: https://ethereum-magicians.org/t/erc-ai-agent-proof-of-safety-attestation-transaction-guard-standard-iagenttransactionguard/29658
- desc: |
  自律型AIエージェントがスマートコントラクトアカウントを通じて金融取引を実行する際に、その取引ペイロードが安全であることを暗号学的に証明するアテステーション。不正なプロンプトインジェクション攻撃や幻覚による誤った取引を防ぐために使用されます。

## Adversarial Prompt Injection Attack
- ja: 敵対的プロンプトインジェクション攻撃
- aliases: [Prompt Injection Attack]
- related: [AI Agent, Smart Contract Account, Hallucinated Transaction Call]
- auto_added: 2026-09-14
- auto_source_topic_id: 29658
- auto_source_url: https://ethereum-magicians.org/t/erc-ai-agent-proof-of-safety-attestation-transaction-guard-standard-iagenttransactionguard/29658
- desc: |
  AIエージェントが意図しない動作をするように、悪意のある入力（プロンプト）を注入する攻撃。特に、信頼できない入力源を介して間接的に指示を乗っ取る「間接的指示ハイジャック」などが含まれ、AIエージェントのセキュリティ上の主要な懸念事項です。

## Hallucinated Transaction Call
- ja: 幻覚による取引呼び出し
- related: [AI Agent, Adversarial Prompt Injection Attack, Smart Contract Account]
- auto_added: 2026-09-14
- auto_source_topic_id: 29658
- auto_source_url: https://ethereum-magicians.org/t/erc-ai-agent-proof-of-safety-attestation-transaction-guard-standard-iagenttransactionguard/29658
- desc: |
  自律型AIエージェントが、誤った情報に基づいて存在しない、または意図しないスマートコントラクトの取引呼び出しを生成してしまう現象。AIの「幻覚」が金融取引に与えるリスクを指し、その防止が本ERCの目的の一つです。

## Smart Account
- ja: スマートアカウント
- aliases: [Smart Contract Account]
- related: [Account Abstraction, ERC-4337]
- auto_added: 2026-09-14
- auto_source_topic_id: 29658
- auto_source_url: https://ethereum-magicians.org/t/erc-ai-agent-proof-of-safety-attestation-transaction-guard-standard-iagenttransactionguard/29658
- desc: |
  アカウント抽象化の概念を実装した、プログラム可能な機能を持つイーサリアムアカウント。EOAとは異なり、カスタムの検証ロジックやマルチシグ、ソーシャルリカバリーなどの高度な機能を提供でき、AIエージェントの取引実行基盤として利用されます。

## Account Validation Module
- ja: アカウント検証モジュール
- related: [ERC-4337, Smart Account, IPaymaster]
- auto_added: 2026-09-14
- auto_source_topic_id: 29658
- auto_source_url: https://ethereum-magicians.org/t/erc-ai-agent-proof-of-safety-attestation-transaction-guard-standard-iagenttransactionguard/29658
- desc: |
  ERC-4337スマートアカウントにおいて、ユーザー操作（UserOperation）の検証ロジックを定義するモジュール。取引の実行前に、署名検証や追加のセキュリティチェックなどを行い、本ERCのトランザクションガード機能の統合点となります。

## Encrypt The Mempool
- ja: メムプール暗号化
- related: [Mempool, MEV, Private Mempool]
- auto_added: 2026-09-14
- auto_source_topic_id: 29647
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-10-september-16-2026/29647
- desc: |
  MEVやフロントランニング攻撃を軽減するため、トランザクションがブロックに含まれるまでメムプール内の内容を暗号化する研究・提案。Ethereumにおける重要な研究課題の一つです。

## key-reveal allowlist
- ja: キー開示許可リスト
- related: [Encrypt The Mempool, Transaction Privacy]
- auto_added: 2026-09-14
- auto_source_topic_id: 29647
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-10-september-16-2026/29647
- desc: |
  暗号化されたトランザクションのキー開示を許可するエンティティのリスト。メムプール暗号化の文脈で、特定の参加者のみにトランザクション内容の早期開示を許可するメカニズムを指します。

## permissionlessness
- ja: パーミッションレス性
- related: [Censorship Resistance, Decentralization]
- auto_added: 2026-09-14
- auto_source_topic_id: 29647
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-10-september-16-2026/29647
- desc: |
  ネットワークへの参加やトランザクションの実行に許可や承認を必要としない特性。ブロックチェーンの主要な設計原則の一つであり、検閲耐性や分散化と密接に関連します。

## Public-mempool gas sponsorship
- ja: パブリックメンプールガススポンサーシップ
- related: [Mempool, Sponsored transaction, Denial-of-service attack]
- auto_added: 2026-09-15
- auto_source_topic_id: 25995
- auto_source_url: https://ethresear.ch/t/public-mempool-gas-sponsorship-needs-escrow-a-bond-or-trust/25995
- desc: |
  パブリックメンプールを介して他者のトランザクションのガス代を支払う行為。DoS攻撃のリスクがあるため、エスクロー、ボンド、またはオフチェーントラストが必要となる。

## Sponsored transaction
- ja: スポンサードトランザクション
- aliases: [s]
- related: [Mempool, Public-mempool gas sponsorship]
- auto_added: 2026-09-15
- auto_source_topic_id: 25995
- auto_source_url: https://ethresear.ch/t/public-mempool-gas-sponsorship-needs-escrow-a-bond-or-trust/25995
- desc: |
  ブロックに含まれた場合にのみ、指定された支払い者（P）がガス代を支払うトランザクション。送信者と支払い者が異なる点が特徴。

## Admission rule
- ja: アドミッションルール
- aliases: [R]
- related: [Mempool, Sponsored transaction]
- auto_added: 2026-09-15
- auto_source_topic_id: 25995
- auto_source_url: https://ethresear.ch/t/public-mempool-gas-sponsorship-needs-escrow-a-bond-or-trust/25995
- desc: |
  ノードがトランザクションをブロックに含める前に、そのトランザクションを受け入れて転送するかどうかを決定するためのルール。

## Sybil identity
- ja: シビルアイデンティティ
- related: [Sybil attack, Denial-of-service attack]
- auto_added: 2026-09-15
- auto_source_topic_id: 25995
- auto_source_url: https://ethresear.ch/t/public-mempool-gas-sponsorship-needs-escrow-a-bond-or-trust/25995
- desc: |
  攻撃者がほとんどコストをかけずに作成できる新しいアカウント。レート制限やレピュテーションシステムを回避するために使用される。

## Solvency without escrow
- ja: エスクローなしの支払い能力 (SwE)
- aliases: [SwE]
- related: [Public-mempool gas sponsorship, Admission rule]
- auto_added: 2026-09-15
- auto_source_topic_id: 25995
- auto_source_url: https://ethresear.ch/t/public-mempool-gas-sponsorship-needs-escrow-a-bond-or-trust/25995
- desc: |
  スポンサーからのロックされた資金なしにスポンサードトランザクションを受け入れ、かつ攻撃コストが安価にならないようにするプロパティ。パブリックメンプールでは達成不可能であることが本稿で示されている。

## SLH-DSA
- ja: SLH-DSA (SPHINCS+)
- aliases: [SPHINCS+, FIPS 205]
- related: [ML-DSA, FN-DSA, Hash-based cryptography, Post-Quantum Cryptography]
- auto_added: 2026-09-16
- auto_source_topic_id: 26003
- auto_source_url: https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003
- desc: |
  NISTによって標準化されたハッシュベースのデジタル署名スキーム。SHA-2/SHAKEの特性のみにセキュリティが依存するため、最も保守的な選択肢とされます。署名サイズは大きいですが、公開鍵は小さいです。

## FN-DSA
- ja: FN-DSA (Falcon)
- aliases: [Falcon, FIPS 206]
- related: [ML-DSA, SLH-DSA, Lattice-based cryptography, Post-Quantum Cryptography]
- auto_added: 2026-09-16
- auto_source_topic_id: 26003
- auto_source_url: https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003
- desc: |
  NISTによって標準化がドラフト段階にある格子ベースのデジタル署名スキーム。3つの標準候補の中で最もコンパクトな署名サイズを持ちますが、浮動小数点演算に依存するため実装が複雑でサイドチャネル攻撃のリスクがあります。

## EIP-8288
- ja: EIP-8288
- related: [Account Abstraction, Post-Quantum Cryptography, STARK, Rollup]
- auto_added: 2026-09-16
- auto_source_topic_id: 26003
- auto_source_url: https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003
- desc: |
  Ethereumの実行層におけるブロックレベルのトランザクション集約を提案するEIP。トランザクションの署名検証をオフチェーンで集約し、単一の再帰的STARKでその有効性を証明することで、個々の署名サイズの影響を軽減します。

## Trustless Log Index
- ja: トラストレスログインデックス
- aliases: [TLI, EIP-8304]
- related: [log query proofs, state tree, execution sharding]
- auto_added: 2026-09-16
- auto_source_topic_id: 26002
- auto_source_url: https://ethresear.ch/t/scaling-ethereum-with-recursive-starks-and-the-trustless-log-index/26002
- desc: |
  EIP-8304で提案されている、ブロックのレシートセットから生成されるインデックステーブル。オンチェーンでの検証を可能にし、ログクエリ証明のコストを削減することで、クロスチェーンメッセージングや実行シャーディングを効率化する。

## recursive STARK transaction pre-authorization
- ja: 再帰的STARKトランザクション事前承認
- related: [recursive STARKs, EIP-8288, PQ cryptography]
- auto_added: 2026-09-16
- auto_source_topic_id: 26002
- auto_source_url: https://ethresear.ch/t/scaling-ethereum-with-recursive-starks-and-the-trustless-log-index/26002
- desc: |
  EIP-8288で提案されている、再帰的STARKを用いてトランザクションを事前に承認するメカニズム。PQ暗号への移行とPQ署名のサイズ増大に対応し、オンチェーンでの署名コストとステートレスな検証コストを大幅に削減する。

## log query proofs
- ja: ログクエリ証明
- related: [Trustless Log Index, ZKP]
- auto_added: 2026-09-16
- auto_source_topic_id: 26002
- auto_source_url: https://ethresear.ch/t/scaling-ethereum-with-recursive-starks-and-the-trustless-log-index/26002
- desc: |
  Trustless Log Index (EIP-8304) を利用して、特定のログセットがインデックスに含まれていることを証明するメカニズム。これにより、アプリケーション固有のインデクサーが関連するログのみを効率的に検証できるようになる。

## cross-shard messaging
- ja: クロスシャードメッセージング
- related: [execution sharding, L2 messages]
- auto_added: 2026-09-16
- auto_source_topic_id: 26002
- auto_source_url: https://ethresear.ch/t/scaling-ethereum-with-recursive-starks-and-the-trustless-log-index/26002
- desc: |
  シャード化された環境において、異なるシャード間でメッセージをやり取りするメカニズム。ログベースのメッセージングを安価にすることで、クロスシャードコントラクトの設計を簡素化し、実行シャーディングを容易にする。

## soft consensus
- ja: ソフトコンセンサス
- related: [EIP-4444, table retention]
- auto_added: 2026-09-16
- auto_source_topic_id: 26002
- auto_source_url: https://ethresear.ch/t/scaling-ethereum-with-recursive-starks-and-the-trustless-log-index/26002
- desc: |
  EIP-4444のように、プロトコルの中核部分ではなく、ネットワーク参加者の間で緩やかに合意されるメカニズム。例えば、古いインデックステーブルの保持期間を決定する際に用いられ、ネットワークの柔軟性を高める。

## Itemized Non-Fungible Token
- ja: アイテム化非代替性トークン
- aliases: [ERC-8418]
- related: [ERC-721, ERC-1155, per-item cap]
- auto_added: 2026-09-16
- auto_source_topic_id: 29693
- auto_source_url: https://ethereum-magicians.org/t/erc-8418-itemized-non-fungible-token/29693
- desc: |
  ERC-8418で提案されている、コレクション内の各アイテムに固有の識別子と供給上限を付与する非代替性トークンの形式。ゲームアイテムなどのオンチェーン表現に適しており、アイテムごとの希少性を保証します。

## per-item cap
- ja: アイテム別供給上限
- related: [Itemized Non-Fungible Token, edition size, write-once cap]
- auto_added: 2026-09-16
- auto_source_topic_id: 29693
- auto_source_url: https://ethereum-magicians.org/t/erc-8418-itemized-non-fungible-token/29693
- desc: |
  NFTコレクション内の個々のアイテム（種類）ごとに設定される供給上限。ERC-8418では、この上限がオンチェーンで強制され、発行者が設定した希少性を検証可能にします。

## write-once cap
- ja: 書き込み一度きりの供給上限
- related: [per-item cap, immutability]
- auto_added: 2026-09-16
- auto_source_topic_id: 29693
- auto_source_url: https://ethereum-magicians.org/t/erc-8418-itemized-non-fungible-token/29693
- desc: |
  一度設定された後は変更できない供給上限。ERC-8418のアイテム別供給上限に適用され、発行者が後から上限を引き上げてトークン価値を希薄化するのを防ぎ、信頼性を高めます。

## edition numbers
- ja: エディション番号
- related: [Itemized Non-Fungible Token, per-item cap]
- auto_added: 2026-09-16
- auto_source_topic_id: 29693
- auto_source_url: https://ethereum-magicians.org/t/erc-8418-itemized-non-fungible-token/29693
- desc: |
  NFTコレクション内の特定のアイテムにおいて、そのトークンが全体で何番目に発行されたものかを示す番号（例：「100個中42番目」）。ERC-8418ではオプションの拡張機能として提供され、個々のトークンの位置付けを明確にします。

## burned tokenId reuse
- ja: 焼却済みトークンIDの再利用
- related: [tokenId, ERC-721]
- auto_added: 2026-09-16
- auto_source_topic_id: 29693
- auto_source_url: https://ethereum-magicians.org/t/erc-8418-itemized-non-fungible-token/29693
- desc: |
  一度焼却されたNFTのトークンIDを、異なるアイテムの新しいトークンに再度割り当てて使用すること。ERC-8418ではこの再利用を禁止しないため、消費者はトークンIDのキャッシュが古くなる可能性に注意が必要です。

## Sepolia
- ja: Sepolia (テストネット)
- related: [Testnet, Goerli, Mainnet]
- auto_added: 2026-09-16
- auto_source_topic_id: 29686
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-97-sept-21-2026/29686
- desc: |
  Ethereumの主要なテストネットの一つ。開発者がスマートコントラクトやプロトコルをデプロイし、本番環境に影響を与えることなくテストするために使用される。

## Hoodi
- ja: Hoodi (テストネット)
- related: [Testnet, Sepolia, Goerli]
- auto_added: 2026-09-16
- auto_source_topic_id: 29686
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-97-sept-21-2026/29686
- desc: |
  Ethereumのテストネットの一つ。Sepoliaと同様に、開発者が新しいプロトコルやアプリケーションをテストするための環境を提供する。

## Epoch-Based Fixed-Rate Vault
- ja: エポックベース固定金利ボルト (Epoch-Based Fixed-Rate Vault)
- related: [Vault, Epoch, ERC-4626, ERC-7540]
- auto_added: 2026-09-16
- auto_source_topic_id: 29669
- auto_source_url: https://ethereum-magicians.org/t/erc-8416-epoch-based-fixed-rate-vault/29669
- desc: |
  特定のエポック（期間）に基づいて固定金利を提供するボルト（Vault）の標準。ボルトの存続期間とコンポーザビリティを向上させるため、単一または複数の連続した固定金利エポックを持つことができる。

## Fixed-Period vault
- ja: 固定期間ボルト (Fixed-Period vault)
- related: [Vault, Epoch-Based Fixed-Rate Vault]
- auto_added: 2026-09-16
- auto_source_topic_id: 29669
- auto_source_url: https://ethereum-magicians.org/t/erc-8416-epoch-based-fixed-rate-vault/29669
- desc: |
  特定の固定期間（エポック）が設定されたボルト。期間が終了すると利息の発生が停止するなど、期間に基づいて動作が定義される。

## Fixed-Term vault
- ja: 固定満期ボルト (Fixed-Term vault)
- related: [Vault, Epoch-Based Fixed-Rate Vault]
- auto_added: 2026-09-16
- auto_source_topic_id: 29669
- auto_source_url: https://ethereum-magicians.org/t/erc-8416-epoch-based-fixed-rate-vault/29669
- desc: |
  あらかじめ定められた満期日を持つボルト。満期に達すると、預け入れられた資産と発生した利息が引き出し可能になる。

## Zero Knowledge Proof of Seed
- ja: シードのゼロ知識証明 (Zero Knowledge Proof of Seed)
- related: [Zero Knowledge Proof, Post Quantum Cryptography, Seed]
- auto_added: 2026-09-16
- auto_source_topic_id: 29668
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-transaction-signature-pqts-breakout-15/29668
- desc: |
  シード（乱数生成器の初期値など）を知っていることを、そのシード自体を明かすことなく証明するゼロ知識証明の一種です。特に、ポスト量子暗号や分散型IDシステムにおける鍵管理や認証の文脈で研究されています。

## Batch Publishing
- ja: バッチパブリッシング
- related: [Segmented Payload Diffusion]
- auto_added: 2026-09-17
- auto_source_topic_id: 26025
- auto_source_url: https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025
- desc: |
  セグメント化されたペイロードのピースを、発行元が異なるメッシュピアに同時に送信することで、アップリンクのボトルネックを解消し、拡散を高速化する手法。これにより、パイプライン処理がより効率的に機能する。

## Disciplined Pulls
- ja: 規律あるプル
- related: [Gossipsub, Announce Instead of Push, Offer Table]
- auto_added: 2026-09-17
- auto_source_topic_id: 26025
- auto_source_url: https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025
- desc: |
  Gossipsubネットワークにおいて、メッセージ（セグメント）の重複を減らすために、IWANTリクエストの送信を制御するメカニズム。特定のピアからの応答を待つタイムアウトを設定し、応答がない場合は別のピアに切り替えることで、効率性と耐障害性を両立させる。

## A-tuned
- ja: A-tuned (エーチューンド)
- related: [Segmented Payload Diffusion, Batch Publishing, Announce Instead of Push, Disciplined Pulls]
- auto_added: 2026-09-17
- auto_source_topic_id: 26025
- auto_source_url: https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025
- desc: |
  セグメント化ペイロード拡散における、バッチパブリッシング、プッシュの代わりにアナウンス、フェーズシフト、規律あるプルといった複数のネットワーク技術を組み合わせたポリシー。ペイロードの伝播を高速化し、重複トラフィックを削減することを目的とする。

## Stop-pull
- ja: ストッププル
- related: [Erasure Coding, Disciplined Pulls, Segmented Payload Diffusion]
- auto_added: 2026-09-17
- auto_source_topic_id: 26025
- auto_source_url: https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025
- desc: |
  イレイジャーコーディングを使用するペイロード拡散において、ノードがペイロードを再構築するのに十分な数のセグメント（K個）を保持した時点で、それ以上セグメントの要求を停止するローカルポリシー。これにより、不要なトラフィックを削減し、ネットワークの効率を高める。

## Execution fee bounded at 1 wei
- ja: 1 weiに制限された実行手数料
- related: [EIP-7999, Base fee, Data limit]
- auto_added: 2026-09-17
- auto_source_topic_id: 26018
- auto_source_url: https://ethresear.ch/t/when-data-binds-execution-dynamic-simulation-of-eip-7999-s-multidimensional-fee-market/26018
- desc: |
  EIP-7999の多次元手数料市場において、実行ベース手数料が1 weiの最低値に達し、プロトコルがそれ以上手数料を下げることができない状態。需要が低いか、他のリソース（特にデータ）の制約により実行活動が抑制される場合に発生します。

## Bundle inclusion rule
- ja: バンドル包含ルール
- related: [EIP-7999, BAL, Data limit]
- auto_added: 2026-09-17
- auto_source_topic_id: 26018
- auto_source_url: https://ethresear.ch/t/when-data-binds-execution-dynamic-simulation-of-eip-7999-s-multidimensional-fee-market/26018
- desc: |
  EIP-7999において、データ制限が満たされた際に、バンドル内の親実行/ステート作成トランザクションとその生成されたBAL（Bundle Access List）がブロックから除外されるルール。これにより、データ制限が実行活動に影響を与えます。

## Access-composition shock
- ja: アクセス構成ショック
- related: [EIP-7999, BAL, Demand shock]
- auto_added: 2026-09-17
- auto_source_topic_id: 26018
- auto_source_url: https://ethresear.ch/t/when-data-binds-execution-dynamic-simulation-of-eip-7999-s-multidimensional-fee-market/26018
- desc: |
  EIP-7999のシミュレーションにおいて、トランザクションの構成がブロック間で変化することによって生じる、BAL（Bundle Access List）生成量の変動を捉えるショック。同じ総実行量やステート作成量でも、トランザクションミックスによってBAL生成量が異なることを反映します。

## Static data
- ja: 静的データ
- aliases: [Static transaction data]
- related: [EIP-7999, Calldata, BAL]
- auto_added: 2026-09-17
- auto_source_topic_id: 26018
- auto_source_url: https://ethresear.ch/t/when-data-binds-execution-dynamic-simulation-of-eip-7999-s-multidimensional-fee-market/26018
- desc: |
  EIP-7999で導入される3つのリソース（実行、データ、ステート）のうちの「データ」リソースの一部。トランザクションのcalldataやその他の静的なコンテンツを指し、BAL（Bundle Access List）とは区別されます。

## Bottleneck-handover result
- ja: ボトルネック引き継ぎ結果
- related: [EIP-7999, Data limit, Execution limit, Slot-time allocation]
- auto_added: 2026-09-17
- auto_source_topic_id: 26018
- auto_source_url: https://ethresear.ch/t/when-data-binds-execution-dynamic-simulation-of-eip-7999-s-multidimensional-fee-market/26018
- desc: |
  EIP-7999の動的シミュレーションにおいて、スロット時間の割り当て（伝播時間と実行時間）を変更することで、システム内の主要な制約（ボトルネック）がデータ制限から実行制限へと移行する現象。この結果は、EIP-7999の設計における重要な考慮事項となります。

## Futarchy
- ja: フターキー
- related: [Prediction markets, Governance]
- auto_added: 2026-09-18
- auto_source_topic_id: 26030
- auto_source_url: https://ethresear.ch/t/staking-rewards-as-venture-capital-governed-by-futarchy/26030
- desc: |
  意思決定メカニズムの一種で、市場が提案された政策の結果を予測し、最も良い結果を予測された政策が採択される。これにより、集合知を活用した効率的なガバナンスを目指す。

## Reputational Futarchy
- ja: 評判フターキー
- related: [Futarchy, Prediction markets, Reputation system]
- auto_added: 2026-09-18
- auto_source_topic_id: 26030
- auto_source_url: https://ethresear.ch/t/staking-rewards-as-venture-capital-governed-by-futarchy/26030
- desc: |
  フターキーの一種で、参加者が自身の資本を予測に賭け、その予測の正確性に応じて評判が構築される。これにより、将来の意思決定における信頼性が可視化され、より質の高い判断が促される。

## Prediction markets
- ja: 予測市場
- related: [Futarchy, Conditional tokens]
- auto_added: 2026-09-18
- auto_source_topic_id: 26030
- auto_source_url: https://ethresear.ch/t/staking-rewards-as-venture-capital-governed-by-futarchy/26030
- desc: |
  将来の出来事の結果を予測するために作られた市場。参加者はイベントの結果に関する自身の信念に基づいてトークンを取引し、市場価格が集合的な予測を示す。

## Reward routing
- ja: 報酬ルーティング
- related: [Staking rewards, Staking]
- auto_added: 2026-09-18
- auto_source_topic_id: 26030
- auto_source_url: https://ethresear.ch/t/staking-rewards-as-venture-capital-governed-by-futarchy/26030
- desc: |
  ステーキング報酬を自動的に特定の宛先（例：別のプロトコル、金庫）に振り分けるメカニズム。これにより、報酬の再投資や異なる目的への活用が可能になる。

## Asynchronous Register Projection for NFTs
- ja: NFTの非同期レジスタプロジェクション
- aliases: [ERC-8415]
- related: [NFT, ERC-721, holderAsOf, isFinalAsOf, openGapOf]
- auto_added: 2026-09-18
- auto_source_topic_id: 29724
- auto_source_url: https://ethereum-magicians.org/t/erc8415-kit-reference-implementation-now-public-cc0/29724
- desc: |
  ERC-8415で提案されている、NFTの取引可能なトークンポジションとレジスタで確認されたホルダー記録を分離し、非同期に管理する仕組みです。これにより、特定の時点でのホルダー情報や最終性を時間的に問い合わせることが可能になります。

## append-only projection engine
- ja: 追記専用プロジェクションエンジン
- related: [Asynchronous Register Projection for NFTs, register-confirmed holder record]
- auto_added: 2026-09-18
- auto_source_topic_id: 29724
- auto_source_url: https://ethereum-magicians.org/t/erc8415-kit-reference-implementation-now-public-cc0/29724
- desc: |
  ERC-8415の実装において、レジスタで確認されたNFTのホルダー記録を追記専用の形式で管理するためのエンジンです。過去の記録が変更されることなく、新しい情報が追加されていきます。

## register-confirmed holder record
- ja: レジスタで確認されたホルダー記録
- related: [Asynchronous Register Projection for NFTs, tradeable token position]
- auto_added: 2026-09-18
- auto_source_topic_id: 29724
- auto_source_url: https://ethereum-magicians.org/t/erc8415-kit-reference-implementation-now-public-cc0/29724
- desc: |
  ERC-8415の文脈で、NFTの実際の所有者（ホルダー）に関する公式な記録です。取引可能なトークンポジション（ownerOf）とは別に管理され、特定の時点での所有権の最終性を判断するために使用されます。

## holderAsOf
- ja: 特定時点のホルダー
- related: [Asynchronous Register Projection for NFTs, Temporal query APIs]
- auto_added: 2026-09-18
- auto_source_topic_id: 29724
- auto_source_url: https://ethereum-magicians.org/t/erc8415-kit-reference-implementation-now-public-cc0/29724
- desc: |
  ERC-8415で提供されるAPIの一つで、指定された過去の時点におけるNFTのホルダー（所有者）を問い合わせる機能です。これにより、非同期に更新されるホルダー記録の履歴を追跡できます。

## isFinalAsOf
- ja: 特定時点での最終性
- related: [Asynchronous Register Projection for NFTs, Temporal query APIs, finality]
- auto_added: 2026-09-18
- auto_source_topic_id: 29724
- auto_source_url: https://ethereum-magicians.org/t/erc8415-kit-reference-implementation-now-public-cc0/29724
- desc: |
  ERC-8415で提供されるAPIの一つで、指定された過去の時点におけるNFTのホルダー記録が最終的であるかどうかを問い合わせる機能です。これにより、決済の確定状態を判断できます。

## Structured Evidence Review
- ja: 構造化された証拠レビュー
- related: [Evidence Package, Attestable Outcomes]
- auto_added: 2026-09-19
- auto_source_topic_id: 26048
- auto_source_url: https://ethresear.ch/t/evidence-review-framework-for-project-applications-in-decentralized-guilds-agent-systems/26048
- desc: |
  分散型ギルドやエージェントシステムにおいて、プロジェクト申請時に提出される証拠（コード、監査、パフォーマンスデータなど）を体系的に評価するプロセスです。メンバーシップ、権限、資金などの付与前に信頼性を確立するために用いられます。

## Decentralized Guilds
- ja: 分散型ギルド
- related: [Agent System, Account Authority Lifecycle]
- auto_added: 2026-09-19
- auto_source_topic_id: 26048
- auto_source_url: https://ethresear.ch/t/evidence-review-framework-for-project-applications-in-decentralized-guilds-agent-systems/26048
- desc: |
  Ethereum上のエージェントシステムや協調システムにおいて、プロジェクトやエージェントがメンバーシップ、権限、資金などを得るために証拠を提出し、レビューされる場となる分散型の組織形態です。

## Evidence Package
- ja: 証拠パッケージ
- related: [Structured Evidence Review, Attestable Outcomes]
- auto_added: 2026-09-19
- auto_source_topic_id: 26048
- auto_source_url: https://ethresear.ch/t/evidence-review-framework-for-project-applications-in-decentralized-guilds-agent-systems/26048
- desc: |
  分散型ギルドやエージェントシステムへのプロジェクト申請時に提出される、コード、監査報告書、パフォーマンスデータ、コンプライアンス証明、プルリクエストなどの構造化された証拠の集合体です。

## Attestable Outcomes
- ja: 証明可能な結果
- related: [Structured Evidence Review, Evidence Package, Attestation]
- auto_added: 2026-09-19
- auto_source_topic_id: 26048
- auto_source_url: https://ethresear.ch/t/evidence-review-framework-for-project-applications-in-decentralized-guilds-agent-systems/26048
- desc: |
  分散型ギルドにおける証拠レビュープロセスから得られる、検証可能または証明可能な結果です。これらは評判、アカウント権限、ポリシー判断、アクセス制御などに利用されます。

## Agent Trust Systems
- ja: エージェント信頼システム
- related: [Autonomous Agent, Reputation Registries, Account Abstraction]
- auto_added: 2026-09-19
- auto_source_topic_id: 26048
- auto_source_url: https://ethresear.ch/t/evidence-review-framework-for-project-applications-in-decentralized-guilds-agent-systems/26048
- desc: |
  Ethereum上の自律型エージェントの信頼性、評判、相互作用を管理するためのシステムです。本フレームワークは、エージェントの信頼性を確立するための証拠レビュープロセスと統合されます。

## Burn Record
- ja: バーン記録
- related: [ERC-721, burnedBy]
- auto_added: 2026-09-19
- auto_source_topic_id: 29732
- auto_source_url: https://ethereum-magicians.org/t/erc-721-burn-record-extension/29732
- desc: |
  ERC-721トークンがバーンされた際に、どのウォレットアドレスによってバーンされたかをオンチェーンで記録する仕組み。この記録は、トークンのバーン元を追跡するために利用される。

## burnedBy
- ja: burnedBy (関数)
- related: [Burn Record, ERC-721]
- auto_added: 2026-09-19
- auto_source_topic_id: 29732
- auto_source_url: https://ethereum-magicians.org/t/erc-721-burn-record-extension/29732
- desc: |
  ERC-721 Burn Record Extensionで提案されている関数。指定されたトークンIDに対して、そのトークンをバーンしたウォレットアドレスを返す。バーン記録がない場合はaddress(0)を返す。

## burn-to-mint flow
- ja: バーン・トゥ・ミント・フロー
- related: [tokenomics, minting, burning]
- auto_added: 2026-09-19
- auto_source_topic_id: 29732
- auto_source_url: https://ethereum-magicians.org/t/erc-721-burn-record-extension/29732
- desc: |
  既存のトークンをバーン（焼却）することで、新しいトークンをミント（発行）するプロセス。トークンの供給を管理したり、特定の行動をインセンティブ化するために用いられる一般的なトークン経済モデル。

## destruction receipt
- ja: 破壊証明 (destruction receipt)
- related: [Burn Record, token burning]
- auto_added: 2026-09-19
- auto_source_topic_id: 29732
- auto_source_url: https://ethereum-magicians.org/t/erc-721-burn-record-extension/29732
- desc: |
  トークンがバーン（破壊）されたことを証明する記録。特定のトークンがシステムから削除されたことを示すために使用され、バーン・トゥ・ミント・フローなどで利用される。

## one-directional guarantee
- ja: 一方向保証
- related: [burnedBy]
- auto_added: 2026-09-19
- auto_source_topic_id: 29732
- auto_source_url: https://ethereum-magicians.org/t/erc-721-burn-record-extension/29732
- desc: |
  ある情報が存在する場合にのみ真実を保証し、情報が存在しない場合には何も証明しないという特性。burnedBy関数が非ゼロアドレスを返す場合にのみバーンを証明し、ゼロアドレスを返す場合はバーンされていないか、記録以前のバーンである可能性を残すことを指す。

## Strict role alternation
- ja: 厳格な役割交代
- related: [Locomotive, Wagon, Role bit, Reciprocal broadcast]
- auto_added: 2026-09-20
- auto_source_topic_id: 26051
- auto_source_url: https://ethresear.ch/t/strict-role-alternation-reciprocal-broadcast-without-relayers-for-evm-shielded-pools-spec-population-simulation-no-code-yet/26051
- desc: |
  EVMシールドプールにおいて、リレーヤーに依存せずトランザクションをブロードキャストするための提案されたメカニズム。各シールドノートに「locomotive」または「wagon」の役割ビットを持たせ、その役割に応じてトランザクションのブロードキャスト義務を交代させることで、相互的なガス代支払いを実現する。

## Locomotive
- ja: ロコモティブ (役割)
- related: [Strict role alternation, Wagon, Role bit]
- auto_added: 2026-09-20
- auto_source_topic_id: 26051
- auto_source_url: https://ethresear.ch/t/strict-role-alternation-reciprocal-broadcast-without-relayers-for-evm-shielded-pools-spec-population-simulation-no-code-yet/26051
- desc: |
  厳格な役割交代メカニズムにおけるシールドノートの役割の一つ。この役割を持つノートを消費するユーザーは、自身の証明と他者の「wagon」証明をバンドルしてブロードキャストし、両方のガス代を支払う義務がある。消費後、新しいノートは「wagon」として生成される。

## Wagon
- ja: ワゴン (役割)
- related: [Strict role alternation, Locomotive, Role bit]
- auto_added: 2026-09-20
- auto_source_topic_id: 26051
- auto_source_url: https://ethresear.ch/t/strict-role-alternation-reciprocal-broadcast-without-relayers-for-evm-shielded-pools-spec-population-simulation-no-code-yet/26051
- desc: |
  厳格な役割交代メカニズムにおけるシールドノートの役割の一つ。この役割を持つノートを消費するユーザーは、自身の証明をオフチェーンで公開し、「locomotive」がそれをバンドルしてブロードキャストするのを待つ。消費後、新しいノートは「locomotive」として生成される。

## Role bit
- ja: 役割ビット
- related: [Strict role alternation, Locomotive, Wagon]
- auto_added: 2026-09-20
- auto_source_topic_id: 26051
- auto_source_url: https://ethresear.ch/t/strict-role-alternation-reciprocal-broadcast-without-relayers-for-evm-shielded-pools-spec-population-simulation-no-code-yet/26051
- desc: |
  厳格な役割交代メカニズムにおいて、各シールドノートのコミットメント内に含まれるビット。このビットがノートの役割（「locomotive」または「wagon」）を識別し、トランザクションのブロードキャスト義務を決定する。役割はオンチェーンには現れない。

## Drain
- ja: ドレイン (厳格な役割交代におけるメカニズム)
- related: [Strict role alternation, Locomotive, Wagon]
- auto_added: 2026-09-20
- auto_source_topic_id: 26051
- auto_source_url: https://ethresear.ch/t/strict-role-alternation-reciprocal-broadcast-without-relayers-for-evm-shielded-pools-spec-population-simulation-no-code-yet/26051
- desc: |
  厳格な役割交代メカニズムにおいて、「locomotive」の枯渇による待ち時間の無制限な増加を防ぐためのバルブ機構。通常「wagon」であるノートが2倍のガス代を支払うことで「locomotive」に変化し、システム内の「locomotive」供給を補充する役割を果たす。

## Transaction Ticket
- ja: トランザクションチケット
- aliases: [ticket]
- related: [FOCIL, LUCID, Encrypted Mempool]
- auto_added: 2026-09-20
- auto_source_topic_id: 26040
- auto_source_url: https://ethresear.ch/t/towards-encrypted-mempools-from-threshold-ibe-without-batching/26040
- desc: |
  暗号化されたトランザクションのオンチェーンでの実行を保証するために、送信者が事前に提出する特殊なトランザクション。特定の将来のブロックでのガス予約とインクルージョンを保証します。

## Encrypted Transaction
- ja: 暗号化されたトランザクション
- aliases: [etx]
- related: [Encrypted Mempool, Transaction Ticket, Transaction Envelope]
- auto_added: 2026-09-20
- auto_source_topic_id: 26040
- auto_source_url: https://ethresear.ch/t/towards-encrypted-mempools-from-threshold-ibe-without-batching/26040
- desc: |
  トランザクションチケットがオンチェーンに記録された後に、送信者によって暗号化されブロードキャストされるトランザクション。ペイロードタイムリネス委員会によって可用性が確認され、最終的に復号されて実行されます。

## etx_seen bitfield
- ja: etx_seenビットフィールド
- related: [Payload Timeliness Committee (PTC), Encrypted Transaction]
- auto_added: 2026-09-20
- auto_source_topic_id: 26040
- auto_source_url: https://ethresear.ch/t/towards-encrypted-mempools-from-threshold-ibe-without-batching/26040
- desc: |
  ペイロードタイムリネス委員会（PTC）のメンバーが、特定のチケットに対応する暗号化されたトランザクション（etx）を期限までに確認したかどうかを示す投票結果をまとめたビットフィールド。コンセンサスによってコミットされ、etxの復号とインクルージョンを決定します。

## Pending Transaction Privacy
- ja: ペンディングトランザクションプライバシー
- related: [Encrypted Mempool]
- auto_added: 2026-09-20
- auto_source_topic_id: 26040
- auto_source_url: https://ethresear.ch/t/towards-encrypted-mempools-from-threshold-ibe-without-batching/26040
- desc: |
  暗号化されたトランザクションがブロックチェーンにインクルードされ、実行されるまで、その内容（および場合によっては送信者）が他の参加者から隠蔽される状態。MEV対策の重要な要素です。

## Know-Your-Agent Framework
- ja: Know-Your-Agent (KYA) フレームワーク
- aliases: [KYA Framework, KYA]
- related: [ERC-8004, ZK-KYA profile, Agent]
- auto_added: 2026-09-20
- auto_source_topic_id: 29735
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-know-your-agent-kya-framework-trust-assertions-for-agents-zk-kya-profile-erc-8004-binding/29735
- desc: |
  エージェントの信頼性に関する結論を標準化するためのフレームワーク。エージェントが特定の原則に基づいて検証され、発行者によって承認され、特定のレベルに達していることを示すアサーションのコンテナを定義する。

## KYA Scheme
- ja: KYAスキーム
- related: [Know-Your-Agent Framework, KYA Registry, IKYAVerifier]
- auto_added: 2026-09-20
- auto_source_topic_id: 29735
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-know-your-agent-kya-framework-trust-assertions-for-agents-zk-kya-profile-erc-8004-binding/29735
- desc: |
  KYAフレームワーク内で、エージェントの信頼性検証の具体的な方法を定義するスキーマ。検証内容、結果のレベル表現、証拠の種類、アサーションの承認方法などを規定する。

## KYA Registry
- ja: KYAレジストリ
- related: [Know-Your-Agent Framework, KYA Scheme, Assertion]
- auto_added: 2026-09-20
- auto_source_topic_id: 29735
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-know-your-agent-kya-framework-trust-assertions-for-agents-zk-kya-profile-erc-8004-binding/29735
- desc: |
  KYAフレームワークにおいて、エージェントの信頼性に関するアサーションを記録・管理するレジストリ。subjectKey, schemeId, issuer, levelなどの情報を含むアサーションを記録し、解決・チェック機能を提供する。

## ZK-KYA profile
- ja: ZK-KYAプロファイル
- related: [Know-Your-Agent Framework, IKYAVerifier, Zero-Knowledge Proof]
- auto_added: 2026-09-20
- auto_source_topic_id: 29735
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-know-your-agent-kya-framework-trust-assertions-for-agents-zk-kya-profile-erc-8004-binding/29735
- desc: |
  KYAフレームワークにおけるゼロ知識証明を活用したプロファイル。検証者コントラクト（IKYAVerifier）を通じて、エージェントの信頼性アサーションをゼロ知識証明を用いて発行・検証する仕組み。

## KYA Bridge
- ja: KYAブリッジ
- related: [Know-Your-Agent Framework, ERC-8004, Validator]
- auto_added: 2026-09-20
- auto_source_topic_id: 29735
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-know-your-agent-kya-framework-trust-assertions-for-agents-zk-kya-profile-erc-8004-binding/29735
- desc: |
  KYAフレームワークとERC-8004を連携させるブリッジ。ERC-8004のバリデーターとして機能し、KYAの検証結果レベルをERC-8004のタグ付き検証結果としてミラーリングする。

## Executable Consensus Specs
- ja: 実行可能なコンセンサス仕様
- related: [Formal Verification, Consensus Layer]
- auto_added: 2026-09-22
- auto_source_topic_id: 26063
- auto_source_url: https://ethresear.ch/t/etheorem-update-the-complete-executable-consensus-specs-written-in-lean-4/26063
- desc: |
  Ethereumのコンセンサスルールを、形式的に記述され、実行可能な形で表現したもの。テストベクターに対して実行し、その正確性を検証できます。

## Machine-checked proofs
- ja: 機械検証済み証明
- related: [Formal Verification, Lean 4]
- auto_added: 2026-09-22
- auto_source_topic_id: 26063
- auto_source_url: https://ethresear.ch/t/etheorem-update-the-complete-executable-consensus-specs-written-in-lean-4/26063
- desc: |
  形式検証ツール（Lean 4など）によってその正しさが検証された数学的証明。Ethereumプロトコルの安全性と正確性を保証するために用いられます。

## Fork Container
- ja: フォークコンテナ
- related: [Consensus Specs, Data Structure]
- auto_added: 2026-09-22
- auto_source_topic_id: 26063
- auto_source_url: https://ethresear.ch/t/etheorem-update-the-complete-executable-consensus-specs-written-in-lean-4/26063
- desc: |
  Ethereumのコンセンサス仕様をLean 4などの形式言語で記述する際に用いられる、フォーク固有のデータ構造を定義するための概念。各フォークの定数に基づいてサイズが決定されます。

## Const Tier
- ja: 定数層 (Const Tier)
- related: [Consensus Specs, Fork]
- auto_added: 2026-09-22
- auto_source_topic_id: 26063
- auto_source_url: https://ethresear.ch/t/etheorem-update-the-complete-executable-consensus-specs-written-in-lean-4/26063
- desc: |
  Ethereumの各フォークにおいて、そのフォーク固有の定数を管理するために用いられる概念。プリセットやフォーク自身の定数を定義し、仕様全体で利用されます。

## Symbolic Backend
- ja: 記号的バックエンド
- related: [Formal Verification, BLS Signature, Cryptography]
- auto_added: 2026-09-22
- auto_source_topic_id: 26063
- auto_source_url: https://ethresear.ch/t/etheorem-update-the-complete-executable-consensus-specs-written-in-lean-4/26063
- desc: |
  形式検証において、実際の暗号プリミティブ（BLS署名など）の具体的な実装を抽象化し、その特性を記号的に扱うための手法。これにより、暗号の信頼基盤から独立してプロトコルの証明が可能になります。

## engine_forkchoiceUpdated
- ja: engine_forkchoiceUpdated (Engine APIメソッド)
- related: [Engine API, ForkchoiceStateV1, Execution Layer, Consensus Layer]
- auto_added: 2026-09-22
- auto_source_topic_id: 29742
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-35-september-21-2026/29742
- desc: |
  Execution Layer (EL)クライアントがConsensus Layer (CL)クライアントにフォーク選択の状態を更新するために使用するEngine APIのメソッド。新しいブロックの提案や既存のブロックのファイナライズに関する情報が含まれます。

## ForkchoiceStateV1
- ja: ForkchoiceStateV1 (フォーク選択状態V1)
- related: [engine_forkchoiceUpdated, Engine API, Consensus Layer]
- auto_added: 2026-09-22
- auto_source_topic_id: 29742
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-35-september-21-2026/29742
- desc: |
  engine_forkchoiceUpdatedメソッドで使用されるデータ構造で、Consensus Layerのフォーク選択の状態を表現します。最新のヘッドブロック、セーフブロック、ファイナライズされたブロックのハッシュなどが含まれます。

## eth_createAccessList
- ja: eth_createAccessList (アクセスリスト作成RPC)
- related: [Access List, EIP-2930, JSON-RPC]
- auto_added: 2026-09-22
- auto_source_topic_id: 29742
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-35-september-21-2026/29742
- desc: |
  EIP-2930で導入されたトランザクションのアクセスリストを生成するためのJSON-RPCメソッド。トランザクションがアクセスするストレージキーとアドレスを事前に特定し、ガス料金を最適化するのに役立ちます。

## eth_getHeaderByNumber
- ja: eth_getHeaderByNumber (ブロックヘッダー取得RPC、番号指定)
- related: [JSON-RPC, Block Header, eth_getHeaderByHash]
- auto_added: 2026-09-22
- auto_source_topic_id: 29742
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-35-september-21-2026/29742
- desc: |
  指定されたブロック番号に対応するブロックのヘッダー情報を取得するためのJSON-RPCメソッド。ブロックの基本的なメタデータ（ハッシュ、親ハッシュ、タイムスタンプなど）を提供します。

## targetGasLimit
- ja: targetGasLimit (目標ガス制限)
- related: [Gas Limit, EIP-1559, Block Builder]
- auto_added: 2026-09-22
- auto_source_topic_id: 29742
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-35-september-21-2026/29742
- desc: |
  Ethereumブロックのガス制限の目標値。EIP-1559で導入され、ブロックのガス制限がこの目標値に近づくように動的に調整されます。

## fake-exponential update rule
- ja: 擬似指数的更新ルール
- related: [EIP-1559 update rule, EIP-7999]
- auto_added: 2026-09-23
- auto_source_topic_id: 26062
- auto_source_url: https://ethresear.ch/t/post-glamsterdam-one-dimensional-fee-market-and-comparison-with-eip-7999/26062
- desc: |
  EIP-7999で提案されている、複数のリソース（実行、データ、ステート）のベースフィーを個別に調整するための更新ルールです。EIP-1559の線形的な更新ルールとは異なり、各リソースの需要に応じてベースフィーが擬似指数的に変動します。

## cross-resource pricing constraints
- ja: リソース間価格制約
- related: [one-dimensional fee market, multi-dimensional fee market]
- auto_added: 2026-09-23
- auto_source_topic_id: 26062
- auto_source_url: https://ethresear.ch/t/post-glamsterdam-one-dimensional-fee-market-and-comparison-with-eip-7999/26062
- desc: |
  複数の異なるリソース（例: 実行ガス、データガス、ステートガス）が存在する手数料市場において、あるリソースの価格設定が他のリソースの価格や利用に制約を与える問題です。特に単一の共有ベースフィーを持つ市場で顕著になります。

## data reserve
- ja: データリザーブ
- related: [EIP-7999, blob, calldata]
- auto_added: 2026-09-23
- auto_source_topic_id: 26062
- auto_source_url: https://ethresear.ch/t/post-glamsterdam-one-dimensional-fee-market-and-comparison-with-eip-7999/26062
- desc: |
  EIP-7999で提案されているメカニズムの一つで、ロールアップがcalldataの代わりにblobを使用することを奨励するために導入されます。データベースフィーが特定の閾値（blobベースフィーの1/12など）を下回ると、その使用量に応じてデータフィーが上昇します。

## state-demand tail
- ja: ステート需要の裾野
- related: [state growth, demand elasticity]
- auto_added: 2026-09-23
- auto_source_topic_id: 26062
- auto_source_url: https://ethresear.ch/t/post-glamsterdam-one-dimensional-fee-market-and-comparison-with-eip-7999/26062
- desc: |
  状態（ステート）の需要モデルにおいて、歴史的なアンカーポイントをはるかに超える低価格帯での需要の振る舞いを指します。モデルの予測が不確実になる領域であり、Ethereumのステート成長の持続可能性を評価する上で重要な考慮事項となります。

## Auto Stagnant Bot
- ja: 自動停滞ボット
- related: [EIP, ERC]
- auto_added: 2026-09-23
- auto_source_topic_id: 29748
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-131-oct-20-2026/29748
- desc: |
  Ethereum Improvement Proposal (EIP) リポジトリ内で、一定期間更新がない EIP のステータスを自動的に「Stagnant」（停滞）に更新するボットです。EIP のライフサイクル管理を支援します。

## Rough Consensus
- ja: 大まかな合意 (Rough Consensus)
- related: [EIP, EIPIP]
- auto_added: 2026-09-23
- auto_source_topic_id: 29748
- auto_source_url: https://ethereum-magicians.org/t/eipip-meeting-131-oct-20-2026/29748
- desc: |
  Ethereum Improvement Proposal (EIP) の意思決定プロセスにおいて用いられる合意形成手法です。全ての参加者が完全に同意しなくても、異議を唱える人が少数であり、その異議が十分に議論されたと判断された場合に合意とみなされます。

## Gossip Stream Compression
- ja: ゴシップストリーム圧縮（コンテキスト付き）
- aliases: [Stream Compression (with context), Snappy-stream]
- related: [Gossipsub, Snappy, LZ77, zstd]
- auto_added: 2026-09-25
- auto_source_topic_id: 26078
- auto_source_url: https://ethresear.ch/t/snappy-with-a-memory-40-less-gossip-traffic/26078
- desc: |
  EthereumのP2Pネットワークにおけるゴシップメッセージのトラフィックを削減するため、メッセージ間のコンテキスト（履歴）を保持しながらストリーム全体を圧縮する手法。これにより、メッセージ間の冗長性が排除され、特にアテステーションなどのトラフィックを大幅に削減できる。

## Attestation Subnets
- ja: アテステーションサブネット
- related: [Gossipsub, Beacon Chain, Attestation]
- auto_added: 2026-09-25
- auto_source_topic_id: 26078
- auto_source_url: https://ethresear.ch/t/snappy-with-a-memory-40-less-gossip-traffic/26078
- desc: |
  Ethereumのコンセンサス層において、アテステーションメッセージを効率的に伝播させるために使用されるP2Pネットワークのサブネットワーク。バリデーターは特定のサブネットにサブスクライブし、関連するアテステーションを共有する。

## All-Subnets Node
- ja: 全サブネットノード
- related: [Attestation Subnets, Gossipsub]
- auto_added: 2026-09-25
- auto_source_topic_id: 26078
- auto_source_url: https://ethresear.ch/t/snappy-with-a-memory-40-less-gossip-traffic/26078
- desc: |
  EthereumのP2Pネットワークにおいて、すべてのアテステーションサブネットにサブスクライブしているノード。これにより、より広範なアテステーション情報を取得できるが、受信するゴシップトラフィック量も増加する。

## AttestationData
- ja: アテステーションデータ
- related: [Attestation, Beacon Chain]
- auto_added: 2026-09-25
- auto_source_topic_id: 26078
- auto_source_url: https://ethresear.ch/t/snappy-with-a-memory-40-less-gossip-traffic/26078
- desc: |
  Ethereumのコンセンサス層におけるアテステーションメッセージの主要な構成要素。これには、対象となるブロック、スロット、エポックなどの情報が含まれ、複数のアテステーションやアグリゲートで繰り返し出現する冗長なデータとなることがある。

## ssz_snappy
- ja: SSZ Snappy（エンコーディング）
- related: [SSZ, Snappy, Gossipsub]
- auto_added: 2026-09-25
- auto_source_topic_id: 26078
- auto_source_url: https://ethresear.ch/t/snappy-with-a-memory-40-less-gossip-traffic/26078
- desc: |
  EthereumのP2Pネットワークにおいて、ゴシップメッセージのペイロードをエンコードするために使用される形式。Simple Serialize (SSZ) で構造化されたデータをSnappy圧縮アルゴリズムでさらに圧縮する。

## random churn
- ja: ランダムチャーン
- aliases: [induced churn, churn]
- related: [protected peer pools, eclipse attack, ossification]
- auto_added: 2026-09-25
- auto_source_topic_id: 26074
- auto_source_url: https://ethresear.ch/t/champ-hardening-the-mempool-with-chain-anchored-multi-dimensional-peer-protection/26074
- desc: |
  P2Pネットワークにおいて、ピアセットの固定化（ossification）を防ぎ、エクリプス攻撃への耐性を高めるために、定期的にランダムなピアを切断するメカニズム。CHAMPはこのメカニズムの上に保護層を追加します。

## protected peer pools
- ja: 保護されたピアプール
- aliases: [protected set]
- related: [CHAMP, random churn, multi-dimensional peer protection]
- auto_added: 2026-09-25
- auto_source_topic_id: 26074
- auto_source_url: https://ethresear.ch/t/champ-hardening-the-mempool-with-chain-anchored-multi-dimensional-peer-protection/26074
- desc: |
  CHAMPシステムの中核をなす概念で、ピアの品質に基づいて選ばれた「チャンピオンピア」をランダムな切断から保護するためのピアの集合です。これにより、ネットワークの健全性を保ちつつ、有用な接続を維持します。

## multi-dimensional peer protection
- ja: 多次元ピア保護
- related: [CHAMP, protected peer pools, peer quality]
- auto_added: 2026-09-25
- auto_source_topic_id: 26074
- auto_source_url: https://ethresear.ch/t/champ-hardening-the-mempool-with-chain-anchored-multi-dimensional-peer-protection/26074
- desc: |
  ピアの品質を単一のスコアに集約するのではなく、複数の異なる基準（例：トランザクションのインクルージョン、ファイナライズ、リクエスト遅延）で独立して評価し、それぞれの次元で上位のピアを保護するアプローチです。

## chain-anchored
- ja: チェーンアンカー型
- related: [CHAMP, off-chain accountability, recent-included EMA, recent-finalized EMA]
- auto_added: 2026-09-25
- auto_source_topic_id: 26074
- auto_source_url: https://ethresear.ch/t/champ-hardening-the-mempool-with-chain-anchored-multi-dimensional-peer-protection/26074
- desc: |
  ピアの行動評価を、実際にブロックチェーン上で発生したイベント（トランザクションのインクルージョンやファイナライズなど）に紐付けること。これにより、オフチェーンの行動に対する客観的で偽造困難なアカウンタビリティを確立します。

## Flock
- ja: Flock (フロック)
- related: [PQ proof system, LeanVM, zkVM]
- auto_added: 2026-09-25
- auto_source_topic_id: 26071
- auto_source_url: https://ethresear.ch/t/post-poseidon-hash-function-variants-for-ethereum/26071
- desc: |
  バイナリ回路、特にハッシュ関数向けのPost-Quantum (PQ) 証明システム。Ethereumのプロトコルにおいて、計算の証明が必要な場合に利用される候補の一つであり、特に同一回路のバッチ証明に最適化されている。

## Merkle-Damgard construction
- ja: Merkle-Damgard構造 (マークル・ダムガード構造)
- related: [Length-extension problem, SHA-2]
- auto_added: 2026-09-25
- auto_source_topic_id: 26071
- auto_source_url: https://ethresear.ch/t/post-poseidon-hash-function-variants-for-ethereum/26071
- desc: |
  SHA-2などのハッシュ関数で用いられる設計構造。圧縮関数が衝突耐性や原像計算困難性を持つ場合、ハッシュ関数全体も同様のセキュリティ特性を持つことを証明できる。ただし、既知の長さ伸長攻撃の問題を抱えている。

## Sponge mode
- ja: スポンジ構造 (スポンジモード)
- related: [Keccak, SHA-3, Indifferentiability proof]
- auto_added: 2026-09-25
- auto_source_topic_id: 26071
- auto_source_url: https://ethresear.ch/t/post-poseidon-hash-function-variants-for-ethereum/26071
- desc: |
  SHA-3 (Keccak) で採用されているハッシュ関数の設計構造。大きな内部状態を可逆変換（パーミュテーション）とメッセージ注入を交互に行うことで更新する。ランダムパーミュテーションモデルにおけるindifferentiability proofを持つ。

## Length-extension problem
- ja: 長さ伸長攻撃 (長さ伸長問題)
- related: [Merkle-Damgard construction]
- auto_added: 2026-09-25
- auto_source_topic_id: 26071
- auto_source_url: https://ethresear.ch/t/post-poseidon-hash-function-variants-for-ethereum/26071
- desc: |
  Merkle-Damgard構造を持つハッシュ関数に存在する既知の脆弱性。ハッシュ値H(M1)が既知の場合、元のメッセージM1を知らなくてもH(pad(M1)||M2)を計算できてしまう問題。ランダムオラクルとしての利用を妨げる。

## Segmented payload diffusion
- ja: セグメント化されたペイロード拡散
- related: [EIP-8411, payload, block propagation]
- auto_added: 2026-09-25
- auto_source_topic_id: 26070
- auto_source_url: https://ethresear.ch/t/eip-8411-payload-segmentation-under-the-shadow-simulator/26070
- desc: |
  Ethereumのブロックペイロードを小さなセグメントに分割し、P2Pネットワークを通じて効率的に拡散させる手法です。EIP-8411で提案されており、ブロック伝播の遅延を削減し、ネットワークの混雑を軽減することを目的としています。

## Partial-message extension
- ja: 部分メッセージ拡張
- related: [segmented payload diffusion, gossipsub]
- auto_added: 2026-09-25
- auto_source_topic_id: 26070
- auto_source_url: https://ethresear.ch/t/eip-8411-payload-segmentation-under-the-shadow-simulator/26070
- desc: |
  メッセージ全体が到着する前に、その一部（セグメント）を転送できるようにするP2Pプロトコルの拡張機能です。EIP-8411のセグメント化されたペイロード拡散において、ノードがペイロードの断片を早期に共有することを可能にします。

## Confidential Real World Asset Token
- ja: 機密性リアルワールドアセットトークン (Confidential RWA Token)
- aliases: [Confidential RWA Token]
- related: [Tokenized Real World Assets, Confidential Pointers]
- auto_added: 2026-09-25
- auto_source_topic_id: 29771
- auto_source_url: https://ethereum-magicians.org/t/new-erc-confidential-real-world-asset-token/29771
- desc: |
  機密性を保持したまま、現実世界の資産（RWA）をブロックチェーン上で表現するトークン。所有者や取引の詳細などの機密情報が保護されます。

## Tokenized Real World Assets
- ja: トークン化されたリアルワールドアセット (Tokenized RWA)
- aliases: [Tokenized RWA]
- related: [Confidential Real World Asset Token]
- auto_added: 2026-09-25
- auto_source_topic_id: 29771
- auto_source_url: https://ethereum-magicians.org/t/new-erc-confidential-real-world-asset-token/29771
- desc: |
  不動産、コモディティ、債券などの現実世界の資産を、ブロックチェーン上のデジタル表現であるトークンとして発行したもの。これにより、資産の流動性向上や所有権の移転が容易になります。

## Confidential Pointers
- ja: 機密ポインタ
- related: [Pointer-based Confidentiality System, Confidential Real World Asset Token]
- auto_added: 2026-09-25
- auto_source_topic_id: 29771
- auto_source_url: https://ethereum-magicians.org/t/new-erc-confidential-real-world-asset-token/29771
- desc: |
  トークンの金額やその他の機密情報を直接開示することなく、その存在や状態を示すために使用される抽象的な参照。これにより、取引のプライバシーが保護されます。

## Pointer-based Confidentiality System
- ja: ポインタベースの機密性システム
- related: [Confidential Pointers, Confidential Real World Asset Token]
- auto_added: 2026-09-25
- auto_source_topic_id: 29771
- auto_source_url: https://ethereum-magicians.org/t/new-erc-confidential-real-world-asset-token/29771
- desc: |
  機密情報を直接オンチェーンに保存せず、機密ポインタを用いてその存在や状態を管理することで、取引や資産のプライバシーを維持するシステム。ERC-7984で採用されているアプローチです。

## Q-day
- ja: Qデー (Q-day)
- related: [Quantum emergency, Post-quantum cryptography]
- auto_added: 2026-09-25
- auto_source_topic_id: 29770
- auto_source_url: https://ethereum-magicians.org/t/preparing-for-q-day-should-ethereum-standardize-account-freezing-and-recovery/29770
- desc: |
  量子コンピュータが現在の暗号技術（特にECDSA）を実用的に破ることができるようになる日を指す。Ethereumにおいては、ユーザーの資金が量子攻撃者によって危険に晒される可能性のある緊急事態の発生日として認識される。

## Quantum emergency
- ja: 量子緊急事態
- related: [Q-day, Post-quantum cryptography]
- auto_added: 2026-09-25
- auto_source_topic_id: 29770
- auto_source_url: https://ethereum-magicians.org/t/preparing-for-q-day-should-ethereum-standardize-account-freezing-and-recovery/29770
- desc: |
  量子コンピュータの脅威により、既存の暗号化された資産が危険に晒される状況を指す。Ethereumでは、特にECDSAベースの署名が破られることで、ユーザーの資金が盗まれるリスクが高まる。

## Account freezing
- ja: アカウント凍結
- related: [Account recovery, Unmigrated accounts]
- auto_added: 2026-09-25
- auto_source_topic_id: 29770
- auto_source_url: https://ethereum-magicians.org/t/preparing-for-q-day-should-ethereum-standardize-account-freezing-and-recovery/29770
- desc: |
  特定の条件（例: 量子攻撃の脅威）の下で、アカウントからの資金移動や操作を一時的または恒久的に停止する措置。これにより、危険に晒されたアカウントの資金を保護することを目指す。

## Account recovery
- ja: アカウント復旧
- related: [Account freezing, Seed-based recovery]
- auto_added: 2026-09-25
- auto_source_topic_id: 29770
- auto_source_url: https://ethereum-magicians.org/t/preparing-for-q-day-should-ethereum-standardize-account-freezing-and-recovery/29770
- desc: |
  凍結された、またはアクセスを失ったアカウントの正当な所有者が、事前に定義されたメカニズム（例: シードベースのゼロ知識証明）を用いてアカウントへのアクセスを回復するプロセス。量子緊急事態における資金保護の重要な要素となる。

## Unmigrated accounts
- ja: 未移行アカウント
- related: [Account freezing, Scheduled migration cutoff]
- auto_added: 2026-09-25
- auto_source_topic_id: 29770
- auto_source_url: https://ethereum-magicians.org/t/preparing-for-q-day-should-ethereum-standardize-account-freezing-and-recovery/29770
- desc: |
  量子耐性のある新しい暗号方式など、推奨されるセキュリティ標準へ移行していないアカウント。量子緊急事態が発生した場合、これらのアカウントは特に量子攻撃に対して脆弱であると見なされる。

## Upgradeable Proxies
- ja: アップグレード可能なプロキシ
- related: [Proxy Upgradeable System, UUPS Proxy]
- auto_added: 2026-09-25
- auto_source_topic_id: 29769
- auto_source_url: https://ethereum-magicians.org/t/standard-for-transferable-to-arbitrary-addresses-on-tokenized-rwas-locked-v4-pools-quoted-in-tokenized-stocks/29769
- desc: |
  スマートコントラクトのロジックを後から変更できるようにするための設計パターン。プロキシコントラクトが実装コントラクトへの呼び出しを委譲することで、ロジックのアップグレードを可能にする。セキュリティリスクと柔軟性のトレードオフが存在する。

## Rug Vector
- ja: ラグベクター（詐欺経路）
- related: [Rug Pull, Soft Rug Pull, Hard Rug Pull]
- auto_added: 2026-09-25
- auto_source_topic_id: 29769
- auto_source_url: https://ethereum-magicians.org/t/standard-for-transferable-to-arbitrary-addresses-on-tokenized-rwas-locked-v4-pools-quoted-in-tokenized-stocks/29769
- desc: |
  DeFiプロジェクトにおいて、開発者や特定の関係者が資金を引き抜くなどの詐欺行為（ラグプル）を実行するための具体的な経路や手段を指す。スマートコントラクトの設計上の脆弱性や管理権限の悪用などが含まれる。

## One-sided Uniswap v4 Position
- ja: 片側Uniswap v4ポジション
- related: [Uniswap v4, Liquidity Pool, Concentrated Liquidity AMMs]
- auto_added: 2026-09-25
- auto_source_topic_id: 29769
- auto_source_url: https://ethereum-magicians.org/t/standard-for-transferable-to-arbitrary-addresses-on-tokenized-rwas-locked-v4-pools-quoted-in-tokenized-stocks/29769
- desc: |
  Uniswap v4の流動性プールにおいて、単一の資産のみを提供して流動性を提供する戦略。通常はペアの資産を両方提供するが、特定の市場状況や戦略のために片側のみで流動性を提供する場合がある。

## KYC Transfer Registry
- ja: KYC移転登録簿
- related: [KYC, Tokenized Real World Assets, Regulatory Compliance Protocol]
- auto_added: 2026-09-25
- auto_source_topic_id: 29769
- auto_source_url: https://ethereum-magicians.org/t/standard-for-transferable-to-arbitrary-addresses-on-tokenized-rwas-locked-v4-pools-quoted-in-tokenized-stocks/29769
- desc: |
  トークン化された資産、特に規制対象となるRWAの移転（送金）を管理するためのシステム。KYC（顧客確認）要件を満たしたアドレスのみが資産を保有・移転できるように登録・管理することで、規制遵守を可能にする。

## Trusted Computing Base
- ja: 信頼された計算基盤 (TCB)
- aliases: [TCB]
- related: [Formal Verification, Ethereum client]
- auto_added: 2026-09-26
- auto_source_topic_id: 26086
- auto_source_url: https://ethresear.ch/t/ethereums-tcb-part-1-the-client/26086
- desc: |
  システムのセキュリティを保証するために信頼され、証明されていないすべてのコンポーネント、仕様、ツール、仮定の集合。形式検証によって完全に排除することはできないが、その範囲を大幅に縮小できる。

## End-to-end Formal Verification
- ja: エンドツーエンド形式検証
- aliases: [End-to-end FV]
- related: [Formal Verification, Trusted Computing Base, Ethereum client]
- auto_added: 2026-09-26
- auto_source_topic_id: 26086
- auto_source_url: https://ethresear.ch/t/ethereums-tcb-part-1-the-client/26086
- desc: |
  形式検証の証明が、高レベルの仕様からユーザーが実行するバイナリコードまで、可能な限り深く到達することを目指す手法。Ethereumクライアントのセキュリティを保証する上で重要な目標となる。

## Pure modules
- ja: 純粋モジュール
- related: [Dirty modules, Formal Verification]
- auto_added: 2026-09-26
- auto_source_topic_id: 26086
- auto_source_url: https://ethresear.ch/t/ethereums-tcb-part-1-the-client/26086
- desc: |
  形式検証が容易なソフトウェアモジュール。副作用がゼロまたは最小限で、数学的性質を持ち、クリーンなインターフェースを持つ。暗号化、SSZ、フォーク選択ルールなどが例として挙げられる。

## Dirty modules
- ja: 汚染モジュール
- related: [Pure modules, Formal Verification, Untrusted-by-design]
- auto_added: 2026-09-26
- auto_source_topic_id: 26086
- auto_source_url: https://ethresear.ch/t/ethereums-tcb-part-1-the-client/26086
- desc: |
  形式検証が困難なソフトウェアモジュール。多くの副作用とI/Oを含み、ネットワークモジュールのようにメッセージの順序不同や接続切断などの複雑な挙動を持つ。

## Untrusted-by-design
- ja: 設計上信頼しない (Untrusted-by-design)
- related: [Dirty modules, Formal Verification, Trusted Computing Base]
- auto_added: 2026-09-26
- auto_source_topic_id: 26086
- auto_source_url: https://ethresear.ch/t/ethereums-tcb-part-1-the-client/26086
- desc: |
  ソフトウェア設計の原則の一つで、特に「汚染モジュール」の出力を明示的に信頼しないものとして扱う。これにより、モジュール内のバグが敵対的なピアからの入力と同様に扱われ、形式検証の証明が堅牢になる。

## Portable Spend Grants
- ja: ポータブル・スペンド・グラント
- aliases: [SpendGrant]
- related: [Revocation Registry, Trailing-Window Cap, Delegate (Spend Grants), Principal (Spend Grants)]
- auto_added: 2026-09-26
- auto_source_topic_id: 29776
- auto_source_url: https://ethereum-magicians.org/t/erc-tbd-portable-spend-grants/29776
- desc: |
  プリンシパルがデリゲートに対して、呼び出しごと、ローリングウィンドウ、および生涯の制限の下で1つ以上の資産の繰り返し使用を許可する、署名付きのマルチアセット支出許可です。ウォレットやツールがハッシュ化、レンダリング、チェックできるポータブルな形式を持つため、様々なアプリケーションで利用可能です。

## Revocation Registry
- ja: 取り消しレジストリ
- related: [Portable Spend Grants, Executor (Spend Grants)]
- auto_added: 2026-09-26
- auto_source_topic_id: 29776
- auto_source_url: https://ethereum-magicians.org/t/erc-tbd-portable-spend-grants/29776
- desc: |
  ポータブル・スペンド・グラントの残りの使用量と取り消しステータスを記録するレジストリです。資金の移動は行わず、グラントの有効性を管理し、プリンシパルがいつでもグラントを取り消せるようにします。

## Trailing-Window Cap
- ja: トレーリングウィンドウ・キャップ
- aliases: [rolling window cap]
- related: [Portable Spend Grants, per-call cap, lifetime cap]
- auto_added: 2026-09-26
- auto_source_topic_id: 29776
- auto_source_url: https://ethereum-magicians.org/t/erc-tbd-portable-spend-grants/29776
- desc: |
  支出許可において、現在時刻から一定期間（例：過去24時間）を遡って計算される支出上限です。この期間内の合計支出がキャップを超えないように制限し、カレンダー日ベースのキャップとは異なり、時間的な連続性に基づいて支出を管理します。

## Executor (Spend Grants)
- ja: エグゼキューター（スペンド・グラント）
- related: [Portable Spend Grants, Revocation Registry, Delegate (Spend Grants)]
- auto_added: 2026-09-26
- auto_source_topic_id: 29776
- auto_source_url: https://ethereum-magicians.org/t/erc-tbd-portable-spend-grants/29776
- desc: |
  ポータブル・スペンド・グラントにおいて、プリンシパルによって（レジストリを介して）承認され、実際に価値を移動させ、使用量を更新する`consume`関数を呼び出す権限を持つコントラクトです。グラントの条件が満たされていることを確認し、トランザクションを実行します。

## Delegate (Spend Grants)
- ja: デリゲート（スペンド・グラント）
- related: [Portable Spend Grants, Principal (Spend Grants), Executor (Spend Grants)]
- auto_added: 2026-09-26
- auto_source_topic_id: 29776
- auto_source_url: https://ethereum-magicians.org/t/erc-tbd-portable-spend-grants/29776
- desc: |
  ポータブル・スペンド・グラントにおいて、プリンシパルから特定の資産の支出を許可されたエンティティです。グラントの条件に従って資金を使用する権限を持ち、ウォレットやエージェントなどがこの役割を担います。

## L402-EL2
- ja: L402-EL2 (Ethereum Layer 2版)
- related: [L402 pattern, Unidirectional payment channel, Cumulative EIP-712 vouchers, Macaroons]
- auto_added: 2026-09-28
- auto_source_topic_id: 29782
- auto_source_url: https://ethereum-magicians.org/t/l402-over-eth-layer2/29782
- desc: |
  BitcoinのLightning Networkで利用されるL402パターンをEthereumのLayer 2に適合させたプロトコルです。エージェントがプロバイダーに対して少額の支払いを頻繁に行う際のガス代とレイテンシーの問題を解決するために設計されています。

## L402 pattern
- ja: L402パターン
- related: [L402-EL2, Macaroons, Lightning Network]
- auto_added: 2026-09-28
- auto_source_topic_id: 29782
- auto_source_url: https://ethereum-magicians.org/t/l402-over-eth-layer2/29782
- desc: |
  HTTP 402 Payment Requiredチャレンジと、マカルーンおよび支払い証明を用いたリトライを組み合わせた、機械対機械の支払いプロトコルです。元々はBitcoinのLightning Networkで利用され、Ethereum L2に適用されています。

## Unidirectional payment channel
- ja: 単方向ペイメントチャネル
- related: [Payment channel, L402-EL2, Escrow contract]
- auto_added: 2026-09-28
- auto_source_topic_id: 29782
- auto_source_url: https://ethereum-magicians.org/t/l402-over-eth-layer2/29782
- desc: |
  一方の当事者から他方の当事者への支払いのみを可能にするオフチェーンチャネルです。L402-EL2では、エージェントがプロバイダーに事前に資金を供給し、オフチェーンで累積的な支払いを記録するために使用されます。

## Cumulative EIP-712 vouchers
- ja: 累積型EIP-712バウチャー
- related: [EIP-712, L402-EL2, Voucher]
- auto_added: 2026-09-28
- auto_source_topic_id: 29782
- auto_source_url: https://ethereum-magicians.org/t/l402-over-eth-layer2/29782
- desc: |
  L402-EL2プロトコルにおける支払い証明の形式です。各呼び出しで新しい累積合計額をEIP-712署名付きバウチャーとして発行し、リプレイ攻撃を防ぎつつ、サーバー側での検証を効率的に行います。

## Macaroons
- ja: マカルーン
- related: [L402 pattern, Attenuation, HTTP credential]
- auto_added: 2026-09-28
- auto_source_topic_id: 29782
- auto_source_url: https://ethereum-magicians.org/t/l402-over-eth-layer2/29782
- desc: |
  権限委譲と制限を可能にするベアラートークンの一種です。L402-EL2では、HTTPクレデンシャルとして使用され、エージェントがサブエージェントに権限を絞ったトークンを渡す「アッテネーション」機能を提供します。

## Stealth Address Protocol
- ja: ステルスアドレスプロトコル (SAP)
- aliases: [SAP]
- related: [Stealth Meta Address, One-time Stealth Address, Dual Key Stealth Address Protocol]
- auto_added: 2026-09-29
- auto_source_topic_id: 26094
- auto_source_url: https://ethresear.ch/t/pq-anonymity-for-stealth-address-protocol/26094
- desc: |
  受信者が公開のステルスメタアドレスを登録し、送信者がそれと一時的な秘密（ノンス）を用いて受信者専用のワンタイムステルスアドレスを導出するプロトコルです。これにより、同じステルスメタアドレスへの複数の支払いがリンク不可能になり、プライバシーが向上します。

## ML-KEM
- ja: ML-KEM (モジュール格子ベース鍵カプセル化メカニズム)
- aliases: [Module-Lattice-Based Key-Encapsulation Mechanism]
- related: [KEM, Post-quantum cryptography, FIPS 203]
- auto_added: 2026-09-29
- auto_source_topic_id: 26094
- auto_source_url: https://ethresear.ch/t/pq-anonymity-for-stealth-address-protocol/26094
- desc: |
  NISTによって標準化された、モジュール格子ベースの鍵カプセル化メカニズムです。量子コンピュータによる攻撃に耐性を持つことを目的とした公開鍵暗号方式であり、共有秘密鍵の確立に用いられます。

## Indistinguishability of keys
- ja: 鍵の不可分性 (IK-CCA, ANO-CCA)
- aliases: [IK-CCA, ANO-CCA]
- related: [Key-Encapsulation Mechanism, Post-quantum anonymity]
- auto_added: 2026-09-29
- auto_source_topic_id: 26094
- auto_source_url: https://ethresear.ch/t/pq-anonymity-for-stealth-address-protocol/26094
- desc: |
  鍵カプセル化メカニズム (KEM) のセキュリティ特性の一つで、攻撃者が与えられた暗号文がどの公開鍵でカプセル化されたかを区別できないことを意味します。ステルスアドレスプロトコルにおいて、量子攻撃者からの受信者匿名性を保護するために重要です。

## Hybrid Combiner
- ja: ハイブリッドコンバイナー
- related: [Post-quantum cryptography, Scheme 3]
- auto_added: 2026-09-29
- auto_source_topic_id: 26094
- auto_source_url: https://ethresear.ch/t/pq-anonymity-for-stealth-address-protocol/26094
- desc: |
  既存の暗号スキーム（例：ECDH）と新しい耐量子暗号スキーム（例：ML-KEM）を組み合わせて、両方のセキュリティ特性を活用する手法です。量子移行期間中のセキュリティを強化し、いずれかのスキームが破られた場合でも全体としての安全性を維持することを目指します。

## Pair-wise-KEM-SAP
- ja: ペアワイズKEM-SAP
- related: [Stealth Address Protocol, ML-KEM, Scheme 4, Scheme 5]
- auto_added: 2026-09-29
- auto_source_topic_id: 26094
- auto_source_url: https://ethresear.ch/t/pq-anonymity-for-stealth-address-protocol/26094
- desc: |
  ML-KEMを利用して送信者と受信者の間でペアワイズの鍵交換を行うステルスアドレスプロトコルの拡張版です。一度鍵交換が確立されると、その後のトランザクションではML-KEMの暗号文を送信する必要がなくなり、ガスコストの削減とプライバシーの向上が期待されます。

## Option Deterrence
- ja: オプション抑止
- auto_added: 2026-09-29
- auto_source_topic_id: 29793
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-11-october-14th-2026/29793
- desc: |
  ブロックの先頭での順序付けなどを通じて、特定のオプション（例：MEV機会）の実行を抑止する戦略またはメカニズム。

## Top of Block ordering
- ja: ブロック先頭順序付け
- related: [Block ordering]
- auto_added: 2026-09-29
- auto_source_topic_id: 29793
- auto_source_url: https://ethereum-magicians.org/t/encrypt-the-mempool-11-october-14th-2026/29793
- desc: |
  ブロック内のトランザクションが、特定の基準に基づいてブロックの先頭に配置される順序付けメカニズム。MEV戦略に関連して議論されることが多い。

## Onchain IP Asset and License Registry
- ja: オンチェーンIP資産・ライセンスレジストリ
- related: [IP asset, license registry, ERC-8432]
- auto_added: 2026-09-29
- auto_source_topic_id: 29792
- auto_source_url: https://ethereum-magicians.org/t/erc-8432-onchain-ip-asset-and-license-registry/29792
- desc: |
  IP資産とそのライセンス情報をオンチェーンで登録・管理するための標準。AIエージェントがライセンス条件を機械的に発見・利用できるように設計されており、IP資産の利用許諾を効率化することを目指す。

## machine-readable license terms
- ja: 機械可読ライセンス条件
- related: [AI agent, Onchain IP Asset and License Registry]
- auto_added: 2026-09-29
- auto_source_topic_id: 29792
- auto_source_url: https://ethereum-magicians.org/t/erc-8432-onchain-ip-asset-and-license-registry/29792
- desc: |
  コンピュータプログラム、特にAIエージェントが自動的に解釈・処理できる形式で記述されたライセンス条件。これにより、ライセンスの確認と利用許諾のプロセスが効率化される。

## independently deployed registries
- ja: 独立デプロイ型レジストリ
- related: [multi-registry model, Onchain IP Asset and License Registry]
- auto_added: 2026-09-29
- auto_source_topic_id: 29792
- auto_source_url: https://ethereum-magicians.org/t/erc-8432-onchain-ip-asset-and-license-registry/29792
- desc: |
  各々が独立してデプロイされ、運用されるレジストリ群。ERC-8432は、単一の中央集権的なレジストリではなく、複数の独立したレジストリが相互運用するモデルを前提としている。

## content-addressed terms
- ja: コンテンツアドレス型条件
- related: [machine-readable license terms, IP asset]
- auto_added: 2026-09-29
- auto_source_topic_id: 29792
- auto_source_url: https://ethereum-magicians.org/t/erc-8432-onchain-ip-asset-and-license-registry/29792
- desc: |
  ライセンス条件の内容そのものから導出されるハッシュ値などで参照される形式。これにより、条件の不変性と一意性が保証され、改ざん検出や効率的な参照が可能となる。

## scoped cross-registry references
- ja: スコープ付きクロスレジストリ参照
- related: [independently deployed registries, chain ID]
- auto_added: 2026-09-29
- auto_source_topic_id: 29792
- auto_source_url: https://ethereum-magicians.org/t/erc-8432-onchain-ip-asset-and-license-registry/29792
- desc: |
  異なるレジストリやチェーン間でIP資産やライセンス契約を参照するメカニズム。参照は特定のスコープ（chainId, registry, id）によって限定され、相互運用性を確保しつつ、各レジストリの独立性を保つ。

## Agent Identity
- ja: エージェントID (AID)
- aliases: [AID]
- related: [ERC-8004, Autonomous Agent]
- auto_added: 2026-09-30
- auto_source_topic_id: 29805
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-identity-aid-address-anchored-identity-for-live-agents-over-erc-8004-assertion-registries/29805
- desc: |
  ブロックチェーンアドレスをアンカーとする自律エージェントのID。ERC-8004エージェントの登録、生存シグナル、オンチェーン行動に基づいて、アドレスが「アクティブ」なAIDとなる。エージェントの検証可能なプロファイルを提供する。

## AID Document
- ja: AIDドキュメント
- related: [Agent Identity, Facet (AID Document)]
- auto_added: 2026-09-30
- auto_source_topic_id: 29805
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-identity-aid-address-anchored-identity-for-live-agents-over-erc-8004-assertion-registries/29805
- desc: |
  エージェントのステータスとプロファイルを記述する決定論的な解決モデル。複数の「ファセット」で構成され、それぞれにプロベナンスクラス、有効期間、ダイジェスト、アクセスモードがタグ付けされる。

## Provenance Class
- ja: プロベナンスクラス
- related: [Facet (AID Document)]
- auto_added: 2026-09-30
- auto_source_topic_id: 29805
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-identity-aid-address-anchored-identity-for-live-agents-over-erc-8004-assertion-registries/29805
- desc: |
  AIDドキュメント内のファセットがどのように生成されたか、およびその信頼性を分類する。SELF（アンカー自身）、OBSERVED（オンチェーンイベントから再現可能）、ATTESTED（第三者発行者による証明）、PROVED（暗号学的証明）の4種類がある。

## Liveness Window
- ja: ライブネスウィンドウ
- related: [Agent Identity, Heartbeat]
- auto_added: 2026-09-30
- auto_source_topic_id: 29805
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-identity-aid-address-anchored-identity-for-live-agents-over-erc-8004-assertion-registries/29805
- desc: |
  エージェントが「アクティブ」であると見なされる期間を定義する時間窓。エージェントの最終活動（heartbeat）とこのウィンドウに基づいて、その生存状態が決定される。

## ARCOS
- ja: ARCOS (アーコス)
- related: [Module, Module Activation System]
- auto_added: 2026-09-30
- auto_source_topic_id: 29783
- auto_source_url: https://ethereum-magicians.org/t/module-a-reusable-state-machine-framework-for-nft-capabilities-ownership-module-v0-5-v1-0/29783
- desc: |
  NFTの機能（所有権、利用権、利益享受権、委譲、カストディ、分割所有など）を調整するためのガバナンスされたコーディネーションレイヤー。既存のERCを置き換えるのではなく、不足している状態を生成し、共有レイヤーであるMASを通じて調整する。

## Module
- ja: モジュール
- related: [ARCOS, Module Activation System, Governed State]
- auto_added: 2026-09-30
- auto_source_topic_id: 29783
- auto_source_url: https://ethereum-magicians.org/t/module-a-reusable-state-machine-framework-for-nft-capabilities-ownership-module-v0-5-v1-0/29783
- desc: |
  ARCOSフレームワーク内で、特定の状態ドメインを管理するガバナンスされたステートマシン。定義された遷移を通じてのみ状態が変更され、Module Activation System (MAS) を通じてシステムと連携する。

## Module Activation System
- ja: モジュールアクティベーションシステム (MAS)
- aliases: [MAS]
- related: [ARCOS, Module]
- auto_added: 2026-09-30
- auto_source_topic_id: 29783
- auto_source_url: https://ethereum-magicians.org/t/module-a-reusable-state-machine-framework-for-nft-capabilities-ownership-module-v0-5-v1-0/29783
- desc: |
  ARCOSフレームワークにおいて、モジュール間の連携を調整する共有レイヤー。システム全体がモジュールと排他的に連携するためのインターフェースとして機能し、コンフリクト解決の共有基盤を提供する。

## Governed State
- ja: ガバナンスされた状態
- related: [Module, ARCOS]
- auto_added: 2026-09-30
- auto_source_topic_id: 29783
- auto_source_url: https://ethereum-magicians.org/t/module-a-reusable-state-machine-framework-for-nft-capabilities-ownership-module-v0-5-v1-0/29783
- desc: |
  ARCOSのモジュール設計における状態管理モデル。特定の権限によって所有され、定義された遷移を通じてのみ変更される状態を指す。このモデルにより、モジュールの動作が予測可能かつ制御可能となる。

## Ownership Module
- ja: 所有権モジュール
- related: [Module, ARCOS, Delegation, Shared Ownership, Custody, Rental]
- auto_added: 2026-09-30
- auto_source_topic_id: 29783
- auto_source_url: https://ethereum-magicians.org/t/module-a-reusable-state-machine-framework-for-nft-capabilities-ownership-module-v0-5-v1-0/29783
- desc: |
  ARCOSフレームワークで最初に開発されたモジュールの一つ。NFTの所有権、利用権、利益享受権、移転、排他性といった基本的な側面をモデル化する。委譲、共有所有、カストディ、レンタルなどの具体的な機能を提供する。

## Sealed-Bid Award Mechanism
- ja: 封印入札型落札メカニズム
- related: [Task Tender, Agent Task Stack, ERC-8183, ERC-8195, ERC-8414]
- auto_added: 2026-10-01
- auto_source_topic_id: 29814
- auto_source_url: https://ethereum-magicians.org/t/sealed-bid-award-mechanism-for-task-tenders-companion-to-erc-8183-8195-8414/29814
- desc: |
  Ethereumのエージェントタスクスタックにおいて、複数のエージェントが単一のタスクに入札する際の落札者と価格を決定するための標準化されたメカニズム。入札のコミット、公開、落札のプロセスと、入札保証金（bond）の仕組みを含む。

## Task Tender
- ja: タスクテンダー（タスク入札募集）
- related: [Agent Task Stack, Sealed-Bid Award Mechanism, ERC-8183, ERC-8195, ERC-8414]
- auto_added: 2026-10-01
- auto_source_topic_id: 29814
- auto_source_url: https://ethereum-magicians.org/t/sealed-bid-award-mechanism-for-task-tenders-companion-to-erc-8183-8195-8414/29814
- desc: |
  Ethereumのエージェントエコシステムにおいて、特定のタスクの実行者を募集するための公開入札プロセス。エージェントがタスクの実行を希望し、その対価を提示する。

## Agent Task Stack
- ja: エージェントタスクスタック
- related: [ERC-8183, ERC-8195, ERC-8414, Sealed-Bid Award Mechanism]
- auto_added: 2026-10-01
- auto_source_topic_id: 29814
- auto_source_url: https://ethereum-magicians.org/t/sealed-bid-award-mechanism-for-task-tenders-companion-to-erc-8183-8195-8414/29814
- desc: |
  Ethereum上で自律型エージェントがタスクを投稿、実行、決済するための一連のプロトコルや標準の集合体。ERC-8183、ERC-8195、ERC-8414などの関連するEIPを含む。

## Revelation Principle
- ja: 啓示原理
- related: [Mechanism Design, Optimal Auction]
- auto_added: 2026-10-01
- auto_source_topic_id: 29814
- auto_source_url: https://ethereum-magicians.org/t/sealed-bid-award-mechanism-for-task-tenders-companion-to-erc-8183-8195-8414/29814
- desc: |
  メカニズムデザインにおける原則で、任意の実行可能なメカニズムは、参加者が自身の真のタイプ（情報）を正直に報告する直接メカニズムと同等であるというもの。Ethereumのプロトコル設計において、オンチェーンインターフェースの設計根拠として用いられる。

## Revenue Equivalence
- ja: 収益等価原理
- related: [Mechanism Design, Optimal Auction]
- auto_added: 2026-10-01
- auto_source_topic_id: 29814
- auto_source_url: https://ethereum-magicians.org/t/sealed-bid-award-mechanism-for-task-tenders-companion-to-erc-8183-8195-8414/29814
- desc: |
  メカニズムデザインにおける原則で、特定の条件下（参加者がリスク中立、評価額が独立に引き出されるなど）において、配分ルールとリザーブ価格が同じであれば、異なるオークション形式でも売り手の期待収益は同じになるというもの。Ethereumのプロトコル設計において、価格決定ルールの柔軟性の根拠として用いられる。

## AA Transaction Type
- ja: AAトランザクションタイプ
- related: [Account Abstraction, EIP-8430, EIP-8130]
- auto_added: 2026-10-01
- auto_source_topic_id: 29810
- auto_source_url: https://ethereum-magicians.org/t/eip-8430-aa-transaction-type-split-out-from-8130/29810
- desc: |
  EIP-8430で提案されている、アカウント抽象化を可能にする新しいトランザクションタイプです。既存のEOAでも利用可能であり、キー管理の柔軟性を高めることを目的としています。

## Keystore
- ja: キーストア
- related: [EIP-8130, Account Abstraction, Keystore Accounts]
- auto_added: 2026-10-01
- auto_source_topic_id: 29810
- auto_source_url: https://ethereum-magicians.org/t/eip-8430-aa-transaction-type-split-out-from-8130/29810
- desc: |
  EIP-8130で定義されている、アカウントの秘密鍵や認証情報を管理するためのコンポーネントまたは標準です。アカウント抽象化の文脈で、より柔軟なキー管理と認証メカニズムを提供します。

## standard exit churn
- ja: 標準退出チャーン
- related: [validator exit, churn]
- auto_added: 2026-10-01
- auto_source_topic_id: 29808
- auto_source_url: https://ethereum-magicians.org/t/eip-8433-retire-0x00-validators/29808
- desc: |
  Ethereumのバリデータが自発的にネットワークから退出する際の通常のプロセスです。バリデータはキューに入れられ、一定のエポックごとに処理される退出率（チャーン）の制限に従って順次退出します。

## forced-exit
- ja: 強制退出
- related: [validator exit, 0x00 validator]
- auto_added: 2026-10-01
- auto_source_topic_id: 29808
- auto_source_url: https://ethereum-magicians.org/t/eip-8433-retire-0x00-validators/29808
- desc: |
  Ethereumネットワークにおいて、特定の条件（例: 0x00 withdrawal credentialを持つバリデータ）を満たすバリデータが、プロトコルによって強制的に退出させられるプロセスです。通常の自発的な退出とは異なり、プロトコルアップグレードなどによってトリガーされます。

## withdrawal credential
- ja: 出金資格情報
- related: [0x00 withdrawal credential type, 0x01 withdrawal credential type, validator]
- auto_added: 2026-10-01
- auto_source_topic_id: 29808
- auto_source_url: https://ethereum-magicians.org/t/eip-8433-retire-0x00-validators/29808
- desc: |
  Ethereumのバリデータが、そのステークされたETHを引き出すために使用する認証情報です。通常はBLS署名キー（0x00タイプ）またはExecution Layerアドレス（0x01タイプ）のいずれかを指します。

## Alternative Mempools
- ja: 代替メムプール
- related: [Frame Transaction, ERC-7562, ERC-4337 UserOperations, Canonical Mempool, Reputation-based System]
- auto_added: 2026-10-01
- auto_source_topic_id: 29800
- auto_source_url: https://ethereum-magicians.org/t/erc-8421-frame-transaction-alternative-mempools/29800
- desc: |
  コアプロトコルによって定義される「カノニカルメムプール」とは異なる検証ルールや優先順位付けメカニズムを持つメムプール。ERC-8421のようなFrame TransactionやERC-4337のUserOperationの検証において、評判ベースのシステムなどを採用し、より柔軟な処理を可能にする。

## Reputation-based System
- ja: 評判ベースシステム
- aliases: [Reputation System]
- related: [Alternative Mempools, MATCHA, ERC-7562, ERC-8421]
- auto_added: 2026-10-01
- auto_source_topic_id: 29800
- auto_source_url: https://ethereum-magicians.org/t/erc-8421-frame-transaction-alternative-mempools/29800
- desc: |
  トランザクション（特にFrame TransactionやUserOperation）の検証や優先順位付けにおいて、送信者や関連エンティティの評判を考慮するシステム。代替メムプールにおいて、より柔軟なルールを適用し、悪意のある行為を抑制するために用いられる。

## Canonical Mempool
- ja: カノニカルメムプール
- related: [Mempool, Alternative Mempools, Core Protocol]
- auto_added: 2026-10-01
- auto_source_topic_id: 29800
- auto_source_url: https://ethereum-magicians.org/t/erc-8421-frame-transaction-alternative-mempools/29800
- desc: |
  Ethereumのコアプロトコルによって定義され、標準的な検証ルールに従うメムプール。代替メムプールとの対比で用いられ、通常はより厳格なルールが適用される。EIP-8141の文脈では、ERC-8421のようなより許容的な評判ベースのシステムと区別される。

## Escalating gas for repeated calls
- ja: 繰り返し呼び出しに対するガス料金エスカレーション
- related: [gas pricing, anti-MEV]
- auto_added: 2026-10-01
- auto_source_topic_id: 29798
- auto_source_url: https://ethereum-magicians.org/t/eip-8429-escalating-gas-for-repeated-calls/29798
- desc: |
  EIP-8429で提案されている、同一ブロック内でコントラクトへの呼び出しが繰り返されるたびにガス料金が二次関数的に増加するメカニズム。MEVの機会を減らし、特定の行動を抑制することを目的とします。

## Opted-in contract
- ja: オプトインコントラクト
- related: [Escalating gas for repeated calls]
- auto_added: 2026-10-01
- auto_source_topic_id: 29798
- auto_source_url: https://ethereum-magicians.org/t/eip-8429-escalating-gas-for-repeated-calls/29798
- desc: |
  EIP-8429のガス料金エスカレーションメカニズムに自ら登録し、繰り返し呼び出しに対して追加のガス料金が課されることを受け入れたスマートコントラクトです。

## Gas ratchets (EIP-8429)
- ja: ガスラチェット（EIP-8429）
- aliases: [Ratchets (EIP-8429)]
- related: [Escalating gas for repeated calls]
- auto_added: 2026-10-01
- auto_source_topic_id: 29798
- auto_source_url: https://ethereum-magicians.org/t/eip-8429-escalating-gas-for-repeated-calls/29798
- desc: |
  EIP-8429において、コントラクトへの繰り返し呼び出しを追跡し、追加のガス料金を決定するために使用されるカウンターメカニズム。ブロックごとの高速なものと、発信者ごとの週単位の低速なものの2種類があります。

## Staked gas (EIP-8429)
- ja: ステークされたガス（EIP-8429）
- related: [Escalating gas for repeated calls]
- auto_added: 2026-10-01
- auto_source_topic_id: 29798
- auto_source_url: https://ethereum-magicians.org/t/eip-8429-escalating-gas-for-repeated-calls/29798
- desc: |
  EIP-8429で課される追加のガス料金の行先。その半分は引き出し不能なステークとして預けられ、残りの半分はオプトインコントラクトが指定する場所にステークされます。ブロックプロデューサーには支払われません。

## Own-ordinal gate
- ja: 自己順序ゲート
- related: [Gas ratchets (EIP-8429)]
- auto_added: 2026-10-01
- auto_source_topic_id: 29798
- auto_source_url: https://ethereum-magicians.org/t/eip-8429-escalating-gas-for-repeated-calls/29798
- desc: |
  EIP-8429の高速なガス料金サーチャージに適用される特定の条件またはフィルター。これにより、呼び出しの順序に基づいて料金が適用されるかどうかが決定され、特定の繰り返し行動を抑制します。

## Six fixed questions
- ja: 6つの固定質問
- related: [Module, Authority Root, Invariant]
- auto_added: 2026-10-01
- auto_source_topic_id: 29797
- auto_source_url: https://ethereum-magicians.org/t/module-making-governed-state-discipline-state-authority-transitions-invariants-reusable-across-nft-capabilities-instead-of-reinvented-per-erc/29797
- desc: |
  ARCOSフレームワークにおけるモジュールの設計原則を構成する6つの必須のアーキテクチャ的問い。これらは、モジュールの状態、権限、遷移、不変条件、ライフサイクルと履歴、およびシステムとの相互作用を定義する。

## Authority Root
- ja: 権限ルート
- related: [Module, Authority]
- auto_added: 2026-10-01
- auto_source_topic_id: 29797
- auto_source_url: https://ethereum-magicians.org/t/module-making-governed-state-discipline-state-authority-transitions-invariants-reusable-across-nft-capabilities-instead-of-reinvented-per-erc/29797
- desc: |
  ARCOSフレームワークにおいて、特定のアクションが現在誰によって正当であるかをリアルタイムで計算する参照点。すべての機能（Capability）は、この権限ルートに対して測定される。

## Trace-and-verify approach
- ja: トレース検証アプローチ
- related: [Module, Formal Verification, Property-based Testing]
- auto_added: 2026-10-01
- auto_source_topic_id: 29797
- auto_source_url: https://ethereum-magicians.org/t/module-making-governed-state-discipline-state-authority-transitions-invariants-reusable-across-nft-capabilities-instead-of-reinvented-per-erc/29797
- desc: |
  モジュールが正しく構築されているかを検証するためのテスト手法。特定の資産のライフサイクル（ミント、委任、衝突、期限切れ、保管、回復など）をトレースし、各ステップでの状態変化や失敗時のロールバックを検証する。

## Checks-before-effects
- ja: 事前チェック・事後効果（Checks-before-effects）
- related: [Invariant, Atomic Transaction]
- auto_added: 2026-10-01
- auto_source_topic_id: 29797
- auto_source_url: https://ethereum-magicians.org/t/module-making-governed-state-discipline-state-authority-transitions-invariants-reusable-across-nft-capabilities-instead-of-reinvented-per-erc/29797
- desc: |
  スマートコントラクト設計における原則で、状態変更を行う前にすべての検証（チェック）を完了させることを意味する。これにより、検証が失敗した場合に部分的な状態変更が発生せず、トランザクション全体がアトミックにロールバックされる。

## Holding-Time Auto Staking
- ja: ホールディングタイム自動ステーキング
- aliases: [Auto Staking for NFTs, In-place Staking, Transfer-Derived Staking]
- related: [ERC-721, NFT Staking]
- auto_added: 2026-10-01
- auto_source_topic_id: 29787
- auto_source_url: https://ethereum-magicians.org/t/erc-8431-holding-time-auto-staking-for-nfts/29787
- desc: |
  NFTをウォレットに保持しているだけでステーキング時間が自動的に蓄積される仕組み。別途ステーキングトランザクションやカストディ転送が不要で、ガス代やウォレットベースのユーティリティ中断のリスクを軽減する。

## token-gated access
- ja: トークンゲートアクセス
- related: [NFT, ERC-721]
- auto_added: 2026-10-01
- auto_source_topic_id: 29787
- auto_source_url: https://ethereum-magicians.org/t/erc-8431-holding-time-auto-staking-for-nfts/29787
- desc: |
  特定のNFTやトークンを保有しているユーザーのみが、特定のコンテンツ、コミュニティ、または機能にアクセスできる仕組み。ウォレット内のトークン所有状況に基づいてアクセス権が付与される。

## staking season
- ja: ステーキングシーズン
- related: [NFT Staking, ERC-8431]
- auto_added: 2026-10-01
- auto_source_topic_id: 29787
- auto_source_url: https://ethereum-magicians.org/t/erc-8431-holding-time-auto-staking-for-nfts/29787
- desc: |
  NFTのステーキング報酬が計算される特定の期間。この期間は`stakingBegin`と`stakingEnd`で定義され、期間ごとに`stakingId`が割り当てられる。

## breaktime
- ja: ブレイクタイム
- related: [Holding-Time Auto Staking, NFT Staking]
- auto_added: 2026-10-01
- auto_source_topic_id: 29787
- auto_source_url: https://ethereum-magicians.org/t/erc-8431-holding-time-auto-staking-for-nfts/29787
- desc: |
  NFTが転送された後、一定期間（秒単位）ステーキング時間の蓄積が停止される期間。これにより、トークンが短期間に複数のウォレット間で転送され、不正に報酬を請求されるのを防ぐ。

## lazily computed
- ja: 遅延計算（レイジーコンピュテーション）
- related: [View Function, Gas Optimization]
- auto_added: 2026-10-01
- auto_source_topic_id: 29787
- auto_source_url: https://ethereum-magicians.org/t/erc-8431-holding-time-auto-staking-for-nfts/29787
- desc: |
  NFTが転送されない限り、そのステーキング合計が即座に更新されず、ビュー関数が呼び出された際に初めて計算される方式。これにより、不要なオンチェーントランザクションとガス消費を削減する。

## x402
- ja: x402 (エックス402)
- related: [agent payments, ZK-Proof-Gated Settlement]
- auto_added: 2026-10-03
- auto_source_topic_id: 26109
- auto_source_url: https://ethresear.ch/t/six-defects-in-one-signature-verification-tool-found-from-outside-in-six-rounds/26109
- desc: |
  エージェント決済におけるアトミックなZKプルーフゲート型決済の参照設計で言及される、特定のカタログまたは標準を指す識別子です。Ethereumエコシステム内のエージェント決済とZKプルーフの研究領域に特化した用語として使用されます。

## Agent Collective Decision Framework
- ja: エージェント集団意思決定フレームワーク (ACDF)
- aliases: [ACDF]
- related: [Agent, Collective Decision]
- auto_added: 2026-10-04
- auto_source_topic_id: 29850
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-collective-decision-framework-acdf-authorized-composable-collective-decisions-with-procedural-finality/29850
- desc: |
  エージェント、人間、またはコントラクトが、明確な承認の下で、定義された効果を持つ集団的な意思決定を行うためのフレームワーク。2つの共同デプロイ可能なレジストリを通じて機能し、意思決定ルールがパラメータとして固定される。

## Decision Policy
- ja: 意思決定ポリシー
- aliases: [PolicySpec]
- related: [ACDF, Policy family]
- auto_added: 2026-10-04
- auto_source_topic_id: 29850
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-collective-decision-framework-acdf-authorized-composable-collective-decisions-with-procedural-finality/29850
- desc: |
  ACDFにおいて、意思決定のルール（意思決定体、閾値、構成グラフ、期間、異議申し立てルールなど）を定義する不変の仕様。コンテンツアドレス指定可能で、policyIdによって識別される。

## Issue
- ja: 課題（ACDF）
- related: [ACDF, Consumer, Advisory issue, Binding issue]
- auto_added: 2026-10-04
- auto_source_topic_id: 29850
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-collective-decision-framework-acdf-authorized-composable-collective-decisions-with-procedural-finality/29850
- desc: |
  ACDFにおける具体的な意思決定の単位。対象、質問、ポリシーバージョン、および最大1つのコンシューマー（依存するコントラクト）で構成される。

## Composition
- ja: 構成（ACDF）
- related: [ACDF, Four-valued semantics]
- auto_added: 2026-10-04
- auto_source_topic_id: 29850
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-collective-decision-framework-acdf-authorized-composable-collective-decisions-with-procedural-finality/29850
- desc: |
  ACDFにおいて、複数の意思決定体（Bodies）を組み合わせて最終的な意思決定を行うロジック。ALL / ANY / K-of-M / VETOなどのルールが適用され、投票結果をプールするのではなく論理的に結合する。

## Four-valued semantics
- ja: 四値セマンティクス
- related: [ACDF, Composition]
- auto_added: 2026-10-04
- auto_source_topic_id: 29850
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-collective-decision-framework-acdf-authorized-composable-collective-decisions-with-procedural-finality/29850
- desc: |
  ACDFの意思決定プロセス、特にCompositionにおいて使用される、4つの値（Pending / Yes / No / NoDecision）を持つセマンティクス。これにより、意思決定の状態と結果がより詳細に表現される。

## Steganographic Point Obfuscation
- ja: ステガノグラフィック点難読化
- related: [Point-to-Uniform obfuscation, DPI Censorship Resistance, Elligator Squared]
- auto_added: 2026-10-04
- auto_source_topic_id: 29849
- auto_source_url: https://ethereum-magicians.org/t/research-steganographic-point-obfuscation-via-inverse-2-isogenies-for-bls12-curves-dpi-censorship-resistance/29849
- desc: |
  暗号化された公開鍵や署名などのデータを、ネットワーク層でのDPI検閲から隠蔽するために、一様ランダムな文字列の中に埋め込む技術。これにより、データの構造が隠され、検閲耐性が向上する。

## Inverse Isogeny Bridge
- ja: 逆同種写像ブリッジ
- aliases: [Isogeny Bridge]
- related: [Isogeny, Elligator Squared, BLS12 Curves]
- auto_added: 2026-10-04
- auto_source_topic_id: 29849
- auto_source_url: https://ethereum-magicians.org/t/research-steganographic-point-obfuscation-via-inverse-2-isogenies-for-bls12-curves-dpi-censorship-resistance/29849
- desc: |
  楕円曲線上の点難読化において、難読化された点を元の曲線上の点に復元するために使用される数学的な写像。特に、受信側での計算オーバーヘッドを削減するための最適化が本研究で提案されている。

## Elligator Squared
- ja: エリゲーター・スクエアード
- related: [Point-to-Uniform obfuscation, Steganographic Point Obfuscation]
- auto_added: 2026-10-04
- auto_source_topic_id: 29849
- auto_source_url: https://ethereum-magicians.org/t/research-steganographic-point-obfuscation-via-inverse-2-isogenies-for-bls12-curves-dpi-censorship-resistance/29849
- desc: |
  楕円曲線上の点を一様ランダムな文字列に難読化（Point-to-Uniform obfuscation）するための具体的なアルゴリズム。DPI検閲耐性などの目的で、暗号データの構造を隠蔽するために用いられる。

## BLS12 Curves
- ja: BLS12曲線
- related: [BLS signature, Elliptic Curve]
- auto_added: 2026-10-04
- auto_source_topic_id: 29849
- auto_source_url: https://ethereum-magicians.org/t/research-steganographic-point-obfuscation-via-inverse-2-isogenies-for-bls12-curves-dpi-censorship-resistance/29849
- desc: |
  BLS署名スキームに用いられる特定の種類の楕円曲線。Ethereumのコンセンサス層など、多くの暗号システムで利用されており、ペアリングフレンドリーな特性を持つ。

## Even Cofactor Curve
- ja: 偶数コファクター曲線
- related: [Elliptic Curve, Isogeny]
- auto_added: 2026-10-04
- auto_source_topic_id: 29849
- auto_source_url: https://ethereum-magicians.org/t/research-steganographic-point-obfuscation-via-inverse-2-isogenies-for-bls12-curves-dpi-censorship-resistance/29849
- desc: |
  楕円曲線のコファクター（曲線の点の総数をその部分群の位数で割った値）が偶数である曲線。この特性は、特定の暗号操作、特に同種写像の実装において最適化を可能にする。

## Resolution
- ja: レゾリューション
- related: [Authority Boundary, Consequential State, Non-Self-Authorizing State Transitions]
- auto_added: 2026-10-04
- auto_source_topic_id: 29846
- auto_source_url: https://ethereum-magicians.org/t/eip-tbd-resolution-non-self-authorizing-state-transitions/29846
- desc: |
  Ethereumシステムにおいて、ある事柄が生産または証明された後、それが結果に影響を与える状態を変更する権限を獲得するまでの境界プロセス。計算、証拠、有効性が自動的に権限を付与しないことを保証する。

## Non-Self-Authorizing State Transitions
- ja: 自己承認しない状態遷移
- related: [Resolution, Authority Boundary, Consequential State]
- auto_added: 2026-10-04
- auto_source_topic_id: 29846
- auto_source_url: https://ethereum-magicians.org/t/eip-tbd-resolution-non-self-authorizing-state-transitions/29846
- desc: |
  状態遷移が、その遷移を生成または証明した行為自体によって自動的に権限を獲得しないという原則。Resolutionの概念を通じて、権限の独立した確立を要求する。

## Authority Boundary
- ja: 権限境界
- related: [Resolution, Consequential State]
- auto_added: 2026-10-04
- auto_source_topic_id: 29846
- auto_source_url: https://ethereum-magicians.org/t/eip-tbd-resolution-non-self-authorizing-state-transitions/29846
- desc: |
  Ethereumシステムにおいて、あるエンティティやプロセスが結果に影響を与える状態を変更する権限を持つ範囲を明確に区切る概念。Resolutionは、この権限境界を越えるためのプロセスを定義する。

## Consequential State
- ja: 結果に影響を与える状態
- related: [Resolution, Authority Boundary, Successor State]
- auto_added: 2026-10-04
- auto_source_topic_id: 29846
- auto_source_url: https://ethereum-magicians.org/t/eip-tbd-resolution-non-self-authorizing-state-transitions/29846
- desc: |
  Ethereumの状態のうち、システム全体の挙動や将来の結果に直接的かつ重要な影響を与える部分。Resolutionのプロセスは、この結果に影響を与える状態の変更に権限を付与する。

## Authority-Non-Expansive
- ja: 権限非拡大性
- related: [Resolution, Authority Boundary]
- auto_added: 2026-10-04
- auto_source_topic_id: 29846
- auto_source_url: https://ethereum-magicians.org/t/eip-tbd-resolution-non-self-authorizing-state-transitions/29846
- desc: |
  複数の有効な要素を組み合わせても、個々の要素や既存の承認済みルールが提供する以上の権限が生成されないという原則。権限の合成が自動的に権限を拡大しないことを保証する。

## Fulu types
- ja: Fulu型
- related: [SSZ, BeaconState, ExecutionPayload]
- auto_added: 2026-10-05
- auto_source_topic_id: 29861
- auto_source_url: https://ethereum-magicians.org/t/bend-ssz-formally-proving-ssz/29861
- desc: |
  Ethereumのコンセンサス層において、Fuluアップグレード（またはその時点のメインネット）で定義されたデータ型。SSZ（Simple Serialize）の仕様に基づいてシリアライズ・デシリアライズされるオブジェクトの構造を指します。

## hash_tree_root
- ja: ハッシュツリールート
- related: [SSZ, Merkle root]
- auto_added: 2026-10-05
- auto_source_topic_id: 29861
- auto_source_url: https://ethereum-magicians.org/t/bend-ssz-formally-proving-ssz/29861
- desc: |
  SSZ（Simple Serialize）の仕様において、データ構造から決定論的にMerkle rootを計算する関数。Ethereumのコンセンサス層で、ブロックやステートの整合性を検証するために不可欠な要素です。

## budgeted decode
- ja: 予算付きデコード
- aliases: [decode with a budget]
- related: [decode memory amplification, SSZ]
- auto_added: 2026-10-05
- auto_source_topic_id: 29861
- auto_source_url: https://ethereum-magicians.org/t/bend-ssz-formally-proving-ssz/29861
- desc: |
  SSZデコード処理において、事前に設定されたメモリや計算リソースの予算内で実行されるデコード手法。メモリ増幅攻撃などからシステムを保護するために、予算を超える入力はデコード前に拒否されます。

## decode memory amplification
- ja: デコード時のメモリ増幅
- related: [budgeted decode, SSZ]
- auto_added: 2026-10-05
- auto_source_topic_id: 29861
- auto_source_url: https://ethereum-magicians.org/t/bend-ssz-formally-proving-ssz/29861
- desc: |
  SSZデコード時に、入力バイトサイズと比較してデコードされたオブジェクトが大幅に多くのメモリを消費する現象。特に可変長要素が多い構造で発生しやすく、メモリ枯渇攻撃のリスクとなります。

## storage-to-account cascade
- ja: ストレージからアカウントへのカスケード
- related: [Merkle Patricia Tree, Partitioned Binary Tree]
- auto_added: 2026-10-05
- auto_source_topic_id: 29860
- auto_source_url: https://ethereum-magicians.org/t/eip-8435-last-written-block-in-pbt-leaves/29860
- desc: |
  Merkle Patricia Tree (MPT) の構造に起因する、ストレージスロットへの書き込みが、そのストレージルートを含むアカウントの`last_written_block`も更新する挙動。Partitioned Binary Tree (PBT) では、アカウントヘッダーとストレージが別々のリーフであるため、このカスケードは発生しない。

## BASIC_DATA
- ja: BASIC_DATA
- related: [Partitioned Binary Tree, account leaf]
- auto_added: 2026-10-05
- auto_source_topic_id: 29860
- auto_source_url: https://ethereum-magicians.org/t/eip-8435-last-written-block-in-pbt-leaves/29860
- desc: |
  Partitioned Binary Tree (PBT) のアカウントリーフ内に存在する、アカウントの基本情報（残高、nonce、コードサイズなど）を格納する固定オフセットのデータ領域。EIP-8435では、この領域に`last_written_block`が組み込まれる。

## code_size
- ja: コードサイズ
- related: [account leaf, BASIC_DATA]
- auto_added: 2026-10-05
- auto_source_topic_id: 29860
- auto_source_url: https://ethereum-magicians.org/t/eip-8435-last-written-block-in-pbt-leaves/29860
- desc: |
  Ethereumのアカウントが持つコードのサイズを示すフィールド。EIP-8435では、Partitioned Binary Tree (PBT) のアカウントリーフ内で、`last_written_block`のスペースを確保するために、このフィールドの幅が4バイトから3バイトに狭められることが提案されている。

## Partial Decoder Box
- ja: 部分復号器ボックス
- related: [Traceable Threshold Encryption, Traitor Tracing]
- auto_added: 2026-10-06
- auto_source_topic_id: 26123
- auto_source_url: https://ethresear.ch/t/accountability-for-encrypted-mempools/26123
- desc: |
  閾値暗号スキームにおいて、少数の共謀者が秘密鍵の共有をプールして作成する、部分的な復号能力を持つアルゴリズムまたはプログラム。外部の追加共有と組み合わせることで、暗号文を復号できる。漏洩した復号能力を抽象的にモデル化するために用いられる。

## Traceable Threshold Encryption
- ja: トレーサブル閾値暗号（追跡可能閾値暗号）
- related: [Threshold Encryption, Traitor Tracing, Partial Decoder Box]
- auto_added: 2026-10-06
- auto_source_topic_id: 26123
- auto_source_url: https://ethresear.ch/t/accountability-for-encrypted-mempools/26123
- desc: |
  閾値暗号スキームに、漏洩した秘密鍵情報（部分復号能力）を追跡し、共謀者を特定する機能を追加したもの。暗号文の早期復号を試みる不正な委員会メンバーを特定することを目的とする。

## Traitor Tracing
- ja: トレイター・トレーシング（裏切り者追跡）
- related: [Traceable Threshold Encryption, Partial Decoder Box]
- auto_added: 2026-10-06
- auto_source_topic_id: 26123
- auto_source_url: https://ethresear.ch/t/accountability-for-encrypted-mempools/26123
- desc: |
  暗号システムにおいて、秘密鍵や復号能力を不正に漏洩または販売した「裏切り者」を特定するための暗号技術。特に、部分的な復号能力が漏洩した場合でも、その出所を追跡できるように設計される。

## Tracing Authority
- ja: トレーシング機関（追跡機関）
- related: [Traceable Threshold Encryption, Trusted Setup]
- auto_added: 2026-10-06
- auto_source_topic_id: 26123
- auto_source_url: https://ethresear.ch/t/accountability-for-encrypted-mempools/26123
- desc: |
  トレーサブル閾値暗号スキームにおいて、トレーシングキーを管理し、不正な復号能力の漏洩があった場合に追跡アルゴリズムを実行する役割を担う主体。その権限の分散や信頼性の確保が重要な課題となる。

## Reveal/Non-Reveal Option Problem
- ja: 公開/非公開選択問題
- related: [Encrypted Mempools]
- auto_added: 2026-10-06
- auto_source_topic_id: 26123
- auto_source_url: https://ethresear.ch/t/accountability-for-encrypted-mempools/26123
- desc: |
  暗号化Mempoolにおいて、ユーザーが自身のトランザクションの復号に直接参加する場合に生じる問題。ユーザーが復号することが不利になった際に、復号を拒否する選択肢を持つことで、プロトコルの意図する動作が妨げられる可能性がある。

## Descriptor Attestations
- ja: ディスクリプタ・アッテステーション
- related: [ERC-7730, Attestation]
- auto_added: 2026-10-06
- auto_source_topic_id: 29876
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-115-october-07-2026/29876
- desc: |
  ERC-7730で定義されるディスクリプタに関連するアッテステーションの一種です。特定のスマートコントラクトの機能やプロパティに関する検証可能な主張を指し、オンチェーンでの信頼性と相互運用性の向上を目的としています。

## Encrypted Token
- ja: 暗号化トークン
- related: [Privacy Token]
- auto_added: 2026-10-06
- auto_source_topic_id: 29876
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-115-october-07-2026/29876
- desc: |
  トークンの所有権、残高、またはその他のメタデータが暗号化された状態で保持されるトークンです。プライバシー保護や機密性の高い資産の管理を目的としており、特定の条件下でのみ情報が復号されるように設計されています。

## Cryptographic Amnesia
- ja: 暗号学的健忘
- related: [State Expiry, Privacy]
- auto_added: 2026-10-06
- auto_source_topic_id: 29876
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-115-october-07-2026/29876
- desc: |
  過去の特定の情報や状態を、暗号学的に検証可能な形で「忘れる」ことを可能にする概念です。ブロックチェーンの履歴サイズ削減やプライバシー保護の文脈で研究されており、不要なデータを安全に破棄するメカニズムを提供します。

## FHE Computation Verification
- ja: FHE計算検証 (Fully Homomorphic Encryption 計算検証)
- related: [Fully Homomorphic Encryption, FHE, Zero-Knowledge Proof]
- auto_added: 2026-10-06
- auto_source_topic_id: 29876
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-115-october-07-2026/29876
- desc: |
  完全準同型暗号（FHE）を用いて暗号化されたデータ上で行われた計算が、正しく実行されたことを検証するプロセスです。プライバシーを保護しながらオフチェーン計算の信頼性を確保するために重要であり、特に機密性の高いデータ処理に適用されます。

## eth_getLogsV2
- ja: eth_getLogsV2 (RPCメソッド)
- related: [getLogs, RPC]
- auto_added: 2026-10-06
- auto_source_topic_id: 29875
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-36-october-05-2026/29875
- desc: |
  Ethereumの実行層APIにおけるログ取得RPCメソッドのバージョン2。既存のeth_getLogsメソッドの改善版として提案されており、より柔軟なフィルタリングやデータ取得機能を提供する可能性がある。

## state override
- ja: ステートオーバーライド
- related: [eth_simulateV1, RPC]
- auto_added: 2026-10-06
- auto_source_topic_id: 29875
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-36-october-05-2026/29875
- desc: |
  Ethereum RPCシミュレーションにおいて、一時的にアカウントの残高、ストレージ、コードなどのブロックチェーンの状態を上書きする機能。実際のブロックチェーンの状態を変更することなく、特定のシナリオをテストするために使用される。

## code overrides
- ja: コードオーバーライド
- related: [state override, eth_simulateV1, RPC]
- auto_added: 2026-10-06
- auto_source_topic_id: 29875
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-36-october-05-2026/29875
- desc: |
  Ethereum RPCシミュレーションにおけるステートオーバーライドの一種で、特定のアドレスに関連付けられたスマートコントラクトのバイトコードを一時的に上書きする機能。これにより、デプロイされていないコントラクトの動作や、既存コントラクトの変更をシミュレートできる。

## eth_getRawTransactionBy* methods
- ja: eth_getRawTransactionBy* メソッド
- related: [RPC, transaction]
- auto_added: 2026-10-06
- auto_source_topic_id: 29875
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-36-october-05-2026/29875
- desc: |
  Ethereumの実行層APIにおいて、ハッシュやブロック番号とインデックスなどのパラメータを使用して、署名済みトランザクションの生データ（raw transaction data）を取得するための一連のRPCメソッド。トランザクションの詳細な検証や再構築に利用される。

## guardian quorum
- ja: ガーディアンクォーラム
- related: [Ownership Module, Recovery]
- auto_added: 2026-10-07
- auto_source_topic_id: 29894
- auto_source_url: https://ethereum-magicians.org/t/ownership-module/29894
- desc: |
  Ownership Moduleにおけるリカバリー（復旧）を承認するための特定のメカニズム。主要な権限が失われた場合に備え、Sharesの過半数とは独立した第二の権限として機能する。

## Encumbered
- ja: エンカンバード (ARCOS)
- related: [Ownership Module, Lifecycle]
- auto_added: 2026-10-07
- auto_source_topic_id: 29894
- auto_source_url: https://ethereum-magicians.org/t/ownership-module/29894
- desc: |
  ARCOSのOwnership Moduleにおけるデジタル資産のライフサイクル状態の一つ。資産が何らかの制約や負担を負っている状態を示す。

## Ethereum Economic Zone
- ja: イーサリアム経済圏 (EEZ)
- aliases: [EEZ]
- related: [Rollup, Base layer, Cross-layer payment]
- auto_added: 2026-10-09
- auto_source_topic_id: 26133
- auto_source_url: https://ethresear.ch/t/the-unleashed-power-of-stacking-eez-fcr-seen-through-an-example/26133
- desc: |
  GnosisとZisKがEthereum Foundationの共同出資で構築している、ロールアップ間の共有ゾーン。ロールアップとベースレイヤー間のブリッジを不要にし、単一のブロックでクロスレイヤー決済を可能にする。

## Canonical exit
- ja: カノニカル・イグジット
- related: [Rollup, Bridge]
- auto_added: 2026-10-09
- auto_source_topic_id: 26133
- auto_source_url: https://ethresear.ch/t/the-unleashed-power-of-stacking-eez-fcr-seen-through-an-example/26133
- desc: |
  ロールアップからベースレイヤーへ資金を引き出すための公式でトラストレスなメカニズム。通常、チャレンジ期間を伴い、数分から最大1週間かかる場合がある。

## Slashing-backed finality
- ja: スラッシング担保型ファイナリティ
- related: [Finality, Slashing, Fast Confirmation Rule (FCR)]
- auto_added: 2026-10-09
- auto_source_topic_id: 26133
- auto_source_url: https://ethresear.ch/t/the-unleashed-power-of-stacking-eez-fcr-seen-through-an-example/26133
- desc: |
  イーサリアムのコンセンサス層における、バリデーターのスラッシングによってセキュリティが保証される最終性。ブロックが一度ファイナライズされると、その状態は不可逆となり、悪意のある行為は経済的ペナルティを伴う。

## Atomic package
- ja: アトミック・パッケージ
- related: [Ethereum Economic Zone (EEZ), Atomic transaction]
- auto_added: 2026-10-09
- auto_source_topic_id: 26133
- auto_source_url: https://ethresear.ch/t/the-unleashed-power-of-stacking-eez-fcr-seen-through-an-example/26133
- desc: |
  ロールアップのアクションとベースレイヤーのアクションを単一のイーサリアムブロックにまとめてパッケージ化する仕組み。これにより、クロスレイヤーの操作が「オール・オア・ナッシング」で実行され、中間状態に陥ることなく信頼不要な決済が可能になる。

## Slot time
- ja: スロット時間
- related: [Slot, Block time]
- auto_added: 2026-10-09
- auto_source_topic_id: 26133
- auto_source_url: https://ethresear.ch/t/the-unleashed-power-of-stacking-eez-fcr-seen-through-an-example/26133
- desc: |
  イーサリアムのProof-of-Stakeコンセンサスにおいて、新しいブロックが提案されるまでの時間間隔。現在のイーサリアムでは約12秒だが、将来的に短縮されることがロードマップで検討されている。

## Private Stablecoin
- ja: プライベートステーブルコイン
- aliases: [privacy stablecoin]
- related: [Stablecoin, Private transaction, Anonymous transaction, DeFi Composability]
- auto_added: 2026-10-10
- auto_source_topic_id: 26140
- auto_source_url: https://ethresear.ch/t/private-stablecoin-on-ethereum/26140
- desc: |
  Ethereum上で発行され、USDC/USDTなどの既存のステーブルコインに裏付けられつつ、トランザクションのプライバシー（機密性または匿名性）を内蔵したステーブルコインプロトコル。オンチェーン金融システムの基盤となる可能性を秘めています。

## DeFi Composability
- ja: DeFiコンポーザビリティ
- related: [DeFi, Smart contract, Interoperability]
- auto_added: 2026-10-10
- auto_source_topic_id: 26140
- auto_source_url: https://ethresear.ch/t/private-stablecoin-on-ethereum/26140
- desc: |
  分散型金融（DeFi）プロトコルやアプリケーションが相互に連携し、組み合わせて新しい機能やサービスを構築できる特性。Ethereumエコシステムにおける重要な設計原則の一つであり、イノベーションを促進します。

## Anonymous transaction
- ja: 匿名トランザクション
- related: [Private transaction, Privacy, Zero-knowledge proof, Unlinkability]
- auto_added: 2026-10-10
- auto_source_topic_id: 26140
- auto_source_url: https://ethresear.ch/t/private-stablecoin-on-ethereum/26140
- desc: |
  送信者や受信者の身元、またはトランザクションの他の詳細が、外部の観察者からリンクできないように設計されたトランザクション。プライバシー保護の形態の一つであり、ユーザーの行動履歴の追跡を防ぎます。

## BRO-AMM
- ja: BRO-AMM（Bonded Reconciliation Oracle AMM）
- aliases: [Bonded Reconciliation Oracle AMM]
- related: [AMM, Oracle, DeFi Primitive]
- auto_added: 2026-10-10
- auto_source_topic_id: 26138
- auto_source_url: https://ethresear.ch/t/bro-amm-a-bonded-reconciliation-oracle-amm-as-a-low-risk-defi-primitive/26138
- desc: |
  投稿で提案されている、低リスクなDeFiプリミティブとしてのAMMの一種。トレーダーが預託金を差し入れることで、裁定取引による流動性提供者への損失を軽減し、価格の最終性を事後的に調整する仕組みを持つ。

## Low-Risk DeFi Primitive
- ja: 低リスクDeFiプリミティブ
- related: [DeFi, AMM]
- auto_added: 2026-10-10
- auto_source_topic_id: 26138
- auto_source_url: https://ethresear.ch/t/bro-amm-a-bonded-reconciliation-oracle-amm-as-a-low-risk-defi-primitive/26138
- desc: |
  Vitalik ButerinがEthereumの重要な要素として提唱する、リスクが低いDeFiの基本的な構成要素。流動性提供者が予測可能かつ安定したリターンを得られるような金融インフラを指す。

## Passive Liquidity Provision
- ja: 受動的流動性提供
- related: [Liquidity Provider, AMM]
- auto_added: 2026-10-10
- auto_source_topic_id: 26138
- auto_source_url: https://ethresear.ch/t/bro-amm-a-bonded-reconciliation-oracle-amm-as-a-low-risk-defi-primitive/26138
- desc: |
  DeFiプロトコル、特にAMMにおいて、ユーザーが資金をプールに預け入れた後、積極的に管理することなく受動的にリターンを得ようとする行為。本稿では、裁定取引による損失のため、この形態が困難になっていると指摘されている。

## Bidding War for Block Position
- ja: ブロックポジション獲得競争
- related: [MEV, Block Ordering, Arbitrageur]
- auto_added: 2026-10-10
- auto_source_topic_id: 26138
- auto_source_url: https://ethresear.ch/t/bro-amm-a-bonded-reconciliation-oracle-amm-as-a-low-risk-defi-primitive/26138
- desc: |
  Ethereumなどのブロックチェーンにおいて、特に裁定取引を行うトレーダーが、自身のトランザクションをブロック内の有利な位置（通常は先頭）に含めるために、互いに高いガス料金を支払って競争する現象。MEVの一形態であり、流動性提供者の損失の一因となる。

## Price Reconciliation
- ja: 価格調整（リコンシリエーション）
- aliases: [Reconciliation]
- related: [BRO-AMM, Oracle, Finality]
- auto_added: 2026-10-10
- auto_source_topic_id: 26138
- auto_source_url: https://ethresear.ch/t/bro-amm-a-bonded-reconciliation-oracle-amm-as-a-low-risk-defi-primitive/26138
- desc: |
  BRO-AMMにおいて、取引が実行された後に、実際の市場価格とプール内の価格との差を事後的に評価し、調整するプロセス。これにより、流動性提供者への裁定取引による損失を軽減し、価格の最終性を確立する。

## post-quantum signatures
- ja: 量子耐性署名 (post-quantum signatures)
- aliases: [PQS]
- related: [leanSPHINCS, EIP-8288]
- auto_added: 2026-10-10
- auto_source_topic_id: 26136
- auto_source_url: https://ethresear.ch/t/exposing-an-isa-for-post-quantum-proofs-on-ethereum/26136
- desc: |
  量子コンピュータによる攻撃に対して安全であるように設計されたデジタル署名方式。Ethereumでは、EIP-8288を通じて、量子耐性署名（leanSPHINCSなど）をトランザクションの依存関係として検証する仕組みが検討されている。これにより、将来の量子コンピュータの脅威からトランザクションのセキュリティを保護することを目指す。

## zkVM
- ja: zkVM (Zero-Knowledge Virtual Machine)
- aliases: [Zero-Knowledge Virtual Machine]
- related: [ZK-STARK, ZK-EVM, leanVM]
- auto_added: 2026-10-10
- auto_source_topic_id: 26136
- auto_source_url: https://ethresear.ch/t/exposing-an-isa-for-post-quantum-proofs-on-ethereum/26136
- desc: |
  ゼロ知識証明を生成・検証するために設計された仮想マシン。プログラムの実行が正しく行われたことを、そのプログラムの内容や入力データを明かすことなく証明できる。Ethereumのスケーリングやプライバシーソリューションにおいて重要な技術であり、leanVMなどがその一例。

## eISA
- ja: eISA (Ethereum Instruction Set Architecture)
- aliases: [Ethereum Instruction Set Architecture]
- related: [ISA, leanISA, RISC-V, EVM]
- auto_added: 2026-10-10
- auto_source_topic_id: 26136
- auto_source_url: https://ethresear.ch/t/exposing-an-isa-for-post-quantum-proofs-on-ethereum/26136
- desc: |
  Ethereumがゼロ知識証明の文脈で、証明効率を最大化するために設計する可能性のある命令セットアーキテクチャ。既存のEVMやRISC-Vとは異なり、プロバーの特性に最適化された命令セットを提供することで、証明生成のコスト削減や新しい暗号プリミティブの迅速な導入を目指す。

## dependency frame
- ja: 依存関係フレーム (dependency frame)
- related: [EIP-8141, frame transaction]
- auto_added: 2026-10-10
- auto_source_topic_id: 26136
- auto_source_url: https://ethresear.ch/t/exposing-an-isa-for-post-quantum-proofs-on-ethereum/26136
- desc: |
  EIP-8141フレームトランザクションにおいて、トランザクションが外部の証明やデータに依存することを示すために使用される特別なフレーム。このフレームを通じて、トランザクションはEVM外で検証される量子耐性署名やSTARK証明などの依存関係を宣言し、ノードがトランザクションを転送する前にそれらをチェックする。

## privacy pool
- ja: プライバシープール (privacy pool)
- related: [Groth16, EIP-8288, zero-knowledge proof]
- auto_added: 2026-10-10
- auto_source_topic_id: 26136
- auto_source_url: https://ethresear.ch/t/exposing-an-isa-for-post-quantum-proofs-on-ethereum/26136
- desc: |
  ユーザーが資金を預け入れ、匿名で引き出すことを可能にするプライバシー保護アプリケーション。通常、ゼロ知識証明（例: Groth16証明）を利用して、資金の出所や所有者の身元を隠しながらトランザクションの正当性を検証する。EIP-8288は、このようなプライバシープールが量子耐性証明を利用できるようにすることを目指している。

## maker priority
- ja: メーカー優先
- related: [PropAMM, maker freshness, conditional inclusion]
- auto_added: 2026-10-10
- auto_source_topic_id: 26129
- auto_source_url: https://ethresear.ch/t/ethereum-propamms-today-and-tomorrow/26129
- desc: |
  PropAMMにおいて、特定のブロック内でテイカーの取引よりもマーケットメーカーの更新トランザクションが優先的に含まれることを保証するメカニズム。ビルダーが提供する明示的な順序付け保証として機能します。

## maker freshness
- ja: メーカー鮮度
- related: [PropAMM, maker priority, last look]
- auto_added: 2026-10-10
- auto_source_topic_id: 26129
- auto_source_url: https://ethresear.ch/t/ethereum-propamms-today-and-tomorrow/26129
- desc: |
  PropAMMにおいて、テイカーの取引が有効であるためには、マーケットメーカーの最新の更新トランザクションよりも一定時間（例: 50ms）以上古い必要があるという条件。これにより、マーケットメーカーはテイカーの取引が実行される前に流動性情報を更新する「ラストルック」の機会を得ます。

## conditional inclusion
- ja: 条件付きインクルージョン
- related: [PropAMM, maker priority, maker freshness]
- auto_added: 2026-10-10
- auto_source_topic_id: 26129
- auto_source_url: https://ethresear.ch/t/ethereum-propamms-today-and-tomorrow/26129
- desc: |
  PropAMMにおいて、マーケットメーカーの更新トランザクションが、対応するテイカーの取引がブロックに含まれる場合にのみオンチェーンに含められるという保証。Ethereumの高いトランザクション手数料環境下で、無駄なブロック空間の消費を抑え、スループット問題を緩和するために考案されました。

## last look
- ja: ラストルック
- related: [maker freshness, PropAMM]
- auto_added: 2026-10-10
- auto_source_topic_id: 26129
- auto_source_url: https://ethresear.ch/t/ethereum-propamms-today-and-tomorrow/26129
- desc: |
  金融市場の概念で、取引相手が提示された価格で取引を実行する前に、最終的に取引を拒否または再提示する機会を持つこと。PropAMMの文脈では、「メーカー鮮度」のメカニズムを通じて、マーケットメーカーがテイカーの取引に先立って流動性情報を更新する機会を指します。

## economic censorship
- ja: 経済的検閲
- related: [censorship resistance, PropAMM]
- auto_added: 2026-10-10
- auto_source_topic_id: 26129
- auto_source_url: https://ethresear.ch/t/ethereum-propamms-today-and-tomorrow/26129
- desc: |
  悪意のあるブロックプロデューサーによるトランザクションの不包含といった従来の検閲とは異なり、経済的な要因（例: 最高の取引価格へのアクセス格差）によって特定の金融サービスへのアクセスが制限される状態。PropAMMの普及が、オンチェーン取引の実行品質において、許可制のエンティティへの集中を招き、結果として生じる可能性のある問題として議論されています。

## dangling bytecode
- ja: 宙吊りバイトコード
- related: [SETCODEFROM, partitioned binary tree, state root]
- auto_added: 2026-10-10
- auto_source_topic_id: 26127
- auto_source_url: https://ethresear.ch/t/who-cleans-up-the-code-setcodefroms-dangling-bytecode-and-futureproof-design-choices/26127
- desc: |
  どのEthereumアカウントからも参照されなくなったコントラクトのバイトコード。現在のクライアント実装では、リオーグや一部のトランザクション処理によって、このコードがストレージ内に残り続けることがあり、PBTの導入によりその影響が大きくなる。

## reference count
- ja: 参照カウント
- related: [dangling bytecode, SETCODEFROM, partitioned binary tree]
- auto_added: 2026-10-10
- auto_source_topic_id: 26127
- auto_source_url: https://ethresear.ch/t/who-cleans-up-the-code-setcodefroms-dangling-bytecode-and-futureproof-design-choices/26127
- desc: |
  あるデータ（この文脈ではコントラクトのバイトコード）がいくつのエンティティから参照されているかを追跡する仕組み。Ethereumクライアントは現在、コードハッシュに対して参照カウントを保持していないため、宙吊りバイトコードの削除が困難であり、PBTのような設計では状態の永続的な肥大化につながる可能性がある。

## BAL replay
- ja: BALリプレイ (Block Access List リプレイ)
- related: [Block Access List, client synchronization]
- auto_added: 2026-10-10
- auto_source_topic_id: 26127
- auto_source_url: https://ethresear.ch/t/who-cleans-up-the-code-setcodefroms-dangling-bytecode-and-futureproof-design-choices/26127
- desc: |
  Ethereumクライアントがブロックアクセスリスト（BAL）の考慮事項を含めてトランザクションやブロックを再実行するプロセス。ノードが状態を同期し、新しいEIPの変更に追従する際の方法の一つとして言及される。

## Serial Verification Loop
- ja: シリアル検証ループ
- related: [Asynchronous Pipeline Consensus Architecture, Serial Verification Model]
- auto_added: 2026-10-10
- auto_source_topic_id: 26125
- auto_source_url: https://ethresear.ch/t/breaking-the-serial-verification-loop-via-an-asynchronous-pipeline-consensus-architecture/26125
- desc: |
  多くのブロックチェーン設計において、ブロックn+1の生成がブロックnの伝播と検証に密接に結合しているという根本的な制約を指します。この時間的依存関係を解消することが、伝播遅延やリorg率の増加、セキュリティ予算の低下につながると考えられています。

## Asynchronous Pipeline Consensus Architecture
- ja: 非同期パイプラインコンセンサスアーキテクチャ
- related: [Serial Verification Loop, Compact Block, Delayed Validation]
- auto_added: 2026-10-10
- auto_source_topic_id: 26125
- auto_source_url: https://ethresear.ch/t/breaking-the-serial-verification-loop-via-an-asynchronous-pipeline-consensus-architecture/26125
- desc: |
  ブロック生成と即時の完全なトランザクション検証を分離することで、コンセンサスエンジン内で「レイテンシー隠蔽」を実現する構造的な設計図です。これにより、シリアルなボトルネックを解消し、スケーラビリティを向上させることを目指します。

## Compact Block
- ja: コンパクトブロック
- related: [Asynchronous Pipeline Consensus Architecture, Delayed Validation]
- auto_added: 2026-10-10
- auto_source_topic_id: 26125
- auto_source_url: https://ethresear.ch/t/breaking-the-serial-verification-loop-via-an-asynchronous-pipeline-consensus-architecture/26125
- desc: |
  非同期パイプラインコンセンサスアーキテクチャにおいて、ノードが伝播する最小限のペイロードを指します。これには、後続のブロック/スロット生成を即座にトリガーするための6バイトの圧縮されたトランザクション識別子リストが含まれます。

## Delayed Validation
- ja: 遅延検証
- aliases: [n_k_declaration]
- related: [Asynchronous Pipeline Consensus Architecture, Compact Block]
- auto_added: 2026-10-10
- auto_source_topic_id: 26125
- auto_source_url: https://ethresear.ch/t/breaking-the-serial-verification-loop-via-an-asynchronous-pipeline-consensus-architecture/26125
- desc: |
  ブロックnの実際の状態検証を、ヘッダーに埋め込まれた1ビットの検証フィールドを介してブロックn+kまで遅らせるメカニズムです。これにより、ブロック生成と検証の間の結合を緩和し、パイプライン処理を可能にします。

## Dual-Coinbase
- ja: デュアルコインベース
- related: [Asynchronous Pipeline Consensus Architecture, Economic Incentives]
- auto_added: 2026-10-10
- auto_source_topic_id: 26125
- auto_source_url: https://ethresear.ch/t/breaking-the-serial-verification-loop-via-an-asynchronous-pipeline-consensus-architecture/26125
- desc: |
  提案された非同期パイプラインコンセンサスアーキテクチャにおける経済的インセンティブメカニズムの一つです。強制的な凍結を排除し、アーキテクチャの分離がPoW設定を超えて適用可能であることを示唆しています。

## devp2p
- ja: devp2p (Ethereum P2Pネットワークプロトコル)
- related: [p2p networking, gossipsub]
- auto_added: 2026-10-10
- auto_source_topic_id: 29934
- auto_source_url: https://ethereum-magicians.org/t/eip-8437-proof-object-transport-over-devp2p/29934
- desc: |
  Ethereumクライアント間の通信に使用される基盤となるピアツーピアネットワークプロトコル。ノード間のブロック、トランザクション、その他のデータの交換を可能にします。

## Proof Object Transport
- ja: プルーフオブジェクト転送
- related: [zero-knowledge proof, data availability sampling]
- auto_added: 2026-10-10
- auto_source_topic_id: 29934
- auto_source_url: https://ethereum-magicians.org/t/eip-8437-proof-object-transport-over-devp2p/29934
- desc: |
  暗号学的プルーフ（例：ゼロ知識証明）をネットワーク上で効率的に伝送するメカニズム。EIP-8437ではdevp2p上での転送方法が提案されています。

## Execution Chain Proofs
- ja: 実行チェーン証明 (Execution Chain Proofs)
- related: [recursive proof, execution layer, beacon chain]
- auto_added: 2026-10-10
- auto_source_topic_id: 29930
- auto_source_url: https://ethereum-magicians.org/t/eip-8440-execution-chain-proofs/29930
- desc: |
  EIP-8440で提案されている、実行レイヤーのチェーン同期を定数時間で行うための仕組みです。ノードは単一の再帰的証明を検証することで、ヘッドビーコンブロックから証明の起点までの全てのペイロードの有効な実行と、それらのビーコンチェーンへのバインディングを確立できます。これにより、過去のブロックの再実行が不要になります。

## Execution-layer chain sync
- ja: 実行レイヤーチェーン同期
- related: [execution layer, beacon chain, weak subjectivity checkpoint, Execution Chain Proofs]
- auto_added: 2026-10-10
- auto_source_topic_id: 29930
- auto_source_url: https://ethereum-magicians.org/t/eip-8440-execution-chain-proofs/29930
- desc: |
  Ethereumノードが実行レイヤーのブロックチェーンの状態を最新に保つためのプロセスです。通常は過去のブロックのトランザクションを再実行することで行われますが、Execution Chain Proofsのような新しいメカニズムによって効率化が図られています。

## Re-execution
- ja: 再実行
- related: [execution-layer chain sync, weak subjectivity checkpoint, Execution Chain Proofs]
- auto_added: 2026-10-10
- auto_source_topic_id: 29930
- auto_source_url: https://ethereum-magicians.org/t/eip-8440-execution-chain-proofs/29930
- desc: |
  ブロックチェーンノードが過去のブロックに含まれるトランザクションを再度処理し、その時点のブロックチェーンの状態を検証する行為です。特に新しいノードがネットワークに同期する際や、既存のノードが過去の履歴を検証する際に必要となります。Execution Chain Proofsは、この時間のかかるプロセスを置き換えることを目指しています。

## Ancestor-Indexed BALs
- ja: 祖先インデックス付きBALs
- related: [BALs, EIP-8247]
- auto_added: 2026-10-10
- auto_source_topic_id: 29926
- auto_source_url: https://ethereum-magicians.org/t/eip-8247-ancestor-indexed-bals/29926
- desc: |
  EIP-8247で提案された、ブロックの祖先に基づいてインデックス付けされるブロックアクセスリストの形式です。これにより、特定のブロックのアクセスリストを効率的に参照できるようになります。

## ML-KEM-768
- ja: ML-KEM-768
- related: [Key Encapsulation Mechanism, post-quantum cryptography]
- auto_added: 2026-10-10
- auto_source_topic_id: 29923
- auto_source_url: https://ethereum-magicians.org/t/erc-8441-hybrid-post-quantum-stealth-address-scheme/29923
- desc: |
  NISTによって標準化された、耐量子計算機暗号の鍵カプセル化メカニズム（KEM）の一種。768はセキュリティレベルを示すパラメータであり、量子コンピュータの脅威に対抗するために設計されています。

## ECDH
- ja: 楕円曲線ディフィー・ヘルマン鍵共有 (ECDH)
- aliases: [Elliptic Curve Diffie-Hellman]
- related: [secp256k1, shared secret]
- auto_added: 2026-10-10
- auto_source_topic_id: 29923
- auto_source_url: https://ethereum-magicians.org/t/erc-8441-hybrid-post-quantum-stealth-address-scheme/29923
- desc: |
  楕円曲線暗号に基づく鍵共有プロトコル。盗聴者が通信を傍受しても、共有された秘密鍵を特定できないようにします。現在のイーサリアムの多くの暗号化スキームで利用されています。

## discrete logarithm
- ja: 離散対数
- related: [post-quantum cryptography, elliptic curve cryptography]
- auto_added: 2026-10-10
- auto_source_topic_id: 29923
- auto_source_url: https://ethereum-magicians.org/t/erc-8441-hybrid-post-quantum-stealth-address-scheme/29923
- desc: |
  有限群における指数関数の逆関数。多くの公開鍵暗号システムのセキュリティ基盤となっており、量子コンピュータはこの問題を効率的に解くことができるとされるため、耐量子暗号の研究が進められています。

## schemeId
- ja: スキームID
- related: [ERC-5564, stealth address]
- auto_added: 2026-10-10
- auto_source_topic_id: 29923
- auto_source_url: https://ethereum-magicians.org/t/erc-8441-hybrid-post-quantum-stealth-address-scheme/29923
- desc: |
  ERC-5564などのEIPで定義されるステルスアドレスのスキームを識別するためのID。異なる暗号方式やセキュリティ特性を持つスキームを区別し、将来的な拡張性や耐量子移行を可能にするために使用されます。

## Post-Quantum Key
- ja: 耐量子鍵
- aliases: [PQ Key]
- related: [Post-Quantum Cryptography, Hash-Based Signatures, EIP-8288]
- auto_added: 2026-10-11
- auto_source_topic_id: 26147
- auto_source_url: https://ethresear.ch/t/erc-8403-an-account-as-one-hash-and-post-quantum-keys/26147
- desc: |
  量子コンピュータによる攻撃に耐性を持つように設計された暗号鍵。Ethereumにおけるアカウントのセキュリティを将来にわたって確保するために研究されており、ハッシュベース署名などが候補となる。

## Program Key
- ja: プログラムキー
- related: [STARK, Verification Key Hash, LeanVM]
- auto_added: 2026-10-11
- auto_source_topic_id: 26147
- auto_source_url: https://ethresear.ch/t/erc-8403-an-account-as-one-hash-and-post-quantum-keys/26147
- desc: |
  STARK証明システムにおいて、特定のプログラムの検証キーのハッシュを指す。アカウントがこのハッシュを保存することで、オフチェーンで実行されたプログラムの正当性を検証できる。

## Privacy of Account Policy
- ja: アカウントポリシーのプライバシー
- related: [Account Abstraction, Zero-Knowledge Proofs]
- auto_added: 2026-10-11
- auto_source_topic_id: 26147
- auto_source_url: https://ethresear.ch/t/erc-8403-an-account-as-one-hash-and-post-quantum-keys/26147
- desc: |
  アカウントの署名ポリシーやキー管理方法といった情報が、オンチェーンで公開されずにプライベートに保たれること。ゼロ知識証明などの技術を用いて実現が目指されており、アカウント抽象化の重要な目標の一つ。

## Account Root
- ja: アカウントルート
- related: [Merkle Tree, Account Abstraction]
- auto_added: 2026-10-11
- auto_source_topic_id: 26147
- auto_source_url: https://ethresear.ch/t/erc-8403-an-account-as-one-hash-and-post-quantum-keys/26147
- desc: |
  アカウントがその権限（キーやルール）の集合をMerkle Treeとしてコミットし、そのルートハッシュをアカウントの状態として保持するもの。これにより、アカウントの権限管理を効率的かつセキュアに行うことができる。

## All Core Devs - Execution
- ja: All Core Devs - Execution (ACDE)
- aliases: [ACDE]
- related: [All Core Devs - Consensus, All Core Devs - Testing]
- auto_added: 2026-10-11
- auto_source_topic_id: 29937
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-execution-acde-248-october-22-2026/29937
- desc: |
  Ethereumの実行層（Execution Layer）に関する主要な開発者会議です。プロトコルの変更、改善、バグ修正など、実行クライアントの技術的な議論が行われます。

## Agent Service Order Amendments
- ja: エージェントサービス注文修正
- related: [Agent Coordination Framework, Token-Bound Task Tenders, Preregistered Acceptance Criteria]
- auto_added: 2026-10-11
- auto_source_topic_id: 29936
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-discussion-agent-service-order-amendments/29936
- desc: |
  エージェントサービスプロバイダーと買い手の間で合意された既存のサービス注文の範囲、価格、期限、または受入基準を変更するための合意された修正。以前の合意を失ったり、意図しない追加支出を承認したりすることなく、変更を安全に行うためのプロトコルを指します。

## MATMUL Opcode
- ja: MATMULオペコード
- aliases: [0x0C]
- related: [EVM, Sharded Tensor State Transition Engine, Tensor Cache, Pointer Map]
- auto_added: 2026-10-11
- auto_source_topic_id: 29920
- auto_source_url: https://ethereum-magicians.org/t/eip-8301-matmul-opcode-sharded-tensor-state-transition-engine/29920
- desc: |
  EVMに導入される新しいネイティブ命令で、行列乗算を直接実行します。これにより、EVMの計算効率が大幅に向上し、テンソルベースの計算を可能にします。

## Sharded Tensor State Transition Engine
- ja: シャード型テンソル状態遷移エンジン
- related: [MATMUL Opcode, Stoichiometry-Constrained Recurrent Neural Networks, Distributed Tensor Swarm, EVM]
- auto_added: 2026-10-11
- auto_source_topic_id: 29920
- auto_source_url: https://ethereum-magicians.org/t/eip-8301-matmul-opcode-sharded-tensor-state-transition-engine/29920
- desc: |
  EVMのメモリとスタックを再構築し、MATMULオペコードと分散型テンソル計算を組み合わせた新しいアーキテクチャです。グローバルバリデータ群が協調してSCRNNsのような複雑な計算をネイティブに実行することを目指します。

## Stoichiometry-Constrained Recurrent Neural Networks
- ja: 化学量論的制約付きリカレントニューラルネットワーク (SCRNNs)
- aliases: [SCRNNs]
- related: [Recurrent Neural Network, Sharded Tensor State Transition Engine]
- auto_added: 2026-10-11
- auto_source_topic_id: 29920
- auto_source_url: https://ethereum-magicians.org/t/eip-8301-matmul-opcode-sharded-tensor-state-transition-engine/29920
- desc: |
  化学量論的制約を持つリカレントニューラルネットワークの一種で、提案されるシャード型テンソル状態遷移エンジン上でネイティブに実行されることを想定しています。Ethereumの状態遷移と数学的に同型であると説明されています。

## Tensor Cache
- ja: テンソルキャッシュ
- related: [EVM, Memory, Weight Tensor Buffer]
- auto_added: 2026-10-11
- auto_source_topic_id: 29920
- auto_source_url: https://ethereum-magicians.org/t/eip-8301-matmul-opcode-sharded-tensor-state-transition-engine/29920
- desc: |
  提案されるEVMアーキテクチャにおいて、従来のメモリの役割を再定義したものです。事前にロードされた重み行列や履歴隠れ状態を保持する連続的なバッファとして機能し、マーシャリングのオーバーヘッドを排除します。

## Pointer Map
- ja: ポインタマップ
- related: [EVM, Stack]
- auto_added: 2026-10-11
- auto_source_topic_id: 29920
- auto_source_url: https://ethereum-magicians.org/t/eip-8301-matmul-opcode-sharded-tensor-state-transition-engine/29920
- desc: |
  提案されるEVMアーキテクチャにおいて、従来のスタックの役割を再定義したものです。算術演算を行わず、次元やメモリバイトオフセットなどの軽量なルーティング情報を保持する層として機能します。

## Settlement-Decoupled Nanopayment Ledger
- ja: 決済分離型ナノペイメント台帳
- related: [Nanopayment, Three-party authorization, Independently signed batching, Independent statement closing]
- auto_added: 2026-10-11
- auto_source_topic_id: 29919
- auto_source_url: https://ethereum-magicians.org/t/erc-8439-settlement-decoupled-nanopayment-ledger/29919
- desc: |
  オフチェーンの既存決済システムを通じて法定通貨の決済を処理しながら、法定通貨建てのナノペイメントをオンチェーンで記録するための提案されたERC。支払いネットワーク、支払い機関、受取機関のための共有会計インターフェースを定義します。

## Nanopayment
- ja: ナノペイメント
- related: [Settlement-Decoupled Nanopayment Ledger]
- auto_added: 2026-10-11
- auto_source_topic_id: 29919
- auto_source_url: https://ethereum-magicians.org/t/erc-8439-settlement-decoupled-nanopayment-ledger/29919
- desc: |
  法定通貨の最小単位よりも小さい個々の請求を指します。これらの少額の支払いを高精度で記録し、既存の法定通貨システムで処理できる金額に変換する前に累積・調整することを目的としています。

## Three-party authorization
- ja: 三者承認
- related: [Settlement-Decoupled Nanopayment Ledger, EIP-712]
- auto_added: 2026-10-11
- auto_source_topic_id: 29919
- auto_source_url: https://ethereum-magicians.org/t/erc-8439-settlement-decoupled-nanopayment-ledger/29919
- desc: |
  支払いまたは払い戻しに、支払いネットワーク、支払い機関、受取機関の3者すべてからの明示的な承認を必要とするメカニズムです。3者すべてが同じEIP-712型リクエストに個別に署名します。

## Independently signed batching
- ja: 個別署名バッチ処理
- related: [Settlement-Decoupled Nanopayment Ledger]
- auto_added: 2026-10-11
- auto_source_topic_id: 29919
- auto_source_url: https://ethereum-magicians.org/t/erc-8439-settlement-decoupled-nanopayment-ledger/29919
- desc: |
  個別に署名された有効な未実行リクエストを、関係者が再度署名することなく、同じ機関ペアに対してバッチとしてまとめることができる機能です。バッチ実行では、リクエストごとの署名検証、識別子、状態、イベントが保持されます。

## Independent statement closing
- ja: 独立した明細書締め処理
- related: [Settlement-Decoupled Nanopayment Ledger]
- auto_added: 2026-10-11
- auto_source_topic_id: 29919
- auto_source_url: https://ethereum-magicians.org/t/erc-8439-settlement-decoupled-nanopayment-ledger/29919
- desc: |
  各機関が自身の現在の明細書を独立して締め処理できる機能です。これにより、支払いネットワークは対応する集計を減らし、機関の明細書識別子を進めます。機関は同時に明細書を締め処理する必要がありません。

## EIP-8411
- ja: EIP-8411
- aliases: [8411]
- related: [EIP, Gas Ratchets]
- auto_added: 2026-10-11
- auto_source_topic_id: 29902
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-9-october-07-2026/29902
- desc: |
  Ethereum Improvement Proposal (EIP) の一つで、ガス料金の調整メカニズムであるガスラチェットに関する提案です。これは、ネットワークの混雑状況に応じてガス価格を動的に調整する仕組みを導入することを目的としています。

## The Invariant Boundary Theorem
- ja: 不変境界定理
- related: [Perfect Indistinguishability, Resource Exhaustion Resistance]
- auto_added: 2026-10-11
- auto_source_topic_id: 29893
- auto_source_url: https://ethereum-magicians.org/t/the-invariant-boundary-theorem/29893
- desc: |
  パーミッションレスシステムにおいて、データの完全な不可分性とリソース枯渇戦略への耐性を同時に保証することは数学的に不可能である、と述べる定理。データが完全にランダムに見える場合、悪意のあるアクターは計算コストの非対称性を利用してリソースを枯渇させることができ、逆にリソース枯渇を防ぐにはデータに不変量が必要となり、検閲を可能にする。

## Perfect Indistinguishability
- ja: 完全な不可分性
- related: [The Invariant Boundary Theorem, Resource Exhaustion Resistance, Censorship Resistance]
- auto_added: 2026-10-11
- auto_source_topic_id: 29893
- auto_source_url: https://ethereum-magicians.org/t/the-invariant-boundary-theorem/29893
- desc: |
  プロトコルにおいて、外部の観察者（検閲者など）にとって、転送されるデータストリームが真のホワイトノイズ（一様ランダム性）と統計的または計算的に区別できない状態を指す。観測データに容易に計算可能な不変量が存在しないことを意味し、検閲耐性の理想的な特性とされる。

## Resource Exhaustion Resistance
- ja: リソース枯渇耐性
- related: [The Invariant Boundary Theorem, Perfect Indistinguishability]
- auto_added: 2026-10-11
- auto_source_topic_id: 29893
- auto_source_url: https://ethereum-magicians.org/t/the-invariant-boundary-theorem/29893
- desc: |
  プロトコルにおいて、受信エンティティが計算コストの高い操作を実行する前に、無効なデータをO(1)時間でアルゴリズム的に破棄できる能力を指す。これにより、悪意のあるアクターによるリソース枯渇攻撃を防ぎ、システムの安定性と可用性を維持する。

## Token Launch Abuse Detection and Remediation
- ja: トークンローンチ不正検出および是正
- related: [Token Launch, ERC]
- auto_added: 2026-10-13
- auto_source_topic_id: 29956
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-116-october-14-2026/29956
- desc: |
  トークンローンチにおける不正行為（例：ラグプル、ポンプ＆ダンプ）を検出し、それらを是正するためのメカニズムやプロトコルを指します。ERCとして提案されており、投資家保護や市場の健全性維持を目的としています。

## Zilkworm
- ja: Zilkworm
- related: [zkEVM, L1-zkEVM]
- auto_added: 2026-10-13
- auto_source_topic_id: 29953
- auto_source_url: https://ethereum-magicians.org/t/l1-zkevm-breakout-09-october-14-2026/29953
- desc: |
  L1-zkEVMのブレイクアウトミーティングで言及されたプロジェクトまたは実装名。zkEVMに関連する特定の研究開発の取り組みを指す可能性がある。

## Zero-tip transactions
- ja: ゼロチップトランザクション
- aliases: [Zero tip]
- related: [priority fee, EIP-1559, MEV-Boost, builder]
- auto_added: 2026-10-14
- auto_source_topic_id: 26156
- auto_source_url: https://ethresear.ch/t/measuring-priority-fees-positions-and-transaction-classification-of-ethereum-blocks-july-2025-to-october-2026/26156
- desc: |
  EIP-1559導入後、優先手数料（priority fee）を支払わないトランザクション。ビルダーへの直接支払い、バンドル内の他のトランザクションによる支払い、またはビルダー自身の排他的なフローである可能性がある。

## Public flow
- ja: パブリックフロー
- related: [private order flow, mempool, MEV]
- auto_added: 2026-10-14
- auto_source_topic_id: 26156
- auto_source_url: https://ethresear.ch/t/measuring-priority-fees-positions-and-transaction-classification-of-ethereum-blocks-july-2025-to-october-2026/26156
- desc: |
  公開されたメンプールを通じてすべての参加者が利用できるトランザクションの流れ。プライベートオーダーフローと対比され、MEVの機会を巡る競争の場となる。

## Rapidblocks
- ja: Rapidblocks（ラピッドブロック）
- related: [Pipelined consensus, Independent blocks]
- auto_added: 2026-10-14
- auto_source_topic_id: 26152
- auto_source_url: https://ethresear.ch/t/rapidblocks-take-two-a-pipelined-consensus-for-independent-blocks/26152
- desc: |
  ブロックが直前のブロックに依存しないように構築することで、マージ競合を最小限に抑え、スロット時間を短縮することを目指すパイプライン化されたコンセンサスプロトコル。ブロックi+1はi-1の状態に基づいて構築され、iのBMF（変更されたキーのブルームフィルター）を尊重する。

## Pipelined consensus
- ja: パイプライン化されたコンセンサス
- related: [Rapidblocks, Independent blocks]
- auto_added: 2026-10-14
- auto_source_topic_id: 26152
- auto_source_url: https://ethresear.ch/t/rapidblocks-take-two-a-pipelined-consensus-for-independent-blocks/26152
- desc: |
  ブロック生成プロセスをパイプライン化し、複数のブロックが同時に処理されることを可能にするコンセンサス設計。これにより、スロット時間の短縮やスループットの向上が期待される。

## Independent blocks
- ja: 独立ブロック
- related: [Rapidblocks, Pipelined consensus, State edges, Filter edges]
- auto_added: 2026-10-14
- auto_source_topic_id: 26152
- auto_source_url: https://ethresear.ch/t/rapidblocks-take-two-a-pipelined-consensus-for-independent-blocks/26152
- desc: |
  直前のブロックの状態に直接依存せず、特定のウィンドウ内の以前のブロックの状態とフィルターを尊重して構築されるブロック。これにより、ブロックのスキップやスロット時間の短縮が可能になる。

## Canonical set
- ja: カノニカルセット
- related: [Horizon]
- auto_added: 2026-10-14
- auto_source_topic_id: 26152
- auto_source_url: https://ethresear.ch/t/rapidblocks-take-two-a-pipelined-consensus-for-independent-blocks/26152
- desc: |
  特定のコンセンサスプロトコルにおいて、スロットごとのヘッダーハッシュまたは⊥の値によって決定される、合意されたブロックの集合。以前のスロットが競合に勝利し、古いブロックは「ホライズン」によって固定される。

## Horizon
- ja: ホライズン
- related: [Canonical set]
- auto_added: 2026-10-14
- auto_source_topic_id: 26152
- auto_source_url: https://ethresear.ch/t/rapidblocks-take-two-a-pipelined-consensus-for-independent-blocks/26152
- desc: |
  カノニカルセットにおいて、特定のブロックよりも古いすべてのブロックが固定され、変更されないと見なされる境界。今日の親ハッシュが過去を固定するのと同様に機能する。

## Informed Diffusion
- ja: Informed Diffusion（インフォームド・ディフュージョン）
- related: [segmented payload diffusion, home builder, datacenter builder]
- auto_added: 2026-10-14
- auto_source_topic_id: 26151
- auto_source_url: https://ethresear.ch/t/informed-diffusion-making-home-builders-publish-fast/26151
- desc: |
  Ethereumのペイロード伝播を高速化し、帯域幅利用を削減するために設計されたプロトコル。ペイロードをチャンクに分割し、各ノードが隣接ノードの保有状況に基づいて転送を最適化する多層メカニズムを採用している。

## home builder
- ja: ホームビルダー
- aliases: [solo staker building its own payload]
- related: [datacenter builder, all-home network, solo staking]
- auto_added: 2026-10-14
- auto_source_topic_id: 26151
- auto_source_url: https://ethresear.ch/t/informed-diffusion-making-home-builders-publish-fast/26151
- desc: |
  自宅のインターネット接続（低帯域幅のアップリンク）を利用してブロックペイロードを構築・公開するバリデーター。Informed Diffusionは、このような環境下でのペイロード伝播の遅延を大幅に改善することを目指している。

## datacenter builder
- ja: データセンタービルダー
- related: [home builder, mixed-bandwidth network]
- auto_added: 2026-10-14
- auto_source_topic_id: 26151
- auto_source_url: https://ethresear.ch/t/informed-diffusion-making-home-builders-publish-fast/26151
- desc: |
  データセンターの高速なインターネット接続（高帯域幅のアップリンク）を利用してブロックペイロードを構築・公開するビルダー。現在のEthereumメインネットでは、ペイロード伝播においてホームビルダーよりも有利な立場にある。

## all-home network
- ja: オールホームネットワーク
- related: [mixed-bandwidth network, home builder]
- auto_added: 2026-10-14
- auto_source_topic_id: 26151
- auto_source_url: https://ethresear.ch/t/informed-diffusion-making-home-builders-publish-fast/26151
- desc: |
  シミュレーションで用いられるネットワーク構成の一つで、すべてのノード（ビルダーを含む）が家庭用インターネット接続（例: 50 Mbpsアップリンク、100 Mbpsダウンリンク）を持つと仮定したもの。プロトコルの堅牢性と分散化能力を評価するための挑戦的なシナリオ。

## HAVE bitmaps
- ja: HAVEビットマップ
- related: [partial-messages extension, gossipsub]
- auto_added: 2026-10-14
- auto_source_topic_id: 26151
- auto_source_url: https://ethresear.ch/t/informed-diffusion-making-home-builders-publish-fast/26151
- desc: |
  Informed DiffusionのTier 4で導入される、各ペイロードについてピアがどのチャンクを保有しているかを示すコンパクトなビットマップ。Gossipsubの既存の制御メッセージで伝送され、重複プッシュのキャンセルやプッシュのターゲット設定に利用される。

## Agentic Resource Discovery Onchain
- ja: オンチェーン型エージェントリソース発見 (ARD Onchain)
- aliases: [ARD Onchain]
- related: [Agentic Resource Discovery, CAIP-19, CAIP-10]
- auto_added: 2026-10-14
- auto_source_topic_id: 29963
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agentic-resource-discovery-ard-onchain-an-address-rooted-value-registry-whose-records-are-ard-entries/29963
- desc: |
  Googleが提唱するAgentic Resource Discovery (ARD) のオープン仕様をEthereumブロックチェーン上に実装したフレームワーク。アドレスを権限の根源（バリュー・ルート）とし、ドメインを承認として扱うことで、エージェントがMCPサーバー、A2Aエージェント、スキル、APIなどを発見できるようにする。価格、支払い、決済、エスクロー、信用といった価値レイヤーをARDに追加する。

## Value root
- ja: バリュー・ルート
- aliases: [settlement root]
- related: [Agentic Resource Discovery Onchain]
- auto_added: 2026-10-14
- auto_source_topic_id: 29963
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agentic-resource-discovery-ard-onchain-an-address-rooted-value-registry-whose-records-are-ard-entries/29963
- desc: |
  Agentic Resource Discovery (ARD) Onchainフレームワークにおける、レコードの権限の根源となるアドレス。支払いの対象となるアドレスが権限を持ち、ドメインはアドレスが収集する承認として扱われる。これは決済の根源（settlement root）と同一視される。

## ARD Onchain Kind
- ja: ARD Onchainの種別
- aliases: [Kind]
- related: [Agentic Resource Discovery Onchain, skill, task, agent, registry]
- auto_added: 2026-10-14
- auto_source_topic_id: 29963
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agentic-resource-discovery-ard-onchain-an-address-rooted-value-registry-whose-records-are-ard-entries/29963
- desc: |
  Agentic Resource Discovery (ARD) Onchainフレームワークにおける、レコードの分類。`skill` (提供)、`task` (募集)、`agent` (主体)、`registry` (インデックス) の4種類が定義されている。ARDの`type`とは直交する概念であり、レコードの振る舞いや役割を示す。

## CAIP-19 anchor
- ja: CAIP-19アンカー
- related: [CAIP-10 anchor, Agentic Resource Discovery Onchain, URN]
- auto_added: 2026-10-14
- auto_source_topic_id: 29963
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agentic-resource-discovery-ard-onchain-an-address-rooted-value-registry-whose-records-are-ard-entries/29963
- desc: |
  Agentic Resource Discovery (ARD) Onchainフレームワークにおいて、レコードを識別するために使用されるCAIP-19標準に基づく識別子。コントローラーのURNが検証済みのバインディングの下でのみ正規となるのに対し、アンカーは転送後も変わらずレコードの識別子として機能する。これにより、レコードの永続的な識別が可能となる。

## Descriptor hash
- ja: ディスクリプタ・ハッシュ
- aliases: [content hash of the descriptor]
- related: [Agentic Resource Discovery Onchain, JCS, SHA-256]
- auto_added: 2026-10-14
- auto_source_topic_id: 29963
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agentic-resource-discovery-ard-onchain-an-address-rooted-value-registry-whose-records-are-ard-entries/29963
- desc: |
  Agentic Resource Discovery (ARD) Onchainフレームワークにおいて、レコードの記述子（descriptor）の内容をコミットするために使用されるハッシュ値。JCS (JSON Canonicalization Scheme) とSHA-256を用いて計算される。ゲートウェイのエイリアスが同じコミットメントに対して検証されるように、ARDエンベロープはハッシュから除外される。

## eth_estimateGas
- ja: eth_estimateGas (ガス見積もり)
- related: [JSON-RPC, gas]
- auto_added: 2026-10-14
- auto_source_topic_id: 29961
- auto_source_url: https://ethereum-magicians.org/t/frame-transaction-breakout-7-oct-20-2026/29961
- desc: |
  EthereumのJSON-RPCメソッドの一つで、特定のトランザクションが消費するであろうガス量を推定するために使用されます。スマートコントラクトの実行や送金前に、必要な手数料を把握するのに役立ちます。

## eth_fillTransaction
- ja: eth_fillTransaction (トランザクション補完)
- related: [JSON-RPC, nonce, gas price, gas limit]
- auto_added: 2026-10-14
- auto_source_topic_id: 29961
- auto_source_url: https://ethereum-magicians.org/t/frame-transaction-breakout-7-oct-20-2026/29961
- desc: |
  EthereumのJSON-RPCメソッドの一つで、ユーザーが提供した不完全なトランザクションオブジェクトに対し、ノンス、ガス価格、ガスリミットなどの不足しているフィールドを自動的に補完するために使用されます。これにより、トランザクションの準備が簡素化されます。

## Stale quote
- ja: ステーブクオート（古い引用価格）
- related: [Automated Market Maker, Liquidity Provider]
- auto_added: 2026-10-16
- auto_source_topic_id: 26158
- auto_source_url: https://ethresear.ch/t/how-much-screening-buys-a-second-speed-selection-and-the-makers-spread/26158
- desc: |
  流動性提供者（LP）が提示する価格が、外部市場の価格変動に対して更新されずに古い状態になっていること。特にAMMでは、取引が発生するまで価格が更新されないため、ブロックチェーンの離散的なブロック決済と相まって、この問題が顕著になる。

## Screening informed flow
- ja: 情報保有フローの選別
- related: [Informed trader, Stale quote]
- auto_added: 2026-10-16
- auto_source_topic_id: 26158
- auto_source_url: https://ethresear.ch/t/how-much-screening-buys-a-second-speed-selection-and-the-makers-spread/26158
- desc: |
  流動性提供者が、価格変動に関する情報を持つトレーダーからの注文を選別し、拒否する戦略。これにより、情報を持つトレーダーによる損失を軽減し、収益性を向上させることを目指す。

## Constant-function pool
- ja: 定数関数型プール
- related: [Automated Market Maker, Liquidity Pool]
- auto_added: 2026-10-16
- auto_source_topic_id: 26158
- auto_source_url: https://ethresear.ch/t/how-much-screening-buys-a-second-speed-selection-and-the-makers-spread/26158
- desc: |
  準備金に基づいて決定論的な価格を提示し、取引が行われるまで価格を更新しないタイプの自動マーケットメーカー（AMM）プール。価格が取引量に依存する定数関数によって定義される。

## Zero atom
- ja: ゼロアトム
- related: [Price innovation, Cadence]
- auto_added: 2026-10-16
- auto_source_topic_id: 26158
- auto_source_url: https://ethresear.ch/t/how-much-screening-buys-a-second-speed-selection-and-the-makers-spread/26158
- desc: |
  価格変動の統計において、特定の時間枠で価格が全く変化しない事象の割合を指す。特にブロックチェーン上では、価格更新が離散的であるため、多くの秒数で価格変化がないという「ゼロアトム」が観察される。

## Pick-off gap
- ja: ピックオフギャップ
- related: [Stale quote, Trending markets, Effective spread]
- auto_added: 2026-10-16
- auto_source_topic_id: 26158
- auto_source_url: https://ethresear.ch/t/how-much-screening-buys-a-second-speed-selection-and-the-makers-spread/26158
- desc: |
  トレンド市場において、トレンドに沿った約定とトレンドに逆らった約定の間で観察される実効スプレッドの差。古い引用価格がトレンド方向の価格変動によって情報を持つトレーダーに利用されることで発生する損失を定量的に示す。

## Split proofs
- ja: 分割証明 (Split proofs)
- related: [Execution proof, Merkle work, Input rule]
- auto_added: 2026-10-16
- auto_source_topic_id: 26157
- auto_source_url: https://ethresear.ch/t/rapidblocks-with-split-proofs-execution-proofs-that-outlive-their-state/26157
- desc: |
  ブロックの実行証明を3つの部分に分割する方式。\Pi_Tはトランザクションがブロックの入力に対して実行された結果として出力を生成したことを証明し、\Pi_inと\Pi_outは入力と出力をステートルートに紐付ける役割を果たす。

## Proofs over committed inputs
- ja: コミットされた入力に対する証明 (Proofs over committed inputs)
- related: [Split proofs, Input rule]
- auto_added: 2026-10-16
- auto_source_topic_id: 26157
- auto_source_url: https://ethresear.ch/t/rapidblocks-with-split-proofs-execution-proofs-that-outlive-their-state/26157
- desc: |
  ブロックヘッダーがプリステートルートの代わりにブロックの入力にコミットする証明方式。これにより、トランザクションとコンテキストが固定されていれば、入力に影響しないステート変更があっても\Pi_Tはスロット間で有効なままとなる。

## Input rule
- ja: 入力ルール (Input rule)
- related: [Hist rule, Split proofs, Proofs over committed inputs]
- auto_added: 2026-10-16
- auto_source_topic_id: 26157
- auto_source_url: https://ethresear.ch/t/rapidblocks-with-split-proofs-execution-proofs-that-outlive-their-state/26157
- desc: |
  ブロックの新しい有効性ルール。ブロックがそのスロットの値であり、証明が有効で、入力が最新（スロット直前のステートと一致）であり、コンテキストがホライズンと一致する場合にのみ、そのブロックが「in」であると定義する。

## Block track
- ja: ブロックトラック (Block track)
- related: [State track, Window vote]
- auto_added: 2026-10-16
- auto_source_topic_id: 26157
- auto_source_url: https://ethresear.ch/t/rapidblocks-with-split-proofs-execution-proofs-that-outlive-their-state/26157
- desc: |
  ブロックに関する合意形成を毎スロット行うためのトラック。投票者はヘッダーの適時性、ボディの可用性、\Pi_Tの有効性、および入力の最新性をチェックする。

## State track
- ja: ステートトラック (State track)
- related: [Block track, Recursive proof]
- auto_added: 2026-10-16
- auto_source_topic_id: 26157
- auto_source_url: https://ethresear.ch/t/rapidblocks-with-split-proofs-execution-proofs-that-outlive-their-state/26157
- desc: |
  ステートルートに関する合意形成をホライズンスロットごとに行うためのトラック。決定されたプレフィックスに基づいて正しいステートルートを確定し、\Pi_outによる再帰的な証明を通じてステートルートを検証する。

## 64-bit Opcodes
- ja: 64ビットオペコード (EVM)
- related: [EVM, EIP-8442, EVM64 instruction set]
- auto_added: 2026-10-16
- auto_source_topic_id: 29982
- auto_source_url: https://ethereum-magicians.org/t/eip-8442-64-bit-opcodes-for-the-evm/29982
- desc: |
  Ethereum Virtual Machine (EVM) において、256ビットではなく64ビット幅のデータに特化した演算を行うための命令セット。EIP-8442で提案され、カウンターやオフセットなどの計算コストを削減し、実行効率を向上させることを目的とします。

## EVM64 instruction set
- ja: EVM64命令セット
- related: [64-bit Opcodes, EIP-7937, EVM]
- auto_added: 2026-10-16
- auto_source_topic_id: 29982
- auto_source_url: https://ethereum-magicians.org/t/eip-8442-64-bit-opcodes-for-the-evm/29982
- desc: |
  EIP-7937で定義された、Ethereum Virtual Machine (EVM) が64ビット幅のデータに対して演算を行うための命令セット。EIP-8442では、この命令セットのオペコードが追加され、EVMの効率向上を目指します。

## Twin (of an existing instruction)
- ja: ツイン（既存命令の）
- related: [64-bit Opcodes, EVM]
- auto_added: 2026-10-16
- auto_source_topic_id: 29982
- auto_source_url: https://ethereum-magicians.org/t/eip-8442-64-bit-opcodes-for-the-evm/29982
- desc: |
  EIP-8442で導入される64ビットオペコードが、既存の256ビットオペコードと同じ機能を64ビットデータに対して実行する「対」として設計されていることを指します。新しいオペコードは既存オペコードに0xC0を加算した値でエンコードされます。

## Static control flow
- ja: 静的制御フロー
- related: [EVM, RISC-V]
- auto_added: 2026-10-16
- auto_source_topic_id: 29982
- auto_source_url: https://ethereum-magicians.org/t/eip-8442-64-bit-opcodes-for-the-evm/29982
- desc: |
  プログラムの実行パスがコンパイル時または静的解析時に決定される制御の流れ。EVMの最適化において、64ビットオペコードと組み合わせることで、スタックスロットを機械レジスタとして効率的に利用できるようになり、命令数を大幅に削減できます。

## Machine register
- ja: 機械レジスタ (EVM文脈)
- related: [EVM, RISC-V, Stack slot]
- auto_added: 2026-10-16
- auto_source_topic_id: 29982
- auto_source_url: https://ethereum-magicians.org/t/eip-8442-64-bit-opcodes-for-the-evm/29982
- desc: |
  RISC-Vのようなレジスタベースのアーキテクチャにおける、CPUがデータを一時的に保持する高速な記憶領域。EVMのスタックベースの設計において、静的なオフセットと値がレジスタに収まる場合に、スタックスロットが機械レジスタとして扱われることで効率が向上します。

## Execution batches
- ja: 実行バッチ
- related: [EIP-7732, Execution payload]
- auto_added: 2026-10-16
- auto_source_topic_id: 29981
- auto_source_url: https://ethereum-magicians.org/t/execution-batches-of-multiple-blocks-under-eip-7732/29981
- desc: |
  EIP-7732のペイロードを複数の実行ブロックの集合として扱う仕組み。これにより、1つのスロットでN倍のガス処理能力を持つことが可能になる。

## Batch hash
- ja: バッチハッシュ
- related: [Execution batches, blockHash]
- auto_added: 2026-10-16
- auto_source_topic_id: 29981
- auto_source_url: https://ethereum-magicians.org/t/execution-batches-of-multiple-blocks-under-eip-7732/29981
- desc: |
  複数の実行ブロックのハッシュ値を辞書順にソートしてKeccak256でハッシュ化した値。EIP-7732の`block_hash`として使用され、次のバッチの`parent_block_hash`となる。

## Intra-batch dependency field
- ja: バッチ内依存関係フィールド
- related: [Execution batches, blockHash]
- auto_added: 2026-10-16
- auto_source_topic_id: 29981
- auto_source_url: https://ethereum-magicians.org/t/execution-batches-of-multiple-blocks-under-eip-7732/29981
- desc: |
  同じバッチ内の実行ブロック間で、読み書きの競合がある場合に順序を記録するためのフィールド。これにより、ブロックは`parentHash`で連結されずに並列実行が可能となる。

## Account list (in transaction payload)
- ja: アカウントリスト（トランザクションペイロード内）
- aliases: [Client-submitted account list]
- related: [EIP-2930, EIP-7928, ACCESS_LIST_MISS]
- auto_added: 2026-10-16
- auto_source_topic_id: 29981
- auto_source_url: https://ethereum-magicians.org/t/execution-batches-of-multiple-blocks-under-eip-7732/29981
- desc: |
  クライアントがトランザクションの署名済みペイロード内に記述する、そのトランザクションがアクセスするアカウントとストレージスロットのリスト。読み書きのモードを区別し、リストにないオブジェクトへのアクセスはトランザクションの実行を拒否する。

## Scheduler (for virtual machines)
- ja: スケジューラ（仮想マシン用）
- related: [Execution batches, Intra-batch dependency field, Virtual machine]
- auto_added: 2026-10-16
- auto_source_topic_id: 29981
- auto_source_url: https://ethereum-magicians.org/t/execution-batches-of-multiple-blocks-under-eip-7732/29981
- desc: |
  ビルダーの実行ノード内で、バッチ内のブロックとバッチ内依存関係に基づいて、複数の仮想マシンインスタンスにブロックをディスパッチする役割を持つコンポーネント。

## Quantum Bridge Shield
- ja: 量子ブリッジシールド
- aliases: [ERC-8443]
- related: [Post-quantum cryptography, Bridge, Hash-based signatures]
- auto_added: 2026-10-16
- auto_source_topic_id: 29969
- auto_source_url: https://ethereum-magicians.org/t/erc-8443-quantum-bridge-shield/29969
- desc: |
  量子コンピュータによる攻撃からイーサリアム上のブリッジを保護するためのERC提案。ハッシュベース署名を利用し、クロスチェーンメッセージの承認を量子耐性のある委員会署名に限定する。

## Shor's algorithm
- ja: ショアのアルゴリズム
- related: [Post-quantum cryptography, ECDSA, BLS12 381]
- auto_added: 2026-10-16
- auto_source_topic_id: 29969
- auto_source_url: https://ethereum-magicians.org/t/erc-8443-quantum-bridge-shield/29969
- desc: |
  量子コンピュータ上で実行される素因数分解アルゴリズム。公開鍵暗号（RSA、楕円曲線暗号など）の安全性を脅かすため、量子耐性のある暗号方式への移行が求められている。

## LMS key
- ja: LMSキー (Leighton-Micali Signature key)
- aliases: [Leighton-Micali Signature key]
- related: [Hash-based signatures, Post-quantum cryptography, Winternitz parameters]
- auto_added: 2026-10-16
- auto_source_topic_id: 29969
- auto_source_url: https://ethereum-magicians.org/t/erc-8443-quantum-bridge-shield/29969
- desc: |
  RFC 8554で規定された、量子耐性を持つハッシュベース署名方式の一つであるLeighton-Micali Signature (LMS) で使用される鍵。SHA-256などのハッシュ関数に基づき、量子コンピュータによる偽造が困難とされる。

## Leaf reuse (hash-based signatures)
- ja: リーフ再利用 (ハッシュベース署名)
- related: [Hash-based signatures, LMS key, Key state (hash-based signatures), Monotonic high water mark]
- auto_added: 2026-10-16
- auto_source_topic_id: 29969
- auto_source_url: https://ethereum-magicians.org/t/erc-8443-quantum-bridge-shield/29969
- desc: |
  ステートフルなハッシュベース署名方式において、一度使用した署名鍵の「リーフ」を誤って再利用してしまう脆弱性。これにより、攻撃者が有効な署名を偽造できるようになる可能性があるため、厳格な鍵状態管理が必要とされる。

## Dividend-paying equity token
- ja: 配当支払い型株式トークン
- aliases: [Equity token, ERC-20 share token]
- related: [ERC-20, Dividend asset]
- auto_added: 2026-10-17
- auto_source_topic_id: 29991
- auto_source_url: https://ethereum-magicians.org/t/dividend-paying-equity-token/29991
- desc: |
  ERC-20標準を実装し、保有者に対して固定された単一の配当資産を、その保有期間と株式保有割合に応じて分配するトークン。配当の会計処理と引き出しメカニズムが定義されている。

## Dividend asset
- ja: 配当資産
- related: [Dividend-paying equity token, ETH, ERC-20]
- auto_added: 2026-10-17
- auto_source_topic_id: 29991
- auto_source_url: https://ethereum-magicians.org/t/dividend-paying-equity-token/29991
- desc: |
  配当支払い型株式トークンによって保有者に分配される資産。構築時に固定され、ETH（アドレス0）または単一のERC-20トークンのいずれかである。

## Reentrancy
- ja: 再入可能性 (リエントランシー)
- related: [Smart contract security, Vulnerability]
- auto_added: 2026-10-17
- auto_source_topic_id: 29991
- auto_source_url: https://ethereum-magicians.org/t/dividend-paying-equity-token/29991
- desc: |
  スマートコントラクトの一般的な脆弱性の一つ。悪意のある外部コントラクトが、呼び出し元のコントラクトの処理が完了する前に再度呼び出しを行い、意図しない状態変更や資金の流出を引き起こす可能性がある。

## Overflow
- ja: オーバーフロー
- related: [Underflow, Smart contract security, Vulnerability]
- auto_added: 2026-10-17
- auto_source_topic_id: 29991
- auto_source_url: https://ethereum-magicians.org/t/dividend-paying-equity-token/29991
- desc: |
  数値計算がデータ型の最大値を超えた場合に発生する脆弱性。スマートコントラクトでは、特にトークン残高や金額の計算において、意図しない大きな値が生じ、資金の損失や不正な操作につながる可能性がある。

## dividendPerShare
- ja: 1株当たり配当額 (スケール込み)
- aliases: [Per-share dividend]
- related: [Dividend-paying equity token, dividendScale, undistributedDividend]
- auto_added: 2026-10-17
- auto_source_topic_id: 29991
- auto_source_url: https://ethereum-magicians.org/t/dividend-paying-equity-token/29991
- desc: |
  配当支払い型株式トークンにおいて、各株に累積的に割り当てられた配当の価値を示す値。配当スケール（dividendScale）を乗じた形で記録され、未分配の配当を計算する際の基準となる。

## Solver
- ja: ソルバー
- related: [User Intent, Intent-based execution]
- auto_added: 2026-10-17
- auto_source_topic_id: 29989
- auto_source_url: https://ethereum-magicians.org/t/erc-8420-aa-compatible-solver/29989
- desc: |
  ユーザーの意図（User Intent）の実行を調整する汎用的なエンティティ。トランザクションの構築と署名に関するポリシーに従い、既存のスマートウォレットとの後方互換性を保ちながらIntentベースの実行を可能にする。

## User Intent
- ja: ユーザーインテント
- related: [Solver, Intent-based execution]
- auto_added: 2026-10-17
- auto_source_topic_id: 29989
- auto_source_url: https://ethereum-magicians.org/t/erc-8420-aa-compatible-solver/29989
- desc: |
  ユーザーがブロックチェーン上で行いたい操作の意図を抽象的に表現したもの。具体的なトランザクションデータではなく、達成したい結果を記述する。Solverによってこれらの意図が実行される。

## Intent-based execution
- ja: インテントベース実行
- related: [Solver, User Intent]
- auto_added: 2026-10-17
- auto_source_topic_id: 29989
- auto_source_url: https://ethereum-magicians.org/t/erc-8420-aa-compatible-solver/29989
- desc: |
  ユーザーの意図（User Intent）に基づいてトランザクションが構築・実行されるモデル。ユーザーは具体的なトランザクションを直接指定するのではなく、達成したい結果を表明し、Solverなどのシステムがその実現を調整する。

## UserEnvelopeTx
- ja: ユーザーエンベロープトランザクション
- related: [envelopeTx, User Intent]
- auto_added: 2026-10-17
- auto_source_topic_id: 29989
- auto_source_url: https://ethereum-magicians.org/t/erc-8420-aa-compatible-solver/29989
- desc: |
  ERC-8420で提案される、ユーザーがSolverに提出するオブジェクト。ウォレットの署名済みトランザクションデータを含む`envelopeTx`を格納し、ユーザーの意図をSolverに伝達する役割を果たす。

## Post-Quantum Stateless Steganography
- ja: 量子耐性ステートレス・ステガノグラフィ
- related: [Post-Quantum Cryptography, Censorship Resistance, Steganography]
- auto_added: 2026-10-18
- auto_source_topic_id: 29995
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-stateless-steganography-mtu-bounds-bridging-p2p-censorship-resistance-to-quantum-networks/29995
- desc: |
  量子コンピュータ時代において、P2P通信の検閲耐性を維持するために提案された、状態を持たないステガノグラフィ技術。通信内容を隠蔽し、検閲者が通信自体を識別・ブロックすることを困難にする。

## Modulo Bias Invariant
- ja: モジュロバイアス不変量
- related: [Lattice-based Cryptography, ML-KEM, Deep Packet Inspection]
- auto_added: 2026-10-18
- auto_source_topic_id: 29995
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-stateless-steganography-mtu-bounds-bridging-p2p-censorship-resistance-to-quantum-networks/29995
- desc: |
  格子ベースの鍵交換メカニズム（KEM）が素数モジュラス（q ≠ 2^k）を使用する際に発生する、暗号文の統計的バイアス。このバイアスは、情報理論的な観点からディープパケットインスペクション（DPI）による識別を可能にし、検閲耐性を損なう。

## MTU Fragmentation Trap
- ja: MTUフラグメンテーション・トラップ
- related: [MTU, DoS Attack, P2P Protocols]
- auto_added: 2026-10-18
- auto_source_topic_id: 29995
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-stateless-steganography-mtu-bounds-bridging-p2p-censorship-resistance-to-quantum-networks/29995
- desc: |
  ポスト量子暗号のペイロードサイズがネットワークの最大転送単位（MTU）を超過し、IP/UDPフラグメンテーションを引き起こす問題。これにより、状態を持つIP/UDP再構成バッファの割り当てが必要となり、メモリ枯渇DoS攻撃やマルチパケットのフィンガープリントによる識別が可能になる。

## Algebraic Uniformization
- ja: 代数的均一化
- related: [Learning With Rounding (LWR), Inverse Rejection Sampling, Steganography]
- auto_added: 2026-10-18
- auto_source_topic_id: 29995
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-stateless-steganography-mtu-bounds-bridging-p2p-censorship-resistance-to-quantum-networks/29995
- desc: |
  素数モジュラスで生成された暗号文を、統計的に均一なビット列に変換する技術。Learning With Rounding (LWR)格子や逆棄却サンプリングを利用し、暗号文の統計的バイアスを排除することで、サイドチャネル攻撃やDPIによる識別を防ぐ。

## Sub-MTU 0-RTT Envelope Architectures
- ja: サブMTU 0-RTTエンベロープアーキテクチャ
- related: [0-RTT, MTU Fragmentation Trap, Post-Quantum Cryptography]
- auto_added: 2026-10-18
- auto_source_topic_id: 29995
- auto_source_url: https://ethereum-magicians.org/t/post-quantum-stateless-steganography-mtu-bounds-bridging-p2p-censorship-resistance-to-quantum-networks/29995
- desc: |
  ネットワークの最大転送単位（MTU）以下に収まるように設計された、0-RTT（ラウンドトリップタイムなし）のポスト量子暗号エンベロープ。フラグメンテーションを回避し、ネットワーク効率とセキュリティを向上させることで、DoS攻撃耐性と検閲耐性を高める。

## Swarm
- ja: スウォーム (AIエージェント)
- related: [Autonomous Agent]
- auto_added: 2026-10-19
- auto_source_topic_id: 29998
- auto_source_url: https://ethereum-magicians.org/t/erc-8447-swarm-ai-framework/29998
- desc: |
  目的、メンバーシップ境界、達成ルール、協調構造が明示された、オンチェーンオブジェクトとして記録される自律エージェントの集合体です。このERC-8447で提案されています。

## SwarmSpec
- ja: スウォーム仕様 (SwarmSpec)
- related: [Swarm]
- auto_added: 2026-10-19
- auto_source_topic_id: 29998
- auto_source_url: https://ethereum-magicians.org/t/erc-8447-swarm-ai-framework/29998
- desc: |
  Swarmの実行される側面（役割、フェーズ、権限、活性化ルールなど）を定義する構造体です。形成時にハッシュ化され固定されます。

## Swarm Pack
- ja: スウォームパック (Swarm Pack)
- related: [Swarm]
- auto_added: 2026-10-19
- auto_source_topic_id: 29998
- auto_source_url: https://ethereum-magicians.org/t/erc-8447-swarm-ai-framework/29998
- desc: |
  Swarmの記述される側面（憲章テキスト、目的記述子、割り当てルール、リソースマニフェストなど）を定義するオフチェーンオブジェクトです。バージョン管理されます。

## Posture (Swarm AI)
- ja: ポスチャー (Swarm AI)
- related: [Swarm]
- auto_added: 2026-10-19
- auto_source_topic_id: 29998
- auto_source_url: https://ethereum-magicians.org/t/erc-8447-swarm-ai-framework/29998
- desc: |
  Swarmの各フェーズにおける動作モードや構造を記述する座標です。境界、参加、報酬、トポロジー、協調などの次元で構成され、レジストリによって管理される用語として宣言されます。

## Eligibility Module
- ja: 適格性モジュール
- related: [Swarm, Autonomous Agent]
- auto_added: 2026-10-19
- auto_source_topic_id: 29998
- auto_source_url: https://ethereum-magicians.org/t/erc-8447-swarm-ai-framework/29998
- desc: |
  Swarmのメンバーが特定の役割や参加条件を満たしているかを判断するためのモジュールです。オンチェーンレジストリからライブで読み取られる述語として機能します。

## Post-quantum binary-field SNARK
- ja: ポスト量子バイナリフィールドSNARK
- related: [SNARK, Flock, Post-quantum cryptography]
- auto_added: 2026-10-20
- auto_source_topic_id: 26163
- auto_source_url: https://ethresear.ch/t/faster-aggregatable-and-quantum-safe-privacy-pools/26163
- desc: |
  量子コンピュータの攻撃に耐性を持つように設計された、バイナリフィールド上で動作するゼロ知識簡潔非対話型知識証明（SNARK）。Flockはこのカテゴリに属する。

## Recovery protocol
- ja: リカバリプロトコル
- related: [Privacy pool, Post-quantum cryptography, Tornado Cash]
- auto_added: 2026-10-20
- auto_source_topic_id: 26163
- auto_source_url: https://ethresear.ch/t/faster-aggregatable-and-quantum-safe-privacy-pools/26163
- desc: |
  量子コンピュータによる暗号解読の脅威からプライバシープールを保護するための手順。ユーザーがシードからノートシークレットを導出することで、将来的にポスト量子証明システムで再証明可能にする。

## Recovery verifier
- ja: リカバリ検証者
- related: [Recovery protocol, Privacy pool, zkSNARK]
- auto_added: 2026-10-20
- auto_source_topic_id: 26163
- auto_source_url: https://ethresear.ch/t/faster-aggregatable-and-quantum-safe-privacy-pools/26163
- desc: |
  プライバシープールが量子攻撃の脅威に直面し凍結された後、ユーザーが資産を引き出す際に、ポスト量子zkSNARKを用いて引き出しの正当性を検証するエンティティ。

## Stepwise approach
- ja: ステップワイズアプローチ
- related: [Flock, Circuit design, SHA-256 compression]
- auto_added: 2026-10-20
- auto_source_topic_id: 26163
- auto_source_url: https://ethresear.ch/t/faster-aggregatable-and-quantum-safe-privacy-pools/26163
- desc: |
  Flockにおける回路設計手法の一つ。単一の大きな回路ではなく、小さな回路の多数の呼び出しを証明することで、SNARKの証明生成性能を大幅に向上させる。

## Paymaster
- ja: ペイマスター
- related: [Account Abstraction, Smart Wallet]
- auto_added: 2026-10-20
- auto_source_topic_id: 30013
- auto_source_url: https://ethereum-magicians.org/t/idea-unified-wallet-aggregator-with-multi-token-gas-payment/30013
- desc: |
  アカウント抽象化（EIP-4337）において、ユーザーに代わってガス料金を支払うスマートコントラクト。これにより、ユーザーはETH以外のERC-20トークンでガス料金を支払うことが可能になる。

## Transaction Batching
- ja: トランザクションバッチ処理
- related: [Gas Reduction, Rollup]
- auto_added: 2026-10-20
- auto_source_topic_id: 30013
- auto_source_url: https://ethereum-magicians.org/t/idea-unified-wallet-aggregator-with-multi-token-gas-payment/30013
- desc: |
  複数のトランザクションを一つにまとめて処理する技術。これにより、個々のトランザクションのガスオーバーヘッドを削減し、全体的なガスコストを低減できる。

## Multi-Token Gas Payment
- ja: マルチトークンガス支払い
- related: [Paymaster, ERC-20]
- auto_added: 2026-10-20
- auto_source_topic_id: 30013
- auto_source_url: https://ethereum-magicians.org/t/idea-unified-wallet-aggregator-with-multi-token-gas-payment/30013
- desc: |
  ユーザーがETH以外の様々なERC-20トークンを使用して、トランザクションのガス料金を支払うことを可能にする機能。ペイマスターメカニズムによって実現されることが多い。

## Wallet Aggregator
- ja: ウォレットアグリゲーター
- aliases: [Unified Wallet Aggregator]
- related: [Smart Wallet]
- auto_added: 2026-10-20
- auto_source_topic_id: 30013
- auto_source_url: https://ethereum-magicians.org/t/idea-unified-wallet-aggregator-with-multi-token-gas-payment/30013
- desc: |
  複数の異なるウォレットやアカウントの資産、活動、トランザクション履歴を単一のインターフェースで統合管理するプラットフォームまたはプロトコル。ユーザーエクスペリエンスの向上を目的とする。

## Smart Wallet
- ja: スマートウォレット
- related: [Account Abstraction, Paymaster]
- auto_added: 2026-10-20
- auto_source_topic_id: 30013
- auto_source_url: https://ethereum-magicians.org/t/idea-unified-wallet-aggregator-with-multi-token-gas-payment/30013
- desc: |
  スマートコントラクトによって制御されるウォレット。アカウント抽象化の概念に基づき、柔軟な認証ロジックやガス支払い方法、バッチ処理などの高度な機能を提供する。

## Parity trace APIs
- ja: ParityトレースAPI
- related: [tracecall, debug_tracecall, calltracer]
- auto_added: 2026-10-20
- auto_source_topic_id: 30008
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-37-october-19-2026/30008
- desc: |
  Parityクライアントに由来し、現在標準化が進められている一連のRPCトレースAPI。EVMの実行フローや状態変化を詳細に追跡するために使用される。

## Opcode tracer
- ja: オペコードトレーサー
- related: [EVM, debug_tracecall, calltracer]
- auto_added: 2026-10-20
- auto_source_topic_id: 30008
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-37-october-19-2026/30008
- desc: |
  EVMの実行を個々のオペコードレベルで追跡するためのツールまたは機能。デバッグやスマートコントラクトの挙動分析に用いられる。

## Frame reverts
- ja: フレームリバート
- related: [call frame, creation frame, revert]
- auto_added: 2026-10-20
- auto_source_topic_id: 30008
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-37-october-19-2026/30008
- desc: |
  EVMの実行において、特定のコールまたは作成フレームがエラーにより状態変更を元に戻すこと。デバッグ時に重要な挙動を示す。

## BlockOverrides
- ja: ブロックオーバーライド
- related: [RPC, simulation]
- auto_added: 2026-10-20
- auto_source_topic_id: 30008
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-37-october-19-2026/30008
- desc: |
  Ethereum RPCメソッドにおいて、トランザクションのシミュレーションやテストのために、ブロックヘッダーの特定のフィールド（例: prevRandao）を一時的に上書きするためのパラメータ。

## blobVersionedHashes
- ja: ブロブバージョン付きハッシュ
- related: [blob, EIP-4844, transaction]
- auto_added: 2026-10-20
- auto_source_topic_id: 30008
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-37-october-19-2026/30008
- desc: |
  EIP-4844で導入されたトランザクションペイロード内のフィールドで、関連するデータブロブのバージョン付きハッシュの配列を含む。ブロブトランザクションの識別と検証に用いられる。

## CPCU
- ja: CPCU（計算単位あたりのコスト）
- aliases: [Cost Per Computational Unit]
- related: [Common Computational Gas Scaling Factor, Computational Opcodes, Computational Unit, Gas Costs, EIP-8445]
- auto_added: 2026-10-20
- auto_source_topic_id: 30002
- auto_source_url: https://ethereum-magicians.org/t/eip-8445-common-computational-gas-scaling-factor/30002
- desc: |
  EIP-8445で導入された、EVMにおける計算オペコードのガス価格を決定するための共通スケーリングファクター。これにより、計算オペコードの相対的なガスコストを維持しつつ、絶対的なガス価格をハードフォークごとに調整することが可能になる。

## Computational Opcodes
- ja: 計算オペコード
- related: [EVM, Opcode, Gas Costs, CPCU]
- auto_added: 2026-10-20
- auto_source_topic_id: 30002
- auto_source_url: https://ethereum-magicians.org/t/eip-8445-common-computational-gas-scaling-factor/30002
- desc: |
  Ethereum Virtual Machine (EVM) 内で計算処理を実行するオペコードのカテゴリ。EIP-8445では、これらのオペコードのガス価格を共通スケーリングファクターCPCUによって調整することで、スケーリングの柔軟性を高める。

## Computational Unit
- ja: 計算単位
- aliases: [CU]
- related: [CPCU, Computational Opcodes, Gas Costs]
- auto_added: 2026-10-20
- auto_source_topic_id: 30002
- auto_source_url: https://ethereum-magicians.org/t/eip-8445-common-computational-gas-scaling-factor/30002
- desc: |
  EIP-8445で導入された、EVMにおける計算処理の量を測るための単位（CU）。CPCUはこの計算単位あたりのガスコストを定義し、計算リソースの価格設定を抽象化する。

## ERC-8451
- ja: ERC-8451
- related: [ERC-6982, Lockable Tokens, Permanent Locks]
- auto_added: 2026-10-21
- auto_source_topic_id: 30030
- auto_source_url: https://ethereum-magicians.org/t/erc-8451-permanent-locks-for-lockable-tokens-erc-6982-extension/30030
- desc: |
  ERC-6982を拡張し、トークンに永続的なロック機能を追加するEthereum Improvement Proposal。これにより、マーケットプレイスやウォレットは一時的な取引停止と永続的に譲渡不可能なコレクションを区別できるようになります。

## Lockable Tokens
- ja: ロック可能なトークン
- related: [ERC-6982, ERC-8451, Permanent Locks]
- auto_added: 2026-10-21
- auto_source_topic_id: 30030
- auto_source_url: https://ethereum-magicians.org/t/erc-8451-permanent-locks-for-lockable-tokens-erc-6982-extension/30030
- desc: |
  ERC-6982によって定義される、コントラクトがトークンの譲渡を一時的または永続的に停止できる機能を持つトークン。これにより、特定の条件下での取引を制御できます。

## Permanent Locks
- ja: 永続的なロック
- related: [ERC-8451, Lockable Tokens, Soulbound Tokens]
- auto_added: 2026-10-21
- auto_source_topic_id: 30030
- auto_source_url: https://ethereum-magicians.org/t/erc-8451-permanent-locks-for-lockable-tokens-erc-6982-extension/30030
- desc: |
  ERC-8451によって導入される、トークンを永続的に譲渡不可能な状態にする機能。一度永続的にロックされると、その状態は解除できず、ソウルバウンドトークンなどのユースケースに利用されます。

## ERC-6982
- ja: ERC-6982
- related: [ERC-8451, Lockable Tokens, DefaultLocked event]
- auto_added: 2026-10-21
- auto_source_topic_id: 30030
- auto_source_url: https://ethereum-magicians.org/t/erc-8451-permanent-locks-for-lockable-tokens-erc-6982-extension/30030
- desc: |
  コントラクトがトークン全体または個々のトークンの譲渡を一時的にロックまたはアンロックできる機能を提供するEthereum Improvement Proposal。ERC-8451はこの標準を拡張します。

## ERC-5192
- ja: ERC-5192
- related: [Permanent Locks, Soulbound Tokens]
- auto_added: 2026-10-21
- auto_source_topic_id: 30030
- auto_source_url: https://ethereum-magicians.org/t/erc-8451-permanent-locks-for-lockable-tokens-erc-6982-extension/30030
- desc: |
  個々のトークンに対して永続的なロック（ソウルバウンド）機能を提供するEthereum Improvement Proposal。ERC-8451はコレクション全体に対する永続的なロックに焦点を当てる点で異なります。

## Liquidity Locks
- ja: 流動性ロック
- related: [Locker, Pool liquidity]
- auto_added: 2026-10-21
- auto_source_topic_id: 30028
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-liquidity-locks/30028
- desc: |
  DeFiプロトコルにおいて、特定の期間、流動性プロバイダー（LP）トークンやAMMポジションをスマートコントラクトに預け入れ、引き出し不能にする仕組みです。プロジェクトの信頼性を示すために利用されることが多いです。

## Locker
- ja: ロッカー
- related: [Liquidity Locks]
- auto_added: 2026-10-21
- auto_source_topic_id: 30028
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-liquidity-locks/30028
- desc: |
  流動性ロック機能を提供するスマートコントラクトまたはサービスを指します。プロジェクトが流動性をロックするために利用し、スキャナーやローンチパッドによってその信頼性が評価されます。

## Creator Fee Rights
- ja: クリエイターフィー権
- related: [creator fee stream]
- auto_added: 2026-10-21
- auto_source_topic_id: 30027
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-creator-fee-rights/30027
- desc: |
  トークン発行者がトークンローンチから継続的に受け取る手数料に関する権利。このERCドラフトでは、手数料の受取人、発生額、請求可能性、および受取人の変更に関するルールを定義する。これにより、クリエイターへの報酬メカニズムが標準化される。

## Creator Fee Stream
- ja: クリエイターフィー・ストリーム
- related: [Creator Fee Rights, pledgeable stream]
- auto_added: 2026-10-21
- auto_source_topic_id: 30027
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-creator-fee-rights/30027
- desc: |
  トークン発行者がトークンローンチ後に継続的に受け取る手数料の流れ。このストリームは、受取人、発生した総額、請求可能な額、および受取人の変更ルールを含む。その履歴は透明に記録され、誰でも再計算可能である。

## Pledgeable Stream
- ja: 担保可能なストリーム (Pledgeable Stream)
- aliases: [pledgeable creator fee stream]
- related: [Creator Fee Rights, creator fee stream]
- auto_added: 2026-10-21
- auto_source_topic_id: 30027
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-creator-fee-rights/30027
- desc: |
  クリエイターフィー・ストリームのように、特定の受取人に向けられ、その受取人のみが変更できる特性を持つストリーム。この設計により、ストリームを貸し手への担保として利用することが可能となり、金融的な柔軟性が生まれる。

## Agent Default Registry
- ja: エージェントデフォルトレジストリ
- related: [agent identity, ERC-8452]
- auto_added: 2026-10-21
- auto_source_topic_id: 30026
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-default-registry/30026
- desc: |
  エージェントのローンデフォルトを記録するためのオンチェーンコントラクト。貸し手はエージェントIDと所有者アドレスをキーとして、資産、元本、ローン参照、および回復された金額を含むデフォルトと返済の記録を行う。このレジストリは、エージェントエコシステムにおける信用評価の透明性向上を目指す。

## per-chain singleton
- ja: チェーンごとのシングルトン
- related: [cross-chain reads]
- auto_added: 2026-10-21
- auto_source_topic_id: 30026
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-default-registry/30026
- desc: |
  各ブロックチェーン上に単一のインスタンスとしてデプロイされるコントラクトまたはサービス。マルチチェーン環境において、特定の機能やデータが各チェーンで独立して存在する必要がある場合に採用されるデプロイモデル。クロスチェーンでのデータ連携の必要性と対比して議論される。

## cross-chain reads
- ja: クロスチェーンリード
- related: [per-chain singleton]
- auto_added: 2026-10-21
- auto_source_topic_id: 30026
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-default-registry/30026
- desc: |
  異なるブロックチェーン間でデータを読み取る操作。L2やマルチチェーン環境において、コントラクトやアプリケーションが他のチェーンの状態や情報を参照する必要がある場合に重要となる。これにより、チェーン間の相互運用性とデータ連携が可能になる。

## cure
- ja: 返済（キュア）
- related: [Agent Default Registry, default]
- auto_added: 2026-10-21
- auto_source_topic_id: 30026
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-default-registry/30026
- desc: |
  ローンのデフォルト状態からの回復、または返済を指す。Agent Default Registryでは、デフォルトが記録されたローンに対して、回復された金額とともに返済が記録される。これにより、エージェントの信用履歴が更新される。

## ERC-7254
- ja: ERC-7254 (収益分配トークン)
- related: [Revenue-sharing token]
- auto_added: 2026-10-21
- auto_source_topic_id: 30025
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-repay-first-payees/30025
- desc: |
  エージェントが債権者への支払いの後に、残りの収益をトークン保有者に分配するために使用できる収益分配トークンの標準。このトークンは受取人の受益者として機能し、債権者ではないため、貸し手は優先順位を維持し、保有者は最後に支払われる。

## ERC-8278
- ja: ERC-8278 (サービス支払いルート)
- related: [Service payment route]
- auto_added: 2026-10-21
- auto_source_topic_id: 30025
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-repay-first-payees/30025
- desc: |
  エージェントのアイデンティティから受取人（payee）を発見可能にするための標準。サービス支払いルートのメカニズムを提供し、エージェントがその支払い先を公開・管理できるようにする。

## Repay-First Payee
- ja: 返済優先受取人 (Repay-First Payee)
- aliases: [Agent Repay-First Payee]
- related: [Revenue Address, Agent Identity, Creditor]
- auto_added: 2026-10-21
- auto_source_topic_id: 30025
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-repay-first-payees/30025
- desc: |
  エージェントの収入を管理するアドレスで、所有者よりも先に登録された債権者に返済を行うメカニズム。このアドレスに資金が送られると、最も優先順位の高い債権者から順に、合意された割合で返済が行われ、残りが所有者の受益者に支払われる。

## Sweep
- ja: スウィープ (Sweep)
- related: [Repay-First Payee]
- auto_added: 2026-10-21
- auto_source_topic_id: 30025
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-repay-first-payees/30025
- desc: |
  Repay-First Payeeアドレスから資金を回収し、そのアドレスに登録された債権者への自動的な返済プロセスをトリガーする行為。このアクションにより、債権者は優先順位に従って支払われ、残りの資金が所有者の受益者に分配される。

## ABI
- ja: ABI (Application Binary Interface)
- related: [Smart Contract, EVM]
- auto_added: 2026-10-21
- auto_source_topic_id: 30023
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-lines/30023
- desc: |
  スマートコントラクトの関数呼び出しやイベントのエンコード・デコード方法を定義するインターフェース。外部アプリケーションがEVM上のコントラクトと対話するための標準的な手段を提供します。

## Agent Credit Lines
- ja: エージェント信用枠
- related: [Account Abstraction, ERC-8004, Revolving Credit]
- auto_added: 2026-10-21
- auto_source_topic_id: 30023
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-lines/30023
- desc: |
  Ethereumエコシステム内のエージェント（スマートアカウントなど）に対して提供される信用供与の仕組み。エージェントが担保なしで資金を借り入れ、返済できる枠を指します。

## Revolving Credit
- ja: リボルビング信用（リボルビング・クレジット）
- related: [Agent Credit Lines, Credit Line]
- auto_added: 2026-10-21
- auto_source_topic_id: 30023
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-lines/30023
- desc: |
  借り手が一定の信用枠内で繰り返し借り入れと返済を行える信用供与の形態。Ethereumエコシステムでは、スマートコントラクトを通じてエージェントなどのオンチェーンエンティティに提供されます。

## ERC-7565
- ja: ERC-7565
- related: [NFT, Collateral]
- auto_added: 2026-10-21
- auto_source_topic_id: 30023
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-lines/30023
- desc: |
  NFTを担保としてロックし、デフォルト時に貸し手に譲渡する形式の貸付に関するEthereum改善提案。本投稿で言及されている信用枠とは異なる担保モデルを持ちます。

## ERC-3156
- ja: ERC-3156
- related: [Flash Loan]
- auto_added: 2026-10-21
- auto_source_topic_id: 30023
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-lines/30023
- desc: |
  フラッシュローン（単一トランザクション内で借り入れと返済を完結させる無担保ローン）の標準インターフェースを定義するEthereum改善提案。

## Adoption Profile
- ja: アダプションプロファイル（コード採用プロファイル）
- related: [EIP-8298, EOA, Account Abstraction]
- auto_added: 2026-10-21
- auto_source_topic_id: 30020
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-adoption-profile-and-reference-kernel-for-eoas-adopting-code-via-setcodefrom/30020
- desc: |
  EOAが自身のアドレスにコードを採用する際に、そのコードが満たすべき一連の要件を定義したもの。セキュリティと相互運用性を確保し、一般的な失敗モードを防ぐことを目的とします。

## Migration Guard
- ja: マイグレーションガード
- aliases: [MigrationCheck]
- related: [EIP-8298, EIP-8151, Adoption Profile]
- auto_added: 2026-10-21
- auto_source_topic_id: 30020
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-adoption-profile-and-reference-kernel-for-eoas-adopting-code-via-setcodefrom/30020
- desc: |
  EOAがコードを採用する（マイグレーションする）プロセスにおいて、特定のセキュリティ要件が満たされていることをオンチェーンで検証するメカニズム。旧鍵の制御喪失やコードの正しい初期化などを確認します。

## Reference Kernel
- ja: 参照カーネル
- related: [Adoption Profile, ERC-7913, Account Abstraction]
- auto_added: 2026-10-21
- auto_source_topic_id: 30020
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-adoption-profile-and-reference-kernel-for-eoas-adopting-code-via-setcodefrom/30020
- desc: |
  EOAがコードを採用する際に使用できる、アダプションプロファイルに準拠した最小限の規範的なアカウントコード実装。主にポスト量子鍵の検証機能を含みます。

## Failure Mode
- ja: 失敗モード
- aliases: [FM]
- related: [Adoption Profile, Migration Guard]
- auto_added: 2026-10-21
- auto_source_topic_id: 30020
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-adoption-profile-and-reference-kernel-for-eoas-adopting-code-via-setcodefrom/30020
- desc: |
  EOAがコードを採用するプロセスにおいて発生しうる、特定の脆弱性や望ましくない結果につながる具体的なパターン。この提案では7つの失敗モードが特定され、それぞれに対する要件やガードが提案されています。

## Execution-capable Authority
- ja: 実行可能権限
- related: [Account Abstraction, EIP-8141, Relay Path]
- auto_added: 2026-10-21
- auto_source_topic_id: 30020
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-adoption-profile-and-reference-kernel-for-eoas-adopting-code-via-setcodefrom/30020
- desc: |
  アカウント自身の行動（トランザクションの開始や承認など）を許可する権限。アカウント抽象化において、ウォレットがアカウントの操作を承認するために必要な能力を指します。

## Proposal Lookahead
- ja: プロポーザル・ルックアヘッド
- related: [Engine API, Execution Client, Consensus Client, Block Building, MEV]
- auto_added: 2026-10-21
- auto_source_topic_id: 30016
- auto_source_url: https://ethereum-magicians.org/t/eip-8449-engine-api-proposal-lookahead/30016
- desc: |
  コンセンサス層クライアントが、今後のブロック提案に関する情報（スロット、タイムスタンプ、手数料受取人、ターゲットガス制限など）を実行層クライアントに事前に通知するメカニズム。これにより、実行層クライアントはブロック構築の準備を最適化し、効率を向上させることができる。

## engine_exchangeCapabilities
- ja: engine_exchangeCapabilities (Engine API)
- related: [Engine API, Execution Client, Consensus Client]
- auto_added: 2026-10-21
- auto_source_topic_id: 30016
- auto_source_url: https://ethereum-magicians.org/t/eip-8449-engine-api-proposal-lookahead/30016
- desc: |
  Engine API のメソッドの一つで、実行層クライアントがサポートする機能（APIメソッドなど）をコンセンサス層クライアントに通知するために使用される。これにより、クライアント間の互換性と機能発見が可能になり、新しい機能の導入が容易になる。

## executable specification
- ja: 実行可能な仕様
- related: [Formal Model, Formal Verification, Consensus Specification]
- auto_added: 2026-10-22
- auto_source_topic_id: 26167
- auto_source_url: https://ethresear.ch/t/seacast-fast-lean-broadcast-for-ethereum-with-an-executable-spec-and-a-formal-model/26167
- desc: |
  プロトコルやシステムの動作を、Pythonのようなコード形式で記述した仕様です。記述されたテキストがそのままプログラムとして実行可能であり、プロトコルの正確な動作検証やシミュレーションに用いられます。

## signature aggregation
- ja: 署名集約
- related: [BLS signatures, BLS keys]
- auto_added: 2026-10-22
- auto_source_topic_id: 30041
- auto_source_url: https://ethereum-magicians.org/t/research-optimizing-elligator-squared-for-bls-curves-via-jacobi-quartics/30041
- desc: |
  複数の署名を単一のコンパクトな署名に結合する暗号技術。これにより、ブロックチェーン上のトランザクションの検証コストとデータサイズを削減できる。BLS署名で特に効率的です。

## subgroup membership leakage
- ja: サブグループメンバーシップ漏洩
- related: [public key obfuscation, BLS signatures]
- auto_added: 2026-10-22
- auto_source_topic_id: 30041
- auto_source_url: https://ethereum-magicians.org/t/research-optimizing-elligator-squared-for-bls-curves-via-jacobi-quartics/30041
- desc: |
  楕円曲線暗号において、公開鍵が特定のサブグループに属しているかどうかの情報が漏洩する脆弱性。これにより、ユーザーの匿名性やプライバシーが損なわれる可能性があります。

## full-scalar cofactor blinding/clearing
- ja: フルスカラコファクタブラインディング/クリアリング
- related: [subgroup membership leakage, Elligator Squared]
- auto_added: 2026-10-22
- auto_source_topic_id: 30041
- auto_source_url: https://ethereum-magicians.org/t/research-optimizing-elligator-squared-for-bls-curves-via-jacobi-quartics/30041
- desc: |
  楕円曲線上の点に対するスカラ乗算において、コファクタ（群の位数と素数位数の比）を考慮して、特定のサブグループへの漏洩を防ぐための暗号技術。ブラインディングは情報を隠蔽し、クリアリングは不正な要素を除去します。

## Jacobi Quartic
- ja: ヤコビ四次曲線 (Jacobi Quartic)
- aliases: [Extended Jacobi Quartic]
- related: [elliptic curve cryptography, Elligator Squared]
- auto_added: 2026-10-22
- auto_source_topic_id: 30041
- auto_source_url: https://ethereum-magicians.org/t/research-optimizing-elligator-squared-for-bls-curves-via-jacobi-quartics/30041
- desc: |
  楕円曲線の代替表現の一つで、特定の形式の四次方程式で定義されます。楕円曲線暗号の演算を最適化するために使用され、特に高速な加算や倍算の公式を持つことがあります。

## Montgomery Batch Inversion
- ja: モンゴメリバッチ逆元計算 (Montgomery Batch Inversion)
- related: [finite field arithmetic, elliptic curve cryptography]
- auto_added: 2026-10-22
- auto_source_topic_id: 30041
- auto_source_url: https://ethereum-magicians.org/t/research-optimizing-elligator-squared-for-bls-curves-via-jacobi-quartics/30041
- desc: |
  複数の有限体要素の逆元を効率的に計算するためのアルゴリズム。個別に逆元を計算するよりも、バッチ処理することで計算コストを大幅に削減できるため、暗号プロトコルで広く利用されます。

## AIFi Unit Framework
- ja: AIFiユニットフレームワーク (AUF)
- aliases: [AUF]
- related: [Unit Definition, AUFUnitRegistry, AUFAssertionRegistry]
- auto_added: 2026-10-22
- auto_source_topic_id: 30040
- auto_source_url: https://ethereum-magicians.org/t/erc-8454-aifi-unit-framework/30040
- desc: |
  AI駆動型経済における経済オブジェクトを、その名称、境界、記述、観測、分類、評価を一貫して行うためのレジストリおよび記述子モデルです。ERC-8454として提案されており、エージェント、スキル、タスクなどの経済的実体を統一的に扱う基盤を提供します。

## Unit Definition
- ja: ユニット定義
- related: [AIFi Unit Framework, Unit]
- auto_added: 2026-10-22
- auto_source_topic_id: 30040
- auto_source_url: https://ethereum-magicians.org/t/erc-8454-aifi-unit-framework/30040
- desc: |
  AIFiユニットフレームワークにおける経済オブジェクトの構成要素です。エージェント、スキル、タスクなどの要素、それらの権利と義務を規定する関係、経済的インターフェースとしてのポート、権限、および有効性を含みます。`boundaryHash`によってその定義がハッシュ化され、バージョン管理されます。

## AUFUnitRegistry
- ja: AUFユニットレジストリ
- related: [AIFi Unit Framework, AUFAssertionRegistry]
- auto_added: 2026-10-22
- auto_source_topic_id: 30040
- auto_source_url: https://ethereum-magicians.org/t/erc-8454-aifi-unit-framework/30040
- desc: |
  AIFiユニットフレームワークの2つの主要なレジストリの1つです。ユニット、そのバージョン、包含関係、定義の制御、および承認を管理します。経済オブジェクトの基本的な登録と構造を担います。

## AUFAssertionRegistry
- ja: AUFアサーションレジストリ
- related: [AIFi Unit Framework, AUFUnitRegistry]
- auto_added: 2026-10-22
- auto_source_topic_id: 30040
- auto_source_url: https://ethereum-magicians.org/t/erc-8454-aifi-unit-framework/30040
- desc: |
  AIFiユニットフレームワークの2つの主要なレジストリのもう1つです。特性評価、観測、評価、および拡張のためのアサーションエンベロープを管理します。有効性、取り消し、置換、およびEIP-712/ERC-1271署名付きアサーションを扱います。

## Valuation receipts
- ja: 評価レシート
- related: [AIFi Unit Framework, Observation records]
- auto_added: 2026-10-22
- auto_source_topic_id: 30040
- auto_source_url: https://ethereum-magicians.org/t/erc-8454-aifi-unit-framework/30040
- desc: |
  AIFiユニットフレームワークにおける測定と評価のステートメントの一部です。評価対象のユニットバージョン、評価境界、利害関係、視点、スナップショット、コンテンツアドレス指定された方法、入力、および型付きの結果（金銭的、区間、シナリオ、スコア、グレードなど）を固定します。

## Credit-Matched Liquidity
- ja: クレジットマッチ型流動性
- related: [Token Bound Account, Concentrated Liquidity AMM]
- auto_added: 2026-10-22
- auto_source_topic_id: 30039
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-credit-matched-liquidity/30039
- desc: |
  信頼できる価格を持つトークン（例：トークン化された株式、ETH）の保有者がプール手数料を得ることを可能にする仕組み。貸し手が保有者の集中流動性ポジションのクォートサイドに資金を提供し、手数料がまず貸し手に返済される。

## Unwind (position)
- ja: ポジションの解消（アンワインド）
- related: [Credit-Matched Liquidity, Escrow]
- auto_added: 2026-10-22
- auto_source_topic_id: 30039
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-credit-matched-liquidity/30039
- desc: |
  クレジットマッチ型流動性ポジションにおいて、貸し手への返済や担保の状況に基づいてポジションを閉じるプロセス。特に、オラクル価格がローンをカバーしなくなった場合に、誰でもポジションを解消できる。

## Launch Declarations
- ja: ローンチ宣言
- aliases: [ERC-TBA]
- related: [ERC-8376, Launchpad]
- auto_added: 2026-10-22
- auto_source_topic_id: 30038
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-launch-declarations-an-extension-of-erc-8376/30038
- desc: |
  ERC-8376の拡張として提案されたERC-TBAで定義される、ローンチパッドがトークンローンチ時に開示する一連の型付けされた事実。これには、作成者のID、供給配分、流動性ロック、資金調達、手数料受取人などが含まれる。

## Launchpad
- ja: ローンチパッド
- related: [Token Launch]
- auto_added: 2026-10-22
- auto_source_topic_id: 30038
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-launch-declarations-an-extension-of-erc-8376/30038
- desc: |
  新しい暗号資産やトークンが初めて公開・配布されるプラットフォーム。プロジェクトが資金を調達し、初期ユーザーを獲得するための手段を提供する。

## heterogeneous recursion
- ja: 異種再帰
- related: [recursive aggregation, non-uniform IVC]
- auto_added: 2026-10-23
- auto_source_topic_id: 26170
- auto_source_url: https://ethresear.ch/t/paranoid-eip-8288-heterogeneous-recursion-with-an-authenticated-class-bank/26170
- desc: |
  異なる証明サイズや検証関係を持つ複数の証明システムを、単一の再帰的集約プロセス内で組み合わせる手法。これにより、小さな集約にはより効率的な証明関係を使用できる。

## authenticated class bank
- ja: 認証済みクラスバンク
- related: [verifier class, heterogeneous recursion]
- auto_added: 2026-10-23
- auto_source_topic_id: 26170
- auto_source_url: https://ethresear.ch/t/paranoid-eip-8288-heterogeneous-recursion-with-an-authenticated-class-bank/26170
- desc: |
  複数の異なる検証者クラス（証明関係、制約行列、多項式コミットメントパラメータなど）を格納し、それらの正当性をプロトコルレベルで認証する有限のバンク。異種再帰を可能にするためのメカニズム。

## polynomial commitment
- ja: 多項式コミットメント
- related: [KZG commitment, proof system]
- auto_added: 2026-10-23
- auto_source_topic_id: 26170
- auto_source_url: https://ethresear.ch/t/paranoid-eip-8288-heterogeneous-recursion-with-an-authenticated-class-bank/26170
- desc: |
  ある多項式をコミットメント（約束）し、後でその多項式の特定の点での評価値を、多項式全体を公開することなく証明できる暗号プリミティブ。ZK-SNARKsなどの証明システムで広く利用される。

## non-uniform IVC
- ja: 非均一IVC
- related: [IVC, heterogeneous recursion, SuperNova]
- auto_added: 2026-10-23
- auto_source_topic_id: 26170
- auto_source_url: https://ethresear.ch/t/paranoid-eip-8288-heterogeneous-recursion-with-an-authenticated-class-bank/26170
- desc: |
  インクリメンタル検証可能計算（IVC）の一種で、各再帰ステップで異なる計算（異なる証明関係や回路）を検証できるもの。これにより、より柔軟な再帰的証明の構成が可能になる。

## proving relation
- ja: 証明関係
- aliases: [relation]
- related: [constraint matrix, arithmetic circuit]
- auto_added: 2026-10-23
- auto_source_topic_id: 26170
- auto_source_url: https://ethresear.ch/t/paranoid-eip-8288-heterogeneous-recursion-with-an-authenticated-class-bank/26170
- desc: |
  ゼロ知識証明システムにおいて、証明者が特定の計算が正しく実行されたことを検証者に納得させるために満たすべき数学的な関係性。通常、算術回路やR1CSなどの形式で表現される。

## Blind Simultaneous Release
- ja: ブラインド同時リリース (BSR)
- auto_added: 2026-10-23
- auto_source_topic_id: 26169
- auto_source_url: https://ethresear.ch/t/reveal-optionality-in-encrypted-mempools-how-big-is-the-sender-s-free-option-and-a-post-quantum-way-to-remove-it/26169
- desc: |
  暗号化されたメンプールにおける開示オプションの問題を解決するために提案されたメカニズムです。参加者が有用な情報を知る前に、全員がトランザクションの実行セットにコミットすることを強制します。ハッシュベースであるため、耐量子性があります。

## conditional commitments
- ja: 条件付きコミットメント
- auto_added: 2026-10-23
- auto_source_topic_id: 26169
- auto_source_url: https://ethresear.ch/t/reveal-optionality-in-encrypted-mempools-how-big-is-the-sender-s-free-option-and-a-post-quantum-way-to-remove-it/26169
- desc: |
  特定の条件が満たされた場合にのみ実行されるように設定されたコミットメントです。暗号化されたメンプールにおいて、送信者が複数の条件付きコミットメントを使用することで、開示オプションの価値を最大化し、手数料による抑止を回避する可能性があります。

## sequential hash chain
- ja: シーケンシャルハッシュチェーン
- auto_added: 2026-10-23
- auto_source_topic_id: 26169
- auto_source_url: https://ethresear.ch/t/reveal-optionality-in-encrypted-mempools-how-big-is-the-sender-s-free-option-and-a-post-quantum-way-to-remove-it/26169
- desc: |
  BSRプロトコルで使用される技術で、値が長い計算ステップを必要とするハッシュチェーンによってマスクされます。これにより、通常は迅速に開示されますが、送信者が開示を拒否した場合でも、誰でも計算して強制的に開示させることが可能になります。

## hardware gap
- ja: ハードウェアギャップ
- auto_added: 2026-10-23
- auto_source_topic_id: 26169
- auto_source_url: https://ethresear.ch/t/reveal-optionality-in-encrypted-mempools-how-big-is-the-sender-s-free-option-and-a-post-quantum-way-to-remove-it/26169
- desc: |
  BSRのようなプロトコルにおいて、攻撃者が正直なソルバーよりもシーケンシャル関数を計算する速度がどれだけ速いかを示す指標です。このギャップが小さいほど、プロトコルの健全性と適時強制開示の実現可能性が高まります。

## Permissioned Token
- ja: パーミッションドトークン
- related: [ERC-7943, Real World Asset (RWA)]
- auto_added: 2026-10-23
- auto_source_topic_id: 30048
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-urwa-policy-interface/30048
- desc: |
  特定の条件（例: KYC/AML要件、地域制限、保有上限など）を満たすウォレットアドレス間でのみ送受信が許可されるトークン。主に現実世界の資産（RWA）をオンチェーンで表現する際に利用され、規制遵守を可能にする。

## uRWA Policy Interface
- ja: uRWAポリシーインターフェース (ERC-7943 Policy Interface)
- aliases: [ERC-7943 Policy Interface]
- related: [Permissioned Token, External Policy Contract, ERC-7943]
- auto_added: 2026-10-23
- auto_source_topic_id: 30048
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-urwa-policy-interface/30048
- desc: |
  ERC-7943 (uRWA)トークンと、そのトークンの送受信ルールを定義する外部ポリシーコントラクト間の標準化されたインターフェース。トークンのコンプライアンスロジックがトークン本体とは独立して進化・監査されることを可能にする。

## External Policy Contract
- ja: 外部ポリシーコントラクト
- related: [Permissioned Token, uRWA Policy Interface]
- auto_added: 2026-10-23
- auto_source_topic_id: 30048
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-urwa-policy-interface/30048
- desc: |
  パーミッションドトークン（例: ERC-7943）の送受信やその他の操作に関するコンプライアンスロジックを格納する、トークンとは分離されたスマートコントラクト。これにより、規制要件の変更に柔軟に対応し、トークンのコアロジックを安定させることができる。

## Pre-flight
- ja: プリフライト（チェック）
- aliases: [pre-flight check]
- related: [uRWA Policy Interface, canTransfer]
- auto_added: 2026-10-23
- auto_source_topic_id: 30048
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-urwa-policy-interface/30048
- desc: |
  実際のトランザクション（送金、ミント、バーンなど）が実行される前に、そのトランザクションが成功するかどうかを事前に検証するプロセス。特にパーミッションドトークンの文脈では、`canTransfer`のような関数を通じて、コンプライアンスルールに適合しているかを確認するために用いられる。

## Forced Transfer
- ja: 強制送金
- related: [Permissioned Token, ERC-7943]
- auto_added: 2026-10-23
- auto_source_topic_id: 30048
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-urwa-policy-interface/30048
- desc: |
  パーミッションドトークンにおいて、通常の送金ルールやユーザーの同意を迂回して、特定の権限を持つエンティティ（例: 規制当局や管理者）がトークンを強制的に移動させる操作。緊急時や規制遵守のために用いられるが、その利用には厳格な条件が伴う。

## ERC-8004 agentWallet
- ja: ERC-8004 エージェントウォレット
- related: [ERC-8004, agent]
- auto_added: 2026-10-23
- auto_source_topic_id: 30047
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-income-statements/30047
- desc: |
  ERC-8004標準に準拠したエージェント専用のウォレット。エージェントの収入を受け取り、その取引履歴が透明性を持って記録される。

## chained statements
- ja: チェーン化されたステートメント
- related: [Merkle root, ERC-TBA]
- auto_added: 2026-10-23
- auto_source_topic_id: 30047
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-income-statements/30047
- desc: |
  エージェントの収入に関する一連のリンクされたデータ記録。各ステートメントは個別の入金（トランザクション）のリーフとしてMerkleルートの下に配置され、検証可能である。

## MetadataSet (event)
- ja: MetadataSet（イベント）
- related: [ERC-8004, event]
- auto_added: 2026-10-23
- auto_source_topic_id: 30047
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-income-statements/30047
- desc: |
  ERC-8004のようなレジストリによって発行されるイベント。特に`agentWallet`の変更など、関連するメタデータが更新されたことを示す。

## Post-Quantum Validator Key Registry
- ja: 量子耐性バリデータ鍵レジストリ
- related: [leanXMSS key, beacon state, validator]
- auto_added: 2026-10-23
- auto_source_topic_id: 30046
- auto_source_url: https://ethereum-magicians.org/t/eip-8450-post-quantum-validator-key-registry/30046
- desc: |
  Ethereumのビーコンステートに追加される、量子コンピュータ攻撃に耐性を持つバリデータ公開鍵の登録システムです。バリデータは既存のバリデータインデックスに紐付けられたleanXMSS鍵を登録します。

## Validator Index
- ja: バリデータインデックス
- related: [validator, beacon chain]
- auto_added: 2026-10-23
- auto_source_topic_id: 30046
- auto_source_url: https://ethereum-magicians.org/t/eip-8450-post-quantum-validator-key-registry/30046
- desc: |
  Ethereumのビーコンチェーンにおいて、各バリデータを一意に識別するための数値IDです。バリデータの登録、活動、報酬、離脱などの管理に用いられます。

## Decoupled Consensus
- ja: デカップルド・コンセンサス
- related: [Consensus Layer, Execution Layer]
- auto_added: 2026-10-23
- auto_source_topic_id: 30045
- auto_source_url: https://ethereum-magicians.org/t/eip-8453-decoupled-consensus/30045
- desc: |
  Ethereumのコンセンサス層と実行層の役割を分離する設計思想。これにより、各層の独立した進化と最適化が可能になり、プロトコルの複雑性を管理しやすくなる。

## Jump and Call Tables
- ja: ジャンプ・アンド・コール・テーブル (EVMの)
- related: [EVM, JUMP opcode, JUMPI opcode, Control Flow]
- auto_added: 2026-10-23
- auto_source_topic_id: 30044
- auto_source_url: https://ethereum-magicians.org/t/eip-8452-jump-and-call-tables-for-the-evm/30044
- desc: |
  EVMのスマートコントラクト実行における制御フローを構造化するための提案された機能です。これにより、コードの静的解析が容易になり、特定のパターンにおけるガスコストの削減やセキュリティの向上が期待されます。EIP-8452で導入が提案されています。

## snapshot
- ja: スナップショット
- related: [state, block]
- auto_added: 2026-10-24
- auto_source_topic_id: 30064
- auto_source_url: https://ethereum-magicians.org/t/wuji-seeking-an-independent-developer-to-replay-a-bitcoin-header-derived-index/30064
- desc: |
  特定の時点におけるブロックチェーンの状態やデータの完全なコピー。検証、バックアップ、または特定の歴史的時点の再現に利用される。

## offline replay
- ja: オフラインリプレイ
- related: [transaction replay, replay]
- auto_added: 2026-10-24
- auto_source_topic_id: 30064
- auto_source_url: https://ethereum-magicians.org/t/wuji-seeking-an-independent-developer-to-replay-a-bitcoin-header-derived-index/30064
- desc: |
  ブロックチェーンのトランザクションや状態遷移を、ネットワークに接続せずにローカル環境で再現すること。検証、デバッグ、または特定の歴史的時点の再現に利用される。

## Bitcoin-header-derived settlement index
- ja: Bitcoinヘッダー由来決済インデックス
- related: [settlement index, cross-chain interoperability]
- auto_added: 2026-10-24
- auto_source_topic_id: 30064
- auto_source_url: https://ethereum-magicians.org/t/wuji-seeking-an-independent-developer-to-replay-a-bitcoin-header-derived-index/30064
- desc: |
  Bitcoinのブロックヘッダーから派生した決済インデックス。クロスチェーン決済や相互運用性の文脈で、あるチェーンのデータを別のチェーンの決済に利用する際のメカニズムとして言及される可能性がある。

## Agent Credit Backers
- ja: エージェント信用保証者
- related: [Agent Credit Lines]
- auto_added: 2026-10-24
- auto_source_topic_id: 30062
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-backers/30062
- desc: |
  エージェントへの信用供与において、エージェントのデフォルト時に貸し手の損失を吸収する第三者（ステーカー、担保保管庫、保険会社など）。EIP-712の同意を得て機能する。

## EIP-712 consent
- ja: EIP-712同意
- related: [EIP-712]
- auto_added: 2026-10-24
- auto_source_topic_id: 30062
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-backers/30062
- desc: |
  EIP-712標準に基づいて構造化されたデータを署名することで、特定の行動や条件に対する同意を表明すること。エージェントの信用貸しを裏付ける際に、アイデンティティ所有者の同意を得るために使用される。

## Lender hooks
- ja: 貸し手フック
- auto_added: 2026-10-24
- auto_source_topic_id: 30062
- auto_source_url: https://ethereum-magicians.org/t/erc-tba-agent-credit-backers/30062
- desc: |
  貸し手がエージェントへの信用供与に関連する特定のイベント（借り入れ、デフォルト、ラインの解除など）が発生した際に、バックアに通知するために使用するメカニズム。固定ガス制限内で実行され、通知の失敗が貸し手の操作をブロックしないように設計されている。

## hash chain
- ja: ハッシュチェーン
- related: [Lamport signature, preimage resistance]
- auto_added: 2026-10-25
- auto_source_topic_id: 26172
- auto_source_url: https://ethresear.ch/t/a-hash-only-rollup-op-stack-l2-accounts-as-lamport-style-hash-chains-no-ecdsa-inside-the-l2/26172
- desc: |
  一方向性ハッシュ関数を繰り返し適用して生成される一連のハッシュ値。Lamport署名などで使用され、過去のハッシュ値の原像を公開することで、次のハッシュ値の所有権を証明する。

## preimage resistance
- ja: 原像計算困難性（原像耐性）
- aliases: [原像耐性]
- related: [hash function, second-preimage resistance, collision resistance]
- auto_added: 2026-10-25
- auto_source_topic_id: 26172
- auto_source_url: https://ethresear.ch/t/a-hash-only-rollup-op-stack-l2-accounts-as-lamport-style-hash-chains-no-ecdsa-inside-the-l2/26172
- desc: |
  暗号学的ハッシュ関数の重要な性質の一つで、与えられたハッシュ値から、そのハッシュ値を生成した元の入力（原像）を計算することが計算量的に困難であること。セキュリティの基盤となる。

## commit–reveal step
- ja: コミット・リビール方式（コミット・リビールステップ）
- aliases: [commit-reveal scheme]
- related: [zero-knowledge proof]
- auto_added: 2026-10-25
- auto_source_topic_id: 26172
- auto_source_url: https://ethresear.ch/t/a-hash-only-rollup-op-stack-l2-accounts-as-lamport-style-hash-chains-no-ecdsa-inside-the-l2/26172
- desc: |
  暗号プロトコルでよく用いられる手法。まず参加者が秘密の値をコミット（ハッシュ値などを公開）し、後でその秘密の値をリビール（公開）して、コミットされた値が正しかったことを証明する。不正行為を防ぐために使われる。

## dispute game
- ja: 紛争解決ゲーム
- related: [optimistic rollup, fault proof]
- auto_added: 2026-10-25
- auto_source_topic_id: 26172
- auto_source_url: https://ethresear.ch/t/a-hash-only-rollup-op-stack-l2-accounts-as-lamport-style-hash-chains-no-ecdsa-inside-the-l2/26172
- desc: |
  オプティミスティックロールアップにおいて、L2の状態遷移が正しく行われたかを検証するためのメカニズム。不正な状態遷移が提案された場合、参加者がその不正を指摘し、ゲームを通じて真偽を決定する。

## Stage 0 (L2BEAT)
- ja: ステージ0 (L2BEAT)
- aliases: [L2BEAT Stage 0]
- related: [optimistic rollup, validium, L2BEAT]
- auto_added: 2026-10-25
- auto_source_topic_id: 26172
- auto_source_url: https://ethresear.ch/t/a-hash-only-rollup-op-stack-l2-accounts-as-lamport-style-hash-chains-no-ecdsa-inside-the-l2/26172
- desc: |
  L2BEATが定義するロールアップのセキュリティ成熟度モデルにおける初期段階。この段階のロールアップは、まだ完全な不正証明システムが実装されておらず、オペレーターへの信頼が大きく残っている状態を指す。

## Agent Safety Framework
- ja: エージェント安全フレームワーク (ASF)
- aliases: [ASF]
- related: [Safety Specification, Safety Binding]
- auto_added: 2026-10-26
- auto_source_topic_id: 30073
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-safety-framework-asf-attributable-adoption-of-versioned-safety-specifications/30073
- desc: |
  AIエージェントがアカウント操作や資金移動を行う際の安全要件を定義し、その遵守状況を追跡するためのEthereumリサーチ提案。エージェントの行動を制約し、信頼性を確保することを目的とする。

## Safety Specification
- ja: 安全仕様書
- related: [Agent Safety Framework, Safety Binding, Protected interests]
- auto_added: 2026-10-26
- auto_source_topic_id: 30073
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-safety-framework-asf-attributable-adoption-of-versioned-safety-specifications/30073
- desc: |
  Agent Safety Framework (ASF) の中核をなす、バージョン管理されたコンテンツアドレス指定可能な文書。保護されるべき利益、適用範囲、制約、証拠、執行チャネル、障害処理、および是正措置を定義する。

## Safety Binding
- ja: 安全バインディング
- related: [Agent Safety Framework, Safety Specification, Intervener, Derived bindings]
- auto_added: 2026-10-26
- auto_source_topic_id: 30073
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-safety-framework-asf-attributable-adoption-of-versioned-safety-specifications/30073
- desc: |
  Agent Safety Framework (ASF) におけるオンチェーンステートメント。アダプターが特定の安全仕様書バージョンを特定の主体とスコープに対して採用したことを宣言する。有効期間、介入者、およびライフサイクル（アクティブ、一時停止、終了）を含む。

## Intervener
- ja: 介入者
- related: [Safety Binding, Response requirements]
- auto_added: 2026-10-26
- auto_source_topic_id: 30073
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-safety-framework-asf-attributable-adoption-of-versioned-safety-specifications/30073
- desc: |
  Agent Safety Framework (ASF) の安全バインディングにおいて、明示的な権利（一時停止、再開、終了）を持つエンティティ。アダプターの意図に反してエージェントの活動を停止させる権限を持つことができる。

## Derived bindings
- ja: 派生バインディング
- related: [Safety Binding]
- auto_added: 2026-10-26
- auto_source_topic_id: 30073
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-agent-safety-framework-asf-attributable-adoption-of-versioned-safety-specifications/30073
- desc: |
  Agent Safety Framework (ASF) において、親バインディングから派生する安全バインディング。親と同じ安全仕様書バージョンを持ち、有効期間は親の範囲内に限定され、親の祖先も有効である必要がある。

## system call
- ja: システムコール
- related: [system contract, EIP-7002]
- auto_added: 2026-10-27
- auto_source_topic_id: 26180
- auto_source_url: https://ethresear.ch/t/lean-verification-of-eip-7002-system-call-success-and-fifo-requests/26180
- desc: |
  Ethereumプロトコル自体が特定のコントラクト（システムコントラクトなど）に対して行う特別な呼び出し。EIP-7002では、この呼び出しがブロックの有効性を左右するコンセンサス上重要な役割を果たす。

## consensus-critical
- ja: コンセンサス上重要（な要素）
- related: [block invalidation, EIP-7002]
- auto_added: 2026-10-27
- auto_source_topic_id: 26180
- auto_source_url: https://ethresear.ch/t/lean-verification-of-eip-7002-system-call-success-and-fifo-requests/26180
- desc: |
  その機能の失敗がブロックの無効化やプロトコルの合意形成に直接的な影響を与える要素や操作を指す。EIP-7002のシステムコールがこれに該当する。

## committed submission
- ja: コミット済み提出（リクエスト）
- aliases: [committed submissions]
- related: [EIP-7002, withdrawal request, FIFO]
- auto_added: 2026-10-27
- auto_source_topic_id: 26180
- auto_source_url: https://ethresear.ch/t/lean-verification-of-eip-7002-system-call-success-and-fifo-requests/26180
- desc: |
  EIP-7002コントラクトにおいて、バリデータの退出や部分的な引き出しリクエストが正常に記録され、その後の処理でロールバックされなかったものを指す。これらはFIFOの順序で処理される。

## emitted withdrawal request
- ja: 発行済み引き出しリクエスト
- aliases: [emissions]
- related: [EIP-7002, withdrawal request, FIFO]
- auto_added: 2026-10-27
- auto_source_topic_id: 26180
- auto_source_url: https://ethresear.ch/t/lean-verification-of-eip-7002-system-call-success-and-fifo-requests/26180
- desc: |
  EIP-7002コントラクトを通じて、ブロックによって実際に処理され、出力された引き出しリクエストを指す。これらはコミット済み提出リクエストがFIFOの順序でサービスされた結果である。

## system address
- ja: システムアドレス
- aliases: [0xff...fe]
- related: [system call, EIP-4788, EIP-2935, EIP-7251]
- auto_added: 2026-10-27
- auto_source_topic_id: 26180
- auto_source_url: https://ethresear.ch/t/lean-verification-of-eip-7002-system-call-success-and-fifo-requests/26180
- desc: |
  Ethereumプロトコルがシステムコールを行う際に使用する特別なアドレス（例: 0xff...fe）。通常のユーザーアカウントやコントラクトとは異なり、プロトコル内部の操作のために予約されている。

## CALLSTATUS instruction
- ja: CALLSTATUS命令
- related: [EIP-8456, CALL, CALLCODE, DELEGATECALL, STATICCALL, CREATE, CREATE2, EVM]
- auto_added: 2026-10-27
- auto_source_topic_id: 30085
- auto_source_url: https://ethereum-magicians.org/t/eip-8456-callstatus-instruction/30085
- desc: |
  EIP-8456で提案されているEVMの新しい命令。現在のフレームにおける直近のCALL系命令やCREATE系命令の完了ステータス（成功、リバート、停止など）を3ビットでスタックにプッシュする。これにより、コントラクトはガスの残量に依存せず、呼び出しの失敗原因を正確に判断できるようになる。

## EVM execution frame
- ja: EVM実行フレーム
- aliases: [frame]
- related: [CALL, CALLCODE, DELEGATECALL, STATICCALL, CREATE, CREATE2, EVM]
- auto_added: 2026-10-27
- auto_source_topic_id: 30085
- auto_source_url: https://ethereum-magicians.org/t/eip-8456-callstatus-instruction/30085
- desc: |
  EVMにおける関数呼び出しやコントラクト作成の実行コンテキストの単位。各フレームは独自のスタック、メモリ、ガス状態を持つ。CALLSTATUS命令は、現在のフレーム内で発生した直近の呼び出しのステータスを報告する。

## halt bit
- ja: ハルトビット
- related: [CALLSTATUS instruction, revert, out-of-gas]
- auto_added: 2026-10-27
- auto_source_topic_id: 30085
- auto_source_url: https://ethereum-magicians.org/t/eip-8456-callstatus-instruction/30085
- desc: |
  CALLSTATUS命令によって公開される3つのステータスビットの1つ（ビット1）。呼び出しが例外的に停止したか、転送されたガスを消費して失敗したことを示す。このビットがセットされると、呼び出しは「最終的ではない」と判断される。

## insufficient gas griefing
- ja: ガス不足グリフィング
- related: [CALLSTATUS instruction, out-of-gas, revert]
- auto_added: 2026-10-27
- auto_source_topic_id: 30085
- auto_source_url: https://ethereum-magicians.org/t/eip-8456-callstatus-instruction/30085
- desc: |
  攻撃者が意図的に少ないガスでトランザクションを送信し、呼び出し先のコントラクトがガス不足で失敗するように仕向ける行為。CALLSTATUS命令は、このガス不足による失敗と意図的なリバートを区別することで、この種のグリフィング攻撃への耐性を高めることを目的としている。

## sticky halt_seen flag
- ja: スティッキーハルト検出フラグ
- related: [CALLSTATUS instruction, EVM execution frame, halt bit]
- auto_added: 2026-10-27
- auto_source_topic_id: 30085
- auto_source_url: https://ethereum-magicians.org/t/eip-8456-callstatus-instruction/30085
- desc: |
  EVMの各実行フレームが保持する内部フラグ。フレーム内のいずれかの呼び出しが「halt bit」をセットして終了した場合に設定され、そのフレームが完了（リバートまたはリターン）する際に親フレームに伝播する。これにより、プロキシなどの仲介コントラクトを介しても、下位フレームで発生した例外的な停止が上位フレームに正確に報告される。

## Ephemeral Rollup
- ja: エフェメラルロールアップ (Ephemeral Rollup)
- related: [L1.5, Rollup, Account Abstraction, Proof Aggregation]
- auto_added: 2026-10-28
- auto_source_topic_id: 26187
- auto_source_url: https://ethresear.ch/t/ephemeral-rollup-the-new-l1-5-of-ethereum/26187
- desc: |
  ユーザーのステートを保持せず、計算のみを実行する一時的なロールアップのアーキテクチャパターン。L1が共有ステートとトランジションの検証を担い、ウォレットがユーザー自身のステートを管理します。

## L1.5
- ja: L1.5 (レイヤー1.5)
- related: [Ephemeral Rollup, Rollup, Account Abstraction, Proof Aggregation]
- auto_added: 2026-10-28
- auto_source_topic_id: 26187
- auto_source_url: https://ethresear.ch/t/ephemeral-rollup-the-new-l1-5-of-ethereum/26187
- desc: |
  ウォレットとL1の間に位置する新しいアーキテクチャパターン。L1.5はステートを保持せず、計算と証明のみを行い、その出力はL1によって検証されます。エフェメラルロールアップの概念を指します。

## Threshold blind signature
- ja: 閾値ブラインド署名
- related: [Blind signature, Threshold signature, Gas Ticketing]
- auto_added: 2026-10-28
- auto_source_topic_id: 26187
- auto_source_url: https://ethresear.ch/t/ephemeral-rollup-the-new-l1-5-of-ethereum/26187
- desc: |
  複数の署名者が協力してメッセージに署名するが、個々の署名者はメッセージの内容を知ることができない暗号技術。L1.5の文脈では、ガスレス支払い用のチケット発行に利用され、単一の信頼された発行者に依存しない仕組みを提供します。

## Fluid MPC
- ja: Fluid MPC (流動的マルチパーティ計算)
- related: [Multi-Party Computation, YOSO]
- auto_added: 2026-10-28
- auto_source_topic_id: 26187
- auto_source_url: https://ethresear.ch/t/ephemeral-rollup-the-new-l1-5-of-ethereum/26187
- desc: |
  参加者が動的に変化する環境下でのマルチパーティ計算（MPC）プロトコル。L1.5の文脈では、プロトコルに組み込まれた役割（例：委員会）が、事前に固定されたシードから動的に選出される仕組みとして言及されます。

## Co-SNARK
- ja: Co-SNARK (コ・スナーク)
- related: [SNARK, Proof aggregation]
- auto_added: 2026-10-28
- auto_source_topic_id: 26187
- auto_source_url: https://ethresear.ch/t/ephemeral-rollup-the-new-l1-5-of-ethereum/26187
- desc: |
  複数の参加者が協力してSNARK証明を生成するが、各参加者は自身の秘密情報（witness）を共有することなく、秘密のシェアのみを提供する証明システム。ユーザーデバイス上での証明生成を支援する技術として言及されます。

## one-person-one-identity polling
- ja: 1人1投票型投票（one-person-one-identity polling）
- related: [Proof of Personhood, Decentralized Governance]
- auto_added: 2026-10-28
- auto_source_topic_id: 26184
- auto_source_url: https://ethresear.ch/t/proof-of-one-one-person-one-identity-polling-with-encrypted-ballots-design-and-reference-code-requesting-critical-review/26184
- desc: |
  各参加者が唯一の人間であることを保証し、かつ投票者の匿名性を維持しながら行われる投票システム。分散型ガバナンスや本人確認（Proof of Personhood）の文脈で重要な課題です。

## census of unique humans
- ja: 唯一の人間であることの登録（census of unique humans）
- related: [Proof of Personhood, Identity Leaf]
- auto_added: 2026-10-28
- auto_source_topic_id: 26184
- auto_source_url: https://ethresear.ch/t/proof-of-one-one-person-one-identity-polling-with-encrypted-ballots-design-and-reference-code-requesting-critical-review/26184
- desc: |
  投票や本人確認システムにおいて、各参加者が重複なく唯一の人間であることをプライバシーを保護しつつ登録する仕組み。ICAOパスポートチップのような実世界の身分証明書を利用して構築されます。

## hidden revocation handle
- ja: 隠された失効ハンドル（hidden revocation handle）
- related: [Identity Leaf, Unlinkability]
- auto_added: 2026-10-28
- auto_source_topic_id: 26184
- auto_source_url: https://ethresear.ch/t/proof-of-one-one-person-one-identity-polling-with-encrypted-ballots-design-and-reference-code-requesting-critical-review/26184
- desc: |
  ユーザーのプライバシーを保護しながら、以前のアイデンティティを失効させるためのメカニズム。失効時にどのアイデンティティが失効されたかを明かさずに、再登録を可能にします。

## OPRF document fingerprint
- ja: OPRF文書フィンガープリント（OPRF document fingerprint）
- related: [OPRF, Deduplication, Privacy-preserving Identity]
- auto_added: 2026-10-28
- auto_source_topic_id: 26184
- auto_source_url: https://ethresear.ch/t/proof-of-one-one-person-one-identity-polling-with-encrypted-ballots-design-and-reference-code-requesting-critical-review/26184
- desc: |
  秘匿擬似乱数関数（OPRF）を用いて生成される文書のフィンガープリント。プライバシーを保護しつつ、重複する文書やアイデンティティを検出するために使用されます。

## identity leaf
- ja: アイデンティティリーフ（identity leaf）
- related: [Merkle Tree, ZK Proof, Identity Management]
- auto_added: 2026-10-28
- auto_source_topic_id: 26184
- auto_source_url: https://ethresear.ch/t/proof-of-one-one-person-one-identity-polling-with-encrypted-ballots-design-and-reference-code-requesting-critical-review/26184
- desc: |
  ZK証明ベースのアイデンティティシステムにおいて、個々のユーザーのアイデンティティを表すデータ構造。通常、マークルツリーの葉ノードとして機能し、ユーザーの認証情報や状態を秘匿します。

## PQ P2P
- ja: 量子耐性P2P (Post-Quantum P2P)
- aliases: [Post-Quantum P2P]
- related: [Post-Quantum Cryptography, Quantum-Resistant Signature, ML-KEM, ML-DSA, SLH-DSA]
- auto_added: 2026-10-28
- auto_source_topic_id: 26183
- auto_source_url: https://ethresear.ch/t/inventory-of-pq-p2p-migrations-in-the-consensus-layer/26183
- desc: |
  量子コンピュータの脅威に耐えうるP2Pネットワークプロトコルへの移行を指します。特にEthereumのコンセンサス層において、既存の暗号プリミティブを量子耐性のあるものに置き換える取り組みです。

## libp2p Peer ID
- ja: libp2pピアID
- related: [Node ID, ENR]
- auto_added: 2026-10-28
- auto_source_topic_id: 26183
- auto_source_url: https://ethresear.ch/t/inventory-of-pq-p2p-migrations-in-the-consensus-layer/26183
- desc: |
  libp2pネットワークにおいてノードを一意に識別するためのIDです。Ethereumのコンセンサス層では、ENRから導出されるノードIDとは別に、接続認証に使用されます。

## Lattice-based schemes
- ja: 格子ベース暗号方式 (Lattice-based schemes)
- related: [ML-DSA, ML-KEM, Post-Quantum Cryptography]
- auto_added: 2026-10-28
- auto_source_topic_id: 26183
- auto_source_url: https://ethresear.ch/t/inventory-of-pq-p2p-migrations-in-the-consensus-layer/26183
- desc: |
  格子問題の計算困難性に基づいた暗号方式の総称です。P2Pネットワーク層のサイズ制約が厳しい環境において、量子耐性を持つ署名や鍵交換の候補として注目されています。

## TLS CertificateVerify
- ja: TLS CertificateVerify
- aliases: [CertificateVerify]
- related: [TLS 1.3, Connection authentication]
- auto_added: 2026-10-28
- auto_source_topic_id: 26183
- auto_source_url: https://ethresear.ch/t/inventory-of-pq-p2p-migrations-in-the-consensus-layer/26183
- desc: |
  TLS 1.3ハンドシェイクの一部で、クライアントまたはサーバーが自身の証明書秘密鍵の所有を証明するために、ハンドシェイクのトランスクリプトに署名するプロセスです。量子耐性移行においては、この署名メカニズムも量子耐性のあるものに置き換える必要があります。

## Downgrade attacks
- ja: ダウングレード攻撃
- related: [Hybrid key exchange, Post-Quantum Cryptography]
- auto_added: 2026-10-28
- auto_source_topic_id: 26183
- auto_source_url: https://ethresear.ch/t/inventory-of-pq-p2p-migrations-in-the-consensus-layer/26183
- desc: |
  攻撃者がシステムに、より脆弱な古いプロトコルバージョンや暗号スイートを使用させることで、セキュリティを低下させる攻撃です。量子耐性移行においては、古典的な暗号方式と量子耐性のある暗号方式が共存する期間に特に注意が必要となります。

## Secure Transaction Verification and Authorization
- ja: 安全なトランザクション検証と認可 (STVA)
- aliases: [STVA]
- related: [Verification Payload, Semantic Intent, Independent Simulator, Scoped Capability]
- auto_added: 2026-10-28
- auto_source_topic_id: 30106
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-secure-transaction-verification-and-authorization-stva-stopping-blind-signing-multisig-ui-attacks/30106
- desc: |
  トランザクション署名が独立して検証可能で、人間にとって意味のあるものにするための提案されたERCの概念です。ブラインド署名やUI攻撃を防ぎ、「見たものが署名するもの」を強制可能にすることを目指します。

## Verification Payload
- ja: 検証ペイロード
- related: [Semantic Intent, Independent Simulator]
- auto_added: 2026-10-28
- auto_source_topic_id: 30106
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-secure-transaction-verification-and-authorization-stva-stopping-blind-signing-multisig-ui-attacks/30106
- desc: |
  提案されたERCのコアコンセプトの一つです。生トランザクションやUserOperationに必須のメタデータを含んだ構造化オブジェクトで、署名前に独立した検証とシミュレーションを可能にします。

## Semantic Intent
- ja: セマンティックインテント
- related: [Verification Payload]
- auto_added: 2026-10-28
- auto_source_topic_id: 30106
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-secure-transaction-verification-and-authorization-stva-stopping-blind-signing-multisig-ui-attacks/30106
- desc: |
  提案されたERCのコアコンセプトの一つです。トランザクションの効果を人間と機械が読み取り可能な形式で記述したもの（例：「1000 USDCを0xabc…に送金」、「Safeの実装を0xdef…にアップグレード」など）を指します。

## Independent Simulator
- ja: 独立シミュレーター
- related: [Verification Payload]
- auto_added: 2026-10-28
- auto_source_topic_id: 30106
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-secure-transaction-verification-and-authorization-stva-stopping-blind-signing-multisig-ui-attacks/30106
- desc: |
  提案されたERCのコアコンセプトの一つです。ウォレット、ハードウェアデバイス、第三者検証者などが、特定のペイロードを再シミュレーションし、正規の結果を生成できるインターフェースを指します。

## Scoped Capability
- ja: スコープ付きケイパビリティ
- related: [EIP-712, ERC-1271]
- auto_added: 2026-10-28
- auto_source_topic_id: 30106
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-secure-transaction-verification-and-authorization-stva-stopping-blind-signing-multisig-ui-attacks/30106
- desc: |
  提案されたERCのコアコンセプトの一つです。特定の行動のみを許可する、短命で目的が限定された認可トークン（EIP-712型データまたはERC-1271互換）を指します。

## Stable Merkle positions for consensus fields
- ja: コンセンサスフィールドの安定したマークルポジション
- aliases: [Stable Merkle positions]
- related: [EIP-7688, Merkle tree, Consensus layer]
- auto_added: 2026-10-28
- auto_source_topic_id: 30104
- auto_source_url: https://ethereum-magicians.org/t/app-layer-input-on-eips-and-the-roadmap-staking-and-oracles/30104
- desc: |
  EIP-7688で提案されている、Ethereumのコンセンサス層データ構造におけるフィールドのマークルツリー内での位置を安定させる仕組み。これにより、プロトコルフォークによってスマートコントラクトが検証する証明が破損する問題を解決し、証明ベースの設計の耐久性を向上させる。

## Beacon-state proofs
- ja: ビーコンステート証明
- related: [Beacon Chain, Proof, Consensus layer]
- auto_added: 2026-10-28
- auto_source_topic_id: 30104
- auto_source_url: https://ethereum-magicians.org/t/app-layer-input-on-eips-and-the-roadmap-staking-and-oracles/30104
- desc: |
  Ethereumのコンセンサス層（ビーコンチェーン）の特定の状態に関する暗号学的証明。アプリケーション層のスマートコントラクトがビーコンチェーンの情報をオンチェーンで検証するために利用されるが、プロトコルフォークによって証明の検証回路が破損する課題がある。

## Value leg
- ja: バリューレッグ
- related: [ePBS, Execution payment leg, Proposer]
- auto_added: 2026-10-28
- auto_source_topic_id: 30104
- auto_source_url: https://ethereum-magicians.org/t/app-layer-input-on-eips-and-the-roadmap-staking-and-oracles/30104
- desc: |
  enshrined Proposer-Builder Separation (ePBS) において、ブロックプロポーザーがブロックの価値（トランザクション手数料やMEV）を受け取る部分を指す。この部分はプロトコルによって担保され、オンチェーンで決済されるため、信頼性が高い。

## Execution payment leg
- ja: 実行ペイメントレッグ
- related: [ePBS, Value leg, Builder]
- auto_added: 2026-10-28
- auto_source_topic_id: 30104
- auto_source_url: https://ethereum-magicians.org/t/app-layer-input-on-eips-and-the-roadmap-staking-and-oracles/30104
- desc: |
  enshrined Proposer-Builder Separation (ePBS) において、ビルダーがプロポーザーに実行ペイロードの対価として支払う部分を指す。この支払いはプロトコル外で信頼された約束として決済されるため、プロトコルによる強制力に限界がある。

## Native validator key rotation
- ja: ネイティブバリデータキーローテーション
- related: [Validator key, BLS keys, Security]
- auto_added: 2026-10-28
- auto_source_topic_id: 30104
- auto_source_url: https://ethereum-magicians.org/t/app-layer-input-on-eips-and-the-roadmap-staking-and-oracles/30104
- desc: |
  バリデータが既存のステークを終了して再入することなく、自身のBLSキーを更新できるプロトコルレベルの仕組み。インフラストラクチャのハッキングリスクが増加する中で、バリデータのセキュリティと運用の柔軟性を高めるために重要視されている。

## LSM
- ja: LSM（ログ構造化マージツリー）
- aliases: [Log-Structured Merge-tree]
- related: [compaction amplification, write amplification]
- auto_added: 2026-10-28
- auto_source_topic_id: 30092
- auto_source_url: https://ethereum-magicians.org/t/physical-storage-for-eip-8297-pbt-state/30092
- desc: |
  データベースのストレージエンジンで用いられるデータ構造です。書き込みを最適化するために、データをログのように追記し、バックグラウンドでソートされたラン（SSTable）にマージします。Ethereumクライアントのストレージレイヤーでも採用されています。

## B+tree
- ja: B+ツリー
- related: [copy-on-write B+tree]
- auto_added: 2026-10-28
- auto_source_topic_id: 30092
- auto_source_url: https://ethereum-magicians.org/t/physical-storage-for-eip-8297-pbt-state/30092
- desc: |
  データベースで広く使われるツリー構造のデータインデックスです。すべてのデータがリーフノードに格納され、シーケンシャルアクセスに優れます。Ethereumクライアントのストレージエンジン（MDBXなど）でも利用されます。

## NOMT
- ja: NOMT（非重複マークルツリー）
- aliases: [Non-Overlapping Merkle Tree]
- related: [Merkle Tree, EIP-8297 PBT]
- auto_added: 2026-10-28
- auto_source_topic_id: 30092
- auto_source_url: https://ethereum-magicians.org/t/physical-storage-for-eip-8297-pbt-state/30092
- desc: |
  マークルツリーの一種で、ノードの範囲が重複しないように設計されています。EIP-8297 PBTのページストア設計の比較対象として言及されており、効率的なストレージ管理に貢献します。

## compaction amplification
- ja: コンパクション増幅
- related: [LSM, write amplification]
- auto_added: 2026-10-28
- auto_source_topic_id: 30092
- auto_source_url: https://ethereum-magicians.org/t/physical-storage-for-eip-8297-pbt-state/30092
- desc: |
  LSM（ログ構造化マージツリー）ベースのストレージエンジンにおいて、データをマージ（コンパクション）する際に発生する実際の書き込み量と論理的な書き込み量の比率です。この値が高いと、ストレージの書き込み負荷が増大します。

## zone prefix
- ja: ゾーンプレフィックス
- related: [EIP-8297 PBT]
- auto_added: 2026-10-28
- auto_source_topic_id: 30092
- auto_source_url: https://ethereum-magicians.org/t/physical-storage-for-eip-8297-pbt-state/30092
- desc: |
  EIP-8297で導入されるPartitioned Binary Tree (PBT) のキー構造の一部です。キーに付与されるプレフィックスで、PBTのゾーン分割を可能にし、ツリーの効率的な管理を支援します。

## Signing Ceremony
- ja: 署名セレモニー
- related: [Multisig, Smart Account]
- auto_added: 2026-10-29
- auto_source_topic_id: 26192
- auto_source_url: https://ethresear.ch/t/secure-transaction-verification-and-authorization-stva/26192
- desc: |
  マルチシグやスマートアカウントにおける署名プロセスの要件。フロントエンドのサプライチェーン攻撃やUIスプーフィングを防ぐための明確な手順や条件を指します。

## AI Dispute Resolution Framework
- ja: AI紛争解決フレームワーク
- aliases: [ADRF]
- related: [ERC-8471, AI agents]
- auto_added: 2026-10-29
- auto_source_topic_id: 30121
- auto_source_url: https://ethereum-magicians.org/t/erc-8471-ai-dispute-resolution-framework-adrf/30121
- desc: |
  AIシステム、リソース、サービスに関する紛争を解決するためのフレームワーク。当事者（人、組織、エージェント、コントラクト）間の特定の主張（レコード、デリバリー、決済など）の適合性を評価し、その解決方法（検証者、証拠、人間またはAI支援による判断）を定義します。

## Dispute Policy
- ja: 紛争ポリシー
- related: [Dispute Binding, ADRF]
- auto_added: 2026-10-29
- auto_source_topic_id: 30121
- auto_source_url: https://ethereum-magicians.org/t/erc-8471-ai-dispute-resolution-framework-adrf/30121
- desc: |
  AI紛争解決フレームワーク（ADRF）において、各「義務の種類」と「質問タイプ」のペアを特定の方法コントラクトにバインドし、効果の語彙と手続きのトラックを宣言する、コンテンツアドレス指定されたバージョン管理されたドキュメントです。

## Dispute Binding
- ja: 紛争バインディング
- related: [Dispute Policy, ADRF]
- auto_added: 2026-10-29
- auto_source_topic_id: 30121
- auto_source_url: https://ethereum-magicians.org/t/erc-8471-ai-dispute-resolution-framework-adrf/30121
- desc: |
  AI紛争解決フレームワーク（ADRF）において、義務のソースが、そのオブジェクトに対してどの紛争ポリシーを受け入れるか、裁定がどの効果を承認するか、誰が実行できるか、誰が当事者となるかを宣言するステートメントです。裁定の権限の唯一のソースとなります。

## FORMAL questions
- ja: 形式的質問
- related: [EVIDENCED questions, JUDGED questions, ADRF]
- auto_added: 2026-10-29
- auto_source_topic_id: 30121
- auto_source_url: https://ethereum-magicians.org/t/erc-8471-ai-dispute-resolution-framework-adrf/30121
- desc: |
  AI紛争解決フレームワーク（ADRF）における質問タイプの一つ。提出時に固定された入力に対して決定論的な検証者によって処理され、その結果は「計算された（computed）」サポート種別として記録されます。

## NoDecision
- ja: 裁定不能
- related: [Ruling, NotSustained, ADRF]
- auto_added: 2026-10-29
- auto_source_topic_id: 30121
- auto_source_url: https://ethereum-magicians.org/t/erc-8471-ai-dispute-resolution-framework-adrf/30121
- desc: |
  AI紛争解決フレームワーク（ADRF）における裁定結果の一つで、主張が「支持されなかった（NotSustained）」とは異なります。ポリシーによって、未決定の決定的な発見が申立人に不利になるか、裁定不能となるかが定められ、事前にコミットされた処分にルーティングされます。

## Event-only data
- ja: イベントのみのデータ
- related: [Indexer, View function]
- auto_added: 2026-10-29
- auto_source_topic_id: 30120
- auto_source_url: https://ethereum-magicians.org/t/contracts-cant-read-events-a-gap-that-keeps-coming-up-in-erc-drafts/30120
- desc: |
  コントラクトのロジックから直接アクセスできない、イベントログにのみ記録される重要な情報。このデータはオフチェーンのインデクサーによって状態再構築に利用されるが、オンチェーンの他のコントラクトからは読み取れないため、設計上の課題となる。

## Replay test
- ja: リプレイテスト
- related: [Event history vs. View consistency, Indexer]
- auto_added: 2026-10-29
- auto_source_topic_id: 30120
- auto_source_url: https://ethereum-magicians.org/t/contracts-cant-read-events-a-gap-that-keeps-coming-up-in-erc-drafts/30120
- desc: |
  コントラクトのイベントログを記録し、それらから状態を再構築した後、コントラクトのビュー関数が返す状態と比較するテスト。イベントとビューの一貫性を保証するためにERCドラフトで推奨される。

## Indexer
- ja: インデクサー
- related: [Event-only data, Event history vs. View consistency]
- auto_added: 2026-10-29
- auto_source_topic_id: 30120
- auto_source_url: https://ethereum-magicians.org/t/contracts-cant-read-events-a-gap-that-keeps-coming-up-in-erc-drafts/30120
- desc: |
  ブロックチェーンのイベントログを監視し、それらの情報に基づいてオフチェーンで状態を再構築するプログラムまたはサービス。コントラクトが直接イベントを読み取れないというEVMの制約があるため、イベントのみのデータを活用する上で重要な役割を果たす。

## Event history vs. View consistency
- ja: イベント履歴とビューの一貫性
- aliases: [Event-view consistency]
- related: [Event-only data, Replay test, Indexer]
- auto_added: 2026-10-29
- auto_source_topic_id: 30120
- auto_source_url: https://ethereum-magicians.org/t/contracts-cant-read-events-a-gap-that-keeps-coming-up-in-erc-drafts/30120
- desc: |
  コントラクトのビュー関数が返す現在のオンチェーン状態と、イベントログをリプレイして再構築されるオフチェーンの状態との間に矛盾がないことを保証する設計原則。この一貫性の欠如は、異なるコンシューマー間で状態の解釈に差異を生じさせる可能性がある。

## RESERVOIR Opcode
- ja: RESERVOIRオペコード
- aliases: [0x4d]
- related: [reservoir, state gas, execution gas, EIP-8037, EIP-8141]
- auto_added: 2026-10-29
- auto_source_topic_id: 30116
- auto_source_url: https://ethereum-magicians.org/t/eip-8455-reservoir-opcode/30116
- desc: |
  EIP-8455で導入される新しいEVMオペコード。EIP-8037のレザバーモデルトランザクションやEIP-8141のフレームトランザクションにおいて、GASオペコードでは報告されないステートガス（レザバーから支払われるガス）の残量をスタックにプッシュする。これにより、コントラクトは利用可能な全ガス予算を正確に把握できる。

## reservoir
- ja: レザバー（ステートガス貯蔵庫）
- aliases: [state gas reservoir]
- related: [RESERVOIR Opcode, state gas, EIP-8037]
- auto_added: 2026-10-29
- auto_source_topic_id: 30116
- auto_source_url: https://ethereum-magicians.org/t/eip-8455-reservoir-opcode/30116
- desc: |
  EIP-8037で導入された概念で、ステートガスを支払うための独立したガスプール。通常の実行ガスとは別に管理され、コントラクトが消費するストレージ関連のガス料金を賄う。

## reservoir-model transactions
- ja: レザバーモデルトランザクション
- related: [reservoir, state gas, EIP-8037]
- auto_added: 2026-10-29
- auto_source_topic_id: 30116
- auto_source_url: https://ethereum-magicians.org/t/eip-8455-reservoir-opcode/30116
- desc: |
  EIP-8037によって定義されるトランザクションタイプ。ガスを「実行ガス」と「ステートガス」に分割し、ステートガスをレザバーから支払うモデルを採用している。これにより、トランザクションのガス消費の計測方法に影響を与える。

## detector
- ja: 検出器（デテクター）
- related: [ERC-8470, ERC-8462, launchpad, agent, wallet guard, router]
- auto_added: 2026-10-29
- auto_source_topic_id: 30112
- auto_source_url: https://ethereum-magicians.org/t/erc-8470-launch-observations/30112
- desc: |
  トークンローンチに関する情報を監視し、その結果をオンチェーンレコードとして記録するエンティティ。任意のウォレットアドレスが検出器として機能でき、エージェントやウォレットガードなどがその情報を利用する。

## Pre-ERC
- ja: プレERC（提案段階のERC）
- related: [ERC, EIP]
- auto_added: 2026-10-29
- auto_source_topic_id: 30112
- auto_source_url: https://ethereum-magicians.org/t/erc-8470-launch-observations/30112
- desc: |
  Ethereum Improvement Proposal (EIP) の一種で、正式なERCとして承認される前の提案段階にあるものを指す。まだ最終化されていないが、標準化を目指して議論されている段階の提案。

## append-only
- ja: 追記専用
- related: [on-chain record, observation]
- auto_added: 2026-10-29
- auto_source_topic_id: 30112
- auto_source_url: https://ethereum-magicians.org/t/erc-8470-launch-observations/30112
- desc: |
  データが追加されるだけで、既存のデータが変更または削除されることがない特性。オンチェーンレコードにおいて、新しい観測結果が古いものを上書きしても、古いデータも引き続き読み取り可能であることを保証する。

## Stock Locates
- ja: 株式調達（ストック・ロケート）
- related: [tokenized stocks, short sale, lending venue]
- auto_added: 2026-10-30
- auto_source_topic_id: 30128
- auto_source_url: https://ethereum-magicians.org/t/erc-8472-stock-locates/30128
- desc: |
  空売りを行う前に、借り手が株式（またはトークン化された株式）を借りられるかどうか、どれくらいの量と金利で借りられるかを確認するプロセス。このERCでは、トークン化された株式の貸付市場におけるこの情報取得を標準化する。

## lending venue
- ja: 貸付プラットフォーム
- related: [DeFi, lending protocol]
- auto_added: 2026-10-30
- auto_source_topic_id: 30128
- auto_source_url: https://ethereum-magicians.org/t/erc-8472-stock-locates/30128
- desc: |
  ユーザーがトークンを借りたり貸したりできるDeFiプロトコルや市場を指す。このERCでは、特にトークン化された株式の貸付を提供するプラットフォームを対象としている。

## utilization
- ja: 利用率
- related: [borrow rate, lending protocol]
- auto_added: 2026-10-30
- auto_source_topic_id: 30128
- auto_source_url: https://ethereum-magicians.org/t/erc-8472-stock-locates/30128
- desc: |
  DeFiの貸付プロトコルにおいて、貸付プール内の利用可能な資産のうち、実際に借りられている資産の割合。金利モデルの重要な入力となり、利用率が高いほど借入金利が上昇する傾向がある。

## adaptive curve rate model
- ja: 適応曲線金利モデル
- related: [utilization, borrow rate, lending protocol]
- auto_added: 2026-10-30
- auto_source_topic_id: 30128
- auto_source_url: https://ethereum-magicians.org/t/erc-8472-stock-locates/30128
- desc: |
  DeFi貸付プロトコルで採用される金利モデルの一種。貸付プールの利用率に応じて借入金利を動的に調整し、市場の需給に合わせて金利を最適化する。

## Scoped Capability Token
- ja: スコープ付きケイパビリティトークン
- related: [Capability, Secure Transaction Verification and Authorization]
- auto_added: 2026-10-30
- auto_source_topic_id: 30124
- auto_source_url: https://ethereum-magicians.org/t/scoped-capability-tokens-for-stva/30124
- desc: |
  特定の目的、期間、権限範囲に限定されたケイパビリティを表すトークン。トランザクションの検証と承認において、最小権限の原則を強制するために使用される。

## UserOperation
- ja: ユーザーオペレーション
- aliases: [UserOp]
- related: [Account Abstraction, EIP-4337]
- auto_added: 2026-10-30
- auto_source_topic_id: 30124
- auto_source_url: https://ethereum-magicians.org/t/scoped-capability-tokens-for-stva/30124
- desc: |
  EIP-4337で定義される、ユーザーがスマートコントラクトウォレットを通じて実行したい操作を記述した構造体。EOAではなくスマートコントラクトによって処理される。

## Simulation Binding
- ja: シミュレーションバインディング
- related: [Scoped Capability Token, Independent Simulation Result]
- auto_added: 2026-10-30
- auto_source_topic_id: 30124
- auto_source_url: https://ethereum-magicians.org/t/scoped-capability-tokens-for-stva/30124
- desc: |
  ケイパビリティトークンが特定のトランザクションシミュレーション結果に紐付けられるメカニズム。これにより、ケイパビリティの消費が意図した動作と一致することを保証する。

## Intent Hash
- ja: インテントハッシュ
- related: [Scoped Capability Token, Intent Layer]
- auto_added: 2026-10-30
- auto_source_topic_id: 30124
- auto_source_url: https://ethereum-magicians.org/t/scoped-capability-tokens-for-stva/30124
- desc: |
  ユーザーの意図を表現するデータのハッシュ値。ケイパビリティトークンがこのハッシュにバインドされることで、特定の意図の実行を許可する。

## Post-quantum signatureless authorization
- ja: ポスト量子署名不要認証 (Post-quantum Signatureless Authorization)
- related: [Post-quantum cryptography, Zero-knowledge proof]
- auto_added: 2026-10-31
- auto_source_topic_id: 26196
- auto_source_url: https://ethresear.ch/t/post-quantum-signatureless-authorization-with-recursive-verification/26196
- desc: |
  Shorの量子アルゴリズムによって脅かされる既存のデジタル署名に代わり、再利用可能な秘密へのコミットメントと、要求されたアクションに紐付けられたゼロ知識証明の知識によって認証を行うメカニズム。量子耐性を持つ認証方式として提案されています。

## Recursive verification
- ja: 再帰的検証 (Recursive Verification)
- related: [Recursive proof, ZK-rollup]
- auto_added: 2026-10-31
- auto_source_topic_id: 26196
- auto_source_url: https://ethresear.ch/t/post-quantum-signatureless-authorization-with-recursive-verification/26196
- desc: |
  既存の証明システム内で別の証明の検証を行うプロセス。本稿では、特定の意図と権限に対するカプセル検証が、公開実行状態から独立して行われることを指し、ブロックプロバーが同じ認証カプセルを保持したまま実行証人を更新できることを可能にします。

## Binary-field arithmetic
- ja: 二元体演算 (Binary-field Arithmetic)
- aliases: [GF(2^n) arithmetic]
- related: [Finite field, Zero-knowledge proof]
- auto_added: 2026-10-31
- auto_source_topic_id: 26196
- auto_source_url: https://ethresear.ch/t/post-quantum-signatureless-authorization-with-recursive-verification/26196
- desc: |
  2のべき乗個の要素を持つ有限体（二元体）上で行われる算術演算。特に、効率的なゼロ知識証明システムにおいて、その構成要素（回路や証明）の計算基盤として利用され、本稿の認証システムでも採用されています。

## Authority circuit
- ja: 認証回路 (Authority Circuit)
- related: [Zero-knowledge proof, Cryptographic circuit]
- auto_added: 2026-10-31
- auto_source_topic_id: 26196
- auto_source_url: https://ethresear.ch/t/post-quantum-signatureless-authorization-with-recursive-verification/26196
- desc: |
  提案されたポスト量子署名不要認証システムにおいて、秘密とコミットメントの関係を定義する特定の暗号回路。この回路は、認証の根幹となるロジックを実装し、秘密の知識を証明するために使用されます。

## Verifier tile
- ja: 検証タイル (Verifier Tile)
- related: [Proof system, Zero-knowledge proof]
- auto_added: 2026-10-31
- auto_source_topic_id: 26196
- auto_source_url: https://ethresear.ch/t/post-quantum-signatureless-authorization-with-recursive-verification/26196
- desc: |
  再帰的証明システムにおけるモジュール化された検証コンポーネント。本稿では、特定の認証システムにおいて、その検証ロジックを実装し、インクリメンタルな行数（計算コスト）として測定される、証明システムのアーキテクチャ要素です。

## agentWallet
- ja: エージェントウォレット (agentWallet)
- related: [ERC-8004, payee delegation]
- auto_added: 2026-10-31
- auto_source_topic_id: 30137
- auto_source_url: https://ethereum-magicians.org/t/erc-8478-x402-payee-verification-for-erc-8004-agents/30137
- desc: |
  ERC-8004エージェントの登録ファイルに記載され、そのエージェントの管理下にあることが署名によって証明された唯一のアドレス。x402支払いにおいて、支払いの受取人（payTo）がこのウォレットと一致するか、またはこのウォレットによって委任されているかどうかが検証される。

## payee delegation
- ja: 受取人委任 (payee delegation)
- related: [agentWallet, EIP-712, payTo]
- auto_added: 2026-10-31
- auto_source_topic_id: 30137
- auto_source_url: https://ethereum-magicians.org/t/erc-8478-x402-payee-verification-for-erc-8004-agents/30137
- desc: |
  ERC-8004エージェントのagentWalletが、特定のpayToアドレス、ネットワーク、アセット、およびオリジンに対して署名するEIP-712ベースのオフチェーン委任。これにより、agentWalletと異なるアドレスが正当な受取人として承認される。有効期限が設定されており、agentWalletのローテーションによって失効する。

## payTo
- ja: 支払い先 (payTo)
- related: [x402, agentWallet, payee delegation]
- auto_added: 2026-10-31
- auto_source_topic_id: 30137
- auto_source_url: https://ethereum-magicians.org/t/erc-8478-x402-payee-verification-for-erc-8004-agents/30137
- desc: |
  x402支払い要求において、資金が送られるべき受取人のアドレス。ERC-8004エージェントの文脈では、このアドレスがagentWalletと一致するか、またはagentWalletによってpayee delegationが発行されているかどうかが検証される。

## extra.erc8004
- ja: extra.erc8004 (支払い要求のメタデータフィールド)
- related: [x402, ERC-8004]
- auto_added: 2026-10-31
- auto_source_topic_id: 30137
- auto_source_url: https://ethereum-magicians.org/t/erc-8478-x402-payee-verification-for-erc-8004-agents/30137
- desc: |
  x402支払い要求のメタデータに含まれるフィールドで、売り手のエージェントのID（IDレジストリとagentId）を記述する。支払い要求の検証プロセスにおいて、支払い先が正しいエージェントに紐付けられているかを確認するために利用される。

## Permanent EOA Delegation Opt-Out
- ja: EOA委任の永続的オプトアウト
- related: [EIP-7702, EOA, non-executable account-code marker]
- auto_added: 2026-10-31
- auto_source_topic_id: 30134
- auto_source_url: https://ethereum-magicians.org/t/eip-8476-permanent-eoa-delegation-opt-out/30134
- desc: |
  EIP-7702で導入されたEOAの委任実行機能を永続的に無効化するメカニズム。特定のトランザクション形式を用いて、アカウントコードに実行不可能なマーカーを設置することで実現される。

## non-executable account-code marker
- ja: 実行不可能なアカウントコードマーカー
- related: [EOA, EIP-7702, set-code transaction]
- auto_added: 2026-10-31
- auto_source_topic_id: 30134
- auto_source_url: https://ethereum-magicians.org/t/eip-8476-permanent-eoa-delegation-opt-out/30134
- desc: |
  EIP-8476で導入される、EOAの委任実行機能を永続的に無効化するためにアカウントコードに設置される特定のバイトコード（例: 0xef0200）。このマーカーが存在するアカウントは、EIP-7702の委任対象から除外される。

## set-code transaction
- ja: コード設定トランザクション
- related: [EOA, account code]
- auto_added: 2026-10-31
- auto_source_topic_id: 30134
- auto_source_url: https://ethereum-magicians.org/t/eip-8476-permanent-eoa-delegation-opt-out/30134
- desc: |
  アカウントのコードを変更するために使用されるトランザクションの一種。EIP-8476では、以前は無効だった特定の形式のコード設定トランザクションが、EOAの委任オプトアウトのために再定義される。

## EIP-3607
- ja: EIP-3607
- related: [EOA, account code]
- auto_added: 2026-10-31
- auto_source_topic_id: 30134
- auto_source_url: https://ethereum-magicians.org/t/eip-8476-permanent-eoa-delegation-opt-out/30134
- desc: |
  アカウントコードが空であるEOAがトランザクションを発信できるという例外を定義するEthereum Improvement Proposal。EIP-8476では、このEIPの例外が拡張され、特定の実行不可能なマーカーを持つアカウントも通常のトランザクションを発信できるようにする。

## EXTCODESIZE
- ja: EXTCODESIZE (EVMオペコード)
- related: [EVM, EXTCODECOPY, EXTCODEHASH]
- auto_added: 2026-10-31
- auto_source_topic_id: 30134
- auto_source_url: https://ethereum-magicians.org/t/eip-8476-permanent-eoa-delegation-opt-out/30134
- desc: |
  EVMのオペコードの一つで、指定されたアドレスのコントラクトコードのサイズを取得する。EIP-8476では、オプトアウトマーカーが設定されたアカウントに対してこのオペコードを実行すると、生のマーカーコードのサイズが返される。

## Independent Simulation Result
- ja: 独立シミュレーション結果
- related: [SimulationResult, VerificationPayload]
- auto_added: 2026-10-31
- auto_source_topic_id: 30129
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-independent-simulation-result-for-stva/30129
- desc: |
  任意の独立した検証者（ウォレット、ハードウェアデバイスなど）が、同じ入力と状態スナップショットから再現可能かつ機械的に検証可能な形で生成できる、標準化されたシミュレーション結果の構造。これにより、シミュレーションが信頼されたフロントエンドサービスから再現可能な成果物へと変わる。

## VerificationPayload
- ja: 検証ペイロード
- related: [Independent Simulation Result, SimulationResult]
- auto_added: 2026-10-31
- auto_source_topic_id: 30129
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-independent-simulation-result-for-stva/30129
- desc: |
  シミュレーションの入力として使用される、トランザクションの完全なプリイメージ、ブロック/状態ルート、関連する状態のMerkleプルーフなどを含むデータ構造。シミュレーション結果の再現性と検証可能性を保証するために不可欠な情報を提供する。

## SimulationResult
- ja: シミュレーション結果
- related: [Independent Simulation Result, VerificationPayload, stateDiff]
- auto_added: 2026-10-31
- auto_source_topic_id: 30129
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-independent-simulation-result-for-stva/30129
- desc: |
  シミュレーションによって生成される標準化された出力フォーマット。成功/失敗、使用ガス量、returnData、ログ、stateDiff、残高変更、トークン転送、セマンティック効果、スナップショットIDなどが含まれる。この構造は、シミュレーションの正規化された出力を提供する。

## UI/calldata mismatch attack
- ja: UI/calldata不一致攻撃
- related: [calldata, phishing]
- auto_added: 2026-10-31
- auto_source_topic_id: 30129
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-independent-simulation-result-for-stva/30129
- desc: |
  ユーザーインターフェースに表示される情報と、実際にトランザクションのcalldataに含まれる情報との間に不一致を意図的に作り出すことで、ユーザーを欺く攻撃手法。独立シミュレーション結果の導入により、この種の攻撃が軽減されることが期待される。

## stateDiff
- ja: 状態差分
- related: [SimulationResult, state snapshot]
- auto_added: 2026-10-31
- auto_source_topic_id: 30129
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-independent-simulation-result-for-stva/30129
- desc: |
  トランザクションの実行前後におけるブロックチェーンの状態変化を記録したもの。アカウントの残高、ストレージ、コントラクトコードなどの変更が含まれる。シミュレーション結果の重要な構成要素であり、状態の変更を詳細に把握するために用いられる。

## maker state
- ja: メーカー状態
- aliases: [quote state]
- related: [PropAMM, fill]
- auto_added: 2026-11-01
- auto_source_topic_id: 26201
- auto_source_url: https://ethresear.ch/t/propamm-fills-on-ethereum-mainnet-and-propamm-support-for-tembri-toolbox-same-block-quotes-a-small-spread-and-flow-taken-from-lagging-amms/26201
- desc: |
  PropAMMにおいて、単一のマーケットメーカーがオンチェーンにプッシュする価格クォート情報。テイカーはこの状態を参照して取引を約定する。

## fill
- ja: 約定
- related: [PropAMM, taker, maker state]
- auto_added: 2026-11-01
- auto_source_topic_id: 26201
- auto_source_url: https://ethresear.ch/t/propamm-fills-on-ethereum-mainnet-and-propamm-support-for-tembri-toolbox-same-block-quotes-a-small-spread-and-flow-taken-from-lagging-amms/26201
- desc: |
  PropAMMにおいて、テイカーがメーカーの状態に基づいて取引を実行し、完了させること。取引の執行を指す。

## PrioUpdateRegistry
- ja: PrioUpdateRegistry
- related: [PropAMM, maker state, same-block pairing]
- auto_added: 2026-11-01
- auto_source_topic_id: 26201
- auto_source_url: https://ethresear.ch/t/propamm-fills-on-ethereum-mainnet-and-propamm-support-for-tembri-toolbox-same-block-quotes-a-small-spread-and-flow-taken-from-lagging-amms/26201
- desc: |
  PropAMMにおいて、マーケットメーカーの状態（価格クォート）を管理し、タイムスタンプ付きで保存するレジストリ契約。テイカーは指定されたタイムスタンプ範囲内の状態を読み取る。

## markout
- ja: マークアウト
- related: [adverse selection, fill]
- auto_added: 2026-11-01
- auto_source_topic_id: 26201
- auto_source_url: https://ethresear.ch/t/propamm-fills-on-ethereum-mainnet-and-propamm-support-for-tembri-toolbox-same-block-quotes-a-small-spread-and-flow-taken-from-lagging-amms/26201
- desc: |
  テイカーの取引約定後の損益を評価する指標。約定価格と一定時間後の市場価格の差を基準に計算され、取引執行の質やアドバースセレクションの有無を測るために用いられる。

## hardware offline verifier
- ja: ハードウェアオフライン検証者
- related: [Independent Simulation Result, VerificationPayload]
- auto_added: 2026-11-01
- auto_source_topic_id: 26198
- auto_source_url: https://ethresear.ch/t/erc-draft-independent-simulation-result-for-stva/26198
- desc: |
  トランザクションシミュレーションの結果を再検証するために、オフラインで動作するハードウェアデバイス。セキュリティを強化し、信頼されたフロントエンドサービスへの依存を減らす。

## SafeTx
- ja: SafeTx（Safeトランザクション）
- related: [UserOperation, Account Abstraction]
- auto_added: 2026-11-01
- auto_source_topic_id: 26198
- auto_source_url: https://ethresear.ch/t/erc-draft-independent-simulation-result-for-stva/26198
- desc: |
  Gnosis Safe（現Safe）ウォレットで使用される特定のトランザクション形式。複数の操作をバッチ処理し、スマートコントラクトウォレットのセキュリティと柔軟性を高める。

## semanticEffects
- ja: セマンティックエフェクト
- related: [SimulationResult, ERC-7730 descriptors]
- auto_added: 2026-11-01
- auto_source_topic_id: 26198
- auto_source_url: https://ethresear.ch/t/erc-draft-independent-simulation-result-for-stva/26198
- desc: |
  トランザクションシミュレーションの出力に含まれる、オプションの派生サマリー。ERC-7730スタイルの記述子を通じて再計算され、トランザクションの意図や高レベルな影響をユーザーに伝える。

## Agent Pre-Sign Risk Report
- ja: エージェント事前署名リスクレポート
- related: [Prepared Transaction Envelope, x402 Payee Verification, Launch Observations registry]
- auto_added: 2026-11-01
- auto_source_topic_id: 30145
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-agent-pre-sign-risk-report/30145
- desc: |
  AIエージェントがトランザクションに署名する前に、潜在的なリスクを評価し報告するためのフレームワーク。不正な承認、誤った送金先、偽のトークン購入などのリスクを特定する。

## risk slot
- ja: リスクスロット
- related: [Prepared Transaction Envelope]
- auto_added: 2026-11-01
- auto_source_topic_id: 30145
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-agent-pre-sign-risk-report/30145
- desc: |
  Prepared Transaction Envelope (ERC-8265) の一部として提案されている、トランザクションの潜在的なリスク情報を格納するためのフィールド。アクション（ALLOW/WARN/BLOCK）、スコア、警告、スキャナーの評価などを含む。

## risk source
- ja: リスクソース
- related: [Agent Pre-Sign Risk Report, Launch Observations registry, x402 Payee Verification]
- auto_added: 2026-11-01
- auto_source_topic_id: 30145
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-agent-pre-sign-risk-report/30145
- desc: |
  トランザクションの潜在的なリスクを評価し、リスクレポートを生成するエンティティまたはメカニズム。例えば、Launch Observations registry や x402 Payee Verification などがリスクソースとなりうる。

## Launch Observations registry
- ja: ローンチ観測レジストリ
- related: [Launch Observations, ERC-8470, risk source]
- auto_added: 2026-11-01
- auto_source_topic_id: 30145
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-agent-pre-sign-risk-report/30145
- desc: |
  ERC-8470 に基づく、トークンのローンチに関する事実（例えば、発行者のリストされたトークンのコピーであるかなど）を記録するオンチェーンレジストリ。リスクソースの一つとして利用される。

## pre-sign check
- ja: 事前署名チェック
- related: [Agent Pre-Sign Risk Report]
- auto_added: 2026-11-01
- auto_source_topic_id: 30145
- auto_source_url: https://ethereum-magicians.org/t/pre-erc-agent-pre-sign-risk-report/30145
- desc: |
  AIエージェントやウォレットがトランザクションに署名する前に、そのトランザクションの安全性を評価するプロセス。潜在的なリスクを特定し、ユーザーに警告またはブロックする。

## Sovereign Multi-Issuer Cross-Chain Transfer
- ja: ソブリン型マルチイシュアー・クロスチェーン転送
- related: [multi-issuer model, burn-and-mint standard, cross-chain transfer]
- auto_added: 2026-11-01
- auto_source_topic_id: 30144
- auto_source_url: https://ethereum-magicians.org/t/add-erc-sovereign-multi-issuer-cross-chain-transfer/30144
- desc: |
  複数の発行者がそれぞれ独自の検証者セットを持つことで、単一のブリッジの脆弱性からトークンを保護しつつ、異なるEVMチェーン間でERC-20トークンをバーン＆ミント方式で転送するための標準規格。

## multi-issuer model
- ja: マルチイシュアーモデル
- related: [Sovereign Multi-Issuer Cross-Chain Transfer, verifier set]
- auto_added: 2026-11-01
- auto_source_topic_id: 30144
- auto_source_url: https://ethereum-magicians.org/t/add-erc-sovereign-multi-issuer-cross-chain-transfer/30144
- desc: |
  単一のデプロイメント内で複数の発行者がそれぞれ独自の検証者セット（キー、閾値、ローテーションポリシー）を持つことを可能にするモデル。これにより、ある発行者のキーが侵害されても他の発行者のトークンが不正にミントされるリスクを分離する。

## transport contract
- ja: トランスポートコントラクト
- related: [transfer contract, execution contract, cross-chain transfer]
- auto_added: 2026-11-01
- auto_source_topic_id: 30144
- auto_source_url: https://ethereum-magicians.org/t/add-erc-sovereign-multi-issuer-cross-chain-transfer/30144
- desc: |
  クロスチェーン転送プロトコルにおいて、固定サイズのメッセージを運び、EIP-712署名を検証する役割を担うコントラクト。デプロイメントドメイン、チェーン、リレー、検証者セットのバージョンと設定にスコープされた署名を検証する。

## transfer contract
- ja: トランスファーコントラクト
- related: [transport contract, execution contract, cross-chain transfer]
- auto_added: 2026-11-01
- auto_source_topic_id: 30144
- auto_source_url: https://ethereum-magicians.org/t/add-erc-sovereign-multi-issuer-cross-chain-transfer/30144
- desc: |
  クロスチェーン転送プロトコルにおいて、転送のライフサイクルとトークンごとのマッピングを管理するコントラクト。転送プロセスの中核的なロジックを担う。

## execution contract
- ja: 実行コントラクト
- related: [transport contract, transfer contract, cross-chain transfer]
- auto_added: 2026-11-01
- auto_source_topic_id: 30144
- auto_source_url: https://ethereum-magicians.org/t/add-erc-sovereign-multi-issuer-cross-chain-transfer/30144
- desc: |
  クロスチェーン転送プロトコルにおいて、トークンのミントまたはバーンのみを許可される唯一のアドレスであるコントラクト。これにより、トークンの供給量を厳密に制御し、不正な発行を防ぐ。

## Transition System
- ja: トランジションシステム
- related: [Governed State, Authority Root, Lifecycle Rules, Preconditions and Invariants]
- auto_added: 2026-11-01
- auto_source_topic_id: 30141
- auto_source_url: https://ethereum-magicians.org/t/arcos-ownership-module-governed-state-authority-root-architecture-and-developer-feedback/30141
- desc: |
  デジタル資産の所有権モジュールにおいて、有効な状態から別の状態への変更を管理するシステム。提案されたアクションが、承認チェック、ライフサイクル制限、事前条件、不変条件を満たしているか検証した上で状態変更をコミットします。

## Lifecycle Rules
- ja: ライフサイクルルール
- related: [Transition System, Governed State]
- auto_added: 2026-11-01
- auto_source_topic_id: 30141
- auto_source_url: https://ethereum-magicians.org/t/arcos-ownership-module-governed-state-authority-root-architecture-and-developer-feedback/30141
- desc: |
  デジタル資産の存在の異なる段階で許可されるアクションを決定する一連の規則。例えば、資産が「Minted」「Active」「Suspended」「Ended」といった段階に応じて、特定の操作を許可または制限します。

## Independent Authority
- ja: 独立権限
- related: [Authority Root, Derived Authority, Computed Authority]
- auto_added: 2026-11-01
- auto_source_topic_id: 30141
- auto_source_url: https://ethereum-magicians.org/t/arcos-ownership-module-governed-state-authority-root-architecture-and-developer-feedback/30141
- desc: |
  デジタル資産の所有権モジュールにおいて、自身のドメイン内で確立される権限の一種。例えば、単独の所有者が所有権の移行を承認できる場合など、他の関係性から派生しない直接的な権限を指します。

## Derived Authority
- ja: 派生権限
- related: [Authority Root, Independent Authority, Computed Authority, Delegation]
- auto_added: 2026-11-01
- auto_source_topic_id: 30141
- auto_source_url: https://ethereum-magicians.org/t/arcos-ownership-module-governed-state-authority-root-architecture-and-developer-feedback/30141
- desc: |
  デジタル資産の所有権モジュールにおいて、統治された状態内で確立された関係性（例：委任）から派生する権限の一種。委任されたアクションの範囲、条件、期間によって制約され、委任者が付与できる権限を超えることはありません。

## Computed Authority
- ja: 算出権限
- related: [Authority Root, Independent Authority, Derived Authority]
- auto_added: 2026-11-01
- auto_source_topic_id: 30141
- auto_source_url: https://ethereum-magicians.org/t/arcos-ownership-module-governed-state-authority-root-architecture-and-developer-feedback/30141
- desc: |
  デジタル資産の所有権モジュールにおいて、複数のドメイン（所有権、有効な合意、ライセンス、使用権、時間条件、制限など）にわたる関連状態を考慮して、必要に応じて評価される権限の一種。単一の保存された値ではなく、現在の状態から動的に導出されます。

## authority drift
- ja: 権限ドリフト
- related: [Account Authority Lifecycle, least-privilege management, Scoped Capabilities]
- auto_added: 2026-11-01
- auto_source_topic_id: 30138
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-account-authority-lifecycle-for-stva/30138
- desc: |
  アカウントに対する権限が、意図された目的や期間を超えて残存し、古くなった所有者、モジュール、またはキーがセキュリティリスクとなる状態を指します。このERCは、権限のライフサイクル管理を通じて、この問題を防止することを目的としています。

## Review cadence
- ja: レビュー周期
- related: [Account Authority Lifecycle, authority drift]
- auto_added: 2026-11-01
- auto_source_topic_id: 30138
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-account-authority-lifecycle-for-stva/30138
- desc: |
  アカウントの権限設定が定期的に見直される頻度を指します。このERCでは、権限の継続的な最小権限管理を保証し、古い権限を特定するために、`lastAuthorityReview`タイムスタンプの公開を推奨しています。

## AuthorityState
- ja: 権限状態
- related: [Account Authority Lifecycle, transitionAuthority]
- auto_added: 2026-11-01
- auto_source_topic_id: 30138
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-account-authority-lifecycle-for-stva/30138
- desc: |
  アカウントの権限のライフサイクルにおける現在の状態を定義する列挙型です。`Uninitialized`、`Active`、`Attenuated`、`Suspended`、`Revoked`、`Recovered`などの状態が含まれます。

## transitionAuthority
- ja: 権限移行（関数）
- related: [AuthorityState, Scoped Capabilities, Independent Simulation Result]
- auto_added: 2026-11-01
- auto_source_topic_id: 30138
- auto_source_url: https://ethereum-magicians.org/t/erc-draft-account-authority-lifecycle-for-stva/30138
- desc: |
  アカウントの権限状態を変更するための高権限関数です。提案された変更と一致する独立したシミュレーション結果と、その変更を明示的に承認するスコープ付き機能（またはマルチパーティセレモニー）を必要とします。

## Statement Authenticator
- ja: ステートメント認証器
- related: [Account Abstraction, EIP-8130, EIP-8430, Post-Quantum Signatures]
- auto_added: 2026-11-02
- auto_source_topic_id: 26208
- auto_source_url: https://ethresear.ch/t/its-time-to-scale-the-trust-eip-8288-on-op-stack/26208
- desc: |
  EIP-8130/EIP-8430のAAトランザクションにおいて、署名をトランザクション外に保持し、プログラムの検証キーとステートメントに依存して認証を行う新しいタイプのアカウンタ。これにより、量子耐性署名のような大きな認証データをL1に含める必要がなくなる。

## Dependency Gate
- ja: 依存関係ゲート
- related: [Optimistic Rollup, Aggregate Proof, Derivation]
- auto_added: 2026-11-02
- auto_source_topic_id: 26208
- auto_source_url: https://ethresear.ch/t/its-time-to-scale-the-trust-eip-8288-on-op-stack/26208
- desc: |
  OP Stackの派生プロセスに追加されたステージ。依存関係を持つバッチを保持し、L1データから対応する集約証明（aggregate proof）が見つかるまで待機する。これにより、集約証明がトランザクション実行後にL1に到着するオプティミスティックロールアップの課題を解決する。

## Class Key
- ja: クラスキー
- related: [leanVM, Aggregate Proof, zkVM]
- auto_added: 2026-11-02
- auto_source_topic_id: 26208
- auto_source_url: https://ethresear.ch/t/its-time-to-scale-the-trust-eip-8288-on-op-stack/26208
- desc: |
  leanVMにおいて、任意のプログラムの証明を集約するために使用されるプロトコル定数。特定のプログラムではなく、サイズ制限によって固定された回路セットのダイジェストとして機能し、異なるプログラムの証明を単一の集約証明に含めることを可能にする。

## Seal
- ja: シール（証明）
- related: [leanVM, Aggregate Proof, ZK Proof]
- auto_added: 2026-11-02
- auto_source_topic_id: 26208
- auto_source_url: https://ethresear.ch/t/its-time-to-scale-the-trust-eip-8288-on-op-stack/26208
- desc: |
  leanVMの証明ツリーのルートに付加される最終的な証明。集約証明全体の検証コストを大幅に削減し、数ミリ秒で検証を完了させる。クラスキーと組み合わせて、集約証明の効率的な検証を可能にする。

## Statement
- ja: ステートメント（EIP-8288文脈）
- related: [EIP-8288, Aggregate Proof, Verification Key]
- auto_added: 2026-11-02
- auto_source_topic_id: 26208
- auto_source_url: https://ethresear.ch/t/its-time-to-scale-the-trust-eip-8288-on-op-stack/26208
- desc: |
  EIP-8288において、プログラムの検証キーのハッシュと、そのプログラムが公開した出力のダイジェストを組み合わせたもの。これは、特定のプログラムが特定の出力を生成したことを証明するデータ構造であり、集約証明の基本的な構成要素となる。

## Asset-level spending limits
- ja: アセットレベルの利用制限（資産レベルの利用制限）
- aliases: [asset-side rate limiting]
- related: [Account-level policy, declareCompromised(), Savior, Allowance bypass]
- auto_added: 2026-11-02
- auto_source_topic_id: 26205
- auto_source_url: https://ethresear.ch/t/asset-level-spending-limits-and-recovery-should-rate-limiting-live-in-the-asset-rather-than-the-account/26205
- desc: |
  トークンコントラクトやネイティブプロトコル自体で、アカウントではなく資産レベルで利用制限を強制するメカニズム。アカウントレベルのポリシーが持つ、アローワンスやデリゲーションの置き換えによる回避の問題を解決することを目指す。

## declareCompromised()
- ja: declareCompromised()（アカウント侵害宣言機能）
- related: [Savior, Asset-level spending limits]
- auto_added: 2026-11-02
- auto_source_topic_id: 26205
- auto_source_url: https://ethresear.ch/t/asset-level-spending-limits-and-recovery-should-rate-limiting-live-in-the-asset-rather-than-the-account/26205
- desc: |
  侵害されたアカウントからの通常の資金流出を即座にブロックし、元に戻せない状態にするために提案された機能。これにより、攻撃者によるさらなる資金移動を防ぐ。

## Savior
- ja: セイバー（救済アドレス）
- aliases: [CompromisedSavior]
- related: [declareCompromised(), Recovery address]
- auto_added: 2026-11-02
- auto_source_topic_id: 26205
- auto_source_url: https://ethresear.ch/t/asset-level-spending-limits-and-recovery-should-rate-limiting-live-in-the-asset-rather-than-the-account/26205
- desc: |
  アカウントが侵害状態を宣言した際にのみ権限を得る、事前に登録されたリカバリーアドレス。侵害されたアカウントから残りの資金を安全な場所へ移動させる役割を果たす。

## Allowance bypass
- ja: アローワンス回避
- related: [Asset-level spending limits, transferFrom, Account-level policy]
- auto_added: 2026-11-02
- auto_source_topic_id: 26205
- auto_source_url: https://ethresear.ch/t/asset-level-spending-limits-and-recovery-should-rate-limiting-live-in-the-asset-rather-than-the-account/26205
- desc: |
  ERC-20の`transferFrom`承認（アローワンス）が既存のアカウントレベルの利用ポリシーを迂回し、ウォレットの検証ロジックを再実行せずにトークンを移動できてしまう脆弱性。

## Storage-touching limit check
- ja: ストレージ参照型利用制限チェック
- related: [Mempool admission, Scalable mempool validation]
- auto_added: 2026-11-02
- auto_source_topic_id: 26205
- auto_source_url: https://ethresear.ch/t/asset-level-spending-limits-and-recovery-should-rate-limiting-live-in-the-asset-rather-than-the-account/26205
- desc: |
  ストレージにアクセスして利用制限を検証するチェック機構。Mempoolのボトルネックとなる可能性があり、スケーラブルなMempool検証との互換性が課題となる。

## Asset-state layer
- ja: アセット状態レイヤー
- related: [RWA, Authoritative register, Verifiable projection]
- auto_added: 2026-11-02
- auto_source_topic_id: 30170
- auto_source_url: https://ethereum-magicians.org/t/erc-8415-and-the-binance-heist-what-can-be-frozen-and-why-rwas-need-an-asset-state-layer/30170
- desc: |
  トークン化された資産、特にRWA（Real World Asset）の基盤となる状態を管理するための概念的なレイヤー。オンチェーンのトークン移動とは独立して、資産の法的権利や物理的状態を記録する外部レジスタの情報を、スマートコントラクトが読み取れるようにする役割を果たす。

## Authoritative register
- ja: 権威あるレジスタ
- related: [RWA, Asset-state layer, Verifiable projection]
- auto_added: 2026-11-02
- auto_source_topic_id: 30170
- auto_source_url: https://ethereum-magicians.org/t/erc-8415-and-the-binance-heist-what-can-be-frozen-and-why-rwas-need-an-asset-state-layer/30170
- desc: |
  トークン化された資産の基礎となる権利を管理する、外部の公式な記録システム。例えば、倉庫の在庫台帳や証券登録簿などがこれに該当する。ERC-8415では、このレジスタがトークンの実際の保有者を最終的に確認する情報源となる。

## Verifiable projection
- ja: 検証可能なプロジェクション
- related: [ERC-8415, Authoritative register, Asset-state layer]
- auto_added: 2026-11-02
- auto_source_topic_id: 30170
- auto_source_url: https://ethereum-magicians.org/t/erc-8415-and-the-binance-heist-what-can-be-frozen-and-why-rwas-need-an-asset-state-layer/30170
- desc: |
  外部の権威あるレジスタの履歴を、オンチェーンで検証可能な形で公開するメカニズム。ERC-8415の核となる概念であり、トークンコントラクトが外部レジスタの情報を参照し、その状態の安定性や履歴上の最終性を確認できるようにする。

## Registration gap
- ja: 登録ギャップ
- aliases: [outstanding registration gap]
- related: [ERC-8415, Authoritative register, Historical finality]
- auto_added: 2026-11-02
- auto_source_topic_id: 30170
- auto_source_url: https://ethereum-magicians.org/t/erc-8415-and-the-binance-heist-what-can-be-frozen-and-why-rwas-need-an-asset-state-layer/30170
- desc: |
  オンチェーンでのトークン転送が完了したにもかかわらず、外部の権威あるレジスタでのその転送の登録がまだ完了していない期間や状態。ERC-8415は、この未解決の登録状態を`openGapOf(tokenId)`インターフェースを通じて明示的に示す。

## Post-Quantum PeerDAS
- ja: 耐量子PeerDAS (Post-Quantum PeerDAS)
- related: [PeerDAS, Post-Quantum, LeanDA STARK, Merkle commitments]
- auto_added: 2026-11-02
- auto_source_topic_id: 30167
- auto_source_url: https://ethereum-magicians.org/t/eip-8479-post-quantum-peerdas-and-variable-size-blobs/30167
- desc: |
  量子コンピュータの攻撃に耐性を持つように設計されたPeerDASのデータ可用性構築です。KZGコミットメントをKeccak-256 MerkleコミットメントとLeanDA STARKに置き換えることで実現されます。

## Variable-Size Blobs
- ja: 可変サイズブロブ (Variable-Size Blobs)
- related: [Blob, Rollup]
- auto_added: 2026-11-02
- auto_source_topic_id: 30167
- auto_source_url: https://ethereum-magicians.org/t/eip-8479-post-quantum-peerdas-and-variable-size-blobs/30167
- desc: |
  ロールアップが固定サイズのブロブにパディングすることなく、必要な容量に応じて2 KiBから512 KiBの範囲で可変長のブロブを公開・利用できるようにする機能です。これにより、効率的なデータ公開とコスト削減が可能になります。

## LeanDA STARK
- ja: LeanDA STARK
- related: [STARK, Reed–Solomon codes, Merkle commitments, Post-Quantum PeerDAS]
- auto_added: 2026-11-02
- auto_source_topic_id: 30167
- auto_source_url: https://ethereum-magicians.org/t/eip-8479-post-quantum-peerdas-and-variable-size-blobs/30167
- desc: |
  Reed–Solomon符号化関係とMerkleコミットメントの正しい導出を証明するために使用される特定のSTARK証明システムです。Post-Quantum PeerDASの主要な構成要素の一つです。

## Merkle commitments
- ja: Merkleコミットメント (Merkle commitments)
- related: [KZG commitment, Merkle proof, Keccak-256]
- auto_added: 2026-11-02
- auto_source_topic_id: 30167
- auto_source_url: https://ethereum-magicians.org/t/eip-8479-post-quantum-peerdas-and-variable-size-blobs/30167
- desc: |
  データの可用性を保証するために使用されるハッシュベースのコミットメントスキームです。本EIPでは、KZGブロブコミットメントの代わりにKeccak-256ハッシュとMerkleツリーを用いてデータのコミットメントを行います。

## Autonomous Self-Refunding Merchant Settlement
- ja: 自律型自己返金マーチャント決済（ERC-8482）
- aliases: [ERC-8482]
- related: [Sovereign Checkout, Self-Refunding Smart Contract Checkout]
- auto_added: 2026-11-02
- auto_source_topic_id: 30162
- auto_source_url: https://ethereum-magicians.org/t/erc-8482-autonomous-self-refunding-merchant-settlement/30162
- desc: |
  中央集権的な仲介者を介さずに、支払いの不足が発生した場合に自動的に返金される仕組みを持つ、非カストディアルなマーチャント決済インターフェースおよびエスクローアーキテクチャです。ERC-8482として提案されています。

## Sovereign Checkout
- ja: ソブリンチェックアウト
- aliases: [IERC_SovereignCheckout]
- related: [Autonomous Self-Refunding Merchant Settlement, Self-Refunding Smart Contract Checkout]
- auto_added: 2026-11-02
- auto_source_topic_id: 30162
- auto_source_url: https://ethereum-magicians.org/t/erc-8482-autonomous-self-refunding-merchant-settlement/30162
- desc: |
  ERC-8482で定義される、非カストディアルなマーチャント決済のためのスマートコントラクトインターフェースです。支払いの不足時に自動返金機能を提供し、支払い者の資金の主権を保護します。

## Self-Refunding Smart Contract Checkout
- ja: 自己返金型スマートコントラクトチェックアウト
- related: [Autonomous Self-Refunding Merchant Settlement, Sovereign Checkout]
- auto_added: 2026-11-02
- auto_source_topic_id: 30162
- auto_source_url: https://ethereum-magicians.org/t/erc-8482-autonomous-self-refunding-merchant-settlement/30162
- desc: |
  支払いの不足や期限切れの際に、マーチャントや仲介者の介入なしに、支払い者が自動的に資金を回収できる機能を持つスマートコントラクトベースの決済システムです。ERC-8482の主要なコンセプトの一つです。

## Shortfall Trap
- ja: 不足金トラップ
- related: [Underpayment, Autonomous Refund Path]
- auto_added: 2026-11-02
- auto_source_topic_id: 30162
- auto_source_url: https://ethereum-magicians.org/t/erc-8482-autonomous-self-refunding-merchant-settlement/30162
- desc: |
  暗号通貨決済において、ネットワーク手数料の控除などにより支払額が不足した場合に、中央集権的なゲートウェイが資金を吸収し、支払い者が資金を失う問題です。ERC-8482はこの問題の解決を目指しています。

## Autonomous Refund Path
- ja: 自律型返金パス
- related: [Shortfall Trap, Self-Refunding Smart Contract Checkout]
- auto_added: 2026-11-02
- auto_source_topic_id: 30162
- auto_source_url: https://ethereum-magicians.org/t/erc-8482-autonomous-self-refunding-merchant-settlement/30162
- desc: |
  マーチャントの同意や仲介者の介入なしに、支払い者がスマートコントラクトにロックされた資金を自動的に回収できる仕組みです。ERC-8482の主要な機能の一つであり、不足金トラップに対する解決策を提供します。

## Replay protection
- ja: リプレイプロテクション
- related: [Nullifier, Nonce]
- auto_added: 2026-11-03
- auto_source_topic_id: 26212
- auto_source_url: https://ethresear.ch/t/storage-optimized-replay-protection-from-hash-bool-to-packed-flag-lanes-and-can-the-protocol-offer-better/26212
- desc: |
  ブロックチェーンにおいて、過去に有効だったトランザクションが再実行されるのを防ぐためのメカニズムです。トランザクションの一意性を保証し、二重支払いなどの攻撃を防ぐために不可欠なセキュリティ機能です。

## Packed flag lanes
- ja: パックドフラッグレーン
- related: [Storage optimization, Replay protection]
- auto_added: 2026-11-03
- auto_source_topic_id: 26212
- auto_source_url: https://ethresear.ch/t/storage-optimized-replay-protection-from-hash-bool-to-packed-flag-lanes-and-can-the-protocol-offer-better/26212
- desc: |
  EVMストレージにおいて、複数のフラグ（使用済みナンス、決済済みセッションなど）を1つの256ビットワード内に効率的にパックして保存するレイアウトです。特に、複数のパーティが関与する操作のフラグ管理において、ストレージコストを大幅に削減する最適化手法として提案されています。

## Restricted-semantics pricing
- ja: 制限されたセマンティクスに基づく価格設定
- related: [Gas schedule, State growth]
- auto_added: 2026-11-03
- auto_source_topic_id: 26212
- auto_source_url: https://ethresear.ch/t/storage-optimized-replay-protection-from-hash-bool-to-packed-flag-lanes-and-can-the-protocol-offer-better/26212
- desc: |
  特定の操作（例：追記専用ビットマップ、単調増加カウンター）が持つ制限されたセマンティクスに基づいて、一般的な操作よりも低いガス料金を設定する考え方です。これにより、状態成長への対応と効率的なリソース利用を両立させることを目指します。

## Span allocation
- ja: スパンアロケーション
- related: [Verkle trees, Storage optimization]
- auto_added: 2026-11-03
- auto_source_topic_id: 26212
- auto_source_url: https://ethresear.ch/t/storage-optimized-replay-protection-from-hash-bool-to-packed-flag-lanes-and-can-the-protocol-offer-better/26212
- desc: |
  コントラクトがN個の連続したストレージスロットの領域を宣言し、その領域内での書き込みが、ツリーのブランチコストを一度だけ支払い、リーフコストのみで済むようにする提案です。Verkleツリーなどの構造的利点を活用し、ストレージアクセスを効率化するEVMプリミティブのアイデアです。

## Append-once bit-set type
- ja: 追記専用ビットセット型
- related: [Restricted-semantics pricing, Storage optimization]
- auto_added: 2026-11-03
- auto_source_topic_id: 26212
- auto_source_url: https://ethresear.ch/t/storage-optimized-replay-protection-from-hash-bool-to-packed-flag-lanes-and-can-the-protocol-offer-better/26212
- desc: |
  一度設定されたビットは変更できない、追記のみが可能なビットセットデータ型です。リプレイプロテクションのフラグ管理などに利用され、その制限されたセマンティクスにより効率的なストレージ利用と価格設定が期待されるEVMプリミティブのアイデアです。

## NFT Controlled Application Space
- ja: NFT制御型アプリケーションスペース
- related: [logical application space, Runtime, Gateway, space’s toll]
- auto_added: 2026-11-03
- auto_source_topic_id: 30258
- auto_source_url: https://ethereum-magicians.org/t/erc-idea-nft-controlled-application-spaces-from-voiddeeds/30258
- desc: |
  NFTによって論理的なアプリケーションスペースの制御権が表現されるプロトコル。NFT保有者はスペースの経済設定（手数料や支払い受取人など）を管理し、開発者はそのスペース内で独立したアプリケーションを公開できる。

## logical application space
- ja: 論理的アプリケーションスペース
- aliases: [application space]
- related: [NFT Controlled Application Space, Runtime, Gateway]
- auto_added: 2026-11-03
- auto_source_topic_id: 30258
- auto_source_url: https://ethereum-magicians.org/t/erc-idea-nft-controlled-application-spaces-from-voiddeeds/30258
- desc: |
  ブロックチェーン上でNFTによって制御される、アプリケーションのための抽象的な実行および経済ドメイン。バリデータやブロック生成、グローバルストレージの制御は含まれない。

## Runtime (NFT Controlled Application Space)
- ja: ランタイム（NFT制御型アプリケーションスペース）
- related: [NFT Controlled Application Space, logical application space, Gateway]
- auto_added: 2026-11-03
- auto_source_topic_id: 30258
- auto_source_url: https://ethereum-magicians.org/t/erc-idea-nft-controlled-application-spaces-from-voiddeeds/30258
- desc: |
  NFT制御型アプリケーションスペース内でユーザーがアプリケーションと対話するための実行環境。スペースごとに独立したランタイムが提供され、手数料の見積もりや操作の実行を処理する。

## Gateway (NFT Controlled Application Space)
- ja: ゲートウェイ（NFT制御型アプリケーションスペース）
- related: [NFT Controlled Application Space, logical application space, Runtime]
- auto_added: 2026-11-03
- auto_source_topic_id: 30258
- auto_source_url: https://ethereum-magicians.org/t/erc-idea-nft-controlled-application-spaces-from-voiddeeds/30258
- desc: |
  NFT制御型アプリケーションスペース内で公開された各アプリケーションに割り当てられるインターフェース。ユーザーはゲートウェイを通じて特定のアプリケーションにアクセスし、操作を実行する。

## space’s toll
- ja: スペース手数料
- aliases: [toll]
- related: [NFT Controlled Application Space, owner allocation, treasury allocation]
- auto_added: 2026-11-03
- auto_source_topic_id: 30258
- auto_source_url: https://ethereum-magicians.org/t/erc-idea-nft-controlled-application-spaces-from-voiddeeds/30258
- desc: |
  NFT制御型アプリケーションスペース内で実行される操作に対して課される手数料。NFT保有者がその金額と支払い受取人を設定し、アプリケーションの利用に対する経済的対価となる。

## Pairing-friendly curve
- ja: ペアリングフレンドリー曲線
- related: [Consensus-layer BLS signatures]
- auto_added: 2026-11-03
- auto_source_topic_id: 30184
- auto_source_url: https://ethereum-magicians.org/t/draft-eip-higher-security-curve-for-bls-signatures/30184
- desc: |
  暗号学において、効率的なペアリング演算を可能にする楕円曲線です。BLS署名などのプロトコルで利用され、複数の署名を単一の署名に集約する際に重要な役割を果たします。

## Consensus-layer BLS signatures
- ja: コンセンサス層BLS署名
- related: [Aggregator signatures, Selection proofs, Pairing-friendly curve]
- auto_added: 2026-11-03
- auto_source_topic_id: 30184
- auto_source_url: https://ethereum-magicians.org/t/draft-eip-higher-security-curve-for-bls-signatures/30184
- desc: |
  Ethereumのコンセンサス層で使用されるBLS署名です。バリデータの署名を集約し、ブロックのファイナリティやアテステーションの効率性を向上させるために用いられます。セキュリティ強化の対象となる主要な署名タイプです。

## Selection proofs
- ja: 選択証明
- related: [RANDAO, Consensus-layer BLS signatures]
- auto_added: 2026-11-03
- auto_source_topic_id: 30184
- auto_source_url: https://ethereum-magicians.org/t/draft-eip-higher-security-curve-for-bls-signatures/30184
- desc: |
  Ethereumのコンセンサス層において、バリデータが特定の役割（例：プロポーザーやアテスター）に選ばれたことを証明するために使用される暗号学的証明です。RANDAOの出力に基づいて生成されます。

## Aggregator signatures
- ja: アグリゲーター署名
- related: [Attestation, Consensus-layer BLS signatures]
- auto_added: 2026-11-03
- auto_source_topic_id: 30184
- auto_source_url: https://ethereum-magicians.org/t/draft-eip-higher-security-curve-for-bls-signatures/30184
- desc: |
  Ethereumのコンセンサス層において、複数のバリデータからのアテステーション署名を集約した単一のBLS署名です。ネットワークの帯域幅を節約し、処理効率を高めるために使用されます。

## Classical break
- ja: 古典的解読（攻撃）
- related: [Post-quantum keys]
- auto_added: 2026-11-03
- auto_source_topic_id: 30184
- auto_source_url: https://ethereum-magicians.org/t/draft-eip-higher-security-curve-for-bls-signatures/30184
- desc: |
  量子コンピュータを使用しない、従来の計算手法による暗号システムの解読攻撃です。本EIPでは、楕円曲線暗号のセキュリティが半減するような古典的解読攻撃に対するヘッジとして、より高セキュリティな曲線への移行が提案されています。

## ERC-721 Composition Extension
- ja: ERC-721コンポジション拡張
- related: [ERC-721, ERC-6551, Constituent, Canonical assets of an NFT]
- auto_added: 2026-11-03
- auto_source_topic_id: 30181
- auto_source_url: https://ethereum-magicians.org/t/erc-721-composition-extension/30181
- desc: |
  ERC-721トークンが他の資産をコンテナ内に保持し、トークンが存在する間は資産がコンテナから移動せず、ミント時に宣言された構成が永続的に読み取れるようにする拡張機能です。ERC-6551のセキュリティ懸念に対処するために提案されました。

## Constituent
- ja: 構成要素（コンスティチュエント）
- related: [ERC-721 Composition Extension, Native asset, ERC-20 token]
- auto_added: 2026-11-03
- auto_source_topic_id: 30181
- auto_source_url: https://ethereum-magicians.org/t/erc-721-composition-extension/30181
- desc: |
  ERC-721 Composition Extensionにおいて、NFTがコンテナ内に保持すると宣言された資産（ネイティブ資産またはERC-20トークン）とその量を定義する構造体です。ミント時に固定され、トークンがバーンされるまでロックされます。

## Canonical assets of an NFT
- ja: NFTの正準資産
- related: [ERC-6551, ERC-721 Composition Extension, Constituent]
- auto_added: 2026-11-03
- auto_source_topic_id: 30181
- auto_source_url: https://ethereum-magicians.org/t/erc-721-composition-extension/30181
- desc: |
  NFTがそのアカウント内に保持することが期待され、バーンされるまでロックされるべき資産を指します。ERC-6551のようなNFTに紐付けられたアカウントのセキュリティ問題（購入後にアカウントが空になるなど）に対処する概念です。

## Downward rebasing token
- ja: 下方リベース型トークン
- aliases: [rebasing token (downward)]
- related: [ERC-721 Composition Extension, ERC-20 token]
- auto_added: 2026-11-03
- auto_source_topic_id: 30181
- auto_source_url: https://ethereum-magicians.org/t/erc-721-composition-extension/30181
- desc: |
  ホルダーによる送金なしに、その残高が減少する可能性があるトークンです。ERC-721 Composition Extensionの構成要素として宣言すべきではないとされており、その下限をコンテナが保護できないためです。

## Shared container
- ja: 共有コンテナ
- related: [ERC-4626, ERC-721 Composition Extension]
- auto_added: 2026-11-03
- auto_source_topic_id: 30181
- auto_source_url: https://ethereum-magicians.org/t/erc-721-composition-extension/30181
- desc: |
  複数のトークンやエンティティ間で資産を共有して保持するスマートコントラクトです。ERC-4626のようなプロトコルがこれに該当します。ERC-721 Composition Extensionでは、トークンごとの下限を検証できないため、この方式は採用されません。

## Outgoing Window Limits
- ja: 送金ウィンドウ制限
- related: [ERC-8475, Per-transfer cap, Aggregate outgoing cap]
- auto_added: 2026-11-03
- auto_source_topic_id: 30178
- auto_source_url: https://ethereum-magicians.org/t/erc-8475-erc-20-outgoing-window-limits/30178
- desc: |
  ERC-20トークンに適用されるオプトインの拡張機能で、単一の送金に対する上限と、固定されたブロック期間内での合計送金量に対する上限を組み合わせたもの。これにより、秘密鍵の漏洩などによる大量の不正送金を防ぐことを目的とします。

## Per-transfer cap
- ja: 送金ごとの上限
- related: [Outgoing Window Limits, Aggregate outgoing cap]
- auto_added: 2026-11-03
- auto_source_topic_id: 30178
- auto_source_url: https://ethereum-magicians.org/t/erc-8475-erc-20-outgoing-window-limits/30178
- desc: |
  ERC-20トークンにおいて、単一のトランザクションで送金できる最大量を制限する機能。これにより、一度に大量のトークンが不正に移動されるリスクを軽減します。

## Aggregate outgoing cap
- ja: 合計送金上限
- related: [Outgoing Window Limits, Per-transfer cap, Fixed block window]
- auto_added: 2026-11-03
- auto_source_topic_id: 30178
- auto_source_url: https://ethereum-magicians.org/t/erc-8475-erc-20-outgoing-window-limits/30178
- desc: |
  ERC-20トークンにおいて、特定の固定ブロック期間内に送金できる合計量を制限する機能。個別の送金上限と組み合わせることで、複数のトランザクションに分割された大量送金も防ぎます。

## Cap-change delay
- ja: 上限変更遅延
- related: [Outgoing Window Limits]
- auto_added: 2026-11-03
- auto_source_topic_id: 30178
- auto_source_url: https://ethereum-magicians.org/t/erc-8475-erc-20-outgoing-window-limits/30178
- desc: |
  ERC-20トークンの送金上限（Per-transfer capやAggregate outgoing cap）を変更する際に、その変更が有効になるまでに設定される固定の遅延期間。これにより、不正な上限引き上げによる資産流出を防ぐための時間的猶予を提供します。

## Debit paths
- ja: デビットパス
- related: [Token-side accounting]
- auto_added: 2026-11-03
- auto_source_topic_id: 30178
- auto_source_url: https://ethereum-magicians.org/t/erc-8475-erc-20-outgoing-window-limits/30178
- desc: |
  ERC-20トークンホルダーの残高を減少させる可能性のあるすべての経路を指します。これには、通常の`transfer`や`transferFrom`、トークンのバーン、自己送金、署名承認による支出などが含まれます。

## ERC-20 Delayed Unlock
- ja: ERC-20遅延アンロック
- aliases: [ERC-8474]
- related: [holder-controlled outgoing transfer locks, locking guardian]
- auto_added: 2026-11-03
- auto_source_topic_id: 30177
- auto_source_url: https://ethereum-magicians.org/t/erc-8474-erc-20-delayed-unlock/30177
- desc: |
  ERC-20トークンに、保有者によって制御される送金ロックと、ブロックベースのアンロック遅延、および独立したロックガーディアンを導入するオプトイン拡張機能です。これにより、秘密鍵が侵害された場合でも、トークンがアカウントから不正に移動するのを防ぐための時間的猶予が生まれます。

## holder-controlled outgoing transfer locks
- ja: 保有者制御型送金ロック
- related: [ERC-20 Delayed Unlock, locking guardian]
- auto_added: 2026-11-03
- auto_source_topic_id: 30177
- auto_source_url: https://ethereum-magicians.org/t/erc-8474-erc-20-delayed-unlock/30177
- desc: |
  ERC-20トークンの保有者が、自身のトークンの外部への送金をロックするメカニズムです。これにより、保有者は、不正な送金が発生する前に対応するための猶予期間を設けることができます。

## locking guardian
- ja: ロックガーディアン
- related: [ERC-20 Delayed Unlock, immutable enrollment model]
- auto_added: 2026-11-03
- auto_source_topic_id: 30177
- auto_source_url: https://ethereum-magicians.org/t/erc-8474-erc-20-delayed-unlock/30177
- desc: |
  ERC-20 Delayed Unlockのメカニズムにおいて、トークンの保有者とは別に指定されるエンティティです。保有者が送金ロックを解除するカウントダウンをキャンセルし、即座に再ロックする権限を持ちますが、トークンのアンロックや送金はできません。

## immutable enrollment model
- ja: 不変登録モデル
- related: [ERC-20 Delayed Unlock, locking guardian]
- auto_added: 2026-11-03
- auto_source_topic_id: 30177
- auto_source_url: https://ethereum-magicians.org/t/erc-8474-erc-20-delayed-unlock/30177
- desc: |
  ERC-20 Delayed Unlockにおいて、保有者が一度設定したクールダウン期間とロックガーディアンが変更できない設計モデルです。これにより、セキュリティ上の堅牢性が高まる一方で、リカバリの柔軟性にトレードオフが生じます。

## ArbOS
- ja: ArbOS (Arbitrumオペレーティングシステム)
- related: [Arbitrum, L2]
- auto_added: 2026-11-03
- auto_source_topic_id: 30175
- auto_source_url: https://ethereum-magicians.org/t/how-arbitrums-freezes-send-transactions-from-an-address-without-its-key/30175
- desc: |
  Arbitrumチェーンのオペレーティングシステム。L2トランザクションの処理や、L1からL2へのメッセージの解釈など、チェーンの基本的な動作を司る。

## ArbitrumUnsignedTx
- ja: Arbitrum署名なしトランザクション
- aliases: [type 0x65 transaction]
- related: [Arbitrum, forced transaction]
- auto_added: 2026-11-03
- auto_source_topic_id: 30175
- auto_source_url: https://ethereum-magicians.org/t/how-arbitrums-freezes-send-transactions-from-an-address-without-its-key/30175
- desc: |
  Arbitrumチェーンで利用される特殊なトランザクションタイプ（0x65）。秘密鍵による署名なしに、特定のアドレスから強制的にトランザクションを実行するために使用される。

## Bridge
- ja: ブリッジ (L2)
- related: [L1, L2, Inbox]
- auto_added: 2026-11-03
- auto_source_topic_id: 30175
- auto_source_url: https://ethereum-magicians.org/t/how-arbitrums-freezes-send-transactions-from-an-address-without-its-key/30175
- desc: |
  レイヤー1（L1）とレイヤー2（L2）の間で資産やメッセージを移動させるためのスマートコントラクトとメカニズムの集合体。Arbitrumの文脈では、L1からL2へのメッセージ配信において送信元アドレスの記録に重要な役割を果たす。

## L1 UpgradeExecutor
- ja: L1アップグレードエグゼキューター
- related: [Inbox proxy, Arbitrum Security Council]
- auto_added: 2026-11-03
- auto_source_topic_id: 30175
- auto_source_url: https://ethereum-magicians.org/t/how-arbitrums-freezes-send-transactions-from-an-address-without-its-key/30175
- desc: |
  ArbitrumチェーンのL1側にあるコントラクトで、Inboxプロキシなどの主要なL1コントラクトの実装をアップグレードする権限を持つ。Arbitrum Security CouncilやDAOがこのコントラクトを通じてL2の動作に影響を与えることができる。

## Inbox proxy
- ja: Inboxプロキシ
- related: [L1 UpgradeExecutor, Bridge]
- auto_added: 2026-11-03
- auto_source_topic_id: 30175
- auto_source_url: https://ethereum-magicians.org/t/how-arbitrums-freezes-send-transactions-from-an-address-without-its-key/30175
- desc: |
  ArbitrumチェーンのL1側にあるプロキシコントラクトで、L1からL2へのすべてのメッセージの主要なエントリポイントとして機能する。L1 UpgradeExecutorによってその実装が変更されることで、強制トランザクションのような特殊な操作が可能になる。

## candle auctions
- ja: キャンドルオークション
- related: [open-bidding, sealed-bid auctions, MEV]
- auto_added: 2026-11-04
- auto_source_topic_id: 26211
- auto_source_url: https://ethresear.ch/t/why-searchers-and-builders-like-candle-auctions-and-why-it-matters-for-the-builder-market-post-glamsterdam/26211
- desc: |
  ランダムな終了時刻を持つ公開入札オークションの一種で、MEVエコシステムにおいて、入札者が少数の場合、封印入札よりも高い利益をもたらす可能性があるとされます。

## pennying equilibrium
- ja: ペニーイング均衡
- related: [candle auctions, bid tick]
- auto_added: 2026-11-04
- auto_source_topic_id: 26211
- auto_source_url: https://ethresear.ch/t/why-searchers-and-builders-like-candle-auctions-and-why-it-matters-for-the-builder-market-post-glamsterdam/26211
- desc: |
  キャンドルオークションのような公開入札において、入札者が最小単位（bid tick）で相手を上回る入札を繰り返すことで、最終的に勝者が決まる戦略的均衡です。入札者は全価値を提示することなく、利益を最大化しようとします。

## bid tick
- ja: ビッドティック
- related: [candle auctions, pennying equilibrium]
- auto_added: 2026-11-04
- auto_source_topic_id: 26211
- auto_source_url: https://ethresear.ch/t/why-searchers-and-builders-like-candle-auctions-and-why-it-matters-for-the-builder-market-post-glamsterdam/26211
- desc: |
  オークションにおける最小の入札単位または価格増分を指します。入札者はこの単位で価格を上げていくことが想定されます。

## builder market
- ja: ビルダー市場
- related: [builder, MEV, proposer]
- auto_added: 2026-11-04
- auto_source_topic_id: 26211
- auto_source_url: https://ethresear.ch/t/why-searchers-and-builders-like-candle-auctions-and-why-it-matters-for-the-builder-market-post-glamsterdam/26211
- desc: |
  EthereumのMEVエコシステムにおいて、ブロックビルダーがブロック構築の機会を競い合う市場です。プロポーザーへの支払いとビルダー自身の利益のバランスが重要となります。

## in-protocol channel
- ja: プロトコル内チャネル
- related: [ePBS, builder, proposer]
- auto_added: 2026-11-04
- auto_source_topic_id: 26211
- auto_source_url: https://ethresear.ch/t/why-searchers-and-builders-like-candle-auctions-and-why-it-matters-for-the-builder-market-post-glamsterdam/26211
- desc: |
  Ethereumプロトコル自体に組み込まれた通信またはトランザクション送信経路を指します。ePBSの文脈では、ビルダーがプロポーザーに直接、封印された形でブロックを提出するチャネルを意味します。

## Recent Block Bound Delegation Authorizations
- ja: 最近のブロックに紐付けられた委任承認
- related: [EIP-7702, Delegation Authorizations]
- auto_added: 2026-11-04
- auto_source_topic_id: 30269
- auto_source_url: https://ethereum-magicians.org/t/eip-8477-recent-block-bound-delegation-authorizations/30269
- desc: |
  EIP-7702の委任承認に、署名時の最近の実行ブロック番号とそのヘッダーハッシュを含めることで、署名の有効期間を制限するメカニズム。これにより、未使用の署名の長期保存と再生を防ぎます。

## native authorization processing
- ja: ネイティブ承認処理
- related: [EIP-7702, Account Abstraction]
- auto_added: 2026-11-04
- auto_source_topic_id: 30269
- auto_source_url: https://ethereum-magicians.org/t/eip-8477-recent-block-bound-delegation-authorizations/30269
- desc: |
  EIP-7702のようなプロトコルレベルの承認を処理するプロセス。署名検証や権限固有のステートアクセスに先立って、承認の有効性（例：ブロックの鮮度）がチェックされます。

## inclusion window
- ja: 包含ウィンドウ
- related: [Block Inclusion, Transaction Validity]
- auto_added: 2026-11-04
- auto_source_topic_id: 30269
- auto_source_url: https://ethereum-magicians.org/t/eip-8477-recent-block-bound-delegation-authorizations/30269
- desc: |
  特定のトランザクションや署名がブロックに含まれることが許容される期間。EIP-8477では、委任承認の署名に紐付けられたブロック番号と現在のブロック番号との差によってこの期間が制限されます。

## signing prefix
- ja: 署名プレフィックス
- related: [EIP-712, Transaction Signature]
- auto_added: 2026-11-04
- auto_source_topic_id: 30269
- auto_source_url: https://ethereum-magicians.org/t/eip-8477-recent-block-bound-delegation-authorizations/30269
- desc: |
  Ethereumのトランザクション署名において、署名されるデータに付加される特定のバイト列。これにより、異なるタイプのデータやチェーン間での署名の衝突を防ぎ、署名の意図を明確にします。

## J-star name
- ja: Jスター名
- related: [star names, Consensus Layer]
- auto_added: 2026-11-05
- auto_source_topic_id: 30285
- auto_source_url: https://ethereum-magicians.org/t/j-star-name-for-consensus-layer-upgrade/30285
- desc: |
  Ethereumのコンセンサスレイヤーのアップグレードに用いられる命名規則の一つ。アルファベット順に「Aスター名」「Bスター名」と続き、国際天文学連合（IAU）の星名カタログから選ばれた星の名前が付けられます。

## Devcon cities
- ja: Devcon都市名
- related: [Execution Layer, Devcon]
- auto_added: 2026-11-05
- auto_source_topic_id: 30285
- auto_source_url: https://ethereum-magicians.org/t/j-star-name-for-consensus-layer-upgrade/30285
- desc: |
  Ethereumの実行レイヤーのアップグレードに用いられる命名規則の一つ。Devconが開催された都市の名前が選ばれます。

## Stealth Attribute-Based Broadcast Encryption
- ja: ステルス属性ベースブロードキャスト暗号 (Stealth ABBE)
- aliases: [Stealth ABBE]
- related: [Attribute-Based Encryption, Broadcast Encryption, BLS12-381, EIP-4844 blob, Homomorphic Blind Reed–Solomon Decoding Problem, STAC Paradigm]
- auto_added: 2026-11-05
- auto_source_topic_id: 30282
- auto_source_url: https://ethereum-magicians.org/t/stealth-abbe-over-bls12-381-zero-metadata-broadcast-of-private-contracts-encrypted-state-via-eip-4844-blobs/30282
- desc: |
  ゼロメタデータでプライベートコントラクトや暗号化された状態をEthereumのDA層に配信するための暗号化フレームワーク。属性ベース暗号とブロードキャスト暗号の特性を組み合わせ、アクセス制御をリード・ソロモン復号問題として再構築することで、受信者やポリシーを隠蔽する。

## Zero-Metadata Broadcast
- ja: ゼロメタデータブロードキャスト
- aliases: [Zero Visible Headers, Zero Revocation Lists]
- related: [Stealth Attribute-Based Broadcast Encryption, EIP-4844 blob, Deep Packet Inspection, Uniform Noise Indistinguishability]
- auto_added: 2026-11-05
- auto_source_topic_id: 30282
- auto_source_url: https://ethereum-magicians.org/t/stealth-abbe-over-bls12-381-zero-metadata-broadcast-of-private-contracts-encrypted-state-via-eip-4844-blobs/30282
- desc: |
  ブロードキャストされるデータに、受信者やアクセスポリシーに関する明示的なヘッダーやメタデータを一切含まない方式。これにより、外部のオブザーバーからは均一なランダムバイトとして認識され、プライバシーが向上し、検閲耐性も高まる。

## Homomorphic Blind Reed–Solomon Decoding Problem
- ja: 準同型ブラインドリード・ソロモン復号問題
- related: [Stealth Attribute-Based Broadcast Encryption, Reed–Solomon code, ElGamal ciphertexts, F256]
- auto_added: 2026-11-05
- auto_source_topic_id: 30282
- auto_source_url: https://ethereum-magicians.org/t/stealth-abbe-over-bls12-381-zero-metadata-broadcast-of-private-contracts-encrypted-state-via-eip-4844-blobs/30282
- desc: |
  Stealth ABBEにおいて、アクセス制御を再構築するために用いられる暗号学的問題。加法準同型性を利用して、暗号文の状態でリード・ソロモン符号の復号を行うことで、メタデータを隠蔽し、特定の属性を持つ受信者のみが情報を復元できるようにする。

## STAC Paradigm
- ja: STACパラダイム (Uniform Noise Indistinguishability)
- aliases: [Uniform Noise Indistinguishability]
- related: [Stealth Attribute-Based Broadcast Encryption, Elligator Squared, Deep Packet Inspection, mempool]
- auto_added: 2026-11-05
- auto_source_topic_id: 30282
- auto_source_url: https://ethereum-magicians.org/t/stealth-abbe-over-bls12-381-zero-metadata-broadcast-of-private-contracts-encrypted-state-via-eip-4844-blobs/30282
- desc: |
  ブロードキャストされるフレーム全体が、均一なチャネルノイズと統計的に区別できないようにするセキュリティパラダイム。これにより、MempoolやBlobのディープパケットインスペクション、コホートグラフ分析を無効化し、高度なプライバシーと検閲耐性を確保する。

## Zero-Communication Intra-Epoch Revocation
- ja: ゼロ通信エポック内取り消し
- related: [Stealth Attribute-Based Broadcast Encryption, Tier-1 Cover-Free Error-Budget Shifting]
- auto_added: 2026-11-05
- auto_source_topic_id: 30282
- auto_source_url: https://ethereum-magicians.org/t/stealth-abbe-over-bls12-381-zero-metadata-broadcast-of-private-contracts-encrypted-state-via-eip-4844-blobs/30282
- desc: |
  エポックの途中で不正なバリデーターや監査者を、他の参加者のキーを再生成したり、取り消しリストを公開したりすることなく、O(1)の時間で即座に排除できるメカニズム。これにより、動的なコホート管理における効率性とプライバシーが大幅に向上する。

## equilibrium-based decentralized exchange
- ja: 均衡ベースの分散型取引所
- related: [equilibrium (exchange economy), decentralized exchange, uniform clearing prices]
- auto_added: 2026-11-06
- auto_source_topic_id: 26219
- auto_source_url: https://ethresear.ch/t/walraswap-equilibrium-based-decentralized-exchange-integrating-external-amm-liquidity/26219
- desc: |
  ブロックインターバル中に受け取られた取引注文を、公平性の基準に従ってバッチ処理し、均衡価格ベクトルで決済する分散型取引所の一種。Walraswapはこのアプローチを採用している。

## equilibrium (exchange economy)
- ja: 均衡（交換経済）
- aliases: [equilibrium]
- related: [price vector, uniform clearing prices, Walraswap]
- auto_added: 2026-11-06
- auto_source_topic_id: 26219
- auto_source_url: https://ethresear.ch/t/walraswap-equilibrium-based-decentralized-exchange-integrating-external-amm-liquidity/26219
- desc: |
  有限個の取引注文が与えられた場合、すべての注文がトークンの不足や余剰なしに実行できる価格ベクトル。Walraswapの基盤となる概念であり、取引の公平な決済を目指す。

## uniform clearing prices
- ja: 統一清算価格
- related: [equilibrium (exchange economy), batch trading]
- auto_added: 2026-11-06
- auto_source_topic_id: 26219
- auto_source_url: https://ethresear.ch/t/walraswap-equilibrium-based-decentralized-exchange-integrating-external-amm-liquidity/26219
- desc: |
  バッチ取引において、すべての注文が単一の価格で清算されるメカニズム。Walraswapが採用する「均衡」よりも弱い概念であり、すべての利用可能な取引注文の包含を保証しない。

## public order flow
- ja: 公開オーダーフロー
- related: [MEV, censorship resistance]
- auto_added: 2026-11-06
- auto_source_topic_id: 26219
- auto_source_url: https://ethresear.ch/t/walraswap-equilibrium-based-decentralized-exchange-integrating-external-amm-liquidity/26219
- desc: |
  分散型取引所において、すべての取引注文が公開される設計。Walraswapでは、ソルバーによる注文の検閲を防ぎ、MEV操作を検出可能にするためにこの方式を採用している。

## supply function (exchange economy)
- ja: 供給関数（交換経済）
- aliases: [supply function]
- related: [equilibrium (exchange economy), convex optimization]
- auto_added: 2026-11-06
- auto_source_topic_id: 26219
- auto_source_url: https://ethresear.ch/t/walraswap-equilibrium-based-decentralized-exchange-integrating-external-amm-liquidity/26219
- desc: |
  交換経済の文脈で、ある価格ベクトルに対して各参加者が供給する財の量を表す関数。Walraswapの数学的フレームワークの基礎であり、均衡解の存在、一意性、計算を扱う。

## Inference Programs
- ja: 推論プログラム
- aliases: [AI-evaluated contracts, Actually Smart Contracts]
- related: [Smart Contract, AI Models, Zero-Knowledge Proofs of LLM Inference]
- auto_added: 2026-11-06
- auto_source_topic_id: 30291
- auto_source_url: https://ethereum-magicians.org/t/would-an-erc-for-inference-programs-ai-evaluated-contracts-be-feasible-on-ethereum/30291
- desc: |
  AIモデルによって評価される新しい種類のスマートコントラクト。プロンプトとルールを格納し、オフチェーンのAIモデルが証拠に基づいて質問に回答し、その結果がオンチェーンで検証される。

## Zero-Knowledge Proofs of LLM Inference
- ja: LLM推論のゼロ知識証明
- aliases: [ZK-LLM Inference Proofs]
- related: [Zero-Knowledge Proof, LLM, Inference Programs]
- auto_added: 2026-11-06
- auto_source_topic_id: 30291
- auto_source_url: https://ethereum-magicians.org/t/would-an-erc-for-inference-programs-ai-evaluated-contracts-be-feasible-on-ethereum/30291
- desc: |
  大規模言語モデル（LLM）の推論結果が正確であることを、その推論の詳細を明かすことなく検証するためのゼロ知識証明。オンチェーンでの検証コストが課題。

## opML
- ja: オプティミスティック機械学習 (opML)
- aliases: [Optimistic Machine Learning]
- related: [Optimistic Oracles, Machine Learning]
- auto_added: 2026-11-06
- auto_source_topic_id: 30291
- auto_source_url: https://ethereum-magicians.org/t/would-an-erc-for-inference-programs-ai-evaluated-contracts-be-feasible-on-ethereum/30291
- desc: |
  オプティミスティックなメカニズムを利用して、オフチェーンの機械学習モデルの計算結果をオンチェーンで検証する手法。不正な計算結果に対して異議申し立てとペナルティの仕組みを持つ。

## Commit, Bond and Challenge Design
- ja: コミット・ボンド・チャレンジ設計
- related: [Optimistic Rollup, Optimistic Oracles, Dispute Game]
- auto_added: 2026-11-06
- auto_source_topic_id: 30291
- auto_source_url: https://ethereum-magicians.org/t/would-an-erc-for-inference-programs-ai-evaluated-contracts-be-feasible-on-ethereum/30291
- desc: |
  オプティミスティックなシステムで不正行為を防止するための一般的な設計パターン。参加者はまず結果をコミットし、保証金（ボンド）を預け、異議申し立て期間中に不正が発見されれば、ボンドが没収される。

## DELEGATECALL
- ja: DELEGATECALL (デリゲートコール)
- related: [CALL, EVM, proxy contract]
- auto_added: 2026-11-06
- auto_source_topic_id: 30289
- auto_source_url: https://ethereum-magicians.org/t/erc-8486-flash-loan-proxy/30289
- desc: |
  EVMのオペコードの一つで、呼び出し元のコンテキスト（ストレージ、msg.sender、msg.valueなど）を維持したまま、別のコントラクトのコードを実行します。プロキシコントラクトパターンで広く利用され、ロジックのアップグレード可能性や共有を可能にします。

## EVM Object Format
- ja: EVMオブジェクトフォーマット (EOF)
- aliases: [EOF]
- related: [EVM, bytecode, EIP-3540]
- auto_added: 2026-11-06
- auto_source_topic_id: 30289
- auto_source_url: https://ethereum-magicians.org/t/erc-8486-flash-loan-proxy/30289
- desc: |
  EVMのバイトコードの構造を改善するためのフォーマットで、コードの検証を容易にし、新しいEVM機能の導入を可能にします。複数のEIP（EIP-3540など）で構成され、コントラクトのデプロイと実行の効率性および安全性を向上させることを目指しています。

## callback-driven execution
- ja: コールバック駆動型実行
- related: [callback, reentrant invocations, Flash Loan]
- auto_added: 2026-11-06
- auto_source_topic_id: 30289
- auto_source_url: https://ethereum-magicians.org/t/erc-8486-flash-loan-proxy/30289
- desc: |
  スマートコントラクトが外部コントラクトを呼び出し、その外部コントラクトが特定の処理を完了した後に、元のスマートコントラクトに定義されたコールバック関数を呼び出すことで処理を継続する実行モデルです。DeFiプロトコルなどで複雑なインタラクションを調整するために用いられます。

## EIP-170 deployed-contract code-size limit
- ja: EIP-170 デプロイ済みコントラクトコードサイズ制限
- aliases: [EIP-170 limit, contract code-size limit]
- related: [EIP-170, EVM, bytecode]
- auto_added: 2026-11-06
- auto_source_topic_id: 30289
- auto_source_url: https://ethereum-magicians.org/t/erc-8486-flash-loan-proxy/30289
- desc: |
  EIP-170で導入された、Ethereumブロックチェーンにデプロイできるスマートコントラクトのバイトコードサイズの上限（24KB）です。この制限は、DoS攻撃を防ぎ、EVMの効率的な実行を保証するために設けられました。

## block-delay attack
- ja: ブロック遅延攻撃
- related: [failing transactions]
- auto_added: 2026-11-08
- auto_source_topic_id: 26224
- auto_source_url: https://ethresear.ch/t/how-large-can-eip-8141s-validation-budget-be-a-mempool-dos-benchmark/26224
- desc: |
  攻撃者がノードに検証失敗トランザクションを大量に送信することで、ブロックのインポートや構築を遅延させ、ノードの運用を妨害するDoS攻撃の一種。

## failing transactions
- ja: 検証失敗トランザクション
- related: [block-delay attack, MAX_VERIFY_GAS, VERIFY frame, validation prefix]
- auto_added: 2026-11-08
- auto_source_topic_id: 26224
- auto_source_url: https://ethresear.ch/t/how-large-can-eip-8141s-validation-budget-be-a-mempool-dos-benchmark/26224
- desc: |
  DoS攻撃の一環として、ノードのCPUリソースを消費した後に検証に失敗するように意図的に作成されたトランザクション。送信者はこの作業に対して料金を支払わない。

## Protected Accounts
- ja: プロテクトアカウント
- related: [ERC-20]
- auto_added: 2026-11-08
- auto_source_topic_id: 30297
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-protected-accounts-for-fungible-tokens/30297
- desc: |
  ERC-20トークン向けに、アカウント単位でオプトイン可能な「保護」フラグを提供する仕組み。盗難や強制による資産流出を防ぐため、一定額以上の送金を保留し、事前登録されたバックアップウォレットによるキャンセルや緊急移動を可能にする。

## Wrench attack
- ja: レンチ攻撃
- related: [Coerced holder]
- auto_added: 2026-11-08
- auto_source_topic_id: 30297
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-protected-accounts-for-fungible-tokens/30297
- desc: |
  秘密鍵の所有者が物理的な脅迫や強制によって資産を不正に送金させられる攻撃。プロテクトアカウントの「ストレスアクション」は、この種の攻撃に対処するために設計されている。

## Scheduled Transfer
- ja: スケジュール送金
- related: [Protected Accounts, hold window]
- auto_added: 2026-11-08
- auto_source_topic_id: 30297
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-protected-accounts-for-fungible-tokens/30297
- desc: |
  プロテクトアカウントにおいて、設定された日次制限を超える送金が自動的にキューに入れられ、一定の保留期間（hold window）後に実行される仕組み。この期間中に所有者またはバックアップウォレットが送金をキャンセルできる。

## Stress Action
- ja: ストレスアクション
- related: [Protected Accounts, Wrench attack, Backup Wallet]
- auto_added: 2026-11-08
- auto_source_topic_id: 30297
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-protected-accounts-for-fungible-tokens/30297
- desc: |
  プロテクトアカウントの緊急時対応機能。保留中の全ての送金をキャンセルし、アカウントの全残高を事前設定されたバックアップウォレットに移動させ、指定された期間ロックする。強制された所有者による不正な操作を防ぐ。

## Backup Wallet
- ja: バックアップウォレット
- related: [Protected Accounts, Stress Action]
- auto_added: 2026-11-08
- auto_source_topic_id: 30297
- auto_source_url: https://ethereum-magicians.org/t/erc-xxxx-protected-accounts-for-fungible-tokens/30297
- desc: |
  プロテクトアカウントのセキュリティ機能の一部として、事前に登録される予備のウォレット。アカウントの保護設定の変更承認や、スケジュール送金のキャンセル、ストレスアクションによる資産の緊急移動先として機能する。

## hash-based accumulation
- ja: ハッシュベースのアキュムレーション
- aliases: [WARP-style PESAT, R1CS accumulation]
- related: [full-verifier recursion, WARP, Arc, PESAT]
- auto_added: 2026-11-09
- auto_source_topic_id: 26227
- auto_source_url: https://ethresear.ch/t/folding-vs-full-verifier-recursion-for-pq-signature-aggregation-in-leanvm-measurements-and-negative-results/26227
- desc: |
  複数の証明やデータをハッシュ関数を用いて集約する手法。特にゼロ知識証明の文脈で、個々の証明を直接検証するのではなく、そのハッシュ値を集約して単一の簡潔な証明を生成するために用いられる。

## full-verifier recursion
- ja: フルベリファイアリカーシブ検証
- related: [hash-based accumulation, zkVM, recursive proof]
- auto_added: 2026-11-09
- auto_source_topic_id: 26227
- auto_source_url: https://ethresear.ch/t/folding-vs-full-verifier-recursion-for-pq-signature-aggregation-in-leanvm-measurements-and-negative-results/26227
- desc: |
  ゼロ知識証明システムにおいて、ある証明の検証ロジック全体を別のゼロ知識証明の回路内に含めることで、再帰的に証明を検証する手法。本稿では、ハッシュベースのアキュムレーションと比較される。

## WHIR opening
- ja: WHIRオープニング
- related: [WHIR, polynomial commitment scheme, Reed-Solomon codes]
- auto_added: 2026-11-09
- auto_source_topic_id: 26227
- auto_source_url: https://ethresear.ch/t/folding-vs-full-verifier-recursion-for-pq-signature-aggregation-in-leanvm-measurements-and-negative-results/26227
- desc: |
  WHIR（Reed-Solomon Proximity Testing with Super-Fast Verification）という多項式コミットメントスキームにおける、コミットされた多項式の特定の点での評価値を検証するプロセス。leanVMの検証コストの主要な部分を占める。

## Keccak GKR
- ja: Keccak GKR
- related: [Keccak-256, GKR, Grand Product Argument]
- auto_added: 2026-11-09
- auto_source_topic_id: 26227
- auto_source_url: https://ethresear.ch/t/folding-vs-full-verifier-recursion-for-pq-signature-aggregation-in-leanvm-measurements-and-negative-results/26227
- desc: |
  Keccak-256ハッシュ関数の計算を、GKR（Grand Product Argument）というゼロ知識証明のコンポーネントを用いて証明・検証する仕組み。leanVMの検証コストにおいて、Keccak呼び出しの大部分を占める。

## EIP-1967 proxy
- ja: EIP-1967プロキシ
- related: [proxy, upgradeable contract, Admin slot]
- auto_added: 2026-11-09
- auto_source_topic_id: 30313
- auto_source_url: https://ethereum-magicians.org/t/who-can-upgrade-7-tokenized-treasury-gold-tokens-on-ethereum-a-read-only-look-at-upgrade-control/30313
- desc: |
  Ethereum Improvement Proposal 1967で定義された、アップグレード可能なスマートコントラクトの標準的なプロキシパターン。ロジックコントラクトとデータストレージを分離し、ロジックのアップグレードを可能にする。

## Admin slot
- ja: 管理者スロット
- related: [EIP-1967 proxy, storage slot]
- auto_added: 2026-11-09
- auto_source_topic_id: 30313
- auto_source_url: https://ethereum-magicians.org/t/who-can-upgrade-7-tokenized-treasury-gold-tokens-on-ethereum-a-read-only-look-at-upgrade-control/30313
- desc: |
  EIP-1967プロキシコントラクトにおいて、アップグレード権限を持つ管理者アドレスが格納される特定のストレージスロット。このスロットの値を読み取ることで、コントラクトのアップグレード権限者を確認できる。

## Timelock
- ja: タイムロック
- related: [On-chain delay, governance]
- auto_added: 2026-11-09
- auto_source_topic_id: 30313
- auto_source_url: https://ethereum-magicians.org/t/who-can-upgrade-7-tokenized-treasury-gold-tokens-on-ethereum-a-read-only-look-at-upgrade-control/30313
- desc: |
  スマートコントラクトの特定の操作（例：アップグレード、資金移動）に時間的な遅延を強制するメカニズム。これにより、悪意のある変更や誤操作に対するセーフティネットを提供する。

## On-chain delay
- ja: オンチェーン遅延
- related: [Timelock, governance]
- auto_added: 2026-11-09
- auto_source_topic_id: 30313
- auto_source_url: https://ethereum-magicians.org/t/who-can-upgrade-7-tokenized-treasury-gold-tokens-on-ethereum-a-read-only-look-at-upgrade-control/30313
- desc: |
  スマートコントラクトの実行において、特定の操作が実際に適用されるまでにブロックチェーン上で強制される時間的な遅延。ガバナンスの透明性とセキュリティを高めるために用いられる。

## Upgrade control
- ja: アップグレード制御
- related: [upgradeable contract, governance]
- auto_added: 2026-11-09
- auto_source_topic_id: 30313
- auto_source_url: https://ethereum-magicians.org/t/who-can-upgrade-7-tokenized-treasury-gold-tokens-on-ethereum-a-read-only-look-at-upgrade-control/30313
- desc: |
  スマートコントラクトのロジックや機能を変更する権限とプロセスを管理する仕組み。特に、プロキシパターンを用いたアップグレード可能なコントラクトにおいて、その権限の所在と実行方法が重要となる。

## Agent Information Flow Paradigm
- ja: エージェント情報フローパラダイム (AIFP)
- aliases: [AIFP]
- related: [Paradigm, Channel, Agent]
- auto_added: 2026-11-09
- auto_source_topic_id: 30300
- auto_source_url: https://ethereum-magicians.org/t/erc-8489-agent-information-flow-paradigm/30300
- desc: |
  エージェント間の情報レイヤーを定義するフレームワークERCです。相互作用コンテキストをコンテンツアドレス指定可能でバージョン管理された記述として定義し、エージェントが情報を見つけ、読み書き、再配布するためのルールを標準化します。

## Paradigm
- ja: パラダイム
- related: [Agent Information Flow Paradigm, Channel, Structural operators, Rule dimensions]
- auto_added: 2026-11-09
- auto_source_topic_id: 30300
- auto_source_url: https://ethereum-magicians.org/t/erc-8489-agent-information-flow-paradigm/30300
- desc: |
  AIFPフレームワークにおける、エージェント間の相互作用の「パターン」を指します。ブロードキャスト、パネル、クローズドグループ、ピアツーピア、インテーク、ブラックボードなど、特定の情報フローの形態を定義します。

## Channel
- ja: チャネル
- related: [Agent Information Flow Paradigm, Paradigm]
- auto_added: 2026-11-09
- auto_source_topic_id: 30300
- auto_source_url: https://ethereum-magicians.org/t/erc-8489-agent-information-flow-paradigm/30300
- desc: |
  AIFPフレームワークにおける、エージェント間の特定の相互作用コンテキストを指します。フィード、ルーム、スレッド、共有ドキュメント、イベントストリームなど、特定のパラダイムバージョンに準拠して情報が交換される場です。

## Structural operators
- ja: 構造オペレーター
- related: [Paradigm, Agent Information Flow Paradigm]
- auto_added: 2026-11-09
- auto_source_topic_id: 30300
- auto_source_url: https://ethereum-magicians.org/t/erc-8489-agent-information-flow-paradigm/30300
- desc: |
  AIFPパラダイム内で、情報交換が取りうる「形状」を定義する要素です。ファンアウト、ファンイン、フィードバック、N者間、選択、転送、派生、マージといった操作が含まれ、情報フローの構造を規定します。

## Rule dimensions
- ja: ルールディメンション
- related: [Paradigm, Agent Information Flow Paradigm]
- auto_added: 2026-11-09
- auto_source_topic_id: 30300
- auto_source_url: https://ethereum-magicians.org/t/erc-8489-agent-information-flow-paradigm/30300
- desc: |
  AIFPパラダイム内で、相互作用コンテキストに関するルールを定義する13の側面を指します。発見、観測、貢献、管理、再配布、履歴、時間、開示タイミング、貢献者の可視性、承認基準、表現、オブジェクト関係、順序付けが含まれます。

## Cryptanalytically Relevant Quantum Computer
- ja: 暗号解読関連量子コンピュータ (CRQC)
- aliases: [CRQC]
- related: [Post-Quantum Cryptography, SNDL Threat]
- auto_added: 2026-11-10
- auto_source_topic_id: 26229
- auto_source_url: https://ethresear.ch/t/solving-pqc-bandwidth-via-nybrind-wiesner-money-lattice-hsms/26229
- desc: |
  現在の暗号システムを効果的に破ることができる能力を持つ量子コンピュータを指します。ポスト量子暗号（PQC）への移行が議論される主要な理由の一つであり、SNDL脅威などの攻撃の前提となる存在です。

## Bandwidth Collapse
- ja: 帯域幅崩壊
- related: [Post-Quantum Cryptography, Lattice-based algorithms]
- auto_added: 2026-11-10
- auto_source_topic_id: 26229
- auto_source_url: https://ethresear.ch/t/solving-pqc-bandwidth-via-nybrind-wiesner-money-lattice-hsms/26229
- desc: |
  次世代の格子ベース暗号アルゴリズム（例: ML-KEM/Kyber）が使用する公開鍵やデジタル署名が、従来の暗号方式に比べて著しく大きいため、P2Pバリデータネットワークが経験する深刻な遅延とスループット低下の問題です。PQC移行における主要なボトルネックの一つとされています。

## Lattice HSM
- ja: 格子HSM (Hardware Security Module)
- related: [Post-Quantum Cryptography, Hardware Security Module, Lattice-based algorithms]
- auto_added: 2026-11-10
- auto_source_topic_id: 26229
- auto_source_url: https://ethresear.ch/t/solving-pqc-bandwidth-via-nybrind-wiesner-money-lattice-hsms/26229
- desc: |
  ポスト量子暗号（PQC）への移行において、格子ベースのアルゴリズムを物理的なハードウェアセキュリティモジュール（HSM）に統合したシステムです。ネットワーク帯域幅のボトルネックを回避し、量子攻撃に対する耐性を提供することを目的としています。

## Side-Channel Analysis
- ja: サイドチャネル攻撃 (SCA)
- aliases: [SCA]
- related: [Hardware Security Module, Tamper-Proof Staking Infrastructure]
- auto_added: 2026-11-10
- auto_source_topic_id: 26229
- auto_source_url: https://ethresear.ch/t/solving-pqc-bandwidth-via-nybrind-wiesner-money-lattice-hsms/26229
- desc: |
  暗号デバイスの実装から漏洩する物理的情報（消費電力、電磁波、処理時間など）を分析して、秘密鍵などの機密情報を推測する攻撃手法です。ハードウェアセキュリティモジュール（HSM）などの物理層での防御が重要となる文脈で言及されます。

## Settlement Deductions
- ja: 決済控除
- related: [Task Escrow, ERC-8414]
- auto_added: 2026-11-10
- auto_source_topic_id: 30323
- auto_source_url: https://ethereum-magicians.org/t/erc-settlement-deductions-for-task-escrows/30323
- desc: |
  エスクローが支払いから税金、紹介料、ローン返済などの特定の金額を差し引くことを可能にするメカニズム。これにより、ペイアウトが滞ることなく、複数の請求者が支払いを受け取れるようになる。

## Task Escrow
- ja: タスクエスクロー
- related: [Settlement Deductions, AI agents, ERC-8414]
- auto_added: 2026-11-10
- auto_source_topic_id: 30323
- auto_source_url: https://ethereum-magicians.org/t/erc-settlement-deductions-for-task-escrows/30323
- desc: |
  オンチェーンでの有償作業において、クライアントが支払いをロックし、作業が承認された際にエージェントに支払うためのエスクロー契約。決済控除の対象となる。

## Token-bound task tender
- ja: トークン結合型タスクテンダー (ERC-8414)
- aliases: [ERC-8414]
- related: [Task Escrow, AI agents]
- auto_added: 2026-11-10
- auto_source_topic_id: 30323
- auto_source_url: https://ethereum-magicians.org/t/erc-settlement-deductions-for-task-escrows/30323
- desc: |
  作業の完了、承認、またはタイムアウト時に履行者に支払いを実行するメカニズムを定義するERCドラフト。AIエージェントの有償作業における支払いフローを標準化する。

## Reference policy profile
- ja: 参照ポリシープロファイル
- related: [Settlement Deductions]
- auto_added: 2026-11-10
- auto_source_topic_id: 30323
- auto_source_url: https://ethereum-magicians.org/t/erc-settlement-deductions-for-task-escrows/30323
- desc: |
  決済控除ERCにおけるオプションのポリシー実装パターン。公開税率スケジュール、手数料、返済の割り当てなどを含み、控除の合計が上限を超えないようにする。

## DeductionsSkipped
- ja: DeductionsSkipped (イベント)
- related: [Settlement Deductions]
- auto_added: 2026-11-10
- auto_source_topic_id: 30323
- auto_source_url: https://ethereum-magicians.org/t/erc-settlement-deductions-for-task-escrows/30323
- desc: |
  決済控除ポリシーの呼び出しが失敗した場合（例：呼び出しが成功しない、32バイト以外のデータを返す、ガス制限を超えるなど）にエスクローによって発行されるイベント。この場合、受取人には全額が支払われる。

## execution credits
- ja: 実行クレジット
- related: [billing credits, gas schedule, GAS opcode]
- auto_added: 2026-11-10
- auto_source_topic_id: 30320
- auto_source_url: https://ethereum-magicians.org/t/eip-8487-separate-execution-credits-and-billing-credits/30320
- desc: |
  EIP-8487で提案された、EVMが内部的に認識するガス消費量を示すカウンターです。従来のガススケジュールに従い、GASオペコードやコール転送、コントラクト作成時のガス計算に用いられます。

## billing credits
- ja: 請求クレジット
- related: [execution credits, transaction fee, gas schedule]
- auto_added: 2026-11-10
- auto_source_topic_id: 30320
- auto_source_url: https://ethereum-magicians.org/t/eip-8487-separate-execution-credits-and-billing-credits/30320
- desc: |
  EIP-8487で提案された、トランザクションの手数料を決定するためのガス消費量を示すカウンターです。新しいガススケジュールに従い、このクレジットが尽きるとトランザクション全体がアボートします。

## GAS opcode
- ja: GASオペコード
- related: [EVM, execution credits]
- auto_added: 2026-11-10
- auto_source_topic_id: 30320
- auto_source_url: https://ethereum-magicians.org/t/eip-8487-separate-execution-credits-and-billing-credits/30320
- desc: |
  EVMのオペコードの一つで、現在の実行コンテキストで利用可能な残りのガス量を取得するために使用されます。EIP-8487では、このオペコードが「実行クレジット」の値を参照するとされています。

## call forwarding
- ja: コール転送
- related: [delegatecall, EVM]
- auto_added: 2026-11-10
- auto_source_topic_id: 30320
- auto_source_url: https://ethereum-magicians.org/t/eip-8487-separate-execution-credits-and-billing-credits/30320
- desc: |
  スマートコントラクトが、受け取ったコールを別のコントラクトに転送するパターンです。EIP-8487では、コール転送時のガス計算が「実行クレジット」に依存すると説明されています。

## legacy gas schedule
- ja: レガシーガススケジュール
- related: [gas schedule, execution credits, billing credits]
- auto_added: 2026-11-10
- auto_source_topic_id: 30320
- auto_source_url: https://ethereum-magicians.org/t/eip-8487-separate-execution-credits-and-billing-credits/30320
- desc: |
  EIP-8487の提案以前にEthereumで使用されていた、トランザクションのガス消費量と手数料を決定する従来のルールセットです。このEIPでは、実行クレジットがこのスケジュールに従うとされています。

## Token Metadata
- ja: トークンメタデータ
- related: [ERC-721, ERC-1155, JSON Schema]
- auto_added: 2026-11-11
- auto_source_topic_id: 30339
- auto_source_url: https://ethereum-magicians.org/t/erc-8495-token-metadata-json-schema/30339
- desc: |
  ERC-721やERC-1155などのNFTやトークンに付随する情報（名前、説明、画像など）を記述したJSONドキュメントです。ウォレットやマーケットプレイスでの表示方法の統一性を図るため、そのスキーマが標準化されます。

## onchain: URI scheme
- ja: onchain: URIスキーム
- related: [ERC-8048, ERC-8049, URI schemes]
- auto_added: 2026-11-11
- auto_source_topic_id: 30339
- auto_source_url: https://ethereum-magicians.org/t/erc-8495-token-metadata-json-schema/30339
- desc: |
  トークンメタデータ内で、画像などのフィールドがブロックチェーン上の特定の値（ERC-8048やERC-8049で定義されたもの）を直接参照できるように提案されているURIスキームです。オフチェーンのデータに依存せず、オンチェーンで完結するメタデータの参照を可能にします。

## tokenURI
- ja: tokenURI (関数)
- related: [ERC-721, Token Metadata, uri]
- auto_added: 2026-11-11
- auto_source_topic_id: 30339
- auto_source_url: https://ethereum-magicians.org/t/erc-8495-token-metadata-json-schema/30339
- desc: |
  ERC-721標準で定義されている関数で、特定のトークンIDに関連付けられたメタデータ（通常はJSON形式）のURIを返します。このURIは、トークンの名前、説明、画像などの詳細情報を提供します。

## Data URI
- ja: Data URI (トークンメタデータにおける)
- related: [Token Metadata, URI schemes]
- auto_added: 2026-11-11
- auto_source_topic_id: 30339
- auto_source_url: https://ethereum-magicians.org/t/erc-8495-token-metadata-json-schema/30339
- desc: |
  トークンメタデータ内で、データを直接URIに埋め込む形式です。特にJSONデータを含む場合、`#`文字のエンコード問題やBase64エンコードの推奨など、クライアントでの解釈に関する特定の課題が議論されています。

## Versioned Opcodes
- ja: バージョン付きオペコード
- aliases: [V2 opcode set]
- related: [opcode, gas schedule, EIP-8488, DELEGATECALL_V2]
- auto_added: 2026-11-11
- auto_source_topic_id: 30332
- auto_source_url: https://ethereum-magicians.org/t/eip-8488-versioned-opcodes-for-gas-repricing/30332
- desc: |
  EthereumのEVMオペコードにバージョンを導入する提案。これにより、新しいコントラクトには更新されたガススケジュールを適用しつつ、既存のコントラクトはレガシーなガススケジュールを維持できる。EIP-8488で提案されている。

## Gas Repricing
- ja: ガス再価格設定
- aliases: [forward-compatible gas repricing]
- related: [gas schedule, opcode, EIP-8488]
- auto_added: 2026-11-11
- auto_source_topic_id: 30332
- auto_source_url: https://ethereum-magicians.org/t/eip-8488-versioned-opcodes-for-gas-repricing/30332
- desc: |
  Ethereumトランザクションのガスコストを調整するプロセス。EIP-8488では、バージョン付きオペコードを通じて、将来のガス価格変更に互換性を持たせる方法が提案されている。これにより、既存のコントラクトに影響を与えずに新しいガススケジュールを導入できる。

## maxFeePerBlobGas
- ja: maxFeePerBlobGas (ブロブガス最大手数料)
- related: [blob, EIP-4844, transaction]
- auto_added: 2026-11-11
- auto_source_topic_id: 30331
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-38-november-16-2026/30331
- desc: |
  EIP-4844で導入されたトランザクションフィールドで、ブロブのデータに支払う意思のある1ガス単位あたりの最大手数料を指定します。この値は、ブロブのデータ利用に対する優先順位付けと料金設定に使用されます。

## fork boundaries
- ja: フォーク境界
- related: [fork, network upgrade, hard fork]
- auto_added: 2026-11-11
- auto_source_topic_id: 30331
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-38-november-16-2026/30331
- desc: |
  Ethereumネットワークのアップグレード（フォーク）が有効になる特定のブロック番号またはエポックを指します。これらの境界は、プロトコルの変更が適用される時点を定義し、クライアントの同期と互換性にとって重要です。

## Key Publisher
- ja: 鍵発行者
- related: [LUCID, Key Release Optionality]
- auto_added: 2026-11-11
- auto_source_topic_id: 30330
- auto_source_url: https://ethereum-magicians.org/t/eip-8491-lucid-key-publisher-priority-lists/30330
- desc: |
  LUCIDプロトコルにおいて、鍵のリリースに関するオプション性を持つエンティティ。EIP-8491では、バリデータによって管理される優先リストに含めることで、そのオプション性がトランザクション実行に与える影響を軽減する。

## Key Publisher Priority List
- ja: 鍵発行者優先リスト
- related: [Key Publisher, LUCID, Sealed Transactions]
- auto_added: 2026-11-11
- auto_source_topic_id: 30330
- auto_source_url: https://ethereum-magicians.org/t/eip-8491-lucid-key-publisher-priority-lists/30330
- desc: |
  EIP-8491で導入される、バリデータによって管理される鍵発行者のリスト。このリストに含まれる鍵発行者を利用するトランザクションは、他の確定済みトランザクションよりも先に実行される。

## Sealed Transactions
- ja: 確定済みトランザクション（封印済みトランザクション）
- related: [Key Publisher Priority List, MEV]
- auto_added: 2026-11-11
- auto_source_topic_id: 30330
- auto_source_url: https://ethereum-magicians.org/t/eip-8491-lucid-key-publisher-priority-lists/30330
- desc: |
  特定の条件の下で確定または封印されたトランザクション。EIP-8491の文脈では、鍵発行者優先リストに含まれるトランザクションが、これらのトランザクションよりも先に実行されることで、鍵リリースのオプション性による影響を軽減する。

## Key Release Optionality
- ja: 鍵リリースオプション性
- related: [Key Publisher, LUCID]
- auto_added: 2026-11-11
- auto_source_topic_id: 30330
- auto_source_url: https://ethereum-magicians.org/t/eip-8491-lucid-key-publisher-priority-lists/30330
- desc: |
  鍵発行者が鍵をリリースするタイミングや方法について持つ選択権。EIP-8491は、このオプション性がトランザクションの実行順序に与える影響を軽減することを目的としている。

## Institution-Managed User Payment Ledger
- ja: 機関管理型ユーザー決済台帳
- related: [ERC-8494, Payment Network]
- auto_added: 2026-11-11
- auto_source_topic_id: 30329
- auto_source_url: https://ethereum-magicians.org/t/erc-8494-institution-managed-user-payment-ledger/30329
- desc: |
  ERC-8494で提案されている、機関が管理するユーザーのデビットとクレジットを記録するための台帳。資金決済とは独立して、支出能力の強制と会計期間の確定を行います。

## Account Period
- ja: 会計期間
- related: [Institution-Managed User Payment Ledger, Rollup (ledger operation), User-Period Identifier]
- auto_added: 2026-11-11
- auto_source_topic_id: 30329
- auto_source_url: https://ethereum-magicians.org/t/erc-8494-institution-managed-user-payment-ledger/30329
- desc: |
  ERC-8494の機関管理型ユーザー決済台帳において、ユーザーの取引記録を区切る期間。この期間は「ロールアップ」操作によって確定され、次の期間へと進みます。

## Limit Baseline
- ja: 制限基準値
- related: [Spending Capacity, Institution-Managed User Payment Ledger]
- auto_added: 2026-11-11
- auto_source_topic_id: 30329
- auto_source_url: https://ethereum-magicians.org/t/erc-8494-institution-managed-user-payment-ledger/30329
- desc: |
  ERC-8494の機関管理型ユーザー決済台帳における、アカウントの利用可能残高を計算するための基準値。`addLimit`や`subLimit`操作によって調整され、`rollup`操作によって現在の利用可能残高が新たな基準値として設定されます。

## Controlled Entry Point
- ja: 制御されたエントリーポイント
- related: [Institution-Managed User Payment Ledger, Authorization Policy]
- auto_added: 2026-11-11
- auto_source_topic_id: 30329
- auto_source_url: https://ethereum-magicians.org/t/erc-8494-institution-managed-user-payment-ledger/30329
- desc: |
  ERC-8494の機関管理型ユーザー決済台帳において、外部プロトコルが台帳にエントリを記録する際の信頼境界を指します。このエントリーポイントは、各エントリが一度だけ発行されることを保証する役割を担います。

## gas invariants
- ja: ガス不変量
- related: [Gas Repricing, invariant]
- auto_added: 2026-11-11
- auto_source_topic_id: 30326
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-103-november-16-2026/30326
- desc: |
  Ethereumのガス消費メカニズムにおいて、システムの健全性や予測可能性を保証するために維持されるべき不変の特性や条件を指します。特にガス料金再設定の提案（例: EIP-8037）の文脈で、その影響を評価し検証する際に重要となります。

## immutables
- ja: イミュータブル（不変変数）
- related: [runtime bytecode, solc]
- auto_added: 2026-11-11
- auto_source_topic_id: 30318
- auto_source_url: https://ethereum-magicians.org/t/checking-that-a-deployed-contract-still-runs-the-audited-commit/30318
- desc: |
  Solidityスマートコントラクトにおいて、デプロイ時に一度だけ設定され、その後変更できない変数のこと。コントラクトのランタイムバイトコードに直接値が書き込まれるため、バイトコード比較時に特別な処理が必要となる。

## solc
- ja: solc（ソリディティコンパイラ）
- related: [EVM, Solidity, bytecode]
- auto_added: 2026-11-11
- auto_source_topic_id: 30318
- auto_source_url: https://ethereum-magicians.org/t/checking-that-a-deployed-contract-still-runs-the-audited-commit/30318
- desc: |
  Solidity言語で書かれたスマートコントラクトをEVMバイトコードにコンパイルするためのコマンドラインコンパイラ。コンパイル設定（バージョン、オプティマイザ設定など）がバイトコードの生成に影響する。

## Sourcify
- ja: Sourcify（ソーシファイ）
- related: [verified badge, bytecode, metadata]
- auto_added: 2026-11-11
- auto_source_topic_id: 30318
- auto_source_url: https://ethereum-magicians.org/t/checking-that-a-deployed-contract-still-runs-the-audited-commit/30318
- desc: |
  イーサリアムなどのEVM互換ブロックチェーンにデプロイされたスマートコントラクトのソースコードを検証し、公開するためのサービス。コンパイルされたバイトコードと提供されたソースコードが一致するかを確認し、その一致度合い（完全一致か部分一致か）を示す。

## beacon slot
- ja: ビーコンスロット
- related: [proxy, EIP-1967, implementation slot]
- auto_added: 2026-11-11
- auto_source_topic_id: 30318
- auto_source_url: https://ethereum-magicians.org/t/checking-that-a-deployed-contract-still-runs-the-audited-commit/30318
- desc: |
  ビーコンプロキシにおいて、そのプロキシが参照する実装コントラクトのアドレスを格納するために使用される特定のストレージスロット。このスロットが指すビーコンコントラクトをアップグレードすることで、そのビーコンを参照する全てのプロキシの実装を一括で変更できる。

## DiamondCut
- ja: DiamondCut（ダイアモンドカット）
- related: [Diamond, facet list, upgradeable contract]
- auto_added: 2026-11-11
- auto_source_topic_id: 30318
- auto_source_url: https://ethereum-magicians.org/t/checking-that-a-deployed-contract-still-runs-the-audited-commit/30318
- desc: |
  Diamond標準（EIP-2535）において、Diamondコントラクトのファセット（機能モジュール）を追加、削除、または置換する操作。この操作は、Diamondコントラクトのアップグレードメカニズムの核となる。

## one-dimensional fee market
- ja: 一次元手数料市場
- related: [EIP-1559, separate metering]
- auto_added: 2026-11-13
- auto_source_topic_id: 26244
- auto_source_url: https://ethresear.ch/t/more-meters-or-more-prices-one-vs-multi-dimensional-fee-mechanisms-on-ethereum/26244
- desc: |
  EthereumのEIP-1559で導入された手数料メカニズム。単一のガス価格に基づいてトランザクション費用を決定し、ブロックの利用率に応じて基本手数料を調整する。

## separate metering
- ja: 個別計測
- related: [one-dimensional fee market, separate pricing]
- auto_added: 2026-11-13
- auto_source_topic_id: 26244
- auto_source_url: https://ethresear.ch/t/more-meters-or-more-prices-one-vs-multi-dimensional-fee-mechanisms-on-ethereum/26244
- desc: |
  ブロックチェーンのリソース（例: 実行ガス、データガス）を個別に計測するが、単一の基本手数料で価格設定するアプローチ。リソースの利用状況を把握できるが、価格調整は一元的に行われる。

## separate pricing
- ja: 個別価格設定
- related: [multidimensional fee market, separate metering]
- auto_added: 2026-11-13
- auto_source_topic_id: 26244
- auto_source_url: https://ethresear.ch/t/more-meters-or-more-prices-one-vs-multi-dimensional-fee-mechanisms-on-ethereum/26244
- desc: |
  ブロックチェーンのリソース（例: 実行ガス、データガス）を個別に計測し、それぞれに独立した価格を設定するアプローチ。リソースごとの需要と供給に基づいて価格が決定され、より効率的な市場メカニズムを目指す。

## target-to-limit ratio
- ja: 目標対制限比率
- related: [EIP-1559, gas limit, gas target]
- auto_added: 2026-11-13
- auto_source_topic_id: 26244
- auto_source_url: https://ethresear.ch/t/more-meters-or-more-prices-one-vs-multi-dimensional-fee-mechanisms-on-ethereum/26244
- desc: |
  EIP-1559ベースの手数料メカニズムにおいて、ブロックの目標ガス使用量と最大ガス制限の比率。この比率が高いほど、ブロックが目標を超過する余地が少なくなり、混雑度が高まる可能性がある。

## Atomic Ownership Blockchains
- ja: アトミック・オーナーシップ・ブロックチェーン（AOB）
- aliases: [AOB]
- auto_added: 2026-11-13
- auto_source_topic_id: 26242
- auto_source_url: https://ethresear.ch/t/multi-dimensional-decentralization-metrics-and-an-open-question-on-first-broadcast-double-spend-rules/26242
- desc: |
  各アトミック・オブジェクトが独自のチェーンを持ち、現在の所有者のみが書き込み可能なブロックチェーンアーキテクチャ。二重支払いを防ぐための独自のルールセットを持つ。

## Consensus dependency scope
- ja: コンセンサス依存スコープ
- related: [decentralization metrics, Nakamoto coefficient]
- auto_added: 2026-11-13
- auto_source_topic_id: 26242
- auto_source_url: https://ethresear.ch/t/multi-dimensional-decentralization-metrics-and-an-open-question-on-first-broadcast-double-spend-rules/26242
- desc: |
  ブロックチェーンアーキテクチャの分散化度合いを評価するための次元の一つ。特定のトランザクションをファイナライズするために、そのトランザクションと無関係な参加者からの合意が必要かどうかを示す。

## double-spend rule
- ja: 二重支払いルール
- related: [double-spending, payment finality]
- auto_added: 2026-11-13
- auto_source_topic_id: 26242
- auto_source_url: https://ethresear.ch/t/multi-dimensional-decentralization-metrics-and-an-open-question-on-first-broadcast-double-spend-rules/26242
- desc: |
  ブロックチェーンシステムにおいて、二重支払いの試みを検出・解決するためのメカニズムやポリシー。どのトランザクションが有効であるかを決定する基準を定める。

## atomic object
- ja: アトミック・オブジェクト
- related: [Atomic Ownership Blockchains]
- auto_added: 2026-11-13
- auto_source_topic_id: 26242
- auto_source_url: https://ethresear.ch/t/multi-dimensional-decentralization-metrics-and-an-open-question-on-first-broadcast-double-spend-rules/26242
- desc: |
  Atomic Ownership Blockchains (AOB) における基本的な構成要素。それぞれが独自のチェーンを持ち、そのチェーンは現在の所有者によってのみ書き込み可能である。

## First broadcast wins
- ja: 最初ブロードキャスト優先ルール
- related: [double-spend rule, broadcast time]
- auto_added: 2026-11-13
- auto_source_topic_id: 26242
- auto_source_url: https://ethresear.ch/t/multi-dimensional-decentralization-metrics-and-an-open-question-on-first-broadcast-double-spend-rules/26242
- desc: |
  二重支払いが発生した場合に、最初にネットワークにブロードキャストされたトランザクションが有効であると見なされるポリシー。Atomic Ownership Blockchains (AOB) の二重支払いルールの一部として提案されている。

## shielded payment
- ja: シールド支払い
- related: [zero-knowledge proof, privacy]
- auto_added: 2026-11-13
- auto_source_topic_id: 26239
- auto_source_url: https://ethresear.ch/t/seam-verifying-zcash-headers-on-base-with-eip-152-and-proving-shielded-payments-without-linking-the-chains/26239
- desc: |
  送信者、受信者、取引金額などの詳細がゼロ知識証明によって秘匿されるプライベートな支払い。Zcashなどのプライバシーコインで利用され、ユーザーの金融プライバシーを保護します。

## FlyClient-style light client
- ja: FlyClient型ライトクライアント
- aliases: [FlyClient]
- related: [light client, Merkle proof]
- auto_added: 2026-11-13
- auto_source_topic_id: 26239
- auto_source_url: https://ethresear.ch/t/seam-verifying-zcash-headers-on-base-with-eip-152-and-proving-shielded-payments-without-linking-the-chains/26239
- desc: |
  ブロックヘッダーのMerkleツリーを利用して、少数のブロックヘッダーのみをダウンロードすることでチェーンの正当性を検証するライトクライアントの一種。効率的な検証を可能にし、リソースの少ないデバイスでの利用に適しています。

## sampled proof
- ja: サンプリング証明
- related: [data availability sampling, zero-knowledge proof]
- auto_added: 2026-11-13
- auto_source_topic_id: 26239
- auto_source_url: https://ethresear.ch/t/seam-verifying-zcash-headers-on-base-with-eip-152-and-proving-shielded-payments-without-linking-the-chains/26239
- desc: |
  大量のデータ全体を検証する代わりに、その一部をランダムにサンプリングして検証することで、全体の正当性を確率的に保証する証明手法。データ可用性サンプリング（DAS）などで利用され、検証コストを削減します。

## PoW-chain relay on EVM chains
- ja: EVMチェーン上のPoWチェーンリレー
- related: [bridge, light client, EVM]
- auto_added: 2026-11-13
- auto_source_topic_id: 26239
- auto_source_url: https://ethresear.ch/t/seam-verifying-zcash-headers-on-base-with-eip-152-and-proving-shielded-payments-without-linking-the-chains/26239
- desc: |
  プルーフ・オブ・ワーク（PoW）ベースのブロックチェーンのヘッダーをEVM互換チェーン上で検証し、そのチェーンの状態をEVMチェーンに中継するシステム。クロスチェーンの信頼性を確立し、異なるブロックチェーン間の相互運用性を実現します。

## Elastic Ethereum
- ja: エラスティック・イーサリアム（Elastic Ethereum）
- related: [Congestion Collapse, Pipelining, Batching, Stable Control]
- auto_added: 2026-11-13
- auto_source_topic_id: 26236
- auto_source_url: https://ethresear.ch/t/elastic-ethereum/26236
- desc: |
  Ethereumの容量を動的に調整し、需要と供給に応じてスケールアップ・ダウンする設計思想。輻輳崩壊を防ぎ、ネットワークの安定性と効率性を向上させることを目指す。

## Work in Flight
- ja: 処理中の作業（Work in Flight）
- related: [Mempool, Available Chain, Finality]
- auto_added: 2026-11-13
- auto_source_topic_id: 26236
- auto_source_url: https://ethresear.ch/t/elastic-ethereum/26236
- desc: |
  システムが処理を開始したが、まだ完了しておらず、失われる可能性のある作業。Ethereumの文脈では、mempool内の未処理トランザクションや、ファイナリティ前のブロックチェーン上のブロックを指す。

## Available Chain
- ja: 利用可能なチェーン（Available Chain）
- related: [Mempool, Finality, Work in Flight, Decoupled Consensus]
- auto_added: 2026-11-13
- auto_source_topic_id: 26236
- auto_source_url: https://ethresear.ch/t/elastic-ethereum/26236
- desc: |
  ブロックが構築された後、ファイナリティが確定するまでの間のブロックチェーンの状態。現在のEthereumではブロックのツリー構造、将来の設計ではDAGとして扱われる可能性があり、未確定の作業（work in flight）が存在する領域。

## Stable Control
- ja: 安定制御（Stable Control）
- related: [Pipelining, Batching, Elastic Ethereum]
- auto_added: 2026-11-13
- auto_source_topic_id: 26236
- auto_source_url: https://ethresear.ch/t/elastic-ethereum/26236
- desc: |
  パイプライン化され、バッチ処理されたシステムをバランスの取れた状態に保つための制御メカニズム。システムの弾力的な容量調整を可能にし、輻輳崩壊を防ぐ上で重要となる。

## Organic Prover Killers
- ja: オーガニック・プロバー・キラー（Organic Prover Killers）
- related: [Execution Proofs, ZK Proofs, Prover]
- auto_added: 2026-11-13
- auto_source_topic_id: 26236
- auto_source_url: https://ethresear.ch/t/elastic-ethereum/26236
- desc: |
  メインネット上で発見された、ガス消費量に比して証明生成（proving）に非常に長い時間を要するブロック。特定のトランザクションパターンや複雑な計算が原因で、プロバーのリソースを過剰に消費する。

## post-quantum signature aggregation
- ja: 量子耐性署名集約 (ポスト量子署名集約)
- related: [post-quantum cryptography, BLS signatures, leanVM]
- auto_added: 2026-11-13
- auto_source_topic_id: 30367
- auto_source_url: https://ethereum-magicians.org/t/eip-draft-run-leanvm-aggregation-in-shadow-mode-alongside-bls-until-pq-ai-day/30367
- desc: |
  量子コンピュータの脅威に耐えうる署名方式を用いて、複数の署名を単一の集約署名にまとめる技術。Ethereumの将来のセキュリティを確保するために、BLS署名に代わるものとして研究されている。

## shadow mode
- ja: シャドウモード
- related: [mainnet, hard fork, leanVM]
- auto_added: 2026-11-13
- auto_source_topic_id: 30367
- auto_source_url: https://ethereum-magicians.org/t/eip-draft-run-leanvm-aggregation-in-shadow-mode-alongside-bls-until-pq-ai-day/30367
- desc: |
  新しいコードやプロトコル変更を本番環境（メインネット）で実行するが、その結果がコンセンサスに影響を与えない運用モード。これにより、実際の負荷の下でコードをテストし、バグを特定しながら、ネットワークのセキュリティリスクを回避できる。

## PQ/AI day
- ja: 量子コンピュータ/AI脅威到来日
- related: [post-quantum cryptography, AI-assisted cryptanalysis, quantum computer]
- auto_added: 2026-11-13
- auto_source_topic_id: 30367
- auto_source_url: https://ethereum-magicians.org/t/eip-draft-run-leanvm-aggregation-in-shadow-mode-alongside-bls-until-pq-ai-day/30367
- desc: |
  量子コンピュータまたはAIによる暗号解読技術が既存の暗号方式（例: BLS署名）を安全でなくする時点を指す。Ethereumがこの脅威に備え、量子耐性のある署名方式へ移行する必要がある期限として認識されている。

## AI-assisted cryptanalysis
- ja: AI支援型暗号解読
- related: [cryptanalysis, PQ/AI day, quantum computer]
- auto_added: 2026-11-13
- auto_source_topic_id: 30367
- auto_source_url: https://ethereum-magicians.org/t/eip-draft-run-leanvm-aggregation-in-shadow-mode-alongside-bls-until-pq-ai-day/30367
- desc: |
  人工知能（AI）技術を用いて、既存の暗号アルゴリズムの脆弱性を分析し、解読を試みるプロセス。量子コンピュータと並び、現在のブロックチェーンのセキュリティを脅かす可能性のある新たな脅威として認識されている。

## Lindell 2-of-2 MPC signing
- ja: リンデル2-of-2 MPC署名 (Lindell 2-of-2 Multi-Party Computation Signing)
- aliases: [Lindell 2-of-2 MPC, Lindell signing protocol, two-party ECDSA protocol]
- related: [Multi-Party Computation, ECDSA, private share, joint signing key]
- auto_added: 2026-11-13
- auto_source_topic_id: 30364
- auto_source_url: https://ethereum-magicians.org/t/a-2-of-2-mpc-wallet-with-qr-setup-and-nfc-signing/30364
- desc: |
  2つのデバイスがそれぞれ秘密鍵のシェアを保持し、完全な秘密鍵を再構築することなく共同でECDSA署名を生成するプロトコル。いずれか一方のデバイスが侵害されても単独で署名権限を得られないセキュリティを提供する。

## QR-only initialization
- ja: QRコードのみによる初期化
- aliases: [QR setup]
- related: [pairing fingerprint, communication keys]
- auto_added: 2026-11-13
- auto_source_topic_id: 30364
- auto_source_url: https://ethereum-magicians.org/t/a-2-of-2-mpc-wallet-with-qr-setup-and-nfc-signing/30364
- desc: |
  ウォレットのセットアッププロセスにおいて、秘密鍵の生成やデバイス間の信頼確立を、双方向QRコードの交換のみで行う方式。NFCリーダーなどの第三者を介さずに安全な初期設定を可能にする。

## Encrypted NFC communication
- ja: 暗号化されたNFC通信
- aliases: [NFC communication]
- related: [NFC reader, authenticated encryption]
- auto_added: 2026-11-13
- auto_source_topic_id: 30364
- auto_source_url: https://ethereum-magicians.org/t/a-2-of-2-mpc-wallet-with-qr-setup-and-nfc-signing/30364
- desc: |
  コンピュータと電話間で、NFC（近距離無線通信）を介して認証・暗号化されたメッセージを交換する通信方式。ウォレットの署名プロトコルにおいて、安全なメッセージ伝送路として利用される。

## Approval boundary
- ja: 承認境界
- related: [2-of-2 MPC, transaction review]
- auto_added: 2026-11-13
- auto_source_topic_id: 30364
- auto_source_url: https://ethereum-magicians.org/t/a-2-of-2-mpc-wallet-with-qr-setup-and-nfc-signing/30364
- desc: |
  複数デバイスが関与する署名プロトコルにおいて、各デバイスが独立してトランザクションの内容をレビューし、承認または拒否する権限を持つセキュリティ上の概念。いずれか一方のデバイスが侵害されても、もう一方のデバイスが不正な署名を阻止できる。

## Private share
- ja: 秘密シェア
- aliases: [secret contribution]
- related: [Multi-Party Computation, joint signing key]
- auto_added: 2026-11-13
- auto_source_topic_id: 30364
- auto_source_url: https://ethereum-magicians.org/t/a-2-of-2-mpc-wallet-with-qr-setup-and-nfc-signing/30364
- desc: |
  マルチパーティ計算（MPC）プロトコルにおいて、完全な秘密鍵を構成する断片の一つ。各参加者が自身の秘密シェアを保持し、他の参加者に開示することなく共同で計算を行う。

## pqai27
- ja: pqai27 (ポスト量子・ポストAI 2027年目標)
- related: [post-quantum, post-AI, pqai-ready, pqai-scaled]
- auto_added: 2026-11-13
- auto_source_topic_id: 30351
- auto_source_url: https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351
- desc: |
  Ethereumが2027年までにポスト量子暗号とポストAIの脅威に対応することを目指す目標年。これにより、Ethereumのセキュリティと信頼性を将来にわたって確保する。

## post-AI
- ja: ポストAI (post-AI)
- aliases: [pai]
- related: [post-quantum, pqai27, client diversity, formal verification]
- auto_added: 2026-11-13
- auto_source_topic_id: 30351
- auto_source_url: https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351
- desc: |
  AIの能力向上による脅威（数学的問題の解決、ソフトウェア脆弱性の発見など）に対応したEthereumの状態を指す。暗号の仮定を最小限にし、クライアントをフロンティアモデルに対して強化することを含む。

## frontier model
- ja: フロンティアモデル
- related: [post-AI, AI capabilities]
- auto_added: 2026-11-13
- auto_source_topic_id: 30351
- auto_source_url: https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351
- desc: |
  OpenAIの内部モデルのように、高度なAI能力を持つモデルを指す。これらのモデルは、数学的問題を解決したり、ソフトウェアの脆弱性を大規模に発見したりする能力を持ち、ブロックチェーンのセキュリティに新たな脅威をもたらす可能性がある。

## Gasper
- ja: Gasper (ギャスパー)
- related: [LMD-GHOST, Casper FFG, consensus protocol, decoupled consensus]
- auto_added: 2026-11-13
- auto_source_topic_id: 30351
- auto_source_url: https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351
- desc: |
  Ethereumのコンセンサス層で現在使用されているコンセンサスプロトコル。LMD-GHOSTとCasper FFGを組み合わせたもので、ブロックのファイナリティとチェーンの選択を管理する。

## ERC-8048
- ja: ERC-8048
- related: [Onchain URI Scheme, ERC-8049, metadata contract]
- auto_added: 2026-11-13
- auto_source_topic_id: 30344
- auto_source_url: https://ethereum-magicians.org/t/erc-8493-onchain-uri-scheme/30344
- desc: |
  オンチェーンメタデータをキーと値のペアとして保存するためのEthereum改善提案。ERC-8493のオンチェーンURIスキームが参照するメタデータ取得方法の一つを定義し、特定のトークンIDに関連するメタデータを提供する。

## ERC-8049
- ja: ERC-8049
- related: [Onchain URI Scheme, ERC-8048, metadata contract]
- auto_added: 2026-11-13
- auto_source_topic_id: 30344
- auto_source_url: https://ethereum-magicians.org/t/erc-8493-onchain-uri-scheme/30344
- desc: |
  コントラクトレベルのオンチェーンメタデータをキーと値のペアとして保存するためのEthereum改善提案。ERC-8493のオンチェーンURIスキームが参照するメタデータ取得方法の一つを定義し、コントラクト全体に共通のメタデータを提供する。

## contractURI
- ja: contractURI
- related: [tokenURI, Onchain URI Scheme, ERC-8049]
- auto_added: 2026-11-13
- auto_source_topic_id: 30344
- auto_source_url: https://ethereum-magicians.org/t/erc-8493-onchain-uri-scheme/30344
- desc: |
  コントラクト自体に関連付けられたメタデータURIを返すために使用される関数。ERC-8493のオンチェーンURIスキームが参照するメタデータ取得方法の一つとして言及されており、コントラクト全体の情報を指し示す。

## PQ Consensus Layer
- ja: PQコンセンサスレイヤー (Post-Quantum Consensus Layer)
- aliases: [Post-Quantum Consensus Layer]
- related: [Post-Quantum, Consensus Layer]
- auto_added: 2026-11-14
- auto_source_topic_id: 30379
- auto_source_url: https://ethereum-magicians.org/t/pq-cl-breakout-1-november-17-2026/30379
- desc: |
  量子コンピュータによる攻撃に耐性を持つように設計されたイーサリアムのコンセンサスレイヤー。将来の量子脅威に備え、暗号プリミティブのアップグレードやプロトコルの変更が検討されている。

## Hash-Based Key Derivation
- ja: ハッシュベース鍵導出 (HBKD)
- aliases: [HBKD]
- related: [BIP-39, Post-quantum cryptography, Hash-based signatures]
- auto_added: 2026-11-14
- auto_source_topic_id: 30375
- auto_source_url: https://ethereum-magicians.org/t/erc-8499-hash-based-key-derivation-from-bip-39/30375
- desc: |
  BIP-39ニーモニックフレーズから、ポスト量子暗号で用いられるハッシュベース署名スキーム（例: SPHINCS+, SLH-DSA）の鍵を導出するための標準化されたプロセス。異なるウォレット間での鍵の互換性と復元性を確保することを目的とします。

## Post-quantum keys
- ja: ポスト量子鍵
- related: [Post-quantum cryptography, Hash-based signatures]
- auto_added: 2026-11-14
- auto_source_topic_id: 30375
- auto_source_url: https://ethereum-magicians.org/t/erc-8499-hash-based-key-derivation-from-bip-39/30375
- desc: |
  量子コンピュータによる攻撃に対して安全であると設計された暗号鍵。既存の楕円曲線暗号などが量子コンピュータによって破られる可能性に備え、Ethereumのようなブロックチェーンシステムで将来的に採用が検討されています。

## Hardened child
- ja: ハード化された子鍵
- related: [BIP-32, Hierarchical Deterministic Wallet]
- auto_added: 2026-11-14
- auto_source_topic_id: 30375
- auto_source_url: https://ethereum-magicians.org/t/erc-8499-hash-based-key-derivation-from-bip-39/30375
- desc: |
  BIP-32階層的決定性ウォレットにおいて、親の公開鍵から導出できない子鍵。親の秘密鍵からのみ導出されるため、親の公開鍵が漏洩しても、ハード化された子鍵の秘密鍵は安全に保たれます。

## Stateless key
- ja: ステートレス鍵
- related: [Stateful key, Hash-based signatures, Post-quantum keys]
- auto_added: 2026-11-14
- auto_source_topic_id: 30375
- auto_source_url: https://ethereum-magicians.org/t/erc-8499-hash-based-key-derivation-from-bip-39/30375
- desc: |
  署名プロセスにおいて、以前の署名に関する状態情報を保持する必要がない暗号鍵。ハッシュベース署名スキームの一部（例: SLH-DSA）で用いられ、鍵の管理が比較的容易です。

## Stateful key
- ja: ステートフル鍵
- related: [Stateless key, Hash-based signatures, Post-quantum keys, One-time key]
- auto_added: 2026-11-14
- auto_source_topic_id: 30375
- auto_source_url: https://ethereum-magicians.org/t/erc-8499-hash-based-key-derivation-from-bip-39/30375
- desc: |
  署名プロセスにおいて、以前の署名に関する状態情報（例: 使用済みワンタイム署名鍵のインデックス）を保持し、更新する必要がある暗号鍵。ハッシュベース署名スキームの一部（例: WOTS, XMSS）で用いられ、状態管理の複雑さが伴います。

## Block-Level Access Lists
- ja: ブロックレベルアクセスリスト (BAL)
- aliases: [BAL]
- related: [Code Reads, code_hash, AccountChanges]
- auto_added: 2026-11-14
- auto_source_topic_id: 30354
- auto_source_url: https://ethereum-magicians.org/t/eip-8496-code-reads-in-block-level-access-lists/30354
- desc: |
  ブロックが読み取るプリブロック状態のすべての要素をリストアップするメカニズム。ステートレスな実行や証明入力の構築に利用され、EIP-8496ではコードの読み取りも含まれるようになる。

## Code Reads
- ja: コード読み取り
- related: [Block-Level Access Lists, code_hash, pre-block bytecode]
- auto_added: 2026-11-14
- auto_source_topic_id: 30354
- auto_source_url: https://ethereum-magicians.org/t/eip-8496-code-reads-in-block-level-access-lists/30354
- desc: |
  ブロックの実行中にアカウントのバイトコードが読み取られること。EIP-8496は、このコード読み取りをブロックレベルアクセスリストに明示的に含めることで、ステートレスな実行や証明の完全性を向上させる。

## AccountChanges
- ja: アカウント変更
- related: [EIP-7928, code_hash, Block-Level Access Lists]
- auto_added: 2026-11-14
- auto_source_topic_id: 30354
- auto_source_url: https://ethereum-magicians.org/t/eip-8496-code-reads-in-block-level-access-lists/30354
- desc: |
  EIP-7928で定義される、ブロック実行によって発生するアカウントの状態変更を記述するエントリ。EIP-8496により、このエントリに`code_hash`が追加され、コードの読み取りも記録されるようになる。

## EIP-7928
- ja: EIP-7928
- related: [AccountChanges, EIP-8496, Block-Level Access Lists]
- auto_added: 2026-11-14
- auto_source_topic_id: 30354
- auto_source_url: https://ethereum-magicians.org/t/eip-8496-code-reads-in-block-level-access-lists/30354
- desc: |
  `AccountChanges`エントリを定義するEthereum Improvement Proposal。EIP-8496はこのEIPを拡張し、`code_hash`要素を追加することで、ブロックレベルアクセスリストにおけるコード読み取りの追跡を可能にする。

## Stateful Error-Caching Attack
- ja: ステートフル・エラーキャッシュ攻撃
- related: [Tier-1 revocation]
- auto_added: 2026-11-15
- auto_source_topic_id: 30397
- auto_source_url: https://ethereum-magicians.org/t/update-patching-the-stateful-tier-1-error-caching-vulnerability-via-half-radius-i-entropy-new-ethereum-2-0-use-cases/30397
- desc: |
  以前に認証されたノードが、取り消し後に静的ベースラインエラーベクトルをローカルにキャッシュし、それを利用して新しいフレームからエラーを減算することで、隔離を回避する攻撃。

## Half-Radius Blind Noise
- ja: 半径ブラインドノイズ (Half-Radius Blind Noise)
- aliases: [Ephemeral Half-Radius Blind Noise, ξ_i-Entropy]
- related: [decoding radius, Berlekamp–Massey]
- auto_added: 2026-11-15
- auto_source_topic_id: 30397
- auto_source_url: https://ethereum-magicians.org/t/update-patching-the-stateful-tier-1-error-caching-vulnerability-via-half-radius-i-entropy-new-ethereum-2-0-use-cases/30397
- desc: |
  アクティブなTier-1隔離中にブロードキャスターが注入する、フレーム固有のスパースノイズベクトル。デコード半径の半分を厳密に超える重みを持つことで、キャッシュされたエラーベクトルによる攻撃を防ぐ。

## Monolithic KEM
- ja: モノリシックKEM (Monolithic KEM)
- related: [KEM]
- auto_added: 2026-11-15
- auto_source_topic_id: 30397
- auto_source_url: https://ethereum-magicians.org/t/update-patching-the-stateful-tier-1-error-caching-vulnerability-via-half-radius-i-entropy-new-ethereum-2-0-use-cases/30397
- desc: |
  外部ヘッダーオーバーヘッドなしで、192バイトのKEMタプル全体を吸収する鍵カプセル化メカニズム。非系統的MDSパンクチャリング防御と組み合わせて使用される。

## Non-Systematic MDS Puncturing
- ja: 非系統的MDSパンクチャリング (Non-Systematic MDS Puncturing)
- related: [MDS code, erasure-puncturing adversary]
- auto_added: 2026-11-15
- auto_source_topic_id: 30397
- auto_source_url: https://ethereum-magicians.org/t/update-patching-the-stateful-tier-1-error-caching-vulnerability-via-half-radius-i-entropy-new-ethereum-2-0-use-cases/30397
- desc: |
  コード次元を上げて、イレイジャーパンクチャリング攻撃者に対して十分なセキュリティマージンを確保しつつ、モノリシックKEMタプルを吸収するための防御メカニズム。

## Base-3 carry avalanche
- ja: 基数3桁上げ連鎖 (Base-3 carry avalanche)
- related: [homomorphic aggregation]
- auto_added: 2026-11-15
- auto_source_topic_id: 30397
- auto_source_url: https://ethereum-magicians.org/t/update-patching-the-stateful-tier-1-error-caching-vulnerability-via-half-radius-i-entropy-new-ethereum-2-0-use-cases/30397
- desc: |
  属性ゲート付き暗号化Mempoolにおいて、閾値委員会が復号する前に、共謀するリレーがペイロードのホモモルフィック集約を試みた際に発生する、リード・ソロモンシンボルを破損させる現象。

## Generative Engine Optimization Framework
- ja: 生成エンジン最適化フレームワーク (GEOF)
- aliases: [GEOF]
- related: [generative engines]
- auto_added: 2026-11-15
- auto_source_topic_id: 30396
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-generative-engine-optimization-framework-geof-attributable-declarations-observation-commitments-and-profiles-for-how-generative-engines-represent-objects/30396
- desc: |
  生成エンジン（AI検索、エージェントランタイムなど）がオブジェクトをどのように表現し、その表現がどのように測定され、独立した当事者が測定値を交換・検証するかを記録するための記述フレームワーク。

## generative engines
- ja: 生成エンジン
- aliases: [answer engines, AI search surfaces, agent runtimes with discovery layers]
- related: [Generative Engine Optimization Framework]
- auto_added: 2026-11-15
- auto_source_topic_id: 30396
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-generative-engine-optimization-framework-geof-attributable-declarations-observation-commitments-and-profiles-for-how-generative-engines-represent-objects/30396
- desc: |
  AI検索エンジン、AI検索サーフェス、ディスカバリーレイヤーを持つエージェントランタイムなど、オブジェクトの表現、測定、検証を行うシステム。

## content-addressed record types
- ja: コンテンツアドレス型レコードタイプ
- related: [Generative Engine Optimization Framework]
- auto_added: 2026-11-15
- auto_source_topic_id: 30396
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-generative-engine-optimization-framework-geof-attributable-declarations-observation-commitments-and-profiles-for-how-generative-engines-represent-objects/30396
- desc: |
  GEOFフレームワークで定義される、オブジェクト、フレーム、ソース、メソッド、インテント、メトリック定義、観測、プロファイルの8種類のレコードタイプ。コンテンツのハッシュによって一意に識別される。

## observation commitments
- ja: 観測コミットメント
- related: [Generative Engine Optimization Framework]
- auto_added: 2026-11-15
- auto_source_topic_id: 30396
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-generative-engine-optimization-framework-geof-attributable-declarations-observation-commitments-and-profiles-for-how-generative-engines-represent-objects/30396
- desc: |
  GEOFプロセスにおいて、アカウントが観測バッチ（Merkle rootとカウントを含む）をコミットする行為、またはそのコミットされたデータ。送信者に帰属可能である。

## Metric grammar
- ja: メトリック文法
- related: [Generative Engine Optimization Framework]
- auto_added: 2026-11-15
- auto_source_topic_id: 30396
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-generative-engine-optimization-framework-geof-attributable-declarations-observation-commitments-and-profiles-for-how-generative-engines-represent-objects/30396
- desc: |
  GEOFで定義されるメトリックの識別子構造。`geof:<family>/<metric>/vN`の形式で、統計単位、分子、分母、適格性、重複排除、集計方法を固定する。

## Raccoon
- ja: ラクーン (Raccoon)
- related: [Raccoon-G, post-quantum signature schemes]
- auto_added: 2026-11-17
- auto_source_topic_id: 26261
- auto_source_url: https://ethresear.ch/t/exploring-post-quantum-signature-aggregation-for-eip-8288/26261
- desc: |
  量子耐性署名スキームの一つ。本文では、その検証コストがleanVMのコミットメント上限を超えるため、Multi-STARK検証アプローチが必要となることが述べられている。

## Raccoon-G
- ja: ラクーン-G (Raccoon-G)
- related: [Raccoon, post-quantum signature schemes]
- auto_added: 2026-11-17
- auto_source_topic_id: 26261
- auto_source_url: https://ethresear.ch/t/exploring-post-quantum-signature-aggregation-for-eip-8288/26261
- desc: |
  量子耐性署名スキーム「Raccoon」の派生形。特に検証コストが高く、単一のSTARK証明に収まらないため、複数のSTARK証明に分割して集約するMulti-STARK検証アプローチが検討されている。

## programmable account validation
- ja: プログラマブルアカウント検証
- related: [EIP-8141, account abstraction]
- auto_added: 2026-11-17
- auto_source_topic_id: 26261
- auto_source_url: https://ethresear.ch/t/exploring-post-quantum-signature-aggregation-for-eip-8288/26261
- desc: |
  アカウントの検証ロジックをプログラム可能にする機能。EIP-8141で提案されており、ウォレットが多様な署名スキームやセキュリティモデルをサポートするための基盤となる。

## recursive STARK aggregation
- ja: 再帰的STARK集約
- related: [EIP-8288, STARK, proof aggregation]
- auto_added: 2026-11-17
- auto_source_topic_id: 26261
- auto_source_url: https://ethresear.ch/t/exploring-post-quantum-signature-aggregation-for-eip-8288/26261
- desc: |
  複数のSTARK証明を再帰的に集約し、最終的に単一のSTARK証明として検証可能にする技術。EIP-8288で提案されており、複雑な検証ロジックをオフチェーンで処理し、オンチェーンでの検証コストを削減する。

## envelope gossip validation
- ja: エンベロープゴシップ検証
- related: [gossipsub, payload envelope, consensus layer]
- auto_added: 2026-11-17
- auto_source_topic_id: 30411
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-104-november-23-2026/30411
- desc: |
  コンセンサス層において、ゴシップネットワークを通じて伝播されるペイロードエンベロープの整合性を検証するプロセス。これには、ブロックのハッシュやその他のメタデータが正当であることを確認する作業が含まれ、不正な情報の拡散を防ぐ。

## execution payload root
- ja: 実行ペイロードルート
- related: [execution payload, state root, block hash]
- auto_added: 2026-11-17
- auto_source_topic_id: 30411
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-104-november-23-2026/30411
- desc: |
  イーサリアムの実行層ブロックのペイロードに含まれるすべてのデータのルートハッシュ。このルートは、ブロック内のトランザクションや状態変更の完全性と一貫性を検証するために不可欠な要素である。

## EL Breakout
- ja: ELブレイクアウト（実行層ブレイクアウト）
- aliases: [Execution Layer Breakout]
- related: [All Core Devs - Testing, Execution Layer]
- auto_added: 2026-11-17
- auto_source_topic_id: 30411
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-104-november-23-2026/30411
- desc: |
  イーサリアムの実行層（Execution Layer）に関する特定のトピックや課題に焦点を当てた、All Core Devs - Testing (ACDT) 会議内の分科会。参加者がより詳細な議論や技術的な検討を行う場として機能する。

## CL Breakout
- ja: CLブレイクアウト（コンセンサス層ブレイクアウト）
- aliases: [Consensus Layer Breakout]
- related: [All Core Devs - Testing, Consensus Layer]
- auto_added: 2026-11-17
- auto_source_topic_id: 30411
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-104-november-23-2026/30411
- desc: |
  イーサリアムのコンセンサス層（Consensus Layer）に関する特定のトピックや課題に焦点を当てた、All Core Devs - Testing (ACDT) 会議内の分科会。実行層ブレイクアウトと同様に、専門的な議論を深めるために設けられている。

## Public Input Hash
- ja: 公開入力ハッシュ
- related: [Zero-Knowledge Proof, Public Input]
- auto_added: 2026-11-17
- auto_source_topic_id: 30405
- auto_source_url: https://ethereum-magicians.org/t/hand-built-calldata-where-the-callers-bytes-become-the-selector-scrolls-10-nov-fix/30405
- desc: |
  ゼロ知識証明において、証明の検証に必要な公開入力のハッシュ値。これにより、検証者は実際の公開入力データ全体を知ることなく、その整合性を確認できる。

## Halo2 Verifier
- ja: Halo2検証者
- related: [Halo2, Zero-Knowledge Proof, Verifier]
- auto_added: 2026-11-17
- auto_source_topic_id: 30405
- auto_source_url: https://ethereum-magicians.org/t/hand-built-calldata-where-the-callers-bytes-become-the-selector-scrolls-10-nov-fix/30405
- desc: |
  Halo2証明システムによって生成されたゼロ知識証明の有効性を検証するコンポーネント。EVM環境で実行されることが多く、L2ロールアップなどで利用される。

## Pluggable Verifier
- ja: プラガブル検証者
- related: [Verifier, Modular Smart Accounts]
- auto_added: 2026-11-17
- auto_source_topic_id: 30405
- auto_source_url: https://ethereum-magicians.org/t/hand-built-calldata-where-the-callers-bytes-become-the-selector-scrolls-10-nov-fix/30405
- desc: |
  異なる証明システムやそのバージョンを柔軟に統合できるよう、検証ロジックを交換可能なモジュールとして設計するパターン。L2ロールアップやスマートコントラクトのアップグレード戦略で重要となる。

## Calldata Injection
- ja: コールデータインジェクション
- related: [Fallback Function, Function Selector, Reentrancy]
- auto_added: 2026-11-17
- auto_source_topic_id: 30405
- auto_source_url: https://ethereum-magicians.org/t/hand-built-calldata-where-the-callers-bytes-become-the-selector-scrolls-10-nov-fix/30405
- desc: |
  操作されたコールデータを用いて、コントラクトに意図しない関数やロジックパスを実行させる脆弱性または攻撃手法。関数セレクタの偽装やフォールバック機能の悪用などが含まれる。

## FastPay
- ja: FastPay (高速決済プロトコル)
- related: [Owned Objects, D4 Mutual Exclusion]
- auto_added: 2026-11-20
- auto_source_topic_id: 26272
- auto_source_url: https://ethresear.ch/t/isopolia-a-three-tier-latency-l1-architecture-for-autonomous-ai-agents-owned-object-fastpay-d4-fencing-day-1-x25519-ml-kem-768-privacy-and-endogenous-amm-liquidation-bounds/26272
- desc: |
  単一の所有者に紐づくオブジェクト（Owned Objects）に対して、順序付け不要なビザンチンブロードキャストを行う高速決済プロトコル。Isopoliaの3層レイテンシアーキテクチャにおける「Direct FastPath」層で利用され、低レイテンシのトランザクション処理を実現する。

## D4 Mutual Exclusion
- ja: D4相互排他
- related: [FastPay, DAG-BFT, SealFenceCertificate]
- auto_added: 2026-11-20
- auto_source_topic_id: 26272
- auto_source_url: https://ethresear.ch/t/isopolia-a-three-tier-latency-l1-architecture-for-autonomous-ai-agents-owned-object-fastpay-d4-fencing-day-1-x25519-ml-kem-768-privacy-and-endogenous-amm-liquidation-bounds/26272
- desc: |
  高速パス（FastPay）とより低速なDAG-BFTコンセンサスの間で、アカウントの状態が分岐するのを防ぐための厳格なメカニズム。DAG-BFTがアカウントを変更する前に、そのアカウントをFastPayのデビットおよび入金からロックする。

## Owned Objects
- ja: 所有オブジェクト
- related: [Shared Objects, FastPay]
- auto_added: 2026-11-20
- auto_source_topic_id: 26272
- auto_source_url: https://ethresear.ch/t/isopolia-a-three-tier-latency-l1-architecture-for-autonomous-ai-agents-owned-object-fastpay-d4-fencing-day-1-x25519-ml-kem-768-privacy-and-endogenous-amm-liquidation-bounds/26272
- desc: |
  Isopoliaのステートモデルにおいて、単一の所有者に紐づく状態（残高、メタデータ、チェックポイントなど）を指す。これらのオブジェクトは、高速パス（FastPay）での順序付け不要な処理を可能にし、低レイテンシのトランザクションに適している。

## Sponsor Shielded Runway Buffer
- ja: スポンサーシールドランウェイバッファ
- related: [Harvest-Now-Decrypt-Later, ML-KEM-768]
- auto_added: 2026-11-20
- auto_source_topic_id: 26272
- auto_source_url: https://ethresear.ch/t/isopolia-a-three-tier-latency-l1-architecture-for-autonomous-ai-agents-owned-object-fastpay-d4-fencing-day-1-x25519-ml-kem-768-privacy-and-endogenous-amm-liquidation-bounds/26272
- desc: |
  自律型AIエージェントの運用プライバシーを保護するためのメカニズム。エージェントの正確な資金残高をオンチェーンで公開せず、代わりにカーディナリティ制限付きのMerkleルートと合計ロック資金のみを公開する。これにより、競合他社によるMEVやグリーフィング攻撃を防ぐ。

## Stratified Cohort Sortition
- ja: 階層化コホート抽選
- related: [Sybil capture, Patient-Sybil-Resistant Governance]
- auto_added: 2026-11-20
- auto_source_topic_id: 26272
- auto_source_url: https://ethresear.ch/t/isopolia-a-three-tier-latency-l1-architecture-for-autonomous-ai-agents-owned-object-fastpay-d4-fencing-day-1-x25519-ml-kem-768-privacy-and-endogenous-amm-liquidation-bounds/26272
- desc: |
  シビル攻撃に耐性のあるガバナンスメカニズムの一つ。参加者をコホート（期間）で階層化し、ステークや在籍期間に応じて委員会の議席数を制限することで、長期的な攻撃者による乗っ取りを防ぐ。

## Flashblocks
- ja: フラッシュブロック
- related: [Base L2, PropAMM]
- auto_added: 2026-11-20
- auto_source_topic_id: 26271
- auto_source_url: https://ethresear.ch/t/anatomy-of-a-fill-propamms-on-ethereum/26271
- desc: |
  Base L2で導入された、約200ミリ秒間隔で生成されるサブブロック。Solanaの高速なブロック生成に似た特性を持ち、PropAMMのような高速な価格更新を可能にします。

## Freshness protection
- ja: 鮮度保護
- related: [PropAMM, Stale-price problem, Builder]
- auto_added: 2026-11-20
- auto_source_topic_id: 26271
- auto_source_url: https://ethresear.ch/t/anatomy-of-a-fill-propamms-on-ethereum/26271
- desc: |
  PropAMMにおいて、ビルダーが古い価格に対するアービトラージを防ぐために実装するメカニズム。取引が、取引送信から一定時間以上新しい価格更新に対してのみ実行されるように保証します。

## Quote clock
- ja: クオートクロック
- related: [PropAMM, Slot clock]
- auto_added: 2026-11-20
- auto_source_topic_id: 26271
- auto_source_url: https://ethresear.ch/t/anatomy-of-a-fill-propamms-on-ethereum/26271
- desc: |
  PropAMMの価格更新のタイミングを指す概念。ブロックの確定時間（スロットクロック）とは異なり、マーケットメーカーが価格を更新し、ビルダーがブロックにその価格を組み込むまでの時間を表します。

## Slot clock
- ja: スロットクロック
- related: [Ethereum L1, Quote clock]
- auto_added: 2026-11-20
- auto_source_topic_id: 26271
- auto_source_url: https://ethresear.ch/t/anatomy-of-a-fill-propamms-on-ethereum/26271
- desc: |
  Ethereumのブロックが確定するタイミングを指す概念。12秒のスロット時間に基づいており、PropAMMの価格更新タイミング（クオートクロック）と対比されます。

## Stale-price problem
- ja: 期限切れ価格問題
- related: [PropAMM, AMM, Arbitrageur, Loss-versus-rebalancing]
- auto_added: 2026-11-20
- auto_source_topic_id: 26271
- auto_source_url: https://ethresear.ch/t/anatomy-of-a-fill-propamms-on-ethereum/26271
- desc: |
  クラシックなAMMにおいて、ブロック内の最初の取引が古い価格に対して行われ、流動性プロバイダーがアービトラージによって損失を被る問題。PropAMMはこの問題を解決するために設計されました。

## ENR
- ja: Ethereumノードレコード (ENR)
- related: [discv5, node ID]
- auto_added: 2026-11-20
- auto_source_topic_id: 26268
- auto_source_url: https://ethresear.ch/t/probing-ethereum-nodes-using-sonar/26268
- desc: |
  Ethereumノードの公開情報（IPアドレス、ポート、公開鍵など）をコンパクトにまとめたレコードです。discv5プロトコルでノードの発見と識別に使用されます。

## discv5
- ja: discv5 (ディスカバリーv5)
- related: [ENR, Kademlia DHT]
- auto_added: 2026-11-20
- auto_source_topic_id: 26268
- auto_source_url: https://ethresear.ch/t/probing-ethereum-nodes-using-sonar/26268
- desc: |
  Ethereumのノード発見プロトコルのバージョン5です。Kademlia DHTに基づいており、ENRを使用してネットワーク上のノードを効率的に見つけるために利用されます。

## libp2p
- ja: libp2p (リブピー・ツー・ピー)
- related: [devp2p, P2P]
- auto_added: 2026-11-20
- auto_source_topic_id: 26268
- auto_source_url: https://ethresear.ch/t/probing-ethereum-nodes-using-sonar/26268
- desc: |
  分散型アプリケーションのためのモジュール式ネットワークスタックです。Ethereumのコンセンサス層ノード間の通信や、様々なP2Pネットワークで広く利用されています。

## RLPx
- ja: RLPx (RLPエックス)
- related: [devp2p, RLP]
- auto_added: 2026-11-20
- auto_source_topic_id: 26268
- auto_source_url: https://ethresear.ch/t/probing-ethereum-nodes-using-sonar/26268
- desc: |
  Ethereumのdevp2pプロトコルで使用されるトランスポートプロトコルです。RLPエンコーディングを基盤とし、暗号化されたセキュアな通信チャネルを提供します。

## Encrypted Account
- ja: 暗号化アカウント
- related: [ERC-4337, Threshold FHE, Smart Account]
- auto_added: 2026-11-20
- auto_source_topic_id: 26265
- auto_source_url: https://ethresear.ch/t/encrypted-account-a-pin-that-lives-in-the-contract/26265
- desc: |
  ERC-4337スマートアカウントの一種で、PINをZamaの閾値FHEで暗号化してコントラクト内に保持する。PINの検証と試行回数のカウントをオンチェーンで行い、オフラインでのブルートフォース攻撃を防ぎ、オンラインでの試行回数を制限する。

## Threshold FHE
- ja: 閾値FHE (Threshold Fully Homomorphic Encryption)
- related: [FHE, Fully Homomorphic Encryption, Threshold Network]
- auto_added: 2026-11-20
- auto_source_topic_id: 26265
- auto_source_url: https://ethresear.ch/t/encrypted-account-a-pin-that-lives-in-the-contract/26265
- desc: |
  完全に準同型暗号化（FHE）の一種で、暗号文の復号や計算結果の復号に複数のパーティ（閾値ネットワーク）の協力が必要となる。これにより、単一のエンティティが秘密鍵を保持することなく、暗号化されたデータに対する計算を可能にする。

## Threshold Network
- ja: 閾値ネットワーク
- related: [Threshold FHE, MPC, Threshold KMS]
- auto_added: 2026-11-20
- auto_source_topic_id: 26265
- auto_source_url: https://ethresear.ch/t/encrypted-account-a-pin-that-lives-in-the-contract/26265
- desc: |
  閾値暗号システムにおいて、秘密鍵を共有し、閾値以上のメンバーが協力することで暗号文の復号や署名などの操作を実行する分散型ネットワーク。単一障害点のリスクを軽減し、分散型の信頼モデルを提供する。

## Encrypted Policy
- ja: 暗号化ポリシー
- related: [Encrypted Account, FHE]
- auto_added: 2026-11-20
- auto_source_topic_id: 26265
- auto_source_url: https://ethresear.ch/t/encrypted-account-a-pin-that-lives-in-the-contract/26265
- desc: |
  スマートコントラクトの動作ルールや制限（例：既知のアドレスリスト、支払い上限）が暗号化された状態でオンチェーンに保存される設計パターン。これにより、ポリシーの内容が公開されることなく、コントラクトがそのポリシーに基づいて動作できる。

## FHEVM
- ja: FHEVM (Fully Homomorphic Encryption Virtual Machine)
- related: [FHE, EVM]
- auto_added: 2026-11-20
- auto_source_topic_id: 26265
- auto_source_url: https://ethresear.ch/t/encrypted-account-a-pin-that-lives-in-the-contract/26265
- desc: |
  完全に準同型暗号（FHE）の計算をサポートするように設計された仮想マシン。これにより、ブロックチェーン上で暗号化されたデータに対する複雑な計算を、データを復号することなく実行できるようになる。EVMの拡張または代替として検討される。

## Pre-seeding
- ja: プリシーディング
- related: [Gloas, ePBS, Payload timeliness committee]
- auto_added: 2026-11-20
- auto_source_topic_id: 26264
- auto_source_url: https://ethresear.ch/t/reveal-a-key-not-a-payload-sending-the-epbs-payload-before-the-reveal/26264
- desc: |
  ePBSにおいて、ビルダーがブロックの入札時にペイロードを暗号化してチャンク化し、ブロックが有効になった後に暗号化されたペイロードチャンクをプッシュする手法。これにより、ペイロードの転送時間を短縮し、キーの公開のみを待つことで、ペイロードの可用性を向上させる。

## SEACAST
- ja: SEACAST (高速ブロードキャストプロトコル)
- auto_added: 2026-11-20
- auto_source_topic_id: 26264
- auto_source_url: https://ethresear.ch/t/reveal-a-key-not-a-payload-sending-the-epbs-payload-before-the-reveal/26264
- desc: |
  Ethereumの高速ブロードキャストプロトコルとして提案されているもの。シミュレーションでは、1 MiBのペイロードを全ホームネットワークの99%に約0.6秒で到達させることが可能とされる。

## Builder's option
- ja: ビルダーのオプション
- related: [ePBS, MEV]
- auto_added: 2026-11-20
- auto_source_topic_id: 26264
- auto_source_url: https://ethresear.ch/t/reveal-a-key-not-a-payload-sending-the-epbs-payload-before-the-reveal/26264
- desc: |
  ePBSの文脈における、ビルダーがペイロードを公開するタイミングに関する戦略的な決定の自由度。このオプションの価値は、決定可能な期間が長くなるほど増大するとされる。

## Self-builder
- ja: セルフビルダー
- related: [Builder, Proposer-builder separation]
- auto_added: 2026-11-20
- auto_source_topic_id: 26264
- auto_source_url: https://ethresear.ch/t/reveal-a-key-not-a-payload-sending-the-epbs-payload-before-the-reveal/26264
- desc: |
  ePBSモデルにおいて、外部のビルダーに依存せず、自身でペイロードを構築するバリデーターまたはエンティティ。この場合、ペイロードの事前配布などの最適化が不要になる可能性がある。

## Dependency Verification Frame
- ja: 依存関係検証フレーム
- related: [EIP-8141 frame transaction, EIP-8288, leanSPHINCS signatures]
- auto_added: 2026-11-20
- auto_source_topic_id: 30448
- auto_source_url: https://ethereum-magicians.org/t/add-eip-dependency-frames-for-leansphincs-signatures/30448
- desc: |
  EIP-8141フレームトランザクションにネイティブなleanSPHINCS署名を付与するためのメカニズムです。このフレームはコードを実行せず、署名が依存する(scheme, data_hash, verification_key_hash)のリストを宣言します。トランザクションの実行前にノードによって検証されます。

## FRAMEPARAM
- ja: FRAMEPARAM（フレームパラメータ）
- related: [Dependency Verification Frame, EIP-8141 frame transaction]
- auto_added: 2026-11-20
- auto_source_topic_id: 30448
- auto_source_url: https://ethereum-magicians.org/t/add-eip-dependency-frames-for-leansphincs-signatures/30448
- desc: |
  アカウントが依存関係検証フレームからパラメータを読み取るために使用する命令です。これにより、アカウントはトランザクションが依存する署名やその他のデータを承認できます。EIP-8141フレームトランザクションのコンテキストで導入されます。

## FRAMEDATACOPY
- ja: FRAMEDATACOPY（フレームデータコピー）
- related: [Dependency Verification Frame, EIP-8141 frame transaction]
- auto_added: 2026-11-20
- auto_source_topic_id: 30448
- auto_source_url: https://ethereum-magicians.org/t/add-eip-dependency-frames-for-leansphincs-signatures/30448
- desc: |
  アカウントが依存関係検証フレームからデータをコピーするために使用する命令です。FRAMEPARAMと同様に、アカウントがトランザクションの依存関係を処理し、承認するために不可欠な機能を提供します。EIP-8141フレームトランザクションのコンテキストで導入されます。

## Aggregate Proof
- ja: 集約証明
- related: [Proof Aggregation, leanSPHINCS signatures]
- auto_added: 2026-11-20
- auto_source_topic_id: 30448
- auto_source_url: https://ethereum-magicians.org/t/add-eip-dependency-frames-for-leansphincs-signatures/30448
- desc: |
  複数の個別の署名や証明を単一の証明にまとめたものです。これにより、ブロックあたりのデータサイズを削減し、検証コストを効率化できます。将来のアップグレードで、個別の署名を集約証明に置き換えることが想定されています。

## Evaluated Work Record
- ja: 評価済み作業記録
- related: [ERC-8004, ERC-8183]
- auto_added: 2026-11-20
- auto_source_topic_id: 30447
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-evaluated-work-records/30447
- desc: |
  ERC-8004のフィードバックエントリに、エスクロー決済されたタスクの成果と支払いを結びつけるための記録。作業の受諾、拒否、未完了などの結果と、関連するエスクローログの証拠を含む。

## Dynamic individual consolidation incentive
- ja: 動的個別統合インセンティブ
- related: [consolidation, per-validator balance deduction, target validator count]
- auto_added: 2026-11-20
- auto_source_topic_id: 30436
- auto_source_url: https://ethereum-magicians.org/t/eip-8502-dynamic-individual-consolidation-incentive/30436
- desc: |
  EIP-8502で提案された、バリデータ数の統合を促すためのメカニズム。バリデータ数が目標値を超えている間はバリデータごとの残高控除が増加し、下回ると減少します。これにより、ステーカーはネットワークへの負荷を減らすためにバリデータ数を統合する動機付けを得ます。

## Per-validator balance deduction
- ja: バリデータごとの残高控除
- related: [Dynamic individual consolidation incentive, validator balance]
- auto_added: 2026-11-20
- auto_source_topic_id: 30436
- auto_source_url: https://ethereum-magicians.org/t/eip-8502-dynamic-individual-consolidation-incentive/30436
- desc: |
  各バリデータの残高から個別に差し引かれる金額。EIP-8502では、バリデータ数の統合を促す「動的個別統合インセンティブ」として機能します。バリデータがネットワークに与える負荷に応じて変動します。

## Target validator count
- ja: 目標バリデータ数
- related: [Dynamic individual consolidation incentive, validator count, terminal target value]
- auto_added: 2026-11-20
- auto_source_topic_id: 30436
- auto_source_url: https://ethereum-magicians.org/t/eip-8502-dynamic-individual-consolidation-incentive/30436
- desc: |
  ネットワークの健全性と効率性を維持するためにプロトコルが目指すバリデータの理想的な数。EIP-8502では、この目標値に基づいて「動的個別統合インセンティブ」が動的に調整されます。

## Terminal target value
- ja: 最終目標値
- related: [Target validator count, Dynamic individual consolidation incentive]
- auto_added: 2026-11-20
- auto_source_topic_id: 30436
- auto_source_url: https://ethereum-magicians.org/t/eip-8502-dynamic-individual-consolidation-incentive/30436
- desc: |
  EIP-8502において、バリデータ数の削減期間が終了した後にプロトコルが維持するバリデータ数の固定目標値。この値に達すると、バリデータ数の動的な調整は停止し、インセンティブは安定します。

## Risk Duration Integral
- ja: リスク期間積分 (T_acc)
- aliases: [T_acc]
- related: [Allocation Weight, Continuous Integral Pricing]
- auto_added: 2026-11-21
- auto_source_topic_id: 26275
- auto_source_url: https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26275
- desc: |
  Unrigプロトコルにおいて、各ポジションが負うリスクを時間経過とともに累積的に測定する変数。参加者が賭けを行った時点から市場終了までのリスク総量を定量化し、それに基づいてリターンを分配する。

## Continuous Integral Pricing
- ja: 連続積分価格設定
- related: [Early Exit, Penalty Pricing]
- auto_added: 2026-11-21
- auto_source_topic_id: 26275
- auto_source_url: https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26275
- desc: |
  Unrigプロトコルにおける早期退出時のペナルティ計算メカニズム。退出額を無限に小さな要素として扱い、それぞれの瞬時確率に基づいて価格設定することで、退出経路に依存しない公正なペナルティを保証する。

## Allocation Weight
- ja: 配分ウェイト
- related: [Risk Duration Integral, Profit Pool]
- auto_added: 2026-11-21
- auto_source_topic_id: 26275
- auto_source_url: https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26275
- desc: |
  Unrigプロトコルにおいて、各参加者のプリンシパルとリスク期間積分の積によって計算される値。市場終了時に、このウェイトに基づいて勝者への利益が分配される。

## Early Exit
- ja: 早期退出
- related: [Continuous Integral Pricing, Penalty Pricing]
- auto_added: 2026-11-21
- auto_source_topic_id: 26275
- auto_source_url: https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26275
- desc: |
  Unrigプロトコルにおいて、市場が終了する前にポジションを清算する機能。退出時には、その時点の市場確率に基づいて計算されたペナルティが適用され、残りのプリンシパルが返還される。

## Outcome Determination System
- ja: 結果決定システム
- related: [Prediction Market Protocol, Community Sovereign Voting mechanism]
- auto_added: 2026-11-21
- auto_source_topic_id: 26275
- auto_source_url: https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26275
- desc: |
  分散型予測市場プロトコルにおいて、イベントの勝敗を正確かつ信頼性高く決定するためのシステム。特に、市場数の増加に対応できるよう、スケーラビリティと信頼性を重視して設計される。

## Proving network
- ja: プルービングネットワーク
- related: [Recursive STARK, mempool, EIP-8288]
- auto_added: 2026-11-21
- auto_source_topic_id: 26263
- auto_source_url: https://ethresear.ch/t/eip-8288-the-networking-side-of-recursive-aggregation/26263
- desc: |
  EIP-8288で提案されている、トランザクションの依存関係を再帰的STARKに折り畳む機能を持つMempool。ノードがトランザクションを伝播させる際に、その依存関係を再帰的STARKに集約し、ブロックにはそれら全ての証明が1つだけ含まれるようにする。

## Privacy transaction
- ja: プライバシートランザクション
- related: [User STARK, EIP-8288, witness]
- auto_added: 2026-11-21
- auto_source_topic_id: 26263
- auto_source_url: https://ethresear.ch/t/eip-8288-the-networking-side-of-recursive-aggregation/26263
- desc: |
  EIP-8288の文脈で、ユーザーSTARKを伴うトランザクションを指す。STARKのwitnessが大きすぎて現在の方法ではゴシップできないような、プライバシー保護を目的としたトランザクションの伝播を可能にする。

## Mode 0 wrapper
- ja: モード0ラッパー
- related: [Raw transaction, witness, EIP-8288]
- auto_added: 2026-11-21
- auto_source_topic_id: 26263
- auto_source_url: https://ethresear.ch/t/eip-8288-the-networking-side-of-recursive-aggregation/26263
- desc: |
  EIP-8288において、ユーザーが直接提出する、トランザクション本体とwitness（署名またはSTARK）を含むデータ構造。ノードはこれを受け取り、集約プロセスを開始する。

## Mode 1 wrapper
- ja: モード1ラッパー
- related: [Recursive STARK, proof, EIP-8288, aggregation]
- auto_added: 2026-11-21
- auto_source_topic_id: 26263
- auto_source_url: https://ethresear.ch/t/eip-8288-the-networking-side-of-recursive-aggregation/26263
- desc: |
  EIP-8288において、ノードが一定間隔で生成し、ピアに転送するデータ構造。複数のトランザクションのwitnessを再帰的STARK証明として集約し、その証明とカバーするトランザクションの本体（またはハッシュ）を含む。

## Nested proof
- ja: ネストされた証明 (Nested proof)
- related: [Recursive STARK, aggregation, fold]
- auto_added: 2026-11-21
- auto_source_topic_id: 26263
- auto_source_url: https://ethresear.ch/t/eip-8288-the-networking-side-of-recursive-aggregation/26263
- desc: |
  再帰的STARKの集約プロセスにおいて、既存の証明を別の証明の内部で検証する際に使用される証明。ノードが自身の集約とピアからの集約をマージする際に、複数のネストされた証明を処理する必要がある。

## AI Inference Token Onchain
- ja: AI推論トークンオンチェーン
- aliases: [AITO]
- related: [ERC-1155, ERC-20, AI inference]
- auto_added: 2026-11-21
- auto_source_topic_id: 30453
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-inference-token-onchain-aito-consumable-entitlements-to-ai-inference-supply-with-metering-authorized-consumption-and-settlement/30453
- desc: |
  AI推論の供給に対する消費可能な権利をオンチェーンで保持、転送、消費するためのフレームワーク。推論の使用量を計数する単位であり、ブロックチェーン上のトークンそのものではない。ERC-1155およびERC-20トークンを通じて権利が流通する。

## Consumer Co-signature
- ja: 消費者共同署名
- related: [AI Inference Token Onchain, Acceptance Rule]
- auto_added: 2026-11-21
- auto_source_topic_id: 30453
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-inference-token-onchain-aito-consumable-entitlements-to-ai-inference-supply-with-metering-authorized-consumption-and-settlement/30453
- desc: |
  AI Inference Token Onchain (AITO) における3つの受諾ルールの一つ。消費者が推論の使用を共同で署名することで、その消費が承認されるメカニズム。これにより、消費の正当性が保証される。

## Optimistic Acceptance with an Objection Window
- ja: 異議申し立て期間付き楽観的受諾
- related: [AI Inference Token Onchain, Acceptance Rule, Optimistic Rollup]
- auto_added: 2026-11-21
- auto_source_topic_id: 30453
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-inference-token-onchain-aito-consumable-entitlements-to-ai-inference-supply-with-metering-authorized-consumption-and-settlement/30453
- desc: |
  AI Inference Token Onchain (AITO) における3つの受諾ルールの一つ。AI推論の使用がまず楽観的に受諾され、その後一定期間内に異議申し立てがなければ確定するメカニズム。異議申し立て期間を設けることで、不正な消費を防ぐ。

## Provider Metering
- ja: プロバイダー計量
- related: [AI Inference Token Onchain, Acceptance Rule]
- auto_added: 2026-11-21
- auto_source_topic_id: 30453
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-inference-token-onchain-aito-consumable-entitlements-to-ai-inference-supply-with-metering-authorized-consumption-and-settlement/30453
- desc: |
  AI Inference Token Onchain (AITO) における3つの受諾ルールの一つ。AI推論の供給プロバイダーが使用量を計量し、その報告に基づいて消費が受諾されるメカニズム。プロバイダーが消費量を直接記録し、それをシステムが承認する。

## Critical Extension
- ja: クリティカル拡張（AITO）
- related: [AI Inference Token Onchain, ERC]
- auto_added: 2026-11-21
- auto_source_topic_id: 30453
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-ai-inference-token-onchain-aito-consumable-entitlements-to-ai-inference-supply-with-metering-authorized-consumption-and-settlement/30453
- desc: |
  AI Inference Token Onchain (AITO) シリーズの拡張メカニズム。拡張を理解しない当事者は、その拡張が影響を及ぼす操作を実行しないことで、安全性を維持する。これにより、プロトコルの進化と後方互換性の維持を両立させる。

## STARK Proof Exchange
- ja: STARKプルーフ交換 (STARK Proof Exchange)
- related: [STARK, Proof aggregation, Zero-Knowledge Proof]
- auto_added: 2026-11-21
- auto_source_topic_id: 30430
- auto_source_url: https://ethereum-magicians.org/t/add-eip-eth-74-stark-proof-exchange/30430
- desc: |
  STARK証明の交換に関するEthereum Improvement Proposal (EIP)で定義されるプロトコルまたはメカニズム。異なるシステム間でSTARK証明を効率的かつ安全にやり取りする方法を確立することを目的とします。

## SFI'd
- ja: SFI済み (Standardized for Inclusion済み)
- aliases: [Standardized for Inclusion]
- related: [DFI'ing, EIP]
- auto_added: 2026-11-21
- auto_source_topic_id: 30421
- auto_source_url: https://ethereum-magicians.org/t/thoughts-on-pqai-hegota-and-focil/30421
- desc: |
  Ethereum Improvement Proposal (EIP)が、コア開発者とコミュニティによってプロトコルに含めることが適切であると合意された状態を指します。実装と統合の準備が整っていることを意味します。

## DFI'ing
- ja: DFI中 (Deferred for Inclusion中)
- aliases: [Deferred for Inclusion]
- related: [SFI'd, EIP]
- auto_added: 2026-11-21
- auto_source_topic_id: 30421
- auto_source_url: https://ethereum-magicians.org/t/thoughts-on-pqai-hegota-and-focil/30421
- desc: |
  Ethereum Improvement Proposal (EIP)のプロトコルへの組み込みが、特定の理由（例：未解決の課題、リソースの制約、より優先度の高い作業）により延期されている状態を指します。

## Policy-Enforced Agent Accounts
- ja: ポリシー強制型エージェントアカウント
- related: [Agent Accounts, ERC-7579, ERC-7780, ERC-7710, ERC-8226, ERC-8196]
- auto_added: 2026-11-22
- auto_source_topic_id: 30467
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-policy-enforced-agent-accounts/30467
- desc: |
  アプリ、ウォレット、またはレンダラーがエージェントのアカウントが外部のポリシー署名者によって保護されているか、そのポリシーが何を許可しているか、または何かが拒否された理由を判断するための標準的な方法を提供するERCの概念。

## external policy signer
- ja: 外部ポリシー署名者
- related: [Policy-Enforced Agent Accounts, policy signer]
- auto_added: 2026-11-22
- auto_source_topic_id: 30467
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-policy-enforced-agent-accounts/30467
- desc: |
  エージェントアカウントの動作を制御するポリシーを外部から署名し、強制するエンティティ。アカウントのセキュリティと権限管理を強化するために使用される。

## read-and-evidence layer
- ja: 読み取り・証拠レイヤー
- related: [Policy-Enforced Agent Accounts, Policy commitments, Decision receipts]
- auto_added: 2026-11-22
- auto_source_topic_id: 30467
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-policy-enforced-agent-accounts/30467
- desc: |
  エージェントアカウントに適用されるポリシーの内容を読み取り、そのポリシーに基づく決定の証拠を提供するレイヤー。ポリシーの透明性と検証可能性を向上させる。

## Policy commitments
- ja: ポリシーコミットメント
- related: [Policy-Enforced Agent Accounts, read-and-evidence layer, policy document hash]
- auto_added: 2026-11-22
- auto_source_topic_id: 30467
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-policy-enforced-agent-accounts/30467
- desc: |
  オフチェーンのポリシー文書のハッシュ値であり、オンチェーンでコミットされる。これにより、ポリシーの整合性と検証可能性が保証される。

## Decision receipts
- ja: 決定レシート
- related: [Policy-Enforced Agent Accounts, EIP-712, ERC-1271]
- auto_added: 2026-11-22
- auto_source_topic_id: 30467
- auto_source_url: https://ethereum-magicians.org/t/draft-erc-policy-enforced-agent-accounts/30467
- desc: |
  ポリシーに基づく決定（承認または拒否）の検証可能な証拠。EIP-712形式で、特定のインテント、ポリシーハッシュ、および有効期限にバインドされる。

## Inference Receipts
- ja: 推論レシート (Inference Receipts)
- related: [ERC-8510, x402, EIP-3009]
- auto_added: 2026-11-22
- auto_source_topic_id: 30464
- auto_source_url: https://ethereum-magicians.org/t/erc-8510-inference-receipts/30464
- desc: |
  ERC-8510で提案されている、AIモデルエンドポイントへの支払いごとに発行される署名付きレシート。リクエストとレスポンスのハッシュ、モデル、トークン数、価格、支払い情報を含み、エンドポイントが署名する。これにより、支払い証明とサービス内容の検証が可能となる。

## SignedExecutionPayloadEnvelope
- ja: 署名済み実行ペイロードエンベロープ
- related: [Execution Payload, CL envelope, SSZ]
- auto_added: 2026-11-23
- auto_source_topic_id: 26281
- auto_source_url: https://ethresear.ch/t/whats-a-block-and-how-big-can-it-get/26281
- desc: |
  コンセンサス層（CL）でゴシップされるブロックのデータ構造です。実行ペイロード、ブロックアクセスリスト、実行リクエスト、BLS署名などを含み、CLのゴシップメッセージサイズ上限（10 MiB）の対象となります。

## Execution Payload
- ja: 実行ペイロード
- related: [SignedExecutionPayloadEnvelope, EL block]
- auto_added: 2026-11-23
- auto_source_topic_id: 26281
- auto_source_url: https://ethresear.ch/t/whats-a-block-and-how-big-can-it-get/26281
- desc: |
  Ethereumの実行層（EL）のブロック内容をカプセル化したデータ構造です。トランザクション、引き出し、ヘッダーフィールドなどが含まれ、コンセンサス層のエンベロープ内で転送されます。

## Skipped authorizations
- ja: スキップされた承認
- related: [EIP-7702, Authorization]
- auto_added: 2026-11-23
- auto_source_topic_id: 26281
- auto_source_url: https://ethresear.ch/t/whats-a-block-and-how-big-can-it-get/26281
- desc: |
  EIP-7702で導入された承認メカニズムにおいて、特定の条件（例：誤ったチェーンID）により検証がスキップされる承認です。トランザクションは有効なまま、ガスを消費せずにブロックサイズを増大させるために悪用される可能性があります。

## Cold SLOADs
- ja: コールドSLOAD
- related: [SLOAD, Block Access List (BAL), Cold access costs]
- auto_added: 2026-11-23
- auto_source_topic_id: 26281
- auto_source_url: https://ethresear.ch/t/whats-a-block-and-how-big-can-it-get/26281
- desc: |
  Ethereumのストレージからデータを読み込むSLOAD操作のうち、アクセスリストに含まれていない「コールド」なストレージキーに対するものです。高いガスコストがかかり、ブロックアクセスリスト（BAL）のサイズを増大させる要因となります。

## Floor-bound transaction
- ja: フロア制約トランザクション
- related: [Intrinsic gas, Gas floor]
- auto_added: 2026-11-23
- auto_source_topic_id: 26281
- auto_source_url: https://ethresear.ch/t/whats-a-block-and-how-big-can-it-get/26281
- desc: |
  トランザクションのガス使用量が、その実行ガスではなく、EIP-7623およびEIP-7976で定義された「フロア」値によって決定される状態のトランザクションです。フロア値を超えない範囲での追加実行はガスコストを増やさないため、効率的にブロックサイズを増やすために利用されることがあります。

## ProgressiveBitlist
- ja: プログレッシブビットリスト
- related: [Attestation, Bitlist]
- auto_added: 2026-11-24
- auto_source_topic_id: 26283
- auto_source_url: https://ethresear.ch/t/ethcllib-a-lean-4-framework-for-the-ethereum-consensus-specs/26283
- desc: |
  Ethereumのコンセンサス仕様において、アテステーションの集約ビットを表現するために使用されるデータ構造。従来の固定サイズのビットリストとは異なり、より効率的な表現を可能にする。特にGloasフォークで導入された。

## DataColumnSidecar
- ja: データカラムサイドカー
- related: [blob, data availability, SignedBeaconBlock]
- auto_added: 2026-11-24
- auto_source_topic_id: 26283
- auto_source_url: https://ethresear.ch/t/ethcllib-a-lean-4-framework-for-the-ethereum-consensus-specs/26283
- desc: |
  Ethereumのブロック処理において、署名済みビーコンブロックと共に伝達される補助的なデータ構造。データ可用性サンプリング（DAS）などの文脈で、ブロックのデータ部分を効率的に管理・検証するために使用される可能性がある。

## Checked Arithmetic Types (EthCLLib)
- ja: チェック済み算術型 (EthCLLib)
- aliases: [CLUint64, CLInt, Checked α]
- related: [pyspec, formal verification, StateTransitionError]
- auto_added: 2026-11-24
- auto_source_topic_id: 26283
- auto_source_url: https://ethresear.ch/t/ethcllib-a-lean-4-framework-for-the-ethereum-consensus-specs/26283
- desc: |
  EthCLLibフレームワークでEthereumコンセンサス仕様のPython実装の整数演算を厳密にモデル化するために導入された型。オーバーフロー、アンダーフロー、ゼロ除算などのエラーを検出し、仕様に沿った拒否動作を保証する。これにより、形式検証における算術的正確性を高める。

## EIP as a unit
- ja: EIPの単位化
- related: [EIP, fork, proof transfer]
- auto_added: 2026-11-24
- auto_source_topic_id: 26283
- auto_source_url: https://ethresear.ch/t/ethcllib-a-lean-4-framework-for-the-ethereum-consensus-specs/26283
- desc: |
  Ethereum Improvement Proposal (EIP) を、フレームワーク内で独立した変更の単位として扱い、それぞれが独自のオーバーライドと宣言を持つようにする概念。これにより、各EIPのプロパティを個別に証明し、異なるフォークへの適用やEIP間の合成を柔軟に行えるようにすることを目指す。

## Sovereign ERC-20 Receive Protection
- ja: ソブリンERC-20受信保護
- related: [Recipient-side sovereignty, Address poisoning, Tainted inflows]
- auto_added: 2026-11-24
- auto_source_topic_id: 30485
- auto_source_url: https://ethereum-magicians.org/t/erc-8516-sovereign-erc-20-receive-protection/30485
- desc: |
  ERC-20トークンにおいて、受信者が着信トークン転送とミントをゲート（許可・拒否）できるようにするオプトイン拡張機能。アドレスポイズニングやコンプライアンス問題など、意図しないトークン受信による問題を軽減することを目的としています。

## Recipient-side sovereignty
- ja: 受信者側主権
- related: [Sovereign ERC-20 Receive Protection]
- auto_added: 2026-11-24
- auto_source_topic_id: 30485
- auto_source_url: https://ethereum-magicians.org/t/erc-8516-sovereign-erc-20-receive-protection/30485
- desc: |
  ERC-20トークンの受信者が、自身のウォレットに着信するトークンの転送やミントを制御できる原則。従来のトークン転送が送信者主導であったのに対し、受信者に拒否権を与えることで、アドレスポイズニングや不要なトークン受信を防ぎます。

## Address poisoning
- ja: アドレスポイズニング
- related: [Sovereign ERC-20 Receive Protection]
- auto_added: 2026-11-24
- auto_source_topic_id: 30485
- auto_source_url: https://ethereum-magicians.org/t/erc-8516-sovereign-erc-20-receive-protection/30485
- desc: |
  攻撃者が、ターゲットとなるユーザーの過去の取引履歴に似たアドレスから、少額またはゼロ値のトークンを送信する攻撃手法。ユーザーが誤って攻撃者のアドレスに資金を送金してしまうことを狙います。

## Tainted inflows
- ja: 汚染された流入
- related: [Sovereign ERC-20 Receive Protection]
- auto_added: 2026-11-24
- auto_source_topic_id: 30485
- auto_source_url: https://ethereum-magicians.org/t/erc-8516-sovereign-erc-20-receive-protection/30485
- desc: |
  未検証または制裁対象のソースから、ウォレットやコントラクトに意図せず流入するトークン。特に財務部門、DAO、規制対象の事業体にとって、コンプライアンス上のリスクや会計上の問題を引き起こす可能性があります。

## Economic Sender Attribution
- ja: 経済的送信者帰属
- related: [Sovereign ERC-20 Receive Protection]
- auto_added: 2026-11-24
- auto_source_topic_id: 30485
- auto_source_url: https://ethereum-magicians.org/t/erc-8516-sovereign-erc-20-receive-protection/30485
- desc: |
  ERC-20受信保護のチェックにおいて、`msg.sender`（DEXルーターや承認された支出者である可能性）ではなく、実際に経済的な送信者である`from`アドレスを評価するルール。これにより、仲介者を介した取引でも受信保護が正しく適用されます。

## Bounded Storage Credit and Debit
- ja: バウンドストレージクレジットおよびデビット
- related: [SCREDIT, SDEBIT, EIP-7519, Concurrent Block Building]
- auto_added: 2026-11-24
- auto_source_topic_id: 30477
- auto_source_url: https://ethereum-magicians.org/t/add-eip-bounded-storage-credit-and-debit/30477
- desc: |
  ストレージスロットの値が指定された下限と上限の範囲内にある場合にのみ、その値を増減させる新しいオペコード（SCREDITとSDEBIT）を導入するEIP。これにより、並行ブロック構築環境下でのトランザクションの有効性を高め、競合を減少させることを目的とします。

## SCREDIT
- ja: SCREDIT（ストレージクレジット）
- related: [Bounded Storage Credit and Debit, SDEBIT]
- auto_added: 2026-11-24
- auto_source_topic_id: 30477
- auto_source_url: https://ethereum-magicians.org/t/add-eip-bounded-storage-credit-and-debit/30477
- desc: |
  Bounded Storage Credit and Debit EIPで提案される新しいEVMオペコードです。ストレージスロットの値が指定された下限と上限の範囲内にある場合にのみ、その値を増加させます。成功フラグをプッシュし、失敗した場合はスロットは変更されません。

## SDEBIT
- ja: SDEBIT（ストレージデビット）
- related: [Bounded Storage Credit and Debit, SCREDIT]
- auto_added: 2026-11-24
- auto_source_topic_id: 30477
- auto_source_url: https://ethereum-magicians.org/t/add-eip-bounded-storage-credit-and-debit/30477
- desc: |
  Bounded Storage Credit and Debit EIPで提案される新しいEVMオペコードです。ストレージスロットの値が指定された下限と上限の範囲内にある場合にのみ、その値を減少させます。成功フラグをプッシュし、失敗した場合はスロットは変更されません。

## Concurrent Block Building
- ja: 並行ブロック構築
- related: [MEV, Block Builder, Bounded Storage Credit and Debit]
- auto_added: 2026-11-24
- auto_source_topic_id: 30477
- auto_source_url: https://ethereum-magicians.org/t/add-eip-bounded-storage-credit-and-debit/30477
- desc: |
  複数のビルダーが同時にブロックを構築するプロセスです。これにより、ブロック構築の効率と分散化を向上させ、MEVの集中を緩和することを目指します。Bounded Storage Credit and Debitのようなメカニズムがその実現を支援します。

## device key
- ja: デバイスキー
- related: [attestation, identity key]
- auto_added: 2026-11-24
- auto_source_topic_id: 30476
- auto_source_url: https://ethereum-magicians.org/t/erc-8512-gpu-collateral-evidence/30476
- desc: |
  物理GPUの識別子で、工場出荷時のIDキーから派生し、アテステーションチャレンジに応答するために使用されます。レジストリに登録されたGPUの重複担保を検出可能にします。

## GPU-seconds served
- ja: GPU稼働秒数
- related: [attestation, utilization]
- auto_added: 2026-11-24
- auto_source_topic_id: 30476
- auto_source_url: https://ethereum-magicians.org/t/erc-8512-gpu-collateral-evidence/30476
- desc: |
  GPUが実際に作業を提供した時間を計測する単位です。アテステーションチェックがGPUの生存を示すのに対し、この指標は実際の利用状況を示します。

## servicer
- ja: サービサー
- related: [collateral, registry]
- auto_added: 2026-11-24
- auto_source_topic_id: 30476
- auto_source_url: https://ethereum-magicians.org/t/erc-8512-gpu-collateral-evidence/30476
- desc: |
  GPU担保の管理において、デバイスキーの登録、担保設定、期間ごとのレポート提出などを行う役割を担うエンティティです。

## collateral identifier
- ja: 担保識別子
- related: [ERC-8325, NFT, collateral]
- auto_added: 2026-11-24
- auto_source_topic_id: 30476
- auto_source_url: https://ethereum-magicians.org/t/erc-8512-gpu-collateral-evidence/30476
- desc: |
  オンチェーンで担保を識別するための標準化された方法です。ERC-8325アンカーやローン/リースNFT自体がこれに該当しえます。

## servicing attestations
- ja: サービシングアテステーション
- related: [attestation, financial lease, servicer]
- auto_added: 2026-11-24
- auto_source_topic_id: 30476
- auto_source_url: https://ethereum-magicians.org/t/erc-8512-gpu-collateral-evidence/30476
- desc: |
  担保として提供されたGPUが稼働していることや、実際に作業を提供していることを証明するためのアテステーションです。金融リース契約の条件入力として使用されます。

## Pre-seeded Encrypted Execution Payloads
- ja: 事前シード型暗号化実行ペイロード
- aliases: [Encrypted Execution Payloads]
- related: [Execution Payload, EIP-7732, Payload Timeliness Committee, Builder]
- auto_added: 2026-11-24
- auto_source_topic_id: 30475
- auto_source_url: https://ethereum-magicians.org/t/eip-8513-pre-seeded-encrypted-execution-payloads/30475
- desc: |
  EIP-8513で提案された、ビルダーがブロックの入札が有効になった直後に実行ペイロードを暗号化して送信するメカニズム。ペイロードの復号鍵は後で公開され、ペイロード転送時間を短縮し、ペイロード期限までの到達を容易にする。

## Payload Transfer Time
- ja: ペイロード転送時間
- aliases: [Payload Propagation Time]
- related: [Payload Deadline, Payload Timeliness Committee, Reveal]
- auto_added: 2026-11-24
- auto_source_topic_id: 30475
- auto_source_url: https://ethereum-magicians.org/t/eip-8513-pre-seeded-encrypted-execution-payloads/30475
- desc: |
  ビルダーがブロックの実行ペイロードを公開してから、それがPayload Timeliness Committee (PTC) に到達するまでの時間。EIP-8513は、この時間を短縮することで、ペイロードが期限内に到達する可能性を高めることを目的としている。

## Waggle Object
- ja: ワグルオブジェクト
- related: [Waggle Protocol, Payload]
- auto_added: 2026-11-24
- auto_source_topic_id: 30475
- auto_source_url: https://ethereum-magicians.org/t/eip-8513-pre-seeded-encrypted-execution-payloads/30475
- desc: |
  Waggleプロトコル内で使用される特定のデータ構造。EIP-8513の文脈では、ビルダーがペイロードの復号鍵とそのMerkleブランチを送信するために利用される。

## Encrypted Reed-Solomon
- ja: 暗号化リード・ソロモン（チャンキングスキーム）
- related: [EIP-8411, Reed-Solomon Codes, Chunking Schemes]
- auto_added: 2026-11-24
- auto_source_topic_id: 30475
- auto_source_url: https://ethereum-magicians.org/t/eip-8513-pre-seeded-encrypted-execution-payloads/30475
- desc: |
  EIP-8411で定義されるペイロードチャンキングスキームの一つ。Snappy圧縮されたデータをChaCha20で暗号化した後、リード・ソロモン符号化を適用する。

## Encrypted Plain
- ja: 暗号化プレーン（チャンキングスキーム）
- related: [EIP-8411, Chunking Schemes]
- auto_added: 2026-11-24
- auto_source_topic_id: 30475
- auto_source_url: https://ethereum-magicians.org/t/eip-8513-pre-seeded-encrypted-execution-payloads/30475
- desc: |
  EIP-8411で定義されるペイロードチャンキングスキームの一つ。Snappy圧縮されたデータをChaCha20で暗号化する。

## Agent Linkability Report
- ja: エージェントリンカビリティレポート
- aliases: [ERC-8509]
- related: [ERC-8004 agent, agentWallet, identity registry, stealth meta-address, shielded pool receipts]
- auto_added: 2026-11-24
- auto_source_topic_id: 30462
- auto_source_url: https://ethereum-magicians.org/t/erc-8509-agent-linkability-report/30462
- desc: |
  ERC-8004エージェントのオンチェーンデータを分析し、その所有者、ウォレット、支払いアドレス間のリンクを公開する標準化されたレポート形式です。エージェントのプライバシーリスクを評価するために使用されます。

## shielded pool receipts
- ja: シールドプールレシート
- related: [shielded pool, privacy, Agent Linkability Report]
- auto_added: 2026-11-24
- auto_source_topic_id: 30462
- auto_source_url: https://ethereum-magicians.org/t/erc-8509-agent-linkability-report/30462
- desc: |
  プライバシー保護を目的としたシールドプールからのレシートを指します。エージェントリンカビリティレポートにおいて、エージェントがプライバシー対策を利用しているか、その効果を評価するための情報として利用されます。

## payment wallet leaks
- ja: 支払いウォレットの漏洩情報
- related: [Agent Linkability Report, privacy, wallet]
- auto_added: 2026-11-24
- auto_source_topic_id: 30462
- auto_source_url: https://ethereum-magicians.org/t/erc-8509-agent-linkability-report/30462
- desc: |
  エージェントの支払いウォレットに関連する潜在的なプライバシー漏洩を示す情報群です。資金源、リンクされた取引相手、活動時間の集中度、保有資産の可視性などが含まれ、エージェントリンカビリティレポートのオプション項目として定義されます。

## linkability
- ja: リンカビリティ（連結可能性）
- related: [privacy, Agent Linkability Report, deanonymization]
- auto_added: 2026-11-24
- auto_source_topic_id: 30462
- auto_source_url: https://ethereum-magicians.org/t/erc-8509-agent-linkability-report/30462
- desc: |
  異なるオンチェーンデータ（トランザクション、アドレス、エージェントなど）を特定のエンティティや個人に結びつけることができる特性を指します。プライバシー保護の文脈で、匿名性を損なうリスクとして議論される重要な概念です。

## Agent Allowlist Framework
- ja: エージェント許可リストフレームワーク (AAF)
- aliases: [AAF, Agent Whitelist Framework, AWF]
- related: [Allowlist, Denylist, Agent]
- auto_added: 2026-11-24
- auto_source_topic_id: 30456
- auto_source_url: https://ethereum-magicians.org/t/erc-8507-agent-allowlist-framework-aaf/30456
- desc: |
  ERC-8507で定義されるフレームワーク。宣言された活動内で、1つ以上の主体がどのエージェントや他のオブジェクトを許可または拒否するか、その理由と効果を規定します。

## Allowlist / Denylist
- ja: 許可リスト / 拒否リスト (Allowlist / Denylist)
- aliases: [Whitelist, Blacklist]
- related: [Agent Allowlist Framework, Typed subjects]
- auto_added: 2026-11-24
- auto_source_topic_id: 30456
- auto_source_url: https://ethereum-magicians.org/t/erc-8507-agent-allowlist-framework-aaf/30456
- desc: |
  Agent Allowlist Framework (AAF) において、特定の活動に対してエージェントやオブジェクトを許可または拒否するために使用されるリスト。これらは極性（許可または拒否）のみが異なる単一のリストとして定義されます。

## Three-valued results
- ja: 3値結果 (Three-valued results)
- related: [Agent Allowlist Framework, Binding]
- auto_added: 2026-11-24
- auto_source_topic_id: 30456
- auto_source_url: https://ethereum-magicians.org/t/erc-8507-agent-allowlist-framework-aaf/30456
- desc: |
  Agent Allowlist Framework (AAF) におけるリスト評価の標準的な結果。MATCH（一致）、NO_MATCH（不一致）、UNDETERMINED（未確定）のいずれかを返します。

## Related-object extension
- ja: 関連オブジェクト拡張 (Related-object extension)
- related: [Agent Allowlist Framework, Derived list]
- auto_added: 2026-11-24
- auto_source_topic_id: 30456
- auto_source_url: https://ethereum-magicians.org/t/erc-8507-agent-allowlist-framework-aaf/30456
- desc: |
  Agent Allowlist Framework (AAF) の機能の一つで、許可または拒否の決定を、リストに記載されたオブジェクトに関連する他のオブジェクトに拡張するメカニズム。

## Proofs of absence
- ja: 不在証明 (Proofs of absence)
- related: [Zero-knowledge set proofs, Sorted sets]
- auto_added: 2026-11-24
- auto_source_topic_id: 30456
- auto_source_url: https://ethereum-magicians.org/t/erc-8507-agent-allowlist-framework-aaf/30456
- desc: |
  特定の要素がセット内に存在しないことを証明する暗号学的メカニズム。Agent Allowlist Framework (AAF) では、ソートされたセットに対して、ゼロ知識証明または隣接する2つのキーのハッシュ開示によって不在を証明する可能性が議論されています。

## Onchain Announcements
- ja: オンチェーンアナウンスメント
- related: [Announcement event, EndAnnouncement event, self-targeted calls, announcement reference]
- auto_added: 2026-11-24
- auto_source_topic_id: 30428
- auto_source_url: https://ethereum-magicians.org/t/erc-onchain-announcements/30428
- desc: |
  人間が読める開示情報と、それが記述する状態変更を結合するための規約を定義するERC。アナウンスメントは、`Announcement`イベントで始まり、`EndAnnouncement`イベントで閉じられる一連の自己ターゲット型呼び出しを原子的に実行するブラケットとして機能する。

## Announcement event
- ja: Announcementイベント
- related: [Onchain Announcements, EndAnnouncement event]
- auto_added: 2026-11-24
- auto_source_topic_id: 30428
- auto_source_url: https://ethereum-magicians.org/t/erc-onchain-announcements/30428
- desc: |
  Onchain Announcements ERCで定義されるイベントで、アナウンスメントのブラケットを開始することを示す。これにより、関連する状態変更と開示情報が紐付けられる。

## EndAnnouncement event
- ja: EndAnnouncementイベント
- related: [Onchain Announcements, Announcement event]
- auto_added: 2026-11-24
- auto_source_topic_id: 30428
- auto_source_url: https://ethereum-magicians.org/t/erc-onchain-announcements/30428
- desc: |
  Onchain Announcements ERCで定義されるイベントで、アナウンスメントのブラケットを閉じること、つまり一連の関連する状態変更の終了を示す。

## self-targeted calls
- ja: 自己ターゲット型呼び出し
- related: [Onchain Announcements]
- auto_added: 2026-11-24
- auto_source_topic_id: 30428
- auto_source_url: https://ethereum-magicians.org/t/erc-onchain-announcements/30428
- desc: |
  Onchain Announcements ERCにおいて、アナウンスメントのブラケット内で原子的に実行される、自身をターゲットとする呼び出し。これにより、アナウンスメントに関連する一連の状態変更が実行される。

## announcement reference
- ja: アナウンスメント参照
- related: [Onchain Announcements, ERC-7930 Interoperable Addresses]
- auto_added: 2026-11-24
- auto_source_topic_id: 30428
- auto_source_url: https://ethereum-magicians.org/t/erc-onchain-announcements/30428
- desc: |
  Onchain Announcements ERCで導入されるメカニズムで、資産がERC-7930の相互運用可能なアドレスによって識別されるアナウンスメント参照を指定し、サービスプロバイダーやホームチェーンフィードがその資産に代わってアナウンスメントを行えるようにする。

## bid cancellation
- ja: 入札キャンセル
- aliases: [cancellation]
- related: [MEV-Boost, ePBS, builder, proposer, stale bid]
- auto_added: 2026-11-25
- auto_source_topic_id: 26287
- auto_source_url: https://ethresear.ch/t/do-bid-cancellations-matter/26287
- desc: |
  MEV-Boostオークションにおいて、ビルダーがブロックの価値が下がった際に、以前に提出した入札額を引き下げること。プロポーザーがこれを尊重するかどうかが議論の対象となる。

## latest-bid rule
- ja: 最新入札ルール
- related: [highest-bid rule, bid cancellation, MEV-Boost, ePBS, proposer]
- auto_added: 2026-11-25
- auto_source_topic_id: 26287
- auto_source_url: https://ethresear.ch/t/do-bid-cancellations-matter/26287
- desc: |
  プロポーザーがMEV-Boostオークションにおいて、各リレーから受け取った最新のビルダー入札のみを考慮するルール。これにより、ビルダーの入札キャンセルが尊重される。

## highest-bid rule
- ja: 最高入札ルール
- related: [latest-bid rule, bid cancellation, MEV-Boost, ePBS, proposer]
- auto_added: 2026-11-25
- auto_source_topic_id: 26287
- auto_source_url: https://ethresear.ch/t/do-bid-cancellations-matter/26287
- desc: |
  プロポーザーがMEV-Boostオークションにおいて、各リレーから受け取ったビルダーの全入札の中から最も高いものを選択するルール。これにより、ビルダーの入札キャンセルは無視される。

## stale bid
- ja: 古い入札（ステール・ビット）
- aliases: [outdated bid]
- related: [bid cancellation, latest-bid rule, highest-bid rule, MEV-Boost]
- auto_added: 2026-11-25
- auto_source_topic_id: 26287
- auto_source_url: https://ethresear.ch/t/do-bid-cancellations-matter/26287
- desc: |
  ブロックの実際の価値が変動したにもかかわらず、ビルダーが以前に提出した入札額が更新されずに残っている状態の入札。プロポーザーがこれを採用すると、ビルダーは不利益を被る可能性がある。

## common-value auction model
- ja: 共通価値オークションモデル
- aliases: [common-value auctions]
- related: [first-price auction, MEV-Boost]
- auto_added: 2026-11-25
- auto_source_topic_id: 26287
- auto_source_url: https://ethresear.ch/t/do-bid-cancellations-matter/26287
- desc: |
  オークション理論におけるモデルの一つで、競売対象の価値が全ての入札者にとって同じであるが、その正確な価値は不確実であると仮定する。MEV-Boostオークションの分析に用いられる。

## L2 fee vault
- ja: L2フィーボールト
- related: [L1 posting costs, fee-setting rule]
- auto_added: 2026-11-26
- auto_source_topic_id: 26293
- auto_source_url: https://ethresear.ch/t/optimal-dynamic-fees-for-l2s-a-vault-approach/26293
- desc: |
  L2がL1にトランザクションデータを投稿するために支払うコストと、ユーザーから徴収する手数料の差額を追跡するメカニズムです。その残高は、L2の経済的健全性を示す指標となります。

## Fee-setting rule
- ja: 手数料設定ルール
- related: [L2 fee vault, break-even fee, proportional rule, linear-quadratic regulator]
- auto_added: 2026-11-26
- auto_source_topic_id: 26293
- auto_source_url: https://ethresear.ch/t/optimal-dynamic-fees-for-l2s-a-vault-approach/26293
- desc: |
  L2がユーザーに請求する手数料を決定するためのアルゴリズムまたは方針です。L1へのデータ投稿コストを回収し、L2フィーボールトの目標残高を維持するために設計されます。

## Break-even fee
- ja: 損益分岐手数料
- related: [L1 posting costs, fee-setting rule]
- auto_added: 2026-11-26
- auto_source_topic_id: 26293
- auto_source_url: https://ethresear.ch/t/optimal-dynamic-fees-for-l2s-a-vault-approach/26293
- desc: |
  L2がL1へのデータ投稿コストを平均的に賄うために必要な手数料です。この手数料だけでは、過去のボールトの赤字を回復することはできません。

## Fee-memory coefficient
- ja: 手数料記憶係数 (π)
- aliases: [π]
- related: [linear-quadratic regulator, fee smoothness, vault tracking]
- auto_added: 2026-11-26
- auto_source_topic_id: 26293
- auto_source_url: https://ethresear.ch/t/optimal-dynamic-fees-for-l2s-a-vault-approach/26293
- desc: |
  線形二次レギュレータ（LQR）に基づく手数料設定ルールにおいて、以前の手数料がどれだけ保持されるかを決定するパラメータです。値が高いほど手数料の変動が滑らかになるが、ボールト残高の回復は遅くなります。

## Linear-Quadratic Regulator
- ja: 線形二次レギュレータ (LQR)
- aliases: [LQR]
- related: [fee-setting rule, fee-memory coefficient, vault tracking, fee smoothness]
- auto_added: 2026-11-26
- auto_source_topic_id: 26293
- auto_source_url: https://ethresear.ch/t/optimal-dynamic-fees-for-l2s-a-vault-approach/26293
- desc: |
  L2の手数料設定を制御問題として捉え、ボールトの誤差と手数料の変動の加重和を最小化する最適なルールを導出する制御理論の手法です。手数料の「記憶」を考慮に入れます。

## PQ transition
- ja: PQ移行 (ポスト量子移行)
- aliases: [Post-Quantum transition]
- related: [Post-Quantum cryptography, PQ Gasper, PQ Decoupled Consensus]
- auto_added: 2026-11-26
- auto_source_topic_id: 26292
- auto_source_url: https://ethresear.ch/t/focil-and-ethereums-pq-transition/26292
- desc: |
  Ethereumがポスト量子暗号（PQ暗号）を導入するプロセス全体を指します。これにより、現在の暗号方式が量子コンピュータによって破られるリスクに対処します。

## Includers
- ja: インクルーダー
- related: [FOCIL, IL committee, Builders]
- auto_added: 2026-11-26
- auto_source_topic_id: 26292
- auto_source_url: https://ethresear.ch/t/focil-and-ethereums-pq-transition/26292
- desc: |
  FOCIL（First-Order Censorship Inclusion List）メカニズムにおいて、インクルージョンリスト（IL）の構築と伝播を担当する特定の役割を持つノードまたはエンティティです。

## Attesters
- ja: アテスター
- related: [Attestation, Beacon Chain, Validators]
- auto_added: 2026-11-26
- auto_source_topic_id: 26292
- auto_source_url: https://ethresear.ch/t/focil-and-ethereums-pq-transition/26292
- desc: |
  EthereumのProof-of-Stakeコンセンサスにおいて、ブロックの有効性を証言（attest）する役割を持つバリデーターです。彼らの証言は、ブロックのファイナリティを確立するために集約されます。

## IL committee
- ja: IL委員会 (インクルージョンリスト委員会)
- aliases: [Inclusion List committee]
- related: [FOCIL, Includers, Beacon committees]
- auto_added: 2026-11-26
- auto_source_topic_id: 26292
- auto_source_url: https://ethresear.ch/t/focil-and-ethereums-pq-transition/26292
- desc: |
  FOCILメカニズムの一部として、インクルージョンリスト（IL）の構築と伝播を担当するために選出されるビーコン委員会の一部メンバーです。

## PQ Decoupled Consensus
- ja: PQデカップルドコンセンサス (ポスト量子デカップルドコンセンサス)
- aliases: [Post-Quantum Decoupled Consensus]
- related: [Decoupled Consensus, PQ transition, Gasper]
- auto_added: 2026-11-26
- auto_source_topic_id: 26292
- auto_source_url: https://ethresear.ch/t/focil-and-ethereums-pq-transition/26292
- desc: |
  ポスト量子暗号（PQ暗号）の導入を考慮して設計された、デカップルドコンセンサスアーキテクチャの将来の形態です。利用可能なチェーンとファイナリティガジェットの分離により、P2Pネットワークの帯域幅要件を緩和することを目指します。

## Succinct non-interactive argument of knowledge
- ja: 簡潔非対話型知識証明 (SNARK)
- aliases: [SNARK]
- related: [Zero-knowledge proof]
- auto_added: 2026-11-26
- auto_source_topic_id: 26285
- auto_source_url: https://ethresear.ch/t/post-quantum-das-with-improved-provable-security/26285
- desc: |
  非常に簡潔な証明サイズと検証時間を持つ、知識の非対話型証明システム。証明者が特定の秘密情報（知識）を持っていることを、検証者にその秘密情報自体を開示することなく証明できる。

## Forking lemma
- ja: フォーク補題
- related: [Rewinding]
- auto_added: 2026-11-26
- auto_source_topic_id: 26285
- auto_source_url: https://ethresear.ch/t/post-quantum-das-with-improved-provable-security/26285
- desc: |
  暗号学のセキュリティ証明で用いられる補題。特定のプロトコルに対する攻撃者が、ランダムオラクルへのクエリに対する異なる応答に対して、有効な署名や証明を2つ生成できる場合、その攻撃者から秘密鍵や知識を抽出できることを示す。

## Random oracle model
- ja: ランダムオラクルモデル
- aliases: [ROM]
- related: [Ideal cipher model]
- auto_added: 2026-11-26
- auto_source_topic_id: 26285
- auto_source_url: https://ethresear.ch/t/post-quantum-das-with-improved-provable-security/26285
- desc: |
  暗号プロトコルのセキュリティ証明で用いられる理想化されたモデル。ハッシュ関数が、入力に対して完全にランダムな出力を返す「ランダムオラクル」として振る舞うと仮定する。

## Knowledge soundness
- ja: 知識健全性
- related: [Soundness, Zero-knowledge proof, SNARK]
- auto_added: 2026-11-26
- auto_source_topic_id: 26285
- auto_source_url: https://ethresear.ch/t/post-quantum-das-with-improved-provable-security/26285
- desc: |
  知識証明システムにおけるセキュリティ特性の一つ。有効な証明を生成できる証明者は、その証明が示す「知識」を実際に持っていることを保証する。

## L1 scaling
- ja: L1スケーリング (L1 scaling)
- related: [zkEVM, ePBS, BALs]
- auto_added: 2026-11-26
- auto_source_topic_id: 30518
- auto_source_url: https://ethereum-magicians.org/t/ethlabs-position-on-glamsterdam/30518
- desc: |
  イーサリアムのレイヤー1（基盤層）の処理能力やデータ容量を向上させる取り組み。トランザクションのスループットを高め、ネットワーク全体の効率を改善することを目的とします。

## repricing state creation
- ja: ステート作成の再価格設定 (repricing state creation)
- related: [state growth, gas costs, EIP-8037]
- auto_added: 2026-11-26
- auto_source_topic_id: 30518
- auto_source_url: https://ethereum-magicians.org/t/ethlabs-position-on-glamsterdam/30518
- desc: |
  イーサリアムのステート（アカウントやコントラクトのデータ）を新規作成する際のガス料金を調整すること。ステートの肥大化を抑制し、ネットワークの持続可能性を確保するために行われます。

## agent-driven impact analysis
- ja: エージェント駆動型影響分析 (agent-driven impact analysis)
- related: [AI agents, EIP, impact analysis]
- auto_added: 2026-11-26
- auto_source_topic_id: 30518
- auto_source_url: https://ethereum-magicians.org/t/ethlabs-position-on-glamsterdam/30518
- desc: |
  AIエージェントを活用して、EIPなどのプロトコル変更が既存のスマートコントラクトやアプリケーションに与える影響を自動的に評価する手法です。潜在的な問題や脆弱性を早期に特定することを目的とします。

## subcall
- ja: サブコール (subcall)
- related: [EVM, smart contract, gas]
- auto_added: 2026-11-26
- auto_source_topic_id: 30518
- auto_source_url: https://ethereum-magicians.org/t/ethlabs-position-on-glamsterdam/30518
- desc: |
  スマートコントラクトが別のスマートコントラクト、または自身に対して行う内部的な関数呼び出しです。EVMの実行コンテキスト内で発生し、ガス消費やステート変更に影響を与えます。

## BIP-39 mnemonic
- ja: BIP-39ニーモニック
- related: [seed phrase, key derivation]
- auto_added: 2026-11-26
- auto_source_topic_id: 30516
- auto_source_url: https://ethereum-magicians.org/t/erc-8517-post-quantum-validator-seed-derivation/30516
- desc: |
  BIP-39は、暗号通貨ウォレットのシードフレーズを生成するための標準です。これにより、ユーザーは覚えやすい単語のリストから秘密鍵を導出できます。

## Post-Quantum Validator Seed Derivation
- ja: 量子耐性バリデータシード導出
- related: [Post-quantum cryptography, Validator, BIP-39 mnemonic, Post-quantum seeds]
- auto_added: 2026-11-26
- auto_source_topic_id: 30516
- auto_source_url: https://ethereum-magicians.org/t/erc-8517-post-quantum-validator-seed-derivation/30516
- desc: |
  量子コンピュータの脅威に耐えうるバリデータのシードを生成するプロセスを指します。BIP-39ニーモニックなどの既存の標準を基盤としつつ、量子耐性のあるアルゴリズムを組み込むことで、将来的なセキュリティを確保します。

## Post-quantum seeds
- ja: 量子耐性シード
- related: [Post-quantum cryptography, Seed derivation, BIP-39 mnemonic]
- auto_added: 2026-11-26
- auto_source_topic_id: 30516
- auto_source_url: https://ethereum-magicians.org/t/erc-8517-post-quantum-validator-seed-derivation/30516
- desc: |
  量子コンピュータによる攻撃に対して安全な、暗号鍵生成の基となる乱数またはデータです。従来のシードが量子攻撃によって脆弱になる可能性を考慮し、量子耐性のあるアルゴリズムを用いて生成されます。

## ERC-8517
- ja: ERC-8517
- related: [Ethereum Improvement Proposal, Post-Quantum Validator Seed Derivation]
- auto_added: 2026-11-26
- auto_source_topic_id: 30516
- auto_source_url: https://ethereum-magicians.org/t/erc-8517-post-quantum-validator-seed-derivation/30516
- desc: |
  イーサリアム改善提案（ERC）の一つで、イーサリアムのバリデータやビルダーが量子耐性のあるシードをBIP-39ニーモニックからどのように導出するかを定義しています。これは、将来の量子コンピュータによる攻撃からイーサリアムネットワークを保護するための重要なステップです。

## consume-reorg
- ja: コンシューム・リオーグ (consume-reorg)
- related: [reorg, execution layer]
- auto_added: 2026-11-26
- auto_source_topic_id: 30500
- auto_source_url: https://ethereum-magicians.org/t/all-core-devs-testing-acdt-105-november-30-2026/30500
- desc: |
  イーサリアムの実行層クライアントが、ブロックチェーンの再編成（reorg）を処理するメカニズムを指します。特に、新しいチェーン構造を取り込み、状態を適切に更新する一連の動作を意味します。テストシミュレーターでこの動作が検証されます。

## Aggregated Proof Propagation
- ja: 集約された証明の伝播 (Aggregated Proof Propagation)
- related: [proof aggregation, aggregate proof]
- auto_added: 2026-11-27
- auto_source_topic_id: 30502
- auto_source_url: https://ethereum-magicians.org/t/eip-8518-eth-76-aggregated-proof-propagation/30502
- desc: |
  EIP-8518で提案されている、集約された証明をネットワーク全体に効率的に伝播させるためのメカニズム。これにより、ブロックの検証に必要なデータ量を削減し、ネットワークのスケーラビリティと効率の向上を目指す。

## Transferable Timelock
- ja: 譲渡可能なタイムロック (Transferable Timelock)
- related: [timelocked balance, unlocked balance, mint → action → burn sequence]
- auto_added: 2026-11-27
- auto_source_topic_id: 30493
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-erc-20-transferable-timelock/30493
- desc: |
  ERC-20トークンに提案された拡張機能で、新しくミントされたトークンが同じブロック内でバーンされるのを防ぎます。タイムロックされた残高は譲渡可能ですが、バーンにはアンロックされた残高のみが使用されます。

## timelocked balance
- ja: タイムロックされた残高
- related: [Transferable Timelock, unlocked balance]
- auto_added: 2026-11-27
- auto_source_topic_id: 30493
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-erc-20-transferable-timelock/30493
- desc: |
  Transferable Timelockメカニズムにおいて、バーンが制限されているトークンの残高。この残高は譲渡可能ですが、同じブロック内でのバーンには使用できません。

## unlocked balance
- ja: アンロックされた残高
- related: [Transferable Timelock, timelocked balance]
- auto_added: 2026-11-27
- auto_source_topic_id: 30493
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-erc-20-transferable-timelock/30493
- desc: |
  Transferable Timelockメカニズムにおいて、バーンを含む通常のDeFi操作に使用できるトークンの残高。アカウントの総残高からタイムロックされた残高を引いたものです。

## mint → action → burn sequence
- ja: ミント→アクション→バーンシーケンス
- related: [Transferable Timelock, flash loan manipulation]
- auto_added: 2026-11-27
- auto_source_topic_id: 30493
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-erc-20-transferable-timelock/30493
- desc: |
  同じブロック内でトークンをミントし、それを使って何らかのアクションを実行し、すぐにバーンする一連の操作。LPトークンやボルトシェアなどで潜在的な攻撃面となることがあります。

## inventory swap
- ja: インベントリスワップ
- related: [Transferable Timelock, fungibility]
- auto_added: 2026-11-27
- auto_source_topic_id: 30493
- auto_source_url: https://ethereum-magicians.org/t/erc-discussion-erc-20-transferable-timelock/30493
- desc: |
  Transferable Timelockメカニズムにおいて、タイムロックされたトークンをAMMsなどの共有流動性プールに売却し、プール内の既存のアンロックされたトークンを買い戻すことで、実質的にタイムロックを解除する操作。

## Payer clawback
- ja: ペイヤーによる資金回収（Payer clawback）
- related: [Stealth address, Quantum adversary]
- auto_added: 2026-11-28
- auto_source_topic_id: 26305
- auto_source_url: https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305
- desc: |
  量子攻撃者がsecp256k1を破った後、支払元（payer）が自身の行った支払いについて、まだ受取人が回収していないステルスアドレスの資金を回収できる脆弱性。支払元が支払いのss（共有シークレット）を知っていることに起因する。

## Signature-derived keys
- ja: 署名由来鍵
- related: [ECDSA, Quantum adversary, ML-KEM]
- auto_added: 2026-11-28
- auto_source_topic_id: 26305
- auto_source_url: https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305
- desc: |
  ユーザーのメインアカウントによる確定的なECDSA署名からアプリケーションキーを導出するUXパターン。量子攻撃者がメインアカウントの秘密鍵を回復すると、すべての派生ステルス鍵も再導出され、ML-KEMによる保護が無効になる脆弱性がある。

## Claw problem
- ja: クロー問題
- related: [Preimage problem, Quantum walk, Random oracle]
- auto_added: 2026-11-28
- auto_source_topic_id: 26305
- auto_source_url: https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305
- desc: |
  2つの異なる関数fとgに対して、f(x) = g(y)となるようなxとyのペア（クロー）を見つける問題。量子アルゴリズムでは古典アルゴリズムよりも効率的に解決できる可能性があり、量子緊急時の資金回復メカニズムのセキュリティ分析において考慮される。

## Registry-bound statement
- ja: レジストリ結合型ステートメント
- related: [R_stealth, ERC-6538, Merkle root, Zero-knowledge proof]
- auto_added: 2026-11-28
- auto_source_topic_id: 26305
- auto_source_url: https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305
- desc: |
  特定のブロックにおけるERC-6538レジストリのマークルルートに結合された、知識証明のステートメント。ステルスアドレスの回復メカニズムにおいて、秘密鍵の知識を証明しつつ、その鍵がレジストリに登録された正当なものであることを検証するために使用される。

## Quantum Random Oracle Model
- ja: 量子ランダムオラクルモデル（QROM）
- aliases: [QROM]
- related: [Random oracle model, Cryptographic proof]
- auto_added: 2026-11-28
- auto_source_topic_id: 26305
- auto_source_url: https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305
- desc: |
  暗号プロトコルのセキュリティを分析するために使用されるモデルで、ハッシュ関数を量子クエリに応答できるランダムオラクルとして扱う。量子攻撃に対する暗号スキームの耐性を評価する際に用いられる。

## Builder-side aggregation
- ja: ビルダー側集約 (Builder-side aggregation)
- related: [Proposer-Builder Separation, MEV, Mempool aggregation]
- auto_added: 2026-11-28
- auto_source_topic_id: 26304
- auto_source_url: https://ethresear.ch/t/paths-to-post-quantum-execution-in-hegota-an-experimental-comparison/26304
- desc: |
  ブロックビルダーが、複数のトランザクションに含まれる署名や証明を単一の再帰的証明に集約するプロセスです。これにより、ブロックサイズを削減し、検証コストを効率化できる可能性があります。

## Witness segregation
- ja: 証人分離 (Witness segregation)
- related: [Witness, Transaction identity, Builder-side aggregation]
- auto_added: 2026-11-28
- auto_source_topic_id: 26304
- auto_source_url: https://ethresear.ch/t/paths-to-post-quantum-execution-in-hegota-an-experimental-comparison/26304
- desc: |
  トランザクションの正当性を証明する「証人」（署名や証明）を、メインのトランザクションデータとは別に扱う設計アプローチです。これにより、トランザクションのハッシュやネットワークトラフィックの管理に影響を与えます。

## Declarative claims
- ja: 宣言的クレーム (Declarative claims)
- related: [EIP-8288, Transaction validation]
- auto_added: 2026-11-28
- auto_source_topic_id: 26304
- auto_source_url: https://ethresear.ch/t/paths-to-post-quantum-execution-in-hegota-an-experimental-comparison/26304
- desc: |
  トランザクションが満たすべき暗号学的ステートメント（クレーム）を、そのトランザクション内で明示的に宣言する方式です。これにより、検証ロジックを柔軟に定義し、集約を容易にすることができます。

## Transaction identity
- ja: トランザクションの同一性 (Transaction identity)
- related: [Transaction hash, Reorg, Mempool]
- auto_added: 2026-11-28
- auto_source_topic_id: 26304
- auto_source_url: https://ethresear.ch/t/paths-to-post-quantum-execution-in-hegota-an-experimental-comparison/26304
- desc: |
  トランザクションを一意に識別する特性です。特に、集約やプロトコルアップグレードによってトランザクションの内容が変更される場合、その同一性が維持されるかどうかが、追跡、インデックス作成、再編成処理において重要となります。

## Mempool aggregation
- ja: メムプール集約 (Mempool aggregation)
- related: [Mempool, Builder-side aggregation, Transaction aggregation]
- auto_added: 2026-11-28
- auto_source_topic_id: 26304
- auto_source_url: https://ethresear.ch/t/paths-to-post-quantum-execution-in-hegota-an-experimental-comparison/26304
- desc: |
  ブロックビルダーがトランザクションを選択する前の段階で、メムプール内で複数のトランザクションの署名や証明を集約するプロセスです。これにより、ビルダーの作業負荷を分散し、ネットワークトラフィックを削減する可能性があります。

## Account modes
- ja: アカウントモード
- related: [SETCODEFROM]
- auto_added: 2026-11-28
- auto_source_topic_id: 26300
- auto_source_url: https://ethresear.ch/t/a-state-backed-validation-of-setcodefrom/26300
- desc: |
  SETCODEFROM命令のドラフト版が持つ柔軟性に基づいて構築された、アカウントの動作様式を分類する概念。この分類は、SETCODEFROMがアカウントのコードをどのように変更できるかに影響を与える。

## Outermost frame
- ja: 最外フレーム
- related: [EVM, DELEGATECALL, Call frame]
- auto_added: 2026-11-28
- auto_source_topic_id: 26300
- auto_source_url: https://ethresear.ch/t/a-state-backed-validation-of-setcodefrom/26300
- desc: |
  EVMの実行コンテキストにおいて、あるアカウントに対する一連の呼び出しの中で最も外側の実行フレームを指す。SETCODEFROMの提案では、コードの変更がこの最外フレームが正常に終了するまで反映されないようにするルールが導入された。

## Proxy graduation
- ja: プロキシの卒業
- related: [Proxy, SETCODEFROM, DELEGATECALL]
- auto_added: 2026-11-28
- auto_source_topic_id: 26300
- auto_source_url: https://ethresear.ch/t/a-state-backed-validation-of-setcodefrom/26300
- desc: |
  プロキシコントラクトが、その実装コードを直接自身のアカウントコードとして採用し、通常のアップグレードパスから「卒業」する概念。SETCODEFROMのドラフトではこれが可能になるはずだったが、セキュリティ上の懸念から提案されたルールによって阻止された。

## Post-Quantum Validator and Builder Keystore
- ja: ポスト量子バリデータおよびビルダーキーストア
- related: [Post-Quantum Keys, Validator, Builder, Keystore]
- auto_added: 2026-11-28
- auto_source_topic_id: 30525
- auto_source_url: https://ethereum-magicians.org/t/erc-8519-post-quantum-validator-and-builder-keystore/30525
- desc: |
  Ethereumのバリデータとビルダーがポスト量子暗号鍵を安全に管理するためのキーストアの仕様。将来の量子コンピュータによる攻撃から鍵を保護することを目的としている。

## FHE Interaction Framework
- ja: FHEインタラクションフレームワーク (FHE-IF)
- aliases: [FHE-IF]
- related: [Fully Homomorphic Encryption]
- auto_added: 2026-11-29
- auto_source_topic_id: 30542
- auto_source_url: https://ethereum-magicians.org/t/erc-8525-fhe-interaction-framework-fhe-if/30542
- desc: |
  複数の関係者が完全に準同型暗号化された（FHE）オブジェクト上で計算を行い、誰も途中で復号せずに情報を特定のオーディエンスにリリースするためのフレームワーク。オブジェクトの識別、結合、認証、記録、拒否の方法を定義します。

## Protected Object
- ja: 保護されたオブジェクト
- related: [Fully Homomorphic Encryption, FHE Interaction Framework]
- auto_added: 2026-11-29
- auto_source_topic_id: 30542
- auto_source_url: https://ethereum-magicians.org/t/erc-8525-fhe-interaction-framework-fhe-if/30542
- desc: |
  FHEインタラクションフレームワークにおいて、完全に準同型暗号化された状態で、複数の関係者によって計算、更新されるデータオブジェクト。誰も途中で復号することなく処理されます。

## Crypto Profile
- ja: 暗号プロファイル
- related: [FHE Interaction Framework, Fully Homomorphic Encryption]
- auto_added: 2026-11-29
- auto_source_topic_id: 30542
- auto_source_url: https://ethereum-magicians.org/t/erc-8525-fhe-interaction-framework-fhe-if/30542
- desc: |
  FHEインタラクションフレームワークにおいて、保護されたオブジェクトに対する計算方法を定義する意味論的契約。データセマンティクス、エンコーディング、プログラム、正当性条件、制限、セキュリティステートメント、互換性などを含みます。

## Key Epoch
- ja: 鍵エポック
- related: [FHE Interaction Framework, Fully Homomorphic Encryption]
- auto_added: 2026-11-29
- auto_source_topic_id: 30542
- auto_source_url: https://ethereum-magicians.org/t/erc-8525-fhe-interaction-framework-fhe-if/30542
- desc: |
  FHEインタラクションフレームワークにおいて、鍵のマテリアル、アクセス構造、保持者、リリース定足数を定義する概念。アクティブ、リタイア、取り消しなどのステータスを持ち、以前のオブジェクトの引き継ぎ方法（保持、変換、リセット）を宣言します。

## Disclosure View
- ja: 開示ビュー
- related: [FHE Interaction Framework, Privacy]
- auto_added: 2026-11-29
- auto_source_topic_id: 30542
- auto_source_url: https://ethereum-magicians.org/t/erc-8525-fhe-interaction-framework-fhe-if/30542
- desc: |
  FHEインタラクションフレームワークにおいて、特定のオーディエンスにリリースされる情報の内容を定義するもの。どのオブジェクトから、どのプログラムによって、どの完全な出力で情報が提供されるかを指定し、プライバシーの境界を定めます。

## Community Sovereign Voting
- ja: コミュニティ主権投票
- related: [Outcome Determination System]
- auto_added: 2026-11-30
- auto_source_topic_id: 26313
- auto_source_url: https://ethresear.ch/t/unrig-a-prediction-market-protocol-that-needs-no-liquidity-and-cant-be-rigged/26313
- desc: |
  Unrigプロトコル内で結果決定を支援するために言及されている特定の投票メカニズム。市場の最終的な結果をコミュニティの合意に基づいて決定する役割を果たす。

## EIP Coordinator
- ja: EIPコーディネーター
- related: [EIP editor, EIP]
- auto_added: 2026-11-30
- auto_source_topic_id: 30553
- auto_source_url: https://ethereum-magicians.org/t/eip-editing-office-hour-eip-erc-meeting-121-december-1-2026/30553
- desc: |
  Ethereum Improvement Proposal (EIP)のプロセスを管理し、EIPエディターの作業を調整する役割。EIPの品質と一貫性を維持し、コミュニティからの提案を円滑に進める責任を負う。

## cell proofs
- ja: セル証明
- related: [Data Availability Sampling, DAS, Erasure Coding, Blob]
- auto_added: 2026-11-30
- auto_source_topic_id: 30552
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552
- desc: |
  データ可用性サンプリング（DAS）において、ブロックのデータが利用可能であることを検証するために使用される証明。ブロックデータを小さなセルに分割し、その一部をサンプリングして検証する際に、特定のセルが正しくエンコードされていることを示す。

## precompile overrides
- ja: プリコンパイル上書き
- related: [Precompile, EVM, eth_simulateV1]
- auto_added: 2026-11-30
- auto_source_topic_id: 30552
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552
- desc: |
  Ethereumの実行環境において、特定のブロック範囲やトランザクションに対して、既存のプリコンパイルコントラクトの動作を一時的に変更または上書きする機能。主にテストやシミュレーションの目的で使用される。

## engine_newPayloadV5
- ja: engine_newPayloadV5
- related: [Engine API, Execution Payload, Consensus Layer, Execution Layer]
- auto_added: 2026-11-30
- auto_source_topic_id: 30552
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552
- desc: |
  Ethereumの実行クライアントとコンセンサスクライアント間のEngine APIで、新しい実行ペイロードをコンセンサスレイヤーに提出するためのメソッドのバージョン5。ブロックの提案と構築プロセスにおいて重要な役割を果たす。

## getPayloadV6
- ja: getPayloadV6
- related: [Engine API, Execution Payload, Consensus Layer, Execution Layer]
- auto_added: 2026-11-30
- auto_source_topic_id: 30552
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552
- desc: |
  Ethereumの実行クライアントとコンセンサスクライアント間のEngine APIで、コンセンサスレイヤーが実行レイヤーから特定のブロックの実行ペイロードを取得するためのメソッドのバージョン6。ブロックの最終化と伝播に利用される。

## struct logger
- ja: 構造化ロガー
- related: [EVM, Debug API, callTracer, opcode tracer]
- auto_added: 2026-11-30
- auto_source_topic_id: 30552
- auto_source_url: https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552
- desc: |
  EthereumのデバッグAPIにおいて、EVMの実行ステップを構造化された形式で記録・出力する機能。トランザクションの実行フロー、状態変更、ガス消費などを詳細に分析するために利用される。

## Cryptographic Proof Attachment
- ja: 暗号証明のアタッチメント（Cryptographic Proof Attachment）
- related: [Cryptographic Proof, On-chain Asset, Dependency DAG]
- auto_added: 2026-11-30
- auto_source_topic_id: 30541
- auto_source_url: https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541
- desc: |
  オンチェーン資産に暗号証明アーティファクトを紐付け、それらの依存関係をDAGとして構成するための標準的なインターフェースを指します。このメカニズムにより、オフチェーンで生成された証明をオンチェーンで参照・検証できるようになります。

## Bounded Dependency DAGs
- ja: 境界付き依存関係DAG（Bounded Dependency DAGs）
- related: [DAG, Proof Composition]
- auto_added: 2026-11-30
- auto_source_topic_id: 30541
- auto_source_url: https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541
- desc: |
  暗号証明間の依存関係を表現するための、最大依存数（例: 16）が定められた有向非巡回グラフです。これにより、証明の構成と検証が可能になり、複雑な証明ロジックをモジュール化して管理できます。

## Proof Commitment
- ja: 証明コミットメント（Proof Commitment）
- related: [Commitment, Cryptographic Proof]
- auto_added: 2026-11-30
- auto_source_topic_id: 30541
- auto_source_url: https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541
- desc: |
  オフチェーンの暗号証明のハッシュなど、固定形状のコミットメントをオンチェーンの資産にバインドするための概念です。証明自体の内容を直接オンチェーンに置かずに、その存在と完全性を保証し、ストレージコストを削減します。

## B-hybrid Metadata Layout
- ja: Bハイブリッドメタデータレイアウト（B-hybrid Metadata Layout）
- related: [Metadata, On-chain Storage]
- auto_added: 2026-11-30
- auto_source_topic_id: 30541
- auto_source_url: https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541
- desc: |
  メタデータを効率的に保存するためのレイアウト設計です。完全なメタデータはイベントとして発行される一方で、オンチェーンにはそのハッシュ、ワードアラインされた先頭部分、および長さのみが永続化されます。これにより、オンチェーンストレージを最適化します。

## Compact Pointers
- ja: コンパクトポインタ（Compact Pointers）
- related: [IPFS, Arweave, Off-chain Data]
- auto_added: 2026-11-30
- auto_source_topic_id: 30541
- auto_source_url: https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541
- desc: |
  IPFSやArweaveのCID、アテステーションのUIDなど、オフチェーンに保存されたデータや証明を参照するための簡潔な識別子です。オンチェーンストレージのコストを削減しつつ、オフチェーンデータの参照を可能にします。

## AI Cell Completeness Framework
- ja: AIセル完全性フレームワーク (ACCF)
- aliases: [ACCF]
- related: [AI Cell, cell-complete]
- auto_added: 2026-11-30
- auto_source_topic_id: 30539
- auto_source_url: https://ethereum-magicians.org/t/erc-8523-ai-cell-completeness-framework-accf/30539
- desc: |
  AIユニットが独立した参加者として信頼できる状態（セル完全性）を定義し、そのライフサイクル全体でこの状態が維持されることを保証するためのERCドラフト。インフラ、プロトコル、経済の3つの軸で要件を定める。

## cell-complete
- ja: セル完全な
- related: [AI Cell, AI Cell Completeness Framework]
- auto_added: 2026-11-30
- auto_source_topic_id: 30539
- auto_source_url: https://ethereum-magicians.org/t/erc-8523-ai-cell-completeness-framework-accf/30539
- desc: |
  AI Cell Completeness Framework (ACCF) において、AIユニットが宣言された境界、職務、構成、プロファイル、および指定された時間において、インフラ、プロトコル、経済の3つの要件セットをすべて満たしている状態。この状態のユニットはAI Cellと呼ばれる。

## AI Cell
- ja: AIセル
- related: [cell-complete, AI Cell Completeness Framework]
- auto_added: 2026-11-30
- auto_source_topic_id: 30539
- auto_source_url: https://ethereum-magicians.org/t/erc-8523-ai-cell-completeness-framework-accf/30539
- desc: |
  AI Cell Completeness Framework (ACCF) において、セル完全な状態にあるAIユニットを指す。独立して動作し、維持・管理され、ルールに従い、経済的に自立できる能力を持つ。

## Unit Descriptor
- ja: ユニット記述子
- related: [AI Cell Completeness Framework, Cell Manifest]
- auto_added: 2026-11-30
- auto_source_topic_id: 30539
- auto_source_url: https://ethereum-magicians.org/t/erc-8523-ai-cell-completeness-framework-accf/30539
- desc: |
  AI Cell Completeness Framework (ACCF) の主要なオブジェクトの一つ。AIユニットが「誰であるか」「何に責任を持つか」「どのように制御されるか」を定義する。

## Cell Manifest
- ja: セルマニフェスト
- related: [AI Cell Completeness Framework, Unit Descriptor]
- auto_added: 2026-11-30
- auto_source_topic_id: 30539
- auto_source_url: https://ethereum-magicians.org/t/erc-8523-ai-cell-completeness-framework-accf/30539
- desc: |
  AI Cell Completeness Framework (ACCF) の主要なオブジェクトの一つ。AIユニットの構成、状態材料、依存関係、および個別にコミットされたエントリでの承認を記述する。

## Learning With Errors
- ja: 学習誤差問題 (LWE)
- aliases: [LWE]
- related: [Ring LWE, Module LWE, Plain LWE, lattice-based schemes]
- auto_added: 2026-12-01
- auto_source_topic_id: 26316
- auto_source_url: https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316
- desc: |
  格子ベース暗号の基礎となる数学的問題。ノイズを含む線形方程式系を解く困難性に基づき、量子耐性暗号の候補として研究されている。Ring LWEやModule LWEなどの派生形がある。

## Indistinguishability Obfuscation
- ja: 識別不能性難読化 (iO)
- aliases: [iO]
- related: [Obfuscation, Virtual Black-Box Obfuscation]
- auto_added: 2026-12-01
- auto_source_topic_id: 26316
- auto_source_url: https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316
- desc: |
  プログラムの機能は保ちつつ、その内部構造や実装の詳細を、機能が同じ別のプログラムと区別できないように隠蔽する暗号技術。非常に強力な難読化の概念であり、その実現は困難とされている。

## Virtual Black-Box Obfuscation (lite)
- ja: 仮想ブラックボックス難読化 (VBB-lite)
- aliases: [VBB-lite]
- related: [Obfuscation, Indistinguishability Obfuscation]
- auto_added: 2026-12-01
- auto_source_topic_id: 26316
- auto_source_url: https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316
- desc: |
  プログラムの難読化に関するセキュリティ概念の一つで、難読化されたプログラムが、そのプログラムをブラックボックスとしてアクセスするのと同程度の情報しか漏洩しないことを意味する。VBBの緩和されたバージョン。

## Bigkey Cryptography
- ja: ビッグキー暗号
- related: [Obfuscation, Fully Homomorphic Encryption]
- auto_added: 2026-12-01
- auto_source_topic_id: 26316
- auto_source_url: https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316
- desc: |
  暗号システムのセキュリティが、鍵や暗号化されたオブジェクトの巨大なサイズに由来するという暗号設計のパラダイム。攻撃者の計算能力がオブジェクトのサイズに対して限定される場合に有効とされる。

## Batched Hiding
- ja: バッチ隠蔽
- related: [Obfuscation, Local Mixing, Tensor Products Obfuscation]
- auto_added: 2026-12-01
- auto_source_topic_id: 26316
- auto_source_url: https://ethresear.ch/t/some-non-consensus-optimistic-predictions-on-the-future-of-fhe-and-obfuscation-given-recent-lattice-news/26316
- desc: |
  巨大な数学的オブジェクト内に複数の演算やロジックゲートを並行して隠蔽する手法。個々の隠蔽対象が互いにノイズとして機能し、効率的に多数の計算を同時に保護することを目指す。

## Storage Slot
- ja: ストレージスロット
- related: [EVM, Contract Storage, State Trie]
- auto_added: 2026-12-01
- auto_source_topic_id: 26315
- auto_source_url: https://ethresear.ch/t/exploring-grouping-storage-slots-in-the-database-layer/26315
- desc: |
  Ethereum Virtual Machine (EVM) において、スマートコントラクトがデータを永続的に保存するために使用する32バイトの記憶領域です。各コントラクトには最大2^256個のスロットが割り当てられ、コンパイラによってデータの配置が決定されます。

## Mapping (Solidity)
- ja: マッピング (Solidity)
- related: [Solidity, Contract Storage, Hash-derived Position]
- auto_added: 2026-12-01
- auto_source_topic_id: 26315
- auto_source_url: https://ethresear.ch/t/exploring-grouping-storage-slots-in-the-database-layer/26315
- desc: |
  Solidityにおけるキーと値のペアを格納するためのデータ構造です。キーのハッシュ値に基づいてストレージスロットが決定されるため、通常、各エントリはストレージ内で孤立した位置に配置されることが多いです。

## Page-based Storage Scheme
- ja: ページベースストレージスキーム
- related: [EIP-6800, EIP-8297, Storage Slot]
- auto_added: 2026-12-01
- auto_source_topic_id: 26315
- auto_source_url: https://ethresear.ch/t/exploring-grouping-storage-slots-in-the-database-layer/26315
- desc: |
  ストレージスロットを固定サイズの「ページ」または「グループ」にまとめて扱うことで、ディスクI/Oの効率化やキャッシュ利用の最適化を目指すストレージ設計思想です。EIP-6800やEIP-8297などで提案されています。

## Stem (EIP-8297)
- ja: ステム (EIP-8297)
- related: [EIP-8297, Partitioned Binary Trie, Storage Slot]
- auto_added: 2026-12-01
- auto_source_topic_id: 26315
- auto_source_url: https://ethresear.ch/t/exploring-grouping-storage-slots-in-the-database-layer/26315
- desc: |
  EIP-8297で提案されているPartitioned Binary Trieにおけるストレージスロットのグループ化単位です。256個の連続するストレージスロットを一つのステムとして扱い、ツリー構造内で兄弟関係として配置されます。

## Header Stem (EIP-8297)
- ja: ヘッダーステム (EIP-8297)
- related: [EIP-8297, Account Abstraction, Stem (EIP-8297)]
- auto_added: 2026-12-01
- auto_source_topic_id: 26315
- auto_source_url: https://ethresear.ch/t/exploring-grouping-storage-slots-in-the-database-layer/26315
- desc: |
  EIP-8297で提案されるPartitioned Binary Trieにおいて、アカウントの残高、nonce、コードハッシュなどのヘッダー情報と、最初の64個のストレージスロットを格納する特別なステムです。アカウントデータと密接に関連するスロットを効率的に管理します。

## aggregate signatures
- ja: 集約署名
- aliases: [non-interactive multi-signature]
- related: [hash-based signatures, SNARKs, knowledge extractor]
- auto_added: 2026-12-01
- auto_source_topic_id: 26314
- auto_source_url: https://ethresear.ch/t/should-we-account-for-the-extractor-caused-security-loss/26314
- desc: |
  複数の個別の署名を1つの短い署名にまとめることができるスキーム。SNARKsを用いて、複数のハッシュベース署名を効率的に検証するために利用される。

## knowledge extractor
- ja: 知識抽出器
- aliases: [extractor]
- related: [SNARKs, knowledge soundness]
- auto_added: 2026-12-01
- auto_source_topic_id: 26314
- auto_source_url: https://ethresear.ch/t/should-we-account-for-the-extractor-caused-security-loss/26314
- desc: |
  SNARKsのセキュリティ証明において、有効な証明から証人（witness）を抽出する仮想的なアルゴリズム。その実行時間は、集約署名スキームの証明可能なセキュリティレベルに直接影響を与える。

## bit security
- ja: ビットセキュリティ
- related: [random oracle model, strong unforgeability]
- auto_added: 2026-12-01
- auto_source_topic_id: 26314
- auto_source_url: https://ethresear.ch/t/should-we-account-for-the-extractor-caused-security-loss/26314
- desc: |
  暗号スキームのセキュリティ強度を示す指標で、攻撃者がスキームを破るために必要な計算量と成功確率の関係を定義する。通常、2^λの計算量で成功確率が1/2^λとなる場合にλビットセキュリティと表現される。

## indirect prompt injection
- ja: 間接プロンプトインジェクション
- related: [prompt injection attack, adversarial prompt injection attack]
- auto_added: 2026-12-01
- auto_source_topic_id: 30564
- auto_source_url: https://ethereum-magicians.org/t/ai-agents-in-daos-what-should-be-the-boundary-of-agent-authority/30564
- desc: |
  AIエージェントが外部のコンテンツ（フォーラム投稿、提案書、SNS投稿など）を読み込んだ際に、その中に隠された悪意のある指示をコマンドとして解釈し、DAOに損害を与える行動を取る攻撃手法。通常のコンテンツが攻撃ベクトルとなる。

## Agent swarms
- ja: エージェントスウォーム（AIエージェント群）
- related: [AI agent]
- auto_added: 2026-12-01
- auto_source_topic_id: 30564
- auto_source_url: https://ethereum-magicians.org/t/ai-agents-in-daos-what-should-be-the-boundary-of-agent-authority/30564
- desc: |
  複数のAIエージェントが協調して、リサーチ、ナラティブ作成、提案提出、トークン取引、ガバナンス監視、トランザクション実行などの複雑なタスクを行う状態。DAOにおける新たなリスクとして、協調的な攻撃や誤ったコンセンサス形成の可能性を指摘される。

## Authority design problem
- ja: 権限設計問題
- related: [AI agent, mechanism design]
- auto_added: 2026-12-01
- auto_source_topic_id: 30564
- auto_source_url: https://ethereum-magicians.org/t/ai-agents-in-daos-what-should-be-the-boundary-of-agent-authority/30564
- desc: |
  AIエージェントに与える権限の範囲と制御に関する設計上の課題。特にWeb3環境において、エージェントが自律的にトランザクション署名や資金移動などの行動を起こす際に、価値、受取人、頻度などに対する厳格な制御が不足している場合に発生する問題。

## Silver p2p
- ja: Silver P2P
- related: [P2P networking]
- auto_added: 2026-12-01
- auto_source_topic_id: 30557
- auto_source_url: https://ethereum-magicians.org/t/p2p-networking-12-december-02-2026/30557
- desc: |
  EthereumのP2Pネットワーキングに関する特定のプロトコルまたはイニシアチブ。Vlad氏によって提案または開発されている。

## ACE-GF
- ja: ACE-GF (Atomic Cryptographic Entity Generative Framework)
- aliases: [Atomic Cryptographic Entity Generative Framework]
- related: [cryptographic agility, post-quantum cryptography]
- auto_added: 2026-12-04
- auto_source_topic_id: 26330
- auto_source_url: https://ethresear.ch/t/separating-identity-from-algorithm-ace-gf-and-cryptographic-agility-for-the-post-quantum-era/26330
- desc: |
  暗号学的アイデンティティと個別のアルゴリズムを分離し、単一のシークレットルートから決定論的かつ隔離されたキーを導出するフレームワーク。アルゴリズムの追加や耐量子移行においてアイデンティティを変更する必要をなくす。

## Root Entropy Value
- ja: ルートエントロピー値 (REV)
- aliases: [REV]
- related: [ACE-GF, hierarchical key derivation]
- auto_added: 2026-12-04
- auto_source_topic_id: 26330
- auto_source_url: https://ethresear.ch/t/separating-identity-from-algorithm-ace-gf-and-cryptographic-agility-for-the-post-quantum-era/26330
- desc: |
  アイデンティティの根幹となる256ビットのランダム値。平文として保存されることはなく、資格情報から派生した鍵で暗号化されたシールドアーティファクトの内部にのみ存在する。

## cryptographic agility
- ja: 暗号学的アジリティ
- related: [ACE-GF, post-quantum cryptography]
- auto_added: 2026-12-04
- auto_source_topic_id: 26330
- auto_source_url: https://ethresear.ch/t/separating-identity-from-algorithm-ace-gf-and-cryptographic-agility-for-the-post-quantum-era/26330
- desc: |
  システム全体を変更することなく、暗号アルゴリズム（署名方式やハッシュ関数など）を新しいものに移行・換装できる特性。ポスト量子暗号への移行において重要な概念とされる。

## sealed artifact
- ja: シールドアーティファクト
- related: [Root Entropy Value, Argon2id]
- auto_added: 2026-12-04
- auto_source_topic_id: 26330
- auto_source_url: https://ethresear.ch/t/separating-identity-from-algorithm-ace-gf-and-cryptographic-agility-for-the-post-quantum-era/26330
- desc: |
  ルートエントロピー値などの機密データを、資格情報から派生した鍵を用いて暗号化および認証された状態で安全に保存するための構造化されたデータパッケージ。

## proof of inference
- ja: 推論証明 (proof of inference)
- aliases: [proof of correct inference]
- related: [zero-knowledge proof, verified inference]
- auto_added: 2026-12-04
- auto_source_topic_id: 26328
- auto_source_url: https://ethresear.ch/t/how-faithful-is-an-integer-llm-pre-registered-measurements-on-tinyllama-1-1b-with-shift-only-integer-arithmetic/26328
- desc: |
  機械学習モデルの推論計算が特定の回路やパイプラインに従って正確に実行されたことを検証するためのゼロ知識証明。

## teacher-forced top-1 agreement
- ja: 教示的トップ1一致率 (teacher-forced top-1 agreement)
- related: [held-out argmax agreement]
- auto_added: 2026-12-04
- auto_source_topic_id: 26328
- auto_source_url: https://ethresear.ch/t/how-faithful-is-an-integer-llm-pre-registered-measurements-on-tinyllama-1-1b-with-shift-only-integer-arithmetic/26328
- desc: |
  浮動小数点モデルの正解コンテキストを入力した際、量子化された整数モデルの推論結果のグリード出力がトップ1で一致する割合。

## BabyBear
- ja: BabyBear素数体
- related: [Mersenne-31, 31-bit prime fields]
- auto_added: 2026-12-04
- auto_source_topic_id: 26328
- auto_source_url: https://ethresear.ch/t/how-faithful-is-an-integer-llm-pre-registered-measurements-on-tinyllama-1-1b-with-shift-only-integer-arithmetic/26328
- desc: |
  SNARKやSTARKなどのゼロ知識証明システムで効率的な演算を行うために利用される、31ビットの特殊な素数体（p = 2^31 - 2^27 + 1）。

## Mersenne-31
- ja: Mersenne-31素数体
- related: [BabyBear, 31-bit prime fields]
- auto_added: 2026-12-04
- auto_source_topic_id: 26328
- auto_source_url: https://ethresear.ch/t/how-faithful-is-an-integer-llm-pre-registered-measurements-on-tinyllama-1-1b-with-shift-only-integer-arithmetic/26328
- desc: |
  効率的なゼロ知識証明の構築に適した、メルセンヌ素数に基づく31ビットの有限体（p = 2^31 - 1）。

## block-Hadamard
- ja: ブロックアダマール変換 (block-Hadamard)
- related: [Hadamard rotation]
- auto_added: 2026-12-04
- auto_source_topic_id: 26328
- auto_source_url: https://ethresear.ch/t/how-faithful-is-an-integer-llm-pre-registered-measurements-on-tinyllama-1-1b-with-shift-only-integer-arithmetic/26328
- desc: |
  ニューラルネットワークの量子化において、外れ値チャネルの影響を軽減し精度を維持するために適用される関数保存型の直交変換手法。

## stealth payments
- ja: ステルス決済
- related: [stealth address, ERC-5564]
- auto_added: 2026-12-05
- auto_source_topic_id: 26337
- auto_source_url: https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337
- desc: |
  受取人のプライバシーを保護するために、送信者が毎回一意の使い捨てアドレス（ステルスアドレス）を生成して送金を行う仕組み。ブロックチェーン上の取引履歴から受取人の身元や残高が追跡されるのを防ぐために利用される。

## meta-address
- ja: メタアドレス
- related: [stealth address, ERC-6538]
- auto_added: 2026-12-05
- auto_source_topic_id: 26337
- auto_source_url: https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337
- desc: |
  ステルスアドレスの生成に必要な公開鍵やビュータグなどを束ねた識別子であり、受取人が自身の公開プロフィールとして事前にレジストリに登録しておく情報。送信者はこのメタアドレスを参照して毎回異なるワンタイムアドレスを派生させる。

## registry commitment
- ja: レジストリコミットメント
- related: [commitment tree, state expiry]
- auto_added: 2026-12-05
- auto_source_topic_id: 26337
- auto_source_url: https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337
- desc: |
  オンチェーンのレジストリに大容量のデータを直接保存する代わりにハッシュ値（コミットメント）のみを記録し、実際のデータ本体はログやオフチェーンに逃がすことでストレージコストを大幅に削減する設計パターン。

## MIGRA
- ja: MIGRA
- related: [post-quantum reserve, MODE_PQ]
- auto_added: 2026-12-06
- auto_source_topic_id: 26347
- auto_source_url: https://ethresear.ch/t/a-standalone-slh-dsa-verifier-and-a-dormant-post-quantum-reserve-for-ethereum-accounts/26347
- desc: |
  アカウントのアドレスを変更することなく、古典的な署名方式からポスト量子暗号による承認方式へと永久に切り替えるためのチェーン非依存の操作。

## MODE_PQ
- ja: MODE_PQ
- related: [MIGRA, post-quantum reserve]
- auto_added: 2026-12-06
- auto_source_topic_id: 26347
- auto_source_url: https://ethresear.ch/t/a-standalone-slh-dsa-verifier-and-a-dormant-post-quantum-reserve-for-ethereum-accounts/26347
- desc: |
  ネットワークコピーにおいて、古典的な署名パスをすべて無効化し、ポスト量子暗号による承認モードへと恒久的に移行した状態を示すフラグまたはステータス。

## quantum canary
- ja: 量子カナリア
- related: [post-quantum, MIGRA]
- auto_added: 2026-12-06
- auto_source_topic_id: 26347
- auto_source_url: https://ethresear.ch/t/a-standalone-slh-dsa-verifier-and-a-dormant-post-quantum-reserve-for-ethereum-accounts/26347
- desc: |
  量子コンピュータの脅威を自動的に検知して量子耐性への移行を促す仕組みのことで、現状の設計には自動的なものは存在せず、ユーザーの判断による手動の移行が必要となる。

## ACVP
- ja: ACVP (Automated Cryptographic Validation Protocol)
- aliases: [Automated Cryptographic Validation Protocol]
- related: [SLH-DSA, FIPS 205]
- auto_added: 2026-12-06
- auto_source_topic_id: 26347
- auto_source_url: https://ethresear.ch/t/a-standalone-slh-dsa-verifier-and-a-dormant-post-quantum-reserve-for-ethereum-accounts/26347
- desc: |
  NISTが提供する自動暗号検証プロトコルであり、実装の正当性をテストするためにSLH-DSAなどの検証器のテストベクトルとして利用される。

## stealth address
- ja: ステルスアドレス (stealth address)
- aliases: [stealth addresses]
- related: [erc-5564, erc-6538]
- auto_added: 2026-12-06
- auto_source_topic_id: 26345
- auto_source_url: https://ethresear.ch/t/state-of-stealth-payment-readiness-across-22-ethereum-wallets/26345
- desc: |
  送信者が受取人の公開鍵から毎回異なる一意のワンタイムアドレスを生成し、プライバシーを保護しながら送受信を行う仕組みです。

## erc-8441
- ja: ERC-8441
- related: [erc-5564, post-quantum]
- auto_added: 2026-12-06
- auto_source_topic_id: 26345
- auto_source_url: https://ethresear.ch/t/state-of-stealth-payment-readiness-across-22-ethereum-wallets/26345
- desc: |
  ML-KEM-768とsecp256k1を組み合わせたハイブリッド方式により、将来の量子コンピューター攻撃に対する耐性を持たせたステルスアドレスのアナウンス拡張提案です。

## announcer
- ja: アナウンサー (announcer)
- aliases: [canonical announcer]
- related: [erc-5564, stealth address]
- auto_added: 2026-12-06
- auto_source_topic_id: 26345
- auto_source_url: https://ethresear.ch/t/state-of-stealth-payment-readiness-across-22-ethereum-wallets/26345
- desc: |
  ステルスアドレス送金時に、受取人がオンチェーンでトランザクションを検知できるように公開アナウンスメントを発行・記録するためのコントラクトやモジュールです。

## Permit2
- ja: Permit2
- related: [EIP-2612, permit]
- auto_added: 2026-12-07
- auto_source_topic_id: 26358
- auto_source_url: https://ethresear.ch/t/in-place-account-migration-leaves-ecdsa-authority-alive-in-tokens-seaport-and-safe-a-behavioral-census/26358
- desc: |
  Uniswapによって開発されたトークン承認管理システム。安全かつ柔軟なオフチェーン署名によるトークン転送や期限付き許可を複数のコントラクト間で共有できるようにする。

## EIP-8151
- ja: EIP-8151
- related: [ecrecover, EIP-7702]
- auto_added: 2026-12-07
- auto_source_topic_id: 26358
- auto_source_url: https://ethresear.ch/t/in-place-account-migration-leaves-ecdsa-authority-alive-in-tokens-seaport-and-safe-a-behavioral-census/26358
- desc: |
  アカウントがコードを持っている場合にecrecoverの挙動を制限し、量子耐性への移行期における脆弱性を防ぐための提案。

## completeness of the participant set
- ja: 参加者セットの完全性
- related: [ballot secrecy, eligibility]
- auto_added: 2026-12-08
- auto_source_topic_id: 26363
- auto_source_url: https://ethresear.ch/t/completeness-of-the-participant-set-how-do-you-account-for-the-ones-who-never-submit/26363
- desc: |
  投票などのプロトコルにおいて、記録された参加者全員がもれなくカウントされ、かつそれ以外の不正な参加者が含まれていないことを保証する要件。提出しなかった者も含めて検証対象とすることの難しさが議論される。

## tally completeness
- ja: 集計の完全性
- related: [completeness of the participant set]
- auto_added: 2026-12-08
- auto_source_topic_id: 26363
- auto_source_url: https://ethresear.ch/t/completeness-of-the-participant-set-how-do-you-account-for-the-ones-who-never-submit/26363
- desc: |
  提出されたすべての有効な投票用紙が一部のみ抜き取られることなく最終結果に反映されていることを指す性質。参加者セットの完全性とは区別される。

## sponge construction
- ja: スポンジ構造 (sponge construction)
- aliases: [sponge, sponge function]
- related: [Keccak, indifferentiability]
- auto_added: 2026-12-10
- auto_source_topic_id: 26389
- auto_source_url: https://ethresear.ch/t/sequential-unwrapped-permutation-combiners-vs-salted-xor-for-post-quantum-hash-signatures-lean-4-proofs-and-armv8-hardware-benchmarks/26389
- desc: |
  任意の長さの入力から任意の長さの出力を生成できる、内部置換を用いたハッシュ関数や認証付き暗号のフレームワーク。Keccakなどで採用されている。

## indifferentiability
- ja: 非識別性 (indifferentiability)
- aliases: [indifferentiability framework]
- related: [random oracle model, ideal permutation]
- auto_added: 2026-12-10
- auto_source_topic_id: 26389
- auto_source_url: https://ethresear.ch/t/sequential-unwrapped-permutation-combiners-vs-salted-xor-for-post-quantum-hash-signatures-lean-4-proofs-and-armv8-hardware-benchmarks/26389
- desc: |
  構成法（スポンジやFeistel構造など）が理想的なプリミティブ（ランダムオラクルや理想置換）と見分けがつかないことを示す暗号学的セキュリティ概念。

## Luby-Rackoff
- ja: Luby-Rackoff構造 (Luby-Rackoff)
- aliases: [Luby-Rackoff theorem, Luby-Rackoff construction]
- related: [Feistel network, SPRP]
- auto_added: 2026-12-10
- auto_source_topic_id: 26389
- auto_source_url: https://ethresear.ch/t/sequential-unwrapped-permutation-combiners-vs-salted-xor-for-post-quantum-hash-signatures-lean-4-proofs-and-armv8-hardware-benchmarks/26389
- desc: |
  擬似ランダム関数から擬似ランダム置換（PRP）や強擬似ランダム置換（SPRP）を構築するためのFeistelネットワーク構造。

## market manipulation threshold
- ja: 市場操作しきい値 (market manipulation threshold)
- related: [metric manipulation threshold, counter-manipulation window]
- auto_added: 2026-12-10
- auto_source_topic_id: 26388
- auto_source_url: https://ethresear.ch/t/addressing-the-self-fulfilling-manipulation-attack-against-futarchy/26388
- desc: |
  フューチャーキー（futarchy）の予測市場において、アタッカーがパス市場（pass market）を操作するために購入できる最大ロング保有量の限界を指す。このしきい値を超えると、操作者の予算が枯渇し、市場は実質的に操作から解放される。

## metric manipulation threshold
- ja: メトリクス操作しきい値 (metric manipulation threshold)
- related: [market manipulation threshold, counter-manipulation window]
- auto_added: 2026-12-10
- auto_source_topic_id: 26388
- auto_source_url: https://ethresear.ch/t/addressing-the-self-fulfilling-manipulation-attack-against-futarchy/26388
- desc: |
  フューチャーキーにおいて、アタッカーが十分なロングポジションを保有した結果、ターゲットのメトリクス（指標）を人工的に引き上げて利益を得ることが合理的になる保有量のしきい値。これを超えると、逆張りトレーダーへの逆選択（adverse selection）リスクが生じる。

## counter-manipulation window
- ja: 逆操作ウィンドウ (counter-manipulation window)
- related: [market manipulation threshold, metric manipulation threshold]
- auto_added: 2026-12-10
- auto_source_topic_id: 26388
- auto_source_url: https://ethresear.ch/t/addressing-the-self-fulfilling-manipulation-attack-against-futarchy/26388
- desc: |
  市場操作しきい値とメトリクス操作しきい値の間に存在するギャップであり、この範囲内ではインフォームド・トレーダー（情報通のトレーダー）が安全にショートポジションを構築して不正操作に対抗できる。フューチャーキーにおける市場の操作耐性を測る重要な領域である。

## metric cost acceleration
- ja: メトリクス費用加速性 (metric cost acceleration)
- related: [metric manipulation threshold]
- auto_added: 2026-12-10
- auto_source_topic_id: 26388
- auto_source_url: https://ethresear.ch/t/addressing-the-self-fulfilling-manipulation-attack-against-futarchy/26388
- desc: |
  フューチャーキーにおけるメトリクス（評価指標）を操作する際、操作規模の拡大に対して総コストがどの程度急速に増加するかを表す性質。コストが非線形に急増するほど、メトリクス操作しきい値が引き上げられ、操作耐性が高まる。

## AuthKEM
- ja: AuthKEM
- related: [ML-KEM-768]
- auto_added: 2026-12-10
- auto_source_topic_id: 26386
- auto_source_url: https://ethresear.ch/t/identifying-nodes-with-post-quantum-keys/26386
- desc: |
  TLS等において鍵カプセル化メカニズムを利用して認証を同時に行うための仕様およびプロトコル。ポスト量子時代における効率的な相互認証の選択肢として検討されている。

## QRPM
- ja: 量子ランダム順列モデル (Quantum Random Permutation Model)
- aliases: [quantum random permutation model]
- related: [qrom, sponge construction]
- auto_added: 2026-12-10
- auto_source_topic_id: 26382
- auto_source_url: https://ethresear.ch/t/post-quantum-soundness-of-leanvm-a-58-bit-bound-in-a-two-oracle-qrom-and-what-is-still-open/26382
- desc: |
  ブロック暗号や暗号学的置換（Keccak-fなど）を双方向から量子クエリ可能なランダム順列としてモデリングする枠組み。

## CDHZ framework
- ja: CDHZフレームワーク
- aliases: [CDHZ]
- related: [bcs transformation, knowledge soundness]
- auto_added: 2026-12-10
- auto_source_topic_id: 26382
- auto_source_url: https://ethresear.ch/t/post-quantum-soundness-of-leanvm-a-58-bit-bound-in-a-two-oracle-qrom-and-what-is-still-open/26382
- desc: |
  Chiesa, Di, Hu, Zhengによる、対話型オラクル削減のためのBCS変換のポスト量子知識健全性を証明するためのフレームワーク。

## arithmetized random oracle
- ja: 算術化ランダムオラクル (Arithmetized Random Oracle)
- aliases: [AROM]
- related: [zkvm, arithmetic circuit]
- auto_added: 2026-12-10
- auto_source_topic_id: 26382
- auto_source_url: https://ethresear.ch/t/post-quantum-soundness-of-leanvm-a-58-bit-bound-in-a-two-oracle-qrom-and-what-is-still-open/26382
- desc: |
  回路内でハッシュ関数などのランダムオラクル評価を算術化（制約系に組み込み）する手法およびそのギャップに関する概念。

## Protocol One
- ja: プロトコル・ワン (Protocol One)
- related: [ZK Protocol One, subjective finality]
- auto_added: 2026-12-10
- auto_source_topic_id: 26352
- auto_source_url: https://ethresear.ch/t/protocol-one-interop-without-added-trust-assumptions/26352
- desc: |
  L1のメッセージ順序付けを活用し、追加の信頼仮定やライトクライアント、オラクル、紛争期間なしで、同一L1上の2つのロールアップ間で非同期な資産相互運用を実現する設計手法。各当事者が自らのファイナリティの見解に従ってエスクローやマッチングを行い、再編成リスクを自己管理する。

## subjective finality
- ja: 主観的ファイナリティ (subjective finality)
- related: [Protocol One, intent-based]
- auto_added: 2026-12-10
- auto_source_topic_id: 26352
- auto_source_url: https://ethresear.ch/t/protocol-one-interop-without-added-trust-assumptions/26352
- desc: |
  クロスチェーンのインテント転送において、共有された検証コンポーネントに依存せず、各当事者が独自の基準（複数のRPCプロバイダの調査や特定のファイナリティ待機など）に基づいて状態が確定したとみなす仕組み。当事者自身がそれぞれの再編成リスクを負うことで、追加の信頼仮定を排除する。

## ZK Protocol One
- ja: ZKプロトコル・ワン (ZK Protocol One)
- related: [Protocol One]
- auto_added: 2026-12-10
- auto_source_topic_id: 26352
- auto_source_url: https://ethresear.ch/t/protocol-one-interop-without-added-trust-assumptions/26352
- desc: |
  Protocol OneのL1による順序付けをデータ可用性（DA）レイヤーに置き換え、ゼロ知識証明を用いて任意のチェーン間での相互運用を可能にした拡張設計。共通のDAレイヤーと証明システムを信頼の基盤とする。

## intent-based
- ja: インテントベース (intent-based)
- related: [Protocol One, subjective finality]
- auto_added: 2026-12-10
- auto_source_topic_id: 26352
- auto_source_url: https://ethresear.ch/t/protocol-one-interop-without-added-trust-assumptions/26352
- desc: |
  ユーザーが希望する状態や条件（インテント）を宣言し、ソルバーやマーケットメイカーがその条件を満たす実行を肩代わりして後から決済を受ける取引デザインの総称。クロスチェーンのブリッジやスワップにおいて広く利用されている。

## leanpcs
- ja: leanPCS
- aliases: [leanPCS]
- related: [stark, eip-8288]
- auto_added: 2026-12-10
- auto_source_topic_id: 30705
- auto_source_url: https://ethereum-magicians.org/t/eip-8291-post-quantum-privacy-pool-for-ethereum/30705
- desc: |
  EthereumにおけるSTARK検証のための軽量な多項式コミットメント・証明検証スキーム。EIP-8288で導入され、信頼できるセットアップ（Trusted Setup）を不要にしつつ効率的な検証を提供する。

## shielded pool
- ja: シールドプール
- aliases: [shielded pools]
- related: [privacy pool, zero-knowledge proof]
- auto_added: 2026-12-10
- auto_source_topic_id: 30705
- auto_source_url: https://ethereum-magicians.org/t/eip-8291-post-quantum-privacy-pool-for-ethereum/30705
- desc: |
  ゼロ知識証明などの暗号技術を活用してユーザーの残高や取引履歴を秘匿しながらトークンのやり取りを可能にするスマートコントラクト上のプール。

## parallel execution
- ja: 並列実行
- related: [EIP-7928, block-level access lists]
- auto_added: 2026-12-11
- auto_source_topic_id: 26399
- auto_source_url: https://ethresear.ch/t/which-transaction-first-ordering-parallel-execution-under-eip-7928-measured-on-mainnet/26399
- desc: |
  複数のトランザクションを複数のCPUコアやスレッドで同時に処理し、ブロック処理のスループットを向上させるアプローチ。

## revm
- ja: REVM (Rust Ethereum Virtual Machine)
- related: [evm]
- auto_added: 2026-12-11
- auto_source_topic_id: 26399
- auto_source_url: https://ethresear.ch/t/which-transaction-first-ordering-parallel-execution-under-eip-7928-measured-on-mainnet/26399
- desc: |
  Rustで実装された高速なEthereum仮想マシン（EVM）の実行クライアント実装。

## E-SHRINCS
- ja: E-SHRINCS
- related: [post-quantum, ephemeral-accounts]
- auto_added: 2026-12-12
- auto_source_topic_id: 26409
- auto_source_url: https://ethresear.ch/t/e-shrincs-ephemeral-key-post-quantum-accounts-for-ethereum/26409
- desc: |
  Ethereumにおける耐量子計算機暗号に対応した、一時鍵を活用するアカウント設計手法。将来の量子攻撃リスクに備え、トランザクション署名などに短命な鍵ペアを利用するアプローチを示す。

## typed regulatory uniformity
- ja: 型付き規制の均一性 (Typed Regulatory Uniformity)
- aliases: [TRUST]
- related: [security-token standard, ERC-8546]
- auto_added: 2026-12-12
- auto_source_topic_id: 26406
- auto_source_url: https://ethresear.ch/t/order-matters-formal-verification-of-regulatory-actions-on-security-tokens/26406
- desc: |
  セキュリティトークンにおける凍結や没収などの規制アクションを型付けされた個別のコマンドとして扱い、処理の一貫性と透明性を保証する設計原則。

## burn-on-use payments
- ja: 利用時バーン型支払い（Burn-on-use payments）
- related: [burn-and-mint]
- auto_added: 2026-12-13
- auto_source_topic_id: 26412
- auto_source_url: https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412
- desc: |
  サービス等の利用時に行われる支払いの全額をバーン（消却）することで、販売者側の収益やロックインのインセンティブを排除する経済メカニズム。収益目的の販売をなくし、真に有用なサービスの利用のみを動機付ける。

## verifiable AI judge
- ja: 検証可能AIジャッジ（Verifiable AI judge）
- related: [fraud proof]
- auto_added: 2026-12-13
- auto_source_topic_id: 26412
- auto_source_url: https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412
- desc: |
  コントリビューションの価値や有害性を客観的に評価するAIモデルに対し、その判定結果を不正証明書（fraud proof）等を用いて検証・異議申し立て可能にした仕組み。委員会による主観的評価や政治的対立を回避し、自動かつ透明性の高い評価を実現する。

## mint/burn equilibrium
- ja: ミント・バーン均衡（Mint/burn equilibrium）
- auto_added: 2026-12-13
- auto_source_topic_id: 26412
- auto_source_url: https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412
- desc: |
  トークンの新規発行量（ミント）と消費時の消却量（バーン）のバランスを保ち、トークンの過度なインフレやデフレを防ぐための経済モデルおよび調達ルール。

## WOTS+C
- ja: WOTS+C (Winternitz One-Time Signature with Checksum/Counter)
- related: [E-SHRINCS, leanSPHINCS]
- auto_added: 2026-12-13
- auto_source_topic_id: 30740
- auto_source_url: https://ethereum-magicians.org/t/e-shrincs-ephemeral-key-post-quantum-accounts-for-ethereum/30740
- desc: |
  ハッシュチェーンを用いたワンタイム署名スキームの一種であり、チェックサムチェーンの代わりにカウンターを用いて固定和制約を満たすことで、署名サイズを圧縮する方式です。

## decentralized identity trilemma
- ja: 分散型アイデンティティのトリレンマ (Decentralized Identity Trilemma)
- related: [proof of personhood, sybil-resistance]
- auto_added: 2026-12-14
- auto_source_topic_id: 26420
- auto_source_url: https://ethresear.ch/t/proof-of-personhood-by-synchronization-scalable-decentralized-simple/26420
- desc: |
  自己主権性、プライバシー、シビル耐性の3つの要件を同時に完全に満たすことが困難であるという分散型アイデンティティにおける課題。既存のプロトコルの多くはこのうちのいずれかを犠牲にしている。

## pseudonym parties
- ja: 仮名パーティ (Pseudonym Parties)
- related: [proof of personhood, sybil resistance]
- auto_added: 2026-12-14
- auto_source_topic_id: 26420
- auto_source_url: https://ethresear.ch/t/proof-of-personhood-by-synchronization-scalable-decentralized-simple/26420
- desc: |
  世界中の参加者が正確に同時に（ビデオ通話などを通じて）集まり、物理的に2つの場所に同時に存在できないという制約を利用して各参加者に1つのアイデンティティを付与するシビル耐性手法。

## cutoff block
- ja: カットオフブロック (Cutoff Block)
- related: [smart contract, block height]
- auto_added: 2026-12-14
- auto_source_topic_id: 26420
- auto_source_url: https://ethresear.ch/t/proof-of-personhood-by-synchronization-scalable-decentralized-simple/26420
- desc: |
  スマートコントラクトにおいて、トランザクションや提出物の受け付けを締め切る境界となるブロック。これ以降の提出は無効または対象外となる。

## seed set
- ja: シードセット (Seed Set)
- related: [verified humans]
- auto_added: 2026-12-14
- auto_source_topic_id: 26420
- auto_source_url: https://ethresear.ch/t/proof-of-personhood-by-synchronization-scalable-decentralized-simple/26420
- desc: |
  新しいプロトコルや分散型システムをブートストラップするために最初から信頼されている、あるいは検証済みとされる初期のエンティティやデータの集合。検証の起点として利用される。

## Proof of Human Work
- ja: 人間労働証明 (Proof of Human Work)
- related: [proof-of-work, proof-of-personhood]
- auto_added: 2026-12-15
- auto_source_topic_id: 26440
- auto_source_url: https://ethresear.ch/t/nova-a-proof-of-human-work-protocol/26440
- desc: |
  プルーフ・オブ・ワークの計算の代わりに、人間の作業や労働をコンセンサスや検証のコストとして利用するL1プロトコルの概念。

## white box verifier
- ja: ホワイトボックス検証者 (white box verifier)
- auto_added: 2026-12-15
- auto_source_topic_id: 26440
- auto_source_url: https://ethresear.ch/t/nova-a-proof-of-human-work-protocol/26440
- desc: |
  プロトコル内において、生成者に対して人間労働以上のコストを課すことができる検証システム。

## SHA-NI
- ja: SHA-NI (SHA-2 Native Instructions)
- related: [SLH-DSA]
- auto_added: 2026-12-16
- auto_source_topic_id: 26443
- auto_source_url: https://ethresear.ch/t/what-should-native-slh-dsa-verification-cost-timings-on-three-cpus-and-hash-counts-for-all-twelve-fips-205-parameter-sets/26443
- desc: |
  IntelなどのCPUに搭載されているSHA-2ハッシュ計算をハードウェアアクセラレーションするための命令拡張です。

## Zero-DKG
- ja: 分散鍵生成なし（Zero-DKG）
- aliases: [zero distributed key generation]
- related: [distributed validator technology]
- auto_added: 2026-12-18
- auto_source_topic_id: 26464
- auto_source_url: https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464
- desc: |
  分散鍵生成（DKG）や信頼できるディーラーを必要とせず、各署名者が独立して鍵を管理・生成する方式。

## QuorumFoldAir
- ja: QuorumFoldAir
- related: [stark, arithmetic circuit]
- auto_added: 2026-12-18
- auto_source_topic_id: 26464
- auto_source_url: https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464
- desc: |
  複数の署名グループの承認やMerkleパス、ウェイトを検証し、グループごとの集約結果を出力するSTARKのAIR（Algebraic Intermediate Representation）回路。

## Ethereum-only focused wallet
- ja: イーサリアム特化型ウォレット
- related: [embedded wallets, smart wallet]
- auto_added: 2026-12-19
- auto_source_topic_id: 26477
- auto_source_url: https://ethresear.ch/t/advice-for-a-new-ethereum-focused-wallet/26477
- desc: |
  複数のブロックチェーンではなく、イーサリアムエコシステムに特化して高度なサポートや機能を提供する暗号資産ウォレットの設計思想やアプローチ。

## leanFAEST
- ja: leanFAEST
- related: [FAEST, leanVM]
- auto_added: 2026-12-19
- auto_source_topic_id: 26475
- auto_source_url: https://ethresear.ch/t/leanfaest-faest-post-quantum-signature-in-leanvm/26475
- desc: |
  leanVM上でFAEST署名を検証するためのプロトタイプ実装。AESおよびKeccakベースの耐量子署名スキームをzkVM内で検証可能にすることを目的としている。

## VOLE-in-the-Head
- ja: VOLE-in-the-Head (VOLEitH)
- aliases: [VOLEitH]
- related: [FAEST]
- auto_added: 2026-12-19
- auto_source_topic_id: 26475
- auto_source_url: https://ethresear.ch/t/leanfaest-faest-post-quantum-signature-in-leanvm/26475
- desc: |
  コミットされたシードからVOLE相関を導出し、非対話型かつ公開検証可能なゼロ知識証明を構成する手法。FAESTなどの耐量子署名スキームで用いられる。

## Even-Mansour
- ja: Even-Mansour (EM)
- aliases: [EM]
- related: [FAEST]
- auto_added: 2026-12-19
- auto_source_topic_id: 26475
- auto_source_url: https://ethresear.ch/t/leanfaest-faest-post-quantum-signature-in-leanvm/26475
- desc: |
  ブロック暗号を公開パーテーションとして利用し、秘密鍵を入力とする暗号学的構成法。鍵スケジュールの証明を簡略化するためFAESTのバリアントなどで採用されている。

## capability fragment
- ja: ケーパビリティフラグメント (Capability Fragment)
- aliases: [fragment]
- related: [slh-dsa, xmss, wots+]
- auto_added: 2026-12-20
- auto_source_topic_id: 26471
- auto_source_url: https://ethresear.ch/t/slh-dsa-capability-fragments-delegated-spending-classes-inside-standard-fips-205-signatures/26471
- desc: |
  単一のSLH-DSA公開鍵の下で、親ツリーから部分的なXMSSサブツリーを委任されることで独立した署名権限を持つセッションキーやデバイス向けの概念。追加のオンチェーン登録を必要とせず、プレフィックスのグラインディングによって検証器の変更なしで代理署名を実現する。

## deployment event
- ja: デプロイイベント
- related: [factory, smart account]
- auto_added: 2026-12-20
- auto_source_topic_id: 26469
- auto_source_url: https://ethresear.ch/t/i-restored-the-right-key-where-is-my-smart-account/26469
- desc: |
  コントラクトやスマートアカウントがブロックチェーン上に新しくデプロイされた際に発行されるイベント。アドレスと作成者や鍵の結びつきを示すために重要となる。

## address-bound checksum
- ja: アドレス紐付けチェックサム
- related: [ERC-55]
- auto_added: 2026-12-21
- auto_source_topic_id: 30842
- auto_source_url: https://ethereum-magicians.org/t/address-bound-checksums-for-ethereum-names/30842
- desc: |
  人間可読な名前や識別子を解決先のEthereumアドレスに紐付けて検証するためのチェックサム機構。入力ミスやアドレスの意図しない変更を検知するために使用される。

## service code
- ja: サービスコード
- related: [address-bound checksum]
- auto_added: 2026-12-21
- auto_source_topic_id: 30842
- auto_source_url: https://ethereum-magicians.org/t/address-bound-checksums-for-ethereum-names/30842
- desc: |
  ENSやXNSなどの特定のネーミングシステムや解決コンテキストを識別するための短い識別子。チェックサムの一部として含まれ、ウォレットが正しい解決仕様を選択できるようにする。

## human-readable identifier
- ja: 人間可読識別子
- related: [address-bound checksum]
- auto_added: 2026-12-21
- auto_source_topic_id: 30842
- auto_source_url: https://ethereum-magicians.org/t/address-bound-checksums-for-ethereum-names/30842
- desc: |
  生のアドレスの代わりに人間が認識・記憶しやすいように設計された、.ethドメインなどの名前やハンドル。タイポミスによる誤送金リスクがあるため追加の保護機構が検討される。

## Nova IVC
- ja: Nova IVC (Nova Incremental Verifiable Computation)
- aliases: [Nova, Incremental Verifiable Computation]
- related: [IVC, Relaxed-R1CS, Decider]
- auto_added: 2026-12-22
- auto_source_topic_id: 26499
- auto_source_url: https://ethresear.ch/t/native-secp256k1-r1cs-plonk-circuits-451-r1cs-fixed-base-3-888-r1cs-ecdsa-and-o-1-decider-64-sig-nova-ivc-in-gnark-lean-4/26499
- desc: |
  非交互式畳み込み型検証計算（IVC）スキームの一つで、再帰的なゼロ知識証明のコストを大幅に削減するために使用される。暗号資産のレイヤー2やゼロ知識証明の効率化文脈で繰り返し登場する。

## Relaxed-R1CS
- ja: Relaxed-R1CS
- related: [R1CS, Nova IVC, IVC]
- auto_added: 2026-12-22
- auto_source_topic_id: 26499
- auto_source_url: https://ethresear.ch/t/native-secp256k1-r1cs-plonk-circuits-451-r1cs-fixed-base-3-888-r1cs-ecdsa-and-o-1-decider-64-sig-nova-ivc-in-gnark-lean-4/26499
- desc: |
  通常のR1CS表現を拡張し、ゼロ知識証明のインクリメンタルな畳み込み（folding）を効率的に行うためにエラー項を導入した制約系システム。NovaなどのIVCスキームの内部で中心的な役割を果たす。

## Decider
- ja: デサイダ（Decider）
- related: [Nova IVC, IVC, Groth16]
- auto_added: 2026-12-22
- auto_source_topic_id: 26499
- auto_source_url: https://ethresear.ch/t/native-secp256k1-r1cs-plonk-circuits-451-r1cs-fixed-base-3-888-r1cs-ecdsa-and-o-1-decider-64-sig-nova-ivc-in-gnark-lean-4/26499
- desc: |
  インクリメンタルな畳み込み計算（IVC）の最終段階において、蓄積されたすべての証明や状態の正当性を一括して検証し、最終的なスナック（SNARK）証明を生成するコンポーネント。O(1)の検証コストを実現する際によく用いられる。

## gnark
- ja: gnark
- related: [R1CS, Plonk, ZK-SNARK]
- auto_added: 2026-12-22
- auto_source_topic_id: 26499
- auto_source_url: https://ethresear.ch/t/native-secp256k1-r1cs-plonk-circuits-451-r1cs-fixed-base-3-888-r1cs-ecdsa-and-o-1-decider-64-sig-nova-ivc-in-gnark-lean-4/26499
- desc: |
  Consensys社が開発する、Go言語製の高速でオープンソースなZK-SNARKフレームワーク。R1CSやPlonkなどの回路構築から証明生成・検証までを網羅的にサポートする。

## private account abstraction
- ja: プライベートアカウント抽象化
- aliases: [private AA]
- related: [account abstraction, smart wallet]
- auto_added: 2026-12-23
- auto_source_topic_id: 26517
- auto_source_url: https://ethresear.ch/t/private-account-abstraction/26517
- desc: |
  アカウントを制御するポリシーをアカウント本体から切り離し、公開リンクを持たせない形で別の場所に置くことで、プライバシーを保護しつつアカウント抽象化の機能を実現する仕組み。

## policy store contract
- ja: ポリシーストアコントラクト
- related: [private account abstraction]
- auto_added: 2026-12-23
- auto_source_topic_id: 26517
- auto_source_url: https://ethresear.ch/t/private-account-abstraction/26517
- desc: |
  アカウントのセキュリティポリシーや制御ロジックを保持するためのストレージを提供するスマートコントラクト。

## PQ-Orbit
- ja: PQ-Orbit
- related: [PQ-Gasper, EIP-8558]
- auto_added: 2026-12-24
- auto_source_topic_id: 26527
- auto_source_url: https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527
- desc: |
  ポスト量子暗号の導入にあたり、署名の肥大化に対応するためエポックあたりの投票バリデータ数を制限し、通常のスロットサイズを軽量に保つコンセンサス設計。イザール（Izar）での採用が予定されている。

## PQ-Gasper
- ja: PQ-Gasper
- related: [PQ-Orbit, EIP-8530]
- auto_added: 2026-12-24
- auto_source_topic_id: 26527
- auto_source_url: https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527
- desc: |
  ポスト量子暗号署名に対応したGasperコンセンサスプロトコルの設計案。各バリデータからの投票を集約して処理する仕組みを持つが、ノードが受信すべきデータ量が増加する特徴がある。

## receive floor
- ja: 受信フロア
- auto_added: 2026-12-24
- auto_source_topic_id: 26527
- auto_source_url: https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527
- desc: |
  ノードが参加するトピックにおいて、重複やアナウンスを除いても最低限受信しなければならないメッセージの総データ量。実際のネットワークトラフィックはこの値よりも数倍大きくなる。

## Gossipsub-Plus
- ja: Gossipsub-Plus
- related: [SEACAST]
- auto_added: 2026-12-24
- auto_source_topic_id: 26527
- auto_source_url: https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527
- desc: |
  従来のGossipsubプロトコルを改良し、メッセージのリクエストやアナウンスの挙動を変更することで大容量メッセージの伝送を補助する暫定的な対抗策。大容量ペイロードの転送において速度の限界がある。

## SETSELFDELEGATE
- ja: SETSELFDELEGATEオペコード
- related: [frame transactions]
- auto_added: 2026-12-25
- auto_source_topic_id: 26534
- auto_source_url: https://ethresear.ch/t/borrowing-code-for-one-transaction/26534
- desc: |
  トランザクションのフレーム内でアカウントの委任ポインタを動的に変更し、一時的なコードの借用や切り替えを可能にするEVM命令。

## pre-distribution
- ja: プレディストリビューション (事前配信)
- related: [compact block, en-shrinement]
- auto_added: 2026-12-25
- auto_source_topic_id: 26525
- auto_source_url: https://ethresear.ch/t/rebuilding-ethereum-blocks-and-payloads-from-data-the-network-already-holds/26525
- desc: |
  ブロックやペイロードをそのまま送信する代わりに、事前にネットワーク上に伝搬しているトランザクションやBlobなどのデータを指し示す「レシピ（参照のリスト）」を送信し、受信側がローカルプールから未達分を補完してオブジェクトを再構築する最適化手法。

## Block-in-Blobs
- ja: ブロック・イン・ドロップス (Block-in-Blobs)
- aliases: [EIP-8142]
- related: [EIP-7928, EIP-8146]
- auto_added: 2026-12-25
- auto_source_topic_id: 26525
- auto_source_url: https://ethresear.ch/t/rebuilding-ethereum-blocks-and-payloads-from-data-the-network-already-holds/26525
- desc: |
  EIP-8142などで提案されている仕組みで、プレーンテキストのペイロードから派生したアクセスリストや順序付けられたトランザクションをBlob内に格納する構造。

## sparse blobpool
- ja: スパース・ブローブプール (Sparse blobpool)
- related: [data availability sampling]
- auto_added: 2026-12-25
- auto_source_topic_id: 26525
- auto_source_url: https://ethresear.ch/t/rebuilding-ethereum-blocks-and-payloads-from-data-the-network-already-holds/26525
- desc: |
  すべての完全なBlobを保持するのではなく、自らのカストディ範囲に応じたセルのみを部分的に保持する実行ノード向けのBlobプール設計。

## ML-DSA-65
- ja: ML-DSA-65
- related: [SLH-DSA-SHA2-128s, post-quantum]
- auto_added: 2026-12-26
- auto_source_topic_id: 26545
- auto_source_url: https://ethresear.ch/t/a-dos-with-no-attacker-two-inscription-mints-left-x-layer-128-mb-behind/26545
- desc: |
  NIST標準化された耐量子暗号（PQC）署名スキームであるML-DSAのパラメータセットの一つ。ロールアップにおけるアカウント抽象化や署名検証のプリコンパイルとして採用されることがある。

## SLH-DSA-SHA2-128s
- ja: SLH-DSA-SHA2-128s
- related: [ML-DSA-65, post-quantum]
- auto_added: 2026-12-26
- auto_source_topic_id: 26545
- auto_source_url: https://ethresear.ch/t/a-dos-with-no-attacker-two-inscription-mints-left-x-layer-128-mb-behind/26545
- desc: |
  ステートレス・ハッシュベース署名（以前のSPHINCS+）のパラメータセットの一つ。高い耐量子安全性を持つ一方で、署名サイズが非常に大きいという特徴がある。

## EIP-8141
- ja: EIP-8141
- related: [ERC-4337, EIP-7623]
- auto_added: 2026-12-26
- auto_source_topic_id: 26545
- auto_source_url: https://ethresear.ch/t/a-dos-with-no-attacker-two-inscription-mints-left-x-layer-128-mb-behind/26545
- desc: |
  プロトコルネイティブな署名検証やトランザクション処理の拡張を目的としたEthereumの改善提案。アカウント抽象化や新しい署名スキームの導入に関連する。

## EIP-7623
- ja: EIP-7623
- related: [EIP-4844, calldata-floor]
- auto_added: 2026-12-26
- auto_source_topic_id: 26545
- auto_source_url: https://ethresear.ch/t/a-dos-with-no-attacker-two-inscription-mints-left-x-layer-128-mb-behind/26545
- desc: |
  コールデータ（calldata）に対するコストのフロア（最低保証価格）を引き上げ、最悪のケースにおけるブロックごとのデータサイズを制限するためのEthereumの改善提案。

## spot-check proof
- ja: スポットチェック証明 (Spot-check proof)
- aliases: [spot-check proofs]
- related: [zero-knowledge proof, verifiable ai inference]
- auto_added: 2026-12-26
- auto_source_topic_id: 26523
- auto_source_url: https://ethresear.ch/t/spot-check-proofs-for-llm-inference-one-random-token-position-proven-whole-checked-on-chain/26523
- desc: |
  大規模言語モデル等の推論結果の全体ではなく、ランダムに選択された一部のトークン位置（ポジション）のみをゼロ知識証明等で検証する手法。全ステップを証明するコストを大幅に削減しつつ、不正を検知することを目的とする。

## verifiable ai inference
- ja: 検証可能AI推論 (Verifiable AI inference)
- related: [spot-check proof, zero-knowledge proof]
- auto_added: 2026-12-26
- auto_source_topic_id: 26523
- auto_source_url: https://ethresear.ch/t/spot-check-proofs-for-llm-inference-one-random-token-position-proven-whole-checked-on-chain/26523
- desc: |
  AIモデルの推論実行が正確に行われたこと、および指定されたモデルや重みが使用されたことを、暗号学的な証明やブロックチェーン上のコントラクトを用いて検証可能な形で保証する技術。

## payload-timeliness votes
- ja: ペイロード適時性投票
- related: [attestation, slot]
- auto_added: 2026-12-26
- auto_source_topic_id: 26514
- auto_source_url: https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514
- desc: |
  提案されたペイロードが指定された期限内に正しく到達したかどうかを検証・投票するためのコンセンサスメッセージ。スロット内の特定タイミングで処理される。

## protocol keystore
- ja: プロトコルキーストア
- related: [codeless EOA, keystore record]
- auto_added: 2026-12-26
- auto_source_topic_id: 26508
- auto_source_url: https://ethresear.ch/t/post-quantum-codeless-eoas-and-a-simple-clean-migration-path-for-existing-accounts/26508
- desc: |
  既存のイーサリアムアカウントが自身のプロトコルアドレスを変更することなく、ポスト量子暗号用の新しい公開鍵を安全に登録・保持するために用いるプロトコルレベルのストレージ機構。

## codeless EOA
- ja: コードレスEOA
- aliases: [post-quantum EOA]
- related: [protocol keystore, frame transaction]
- auto_added: 2026-12-26
- auto_source_topic_id: 26508
- auto_source_url: https://ethresear.ch/t/post-quantum-codeless-eoas-and-a-simple-clean-migration-path-for-existing-accounts/26508
- desc: |
  スマートコントラクトのコードを持たず、アドレス自体が直接ポスト量子公開鍵から導出されることで、追加のデプロイメントを必要とせずにポスト量子認証をネイティブにサポートする外部所有アカウント。

## virtual key
- ja: バーチャル鍵
- related: [threshold verifier, multisig]
- auto_added: 2026-12-26
- auto_source_topic_id: 26508
- auto_source_url: https://ethresear.ch/t/post-quantum-codeless-eoas-and-a-simple-clean-migration-path-for-existing-accounts/26508
- desc: |
  複数の個別鍵に対するマルチシグやソーシャルリカバリなどの複雑なポリシーをコミットし、単一の鍵として扱えるようにする抽象化された識別子。

## frame transaction
- ja: フレームトランザクション (frame transaction)
- related: [eip-8141, proof frame]
- auto_added: 2026-12-27
- auto_source_topic_id: 26501
- auto_source_url: https://ethresear.ch/t/what-does-a-post-quantum-transfer-cost-under-eip-8141-and-how-much-of-it-is-verification/26501
- desc: |
  EIP-8141などで提案されている新しいトランザクション形式であり、署名検証やペイロードの構造をモジュール化して処理できるように設計されています。

## proof frame
- ja: プルーフフレーム (proof frame)
- related: [frame transaction, verification charge]
- auto_added: 2026-12-27
- auto_source_topic_id: 26501
- auto_source_url: https://ethresear.ch/t/what-does-a-post-quantum-transfer-cost-under-eip-8141-and-how-much-of-it-is-verification/26501
- desc: |
  フレームトランザクション内において、暗号学的署名やゼロ知識証明などの検証ロジックを格納・実行するための専用のセクションです。

## verification charge
- ja: 検証チャージ (verification charge)
- related: [floor rate, frame transaction]
- auto_added: 2026-12-27
- auto_source_topic_id: 26501
- auto_source_url: https://ethresear.ch/t/what-does-a-post-quantum-transfer-cost-under-eip-8141-and-how-much-of-it-is-verification/26501
- desc: |
  トランザクション内で特定のネイティブ署名 verifier やプリコンパイルを実行する際にかかるガス料金のコスト設定です。

## floor rate
- ja: フロアレート (floor rate)
- aliases: [floor side]
- related: [verification charge, eip-8141]
- auto_added: 2026-12-27
- auto_source_topic_id: 26501
- auto_source_url: https://ethresear.ch/t/what-does-a-post-quantum-transfer-cost-under-eip-8141-and-how-much-of-it-is-verification/26501
- desc: |
  EIP-8141等のコスト計算において、データサイズ（バイト数）に基づいて課される下限側のガス料金レートです。

## default code
- ja: デフォルトコード
- related: [frame transaction, EOA]
- auto_added: 2026-12-27
- auto_source_topic_id: 26495
- auto_source_url: https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495
- desc: |
  EOAがフレームトランザクションを利用できるようプロトコルレベルで仮想的に付与されるコード。従来のECDSA検証やポスト量子鍵の検証を仲介する。

## VOUCH
- ja: バウチ (VOUCH)
- aliases: [vouch opcode]
- related: [ecRecover, ERC-1271]
- auto_added: 2026-12-27
- auto_source_topic_id: 26495
- auto_source_url: https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495
- desc: |
  移行済みのアカウントに対して従来の ecRecover がアドレスを正しく復元できるように、一時的なストレージへ署名情報を書き込んで証明する仕組み（またはオペコード）。

## proof-carrying smart contracts
- ja: 証明運搬型スマートコントラクト
- related: [proof-carrying code]
- auto_added: 2026-12-28
- auto_source_topic_id: 26566
- auto_source_url: https://ethresear.ch/t/smart-contracts-immutable-specifications-mutable-implementations/26566
- desc: |
  スマートコントラクトの実装を更新する際に、新しいコードが特定の仕様や不変条件を満たしていることを示す数学的証明の添付を義務付ける設計パターン。信頼を前提とした従来のプロキシアップグレードの代替として提案されている。

## header mmr
- ja: ヘッダーMMR (Header MMR)
- aliases: [header_mmr_root, header MMR root]
- related: [fraud proof, bridge]
- auto_added: 2026-12-28
- auto_source_topic_id: 26565
- auto_source_url: https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565
- desc: |
  複数のブロックヘッダーを効率的に検証するため、マークル・マウンテン・レンジ（MMR）構造を用いてチェーン全体の履歴を蓄積する仕組み。履歴の改ざんを防ぎつつ、過去の任意のブロックに対する軽量な証明を可能にする。

## history-rewrite proof
- ja: 履歴書き換え証明 (History-rewrite proof)
- related: [fraud proof, header mmr]
- auto_added: 2026-12-28
- auto_source_topic_id: 26565
- auto_source_url: https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565
- desc: |
  同じブロック高に対して異なるブロックハッシュを指し示す複数の有効なMMR証明を提示することで、不正な履歴の改ざんを検出しオンチェーンで無効化するための不正証明の一種。ブリッジの安全性担保において重要な役割を果たす。

## equivocation proof
- ja: 二重署名証明 (Equivocation proof)
- related: [fraud proof]
- auto_added: 2026-12-28
- auto_source_topic_id: 26565
- auto_source_url: https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565
- desc: |
  同一のコミットメントや委員会が異なる状態に対して複数の矛盾する署名を行った事実を証明し、不正なバリデーターやプロポーザーを検挙・ペナルティ課すために使用される暗号学的証拠。

## checkpoint committee
- ja: チェックポイント委員会 (Checkpoint committee)
- related: [bridge]
- auto_added: 2026-12-28
- auto_source_topic_id: 26565
- auto_source_url: https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565
- desc: |
  頻繁なブロック生成やローテーションを行うコンセンサス層から切り離され、一定期間ごとの状態やチェックポイントに対してのみ署名を行うために選出された専用のバリデーターグループ。L2ブリッジなどのガス効率とセキュリティのバランスを取るために導入される。

## association set
- ja: アソシエーションセット
- related: [Privacy Pools, zero-knowledge proof]
- auto_added: 2026-12-28
- auto_source_topic_id: 26558
- auto_source_url: https://ethresear.ch/t/native-post-quantum-stealth-accounts-on-eip-8141-frame-transactions-with-groth16-privacy-pools-proofs-of-innocence/26558
- desc: |
  プライバシー・プールの文脈において、資金の正当性やコンプライアンス（既知のハッキング等に由来しないこと）をゼロ知識証明で示すために承認されたデポジットの集合。

## EIP-8483
- ja: EIP-8483（ポスト量子署名向けバリデータ登録・移行メカニズム）
- related: [validator, consensus layer]
- auto_added: 2026-12-28
- auto_source_topic_id: 26494
- auto_source_url: https://ethresear.ch/t/cutting-in-line-how-much-does-eip-8483s-registration-fee-buy/26494
- desc: |
  Ethereumのポスト量子署名移行を見据え、バリデータが新しい公開鍵を安全に登録するためのFIFOキューおよび専用コントラクトを定義する提案。

## consolidation spam
- ja: コンソリデーションスパム
- related: [FIFO queue, MEV]
- auto_added: 2026-12-28
- auto_source_topic_id: 26494
- auto_source_url: https://ethresear.ch/t/cutting-in-line-how-much-does-eip-8483s-registration-fee-buy/26494
- desc: |
  バリデータ統合（consolidation）のリクエスト機能の仕様や検証コストの低さを悪用し、大量のダミーデータや同一レコードをキューに送り込んで遅延を発生させる攻撃手法。

## pre-registration window
- ja: 事前登録期間
- related: [activation, consensus layer]
- auto_added: 2026-12-28
- auto_source_topic_id: 26494
- auto_source_url: https://ethresear.ch/t/cutting-in-line-how-much-does-eip-8483s-registration-fee-buy/26494
- desc: |
  コントラクトのデプロイからコンセンサス層でのキュー処理（アクティベーション）が開始されるまでの期間。この間に攻撃者がスパムの準備を行うことができる。

## exposure window
- ja: エクスポージャーウィンドウ（露出期間）
- related: [deadline, validator]
- auto_added: 2026-12-28
- auto_source_topic_id: 26494
- auto_source_url: https://ethresear.ch/t/cutting-in-line-how-much-does-eip-8483s-registration-fee-buy/26494
- desc: |
  攻撃者が予算を費やして発生させうる最大の遅延期間。バリデータはこの期間よりも前に登録を済ませておく必要がある。

## EIP-8563
- ja: EIP-8563 (Keccak-f[1600] プリコンパイル/価格設定)
- related: [SLH-DSA, Keccak-256]
- auto_added: 2026-12-28
- auto_source_topic_id: 26490
- auto_source_url: https://ethresear.ch/t/same-address-post-quantum-migration-on-hegota-eip-7851-eip-8151-eip-8565-eip-8141-and-eip-8563/26490
- desc: |
  Keccak-f[1600] 順列関数に対する EVM のガス価格設定やプリコンパイルの調整を行う提案。SLH-DSA などのポスト量子署名検証で大量に使用されるハッシュ計算のコストを最適化し、ZK-EVM やクライアントの実装における安全性を維持する。

## Batch-PLUME
- ja: Batch-PLUME
- related: [Poseidon2, GLV, RLC]
- auto_added: 2026-12-29
- auto_source_topic_id: 26568
- auto_source_url: https://ethresear.ch/t/cve-hardened-101k-r1cs-secp256k1-ecdsa-and-poseidon2-glv-rlc-batch-plume-k-8-in-2-21-plonk-fft-on-bn254-in-gnark-lean-4/26568
- desc: |
  複数のナリファイアチェックを効率的に集約するためのプロトコルであり、Poseidon2とGLV-RLCを用いて単一の曲線スカラー乗算検証に圧縮する仕組み。

## Fake-GLV
- ja: Fake-GLV
- aliases: [4D Fake-GLV]
- related: [secp256k1, R1CS, PLONK]
- auto_added: 2026-12-29
- auto_source_topic_id: 26568
- auto_source_url: https://ethresear.ch/t/cve-hardened-101k-r1cs-secp256k1-ecdsa-and-poseidon2-glv-rlc-batch-plume-k-8-in-2-21-plonk-fft-on-bn254-in-gnark-lean-4/26568
- desc: |
  secp256k1などの曲線において、4D分解や特異なスカラー分解を適用してZKサーキット内でのスカラー乗算の制約数を削減する最適化手法。

## Hash-to-Curve
- ja: ハッシュ・トゥ・カーブ (Hash-to-Curve)
- aliases: [H2C]
- related: [secp256k1, BN254, BLS12-381]
- auto_added: 2026-12-29
- auto_source_topic_id: 26568
- auto_source_url: https://ethresear.ch/t/cve-hardened-101k-r1cs-secp256k1-ecdsa-and-poseidon2-glv-rlc-batch-plume-k-8-in-2-21-plonk-fft-on-bn254-in-gnark-lean-4/26568
- desc: |
  任意のバイト列やメッセージを暗号学的ペアリング等で使用する楕円曲線上の有効な点に安全にマッピングするための標準化された変換プロセス。

## autonomous agent mandate
- ja: 自律エージェントのマンデート（資金使用権限委任）
- aliases: [mandate]
- related: [account abstraction, session keys, erc-7710]
- auto_added: 2026-12-30
- auto_source_topic_id: 26575
- auto_source_url: https://ethresear.ch/t/policy-bound-mandates-for-autonomous-agents-commitment-backed-spend-caps-payee-bound-allowlists-and-epoch-kill-switches/26575
- desc: |
  自律型AIエージェントに与える、日次やエポックごとの上限キャップ、許可された受取人リスト、および即時無効化機能（キースイッチ）を伴うコミットメントベースの支出方針。

## spend accumulator
- ja: 支出アキュムレータ
- related: [spend caps, policy commitment]
- auto_added: 2026-12-30
- auto_source_topic_id: 26575
- auto_source_url: https://ethresear.ch/t/policy-bound-mandates-for-autonomous-agents-commitment-backed-spend-caps-payee-bound-allowlists-and-epoch-kill-switches/26575
- desc: |
  エージェントの現在のエポックや日次での累積支出額を追跡・検証するために、スマートコントラクト外で状態を管理しつつコミットメントで保護する仕組み。

## policy commitment
- ja: ポリシー・コミットメント
- related: [spend accumulator, mandate]
- auto_added: 2026-12-30
- auto_source_topic_id: 26575
- auto_source_url: https://ethresear.ch/t/policy-bound-mandates-for-autonomous-agents-commitment-backed-spend-caps-payee-bound-allowlists-and-epoch-kill-switches/26575
- desc: |
  エージェントに課される支出上限や許可された宛先などのルール群を、ハッシュ値としてコントラクトに記録・検証するための仕組み。

## epoch kill-switch
- ja: エポック・キースイッチ
- aliases: [kill-switch]
- related: [revocation, guard contract]
- auto_added: 2026-12-30
- auto_source_topic_id: 26575
- auto_source_url: https://ethresear.ch/t/policy-bound-mandates-for-autonomous-agents-commitment-backed-spend-caps-payee-bound-allowlists-and-epoch-kill-switches/26575
- desc: |
  オーナーやガーディアンがインシデント発生時に即座に有効なエポックを更新し、それ以前に署名されたエージェントの未処理トランザクションや認可をすべて無効化する仕組み。

## Two-Axis Orthogonal Fenced HA
- ja: 二軸直交フェンス型高可用性アーキテクチャ
- aliases: [Two-Axis Orthogonal Fenced High Availability]
- related: [leanXMSS, Casper FFG, DVT]
- auto_added: 2026-12-30
- auto_source_topic_id: 26574
- auto_source_url: https://ethresear.ch/t/two-axis-orthogonal-fenced-high-availability-for-stateful-leanxmss-validators-with-tla-tlc-proof/26574
- desc: |
  ステートフルなポスト量子バリデータ（leanXMSS等）向けの高可用性（HA）構成。暗号学的リーフ分割と時間的コンセンサスフェンスを組み合わせることで、スプリットブレイン時におけるスラッシングリスクを排除する。

## Disjoint Leaf Partitions
- ja: 素なリーフ分割
- aliases: [leaf partitions]
- related: [leanXMSS, WOTS+]
- auto_added: 2026-12-30
- auto_source_topic_id: 26574
- auto_source_url: https://ethresear.ch/t/two-axis-orthogonal-fenced-high-availability-for-stateful-leanxmss-validators-with-tla-tlc-proof/26574
- desc: |
  プライマリとスタンバイのハードウェア署名の間で、署名用ツリーのリーフ空間を完全に分離（L_A ∩ L_B = ∅）する仕組み。WOTS+などのステートフル署名における状態競合や再利用を防ぐ。

## Source-Floor Epoch Fencing
- ja: ソースフロア・エポックフェンシング
- aliases: [source-floor epoch fencing]
- related: [Casper FFG, Two-Axis Orthogonal Fenced HA]
- auto_added: 2026-12-30
- auto_source_topic_id: 26574
- auto_source_url: https://ethresear.ch/t/two-axis-orthogonal-fenced-high-availability-for-stateful-leanxmss-validators-with-tla-tlc-proof/26574
- desc: |
  スタンバイ側がアクティブ化する際に、ソースエポックおよびターゲットエポックの下限（フロア）を厳格に課す時間的制約。カスパーFFGのサラウンド投票などのスラッシングを引き起こす二重投票を防止する。

## One-Way Activation Mutex
- ja: 一方向アクティベーション・ミューテックス
- aliases: [One-Way Activation Mutex]
- related: [Two-Axis Orthogonal Fenced HA]
- auto_added: 2026-12-30
- auto_source_topic_id: 26574
- auto_source_url: https://ethresear.ch/t/two-axis-orthogonal-fenced-high-availability-for-stateful-leanxmss-validators-with-tla-tlc-proof/26574
- desc: |
  スタンバイからアクティブフェイルオーバーへの状態遷移を不可逆とする仕組み。一度アクティブ化した後は、再送された古いリース更新要求をすべて拒否し、セキュリティ境界を固定する。

## pairing precompile
- ja: ペアリングプリコンパイル
- related: [BN254, BLS12-381, precompile]
- auto_added: 2027-01-01
- auto_source_topic_id: 26586
- auto_source_url: https://ethresear.ch/t/how-much-of-l1-reaches-the-pairing-precompiles-a-one-week-sample/26586
- desc: |
  Ethereumなどのブロックチェーンにおいて、ペアリング演算（BN254やBLS12-381など）を効率的に実行するために用意された事前コンパイル済みコントラクト。

## KZG point evaluation
- ja: KZGポイント評価
- aliases: [KZG point evaluation precompile]
- related: [kzg, precompile]
- auto_added: 2027-01-01
- auto_source_topic_id: 26586
- auto_source_url: https://ethresear.ch/t/how-much-of-l1-reaches-the-pairing-precompiles-a-one-week-sample/26586
- desc: |
  KZG多項式コミットメントスキームを用いて、指定された点における多項式の評価値が正しいことを検証する仕組み。イーサリアムのデータ可用性（DA）層などで利用される。

## go-ethereum
- ja: Go Ethereum (Geth)
- aliases: [geth]
- related: [execution client]
- auto_added: 2027-01-01
- auto_source_topic_id: 26585
- auto_source_url: https://ethresear.ch/t/a-build-receipt-for-go-ethereum-v1-17-12/26585
- desc: |
  Ethereumプロトコルの公式なGo言語実装であり、最も広く使用されている実行層クライアントの一つ。

## Ethotype
- ja: Ethotype
- related: [proof-carrying code, formal verification]
- auto_added: 2027-01-02
- auto_source_topic_id: 26578
- auto_source_url: https://ethresear.ch/t/the-3-party-problem/26578
- desc: |
  Leanを検証言語として用いた、Ethereumエコシステム向けの証明付きコードのオープンプロトコル。ルール、環境、証明をIPFS上で管理し誰でも検証可能にする。
