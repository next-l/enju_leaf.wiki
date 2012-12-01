# Amazon EC2へのインストール

動作にはSmallインスタンス以上を強く推奨します。

以下の操作はAmazon Linux AMIを使用した場合のものです。

<pre>
$ sudo yum install ruby19-devel
$ sudo yum install java-1.6.0-openjdk ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
$ sudo yum install postgresql9-devel postgresql9-server
$ sudo service postgresql initdb
$ sudo /etc/init.d/postgresql start
$ sudo /etc/init.d/memcached start
$ sudo chkconfig postgresql on
$ sudo chkconfig memcached on
$ sudo su postgres -l -c 'createuser -d ec2-user'
$ sudo ln -s /usr/bin/ruby1.9 /usr/local/bin/ruby
$ source ~/.bash_profile
$ git clone git://github.com/nabeta/enju_leaf.git
$ cd enju_leaf
$ ruby script/enju_setup pgsql
</pre>

<pre>
$ vi config/database.yml
</pre>

<pre>
$ vi Gemfile
</pre>

<pre>
  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  gem 'therubyracer', :platform => :ruby # 行頭の"#"を削除
</pre>

<pre>
# 以下の行を追加
gem 'bigdecimal'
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
