# 1.5系へのアップデート

Next-L Enju Leaf 1.5では、アップロードしたファイルの保存にActiveStorageを使用しており、このマイグレーション作業が必要になります。

**警告: [必ずアプリケーションとデータベースのバックアップを取得してください！](https://github.com/next-l/enju_leaf/wiki/Backup#%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97)**

**注意: 2025年4月現在、以下の手順は検証中です。**  
**注意: Next-L Enju Leaf 1.5へのアップデートの前に、[1.4.10以上にアップデートしておいてください](https://github.com/next-l/enju_leaf/wiki/Update-to-1.4)。**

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

docker-compose.override.ymlを作成します。

```sh
cp docker-compose.override.example.yml docker-compose.override.yml
```

コンテナをビルドします。

```sh
docker compose build
```

データベースのマイグレーションを実行します。

```sh
docker compose run --rm web bin/rake enju_leaf:backfill_migration_versions
docker compose run --rm web bin/rake db:create
docker compose run --rm web bin/rake db:prepare
```

アップロードされたファイルのマイグレーションを実行します。

```sh
docker compose run --rm web bin/rake enju_leaf:migrate_attachments
```

識別子のレコードのマイグレーションを実行します。

```sh
docker compose run --rm web bin/rake enju_leaf:migrate_identifiers
```

キャッシュをクリアします。

```sh
docker compose run --rm web bin/rails r "Rails.cache.clear"
```

アプリケーションを再起動します。

```sh
docker compose up -d
```

http://localhost:8080 を開き、アクセスできることを確認します。