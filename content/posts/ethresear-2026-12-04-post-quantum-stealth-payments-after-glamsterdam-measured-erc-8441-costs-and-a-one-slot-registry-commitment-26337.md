---
title: Glamsterdam後のポスト量子ステルス決済：測定されたERC-8441のコストと1スロットのレジストリコミットメント
original_title: >-
  Post-quantum stealth payments after Glamsterdam: measured ERC-8441 costs and a
  one-slot registry commitment
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337
author: siriusthemaster
date: '2026-12-04'
category: Privacy
tags:
  - privacy
  - erc
  - cryptography
  - post-quantum
  - execution-layer
  - gas
  - scaling
topic_id: '26337'
translated_at: '2026-12-05'
translator: gemini-2.5-flash
---

> [!note] 原文
> [Post-quantum stealth payments after Glamsterdam: measured ERC-8441 costs and a one-slot registry commitment](https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337) — siriusthemaster (2026-12-04)

# グラムステルダム (Glamsterdam) 後のポスト量子ステルス決済：測定された[[glossary/ERC-8441|ERC-8441]]のコストと1スロットのレジストリコミットメント

**TL;DR**

-   Sepolia、プレ・グラムステルダム価格のイーサリアム[[glossary/mainnet|メインネット]]、およびメインネットのAnvilフォーク上で、同じカノニカルなアNOUNCERおよびレジストリを対象に、完全な [[glossary/ERC-8441|ERC-8441]] フロー（[[glossary/ERC-5564|ERC-5564]] `schemeId` 3：登録、アナウンス、支払い、スキャン、スイープ）を測定した。
-   メインネットはまだ [[glossary/EIP-8037|EIP-8037]] を実行していない。Sepoliaでは10月6日のグラムステルダム有効化以降これ稼働している。これに基づき、スキーム3の登録コストは4.7倍に増加し（メインネットの現行964,761からSepoliaの4,563,569ガスへ）、新規ステルスEOAへの最初の支払いは9.7倍に増加する（21,000から204,600ガスへ）。本日のSepoliaの数値、およびフォーク後にメインネットで同じ4ステップを実行した場合の489万ガスの予測値は、ポスト・グラムステルダムのメインネットでその実行が繰り返されるまでのプレビューに留まる。
-   グラムステルダムの下では、支払いごとのポスト量子プレミアムはコールデータフロアにおけるML-KEM暗号文そのものである：64 x 1088 = 69,632ガス。支払いごとのより大きなコストは、現在ではワンタイムアカウントの作成に起因しており、そのコストはスキームに依存しない。
-   測定結果に基づく提案：`keccak256(meta-address)` を1つのスロットに保存し、1250バイトをログに載せる。これにより、グラムステルダム下でのコストは159,647ガスとなり、`registerKeys` と比べて28.6倍安く、本日の場合は77,763ガスとなる。
-   EFのPQ（ポスト量子）開発への質問：計画されているPQ鍵レジストリには、アカウントのKEM鍵へのコミットメントも含めるべきか？

## セットアップ

