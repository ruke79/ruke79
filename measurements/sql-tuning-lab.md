# sql-tuning-lab — 測定結果のまとめ

対象: [ruke79/sql-tuning-lab](https://github.com/ruke79/sql-tuning-lab)（`main`、2026-12-24 時点）

このファイルは、リポジトリに書かれている実測値のうち代表的なものを
「目的 → 仮説 → 実測 → 結果 → 成果と今後 → 利用可能性」の順に並べ直したものです。
数値はすべて元文書からの転記で、ここで計算し直した値はありません。
元文書に仮説や原因が書かれていない項目は「記載なし」としています。

- 元文書（日本語・実測値のみ）: [docs/experiments-ja.md](https://github.com/ruke79/sql-tuning-lab/blob/main/docs/experiments-ja.md)
- 元文書（韓国語・手順と失敗記録を含む全文）: [docs/experiments.md](https://github.com/ruke79/sql-tuning-lab/blob/main/docs/experiments.md)
- 仮想スレッドの設計と結果: [docs/vthread-pinning-design.md](https://github.com/ruke79/sql-tuning-lab/blob/main/docs/vthread-pinning-design.md)

---

## 1. 測定の目的

- 2003年の2冊（Dan Tow《SQL Tuning》／Cary Millsap《Optimizing Oracle Performance》）の論点を、
  現代の PostgreSQL・MySQL・ClickHouse で実際に動かして確かめる。
  書かれていることの確認だけでなく、合わなかった箇所と自分の記述が誤っていた箇所も残す。
- 書籍の外の主題（マルチテナント分離、無停止スキーマ変更、仮想スレッドの pinning）についても、
  「よく言われていること」がどの条件で成り立ち、どこで崩れるかを数値で確かめる。
- 「説明できると言っている技術的命題を、実際に動かして再現できるか」を判定する（verify-lab）。

---

## 2. 仮説 → 実測 → 結果

### 2.1 無停止スキーマ変更（X-2 / X-3）

**目的**: `INT` の主キーが 2^31 に近づいたときに必要になる `INT → BIGINT` の型変更で、
ネイティブ `ALTER` が払う代償（書き込み停止）と、それを避ける方式の実際の停止時間を測る。

**実測条件**: 1,000万行、MySQL 8.4.11、Docker 3コンテナ、背景書き込み負荷 2,300〜3,700行/秒。
負荷が実際に流れている（TPS > 0）ことを確認してから測定。

| 方式 | 全体所要 | 書き込み停止 | 停止 / 全体 |
|---|---|---|---|
| MySQL `ALTER ... MODIFY`（ネイティブ COPY） | 17.5秒 | 15.2秒 | 87% |
| PostgreSQL `ALTER ... TYPE`（ネイティブ） | 7.8秒 | 7.6秒 | 98%（読み取りも停止） |
| MySQL gh-ost | — | 約1.1〜1.4秒 | 切り替えの瞬間のみ |
| PostgreSQL 手書き expand-contract | — | 18〜29 ms（接続再利用前は 44〜87 ms） | 切り替えの瞬間のみ |

gh-ost のチャンクサイズを 100 → 10,000 に上げると全体所要は 1,260.3秒 → 120.0秒になりますが、
cutover のブロックは 1,099 / 1,431 / 1,121 ms でチャンクサイズに依存しません。

**仮説と違った点、その原因**

| 当初の認識・仮説 | 実測 | 原因 |
|---|---|---|
| gh-ost の cutover は一桁 ms（当初の記録は「6〜12ms」） | 1,099〜1,431 ms（約100〜200倍） | **測定側のバグ**。背景負荷のローダーが複数の statement をまとめて送り、結果もまとめて出力していたため、止まっていた区間がログから消えていた。1 statement ごとに結果を読む同期的なローダーに書き直して測り直した |
| 約1秒の正体は `atomicCutOver()` / `retryOperation()` の固定1秒リトライ（記事へのコメントでの指摘） | 反証。`ExpectProcess()` は 0.67ms で初回成功し、リトライは発生していない | — |
| 約1秒の正体は binlog の往復遅延（自分の推測） | 反証。往復自体は 1ms 未満 | gh-ost 自身の `executeWriteFuncs()` の**アイドル1秒 sleep**。sleep を 10ms にパッチして 1,000万行で A/B 測定すると、`waitForEventsUpToLock` の duration は 975.8ms → 10.55ms、cutover ブロックは 1,072〜1,431ms → 178〜468ms |
| PostgreSQL に gh-ost の戦略（`lock_timeout` + リトライ）を移植すれば cutover が短くなる | **29倍悪化**（29,236ms） | PostgreSQL のロック待ち行列は FIFO で、短く失敗するたびに新しい書き込みが後ろに並び、累積の停止時間が伸びる |
| PostgreSQL の cutover が約1,034ms に張り付くのは背景負荷の接続数のせい | 反証（接続数 1 → 4 で変わらず） | **autovacuum**。バックフィルが積んだ dead tuple を掃除中の autovacuum がロックを譲るかどうかの判定周期が `deadlock_timeout`（既定1秒）に縛られていた。バックフィル中だけ止めると 23.5倍改善 |
| 残った 44〜87 ms はロック待ち | ロック待ち自体は 1ms 未満（0.6〜0.9ms） | 毎回新しい接続を張るコスト。接続を再利用して 18〜29 ms |

**レプリカ遅延によるスロットル**（対照群つき）: 遅延なしのレプリカでは 270.1秒で完了（スロットル 10行）、
遅延75秒のレプリカでは 450.1秒でタイムアウトし未完了（449行）。

### 2.2 待ち行列の「膝」はどこか（M-4）

**目的**: 同時接続数を振って TPS と応答時間の曲線を描き、R = S + W の待ち時間 W が支配的になる点を見つける。

**仮説**: 膝はコア数に一致する（`clients ≤ CPU コア数`）。

**実測**: PostgreSQL 16.13、4 CPU コア、`scale=10`、各20秒。4 clients で 4,642 TPS、
それ以上は伸びず、64 clients では応答時間の 96% が待ち時間。

**結果（仮説は撤回）**: ワークロードと機器を変えて測り直すと、膝はコア数の1倍から16倍まで散らばりました。

| ワークロード | エンジン | コア | 膝 | コア比 |
|---|---|---|---|---|
| `pgbench` tpcb-like | PostgreSQL 16.13 | 4 | 4 | ×1 |
| `sysbench` `oltp_read_write` | MySQL 8.0.46 | 4 | 8〜16 | ×2〜4 |
| `pgbench` tpcb-like | PostgreSQL | 32 | 128 | ×4 |
| `sysbench` `oltp_read_write` | MySQL 8.4.11 | 32 | 512 | ×16 |

**原因**: 膝を決めるのはコア数ではなく、1トランザクションが CPU を掴んでいる割合。
32コアの PostgreSQL では判定式（`TPS倍 < 1.3` かつ `遅延倍 > 1.5`）が機能しなかったため、
クライアント1増あたりの限界 TPS（128→160 で 59.6 → 20.9）を併用して膝を特定しています。

### 2.3 仮想スレッドの pinning（X-6）

**目的**: 「JDBC 呼び出しがキャリアを掴んだままになる。JDK 24（JEP 491）で解消された」という命題を
スループット・レイテンシ・タイムアウトの数値で再現する。あわせて、pinning が消えれば DB のスループットも上がるのかを確かめる。

**仮説**: 測定前に H1〜H6 を固定。H1 の予測値は JDK 21 で ≈ 400 ops/s、JDK 25 で ≈ 5,000 ops/s（約12倍）。

**実測条件**: 同じ jar（`--release 21`）を JDK 21.0.13.1 と 25.0.5 で実行。ホスト 24コア、
PostgreSQL 16.15（同一ホストのコンテナ）、Spring Boot 4.2.0、HikariCP 7.1.0、pgjdbc 42.7.14（H4 のみ 42.5.6）。
キャリア 4、プール 50、`pg_sleep` 10 ms、ウォームアップ 10秒 + 測定 30秒、396セル。

| 仮想スレッド・256 タスク | JDK 21 | JDK 25 |
|---|---|---|
| ロックなし | 4,887 ops/s | 4,881 |
| `synchronized` 内で接続取得＋クエリ | 392 | 4,884 |
| 同じ区間を `ReentrantLock` で | 4,889 | 4,881 |
| `synchronized` 内で接続待ちだけ | 0（デッドロック） | 4,883 |
| ロックなし＋pgjdbc 42.5.6 | 390 | 4,885 |

**結果**: 6件のうち 4件 CONFIRMED、1件（H6）未測定、1件（H3）は基準の立て方が誤っていた。

| 仮説との差 | 原因 |
|---|---|
| H1: 倍率は予測どおり（12.5倍）だが、形が違った。「頭打ち」ではなく 4タスクだけが回り続け、256 中 252 が 30秒間一度も実行されない | pin されたスレッドはアンマウントする隙がなく、キャリアを譲らない。p99 は完了したタスクしか数えないので 10.3 ms で正常に見える |
| H1 の基準に「tasks ≥ プールサイズ」の条件を書き漏らした（tasks=16 では 4.0倍） | tasks=16 では上限がプールではなくタスク数になる |
| H3: 予測（停滞・タイムアウト）より強く、JDK 21 でスループットがちょうど 0 | 待機側がキャリア 4本をすべて pin し、接続を持つ側は DB の応答が来ても再マウントできず返却できない |
| H3 の基準「JDK 25 はタイムアウト 0」が不成立 | 基準がプール待ちのタイムアウトを考慮していなかった（pinning と無関係に発生する） |

測定ツール側にも問題が出ています。測定ツール自体が飢餓に陥ったため測定経路からブロッキングを除き、
JFR の `RecordingStream` は 2,720件中 41件しか受け取れなかったためファイルダンプ方式に変更。
スループットの分母の偏り（最大 0.4%）はコードレビューで見つけ、結論に影響がないことを確認しています。

### 2.4 クエリチューニング（T-1〜T-9）

書籍の主張を確認対象としており、項目ごとの数値的な事前仮説は元文書に記載がありません（T-2 を除く）。

| 項目 | 確認した主張 | 実測（条件） | 結果 |
|---|---|---|---|
| T-1 統計とインデックス | 統計がないとプランが崩れる | TPC-H SF=0.5、PostgreSQL 16。統計なし 1,296 ms → `ANALYZE` 後 375 ms → インデックス追加 215 ms | 統計なしでは推定行数が 7,461倍ずれる。`ANALYZE` だけで 3.5倍 |
| T-2 転換点 | 書籍の「20% / 0.5% 法則」 | `lineitem` 300万行、`random_page_cost=1.1` | この環境での切り替わりは選択率 25% 付近。SF=10 ではインデックス追加後に遅くなったクエリが2本 |
| T-3 結合方式 | 論理読み取りが少ないほうが速い | 同じクエリ・同じデータを2台で。機器A: NL 216 ms / Hash 429 ms、機器B: NL 234 ms / Hash 144 ms | 勝者が逆転。buffers は Hash が 6.5分の1 でも機器A では遅い |
| T-7 `NOT IN` と NULL | — | `store_sales` 200万行、PostgreSQL 16.13 | NULL 1件で `NOT IN` の結果が 73行 → 0行。速度も 377.4 ms 対 47.4 ms |
| T-7 `work_mem` の崖 | — | 同上 | 32MB 以上で約1秒、30MB 以下で 180秒超。2MB の差でプラン種別が変わる |
| T-8 複合・カバリング | — | TPC-DS、4ラウンド交差測定 | 25.72 → 2.63 ms（9.8倍）、probe buffers は 13分の1 |
| T-9 事前集計・非正規化 | 書籍10章の「箱の外」の解 | TPC-H SF=0.5 | 400.3 ms → 0.1 ms。代償として更新コスト 28.5 → 404.8 ms（14倍）、顧客1件の変更で 40行更新 |

T-2 と T-3 で書籍・通説と結果が分かれた原因の詳細は元文書の各節にあります
（日本語サマリは結果のみを載せています）。

### 2.5 コミットとチェックポイント（M-6 / M-7）

事前仮説は記載なし。

- **M-6**: `synchronous_commit` を `off` にすると TPS が 2.1〜2.3倍（8 clients / 30秒、各2回）。
  この差分がコミットごとの fsync 待ちの値段。
- **M-7**: `max_wal_size` を 1GB → 256MB にすると、TPS は 12%、p99 は 10% の悪化に見えるが、
  最大応答時間は 69.4 ms → 3,745.9 ms（54倍）。平均と p99 だけでは見逃す劣化。

### 2.6 マルチテナント分離（X-1）

**目的**: 共有テーブル・パーティション・スキーマ分離の3戦略が、同じデータの上でどこで分かれるかを確かめる。

**実測条件**: `store_sales` 200万行、12テナント、PostgreSQL 16、4 CPU、4回の最小値。

**結果**: 単一テナントの読み取りは 1.82〜2.83 ms でほぼ差がない。分かれたのは次の点です。

- `WHERE` を書き忘れたとき、共有テーブルとパーティションは 2,000,000行が見える（漏洩）。
  RLS とスキーマ分離は 166,658行（隔離）。パーティションは隔離の保証ではない
- 横断集計はスキーマ分離が最速（13.1 ms）だが、クエリは 1,601字（`UNION ALL` ×12）、DDL は 12回
- 騒がしい隣人による低下は共有 1.35倍、パーティション 1.20倍、スキーマ分離 0.91倍

**仮説と違った点**: MySQL 版（TPC-DS）で「隣人のクエリが 6倍安くなるので被害も減る」と予想したが、
被害は逆に増えた（+0.0100秒 → +0.0130秒）。隣人は固定回数を実行するため、1回が安くなると頻度が上がるのが原因。
また TPC-H × PostgreSQL で「スキーマ分離が最速」とした結論は、SF=10 の交差測定で差が誤差内（2.6%）に収まり撤回。
原因は固定順序・単発測定による偏りでした。

### 2.7 命題の実行検証（verify-lab）

**目的**: 1ケース = 面接の質問1件 = 「その回答の命題を実行で再現できるか」。命題そのものが仮説です。

**実測**: Spring 7・JPA 7・並行処理 5・JVM 7・DB 25 の計51件を PostgreSQL 16.13（プライマリ＋ストリーミングレプリカ）で実行。
Kafka 3.9.1（KRaft 単一ノード）で MSA 命題 7件。

**結果**: 51件すべて CONFIRMED、Kafka 7件すべて CONFIRMED。Spring Boot 4.2（Hibernate 7.4）移行後も JDK 21・25 の両方で同じ。

| 途中で仮説と違った点 | 原因・対応 |
|---|---|
| JPA-06 が一度 REFUTED | 「コレクション fetch join + ページングは全件をメモリで切る」は Hibernate 6 では正しいが、Hibernate 7 はルートエンティティをサブクエリで DB 側ページングする。命題を「バージョンによって答えが変わる」形に書き直した |
| CDC（DB-10）が判定できない | `wal_level=replica` では判定不能。`logical` は UPDATE あたり WAL が約80バイト増えるため、測定基準は `replica` に戻した |
| レプリケーション遅延が再現しない | 同一ホストでは数ミリ秒で追いつく。`recovery_min_apply_delay=2s` で観測窓を開けて再現 |

実物で検証する代償も測っています。所要は Kafka が1件あたり 6.9秒、Spring が 12ミリ秒（500倍以上）。

個々の命題ごとの観測値は実行時に生成されるレポートと `verify_result` テーブルに記録され、
リポジトリの文書には分類ごとの件数と判定の合計のみが載っています。

---

## 3. 測定の成果

- **測定方法そのものの誤りを見つけて直した**。gh-ost の cutover（6〜12ms → 1,099〜1,431ms）は、
  同じローダーを使っていた PostgreSQL 側の記述まで遡って訂正。以後、背景負荷のローダーは同期式に統一
- **「既知の解法」を持ち込む前に、何が待たせているかを見る**という手順が数値で裏付けられた
  （gh-ost の戦略を PostgreSQL に移植して 29倍悪化 → `pg_locks` のサンプリングで autovacuum を特定して 23.5倍改善）
- **コメントで受けた指摘と自分の推測の両方を、ソースを読みパッチを当てて反証**し、gh-ost の約1秒の原因を確定
- 自分の記述の撤回を記録として残した（「膝 = コア数」、「スキーマ分離が最速」、H3 の判定基準）
- 平均や p99 では見えない劣化（M-7 の最大応答時間、X-6 の飢餓タスク数）を、別の指標を足して捉えた

---

## 4. 今後の目標・拡張

元文書が未了・残課題として挙げているものです。

- **X-5 オンラインインデックス作成**: 512行での構造確認のみ。1,000万行の Docker 構成で
  MySQL ①②・PostgreSQL ①②③ を測り直すまでは X-2 / X-3 と同じ水準の数値として扱えない
- **X-6 H6**: pgbench の実クエリとプールサイズ sweep で、DB 側の膝との関係を測る（未測定）
- **X-6 H3**: 基準を「pinning 起因のタイムアウト」に改めて数え直す
- **M-4**: 32コアで 256 clients 以上の挙動は未確認（256 の行は無効として扱っている）

---

## 5. 利用可能性

**使える場面**

- `INT → BIGINT` など型変更を伴う DDL の方式選択。列の追加・削除は道具が要らず、
  gh-ost などが要るのは型変更を伴う DDL だけ、という判断の根拠になる
- PostgreSQL で大量バックフィルの直後に cutover する計画では、バックフィル中に対象テーブルの autovacuum を止める
- cutover は接続を張り直さず、同じ接続の上で実行する
- 接続プールのサイズを「コア数 × N」で決めない（どの N でも外れる）。sweep で膝を測る
- JDK 21 で仮想スレッドを使う場合、ブロッキング経路の `synchronized` は性能ではなく正しさ（デッドロック）の問題になりうる。
  ドライバのバージョンも確認する。仮想スレッドにしても同時実行数の制限は必要
- フレームワークのバージョン移行のたびに verify-lab を流し直し、挙動が変わった命題を検出する

**そのままでは使えない条件**

- **機器依存**: T-3 のように同じデータでも機器を変えると勝者が逆転する。絶対値ではなく「どの条件で何が起きるか」を読む数値
- **スケール**: 多くは SF=0.5（300万行）／`store_sales` 200万行の縮小スケール。1,000万行は X-2 / X-3 のみ
- **X-2 の再測定値**は実験用の `FSYNC_MODE=fast` で取っている
- **X-6** は DB が同一ホストのコンテナ。Boot 3.3 時代の結果とは比較できない
- **TPC の公式結果ではない**。独自計測であり監査を受けていない

---

## 6. 参照した技術・文書

**技術・ツール**（バージョンは元文書の記載どおり）

| 用途 | 技術 |
|---|---|
| プロジェクト | Spring Boot 4.2（Java 21）、Gradle マルチモジュール |
| データセット | TPC-H（dbgen）、TPC-DS（dsdgen / dsqgen）、pgbench、sysbench、GitHub Archive |
| DB | PostgreSQL 16 / 16.13 / 16.15、MySQL 8.0.46 / 8.4.11、ClickHouse |
| スキーマ変更 | gh-ost、手書きの expand-contract（シャドウ列＋トリガ＋バッチ `UPDATE`＋`RENAME COLUMN`） |
| 仮想スレッド | JDK 21.0.13.1（Ubuntu OpenJDK）、JDK 25.0.5+8-LTS（Temurin）、HikariCP 7.1.0、pgjdbc 42.7.14 / 42.5.6、JFR `jdk.VirtualThreadPinned` |
| verify-lab | Hibernate 7.4.15、Kafka 3.9.1（KRaft 単一ノード）、Grafana（17パネル） |

**リポジトリ内の文書**

- [README.md](https://github.com/ruke79/sql-tuning-lab/blob/main/README.md) — 主な実測結果
- [docs/experiments-ja.md](https://github.com/ruke79/sql-tuning-lab/blob/main/docs/experiments-ja.md) — 実測結果サマリ（日本語）
- [docs/experiments.md](https://github.com/ruke79/sql-tuning-lab/blob/main/docs/experiments.md) — 手順・スクリプト・失敗記録・考察の全文（韓国語）
- [docs/vthread-pinning-design.md](https://github.com/ruke79/sql-tuning-lab/blob/main/docs/vthread-pinning-design.md) — X-6 の設計・予測・判定。生 CSV は [docs/results/x6-vthread/](https://github.com/ruke79/sql-tuning-lab/tree/main/docs/results/x6-vthread)
- [verify-lab/README.md](https://github.com/ruke79/sql-tuning-lab/blob/main/verify-lab/README.md) — 命題検証ラボ
- [NOTICE](https://github.com/ruke79/sql-tuning-lab/blob/main/NOTICE) — 第三者の素材とベンチマークに関する注記
- 再現スクリプト: `scripts/mysql-osc/`、`scripts/pg-osc/`、`scripts/mysql-index/`、`scripts/pg-index/`、`scripts/verify/`

**元文書が挙げている外部の資料**

- Dan Tow《SQL Tuning》
- Cary Millsap《Optimizing Oracle Performance》
- JEP 491（JDK 24 での `synchronized` の pinning 解消）
- gh-ost のソース（`github/gh-ost`、`go/logic/migrator.go` の `waitForEventsUpToLock()` と `executeWriteFuncs()`）
- GitLab・Shopify が公開している expand-contract のパターン（元文書は名前のみ挙げ、リンクはなし）
- [TPC](https://www.tpc.org/)、[GH Archive](https://www.gharchive.org/)
