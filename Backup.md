## バックアップ

### データベース

PostgreSQLのデータベースを、pg_dumpを使用してバックアップします。以下の例では、enju_productionデータベースを`/home/kosuke/backup/enju_dump.sql`にバックアップしています。  
* パスワードをたずねられたら、`.env`の`POSTGRES_PASSWORD`で指定しているパスワードを指定してください。
* `-U enju` の部分は、`.env`の`POSTGRES_USER`で指定しているユーザ名に変更してください。たとえば、`POSTGRES_USER=ubuntu`と指定している場合、`-U ubuntu`になります。

```sh
$ cd enju_leaf
$ docker compose run --rm web pg_dump -h postgres -U enju enju_leaf_production > /home/kosuke/backup/enju_dump.sql
```

### アプリケーション

Enjuをインストールしたディレクトリをバックアップします。以下の例では、`/home/kosuke/backup/`ディレクトリにバックアップしています。

```sh
$ cd ../
$ cp -a enju_leaf /home/kosuke/backup/
```

### アップロードしたファイル

アップロードしたファイルは、既定ではアプリケーションのディレクトリ内にある`private`ディレクトリに保存されているため、上記のアプリケーションのバックアップ手順でバックアップされます。

## リストア

1. バックアップしたディレクトリをコピーします。ここでは`/home/kosuke/enju_leaf`にリストアするとします。  
    ```sh
    $ cp -a /home/kosuke/backup/enju_leaf /home/kosuke/enju_leaf
    ```
 
2. データベースをリストアします。  
    ```sh
    $ cd /home/kosuke/enju_leaf
    $ cp /home/kosuke/backup/enju_dump.sql .
    $ docker compose run --rm web rake db:create
    $ docker compose run --rm web psql -h postgres -U enju enju_leaf_production -f enju_dump.sql
    ```

3. Webサーバと検索サーバを起動し、検索インデックスを再作成します。  
    ```sh
    $ docker compose up -d
    $ docker compose run --rm web rake sunspot:reindex
    ```