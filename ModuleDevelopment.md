## モジュール開発

個別のモジュールのテストを行うには、以下のコマンドを実行してください。以下の例では``enju_library``モジュールのテストを実行しています。

```sh
$ git clone git@github.com:next-l/enju_library.git
$ cd enju_library
$ RAILS_ENV=test rake app:sunspot:solr:start
$ rake
```