# JavaScript 基本文法まとめ

## 1. 基本の形

HTMLからは `<head>` 内の `<script src="script.js" defer></script>` で読み込む。

```js
// 1行コメント
/* 複数行コメント */
console.log("動作確認"); // F12 → Console に表示される
```

## 2. 変数

| 書き方 | 意味 |
|---|---|
| `const` | 再代入できない(**基本はこれを使う**) |
| `let` | 再代入できる(値を入れ替えるときだけ使う) |
| `var` | 古い書き方。使わない |

```js
const name = "田中";
let count = 0;
count = count + 1;
```

`const` でも、配列やオブジェクトの**中身**は変更できる。

## 3. データ型

| 型 | 例 |
|---|---|
| 文字列 | `"文字"` `'文字'` |
| 数値 | `10` `3.14`(整数と小数の区別なし) |
| 真偽値 | `true` `false` |
| 値がない(意図的) | `null` |
| 未設定 | `undefined` |
| 配列 | `[1, 2, 3]` |
| オブジェクト | `{ id: 1, name: "田中" }` |

**文字列への埋め込み**(テンプレートリテラル。バッククォートで囲む)

```js
const message = `こんにちは、${name}さん`;
```

**型の変換**

```js
Number("10");  // 10
String(10);    // "10"
```

## 4. 演算子

| 書き方 | 意味 |
|---|---|
| `+` `-` `*` `/` `%` | 四則演算、余り |
| `===` / `!==` | 等しい / 等しくない(**`==` は使わない**) |
| `&&` / `\|\|` / `!` | かつ / または / 否定 |
| `a ?? b` | `a` が `null` か `undefined` なら `b` |
| `user?.name` | `user` が `null` か `undefined` でもエラーにしない |
| `条件 ? A : B` | 条件が真なら `A`、偽なら `B` |

## 5. 条件分岐

```js
if (score >= 80) {
  console.log("合格");
} else if (score >= 60) {
  console.log("再試験");
} else {
  console.log("不合格");
}
```

**偽として扱われる主な値**: `false` `0` `""` `null` `undefined` `NaN`
空の配列 `[]` と空のオブジェクト `{}` は**真**になる。

## 6. 繰り返し

```js
for (const item of items) {
  console.log(item);
}

for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

## 7. 関数

```js
// 通常の書き方
function add(a, b) {
  return a + b;
}

// アロー関数
const add2 = (a, b) => {
  return a + b;
};

// 1行なら { } と return を省略できる
const add3 = (a, b) => a + b;

// 引数の初期値
const greet = (name = "ゲスト") => `こんにちは、${name}さん`;
```

## 8. 配列

```js
const nums = [1, 2, 3];
nums[0];      // 1(0から数える)
nums.length;  // 3
nums.push(4); // 末尾に追加
```

| メソッド | 役割 | 例 |
|---|---|---|
| `map` | 全要素を変換する | `nums.map(n => n * 2)` |
| `filter` | 条件に合う要素だけ残す | `nums.filter(n => n > 1)` |
| `find` | 条件に合う最初の1件 | `nums.find(n => n > 1)` |
| `forEach` | 順番に処理する | `nums.forEach(n => console.log(n))` |
| `includes` | 含まれるか | `nums.includes(2)` |
| `join` | つなげて文字列にする | `nums.join(",")` |

## 9. オブジェクト

```js
const user = { id: 1, name: "田中" };

user.name;         // 取り出す
user.age = 30;     // 追加・変更

const { id, name } = user;            // まとめて取り出す(分割代入)
const updated = { ...user, age: 31 }; // コピーして一部を変更
```

**JSONとの変換**

```js
const json = JSON.stringify(user); // オブジェクト → 文字列
const obj = JSON.parse(json);      // 文字列 → オブジェクト
```

## 10. 画面の操作(DOM)

「**要素を取得 → イベントを登録 → 中身を変える**」が基本の流れ。

```html
<button id="btn">押す</button>
<p id="result"></p>
```

```js
const btn = document.querySelector("#btn");
const result = document.querySelector("#result");

btn.addEventListener("click", () => {
  result.textContent = "押されました";
});
```

| 書き方 | 意味 |
|---|---|
| `document.querySelector(".card")` | 最初の1件を取得(CSSセレクタで指定) |
| `document.querySelectorAll(".card")` | 全件を取得 |
| `el.textContent = "文字"` | 文字を変える |
| `el.value` | 入力欄の値 |
| `el.classList.add("active")` | classを追加(`remove` 削除、`toggle` 切り替え) |
| `document.createElement("li")` | 要素を作る |
| `parent.append(el)` | 要素を末尾に追加 |

| イベント | タイミング |
|---|---|
| `click` | クリックしたとき |
| `input` | 入力するたび |
| `change` | 値が確定したとき |
| `submit` | フォーム送信時 |
| `keydown` | キーを押したとき |

**フォーム送信時に画面を再読み込みさせない**

```js
form.addEventListener("submit", (event) => {
  event.preventDefault();
  // ここに処理を書く
});
```

## 11. 非同期処理(API通信)

```js
const loadUsers = async () => {
  try {
    const response = await fetch("/api/users");
    if (!response.ok) {
      throw new Error(`通信エラー: ${response.status}`);
    }
    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error(error);
  }
};

loadUsers();
```

- `await` は処理の完了を待つ。基本的に `async` を付けた関数の中で使う。
- `fetch` は404や500でも `catch` に入らないため、`response.ok` の確認が必要。

**POSTで送る場合**

```js
const response = await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "田中" }),
});
```

## 12. つまずきやすい点

- **`Cannot read properties of null`**: 要素を取得できていない。セレクタの間違いか、`defer` の付け忘れを確認する。
- **足し算が文字の連結になる**: `"1" + 1` は `"11"`。入力欄の値は文字列なので `Number()` で変換する。
- **結果が `Promise` と表示される**: `await` の付け忘れ。
- **関数が登録時に実行される**: `addEventListener("click", save())` ではなく、`()` なしの `save` を渡す。
- **アロー関数の結果が `undefined`**: `{ }` を書いた場合は `return` が必要。
- **ユーザーの入力を `innerHTML` に入れない**: スクリプトを埋め込まれる危険(XSS)がある。文字の表示には `textContent` を使う。
- **Javaとは別の言語**: 名前は似ているが、型の扱いなどが大きく異なる。

## 13. 書く順番

1. **やりたいことを日本語で書く**(例: ボタンを押したら、入力値を一覧に追加する)
2. **必要な要素を `querySelector` で取得する**
3. **`addEventListener` でイベントを登録し、`console.log` で動くか確認する**
4. **中の処理を書く**

最初は**`const` / `let`、関数、`querySelector` + `addEventListener`**の3つを押さえれば、画面に動きを付けられる。

## 関連ノート

- [[html基本テンプレート]]
- [[css基本文法]]
