# 開発者向け仕様書（eFootballのフォーメーション サッカー選手データベース）

## 概要

### 目的

eFootballのフォーメーションに並べるサッカー選手を一覧で表示し，詳細表示，新規登録，編集，削除ができるWebアプリケーションである．本書は，このシステムを改良・保守する開発者を対象に，データ構造，ページ遷移，各リソースの機能を説明する．

### 使用技術

項目 | 内容
-|-
実行環境 | Node.js
Webフレームワーク | Express
テンプレートエンジン | EJS
データの保存先 | 変数`soccerplayers`（配列）．データベースは使用しないため，サーバを再起動すると初期状態に戻る
ポート番号 | 8080

JavaScriptファイル（`app5.js`）の先頭には`"use strict";`を記述している．

### 起動方法

```text
$ node app5.js
```

起動後，Webブラウザで http://localhost:8080/soccerplayers にアクセスすると一覧が表示される．

### ファイル構成

ファイル | 内容
-|-
`app5.js` | サーバ本体（ルーティングとデータ）．他のシステムと同じファイルに記述している
`views/db3.ejs` | 一覧表示のテンプレート
`views/db3_detail.ejs` | 詳細表示のテンプレート
`views/db3_edit.ejs` | 編集のテンプレート
`public/db3_new.html` | 新規登録フォーム（静的HTML）

## データ構造

### 変数

`soccerplayers`は，1件分のデータを表すオブジェクトの配列である．配列の1要素が選手1件に対応する．初期データは11件である．

### 項目

項目名 | 型 | 内容 | 例
-|-|-|-
`id` | 数値 | 登録時に自動で付ける番号（`配列の長さ + 1`） | `1`
`position` | 文字列 | ポジション | `GK`
`name` | 文字列 | 選手名 | `ロドリ`
`club` | 文字列 | 所属クラブ．引退した選手は`引退` | `マンチェスター・シティ`
`country` | 文字列 | 出身国 | `スペイン`
`foot` | 文字列 | 利き足 | `右足`

### データの例

```javascript
{ id: 6, position: "DMF", name: "ロドリ", club: "マンチェスター・シティ", country: "スペイン", foot: "右足" }
```

### idと添字

`id`は登録時に`配列の長さ + 1`で付ける番号である．一方，リソース名に含める番号`:number`は，配列の添字（0始まり）である．例えば，先頭のデータは`id`が1，`:number`が0である．

データを削除すると`id`に欠番が生じる．一覧や詳細へのリンクは添字で作っているため，動作には影響しない．

## リソース名と機能

### リソース名の一覧

機能 | メソッド | リソース名 | 種別 | 使用するファイル
-|-|-|-|-
一覧 | GET | `/soccerplayers` | 表示 | `db3.ejs`
新規登録 | GET | `/soccerplayers/create` | 表示・フォーム | `public/db3_new.html`へリダイレクト
詳細表示 | GET | `/soccerplayers/:number` | 表示 | `db3_detail.ejs`
削除 | GET | `/soccerplayers/delete/:number` | 実際の処理 | なし（一覧へリダイレクト）
新規登録処理 | POST | `/soccerplayers` | 実際の処理 | `db3.ejs`
編集 | GET | `/soccerplayers/edit/:number` | 表示・フォーム | `db3_edit.ejs`
更新処理 | POST | `/soccerplayers/update/:number` | 実際の処理 | なし（一覧へリダイレクト）

`/soccerplayers/create`は`/soccerplayers/:number`より先に定義すること．順序を逆にすると，`create`が番号として扱われて正しく動作しない．

### keiyo2との対応

京葉線データベースアプリ（keiyo2）と，リソース名とページ遷移を統一している．

