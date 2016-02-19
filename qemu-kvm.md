#イメージの入手

[[http://www.next-l.jp/?page=VM]]

#イメージの変換

イメージを変換します。
```sh
$ qemu-img convert -f vmdk box-disk1.vmdk -O raw box-disk1.vmdk.img
```
virt-managerを起動します。
```sh
$ virt-manager
```

#仮想マシンの起動
virt-managerのメニューから、新規に仮想ゲストを作成してください。
インストールの方法は、「新規のディスクイメージをインポート」を選択し、イメージには先ほど変換したイメージを使用してください。