# open

開発しているアプリの利用規約・プライバシーポリシー・サポートのページ（GitHub Pages）。

- トップ: https://nokes21.github.io/open/
- Petta: https://nokes21.github.io/open/petta/privacy.html ／ support.html（英語版：/open/petta/en/privacy.html ／ support.html）
- AIMO: https://nokes21.github.io/open/aimo/terms.html ／ privacy.html ／ support.html

## しくみ

GitHub Pages に組み込みの Jekyll で、Markdown を共通のレイアウトに入れて HTML にする。ビルドの設定は不要（push すると数分で反映）。

| 場所 | 中身 |
|---|---|
| `_data/apps.yml` | アプリの一覧（名前・運営者名・問い合わせ先・色・ナビに並べるページ）。**ここだけ直せば全ページに反映** |
| `<アプリ>/` | そのアプリのページ（`privacy.md` など）と `icon.png` |
| `_templates/` | 新しいアプリ用のひな形（サイトには出ない） |
| `_layouts/doc.html` | 共通レイアウト（ナビ・作成中の表示・フッター） |
| `assets/style.css` | 共通の見た目（ダークモード対応） |

## アプリを追加する

1. `_data/apps.yml` にアプリを1つ足す（キーがフォルダ名・URL になる。英小文字推奨）
2. フォルダを作ってひな形をコピーし、`app: APP` をそのキーに変える

   ```bash
   mkdir myapp && cp _templates/*.md myapp/ && sed -i 's/^app: APP$/app: myapp/' myapp/*.md
   ```

3. `myapp/icon.png` を置く（正方形、120〜192px くらい）
4. いらないページ（利用規約など）は消して、`apps.yml` の `docs` からも外す

トップページの一覧には自動で出る。

## ページの書き方

各ページの先頭（`---` で囲んだところ）:

| 項目 | 意味 |
|---|---|
| `app` | `apps.yml` のキー |
| `doc` | ナビで今いるページを示すための名前（ファイル名と同じ） |
| `title` | 見出しとタブの名前 |
| `enacted` / `updated` | 制定日 / 最終改定日（書いたときだけ下に出る） |
| `lang: en` | 英語のページ（ナビ・フッター・お問い合わせ欄が英語になる）。`<アプリ>/en/` に置き、`apps.yml` に `en: true` と `*_en` を書くと、ナビに「English／日本語」の切り替えが出る |
| `draft: true` | 上に「作成中です」と出して、検索エンジンに載せない。**公開するときはこの行を消す** |

お問い合わせ欄は `{% include contact.html %}` と書くと、`apps.yml` の `contact` から出る（メールアドレスなら mailto リンク、URL ならリンク、空なら「準備中」）。

## 手元で確認する（任意）

```bash
gem install jekyll kramdown-parser-gfm webrick
jekyll serve   # http://localhost:4000/open/
```

## 元の文章との関係

- AIMO の規約類はアプリ内にも表示しているので、本文は `aimo` リポジトリの `app/lib/core/legal.dart` が元。直したときは両方そろえる
- Petta の文章は `petta` リポジトリの `site/` から移したもの
