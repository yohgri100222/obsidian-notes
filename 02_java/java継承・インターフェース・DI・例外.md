# Java 継承・インターフェース・DI・例外まとめ

クラスを飛び越える処理を読み書きするための基本。コード例はすべて説明用のサンプル。

| テーマ | 一言でいうと |
|---|---|
| `extends` | 親クラスの機能を引き継ぐ |
| `@Override` | 親やインターフェースのメソッドを、子で書き換える(実装する) |
| インターフェース | 「このメソッドを持つ」という約束 |
| DI(`@Autowired`) | 使うクラスをSpringに用意してもらう |
| 例外 | エラーを呼び出し元へ知らせる |

## 1. 継承(extends)

**共通部分は親に、違う部分だけ子に書く。**

| 書き方 | 意味 |
|---|---|
| `extends 親クラス` | 親の機能を引き継ぐ(1つだけ) |
| `abstract class` | 直接 `new` できない、継承前提の親 |
| `abstract` メソッド | 中身がなく、子に実装させるメソッド |
| `super(...)` | 親のコンストラクタを呼ぶ |
| `super.xxx()` | 親のメソッドを呼ぶ |

**親**: 共通処理(0埋め)を持つ

```java
public abstract class AbstractSampleCode {
    private final int sequence;

    protected AbstractSampleCode(int sequence) {
        this.sequence = sequence;
    }

    // 共通処理: 桁数に合わせて0埋めする
    public String toPaddedText() {
        return String.format("%0" + getLength() + "d", this.sequence);
    }

    // 桁数は種類ごとに違うので、子に決めさせる
    protected abstract int getLength();
}
```

**子**: 違い(桁数と接頭辞)だけを持つ

```java
public class MemberCode extends AbstractSampleCode {
    private static final int LENGTH = 5;

    public MemberCode(int sequence) {
        super(sequence);              // 親のコンストラクタに渡す
    }

    public String toCode() {
        return "M" + toPaddedText();  // 親のメソッドを使う
    }

    @Override
    protected int getLength() {
        return LENGTH;
    }
}
```

**処理の順番**: `new MemberCode(42).toCode()` の結果は `"M00042"`

```mermaid
sequenceDiagram
    participant U as 呼び出し元
    participant C as MemberCode(子)
    participant P as AbstractSampleCode(親)
    U->>C: toCode()
    C->>P: toPaddedText()
    P->>C: getLength()
    C-->>P: 5
    P-->>C: "00042"
    C-->>U: "M00042"
```

親のコードから呼んでも、実行されるのは子の `getLength()`。**動くメソッドは、`new` したクラスで決まる。**

### 改修するときの直す場所

| 変えたい範囲 | 直す場所 |
|---|---|
| 1つの子だけ | その子(必要ならoverride) |
| すべての子 | 親(**全部の子に影響するので、各子の確認が必要**) |

## 2. override

| パターン | 書き方 |
|---|---|
| 空欄を埋める | `abstract` メソッドを実装する |
| 処理を足す | 独自処理 + `super.xxx()` |
| 置き換える | `super.xxx()` を呼ばない(親の処理は**動かなくなる**) |

**処理を足す例**

```java
public class BaseReport {
    public void output(String text) {
        System.out.println(text);
    }
}

public class DatedReport extends BaseReport {
    @Override
    public void output(String text) {
        System.out.println("日付: " + LocalDate.now()); // 独自処理
        super.output(text);                             // 親の処理
    }
}
```

**覚えておくこと**

- **`@Override` は必ず付ける**: メソッド名や引数を間違えたとき、コンパイルエラーで気付ける。
- **overloadとは別物**: overrideは同じ引数で書き換える。overloadは同じ名前で**引数が違う**別メソッドを作る。
- **公開範囲は狭くできない**: 親が `public` なら子も `public`。
- **親の `private` は子から使えない**: 子に使わせるものは `protected` にする。
- **`static` メソッドとフィールドはoverrideされない**。
- **親の型で受けると、親にあるメソッドしか呼べない**。

