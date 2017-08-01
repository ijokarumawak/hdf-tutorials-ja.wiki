# NiFi, SAM, Schema Registry, Supersetでリアルタイムイベントプロセッシング: 2時間コース

このチュートリアルは[NiFi, SAM, Schema Registry, Supersetでリアルタイムプロセッシング](realtime-event-processing.0)を2時間で皆さんに体験していただく内容になっています。

環境はこちらで用意したVMを利用します。HDP、HDFがすでにインストールされ、チュートリアルに必要なNiFiやSAMの設定もある程度済んだ状態になっています。まずは講師から共有されたVMへの接続確認を行いましょう。

## 接続確認

## はじめに

## NiFiのFlowFileを理解する

## データローダを起動する

```sh
# centosユーザでSSHログインし、rootユーザになります。
$ ssh -i hwx-handson.pem centos@host
$ sudo su - 

# データローダを起動します。
$ cd Data-Loader
$ ./data-loader.sh

# バックグラウンドで実行されログはnohup.outに出力されます。
$ tail -f nohup.out
```
