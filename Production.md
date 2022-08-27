## 本番環境での動作方法

(TODO: nginxの設定とサーバ証明書の設定を追記)

Enjuを実際に外部公開する際には、以下の設定を変更する必要があります。

1. `.env`の以下の内容を変更します。
    ```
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

1. Enjuを動作させているサーバのIPアドレスと、外部からアクセスする際のホスト名（環境変数`ENJU_LEAF_BASE_URL`に設定したURLのホスト名）を、DNSサーバに登録します。
1. Webブラウザで環境変数`ENJU_LEAF_BASE_URL`に設定したURLを開いてください。