```java
AbstractSampleCode code = new MemberCode(42);
code.toPaddedText(); // OK
code.toCode();       // コンパイルエラー(親にないメソッド)
```

## 3. インターフェース

「このメソッドを持つ」という**約束だけ**を書く。処理の中身は実装クラスに書く。

```java
public interface MessageSender {
    void send(String message);
}

public class MailSender implements MessageSender {
    @Override
    public void send(String message) {
        System.out.println("メール: " + message);
    }
}

public class ChatSender implements MessageSender {
    @Override
    public void send(String message) {
        System.out.println("チャット: " + message);
    }
}
```

**使う側は、どの実装かを気にしなくてよい**

```java
public void notifyFinished(MessageSender sender) {
    sender.send("完了しました"); // 渡された実装クラスの処理が動く
}
```

**抽象クラスとの違い**

| | インターフェース | 抽象クラス |
|---|---|---|
| 書き方 | `implements`(複数可) | `extends`(1つだけ) |
| 目的 | できることを約束する | 共通の処理やデータをまとめる |
| インスタンスごとのフィールド | 持てない | 持てる |

**覚えておくこと**

- **定義へ移動しても中身がないときは、実装クラスを探す**。
- **メソッドを追加すると、すべての実装クラスに影響する**: 実装しないとコンパイルエラーになる(中身を持つ `default` メソッドなら影響しない)。
- **MyBatisのMapperは実装クラスが見つからない**: 実行時に自動で作られるため。SQLはXMLかアノテーションに書かれている。

## 4. DI(@Autowired)

`@Service` や `@Component` の付いたクラスをSpringが生成し、必要な場所に入れてくれる仕組み。

```java
@Service
public class SampleOrderService {
    @Autowired
    private SampleStockService stockService; // Springが入れてくれる

    public boolean canOrder(String itemCode, int quantity) {
        return this.stockService.getQuantity(itemCode) >= quantity;
    }
}

@Service
public class SampleStockService {
    public int getQuantity(String itemCode) {
        return 10; // 本来はDBから取得する
    }
}
```

**コンストラクタで受け取る書き方**もある。`final` にでき、テストもしやすい。コンストラクタが1つなら `@Autowired` は省略できる(Spring 4.3以降)。

```java
@Service
public class SampleOrderService {
    private final SampleStockService stockService;

    public SampleOrderService(SampleStockService stockService) {
        this.stockService = stockService;
    }
}
```

**覚えておくこと**

- **自分で `new` しない**: `new SampleOrderService()` とすると、フィールドの `@Autowired` は動かず `null` のまま。`NullPointerException` の原因になる。
- **リクエストごとの値をフィールドに入れない**: Serviceは通常1個を全員で共有するため、他人のデータと混ざる危険がある。

```java
@Service
public class SampleUserService {
    private String userId;             // NG: 全員で共有される

    public void execute(String id) {   // OK: 引数やローカル変数で渡す
        String target = id.trim();
    }
}
```

- **コンストラクタの中では、フィールドの `@Autowired` はまだ使えない**: 初期処理は `@PostConstruct` を付けたメソッドに書く。
- **同じ型の候補が2つ以上あると起動エラーになることがある**: `@Qualifier("名前")` などで指定する。
- **`No qualifying bean` エラー**: `@Service` などの付け忘れか、Springの検索対象外のパッケージにあることが多い。

### 継承とDIの使い分け

| 関係 | 使う方法 |
|---|---|
| AはBの一種(会員コードはコードの一種) | 継承 |
| AがBの機能を使いたいだけ | DI(**迷ったらこちら**) |

## 5. 例外(throws / catch)

`throw` すると、`catch` がある場所まで**呼び出し元を順にさかのぼる**。

| 書き方 | 意味 |
|---|---|
| `throw new XxxException()` | 例外を**発生させる** |
| `throws XxxException` | 例外が出るかもしれないと**宣言する** |
| `try` / `catch` | 例外を**受け止める** |
| `finally` | 例外の有無に関係なく実行する |

**2種類の例外**

