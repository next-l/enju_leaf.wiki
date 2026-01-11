今後のロードマップです。

| 用途 | 1.5 （1.5ブランチ） | 1.6 （1.6ブランチ） | 1.7?（mainブランチ） |
|-----------|------------|------------|------------|
| Ruby | 3.2 | 3.3 | 3.4? |
| Rails | 7.1 | 7.1 | 8.x? |
| ユーザ向けUI | 独自UI | 独自UI | Bootstrap 5 |
| データベース | PostgreSQL 13 | PostgreSQL >= 17 | ← |
| [DB構造再設計](https://github.com/next-l/enju_leaf/issues/1470) | - | - | ○ |
| 検索 | [sunspot](https://github.com/sunspot/sunspot) ~> 2.7 / Solr 8 | ← | sunspot ~> 2.7 / Solr 9? |
| 多言語表示 | [globalize](https://github.com/globalize/globalize) | ← | ← |
| 受入時の著者名自動補完 | - | - | ○ |

<!--
| 用途 | 1.3（1.3ブランチ） | 1.4（1.4ブランチ） | 1.5 （mainブランチ） |
|-----------|------------|------------|------------|
| Ruby | 2.3以降 | 2.7 | 3.2 |
| Rails | 5.1/5.2 | 6.1 | 7.1 |
| ユーザ向けUI | enju_biblioに統合 | （モジュール廃止） | ← |
| データベース | SQLite3/MySQL/PostgreSQL | PostgreSQL >= 11 | ← |
| [DB構造再設計](https://github.com/next-l/enju_leaf/issues/1470) | × | ← | 未定 |
| 検索 | [sunspot](https://github.com/sunspot/sunspot) ~> 2.3.0 / Solr 6.6 | sunspot ~> 2.6.0 / Solr 8 | ← |
| ファイルアップロード | [paperclip](https://github.com/thoughtbot/paperclip) | ← | [ActiveStorage](https://guides.rubyonrails.org/active_storage_overview.html) |
| 多言語表示 | [globalize](https://github.com/globalize/globalize) | ← | ← |
| Bootstrap化 | × | × | 延期 |
| モバイル画面振り分け | [browser](https://github.com/fnando/browser) + Rails本体で対応 ([Action Pack Variants](https://guides.rubyonrails.org/4_1_release_notes.html#action-pack-variants)) | ← | ← |
| 受入時の著者名自動補完 | [jQuery UI (Autocomplete)](https://jqueryui.com/autocomplete/) | ← | 未定 |
-->

## 2016-07-30 のEnju WS で議論して決めた Enjuが対応するDBMSの方針

### 現状：
* PostgreSQL 9.0以上 (推奨 / recommended) / MySQL 5.5以上 / SQLite 3.3以上
* Next-L が配布している仮想マシンでは、SQLite を使ってきた（今も使ってる）

### 今後の方針
* Enju Leaf 2.0 からは、PostgreSQL をメインでサポートする
* MySQLはサポートはするが、テストは積極的に作成しない
    * 一部オプション的な機能は動かないもしくは、制限されたものになる。
    * そのような機能の場合は、ドキュメントにその旨を書くことによって、MySQLを使いたい人に配慮はする。
    * ※　今のところは日英切り替え、レコードIDでのUUIDの使用
    * ※　MySQL で動かないとの報告があった場合、調査し対応する可能性はある
* SQLite は対応しない。ただし、2.0への移行措置のみ、移行スクリプトの提供する。

### 方針決定の理由

DBMSを3つもサポートするのは、アップデート用のスクリプトの作成や、
ユーザへのバグ報告への対応や、セキュリティ対策などのサポートなど、
コストがかかるため、DBMSを基本は1つのみを対応することによって
コスト減をはかりたいという目的のため。

<!--
## Version 1.1

https://github.com/next-l/enju_leaf/milestones/1.1.0

### 本体
* <s>動作にRuby 1.9.2以上を必要とする</s>（作業済み）
* 利用者の個人情報管理を別アプリケーションに分離。<s>現在のUserモデルとPatronモデルの関連は削除</s>（作業済み）
* <s>動作にSolr 3.5以上を必要とする。Solrのクエリパーサを、luceneからedismaxに変更する</s> （作業済み、1.0.5で変更）
* <s>Ruby on Railsを3.2系に更新</s> （作業済み、1.0.5で変更）
* <s>Ruby on RailsのAsset pipelineを有効にする</s> （作業済み）
* <s>編者の入力画面を、著者の入力画面に統合する。Realizeモデルは使用しない</s> （方針撤回）
* TSVでの資料インポートについて、TSVのフォーマットを変更する。具体的には、「著」「訳」「画」「編」「監修」を指定するための入力規則を変更する
* <s>資料としてアップロードしたファイルからのテキスト抽出に、[Apache Tika](http://tika.apache.org/)を使用する</s> （作業済み）
* <s>デフォルトで使用するデータベースをSQLite3に変更</s> （作業済み）
* 受入ワークフローの改善
* <s>多言語表示のための入力書式をYAMLに変更。"ja:日本語の文章"ではなく、"ja: 日本語の文章"とする（キーの前にスペースを含める）必要がある</s> （作業済み）

### 過去のロードマップ

## Version 1.2

2016年11月リリース。

* 機能追加：
  * 書影取得元を追加、設定追加
  * 表記ゆれ検索に対応
* 依存ライブラリの変更（下記参照）
* 動作環境の変更：古いRuby 1.9以下およびRuby on Rails 3以下の環境への対応をやめる
* 詳細： https://github.com/next-l/enju_leaf/milestones/1.2.0

## Version 1.3

2018年11月リリース。

* 動作環境の変更: Ruby 2.3、Rails 5.1、Solr 6.6への対応、ならびにそれ以前へのサポート中止

-->

