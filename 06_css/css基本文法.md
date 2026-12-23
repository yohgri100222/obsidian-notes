# CSS 基本文法まとめ

## 1. 基本の形

```css
/* コメント */
セレクタ {
  プロパティ: 値;
}

h1 {
  color: #333;
  font-size: 24px;
}
```

「**どこの(セレクタ)、何を(プロパティ)、どうする(値)**」の順に書く。HTMLからは `<head>` 内の `<link rel="stylesheet" href="style.css">` で読み込む。

## 2. セレクタ(どこに効かせるか)

| 書き方 | 対象 |
|---|---|
| `p` | すべての `p` タグ |
| `.card` | `class="card"` の要素(**基本はこれを使う**) |
| `#about` | `id="about"` の要素 |
| `.card p` | `.card` の中にある `p` すべて |
| `.card > p` | `.card` の直下の `p` だけ |
| `h1, h2` | `h1` と `h2` の両方 |
| `.btn.primary` | 両方のclassを持つ要素 |
| `input[type="email"]` | 属性が一致する要素 |
| `a:hover` | マウスを乗せたとき |
| `input:focus` | 入力中(フォーカス時) |
| `li:first-child` / `li:nth-child(2n)` | 最初の要素 / 偶数番目の要素 |
| `.item::before` | 要素の先頭に装飾を追加(`content` が必要) |

## 3. 余白と枠(ボックスモデル)

外側から `margin` → `border` → `padding` → 中身の順に並ぶ。

```css
.card {
  margin: 16px;            /* 外側の余白 */
  border: 1px solid #ccc;  /* 枠線 */
  padding: 24px;           /* 内側の余白 */
}
```

| 値の書き方 | 意味 |
|---|---|
| `10px` | 上下左右 |
| `10px 20px` | 上下 / 左右 |
| `10px 20px 30px 40px` | 上 / 右 / 下 / 左(時計回り) |

## 4. よく使うプロパティ

| 分類 | プロパティ |
|---|---|
| 文字 | `color` `font-size` `font-weight` `line-height` `text-align` |
| 背景 | `background-color` `background-image` |
| サイズ | `width` `max-width` `height` `min-height` |
| 装飾 | `border-radius`(角丸) `box-shadow`(影) `opacity`(透明度) |
| 表示 | `display` `overflow` |
| 位置 | `position` `top` `right` `bottom` `left` `z-index` |

## 5. 単位

| 単位 | 基準 | 主な用途 |
|---|---|---|
| `px` | 固定 | 枠線、細かい余白 |
| `rem` | `html` の文字サイズ(通常16px) | 文字サイズ、余白 |
| `em` | その要素の文字サイズ | 文字に連動する余白 |
| `%` | 主に親要素 | 幅 |
| `vw` / `vh` | 画面の幅 / 高さ | 画面いっぱいの表示 |

## 6. レイアウト

**Flexbox**: 縦か横の1方向に並べる

```css
.nav {
  display: flex;
  justify-content: space-between; /* 並ぶ方向の配置(初期値は横) */
  align-items: center;            /* 交差する方向の配置(初期値は縦) */
  gap: 16px;                      /* 要素の間隔 */
}
```

**Grid**: 格子状に並べる

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 同じ幅の3列 */
  gap: 24px;
}
```

**中央寄せ**

```css
/* 箱を左右中央に置く */
.container {
  max-width: 960px;
  margin: 0 auto;
}

/* 中身を上下左右の中央に置く */
.center {
  display: grid;
  place-items: center;
  min-height: 300px;
}
```

## 7. スマホ対応

スマホ用を先に書き、広い画面用を後から足す。

```css
.cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
}

@media (min-width: 768px) {
  .cards {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

## 8. 変数

色などを1か所で管理できる。

```css
:root {
  --color-main: #0066cc;
}

.btn {
  background-color: var(--color-main);
}
```

## 9. どの指定が優先されるか

1. `!important` 付き(多用すると管理しにくくなるので避ける)
2. HTMLの `style="..."`
3. `#id`
4. `.class`、`:hover`、`[属性]`
5. タグ名

**同じ強さなら、後に書いたほうが勝つ。**

## 10. つまずきやすい点

- **効かない**: `;` や `}` の抜け、class名の違い、より強い指定の有無を確認する。ブラウザで `F12` を押すと、無効になった指定に取り消し線が付く。
- **変更が反映されない**: キャッシュが原因かもしれない。`Ctrl + F5` で再読み込みする。
- **幅がはみ出す**: `box-sizing: border-box` を指定し、`width` に `padding` と `border` を含める。
- **`span` や `a` に幅が効かない**: インライン要素なので、`display: inline-block` などを指定する。
- **`z-index` が効かない**: 通常は `position: relative` などの指定も必要。
- **上下の `margin` が足し算にならない**: 隣り合う上下の `margin` は重なり、大きいほうだけが使われる。

## 11. 書く順番

**全体の文字・色 → レイアウト(flex / grid)→ 余白 → 装飾 → スマホ対応の確認**の順に、大きいところから決めると迷いにくい。

最初は**classセレクタ、`margin` / `padding`、Flexbox**の3つを押さえれば、基本的なページは作れる。

## 関連ノート

- [[html基本テンプレート]]
