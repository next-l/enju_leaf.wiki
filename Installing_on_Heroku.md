[Heroku](http://www.heroku.com/)のアカウントを取得し、[Heroku Tookbelt](https://toolbelt.heroku.com/)をインストールします。また、Herokuのアカウントにクレジットカードの情報を登録しておいてください。Herokuのアドオンの追加に必要です（以下の手順の場合、アドオンの利用料金は無料です）。

次に、Solrを動作させる検索サーバを用意します。Herokuの[Websolrアドオン](https://addons.heroku.com/catalog/websolr)を使用する方法もありますが、最小のプランでも月20ドルかかるため、今回は自分で検索サーバを用意します。HerokuはAmazon EC2のUS Eastリージョンで動作しているため、同じくAmazon EC2のUS Eastリージョンにサーバを作成するのがおすすめです。Microインスタンスであれば月10ドル程度（Reserved Instanceを使用）で運用できます。

まず、[Install](https://github.com/next-l/enju_leaf/wiki/Install)の手順に従って、enju_leafのインストールを完了させます。

次に、Gemfileを編集します。

```bash
$ cd enju_heroku
$ vi Gemfile
```

```ruby
# gem 'pg' がコメントアウトされておらず、有効となっていることを確認
gem 'pg'

# コメントを削除
gem 'unicorn'

# 以下の行を追加
gem "rails_12factor"

# 以下の行をコメントアウト
# gem 'sunspot_solr', '~> 2.2.7'
```

依存ライブラリをインストールします。

```bash
$ bundle update
```

次に、Amazon EC2上のサーバにログインします。今回はAmazon Linux AMI 64bitを使用し、作成したサーバのパブリックIPを 172.30.0.1、作成したsshキーをec2key.pemとします。
Security Groupの設定で、TCPの8983番ポートを通過させるのを忘れないでください。
ec2key.pemは.sshディレクトリに置きます。

```bash
$ chmod 400 ~/.ssh/ec2key.pem
```

Solrの設定ファイルを、EC2上のサーバにコピーします。

```bash
$ scp -i ~/.ssh/ec2key.pem -r enju_heroku/solr/default/ ec2-user@172.30.0.1:~/
$ scp -i ~/.ssh/ec2key.pem -r enju_heroku/solr/configsets/ ec2-user@172.30.0.1:~/
```

EC2上のサーバにログインします。

```bash
$ ssh -i ~/.ssh/ec2key.pem ec2-user@172.30.0.1
```

Solrをインストールします。

```bash
# ここからAmazon EC2のサーバでの作業
$ wget http://archive.apache.org/dist/lucene/solr/5.5.4/solr-5.5.4.tgz
$ tar zxvf solr-5.5.4.tgz
$ cd solr-5.5.4
$ sudo ./bin/install_solr_service.sh ~/solr-5.5.4.tgz
```

Solrの設定ファイルを作成・コピーします。

```bash
$ sudo cp -a ~/default/ /var/solr/data/ # enju_leafで使用するsunspotの設定ファイル
$ sudo cp -a ~/configsets/ /var/solr/data/ # enju_leafで使用するsunspotの設定ファイル
$ sudo chown -R solr /var/solr/data/
```

Solrを再起動します。

```bash
$ sudo /etc/init.d/solr restart
$ exit
# ここまでAmazon EC2のサーバでの作業
```

この状態で、 http://172.30.0.1:8983/solr/ にWebブラウザでアクセスできるかどうか確認してください。

ローカルでの作業に戻ります。以下、先に作成したEnjuアプリケーションのディレクトリ（enju_heroku）で作業してください。

Heroku上にアプリケーションを作成します。一意なアプリケーション名称を選ぶ必要があります。以下では「enju-sample」という名称で示しますので、手元の環境に合わせて読み替えてください。

```bash
$ heroku login
$ heroku create enju-sample
Creating enju-sample... done, stack is cedar14
http://enju-sample.herokuapp.com/ | git@heroku.com:enju-sample.git
```

以下、<code>-a</code>オプションには選択したアプリケーション名称を指定します。
Heroku PostgresqlとHeroku Redisアドオンを追加します。

```bash
$ heroku addons:create heroku-postgresql:hobby-dev -a enju-sample
# 利用者20名、資料1,000件程度でもFreeプランでは足りないため1つ上のオプションをお勧めします。 
# $ heroku addons:create heroku-postgresql:hobby-basic -a enju-sample
$ heroku addons:create heroku-redis:hobby-dev -a enju-sample
```

Herokuでcharlock_holmesを使用するための設定を行います。

```bash
$ heroku buildpacks:add --index 1 https://github.com/heroku/heroku-buildpack-apt
$ heroku buildpacks:add --index 2 heroku/ruby
```

Aptfileを以下の内容で作成します。

```sh
$ vi Aptfile
```

```
libicu52
libicu-dev
```

Solrの接続先を、最初に作成したAmazon EC2上のサーバに変更します。

```sh
$ heroku config:set SOLR_URL=http://172.30.0.1:8983/solr/default -a enju-sample
```

config/unicorn.rb を以下の内容で作成します。

```ruby
# config/unicorn.rb
worker_processes Integer(ENV["WEB_CONCURRENCY"] || 3)
timeout 15
preload_app true

before_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn master intercepting TERM and sending myself QUIT instead'
    Process.kill 'QUIT', Process.pid
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.connection.disconnect!
end

after_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn worker intercepting TERM and doing nothing. Wait for master to send QUIT'
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.establish_connection
end
```

Procfileを以下のように編集します。

```ruby
# 変更前: web: bundle exec rails s
web: bundle exec unicorn -p $PORT -c ./config/unicorn.rb
```

リポジトリにファイルを追加し、コミットします。

```bash
$ git init
$ git remote add heroku git@heroku.com:enju-sample.git
$ git add .
$ git rm -r --cache solr
$ git commit -a -m 'initial commit'
```

Herokuにデプロイします。

```bash
$ git push heroku master
```

データベースを作成し、初期データを登録します。

```bash
$ heroku run rake db:migrate
$ heroku run rake enju_leaf:setup
$ heroku run rake enju_circulation:setup
$ heroku run rake enju_subject:setup
$ heroku run rake db:seed
$ heroku run rake environment enju_leaf:reindex RAILS_ENV=production
```

必要に応じて非同期処理用のプロセスを起動します。課金対象となるのでご注意ください。

```bash
$ heroku ps:scale resque=1
```

https://enju-sample.herokuapp.com をWebブラウザで開きます。


なお、ファイルの添付やエクスポート、インポートなど、ファイル操作が必要な機能についてはAmazon S3との連携設定が必要になります。
設定方法については [[Configuring_S3]]をご覧ください。