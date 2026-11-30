---
title: 'ERC-8524: 暗号証明のアタッチメント'
original_title: 'ERC-8524: Cryptographic Proof Attachment'
source: magicians
source_name: Ethereum Magicians
source_url: 'https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541'
author: nidhal-ferjani
date: '2026-11-28'
category: ERCs
tags:
  - ercs
  - cryptography
  - zk
  - smart-contracts
  - protocol-design
  - research
  - standards
  - data-availability
  - applications
  - proof-attachment
  - onchain-interface
topic_id: '30541'
translated_at: '2026-11-30'
translator: gemini-2.5-flash
---

> [!note] 原文
> [ERC-8524: Cryptographic Proof Attachment](https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541) — nidhal-ferjani (2026-11-28)

皆さん、こんにちは。

私は**ERC-XXXX（暗号証明アタッチメント標準）**を提案します。これは、任意の `bytes32` アセットに暗号証明アーティファクトをアタッチし、それらを境界付き依存性[[glossary/DAG|DAG（有向非巡回グラフ）]]に構成するための、最小限のベンダーニュートラルなオンチェーンインターフェース（`IERCXXXX`）です。

### 動機

アテステーション標準（EAS、Verax、Sign Protocol）は「誰が誰について何を言ったか」をモデル化しますが、クロスチェーンメッセージング/ストレージ証明標準（[[glossary/ERC|ERC]]-7888など）はリモートのステートスロット検証に焦点を当てています。どちらも、以下のための共有ローカル[[glossary/ABI|ABI]]を定義していません。

-   固定形状のオフチェーン証明コミットメント（`proofHash`）を任意のドメイン分離された`assetId`にバインドすること
-   境界付きの証明間依存関係（`MAX_DEPENDENCIES = 16`、厳密なオンチェーン存在チェックと直接自己参照チェック付き）を表現すること
-   汎用ウォレット、[[glossary/Indexer|インデクサー]]、エクスプローラーがスキーマごとのロジックなしで利用できる、最小限の予約済み検証/紛争フラグビットフィールド（`FLAG_FLAGGED`、`FLAG_VERIFIED`）を公開すること
-   コンパクトなポインタ（IPFS/Arweave/アテステーションUID）またはインライン証明ペイロード（不変な実装ごとの`MAX_METADATA_LEN()`までの[[glossary/Merkle-Patricia-Trie|MPT]] / [[glossary/Zero-Knowledge-Proof|ZK証明]]）のいずれかを受け入れ、フルペイロードの[[glossary/SLOAD|SSTORE]]を強制しないこと

### 主要な設計選択

-   **最小限の7関数インターフェース（`IERCXXXX`、[[glossary/ERC-165-discoverable|ERC-165]] ID `0x7118c651`、CC0-1.0）：** `attachProof`、`setProofFlags`、`getProof`、`getAssetProofs`、`proofExists`、`getProofCount`、`MAX_METADATA_LEN`。
-   **B-ハイブリッド[[glossary/metadata|メタデータ]]レイアウト：** `attachProof` は完全な`metadata` [[glossary/calldata|コールデータ]]（不変な`MAX_METADATA_LEN()`により`[256, 65535]`に制限）を受け入れ、`ProofAttached`で完全なバイトを発行しますが、`getProof`は`metadataHash`、ワードアラインされた`metadataHead`（0 / 32 / 64 / 96バイト）、および`uint16 metadataLen`のみを永続化して返します。
-   **純粋なDAG[[glossary/Invariant|不変条件]]：** すべての`dependencies[i]`は`proofExists(dependencies[i]) == true`を満たさなければなりません。より大きな依存関係セット（> 16）は、通常の[[glossary/merkleRoot|マークルルート]]証明（`proofHash == merkleRoot`）をアタッチし、その`proofId`を単一の依存関係として参照することで構成されます。
-   **決定論的な`proofId`：** 推奨されるプリイメージ `(block.chainid, address(this), assetId, proofHash, submitter, attachNonce)` は`metadata`、`block.timestamp`、および`block.number`を除外するため、`proofId`はオフチェーンで事前計算可能であり、直接自己参照チェックが正確になります。
-   **参照実装（MIT、Foundry）：** `ProofRegistry`（約4.4 KB）、オプションの`ProofRegistryMerkle`拡張、`NFTAuthenticity`の動作例、9つの必須コンプライアンステスト、ファズスイート、およびガススナップショットベンチマーク。

### リンク

-   **リポジトリ（`draft-v0.1.0`）：** [GitHub - nidhal-ferjani/cryptographic-proof-attachment-standard: Draft ERC: minimal, composable interface for attaching cryptographic proofs to on-chain assets via bounded DAG dependencies · GitHub](https://github.com/nidhal-ferjani/cryptographic-proof-attachment-standard)
-   **規範的なドラフト仕様：** [cryptographic-proof-attachment-standard/EIP-XXXX.md at draft-v0.1.0 · nidhal-ferjani/cryptographic-proof-attachment-standard · GitHub](https://github.com/nidhal-ferjani/cryptographic-proof-attachment-standard/blob/draft-v0.1.0/EIP-XXXX.md)
-   **インターフェース（`IERCXXXX.sol`）：** [cryptographic-proof-attachment-standard/contracts/interfaces/IERCXXXX.sol at draft-v0.1.0 · nidhal-ferjani/cryptographic-proof-attachment-standard · GitHub](https://github.com/nidhal-ferjani/cryptographic-proof-attachment-standard/blob/draft-v0.1.0/contracts/interfaces/IERCXXXX.sol)
-   **参照実装（`ProofRegistry.sol`）：** [cryptographic-proof-attachment-standard/contracts/core/ProofRegistry.sol at draft-v0.1.0 · nidhal-ferjani/cryptographic-proof-attachment-standard · GitHub](https://github.com/nidhal-ferjani/cryptographic-proof-attachment-standard/blob/draft-v0.1.0/contracts/core/ProofRegistry.sol)

[[glossary/EIP-Editor|EIPエディター]]、[[glossary/Rollup|ロールアップ]]/[[glossary/Indexer|インデクサー]]チーム、およびアプリケーションビルダーからのフィードバックを歓迎します。特に、B-ハイブリッド`metadataHead`のワードアラインメントルール、不変な`MAX_METADATA_LEN()`の境界、および予約済みフラグのセマンティクスについてお願いします。

*8投稿 - 3参加者*

[トピック全文を読む](https://ethereum-magicians.org/t/erc-8524-cryptographic-proof-attachment/30541)
