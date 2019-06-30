古いロードマップです。最新のロードマップは[[Roadmap]]を参照してください。

| 用途 | 1.1（1.1ブランチ） | 1.2（1.2ブランチ） | 1.3（1.3ブランチ） | 2.0（masterブランチ） |
|-----------|------------|------------|------------|------------|
| Ruby | <s>1.9.3</s> 2.0以降（2016年4月以降 [※参考 #850](https://github.com/next-l/enju_leaf/issues/850) ） | 2.1以降 | 2.3以降 | 2.5以降? |
| Rails | 3.2/4.1/4.2 | 4.2 | 5.1/5.2 | 6.0? |
| ユーザ向けUI | [enju_flower](https://github.com/next-l/enju_flower) | enju_biblioに統合 | ← | [ndl-labsearch-client](https://github.com/ineku2/ndl-labsearch-client)（NDLラボサーチ）? [参考1](http://www.kunimiya.info/blog/2014/05/17/ndl-labsearch-client/) |
| データベース | SQLite3/MySQL/PostgreSQL | ← | ← | PostgreSQL >= 9.6 |
| 検索 | [sunspot](https://github.com/sunspot/sunspot) 2.2.0 / Solr 4.x | sunspot ~> 2.2.7 / Solr 5.x | sunspot ~> 2.3.0 / Solr 6.6 | [elasticsearch-rails](https://github.com/elasticsearch/elasticsearch-rails) |
| 認証管理 | [devise](https://github.com/plataformatec/devise) | devise | ← | devise ~~[omniauth-identity](https://github.com/intridea/omniauth-identity)? [参考1](http://www.hsbt.org/diary/20150120.html#p01) [参考2](http://railscasts.com/episodes/304-omniauth-identity?language=ja&view=asciicast)~~ |
| 認可管理 | [cancancan](https://github.com/CanCanCommunity/cancancan) | [pundit](https://github.com/elabs/pundit) | ← | ← |
| 非同期処理 | [resque](https://github.com/resque/resque)のみ | [ActiveJob](http://guides.rubyonrails.org/active_job_basics.html)で対応するライブラリ | ← | ← |
| ファイルアップロード | [paperclip](https://github.com/thoughtbot/paperclip) | paperclip | ← | [ActiveStorage](http://guides.rubyonrails.org/active_storage_overview.html) |
| 多言語表示 | [globalize](https://github.com/globalize/globalize)| globalize | ← | [json_translate](https://github.com/cfabianski/json_translate) |
| Bootstrap化 | × | ← | ← | ○ |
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
