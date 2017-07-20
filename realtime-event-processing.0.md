# REAL-TIME EVENT PROCESSING IN NIFI, SAM, SCHEMA REGISTRY AND SUPERSET
https://hortonworks.com/tutorial/real-time-event-processing-in-nifi-sam-schema-registry-and-superset/

> このチュートリアルは、MacおよびLinux OSユーザー向けです。

## 導入
このチュートリアルでは、視覚的なキャンバスでStream Analytics Manager（SAM）のトポロジを構築する方法を学びます。

（この後の部分、一旦保留）

## 事前準備
- [Downloaded HDF 3.0 Sandbox](https://jp.hortonworks.com/downloads/#sandbox)
- [Deployed and Installed HDF 3.0 Sandbox](https://jp.hortonworks.com/tutorial/sandbox-deployment-and-install-guide/)

1. ローカルマシンで、`/private/etc/hosts`に`sandbox-hdf.hortonworks.com`を追加します。

```
127.0.0.1   localhost   sandbox-hdf.hortonworks.com
```

2. SAMのデモの依存関係をローカルマシンにダウンロードします。

```
cd ~/Downloads
wget https://github.com/hortonworks/data-tutorials/raw/master/tutorials/hdf/realtime-event-processing-in-nifi-sam-sr-superset/assets/templates.zip
unzip templates.zip
```

このテンプレートフォルダには、NiFiフロー、SAMトポロジ、SAM custom UDF、Schema Registryのスキーマが含まれています。

### SAMのデモを実行するために、HDFのセットアップをする
1. Amberiに`http://sandbox-hdf.hortonworks.com:9080`でアクセスし、`admin / admin`でログインします。
2. 左にあるサイドバーから“Streaming Analytics Manager (SAM)”を選択し、Summaryタブが表示されたら“Service Actions”をクリックし、“Start”ボタンをクリックして“maintenance mode”をオフにします。
3. ホストマシンでターミナルを開き、SSHでHDF sandboxに入ります。“bootstrap-storage.sh drop-create”のコマンドは、SAMのメタデータを格納するためにmysqlのテーブルをリセットします。“bootstrap.sh pulls”コマンドは、SAM（streamline）のデフォルトコンポーネント、Notifier、UDF、roleを作成します。以下のコマンドを実行します。

```
ssh root@localhost -p 12222
cd /usr/hdf/current/streamline
./bootstrap/bootstrap-storage.sh drop-create
./bootstrap/bootstrap.sh
```

4. Ambariダッシュボードの左サイドバーにあるSAM Serviceに移動します。その後、“Config” -> “Streamline Config”をクリックしてください。フィルタボックスで“registry.url”を検索し、“registry.url”フィールドに`http://sandbox-hdf.hortonworks.com:17788/api/v1`を入力します。

![image](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2017/06/sam_registry_url-4.png)

設定を保存し、“updated registry.url”と呼びます。SAMサービスを再起動します。

5. Druid Serviceに移動し、“Config”、“Advanced”をクリックしてディレクトリを更新し、検索ボックスに**druid.indexer.logs.directory**と入力します。`/home/druid/logs`で設定を更新します。

![image](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2017/06/druid_indexer_logs_directory-4.png)

6. **druid.storage.storageDirectory**を検索し、`/home/druid/data`で設定を更新します。

![image](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2017/06/druid_storage_storageDirectory-4.png)

両方の設定が更新されたら、設定を保存し、“updated directories, so druid can write to them”を呼びます。

7. 左サイドバーからHDFSを選択し、先ほどのSAMと同じようにサービスを起動します。
8. HDFSを起動したのと同じ方法で、Storm、Ambari Metrics、Kafka、Druid、Registry、Streaming Analytics Manager（SAM）を起動します。

## 概要
- [コンセプト](https://github.com/ijokarumawak/hdf-tutorials-ja/wiki/realtime-event-processing.0#%E3%82%B3%E3%83%B3%E3%82%BB%E3%83%97%E3%83%88)
- [Step 1: Druid ServiceにMAPBox APIキーを追加する](https://github.com/ijokarumawak/hdf-tutorials-ja/wiki/realtime-event-processing.0#step-1-druid-service%E3%81%ABmapbox-api%E3%82%AD%E3%83%BC%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)
- [Step 2: Kafkaトラックトピックが作成されていることを確認する](https://github.com/ijokarumawak/hdf-tutorials-ja/wiki/realtime-event-processing.0#step-2-kafka%E3%83%88%E3%83%A9%E3%83%83%E3%82%AF%E3%83%88%E3%83%94%E3%83%83%E3%82%AF%E3%81%8C%E4%BD%9C%E6%88%90%E3%81%95%E3%82%8C%E3%81%A6%E3%81%84%E3%82%8B%E3%81%93%E3%81%A8%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B)
- [Step 3: Schema Registryにトラックスキーマを作成する](https://github.com/ijokarumawak/hdf-tutorials-ja/wiki/realtime-event-processing.0#step-3-schema-registry%E3%81%AB%E3%83%88%E3%83%A9%E3%83%83%E3%82%AF%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%9E%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
- [Step 4: GeoEnrich Kafka DataにNiFiフローを導入する](https://github.com/ijokarumawak/hdf-tutorials-ja/wiki/realtime-event-processing.0#step-4-geoenrich-kafka-data%E3%81%ABnifi%E3%83%95%E3%83%AD%E3%83%BC%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B)
- [Step 5: Druid SuperSetのデータを前処理するためのSAMトポロジをデプロイする](https://github.com/ijokarumawak/hdf-tutorials-ja/wiki/realtime-event-processing.0#step-5-druid-superset%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%89%8D%E5%87%A6%E7%90%86%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AEsam%E3%83%88%E3%83%9D%E3%83%AD%E3%82%B8%E3%82%92%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E3%81%99%E3%82%8B)
- [Step 6: アプリケーションでData-Loaderを実行する](https://github.com/ijokarumawak/hdf-tutorials-ja/wiki/realtime-event-processing.0#step-6-%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7data-loader%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B)
- Step 7
- まとめ
- 参考文献
- 付録: リアルタイムイベント処理のデモについてのトラブルシューティング

## コンセプト
### SUPERSET
SuperSetは、視覚的、直観的、対話的なデータ探索プラットフォームです。このプラットフォームは、可視化されたデータセットにて、友人やビジネスクライアントとダッシュボードを迅速に作成して共有する方法を提供します。様々な可視化オプションはデータを分析するために使用し、それを解釈します。Semantic Layerは、データストアをUIに表示する方法を制御するためにユーザを許可します。

（この後の部分、一旦保留）

### DRUID

### STREAM ANALYTICS MANAGER (SAM)



## Step 1: Druid ServiceにMAPBox APIキーを追加する
## Step 2: Kafkaトラックトピックが作成されていることを確認する
## Step 3: Schema Registryにトラックスキーマを作成する
## Step 4: GeoEnrich Kafka DataにNiFiフローを導入する
## Step 5: Druid SuperSetのデータを前処理するためのSAMトポロジをデプロイする
## Step 6: アプリケーションでData-Loaderを実行する
