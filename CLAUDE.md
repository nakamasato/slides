# Claude Code スライド作成ガイド

このドキュメントは、Claude Codeを使用してMarpスライドを効率的に作成するためのガイドラインです。

## プロジェクト概要

このリポジトリは、統一されたデザインのプレゼンテーションスライドを迅速に作成するためのテンプレートシステムです。

## ディレクトリ構造

```
├── .claude/commands/        # カスタムコマンド
├── common/                  # 共通リソース
│   ├── themes/             # 共通テーマ（theme.css, theme-light.css）
│   └── images/             # 共通画像アセット
├── slides/                  # スライドごとのディレクトリ
│   ├── YYYY-MM-DD-topic/   # 各プレゼンテーション
│   │   ├── input/          # 入力ファイル（アウトライン、要件）
│   │   ├── output/         # 生成されたスライド（.md, .pdf, .html）
│   │   ├── resources/      # 参考資料（過去の記事、ブログ）
│   │   └── themes/         # スライド固有のテーマ（オプション）
│   └── ...
├── templates/               # テンプレート
│   └── slide_template.md   # スライドテンプレート
├── CLAUDE.md
└── README.md
```

## スライド作成フロー

### 1. 新しいスライドディレクトリの作成
```bash
mkdir -p slides/YYYY-MM-DD-topic/{input,output,resources,themes}
```

### 2. 入力の準備
ユーザーが `slides/YYYY-MM-DD-topic/input/` ディレクトリに以下の情報を含むMarkdownファイルを配置：
- プレゼンテーションのタイトル
- 目的と対象者
- 主要なポイント・アジェンダ
- 必要な図表やデータ

### 3. スライド生成
1. テンプレートファイル（`templates/slide_template.md`）をベースに使用
2. 入力ファイルの内容を解析
3. 適切なセクションに内容を配置
4. 必要に応じてMermaid図表やコードブロックを追加
5. `slides/YYYY-MM-DD-topic/output/` に出力

### 4. スタイリング
- `common/themes/theme.css` または `common/themes/theme-light.css` を使用
- スライド固有のテーマが必要な場合は `slides/YYYY-MM-DD-topic/themes/` に配置
- 共通画像は `common/images/` から参照
- スライド固有の画像は `slides/YYYY-MM-DD-topic/resources/` に配置
- 一貫性のあるレイアウトとデザイン

## Marp記法の重要なポイント

### 基本設定
```yaml
---
marp: true
theme: custom  # カスタムテーマ使用時
paginate: true
header: '<タイトル>'
footer: 'フッターテキスト'
---
```

### スライド区切り
- `---` で新しいスライドを開始

### 画像の挿入
```markdown
![bg](path/to/image.png)  # 背景画像
![bg left](path/to/image.png)  # 左側背景
![w:500](path/to/image.png)  # 幅指定
```

### レイアウト
```markdown
<!-- _class: lead -->  # 中央寄せレイアウト
<!-- _class: split -->  # 分割レイアウト（カスタムCSS必要）
```

## コンテンツ作成のベストプラクティス

### 1. 構造の一貫性
- 全てのプレゼンテーションで同じ基本構造を維持
- アジェンダ → 本編 → まとめの流れ

### 2. ビジュアル要素
- 適切な図表の使用（Mermaid、表、グラフ）
- コードブロックには適切なシンタックスハイライトを使用
- 共通画像は `common/images/` ディレクトリから参照
- スライド固有の画像は各スライドの `resources/` ディレクトリから参照

### 3. テキストの原則
- 1スライドに1つの主要メッセージ
- 箇条書きは3-5項目まで
- 技術的な内容は図解を併用
- タイトル: 最大30文字
- 本文: 1行最大40文字
- 1スライドあたり: 最大400文字、12行

### 4. 日本語プレゼンテーションの注意点
- 専門用語は必要に応じて英語併記
- 読みやすいフォントサイズ（最小24pt推奨）
- 適切な行間と余白

## スライド生成時のチェックリスト

1. [ ] テンプレートファイルをコピーして日付入りファイル名に変更
2. [ ] 入力ファイルの内容を適切に反映
3. [ ] 必要な図表・画像を追加
4. [ ] ヘッダー・フッターの情報を更新
5. [ ] 全体の流れと一貫性を確認
6. [ ] PDFエクスポートの確認

## よく使うMarpコマンド

```bash
# プレビュー（共通テーマ使用）
marp --preview slides/YYYY-MM-DD-topic/output/presentation.md --theme common/themes/theme.css

# PDF出力（共通テーマ使用）
marp slides/YYYY-MM-DD-topic/output/presentation.md --pdf --theme common/themes/theme.css --allow-local-files

# PDF出力（ライトテーマ使用）
marp slides/YYYY-MM-DD-topic/output/presentation.md --pdf --theme common/themes/theme-light.css --allow-local-files

# スライド固有のテーマを使用
marp slides/YYYY-MM-DD-topic/output/presentation.md --pdf --theme slides/YYYY-MM-DD-topic/themes/custom.css --allow-local-files
```

## トラブルシューティング

### 画像が表示されない
- 相対パスが正しいか確認
- 画像ファイルが存在するか確認

### レイアウトが崩れる
- カスタムCSSの競合を確認
- Marp記法が正しいか確認

### PDFエクスポートエラー
- Chromiumがインストールされているか確認
- ファイルパスに日本語が含まれていないか確認
