# インストール / How to install Next-L Enju Leaf

## ご注意

* **通常のインストール方法は、[マニュアル](https://next-l.github.io/manual/1.3/)をごらんください。**
* **開発中のバージョンである1.4系（mainブランチ）のインストール方法は、[[Docker]]を参照してください。**

***

* 以下の情報は、1.4系（mainブランチ）について、開発者の方、ならびに仮想マシンを利用せずに一から構築される方を対象としています。

## 目次
* [必要なもの / Requirement](#%E5%BF%85%E8%A6%81%E3%81%AA%E3%82%82%E3%81%AE--requirement)
* [セットアップ](#%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97--setup)
* [セットアップの確認](#%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%81%AE%E7%A2%BA%E8%AA%8D)
* [Railsのインストール](#rails%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [Enju Leaf本体のインストール](#enju-leaf%E6%9C%AC%E4%BD%93%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [Enju Leafの初期設定](#enju-leaf%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)
* [アプリケーションの起動](#%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%B5%B7%E5%8B%95)

## 必要なもの / Requirement

### サーバ側

* Ruby 2.6以上（2.7を推奨。3.0以降は2022年2月時点で未対応）
* Ruby on Rails 6.1
* Java SE / OpenJDK 8（Java9以上では動作しません） 
* PostgreSQL 11以上 (強く推奨 / recommended)
  * Next-L Enjuは、1.4以降ではPostgreSQLのみをサポートします。詳細は[Roadmap](https://github.com/next-l/enju_leaf/wiki/Roadmap#2016-07-30-のenju-ws-で議論して決めた-enjuが対応するdbmsの方針)をごらんください。
* [ImageMagick](https://imagemagick.org/)
* [Redis](https://redis.io/)
* [Apache Solr](https://lucene.apache.org/solr/) 6.6 (7.x系以上は未検証）
* [yarn](https://yarnpkg.com/lang/ja/)
* Node.js

### クライアント側

* 2014年以降にリリースされた以下のWebブラウザ
  * Internet Explorer 11
  * Microsoft Edge
  * Mozilla Firefox
  * Safari
  * Opera
  * Google Chrome

## セットアップ / Setup

### Debian / Ubuntu / RPi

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

### CentOS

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

### MacOSX

[Xcode](http://developer.apple.com/xcode/) と [Homebrew](http://mxcl.github.com/homebrew/) をインストールした後、以下のコマンドを実行します。

```bash
# 以下はOSX 10.10, Xcode 6.0.1での例です。Rubyのバージョン(2.6.3)は適宜最新版に変更してください
$ brew install rbenv ruby-build imagemagick node redis yarn
$ brew install openssl readline icu4c
$ rbenv install 2.6.3
$ rbenv global 2.6.3
$ source ~/.profile
```

```bash
$ brew install postgresql
$ initdb /usr/local/var/postgres
```

  以下のコマンドでPostgreSQLを起動します。
```bash
$ postgres -D /usr/local/var/postgres & # PostgreSQLを起動
```

***

## RubyとRailsのインストール

Ruby 2.7を、[rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールします。

```
$ rbenv install 2.7.6
```

Railsをインストールします。

```bash
$ gem install rails -v 6.1.5
```

## PostgreSQLの設定

PostgreSQLのユーザを作成します。

```bash
# 必要に応じて -p オプションでパスワードを設定すること
$ sudo su postgres -c 'createuser vagrant --interactive' # -p yourpassword
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) y
Shall the new role be allowed to create more new roles? (y/n) y
```

（上の例では、ログイン中のログインID（vagrant）と合わせたPostgresSQLのユーザ名を作成しています。ログイン中のログインIDとPostgresSQLのユーザ名を合わせておくとUbuntuではパスワードの設定なしで利用できます。実行する環境にあわせて適宜変更してください。）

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
POSTGRES_USER=vagrant
POSTGRES_HOST=localhost
POSTGRES_PASSWORD=password
DATABASE_URL=postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}/enju_leaf_14_${RAILS_ENV}
```

データベースを作成します。

```bash
$ bundle exec rake db:create:all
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

インストール作業はこれで完了です。

## アプリケーションの起動

端末をふたつ開き、一方の端末で非同期処理用サーバを起動します。

```
$ bundle exec rake environment resque:work
```

もう一方の端末でWebサーバを起動します。

```
$ bundle exec rails s
```

以下のようなメッセージが表示されたら、Webブラウザで http://localhost:3000 を開いてください。
初期アカウントは "enjuadmin", パスワードは "adminpassword" です。

```
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  WEBrick 1.3.1
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  ruby 2.2.0 (2014-12-25) [x86_64-darwin14]
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  WEBrick::HTTPServer#start: pid=88173 port=3000
```

停止はCtrl+Cキーで行います。