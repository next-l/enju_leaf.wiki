# 1.4系へのアップデート

**注意: 2022年2月現在、以下の手順は検証中です。**

**警告: [必ずアプリケーションとデータベースのバックアップを取得してください！](https://github.com/next-l/enju_leaf/wiki/Backup#%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97)**

**注意: Next-L Enju Leaf 1.4では、PostgreSQLのみをサポートします。SQLite・MySQLを用いてNext-L Enjuをインストールしている場合は、以下の手順でデータベースをPostgreSQLに移行する必要があります。**  
https://github.com/next-l/enju_leaf/wiki/MigrationToPostgreSQL

Enjuを停止し、アップデート前のEnjuのディレクトリをリネームします。

```sh
$ sudo systemctl stop enju_leaf.target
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
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Docker Composeをインストールします。

```sh
$ mkdir -p ~/.docker/cli-plugins/
$ curl -SL https://github.com/docker/compose/releases/download/v2.2.3/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose
$ chmod +x ~/.docker/cli-plugins/docker-compose
```

新しいEnjuをダウンロードします。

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

<!--
PostgreSQLに接続します。

```sh
$ docker compose run --rm web rails dbconsole
```

PostgreSQLのパスワードをたずねられますので、`.env`内の`POSTGRES_PASSWORD`環境変数に書かれているパスワードを入力します。

```
Password for user postgres: 
```

PostgreSQLに接続したら、`schema_migrations`テーブルを削除して接続を終了します。

```
enju_leaf_production=# drop table schema_migrations;
enju_leaf_production=# \q
```

`schema_migrations`テーブルを再作成します。

```sh
$ docker compose run --rm web rake db:schema:load
```
-->

Enjuを再起動します。

```sh
$ docker compose up -d
```

Solrのインデックスを再作成します。

```
$ docker compose run --rm web rake sunspot:reindex RAILS_ENV=production
```

http://localhost:8080 を開き、アクセスできることを確認します。

## 1.4系のアップデート

以下のコマンドで、最新のソースコードとコンテナを取得します。

```sh
$ cd enju_leaf
$ git pull
$ docker compose build
```

アプリケーションを再起動します。

```sh
$ docker compose down
$ docker compose up -d
```

## コンテナが起動しない場合

以下のコマンドで出力されるエラーを、issueでお知らせください。

```sh
$ docker compose run --rm rails c
```