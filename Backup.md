## 他のサーバへの移行

以下のものを移行する必要があります。

* データベースファイル
* アプリケーションファイル（enju_leafをインストールしたディレクトリ）

### バックアップ

1. enju_leafをインストールしたディレクトリをバックアップします。ここでは /home/vagrant/enju ディレクトリにインストールしてあるとします。  
 ```sh
 $ cp -a /home/vagrant/enju /another/direcotry/
 ```
2. データベースファイルをバックアップします。
 1. SQLite3の場合  
1でとったバックアップに含まれています。データベースのファイルは /home/vagrant/enju/db/production.sqlite3 です。
 2. PostgreSQLの場合  
PostgreSQLのデータベースを、pg_dumpを使用してバックアップします。以下の例では,enju_productionデータベースをenju_dump.sqlにバックアップします。  
 ```sh
 $ pg_dump enju_production > enju_dump.sql
 ```  
 3. MySQLの場合  
(TODO)


### リストア

1. バックアップしたファイルをコピーします。ここでは /home/nabeta/enju にリストアするとします。  
 ```sh
 $ cp -a /another/direcotry/enju /home/nabeta/
 ```
2. 以下のファイルを必要に応じて変更します。
 * config/application.yml # 書影の取得元が変わった場合
 * config/database.yml # データベースのホスト名やポートが変わった場合。SQLite3の場合は必要なし
 * config/environments/production.rb # メールサーバやmemcachedのホスト名が変わった場合
 * config/resque.yml # Redisの起動ホスト名やポートが変わった場合
 * config/schedule.rb # Enjuのインストール先ディレクトリ名が変わった場合
 * config/sunspot.yml # Solrの起動ホスト名やポートが変わった場合
3. データベースをリストアします。
 1. SQLite3の場合  
your_enju/db/ 以下に、production.sqlite3ファイルをコピーします。
 2. PostgreSQLの場合   
  ```sh
  $ createdb enju_production
  $ psql enju_production -f enju_dump.sql
  ```
 3. MySQLの場合  
(TODO)
4. ライブラリをインストールします。  
 ```sh
 $ bundle update
 ```
5. Webサーバと検索サーバを起動し、検索インデックスを再作成します。  
 ```sh
 $ bundle exec rake environment sunspot:reindex RAILS_ENV=production
 ```