機能 | keiyo2 | 本システム
-|-|-
一覧 | `GET /keiyo2` | `GET /soccerplayers`
新規登録 | `GET /keiyo2/create` | `GET /soccerplayers/create`
詳細表示 | `GET /keiyo2/:number` | `GET /soccerplayers/:number`
削除 | `GET /keiyo2/delete/:number` | `GET /soccerplayers/delete/:number`
新規登録処理 | `POST /keiyo2` | `POST /soccerplayers`
編集 | `GET /keiyo2/edit/:number` | `GET /soccerplayers/edit/:number`
更新処理 | `POST /keiyo2/update/:number` | `POST /soccerplayers/update/:number`

### keiyo2と異なる点

keiyo2と異なる点とその理由を以下に示す．

1. 編集フォームの送信先に，`data.id - 1`ではなく，ルートから渡される`id`（添字）を使用している．データを削除すると`id`と添字が一致しなくなり，別のデータを更新してしまうためである．
1. 削除を実行するリンクは，詳細表示のページに置いている．keiyo2では置き場所が指定されておらず，各システムで決めてよいため．

## ページ遷移

### 遷移図

```mermaid
stateDiagram-v2
    [*] --> 一覧表示
    一覧表示 --> 詳細表示: 選手名からリンク
    詳細表示 --> 編集画面: 編集リンク
    編集画面 --> 更新処理: 更新ボタン
    更新処理 --> 一覧表示: リダイレクト
    一覧表示 --> 新規登録画面: 登録リンク
    新規登録画面 --> 新規登録処理: 登録ボタン
    新規登録処理 --> 一覧表示: 一覧を表示
    詳細表示 --> 削除処理: 削除リンク
    削除処理 --> 一覧表示: リダイレクト
    詳細表示 --> 一覧表示: 一覧に戻るリンク
    編集画面 --> 詳細表示: 詳細画面に戻るリンク
    新規登録画面 --> 一覧表示: 一覧に戻るリンク
```

### 遷移の一覧

遷移元 | 遷移先 | 操作 | HTTPメソッドとリソース名
-|-|-|-
一覧表示 | 詳細表示 | 選手名からリンク | GET `/soccerplayers/:number`
一覧表示 | 新規登録画面 | 登録リンク | GET `/soccerplayers/create`
新規登録画面 | 新規登録処理 | 登録ボタン | POST `/soccerplayers`
新規登録処理 | 一覧表示 | （自動） | 一覧を直接表示する（URLは`/soccerplayers`のまま）
詳細表示 | 編集画面 | 編集リンク | GET `/soccerplayers/edit/:number`
詳細表示 | 削除処理 | 削除リンク | GET `/soccerplayers/delete/:number`
編集画面 | 更新処理 | 更新ボタン | POST `/soccerplayers/update/:number`
更新処理 | 一覧表示 | （自動） | リダイレクト `/soccerplayers`
削除処理 | 一覧表示 | （自動） | リダイレクト `/soccerplayers`
詳細表示，編集画面，新規登録画面 | 一覧表示 / 詳細表示 | 戻るリンク | GET `/soccerplayers`，GET `/soccerplayers/:number`

## リソースごとの機能の詳細

### 一覧（GET /soccerplayers）

- 機能：全選手のID，ポジション，選手名を表で表示する．選手名は詳細表示へのリンクになっている．ページの下部に，新規登録へのリンクがある．
- パラメータ：なし
- 処理：`soccerplayers`全体を`data`として`db3.ejs`に渡して描画する．
- 備考：詳細表示へのリンクは配列の添字（0始まり）で作っており，一覧に表示される`id`とは一致しない場合がある．

### 新規登録（GET /soccerplayers/create）

- 機能：新規登録フォームを表示する．
- 処理：`/public/db3_new.html`へリダイレクトする．フォームは静的HTMLで，EJSは使用しない．
- フォームの項目：`position`（ポジション），`name`（選手名），`club`（所属クラブ），`country`（出身国），`foot`（利き足）
- 送信先：`POST /soccerplayers`

### 詳細表示（GET /soccerplayers/:number）

