## 本番環境での動作方法

(TODO: nginxの設定を追記)

Enjuを実際に外部公開する際には、以下の設定を変更する必要があります。

1. `.env`の以下の内容を変更します。
    ```
    # Railsの動作環境。productionに変更
    RAILS_ENV=production

    # PostgreSQLのユーザ名
    # PostgreSQLが別サーバで動作している場合、そのサーバのユーザ名を使用
    POSTGRES_USER=enju

    # PostgreSQLのパスワード
    # PostgreSQLが別サーバで動作している場合、そのサーバのパスワードを使用
    POSTGRES_PASSWORD=password

    # PostgreSQLのホスト名。実際にPostgreSQLが動作しているサーバに変更
    POSTGRES_HOST=192.168.2.10

    # Enjuを公開するURL
    ENJU_LEAF_BASE_URL=https://enju.example.jp
    ```

1. `.env`に`SECRET_KEY_BASE`を追加します。
    ```
    echo SECRET_KEY_BASE=`docker compose run --rm web rake secret` >> .env
    ```

1. 本番環境用のデータベースを作成し、初期データを投入します。
    ```
    docker compose up -d
    docker compose run --rm web rake db:create
    docker compose run --rm web rake db:migrate
    docker compose run --rm web rake enju_leaf:setup
    docker compose run --rm web rake db:seed
    ```

1. CSSとJavaScriptのファイルを生成します。
    ```
    docker compose run --rm web rake assets:precompile
    ```
1. Webブラウザで http://localhost:8080 を開いてください。