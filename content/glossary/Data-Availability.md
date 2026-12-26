---
title: Data Availability
aliases:
  - データアベイラビリティ
  - DA
  - Data Availability Sampling
  - DAS
tags:
  - glossary
date: '2026-12-26'
---

**データアベイラビリティ**

ブロック内データが全ノードに対して取得可能であることを担保する性質。
Danksharding/EIP-4844 では blob として実装され、DAS で全ダウンロードなしに
可用性を検証できるよう設計されている。

## 関連用語

- [[glossary/Rollup|Rollup]]
- [[glossary/Danksharding|Danksharding]]
- [[glossary/Blob|Blob]]

## この用語を使っている記事

- [[posts/ethresear-2026-12-25-a-dos-with-no-attacker-two-inscription-mints-left-x-layer-128-mb-behind-26545|攻撃者のいないDoS：2つのインスクリプションミントにより、X Layerが128MB遅延した事例]]（2026-12-25）
- [[posts/ethresear-2026-12-23-rebuilding-ethereum-blocks-and-payloads-from-data-the-network-already-holds-26525|ネットワークがすでに保持しているデータからの Ethereum ブロックおよびペイロードの再構築]]（2026-12-23）
- [[posts/ethresear-2026-12-06-protocol-one-interop-without-added-trust-assumptions-26352|Protocol One: 追加の信頼仮定なしの相互運用性]]（2026-12-06）
- [[posts/ethresear-2026-12-04-post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment-26337|Glamsterdam後のポスト量子ステルス決済：測定されたERC-8441のコストと1スロットのレジストリコミットメント]]（2026-12-04）
- [[posts/ethresear-2026-11-11-elastic-ethereum-26236|弾力的なイーサリアム]]（2026-11-11）
- [[posts/magicians-2026-11-04-stealth-abbe-over-bls12-381-zero-metadata-broadcast-of-private-contracts-encrypted-state-via-eip-4844-blobs-30282|BLS12-381上のステルスABBE：EIP-4844ブロブを介したプライベートコントラクトと暗号化されたステートのゼロメタデータブロードキャスト]]（2026-11-04）
- [[posts/magicians-2026-11-01-eip-8479-post-quantum-peerdas-and-variable-size-blobs-30167|EIP-8479: 量子耐性PeerDASと可変サイズブロブ]]（2026-11-01）
- [[posts/ethresear-2026-10-28-ephemeral-rollup-the-new-l1-5-of-ethereum-26187|エフェメラルロールアップ：イーサリアムの新たな「L1.5」]]（2026-10-28）
- [[posts/ethresear-2026-10-14-rapidblocks-with-split-proofs-execution-proofs-that-outlive-their-state-26157|分割証明によるRapidblocks: ステートよりも長く存続する実行証明]]（2026-10-14）
- [[posts/ethresear-2026-09-17-eip-8411-what-segmented-payload-diffusion-is-made-of-26025|EIP-8411: セグメント化されたペイロード拡散の構成要素]]（2026-09-17）
- [[posts/ethresear-2026-09-13-lean4-ssz-library-formally-verified-and-easy-to-use-25988|Lean4 SSZライブラリ: 形式検証済みで使いやすい]]（2026-09-13）
- [[posts/magicians-2026-08-27-recomputable-verification-receipts-rvr-29521|再計算可能な検証レシート (RVR)]]（2026-08-27）
- [[posts/ethresear-2026-08-18-formally-verified-security-for-pq-das-leanda-25746|PQ-DAS / leanDA の形式検証されたセキュリティ]]（2026-08-18）
- [[posts/ethresear-2026-08-07-atomic-zk-proof-gated-settlement-for-x402-agent-payments-a-measured-reference-design-25660|x402エージェント支払い向け[[glossary/Zero-Knowledge-Proof|ゼロ知識証明]]ゲート付きアトミック決済：測定されたリファレンスデザイン]]（2026-08-07）
- [[posts/ethresear-2026-08-06-pq-das-from-leanvm-design-and-benchmark-25642|LeanVMによるPQ-DAS：設計とベンチマーク]]（2026-08-06）
- [[posts/magicians-2026-08-06-eip-8371-rowdas-distributed-blobspace-reconstruction-29320|EIP-8371: RowDAS - 分散型ブロブ空間再構築]]（2026-08-06）
- [[posts/ethresear-2026-07-28-can-a-cex-microstructure-signal-survive-ethereum-execution-latency-and-mev-25562|CEXのミクロ構造シグナルはイーサリアムの実行遅延とMEVを乗り越えられるか？]]（2026-07-28）
- [[posts/magicians-2026-07-26-erc-8337-agent-memory-state-29098|ERC-8337: エージェントメモリ状態]]（2026-07-26）
- [[posts/ethresear-2026-07-22-positive-sum-microstructure-design-is-the-last-bottleneck-25505|ポジティブサムのマイクロストラクチャ設計が最後のボトルネック]]（2026-07-22）
- [[posts/ethresear-2026-07-20-sovereign-space-when-values-need-architecture-25485|主権的空間：価値がアーキテクチャを必要とするとき]]（2026-07-20）
- [[posts/ethresear-2026-07-06-lean-execution-a-holistic-approach-to-secure-efficient-adaptive-and-resourceful-execution-throughput-to-scale-the-world-computer-25374|リーン実行：世界のコンピュータをスケールさせるための、安全で、効率的で、適応性があり、リソース効率の高い実行スループットへの包括的アプローチ]]（2026-07-06）
- [[posts/ethresear-2026-07-01-is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study-25338|スロット0のリオーグコストは修正可能か？ePBSアテステーションデッドライン調査]]（2026-07-01）
- [[posts/ethresear-2026-06-21-a-native-zkevm-scales-bandwidth-not-just-execution-25254|ネイティブzkEVMは実行だけでなく帯域幅もスケールする]]（2026-06-21）
- [[posts/ethresear-2026-06-10-beyond-agi-control-sovereign-collective-intelligence-as-complementary-infrastructure-25142|AGI制御の先へ：補完的インフラとしての主権的集合知]]（2026-06-10）
- [[posts/2026-05-12-why-homogenizing-the-execution-of-the-world-computer-beats-scaling-through-fragmentation-24860|ワールドコンピューターの実行を均質化することが、断片化によるスケーリングを凌駕する理由]]（2026-05-12）
- [[posts/2026-05-10-toward-a-portable-verification-boundary-for-ethereum-24847|Ethereumにおけるポータブルな検証境界に向けて]]（2026-05-10）
- [[posts/2026-05-03-tee-as-verifier-for-bitvm-style-bridges-collapsing-the-canonical-label-distribution-problem-24783|BitVMスタイルのブリッジにおける検証者としてのTEE：カノニカルラベル配布問題の解消]]（2026-05-03）
- [[posts/2026-04-27-break-this-a-minimal-system-independent-verification-primitive-24745|これを破ってみてください: 最小限のシステム非依存検証プリミティブ]]（2026-04-27）

## 元の表記（英語）

- DA
- Data Availability Sampling
- DAS
