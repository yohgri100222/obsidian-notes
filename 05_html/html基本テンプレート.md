# HTML 基本テンプレートと書き始め方

HTMLの書き始めは毎回ほぼ同じ。暗記せずに**ひな形をコピーして、中身を埋める**。

## 1. ひな形

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ページ名</title>
  <link rel="stylesheet" href="style.css">
  <script src="script.js" defer></script>
</head>
<body>
  <header>
    <h1>サイト名</h1>
    <nav>
      <ul>
        <li><a href="#about">概要</a></li>
        <li><a href="#contact">お問い合わせ</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section id="about">
      <h2>概要</h2>
      <p>本文</p>
    </section>

    <section id="contact">
      <h2>お問い合わせ</h2>
      <p>本文</p>
    </section>
  </main>

  <footer>
    <p><small>&copy; 2026 会社名</small></p>
  </footer>
</body>
</html>
```

VS CodeやKiroなら、`.html` ファイルで `!` を入力して `Tab` を押すと、`<head>` を含む基本部分が自動で入る(Emmetという標準機能)。`lang="en"` になった場合は `ja` に直す。

| `<head>` などの記述 | 役割 |
|---|---|
| `<!DOCTYPE html>` | 標準モードで表示させる宣言 |
| `lang="ja"` | 日本語のページだと伝える |
| `charset="UTF-8"` | 文字化けを防ぐ |
| `viewport` | スマホの画面幅に合わせる |
| `defer` | HTMLの読み込み後にJSを実行する |

## 2. 書く順番

手が止まりやすいのは、構造と見た目を同時に考えるとき。次の順に分けると進めやすい。

1. **載せる内容を日本語で箇条書きにする**(タグはまだ書かない)
2. **大きく分ける**: `header` / `main` / `footer`
3. **`main` を話題ごとに `section` で区切り、`h2` を付ける**
4. **中身をタグにする**(下の表を参照)
5. **最後にCSSで見た目を整える**

## 3. タグの選び方

| 載せたいもの | タグ |
|---|---|
| 見出し | `h1`~`h6`(文字の大きさではなく階層で選ぶ) |
| 文章 | `p` |
| 箇条書き / 手順 | `ul` / `ol` + `li` |
| 表 | `table` |
| 別ページへの移動 | `a` |
| その場での操作 | `button` |
| 画像 | `img`(`alt` に説明を書く) |
| 入力欄 | `form` + `label` + `input` |
| 意味のない囲み(見た目の調整用) | `div` / `span` |

## 4. よく使う部品

**フォーム**(`label` の `for` と `input` の `id` を同じ値にする)

```html
<form action="/contact" method="post">
  <div>
    <label for="email">メールアドレス</label>
    <input type="email" id="email" name="email" required>
  </div>
  <div>
    <label for="message">内容</label>
    <textarea id="message" name="message" rows="5"></textarea>
  </div>
  <button type="submit">送信</button>
</form>
```

**表**

```html
<table>
  <thead>
    <tr><th>商品名</th><th>価格</th></tr>
  </thead>
  <tbody>
    <tr><td>商品A</td><td>1,000円</td></tr>
  </tbody>
</table>
```

## 5. CSSの書き始め

```css
*, *::before, *::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  line-height: 1.7;
  color: #333;
}

img {
  max-width: 100%;
  height: auto;
}

main {
  max-width: 960px;
  margin: 0 auto;
  padding: 24px 16px;
}
```

## 6. AIに丸投げしないコツ

- **「2. 書く順番」の手順1~3だけ自分で書き、残りをAIに頼む**。骨組みを自分で決めておくと、出てきたコードを理解しやすく、修正もしやすい。
- 書いた後に「タグの使い方は適切?」と見てもらうのも練習になる。
