## 他のサーバへの移行

以下のものを移行する必要があります。

* データベースファイル
* アプリケーションファイル（enju_leafをインストールしたディレクトリ）

1. enju_leafをインストールしたディレクトリをバックアップします。ここでは /home/vagrant/enju ディレクトリにインストールしてあるとします。
```sh
$ cp -a /home/vagrant/enju /another/direcotry/
```
2. データベースファイルをバックアップします。
 1. SQLite3の場合
1でとったバックアップに含まれています。
 2. PostgreSQLの場合
PostgreSQLのデータベースを、pg_dumpを使用してバックアップします。以下の例では,enju_productionデータベースをenju_dump.sqlにバックアップします。
```sh
$ pg_dump enju_production > enju_dump.sql
```
 3. MySQLの場合
(TODO)
3. 以下のファイルを必要に応じて変更します。
 * config/application.yml # 書影の取得元が変わった場合
 * config/database.yml # データベースのホスト名やポートが変わった場合。SQLite3の場合は必要なし
 * config/environments/production.rb # メールサーバやmemcachedのホスト名が変わった場合
 * config/resque.yml # Redisの起動ホスト名やポートが変わった場合
 * config/schedule.rb # Enjuのインストール先ディレクトリ名が変わった場合
 * config/sunspot.yml # Solrの起動ホスト名やポートが変わった場合
4. PostgreSQLやMySQLのデータベースをリストアします。
 1. PostgreSQLの場合
```sh
$ createdb enju_production
$ psql enju_production -f enju_dump.sql
```
 2. MySQLの場合
(TODO)
5. 検索インデックスを再作成します。
```sh
$ rails c production
```
```ruby
> Manifestation.reindex
> Item.reindex
> Checkout.reindex
> User.reindex
> Agent.reindex
> SeriesStatement.reindex
> Library.reindex
> Shelf.reindex
```