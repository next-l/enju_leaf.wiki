[Heroku](http://www.heroku.com/)のアカウントを取得し、[Heroku Tookbelt](https://toolbelt.heroku.com/)をインストールします。後でMemcacheアドオンを利用するため、Herokuのアカウントにクレジットカードの情報を登録しておいてください。

次に、Solrを動作させる検索サーバを用意します。Herokuの[Websolrアドオン](https://addons.heroku.com/catalog/websolr)を使用する方法もありますが、最小のプランでも月20ドルかかるため、今回は自分で検索サーバを用意します。HerokuはAmazon EC2のUS Eastリージョンで動作しているため、同じくAmazon EC2のUS Eastリージョンにサーバを作成するのがおすすめです。Microインスタンスであれば月10ドル程度（Reserved Instanceを使用）で運用できます。

ここでは、作成したサーバのホスト名を ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com 、作成したsshキーをec2key.pemとします。

<pre>
$ ssh ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com -l ec2-user -i ~/.ssh/ec2key.pem
</pre>

<pre>
# ここからAmazon EC2のサーバでの作業

$ sudo yum update
$ sudo yum install tomcat7 git
$ wget http://ftp.riken.jp/net/apache/lucene/solr/3.6.1/apache-solr-3.6.1.tgz
$ tar zxvf apache-solr-3.6.1.tgz
$ git clone git://github.com/nabeta/enju_leaf.git
$ sudo cp apache-solr-3.6.1/example/webapps/solr.war /var/lib/tomcat7/webapps/
$ sudo cp -a enju_leaf/solr/ /var/lib/tomcat7/
$ sudo chown -R tomcat /var/lib/tomcat7/solr/
</pre>

<pre>
$ sudo vi /etc/tomcat7/Catalina/localhost/solr.xml
</pre>

<pre>
# /etc/tomcat7/Catalina/localhost/solr.xml
<?xml version="1.0" encoding="utf-8"?>
<Context docBase="/var/lib/tomcat7/webapps/solr.war" debug="0" crossContext="true">
  <Environment name="solr/home" type="java.lang.String" value="/var/lib/tomcat7/solr" override="true"/>
</Context>
</pre>

<pre>
$ sudo /etc/init.d/tomcat7 start
$ sudo chkconfig tomcat7 on
$ exit

# ここまでAmazon EC2のサーバでの作業
</pre>

この状態で、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:8080 にWebブラウザでアクセスできるかどうか確認してください。

ローカルでの作業に戻ります。enju_leafのソースコードを取得します。

<pre>
$ git clone git://github.com/nabeta/enju_leaf.git
$ cd enju_leaf
</pre>

Herokuではcharlock_holmes（文字コード判別・変換に使用するライブラリ）が使用できないので無効にします。Gemfileの40行目を編集します。

<pre>
  #gem 'charlock_holmes' # 行頭に"#"を追加する
</pre>

初期設定ファイルを作成し、依存ライブラリをインストールします。HerokuではPostgreSQLを使用します。

<pre>
$ gem install bundler
</pre>

初期設定ファイルをコピーし、CSSとJavaScriptのキャッシュを作成します。

<pre>
$ cp config/application.rb.sample config/application.rb
$ cp config/database.yml-pgsql.sample config/database.yml
$ bundle
$ rake enju:copy_config_files
$ rake enju:generate_secret_token
$ rake assets:precompile
</pre>

Heroku上にアプリケーションを作成します。ここではenju-sampleという名前で作成します。

<pre>
$ heroku login
$ heroku create enju-sample
Creating enju-sample... done, stack is cedar
http://enju-sample.herokuapp.com/ | git@heroku.com:enju-sample.git
Git remote heroku added
</pre>

HerokuのMemcacheアドオンを追加します。

<pre>
$ heroku addons:add memcache:5mb
</pre>

Solrの接続先を、最初に作成したAmazon EC2上のサーバに変更します。config/sunspot.yml を編集します。

<pre>
production:
  solr:
    hostname: ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com # localhostから変更
    port: 8080 # 8983から変更
    log_level: WARNING
</pre>

リポジトリにファイルを追加し、コミットします。

<pre>
$ git add .
$ git commit -a
</pre>

Herokuにデプロイします。

<pre>
$ git push heroku master
</pre>

データベースを作成し、初期データを登録します。

<pre>
$ heroku run rake db:migrate
$ heroku run rake db:seed
$ heroku restart
</pre>

http://enju-sample.herokuapp.com をWebブラウザで開きます。