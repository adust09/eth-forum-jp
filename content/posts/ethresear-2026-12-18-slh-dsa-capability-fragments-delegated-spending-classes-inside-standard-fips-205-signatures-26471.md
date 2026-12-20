---
title: SLH-DSA ケーパビリティ・フラグメント：標準 FIPS 205 署名内に組み込まれた委任型支出クラス
original_title: >-
  SLH-DSA Capability Fragments: delegated spending classes inside standard FIPS
  205 signatures
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/slh-dsa-capability-fragments-delegated-spending-classes-inside-standard-fips-205-signatures/26471
author: bernalli
date: '2026-12-18'
category: Cryptography
tags:
  - cryptography
  - post-quantum
  - signatures
  - smart-contracts
  - eip
  - security
  - research
topic_id: '26471'
translated_at: '2026-12-20'
translator: gemini-2.5-flash
---

> [!note] 原文
> [SLH-DSA Capability Fragments: delegated spending classes inside standard FIPS 205 signatures](https://ethresear.ch/t/slh-dsa-capability-fragments-delegated-spending-classes-inside-standard-fips-205-signatures/26471) — bernalli (2026-12-18)

## 概要

本稿では、単一の [[glossary/SLH-DSA-SHA2-128s|SLH-DSA-SHA2-128s]] 公開鍵の下で、多数のデリゲート（セッションキー、AIエージェント、デバイス）に独立した署名権限を付与する方法について述べる。これにより、以下の特性を実現する：

-   すべてのデリゲート署名は、修正されていないオンチェーン検証者（Verifier）が受け付ける、通常の 7,856 バイトの FIPS 205 署名であること
-   コントラクトが署名自体から、どのデリゲート（「フラグメント」）がそれを生成したかを導出できること
-   どのフラグメントも独自のオンチェーン登録を必要としないこと

このアイディアは、[[glossary/SLH-DSA|SLH-DSA]] の [[glossary/Hypertree|ハイパーツリー]] における1つの [[glossary/XMSS|XMSS]] サブツリーを各デリゲートに割り当て、クラス鍵保持者によって一度だけ証明するというものである。デリゲートは、`H_msg` がその署名を自身のサブツリーにルーティングするまで、署名ランダム化子 `R` をグラインドする。オンチェーンでは、小型のポリシーエグゼキューターが `H_msg` からフラグメントIDを抽出し、フラグメントごとの [[glossary/Async-nonce|非同期Nonce]]、失効ビット、およびクラス共通のネイティブ ETH 予算を適用した上で、既存の検証者を呼び出す。

これはテストネット限定のリサーチ PoC（概念実証）であり、監査は未済であり、委任設定に対する完全なセキュリティ証明もない。セクション4に制約事項を列挙している。タンブリングウィンドウの境界や耐強要性の欠如など、重要な制約もいくつか含まれている。

コード: [`examples/fragments/`](https://github.com/glaux-eth/slh-dsa-verifier/tree/main/examples/fragments) · ガイド: [`docs/CAPABILITY_FRAGMENTS.md`](https://github.com/glaux-eth/slh-dsa-verifier/blob/main/docs/CAPABILITY_FRAGMENTS.md) · テスト: [`test/fragments/`](https://github.com/glaux-eth/slh-dsa-verifier/tree/main/test/fragments) · リファレンス署名者: [`scripts/fragments/`](https://github.com/glaux-eth/slh-dsa-verifier/tree/main/scripts/fragments) · ベクトル: [`vectors/fragments/`](https://github.com/glaux-eth/slh-dsa-verifier/tree/main/vectors/fragments)

## 1\. 出発点：変更のない検証者

ここでの仕組みの基盤となっているのは、以前の[スレッド](https://ethresear.ch/t/26347)で議論した Pure SLH-DSA-SHA2-128s 検証者である [`src/GlauxSlhVerifier.sol`](https://github.com/glaux-eth/slh-dsa-verifier/blob/main/src/GlauxSlhVerifier.sol) である。そのスコープは `v0.1.0` で固定されている：

-   ランタイムは 2,058 バイト、initcode は 2,086 バイト。ランタイムの [[glossary/keccak256-hash|Keccak-256ハッシュ]] は `0xe12f5699…b4207039` である。
-   120 SLOC（ソースコード行数）、インターフェース用に 7 SLOC。
-   ストレージスロットはゼロ。唯一の外部コール先は `0x02` にある SHA-256 プリコンパイルである。
-   エントリーポイントは `verifyPure(bytes,bytes,bytes,bytes)`（セレクター `0x3187b2d4`）であり、32 バイトの鍵、0〜255 バイトのコンテキスト、メッセージ、および 7,856 バイトの署名を受け取る。

フラグメントの作業において検証者は変更されない。フラグメントのテストスイートはテスト時にロックされたランタイムコードハッシュをアサートし、エグゼキューターは呼び出しごとに検証者のコードハッシュを再検証する。

## 2\. 構成

### 2.1 ハイパーツリーの復習

SLH-DSA-SHA2-128s は、n = 16、h = 63、d = 7（つまり h’ = 9）、a = 12、k = 14、w = 16 を使用する。署名のレイアウトは以下の通りである：

| オフセット | 内容 | サイズ |
| --- | --- | --- |
| 0 | R | 16 B |
| 16 | FORS 署名、14 ツリー × (16 + 12·16) B | 2,912 B |
| 2,928 + 704·L | レイヤー L = 0…6 の XMSS 署名 (35 WOTS+ チェーン + 9 認証ノード、各 16 B) | 各 704 B |

`H_msg(R, PK.seed, PK.root, M')` は、FORS メッセージダイジェスト、54 ビットの `idx_tree`、および 9 ビットの `idx_leaf` を生成する。レイヤー 0 は FORS 公開鍵に署名する。レイヤー 6 のルートは `PK.root` である。

### 2.2 フラグメント

レイヤー `j` を固定する。アドレス `t` におけるレイヤー `j` の XMSS ツリーは、上位 `s_j = 54 − 9j` ビットが `t` と等しいすべての `idx_tree` の上方に位置する。次のように定義する：

```
fragmentId = idx_tree >> 9j
```

この PoC は 2 つのレイヤーをサポートしている：

| レイヤー j | プレフィックス s_j | クラスあたりのフラグメント数 | すべての署名に含まれる上位チェーン |
| --- | --- | --- | --- |
| 5 | 9 ビット | 512 | 704 B |
| 4 | 18 ビット | 262,144 | 1,408 B |

各レイヤーは独自のクラス鍵ペアを使用するため、`j = 4` のエグゼキューターが `j = 5` の署名を受け入れることは決してない。テストスイートはこれをチェックする。

### 2.3 発行（オフチェーン、フラグメントごとに1回）

1.  デリゲートは、クラスの公開 `PK.seed` の下で独自の `SK.seed_f` と `SK.prf_f` を生成する。そして、アドレス `fragmentId` におけるレイヤー `j` ツリーのルートを計算する。
2.  発行者は、レイヤー `j + 1` の親 WOTS+ リーフを用いてそのルートに一度署名する。そして上位認証チェーン、すなわちレイヤー `j+1 … 6` の XMSS 署名を返す（合計 `704 · (6 − j)` バイト）。
3.  発行者は `SK.seed` を決してエクスポートせず、同一のフラグメントIDに対する2回目の証明を拒否する。

これが機能するのは、SLH-DSA の検証においてツリーの鍵がどのように導出されたかが決してチェックされないためである。検証されるのは、認証パスが `PK.root` に到達しているかどうかのみである。発行者のレイヤー `j+1` の WOTS+ 鍵によってルートが署名された、デリゲート生成によるサブツリーは、`SK.seed` から導出されたツリーと全く同様に `PK.root` につながる。

### 2.4 デリゲート署名

フレーム化されたメッセージ `M' = 0x00 || len(ctx) || ctx || M` に対し、デリゲートはキー付き候補を評価する：

```
R_i = PRF_msg(SK.prf_f, addrnd_i, M'),   addrnd_i = HMAC(addrnd_key, "glaux/fragment/addrnd" || i)
```

`idx_tree >> 9j == fragmentId` となる最初の候補を受け入れる。次に、自身のシードで FORS およびレイヤー `0 … j` に署名し、証明された上位チェーンを付加する。結果として得られるのは、クラス公開鍵の下での標準的な署名である。一様に分布する候補は確率 `2^-s_j` で指定されたフラグメントに着地するため、期待される探索回数は `j = 5` の場合は 512 候補、`j = 4` の場合は 262,144 候補となる。

### 2.5 オンチェーンエグゼキューター

[`SlhFragmentPolicyExecutor`](https://github.com/glaux-eth/slh-dsa-verifier/blob/main/examples/fragments/SlhFragmentPolicyExecutor.sol) は構築時に設定され、その後再設定することはできない。以下をピン留めする：

-   検証者とそのコードハッシュ
-   クラス鍵 `pkCap` および `fixedLayerJ ∈ {4, 5}`
-   コントローラー `account`
-   オプショナルな `pqRoot()` のピン留めと、オプショナルな強要コミットメント
-   クラスポリシー：`maxPerCallValue`、`periodBudget`、`periodSeconds`

署名されたリクエストは以下の通りである：

```
abi.encodePacked(block.chainid, address(this), nonce, to, value, tag, data)
```

コンテキスト `glaux.slh-capability-fragment.v1` を使用する。フラグメントの抽出では、`H_msg` の最初の MGF1 ブロックを再計算し、シフトを行う：

```
bytes32 inner  = sha256(abi.encodePacked(r, pkCap, bytes1(0x00), uint8(ctx.length), ctx, message));
bytes32 digest = sha256(abi.encodePacked(r, bytes16(pkCap), inner, bytes4(0)));
idxTree    = (uint256(digest) >> 32) & ((1 << 54) - 1);
fragmentId = idxTree >> (9 * fixedLayerJ);
```

`executeFragment` は以下のステップを順番に実行する：

1.  `pqRoot` のピン留めをチェックする。
2.  検証者のコードハッシュを再チェックする。
3.  `fragmentId` を抽出する。
4.  フラグメントごとの非同期Nonceをチェックする。
5.  失効ビットをチェックする。
6.  `verifyPure` を呼び出す。`false` が返された場合、エグゼキューターはリバートする。
7.  非同期Nonceを消費する。
8.  分岐：
    -   リクエストが強要リクエストであるか、またはエグゼキューターが凍結されている場合は、サイレントパスをとる。
    -   それ以外の場合は、宛先をチェックし、コールごとの上限と期間予算を適用し、宛先を呼び出し、その呼び出しが失敗した場合はすべてをリバートする。

ステップ 3〜5 は検証前にフラグメントIDを使用する。これにより不正なリクエストが安価に失敗するようになるだけである。その後の失敗はトランザクション全体をリバートするため、IDが状態に影響を与えるのは `verifyPure` が署名を受け入れた後のみである。

## 3\. 測定値

すべての数値はコミットされたガステストに由来する。トランザクション固有のガスおよびコールデータ費用は除外されている。プローブコントラクトは、引数のエンコーディングやコールオーバーヘッドを含め、新しいコールフレームからの各外部コールを測定する。

| 測定項目 | プラハ (Prague) (ウォーム) | 大阪 (Osaka) (独立、コールド) |
| --- | --- | --- |
| verifyPure, ベクトル A (j=5) | 856,821 | 856,821 |
| verifyPure, ベクトル D (j=4) | 791,036 | 793,536 |
| fragmentOf, スタンドアロンコール, A | 5,775 | 8,275 |
| executeFragment, 初回支出, A | 946,291 | 955,291 |
| フラグメントテストスイート | 21/21 | 21/21 |

`executeFragment` の数値の条件：

-   A が空のコールデータで 1 ETH を支出する。
-   非同期Nonceが 0 から 1 に進み、`periodSpent` がゼロから始まるため、テストは初回ストレージ書き込みのコストを支払う。
-   受信者がコールドである。
-   `pqRoot` のピン留めと強要コミットメントの両方が無効化されている。

プラハでは、テスト内の早期の呼び出しによって検証者とエグゼキューターがすでに温められている（ウォーム状態）。独立した大阪のプロファイルの下では、各呼び出しはコールドから開始する。`--isolate` を付けてプラハを再実行すると、大阪の4つのガス数値すべてが再現される。スタンドアロンの `fragmentOf` の数値にはコールオーバーヘッドが含まれているため、`executeFragment` 内での追加の抽出コストそのものではない。

両方のプロファイルは検証者をプラハ向けにコンパイルし、同一のバイトコードを生成する。実際にどのハードフォークがテストを実行しているかを確認するため、スイートは `CLZ(1)` を実行する：この呼び出しはプラハでは失敗し、大阪では 255 を返す。

コミットされたベクトルの探索作業（候補数は決定論的である；時間は標準ライブラリの Python ジェネレーターの1回の実行から得られたもので、探索のみをカバーする）：

| ベクトル | 役割 | j | プレフィックス | 候補数 | 探索時間 |
| --- | --- | --- | --- | --- | --- |
| A | 通常の支出 | 5 | 9 ビット | 991 | 0.003 秒 |
| B | A の兄弟 | 5 | 9 ビット | 646 | 0.002 秒 |
| C | 強要 | 5 | 9 ビット | 169 | 0.001 秒 |
| D | 別個のクラス | 4 | 18 ビット | 138,607 | 0.462 秒 |

正確性の証拠：

-   Python のリファレンス検証者は、NIST ACVP Pure SLH-DSA-SHA2-128s グループの 14/14 の判定結果と一致している。これらはサンプルに過ぎず、FIPS 認証は帯びていない。
-   Python および EVM 検証者は、4つの陽性ベクトルすべてを受け付ける。
-   両方の検証者は、5/5 の陰性コントロールを拒否する：
    -   `crossFragmentSplice`: A の下位レイヤーと B の上位チェーンを組み合わせたもの
    -   `ungroundRandomizer`: `idx_tree` が A のプレフィックスの外側にある、正当なキー付き `R`
    -   `forsMutation`: FORS 署名内で 1 バイトを変更したもの
    -   `lowerXmssMutation`: デリゲートの下位 XMSS レイヤー内で 1 バイトを変更したもの
    -   `wrongContext`: 別のコンテキストのもとで提示された A の正確な署名

## 4\. 制約事項

### 4.1 直接発行のみ

従属的な委任は禁止されており、v1 のスコープ外である。フラグメント保持者はサブフラグメントを証明できない。エグゼキューターは厳密に1つのクラス鍵と1つのレイヤーをピン留めする。

### 4.2 コントラクトが強制できない発行者の義務

-   クラス鍵は通常の SLH-DSA 署名を決して生成してはならない。通常の署名は、すでにフラグメントのルートを証明した親 WOTS+ リーフを再利用する可能性がある。
-   各フラグメントIDは、発行者の再起動をまたぐ場合も含め、1回だけ証明されなければならない。この PoC では、発行されたIDをメモリ内のみで追跡している。

### 4.3 FORS バインディング、グラインドコスト、および集中

`H_msg` は、`R`、公開鍵、およびフレーム化されたリクエストから、FORS ダイジェストならびにツリーおよびリーフの座標の両方を導出する。検証はそれらの座標で FORS 公開鍵を再構築し、ハイパーツリーを通じてそれを認証する。したがって、一致するプレフィックス単体では何も承認しない。

グラインドコストは使用可能なレイヤーを制限する。期待される探索は `2^s_j` 候補であり、設計が独立したダイジェストビットを 1 つ固定する場合は `2^(s_j+1)` となる。`j = 4` より 1 レイヤー下ると、9 つのプレフィックスビットが追加され、期待される作業量が 512 倍になる。これにより、ここで探索された実用的な範囲は `j ∈ {4, 5}` となる。

また、定量化していない FORS に関する懸念もある。フラグメントの署名はすべて、自身のサブツリー配下の FORS インスタンス（`idx_tree` の `2^(54 − s_j)` 値 × `2^9` リーフ = `2^(63 − s_j)` インスタンス）の中に着地する。これは、フルキーの `2^63` と比較して、`j = 5` の場合は `2^54`、 পশ্চিমে `j = 4` の場合は `2^45` である。FORS 再利用の観点から、フラグメントはより小さな鍵のように振る舞う。私はこれを、提示できるバウンドとしてではなく、オープンな項目として扱っている。

### 4.4 登録ゼロはストレージゼロを意味しない

「登録ゼロ」とは、フラグメントごとの登録や登録トランザクションがないことを意味する。エグゼキューターは依然として状態を保持する：

-   フラグメントごとの `fragmentNonce`
-   失効ビットマップ
-   `periodStart`、`periodSpent`、`frozen`
-   オプショナルな `pinnedPqRoot`

フラグメントの初回支出はその nonce スロットに書き込みを行う。ポリシーはクラスごとにしか設定できない。すべてのフラグメントがコールごとの上限と期間予算を共有するため、コールごとの上限に従うことを条件に、1つのフラグメントがクラスの期間予算全体を使用する可能性がある。

### 4.5 タンブリングウィンドウの制限

予算期間はデプロイ時にアンカーされた固定ウィンドウである。ウィンドウの境界をまたぐと、クラスは閉じる直前に1つのウィンドウを使い切り、開いた直後に次のウィンドウを使い切ることで、最大 `2 · periodBudget` まで支出できる。境界テストは、より小さなケースを示している。2 ETH の予算において、A が境界の1秒前に 1 ETH を支出し、B が境界で全額の 2 ETH を支出すると、1秒間に 3 ETH となる。このような急増を制限するには、スライディングウィンドウなどの異なるポリシーが必要となる。

### 4.6 強要による凍結は耐強要性を提供しない

強要リクエストとは、署名された `tag` とフラグメントIDが公開コミットメント `keccak256(abi.encodePacked(tag, fragmentId))` を開示するリクエストである。これはリバートせずにエグゼキューターを凍結する。このリクエストおよびその後のすべての検証済みリクエストは nonce を消費するが、値は移動させない。

これは事情を知る強要者に対して何も保護しない：

-   強要者は署名前に `tag` を選択する。
-   コールデータを持つ者であれば誰でも、ブロードキャスト前に `fragmentOf` でフラグメントIDを計算し、オフラインでコミットメントをチェックできる。
-   `frozen` は公開されており、その効果はコールのシミュレーションやガスの使用量の比較によって確認できる。
-   署名者が強要のために通常のフラグメントを再利用しない限り、イベントのインデックス付き `fragmentId` は異なる。フィードバック用のテストフィクスチャでは、A に 292、C に 451 と異なるIDを使用している。

### 4.7 クラス鍵を通常の署名者として登録してはならない

各デリゲートは `pkCap` の下で有効な署名パスを保持し、デリゲートは自分が署名するコンテキストを選択する。したがって、任意の 32 バイトハッシュに対して通常の空コンテキスト署名を生成できる。検証者はそれを受け付け、フラグメントチェックを行わずに `verifyPure(key, "", hash, sig)` を呼び出す [`ERC-7913 adapter`](https://github.com/glaux-eth/slh-dsa-verifier/blob/main/examples/Erc7913SlhVerifier.sol) も同様である。

したがって、クラス鍵が ERC-7913 署名者または Safe オーナーとして登録されている場合、すべてのフラグメント保持者がそこで完全な署名者権限を得ることになる。クラス鍵は、フラグメントポリシーを強制するエグゼキューター内でのみピン留めされるべきである。アダプター自身ガイダンスとしても専用鍵の使用を推奨しており、ここではそれが倍の重みを持つ。

### 4.8 ERC-4337 および ERC-7562

空の `initCode`、`callData`、`paymasterAndData` を持つ単一の引数として ABI エンコードされた場合、生署名を運ぶパックされた UserOperation は 8,320 バイトになる。これは、正規メンプールの制限である 8,192 バイトを超えている。また、Solidity 検証も 500,000 ガスの検証上限を超過する。さらに、実行は外部状態（`pqRoot()` および検証者の `codehash`）を読み取る。

意図された経路は直接トランザクションまたはリレーラーである。バンダー（Bundler）は、より大きなエンベロープと検証ガスの両方を明示的に受け入れる場合にのみ使用できる。

### 4.9 アトミズム、EIP-150、および有効期限

ターゲットコールが失敗した場合、トランザクションはリバートされ、nonce と予算の書き込みの両方がロールバックされる。しかし、`Request` には `minGas` フィールドがなく、EIP-150 はターゲットに転送されるガスを制限する可能性がある。ガスが削減された状態で成功を返すターゲットであっても、nonce を消費してしまう。

また、リクエストには有効期限がない。リバートしたリクエストであっても、nonce が最新であり、フラグメントが失効していなければ、再提出が可能である。

### 4.10 資産スコープ

上限は `req.value` のみを計測する。任意のコールデータはネイティブ ETH を支出せずにトークンを移動させたり、承認を使用したりする可能性があるため、エグゼキューターはトークンや外部承認を絶対に保有してはならない。

コントローラーは、凍結中やルートローテーション後を含め、いつでも `withdraw` を呼び出してネイティブ ETH を回収できる。

### 4.11 ステータス

-   コードは監査未済である。
-   検証者のテストネットデプロイは `canonical: false` とマークされている。
-   すべてのフィクスチャ鍵はパブリックテストシードから導出されている。
-   ACVP チェックは Pure 検証のみをカバーする。
-   委任設定に対する完了したセキュリティ証明はない。

## 5\. 比較

**ECDSA セッションキー**は、コンパクトな署名と柔軟な権限付与を持つ。登録された権限付与、あるいはリクエストと一緒に運ばれるオーナー署名による許可のいずれかが必要であり、そのセキュリティは古典暗号の範囲に留まる。

**カスタムのポスト量子署名拡張**は、明示的なポリシーフィールドを運び、プレフィックスのグラインドを回避できる。ただし、新しい検証者と署名者のサポートに加え、独自のセキュリティレビューが必要となる。

**STARK ラップされたポリシー**は、より豊かな述語を表現でき、証人データを隠すことができる。プルーバーとオンチェーンの証明検証者が必要となる。

フラグメントはこの空間の一点に位置している。検証者と署名フォーマットは標準化されたものから全く変更されない。コストは、オフチェーンの発行、グラインド、およびすべてのリクエストにおける約 8 KB の署名である。

## 6\. 再現方法

要件：Foundry 1.7.1、Solidity 0.8.28、および Python 3.11 以降。リポジトリのルートから実行すること。

```
# 検証者が変更されていないことを確認する（出力がないこと、および SHA-256 671e2814…ba357 を期待）
git diff --exit-code v0.1.0 -- src/
shasum -a 256 src/GlauxSlhVerifier.sol

# Python リファレンス：ACVP チェック、決定論的ベクトルの再生成、バイト比較
python3 scripts/fragments/slh_fragments.py --check-acvp
python3 scripts/fragments/slh_fragments.py \
  --generate-vectors cache/fragments-docs/fragment_vectors.json \
  --verify-vectors cache/fragments-docs/fragment_vectors.json \
  --metrics-out cache/fragments-docs/metrics.json
cmp vectors/fragments/fragment_vectors.json cache/fragments-docs/fragment_vectors.json

# フラグメントスイート、プラハ（ウォーム）および大阪（独立）；ガスは -vv で出力される
FOUNDRY_CONFIG=test/fragments/foundry.fragments.toml \
  forge test --offline --match-path 'test/fragments/*' --out out --cache-path cache/fragments-prague -vv
FOUNDRY_CONFIG=test/fragments/foundry.fragments.osaka.toml \
  forge test --offline --match-path 'test/fragments/*' --out out-osaka --cache-path cache/fragments-osaka -vv

# 分離を伴うプラハ（大阪のガス列が再現されるはず）
FOUNDRY_CONFIG=test/fragments/foundry.fragments.toml \
  forge test --offline --match-path 'test/fragments/*' --out out --cache-path cache/fragments-prague --isolate -vv

# バイトコードのパリティとセレクター
python3 scripts/check_parity.py --out out
python3 scripts/check_parity.py --out out-osaka
cast sig 'verifyPure(bytes,bytes,bytes,bytes)'   # 0x3187b2d4
```

## 7\. 意見を募りたい質問

1.  **セキュリティモデル。** 共有された `PK.seed` の下で証明されたサブツリーを保持する悪意あるデリゲートに対する適切なゲームとは何か？特に、通常のハイパーツリーの仮定を超えて、プレフィックスの外側に偽造を行ったり、兄弟フラグメントに影響を与えたりすることは可能か？
2.  **FORS 集中。** 1つのフラグメントの署名が `2^45` または `2^54` の FORS インスタンスに限定されている場合、発行する署名数の関数として、セキュリティ損失に対する明確なバウンドはあるか？
3.  **従属的委任。** デリゲートのサブツリー内の WOTS+ リーフをサブ証明が消費することを考慮すると、健全な v2 はどのようなものになるか？
4.  **ERC-4337 トランスポート。** 変更のない検証者を諦めることなく、このフォーマット向けに 8,192 バイト以内に収まる署名トランスポートはあるか？
5.  **支出ポリシー。** スライディングウィンドウまたはトークンバケットの予算は、2× タンブリングバウンドと比較して、追加のストレージ書き込みを行う価値があるか？

*1 ポスト - 1 参加者*

[トピック全文を読む](https://ethresear.ch/t/slh-dsa-capability-fragments-delegated-spending-classes-inside-standard-fips-205-signatures/26471)
