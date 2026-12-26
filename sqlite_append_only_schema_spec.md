# ADT v2.1 SQLite Append-Only永続化スキーマ＆リポジトリ仕様

`adt_v21_engine.py` のクラスタ履歴・`superseded_by_cluster_id`・`audit_log`・`LOCK_SD_RELEASE` 二重承認、および `calibrate_site_profile.py` の版管理を、`UPDATE / DELETE` を一切使わない追記専用（Append-Only）設計へ移行する仕様（2026/12/23 時点）。

## 1. モジュール構成・推奨PRAGMA

* **`schema_adt_v21.sql`（DDL）：** 全12テーブル＋4投影ビュー＋業務不変条件トリガー7種＋全12テーブルの `UPDATE/DELETE` 禁止トリガー（24個）。`json_valid()` はSQLiteビルド依存回避のためリポジトリ層で検証。
* **`sqlite_append_only_repo.py`（最小リポジトリ層）：** Python 3.10+ 標準ライブラリのみ。`isolation_level=None` ＋ `BEGIN IMMEDIATE` によるネスト安全トランザクション `tx()` でハッシュ連鎖競合を防止。
* **推奨接続PRAGMA：** `foreign_keys = ON` / `journal_mode = WAL` / `synchronous = FULL` / `busy_timeout = 5000`。

## 2. Append-Only テーブル構成（全12テーブル・UPDATE/DELETE禁止）

* **A. 入力事実・検証確定層：**
  * `raw_records`：Stage 0-B投入事実（`core_flag_verified=0` / `sd_flag_verified=0` 固定、`record_sha256` 刻印）。
  * `record_verifications`：人間・一次検証の確定イベント（`core_flag` / `sd_flag` / `status_closed_verified`、`evidence_tier` は `primary`/`secondary` 限定）。
* **B. クラスタ履歴・置換層：**
  * `clusters`：クラスタ本体（`parent_cluster_id`、`recurrence_count`、`unlinked_missing_asset` 隔離）。
  * `cluster_members`：`record_id UNIQUE` で1レコード1クラスタ所属を強制。
  * `cluster_supersessions`：`superseded_by_cluster_id` をUPDATEせず1回限りのINSERTで記録（`old_cluster_id` 主キー・`new_cluster_id UNIQUE`・自己置換禁止）。
* **C. SD-01 4状態遷移・LOCK_SD_RELEASE二重承認層：**
  * `sd01_release_batches`：5必須ゲート申請（否決・未充足の申請も監査証跡として保存）。
  * `sd01_release_approvals`：`UNIQUE(release_batch_id, actor_id)` および `UNIQUE(release_batch_id, actor_role)` で同一人物・同一ロール2名による偽装を禁止（`actor_role`: `site_owner` / `independent_safety` / `external_advisor` / `site_head`）。
  * `sd01_state_events`：4状態遷移イベント履歴（`probation_recurred` フラグ含む）。
* **D. `calibrate_site_profile.py` 版管理層：**
  * `profile_snapshots`：`approval_status='CANDIDATE'` 固定の不変スナップショット（`site_id, line_id, version` 主キー）。
  * `profile_registry_events`：`site_id × line_id` 単位の追記専用ハッシュチェーン台帳（`CALIBRATED` / `APPROVED` / `SUPERSEDED` / `ROLLED_BACK`）。
* **E. 実行証跡・監査ログ層：**
  * `stage1_runs`：Stage 1実行結果（`profile_snapshots` FK参照・`output_sha256` 刻印）。
  * `audit_log`：`GENESIS` 起点のSHA-256ハッシュチェーン監査ログ（`blanks_checked` 保持）。

## 3. 最新状態投影ビュー（4ビュー）

* `v_record_latest_verification`：`raw_records` をUPDATEせず最新確定フラグ・`verified_date_override` を投影。
* `v_sd01_current_state`：各クラスタの最新SD-01状態と `ever_relapsed` を投影。
* `v_clusters_current`：`clusters` に `superseded_by_cluster_id`・`sd01_state`・`sd01_ever_relapsed` を結合投影。
* `v_active_profiles`：`active.json` 相当の本番ポインタ（最新 `APPROVED` / `ROLLED_BACK` を投影）。

## 4. 業務不変条件・ロック強制トリガー（7種）

* `trg_sd01_enforce_prev_state`：初回は `NULL → SD_OPEN_LOCKED`、以後は `from_state` と現在状態の一致を強制。
* `trg_sd01_enforce_transition_edge`：`SD_OPEN_LOCKED → SD_CONTAINED → SD_PROBATION / SD_OPEN_LOCKED → SD_CLEARED / SD_OPEN_LOCKED` の正当エッジのみ許可。
* `trg_sd01_enforce_relapse_state`：`probation_recurred=1` は `SD_PROBATION → SD_OPEN_LOCKED` 限定。
* `trg_sd01_enforce_release_lock`：`SD_PROBATION` 遷移時に ①`release_batch_id` 必須、②再発済み親クラスタの再昇格禁止（子クラスタ作成を強制）、③5必須ゲート充足、④`REJECTED` 非混入、⑤`site_owner` ＋ 異なる `actor_id` の `independent_safety` / `external_advisor` 二重承認、⑥`primary_root_cause=0` 時の `site_head APPROVED` 必須 を強制。
* `trg_audit_chain_prev_hash`：`audit_log` の `prev_entry_sha256` 連鎖を強制。
* `trg_audit_lock2_blanks`：`LOCK_2` の `APPROVED` 時に `blanks_checked=1` を強制。
* `trg_profile_registry_guards`：対象スナップショット存在・`event_seq` 連番（1始まり）・`prev_entry_sha256` 連鎖・`profile_sha256` 一致を強制。

## 5. `AppendOnlyAdtRepository` 主要メソッド

* **トランザクション：** `tx()`（ネスト安全 `BEGIN IMMEDIATE`）。
* **入力・検証：** `append_raw_record()` / `append_record_verification()` / `load_raw_records()`。
* **クラスタ：** `create_cluster()` / `link_record_to_cluster()` / `supersede_cluster()` / `get_cluster_current()`。
* **SD-01：** `open_sd01_cluster()` / `transition_sd01_state()` / `submit_sd01_release_batch()` / `record_sd01_approval()` / `release_sd01_to_probation()` / `relapse_sd01_from_probation()`。
* **版管理：** `save_candidate_profile()` / `switch_active_profile()` / `verify_profile_registry()` / `load_active_profile()`。
* **実行証跡・監査：** `record_stage1_run()` / `append_audit_event()` / `verify_audit_chain()`。

## 6. 移行・実運用上の境界と残タスク

* **JSONファイル版管理とのハッシュ差：** ファイル側の `sha256_file` とSQLite側の `canonical_json_bytes` ハッシュは別系統。移行時は `event_seq` 昇順で投入後に `verify_profile_registry()` で整合検証する。
* **SQLite単体の改ざん耐性の限界：** OS上のファイル書換権限を持つ管理者によるトリガーDROP等は単体では防げないため、日次で `audit_log` と `profile_registry_events` の `head_entry_sha256` を外部WORMストレージ等へアンカー出力する運用を推奨。
* **並列性とスケーリング：** 単一ホスト軽量運用は `WAL ＋ busy_timeout=5000 ＋ BEGIN IMMEDIATE` で対応。複数ノード同時書込や高頻度規制監査要件では同一スキーマのまま PostgreSQL へ移行。
