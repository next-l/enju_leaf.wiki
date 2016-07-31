# インストール / How to install Next-L Enju Leaf

このドキュメントでは、 Debian、Ubuntu、CentOS、Fedora、MacOSX でのインストールについて説明しています。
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

* Ruby
 * Ruby 2.1以上 （2.2以上を強く推奨）
* Ruby on Rails 4.2（4.1以前からは[[UpgradingRails]]を参照してアップデートしてください。5.0への対応はmasterブランチで作業中）。
* Java SE / OpenJDK 7以上
* PostgreSQL 9.1以上 (強く推奨 / recommended) / MySQL 5.5以上 / SQLite 3.3以上
* [ImageMagick](http://www.imagemagick.org/script/index.php)
* [Redis](http://redis.io/)
* Apache Solr 4.x 以上 (6.x系は未検証）

### クライアント側

* 2014年以降にリリースされた以下のWebブラウザ
  * Internet Explorer 11
  * Microsoft Edge
  * Mozilla Firefox
  * Safari
  * Opera
  * Google Chrome)

## セットアップ / Setup

### Debian / Ubuntu

Debianは8.2以降、Ubuntuは14.04以降を推奨します。

DebianではRuby 2.1をインストールします。

```bash
$ sudo apt-get update
$ sudo apt-get install ruby ruby-dev
```

Ubuntu 14.04ではRuby 2.2をインストールする設定を行います。

```bash
$ sudo apt-get update
$ sudo apt-get -y install software-properties-common
$ sudo add-apt-repository -y ppa:brightbox/ruby-ng
$ sudo apt-get install ruby2.2 ruby2.2-dev
```

必要なソフトウェアをインストールします。

```bash
$ sudo apt-get install memcached imagemagick libicu-dev zlib1g-dev unzip \
 openjdk-7-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install libsqlite3-dev #SQLite3を使用する場合
$ sudo apt-get install postgresql libpq-dev # PostgreSQLを使用する場合
$ sudo apt-get install mysql-server libmysqlclient-dev # MySQLを使用する場合
```

### CentOS

```bash
$ sudo rpm -ivh http://download-i2.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-2.noarch.rpm
$ sudo yum install ruby-devel java-1.7.0-openjdk-headless ImageMagick \
 memcached nodejs git gcc-c++ libxslt-devel libicu-devel zlib-devel \
 redis make tar patch
$ sudo systemctl start memcached.service
$ sudo systemctl start redis.service
```

PostgreSQLを使用する場合:

```bash
$ sudo yum install postgresql-server postgresql-devel
$ sudo postgresql-setup initdb
$ sudo systemctl start postgresql
```

MySQLを使用する場合:

```bash
$ sudo yum install mysql-server mariadb-devel
$ sudo systemctl start mariadb
```

SQLiteを使用する場合:

```bash
$ sudo yum install sqlite-devel
```

### Fedora

```bash
$ sudo yum install ruby git patch memcached ImageMagick java-1.7.0-openjdk \
 curl-devel openssl-devel ruby-devel gcc-c++ libxslt-devel redis nodejs libicu-devel
```

PostgreSQLを使用する場合:

```bash
$ sudo yum install postgresql-server postgresql-devel
$ sudo service postgresql initdb
$ sudo chkconfig postgresql on
$ sudo service postgresql start
```

MySQLを使用する場合:

```bash
$ sudo yum install mysql-server mysql-devel
$ sudo chkconfig mysqld on
$ sudo service mysqld start
```

SQLiteを使用する場合:

```bash
$ sudo yum install sqlite-devel
```

### MacOSX

[Xcode](http://developer.apple.com/xcode/) と [Homebrew](http://mxcl.github.com/homebrew/) をインストールした後、以下のコマンドを実行します。

```bash
# 以下はOSX 10.10, Xcode 6.0.1での例です
$ brew install rbenv ruby-build memcached imagemagick node redis
$ brew install openssl readline icu4c
$ rbenv install 2.2.4
$ rbenv global 2.2.4
$ source ~/.profile
```

PostgreSQLを使用する場合:

```bash
$ brew install postgresql
$ initdb /usr/local/var/postgres
```

MySQLを使用する場合:

```bash
$ brew install mysql
$ unset TMPDIR
$ mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp
```

memcached, redis-server, PosergreSQL（もしくはMySQL）を起動します。

```bash
$ memcached &
$ redis-server &
$ postgres -D /usr/local/var/postgres & # PostgreSQLの場合
$ mysql.server start # MySQLの場合
```

***

## セットアップの確認

Rubyがインストールされているかどうかを確認します。以下のように「ruby」という文字が含まれている実行結果が返ってくれば、正しくインストールされています。

```bash
$ ruby -v
ruby 2.2.0p0 (2014-12-25 revision 49005) [x86_64-darwin14]
```

Ruby 1.9.3以上がインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。

## Railsのインストール

railsをインストールします。

```bash
# 必要に応じてsudoを追加
$ gem install rails -v=4.2.7
```

## Enju Leaf本体のインストール

新しいRailsアプリケーションを作成します。その際、テンプレートのURLとデータベースの種類を指定します。
以下の例ではSQLiteを使用しています。

```bash
# "your_enju"の部分は変更できます。変更した場合、以降の操作では該当部分を変更したものに読み替えてください。
# PostgreSQLを使用する場合。
$ rails new your_enju -m https://gist.github.com/5357321.txt -d postgresql --skip-bundle
# MySQLを使用する場合。
$ rails new your_enju -m https://gist.github.com/5357321.txt -d mysql --skip-bundle
# SQLiteを使用する場合。
$ rails new your_enju -m https://gist.github.com/5357321.txt -d sqlite3 --skip-bundle

# 開発中の1.2ブランチを使用する場合、アプリケーションテンプレートファイルが異なります。
# "postgresql"の部分を使用するDBに応じて変更してください。
$ rails new your_enju -m https://gist.githubusercontent.com/nabeta/6319160/raw -d postgresql --skip-bundle

# 開発中のmasterブランチを使用する場合、アプリケーションテンプレートファイルが異なります。
# "postgresql"の部分を使用するDBに応じて変更してください。
$ rails new your_enju -m https://gist.github.com/nabeta/83aecb2d65444806d4f8.txt -d postgresql --skip-bundle
```

作成したアプリケーションのディレクトリに移動し、必要なライブラリをインストールします。

```bash
$ cd your_enju
$ bundle -j4 # 必要に応じて --path vendor/bundle を追加
# homebrewのバージョンが0.9以降でnokogiriのインストールがエラーになる場合、http://nokogiri.org/tutorials/installing_nokogiri.html を参照し、手動でlibiconvをインストールしておく必要がある。wgetが使えない場合は、curl -Oに置き換えて行う。
$ bundle install
```

***

## データベースの設定

データベースの設定を行います。

### PostgreSQL

PostgreSQLのユーザを追加します。以下の例では、ログイン中のユーザ名をvagrantとしています。

```bash
# 必要に応じて -p オプションでパスワードを設定すること
$ sudo su postgres -c 'createuser vagrant --interactive' # -p yourpassword
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) y
Shall the new role be allowed to create more new roles? (y/n) y
```

必要に応じて、データベースの接続情報を編集します。

```bash
$ vi config/database.yml
```

```yaml
development:
  <<: *default
  database: enju12_development

  # The specified database role being used to connect to postgres.
  # To create additional roles in postgres see `$ createuser --help`.
  # When left blank, postgres will use the default role. This is
  # the same name as the operating system user that initialized the database.
  username: vagrant # データベースの接続に使用するユーザ名に変更
```

```yaml
production:
  <<: *default
  database: your_enju_production
  username: vagrant # データベースの接続に使用するユーザ名に変更
  password: <%= ENV['YOUR_ENJU_DATABASE_PASSWORD'] %>
```

データベースを作成します。

```bash
$ bundle exec rake db:create:all
```

### MySQL

MySQLの設定ファイル(/etc/my.cnf、あるいは/etc/mysql/my.cnf等。OSや環境によって異なります)を開き、
Add the following lines in your MySQL configuration file (/etc/my.cnf) if not present.

```bash
$ vi /etc/my.cnf # OSや環境によって場所は異なります
```

以下の行がなければ追加します。

```
[mysql]
default-character-set=utf8

[mysqld]
character_set_server=utf8
skip-character-set-client-handshake
default-storage-engine = innodb
```

必要に応じて、データベースの接続情報を編集します。

```bash
$ vi config/database.yml
```

データベースを作成します。

```bash
$ bundle exec rake db:create:all
```

### SQLite

特に設定することはありません。

***

### Enju Leafの初期設定

enju_leafのインストールスクリプトを実行します。

```bash
$ rails g enju_leaf:setup
$ RAILS_ENV=production rails g enju_leaf:quick_install
```

以下のような出力があれば、インストールスクリプトの実行は成功しています。

```
Successfully stopped Solr ...
```

定時に実行される処理(cronタスク)を登録します。この作業は、ローカル環境でテストする場合は必要ありません。

```bash
$ bundle exec whenever --update-crontab
```

your_enjuディレクトリにあるProcfileを編集します。

```text
memcached: memcached # すでにmemcachedが自動起動している場合はコメントアウト
redis: redis-server # すでにredis-serverが自動起動している場合はコメントアウト
solr: bundle exec rake sunspot:solr:run # すでにSolrが自動起動している場合はコメントアウト
resque: bundle exec rake environment resque:work QUEUE=enju_leaf TERM_CHILD=1
web: bundle exec rails s -b 0.0.0.0
```

環境変数を保存するファイルを作成します。

```sh
$ echo RAILS_ENV=production >> .env
$ echo SECRET_KEY_BASE=`bundle exec rake secret` >> .env
$ echo RAILS_SERVE_STATIC_FILES=true >> .env
```

インストール作業はこれで完了です。

## アプリケーションの起動

以下のコマンドでアプリケーションを起動します。

```bash
$ bundle exec foreman start
```

以下のようなメッセージが表示されたら、Webブラウザで http://localhost:3000 を開いてください。
初期アカウントは "enjuadmin", パスワードは "adminpassword" です。

```
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  WEBrick 1.3.1
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  ruby 2.2.0 (2014-12-25) [x86_64-darwin14]
06:30:17 web.1       | [2015-01-18 06:30:17] INFO  WEBrick::HTTPServer#start: pid=88173 port=3000
```

停止はCtrl+Cキーで行います。