# チュートリアル 1: シンプルなNiFiデータフロー構築

## はじめに

このチュートリアルでは、車両位置、速度、その他センサーデータをSan Francisco Muni trafficシミュレータから取得するNiFiデータフローを作成し、特定の数車両についての観測データを探し、見つかった観測情報を新規ファイルに保存します。
このチュートリアルはデータをストリームするわけではありませんが、NiFiデータフローアプリケーション開発におけるファイルI/Oの重要性と、それをストリーミングデータのシミュレーションに活かす方法が登場します。

本チュートリアルでは、次の画像のデータフローを作成します:

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/completed-data-flow-lab1.png)

**画像 1**: 完成したデータフローは3つのセクションから成ります: 車両位置XMLシミュレータからのデータを取り込む、フローファイルから車両位置詳細属性を抽出する、それらの詳細属性が空でない場合JSONファイルに変換する。
データフロー各セクション内の、各プロセッサ個別の用途についてより詳細に学習していきます。

[Lab1-NiFi-Learn-Ropes.xml](https://raw.githubusercontent.com/hortonworks/tutorials/hdp/assets/learning-ropes-nifi-lab-series/lab1-template/Lab1-NiFi-Learn-Ropes.xml)テンプレートをダウンロードして利用しても良いですし、スクラッチでデータフローを構築する場合は、**Step 1**に進みましょう。

1. Actionsツールバーにある、テンプレートアイコン![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/nifi_template_icon.png)をクリックします。

2. **Browse**をクリックし、テンプレートファイルを見つけ、**Open**に続き、**Import**をクリックします。

3. NiFi HTMLインタフェースの左上をから、テンプレートアイコン![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/add_nifi_template.png)をグラフ上にドラッグし、**NiFi-DataFlow-Lab1.xml**テンプレートファイルを選択します。

4. **start**ボタン![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/start_button_nifi_iot.png)をクリックし、データフローをアクティベートします。データフロー作成プロセスに慣れ親しむために、以下のハンズオンの手順を読むことを強く推奨します。

## 事前準備

- 「NiFiの慣例を学ぶ」を完了していること
- 「チュートリアル 0: NiFiのダウンロード、インストール、起動」を完了していること

## 概要

- Step 1: NiFiデータフローの作成
- Step 2: XMLシミュレータデータフローセクションの作成
- Step 3: 重要属性抽出データフローセクションの作成
- Step 4: フィルタ&JSON変換データフローセクションの作成
- Step 5: NiFiデータフローの実行
- まとめ
- 付録 A: NiFiデータフローレビュー
- 付録 B: プロセッサグループのラベル作成
- より理解を深めるために

## Step 1: NiFiデータフローの作成

すべてのデータフローを構成する要素はプロセッサです。
これらのツールはデータの取込、ルーティング、抽出、分割、集約、保存のアクションを実行します。
チュートリアルのデータフローに含まれるこれらのプロセッサが担う役割の概要を簡単に説明します:

- **GetFile** 交通情報ストリームZipファイルから車両位置情報を読み取る
- **UnpackContent** Zipファイルを解凍する
- **ControlRate** フローを流れるフローファイルのレートを制御する
- **EvaluateXPath(x2)** XMLファイルからノード(要素、属性、その他)を抽出する
- **SplitXml** XMLファイルを複数の親要素の子からなるフローファイルに分割する
- **UpdateAttribute** 各フローファイルにユニークな名前をつける
- **RouteOnAttribute** 車両位置情報データにもとづき、フィルタリングを行う
- **AttributesToJSON** フィルタリングした属性をJSONフォーマットで表現する
- **MergeContent** 複数のフローファイルをJSONコンテンツを結合し単一のフローファイルにマージする
- **PutFile** 車両位置情報データをローカルファイルシステム上のディレクトリに書き込む

上記各プロセッサの詳細を学ぶには、[NiFi's Documentation](https://nifi.apache.org/docs.html)を参照してください。

### 1.1 学習の目的: データフロー作成プロセスの概要

- 移動データの取込、フィルタ、変換、保存を行うNiFiデータフローを構築する
- 各プロセッサのリレーションシップ、コネクションを設定する
- 問題が発生したら解決する
- NiFiデータフローを実行する

これから作成するデータフローでは、表 1に示す乗換データから次のXML属性を抽出します。
EvaluateXPathを利用した抽出方法は、データフロー作成時に説明します。

**表 1: 乗換データから抽出するXML属性**

|属性名|型|コメント|
|------|--|------|
|id|string|Vehicle ID|
|time|int64|Observation timestamp|
|lat|float64|Latitude (degrees)|
|lon|float64|Longitude (degrees)|
|speedKmHr|float64|Vehicle speed (km/h)|
|dirTag|float64|Direction of travel|

データを抽出、フィルタ、変換した後、乗換位置データを保持する新しいファイルが、表2に示すInput Directoryに保存されます。
RouteOnAttribute、AttributesToJSON、PutFileプロセッサを利用して表2の条件を満たす方法は後で学習します。

**表 2: その他のデータフロー要件**

|パラメータ|値|
|---------|--|
|Input Directory|/tmp/nifi/input|
|Output Directory|/tmp/nifi/output/filtered_transitLoc_data|
|File Format|JSON|
|Filter For|id, time, lat, lon, speedKmHr, dirTag|

乗換センサーデータをSan Francisco MuniのM-Ocean Viewルートから取得、フィルタ、変換、保存するデータフローを構築しましょう。
Traffic XMLシミュレータを利用してNiFiが生成したデータをNextBusとGoogleによって可視化すると、以下の画像のようになります:

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/live_stream_sf_muni_nifi_learning_ropes.png)


## Step 2: XMLシミュレータデータフローセクションの作成
## Step 3: 重要属性抽出データフローセクションの作成
## Step 4: フィルタ&JSON変換データフローセクションの作成
## Step 5: NiFiデータフローの実行
## まとめ
## 付録 A: NiFiデータフローレビュー
## 付録 B: プロセッサグループのラベル作成
## より理解を深めるために
