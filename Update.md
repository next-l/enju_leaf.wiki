# アップデート (Update)

<pre>
$ cd enju_leaf
$ git pull origin 1.0
$ bundle update
$ rake db:migrate RAILS_ENV=production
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

4. CSS・JavaScript・画像ファイルのキャッシュを作成します。

<pre>
$ rake assets:precompile
</pre>

