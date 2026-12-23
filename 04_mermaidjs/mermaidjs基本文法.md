# Mermaid.js 基本文法まとめ

## 1. 共通ルール

Markdownでは ` ```mermaid ` のコードブロックに書く。1行目で図の種類を宣言し、2行目以降に中身を書く。

````markdown
```mermaid
flowchart TD
    %% これはコメント
    A[開始] --> B[終了]
```
````

| 図の種類 | 宣言 | 主な用途 |
|---|---|---|
| フローチャート | `flowchart TD` | 処理の流れ、分岐 |
| シーケンス図 | `sequenceDiagram` | API・クラス間のやり取り |
| クラス図 | `classDiagram` | クラス構造 |
| ER図 | `erDiagram` | テーブル設計 |
| 状態遷移図 | `stateDiagram-v2` | ステータス管理 |
| ガントチャート | `gantt` | スケジュール |
| 円グラフ | `pie` | 割合 |

## 2. フローチャート

**向き**: `TD`(`TB`も同じ)= 上→下、`BT` = 下→上、`LR` = 左→右、`RL` = 右→左

**ノードの形**

| 書き方 | 形 | よくある用途 |
|---|---|---|
| `A[文字]` | 四角 | 処理 |
| `A(文字)` | 角丸 | 処理 |
| `A([文字])` | スタジアム型 | 開始・終了 |
| `A{文字}` | ひし形 | 条件分岐 |
| `A[(文字)]` | 円柱 | DB |
| `A((文字))` | 円 | 結合点 |
| `A[[文字]]` | 二重線の四角 | サブルーチン |

**線**

| 書き方 | 意味 |
|---|---|
| `A --> B` | 矢印 |
| `A --- B` | 線のみ |
| `A -.-> B` | 点線矢印 |
| `A ==> B` | 太線矢印 |
| `A -->\|はい\| B` | ラベル付き矢印 |

**例**(`subgraph` でグループ化)

```mermaid
flowchart TD
    Start([開始]) --> Input[質問を入力]
    Input --> Check{入力は正しい?}
    Check -->|はい| Search
    Check -->|いいえ| Input

    subgraph Server[サーバー処理]
        Search[検索] --> DB[(データベース)]
    end

    DB --> Finish([終了])
```

## 3. シーケンス図

| 書き方 | 意味 |
|---|---|
| `A->>B: 文字` | 実線矢印(呼び出し) |
| `A-->>B: 文字` | 点線矢印(応答) |
| `A-)B: 文字` | 非同期 |
| `A-xB: 文字` | 失敗・消失(先端が×) |
| `->>+` / `-->>-` | 実行中の帯(活性化)の開始 / 終了 |
| `alt` / `else` / `end` | 条件分岐 |
| `opt` / `end` | 条件を満たすときだけ実行 |
| `loop` / `end` | 繰り返し |
| `Note over A,B: 文字` | 注釈 |

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant C as Controller
    participant S as Service

    User->>+C: 質問を送信
    C->>+S: 処理を依頼
    alt 成功
        S-->>C: 回答
    else エラー
        S-->>C: エラー情報
    end
    deactivate S
    C-->>-User: 結果を表示
```

## 4. クラス図

- **可視性**: `+` public、`-` private、`#` protected、`~` package
- **ジェネリクス**: `List~String~` のように `~` で囲む

| 書き方 | 意味 |
|---|---|
| `Parent <\|-- Child` | 継承 |
| `Interface <\|.. Impl` | 実装 |
| `A *-- B` | コンポジション |
| `A o-- B` | 集約 |
| `A --> B` | 関連 |
| `A ..> B` | 依存 |

```mermaid
classDiagram
    class ChatService {
        <<interface>>
        +ask(String question) String
    }
    class ChatServiceImpl {
        -ChatRepository repository
        +ask(String question) String
    }
    ChatService <|.. ChatServiceImpl
    ChatServiceImpl --> ChatRepository
```

## 5. ER図

| 記号(左側 / 右側) | 意味 |
|---|---|
| `\|\|` / `\|\|` | 必ず1 |
| `\|o` / `o\|` | 0または1 |
| `}\|` / `\|{` | 1以上 |
| `}o` / `o{` | 0以上 |

`--` は実線(依存関係)、`..` は点線(非依存関係)。属性は `型 名前 キー "コメント"` の順に書く。

```mermaid
erDiagram
    USER ||--o{ CHAT_HISTORY : "持つ"
    USER {
        int id PK
        string name "氏名"
    }
    CHAT_HISTORY {
        int id PK
        int user_id FK
        string message
    }
```

## 6. 状態遷移図

`[*]` が開始・終了を表す。

```mermaid
stateDiagram-v2
    [*] --> 待機中
    待機中 --> 処理中: 質問を受信
    処理中 --> 待機中: 回答完了
    処理中 --> エラー: 例外発生
    エラー --> [*]
```

## 7. 色付け(フローチャート)

```mermaid
flowchart LR
    A[正常]:::ok --> B[異常]:::ng
    classDef ok fill:#d4edda,stroke:#28a745,color:#000
    classDef ng fill:#f8d7da,stroke:#dc3545,color:#000
```

## 8. つまずきやすい点

- **記号を含む文字は `"` で囲む**: `A[処理(1)]` はエラーになるので、`A["処理(1)"]` と書く。
- **小文字の `end` は予約語**: フローチャートのノードIDには使えない。`End` や `Finish` にする。
- **IDは英数字、表示は日本語にする**: `A[質問を入力]` のように分けると、エラーを避けやすく修正も楽。
- **改行は `<br>`**: `A["1行目<br>2行目"]` と書く。
- **閉じ忘れ**: `subgraph`、`alt`、`loop` などには `end` が必要。

## 参考リンク

- [Mermaid Live Editor](https://mermaid.live)(書きながらプレビューできる)
- [公式ドキュメント](https://mermaid.js.org/intro/)
