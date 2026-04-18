# 1.6系へのアップデート

Next-L Enju Leaf 1.6では、PostgreSQLを17に更新しており、このマイグレーション作業が必要になります。

- **警告: [必ずアプリケーションとデータベースのバックアップを取得してください！](https://github.com/next-l/enju_leaf/wiki/Backup#%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97)**
- **注意: Next-L Enju Leaf 1.6へのアップデートの前に、[必ず1.5.2以上にアップデートしておいてください](https://github.com/next-l/enju_leaf/wiki/Update-to-1.5)。**
- **注意: Docker Desktopをお使いの場合、[必ずインストール時点での最新版にアップデートしておいてください](https://www.docker.com/products/docker-desktop/)。Docker Desktopをお使いでない場合、Docker Compose 2.38.0以上が必要になります。**

PostgreSQLのバックアップを取得します。`-c`オプション（リストア時に既存のオブジェクトを削除する）を必ずつけてください。

```sh
docker compose run --rm web pg_dump -c -h postgres -U enju enju_leaf_production > tmp/enju_dump.sql
```

Enjuを停止します。

```sh
docker compose down
```

新しいEnjuを取得します。

```sh
git fetch
git checkout 1.6
git pull
```

コンテナをビルドします。

```sh
docker compose build
```

PostgreSQLのボリューム名を確認します。

```sh
docker compose volumes
```

出力結果のうち、VOLUME_NAMEに`postgres`と表示されているのが、PostgreSQLのボリューム名になります。

```
DRIVER    VOLUME NAME
local     enju_leaf_postgres
```

PostgreSQLのボリュームを削除します。ボリューム名を指定してください。**この操作では古いデータベースを削除しますので、実行前に必ずバックアップを取得しておいてください。**

```sh
docker volume rm enju_leaf_postgres
```

PostgreSQLを起動します。

```sh
docker compose up -d postgres
```

PostgreSQLのデータベースを作成します。

```
docker compose run --rm web bin/rake db:prepare
```

PostgreSQLのデータをリストアします。

```sh
docker compose run --rm web psql -h postgres -U enju enju_leaf_production -f tmp/enju_dump.sql
```

データベースを更新します。

```sh
docker compose run --rm web bin/rake db:migrate
```

CSSとJavaScriptを作成します。

```sh
docker compose run --rm web bin/rake assets:clobber
docker compose run --rm web yarn install
docker compose run --rm web bin/rake assets:precompile
```

PostgreSQLを停止し、アプリケーションを起動します。

```sh
docker compose down
docker compose up -d
```

Solrのインデックスを再作成します。

```sh
docker compose run --rm web bin/rake sunspot:reindex
```

http://localhost:8080 を開き、アクセスできることを確認します。正常に動作することを確認したら、バックアップを削除します。

```sh
rm tmp/enju_dump.sql
```