# アップデート (Update)

Railsのアップデートについては、 [[UpgradingRails]] を参照してください。

## updating to 1.1.1

Gemfileの以下の部分を編集してください。

```sh
# 変更前
#gem 'sunspot_solr', '~> 2.2'

# 変更後
gem 'sunspot_solr', '2.2.0'
```

また、Ruby 1.9.3をお使いの場合のみ、以下の行をGemfileに追加してください。

```ruby
# 変更前
#gem 'exception_notification", '~> 4.1'

# 変更後
gem 'exception_notification', '4.1.1'

# 以下の行がGemfileになければ追加
gem 'cancancan', '~> 1.12.0'
```

以下を実行してください。

```sh
$ bundle update
$ bundle exec rake assets:precompile
```

その後、Enjuを再起動してください。

```sh
$ sudo restart enju_leaf
```

## updating to 1.1.0

（念のため）Enjuを停止してください。

```sh
$ sudo stop enju_leaf
```

また、Ruby 1.9.3をお使いの場合のみ、以下の行をGemfileに追加してください。

```ruby
gem "cancancan", "~> 1.12.0"
```

以下を実行してください。

```sh
$ bundle update
$ bundle exec rake railties:install:migrations
$ bundle exec rake db:migrate RAILS_ENV=production
$ bundle exec rake assets:precompile
```

Enjuを再起動してください。

```sh
$ sudo start enju_leaf
```

Solrが起動したら（トップ画面が表示されたら）、以下を実行してください。

```sh
$ bundle exec rake sunspot:reindex RAILS_ENV=production
```

