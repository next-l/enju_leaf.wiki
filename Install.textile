h1. インストール / How to install Next-L Enju Leaf

お急ぎの方は、[[VirtualMachine]]をお試しください。

h2. 必要なもの / Requirement

h3. サーバ側

h4. 必須
* Ruby
** Ruby > 1.9.2  (推奨 / recommended)
** Ruby 1.8.7, Ruby Enterprise Edition 1.8.7-2011.03
** JRuby 1.6 (実験的 / experimental)
* Ruby on Rails 3.1
* Java SE 6
* PostgreSQL > 8.4 (推奨 / recommended) / MySQL > 5.0
* "memcached":http://www.danga.com/memcached/
* "ImageMagick":http://www.imagemagick.org/script/index.php

h4. 推奨
* Solr > 3.5
* "node.js":http://nodejs.org/

h3. クライアント側

* Internet Explorer 8 以上
* Firefox 4 以上
* Safari 5 以上
* Opera 11 以上

h2. セットアップ / Setup

h3. Debian / Ubuntu

Ubuntuは11.10以降を推奨します。

<pre>
$ sudo apt-get install ruby1.9.1-dev
$ sudo apt-get install memcached imagemagick w3m antiword poppler-utils xlhtml ppthtml \
 openjdk-6-jre-headless curl git libxslt-dev build-essential
$ sudo apt-get install postgresql libpq-dev # PostgreSQLを使用する場合
$ sudo apt-get install mysql-server libmysqlclient-dev # MySQLを使用する場合
</pre>

h3. CentOS / Scientific Linux

<pre>
$ sudo yum install w3m poppler-utils ImageMagick memcached \
 java-1.6.0-openjdk git gcc-c++ libxslt-devel curl-devel \
 readline-devel libffi-devel
$ sudo yum install postgresql-server postgresql-devel # PostgreSQLを使用する場合
$ sudo service postgresql initdb # PostgreSQLを使用する場合
$ sudo chkconfig postgresql on # PostgreSQLを使用する場合
$ sudo service postgresql start # PostgreSQLを使用する場合
$ sudo yum install mysql-server mysql-devel # MySQLを使用する場合
$ sudo chkconfig mysqld on # MySQLを使用する場合
$ sudo service mysqld start # MySQLを使用する場合
</pre>

h3. MacOSX

"Xcode":http://developer.apple.com/xcode/ と "MacPorts":http://www.macports.org/ をインストールした後、以下のコマンドを実行します。

<pre>
$ sudo port install memcached ImageMagick w3m xpdf-tools
</pre>

PostgreSQLを使用する場合:

<pre>
$ sudo port install postgresql91-server
$ sudo mkdir -p /opt/local/var/db/postgresql91/defaultdb
$ sudo chown postgres:postgres /opt/local/var/db/postgresql91/defaultdb
$ sudo su postgres -c '/opt/local/lib/postgresql91/bin/initdb -D /opt/local/var/db/postgresql91/defaultdb'
$ sudo port load postgresql90-server
</pre>

MySQLを使用する場合:

<pre>
$ sudo port install mysql5-server
$ sudo -u _mysql mysql_install_db5
$ sudo port load mysql5-server
</pre>

~/.profile か ~/.bash_profile を開き、

<pre>
$ vi ~/.profile
</pre>

以下の行を探して編集します。

<pre>
# 編集前
# export PATH=/opt/local/bin:/opt/local/sbin:$PATH

# 編集後
export PATH=/opt/local/bin:/opt/local/sbin:/opt/local/lib/postgresql91/bin:/opt/local/lib/mysql5/bin:$PATH
</pre>

***

Rubyがインストールされているかどうかを確認します。

<pre>
$ which ruby
</pre>

以下のように実行結果が返ってきたら、Rubyがインストールされています。

<pre>
/usr/bin/ruby
</pre>

もしRubyがインストールされていない場合は、Rubyをインストールします。ここではrvmを使用しています。

