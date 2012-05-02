# アップデート (Update)

<pre>
$ cd enju_leaf
$ git pull origin 1.0
$ bundle update
$ rake db:migrate RAILS_ENV=production
$ rake assets:precompile
</pre>

の後、Webサーバを再起動してください。 Restart the web server.

## 1.0.5.rc1以前からのアップデート

1.0.5.rc1以前からのアップデートには、上記の手順に加えて、以下の手順を実行してください。

1. [node.js](http://nodejs.org/)をインストールします。

2. publicディレクトリのバックアップを必要に応じて取ります。
<pre>
$ cp -a public public_orig
</pre>

3. config/application.rb の config.assets.enabled を false から true に変更します。
<pre>
config.assets.enabled = true
</pre>

4. config/environments/production.rb を更新します。メールの送信設定などに変更を加えている場合、コピー後の production.rb に改めて追加します。
<pre>
$ cp config/environments/production.rb config/environments/production.rb.orig
$ cp config/environments/production.rb.sample config/environments/production.rb
</pre>

5. 配信用のCSS・JavaScript・画像ファイルを作成します。
<pre>
$ rake assets:precompile
</pre>

6. アップデート用のスクリプトを実行します。
<pre>
$ rake enju:update:to_1_0_5 RAILS_ENV=production
</pre>

7. 定時に実行される処理(cronタスク)を再設定します。
<pre>
$ cp config/schedule.rb.sample config/schedule.rb
$ vi config/schedule.rb
</pre>
<pre>
# line 22. change the path
# eg. set :path, '/home/nabeta/enju_leaf'
set :path, '/path/to/enju_leaf'
</pre>
<pre>
$ whenever --update-crontab
</pre>