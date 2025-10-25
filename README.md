# Slidds (Claude Code x marp)

統一されたデザインのプレゼンテーションスライドを効率的に作成するためのテンプレートシステムです。

> [!NOTE] 登壇スライド作成もClaude Codeに任せたい 〜家でも外でも移動中も〜](https://zenn.dev/> loglass/articles/a8b4b069c09002) こちらの記事を参考にClaude Codeで生成しました。

## 概要

このリポジトリは、Marpを使用して一貫性のあるプレゼンテーションを迅速に作成するためのテンプレートとツールを提供します。

## 必要な環境

- [Marp CLI](https://github.com/marp-team/marp-cli)
- Node.js (v14以上推奨)
- [Claude Code](https://claude.ai/code)（スライド自動生成用）

## インストール

```bash
# Marp CLIのインストール
npm install -g @marp-team/marp-cli

# リポジトリのクローン
git clone [your-repo-url]
cd slides
```

## 使い方

### 1. 新しいスライドディレクトリの作成

```bash
mkdir -p slides/YYYY-MM-DD-topic/{input,output,resources,themes}
```

### 2. `slides/YYYY-MM-DD-topic/input/`に内容を書く

- 話したい内容や、関連のリンクなどを書く
- プレゼンの長さやターゲットなども書く

### 3. 入力ファイルからの生成（Claude Code使用）

Claude Codeでコマンドを実行

```
/project:generate-slides slides/YYYY-MM-DD-topic/input/topic.md
```

生成されたファイルは `slides/YYYY-MM-DD-topic/output/` ディレクトリに保存されます。

### 4. プレビューとエクスポート

```bash
# プレビュー（共通テーマ適用）
marp --preview slides/YYYY-MM-DD-topic/output/presentation.md --theme common/themes/theme.css

# PDF出力（共通テーマ適用）
marp slides/YYYY-MM-DD-topic/output/presentation.md --pdf --theme common/themes/theme.css --allow-local-files

# PDF出力（ライトテーマ適用）
marp slides/YYYY-MM-DD-topic/output/presentation.md --pdf --theme common/themes/theme-light.css --allow-local-files

# HTML出力（共通テーマ適用）
marp slides/YYYY-MM-DD-topic/output/presentation.md --html --theme common/themes/theme.css --allow-local-files
```

## ディレクトリ構造

```
.
├── .claude/                     # Claude Code設定
│   └── commands/               # カスタムコマンド
├── common/                      # 共通リソース
│   ├── themes/                 # 共通テーマ
│   │   ├── theme.css          # ダークテーマ
│   │   └── theme-light.css    # ライトテーマ
│   └── images/                 # 共通画像アセット
│       ├── architecture-containers.png
│       └── extension-install.png
├── slides/                      # スライドごとのディレクトリ
│   ├── 2025-07-27-devcontainer/ # 例: Dev Containerについてのスライド
│   │   ├── input/              # 入力ファイル
│   │   ├── output/             # 生成されたスライド
│   │   ├── resources/          # スライド固有のリソース
│   │   └── themes/             # スライド固有のテーマ（オプション）
│   └── 2025-10-25-study-session/ # 例: 勉強会用スライド
│       ├── input/
│       ├── output/
│       ├── resources/
│       └── themes/
├── templates/                   # テンプレート
│   └── slide_template.md       # スライドテンプレート
├── CLAUDE.md                    # Claude Code用ガイド
└── README.md
```

## カスタマイズ

### テーマの設定

#### 共通テーマの使用

`common/themes/`にある共通テーマ（theme.css、theme-light.css）を使用：

```bash
marp slides/YYYY-MM-DD-topic/output/presentation.md --theme common/themes/theme.css --pdf --allow-local-files
```

#### スライド固有のテーマ

特定のスライドだけ異なるデザインにしたい場合：

```css
/* slides/YYYY-MM-DD-topic/themes/custom.css */
@theme custom {
  @import 'default';

  section {
    background-color: #f5f5f5;
    color: #333;
  }

  h1 {
    color: #0066cc;
  }
}
```

### 画像アセットの追加

#### 共通画像

全スライドで使用する画像は `common/images/` に配置：

```markdown
![bg](../../common/images/background.png)
![logo](../../common/images/logo.png)
```

#### スライド固有の画像

特定のスライドでのみ使用する画像は `slides/YYYY-MM-DD-topic/resources/` に配置：

```markdown
![diagram](resources/diagram.png)
```

## ベストプラクティス

1. **命名規則**: ディレクトリは `YYYY-MM-DD-topic` 形式、ファイルは `YYYYMMDD_title.md` 形式
2. **バージョン管理**: 重要なプレゼンテーションはGitで管理
3. **画像最適化**: 画像は適切なサイズに圧縮
4. **テンプレート活用**: 基本構造は常に `templates/slide_template.md` から開始
5. **共通リソース活用**: 再利用可能な画像やテーマは `common/` に配置
6. **スライド固有のリソース**: 特定のスライドでのみ使用するファイルは各スライドディレクトリ内に配置

## トラブルシューティング

### Marpが動作しない
```bash
# Node.jsのバージョン確認
node --version

# Marpの再インストール
npm uninstall -g @marp-team/marp-cli
npm install -g @marp-team/marp-cli
```

### PDFエクスポートエラー
- Chromiumの依存関係を確認
- ファイルパスに特殊文字が含まれていないか確認

## ライセンス

[MIT License](LICENSE)

## 関連リンク

- [Marp公式ドキュメント](https://marpit.marp.app/)
- [Marp CLI](https://github.com/marp-team/marp-cli)
- [Claude Code](https://claude.ai/code)