<pre>
$ bash < <(curl -s https://raw.github.com/wayneeseguin/rvm/master/binscripts/rvm-installer )
</pre>

~/.profile か ~/.bash_profile を開き、

<pre>
$ vi ~/.profile
</pre>

以下の行を最後の行に追加します。

<pre>
'[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm" 
</pre>

変更を読み込み、Rubyをインストールします。

<pre>
$ source ~/.profile
$ rvm install 1.9.3
$ rvm use 1.9.3 --default
</pre>

h2. Enju Leaf本体のインストール

Next-L Enjuのソースコードを取得します。

<pre>
$ gem install bundler
$ git clone git://github.com/nabeta/enju_leaf.git
$ cd enju_leaf
$ git checkout 1.0
</pre>

(以下、特に断りのない限り、enju_leaf/以下での作業となります。)

初期設定ファイルをコピーします。

h3. PostgreSQL

<pre>
$ script/enju_setup pgsql
</pre>

h3. MySQL

<pre>
$ script/enju_setup mysql
</pre>

h3. SQLite

<pre>
$ script/enju_setup sqlite
</pre>

***

データベースの設定を行います。

h3. PostgreSQL

PostgreSQLのユーザを追加します。以下の例では、ユーザ名をyourdbuser, パスワードをyourdbpasswordとしています。

<pre>
$ sudo su postgres -c createuser yourdbuser -P yourdbpassword
</pre>

config/database.yml の10, 11, 37, 38, 43, 44行目を編集します。コロン(:)の前には必ずスペースを入れてください。
Edit config/database.yml at the line 10, 11, 37 ,38, 43, 44.

<pre>
    production:
      adapter: postgresql
      database: enju_production
      username: yourdbuser
      password: yourdbpassword
</pre>

h3. MySQL

Gemfile を編集します。
Edit Gemfile.

<pre>
$ vi ./Gemfile
</pre>

gem 'pg'の行をコメントアウトして、gem 'mysql2'を追記してください。

<pre>
  #gem 'pg'
  gem 'mysql2'
</pre>

MySQLの設定ファイル(/etc/my.cnf、あるいは/etc/mysql/my.cnf等。OSや環境によって異なります)を開き、
Add the following lines in your MySQL configuration file (/etc/my.cnf) if not present.

<pre>
$ vi /etc/my.cnf ※OSや環境によって場所は異なります
</pre>

以下の行がなければ追加します

<pre>
[mysql]
default-character-set=utf8

[mysqld]
default-character-set=utf8
character_set_server=utf8
skip-character-set-client-handshake
default-storage-engine = innodb
</pre>

config/database.yml の17-20, 30-32, 37-39行目を編集します。コロン(:)の前には必ずスペースを入れてください。
Edit config/database.yml at the line 17-20, line 30-32, line 37-39.

<pre>
    production:
      adapter: mysql2
      database: enju_production
      username: yourdbuser
      password: yourdbpassworrd
      socket: /var/run/mysqld/mysqld.sock
</pre>

MySQLのソケットの場所を確認するには、以下のコマンドを実行します。
To check the path to MySQL socket, run the following command.

<pre>
$ mysqladmin variables -u root -p yourdbpassword | grep socket
</pre>

h3. SQLite

Gemファイルを編集します。
Edit Gemfile.

<pre>
$ vi ./Gemfile
</pre>

以下のように変更します。

<pre>
  #gem 'pg'
  gem 'sqlite3'
</pre>

***

h2. Enju Leaf本体のインストール(続)

必要なライブラリをインストールします。

<pre>
$ bundle
</pre>

データベースを作成します。

<pre>
$ rake db:create:all
$ rake db:migrate RAILS_ENV=production
</pre>

設定ファイルにランダムな文字列を登録します。

<pre>
$ rake secret # generate a secret code
$ vi config/initializers/secret_token.rb
</pre>

<pre>
# line 7. replace 'your token' with your secret code
EnjuLeaf::Application.config.secret_token = 'your token'
</pre>

検索サーバを起動します。

<pre>
$ rake sunspot:solr:start RAILS_ENV=production
</pre>

初期データを登録します。

<pre>
$ rake db:seed RAILS_ENV=production
</pre>

定時に実行される処理(cronタスク)の設定ファイルを編集します。

<pre>
$ vi config/schedule.rb
</pre>

<pre>
# line 22. change the path
# eg. set :path, '/home/nabeta/enju_leaf'
set :path, '/path/to/enju_leaf'
</pre>

処理を登録します。

<pre>
$ whenever --update-crontab
</pre>

Webサーバと非同期処理用サーバを起動します。

<pre>
$ RAILS_ENV=production script/delayed_job start
$ rails server -e production
</pre>

Webブラウザで http://localhost:3000/ を開きます。初期アカウントは "admin", パスワードは "adminpassword" です。

Go to http://localhost:3000/ with your web browser. The default account is "admin" with the password "adminpassword".