# 1.4系へのアップデート

**注意: 2022年8月現在、以下の手順は検証中です。**

**警告: [必ずアプリケーションとデータベースのバックアップを取得してください！](https://github.com/next-l/enju_leaf/wiki/Backup#%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97)**

**注意: Next-L Enju Leaf 1.4では、PostgreSQLのみをサポートします。SQLite・MySQLを用いてNext-L Enjuをインストールしている場合は、以下の手順でデータベースをPostgreSQLに移行する必要があります。**  
https://github.com/next-l/enju_leaf/wiki/MigrationToPostgreSQL

Enjuとnginx（Webサーバ）を停止し、アップデート前のEnjuのディレクトリをリネームします。

```sh
$ sudo systemctl stop enju_leaf.target
$ sudo systemctl stop nginx
$ mv enju old_enju
```

Docker Engineをインストールします。以下はUbuntuの手順です。その他のOSについては、[DockerのWebサイト](https://docs.docker.com/engine/install/)を参照してください。

```sh
$ sudo apt-get update
$ sudo apt-get install ca-certificates curl gnupg lsb-release
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
$ echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

新しいEnjuをダウンロードします。

```sh
$ git clone https://github.com/next-l/enju_leaf.git
$ cd enju_leaf
```

設定ファイルをコピーします。

```sh
$ cp .env.template .env
```

設定ファイル内の`POSTGRES_USER`と`POSTGRES_PASSWORD`を変更します。これらはPostgreSQLのユーザ名とパスワードで、特にパスワードは変更をおすすめします。

```sh
$ vim .env
```

アップロードしたファイルをコピーします。

```sh
$ cp -a ../old_enju/private .
```

その他、カスタマイズしているファイルや追加のマイグレーションファイルがあればコピーします。

```sh
$ cp -a ../old_enju/app/views/* app/views/
$ cp -a ../old_enju/app/models/manifestation.rb app/models/
$ cp ../old_enju/db/migrate/2021xxxx_add_custom_column_to_manifestaiton.rb db/migrate/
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

PostgreSQLのバックアップを、新しいデータベースに復元します。`-U`オプションは環境変数`POSTGRES_USER`の内容を指定します（`.env`内の記述を参照）。
パスワードをたずねられたら、環境変数`POSTGRES_PASSWORD`の内容を入力します（`.env`内の記述を参照）。

```sh
$ cp  /path/to/backup/enju_leaf_backup.sql .
$ docker compose run --rm web rake db:create
$ docker compose run --rm web psql -U enju -h postgres enju_leaf_production -f enju_leaf_backup.sql
```

マイグレーションファイルのバージョン情報を更新します。`schema_migrations`テーブルが更新されます。

```sh
$ rake enju_leaf:backfill_migration_versions RAILS_ENV=production
```

enju_bookmarkをインストールしている場合、以下のコマンドを実行します。

```
$ docker compose run --rm web rails runner 'Bookmark.find_each do |b| b.manifestation&.update(carrier_type: CarrierType.find_by(name: 'online_resource')) if b.manifesation && b.manifesation&.carrier_type.nil? end
```

Solrのインデックスを再作成します。

```sh
$ docker compose run --rm web rake sunspot:reindex
```

http://localhost:8080 を開き、アクセスできることを確認します。

アクセスできることが確認できたら、古いEnjuの自動起動の設定を無効化します。

```sh
$ sudo systemctl disable enju_leaf.target
$ sudo systemctl disable nginx
```

## 1.4系のアップデート

以下のコマンドで、最新のソースコードとコンテナを取得します。

```sh
$ cd enju_leaf
$ git pull
$ docker compose pull web workers
```

カスタマイズによってGemfileを変更している場合、イメージをビルドします。

```
$ bundle install
$ docker compose build
```

アプリケーションを再起動します。

```sh
$ docker compose down
$ docker compose up -d
```

### 1.4.0-rc.1以前からのアップデート

1.4.0-rc.1以前のEnjuをDockerでインストールしていた場合、Solrのボリュームを削除し、インデックスを再作成してください。

```sh
$ docker compose down
$ docker volume rm enju_leaf_solr
$ docker compose up -d
$ docker compose run --rm web rake sunspot:reindex
```

## コンテナが起動しない場合

以下のコマンドで出力されるエラーを、issueでお知らせください。

```sh
$ docker compose run --rm rails c
```