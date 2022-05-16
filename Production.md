## 本番環境での動作方法

(TODO: nginxの設定を追記)

Enjuを実際に外部公開する際には、以下の設定を変更する必要があります。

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

また、以下のコマンドで`SECRET_KEY_BASE`を追加します。

```
echo SECRET_KEY_BASE=`docker compose run --rm web rake secret` >> .env
```

以上を実行後、[インストール](Docker)の手順を実行してください。