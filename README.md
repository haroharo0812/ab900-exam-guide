# AB-900 合格対策ガイド（成果物ドキュメント）

Microsoft 認定資格 **AB-900: Microsoft 365 Copilot and Agent Administration Fundamentals** の合格力習得を目的とした学習教材一式。

- 場所：`Desktop\Calude\ab900-exam-guide\`
- 初版作成：2026年7月26日（第2回問題追加：2026年7月27日）
- 準拠：公式 Study Guide「Skills measured as of **July 22, 2026**」（作成時点の最新改訂版）

---

## 1. 成果物一覧

| ファイル | 役割 | 内容 |
|---|---|---|
| `ab900-kaisetsu.html` | **解説編** | 公式Study Guideの全サブスキル **43トピック** を網羅的に解説。各トピックに出題可能性レベル（高/中/低）・試験ポイント・Microsoft Learn リンク付き |
| `ab900-mondai.html` | **出題編（模擬問題集）** | 毎日の依頼ごとに問題セットを追加していく方式。現在 **第1回39問＋第2回39問＝計78問**。採点機能・解説表示付き |
| `README.md` | 本ドキュメント | 成果物の構成・使い方・運用方針の説明 |

※ 解説と出題をファイル分離しているのは依頼時の指定による。

---

## 2. 試験の基本情報（2026年7月26日 公式ページ確認）

| 項目 | 内容 |
|---|---|
| 試験名 | AB-900: Microsoft 365 Copilot and Agent Administration Fundamentals |
| 認定 | Microsoft 365 Certified: Copilot and Agent Administration Fundamentals（初級・**失効なし**） |
| 合格点 / 時間 | 1000点満点中 **700点** / **45分** |
| 提供言語 | **英語のみ**（日本語未提供。希望言語未提供時は30分延長を申請可能） |
| 問題数 | 公式非公表（サードパーティ情報で40〜60問程度・未検証） |
| 受験 | Pearson VUE（学生・教育者は Certiport）。不合格時は24時間後から再受験可 |

**出題比率（公式）**

1. Microsoft 365 サービスの中核機能とオブジェクトの識別 — **30–35%**
2. Microsoft 365 と Copilot のデータ保護・ガバナンス — **35–40%（最大ドメイン）**
3. Copilot とエージェントの基本管理タスク — **25–30%**

---

## 3. 使い方

### 解説編（ab900-kaisetsu.html）
1. ブラウザで開き、目次からドメインへジャンプ。
2. 各トピックの「出題可能性」バッジ（高/中/低）で優先順位を付けて学習。
3. 詳細が必要な箇所は記載の Microsoft Learn リンク（新規タブで開く）を参照。
4. 冒頭の「試験概要・受験情報」と巻末の「公式学習リソース」（公式学習パス2本・計6モジュール、無料の公式練習アセスメント、試験サンドボックス）は必読。

### 出題編（ab900-mondai.html）
1. ブラウザで開き、各問に解答（択一／複数選択／はい・いいえの混在形式）。
2. ページ下部の「採点する」で一括採点。正答率・正誤マーク・全問の解説が表示される。
3. 目安：**正答率70%** が本番合格ライン相当（700/1000点）。
4. 設問には英語キーワードを併記（本試験は英語のみのため、英語の設問文に慣れる目的）。

---

## 4. 運用方針（継続タスク）

- **出題編は毎日の依頼ごとに「第n回」を追加**し、最終的に公式Study Guideの全サブスキルを網羅する。各回のヘッダーに出題配分と重点領域を記載。
- 問題は本番比率（ドメイン1×13問／ドメイン2×15問／ドメイン3×11問前後）に準拠して配分。
- **合格レベルの判断**：全サブスキルの問題カバーが完了し、正答率70%超が安定した時点で「合格レベル到達」と申告する（AI判断による合理的な目安であり、合格を保証するものではない）。**現時点では未達**（問題網羅が第2回分まで）。

### 収録状況

| 回 | 追加日 | 問題数 | 重点領域 |
|---|---|---|---|
| 第1回 | 2026-07-26 | 39問 | 全ドメインの中核論点（ライセンス、管理センター、ゼロトラスト、Purview主要ソリューション、Copilot権限モデル、Researcher/Analyst、PAYG 等） |
| 第2回 | 2026-07-27 | 39問 | 第1回未カバー領域（管理センター対応付け、Teamsグループ・チャネル、デバイス管理MDM/MAM、監査Standard/Premium、暗号化・Customer Lockbox、情報バリア、エージェント種別・棚卸し 等） |

### 次回以降の追加候補
Identity Secure Score／アプリ登録の詳細、DLPアラート対応の詳細、eDiscovery Standard vs Premium、プロンプト管理の詳細、シナリオ複合問題・ドロップダウン形式の再現。

---

## 5. 技術メモ（問題追加の手順）

`ab900-mondai.html` は JavaScript の問題データ配列を追加するだけで拡張できる構造。

1. `<script>` 内に `DAY3 = [ ... ]` の形式で問題配列を追加（`type: "single" | "multi" | "yn"`）。
2. `QUESTIONS` 配列に `{day:"第3回", list:DAY3, mount:"quiz-day3"}` を登録。
3. 本文に `<div class="dayblock">`（見出し＋ `<div id="quiz-day3">`）を追加。
4. 採点エンジンは複数回対応済み（通し番号方式・全回一括採点）。`grade()` の変更は不要。

---

## 6. 情報源と信頼度

- **直接確認済み（2026-07-26取得）**：[公式 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-900)、[認定ページ](https://learn.microsoft.com/en-us/credentials/certifications/copilot-and-agent-administration-fundamentals/)（45分・700点・英語のみ・練習アセスメント有）、[公式学習パス（M365管理）](https://learn.microsoft.com/en-us/training/paths/explore-microsoft-365-administration/)、[公式学習パス（Copilot・エージェント管理）](https://learn.microsoft.com/en-us/training/paths/explore-microsoft-365-copilot-agent-administration/)
- **推定を含む情報**：各トピックの「出題可能性」レベルは公式のドメイン比率・記載順・Fundamentals試験の一般的傾向からのAI推定。問題はAIによる想定問題であり、実際の試験問題の転載ではない。出題形式も非公開のため推定再現。
- Microsoft Learn はURL構成の変更が多いため、リンク切れ時は解説編内に併記した Learn 内検索リンクを利用。
