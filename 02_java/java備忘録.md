
## クラスパス上のファイルを読む（try-with-resources）

```java
try (InputStream in = SampleService.class.getClassLoader().getResourceAsStream("settings.json")) {
    if (in == null) { /* ファイルがない */ }
    // in を読む
} catch (IOException e) { /* 読めない */ }
```

- `src/main/resources` に置いたファイルは、ビルド後にクラスパスに入る。`getResourceAsStream("ファイル名")` で読める（`templates/message.txt` のようにフォルダ付きでも指定できる）
- ファイルがないと、例外ではなく **null** が返る。必ず null を確認する
- `try (...)` の中で開いたものは、**自動で close される**。close の書き忘れがなくなる

## Jackson で JSON を読む（JsonNode）

```java
for (JsonNode item : this.mapper.readTree(in)) {       // 配列を1件ずつ
    String code = item.path("code").asText("");        // 項目がなくても "" になる
}
```

| 書き方                 | 項目がないとき                                |
| ------------------- | -------------------------------------- |
| `item.get("code")`  | **null**（そのまま使うと NullPointerException） |
| `item.path("code")` | 空のノード（エラーにならない）                        |
| `.asText("")`       | 値がなければ `""` を返す                        |

- クラスを作らずに JSON を読みたいときは、`readTree` と `path(...).asText("")` の組み合わせが手軽で安全

## StringUtils（Apache Commons Lang）の文字列操作

| メソッド                             | 例                      | 結果                          |
| -------------------------------- | ---------------------- | --------------------------- |
| `removeStart(s, "/")`            | `"/docs/a.txt"`        | `"docs/a.txt"`（先頭にあるときだけ取る） |
| `substringAfterLast(s, "/")`     | `"docs/img/photo.png"` | `"photo.png"`（最後の `/` より後）  |
| `substringBeforeLast(s, ".png")` | `"photo.png"`          | `"photo"`（最後の `.png` より前）   |
| `isNotBlank(s)`                  | `null` / `""` / `" "`  | すべて false                   |
| `isNoneBlank(a, b)`              | 両方に値があるとき              | true                        |

- どれも **null を渡してもエラーにならない**のが、`String` の標準メソッドとの違い
- パスからファイル名（拡張子なし）を取り出す

```java
String name = StringUtils.substringBeforeLast(StringUtils.substringAfterLast(path, "/"), ".png");
```

## Map の安全な使い方

```java
private Map<String, String> labels = Collections.emptyMap();   // 初期値は空（null にしない）
Map<String, String> map = new LinkedHashMap<>();                // 入れた順番を保つ
return map.getOrDefault(key, defaultValue);                     // なければ既定値
```

- フィールドの初期値を `Collections.emptyMap()` にしておくと、読み込みに失敗しても `get` で null が返るだけで、NullPointerException にならない
- `getOrDefault(キー, 既定値)` で「見つからなければ元の値」を1行で書ける

## 起動時に1回だけ読み込む（@PostConstruct）

```java
@PostConstruct
public void init() {
    this.labels = this.loadLabels();
}
```

- Spring が Bean を作った直後に1回だけ呼ばれる。設定ファイルの読み込みに向いている
- リクエストのたびにファイルを読まないので速い。その代わり、ファイルを変えたら再起動が必要
- import は `javax.annotation.PostConstruct`（終了時は `javax.annotation.PreDestroy`）。import が消えるとコンパイルエラー「シンボルを見つけられません」になる

## null を考慮した書き方

```java
// 先に除外して return（ガード節）
if (fileName == null || !fileName.endsWith(".txt")) {
    return fileName;
}
// 途中が null かもしれない値を、三項演算子でたどる
String city = user != null && user.getAddress() != null ? user.getAddress().getCity() : null;
```

- `||` は左が true なら右を評価しないので、`fileName == null` を先に書けば `fileName.endsWith` でエラーにならない
- 想定外の値はメソッドの先頭で `return` して除外すると、本体の処理が読みやすくなる

## ログの書き方（Log4j2）

```java
log.info("設定を {} 件読み込みました", labels.size());          // {} に値が入る
log.error("ファイルを読めません: " + fileName, e);               // 最後の引数が例外
```

- 値は文字列をつなげず `{}` で渡すのが基本。そのログを出力しないときに、文字列を作る無駄が省ける
- 例外は**最後の引数**に渡すと、スタックトレースまで出力される

## 入れ子の呼び出しは「内側から」読む

```java
String result = format(convert(normalize(input), option), suffix);
```

分かりにくいときは1行ずつ変数に分けても動作は同じ。デバッグで途中の値を確認したいときも、分けた方が便利。

```java
String normalized = normalize(input);
String converted  = convert(normalized, option);
String result     = format(converted, suffix);
```

## 小さな処理は static メソッドに分ける

- フィールドを使わず、引数だけで結果が決まる処理（例：パスの整形、拡張子の判定、文字列の付け足し）は static メソッドにしておく
- Spring を起動しなくても単体テストで確認でき、他の場所からも使い回せる
