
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

## 設定値を型と既定値つきで読む（Spring の Environment）

```java
int max = env.getProperty("app.input.maxLength", Integer.class, 500);   // 型を指定、なければ 500
String key = env.getRequiredProperty("app.api.key");                     // なければエラー
```

- `getProperty(キー, 型, 既定値)` で、文字列からの変換と、設定がない場合の値を1行で書ける
- 必須の設定は `getRequiredProperty` にしておくと、設定漏れにすぐ気づける

## 入力チェックは「問題があればエラーを返す、なければ null」

```java
private ResponseEntity<Map<String, Object>> validate(String text) {
    if (text.isEmpty())        return error(HttpStatus.BAD_REQUEST, "入力してください。");
    if (text.length() > max)   return error(HttpStatus.BAD_REQUEST, String.format("%d文字以内で入力してください。", max));
    return null;                                                    // 問題なし
}
// 呼び出し側
ResponseEntity<Map<String, Object>> invalid = validate(text);
if (invalid != null) return invalid;
```

- チェックを1つのメソッドにまとめると、複数の API で使い回せる
- `ResponseEntity.status(HttpStatus.XXX).body(...)` で、HTTP のステータスと JSON の本文を一緒に返せる

## 画面から届いた文字列を無害化する

```java
String t = StringUtils.trimToEmpty(input);                                       // null なら ""、前後の空白を除く
String s = StringUtils.normalizeSpace(input.replaceAll("[\\p{Cntrl}<>]", " "));  // 制御文字と < > を空白に、連続する空白を1つに
s = StringUtils.left(s, 100);                                                    // 先頭から100文字まで（null でも安全）
```

- **画面から届く値は信用しない**のが基本。長さの制限と、使わない文字の除去をしてから使う

## 正規表現：定数にしておき、見つけた箇所を置き換える

```java
private static final Pattern NUMBER_TAG = Pattern.compile("\\[(\\d{1,2})\\]");   // コンパイルは1回だけ

Matcher m = NUMBER_TAG.matcher(text);
StringBuffer out = new StringBuffer();
while (m.find()) {
    int no = Integer.parseInt(m.group(1));                   // ( ) で囲んだ部分を取り出す
    m.appendReplacement(out, "[" + (no + 100) + "]");        // 見つけた箇所を置き換える
}
m.appendTail(out);                                           // 残りをつなげる
```

- `Pattern` は `static final` にして、毎回作らない
- 一律の置き換えは `replaceAll`、**見つけた値によって置き換え後を変えたい**ときは `appendReplacement` と `appendTail`

## 引数の少ないメソッドから、全部入りのメソッドを呼ぶ（オーバーロード）

```java
public Result search(String keyword) {
    return this.search(keyword, null, null);          // 省略した引数は null で全部入りを呼ぶ
}
public Result search(String keyword, Option option, String category) { /* 本体 */ }
```

- 処理の本体を1か所にまとめたまま、呼び出し側には簡単な形も用意できる

## 処理の一部を呼び出し側に任せる（関数型インターフェースとラムダ式）

```java
public interface ProgressListener {                  // メソッドが1つだけのインターフェース
    void onProgress(String text) throws IOException;
}
// 呼び出し側：「受け取った値をどうするか」をラムダ式で渡す
service.run(input, text -> writeLine(out, text));
// メソッド参照：list.add をそのまま渡す
.onError(list::add)
```

- サービスは結果の出力方法を知らなくてよくなり、役割を分けられる

## 別スレッドから届く値を受け渡す（BlockingQueue）

```java
BlockingQueue<Object> queue = new LinkedBlockingQueue<>();
final Object END = new Object();                                  // 「終わり」の目印
// 別スレッド側：queue.add(値) / 終わったら queue.add(END)
while (true) {
    Object item = queue.poll(残り時間, TimeUnit.MILLISECONDS);    // 待つ時間に上限を付ける
    if (item == null) throw new IllegalStateException("タイムアウト");
    if (item == END) break;
    // item を処理
}
```

- `poll(時間, 単位)` で待てば、無限に待ち続けることがない
- `InterruptedException` を catch したら、`Thread.currentThread().interrupt();` で中断の状態を戻しておく
- ラムダ式の中から外の変数を書き換えたいときは `AtomicReference` を使う（ラムダ式の中では普通のローカル変数に代入できない）

## セッションに置くクラスと、取り出し方

```java
// キーはクラス名＋用途にして、他の機能のキーと重ならないようにする
private static final String KEY = SampleController.class.getName() + ".history";

// セッションに置くクラスは Serializable にする
public class CartState implements Serializable {
    private static final long serialVersionUID = 1L;
    public List<Item> getItems() { return Collections.unmodifiableList(items); }  // 外から変更させない
}
```

- `Collections.unmodifiableList` で返すと、呼び出し側がリストの中身を勝手に変えられない
- 有効期限は「最後に使った時刻」を持っておき、`now - lastAccessMs > ttlMs` で判定する

## 回数制限（直近◯分の回数を数える）

```java
Deque<Long> history = new ArrayDeque<>();
while (!history.isEmpty() && now - history.peekFirst() > WINDOW_MS) {
    history.pollFirst();                       // 期間外になった古い記録を捨てる
}
if (history.size() >= limit) return false;     // 上限に達している
history.addLast(now);
```

- 「3分間に5回まで」のような制限を、外部の仕組みを使わずに作れる

## 終了時の後片付け（@PreDestroy）

```java
@PreDestroy
public void destroy() {
    if (client != null) client.close();        // 作った接続を閉じる
}
```

- `@PostConstruct` で作ったものは、`@PreDestroy` で閉じる、と対で覚える

## 処理時間を測ってログに出す

```java
long started = System.currentTimeMillis();
// 処理
log.info("処理時間 {}ms", System.currentTimeMillis() - started);
```

- 遅いと言われたときの調査に役立つ。「最初の結果が出るまで」と「全体」を分けて記録すると、どこが遅いか分かりやすい
