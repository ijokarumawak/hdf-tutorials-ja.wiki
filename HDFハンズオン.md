本チュートリアルでは[Hortonworks DataFlow(HDF)](https://hortonworks.com/products/data-center/hdf/)で利用可能なOSSプロダクトを少しずつ触りながら、HDFを利用するとどんなシステムが構築できるのかを学習していきます。

## HDFとは

- Ambariをさわってみよう
- HDFスタックの構成
- HDFクラスタの管理概要  

### Ambariをさわってみよう

早速手を動かしながらチュートリアルを進めていきましょう。まずはAmbariにログインします。

本ハンズオンではシングルノードのHDFクラスタを使用します。1台のサーバ上でAmbari Server, Ambari Agent、およびAmbariからインストールしたHDFスタック (NiFi, Storm, Kafka)を起動しています。

Ambari管理画面にログインするには、お使いのPCのWebブラウザから、`http://<host>:8080/`へアクセスします。host部にはハンズオン講師から渡されたIPアドレスを利用してください。User/Passwordはどちらも`admin`です:

![](https://raw.githubusercontent.com/ijokarumawak/hdf-tutorials-ja/master/images/ambari/login.png)

### HDFスタックの構成

- TODO: MPackの説明

![](https://raw.githubusercontent.com/ijokarumawak/hdf-tutorials-ja/master/images/ambari/stack-and-versions.png)

### HDFクラスタの管理概要

- TODO: ホストの追加説明
- TODO: サービスのインストール方法説明

![](https://raw.githubusercontent.com/ijokarumawak/hdf-tutorials-ja/master/images/ambari/hosts.png)

## HDFを活用したシステムを作ってみよう

### サンプルシステムの概要

NiFiはデータフローオーケストレーションツールとして、各種プロトコル、フォーマットでデータを収集するデータフローの構築、運用に便利です。Stormはリアルタイムストリーミング分析を得意としています。本ハンズオンでは、次のようなデータアプリケーションを作成します:

- NiFiを利用してHTTPプロトコルでデータを受信し、Kafkaトピックへとメッセージを登録
- StormでKafkaのメッセージを受信し、リアルタイム分析を行い、結果を別のKafkaトピックへと登録
- NiFiで結果のKafkaトピックからデータを受信し、ファイルシステムへ保存

TODO: screenshot.

### データの取込
- NiFiでHTTP POSTを受信
- NiFiでJSONから情報を抽出
- Kafkaトピックの作成
- NiFiからKafkaへメッセージ転送

### データの公開
- NiFiでKafkaトピックからメッセージを受信
- NiFiでファイルシステムへ保存

### リアルタイムストリーム分析
- StormでKafkaからメッセージ受信
- StormのリアルタイムWindow分析
- Stormの分析結果をKafkaへと送信

## おまけ
- ZeppelinからSparkを利用しJSONファイルをSQLで分析 注: ZeppelinはHDFのコンポーネントではありません。