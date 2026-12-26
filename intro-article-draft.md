# AIに「80点」と言わせて安心していませんか？──穴を見逃さないための“検疫パイプライン”入門

- **サブタイトル案：** 構造分析ツールがないなら、会話の作法でつくればいい。GSEM V2 / ADT v2.1 の超訳ガイド
- **想定読者：** 企業内SE・情シス、企画・PM、品質/監査担当、AIプロンプト活用に少し疲れた人
- **作成日：** 2026/12/25（GitHub向けMermaid図解組み込み版：2026/12/26）

---

## 冒頭（第1章：「85点です！」と笑うAIの怖さ）

**AIに「80点」と言わせて安心していませんか？**

会議メモを貼ったら、きれいな要約と「順調です」という講評が返ってきた。テスト合格率も99%。それなのに、本番や監査の段になって「え、その前提って誰が確認してたの？」と冷や汗をかく――。

```mermaid
flowchart LR
  A["AI: 85点・順調です"] --> B["見落とし: 欠損・偏り"]
  B --> C["検疫パイプラインで遮断"]
```

noteを眺めていると、AIの活用記事や構造分析の考察はたくさん見つかります。けれど、「じゃあ自分の現場のメモや仕様書、リリース判定のどこに穴があるかを炙り出す**実務ツール**はどれ？」と聞かれると、急に心もとなくなる。

だから、**会話の作法そのものを検疫パイプラインにしてしまおう**と考えたのが **GSEM V2** と **ADT v2.1** です。

といっても、いきなり分厚い仕様書を読む必要はありません。やることはとてもシンプルで、AIに「採点」や「辻褄合わせ」をさせる代わりに、**①事実（`F-xx`）と抜け漏れ（`U-xx`）を分ける、②見かけの高数値や転記ループを疑う、③危ないときは人間の遮断機（`LOCK`）で止める**――たったこれだけです。

まずは、現場でいちばんよく起きる「3つの錯覚」から見ていきましょう。

---

## 第2章：現場でよく見る「3つの錯覚」

AIに「順調ですか？」と聞いたとき、なぜ私たちは安心してしまうのか。理由はシンプルで、現場の資料には**「数字やチェックマークがついているけれど、中身が噛み合っていない3つの錯覚」**が混ざりやすいからです。

```mermaid
flowchart TB
  subgraph C1["錯覚1：偏った高数値"]
    A1["99.6%合格"] -.-> B1["裏側：[評価スコープ偏り]<br/>正常系・旧ロット限定"]
  end
  subgraph C2["錯覚2：転記ループ"]
    A2["チャット→チケット→週次資料"] -.-> B2["裏側：[循環参照候補]<br/>元ネタは1件のみ"]
  end
  subgraph C3["錯覚3：混線する空気"]
    A3["たぶん大丈夫＋画面要望"] -.-> B3["裏側：[未検証完了] / REQ分離"]
  end
```

1. **母集団が偏った高数値の錯覚**
   「テスト合格率99.6%」「精度99.9%」と聞くと、つい `0（問題なし）` に丸めたくなります。けれど、それが「テスト環境の正常系だけ」「昨年の旧ロット基準」だとしたら、本番の例外ルートや新条件は丸ごと手つかずかもしれません。

2. **コピペ転記のループ錯覚**
   チャットの一言がチケットになり、チケットの「対応済」が週次資料へ転記され、会議で「複数ソースで確認済み」と扱われる――。同じ1件のメモが姿を変えて何度も登場すると、根拠が分厚くなったように見えてしまいます。

3. **「たぶん大丈夫」と「画面要望」の混線**
   「たぶん目視で読めたはず」「このボタンを大きくしてほしい」という話が、完了判定や重大欠陥の議論に紛れ込むと、本当に止めるべきブレーキが効かなくなります。

---

## 第3章：ツールがないなら「駅改札」を置こう

専用の構造分析ツールがなくても、会話の順番を分けるだけで「検疫パイプライン」は作れます。**GSEM V2** は、1つのプロンプトに禁止事項を詰め込む代わりに、役割を5つの改札に分割します。

