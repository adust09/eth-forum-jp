---
title: EIP-8141 フレームトランザクション上のネイティブ耐量子ステルスアカウントと Groth16 プライバシープール、および無実証明
original_title: >-
  Native Post-Quantum Stealth Accounts on EIP-8141 Frame Transactions with
  Groth16 Privacy Pools Proofs of Innocence
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/native-post-quantum-stealth-accounts-on-eip-8141-frame-transactions-with-groth16-privacy-pools-proofs-of-innocence/26558
author: siriusthemaster
date: '2026-12-27'
category: Privacy
tags:
  - privacy
  - erc
  - account-abstraction
  - scaling
  - cryptography
  - zk
  - security
  - research
topic_id: '26558'
translated_at: '2026-12-28'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Native Post-Quantum Stealth Accounts on EIP-8141 Frame Transactions with Groth16 Privacy Pools Proofs of Innocence](https://ethresear.ch/t/native-post-quantum-stealth-accounts-on-eip-8141-frame-transactions-with-groth16-privacy-pools-proofs-of-innocence/26558) — siriusthemaster (2026-12-27)

### リファレンス実装:

-   [`siriusthemaster/8141-stealth-frames`](https://github.com/siriusthemaster/8141-stealth-frames) (`main` ブランチ、コミット `43311aac`)
-   [`siriusthemaster/stealth-innocence-prover`](https://github.com/siriusthemaster/stealth-innocence-prover) (`main` ブランチ、コミット `540f0fe5`)

以下のすべての数値は、これら 2 つのコミットから Foundry 1.9.0 (`solc 0.8.28`, `optimizer = true`, `optimizer_runs = 200`, `evm_version = "cancun"`）、Circom 2.2.2、および snarkjs を用いてローカルで再現されたものです。数値が実際の暗号技術ではなくモデルに由来する場合は、その旨をテーブルに記載しています。

## 1\. 課題の定義

### 1.1 受信は耐量子対応済みだが、送金は未対応

ERC-5564 の `schemeId` 3（[[glossary/ERC-8441|ERC-8441]]）に基づくステルス受信は、[[glossary/ML-KEM|ML-KEM]] を含むハイブリッド構成によってディスカバリ層を保護します。今日のやり取りを記録している量子攻撃者であっても、アナウンスメント単体からステルスアドレスを受信者のメタアドレスに結びつけることは依然として不可能です。

しかし、送金は別の問題です。今日資金提供されたステルスアドレスは secp256k1 鍵によって制御されており、送金トランザクションは [[glossary/ECDSA-signature|ECDSA署名]] を露呈させます。[[glossary/Cryptanalytically-Relevant-Quantum-Computer|暗号解読関連量子コンピュータ (CRQC)]] が存在すればその署名は偽造可能であるため、すべてのステルスアドレス内の資金は送金時に露出したままとなります。したがって、ディスカバリのプライバシーと送金認可の耐量子タイムラインは異なり、2つ目の課題を解決するには、プロトコル自体が耐量子署名を検証する [[glossary/Account-Abstraction|アカウント抽象化]] のパスが必要となります。

[[glossary/Frame-Transactions|フレームトランザクション (Frame Transactions)]]（EIP-8141）はそのパスの候補です。フレームトランザクションは検証と実行を別々のフレームに分割し、`VERIFY` フレームは `TXPARAMLOAD` を通じてカノニカルなトランザクション署名ハッシュを読み取り、`APPROVE` を呼び出して実行、決済、あるいはその両方を承認する任意の EVM コードを実行できます。これにより、アカウントは署名スキームごとのプロトコル変更なしに、契約コード内、または将来の検証プリコンパイルを介して、ハッシュベースまたは格子ベースの署名を検証できるようになります。また、EIP-8141 は決済承認を実行承認から切り離します。これは、新しく資金提供されたステルスアドレスが受信した資産は保持していてもガス用の [[glossary/EVM|ETH]] を持っていない可能性があるため、ステルスアドレスにおいて重要となります。

### 1.2 機関のプライバシーには、ステルスの非リンク性を失わない「無実証明」が必要

ステルス受信は、支払いが誰宛てであったかを隠します。しかし、それ単体では、受信した資金が既知のハックや盗難に関連していないことを受信者が証明することはできません。入金スクリーニングを義務付けられている機関やプロトコルは、ジレンマに直面しています。

-   ステルスアドレス、アナウンスメント、またはビューイングキーをスクリーナーに開示することは、受信者を支払いへと結びつけ、ステルス受信がもたらす非リンク性を破壊します。
-   一切のスクリーニングを拒否することは、来歴を証明する必要がある受信者を締め出すことになります。

[[glossary/Rollup|プライバシープール (Privacy Pool)]] スタイルのアソシエーションセットは、ゼロ知識ステートメントによってこれを解決します。デポジットコミットメントは、どの葉が使われているかを明らかにすることなく、プールのステートツリーと、Association Set Provider (ASP) によって公開されたアソシエーションセットのルートに含まれます。受信者は、拒否リストに載っていないことではなく、承認されたセットへのメンバーシップを証明し、その証明は葉のインデックスもデポジットの秘密も一切明らかにしません。

### 1.3 これら 2 つのリポジトリの貢献

-   `8141-stealth-frames` は、EIP-8141 フレーム用の耐量子ステルスアカウント、現在すでに実際のオンチェーン検証を実行する純粋な Solidity 製 Winternitz ワンタイム署名（WOTS+）ベリファイア、将来の格子ベースおよびハッシュベースの検証プリコンパイル向け長さチェック付きアダプター、ゼロ ETH のステルスアカウントをスポンサーするフレームペイマスター、および EIP-8141 のフレーム状態マシンをモデル化する EVM ハーネスを実装しています。
-   `stealth-innocence-prover` は、二重ルート（ステートツリー＋ ASP ルート）無実証明のための Circom Groth16 回路、深さ 16 の Poseidon マークルツリーを持つオンチェーンプール、タイムロック付き ASP ルートレジストリ、および `7702-receive` が使用する `PrivacyPoolsSink` パラメータレイアウトと互換性のあるシンクアダプターを実装しています。

これら 2 つのリポジトリは独立しています。セクション 3.3 ではそれらがどのように統合されるかを説明し、クロスリポジトリの統合テストがまだ存在しないことを率直に述べています。

## 2\. アーキテクチャ

### 2.1 鍵導出 (`8141-stealth-frames/sdk/src/erc8441.ts`)

TypeScript SDK は、ドメイン分離された Keccak-256 を用いて、32 バイトのマスターシードから支払ごとのマテリアルを決定論的に導出します。

```
masterSeed32
  -> spendingSecret = keccak256("ERC-8441/scheme-3/spend/v1" || masterSeed32)
  -> trackingSecret = keccak256("ERC-8441/scheme-3/track/v1" || masterSeed32)
  -> stealthMetaHash = keccak256("ERC-8441/scheme-3/meta-address/v1" || spendPubCommit || trackPubCommit)

per payment (oneTimeNonce32):
  sharedSecret     = keccak256("ERC-8441/scheme-3/stealth-receive/v1" || trackingSecret || oneTimeNonce32)
  oneTimeSpendSeed = keccak256(spendingSecret || sharedSecret)
  pqSeed           = keccak256("ERC-8441/scheme-3/stealth-pq-seed/v1" || oneTimeSpendSeed)
  WOTS+ keypair    = deriveWotsKeyPair(pqSeed), domain tag "EIP-8141/WOTS-W16/v1"
  stealthAddress   = last 20 bytes of keccak256("ERC-8441/scheme-3/stealth-address/v1" || stealthMetaHash || keyCommitment)

```

`deriveStealthReceive` は、`verifyChainAndDeploymentConfig` が `chainId`、アナウンサー、レジストリ、フレームエグゼキューター、およびペイマスターのアドレスが既知のデプロイメントエントリと一致することを確認しない限り、アドレスの返却を拒否します。SDK テストスイートは、ネットワーク、ストレージ、クリップボードの各 API に敵対的スパイを組み込み、導出が外部呼び出しを 0 回、ストレージまたはクリップボードへの書き込みを 0 回で行うことをチェックします。

スコープに関する注記: この SDK の導出は、スキーム 3 のドメインラベルでキー付けされた、自己完結型のハッシュベースモデルです。ML-KEM のカプセル化やカプセル化解除は行わず、ERC-8441 のワイヤーフォーマットでもありません。相互運用可能な ML-KEM ディスカバリは、引き続き ERC-8441 実装の役割です。

### 2.2 WOTS+ パラメータ (`WinternitzOTSVerifier.sol`)

| パラメータ | 値 |
| --- | --- |
| ハッシュ | Keccak-256, n = 32 |
| ウィルニッツパラメータ | w = 16 (4ビットの桁) |
| メッセージチェーン | l1 = 64 |
| チェックサムチェーン | l2 = 3 (最大チェックサム 64 * 15 = 960 < 16^3) |
| 総チェーン数 | L = 67 |
| 署名 | 67 * 32 = 2,144 バイト |
| 公開鍵 | 64 バイト, `domainSeed (32) | パブリックルート (32)` |
| チェーンステップ | `node_{s+1} = keccak256(domainSeed |

ベリファイアは署名とダイジェストから公開鍵の先端を復元してハッシュ化し、その結果を `pkRoot` と比較します。すべてのハッシュ入力におけるチェーンインデックスとステップは、チェーンと位置を分離します。

### 2.3 フレームフロー

ETH を保持していないステルスアカウントのためのスポンサーモード:

```
EIP-8141 Type 6 Frame Transaction
+------------------------------------------------------------------------------+
| Frame 0 [VERIFY] target = PQStealthAccount                                    |
|   validateFrame(pqPubKey, pqSignature, nextPqKeyCommitment, selfFund = false)  |
|   keccak256(pqPubKey) == activePqKeyCommitment                                |
|   one-time scheme: reject if consumedKeyCommitments[commitment]               |
|   sigHash = IFrameContext.txSigHash()          (models TXPARAMLOAD(0x08))      |
|   IPQVerifier.verify(sigHash, pqPubKey, pqSignature)                          |
|     -> WinternitzOTSVerifier   (real on-chain Keccak-256 WOTS+)               |
|     -> PrecompilePQAdapter     (ML-DSA-44, Falcon-512, SLH-DSA-SHA2-128s)      |
|   one-time scheme: mark consumed, rotate to nextPqKeyCommitment or clear      |
|   APPROVE(EXECUTION)                                                          |
+------------------------------------------------------------------------------+
| Frame 1 [VERIFY] target = StealthFramePaymaster                               |
|   validatePaymasterFrame(sponsor, validUntil, maxSponsorGas, sponsorAuth)     |
|   reject used (sender, nonce) and used commitment                             |
|     commitment = keccak256(abi.encode(chainId, sender, nonce, sigHash))       |
|   check validUntil, maxFeePerGas ceiling, gas ceiling, optional auth hash     |
|   lock txMaxCost from sponsor available balance                               |
|   APPROVE(PAYMENT)                                                            |
+------------------------------------------------------------------------------+
| Frame 2 [SENDER] target = PQStealthAccount                                    |
|   requires EXECUTION and PAYMENT approved                                     |
|   execute(target, value, data) or executeBatch(targets, values, datas)        |
|   per-frame revert isolation: a reverting SENDER frame does not undo payment  |
+------------------------------------------------------------------------------+
| Settlement                                                                    |
|   postOp(sponsor, actualGasCost, senderSucceeded)                             |
|   charge min(actualGasCost, lockedAmount) to feeRecipient, refund the rest    |
+------------------------------------------------------------------------------+

```

すでに ETH を保持しているステルスアカウントのための自己資金によるフォールバック（デュアルフィニッシュ）:

```
Frame 0 [VERIFY] PQStealthAccount.validateFrame(..., selfFund = true) -> APPROVE(BOTH)
Frame 1 [SENDER] PQStealthAccount.execute(...)
Settlement       PQStealthAccount.payFrameFee(feeRecipient, actualFee)

```

ハーネスは署名ハッシュを `keccak256(abi.encode(0x06, chainId, nonce, sender, maxPriorityFeePerGas, maxFeePerGas, maxFeePerBlobGas, keccak256(frameHashes)))` として計算します。ここで各 `VERIFY` フレームはそのデータハッシュの代わりに `keccak256("")` を寄与するため、検証署名が自分自身にコミットすることはありません。

ハーネスの承認ルール: `APPROVE(EXECUTION)` および `APPROVE(BOTH)` は、呼び出し元と現在のフレームターゲットの両方がトランザクション送信者と等しい場合にのみ受け入れられます。`APPROVE(PAYMENT)` は現在のフレームターゲットから受け入れられ、そのターゲットを料金支払者として設定します。失敗した `VERIFY` フレームは、`Verify` フレーム失敗 (`VerifyFrameFailed`) によりトランザクション全体をリバートします。

### 2.4 ペイマスターの会計 (`StealthFramePaymaster.sol`)

-   スポンサー資金は `availableBalance` と `lockedBalance` として追跡され、総額は `totalAvailable`、`totalLocked`、および `totalFeesPaid` となります。
-   検証は `txMaxCost` をロックします。これはハーネスによって `(15,000 + calldataGas + sum(frame gas limits)) * maxFeePerGas` として計算されます。
-   デフォルトのポリシー上限は `DEFAULT_MAX_GAS_PER_TX = 2,000,000` および `DEFAULT_MAX_FEE_PER_GAS = 500 gwei` です。スポンサーは `setSponsorPolicy` でこれらを上書きできます。
-   オプションのスポンサー認可では、`sponsorAuth` が `keccak256(abi.encode(authSecretCommitment, commitment, validUntil, maxSponsorGas))` と等しいことが求められます。
-   `postOp` はアクティブなロックをクリアし、未使用のロックされた資金をスポンサーに返金し、SENDER フレームがリバートした場合を含めて、請求された金額をイミュータブルな `feeRecipient` に支払います。

### 2.5 無実証明回路 (`stealth-innocence-prover/circuits/innocence.circom`)

コンパイルされた `artifacts/innocence.r1cs` に対する `snarkjs r1cs info`:

| プロパティ | 値 |
| --- | --- |
| 曲線 | BN254 (bn-128) |
| 制約数 | 18,090 |
| ワイヤ数 | 18,127 |
| パブリック入力 | 5: stateRoot, aspRoot, nullifierHash, withdrawnValue, contextHash |
| プライベート入力 | 67 |
| マークルツリーの深さ | 16 (最大 65,536 個の葉) |

この回路は以下を証明します:

1.  `precommitment = Poseidon(nullifier, secret)`。これは `7702-receive` の `PrivacyPoolsSink` が使用するものと同じ事前コミットメント形式です。
2.  `commitment = Poseidon(precommitment, value)`。
3.  `nullifierHash = Poseidon(nullifier)`。
4.  `value == withdrawnValue`。
5.  `commitment` は、ルートが `stateRoot` である深さ 16 の Poseidon ツリーの葉であること。
6.  同じ `commitment` が、ルートが `aspRoot` である深さ 16 の Poseidon ツリーの葉であること。
7.  `contextHash` は、制約 `contextSquared <== contextHash * contextHash` によって参照されるパブリック入力であること。

すべてのマークルパスインデックスはバイナリであることが制約されています。

### 2.6 プール、レジストリ、およびシンク

-   `StealthInnocencePool.deposit(uint256 precommitment)` はネイティブ ETH を受け入れ、`commitment = Poseidon(precommitment, msg.value)` を計算し、インクリメンタルな深さ 16 のツリーに挿入し、最新の 64 個のステート記録を保持します (`ROOT_HISTORY_SIZE = 64`)。ERC-20 の `deposit(address, uint256, uint256)` オーバーロードは `UnsupportedAsset` でリバートします。
-   `StealthInnocencePool.sweepWithInnocenceProof(Groth16Proof proof, SweepParams params)` は、非ゼロの値、非ゼロの受信者、ナリファイアの範囲、`relayerFee <= value`、未使込みのナリファイア、既知の `stateRoot`、一時停止されていないレジストリ、および有効な `aspRoot` をチェックします。その後、`contextHash = uint256(keccak256(abi.encode(chainId, pool, recipient, relayer, relayerFee))) % SNARK_SCALAR_FIELD` を再計算し、`Groth16Verifier.verifyProof` を呼び出し、ナリファイアを使用済みとしてマークし、受信者に `value - relayerFee` を、リレイヤーに `relayerFee` を支払います。
-   `Groth16Verifier` は snarkjs によって生成され、プリコンパイル `0x08` への `staticcall` を通じて BN254 のペアリングをチェックします。
-   `AssociationSetRegistry` は ASP ルートを 64 エントリのリングバッファに格納します。ルートの更新は IPFS メタデータ CID と共にガバナンスによって提案され、`timelockDelay`（最大 `MAX_TIMELOCK_DELAY = 30 days`、遅延が 0 の場合は即時）経過後に有効になり、保留中はキャンセル可能であり、ガバナンスの移譲は二段階で行われます。`isValidRoot` はレジストリが一時停止されている間は false を返します。
-   `StealthInnocenceSink` は、`params = abi.encode(uint256 precommitment, address recovery)` を伴う `IStealthSink` を実装しています。正確に 64 バイト、非ゼロの事前コミットメント、および非ゼロのリカバリアドレスを要求し、転送された ETH をプールにデポジットする `flush` と、資金を `recovery` に返金する `refund` を持つ CREATE2 `StealthInnocenceForwarder` をデプロイします。

## 3\. 統合

### 3.1 送金認可

ステルス受信者は支払ごとの WOTS+ 鍵を導出し、アカウントは `keccak256(pqPubKey)` を `activePqKeyCommitment` として格納します。送金するためには、受信者はその鍵でフレームトランザクションの `sigHash` に 1 回署名します。WOTS+ は一回限りのものであるため、`PQStealthAccount` はコミットメントを消費し、`nextPqKeyCommitment` にローテーションすることができます。これにより、同じアカウントが新鮮な鍵で後続の送金を認可できるようになります。

### 3.2 ガス支払い

ステルスアカウントが ETH を持っていない場合、ペイマスターフレームはスポンサーデポジットからの支払いを承認します。ETH を持っている場合、アカウントは実行と支払いの両方を自分で承認します。

### 3.3 無実証明プールへの接続

SENDER フレームは、任意のターゲットに対して `PQStealthAccount.execute(target, value, data)` を実行します。統合されたデプロイメントでは、その呼び出しは `StealthInnocenceSink.settle` または `StealthInnocencePool.deposit` をターゲットにできるため、耐量子で認可されたステルス送金は資金をプールに移動させ、その後の `sweepWithInnocenceProof` は無実証明を添えて新しい受信者に支払います。

この統合はインターフェースレベルのデザインです。どちらのリポジトリにも、SENDER フレームがシンクまたはプールを呼び出すフレームトランザクションを実行するテストは含まれておらず、以下のどのガス数値も結合されたパスをカバーしていません。

## 4\. 計測されたガス

### 4.1 EIP-8141 フレーム検証 (`forge test --match-contract FrameGasBenchmarkTest -vv`)

「総モデル化ガス (Total modeled gas)」とは、15,000 のイントリシックハーネスガスに加え、EIP-7623 スタイルのコールデータフロア（`max(4 * zeroBytes + 16 * nonZeroBytes, 10 * zeroBytes + 40 * nonZeroBytes)`)、および `FrameExecutorHarness` 内の各フレーム呼び出しによって使用されるガスを合わせたものです。

| シナリオ | 検証 | フレームのコールデータ (バイト) | コールデータガス | VERIFY フレーム | ペイマスターフレーム | SENDER フレーム | 総モデル化ガス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ECDSA ベンチマーク | `ecrecover` プリコンパイルのみ | 98 (33バイト鍵 + 65バイト署名) | 該当なし | 3,342 | 該当なし | 該当なし | ベースラインのみ |
| WOTS+ スポンサー付き | 実際のオンチェーン WOTS+ | 2,764 | 96,130 | 169,097 | 188,079 | 28,992 | 497,298 |
| WOTS+ 自己資金 | 実際のオンチェーン WOTS+ | 2,600 | 93,290 | 161,204 | 0 | 11,889 | 281,383 |
| ML-DSA-44 スポンサー付き | プリコンパイルモデル化スタブ | 4,300 | 156,610 | 38,637 | 188,085 | 28,999 | 427,331 |
| Falcon-512 スポンサー付き | プリコンパイルモデル化スタブ | 2,156 | 70,100 | 37,343 | 188,077 | 9,088 | 319,608 |
| SLH-DSA-SHA2-128s スポンサー付き | プリコンパイルモデル化スタブ | 8,460 | 322,830 | 40,222 | 188,101 | 9,122 | 575,275 |

このテーブルの読み方:

-   ECDSA の行は `ecrecover` 呼び出しのみ（3,342 ガス）を測定しています。完全なフレームトランザクションではないため、総モデル化ガスの列と直接比較することはできません。
-   WOTS+ の行は実際の署名検証を実行します。純粋な Solidity による WOTS+ 検証は、`VERIFY` フレーム内で約 161,000 〜 169,000 ガスのコストがかかり、プリコンパイルを必要としません。
-   ML-DSA-44、Falcon-512、および SLH-DSA-SHA2-128s の行は、NIST の正確な公開鍵と署名の長さ（それぞれ 1,312 / 2,420、897 / 666、32 / 7,856 バイト）を持つベンチマークスタブモードで `PrecompilePQAdapter` を使用します。このスタブは署名スキームではなく決定論的タグをチェックするため、それらの VERIFY フレームのガスはコールデータの処理とアカウントのロジックを反映したものであり、実際の格子ベースまたはハッシュベースの検証コストではありません。有用な情報は、コールデータのサイズとコールデータガスです。
-   コールデータは耐量子フレームコストの大きな割合を占めます。上記のフロア価格の下で、WOTS+ で 96,130 ガス、ML-DSA-44 で 156,610 ガス、Falcon-512 で 70,100 ガス、SLH-DSA-SHA2-128s で 322,830 ガスとなります。
-   ペイマスターフレームは、すべてのスポンサー付きの行で約 188,000 ガスを使用します。これには、リプレイ保護スロットへのコールドな初回書き込み（`usedCommitments`, `usedSenderNonces`）と、ハーネス内のスポンサーロック会計が含まれます。
-   自己資金による WOTS+ 実行の合計は 281,383 モデル化ガスであり、スポンサー付き WOTS+ の 497,298 ガスより 215,915 ガス少なくなっています。

### 4.2 Groth16 無実検証 (`test_RealGroth16InnocenceSweepWithRelayerAndMeasureGas`)

| オペレーション | 計測されたガス |
| --- | --- |
| Groth16Verifier.verifyProof (BN254 ペアリングチェック、5 つのパブリック入力、実際の証明) | 222,271 |
| StealthInnocencePool.sweepWithInnocenceProof (リレイヤーへの報酬支払いを含むエンドツーエンドのスイープ、実際の証明) | 399,727 |

どちらの呼び出しも、TypeScript プーラーによって生成され `contracts/test/fixtures/real_proof_fixture.json` にエクスポートされた証明を使用します。テストでは、受信者とリレイヤーの残高の変化や、ナリファイアが使用済みとしてマークされていることもチェックします。

## 5\. テストと不変条件

### 5.1 `8141-stealth-frames`

-   `forge test`: 6 つのスイートにわたる 22 件中 22 件のテストが通過します（256 回の実行による `testFuzz_SignVerifyAndTamper` を含む）。
-   SDK: 7 件中 7 件の Node テストが通過します（ゼロアウトバウンド導出ガードおよび未検証デプロイメントの拒否を含む）。
-   コミット SHA をシードとした実行 (`scripts/fuzz-ci.sh`, シード `0x43311aace056db37`): すべてのテストが通過します。
-   ステートフルな不変条件: 64 回の実行、2,048 回の呼び出し、リバート 0 回。

| 不変条件 | プロパティ |
| --- | --- |
| invariant_PaymasterBalanceConservation | address(paymaster).balance == totalAvailable + totalLocked |
| invariant_ZeroDanglingLocks | トランザクション間で totalLocked == 0 かつすべてのスポンサーの lockedBalance == 0 |
| invariant_SponsorBalanceSumEqualsTotalAvailable | スポンサー残高の総和が totalAvailable と等しく、デポジットは出金に利用可能な資金と支払われた手数料を加算したものに等しい |
| invariant_NonceAndFeeAccounting | アカウントのナリファイアが実行されたトランザクションと等しく、feeRecipient の残高がペイマスターと自己資金による手数料の合計と等しい |
| invariant_ConsumedWotsKeysStayConsumed | 消費されたすべての WOTS+ 鍵コミットメントが消費された状態を維持する |

### 5.2 `stealth-innocence-prover`

-   `npm run typecheck` が通過し、実際の証明生成、改ざんされたパブリックシグナルの拒否、および導出と証明中のゼロアウトバウンドガードを含む 6 件中 6 件の SDK テストが通過します。
-   `forge test`: 12 件中 12 件のユニットおよびファズテストが通過します（それぞれ 256 回実行される 2 つのファズテストを含む）。
-   `snarkjs zkey verify` は、バンドルされた証明鍵が R1CS および Powers of Tau ファイルと一致していることを報告します。
-   コミット SHA をシードとした実行 (`scripts/fuzz-commit-seeded.sh`, シード `0x540f0fe5c70ce427`): 13 件中 13 件のテストが通過し、不変条件スイートは 128 回の実行、4,096 回の呼び出し、リバート 0 回を報告します。

| 不変条件 | プロパティ |
| --- | --- |
| invariant_PoolBalanceCoversUnspentDeposits | プールの ETH 残高が少なくとも totalActiveDeposits 以上である |
| invariant_ExactDepositSweepAccounting | totalActiveDeposits がゴーストデポジットからゴーストスイープを引いたものと等しい |
| invariant_LeafCountMatchesDepositCount | nextLeafIndex == totalDepositedCount |
| invariant_NoDoubleSpendNullifier | すでに使用済みのナリファイアのスイープが成功しないこと |
| invariant_LatestStateRootAlwaysKnown | 最新のステート記録が常にルート履歴に含まれていること |
| invariant_AspRootValidityRespectsPause | レジストリが一時停止されていない場合にのみ、最新の ASP ルートが有効であること |

無実不変条件スイートに関する 2 つの注意点:

-   `Groth16Verifier` を、最初の 4 つのパブリックシグナルが非ゼロである任意の証明を受け入れる `FuzzAcceptVerifier` に置き換えています。不変条件スイートは証明の健全性ではなく、プールの会計処理と状態遷移をテストします。実際の BN254 検証は、エクスポートされた実際の証明を使用するユニットテストでカバーされています。
-   `fail_on_revert = false` かつシードなしの実行の場合、Foundry は時折 1 〜 2 回のリバートを報告します。検査された実行において、これらはハンドラーの意図的な二重支払い試行に起因する `NullifierAlreadySpent()` であり、`try/catch` でラップされています。不変条件はすべての実行で通過しました。

## 6\. 証明とテストがカバーしていない事項

1.  **メインネット L1 の送金は依然として過渡期の ECDSA です。** ネイティブな EIP-8141 フレーム実行は Ethereum メインネットでは有効になっていません。有効になるまでの間、メインネット上のステルスアドレスは依然として ECDSA で送金され、ここでのフレームフローは `FrameExecutorHarness` 内でのみ実行されます。
2.  **ハーネスとコンセンサスの違い。** ハーネスは `TXPARAMLOAD`、`APPROVE`、VERIFY コールデータのクリア、およびフレームごとのリバート分離をコントラクト呼び出しとしてモデル化しています。ネイティブクライアントは Type 6 トランザクションを直接実行するため、モデル化された合計には、ネイティブ実行には存在しないハーネスの呼び出しオーバーヘッドとストレージの間接参照が含まれます。デブネットクライアントは使用されていません。
3.  **モデル化された署名スキーム。** `8141-stealth-frames` において実際のオンチェーン暗号技術であるのは WOTS+ 検証のみです。ML-DSA-44、Falcon-512、および SLH-DSA-SHA2-128s は、`chainId == 1` で拒否されるベンチマークスタブを介した長さとコールデータのモデルにすぎません。
4.  **ワンタイム署名規律。** アカウントはオンチェーンで消費された鍵コミットメントの再利用を拒否しますが、トランザクションがオンチェーンに記録される前にオフチェーンの署名者が同じ WOTS+ シークレットで 2 つの異なるダイジェストに署名することをオンチェーン側で防ぐものは何もありません。WOTS+ のセキュリティは、そのオフチェーンの規律と正しい鍵ローテーションに依存しています。
5.  **導出の互換性。** SDK のスキーム 3 の導出はハッシュベースのモデルであり、ML-KEM や ERC-8441 メタアドレス形式を実装していません。導出された 20 バイトのステルスアドレスはコミットメントであり、このリポジトリはそれがデプロイされた `PQStealthAccount` アドレスと等しいことを示すものではありません。
6.  **トラステッドセットアップ。** `artifacts/innocence_final.zkey` は、単一パーティの決定論的な開発用 Powers of Tau (`pot15`) と単一の開発用フェーズ 2 コントリビューションに由来しています。本番環境へのデプロイには、マルチパーティの Powers of Tau と公開のマルチパーティフェーズ 2 セレモニーが必要です。セットアップが侵害された場合、証明が偽造される可能性があります。
7.  **不変条件ベリファイアの置換。** 前述の通り、無実不変条件スイートは実際の Groth16 ベリファイアの代わりに `FuzzAcceptVerifier` を使用しています。
8.  **ASP の信頼。** 回路は登録された `aspRoot` へのメンバーシップを証明しますが、ASP がどのようにそのセットを選択したかについては何も言及しておらず、侵害されたまたは不注意な ASP は正直なデポジットを排除する可能性があります。タイムロックと IPFS CID バインディングにより変更が観測可能になるだけであり、正しさが保証されるわけではありません。
9.  **公開値を通じたリンク性。** デポジットイベントはデポジター、事前コミットメント、コミットメント、値、および葉のインデックスを記録し、スイープは `withdrawnValue` を明らかにします。異なるデポジット値によって、スイープがそのデポジットに紐づく可能性があります。証明が隠すのは葉であって、金額ではありません。
10. **ネットワークメタデータ。** クライアント側の導出と証明は外部呼び出しを行いませんが、RPC エンドポイントやリレイヤーにトランザクションを送信することで、IP アドレスやタイミングのメタデータが漏洩する可能性があります。
11. **容量と資産のスコープ。** 各プールは最大 65,536 件のデポジットを保持し、ネイティブ ETH のみをサポートします。
12. **統合テストの欠如。** フレーム送金パスと無実プールパスは一緒にテストされていません。
13. **形式手法とレビュー。** どちらのリポジトリにも、ここで含まれる形式検証の結果や独立したセキュリティレビューはありません。これらはカストディソフトウェアではなく、プロトコルのリファレンス実装です。

## 7\. 未解決の疑問

1.  **フレームのガス会計。** EIP-8141 は、EVM コード内で大規模な耐量子ベリファイアを実行する VERIFY フレームに対してどのようにガスを課金すべきか、また、スポンサーやビルダーが最悪ケースの検証コストを見積もれるように検証ガスを実行ガスから独立して制限すべきか？
2.  **耐量子署名のコールデータ価格設定。** モデル化された行においてコールデータフロアが 70,100 から 322,830 ガスのコストを占める中、署名集約、ブロブキャリッジ、または専用の署名エンコーディングは、ワンタイムステルス送金における WOTS+、Falcon-512、ML-DSA-44、および SLH-DSA の相対的なコストを変えるか？
3.  **ワンタイムアカウントにおける WOTS+ とプリコンパイルスキームの比較。** ステルスアドレスは本質的にワンタイム利用に近く、これは WOTS+ に適しています。検証プリコンパイルが存在する前の移行パスとして、純粋な Solidity のハッシュベースのベリファイアは受け入れられるか、また、複数回受信するアカウントに対して鍵ローテーションをどのように標準化すべきか？
4.  **デフォルトアカウントのエイリアスとプリコンパイルの比較。** 耐量子デフォルトアカウントにプリコンパイルではなくデプロイされたデフォルトアカウントコントラクトへの EIP-8573 エイリアスを介して到達する場合、ステルスアカウントはその PQ 鍵コミットメントをどのようにバインドすべきか、また、アカウントまたはエイリアスの `EXTCODEHASH` のどちらをウォレットがフォークをまたいでピン留めすべきか？
5.  **EIP-7851 との相互作用。** ステルスアカウントは ECDSA から耐量子認可へどのように移行すべきか、また、アカウントが `0xef0101` の ECDSA 無効化デリゲーションインジケータを保持しているとき、ウォレットは何をチェックすべきか？
6.  **ASP ルートのガバナンス。** ステルスデポジットのアソシエーションセットを誰が運用すべきか、ルートのタイムロック期間はどのくらいにすべきか、古いルートが 64 エントリの履歴から外れたときにユーザーはどう反応すべきか、そして除外の決定が独立して再現可能になるように ASP リストを公開できるか？
7.  **金額のプライバシー。** ステルスデポジットのプライバシープールは、`withdrawnValue` がスイープをデポジットに紐づけないように、固定額面またはシールドされた金額を使用すべきか？
8.  **ペイマスターのスポンサーシップポリシー。** スポンサーが繰り返しの検証試行によって枯渇させられないようにするため、スポンサー付きステルス送金はどのようなリプレイ、有効期限、および認可ルールに従うべきか、また、スポンサーの認可是非をフレームコミットメントにどのようにバインドすべきか？

クライアント開発者やリサーチャーからのコメント、反例、および計測値を歓迎します。

*Sirius ([@siriusthemaster](https://ethresear.ch/u/siriusthemaster))*

*7 件の投稿 - 4 人の参加者*

[トピック全文を読む](https://ethresear.ch/t/native-post-quantum-stealth-accounts-on-eip-8141-frame-transactions-with-groth16-privacy-pools-proofs-of-innocence/26558)
