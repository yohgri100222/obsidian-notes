
## batとps1の基本的な違い
| 項目     | bat                | ps1                      |
| ------ | ------------------ | ------------------------ |
| 実行環境   | コマンドプロンプト（cmd.exe） | PowerShell               |
| 変数の定義  | `set`              | `$変数名 = 値`               |
| 変数の参照  | `%変数名%`            | `$変数名`                   |
| 条件分岐   | `if`               | `if / elseif / else`     |
| 繰り返し   | `for`              | `foreach`                |
| 関数     | ラベルと`call`など       | `function`               |
| エラー処理  | `ERRORLEVEL`など     | `try / catch`など          |
| JSON解析 | 標準機能では難しい          | `ConvertFrom-Json`       |
| ファイル操作 | `move`、`mkdir`など   | `Move-Item`、`New-Item`など |

## 1. 変数と設定
```
$LOCAL_DIR = $PSScriptRoot`　#実行中のps1ファイルのディレクトリ
```
```
$SUCCESS_DIR = Join-Path $LOCAL_DIR "success"　#パスを安全に連結
```
## 2. 事前チェックと終了
```
if (-not (Get-Command aws -ErrorAction SilentlyContinue)) {
    Write-Host "ERROR: AWS CLI not found."
    exit 1
}
```
`Get-Command`　で、コマンドが存在するかを確認
`Write-Host`　パワーシェルに書き込む（エラーや処理の結果）
## 3. 外部コマンドの実行
```
$S3_RESULT = & aws s3api list-objects-v2 `
    --bucket $BUCKET `
    --output json 2>&1

if ($LASTEXITCODE -ne 0) { ... }
```
`&`　変数に入っている文字列やコマンド名を実行する
 `` ` ``　行の継続
`2>&1`　 エラー出力も結果に含める
`if ($LASTEXITCODE -ne 0)`　直前のコマンドが成功しなかったら（0は成功　not equal）
## 4. 配列とパイプライン
```
$S3_OBJECTS = @(
    $S3_RESULT | Out-String | ConvertFrom-Json | Select-Object -ExpandProperty Contents
)
```
`@(...)`　中の処理の結果を配列として扱う（１件でも配列として扱うため）
`Out-String` 　行の集まりを 1 つの文字列にまとめる（JSON の解析の前に使う）
`ConvertFrom-Json` 　JSON をオブジェクトに変換します。
`-ExpandProperty` 　プロパティの中身（配列）を 1 件ずつ取り出す。
## 5. ファイルの取得と絞り込み
```
$FILES = Get-ChildItem -LiteralPath $LOCAL_DIR -File |
    Where-Object { $_.Extension -in @(".pdf", ".mp4") }
```
- `-LiteralPath` は、パスの中の `[ ]` などをワイルドカードとして解釈させません。
- `-File` は、フォルダを除外してファイルだけを取得します。
- `-in` は、配列の中に値があるかを調べます。右側は `@( )` で配列にしておきます。
- 行末の `|` で、次の行にパイプラインを続けられます。
## 6. 繰り返しと条件

```
foreach ($FILE in $FILES) {
    if ($MATCHES.Count -eq 0) {
        continue
    }
}
```

- `foreach` は配列の要素を 1 件ずつ処理します。
- `continue` は、残りの処理を飛ばして次の件に進みます。
- `-eq` は大文字と小文字を区別しません。区別したい場合は `-ceq` を使います（このスクリプトでは `-ceq` を使っています）。
- 件数の判定には `$MATCHES.Count` を使います。
## 7. 絞り込み（Where-Object）

```
$S3_OBJECTS | Where-Object {
    [System.IO.Path]::GetFileName($_.Key) -ceq $FILE.Name
}
```
- `Where-Object {}`　並んだ要素を 1 つずつ調べて条件に合うものだけ抽出
- **`[System.IO.Path]::GetFileName()`** 　最後の `/` より後ろの部分（ファイル名）を取り出す
- `$_` は、今調べている 1 件を指します。
- 条件が真のものだけが残ります。
## 8. 文字列の埋め込み

```
Write-Host "Checking: $($FILE.Name)"
"s3://$BUCKET/$S3_KEY"
```

- `$変数` は文字列の中に展開されます。
- `$($FILE.Name)` のように `$( )` で囲むと、プロパティの値も展開できます。`$FILE.Name` と書くと、`$FILE` の展開だけになって `.Name` が文字列として残ってしまうため注意が必要です。
## 9. フォルダとファイルの操作

```
if (-not (Test-Path -LiteralPath $SUCCESS_DIR)) {
    New-Item -ItemType Directory -Path $SUCCESS_DIR | Out-Null
}

Move-Item -LiteralPath $FILE.FullName -Destination $DESTINATION -ErrorAction Stop
```

- `Test-Path` は存在確認に使います。
- `New-Item -ItemType Directory` でフォルダを作ります。
- `| Out-Null` は、作成時に出る表示を捨てます。出力しないとスクリプトの戻り値に混ざります。
- `-ErrorAction Stop` を付けると、エラーが例外として扱われ、`try` / `catch` で捕まえられます。
## 10. エラー処理

```
try {
    Move-Item ... -ErrorAction Stop
}
catch {
    Write-Host $_.Exception.Message
}
```

- 通常のエラーは処理を止めないことがあるため、`-ErrorAction Stop` で確実に例外にします。
- `$_.Exception.Message` で、エラーの内容を表示できます。
- 外部コマンド（`aws`）は例外を投げないため、`$LASTEXITCODE` で判定します。
## 11.ログの出力
```
$LOG_DIR = Join-Path $PSScriptRoot "log"
$LOG_FILE = Join-Path $LOG_DIR ("upload_error_{0}.log" -f (Get-Date -Format "yyyyMMdd_HHmmss"))

function Write-ErrorLog {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Message
    )

    Write-Host "ERROR: $Message"

    # フォルダは失敗したときだけ作成する
    if (-not (Test-Path -LiteralPath $LOG_DIR)) {
        New-Item -ItemType Directory -Path $LOG_DIR | Out-Null
    }

    $line = "{0} [ERROR] {1}" -f (Get-Date -Format "yyyy-MM-dd HH:mm:ss"), $Message
    Add-Content -LiteralPath $LOG_FILE -Value $line -Encoding UTF8
}
```

- **`param( ... )`**: この関数が受け取る引数を宣言します。関数の中に書きます。
- **`[Parameter(Mandatory = $true)]`**: この引数を**必須**
- `Test-Path`：フォルダやファイルの存在確認
- `-LiteralPath`：ワイルドカード（`*` `?` `[ ]`）を特別な文字として解釈しない
- `"{0} [ERROR] {1}" -f (Get-Date -Format "yyyy-MM-dd HH:mm:ss")`：時刻を記入
- `Add-Content`：ファイルに追記