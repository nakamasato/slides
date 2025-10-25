---
marp: true
theme: custom-compact
paginate: true
header: 'AIコーディングで開発した業務報告書自動生成アプリ'
footer: '© 2025'
---

<!-- _class: lead -->
# AIコーディングで開発した業務報告書自動生成アプリ

## 〜 アイデアから動くプロトタイプまで1日で実現 〜

---

# 自己紹介とアジェンダ

## 自己紹介

**那珂 将人**
- X: @gymnstcs
- GitHub: nakamasato
- 興味: 業務効率化、AI活用、開発生産性向上

## 本日お話しすること
1. 🚀 **開発したアプリケーション**
2. 🤖 **生成AIツールでの開発フロー**
3. 💡 **実践的なTips**

---

# 開発したアプリ

## 業務報告書を自動生成するアプリケーション

### できること
- 📝 **Slackの日報から業務報告書を自動生成**
- ⏰ **勤務時間を絵文字から自動抽出**
- 🤖 **AIが業務内容を構造化・要約**
- 📊 **Google Sheetsに自動記録**

### システムの流れ

1. 特定絵文字でのSlack日報
1. Slackメッセージ収集
1. AI構造化
1. 業務報告書生成
1. Slack投稿


---

# 解決したかった課題

## Before 😰 活用されない業務報告書のために

- 書く側: Spreadsheet開くのがめんどくさいし忘れがち
- 見る側: 分散したSpreadsheetでほとんど見ない
- 結果: 殆ど見られないものを頑張って書く意味ない
→ **悪循環**


## After 🎉 自動化による作業簡易化・改善

- 書くのが簡単: **Slackに日報投稿するだけ**
- 見るのが簡単: **自動で業務報告書を生成・集約**
- 結果: **Actionに結びつきやすい** (e.g. サポート体制改善、タスク管理改善、etc)

---

# システムアーキテクチャ

