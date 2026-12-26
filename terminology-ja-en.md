# 正式日英用語定義と使い分けルール（Terminology & Conventions）

本リポジトリ（GSEM V2 / ADT v2.1）で使用する表記の基準です。Issue・PR・派生ドキュメントでは本定義に従ってください。

## 1. 最上位ルール（系譜と大文字・小文字）

- **ADT：** 事故掘削理論 / **Accident Drilling Theory**（`digging` は誤変換・非推奨）
- **GSEM：** 汎用構造掘削モデル / **General Structural Excavation Model**（`発掘` は旧表記・非推奨）
- **大文字 `V2` と小文字 `v2` の使い分け：**
  - パイプライン全体・世代総称：**`GSEM V2`**（例：GSEM V2 Framework）
  - 個別モジュール：**`GSEM v2`** / **`GSEM-G v2`** / **`GSEM-R v1.1`**
- **外側集計の呼称：** AI外側の集計・グラフ化は `（ADT）` と略記せず、「決定論的集計（deterministic aggregation）」と表記する。

## 2. コアモジュール対照

| 略称・工程 | 日本語表記 | 英語表記 | 役割・境界 |
| :--- | :--- | :--- | :--- |
| **ADT** | 事故掘削理論 | Accident Drilling Theory | 多重防壁の穿孔・貫通力学を扱う元理論 |
| **Step 0-B** | 証拠層タグ付け・前処理 | Evidence-Layer Tagging Preprocessor | 事実単位分解と `F-xx` / `U-xx` 暫定付与 |
| **Step 0-A** | 軸定義アシスタント | Axis Builder | Scope / Baseline / Invariant と対抗軸の定義 |
| **Step 1** | 本家 GSEM v2 | GSEM v2 *(Discrete-Anchor & Two-Axis Radar)* | 3値判定（0/1/欠損）・4段階アンカー・2軸検知 |
| **Step 2** | 派生 GSEM-G v2 | GSEM-G v2 *(Qualitative Relational & Gap-Mapping)* | 因果断定禁止・観測者固定・`[空白]` 最大3件 |
| **Step 3** | GSEM-R v1.1 | GSEM-R v1.1 *(Backward-Chaining & Evidence-Triage)* | 仮説逆算・循環参照除外・代替指標への着地 |

## 3. 判定値・タグ・制御ゲート

- **3値判定：** `0（適合）` / `1（異常・乖離）` / `欠損（判定不能）` ⇔ `0 (Normal)` / `1 (Deviation)` / `Missing`
- **4段階アンカー：** `GREEN` / `YELLOW` / `ORANGE` / `RED`（日英とも大文字固定）
- **入力充足度：** `Confidence`（`HIGH` / `MEDIUM` / `LOW`）
- **証拠層タグ：** `[一次]` / `[二次]` / `[伝承/評価]` ⇔ `[Primary]` / `[Secondary]` / `[Narrative/Estimate]`
- **欠損・空白：** `[観測不能/欠損]`（Step 0-B）/ `[観測不能・非公開]`（Step 2〜3）/ `[調査可能]`
- **P-01〜P-04 追加フラグ：**
  - `P-01`：`[EARLY-LOW-CONFIDENCE]`（対象スコープ内 `[一次]` 0件時）
  - `P-02`：`[循環参照候補]`（単一申告の転記・引用時）
  - `P-03`：`[評価スコープ偏り]`（母集団・地域・正常系偏重時）
  - `P-04`：鮮度・境界ズレ確認（台帳/約款 vs 実装/現場）
- **タグ併記順（強い順）：** `[未検証完了]` / `[評価スコープ偏り]` → `[矛盾候補]` → `[循環参照候補]` / `[重複候補]`
- **制御ゲート：** `LOCK 0`（座標・タグ確定）/ `LOCK 1`（RED即時停止）/ `LOCK 2`（最終人間判断・`[空白]` 確認刻印）
