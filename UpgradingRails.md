# enju_leafでのRails3.2系から4.1系へのアップグレード

アプリケーションを停止し、バックアップを取ります。バックアップを取らずにアップグレードを行わないでください。

```sh
$ cp -a your_enju_leaf your_enju_leaf_backup
```

Gemfile を編集します。

```sh
$ cd your_enju_leaf
$ vi Gemfile
```

- railsのバージョン指定を変更します。

```ruby
#gem 'rails', '3.2.22' # 変更前
gem 'rails', '4.1.11' # 変更後
```

- 以下の行を削除します。

```ruby
group :assets do
  gem 'sass-rails',   '~> 3.2.3'
  gem 'coffee-rails', '~> 3.2.1'

  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  # gem 'therubyracer', :platforms => :ruby

  gem 'uglifier', '>= 1.0.3'
end
```

- 以下の行を追加します。

```ruby
gem 'sass-rails', '~> 4.0.0'
gem 'uglifier', '>= 1.3.0'
gem 'coffee-rails', '~> 4.0.0'
gem 'sdoc',          group: :doc, require: false
gem 'spring',        group: :development

gem 'protected_attributes'
gem 'non-stupid-digest-assets'
```

- 以下の行を変更します。

```ruby
# gem 'jbuilder' # 変更前
gem 'jbuilder', '~> 1.2' # 変更後
```

- enju_leaf-1.1.0.rc16以前を使用する場合、以下の行を追加します。この行は、enju_leaf-1.1.0.rc17以降にアップデートする場合は削除してください。

```ruby
gem 'statesman', '~> 0.8'
```

bundle update を実行し、依存するライブラリを更新します。

```sh
$ bundle update
```

railsの設定ファイルの更新を行います。以下のコマンドを実行します。

```sh
$ bundle exec rake rails:update
```

設定ファイルを上書きするかどうかを以下のようにたずねてきます。以下の例では、 config/boot.rb を上書きするかどうかをたずねてきています。

```sh
$ bundle exec rake rails:update
    conflict  config/boot.rb
Overwrite /Users/yourname/your_enju_leaf/config/boot.rb? (enter "h" for help) [Ynaqdh]
```

以下のファイルでは "n" を、それ以外のファイルでは "y" を選択します。
操作を誤った場合、バックアップからファイルを書き戻し、再度同じコマンドを実行してください。

- config/routes.rb
- config/initializers/inflections.rb

以下のコマンドを実行します。

```sh
$ rails g friendly_id --skip-migration
```

config/initializers/friendly_id.rb を開き、以下の行を変更します。

```ruby
# config.use :finders # 変更前
config.use :finders # 変更後
```

config/application.rb を開き、以下の行をバックアップから追記します。

```ruby
# config.time_zone = 'Central Time (US & Canada)' # 変更前
config.time_zone = 'Tokyo' # 変更後
```

```ruby
# config.i18n.default_locale = :de # 変更前
config.i18n.default_locale = :ja # 変更後
```

config/environments/production.rb を開き、以下の行をバックアップから追記します。

```ruby
Rails.application.configure do
  config.action_mailer.default_url_options = {host: 'localhost:3000'} # この行を追加
```

```ruby
# config.cache_store = :mem_cache_store # 変更前
config.cache_store = :dalli_store # 変更後
```

- WebサーバにApacheやnginxを使用しない場合、以下の行も変更します。なお、プロジェクトで配布している仮想マシンを使用している場合、変更する必要はありません。

```ruby
config.serve_static_assets = false # 変更前
config.serve_static_assets = true # 変更後
```

コンソールが開けるかどうかを確認します。

```sh
$ rails c production
```

コンソールを開いたら、以下のコマンドでフラグメントキャッシュを削除します。

```ruby
> Rails.cache.clear
> exit
```

JavaScriptとCSSのキャッシュを再作成します。

```sh
$ bundle exec rake assets:precompile
```

アプリケーションが起動できるかどうかを確認します。

```sh
$ RAILS_ENV=production foreman start
```