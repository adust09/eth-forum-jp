---
title: 引っ越しの必要なし：1回のトランザクションでEOAから耐量子（PQ）へ移行する
original_title: 'No need to move out: from EOA to PQ in one transaction'
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495
author: Nero_eth
date: '2026-12-21'
category: Execution Layer Research
tags:
  - execution-layer
  - account-abstraction
  - eip
  - scaling
  - cryptography
  - zkevm
  - security
  - research
topic_id: '26495'
translated_at: '2026-12-27'
translator: gemini-2.5-flash
---

> [!note] 原文
> [No need to move out: from EOA to PQ in one transaction](https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495) — Nero_eth (2026-12-21)

# 引っ越しの必要なし：1回のトランザクションでEOAから耐量子（PQ）へ移行する

> ご協力いただいた皆様、特にこの投稿にフィードバックをくださった [lightclient](https://x.com/lightclients)、[Derek](https://x.com/decentrek)、[Vitalik](https://x.com/VitalikButerin)、[Mislav](https://x.com/ox_shaman) に深く感謝します。

先週、ベルリンで [Eisblume](https://de.wikipedia.org/wiki/Eisblume) のインターオペ（相互運用性テスト）が開催されました。コア開発者たちが数日間集まり、スペック凍結前に残っていたオープンな項目を確認しました。[Hegota](https://forkcast.org/upgrade/hegota/) のスコープは意図的に小さく絞られており、耐量子（Post-Quantum）のみを対象としています。最小限の実行可能なPQAIフォーク（*MVPQAI*）が近づいています。

アカウントの未来について、私たちが最終的にどこに落ち着いたのかを書き留めるのに、今が良いタイミングだと思いました。

> tldr: **既存のユーザー**は自分のアカウントをそのまま保持します。1つのトランザクションで、アカウントは[[glossary/Post-Quantum-Key|耐量子鍵 (PQ Key)]]に切り替わり、アドレス、残高、履歴をそのまま維持します。**新規ユーザー**は [[glossary/ECDSA-signature|ECDSA]] 鍵を一切必要としません。

まず、現在のアカウントが抱える問題となぜ移行が必要なのかについて説明し、その後 [Hegota](https://forkcast.org/upgrade/hegota/) のスコープ（幸いにも比較的小さなフォークになります）について、最終的に決定した部分と、まだ流動的な部分を交えて解説します。

## 問題点

現在、[[glossary/EOA|EOA]] にはコードがなく、そのアドレスは公開鍵のハッシュであるため、署名がそのアドレスに復元できればトランザクションは有効となります。これはアカウント側が関与できないプロトコルルールです。

量子コンピュータは公開鍵から秘密鍵を導き出すことができます。ユーザーは初めてトランザクションに署名する際に公開鍵を公開するため、トランザクションを送信したことのあるすべてのアカウントが危険にさらされます。

ユーザーは ETH を新しい耐量子アカウントに移動させることもできますが、トークン、NFT、ENS名、承認（Approve）、DeFi のポジションなどはすべて古いアドレスを指したままになってしまいます。[EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) もこの問題を解決しません。なぜなら、EOAにコードを付与することはできるものの、古い鍵が有効なままであり、いつでもそのコードを置き換えることができるためです。

## フレームが署名検証を二分割する

フレームトランザクション（Frame transactions）は、送信者が復元されるような署名を直接保持しません。代わりに `sender`（送信者）を直接指定し、残りはフレームのリストで構成されます。各フレームはモードを持つ呼び出しです。ここでは、そのうちの3つのモードが重要になります。

-   **`PROOF`** は暗号処理を行います。leanSPHINCS などのバリデーターをターゲットとし、特定の `key` が特定の `msg` に署名したという *claim*（クレーム）を証明します。証明が失敗した場合、トランザクションは無効になります。
-   **`VERIFY`** はアカウントのコードを実行します。このコードは `HASCLAIM` を使用して、自身が受け入れるクレームが証明されたかどうかを問い合せ、証明されていれば `APPROVE` を呼び出します。
-   **`SENDER`** は、承認が得られたらアカウントとして呼び出しを実行します。

ビットコインの SegWit との比較 [(詳細はこちらをクリック)](https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495/1)

現在、「*署名が有効である*」ことと「*アカウントがこの署名者を受け入れる*」ことは1つのチェックとして行われますが、フレームを使用する場合、前者は純粋な暗号学的な処理であり、後者はアカウントのコードに委ねられます。

2027年第1四半期の [Hegota](https://forkcast.org/upgrade/hegota/) ハードフォークには、少なくとも2つ、おそらくそれ以上のバリデーターが含まれます：

| バリデーター | スキーム | 証明サイズ |
| --- | --- | --- |
| SECP256K1_VERIFIER | ECDSA, secp256k1 | 65 bytes |
| LEANSPHINCS_VERIFIER | leanSPHINCS, ハッシュベース, 耐量子 | 6.7 kB |

leanSPHINCS は [ethereum/lean-sphincs](https://github.com/ethereum/lean-sphincs) で仕様化されています。

## EOA にデフォルトコードが与えられる

EOA には `VERIFY` フレーム内で実行できるコードが存在しないため、プロトコル側で*デフォルトコード*が補完されます。このデフォルトコードは、アカウント自身の Adresse に対する secp256k1 署名などのクレームをチェックし、承認を行います。

デフォルトコードはどこかにデプロイされているわけではありません。EOA がフレームトランザクションを使用できるようにするための仮想的なコードです。現在のトランザクション検証時にはクライアント内のどこかで ECDSA チェックが行われますが、デフォルトコードはそのチェックを明示的なものにします。

アカウントのアドレスに対して ECDSA をチェックするだけでなく、デフォルトコードは後述するようにさらに多くの処理を行うことができます。

## ECDSA の無効化

[EIP-7851](https://eips.ethereum.org/EIPS/eip-7851) は、EIP-7702 に似た新しい形式の委任を追加します。現在存在するのは `0xef0101 || delegate` であり、古い鍵が権限を保持し続け、委任をアップグレードできます。一方の新しい形式 `0xef0101 || delegate` は、同じデリゲートを実行しつつ鍵を無効化します。これにより、以降の ECDSA トランザクションやそれからの EIP-7702 承認は行えなくなります。

これを実現するために、EOA は `SET_DELEGATE_SELECTOR || delegate` を指定した `SENDER` フレームで自分自身を呼び出し、デフォルトコードが委任を書き込みます。これが、古い鍵がアカウントのために承認する最後のトランザクションとなります。

残る作業は `delegate` の選択です。これには2つの選択肢があります：

-   **ウォレットコントラクト。** そのコードが、アカウントがどのクレームを受け入れるかを決定し、さらにその上に任意の機能を追加できます。
-   **デフォルトコード自体。** フレームトランザクションの EIP では、デフォルトコードを表すアドレス `DEFAULT_ACCOUNT` (`0x8141`) を予約しています。`0xef0101 || DEFAULT_ACCOUNT` を持つアカウントは引き続きデフォルトコードを実行しますが、ECDSA ではなく、ユーザーがキーストアに書き込んだ鍵をチェックするようになります。

## 鍵が保存される場所

アカウントのコードはわずか23バイトの委任情報にすぎないため、鍵はステート内のどこかに存在する必要があります。耐量子鍵は [[glossary/Keystore|キーストア (Keystore)]] に保存されます。キーストアは共有コントラクト（[ERCドラフト](https://github.com/oxshaman/lean-account/blob/57cda4b748e8bf49be2950497c0222f65b1f048d/ERC.md)）であり、すべてのアカウントが行を持ち（1つの鍵につき1行）、各行にはどのバリデーターがその鍵をチェックするかが記載されています。

ウォレットとプロトコルは同じコントラクトから同じ行を読み取るため、ユーザーはデフォルトコードから始めて、鍵に触れることなく後からウォレットに移行することができます。

## EOA のための移行トランザクション

これは、既存の EOA をデフォルトコードに移行するためのトランザクションです：

| # | モード | ターゲット | データ | 実行内容 |
| --- | --- | --- | --- | --- |
| 0 | PROOF | SECP256K1_VERIFIER | アドレス, ECDSA 署名 | 古い鍵による署名 |
| 1 | PROOF | LEANSPHINCS_VERIFIER | 新しい公開鍵, 署名 | 新しい鍵による署名 |
| 2 | VERIFY | sender | 空 | デフォルトコードによる承認 |
| 3 | SENDER | KEYSTORE | setSigners([row]) | キーストアに新しい鍵の行を保存 |
| 4 | SENDER | sender | SET_DELEGATE_SELECTOR, DEFAULT_ACCOUNT, 新しい公開鍵 | アカウントが `0xef0101 || DEFAULT_ACCOUNT` に変化 |

両方の鍵がトランザクションの署名ハッシュに署名し、そのハッシュはすべてのフレームをカバーします。フレーム3は、アカウントからキーストアへの通常の呼び出しであり、新しい鍵のバリデーターとして leanSPHINCS を指定する行を書き込みます。フレーム4は、古い鍵が署名したことを確認し、その行を読み取り、新しい鍵も署名したことを確認した上で、委任を書き込みます。

新しい鍵の署名は所有証明（Proof of possession）です。ウォレットに委任する場合はこれは任意であり、要求するかどうかはウォレット次第です。デフォルトコードではこれが必須とされるため、ユーザーが署名できない鍵へ移行することはできません。

フレーム3と4はアトミックなバッチであるため、もし委任が失敗した場合、行の書き込みも一緒にロールバックされます。ユーザーが ECDSA を無効化した後に鍵が書き込まれる前にガス欠を起こし、アカウントが永久にロックされてしまうというリスクはありません。

これ以降、通常のトランザクションは次のようになります：

| # | モード | ターゲット | データ | 実行内容 |
| --- | --- | --- | --- | --- |
| 0 | PROOF | LEANSPHINCS_VERIFIER | 公開鍵, 署名 | 新しい鍵による署名 |
| 1 | VERIFY | sender | 公開鍵 | デフォルトコードがクレームを検証し承認 |
| 2 | SENDER | 任意のターゲット | | 送信者の呼び出し |

`VERIFY` フレームで鍵を指定します。デフォルトコードはそれをハッシュ化し、キーストアからその鍵に対応するアカウントの行（1つのストレージスロット）を読み取り、その行に記載されたバリデーターでクレームを検証します。

ウォレットへの移行も同様の仕組みで行われます。フレーム3はウォレットのアドレスを指定した set-delegate であり、フレーム4はウォレットをセットアップするためにウォレットを呼び出します（EIP の [例1c](https://eips.ethereum.org/EIPS/eip-8141#example-1c-moving-an-account-without-code-to-a-wallet) を参照）。新しい鍵による署名が必要かどうかはウォレットの判断に委ねられます。

## 新規アカウントは ECDSA をスキップする

新規ユーザーには移行元の古い鍵がありません。彼らのアカウントは `CREATE2` によって作成され、その初期化コード（initcode）は2つの処理を行います：

```
# 初期化コード、新しいアドレスで一度だけ実行される
KEYSTORE.setSigners([Signer(keccak256(pubkey), 0, LEANSPHINCS_VERIFIER)])   # id, 設定 (0 = フルキー), バリデーター
SETSELFDELEGATE(DEFAULT_ACCOUNT)
```

`SETSELFDELEGATE` は、新しいアカウントに `0xef0101 || DEFAULT_ACCOUNT` をコードとして付与します。

アドレスは `keccak256(0xff || factory || salt || keccak256(initcode))[12:]` となり、[EIP-7997](https://eips.ethereum.org/EIPS/eip-7997) ファクトリーを使用します。アドレスは初期化コードにコミットされ、初期化コードには公開鍵が含まれているため、他の鍵を使ってこのアドレスを作成することはできません。ユーザーはオフチェーンでアドレスを計算し、何もデプロイされる前に資金を受け取ることも可能です。

| # | モード | ターゲット | データ | 実行内容 |
| --- | --- | --- | --- | --- |
| 0 | PROOF | LEANSPHINCS_VERIFIER | 公開鍵, 署名 | 鍵による署名 |
| 1 | DEFAULT | factory | salt, initcode | アカウントが作成される |
| 2 | VERIFY | sender | 公開鍵 | デフォルトコードがクレームを検証し承認 |
| 3 | SENDER | 任意のターゲット | | 送信者の呼び出し |

`DEFAULT` フレームは承認を必要としない呼び出しであるため、誰でもフレーム1を送信できます。これは問題ありません。なぜなら、このアドレスでこの初期化コードを実行することしかできないためです。アカウントは自身の作成費用を自分で支払うため、事前にいくらかの ETH が必要になります。

ウォレットを使う場合も同様です。初期化コードで鍵をセットアップし、最後に `SETSELFDELEGATE(wallet)` で終了します。

## 移行後の `ecRecover` の利用

[EIP-8151](https://eips.ethereum.org/EIPS/eip-8151) により、移行済みのアカウントに対して `ecRecover` は何も返さなくなります。これは意図的な挙動であり、破損した鍵による `permit` などの機能を保護するためのものですが、同時に旧式の署名が機能しなくなることを意味します。これに代わるものは、コントラクトがどのように署名をチェックするかによって異なります。

**アカウントに問い合せるコントラクト。** Permit2 や USDC（[ERC-3009](https://eips.ethereum.org/EIPS/eip-3009) の `permit` や `transferWithAuthorization` を使用）は、まず署名者にコードがあるかどうかを確認します。移行済みのアカウントには23バイトのコードが存在するため、これらは `ecRecover` をスキップし、アカウントに対して `isValidSignature`（[ERC-1271](https://eips.ethereum.org/EIPS/eip-1271)）を呼び出します。ウォレット側はこれに直接応答します。例えば、同じトランザクション内の `PROOF` フレームがそのメッセージに対するアカウントの鍵の署名を証明していることを `HASCLAIM` で確認して応答します。

**`ecRecover` しか知らないコントラクト。** 多くの `permit` の実装（[ERC-2612](https://eips.ethereum.org/EIPS/eip-2612)）や、固定オーナーを持つマルチシグなどはこのタイプです。これらは変更できないため、バウチング（Vouching）でカバーします。

[EIP-8565](https://eips.ethereum.org/EIPS/eip-8565) は、バウチング用のストレージに書き込む `VOUCH` オペコードを追加します。移行済みのアカウントに対して `ecRecover` が処理を放棄する前に、呼び出し時に渡された正確な `(hash, v, r, s)` から導出されたキーを使用して、そのアカウントのバウチングストレージを確認します。そこに非ゼロの値が存在する場合、従来通りアドレスを返します。アカウント自身のコードのみがそこに書き込むことができ、`ecRecover` 以外はそれを読み取ることができず、トランザクションが終了すると消去されます。ウォレットでは、これは次のような形になります（簡略化）：

```
def vouchAndCall(hash, v, r, s, target, data):
    require(CALLER == ADDRESS)
    key = keccak256(hash || v || r || s)
    VOUCH(key, 1)
    ok = CALL(target, data)
    VOUCH(key, 0)
    require(ok)
```

ユーザーは引き続き古い ECDSA 鍵で署名できますが、呼び出しを承認するのはトランザクション上の耐量子署名です。バウチはトランザクションの終了時まで（フレームをまたいで）持続するため、ウォレットは呼び出し直後にそれをクリアできます。バウチが設定されている間は、その署名で要求するすべての人に対して `ecRecover` がアドレスを返します。

**デフォルトコードは両方を行う。** 計画としては、コントラクトがアカウントを呼び出した際には `isValidSignature`（[ERC-1271](https://eips.ethereum.org/EIPS/eip-1271)）に応答し、アカウント自身のトランザクション内およびアカウントが呼び出された時の両方でバウチできるようにすることです。これにより、`permit`、[ERC-3009](https://eips.ethereum.org/EIPS/eip-3009) および同様の機能が動作し続けます。

## デフォルトコードの動作

デフォルトコードはシンプルに保つことができます。なぜなら、`SENDER` フレームはターゲットを直接呼び出し、バッチ処理は単にフレームが増えるだけであり、プロトコルがノンスと手数料の支払いを処理するためです。`execute` もノンスのロジックも署名パースも不要であり、残るは以下の4つの処理となります。

以下の内容は、現時点ではこれらに対する PR（プルリクエスト）が存在しないため、スケッチ（概略）となります。

まず、アカウントの鍵のいずれかがメッセージに署名したかどうかをチェックするヘルパーです：

```
def proven(key, msg):
    verifier = KEYSTORE.row(ADDRESS, key).verifier   # 1つのストレージスロット
    return HASCLAIM(verifier, key, msg)              # PROOF フレームがその鍵による署名を証明したか
```

**検証（Validating）** は `VERIFY` フレーム内で実行され、そこで鍵を指定します：

```
def validate(key):
    require(proven(key, sig_hash))
    APPROVE(allowed_scope)   # このフレームが承認できるもの
```

後続のすべての `SENDER` フレームの承認を解除するため、クレームは署名ハッシュに対して行われる必要があります。バリデーターはアカウント自身の行から取得され、トランザクションからは取得されません。なぜなら、何でも受け入れるバリデーターを誰でもデプロイできてしまうためです。まだ移行していない EOA は鍵を指定せず、自身のgetAddressを用いた ECDSA チェックを受けます。

**移行とアップグレード（Migrating and upgrading）** は同じ呼び出しであり、アカウントから自身への `SENDER` フレームです：

```
def setDelegate(delegate, key):
    if code == 0xef0101 || DEFAULT_ACCOUNT:     # アップグレード: デフォルトコード -> ウォレット
        require(proven(key, sig_hash))
    else:                                       # 移行: EOA -> デフォルトコード or ウォレット
        require(HASCLAIM(SECP256K1_VERIFIER, ADDRESS, sig_hash))
        if delegate == DEFAULT_ACCOUNT:
            require(proven(key, sig_hash))      # 新しい鍵による署名も必須
    code = 0xef0101 || delegate
```

移行は前述のトランザクションのフレーム4であり、アップグレードは後からアカウントをデフォルトコードからウォレットへ移行する際に使用されます。鍵はキーストアに維持され、新しいコードは次のフレームから有効になるため、ウォレットをセットアップする呼び出しとアップグレードをバッチ処理できます。

**バウチング（Vouching）** は、1つの署名に対して `ecRecover` がアカウントのアドレスを返すようにします：

```
def vouch(hash, v, r, s, key):
    id = keccak256(hash || v || r || s)
    if CALLER != ADDRESS:                # 第三者（リレイヤーなど）から呼び出された場合
        require(proven(key, id))         # 鍵がまさにこの入力に署名したこと
    VOUCH(id, 1)
```

送信者として、アカウントは `SENDER` フレームで自身を呼び出します。そのフレームは `validate` による承認の後にのみ実行されるため、トランザクション上の耐量子署名が承認となります。リレイヤーが `permit` を提出する場合など、他の誰かがアカウントを呼び出す場合、そのトランザクションにはアカウントの鍵がこの正確な入力に署名したことを示す `PROOF` フレームが含まれている必要があります。どちらの場合も、バウチは後続のフレームのために存在し、トランザクションが終了すると消去されます。

**`isValidSignature`** は [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271) を実行できるコントラクトに応答します：

```
def isValidSignature(hash, signature):   # signature で鍵を指定
    return MAGIC if proven(signature, hash) else FAIL
```

コントラクトが渡す署名バイト列は単に鍵を指定するものです。実際の署名は同じトランザクションの `PROOF` フレーム内に存在するため、その証明を伴うフレームトランザクション内であれば動作します。

## 署名のサイズ

耐量子化の代償はサイズです。leanSPHINCS 署名は約 6.7 kB ですが、フレームトランザクションとしての通常の ECDSA 送金は約 260 バイトです。

署名ハッシュは証明のクレームとその長さをカバーしますが、そのバイト列はカバーせず、他のフレームが証明を読み取ることもできません。したがって、クレームが成立していることを他の何かが示している限り、証明はトランザクションから省くことができます。[EIP-8288](https://eips.ethereum.org/EIPS/eip-8288) はブロックごとに1つの再帰的 STARK を用いてこれを実現しますが、現在のドラフトは独自のフレームタイプを使用しており、まだ証明フレームとは統合されていません。

その EIP は [Hegota](https://forkcast.org/upgrade/hegota/) には間に合いませんが、その直後、おそらく I\* での早期実装が計画されています。

*7件の投稿 - 6名の参加者*

[トピック全体を読む](https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495)
