## ユン・サンヨン (Yun Sangyong)

東京在住。個人で EC のマイクロサービスを設計・構築し、
小規模ながら本番として運用しています。

作ることよりも、壊れたときにどう分かるか・安全に戻せるかに
時間を使うようになりました。

バックエンドと SRE の境界あたりが、いちばん力を出せる領域だと思っています。

 開発者として測った結果を根拠にすることを重要にしているので、未検証したことは徹底的に記録に残しています。

Based in Tokyo. I feel I can deliver the most value right at the intersection of Backend Engineering and SRE. Lately, I spend less time just building features and more time focusing on observability—how we detect failures—and resilience, ensuring we can recover safely. As a developer, I prioritize data-driven decisions backed by concrete metrics. Outside of work, I enjoy exploring and experimenting with various ideas using ACM resources and AI. 

---

### 公開しているもの

**[ecommerce-msa-portfolio](https://github.com/ruke79/ecommerce-msa-portfolio)**
13サービスの EC マイクロサービス。設計から本番運用まで一人で。
Outbox パターン / Saga / SLO とエラーバジェット / 無停止スキーマ変更 /
自動切り戻しを含むデプロイ。小規模ながら実際に動いています。

**[sql-tuning-lab](https://github.com/ruke79/sql-tuning-lab)**
PostgreSQL のクエリチューニングを、推測ではなく測定で確かめたラボ。
命題51件の実行検証（Spring 7 · JPA 7 · 並行処理 5 · JVM 7 · DB 25）と
Kafka MSA 命題7件を、数値つきで残しています。
途中、自分の測定値が100倍以上ずれていたことに気づいて訂正しました。

**[db-lab](https://github.com/ruke79/db-lab)**
一つの表を分けるところから、アプリケーションレベルのシャーディングまでを
ローカルの機械だけで実装した五つのラボ。`customer_id` の一貫性ハッシュで
4 台の MySQL へ振り分ける実装を Spring Boot・FastAPI・Express の三つで書き、
無停止リシャーディング・グローバル二次索引・障害注入まで。
分散 PostgreSQL（Citus）と並べて「アプリに分散させる」と「DB にやらせる」を比べています。
パーティションのプルーニングが索引の代わりにならないこと（2,000 万行で
0.2 ms 対 52.5 ms）が数字で出たのが、いちばん効いた発見でした。

**[messaging-lab](https://github.com/ruke79/messaging-lab)**
RabbitMQ の注文パイプラインを Go（producer）・Kotlin / C#（consumer）で
実装し、Kafka との違いを実測したラボ。outbox、publisher confirm、
リトライ梯子、quorum キュー、ストリーム。
エラーが一行も出ないまま配信が止まる事象を、クライアント自身の
接続イベントを計測して原因を特定しました。

**[web-security-lab](https://github.com/ruke79/web-security-lab)**
Web の脆弱性を、攻撃側と防御側の両方から実装して確認したラボ。
WebAuthn、CSP、セッション管理など。

---

**ecommerce-msa-portfolio**
*   End-to-end development (design to production) of a 13-service 
e-commerce microservices architecture.
*   Implemented Outbox/Saga patterns, SLOs/Error Budgets, 
zero-downtime schema migrations, and automated rollbacks.

**sql-tuning-lab**
*   Empirical PostgreSQL query tuning lab based on measurement 
rather than intuition.
*   Verified 51 propositions (Spring, JPA, Concurrency, JVM, DB) 
and 7 Kafka MSA propositions with quantitative data.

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
*   Compared RabbitMQ and Kafka performance using a Go/Kotlin/C# 
order pipeline.
*   Tested Outbox pattern, publisher confirms, retry ladders, and 
quorum queues.
*   Debugged a silent delivery failure by implementing 
client-side connection event monitoring.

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
