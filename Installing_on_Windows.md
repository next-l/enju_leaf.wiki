Unix系OSでの一般的なインストールの手順は、 [[Install]] をご覧ください。

## How to install Next-L Enju on Windows

### 必要なもの (Prerequisites)

* [RailsInstaller](http://railsinstaller.org/)
* [Java SE 7](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [node.js](http://nodejs.org/)
* [ImageMagick](http://www.imagemagick.org/script/binary-releases.php#windows) (ImageMagick-6.8.4-8-Q16-x86-dll.exe)
* [Couchbase Server](http://www.couchbase.com/download) (Community Edition) (development環境では不要）

いずれもインストール時の選択肢はデフォルト（「次へ」を選択する）でかまいません。
操作はすべて、RailsInstallerの"Command Prompt with Ruby and Rails"から開くウインドウで行います。

以下はproduction環境でのインストールです。development環境でのインストールの場合、一部のコマンドのオプションが異なりますので注意してください。

以下の内容のテキストファイルを作ります。ファイル名は template.txt とし、 C:\Sites に保存します。

```ruby
gem 'enju_leaf', :git => 'https://github.com/nabeta/enju_leaf.git', :branch => 'gem'
gem 'enju_flower', '~> 0.1.0.pre3'
gem 'enju_ndl', '~> 0.1.0.pre14'
gem 'enju_circulation', '~> 0.1.0.pre20'
gem 'enju_subject', '~> 0.1.0.pre11'
gem 'sunspot_solr'
gem 'charlock_holmes', :platforms => :mri

gem 'exception_notification'
gem 'whenever', :require => false
# gem 'resque-scheduler', :require => 'resque_scheduler'
```

アプリケーションを作成し、インストールスクリプトを実行します。

```
> rails new your_enju -m C:\Sites\template.txt -d sqlite3
> cd your_enju
> rails g enju_leaf:setup

# development環境の場合は、次の行は入力しないこと
> set ENJU_ENV=production

# 以下の行はdevelopment/productionとも共通
> rails g enju_leaf:quick_install
```

以下の出力があれば起動に成功しています。

```
2013-04-12 03:38:10.457:INFO::Started SocketConnector@0.0.0.0:8983
```

検索サーバが起動しているウインドウは閉じないでください。

"Command Prompt with Ruby and Rails"でコマンドプロンプトをもう一つ開き、初期設定ファイルの登録を行います。実行前に、検索サーバが起動しているのを必ず確認してください。

```
> cd your_enju
# development環境の場合、"RAILS_ENV=production"は不要
> rake enju_leaf:create_initial_index RAILS_ENV=production
```

以下の出力があれば登録に成功しています。

```
Administrator account created.
```

検索サーバが起動しているウインドウで、Ctrl + Cを押します。「バッチジョブを終了しますか (Y/N)?」と聞かれるので、"y"と入力してEnterキーを押すと、検索サーバが停止します。

これでインストール作業は完了です。

## アプリケーションの起動

Windowsは検索サーバの起動と終了の方法が異なります。以下のコマンドで起動します。

```
# development環境の場合、"RAILS_ENV=production"は不要
> rake sunspot:solr:run RAILS_ENV=production
```

検索サーバが起動しているウインドウは閉じないでください。次に"Command Prompt with Ruby and Rails"でコマンドプロンプトをもう一つ開き、Webサーバを起動します。

```
# development環境の場合、"-e production"は不要
> rails s -e production
```

Webブラウザで [http://localhost:3000](http://localhost:3000) を開きます。初期アカウントは "admin", パスワードは "adminpassword" です。

検索サーバとWebサーバは、それぞれのコマンドプロンプトの画面からCtrl + Cで停止します。
