# インストール / How to install Next-L Enju Leaf

## 通常のインストール

* **[正式リリースのバージョンである1.3系のインストール方法は、マニュアルをごらんください。](https://next-l.github.io/manual/1.3/)**
* **開発中のバージョンである1.4系のインストール方法は、[[Docker]]を参照してください。**

***

## 開発者向けインストール

* [[Docker]]でのインストールを推奨します。
* 以下の情報は、1.4系（mainブランチ）について、Dockerを利用せずに一から構築する方法を示すものです。

### 必要なもの / Requirement

* Ruby 2.7（3.0以降は2022年6月時点で未対応）
* Ruby on Rails 6.1
* Java SE / OpenJDK 8（Java9以上では動作しません） 
* PostgreSQL 11以上 (強く推奨 / recommended)
  * Next-L Enjuは、1.4以降ではPostgreSQLのみをサポートします。詳細は[Roadmap](https://github.com/next-l/enju_leaf/wiki/Roadmap#2016-07-30-のenju-ws-で議論して決めた-enjuが対応するdbmsの方針)をごらんください。
* [ImageMagick](https://imagemagick.org/)
* [Redis](https://redis.io/)
* [Apache Solr](https://lucene.apache.org/solr/) 6.6 (7.x系以上は未検証）
* [yarn](https://yarnpkg.com/)
* [Node.js](https://nodejs.org/)

### セットアップ / Setup

#### Debian / Ubuntu / RPi

Debianは9.5以降、Ubuntuは20.04以降を推奨します。

```bash
$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
$ curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install imagemagick libicu-dev zlib1g-dev unzip \
 openjdk-8-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install postgresql libpq-dev
$ sudo apt-get install nodejs yarn
```

#### CentOS

CentOSは7.9以降を推奨します。

```bash
$ sudo yum install epel-release
$ sudo yum install java-1.8.0-openjdk ImageMagick \
 nodejs git gcc-c++ libxslt-devel libicu-devel zlib-devel redis \
 unzip make tar patch
$ curl -sL https://rpm.nodesource.com/setup_16.x | sudo bash -
$ curl --silent --location https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo
$ sudo yum install yarn
$ sudo yum install postgresql-server postgresql-devel
$ sudo postgresql-setup initdb
$ sudo systemctl start postgresql
```

#### macOS

[Xcode](http://developer.apple.com/xcode/) と [Homebrew](https://brew.sh/) をインストールした後、以下のコマンドを実行します。

```bash
$ brew install rbenv ruby-build imagemagick node redis yarn
$ brew install openssl readline icu4c postgresql
$ initdb /usr/local/var/postgres
```

以下のコマンドでPostgreSQLを起動します。

```bash
$ postgres -D /usr/local/var/postgres & # PostgreSQLを起動
```

***

### PostgreSQLの設定

PostgreSQLのユーザを作成します。

```bash
# 必要に応じて -p オプションでパスワードを設定すること
$ sudo su postgres -c 'createuser vagrant --interactive' # -p yourpassword
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) y
Shall the new role be allowed to create more new roles? (y/n) y
```

上の例では、ログイン中のログインID（vagrant）と合わせたPostgresSQLのユーザ名を作成しています。ログイン中のログインIDとPostgresSQLのユーザ名を合わせておくとUbuntuではパスワードの設定なしで利用できます。実行する環境にあわせて適宜変更してください。

### Solrの設定

Solr 6.6.6をインストールし、起動します。Solr 7以上での動作は未検証です。

```
$ wget https://archive.apache.org/dist/lucene/solr/6.6.6/solr-6.6.6.tgz
$ tar zxvf solr-6.6.6.tgz
$ cd solr-6.6.6
$ bin/solr start
```

### Rubyのインストール

Ruby 2.7を、[rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールします。

```
$ rbenv install 2.7.6
```

## Enju Leaf本体のインストール

ソースコードを取得します。

```bash
$ git clone -b main https://github.com/next-l/enju_leaf.git
```

必要なライブラリをインストールします。

```bash
$ cd enju_leaf
$ bundle install
```

環境変数を保存する設定ファイル`.env`を作成します。

```sh
$ cp .env.template .env
```

`.env`を開き、データベースの接続情報を編集します。

```sh
# development環境で構築する場合、"production"を"development"に変更
RAILS_ENV=production
# production環境でリバースプロキシを使用しない場合、コメントを解除
RAILS_SERVE_STATIC_FILES=true

# ユーザ名、ホスト名、パスワードを適宜変更
POSTGRES_USER=vagrant
POSTGRES_HOST=localhost
POSTGRES_PASSWORD=password
DATABASE_URL=postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}/enju_leaf_${RAILS_ENV}

# ホスト名を変更
REDIS_URL=redis://localhost/enju-leaf-${RAILS_ENV}

# ホスト名を変更
SOLR_URL=http://localhost:8983/solr/enju_leaf_${RAILS_ENV}
```

PostgreSQLのデータベースを作成します。

```bash
$ bundle exec rake db:create:all
$ bundle exec rake db:migrate
```

Solrのコアを作成します。

```bash
# development環境で構築する場合、"production"を"development"に変更
$ ~/solr-6.6.6/bin/solr create -c enju_leaf_production -d solr/configsets/sunspot/conf/
```

enju_leafのインストールスクリプトを実行します。

```bash
$ bundle exec rake enju_leaf:setup
$ bundle exec rake db:seed
```

以下のような出力があれば、インストールスクリプトの実行は成功しています。

```
Administrator account created.
```

JavaScriptとスタイルシートを作成します。

```bash
# development環境の場合は不要
$ bundle exec rake assets:precompile
```


インストールはこれで完了です。

### アプリケーションの起動

端末をふたつ開き、一方の端末で非同期処理用サーバを起動します。

```bash
$ QUEUE=* bundle exec rake environment resque:work
```

もう一方の端末でWebサーバを起動します。

```bash
# development環境の場合、"-e production"は不要
$ bundle exec rails s -e production
```

以下のようなメッセージが表示されたら、Webブラウザで http://localhost:3000 を開いてください。
初期ユーザ名は "enjuadmin", パスワードは "adminpassword" です。

```
Puma starting in single mode...
* Puma version: 5.6.4 (ruby 2.7.6-p219) ("Birdie's Version")
*  Min threads: 5
*  Max threads: 5
*  Environment: production
*          PID: 33755
* Listening on http://0.0.0.0:3000
Use Ctrl-C to stop
```

停止はCtrl+Cキーで行います。