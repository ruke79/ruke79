## ユン・サンヨン (Yun Sangyong)

> **動いているシステムが壊れたときに、原因を数字で特定して、安全に直せます。**
> EC のマイクロサービス 13 本を一人で本番運用し、8 時間の混在負荷での
> 失敗率を **最大 4.64% → 0.0003%** にしました。六週間で主要な修正 11 件。
> 直した過程も、測り方を間違えた過程も、技術記事 18 本として公開しています。

東京在住。個人で EC のマイクロサービスを設計・構築し、
小規模ながら本番として運用しています。

作ることよりも、壊れたときにどう分かるか・安全に戻せるかに
時間を使うようになりました。

バックエンドと SRE の境界あたりが、いちばん力を出せる領域だと思っています。

 開発者として測った結果を根拠にすることを重要にしているので、未検証したことは徹底的に記録に残しています。

Based in Tokyo. I feel I can deliver the most value right at the intersection of Backend Engineering and SRE. Lately, I spend less time just building features and more time focusing on observability—how we detect failures—and resilience, ensuring we can recover safely. As a developer, I prioritize data-driven decisions backed by concrete metrics. Outside of work, I enjoy exploring and experimenting with various ideas using ACM resources and AI. 

---

### 測定結果のまとめ

四つのリポジトリ（ecommerce-msa-portfolio · sql-tuning-lab · messaging-lab · ai-dev-lab）で
測った結果を、目的 → 仮説 → 実測 → 結果の順に一か所にまとめています。
仮説と違った点とその原因、まだ測っていないことも書いています。

→ **[measurements/](measurements/README.md)**

Measured results from four repositories, collected in one place (in Japanese):
purpose → hypothesis → measurement → result. → [measurements/](measurements/README.md)

---

### 公開しているもの

