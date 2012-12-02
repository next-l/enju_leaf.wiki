# Amazon EC2へのインストール

動作にはSmallインスタンス以上を強く推奨します。

以下の操作はAmazon Linux AMIを使用した場合のものです。


必要なパッケージをインストールします。
<pre>
$ sudo yum install ruby19-devel ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
</pre>

データベースをインストールします。ここではPostgreSQLを選択しています。
<pre>
$ sudo yum install postgresql9-devel postgresql9-server
$ sudo service postgresql initdb
</pre>

PostgreSQLとmemcachedを起動し、自動起動を設定します。
<pre>
$ sudo /etc/init.d/postgresql start
$ sudo /etc/init.d/memcached start
$ sudo chkconfig postgresql on
$ sudo chkconfig memcached on
</pre>

PostgreSQLのユーザを作成します。
<pre>
$ sudo su postgres -l -c 'createuser -d ec2-user'
</pre>

enju_leafのソースコードを取得します。
<pre>
$ git clone git://github.com/nabeta/enju_leaf.git
$ cd enju_leaf
</pre>

Amazon Linux AMIではrubyが/usr/bin/ruby1.9としてインストールされるため、初期設定スクリプトが動作しません。このため、初期設定スクリプトを書き換えます。script/enju_setupの1行目を編集します。

<pre>
$ vi script/enju_setup
</pre>

変更前:

<pre>
#!/usr/bin/env ruby
</pre>

変更後:

<pre>
#!/usr/bin/env ruby1.9
</pre>

初期設定スクリプトを実行します。ここではPostgreSQLを使用する例を示しています。
<pre>
$ ruby script/enju_setup pgsql
</pre>

データベースの設定ファイルを編集します。

<pre>
$ vi config/database.yml
</pre>

Gemfileを編集します。

<pre>
$ vi Gemfile
</pre>

86行目を編集します。

<pre>
gem 'acts_as_list', '0.1.7'
gem 'bigdecimal' # この行を追加
</pre>

118行目を編集します。

<pre>
  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  gem 'therubyracer', :platform => :ruby # 行頭の"#"を削除
</pre>

<pre>
$ sudo gem1.9 install bundler
$ bundle update
$ rake secret
$ vi config/initializers/secret_token.rb
</pre>

<pre>
$ rake db:create:all
$ rake db:migrate RAILS_ENV=production
$ rake assets:precompile
$ rake sunspot:solr:start RAILS_ENV=production
$ rake db:seed RAILS_ENV=production
$ rails s -e production
</pre>