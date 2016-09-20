# チュートリアル 0: NiFi実行環境の設定

## はじめに

このチュートリアルでは、Hortonworks SandboxもしくはローカルマシンへのNiFiインストール方法、そしてNiFi起動方法など、NiFi実行環境について学習します。

## 事前準備

- [Apache NiFiの定石を学ぶ](Learning-the-Ropes-of-Apache-NiFi)を完了していること
- [Hortonworks Sandbox](http://hortonworks.com/products/sandbox/)をダウンロードしインストール(Option 1のStep 2で必要)。
- Windowsユーザは、チュートリアル中のLinuxターミナルコマンド実行用に[Git Bash](https://openhatch.org/missions/windows-setup/install-git-bash)が必要。
- MacまたはLinuxの場合、`sandbox.hortonworks.com`を`/private/etc/hosts`ファイルに追記する
- Windows 7の場合、`sandbox.hortonworks.com`を`/c/Windows/System32/Drivers/etc/hosts`ファイルに追記する

チュートリアルの手順に出てくる以降のターミナルコマンドはVirtualBox SandboxとMacマシンで実行します。Windowsユーザの方は、以下のターミナルコマンドを実行するためには[Git Bash](https://openhatch.org/missions/windows-setup/install-git-bash)が必要です。

MacまたはLinuxで、`sandbox.hortonworks.com`をホストのリストに追加するには、ターミナルを開き、以下のコマンドを入力します、`{Host-Name}`は適切にsandboxのホストで置換してください:

```
echo '{Host-Name} sandbox.hortonworks.com' | sudo tee -a /private/etc/hosts
```


