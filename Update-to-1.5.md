# 1.5系へのアップデート

Next-L Enju Leaf 1.5では、アップロードしたファイルの保存にActiveStorageとMinIOを使用しており、このマイグレーション作業が必要になります。

**注意: 2023年1月現在、以下の手順は検証中です。**

**警告: [必ずアプリケーションとデータベースのバックアップを取得してください！](https://github.com/next-l/enju_leaf/wiki/Backup#%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97)**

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
# MinIOのパスワード。必ず変更すること
MINIO_ROOT_PASSWORD=password

ENJU_LEAF_STORAGE_BUCKET=enju-leaf
ENJU_LEAF_STORAGE_ENDPOINT=http://minio:9000
```

Enjuを再起動します。development環境では`enju-leaf-development`, production環境では`enju-leaf-production`という名前のバケットがMinIOに作成されます。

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