| 種類 | 継承元 | 特徴 | 例 |
|---|---|---|---|
| 検査例外 | `Exception` | `throws` か `catch` が必須 | `IOException` |
| 非検査例外 | `RuntimeException` | 書かなくてもコンパイルできる | `NullPointerException` |

**例**

```java
// 独自の例外(検査例外)
public class SampleBusinessException extends Exception {
    public SampleBusinessException(String message) {
        super(message);
    }
}

// 発生させる側
public void checkQuantity(int quantity) throws SampleBusinessException {
    if (quantity <= 0) {
        throw new SampleBusinessException("数量は1以上で入力してください");
    }
}

// 途中のメソッド: 処理せず、呼び出し元に任せる
public void register(int quantity) throws SampleBusinessException {
    checkQuantity(quantity);
    System.out.println("登録しました"); // 例外が出たら実行されない
}

// 受け止める側
public String execute(int quantity) {
    try {
        register(quantity);
        return "成功";
    } catch (SampleBusinessException e) {
        log.warn("入力エラー", e);
        return e.getMessage();
    }
}
```

```mermaid
sequenceDiagram
    participant E as execute
    participant R as register
    participant C as checkQuantity
    E->>R: 呼び出し
    R->>C: 呼び出し
    C--xR: 例外発生
    R--xE: そのまま通過
    Note over E: catchで受け止める
```

**catch するか throws で任せるか**

- その場で対処できる(別の値を返す、画面に知らせるなど)→ `catch`
- 対処できない → `throws` で呼び出し元に任せる

**覚えておくこと**

- **catchして何もしないのはNG**: 原因が分からなくなる。ログを出すか、投げ直す。
- **投げ直すときは元の例外を渡す**: 渡さないと、本来の発生場所が分からなくなる。

```java
} catch (IOException e) {
    throw new IllegalStateException("ファイルを読めません", e); // e を渡す
}
```

- **ログには例外そのものを渡す**: `log.error("失敗", e)` とする。`e.getMessage()` だけでは発生場所が残らない。
- **`catch (Exception e)` を安易に使わない**: 想定外の不具合まで隠してしまう。
- **`catch` は具体的な例外から順に書く**: 親の例外を先に書くとコンパイルエラーになる。
- **overrideしたメソッドで、親にない検査例外は `throws` に追加できない**(親の例外の子クラスならよい)。
- **`@Transactional` は、標準設定では検査例外でロールバックしない**: 必要なら `rollbackFor` を指定する。

```java
@Transactional(rollbackFor = Exception.class)
public void save() throws SampleBusinessException {
    // DB更新
}
```

**スタックトレースの読み方**: 一番下の `Caused by:` が根本原因であることが多い。その中で、**自分たちのパッケージ名が最初に出てくる行**から調べる。

## 6. 処理を追うときの手順

1. **クラス宣言を見る**: `extends` / `implements` があれば、親やインターフェースを開く
2. **`@Autowired` のフィールドを見る**: どのクラスに仕事を頼んでいるか確認する
3. **`throws` を見る**: どの例外が、どこで `catch` されるか確認する
4. **分からなければデバッガを使う**: ブレークポイントを置き、コールスタックで呼び出し順を見る

| 調べたいこと | Kiro / VS Code | Eclipse |
|---|---|---|
| 定義へ移動 | `F12` | `F3` |
| 実装・子クラスの一覧 | `Ctrl + F12` | `Ctrl + T` |
| 呼び出し元 | `Shift + F12` | `Ctrl + Shift + G` |

## 7. 新規クラスを作るときの確認

- [ ] 似た既存クラスを探し、同じ親を `extends` しているか
- [ ] `abstract` メソッドやインターフェースのメソッドに `@Override` を付けたか
- [ ] `@Service` などを付けたか(Springに管理させる場合)
- [ ] 他のServiceを `new` せず、DIで受け取っているか
- [ ] リクエストごとの値をフィールドに入れていないか
- [ ] 例外を握りつぶしていないか

## 関連ノート

- [[java備忘録]]
