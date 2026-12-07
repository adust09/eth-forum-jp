---
title: コード内でのインプレースアカウント移行は、トークンやSeaport、SafeにECDSA権限を残してしまう：行動センサス
original_title: >-
  In-place account migration leaves ECDSA authority alive in tokens, Seaport and
  Safe: a behavioral census
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/in-place-account-migration-leaves-ecdsa-authority-alive-in-tokens-seaport-and-safe-a-behavioral-census/26358
author: VanshSahay
date: '2026-12-06'
category: Execution Layer Research
tags:
  - execution-layer
  - security
  - smart-contracts
  - eip
  - account-abstraction
  - staking
  - defi
  - research
topic_id: '26358'
translated_at: '2026-12-07'
translator: gemini-2.5-flash
---

> [!note] 原文
> [In-place account migration leaves ECDSA authority alive in tokens, Seaport and Safe: a behavioral census](https://ethresear.ch/t/in-place-account-migration-leaves-ecdsa-authority-alive-in-tokens-seaport-and-safe-a-behavioral-census/26358) — VanshSahay (2026-12-06)

**TL;DR**

-   量子脆弱性を持つアカウントがコードを取得して移行（[[glossary/EIP-7702|EIP-7702]]スタイルの委任、`SETCODEFROM`、または後継コードスキーム）した場合でも、古い [[glossary/ECDSA-signature|ECDSA]] 鍵は、コードの有無を確認せずに `ecrecover` を呼び出すコントラクトの内部で機能し続けます。どのコントラクトがこの動作をするかを検証しました。
-   アクティブ上位 3,000 個のトークンのうち、パーミット機能を持つ 406 個のトークンの内 359 個が、コードを持つアカウントからの有効な ECDSA 署名を受け入れます。これは [[glossary/USDC|USDC]] を除外すると 93%（時価総額 1,0350億ドルのうち 962億ドル）に相当します。拒否するのはわずか 21 個であり、そのうち 458億ドルが USDC です。
-   Seaport 1.5 および 1.6、さらに Safe 1.3.0 および 1.4.1 もこれを受け入れます。[[glossary/Permit2|Permit2]] は拒否します。
-   価値は集中しています。受け入れる 99 個のトークンの保有者上位 100 名のうち、鍵が露出している通常のプレインアカウントは約 316億ドルを保有しており、その上位 1,000 名がその 95% を保有しています。
-   これに関する公開された測定結果が見つからなかったため、独自に測定を実行しました。プローブスクリプトを以下に添付しているため、私の手を介さずに数値を直接確認できます。

## なぜこれを測定するのか

ここや EIP プロセスにおけるいくつかのスレッドでは、`ecrecover` が移行のホットスポットとして指摘されています（[[glossary/Migration-Strategies-for-EOAs-under-the-quantum-threat|Migration Strategies for EOAs under the Quantum Threat: breakages and open questions]] では permit と `ecrecover` の使用状況の測定が求められており、[[glossary/EIP-8151|EIP-8151]] ではアカウントコードによる `ecrecover` の制限が提案されています。また、[[glossary/arXiv-261125663|arXiv 2611.25663]] ではレジストリベースの設計が提案されています）。しかし、デプロイされたコントラクトのうち実際にどれだけが古い鍵を信頼し続けているのか、あるいはその背後にどれだけの価値が眠っているのかについての集計は見当たりませんでした。本稿はその両方を明らかにするための最初の試みです。

## 手法

`ecrecover` 呼び出しのためにバイトコードを読み取る方法は信頼性が低いことが判明しました。古いコンパイラはプリコンパイルアドレスを早期にプッシュして適切な位置にシャッフルするため、ローカルなパターンマッチングでは DAI、UNI、USDC を見逃してしまいます。また、BigQuery のトレーステーブルにもプリコンパイルの呼び出しは含まれていません。そのため、コード解析ではなく**動作**をテストします。

各コントラクトに対して、使い捨ての新規鍵から有効な署名を生成し、署名者のアドレスに対してステートオーバーライドを指定した `eth_call` を送信します。

1.  **コントロール:** 署名者のコードを空にオーバーライドします。この呼び出しは必ず成功しなければならず、失敗する場合はプローブが無効です。
2.  **テスト:** 署名者のコードを 1 バイトの `STOP` にオーバーライドします。それでも呼び出しが成功する場合、そのコントラクトはコードを持つアカウントからの ECDSA を受け入れています。失敗する場合、コード認識型（[[glossary/ERC-1271|ERC-1271]] にルーティングするか拒否する）です。
3.  **ネガティブコントロール:** 破損した署名はどちらの場合でも拒否されなければなりません。そうでない場合、「成功」はコントラクトが検証をまったく行っていないことを意味する可能性があります。これは、受け入れると判定されたすべてのトークン、および Seaport、Safe、Permit2 に対して適用されました。

実践上の 2つの注意点。公開されている anvil テスト鍵のアドレスは、メインネット上で [[glossary/EIP-7702|EIP-7702]] 委任（コードが `0xef0100…` で始まる）を持っているため、そこではプレインアカウントではありません。これを使用すると、USDC のようなコード認識型トークンでコントロールが失敗します。必ず新しい鍵を使用してください。また、`DOMAIN_SEPARATOR()` ゲッターを持たないトークン（UNI がその代表例です）はこの方法でプローブできないため、「判定不能 (Inconclusive)」として報告されます。

完全なプローブスクリプトは付録 A にあります。トークンの母集団：30 日間の転送回数が多い上位 3,000 個のトークン（BigQuery の `token_transfers`）、価格付けには DeFiLlama を使用しています。845 個に価格が付いています。406 個がコードまたはプロキシ実装内に permit セレクター（EIP-2612 の `d505accf` または DAI スタイルの `8fcbaf0c`）を露出しています。以下の「時価総額」は供給量に価格を掛けたものであり、到達可能な価値の測定値ではなく、あくまで上限値です。

## 結果

### トークン

|  | トークン数 | 時価総額 | 割合 |
| --- | --- | --- | --- |
| コードを持つアカウントからの ECDSA を受け入れる | 359 | $96.2B | 64.4% (USDC を除く場合は 93.0%) |
| 拒否する（コード認識型） | 21 | $48.7B | 32.6% (USDC を除く場合は 2.8%) |
| 判定不能 | 26 | $4.4B | 2.9% (USDC を除く場合は 4.2%) |

拒否するシェアの大部分は USDC（45.8Bドル、アップグレード可能）が占めています。その他の拒否するトークンには、crvUSD（2.1Bドル、イミュータブル）や EURC が含まれます。プロキシが見つからない 248 個の permit トークンのうち、215 個が受け入れ（34.4Bドル）、12 個が拒否し（2.4Bドル）、21 個が判定不能でした。最も大きい受け入れトークンは、wstETH（6.7Bドル、イミュータブル）、wBETH、USDe（イミュータブル）、DAI（イミュータブル）、USDS、eETH です。

トークンの permit は事前の承認を必要としないため、アローワンスを取り消しても意味がありません。偽造された permit はアローワンス自体を新しく作り出すからです。

### その他のサーフェス

| サーフェス | 有効な ECDSA、署名者がコードを持つ場合 | 破損した署名 |
| --- | --- | --- |
| Permit2 | 拒否 | 2回とも拒否 |
| Seaport 1.5, 1.6 (`validate`) | 受け入れ | 拒否 |
| Safe 1.3.0, 1.4.1, L1 および L2 (`checkSignatures`) | 受け入れ | 拒否 (GS026) |

Safe については、オーバーライドによってオーナーと閾値のストレージを設定したシングルトンコントラクトをテストしました。これはプロキシが実行するコードと同じですが、実際のプロキシではありません。Seaport については、フルフィルメント全体ではなく署名チェックを実行する `validate` をテストしました。Seaport での偽造には、コンジットに対する既存の承認も必要になりますが、これらは取り消し可能です。CoW Protocol および ERC-4337 アカウントは未検証です。

### 保有者

受け入れるトークンのうち最大の 99 個（時価総額 91.9Bドル、2000万ドルを超えるすべての受け入れるトークンの時価総額の 96.5%）について、Ethplorer から各トークンの保有者上位 100 名を取得し、コードとノンスによって分類しました。これらの保有者は 82.5Bドル（90%）を保有しています：

| 保有者のタイプ | 価値 | 割合 |
| --- | --- | --- |
| コントラクトおよび EIP-7702 アカウント | 約 $46.9B | 57% |
| プレインアカウント、ノンス > 0（鍵露出） | $31.6B | 38.3% |
| プレインアカウント、ノンス 0 | $4.0B | 4.9% |

プロキシが見つからないトークンに限定すると、上位 100 名の保有価値は 28.9Bドルであり、そのうち 6.3Bドル（21.7%）が露出したプレインアカウントにあります。露出した価値は集中しており、該当するアカウントは 5,001 個現れ、上位 10 個が 11.6Bドル、上位 160 個が 23.7Bドル、上位 1,000 個が 30.2Bドルを保有しています。1 台のマシンが 1 つの鍵あたり約 9 分を要する場合（Google のリソース見積もりからの数値であり、[[glossary/arXiv-261125663|2611.25663]] で使用されているもの）、1 日あたり約 160 個の鍵となるため、上位 160 個は約 1 日の作業、上位 1,000 個は約 1 週間の作業に相当します。

これらのアカウントにラベルを付けることはできません。最大手のアカウントの多くはおそらく取引所、カストディアン、またはトレジャリーのウォレットです。これらは現実の露出ですが、個人のものとは移行のタイミングや鍵の管理体制が異なります。

### 「露出とはノンスが 0 より大きいこと」という明確な境界線はない

チェーン上のどこであれ ECDSA 署名を行えば、署名者の鍵が露出します。30 日間の間に、EIP-3009 と Permit2 のフローだけでも 109,113 個の異なる署名者が存在していました。3,000 個のサンプルでは、プレインアカウントの署名者の 24%（2,811 個中 675 個）が一度もトランザクションを送信したことがありませんでした。別のスライス（60 日間のウィンドウで設定・実行された 26,814 個の n-of-n Safe、すべてのオーナーがプレインアカウント）では、サンプリングされた 3,000 人のオーナーの 93% がノンス 0 でした。

これらのスライスにおける価値は小さく、675 個のノンス 0 の署名者全体で USDC が約 21kドル、それらの Safe 全体で 5.4Mドル（中央値 0ドル）でした。両方のスライスとも新興またはプログラム的なアカウントに偏っており、古い Safe や n 未満の閾値は除外されているため、これらは下限値として読み取るべきです。集計結果はこのヒューリスティックが過小評価していることを示していますが、その背後に巨額の価値が隠れていることは確認できませんでした。

## 移行オプションにとってこれが意味するもの

ここは議論を行いたい部分であるため、数値が示している事実のみを述べます。

-   **コードを持つアカウントに対する `ecrecover` の制限（[[glossary/EIP-8151|EIP-8151]]）。** これにより、イミュータブルコントラクトを含む上記すべての問題が一箇所で解決されます。コスト：受け入れる 359 個のトークンのうち、ERC-1271 セレクターを含んでいるのはわずか 15 個（約 3.9Bドル）です。残りの 344 個（92.3Bドル）については、移行したアカウントは permit を一切使用できず、`approve` トランザクションしか使用できなくなります。Seaport、Safe、Permit2 にはコントラクト署名パスがあるため、新しい鍵で引き続き機能します。
-   **コードに依存しないレジストリベースのルール。** 概要しか読んでいないため詳細には踏み込みませんが、アカウントがコードを持っていることに依存せずに同じフローに対処するものです。
-   **プロトコルレベルでは何もしず、ユーザーに依存する。** この場合、インプレース移行だけでは不十分です。保有者は資産を新しいアカウントに移動する必要があり、Safe のオーナーは `swapOwner` を通じてローテーションを行う必要があります。トークンの permit は取り消しによって軽減できませんが、Seaport のコンジット承認は軽減可能です。

[[glossary/arXiv-261125663|2611.25663]] でモデリングされた 445 万アカウントの母集団において、1,000 個のアカウントはごく一部であり、ブロック空間が期間を決定するため、この価値に関しては総容量よりも「誰が最初に移行するか」という順序の方が重要であるように見えます。

## 制限事項

-   時価総額は露出ではありません。実際の数値は露出したアカウントが保有している額であり、現時点における最大のトークンの上位保有者分しか把握していません。ETH や未検証のトークンは除外されています。
-   7702 アカウントは保有者の内訳でコントラクトとしてカウントされているため、露出したプレインアカウントの数値はわずかに低くなっています。
-   プローブしているのは EIP-2612 および DAI スタイルの permit のみであり、`DOMAIN_SEPARATOR()` ゲッターを持たないトークンは判定不能です。
-   ERC-1271 のカウントは動作テストではなく「コード内にセレクターが存在するかどうか」に基づいています。
-   隠れた露出のスライスには前述のような偏りがあります。
-   すべてのデータは 2026 年 12 月 6 日および 7 日の時点のスナップショットです。残高、価格、ノンス、保有者リストは変動します。
-   現時点で量子コンピュータは存在していません。これは損失の予測ではなく、露出の分析です。

## 質問

-   カストディアンを個人から切り離せるように、上位保有者のアドレスラベルを持っている方はいませんか？
-   [[glossary/EIP-8151|EIP-8151]] の著者は上記の permit の数値を把握しているでしょうか？ コントラクト署名パスを持たない 344 個のトークンという点は、私が最も確認してもらいたい部分です。
-   CoW Protocol、ERC-4337 アカウントの実装、またはその他の署名検証コントラクトに対して、同様のプローブをすでに実行している方はいませんか？

## 再現方法

ステートオーバーライドをサポートするノード（PublicNode のようなパブリック RPC。スロットリングされますが動作します）、Foundry の `cast`、および Python 3 が必要です。手順は以下の通りです：

1.  **トークンリスト。** BigQuery、約 7 GB のスキャン：

```
SELECT token_address, COUNT(*) AS transfers_30d
FROM `bigquery-public-data.crypto_ethereum.token_transfers`
WHERE block_timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY token_address ORDER BY transfers_30d DESC LIMIT 3000
```

2.  **コードとプロキシ。** 各トークンに対して `eth_getCode` を実行。プロキシの解決には、EIP-1967 の実装スロット `0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc`、ZeppelinOS のスロット `0x7050c9e0f4ca769c69bd3a8ef740bc37934f8e2c036e5a723fd8ee048ed3f8c3`、および EIP-1167 クローンを使用します。最初の 2 種類のプロキシである場合、トークンを「アップグレード可能」とみなします。実装のコード内で permit セレクターである `d505accf` と `8fcbaf0c`、および ERC-1271 のマーカーである `1626ba7e` (`isValidSignature`) を検索します。
3.  **価格と供給量。** 価格と小数点桁数については DeFiLlama の `https://coins.llama.fi/prices/current/ethereum:<addr>,...` を使用し、RPC 経由で `totalSupply()` (`0x18160ddd`) を取得します。
4.  **プローブ。** 付録 A を使用して、permit 対応の各トークンをプローブします。
5.  **保有者。** 最大の受け入れトークンについて：Ethplorer の `getTopTokenHolders/<token>?apiKey=freekey&limit=100` を呼び出し、各保有者に対して `eth_getCode` と `eth_getTransactionCount` を実行します。`0x` 以外のコードはコントラクトを意味します（これには EIP-7702 委任が含まれます）。空のコードと 0 より大きいノンスは露出したプレインアカウントを意味します。無料の Ethplorer キーは 100 回ほどの呼び出しで厳しくスロットリングされます。

## 付録 A: プローブスクリプト

使用方法：`python3 probe.py <rpc-url> <token> [dai]`。最初の 2 行が `accepted` で、両方の破損した署名の行が `rejected` である場合、そのトークンはコードを持つアカウントの ECDSA を受け入れています。最初の行が `rejected` である場合、そのトークンに対するプローブが無効であり（型ハッシュが特殊、追加のチェックがある等）、判定不能となります。

```
import json, secrets, subprocess, sys, urllib.request

RPC, TOKEN = sys.argv[1], sys.argv[2]
STYLE = sys.argv[3] if len(sys.argv) > 3 else "eip2612"     # または "dai"
sh = lambda *a: subprocess.check_output(["cast", *a], text=True).strip()
key = "0x" + secrets.token_hex(32)                            # 新しい鍵: 未使用、コードなし
owner = sh("wallet", "address", "--private-key", key).lower()
w = lambda x: format(x, "064x")
a32 = lambda a: a[2:].lower().rjust(64, "0")

def rpc(method, *params):
    body = json.dumps({"jsonrpc": "2.0", "id": 1, "method": method, "params": list(params)}).encode()
    req = urllib.request.Request(RPC, body, {"content-type": "application/json"})
    return json.load(urllib.request.urlopen(req, timeout=30))

def call(data, override=None):
    return rpc("eth_call", {"to": TOKEN, "data": data}, "latest", *([override] if override else []))

r = call("0x3644e515")                                         # DOMAIN_SEPARATOR()
ds = r.get("result")
if not ds or len(ds) != 66:
    sys.exit(f"DOMAIN_SEPARATOR() failed ({r.get('error')}): ゲッターがないか、不安定な RPC です。判定不能とする前に再試行してください")
nonce = int(call("0x7ecebe00" + a32(owner))["result"], 16)    # nonces(owner)
spender, value, deadline = "0x000000000000000000000000000000000000dead", 1, 2**256 - 1

if STYLE == "dai":
    th = sh("keccak", "Permit(address holder,address spender,uint256 nonce,uint256 expiry,bool allowed)")
    struct = sh("keccak", "0x" + th[2:] + a32(owner) + a32(spender) + w(nonce) + w(deadline) + w(1))
else:
    th = sh("keccak", "Permit(address owner,address spender,uint256 value,uint256 nonce,uint256 deadline)")
    struct = sh("keccak", "0x" + th[2:] + a32(owner) + a32(spender) + w(value) + w(nonce) + w(deadline))
sig = sh("wallet", "sign", "--private-key", key, "--no-hash", sh("keccak", "0x1901" + ds[2:] + struct[2:]))

def permit_calldata(sig):
    r, s, v = sig[2:66], sig[66:130], int(sig[130:132], 16)
    if STYLE == "dai":
        return "0x8fcbaf0c" + a32(owner) + a32(spender) + w(nonce) + w(deadline) + w(1) + w(v) + r + s
    return "0xd505accf" + a32(owner) + a32(spender) + w(value) + w(deadline) + w(v) + r + s

corrupted = sig[:10] + ("0" if sig[10] != "0" else "1") + sig[11:]
for label, sg in (("valid    ", sig), ("corrupted", corrupted)):
    for code in ("0x", "0x00"):                                # 空のコード vs 1 バイトの STOP
        r = call(permit_calldata(sg), {owner: {"code": code}})
        print(label, "signature, owner code", code.ljust(4), "->", "rejected" if "error" in r else "accepted")
```

本日のメインネットでは、wstETH および DAI（`dai` を使用）に対して `accepted, accepted, rejected, rejected` と出力され、USDC に対しては `accepted, rejected, rejected, rejected` と出力されます。

## 付録 B: その他のサーフェス

同様の新規鍵、同様の空コードコントロール、同様のコード保有テスト、および同様の破損署名コントロールが適用されます。呼び出しのエンコードには `cast calldata` を使用します。

**Permit2** (`0x000000000022D473030F116dDEE9F6B43aC78BA3`): `permit(address,((address,uint160,uint48,uint48),address,uint256),bytes)`. ダイジェストは `keccak(0x1901 || DOMAIN_SEPARATOR() || structHash)` であり、`structHash = keccak(PERMIT_SINGLE_TYPEHASH || keccak(PERMIT_DETAILS_TYPEHASH || token || amount || expiration || nonce) || spender || sigDeadline)` となります。タイプ文字列は `PermitDetails(address token,uint160 amount,uint48 expiration,uint48 nonce)` および `PermitSingle(PermitDetails details,address spender,uint256 sigDeadline)PermitDetails(address token,uint160 amount,uint48 expiration,uint48 nonce)` です。`permit` はアローワンスを記録するだけなので、任意のトークンアドレスで動作します。

**Seaport** 1.6 (`0x0000000000000068F116a894984e2DB1123eB395`) および 1.5 (`0x00000000000000ADc04C56Bf30aC9d3c0aAF14dC`): ドメインセパレータを `information()(string,bytes32,address)` から読み取ります。空の `offer` と `consideration`、ゼロの `zone`、`orderType` 0、`startTime` 0、遠い将来の `endTime`、ゼロの `zoneHash` および `conduitKey`、そして `counter` 0 を持つ注文を構築します。`getOrderHash(OrderComponents)` からそのハッシュを取得し、`keccak(0x1901 || domainSeparator || orderHash)` に署名し、オファーラー以外のドレスから `validate((OrderParameters,bytes)[])` を呼び出します（オファーラーは署名チェックをスキップできるため）。`validate` は実際の資産を必要とせずに署名を検証します。

**Safe** シングルトン: 1.3.0 L1 `0xd9Db270c1B5E3Bd161E8c8503c55cEABeE709552`、1.3.0 L2 `0x3E5c63644E683549055b9Be8653de26E0B4CD36E`、1.4.1 L1 `0x41675C099F32341bf84BFc5382aF534df5C7461a`、1.4.1 L2 `0x29fcB43b46531BcA003ddC8FCB67FFE91900C762`。シングルトンに対する `stateDiff` オーバーライドを使用して 1 人のオーナーを作成します。`owners` はスロット 2 のマッピングであるため、`owners[0x1] = owner` および `owners[owner] = 0x1`（スロット `keccak(pad32(key) || pad32(2))`）、`ownerCount`（スロット 3）を 1 に、`threshold`（スロット 4）を 1 に設定します。任意の 32 バイトの `dataHash` に `--no-hash` で署名し、`(dataHash, 0x, r || s || v)` を指定して `checkSignatures(bytes32,bytes,bytes)` を呼び出します。有効な署名であれば返還され、破損した署名であれば `GS026` でリバートします。2 つの引数を持つ `checkSignatures(bytes32,bytes)` セレクターは存在せず、Safe のフォールバックに到達して何でも成功してしまうため、使用してはなりません。

## 付録 C: 最大のトークン

時価総額は、2026 年 12 月 6 日および 7 日時点の供給量に DeFiLlama の価格を掛けたものです。

| トークン | アドレス | 時価総額 ($B) | コード | コードを持つアカウントからの ECDSA を受け入れるか？ |
| --- | --- | --- | --- | --- |
| wstETH | 0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0 | 6.69 | イミュータブル | はい |
| wBETH | 0xa2e3356610840701bdf5611a53974510ae27e2e1 | 5.29 | アップグレード可能 | はい |
| USDe | 0x4c9edd5852cd905f086c759e8383e09bff1e68b3 | 4.62 | イミュータブル | はい |
| DAI | 0x6b175474e89094c44da98b954eedeac495271d0f | 4.24 | イミュータブル | はい |
| USDS | 0xdc035d45d973e3ec169d2276ddab16f1e407384f | 3.96 | アップグレード可能 | はい |
| eETH | 0x35fa164735182de50811e8e2e824cfb9b6118ac2 | 3.39 | アップグレード可能 | はい |
| weETH | 0xcd5fe23c85820f7b72d0926fc9b05b43e359b7ee | 3.24 | アップグレード可能 | はい |
| xaut | 0x68749665ff8d2d112fa859aa293f07a622782f38 | 3.11 | アップグレード可能 | はい |
| aEthUSDC | 0x98c23e9d8f34fefb1b7bd6a91b7ff122f4e16f5c | 3.06 | アップグレード可能 | はい |
| aEthWETH | 0x4d5f47fa6a74757f35c14fd3a6ef8e3c9bc514e8 | 2.99 | アップグレード可能 | はい |
| sUSDS | 0xa3931d71877c0e7a3148cb7eb4463524fec27fbd | 2.69 | アップグレード可能 | はい |
| cbBTC | 0xcbb7c0000ab88b473b1f5afd9ef808440eed33bf | 2.57 | アップグレード可能 | はい |
| USDC | 0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48 | 45.79 | アップグレード可能 | いいえ（コード認識型） |
| crvUSD | 0xf939e0a03fb07f59a73314e73794be0e57ac1b4e | 2.12 | イミュータブル | いいえ（コード認識型） |
| EURC | 0x1abaea1f7c830bd89acc67ec4af516284b1bc33c | 0.34 | アップグレード可能 | いいえ（コード認識型） |
| ASSET | 0x99e980265bf36516c442be982df1772a6ccb3233 | 0.13 | イミュータブル | いいえ（コード認識型） |
| UNI | 0x1f9840a85d5af5bf1d1762f925bdaddc4201f984 | 4.03 | イミュータブル | 判定不能 |
| GRT | 0xc944e90c64b2c07662a292be6244bdf05cda44a7 | 0.16 | イミュータブル | 判定不能 |

## 付録 D: 隠れた露出のスライス

-   **Permit2 および EIP-3009 の署名者。** 30 日間の `logs` から：topic0 `0x98de503528ee59b575ef0c0a2576a82497bfc029a5685b209e9ec333479b10a5`（`AuthorizationUsed(address,bytes32)`、任意のエミッター）および topic0 `0xc6a377bfc4eb120024a8ac08eef205be16b817020812c73223e81d1bdb9708ec`（Permit2 の `Permit(address,address,address,uint160,uint48,uint48)`、Permit2 アドレスのみによって発行）。署名者は `topics[1]` です。その後、ランダムサンプルに対して RPC 経由で `eth_getCode`、`eth_getTransactionCount`、および `balanceOf` を実行しました。
-   **n-of-n Safe。** `SafeSetup(address,address[],uint256,address,address)` の topic0 は `0x141df868a6331af528e38c83b7aa03edc19be66e37ae67f9285bf4f8e3c6a1a8` であり、オーナー配列と閾値がデータに含まれています。`ExecutionSuccess(bytes32,uint256)` の topic0 は `0x442e715f626346e8c54381002da614f62bee8d27386535b2521ec8540898556e` です。閾値がオーナー数と等しく、かつ少なくとも 1 つの `ExecutionSuccess` を持つ Safe は、すべてのオーナーが署名している必要があるため、すべてのオーナーの鍵をキャルデータから復元可能です。オーナー数を 2 から 20 に絞り込み、すべてのオーナーがプレインアカウントであることを要求した上で、ETH、WETH、USDC、USDT の価格を算定しました。

*1 post - 1 participant*

[トピック全文を読む](https://ethresear.ch/t/in-place-account-migration-leaves-ecdsa-authority-alive-in-tokens-seaport-and-safe-a-behavioral-census/26358)
