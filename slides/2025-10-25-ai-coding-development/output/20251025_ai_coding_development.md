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
- AIツール活用歴：Claude, GitHub Copilot, ChatGPT
- 開発背景：業務効率化への強い関心

## 本日お話しすること
1. 🎯 **解決したかった課題**
2. 🚀 **アプリケーション全体像**
3. 🤖 **生成AIツールでの開発フロー**
4. 🏗️ **システムアーキテクチャと実装**
5. 💡 **実践的なTipsと今後の展望**

---

# Work Recorderとは

## 業務報告書を自動生成するアプリケーション

### できること
- 📝 **Slackの日報から業務報告書を自動生成**
- ⏰ **勤務時間を絵文字から自動抽出**
- 🤖 **AIが業務内容を構造化・要約**
- 📊 **Google Sheetsに自動記録**

### システムの流れ

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Slack     │───▶│  収集・解析   │───▶│   AI要約     │
│  日報投稿   │    │   Engine     │    │  (OpenAI)   │
└─────────────┘    └──────────────┘    └─────────────┘
                           │                    │
                           ▼                    ▼
                    ┌──────────────┐    ┌─────────────┐
                    │ Google Sheets│◀───│ Report      │
                    │   自動更新    │    │ Generator   │
                    └──────────────┘    └─────────────┘
```

---

# 解決したかった課題

## Before 😰 形骸化した運用

- 業務委託メンバーが個別のSpreadsheetに毎日記入（という建前）
- **誰の目にも触れない**報告書
- **透明性ゼロ**：いつ・何を・どのくらいやったか不明
- 各メンバーのシートを**個別確認**しないと状況把握不可

## After 🎉 自動化による可視化

- **Slackに日報投稿するだけ**
- 自動で業務報告書を生成・集約
- チーム全体の活動が**一目で把握可能**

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

## 1. 🕐 勤務時間の自動抽出
- `:start:` `:end:` 絵文字から出勤・退勤時刻を検出
- 複数回の出勤・退勤に対応
- 時刻修正メッセージもパース可能

## 2. 🤖 AI構造化機能
- OpenAI Structured Outputで構造化データ生成
- 業務内容、成果、課題、次回アクションを自動抽出

## 3. 📊 多様な出力形式
- **Google Sheets**: 月次レポート自動生成
- **Slack**: 集約結果の通知
- **stdout**: デバッグ・確認用

---

# 実際の動作デモ

## Slackでの日報投稿例

<!-- スクリーンショットプレースホルダー -->
![Slack日報投稿例](slack-daily-report-example.png)
*実際のSlack投稿: :start:と:end:で勤務時間、その間に業務内容を投稿*

---

# 生成されたアウトプット

## Google Spreadsheet 自動生成例

<!-- スクリーンショットプレースホルダー -->
![生成された業務報告書](generated-spreadsheet-example.png)
*自動生成された月次レポート: 日付、勤務時間、業務内容、成果、課題が構造化*

## Slack通知例

<!-- スクリーンショットプレースホルダー -->
![Slack通知](slack-notification-example.png)
*レポート生成完了の通知と集約結果*

---

# 生成AIツールの活用

## 使用したAIツール

| ツール | 用途 | 成果 |
|--------|------|------|
| **Claude Desktop** | アイデア出し、仕様策定、PRD作成 | 仕様書を数時間で完成 |
| **Claude Code** | 実装コード生成、API統合 | 1週間→1日に短縮 |
| **OpenAI API** | Structured Outputで構造化 | 100%の構造化成功率 |

## 💡 今回の発表資料もClaude Desktopで作成！
- Marp形式のMarkdownを直接生成
- アーキテクチャ図もテキストベースで表現
- 構成の改善提案も受けながら作成

---

# 開発フローの革新

## 従来の開発 vs AIコーディング

| フェーズ | 従来 | AIコーディング |
|---------|------|----------------|
| 仕様検討 | 2-3日 | **2-3時間**（Claude Desktop） |
| API調査 | 1日 | **0分**（ドキュメントリンクを渡すだけ） |
| 実装 | 3-4日 | **4-5時間**（Claude Code） |
| テスト | 1日 | **1時間**（テストコードも生成） |
| **合計** | **約1週間** | **約1日** |

---

# 実装の全体像

```python
# ディレクトリ構造
work-recorder/
├── src/
│   ├── api/           # REST API (FastAPI)
│   ├── clients/       # 外部サービス連携
│   │   ├── slack.py   # Slack API クライアント
│   │   └── sheets.py  # Google Sheets クライアント
│   ├── processors/    # ビジネスロジック
│   │   ├── ai.py      # AI要約処理
│   │   └── report.py  # レポート生成
│   └── writers/       # 出力先の抽象化
│       ├── base.py    # OutputWriter 基底クラス
│       ├── sheets.py  # SpreadsheetWriter
│       └── slack.py   # SlackWriter
├── config/
│   └── users.yaml     # ユーザー設定
└── tests/            # 自動テスト
```

---

# 技術的な実装詳細

## 疎結合アーキテクチャ

```python
# 出力先を抽象化 - 拡張性の高い設計
class OutputWriter(ABC):
    @abstractmethod
    def write(self, report: WorkReport) -> None:
        pass