- 機能：指定した選手の詳細を表示する．
- パラメータ：パスパラメータ`:number`（配列の添字）
- 処理：`soccerplayers[ number ]`を`data`，`number`を`id`として`db3_detail.ejs`に渡して描画する．
- 表示内容：ID，ポジション，選手名，所属クラブ，出身国，利き足を表で表示する．ページの下部に，編集，削除，一覧へ戻るリンクがある．
- 遷移先：編集画面，削除処理，一覧表示

### 削除（GET /soccerplayers/delete/:number）

- 機能：指定した選手を削除する．
- パラメータ：パスパラメータ`:number`（配列の添字）
- 処理：`soccerplayers.splice( number, 1 )`で1件削除する．
- 削除後に表示する内容：`/soccerplayers`へリダイレクトし，一覧を表示する．
- 備考：確認ページは表示しない．詳細表示のページの削除リンクから実行する．

### 新規登録処理（POST /soccerplayers）

- 機能：フォームの内容で選手を新規登録する．
- パラメータ：リクエストボディ（`req.body`）の`position`，`name`，`club`，`country`，`foot`
- 処理：`id`を`配列の長さ + 1`として，オブジェクトを`soccerplayers`の末尾に追加する．追加後の配列をコンソールに出力する．
- 登録後に表示する内容：一覧を直接描画する（リダイレクトではない）．
- 備考：登録後にブラウザで再読み込みをすると，同じデータが重複して登録される．

### 編集（GET /soccerplayers/edit/:number）

- 機能：指定した選手の編集フォームを表示する．
- パラメータ：パスパラメータ`:number`（配列の添字）
- 処理：`soccerplayers[ number ]`を`data`，`number`を`id`として`db3_edit.ejs`に渡して描画する．各入力欄には現在の値が入っている．
- 送信先：`POST /soccerplayers/update/:number`（`:number`には`id`を使用する）

### 更新処理（POST /soccerplayers/update/:number）

- 機能：指定した選手の内容を更新する．
- パラメータ：パスパラメータ`:number`（配列の添字），リクエストボディ（`req.body`）の`position`，`name`，`club`，`country`，`foot`
- 処理：該当データの各項目をフォームの値で上書きする．`id`は変更しない．更新後の配列をコンソールに出力する．
- 更新後に表示する内容：`/soccerplayers`へリダイレクトし，一覧を表示する．

## 動作確認

`curl`コマンドで各リソースの動作を確認できる．

```text
$ curl http://localhost:8080/soccerplayers
$ curl http://localhost:8080/soccerplayers/0
$ curl -X POST http://localhost:8080/soccerplayers -d "position=CB&name=テスト選手&club=テストFC&country=日本&foot=右足"
$ curl -i http://localhost:8080/soccerplayers/delete/0
```

## 既知の制約

本来はデータベースとのやり取りや厳重なチェックが必要な部分を，授業の範囲に合わせて省略している．

- 存在しない番号を指定した場合のチェックをしていない．詳細表示，編集，更新で存在しない番号を指定すると，エラー画面になる．
- 削除で，範囲外の番号を指定すると何も削除されない．負の数や数値以外を指定すると，意図しないデータが削除される場合がある．
- 入力内容の検証をしていない．フォームから送られた値は，すべて文字列のまま保存される．
- 登録時に`id`を`配列の長さ + 1`で付けるため，削除後に登録すると`id`が重複する場合がある．
- 削除をGETで行うため，URLにアクセスするだけで削除される．
- データは変数内に保存しているため，サーバを再起動すると初期状態に戻る．

## 関連情報

- 開発者向け仕様書（野球選手）：[spec_baseballplayers.md](spec_baseballplayers.md)
- 開発者向け仕様書（映画）：[spec_movies.md](spec_movies.md)
- 管理者向け仕様書：[spec_admin.md](spec_admin.md)
- 利用者向け仕様書：[spec_user_soccerplayers.md](spec_user_soccerplayers.md)
- ソースコード：<https://github.com/Isiitomo/webpro_06>