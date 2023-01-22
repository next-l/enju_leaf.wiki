# 1.5系へのアップデート

**注意: 2023年1月現在、以下の手順は検証中です。**

**警告: [必ずアプリケーションとデータベースのバックアップを取得してください！](https://github.com/next-l/enju_leaf/wiki/Backup#%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97)**

**注意: Next-L Enju Leaf 1.4では、PostgreSQLのみをサポートします。SQLite・MySQLを用いてNext-L Enjuをインストールしている場合は、以下の手順でデータベースをPostgreSQLに移行する必要があります。**  
https://github.com/next-l/enju_leaf/wiki/MigrationToPostgreSQL

アップデートの前に、enju_leaf-1.4.1にアップデートしておいてください。

Enjuを停止します。

```sh
cd enju_leaf
docker compose down
```

新しいEnjuを取得します。

```sh
git checkout main
git pull
```

設定ファイル`.env`に、以下の行を追加します。

```sh
MINIO_ROOT_USER=enju
# MinIOのパスワード。自分で変更すること
MINIO_ROOT_PASSWORD=password
```

Enjuを再起動します。

```sh
docker compose up -d
```

データベースのマイグレーションを実行します。

```sh
docker compose run --rm web rake db:migrate
```

アップロードされたファイルのマイグレーションを実行します。

```
docker compose run --rm web rake enju_leaf:migrate_attachments
```

キャッシュをクリアします。

```sh
docker compose run --rm web rails c
```

```
> Rails.cache.clear
> exit
```

http://localhost:8080 を開き、アクセスできることを確認します。

アクセスできることが確認できたら、古いEnjuの自動起動の設定を無効化します。

```sh
$ sudo systemctl disable enju_leaf.target
$ sudo systemctl disable nginx
```