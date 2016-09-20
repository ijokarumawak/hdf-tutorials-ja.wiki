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

Windows 7で`sandbox.hortonworks.com`をホストリストに追加するには、git bashを開き、以下のコマンドを入力します、`{Host-Name}`は適切にsandboxのホストで置換してください:

```
echo '{Host-Name} sandbox.hortonworks.com' | tee -a /c/Windows/System32/Drivers/etc/hosts
```

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/realtime-event-processing-with-hdf/lab0-nifi/changing-hosts-file.png)

## 概要

- Step 1: NiFiのインストール前にNiFi実行環境を確認する
  - 1.1 Sandbox上にHDF 2.0のインストールを計画する
  - 1.2 ローカルマシン上にHDF 2.0のインストールを計画する
- Step 2: NiFiをダウンロードし、Sandbox上にインストールする (Option 1)
- Step 3: NiFiをダウンロードし、ローカルマシン上にインストールする (Option 2)
- Step 4: Sandbox上でNiFiを起動する
  - 4.1 VirtualBox GUIからポートをフォワードする
  - 4.2 Azure GUIからポートをフォワードする
- Step 4: ローカルマシン上でNiFiを起動する
- まとめ



### Step 1: NiFiのインストール前にNiFi実行環境を確認する
### 1.1 Sandbox上にHDF 2.0のインストールを計画する
### 1.2 ローカルマシン上にHDF 2.0のインストールを計画する
### Step 2: NiFiをダウンロードし、Sandbox上にインストールする (Option 1)
### Step 3: NiFiをダウンロードし、ローカルマシン上にインストールする (Option 2)
### Step 4: Sandbox上でNiFiを起動する
### 4.1 VirtualBox GUIからポートをフォワードする
### 4.2 Azure GUIからポートをフォワードする
### Step 4: ローカルマシン上でNiFiを起動する
### まとめ