なお、1.1.0からは書影の設定方法が図書館全体の設定で行うように変わりました。
[初期設定マニュアル 「3-1 図書館全体の設定をする」](http://next-l.github.io/manual/enju_setup_3.html#section3-1)を参考に、設定を再度行ってください。

## updating to 1.1.0.rc20

Solrを起動した状態で以下のコマンドを実行してください：

```sh
$ rake environment enju_leaf:reindex RAILS_ENV=production
```

とすれば、アップデートできます。

## updating to 1.1.0.rc19

Rails 3.2/4.1をお使いの場合のみ、Gemfileに以下の行を追加してください。Rails 4.2では追加の必要はありません。

```ruby
gem "foreigner"
```

これは、itemsテーブルのmanifestation_idカラムに外部キー制約を追加するためのものです。manifestationsテーブルのidカラムに存在しない値を、itemsテーブルのmanifestation_idカラムに設定できなくなります。ただし、この機能が有効になるのは、PostgreSQLとMySQLをお使いの場合のみです。

その後、（Rails 4.2をお使いの場合も）以下のコマンドを実行してください。

```sh
$ bundle update
$ rake railties:install:migrations
$ rake db:migrate RAILS_ENV=production
```

## updating to 1.1.0.rc18

1.1.0.rc18へのアップデート手順は以下のとおりです。

```sh
$ bundle update
$ rake railties:install:migrations
$ rake db:migrate RAILS_ENV=production
$ rake enju_leaf:upgrade RAILS_ENV=production
```

app/controllers/application_controller.rb を以下のように変更します。

変更前:
```ruby
config[:skip_user_agents] = Setting.enju.skip_mobile_agents.map{|a| a.to_sym}
```
変更後:
```ruby
config[:skip_user_agents] = ENV['ENJU_SKIP_MOBILE_AGENTS'].to_s.split(',').map{|a|
  a.to_sym
}
```

## updating to 1.1.0.rc17

1.1.0.rc17へのアップデート手順は以下のとおりです。

Gemfile に以下の行が含まれていた場合、削除して bundle update を実行してください。

```ruby
# 以下の2行を削除
gem 'protected_attributes'
gem 'statesman', '~> 0.8'
```

Ruby on Rails 3.2系/4.1系をお使いの方は、Gemfileに以下の行を追加して bundle update を実行してください。
4.2系では必要ありません。

```ruby
# 以下の行を追加
gem 'foreigner'
```

app/models/users.rb に以下のような attr_accessible を含む行が含まれていた場合、削除してください。

```ruby
attr_accessible :username
attr_accessible :email, :password, :password_confirmation, :remember_me

```

もしモデルを再定義している場合、 attr_accessible を含む行を削除してください。

以下のコマンドを実行してください。

```sh
$ rake railties:install:migrations
```

ReserveモデルのSolrのインデックスを再作成してください。

```sh
$ rails c production
> Reserve.reindex
```

その後、サーバを再起動してください。

## 1.1.0.rc16でbundle updateを実行する場合

以下の行をGemfileに追加してください。なお、rc17以降ではこの行は削除してください。

```ruby
gem 'statesman', '~> 0.8'
```

## 1.1.0.rc7〜rc15から1.1.0.rc16へのアップデート

利用者グループの名称に "First group" が存在する場合、"first_group" に変更します。

- 「図書館の管理」→「システムの設定」→「利用者グループ」→「編集」
- 名前：First group から 名前：first_group に変更
- 「更新する」ボタンを押す

enju_leafをインストールしてあるディレクトリに移動します。

```bash
$ cd your_enju
```

依存ライブラリとデータベースを更新します。以下のコマンドは、Solrを起動させた状態で実行する必要があります。

```sh
$ bundle update
$ rake railties:install:migrations
$ rails g enju_biblio:setup fixture
$ rails g enju_library:setup fixture
$ rails g enju_circulation:setup fixture
$ rails g enju_message:setup fixture
$ rake db:migrate RAILS_ENV=production
$ rake enju_circulation:migrate_old_checkout RAILS_ENV=production
$ rake enju_leaf:upgrade RAILS_ENV=production
$ rake assets:precompile RAILS_ENV=production
$ rake environment enju_leaf:reindex RAILS_ENV=production
```

注： "rails g ~ " の場合、"Overwrite /xxx/xxx/xxx.yml? (enter "h" for help) [Ynaqdh]" とでることがありますが、その場合は "a" を入力すると次に進みます。

以上を実行したら、Webサーバ・検索サーバ・非同期処理用サーバを再起動します。

### rails3系からrails4系へのアップデートでの注意

#### 注意点1: config/initializers/friendly_id.rb の修正（予約語 adminの削除）

1.1.0.rc14以前をrails3系で新規インストールし、rails4系に変更して1.1.0.rc15以降にアップデートした場合は、config/initializers/friendly_id.rb の変更が必要となります（予約語のadminを削除する必要があります）。

config/initializers/friendly_id.rb：修正前

    config.reserved_words = %w(new edit index session login logout users admin stylesheets assets javascripts images)

この部分のadminを削除します

config/initializers/friendly_id.rb：修正後

    config.reserved_words = %w(new edit index session login logout users stylesheets assets javascripts images)

## 1.1.0.rc3から1.1.0.rc7へのアップデート

```bash
$ cd your_enju/db/migrate
$ wget https://gist.github.com/nabeta/5972570/raw/1b62a8b461b787a3c536733418da947ad862cddd/20130828014440_rename_patron_to_agent.rb
$ rake db:migrate RAILS_ENV=production
```

## 1.1.0.beta3から1.1.0.rc2へのアップデート

### gemを使用してインストールしている場合

```bash
$ cd your_enju
```

Gemfileを編集します。

```ruby
gem 'enju_leaf', '~> 1.1.0.rc2'
```

app/controllers/application_controller.rbを編集します。以下の行を追加します。

```ruby
  private
  def mobylette_options
    @mobylette_options ||= ApplicationController.send(:mobylette_options).merge(
      {
        :skip_xhr_requests => false
      }
    )
  end
```

config/application.ymlを編集します。

```yml
defaults: &defaults
  enju:
    erms_url:
    # 以下の2行を追加
    skip_mobile_agents:
      - ipad
```

以下のコマンドを実行します。

```bash
$ bundle update
$ rake enju_biblio_engine:install:migrations
$ rake enju_subject_engine:install:migrations
$ rake db:migrate
$ rake assets:precompile # production環境の場合
```

検索サーバとWebサーバを再起動してください。

### gemを使用せずにインストールしている場合

```bash
$ cd enju_leaf
$ git pull origin master
```

app/controllers/application_controller.rbを編集します。以下の行を追加します。

```ruby
  private
  def mobylette_options
    @mobylette_options ||= ApplicationController.send(:mobylette_options).merge(
      {
        :skip_xhr_requests => false
      }
    )
  end
```

config/application.ymlを編集します。

```yml
defaults: &defaults
  enju:
    erms_url:
    # 以下の2行を追加
    skip_mobile_agents:
      - ipad
```

以下のコマンドを実行します。

```
$ bundle
$ rake enju_biblio_engine:install:migrations
$ rake enju_subject_engine:install:migrations
$ rake db:migrate
$ rake assets:precompile
```

検索サーバとWebサーバを再起動してください。

## 1.0.5.rc1以前からのアップデート

1.0.5.rc1以前からのアップデートには、上記の手順に加えて、以下の手順を実行してください。

1. [node.js](http://nodejs.org/)をインストールします。

2. publicディレクトリのバックアップを必要に応じて取ります。
```bash
$ cp -a public public_orig
```

3. config/application.rb の config.assets.enabled を false から true に変更します。
```bash
config.assets.enabled = true
```

4. config/environments/production.rb を更新します。メールの送信設定などに変更を加えている場合、コピー後の production.rb に改めて追加します。
```bash
$ cp config/environments/production.rb config/environments/production.rb.orig
$ cp config/environments/production.rb.sample config/environments/production.rb
```

5. 配信用のCSS・JavaScript・画像ファイルを作成します。
```bash
$ rake assets:precompile
```

6. アップデート用のスクリプトを実行します。
```bash
$ rake enju:update:to_1_0_5 RAILS_ENV=production
$ rake enju:copy_config_files
```

7. 定時に実行される処理(cronタスク)を再設定します。
```bash
$ cp config/schedule.rb.sample config/schedule.rb
$ vi config/schedule.rb
```
```ruby
# line 22. change the path
# eg. set :path, '/home/nabeta/enju_leaf'
set :path, '/path/to/enju_leaf'
```
```bash
$ whenever --update-crontab
```

## 1.1.0.beta1, beta2からのアップデート

設定ファイルをコピーします。

```bash
$ git pull origin master
#rubyやrailsのバージョンが異なる場合、Gemfileのバージョンも編集する
#あわせて bundle update を行う
$ rake enju:copy_config_files
#Resque::Helpers will be gone with no replacement in Resque 2.0.0. は無視する
```

libicu-devをインストールします。

```bash
$ sudo yum install libicu-dev # Debian/Ubuntuの場合
$ sudo yum install libicu-devel # Centos/Fedoraの場合
$ brew install icu4c # OSXの場合
$ gem install charlock_holmes --with-icu-dir=/usr
```

その後は通常のアップデートの手順と同じです。