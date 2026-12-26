# ADT v2.1 最小オーケストレーターCLI仕様（`orchestrator_cli.py`）

`load_active_profile()`・`stage0b_adapter.py`・`adt_v21_engine.py`・`build_step2_gsem_g_payload()`・`sqlite_append_only_repo.py` の5モジュールを1本のCLIに統合し、人間ロック（`LOCK_0` / `LOCK_1` / `LOCK_SD_RELEASE` / `LOCK_2`）とハッシュチェーン監査証跡を一貫制御する仕様（Python 3.10+ 標準ライブラリのみ／2026/12/23 時点）。

## 1. モジュール構成・前提ファイル

* **同一ディレクトリ配置：** `adt_v21_engine.py`（統合ギャップ2件パッチ適用済）、`stage0b_adapter.py`、`calibrate_site_profile.py`、`schema_adt_v21.sql`、`sqlite_append_only_repo.py`、`orchestrator_cli.py`、`test_orchestrator_cli_e2e.py`。
* **外部依存：** 本体は標準ライブラリのみ。テスト実行時のみ `pytest` を使用。

## 2. CLIサブコマンド（9種）とゲート遷移

* **`init`：** Append-Only SQLite DBとトリガーを初期化。`--profile-registry-dir` 指定時はファイル版 `active.json` の現行版を初回同期。
* **`ingest`：** Stage 0-B JSONを `adapt_stage0b_output()` でFail-Closed検疫し `raw_records` へ追記、`quarantined.json` と bundle JSON を出力して `WAITING_LOCK_0` 停止（全件破損／トップ必須キー違反時はDB書込せず終了コード 3・`FAILED_CLOSED`）。
* **`verify-record`：** `raw_records` を不変のまま `record_verifications` へ検証確定イベント（`core_flag` / `sd_flag` / `status_closed_verified`）を追記。
* **`lock0-approve`：** `LOCK_0` の `APPROVED` / `RETURNED` / `REJECTED` を `audit_log` にハッシュチェーン刻印。
* **`run`：** `LOCK_0` 承認済みを検査→版検証済みプロファイル読込→DB履歴＆`SD01Tracker`復元→`run_stage1()` 集計＆クラスタ同期→`stage1_runs` 記録・`case_state.json` 出力。
  * `RED` / `SD-01` / `SIF-EVENT` / `SD01-RECURRENCE-RELOCK` 該当時は `WAITING_LOCK_1` 停止（Step 2ペイロード未出力）。
  * その他の要深掘り（`ORANGE` / `auto_green_blocked`）はスカラー値遮断済み Step 2 ペイロードを出力して `WAITING_LOCK_2` 停止。
  * `YELLOW` は `MONITOR_ONLY`、`GREEN` は `FAST_PATH_GREEN`。
* **`lock1-approve`：** 停止ゲート解除を刻印。`--export-step2` 指定時はDBレコードと現行版で決定論的再構築し、アンカー遮断済み Step 2 ペイロードを出力。
* **`sd01`（5副コマンド）：** `contain` / `submit-batch` / `approve` / `release`（DBトリガーで5必須ゲート＋2名二重承認強制） / `clear`。
* **`lock2-approve`：** 最終人間判断を記録。`APPROVED` 時は `--blanks-checked` 必須（未指定は DB トリガーで拒否）。
* **`verify`：** `audit_log`・SQLite版台帳（＋指定時はファイル版台帳）のハッシュチェーンを一括検証。

## 3. 統合境界の安全設計（3ポイント）

* **`load_active_profile()` の二重対応とFK整合：** 既定は SQLite の `repo.load_active_profile()`。`--profile-registry-dir` 指定時はファイル側を検証読込し、`stage1_runs` FK制約を満たすよう未登録時のみ SQLite へ同期。
* **`mem_cluster_id ↔ db_cluster_id` 同期と遅延到着停止：** 既存リンク済みレコードのみでプリクラスタリングして DB クラスタIDへ逆引き解決。既存最遅 `reported_at` より古い新規レコードが到着した場合は自動処理せず停止。
* **Step 2 アンカー遮断アサーション：** `_assert_step2_anchor_blocked()` で `s_dyn` / `s_total_prov` / `s_total_max` / `layers_s_k` / `layers_rho_k` / `rejected_axis_candidates` および `raw_points_*` / `w_stat_applied` / `w_core_*` の不在を JSON 書出前に再確認。

## 4. E2E結合テスト（`test_orchestrator_cli_e2e.py`）検証範囲

* **`test_e2e_full_lifecycle`（工程1〜11）：** init ファイル版同期 → ingest 全件破損2種（終了コード3） → LOCK_0 未承認 run 拒否 → GREEN高速パス → 部分破損 ingest・verify-record・ORANGE/Step 2遮断 → SD-01 `WAITING_LOCK_1` 停止＆`lock1-approve` 出力 → sd01 承認前/同一人物/同一ロール拒否＆正当二重承認 → 試運転再発差戻し → `LOCK_2` `blanks_checked` 強制 → verify 3チェーン一括検証。
* **`test_e2e_guard_failures_and_tamper_detection`：** argparse 必須組合せ違反、アンカー遮断漏洩検知、`locked_axis` 必須キー欠損、遅延到着レコード拒否、ファイル版 `v1.0.0.json` および DB `audit_log` の改ざん検知。
* **`test_e2e_subprocess_cli_smoke`：** `subprocess.run` による実プロセス起動（`init`＋`verify`）の終了コード0と JSON 出力確認。

## 5. 実運用上の注意点

* **遅延到着レコード：** 過去日付の遡及投入は別枠のバックフィル検証バッチへ分離する前提。
* **`sd01 clear` の前提条件：** 稼働30/60日等の試運転クリア条件は DB層外（`run_stage1` 側）で判定してから呼ぶ運用契約。
* **自動マージ停止：** メモリクラスタが複数の既存 DB クラスタへまたがる場合は Fail-Closed 停止。
