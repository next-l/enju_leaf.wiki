# インストール / How to install Next-L Enju Leaf

* <s>お急ぎの方は、[[VirtualMachine]]をお試しください。</s> バージョン1.0.5以降の仮想マシンはまだ作成していません。
* Windowsでのインストールは、[[Installing_on_Windows]]を参照してください。
* Amazon EC2でのインストールは、[[Installing_on_Amazon_EC2]]を参照してください。
* Herokuでのインストールは、[[Installing_on_Heroku]]を参照してください。

## 必要なもの / Requirement

### サーバ側

* Ruby
 * Ruby 1.9.3, 2.0.0 （2.0系を推奨。1.8系では動作しません）
* Ruby on Rails > 3.2.16 （4.0系対応版はrails4ブランチで開発中です）
* Java SE 7
* PostgreSQL > 8.4 (推奨 / recommended) / MySQL > 5.0 / SQLite > 3.3
* [memcached](http://memcached.org/)
* [ImageMagick](http://www.imagemagick.org/script/index.php)
* [Redis](http://redis.io/)

### クライアント側

* Internet Explorer 9 以上
* 2011年以降にリリースされた Mozilla Firefox / Safari / Opera / Google Chrome

## セットアップ / Setup

### Debian / Ubuntu

Ubuntuは12.04以降を推奨します。

```bash
$ sudo apt-get install ruby1.9.1-dev # Ubuntu 13.10以降は"ruby2.0-dev"
$ sudo apt-get install memcached imagemagick libicu-dev \
 openjdk-7-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install libsqlite3-dev #SQLite3を使用する場合
$ sudo apt-get install postgresql libpq-dev # PostgreSQLを使用する場合
$ sudo apt-get install mysql-server libmysqlclient-dev # MySQLを使用する場合
```

### CentOS / Scientific Linux

```bash
$ wget http://ftp.riken.jp/Linux/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm
$ sudo rpm -ivh epel-release-6-8.noarch.rpm
$ sudo yum install java-1.7.0-openjdk ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
$ sudo chkconfig memcached on
$ sudo service memcached start
$ sudo chkconfig redis on
$ sudo service redis start

# Node.jsのインストール
$ wget http://nodejs.org/dist/v0.10.22/node-v0.10.22.tar.gz
$ tar zxvf node-v0.10.22.tar.gz
$ cd node-v0.10.22
$ ./configure && make
$ sudo make install
```

PostgreSQLを使用する場合:

```bash
$ wget http://yum.postgresql.org/9.2/redhat/rhel-6-x86_64/pgdg-centos92-9.2-6.noarch.rpm
$ sudo rpm -ivh pgdg-centos92-9.2-6.noarch.rpm
$ sudo yum install postgresql92-server postgresql92-devel
$ sudo service postgresql-9.2 initdb
$ sudo chkconfig postgresql-9.2 on
$ sudo service postgresql-9.2 start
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

### Fedora

```bash
$ sudo yum install ruby git memcached ImageMagick java-1.7.0-openjdk \
 curl-devel openssl-devel ruby-devel gcc-c++ libxslt-devel redis nodejs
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
$ brew install readline openssl rbenv ruby-build
$ brew link readline openssl
$ CONFIGURE_OPTS="--with-readline-dir=/usr/local --with-openssl-dir=/usr/local" rbenv install 2.0.0-p247
$ brew install memcached imagemagick node redis
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.memcached.plist
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```

PostgreSQLを使用する場合:

```bash
$ brew install postgresql
$ initdb /usr/local/var/postgres
$ mkdir -p ~/Library/LaunchAgents
$ cp /usr/local/Cellar/postgresql/9.2.1/homebrew.mxcl.postgresql.plist ~/Library/LaunchAgents/
$ launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```

MySQLを使用する場合:

```bash
$ brew install mysql
$ unset TMPDIR
$ mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp
$ mkdir -p ~/Library/LaunchAgents
$ cp /usr/local/Cellar/mysql/5.5.28/homebrew.mxcl.mysql.plist ~/Library/LaunchAgents/
$ launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist
```

~/.profile か ~/.bash_profile を開き、

```bash
$ vi ~/.profile
```

以下の行を追加します。

```bash
# 編集後
export PATH=/usr/local/bin:$PATH
```

変更を反映させます。

```bash
$ source ~/.profile
```

***

Rubyがインストールされているかどうかを確認します。以下のように「ruby」という文字が含まれている実行結果が返ってくれば、正しくインストールされています。

```bash
$ ruby -v
ruby 1.9.3p392 (2013-02-22 revision 39386) [x86_64-darwin12.2.0]
```

Ruby 1.9.3がインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。

## Enju Leaf本体のインストール

railsをインストールします。

```bash
$ gem install bundler
$ gem install rails --version=3.2.16
```

新しいRailsアプリケーションを作成します。その際、テンプレートのURLとデータベースの種類を指定します。
以下の例ではSQLiteを使用しています。

```bash
# 以下はSQLiteを使用する場合。PostgreSQLを使用する場合は末尾の"sqlite3"を"postgresql"に、
# MySQLを使用する場合は"mysql"に変更すること
$ rails _3.2.16_ new your_enju -m https://gist.github.com/5357321.txt -d sqlite3

# 開発中のrails4ブランチを使用する場合、アプリケーションテンプレートファイルが異なります
$ rails _4.0.2_ new your_enju -m https://gist.github.com/6319160.txt -d sqlite3
```

作成したアプリケーションのディレクトリに移動します。

```bash
$ cd your_enju
```

***

データベースの設定を行います。

### PostgreSQL

PostgreSQLのユーザを追加します。以下の例では、ログイン中のユーザ名をyourdbuserとしています。

```bash
# 必要に応じて -p オプションでパスワードを設定すること
$ sudo su postgres -c createuser yourdbuser # -p yourpassword 
```

必要に応じて、データベースの接続情報を編集します。

```bash
$ vi config/database.yml
```

データベースを作成します。

```bash
$ rake db:create:all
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
default-character-set=utf8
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
$ rake db:create:all
```

### SQLite

特に設定することはありません。

***

enju_leafのインストールスクリプトを実行します。

```bash
$ rails g enju_leaf:setup
$ ENJU_ENV=production rails g enju_leaf:quick_install
```

以下のような出力があれば、インストールスクリプトの実行は成功しています。

```
Successfully stopped Solr ...
```

定時に実行される処理(cronタスク)を登録します。この作業は、ローカル環境でテストする場合は必要ありません。

```bash
$ whenever --update-crontab
```

インストール作業はこれで完了です。

## アプリケーションの起動

非同期処理用サーバを起動します。

```bash
$ rake environment resque:work QUEUE=* BACKGROUND=yes RAILS_ENV=production
```

検索サーバとWebサーバを起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
$ rails s -p 3000 -e production
```

Webブラウザで [http://localhost:3000](http://localhost:3000) を開きます。初期アカウントは "admin", パスワードは "adminpassword" です。

Go to [http://localhost:3000](http://localhost:3000) with your web browser. The default account is "admin" with the password "adminpassword".

WebサーバはCtrl + Cで停止します。検索サーバは以下のようにして停止します。

```bash
$ rake sunspot:solr:stop RAILS_ENV=production
```

再度起動する場合は、検索サーバ→Webサーバの順に起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
$ rails s -p 3000 -e production
```

### 便利な起動手順

サーバの起動には、foremanを使用すると便利です。

foremanをインストールします。

```bash
$ gem install foreman
```

以下のような内容のファイルを"Procfile"という名前で作成し、your_enjuディレクトリに保存します。

```text
memcached: memcached # すでにmemcachedが自動起動している場合は不要
redis: redis-server # すでにredis-serverが自動起動している場合は不要
solr: bundle exec rake sunspot:solr:run
resque: bundle exec rake environment resque:work QUEUE=*
web: bundle exec rails s
```

以後は以下の手順で、Webサーバや検索サーバが一度に起動できるようになります。停止はCtrl+Cキーで行います。

```bash
$ RAILS_ENV=production foreman start
```
