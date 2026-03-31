# csv_tool

CSVから必要な列や行を抽出するためのシンプルなCLIツールです。

## 概要

このツールは、まず以下の処理だけに絞っています。

1. 入力
2. 抽出
3. 出力

最初からテンプレート埋め込みやコマンド生成までは行わず、
元データから必要な情報だけを抜き出すことを目的にしています。

## できること

- CSVファイルを読み込む
- 指定した列だけを抽出する
- 指定キーワードを含む行だけを抽出する
- 空行を除外する
- 結果を画面表示する
- 結果を CSV / TXT に保存する
- UTF-8 / CP932 などの文字コードを指定する

## 必要環境

- Python 3.10 以上推奨

外部ライブラリは不要です。

## ファイル構成

```text
csv_tool/
  main.py
  sample.csv
  template.txt
  README.md
```


## 使い方

### 1. そのまま表示

```bash
python main.py sample.csv
```

### 2. 特定列だけ抽出

```bash
python main.py sample.csv --columns hostname,ip,vlan
```

### 3. キーワードを含む行だけ抽出

```bash
python main.py sample.csv --keyword error
```

### 4. 列抽出 + キーワード抽出

```bash
python main.py sample.csv --columns hostname,ip,vlan --keyword error
```

### 5. CSVとして保存

```bash
python main.py sample.csv --columns hostname,ip,vlan --keyword error --output result.csv
```

### 6. TXTとして保存

```bash
python main.py sample.csv --columns hostname,ip,vlan --output result.txt
```

### 7. 文字コードを指定する

```bash
python main.py sample.csv --encoding cp932
```

## オプション

* `input`

  * 入力CSVファイル

* `--columns`

  * 抽出したい列名をカンマ区切りで指定

* `--keyword`

  * 指定した文字列を含む行だけ抽出

* `--output`

  * 出力ファイル名
  * `.csv` または `.txt`

* `--encoding`

  * 入出力に使う文字コード
  * 既定値は `utf-8`

* `--template`

  * テンプレートファイルを指定して定型文を生成する
  
## 入出力例

入力CSV:

```csv
hostname,ip,port,vlan,memo
sw01,192.168.1.1,1/0/1,100,normal
sw02,192.168.1.2,1/0/2,200,error detected
sw03,192.168.1.3,1/0/3,300,normal
```

実行例:

```bash
python main.py sample.csv --columns hostname,ip,vlan --keyword error
```

出力:

```csv
hostname,ip,vlan
sw02,192.168.1.2,200
```

## テンプレート機能

このツールは、抽出したCSVの値をテンプレートに埋め込んで、
定型文を出力できます。

たとえば、調査結果の報告文、メールの下書き、設定確認文などを
手作業でコピペせずに生成できます。

### テンプレートファイル例

`template.txt`

```text
調査結果
対象機器: {hostname}
IPアドレス: {ip}
VLAN: {vlan}
確認結果: 問題ありませんでした。
```

テンプレート内の `{hostname}` や `{ip}` などは、
CSVのヘッダ名と対応しています。

### 実行例

#### 1. 画面に出力する

```bash
python main.py sample.csv --columns hostname,ip,vlan --keyword error --template template.txt
```

#### 2. テキストファイルとして保存する

```bash
python main.py sample.csv --columns hostname,ip,vlan --keyword error --template template.txt --output report.txt
```

### 出力例

```text
調査結果
対象機器: sw02
IPアドレス: 192.168.1.2
VLAN: 200
確認結果: 問題ありませんでした。
```

### 補足

* テンプレートで使う変数名は、CSVの列名と一致している必要があります
* `--template` を使う場合、出力ファイルは `.txt` を指定してください
* 複数行が抽出された場合は、各結果が `---` で区切られて出力されます

## このツールの位置づけ

このツールは、単なるCSV整形ツールではなく、
以下の流れを支援するための小さな業務自動化ツールです。

1. 入力
2. 抽出
3. 整形
4. 出力

現時点では、まず以下の2つの使い方に対応しています。

### 1. 入力 → 抽出 → 出力

* 必要な列だけを抜き出す
* 特定キーワードを含む行だけを抽出する
* 結果をCSVやTXTで保存する

### 2. 入力 → 抽出 → 整形 → 出力

* 抽出した値をテンプレートに埋め込む
* 定型の報告文や確認文を生成する

この構成により、テンプレートがない場面でも使え、
必要に応じて定型文生成へ拡張できます。

## 今後の拡張候補

* コマンド生成
* メール文面生成
* GUI対応
* ログファイル対応強化
* 正規表現による抽出


