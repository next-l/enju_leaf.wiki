お急ぎの方は、[[Virtualmachine]] をごらんください。
Unix系OSでの一般的なインストールの手順は、 [[Install]] をご覧ください。

## How to install Next-L Enju on Windows

### 必要なもの (Prerequisites)

* [RailsInstaller](http://railsinstaller.org/)
* [Java SE 7](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
  * RailsInstallerを使用する場合、必ず32bit版のJREをインストールしてください。
* [ImageMagick](http://www.imagemagick.org/script/binary-releases.php#windows) (ImageMagick-6.8.8-1-Q16-x86-dll.exe)
* [memcached](http://s3.amazonaws.com/downloads.northscale.com/memcached-1.4.5-x86.zip) (development環境では不要）
* [Redis](https://github.com/MSOpenTech/redis/raw/2.6/bin/release/redisbin.zip)
* [forego](https://godist.herokuapp.com/projects/ddollar/forego/releases/current/windows-386/forego.exe)

いずれもインストール時の選択肢はデフォルト（「次へ」を選択する）でかまいません。
操作はすべて、RailsInstallerの"Command Prompt with Ruby and Rails"から開くウインドウで行います。

以下はproduction環境でのインストールです。development環境でのインストールの場合、一部のコマンドのオプションが異なりますので注意してください。

1. memcachedを起動します。ダウンロードしたzipファイルを展開し、memcached.exeファイルを開きます。コマンドプロンプトのウインドウが開きますが、このウインドウは閉じないでください。閉じてしまった場合、再度memcached.exeを実行してください。
2. redisを起動します。ダウンロードしたzipファイルを展開し、redis-server.exeファイルを開きます。コマンドプロンプトのウインドウが開きますが、このウインドウは閉じないでください。閉じてしまった場合、再度redis-server.exeを実行してください。
3. Webブラウザで http://gist.github.com/5357321.txt にアクセスし、ファイルを C:\Sites に保存します。
4. アプリケーションを作成し、インストールスクリプトを実行します。
```sh
> gem install rails -v=3.2.19
> rails new your_enju -m 5357321.txt -d sqlite3
> cd your_enju
> rails g enju_leaf:setup

# development環境の場合は、次の行は入力しないこと
> set ENJU_ENV=production

# 以下の行はdevelopment/productionとも共通
> rails g enju_leaf:quick_install
```
以下の出力があれば成功です。
```
2013-04-12 03:38:10.457:INFO::Started SocketConnector@0.0.0.0:8983
```
このウインドウでは、検索サーバが起動しています。インストール作業中は閉じないでください。
5. 次に、"Command Prompt with Ruby and Rails"でコマンドプロンプトをもう一つ開き、インデックスの作成を行います。実行前に、検索サーバが起動しているのを必ず確認してください。
```
# development環境の場合、"RAILS_ENV=production"は不要
> cd your_enju
> rake enju_leaf:create_initial_index RAILS_ENV=production
```
以下の出力があれば登録に成功しています。
```
indexing completed.
```
6. 検索サーバが起動しているウインドウに戻り、Ctrl + Cを押します。「バッチジョブを終了しますか (Y/N)?」と聞かれるので、"y"と入力してEnterキーを押すと、検索サーバが停止します。
7. memcachedとredisのウインドウに戻り、それぞれCtrl + Cを押して終了させます。これでインストール作業は完了です。

## アプリケーションの起動と終了

1. memcachedとredis-serverを上述の方法で起動します。
2. "Command Prompt with Ruby and Rails"でコマンドプロンプトを開き、以下のコマンドで検索サーバを起動します。
```
# development環境の場合、"set RAILS_ENV=production"は不要
> set RAILS_ENV=production
> cd your_enju
> rake sunspot:solr:run
```
検索サーバが起動しているウインドウは閉じないでください。
3. 次に"Command Prompt with Ruby and Rails"でコマンドプロンプトをもう一つ開き、以下のコマンドで非同期処理用サーバを起動します。
```
# development環境の場合、"set RAILS_ENV=production"は不要
> set RAILS_ENV=production
> cd your_enju
> rake environment resque:work QUEUE=*
```
4. "Command Prompt with Ruby and Rails"でコマンドプロンプトをさらにもう一つ開き、以下のコマンドでWebサーバを起動します。
```
# development環境の場合、"-e production"は不要
> cd your_enju
> rails s -e production
```
5. Webブラウザで [http://localhost:3000](http://localhost:3000) を開きます。初期アカウントは "admin", パスワードは "adminpassword" です。
6. 検索サーバ・非同期処理用サーバ・Webサーバは、それぞれのコマンドプロンプトの画面からCtrl + Cで停止します。

### もっと簡単な起動方法 ###

1. memcachedとredis-serverを上述の方法で起動します。
2. ダウンロードしたforego.exeを、enju_leafをインストールしているディレクトリ（ここまでの例ではyour_enjuディレクトリ）に保存します。
3. 以下の内容のテキストファイルを作成し、"Procfile"という名前でenju_leafをインストールしているディレクトリに保存します。拡張子はつけないでください。
```
solr: bundle exec rake sunspot:solr:run
resque: bundle exec rake environment resque:work QUEUE=*
web: bundle exec rails s
```
4. "Command Prompt with Ruby and Rails"でコマンドプロンプトを開きます。enju_leafをインストールしているディレクトリに移動して、foregoを実行します。
```
# development環境で起動する場合、"production"を"development"に変更すること
> set RAILS_ENV=production
> cd your_enju
> forego start
```
これで、検索サーバ・非同期処理用サーバ・Webサーバをまとめて起動することができます。また、コマンドプロンプトの画面からCtrl + Cで、これらのサーバをまとめて停止することができます。