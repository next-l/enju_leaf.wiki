# 1.4系へのアップデート

**注意: 2022年2月現在、以下の手順は検証中です。**

注意: SQLite・MySQLを用いてNext-L Enjuをインストールしている場合は、以下の手順でデータベースをPostgreSQLに移行する必要があります。  
https://github.com/next-l/enju_leaf/wiki/MigrationToPostgreSQL

Enjuを停止し、アップデート前のEnjuのディレクトリをリネームします。

```sh
$ sudo systemctl stop enju_leaf.target
$ mv enju old_enju
```

新しいEnjuを途中までセットアップします。

```sh
$ git clone -b docker-1.4 https://github.com/next-l/enju_leaf.git
$ cd enju_leaf
```

設定ファイルをコピーします。

```sh
$ cp ../old_enju/config/database.yml config/
$ cp ../old_enju/.env .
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

Enjuを再起動します。

```sh
$ docker compose up -d
```

Solrのインデックスを再作成します。

```
$ docker compose run --rm web rake sunspot:reindex RAILS_ENV=production
```

http://localhost:8080 を開き、アクセスできることを確認します。