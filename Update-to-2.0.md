# 2.0系へのアップデート

以下の例では、配布中の仮想マシンでの作業を想定しています。

注意: 配布中の仮想マシンではなく、自分でSQLite・MySQLを用いてNext-L Enjuをインストールしている場合は、以下の手順でデータベースをPostgreSQLに移行する必要があります。  
https://github.com/next-l/enju_leaf/wiki/MigrationToPostgreSQL

Enjuを停止し、アップデート前のEnjuのディレクトリをリネームします。

```sh
$ sudo systemctl stop enju_leaf.target
$ mv enju old_enju
```

新しいEnjuを途中までセットアップします。

```sh
$ gem install rails -v=5.2.4.1
$ rails _5.2.4.1_ new enju -d postgresql --skip-turbolinks \
 -m https://gist.github.com/nabeta/7effc916c91549e3c5a518960df4bd0e.txt 
$ cd enju
$ rails g enju_leaf:setup
```

設定ファイルをコピーします。

```sh
$ cp ../old_enju/config/database.yml config/
$ rm db/migrate/*
$ cp -a ../old_enju/db/migrate/ db/migrate/
$ cp ../old_enju/.env .
$ cp ../old_enju/app/models/user.rb app/models/
$ cp ../old_enju/app/controllers/application_controller.rb app/controllers/
```

アップロードしたファイルをコピーします。

```sh
$ cp -a ../old_enju/private .
```

その他、カスタマイズしているファイルがあればコピーします。

```sh
$ cp -a ../old_enju/app/views/* app/views/
$ cp -a ../old_enju/app/models/manifestation.rb app/models/
```

モデルをカスタマイズしている場合、継承元のクラスを`ActiveRecord::Base`から`ApplicationRecord`に修正してください。

```ruby
# 変更前
class Manifestation < ActiveRecord::Base
# 変更後
class Manifestation < ApplicationRecord
```

マイグレーションファイルをインストールし、データベースの更新作業を行います。

```
$ rake railties:install:migrations
$ rake db:migrate RAILS_ENV=production
```

データ移行スクリプトを実行します。

```sh
$ rake enju_leaf:upgrade RAILS_ENV=production
```

Redisのキャッシュをクリアします。

```
$ rails runner -e production 'Rails.cache.clear'
```

Enjuとnginxを再起動します。

```sh
$ sudo systemctl start enju_leaf.target
$ sudo systemctl restart nginx
```

Solrのインデックスを再作成します。

```
$ rake sunspot:reindex RAILS_ENV=production
```

http://localhost:8080 を開き、アクセスできることを確認します。