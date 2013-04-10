# インストール / How to install Next-L Enju Leaf

* <s>お急ぎの方は、[[VirtualMachine]]をお試しください。</s> バージョン1.0.5以降の仮想マシンはまだ作成していません。
* Amazon EC2でのインストールは、[[Installing_on_Amazon_EC2]]を参照してください。
* Herokuでのインストールは、[[Installing_on_Heroku]]を参照してください。

## 必要なもの / Requirement

### サーバ側

* Ruby
 * Ruby 1.9.3, 2.0.0 （1.8系では動作しません）
* Ruby on Rails 3.2 （最新版を推奨）
* Java SE 7
* PostgreSQL > 8.4 (推奨 / recommended) / MySQL > 5.0 / SQLite > 3.3
* [memcached](http://memcached.org/)
* [ImageMagick](http://www.imagemagick.org/script/index.php)
* [Redis](http://redis.io/)

### クライアント側

* Internet Explorer 8 以上
* 2011年以降にリリースされた Mozilla Firefox / Safari / Opera / Google Chrome

## セットアップ / Setup

### Debian / Ubuntu

Ubuntuは12.04以降を推奨します。

```bash
$ sudo apt-get install ruby1.9.1-dev
$ sudo apt-get install memcached imagemagick libicu-dev \
 openjdk-7-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install postgresql libpq-dev # PostgreSQLを使用する場合
$ sudo apt-get install mysql-server libmysqlclient-dev # MySQLを使用する場合
```

### CentOS / Scientific Linux

```bash
$ wget http://ftp.riken.jp/Linux/fedora/epel/6/x86_64/epel-release-6-7.noarch.rpm
$ sudo rpm -ivh epel-release-6-7.noarch.rpm
$ sudo yum install java-1.7.0-openjdk ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
$ sudo chkconfig memcached on
$ sudo service memcached start
$ sudo chkconfig redis on
$ sudo service redis start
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

### Fedora

```bash
$ sudo install ruby git postgresql-server memcached ImageMagick java-1.7.0-openjdk \
 curl-devel openssl-devel ruby-devel postgresql-devel gcc-c++ libxslt-devel redis
```

### MacOSX

[Xcode](http://developer.apple.com/xcode/) と [Homebrew](http://mxcl.github.com/homebrew/) をインストールした後、以下のコマンドを実行します。

```bash
$ brew install readline openssl
$ brew link readline openssl
$ CONFIGURE_OPTS="--with-readline-dir=/usr/local --with-openssl-dir=/usr/local" rbenv install 1.9.3-p392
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

Ruby 1.9.3がインストールされているかどうかを確認します。以下のように「ruby 1.9.3」という文字が含まれている実行結果が返ってくれば、正しくインストールされています。

```bash
$ ruby -v
ruby 1.9.3p392 (2013-02-22 revision 39386) [x86_64-darwin12.2.0]
```

Ruby 1.9.3がインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。

## Enju Leaf本体のインストール

railsをインストールし、新しいRailsアプリケーションを作成します。

```bash
$ gem install bundler
$ gem install rails
$ rails new your_enju -d postgresql --skip-bundle # PostgreSQLを使用する場合
$ rails new your_enju -d mysql --skip-bundle  # MySQLを使用する場合
$ rails new your_enju -d sqlite3 --skip-bundle  # SQLiteを使用する場合
```

アプリケーションのディレクトリに移動し、Gemfileを編集します。

```bash
$ cd your_enju
$ vi Gemfile
```

Gemfileに次の行を追加します。

```ruby
gem 'enju_leaf', :git => 'git://github.com/nabeta/enju_leaf.git', :branch => 'gem'
gem 'enju_flower', '~> 0.1.0.pre3'
gem 'enju_ndl', '~> 0.1.0.pre13'
gem 'enju_circulation', '~> 0.1.0.pre18'
gem 'enju_subject', '~> 0.1.0.pre10'
gem 'sunspot_solr'
```

言語の判別にcharlock_holmesを使用する場合（多言語を扱う場合に推奨します）、charlock_holmesをインストールし、Gemfileに追加します。

```bash
$ gem install charlock_holmes -- --with-icu-dir=/usr
$ vi Gemfile
```

```ruby
gem 'charlock_holmes' # この行を追加
```

node.jsをインストールしていない場合（上記の例ではCentOS）、Gemfileの以下の行を編集します。

```ruby
  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  gem 'therubyracer', :platform => :ruby # 行頭の"#"を削除
```

(以下、特に断りのない限り、your_enju/以下での作業となります。)

***

データベースの設定を行います。

### PostgreSQL

PostgreSQLのユーザを追加します。以下の例では、ユーザ名をyourdbuser, パスワードをyourdbpasswordとしています。

```bash
$ sudo su postgres -c createuser yourdbuser -P yourdbpassword
```

config/database.yml の10, 11, 37, 38, 43, 44行目を編集します。コロン(:)の前には必ずスペースを入れてください。
Edit config/database.yml at the line 10, 11, 37 ,38, 43, 44.

```yaml
    development:
      adapter: postgresql
      database: enju_production
      username: yourdbuser
      password: yourdbpassword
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

config/database.yml の17-20, 30-32, 37-39行目を編集します。コロン(:)の前には必ずスペースを入れてください。
Edit config/database.yml at the line 17-20, line 30-32, line 37-39.

```yaml
    development:
      adapter: mysql2
      database: enju_production
      username: yourdbuser
      password: yourdbpassword
      socket: /var/run/mysqld/mysqld.sock
```

MySQLのソケットの場所を確認するには、以下のコマンドを実行します。
To check the path to MySQL socket, run the following command.

```bash
$ mysqladmin variables -u root -p yourdbpassword | grep socket
```

データベースを作成します。

```bash
$ rake db:create:all
```

### SQLite

特に設定することはありません。

***

## Enju Leaf本体のインストール(続)

必要なライブラリをインストールします。

```bash
$ bundle install
```

インストールスクリプトを実行します。

```bash
$ rails g enju_leaf:setup
$ rake db:migrate RAILS_ENV=production
$ RAILS_ENV=production rails g enju_leaf:quick_install
```

検索サーバを起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
```

初期設定ファイル、CSSとJavaScriptのキャッシュの作成を行います。

```bash
$ rake db:seed RAILS_ENV=production
$ rake assets:precompile
```

定時に実行される処理(cronタスク)を登録します。

```bash
$ whenever --update-crontab
```

インストール作業はこれで完了です。

## アプリケーションの起動

非同期処理用サーバとWebサーバを起動します。

```bash
$ rake resque:work QUEUE=* BACKGROUND=yes RAILS_ENV=production
$ rails server -p 3000 -e production
```

Webブラウザで http://localhost:3000/ を開きます。初期アカウントは "admin", パスワードは "adminpassword" です。

Go to http://localhost:3000/ with your web browser. The default account is "admin" with the password "adminpassword".

WebサーバはCtrl + Cで停止します。検索サーバは以下のようにして停止します。

```bash
$ rake sunspot:solr:stop RAILS_ENV=production
```

再度起動する場合は、検索サーバ→Webサーバの順に起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
$ rails server -p 3000 -e production
```