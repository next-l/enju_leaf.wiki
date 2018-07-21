今後のロードマップです。

## Version 1.2

2016年11月リリースを予定。

* 機能追加：
  * 書影取得元を追加、設定追加
  * 表記ゆれ検索に対応
* 依存ライブラリの変更（下記参照）
* 動作環境の変更：古いRuby 1.9以下およびRuby on Rails 3以下の環境への対応をやめる
* 詳細： https://github.com/next-l/enju_leaf/milestones/1.2.0

## Version 1.3

2018年内のリリースを予定。

* 動作環境の変更: Ruby 2.3、Rails 5.1、Solr 6.6への対応、ならびにそれ以前へのサポート中止

## Version 2.0

リリースを予定。

* ユーザ向けUIの変更（Bootstrap化）
* 検索エンジンの変更（ElasticSearch化）

### 依存ライブラリの変更

| 用途 | 1.1（1.1ブランチ） | 1.2（1.2ブランチ） | 1.3（1.3ブランチ） | 2.0（masterブランチ） |
|-----------|------------|------------|------------|------------|
| Ruby | <s>1.9.3</s>2.0以降（2016年4月以降 [※参考 #850](https://github.com/next-l/enju_leaf/issues/850) ） | 2.1以降 | 2.3以降 | 2.4以降? |
| Rails | 3.2/4.1/4.2 | 4.2 | 5.1 | 5.2? |
| ユーザ向けUI | [enju_flower](https://github.com/next-l/enju_flower) | enju_biblioに統合 | ← | [ndl-labsearch-client](https://github.com/ineku2/ndl-labsearch-client)（NDLラボサーチ）? [参考1](http://www.kunimiya.info/blog/2014/05/17/ndl-labsearch-client/) |
| データベース | SQLite3/MySQL/PostgreSQL | SQLite3/MySQL/PostgreSQL | ← | PostgreSQL >= 9.4 |
| 検索 | [sunspot](https://github.com/sunspot/sunspot) 2.2.0 / Solr 4.x | sunspot ~> 2.2.7 / Solr 5.x | sunspot ~> 2.3.0 / Solr 6.6 | [elasticsearch-rails](https://github.com/elasticsearch/elasticsearch-rails) |
| 認証管理 | [devise](https://github.com/plataformatec/devise) | devise | ← | devise ~~[omniauth-identity](https://github.com/intridea/omniauth-identity)? [参考1](http://www.hsbt.org/diary/20150120.html#p01) [参考2](http://railscasts.com/episodes/304-omniauth-identity?language=ja&view=asciicast)~~ |
| 認可管理 | [cancancan](https://github.com/CanCanCommunity/cancancan) | [pundit](https://github.com/elabs/pundit) | ← | ← |
| 非同期処理 | [resque](https://github.com/resque/resque)のみ | [ActiveJob](http://guides.rubyonrails.org/active_job_basics.html)で対応するライブラリ | ← | ← |
| ファイルアップロード | [paperclip](https://github.com/thoughtbot/paperclip) | paperclip | ← | ~~[refile](https://github.com/elabs/refile) ([参考1](http://www.elabs.se/blog/68-refile-fixing-ruby-file-uploads)),~~ [shrine](https://github.com/janko-m/shrine) |
| 多言語表示 | [globalize](https://github.com/globalize/globalize)| globalize | ← | [json_translate](https://github.com/cfabianski/json_translate) |
| Bootstrap化 | × | × | ← | ○ |
| モバイル画面振り分け | [mobylette](https://github.com/tscolari/mobylette) | [browser](https://github.com/fnando/browser) + Rails本体で対応 ([Action Pack Variants](http://guides.rubyonrails.org/4_1_release_notes.html#action-pack-variants)) | ← | ← |
| パラメータ受け取り | [protected_attributes](https://github.com/rails/protected_attributes) -> [strong_parameters](https://github.com/rails/strong_parameters) に移行(1.1.0.rc17) | Rails本体で対応 (strong_parameters) | ← | ← |
| 設定ファイル管理 | [settingslogic](https://github.com/settingslogic/settingslogic) -> [dotenv-rails](https://github.com/bkeepers/dotenv) に移行 | dotenv-rails | ← | ← |
| フォームの動的追加 | [nested_form](https://github.com/ryanb/nested_form) | [cocoon](https://github.com/nathanvda/cocoon) | ← | ← |
| 受入時の著者名自動補完 | × | [jQuery UI (Autocomplete)](https://jqueryui.com/autocomplete/) | ← | [typeahead](http://typeahead.js.org) |
<!--
enju_seedはユーザ管理用モジュールとして再利用
| ダミーパッケージ | [enju_seed](https://github.com/next-l/enju_seed) ->使用せず（注：1.1.0には作業済み）| 使用せず | 使用せず | | 使用せず |
-->

* 一部のモジュールを~~別アプリケーション~~ Mountable Engineとして切り出し
 * enju_bookmark
 * enju_question
* [Heroku Button](https://blog.heroku.com/archives/2014/8/7/heroku-button)による一発起動

<!--
その他は[IssuesのMilestone](https://github.com/nabeta/enju_leaf/issues?sort=created&direction=desc&state=open&page=1&milestone=2)を参照のこと。
-->

## Version 1.1

https://github.com/next-l/enju_leaf/milestones/1.1.0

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
-->