```mermaid
flowchart LR
  IN["雑多なメモ・ログ"] --> S0B["Step 0-B: 荷物検査<br/>F-xx / U-xx 仕分け"]
  S0B --> S0A["Step 0-A: 行き先看板<br/>Scope / Baseline / Invariant"]
  S0A --> S1["Step 1: 信号機<br/>0/1/欠損 × Confidence"]
  S1 --> S2["Step 2: 死角探知機<br/>GSEM-G v2（空白最大3件）"]
  S2 --> S3["Step 3: 迂回ルート案内<br/>GSEM-R v1.1（代替指標）"]
  S3 --> LOCK{"LOCK 遮断機<br/>人間が止める/通す"}
```

- **Step 0-B（荷物検査）：** 事実（`F-xx`）と、まだ見えない穴・欠損（`U-xx`）にタグを振って分ける。
- **Step 0-A（行き先看板）：** 何を基準に、どこまでを「破綻」とみなすかを最初に固定する。
- **Step 1（信号機）：** 0/1/欠損の3値と、情報の揃い具合（`Confidence`）で判定。高すぎる数字の偏りがあれば赤信号（`RED`）や自動青信号ブロックを発動する。
- **Step 2（死角探知機）：** 信号の色や点数をあえて隠した状態で、関係者と「まだ見えていない空白」を最大3つ抜き出す。
- **Step 3（迂回ルート案内）：** 根拠が弱い仮説を弾き、いま自組織で安く測れる「代替指標」へ着地させる。

そして、最後に人間が握るのが **「止める／通す」の遮断機（`LOCK`）** です。AIに最終決裁を委ねないからこそ、安心して荒く掘れます。

---

## 第4章：1分でわかる「止める判断」ミニ体験

たとえば、こんなリリース前メモが届いたとします。

> 「テスト合格率99.6%（正常系のみ）。バグチケットはクローズ済みで週次資料に転記。設計書は旧版のまま。ビルドログは7日分で期限切れ。」

ここで **ADT v2.1**（1枚で使える検疫版）や **GSEM V2** を通すと、結論は「だいたいOK」ではなく、こうなります。

```mermaid
flowchart LR
  subgraph BEFORE["Before（そのまま要約）"]
    B1["99.6%合格＋クローズ済"] --> B2["ハンコ：リリースGO!"]
  end
  subgraph AFTER["After（検疫後）"]
    A1["99.6%：スコープ偏り<br/>転記：循環参照/未検証<br/>設計書：境界ギャップ"] --> A2["RED × LOW<br/>止めて必要証拠を1行化"]
    A3["ロゴ位置2mm調整"] --> A4["REQ-BACKLOG（別枠）"]
  end
```

- **事実の隔離：** 合格率99.6%は「スコープ偏り」、転記は「未検証完了／循環参照候補」、設計書ズレは「境界ギャップ」として付箋が付く。
- **要望の分離：** 「請求書PDFのロゴを2mm右へ」は、リリース可否の主軸ではなく「あとで回す要望箱（`REQ-BACKLOG`）」へ移動。
- **着地：** 判定は **`RED × LOW`**。直すのは気合ではなく、「どの証拠が揃えば遮断機を上げられるか」の1行だけ。

---

## 第5章：あなたの仕事なら、どこから使う？

全部を最初から回す必要はありません。自分の立場に一番近い入口から触ってみてください。

```mermaid
flowchart LR
  R1["現場・点検・代理店"] --> A1["ADT v2.1 単体チャット版"]
  R2["企業内SE：PJ診断"] --> A1
  R2 --> A2["Step 0-B → Step 1"]
  R3["企業内SE：障害・コード解析"] --> A3["Step 0-B → Step 2 → Step 3<br/>※修正は別チャット"]
  R4["監査・引受・コンプラ"] --> A4["GSEM V2 5段フル通し"]
```