```
┌─────────────────────────────────────────────────────────┐
│                     CLI / REST API                       │
├─────────────────────────────────────────────────────────┤
│                    Core Components                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ SlackClient  │  │ AIProcessor  │  │OutputWriter  │ │
│  │              │  │              │  │              │ │
│  │・fetch msgs  │  │・summarize   │  │・to_sheets   │ │
│  │・extract     │  │・structure   │  │・to_slack    │ │
│  │  work hours  │  │  output      │  │・to_stdout   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
├─────────────────────────────────────────────────────────┤
│                    External Services                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │Slack API │  │OpenAI API│  │Sheets API│  │Claude  │ │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

# 主要機能の詳細

## 1. 🤖 LLMによる構造化データ抽出
- OpenAI Structured Outputで構造化データ生成
- 指定の絵文字から出勤・退勤時刻を検出
    - 複数回の出勤・退勤に対応
    - 時刻修正メッセージもパース可能
- 業務内容、成果、課題、次回アクションを自動抽出

## 2. 📊 出力形式
- **Google Spreadsheets**: 月次レポート自動生成
- **Slack**: 集約結果の通知
- **stdout**: デバッグ・確認用

---

# 実際の使い方

## Slackでの日報投稿例

通常ケース: :start: と :end:の絵文字で始業と就業を記録
![w:600](../resources/slack-message-example-2.png)

はじめと終わりを書き忘れたときは直接時間を書く
![w:600](../resources/slack-message-example-1.png)


---

<!-- _class: large-code -->

# 今回開発したアプリを実行

## コマンドライン実行例

```bash
# 特定ユーザーの月次レポート（標準出力）
uv run work-recorder --mode monthly --user tanaka --year 2025 --month 10
```

```bash
# 全ユーザーの月次レポート
uv run work-recorder --mode monthly --all-users --year 2025 --month 10
```

```bash
# Google Sheetsに書き込み
uv run work-recorder --mode monthly --user tanaka --output sheets
```

```bash
# Slackチャンネルに送信
uv run work-recorder --mode monthly --user tanaka --output slack
```

---

# 生成されたアウトプット

## Google Spreadsheet 自動生成例

![生成された業務報告書](../resources/spradsheet-1.png)
*自動生成された月次レポート: 日付、勤務時間、業務内容を構造化*

## Slack通知例

![w:600](../resources/slack-message-example-3.png)

![w:600](../resources/slack-message-example-4.png)
*レポート生成完了の通知と集約結果*

---

# AIを活用した開発フロー

## 5つのステップで実現

1. **Claude Desktopで壁打ち** - 機能要件を詰める
2. **機能要件書の作成** - アーティファクトで整理
3. **Claude Codeで初期実装** - PoC完成まで1時間
4. **PoC実行と検証** - 実際に動かして確認
5. **継続的な改善** - 細かい機能追加と調整

---

# Step 1: Claude Desktopで壁打ち

## 最初の問いかけ

> ソフトウェアの設計をしたいです。
> - 必要なClient: Slack App, Google Service Account
> - 設定: User情報、Spreadsheet ID
> - 実行: 月次一括生成、差分更新
>
> どんな構成がいいでしょうか？
> Python/Golang/TypeScriptどれが楽そうか教えて下さい。

## 対話を重ねて要件を明確化

- ふわっとしたアイデアから具体的な要件へ
- 技術スタックの選定理由を確認
- 実装の難易度を把握

**所要時間: 15-30分**

---

# Step 2: 機能要件書の作成

## Claude Desktopのアーティファクトで整理

指示例：
> このソフトウェアのSpecをMarkdownファイルにまとめてください
> 機能要件だけに絞ってください。

## 成果物

**「Daily Report Automation - 機能要件書」**
- 明確な仕様書が完成
- 実装の指針となる
- Claude Codeへの引き継ぎ資料

**所要時間: 15-30分**

---

# Step 3: Claude Codeで初期実装

## 準備

1. **Python-Template**から新規リポジトリ作成
   - テスト環境、CI/CD設定済み
   - 毎回同じ部分を生成させない

2. **Claude Code起動**
   - 機能要件書を渡す
   - 「この要件で初期実装して」

## 初期実装完了

- Slackメッセージ収集
- Slackまとめ投稿

**所要時間: 1時間**

---

# Step 4: PoC実行と検証

## 実際に動かしてみる

1. **Slackアプリ作成・連携**
    - トークン取得
    - 必要な権限を付与

2. **実行して動作確認**
    - 実際のSlackメッセージで試す
    - 出力結果をチェック

3. **GitHub Actionsで定期実行**
    - 自動化の確認
    - 実運用に向けた検証

**所要時間: 数時間**

---

# Step 5: 継続的な改善サイクル

## 改善と機能追加を繰り返す

### Structured Outputの精度改善
- 精度が低い → Issueに記録
- Claude Codeで改善実装

### Google Spreadsheet連携
- 新機能の追加実装
- 数時間で完了

### 細かい調整
- エラーハンドリング
- ログ出力の改善
- UI/UXの向上

**各機能: 数時間ずつ**

---

# AIコーディングの実例

## 成功例1: ドキュメントリンクを渡すだけ

![bg right:32% fit](../resources/openai-structured-output-docs.png)

### 指示
「OpenAI Structured Outputのドキュメント（URL）を参考に実装して」

<small>https://platform.openai.com/docs/guides/structured-outputs</small>

### 結果
✅ 適切なPydanticモデル定義
✅ エラーハンドリング込み
✅ 型安全なレスポンス処理

---

## 成功例2: API統合ゼロコスト

![bg right:40% fit](../resources/slack-client-code.png)

### 必要だったAPI
- **Slack Client**（メッセージ取得、投稿）
- **Google Sheets API**（認証、書き込み）

### 開発方法
Claude Codeに「Slack APIとGoogle Sheets APIを使って実装して」と指示

### 結果
✅ **一度もドキュメントを調べずに実装完了**
✅ 認証、エラーハンドリング、ページング処理も全て自動生成

---

# 直面した課題と学び

## 🤔 AIだけでは解決困難だった点

| 課題 | 原因 | 解決方法 |
|------|------|----------|
| Slack権限エラー | User TokenとBot Tokenの使い分け | 人間の知見で解決 |
| 認証の実装 | ADC vs Service Account | ドキュメント確認 |
| パフォーマンス | 大量メッセージの処理 | バッチ処理に変更 |

## 📚 得られた知見
- **AIは実装は得意、設計判断は人間が必要**
- **公式ドキュメントのURLを渡すのが最も効果的**
- **生成コードのレビューは必須**

---

# 現在の成果

## 📊 定量的な成果

| 指標 | Before | After | 改善率 |
|------|--------|-------|--------|
| 開発期間 | 1週間 | **1日** | **86%削減** |
| API調査時間 | 8時間 | **0時間** | **100%削減** |
| コード行数 | 手書き1000行 | **AI生成800行** | 作業量80%削減 |
| テストカバレッジ | 0% | **75%** | - |

## ✅ 実装済み機能
- Slack日報の自動収集
- AI構造化とレポート生成
- Google Sheets自動更新
- REST API提供

---

# 今後の拡張計画

## Phase 1: Slack AppでのChatBot化
- 🔗 対話的に業務報告書を確認・更新・修正

## Phase 2: データソース拡張
- 📢 GitHubやJiraなどの活動も自動連携

## Phase 3: 振り返り支援
- 📈 週次・月次振り返りレポート
- ⏱️ 時間配分の可視化とアドバイス
- 🎯 プロジェクトベース進捗まとめ

---

# 実践的なAIコーディングTips

## 明日から使える3つのステップ

### 1️⃣ AIと壁打ちして仕様を固める
```
You: 「Slackの日報から業務報告書を自動生成したい」
AI:  「具体的にどんな情報を抽出しますか？」
You: 「勤務時間と業務内容を...」
→ 対話を重ねて仕様が明確に
```

### 2️⃣ テンプレートリポジトリの活用
```bash
# python-templateを使えば基本構成は完成
git clone https://github.com/your/python-template
# あとは業務ロジックに集中できる
```

### 3️⃣ 公式ドキュメントのURL活用
```
「このAPIドキュメント（URL）を参考に実装して」
→ 最新仕様に準拠したコードが生成される
```

---

# プロダクト開発もAIで加速

## アイデアから設計書へ

### 作成プロセス
1. **要望を伝える**: 「Marpで発表資料を作りたい」
2. **構成の相談**: システムアーキテクチャ考えて
3. **生成と改善**: 機能の明確可

## 設計書から実装へ
- **テンプレートレポジトリ**を使って初期設定をスキップ
- 設計書ベースにClaude Codeで**初期実装**

## 初期実装から改善Phase
- **GH issue**の活用 + **Claude slash command** `/resolve-gh-issue`で開発スピード加速

---

<!-- _class: lead -->

# まとめ

## 🚀 AIコーディングがもたらしたもの

### **アイデア → 実装まで1週間**
### ↓
### **アイデア → 翌日には動く**

## 成功のポイント
✅ AIとの対話で仕様を明確化
✅ 公式ドキュメントを直接AIに渡す
✅ 疎結合な設計で保守性確保
✅ 生成コードは必ずレビュー

---

<!-- _class: lead -->

# ありがとうございました！

## 🎯 Take Home Message

### AIコーディングで開発速度10倍
### アイデアを即座に形にできる時代へ

#### Let's build something amazing with AI! 🚀
