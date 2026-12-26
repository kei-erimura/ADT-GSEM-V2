# ADT v2.1 校正スクリプト仕様（`calibrate_site_profile.py`）

`adt_v21_engine.py` の `SiteProfile`（`k_base`・`k_maint`・`e_base`・`voluntary_baseline_density`）を、過去3〜6か月の平時CSVログから決定論的に算出・版管理するスクリプト仕様（Python 3.10+ 標準ライブラリのみ、暗黙の現在時刻は不使用）。

## 1. 校正ロジックと事故・汚染防止ルール

* **`e_base`（平時曝露量基準）：** `as_of_date` から遡る非重複30日窓（最大6窓）のうち、`PRODUCTION` かつ非除外の有効稼働日が10日以上の平時窓について、曝露量合計の中央値（`p50`）を採用。
* **`k_base`（通常稼働の飽和基準点）：** 各平時窓の終了日時点スナップショットにおける normal クラスタ負荷密度 $\rho_k$ の中央値（または `p75`）＋下限 `k_floor`（初期値1.0）。backlog キャップ（$0.30 \times K_k$）との循環参照を回避するため backlog は非算入。
* **`k_maint`（定修イベント別枠の基準点）：** `TURNAROUND_MAINT` 非除外の連続稼働日（2日超の空きで別イベント分割）ごとの負荷密度の中央値／`p75`＋`k_floor`。実績不足時は既存値へフォールバック（`FALLBACK_TO_EXISTING`）。
* **`voluntary_baseline_density`（任意報告ベースライン）：** `PRODUCTION` 平時窓内に報告された `improvement_request` / `near_miss_minor` の `(reporter_hash or shift_id or record_id, reported_at)` 重複排除件数 ÷ 窓曝露量 の中央値（`median` / `p75` / `weighted_mean` 切替可）。Track 1除外分の期限内要望も分子に算入し、定修分は除外。
* **タイムトラベル補正（未来リーク抑止）：** `reported_at > window.end_date` および除外日を除外。`verified_at > window.end_date` の `closed_verified` は窓終了日時点の `open` 状態へ戻して評価。
* **異常窓除外と逆転チェック（バックテスト）：** アクティブな `sif_potential` または `SD_01=1` を含む窓はデフォルトで平時算出から除外。候補プロファイルで `run_stage1()` を再実行し、`ORANGE` / `RED` で捕捉できるか自動検証（未捕捉時は `BACKTEST_MISSED_ANOMALY` 警告）。

## 2. 入力CSVフォーマット（UTF-8 / UTF-8 BOM対応）

* **`exposure_daily.csv`（日次稼働実績）：** 必須列＝`date, line_id, op_mode, exposure, is_baseline_excluded`（任意列＝`exclusion_reason`）。同一 `line_id × date` の重複や負の `exposure` は Fail-Closed エラー。
* **`records_history.csv`（Stage 0-B / LOCK 0 確定済み履歴）：** 必須列＝`record_id, line_id, asset_id, hazard_code, source_type, evidence_tier, status, L1〜L5, core_flags 4列, SD_01〜04, excerpt, reported_at, op_mode, reporter_hash, shift_id, sla_due_at, verified_at, verification_evidence_json, core_flag_verified, sd_flag_verified, missing_fields`。フラグ列は `0 / 1 / 空欄（None）` のみ許可。`verification_evidence_json` はJSON配列文字列、`missing_fields` はセミコロン区切り。

## 3. 初期デフォルト設定（`CalibrationConfig`）

* **窓・下限：** `window_days＝30`、`max_windows＝6`（3〜6か月）、`min_prod_windows＝3`、`min_active_days_per_window＝10`。
* **定修・統計・境界：** `maint_event_gap_days＝2`、`min_maint_events＝1`、`k_method＝median`、`vol_method＝median`、`k_floor＝1.0`、`k_cap＝None`。
* **ガード・出力：** `exclude_anomaly_windows＝True`、`drift_warn_ratio＝0.30`（±30%超で `LARGE_DRIFT_WARNING`）、`rounding_digits＝4`。

## 4. 版管理・追記専用ハッシュチェーン台帳（`profiles/<site_id>/<line_id>/`）

* **`v<X.Y.Z>.json`（不変スナップショット・上書き禁止）：** `schema_version`、`version`、`parent_version`、`approval_status`（`CANDIDATE`）、`site_profile`、入力CSV2本・ベースプロファイルのSHA-256、`calibration_report`（窓別メトリクス・差分・バックテスト・警告）を保存。
* **`registry.jsonl`（追記専用・SHA-256ハッシュチェーン）：** `GENESIS` 起点で `event_seq` / `prev_entry_sha256` / `entry_sha256` を連鎖記録。イベント種別＝`CALIBRATED` / `APPROVED` / `SUPERSEDED` / `ROLLED_BACK`。
* **`active.json`（本番ポインタ）：** 一時ファイル＋原子的リネームで更新。`load_active_profile()` は必ず `verify_registry()` でハッシュ連鎖・スナップショット改ざん・ポインタ整合を検証した上で `SiteProfile` とバージョン番号を返却。
* **人間ロックゲート：** `calibrate` は `CANDIDATE` 保存のみで本番反映しない。`promote` / `rollback` は `actor` と `reason` が必須。`LARGE_DRIFT_WARNING`・`BACKTEST_MISSED_ANOMALY`・`INSUFFICIENT_HISTORY_WINDOWS` 発生時は `--allow-warnings` 指定がない限り昇格をブロック。

## 5. 主要関数と CLI サブコマンド

* **主要関数：** `load_site_profile_json` / `load_exposure_csv` / `load_records_csv` / `build_production_windows` / `build_maint_events` / `calibrate_site_profile` / `compute_profile_diff` / `save_candidate_version` / `verify_registry` / `load_active_profile`。
* **CLI：**
  * `demo`：合成4窓（定修1イベント＋重大未遂1件）で校正→承認→ハッシュ検証を一括確認。
  * `calibrate`：CSVとベースJSONから `CANDIDATE` 版スナップショットを生成。
  * `promote`：警告・差分確認後に人間承認で `active.json` を切替。
  * `rollback`：履歴を削除せず旧スナップショットへ切り戻し。
  * `verify`：ハッシュチェーン・全スナップショット・`active.json` の整合検証。

## 6. 実務適用時の注意点・残タスク

* **タイムトラベル復元の限界：** 最新スナップショットのみで `verified_at` が空欄の `closed_verified` は過去 `open` 状態へ復元不能。監査DBの状態履歴から窓終了日スナップショットを切り出す運用を推奨。
* **`k_floor` と `p75`：** 発生が稀なレイヤ（L5等）では `k_floor` が過敏反応を抑止。平常時の揺らぎを抑える場合は `--k-method p75` を選択。
* **ゼロベースライン警告：** `SILENCE_CHECK_DISABLED_ZERO_BASELINE` が出た場合、任意報告習慣自体が未定着のため架空値を入れず運用課題として別枠管理。
* **再校正トリガー：** 四半期／年次、設備レイアウト・ライン変更、`exposure_unit` 変更、`LARGE_DRIFT_WARNING` 継続時。`case_state.json` に `profile_version` を刻印して再現性を確保。
