## 開発版のGemfile

開発版に更新する場合は Gemfile を以下のファイルと差し替えてください。

https://gist.github.com/nabeta/6319160.txt

## 開発用の初期データ

https://github.com/next-l/enju_leaf/issues/109#issuecomment-142536669

## 開発用にすっぴんのOSをVirtualMachineで設定する（MacOS）

2018-12-02時点での、MacOSでのやり方を覚書として書いておきます。Windowsでやる場合は、Mac特定の記述を適宜読み替えてください。

### Macにvagrant のダウンロードとインストール

1. https://www.vagrantup.com/ に行く
2. 「Download xxx」 (https://www.vagrantup.com/downloads.html) をクリック
1. Mac OS版の64bitのリンクをクリックしてダウンロード
1. ダウンロードした Vagrant.dmg をクリック
1. できたファイル vagrant.pkg をダブルクリック
1. 「続ける」、　パスワード入力、などとしてインストール。　「閉じる」。

　ここまでは　Mac に一度だけするものです。一回すれば二度と必要ありません。

### vagrant の作業ファイルを入れるフォルダを作る

例：
```sh
$ mkdir vagrantwork1108-1
```
### OSのたねをダウンロードする

1. https://app.vagrantup.com/boxes/search を開く
1. bento で検索し、
1. bento/ubuntu-16.04 https://app.vagrantup.com/bento/boxes/ubuntu-16.04 をたどる
1. 「new」タブをクリック
1. そこに表示されているコマンド（例：vagrant init bento/ubuntu-16.04）をコピペ
1. 先ほど作ったディレクトリに移動 (例：$ cd vagrantwork1108-1)
1. 先ほどコピーした、コマンドを実行(例：$ vagrant init bento/ubuntu-16.04)

   ここまでで、雛形ファイルができる 

### 雛形ファイルの修正

```sg
$ vi Vagrantfile     
```

（ポートフォワーディングの設定）

_**冒頭の#を消す**_、_**host: の値を8083に修正**_　（http は　8083でアクセスできるように）

```txt
config.vm.network "forwarded_port", guest: 80, host: 8083 
```
**_**以下の行を追加する**_**（sshはポート2223でアクセスできるように、Enjuは3000でアクセスできるように)

```txt
config.vm.network "forwarded_port", guest: 22, host: 2223
config.vm.network "forwarded_port", guest: 3000, host: 3000
```

（メモリの設定）

_**冒頭の#を消す**_
```
  config.vm.provider "virtualbox" do |vb|
```

何もしない
```
  #   # Display the VirtualBox GUI when booting the machine
  #   vb.gui = true
  #
  #   # Customize the amount of memory on the VM:
```

_**冒頭の#を消す、1024 を2048に変える**_
```
    vb.memory = "2048"   
```

_**冒頭の#を消す**_
```
  end
```

### VMの起動

```sh
$ vagrant up
```

初めてやる時は、OSのboxのダウンロードからやるので時間がかかる

### 仮想マシンにログイン

```sh
$ vagrant ssh
```

動いているかどうかは、virtualboxのアプリを立ち上げると実行中となっているのでわかる


### 参考：別のバーチャルマシンを作成したい時は

```sh
$ mkdir vagrant1108-2
$ cp vagrant1108-1/Vagrantfile vagrant1108-2/.
```

として、Vagrantfile  をコピーした別ファイルを作ると良い