**[ecommerce-msa-portfolio](https://github.com/ruke79/ecommerce-msa-portfolio)**
> **注文が落ちる・障害に気づけない・戻せない** — その三つを潰した記録です。
> 8 時間の混在負荷で失敗率 最大 4.64% → 0.0003%。読み取りの上限は 914 req/s まで実測。

13サービスの EC マイクロサービス。設計から本番運用まで一人で。
Outbox パターン / Saga / SLO とエラーバジェット / 無停止スキーマ変更 /
自動切り戻しを含むデプロイ。小規模ながら実際に動いています。

**[ai-dev-lab](https://github.com/ruke79/ai-dev-lab)**
> **AI に任せる範囲を、コードで区切る** — AI を業務に組み込むときに、
> 間違えても権限の外へ出さず、止まっても業務を続けられる形を確かめるラボです。

自分で書いた設計ドキュメント（domain-analysis）と、その設計どおりに作ったデータベースに
質問して、引用付きで答える RAG（Python / FastAPI · PostgreSQL + pgvector）。
LLM には SQL を書かせず、決められた照会から選ばせるだけにしています。
閲覧権限は検索の SQL で絞り、通報の審査は AI が提案して人が判定します。
LLM や埋め込みサーバーが落ちたときは、キーワード検索と関連文書だけで答えます。
テスト 47 件。実際の LLM と埋め込みモデルでの回答品質は**まだ測っていません**。

**[sql-tuning-lab](https://github.com/ruke79/sql-tuning-lab)**
> **「速くなりました」と言える根拠を持つため**のラボです。
> 勘で直すと、直ったのかどうかが誰にも分かりません。

PostgreSQL のクエリチューニングを、推測ではなく測定で確かめたラボ。
命題51件の実行検証（Spring 7 · JPA 7 · 並行処理 5 · JVM 7 · DB 25）と
Kafka MSA 命題7件を、数値つきで残しています。
途中、自分の測定値が100倍以上ずれていたことに気づいて訂正しました。

**[domain-analysis](https://github.com/ruke79/domain-analysis)**
> **日本の業務システムが実際に備えている構造**を、公開情報から逆算して整理した設計ドキュメントです。
> 教科書的な「Account / Transaction」では、実際の業務は一つも回りません。

銀行 勘定系（預金・内国為替）、製造業（自動車部品組立・多品種少量）、
小売・卸売 販売管理の三業種。各業種について、アクターとユースケース仕様（業務ルールを含む）、
ドメインクラス図とテーブルへのマッピング、シーケンス図・状態遷移図。
設計ドキュメント 12 本・図 48 点、すべて日本語です。
根拠は全銀システムなどの業界インフラ、法令で義務付けられている機能、財務諸表の勘定科目、
公開された障害報告書。**どこまでが公開情報で、どこからが自分の設計案か**を
各文書の冒頭で分けて書いています。

**[db-lab](https://github.com/ruke79/db-lab)**
> **データが増えたとき、DB をどう分けるか** — その判断を測って決めるためのラボです。
> 「分ければ速くなる」は成り立たないことが数字で出ました（2,000 万行で 0.2ms 対 52.5ms）。
> 増やさなくていいものを増やさない判断に使えます。

一つの表を分けるところから、アプリケーションレベルのシャーディングまでを
ローカルの機械だけで実装した五つのラボ。`customer_id` の一貫性ハッシュで
4 台の MySQL へ振り分ける実装を Spring Boot・FastAPI・Express の三つで書き、
無停止リシャーディング・グローバル二次索引・障害注入まで。
分散 PostgreSQL（Citus）と並べて「アプリに分散させる」と「DB にやらせる」を比べています。
パーティションのプルーニングが索引の代わりにならないこと（2,000 万行で
0.2 ms 対 52.5 ms）が数字で出たのが、いちばん効いた発見でした。

**[messaging-lab](https://github.com/ruke79/messaging-lab)**
> **エラーが一行も出ないまま、注文が届かなくなる** — その種の障害を
> 気づける形にするためのラボです。気づけない障害がいちばん高くつきます。

RabbitMQ の注文パイプラインを Go（producer）・Kotlin / C#（consumer）で
実装し、障害を入れて配信を確かめたラボ。outbox、publisher confirm、
リトライ梯子、quorum キュー、ストリーム。
エラーが一行も出ないまま配信が止まる事象を、クライアント自身の
接続イベントを計測して原因を特定しました。
Kafka は別のブランチ（`kafka-demo-test`）で、レプリケーション・トランザクション・
コミット・コンシューマーのスレッドモデルを実行して確かめています。
RabbitMQ と Kafka の性能を並べた比較は**まだ測っていません**。

**[web-security-lab](https://github.com/ruke79/web-security-lab)**
> **「知っている」と「再現できる」は違います。** レビューで実際に止められるように、
> 脆弱性を自分で再現してから対策を書いています。
> 脆弱性シナリオ 17 件（再現手順・根本原因・対策、OWASP マッピング済み）。

Web の脆弱性を、攻撃側と防御側の両方から実装して確認したラボ。
WebAuthn、CSP、セッション管理など。

---

> **What I do:** I find out *why* a running system broke, with numbers, and fix it safely.
> I run a 13-service e-commerce system in production by myself; an 8-hour mixed load
> went from a **peak failure rate of 4.64% to 0.0003%**.

**ecommerce-msa-portfolio**
*   End-to-end development (design to production) of a 13-service 
e-commerce microservices architecture.
*   Implemented Outbox/Saga patterns, SLOs/Error Budgets, 
zero-downtime schema migrations, and automated rollbacks.

**ai-dev-lab**
*   Python/FastAPI RAG over my own design documents and a domain 
database built from them (PostgreSQL + pgvector), answering with 
citations.
*   The LLM never writes SQL: it only picks from a fixed list of 
queries. Access rights are enforced in the search SQL, and AI only 
proposes in report reviews; a person decides.
*   Falls back to keyword search and related documents when the LLM or 
embedding server is down. Answer quality with real models is not 
measured yet.

**sql-tuning-lab**
*   Empirical PostgreSQL query tuning lab based on measurement 
rather than intuition.
*   Verified 51 propositions (Spring, JPA, Concurrency, JVM, DB) 
and 7 Kafka MSA propositions with quantitative data.

**domain-analysis**
*   Design documents reconstructing how Japanese business systems are 
actually built, derived from public sources.
*   Three industries — banking core, manufacturing, retail/wholesale — 
with use case specifications including business rules, domain class 
diagrams mapped to tables, and sequence and state transition diagrams.
*   12 documents, 48 figures, in Japanese. Each separates public 
evidence from the author's design proposal.

**db-lab**
*   Implemented five labs covering the spectrum from table 
partitioning to application-level sharding on local hardware.
*   Developed consistent hashing for 4 MySQL nodes using Spring 
Boot, FastAPI, and Express; implemented re-sharding, global 
secondary indexes, and fault injection.
*   Compared application-level sharding vs. distributed DBs 
(Citus), proving that partition pruning is not a substitute for 
indexing (0.2ms vs 52.5ms at 20M rows).

**messaging-lab**
*   Built a RabbitMQ order pipeline in Go/Kotlin/C# and verified 
delivery under injected faults.
*   Tested Outbox pattern, publisher confirms, retry ladders, and 
quorum queues.
*   Debugged a silent delivery failure by implementing 
client-side connection event monitoring.
*   Kafka labs live on a separate branch (replication, transactions, 
commits, consumer threading models). A RabbitMQ-vs-Kafka performance 
comparison is not measured yet.

**web-security-lab**
*   Implemented both attack and defense scenarios for web 
vulnerabilities, including WebAuthn, CSP, and session management.

---

### 書いたもの

**[Zenn](https://zenn.dev/ruke79)**
測って分かったこと、測り方を間違えていたことを記事にしています。
PostgreSQL のバインドパラメータ上限、Cloudflare のキャッシュルール、
100 倍ずれていた自分の計測、Bulkhead と GC、JDK 17 と 21。

**[Qiita](https://qiita.com/AiDevAndUse)**
同じ記事を両方に出しています。

---

### よく使うもの

Java / Spring Boot · PostgreSQL · Kafka · Redis · MongoDB
Kubernetes (k3s) · Docker · kustomize
Prometheus · Grafana · Loki · OpenTelemetry · k6
React · Python

以前: C++（ゲームクライアント開発 約5年）

---

### Language

日本語 (JLPT N1) · 한국어 (母語) · English (reading)

**日本語**

| | 水準 |
|---|---|
| 聞く | ビジネスレベル以上。会議や技術的な議論の内容を理解できます |
| 読む | IT 関連の書籍・技術文書を、支障なく読めます |
| 書く | 技術記事 20 本と設計ドキュメントを日本語で公開しています（表現の推敲には AI の助けを借りています） |
| 話す | ビジネス会話は可能です。とっさの受け答えでは言葉に詰まることがあり、語学学校に通いながら改善しています |

*Japanese: JLPT N1. Listening — business level or above. Reading — IT books and technical documents without difficulty.
Writing — 20 published technical articles and design documents (wording polished with AI assistance).
Speaking — business conversation; still improving on spontaneous replies.*
