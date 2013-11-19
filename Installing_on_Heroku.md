[Heroku](http://www.heroku.com/)のアカウントを取得し、[Heroku Tookbelt](https://toolbelt.heroku.com/)をインストールします。また、Herokuのアカウントにクレジットカードの情報を登録しておいてください。後で使用するMemcacheアドオンの追加に必要です（以下の手順の場合、アドオンの利用料金は無料です）。

次に、Solrを動作させる検索サーバを用意します。Herokuの[Websolrアドオン](https://addons.heroku.com/catalog/websolr)を使用する方法もありますが、最小のプランでも月20ドルかかるため、今回は自分で検索サーバを用意します。HerokuはAmazon EC2のUS Eastリージョンで動作しているため、同じくAmazon EC2のUS Eastリージョンにサーバを作成するのがおすすめです。Microインスタンスであれば月10ドル程度（Reserved Instanceを使用）で運用できます。

新しいアプリケーションを作成します。HerokuではPostgreSQLを使用します。

```bash
$ gem install bundler rails -v 3.2.15
$ rails _3.2.15_ new enju_heroku -m https://gist.github.com/5357321.txt -d postgresql --skip-bundle
```

Gemfileを編集します。

```bash
$ cd enju_heroku
$ vi Gemfile
```

```ruby
# gem 'charlock_holmes', :platforms => :mri # 行頭に"#"を追加
gem 'charlock_holmes_bundle_icu' # for Heroku # 行頭の"#"を削除
gem 'memcachier' # この行を追加
gem 'rails_12factor' # この行を追加

#OS X Mavericksの場合は
gem 'charlock_holmes', github: "tooky/charlock_holmes", branch: "bundle-icu"
```

依存ライブラリをインストールします。

```bash
$ bundle update
```

インストールスクリプトを実行します。

```bash
$ rails g enju_leaf:setup
$ ENJU_ENV=production rails g enju_leaf:quick_install
```

Heroku上にアプリケーションを作成します。ここではenju-sampleという名前で作成します。

```bash
$ heroku login
$ heroku create enju-sample
Creating enju-sample... done, stack is cedar
http://enju-sample.herokuapp.com/ | git@heroku.com:enju-sample.git
$ git remote add heroku git@heroku.com:enju-sample.git
#fatal: Not a git repository (or any of the parent directories): .git のエラーの場合
# $ git init の後に行う
```

HerokuのPostgresqlとMemcachierアドオンを追加します。

```bash
$ heroku addons:add memcachier:dev heroku-postgresql
#利用者20名、資料1,000件程度でもFreeプランでは足りないため1つ上のオプションをお勧めします。 
# $ heroku addons:add heroku-postgresql:hobby-basic
```

次に、Amazon EC2上のサーバにログインします。ここでは、作成したサーバのホスト名を ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com 、作成したsshキーをec2key.pemとします。
ec2key.pemは.sshディレクトリに置きます。

```bash
#$ scp -r solr ec2-user@ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:~/ -i ~/.ssh/ec2key.pem
#不要？
$ ssh ec2-user@ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com -i ~/.ssh/ec2key.pem
```

必要なソフトウェアを用意します。

```bash
# ここからAmazon EC2のサーバでの作業
$ sudo yum install tomcat7
$ wget http://ftp.riken.jp/net/apache/lucene/solr/4.5.0/solr-4.5.0.tgz
$ tar zxvf solr-4.5.0.tgz
$ sudo cp solr-4.5.0/example/webapps/solr.war /var/lib/tomcat7/webapps/
```

Solrの設定ファイルを作成します。

```bash
$ sudo cp -a ~/solr /var/lib/tomcat7/
$ sudo chown -R tomcat /var/lib/tomcat7/solr/
$ sudo vi /etc/tomcat7/Catalina/localhost/solr.xml
```

solr.xmlは以下の内容で作成します。

```xml
<?xml version="1.0" encoding="utf-8"?>
<Context docBase="/var/lib/tomcat7/webapps/solr.war" debug="0" crossContext="true">
  <Environment name="solr/home" type="java.lang.String" value="/var/lib/tomcat7/solr" override="true"/>
</Context>
```

SolrをTomcat経由で起動します。

```bash
$ sudo /etc/init.d/tomcat7 start
$ sudo chkconfig tomcat7 on
$ exit
# ここまでAmazon EC2のサーバでの作業
```

この状態で、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:8080 にWebブラウザでアクセスできるかどうか確認してください。

ローカルでの作業に戻ります。

Solrの接続先を、最初に作成したAmazon EC2上のサーバに変更します。config/sunspot.yml を編集します。

```yaml
production:
  solr:
    hostname: ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com # localhostから変更
    port: 8080 # 8983から変更
    log_level: WARNING
```

リポジトリにファイルを追加し、コミットします。

```bash
$ git add .
$ git commit -a
```

Herokuにデプロイします。

```bash
$ git push heroku master
```

データベースを作成し、初期データを登録します。

```bash
$ heroku run rake db:migrate
$ heroku run rake enju_leaf:setup
$ heroku run rake db:seed
$ heroku run rake enju_leaf:create_initial_index
$ heroku restart
```

http://enju-sample.herokuapp.com をWebブラウザで開きます。