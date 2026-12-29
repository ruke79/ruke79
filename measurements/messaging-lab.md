# messaging-lab — 測定結果のまとめ

対象: [ruke79/messaging-lab](https://github.com/ruke79/messaging-lab)

このリポジトリは内容の異なる二つのブランチを持っています。

| ブランチ | 内容 | 参照した時点 |
|---|---|---|
| [`main`](https://github.com/ruke79/messaging-lab/tree/main) | RabbitMQ の注文パイプライン（Go / Kotlin / C#） | 2026-12-11 |
| [`kafka-demo-test`](https://github.com/ruke79/messaging-lab/tree/kafka-demo-test)（既定ブランチ） | OpenTelemetry デモの上に組んだ Kafka ラボ | 2026-12-16 |

このファイルは、両ブランチに書かれている実測値のうち代表的なものを
「目的 → 仮説 → 実測 → 結果 → 成果と今後 → 利用可能性」の順に並べ直したものです。
数値はすべて元文書からの転記で、ここで計算し直した値はありません。
元文書に仮説や原因が書かれていない項目は「記載なし」としています。

測定結果のファイル（CSV・ログ）はコミットされておらず、数値はすべて文書の本文と、
本文に貼られたコンソール出力にあります。測定日と機器は、ほとんどの項目で元文書に記載がありません。

---

## 1. 測定の目的

- **RabbitMQ（`main`）**: 注文パイプラインに実際に障害を入れ、注文が失われないこと、
  そして「エラーが一行も出ないまま配信が止まる」種類の障害に気づけることを確かめる。
  推論だけでなく、スタックに対して実際に動かした結果を残す。
- **Kafka（`kafka-demo-test`）**: 書籍（*Kafka: The Definitive Guide*、*Mastering Kafka Streams and ksqlDB*）と
  記事の主張を、信じるのではなく実行して検証できる形にする。

---

## 2. 仮説 → 実測 → 結果（RabbitMQ / `main`）

出典はすべて [README.ja.md](https://github.com/ruke79/messaging-lab/blob/main/README.ja.md)（英語の原文は [README.md](https://github.com/ruke79/messaging-lab/blob/main/README.md)、数値は一致）。

### 2.1 エラーが出ないまま配信が止まる（.NET コンシューマー）

**目的**: 計画した測定ではなく、障害シナリオを連続して実行したときに `notify` が完全に止まったことから始まった調査。

**症状**: クラスター障害のあと、3つのレプリカ合わせて ack されていない配信が 60件。
ブローカーはコンシューマーすべてが active、接続すべてが `running`、アラームなしと報告。
3つのログのどこにもエラーはなく、キューの深さは 12秒間動かなかった。

**仮説**: async ハンドラーで例外が漏れ、クライアントの dispatcher が死んだ。

**実測**: クライアント自身の接続イベント（切断・復旧）を記録。

**結果（仮説は誤り）**: 例外はキャッチされてログに残っており、それでもコンシューマーは止まっていました。

**原因**: 接続が切れた瞬間に処理中だった配信は、もう存在しないチャネルの delivery tag を持っています。
それを ack すると例外になるか、復旧後であれば復旧前のタグとして**静かに破棄**されます。
復旧後に 19件を処理しても ack は一つも有効にならず、ブローカーは 20件を未決済のまま保持。
未決済が prefetch の上限に達しているため、新しい配信が来なくなっていました。

Java クライアントも同じルール（復旧前のタグへの ack を黙って破棄）を持ちますが、
受信する delivery tag を補正する処理があるため、同じ結果にはなりません。

**修正後**: 自動復旧に頼らず、接続ごとに一つの「世代」として再接続を自前で管理。
修正前は未決済 20件で止まり続けたのに対し、修正後は `51 → 36 → 21 → 6 → 0` と減少し、
注文 180件が accounting の 180件と一致、未発行なし（3ノード中 2ノードを停止した条件）。

### 2.2 その他の主な測定

| 項目 | 仮説・直感 | 実測（条件） | 結果と原因 |
|---|---|---|---|
| prefetch | 大きな prefetch は1つのコンシューマーがキューを独占する | 60件のバースト、同じコンシューマー構成 | prefetch 1 でも 60 でも 20/20/20。ブローカーはクレジットの残るコンシューマーへラウンドロビンで配るため |
| prefetch と遅いコンシューマー | — | 60件、50ms のコンシューマー3つと 1000ms の1つ | prefetch 1 で 3秒（遅い側が 1件）、prefetch 60 で 16秒（15件）。割り当て済みのメッセージは暇な他のコンシューマーに渡せない |
| quorum キューの `x-max-length` | 上限は厳格 | 上限 10、`reject-publish` | 1件ずつなら 11 で止まり、confirm が返る前に 30件をバッチ発行すると 30件すべて入る。コミット済みの状態で検査するため、飛行中の発行は受け入れられる |
| 重複の増幅 | — | 上限つきキュー1つが拒否する状態で注文 35件 | `notify` が1分以内に 120件、再開時点で 335件を保持。1つのキューの拒否でバッチ全体が nack され、dispatcher がポーリングのたびに再発行するため |
| リーダーノードの喪失 | — | 注文 100件、実行中にリーダーのノードを停止 | 100件すべて記録、未発行 0、重複 0 |
| quorum の喪失（3台中 2台停止） | nack が返る | — | confirm も拒否も返らず、dispatcher は待ち続ける。`OUTBOX_CONFIRM_TIMEOUT`（10秒）でリトライに切り替え、2台目の復帰から約10秒でバックログ解消 |
| Go パブリッシャー、自ノードの kill | 切断時に未決済の confirm が肯定として解消されることはない（クライアントのソースから） | 負荷をかけ続けながら kill | 障害区間に注文 11,520件を投入、収束後の未発行 0。消失は見つからず、見つかったのは原因を取り違えたログ文言（上限超過とチャネル切断が同じ否定 confirm になる） |
| ネットワーク分断と autoheal | autoheal は少数側だけを再起動する | `iptables` で分断を 75秒保持 | 注文 60件すべて記録、ピーク時に 54件が outbox で待機、収束に 115秒。autoheal は勝者を1ノード選び、多数側のノードも含めて他をすべて再起動した |
| ストリームの保持 | `first` から読めば最初から読める | 30 KB に制限して 360件発行 | 保持は 117件、`first` はオフセット 252 から。`first` は「残っている中で最も古いもの」 |
| dead letter の再投入 | — | 元の exchange 経由で再投入 | 6件を削除して1件も届かず（6件中 6件を静かに失う）。`alternate-exchange` を足すと 2件中 2件が `orders.unroutable` に入る |
| ピア検出（コールドスタート） | — | 既定（10回、0.5秒間隔） | 正常な3コンテナから2つのクラスターができた。`target_cluster_size_hint = 3` と 1分のリトライ枠で、3回連続して3ノードの構成になった |
| リトライの梯子 | — | 失敗する注文を1件 | 5秒後に再試行、失敗、30秒後に再試行、2回目で成功 |
| 信頼性ハーネス | — | 7シナリオ、各 60件 | すべて記録・保存され、取り残しなし |

**測り方そのものの訂正**

- 配信数をログの grep で数えると、60件処理した実行に対して 20件と報告された（ログドライバが 5MB でローテートするため）
- ブローカーのキュー別カウンターで数えると、60件に対して 9件（再起動やリーダー移動でリセットされるため）
- Java クライアントの最初の復旧テストは、接続先ではない別の2ノードを止めていたため何も証明できなかった

---

## 3. 仮説 → 実測 → 結果（Kafka / `kafka-demo-test`）

出典は [src/kafka/](https://github.com/ruke79/messaging-lab/tree/kafka-demo-test/src/kafka) の各ラボ文書です。

### 3.1 レプリカ数と `min.insync.replicas`

**目的**: 書籍の7章の主張を表として書き出す。

**仮説（ラボの最初の版）**: RF=2・minISR=2 でブローカーが1台落ちると書き込みは「拒否」される。

**実測条件**: ブローカー3台（同一ホストのコンテナ）、トピックあたり6パーティション、フェーズごとに 30レコード、`acks=all`、冪等プロデューサー。

| | 0台停止 | 1台停止 | 2台停止 |
|---|---|---|---|
| RF=1 minISR=1 | 書き込み可 | 一部 20/30、9件読めず | 一部 8/30、27件読めず |
| RF=2 minISR=1 | 書き込み可 | 書き込み可 | 一部 22/30、23件読めず |
| RF=2 minISR=2 | 書き込み可 | 一部 8/30 | 拒否、4件読めず |
| RF=3 minISR=1 | 書き込み可 | 書き込み可 | 書き込み可 |
| RF=3 minISR=2 | 書き込み可 | 書き込み可 | 拒否 |
| RF=3 minISR=3 | 書き込み可 | 拒否 | 拒否 |

**結果（仮説は誤り）**: RF=2・minISR=2 で1台停止は「拒否」ではなく「一部」。
止まるのは、落ちたブローカーにレプリカがあったパーティションだけでした。
最初の版は、正しい実行結果に対して誤った判定を下していました。
1台落ちても劣化なしで生き残るのは RF=3・minISR=2 の行だけです。
なお「読めない」は「失われた」ではありません（ブローカーは停止しただけで破棄していない）。

### 3.2 ack は fsync ではない

**実測**: リーダーを SIGKILL しても、RF=3・RF=1 ともに ack 済み 30件がすべて読めた。
ブローカーのパーティションディレクトリを破棄すると、RF=3 は 30件、RF=1 は 20件（30件中 10件が失われる）。

**結果と原因**: RF=1 が SIGKILL を生き残ったのは、ページキャッシュがプロセスではなくカーネルに属するため。
耐久性はフラッシュ設定ではなくレプリカ数で決まる、という運用ルールの根拠になっています。

### 3.3 トランザクションのコスト

**仮説（書籍8章の主張）**: プロデューサーはメッセージ単位ではなくトランザクション単位でコストを払い、
コンシューマーはスループットではなくレイテンシでコストを払う。

**実測条件**: 単一ブローカー、同じ 2,000レコード、`acks=all`、冪等。

| 1トランザクションあたりのメッセージ数 | 所要 | レコード/秒 | 基準比 | トランザクションあたりのコスト |
|---|---|---|---|---|
| トランザクションなし（基準） | 5.5ms | 362,624 | — | — |
| 1 | 6,207.7ms | 322 | 0.1% | 3.1ms |
| 10 | 551.7ms | 3,625 | 1.0% | 2.7ms |
| 100 | 26.7ms | 74,770 | 21% | 1.1ms |
| 1,000 | 7.4ms | 270,507 | 75% | 0.9ms |

開いたままのトランザクションがあると、無関係なコミット済みレコードは
`read_uncommitted` で 12ms 後、`read_committed` で 3,525ms 後に見える（保持 3,000ms の条件）。

**結果**: 最終的な結果は書籍の主張と一致。高価なのはトランザクションそのものではなく、短いトランザクション。

**途中で違った点と原因**: 意味のある結果になるまで 3回かかり、最初の2回は誤りでした。
1回目はウォームアップなしで基準を最初に測り、1,000件/トランザクションの行が基準の 16倍に
（接続のセットアップと JIT を測っていた）。2回目はウォームアップを足しても 142%
（速い行が一桁ミリ秒で終わり、実行ごとのばらつきのほうが大きかった）。

### 3.4 コミットとオフセット

**実測条件**: 単一ブローカー、1パーティション。

- **自動コミットの危険な窓**: 80レコードを 100ms ずつ処理し、既定の 5秒間隔。クラッシュ後、30レコードが再配信され 2回処理された
- **処理していないのにコミットされる**: 50件返されて 5件処理した時点でコミット済みオフセットが進み、45件が処理されないままになった
- **`commitSync` と `commitAsync`**: 200回の反復で、コミットに費やした時間は 240.7ms 対 61.3ms

**途中で違った点と原因**: コミットコストの最初の測定は誤りでした。
`poll()` を挟まずに `commitAsync()` を 200回呼んだため、リクエストがコーディネーターへの接続で詰まり、
ハーネス自体を測っていました。

### 3.5 コンシューマーのスレッドモデル

**実測条件**: 4コアの機器、単一ブローカー、3パーティション・300レコード、1レコードの処理に 100〜150ms。事前仮説は記載なし。

| モデル | 処理速度 | 順序違反 | poll の最大間隔 | 処理中に SIGKILL |
|---|---|---|---|---|
| thread-per-consumer | 7.9/s | 0 | 12,908ms | — |
| naive-pool | 29.1/s | 53 | 119ms | 重複 0、**消失 204** |
| multi-threaded（記事のモデル） | 20.8/s | 0 | 104ms | 重複 18、消失 0 |

**結果**: 記事のモデルは naive-pool より遅いが、欠陥ではありません。
パーティションごとに1タスクを実行するので、並列度は割り当てパーティション数で頭打ちになります。
naive-pool は、一度も処理していない 204レコードのオフセットをコミットしていました。

### 3.6 その他

- **ストリームとテーブルの結合**: 既存の 129件に対して後からクエリを作ると、結合できたのは 129件中 3件。
  `max.task.idle.ms=10s` で 24件、クエリ稼働後に届いたトラフィックでは 42件中 42件。
  `LEFT JOIN` は同じ競合を失敗させずに隠し、129件中 126件が `unknown product` になった
- **コーディネーターによるトランザクションの中断**: `transaction.timeout.ms=10000` で、2回の実行がそれぞれ 12秒と 18秒
- **静的メンバーシップ**: `docker stop` のコストは、セッション 6秒で 9.2秒、20秒で 24.7秒、動的メンバーは 2.8秒
- **ブローカーの OOM 再起動ループ**: `restarts=1578`、`oom=false`。上限 620M・ヒープ 400M を 1024M にして解消
- **メモリの読み値**: 20M の上限下で 16.8 / 18.2 MiB だったサービスが、64M にすると同じ負荷で 20.9 / 34.4 MiB。
  圧迫された状態での読み値から誤った結論を出した、と元文書が記録している

---

## 4. 測定の成果

- **ブローカーが正常と報告している間に配信が止まる障害**の原因を、クライアント側の接続イベントの計測で特定し、
  修正後の挙動まで確かめた
- **直感に反する結果を2つ、実行して示した**（prefetch は独占を起こさない、quorum キューの長さ上限は厳格ではない）
- **数え方の誤りを2回直した**（ログの grep、ブローカーのカウンター）
- **Kafka 側でも自分の測定・判定の誤りを記録した**（RF=2・minISR=2 の判定、トランザクションコストの最初の2回、
  コミットコストの最初の版、圧迫下のメモリの読み値）
- 設定の根拠になった: 小さな prefetch、`OUTBOX_CONFIRM_TIMEOUT`、`x-queue-leader-locator: balanced`、
  ストリームの保持設定、RF=3・minISR=2

---

## 5. 今後の目標・拡張

元文書が未検証・予定として挙げているものです。

- **仮想スレッド（JDK 21 / 25）でのコンシューマー**: 数値はまだなく、測定値を載せる予定と書かれている
- **Go パブリッシャーの「宙に浮いた confirm」の区間**: 負荷をかけて kill を繰り返しても、その区間には一度も入らなかった。
  修正した文言の根拠はクライアントのソースコード
- **障害下での notify の配信数**: 報告はされるが、検証されるのは障害を入れないシナリオのみ
- **ブローカーの Prometheus エンドポイント**（`main`）: 有効だがスクレイプしていない
- **マルチノードの Kafka クラスター**と**運用ランブック**: 書いた環境に Docker デーモンがなく、起動していない。
  ランブックの復旧時間は慣習であり測定値ではない
- **書籍8章の「トランザクションでは解決しない」5つのうち3つ**は未実行
- Confluent Parallel Consumer は未実装

autoheal の測定は `pause_minority` を選ぶ根拠として書かれていますが、
設定を実際に切り替えたかどうかは元文書に記載がありません。

---

## 6. 利用可能性

**使える場面**

- コンシューマーの再接続設計。クライアントの自動復旧に任せると、ack が黙って捨てられて配信が止まることがある。
  再接続は自前で管理し、切断と復旧をログに出す
- prefetch の決め方（処理速度の違うコンシューマーが混ざるなら小さく）
- 上限つき quorum キューは「上限 + 飛行中の数」として見積もり、コンシューマーは冪等にする
- quorum を失ったときに confirm が返らないことを前提に、発行側にタイムアウトを置く
- トランザクションの境界の引き方（短いトランザクションほど高い）
- ループ内は `commitAsync`、最後に `commitSync` というコミットの使い分け
- 順序を守る必要があるコンシューマーのスレッドモデル選択

**そのままでは使えない条件**

- Java 側の復旧が正しく動くのは `processed_message` による重複排除があるためで、元文書は
  「ここで正しいことが、一般的に正しいという意味ではない」と明記している
- Kafka のブローカーは同一ホストのコンテナ。カーネルの喪失や実際のラック分離は示せない
- スレッドモデルの絶対値は環境によって変わる（元文書は、モデル間の関係は変わらないはずとしている）
- **RabbitMQ と Kafka のスループット・レイテンシを並べた測定は、どちらのブランチにもありません。**
  `main` の Kafka との比較は定性的な表です

---

## 7. 参照した技術・文書

**技術・ツール**（バージョンは元リポジトリの記載どおり）

| | `main` | `kafka-demo-test` |
|---|---|---|
| ブローカー | RabbitMQ `rabbitmq:4.1-management` | Kafka `apache/kafka:4.3.1`（KRaft） |
| クライアント | Go 1.25 + `amqp091-go` v1.13.0、Kotlin 2.4.10 + `amqp-client` 5.28.0、.NET 10 + `RabbitMQ.Client` 7.1.2 | Kotlin 2.4.10、`kafka-clients` 4.3.1、Spring Boot 3.5.16（レプリケーションラボ）、JDK 21 / 25 |
| DB・ストリーム処理 | PostgreSQL 18.4 | ksqlDB 0.29.0 |
| 可観測性 | OpenTelemetry → Jaeger 1.62.0（collector なし） | collector の `kafkametrics` → Prometheus → Grafana 13.1.0 |
| 障害注入・検証 | `iptables`、シェルのハーネス（`test/`） | `VerifiableProducer` / `VerifiableConsumer`、`TopologyTestDriver`、`ksql-test-runner` |
| 土台 | — | OpenTelemetry デモ（上流コミット `734e9585`） |

**リポジトリ内の文書**

- `main`: [README.ja.md](https://github.com/ruke79/messaging-lab/blob/main/README.ja.md) — RabbitMQ Order Pipeline
- `kafka-demo-test`:
  - [REPLICATION-LAB.ja.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/REPLICATION-LAB.ja.md) — レプリケーション・ラボ
  - [TRANSACTIONS-LAB.ja.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/TRANSACTIONS-LAB.ja.md) — Transactions ラボ
  - [COMMITS-AND-OFFSETS.ja.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/COMMITS-AND-OFFSETS.ja.md) — コミットとオフセット
  - [MULTI-THREADED-CONSUMER.ja.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/MULTI-THREADED-CONSUMER.ja.md) — マルチスレッドによるメッセージ消費
  - [METRICS-MANUAL.ja.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/METRICS-MANUAL.ja.md) — Kafka メトリクスの読み方
  - [STREAM-PROCESSING-LAB.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/STREAM-PROCESSING-LAB.md) — Stream processing lab（英語版が現行）
  - [src/kafka/README.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/README.md) — Kafka（英語版が現行）
  - [OPERATIONS.ja.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/OPERATIONS.ja.md)、[MULTI-NODE.ja.md](https://github.com/ruke79/messaging-lab/blob/kafka-demo-test/src/kafka/MULTI-NODE.ja.md) — 未実行の範囲を含む

**元文書が挙げている外部の資料**

- [OpenTelemetry demo](https://github.com/open-telemetry/opentelemetry-demo)
- *Kafka: The Definitive Guide*（4章・7章・8章・9章・10章）
- Mitch Seymour《Mastering Kafka Streams and ksqlDB》（O'Reilly）
- Igor Buzatović, [Multi-Threaded Message Consumption with the Apache Kafka Consumer](https://www.confluent.io/blog/kafka-consumer-multi-threaded-messaging/)（Confluent、2020年8月）
- JEP 491、Confluent Parallel Consumer（名前のみ）

`main` の README は、外部の文書・書籍・URL を挙げていません。