class SpreadsheetWriter(OutputWriter):
    def write(self, report: WorkReport):
        # Google Sheets API実装

class SlackWriter(OutputWriter):
    def write(self, report: WorkReport):
        # Slack API実装

# 使用例 - 出力先の切り替えが容易
writer = SpreadsheetWriter() if output_type == "sheets" else SlackWriter()
writer.write(report)
```

---

# OpenAI Structured Outputの活用

```python
class WorkReport(BaseModel):
    date: str
    work_hours: List[WorkSession]
    total_hours: float
    summary: str
    achievements: str
    issues: Optional[str]
    next_actions: Optional[str]

# AIに構造化を依頼
completion = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "日報から構造化データを生成"},
        {"role": "user", "content": slack_messages}
    ],
    response_format=WorkReport
)
# 100%型安全な構造化データが返却される！
```

---

# AIコーディングの実例

## 成功例1: ドキュメントリンクを渡すだけ

### 指示
「OpenAI Structured Outputのドキュメント（URL）を参考に実装して」

### 結果
✅ 適切なPydanticモデル定義
✅ エラーハンドリング込みの実装
✅ 型安全なレスポンス処理

## 成功例2: API統合ゼロコスト

### 必要だったAPI
- Slack Client（メッセージ取得、投稿）
- Google Sheets API（認証、書き込み）

### 結果
**一度もドキュメントを調べずに実装完了** 🚀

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

## Phase 1: 情報源の拡大
- 🔗 GitHub活動の自動取得
- 📝 ドキュメント更新の追跡
- 💬 複数Slackチャンネル対応

## Phase 2: チームコラボレーション
- 📢 成果の共有チャンネル投稿
- 🎉 月末ねぎらいメッセージ自動生成
- 📊 チーム全体ダッシュボード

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

## 🎨 この発表資料もClaude Desktopで作成

### 作成プロセス
1. **要望を伝える**: 「Marpで発表資料を作りたい」
2. **構成の相談**: システムアーキテクチャ図を含めて
3. **生成と改善**: フィードバックを基に修正

### 結果
- ✅ Marp対応のMarkdownを直接生成
- ✅ テキストベースのアーキテクチャ図
- ✅ プレゼン構成の改善提案も含めて完成

## 💡 PRD（製品要求仕様書）もAIで
- ふわっとしたアイデアから構造化された仕様書へ
- ステークホルダー向けの説明資料も自動生成可能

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

# これからのエンジニアリング

## 🌟 パラダイムシフト

| これまで | これから |
|---------|----------|
| 実装スキルが重要 | **何を作るか**が重要 |
| 調査に時間をかける | URLを渡して即実装 |
| 完璧を求めて遅延 | まず動かして改善 |
| 個人の経験に依存 | AIの知識を活用 |

## 💭 最も伝えたいこと

### **「アイデアが浮かんだら、まず作ってみる」**

- 失敗してもすぐに作り直せる時代
- 繰り返すことで勘所が身につく
- 重要なのは**発想力と実行力**

---

<!-- _class: lead -->

# Q&A

## よくある質問

- 🤖 **AIツールの選定基準は？**
- 🔒 **セキュリティ面での配慮は？**
- 📦 **テンプレートリポジトリの詳細は？**
- ✅ **生成されたコードの品質管理は？**
- 💼 **他の業務への応用例は？**

### ご質問・ご意見をお聞かせください

---

# 参考情報とリソース

## 🛠️ 使用したツール・技術
- **Claude Desktop / Claude Code**: AI開発支援
- **OpenAI Structured Output**: 構造化データ生成
- **Slack API**: メッセージ取得・投稿
- **Google Sheets API**: スプレッドシート操作
- **Python + FastAPI**: バックエンド実装

## 📚 ドキュメント
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Slack API Documentation](https://api.slack.com/)
- [Google Sheets API](https://developers.google.com/sheets/api)

## 💻 GitHubリポジトリ
`github.com/your-org/work-recorder` (準備中)

---

<!-- _class: lead -->

# ありがとうございました！

## 🎯 Take Home Message

### AIコーディングで開発速度10倍
### アイデアを即座に形にできる時代へ

#### Contact
- GitHub: @your-github
- Email: your-email@example.com

#### Let's build something amazing with AI! 🚀