コントラクト：[アナウンサー](https://etherscan.io/address/0x55649E01B5Df198D18D95b5cc5051630cfD45564) `0x5564…5564` と[レジストリ](https://etherscan.io/address/0x6538E6bf4B0eBd30A8Ea093027Ac2422ce5d6538) `0x6538…6538`。両方ともメインネットにデプロイされている。アナウンサーのランタイムは、メインネットとSepoliaでバイト単位で同一である。レジストリの違いはわずか35バイトのみ、すなわちチェーンIDとキャッシュされた [[glossary/EIP-712-attestation-profile|EIP-712]] ドメインセパレータである。

-   **Sepolia（グラムステルダム）：** 2026年12月4日の4つの実際のトランザクション（比較表に記載）。
-   **本日のメインネット（プレ・グラムステルダム）：** 同じスキーム3のフロー、同じく2026年12月4日、ブロック 26,557,666 から 26,557,690。アナウンスログの受信者スキャンにより、ワンタイムキーが18.5ミリ秒で復元された。

| ステップ | gasUsed | トランザクション |
| --- | --- | --- |
| registerKeys(3, meta), 1250 B | 964,761 | 0x7ef94d32… |
| ネイティブトークンメタデータ付き announce(3, …) | 70,400 | 0xecb6761d… |
| 新規ステルスEOAへの 0.001 ETH の支払い | 21,000 | 0x15301aaa… |
| そのEOAから既存アカウントへのスイープ | 21,000 | 0x50c29fe8… |
| 合計 | 1,077,161 |  |

合計値は、ランダムキーおよび暗号文内のゼロバイトがゼロである場合に、先のメインネットフォークで測定された1,077,215ガスを54ガス下回る。

-   **メインネットフォーク（残りの比較用）：** メインネットブロック 26,557,484 からフォークした Anvil 1.9.0（新規アカウントを使用）。3つのチェックにより、このブロックおよび上記のライブ実行がプレ・グラムステルダムのルールで動作していることが示されている：
    -   最新のヘッダーに[[glossary/Runtime-block-level-access-lists|ブロックアクセスリスト]]がない；
    -   ライブメインネット上の `eth_estimateGas` は、新規アドレスへの転送に対して21,000を返すのに対し、Sepoliaでは204,600である；
    -   ライブメインネット上の `registerKeys(3, …)` の読み取り専用 `eth_estimateGas` は、見積もりの誤差範囲内でフォークの測定結果と一致する。
-   **ローカルでのSepoliaと同じルール：** チェーンID 11155111 およびカニニカルなランタイムバイトコードを使用する Anvil。このセットアップにより、ライブの Sepolia での `announce`、支払い、およびスイープが正確に再現される。また、`registerKeys` も60ガス以内で再現される（4,563,509 に対し 4,563,509。差分は1バイトあたり12ガスのコールデータゼロバイト5個分）。

グラムステルダムのメインネット予定日は確定していない。[EFのアナウンス](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)では、Hoodiが12月15日に予定されている。12月3日のACDEコールにおいて、開発者らはHoodiの成否を条件として、メインネットの予定日を2027年1月26日と仮置きした。

## 本日のメインネット vs グラムステルダム

| ステップ | 本日のメインネット | グラムステルダム | 比率 |
| --- | --- | --- | --- |
| registerKeys(3, meta), 1250 B, 初回書き込み | 964,761 (tx) | 4,563,569 (tx) | 4.73x |
| registerKeys(1, meta), 66 B, 初回書き込み | 115,310 | 461,090 | 4.00x |
| ネイティブトークンメタデータ付き announce(3, …) | 70,400 (tx) | 105,368 (tx) | 1.49x |
| ネイティブトークンメタデータ付き announce(1, …) | 29,145 | 35,736 | 1.23x |
| 新規ステルスEOAへの最初の支払い | 21,000 (tx) | 204,600 (tx) | 9.74x |
| 既存アカウントへのスイープ | 21,000 (tx) | 21,000 (tx) | 1.00x |
| 支払いごと、スキーム3（announce + 資金供給 + スイープ） | 112,400 | 330,968 | 2.94x |

すべての数値はトランザクションレシートからの `gasUsed` である。メインネットの列において、スキーム3の登録、アナウンス、支払い、およびスイープは上記の表にあるライブのメインネットトランザクションである。その他のメインネットの行は、ブロック 26,557,484 のフォークからのものである。グラムステルダムの列において、リンク付きの行はライブの Sepolia トランザクションであり、残りは Sepolia ルールを用いたローカルのセットアップから取得されている。グラムステルダムのメインネット合計（これら4つのステップで4,894,537ガス）は依然として予測値であり、フォーク後に再度測定される予定である。スキーム3の数値は、ランダムキーおよび暗号文内のゼロバイトの数（[[glossary/EIP-7623|EIP-7623]]のフロアでゼロバイトあたり30ガス）により、実行ごとに数百ガスの変動がある。ERCのコストセクションでは 964,737 と報告されており、メインネットのスキーム1および34バイトのアナウンスの数値は ERC と完全に一致している（115,310 および 28,313）。

## ガスの行方

**登録（Registration）。** [[glossary/ERC-6538|ERC-6538]]はメタアドレスを `bytes` として保存する：40個のデータスロットと1個長さを表すスロットであり、1250バイトに対して合計41個の新期スロットとなる。[[glossary/EIP-8037|EIP-8037]]は、新期スロットの価格を `64 x CPSB = 97,920` [[glossary/State-gas|ステートガス]]と定めている。41個の新期スロットのコストは 4,014,720 ガスであり、これは Sepolia トランザクション全体の 88% に相当する。現在、新期スロットのコストは2万ガスにコールドアクセス費用が加わったものであり、ストレージがすでに大部分を占めているが、[[glossary/EIP-8037|EIP-8037]]はそれをさらに倍増させる。

**アナウンス（Announcement）。** グラムステルダムの下では、筆者が測定したすべての `announce` は正確にコールデータフロアに位置している：`15,000 + 64 x calldata_bytes`。15,000は[[glossary/EIP-2780|EIP-2780]]のベース費用にコールドな受信者アクセスを加えたものであり、バイトあたりの64は[[glossary/EIP-7976|EIP-7976]]によるものである。例えば、1412バイトの場合は 105,368、324バイトの場合は 35,736 となる。スキーム3のコールデータはスキーム1を正確に1088バイトの暗号文の分だけ上回るため、支払いごとのプレミアムは `64 x 1088 = 69,632` ガスとなる。本日のスキーム3のアナウンスは [[glossary/EIP-7623|EIP-7623]] のフロア（`21,000 + 10 x tokens`）に位置し、スキーム1は標準レートを支払う（ERCが指摘している通り）。したがって、ERCにおける2.45倍という比率（ビュータグのみ）は、グラムステルダム下では3.07倍になり（103,320対33,688）、トークンメタデータを伴う2.49倍は2.95倍になる。

**資金供給（Funding）。** アカウントを作成するバリュートランスファーでは、21,000ガスに加えて `120 x CPSB = 183,600` ステートガスが課される。これは、どのスキームであれ、これまでに使用されたことのないすべてのステルスアドレスに適用される。グラムステルダムの下では、支払いごとのPQ暗号文はスキーム3の合計の21%を占める（330,968中の69,632）。本日はそれが37%である（112,400中の41,255）。

## 提案：メタアドレスへの1スロットのコミットメント

456万ガスというコストは、送信者しか読み取らない1184バイトの `ek` に対するストレージの請求である。送信者は、状態からバイトを読み取る代わりに、ハッシュに対してバイトを検証することができる。

```solidity
// Sketch, not audited. Same keying as ERC-6538.
interface IERC6538Commitments {
    event StealthMetaAddressCommitted(
        address indexed registrant, uint256 indexed schemeId,
        bytes32 indexed commitment, bytes stealthMetaAddress);

    // Stores keccak256(stealthMetaAddress) in one slot and emits the bytes in the log.
    function commitKeys(uint256 schemeId, bytes calldata stealthMetaAddress) external;

    // Stores only the hash; the bytes are published elsewhere.
    function commitHash(uint256 schemeId, bytes32 commitment) external;

    function commitmentOf(address registrant, uint256 schemeId) external view returns (bytes32);
}
```

送信者は `commitmentOf(R, 3)` を読み取り、ログ、受信者のウォレットサーバー、[[glossary/Decentralized-Identifiers|ENS]]レコード、[[glossary/Data-Availability|IPFS]]、または支払いリクエストなど、任意のソースから1250バイトを取得する。`keccak256(bytes)` が一致し、[[glossary/ERC-8441|ERC-8441]]の ML-KEM `ek` チェックが通過する場合にのみ、それらを受け入れる。この場合、ソースへの信頼は不要となる。また、Keccakは、PQ時代のイーサリアムに対して1つのハッシュファミリーを推奨するEFの[方針](https://blog.ethereum.org/2026/11/24/pqai-1)とも一致している。

新規登録者による初回書き込みとして測定された結果（テスト内ではコミットメント行がログを経由してラウンドトリップする）：

| オプション | 本日のメインネット | グラムステルダム |
| --- | --- | --- |
| registerKeys(3, 1250 B) （現行通り） | 964,761 | 4,563,569 |
| コントラクトコードとしてのメタアドレス（SSTORE2スタイル） | 323,629 | 2,142,263 |
| 既存の registerKeys を経由する32バイトのハッシュ（新期コントラクトなし） | 69,795 | 239,735 |
| commitKeys：ハッシュを1スロットに、バイトをログに | 77,763 | 159,647 |
| commitHash：ハッシュのみ | 46,649 | 128,581 |
| コミットメントコントラクトのデプロイ（初回のみ） | 203,351 | 1,281,103 |

トレードオフ：

-   **ログの保持（Log retention）。** 履歴の有効期限切れ（[[glossary/EIP-4444|EIP-4444]]）の下ではログは永続的なストレージではないため、受信者は再パブリッシュしなければならない可能性がある。バイトはコンテンツアドレシングされ、再コミットのコストは1スロット分である。
-   **新期コントラクトなし（No new contract）。** 既存のレジストリは、別途合意された `schemeId` のもとで32バイトのコミットメントを保持することができ、これにより [[glossary/ERC-8441|ERC-8441]] の「新期コントラクト不要」という特性を239,735ガスで維持できる。32バイトが切り詰められたメタアドレスとして誤読されないための規約が必要となる。
-   **コードストレージ（Code storage）。** バイトをコードとして保存する方法では、[[glossary/EIP-8037|EIP-8037]]がバイトあたりの `CPSB` でコードに価格を設定しているため、コストを大まかに半分にしか減らせない。

## スフィンド（spend）は secp256k1にとどまる

スキーム3はディスカバリー（発見）を保護するものであり、スピンド（支出）の権限を保護するものではない。それは意図的なものであり、筆者は今でもそれが最初の正しいステップであったと考えている。ワンタイムの出力を後からPQで支出可能にするということは、アカウントがコードを持つことを意味する：すなわち、ハッシュベース署名を持つ [[glossary/EIP-8141|EIP-8141]] `VERIFY` フレーム、あるいはデリゲーションである。資金供給された新規ステルスEOAによる自己スポンサー型 [[glossary/EIP-7702|EIP-7702]] デリゲーションを測定した結果：

-   本日は 36,800 ガス；
-   グラムステルダムの下では 58,006 ガス。

[[glossary/EIP-8037|EIP-8037]] の下では、このような出力はそれぞれ、PQ検証ガスの発生前に、存在するためだけに最低 204,600 ガスに加えデリゲーションのコストがかかる。破綻後の資金回収は別の問題であり、[Leanで形式検証された量子リカバレリ（Quantum Recoverability, Formally Verified in Lean）](https://ethresear.ch/t/quantum-recoverability-formally-verified-in-lean/26324)や、筆者の[ERC-8441出力に関する以前の投稿（earlier post on ERC-8441 outputs）](https://ethresear.ch/t/stealth-addresses-after-secp256k1-falls-payer-clawback-signature-derived-keys-and-a-recovery-statement-for-erc-8441-outputs/26305)で扱われている。

## 質問

[PQAI 0](https://blog.ethereum.org/2026/11/23/pqai-0) はユーザーアカウントをハッシュベース署名へと移行させる。[プロトコルの優先順位（protocol priorities）](https://blog.ethereum.org/2026/09/07/protocol-priorities)では、フェーズ I* においてポスト量子公開鍵レジストリが、フェーズ J において `leanSPHINCS` トランザクションが位置付けられている。ハッシュベース暗号は署名を提供するが、実用的な鍵交換は提供しない。したがって、プライベートな受信には依然として受信者あたり1184バイトの格子ベースKEM鍵が必要であり、[[glossary/ERC-6538|ERC-6538]] を経由すると、その鍵のコストは [[glossary/EIP-8037|EIP-8037]] の下で456万ガスに達する。

**I* の鍵レジストリは署名鍵のみにスコープを限定すべきか、それともアカウントのKEMカプセル化鍵への32バイトのコミットメント（例えば、[[glossary/ERC-6538|ERC-6538]] のようにアドレスと `schemeId` でキーイングされるもの）を保持できるようにすべきか？** もし保持できるのであれば、ステルスディスカバリーに2つ目のステートが重いアプリケーションレベルのレジストリは不要になり、上記のコミットメント設計をそれに置き換えることができる。もし保持できないのであれば、ウォレットが標準とすべき上記の行のどれを採用すべきかについてのガイダンスをいただきたい。

その他の小さなオープンクエスチョン：

1.  [PQAI 0](https://blog.ethereum.org/2026/11/23/pqai-0) におけるハッシュベースの前提への好みがある中で、ECDHとのハイブリッド内における ML-KEM-768 はプライバシーレイヤーにとって許容可能な前提か？ 格子の破綻はスキーム3を本日のECDHに劣化させるだけであり、それ以下にはならない。
2.  新規アカウントあたり 183,600 ガスのステートがかかる中、プライベート受信は1回の支払いにつき1つのアカウントを使用し続けるべきか、あるいは[ネイティブUTXO（native UTXOs）](https://ethresear.ch/t/native-utxos-on-ethereum/25368)で議論されているようにノート（note）の方向へ移行すべきか？

## コンテキストとリンク

-   ライブベンチマーク：[bench.ephemeral.money](https://bench.ephemeral.money)。ブラウザ上で上記のガス数値を用いてスキーム1とスキーム3のタイミングを実行する。
-   ウォレットの対応状況：[pqready.ephemeral.money](https://pqready.ephemeral.money)。[Walletbeat](https://walletbeat.eth.limo/wallet/eip/5564/) によれば、[[glossary/ERC-5564|ERC-5564]] をサポートするソフトウェアウォレットは28個中0個であるため、ウォレットが依存する前であればレジストリのパスはまだ変更可能である。
-   過去のスレッド：
    -   [オープンな課題：ステルスアドレスの改善（Open problem: improving stealth addresses）](https://ethresear.ch/t/open-problem-improving-stealth-addresses/7438)
    -   [実用的なポスト量子ステルスアドレスに向けて（Towards practical post quantum stealth addresses）](https://ethresear.ch/t/towards-practical-post-quantum-stealth-addresses/15437)
    -   [イーサリアムのプライバシーに対するポスト量子脅威（Post-Quantum Threats to Ethereum Privacy）](https://ethresear.ch/t/post-quantum-threats-to-ethereum-privacy/24450)
    -   [ステルスアドレスプロトコルのためのPQ匿名性（PQ anonymity for Stealth Address Protocol）](https://ethresear.ch/t/pq-anonymity-for-stealth-address-protocol/26094)
    -   [量子緊急事態において大多数のユーザーの資金を救うためのハードフォークの方法（How to hard-fork to save most users’ funds in a quantum emergency）](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901)

これは監査されていないリサーチコードであり、1回の Sepolia 実行、プレ・グラムステルダム価格での1回のメインネット実行、およびローカルのフォークに基づくものである。グラムステルダム後のメインネット合計である約489万ガスは依然として予測値であり、フォーク後に再実行される予定である。測定スクリプトは [gist.github.com/siriusthemaster/832b39f8d582d12e127fc776ff47efaa](https://gist.github.com/siriusthemaster/832b39f8d582d12e127fc776ff47efaa) にある。[[glossary/EIP-8037|EIP-8037]] または [[glossary/EIP-2780|EIP-2780]] に対する筆者の解釈の修正は大歓迎である。

Sirius

*1投稿 - 1参加者*

[トピック全文を読む](https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337)
