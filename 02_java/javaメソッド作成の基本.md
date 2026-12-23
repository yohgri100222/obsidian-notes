# Java メソッド作成の基本

`new` や `this.` など、メソッドを作るときによく使う記述のまとめ。コード例はすべて説明用のサンプル。

## 1. メソッドの形

```java
public String createLabel(String name, int count) {
    return name + ":" + count + "件";
}
```

| 部分 | 意味 |
|---|---|
| `public` | どこから呼べるか |
| `String` | 返す値の型(返さないなら `void`) |
| `createLabel` | メソッド名(動詞で始める) |
| `(String name, int count)` | 受け取る値(引数) |
| `return` | 値を返して、メソッドを終える |

## 2. `new`: 実体を作る

クラスは設計図で、`new` すると実体(インスタンス)ができる。

```java
SampleItem item = new SampleItem("りんご", 3); // コンストラクタが動く
List<String> names = new ArrayList<>();
```

| `new` する | `new` しない |
|---|---|
| データを入れるクラス、`ArrayList`、例外 | `@Service` などSpringが管理するクラス(`@Autowired` を使う) |
| | `static` メソッドだけのクラス(`クラス名.メソッド()` で呼ぶ) |

## 3. `this`: 自分自身

```java
public class SampleItem {
    private String name;
    private int count;

    public SampleItem(String name, int count) {
        this.name = name;   // this.name = フィールド、name = 引数
        this.count = count;
    }

    public SampleItem(String name) {
        this(name, 1);      // 自分の別のコンストラクタを呼ぶ
    }
}
```

| 書き方 | 意味 |
|---|---|
| `this.name` | 自分のフィールド |
| `this.check()` | 自分のメソッド(`this.` は省略可) |
| `this(...)` | 自分の別のコンストラクタ |
| `super.xxx()` | 親のメソッド |

フィールドと引数が**同じ名前のときは `this.` が必須**。`name = name;` では引数に代入し直すだけで、フィールドは変わらない。

## 4. 公開範囲

| 書き方 | 呼べる範囲 |
|---|---|
| `private` | 同じクラスだけ(**まずこれで作る**) |
| 何も書かない | 同じパッケージ |
| `protected` | 同じパッケージ + 子クラス |
| `public` | どこからでも |

## 5. `static` と `final`

| 書き方 | 意味 |
|---|---|
| `static` | 実体ではなくクラスに属する。`new` せずに呼べる |
| `final` | 再代入できない |
| `static final` | 定数 |

```java
private static final int MAX_COUNT = 100;

public static boolean isOver(int count) {
    return count > MAX_COUNT;
}
```

`static` メソッドの中では `this` を使えず、`static` でないフィールドも直接使えない。

## 6. `return`: 早めに終わらせる

対象外のケースを先に返すと、`if` の入れ子が減って読みやすくなる。

```java
public String getRank(Integer score) {
    if (score == null) {
        return "未受験";
    }
    if (score >= 80) {
        return "A";
    }
    return "B";
}
```

## 7. `null` と比較

```java
if (name != null && !name.isEmpty()) { }  // nullを先に確認する
if ("完了".equals(status)) { }            // statusがnullでも安全
if (Objects.equals(a, b)) { }             // 両方nullでも安全
```

- **文字列の比較は `equals` を使う**: `==` は同じ実体かどうかの比較なので、同じ文字でも `false` になることがある。
- **リストを返すメソッドは、`null` ではなく空のリストを返す**: 呼び出し側が安全になる。

```java
return Collections.emptyList(); // 追加などの変更はできないリスト
```

## 8. 引数の注意点

```java
public void change(int count, List<String> list) {
    count = 99;               // 呼び出し元は変わらない
    list.add("追加");         // 呼び出し元のリストも変わる
    list = new ArrayList<>(); // 呼び出し元は変わらない
}
```

渡された**リストやオブジェクトの中身を変えると、呼び出し元にも影響**する。

## 9. メソッド名の付け方

| 先頭 | 用途 |
|---|---|
| `get` / `find` | 取得・検索 |
| `is` / `has` / `can` | `boolean` を返す |
| `create` / `build` | 作って返す |
| `check` / `validate` | 検証する |
| `insert` / `update` / `delete` | 登録・更新・削除 |

既存のコードに決まった付け方があれば、それに合わせる。

## 10. 作るときの手順

1. **やることを1文で書く**(「と」で2つ以上つながるなら、分割を検討)
2. **受け取る値と返す値を決める**
3. **`private` で作り、必要なら公開範囲を広げる**
4. **対象外のケースを先に `return` か `throw` で終わらせる**
5. **メインの処理を書く**

```java
/** 合計金額を計算する */
private int calculateTotal(List<Integer> prices) {
    if (prices == null || prices.isEmpty()) {
        return 0;
    }
    int total = 0;
    for (int price : prices) {
        total += price;
    }
    return total;
}
```

最初は**`new` と `@Autowired` の使い分け、`this.`、`equals`** の3つを押さえる。

## 関連ノート

- [[java継承・インターフェース・DI・例外]]
- [[java備忘録]]