- **現場の週次メモ・点検・代理店報告を素早く検疫したい** → **ADT v2.1 単体チャット版**
- **基幹システムの改修やリリース判定を診たい（企業内SE・情シス）** → **ADT v2.1 単体** または **Step 0-B → Step 1**
- **障害ログやスパゲッティコードの切り分けをしたい（企業内SE・情シス）** → **Step 0-B → Step 2 → Step 3**（実際のコード修正は別チャットへ分離）
- **審査・監査・引受・コンプライアンスの盲点を潰したい** → **5段フル通し**（医療・建設・金融・保険などの検証ログが参考になります）

---

## 第6章：まとめと次のステップ

```mermaid
flowchart LR
  X["採点して安心するAI"] -.->|"役割転換"| Y["穴を隠さず止める足場<br/>（GSEM V2 / ADT v2.1）"]
```

AIに「85点」と言ってもらうのは気持ちいいけれど、現場を守るのは「どこがまだ見えていないか」を隠さない仕組みです。**GSEM V2** と **ADT v2.1** は、そのための足場として作っています。

- **まず試すなら：** 配布パックの単体チャット版（`prompts/quick/adt-v2.1-single-chat.md`）に、今日のメモを1本貼ってみてください。
- **レビュー時の合言葉（即NG基準）：** ①0.00〜1.00や%の点数が出た、②欠損や偏りが「問題なし」に丸められた、③「意識を高める」で終わった――どれかが出たら、もう1回検疫からやり直しです。

次回の本編では、実際に「罠を仕込んだサンプル」をどう通し、どこで赤ランプが点くのかを業種別にのぞいていきます。

---

## 付録：note公開時のイラスト・画像差し替え用プロンプト

GitHub上では上記の Mermaid 図解がそのまま描画されます。note等（Mermaid非対応環境）へ転載する際は、各 Mermaid をPNG画像へ書き出して貼るか、必要に応じて以下のプロンプトでアイキャッチ・挿絵を作成してください。

1. **イラスト1（アイキャッチ）：85点の札を持つAIと床の穴**
   - `Friendly editorial Japanese tech-blog illustration, two-panel comic style, clean ink outlines, muted slate blue, warm cream, and coral red accents. Left panel: cheerful robot holding up a sign reading "85 PTS" while standing on a floor with a gaping missing hole underneath. Right panel: calm engineer placing a glowing caution barrier around the hole. Flat vector aesthetic, crisp shadows, no clutter, high legibility.`
2. **図解1（3つの錯覚）：**
   - `Clean editorial infographic of three cards side by side on a light cream background, magnifying glass revealing hidden sticky notes behind each card. Card 1: high pass rate with a "bias" tag. Card 2: looping copy-paste arrows with a "circular" tag. Card 3: speech bubble with an "unverified" tag. Minimalist technical illustration, crisp vector shapes.`
3. **図解2（駅改札・5段パイプライン）：**
   - `Minimalist isometric diagram of a train-station inspection pipeline with five sequential gates and a red-and-white safety barrier gate at the exit. Soft pastel slate, teal, amber, and coral tones, clean editorial vector art, crisp borders, generous whitespace.`
4. **イラスト2（Before / After）：**
   - `Split editorial illustration comparing two release reviews. Left side: stamped "GO" over a stack of unverified papers with a worried expression. Right side: red-pen audit checklist with a stop sign labeled "HOLD" and clear next-evidence notes. Modern Japanese SaaS blog art style, crisp outlines.`
5. **図解3（読者タイプ別の入口マップ）：**
   - `Clean branching decision map for a Japanese tech article. Four role badges on the left (Ops, SE/PM, Audit, Field) connected by smooth curved lines to three destinations on the right (ADT v2.1 Single Chat, 0-B to 1/3 Triage, Full 5-Stage GSEM V2). Calm editorial palette, crisp typography layout.`
6. **イラスト3（結び）：**
   - `Warm editorial closing illustration of a calm engineer standing on a sturdy modular scaffolding structure labeled with clean geometric blocks, looking through binoculars toward the horizon at dusk. Soft indigo, warm amber, and cream palette, minimalist vector style, peaceful mood.`
