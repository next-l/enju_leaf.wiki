# リリース手順

1. バージョン番号を上げ、githubにcommitします。
```
$ cd enju_leaf
$ vi lib/enju_leaf/version.rb
```
2. Travis CIでテストがすべて通ることを確認します。
3. 以下のコマンドでgemファイルを作成し、リリースします。
```
$ rake build
$ rake release
```
