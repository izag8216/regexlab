<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header.svg">
  <img src="assets/header.svg" alt="regexlab" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/izag8216/regexlab/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-ff4466?style=flat-square" alt="License"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/lang-en-4499ff?style=flat-square" alt="English"></a>
</p>

**regexlab** はブラウザで動作するインタラクティブな正規表現テスターです。マッチのハイライト表示、グループ抽出、内蔵チートシートを備え、サーバー不要、依存関係ゼロ、インストール不要で動作します。

## 機能

- **リアルタイムマッチング** — 入力に応じて結果が即時更新
- **マッチハイライト** — マッチ部分がインラインで視覚的に強調表示
- **グループ抽出** — 番号付き・名前付きキャプチャグループを色分け表示
- **内蔵チートシート** — 文字クラス、量化子、アンカー、グループ、よく使うパターンを参照可能（`Ctrl+K`）
- **パターン履歴** — 最大50パターンをlocalStorageに保存
- **全フラグ対応** — `g`, `i`, `m`, `s`, `u` フラグをワンクリックで切り替え
- **オフライン対応** — 単一HTMLファイル、初回読み込み後はインターネット不要
- **依存ゼロ** — npm不要、ビルド不要、フレームワーク不使用

## クイックスタート

`index.html` をモダンブラウザで開くだけ。サーバー不要。

```bash
# クローン
git clone https://github.com/izag8216/regexlab.git
cd regexlab

# 直接開く
open index.html   # macOS
xdg-open index.html  # Linux
start index.html  # Windows
```

静的サーバーで配信も可能：

```bash
python3 -m http.server 8000
# http://localhost:8000 を開く
```

## 使い方

1. パターンフィールドに正規表現を入力（例: `(\d{4})-(\d{2})-(\d{2})`）
2. テキストエリアにテスト文字列を貼り付け
3. マッチ箇所のハイライト、グループ抽出、位置情報を確認
4. フラグを切り替え（`g` グローバル、`i` 大文字小文字無視 など）
5. `Ctrl+K` でチートシートを表示
6. **History** から保存済みパターンを再利用

### 例

| パターン | テスト文字列 | 結果 |
|---------|-------------|--------|
| `(\d{4})-(\d{2})-(\d{2})` | `"2026-04-25"` | マッチ: `2026-04-25`, グループ1: `2026`, グループ2: `04`, グループ3: `25` |
| `https?://[^\s]+` | `"Visit https://example.com"` | マッチ: `https://example.com` |
| `(?<word>\b\w{4,}\b)` | `"The quick brown fox"` | グループ "word": `quick`, `brown` |

## アーキテクチャ

```
regexlab/
├── index.html          # 自己完結型シングルページアプリケーション
├── assets/
│   └── header.svg      # READMEヘッダーイラスト
├── README.md           # 英語版README
├── README.ja.md        # このファイル
├── LICENSE             # MIT
└── .gitignore
```

`index.html` にHTML/CSS/JavaScriptをすべて内包。ビルドツール、フレームワーク、npm不要。開くだけ。

## ブラウザ対応

ES6対応のモダンブラウザ全般: Chrome 80+, Firefox 80+, Safari 14+, Edge 80+。

名前付きキャプチャグループ（`(?<name>...)`）や後読み（`(?<=...)`）はブラウザの対応状況に依存します。ES2018仕様で、すべてのモダンブラウザでサポートされています。

## ライセンス

MIT — [LICENSE](LICENSE) を参照
