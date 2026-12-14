---
title: >-
  EVM上の SLH-DSA-SHA2-128s: 適合性ネガティブベクターと再現可能な差分ベンチマーク（純粋Solidity、Circle
  Arc、およびドラフトEIP-8538）
original_title: >-
  SLH-DSA-SHA2-128s on EVM: Conformance Negative Vectors and a Reproducible
  Differential Benchmark (Pure Solidity, Circle Arc, and Draft EIP-8538
source: ethresear
source_name: Ethereum Research
source_url: >-
  https://ethresear.ch/t/slh-dsa-sha2-128s-on-evm-conformance-negative-vectors-and-a-reproducible-differential-benchmark-pure-solidity-circle-arc-and-draft-eip-8538/26423
author: bernalli
date: '2026-12-13'
category: Cryptography
tags:
  - cryptography
  - post-quantum
  - eip
  - smart-contracts
  - scaling
  - research
topic_id: '26423'
translated_at: '2026-12-14'
translator: gemini-2.5-flash
---

> [!note] 原文
> [SLH-DSA-SHA2-128s on EVM: Conformance Negative Vectors and a Reproducible Differential Benchmark (Pure Solidity, Circle Arc, and Draft EIP-8538](https://ethresear.ch/t/slh-dsa-sha2-128s-on-evm-conformance-negative-vectors-and-a-reproducible-differential-benchmark-pure-solidity-circle-arc-and-draft-eip-8538/26423) — bernalli (2026-12-13)

**ステータスとディスクロージャー:** `glaux-eth/slh-dsa-verifier` (`v0.1.0`) および `glaux-eth/fips205-evm-bench` は、監査を受けていないオープンソースのリファレンス実装です。テストネットでのデプロイはベンチマークおよび検証目的のみであり、独立した暗号学的監査が完了する前に実資金の保護に使用してはなりません。

## プリコンパイルが実装される前に、共通の適合性コーパスが重要な理由

ハッシュベース署名（[[glossary/SLH-DSA|SLH-DSA]], NIST FIPS 205）は、[[glossary/Post-Quantum|ポスト量子 (PQ)]]環境における[[glossary/Ethereum-validator|イーサリアム]]アカウントおよび復旧パス向けとして利用可能な最も保守的なフォールバックであり、そのセキュリティは格子仮定ではなく厳密にハッシュ関数（SHA-256）に依存しています。現在、EVM上の `SLH-DSA-SHA2-128s` をターゲットとする複数の並行した取り組みが進められています：

1.  **純粋なEVM検証者（Pure EVM verifiers）**: ハードフォークなしで今すぐ使用可能なもの（例: `GlauxSlhVerifier`。ランタイムバイトコードは `2,058` バイト、ストレージなし、SHA-256の[[glossary/Precompile-target|プリコンパイル]] `0x02` のみを呼び出す）。
2.  **チェーン固有のネイティブプリコンパイル**: Circle Arcの `IPQ` プリコンパイル（`arc-pq-precompile`）など。
3.  **イーサリアムL1プリコンパイル提案**: ドラフト **[[glossary/EIP-8538|EIP-8538]]**（旧EIP-8800）など。

ハッピーパステスト（「同じライブラリで署名して検証する」）では、ウォレット、プリコンパイル、フォールバック検証者間の相互運用性を実際に破壊する障害モードを見落としてしまいます。それらの障害モードには、ドメイン分離の混同、非空のコンテキスト漏洩、タプル境界のシフト、非標準の戻り値のワード、そして `false` 判定時のフルコストのガス課金が含まれます。

これらの境界を実装間でテスト可能にするため、私たちは2つの小規模でアカウント非依存のリポジトリを凍結しました：

-   **`glaux-eth/slh-dsa-verifier` ([`v0.1.0`](https://github.com/glaux-eth/slh-dsa-verifier/releases/tag/v0.1.0))**: スタンドアロンの純粋な `SLH-DSA-SHA2-128s` Solidity検証者（`GlauxSlhVerifier.sol` と `ISlhDsaVerifier.sol` 全体でスコープ内のSLOCは `127`、ランタイムは `2,058` バイト、PragueとOsakaの間でバイト単位で同一）に加え、Safe [[glossary/ERC-1271|ERC-1271]]、[[glossary/EIP-7702|EIP-7702]]デリゲート、ERC-7579バリデータ、およびネイティブプリコンパイルフォールバック用の最小限の統合例。
-   **`glaux-eth/fips205-evm-bench` ([コミット `2115efa1`](https://github.com/glaux-eth/fips205-evm-bench/tree/2115efa1145e82d02e42d5eac705a3a857acb183))**: **106個のベクター**からなる決定論的な差分コーパス（Python FIPS 205オラクル、ピン留めされたソースのトランスポートモデル、およびPragueとOsaka上のローカルFoundry実行全体での `954` 回の適合性比較。**未解決の不一致は0件**）。

* * *

## 任意のプリコンパイルやフォールバックで確実に固定すべき4つの微細な適合性境界

### 1. コンテキスト長拒否 vs. 空コンテキストのワイヤフォーマット

FIPS 205 Pure `SLH-DSA` は最大255バイトのコンテキストを受け入れます（`ctxlen > 255` は無効であり、暗黙的に切り捨てられてはなりません）。ドラフトEIP-8538およびArcの3引数 `IPQ` ABIは、コンテキストを空（`""`）に固定し、ワイヤ上にコンテキスト長フィールドを持ちません。

-   **アダプターチェック:** 空コンテキストのプリコンパイルをターゲットとする型付きラッパーは、パッキングの前に非空のコンテキストを拒否しなければなりません。
-   **ワイヤチェック:** 1バイト、21バイト、または255バイトのコンテキスト（NIST ACVP `sigVer` `tgId 19`, `tcId 266` を含む）で同じメッセージに対して生成された署名は、空コンテキストのPure検証の下でチェックされた場合に `false` を返さなければなりません。

### 2. Pure (`0x00 0x00 || M`) vs. 内部（アルゴリズム19） vs. HashSLH-DSA (`0x01 0x00 || OID || H(M)`)

検証者は、正確なFIPS 205ドメインセパレータを強制しなければなりません：

-   `M` に対して直接署名された内部アルゴリズム19の署名は、Pure検証（`0x00 0x00 || M`）に失敗しなければなりません。
-   `P = OID(SHA-256) || SHA-256(M)` を固定します。`0x01 0x00 || P` に対する `HashSLH-DSA` 署名は `P` のPure検証に失敗する一方、`0x00 0x00 || P` に対するPure署名は成功しなければなりません。ネガティブコントロールとポジティブコントロールをペアにすることで、ダイジェスト形状のペイロードを誤って拒否する検証者を検知できます。

### 3. 生のバイトストリーム境界（`7,887` バイト vs. `7,888` バイト）

`SLH-DSA-SHA2-128s` の場合、`pk` は32バイト、`sig` は 7,856 バイトです（最小入力は `32 + 7,856 = 7,888` バイト）：

-   `7,887` バイトは短い入力であり、十分なガスが与えられた場合、（リバートするのではなく）32個のゼロバイトを返さなければなりません。
-   `7,888` バイトは有効な空メッセージの検証です。`7,888` バイト以降のすべてのバイトは `msg` に属します。
-   `pk` と `sig` の間で1バイトずらす（`31 / 7,857` または `33 / 7,855`）ことは、たとえ生の連結 `pk || sig || msg` がまったく同じ有効なバイトストリームを再構築することになったとしても、型付きABIアダプターによって拒否されなければなりません。

### 4. 戻り値ワードの正統性と、`false` 判定時のフルコストのガス

十分なガスがあれば、短い入力と無効な7,856バイトの署名の両方が成功し（`call_ok == true`）、正統な32バイトのゼロワード（`0x00...00`）を返すべきです。有効な署名は32バイトのビッグエンディアンの `1` を返します。リバート、空の戻り値データ、および非正統な非ゼロワードは明確な失敗であり、呼び出し元は `call_ok` 単体を有効性の根拠として決して扱ってはなりません。同様に、最後の署名バイトにおける1ビットの反転であっても、無効な署名がガス代を過小に支払うことがないよう、完全な検証ガス予算を消費しなければなりません。

* * *

## 再現可能なローカル数値（`openssl-message-32`, Prague & Osaka）

`glaux-eth/fips205-evm-bench`（`2115efa1`）で `make reproduce` を実行すると、空コンテキストの32バイトOpenSSLフィクスチャ（`openssl-message-32`）について、PragueとOsakaの間でバイト単位で同一のレポートが得られます：

| プロファイル | トランスポート | カルデータ (バイト) | ローカルの検証フレームのガス | 見積もり使用ガス | [[glossary/EIP-7623|EIP-7623]]フロア | 推定スタンドアロンtxガス |
| --- | --- | --- | --- | --- | --- | --- |
| prague | GlauxPure (Pure Solidity) | 8,196 | 826,860 | 826,860 | 339,990 | 975,456 |
| osaka | GlauxPure (Pure Solidity) | 8,196 | 826,860 | 826,860 | 339,990 | 975,456 |
| prague | ArcIPQ (Zero6 tariff model) | 8,132 | 231,118* | 230,006 | 339,290 | 378,322 |
| osaka | ArcIPQ (Zero6 tariff model) | 8,132 | 231,102* | 230,006 | 339,290 | 378,322 |
| prague / osaka | Draft8538Raw (raw ABI sim) | 7,920 | 830,012** | — | 336,840 | — |

\* `ArcIPQ` のローカル実行ガスは、公開されているCircle Arc Zero6料金モデルをフィクスチャ検索＋ガス消費ループでシミュレートしたものであり、ライブのArcノードは実行されていません。  
\*\* `Draft8538Raw` はローカルのSolidityシミュレーションガスを示しています。ネイティブのEIP-8538実行価格設定は未定であるため、現時点で価格設定されているのはスタンドアロンのEIP-7623カルデータフロア（`336,840` ガス）のみです。

**[[glossary/Account-Abstraction|ERC-4337]]およびネイティブウォレット向けの実際的な要点:**

-   現在のスタンドアロンのイーサリアムトランザクションにおいて、Pure Solidityの `SLH-DSA-SHA2-128s` は **約975kガス**（検証フレーム内は `826,860`、`8,196` バイトにおけるEIP-7623フロアは `339,990`）を消費します。これは、ハードフォークを待たずに、ネイティブの緊急リカバリー、鍵ローテーション、またはボルト移行に対して実用可能です。
-   標準のERC-4337パブリックメンプール内では、`826,860` の検証ガスが `ERC-7562 LIM-060`（`< 500,000`）のデフォルト上限を超過するため、Pure SolidityのSLH-DSAは**ネイティブトランザクション**（EOA/7702の救済またはダイレクトなスマートアカウント呼び出し）に対してクリーンに機能します。一方、ネイティブプリコンパイル（`EIP-8538` / Circle Arc）は、PQ検証向けに標準のERC-4337メンプールアドミッションを解放するものです。

* * *

## ライブクライアントを用いた再現または拡張

```
git clone https://github.com/glaux-eth/fips205-evm-bench.git
cd fips205-evm-bench
make reproduce

Geth、Reth、Nethermind、Besu、またはarc-nodeでEIP-8538を実装するチーム向けに、docs/live-client-benchmarking.md
https://github.com/glaux-eth/fips205-evm-bench/blob/2115efa1145e82d02e42d5eac705a3a857acb183/docs/live-client-benchmarking.md では、正確な106ベクターのコーパスをライブのJSON-RPCエンドポイントに対して実行し、ローカルのベースラインと並行してネイティブのウォールクロック / ガス測定値を記録する方法を文書化しています。

ベンチマーク用、またはプリコンパイルフォールバック（存在する場合はプリコンパイルへのstaticcall、それ以外の場合はGlauxSlhVerifierへのフォールバック）でラップするための、依存関係のない最小限のSolidity検証者を求めているウォレットおよびスマートアカウント開発者向けに、凍結された127 SLOCのスコープが glaux-eth/slh-dsa-verifier@v0.1.0
https://github.com/glaux-eth/slh-dsa-verifier/releases/tag/v0.1.0 にタグ付けされています。

フィードバック、追加のネガティブベクター、およびネイティブクライアントの実行は大歓迎です。
```

*3件の投稿 - 2人の参加者*

[トピック全文を読む](https://ethresear.ch/t/slh-dsa-sha2-128s-on-evm-conformance-negative-vectors-and-a-reproducible-differential-benchmark-pure-solidity-circle-arc-and-draft-eip-8538/26423)
