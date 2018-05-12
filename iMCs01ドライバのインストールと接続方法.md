# 0. はじめに
[ROSパッケージのcloneとビルド](https://github.com/CIR-KIT/fourth_robot_pkg/wiki/ROS%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%81%AEclone%E3%81%A8%E3%83%93%E3%83%AB%E3%83%89)まで完了していることが前提です．  
必ず確認しておいてください．

# 1. ソースコードの編集
`<fourth_robot_pkg>/blob/master/fourth_robot_driver/include/iMCs01_driver/urbtc.c`の内容を編集する必要があります．  
具体的には，  
[`<fourth_robot_pkg>/fourth_robot_driver/include/iMCs01_driver/urbtc.c` L25](https://github.com/CIR-KIT/fourth_robot_pkg/blob/master/fourth_robot_driver/include/iMCs01_driver/urbtc.c#L25)，  
[`<fourth_robot_pkg>/fourth_robot_driver/include/iMCs01_driver/urbtc.c` L33](https://github.com/CIR-KIT/fourth_robot_pkg/blob/master/fourth_robot_driver/include/iMCs01_driver/urbtc.c#L33)  
の2箇所です．  
`linux-headers-4.10.0-38-generic`の部分を，自身のPCにインストールされているバージョンに書き換えてください．  
調べ方は，`/usr/src`に移動し，`ls`コマンドで確認です．

# 2. ビルド
下記要領でビルドしてください．
```bash
$ cd <fourth_robot_pkg>/fourth_robot_driver/include/iMCs01_driver
$ make
```
うまくビルドできていれば，同階層に`urbtc.ko`というファイルができているはずです．  
失敗している場合，エラーメッセージを確認して修正後やり直してください．  
大抵の場合，1. で書き換えるべきPathが間違っていることが多いです．

# 3. insmod
iMCs01をPCのUSBポートに接続する前に，`insmod`を行う必要があります．  
すでにそれらをやってくれるスクリプトを書いているので，下記手順で実行してください．  
**なお，本手順の前に必ずすべてのパッケージの`catkin build`を完了しておいてください．**
```bash
$ cd <catkin_ws>
$ source devel/setup.bash
$ source src/fourth_robot_driver/script/module.sh
```
実行あと，「`urbtc.ko`とかいうファイルは無いよ！」みたいなエラーが出力されますが，気にしなくてOKです．

# 4. iMCs01の接続
3.までの手順が完了したなら，iMCs01をUSBポートに接続してください．  
その後，`/dev`直下に`urbtc*`として認識されていれば成功です！  
- "*"の部分には整数が入ります．大概，0か1です．  
  つまり，`urbtc0`か`urbtc1`として認識されます．

# 5. `fourth_robot_driver`のパラメータ変更
[`<fourth_robot_pkg>/fourth_robot_driver/config/iMCs01.yaml`](https://github.com/CIR-KIT/fourth_robot_pkg/blob/master/fourth_robot_driver/config/iMCs01.yaml)  
に記載されている`port_name`の値を，4.で接続されたポート名に修正してください．