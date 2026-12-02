# 記事の表示形式

`_posts/` の記事で使える記法のリファレンス。現在はJekyllの既定のKramdown（GFM入力）でMarkdownを変換し、コードの強調表示にはRougeを使う。

## MarkdownとKramdown

| 表示形式 | 書き方 |
| --- | --- |
| 段落・改行 | 空行で段落を分ける。段落内で改行する場合は行末に半角スペースを2つ入れる。 |
| 見出し | `## 見出し` など。記事タイトルがすでに `h1` なので、本文は `##` から始めると階層が揃う。 |
| 文字装飾 | `*斜体*`、`**太字**`、`~~取り消し線~~`、バッククォートで囲んだインラインコード。 |
| リスト | `- 項目`、`1. 項目`、タスクリストの `- [ ] 項目` と `- [x] 項目`。 |
| 引用・区切り線 | 行頭に `> ` で引用。独立した行に `---` で区切り線。 |
| リンク | `[表示名](URL)`、`<https://example.com/>`、参照リンクの `[表示名][id]` と `[id]: URL`。 |
| 画像 | `![代替テキスト](画像URL)`。リポジトリ内の画像にキャプションを付ける例は下記。 |
| コードブロック | 3つ以上のバッククォートで囲む。開始行に `ruby` などの言語名を指定できる。 |
| 表 | パイプで列を区切り、見出しとデータ行の間に `---` の区切り行を置く。 |
| 脚注 | 本文に `[^note]`、定義に `[^note]: 注記の本文`。 |
| 定義リスト・略語 | 用語の次の行に `: 説明`。略語は `*[略語]: 正式名称`。 |
| 属性指定 | `{: #id .class}` などで要素にIDやクラスを付ける。 |
| HTML | 記事本文ではHTMLも使用できる。例として `<details>` と `<summary>` で折りたたみを作れる。 |

構文の細部と追加の書き方は公式リファレンスを参照。 [JekyllのMarkdown設定](https://jekyllrb.com/docs/configuration/markdown/) · [Kramdownの構文](https://kramdown.gettalong.org/syntax.html) · [GFM入力の仕様](https://kramdown.gettalong.org/parser/gfm.html)

## ブログ固有の指定

| 用途 | 書き方・動作 |
| --- | --- |
| 記事タイトル・日付 | Front Matterの `title` とJekyllが解決した記事日付を記事レイアウトで表示する。 |
| 一覧用の抜粋 | 本文中の `<!--excerpt-->` で抜粋の終わりを指定する。 |
| リポジトリ内のページ・記事へのリンク | Liquidの `link`、`post_url` が使える。絶対URLが必要な場合は既存の `link_absolute`、`post_url_absolute` がある。 |
| キャプション付き画像 | `image.html` のLiquid includeを使う。指定できる項目は `file`、`alt`、`caption`、`source_link`、`half_width`。 |

```liquid
{% include image.html file="photo.jpg" alt="写真の説明" caption="撮影時の補足" %}
```

`file` には `img/` からの相対パスを指定する。上の例を使うには `img/photo.jpg` が必要。 [画像テンプレート](../_includes/image.html) · [記事レイアウト](../_layouts/post.html) · [Jekyll設定](../_config.yml)

## 現時点の表示上の制限

- `mermaid` 指定付きのフェンスはコードとして表示される。
- URLだけの行や `@[card](URL)` によるリンクカード生成は未対応。クリックできるリンクには通常のMarkdownリンクか山括弧付きURLを使う。
- `:::message` や `:::details` などのZenn固有記法、MathJaxやKaTeXによる数式描画は導入していない。

Mermaidとリンクカードの追加案は [機能追加メモ](post-rendering-requirements.md) を参照。
