# インストール / How to install Next-L Enju Leaf

このドキュメントでは、 Debian、Ubuntu、CentOS、MacOSX でのインストールについて説明しています。
その他の環境でのインストールについては、以下のリンク先のドキュメントを参照ください。

ちなみに、もっとも簡単にインストールすることができるのは、[[VirtualMachine]] です。

* お急ぎの方は、[[VirtualMachine]]をお試しください。
* Windowsでのインストールは、[[Installing_on_Windows]]を参照してください。
* Amazon EC2でのインストールは、[[Installing_on_Amazon_EC2]]を参照してください。
* Herokuでのインストールは、[[Installing_on_Heroku]]を参照してください。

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

* Ruby 2.3以上 （2.5以上を推奨）
* Ruby on Rails 5.1（5.2系を強く推奨。4.2以前からは[[UpgradingRails]]を参照してアップデートしてください）
* Java SE / OpenJDK 8（Java9以上では動作しません） 
* PostgreSQL 9.4以上 (強く推奨 / recommended) / MySQL 5.5以上 / SQLite 3.3以上
  * Next-L Enjuは、2.0以降ではPostgreSQLのみをサポートする予定です。詳細は[Roadmap](https://github.com/next-l/enju_leaf/wiki/Roadmap#2016-07-30-のenju-ws-で議論して決めた-enjuが対応するdbmsの方針)をごらんください。
  * masterブランチを使用する場合はpgcrypto拡張が必要です。
* [ImageMagick](https://imagemagick.org/)
* [Redis](https://redis.io/)
* [Apache Solr](https://lucene.apache.org/solr/) 5.5 以上 (7.x系は未検証）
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

Debianは9.5以降、Ubuntuは16.04以降を推奨します。

```bash
$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
$ curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install ruby ruby-dev
$ sudo apt-get install imagemagick libicu-dev zlib1g-dev unzip \
 openjdk-8-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install postgresql libpq-dev
$ sudo apt-get install nodejs yarn
```

### CentOS

CentOSは6.10以降、もしくは7.5以降を推奨します。以下の例はCentOS7.xです。

```bash
$ sudo yum install epel-release centos-release-scl
$ sudo yum install rh-ruby25-ruby-devel
$ sudo yum install java-1.8.0-openjdk ImageMagick \
 nodejs git gcc-c++ libxslt-devel libicu-devel zlib-devel redis \
 unzip make tar patch
$ curl -sL https://rpm.nodesource.com/setup_12.x | sudo bash -
$ curl --silent --location https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo
$ sudo yum install yarn
```

Ruby 2.5を使用する設定を行います。
/etc/profile.d/enableruby25.sh を以下の内容で作成したあと、いったんログアウトして、再度ログインしてください。

```bash
#!/bin/bash
source /opt/rh/rh-ruby25/enable
export X_SCLS="`scl enable rh-ruby25 'echo $X_SCLS'`"
```

```bash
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

## セットアップの確認

Rubyがインストールされているかどうかを確認します。以下のように「ruby」という文字が含まれている実行結果が返ってくれば、正しくインストールされています。

```bash
$ ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580) [x86_64-linux]
```

Ruby 2.5以上がインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。

## Railsのインストール

railsをインストールします。

```bash
# 必要に応じてsudoを追加
$ gem install rails -v 5.2.3
$ gem install foreman whenever
```

## Enju Leaf本体のインストール

新しいRailsアプリケーションを作成します。その際、テンプレートのURLとデータベースの種類を指定します。
以下の例ではPostgreSQLを使用しています。"your_enju"の部分は変更できます。変更した場合、以降の操作では該当部分を変更したものに読み替えてください。

- リリース版:
```bash
$ rails new enju_leaf_13 -d postgresql --skip-bundle --skip-turbolinks \
 -m https://gist.github.com/nabeta/6c56f0edf5cc1c80d9c655c2660a9c59.txt 
```

- 2.xブランチ（開発用）:
```
$ rails new enju_leaf_20 --webpacker -d postgresql --skip-turbolinks \
 -m https://gist.github.com/nabeta/a78bcca664abf0fbf4e65bc92432bd55.txt 
```

- masterブランチ（開発用）:
```
$ rails new enju_leaf_master --webpacker -d postgresql --webpack --skip-turbolinks \
 -m https://gist.github.com/nabeta/83aecb2d65444806d4f8.txt
```

作成したアプリケーションのディレクトリに移動し、必要なライブラリをインストールします。

```bash
$ cd your_enju
$ bundle -j4 --path vendor/bundle
# homebrewのバージョンが0.9以降でnokogiriのインストールがエラーになる場合、http://nokogiri.org/tutorials/installing_nokogiri.html を参照し、手動でlibiconvをインストールしておく必要がある。wgetが使えない場合は、curl -Oに置き換えて行う。
$ bundle install
$ yarn install
```

***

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

必要に応じて、データベースの接続情報を編集します。
(最低限、usernameを修正します。)

```bash
$ vi config/database.yml
```

```yaml
・・・
省略
・・・
```

```yaml
production:
  <<: *default
  database: your_enju_production
  username: vagrant # your_enjuをデータベースの接続に使用するユーザ名(この例ではvagrant)に変更
  password: <%= ENV['YOUR_ENJU_DATABASE_PASSWORD'] %>
```

データベースを作成します。

```bash
$ bundle exec rake db:create:all
```

***

### Enju Leafの初期設定

環境変数を保存するファイルを作成します。

```sh
$ echo SECRET_KEY_BASE=`bundle exec rake secret` >> .env
$ echo RAILS_SERVE_STATIC_FILES=true >> .env
$ echo REDIS_URL=redis://127.0.0.1/enju_leaf >> .env
```

enju_leafのインストールスクリプトを実行します。

```bash
$ rails g enju_leaf:setup
$ RAILS_ENV=production rails g enju_leaf:quick_install
$ RAILS_ENV=production rails g enju_leaf:seed # 1.3.2以前は実行不要
```

以下のような出力があれば、インストールスクリプトの実行は成功しています。

```
enju_leaf: Default asset file(s) are loaded successfully.
```

定時に実行される処理(cronタスク)を登録します。この作業は、ローカル環境でテストする場合は必要ありません。

```bash
$ bundle exec whenever --update-crontab
```

your_enjuディレクトリにあるProcfileを編集します。

```ruby
redis: redis-server # すでにredis-serverが自動起動している場合や、Amazon EC2での場合は、不要。
solr: bundle exec rake sunspot:solr:run # すでにSolrが自動起動している場合はコメントアウト。EC２での場合、必要。
resque: bundle exec rake environment resque:work QUEUE=enju_leaf,mailers TERM_CHILD=1
web: bundle exec rails s -b 0.0.0.0 -p 3000 # -b 0.0.0.0 は直接ブラウザアクセスする場合のみ必要
```

環境変数を保存するファイルに追記します。

```sh
$ echo RAILS_ENV=production >> .env
```

インストール作業はこれで完了です。

## アプリケーションの起動

以下のコマンドでアプリケーションを起動します。

```bash
$ foreman start
```

以下のようなメッセージが表示されたら、Webブラウザで http://localhost:3000 を開いてください。
初期アカウントは "enjuadmin", パスワードは "adminpassword" です。

```
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  WEBrick 1.3.1
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  ruby 2.2.0 (2014-12-25) [x86_64-darwin14]
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  WEBrick::HTTPServer#start: pid=88173 port=3000
```

停止はCtrl+Cキーで行います。