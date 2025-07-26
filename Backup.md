## バックアップ

### データベース

PostgreSQLのデータベースを、pg_dumpを使用してバックアップします。以下の例では、enju_productionデータベースを`/home/enju/backup/enju_dump.sql`にバックアップしています。  
* パスワードをたずねられたら、`.env`の`POSTGRES_PASSWORD`で指定しているパスワードを指定してください。
* `-U enju` の部分は、`.env`の`POSTGRES_USER`で指定しているユーザ名に変更してください。たとえば、`POSTGRES_USER=ubuntu`と指定している場合、`-U ubuntu`になります。

```sh
$ cd enju_leaf
$ docker compose run --rm web pg_dump -h postgres -U enju enju_leaf_production > /home/enju/backup/enju_dump.sql
```

### アプリケーション

Enjuをインストールしたディレクトリをバックアップします。以下の例では、`/home/enju/backup/`ディレクトリにバックアップしています。

```sh
$ cd ../
$ cp -a enju_leaf /home/enju/backup/
```

### アップロードしたファイル

アップロードしたファイルは、既定ではアプリケーションのディレクトリ内にある`storage`ディレクトリ（1.4系以前は`private`ディレクトリ）に保存されているため、上記のアプリケーションのバックアップ手順でバックアップされます。

## リストア

1. バックアップしたディレクトリをコピーします。ここでは`/home/enju/enju_leaf`にリストアするとします。  
    ```sh
    $ cp -a /home/enju/backup/enju_leaf /home/enju/enju_leaf
    ```
 
2. データベースをリストアします。  
    ```sh
    $ cd /home/enju/enju_leaf
    $ cp /home/enju/backup/enju_dump.sql .
    $ docker compose run --rm web bin/rake db:create
    $ docker compose run --rm web psql -h postgres -U enju enju_leaf_production -f enju_dump.sql
    ```

3. Webサーバと検索サーバを起動し、検索インデックスを再作成します。  
    ```sh
    $ docker compose up -d
    $ docker compose run --rm web bin/rake sunspot:reindex
    ```