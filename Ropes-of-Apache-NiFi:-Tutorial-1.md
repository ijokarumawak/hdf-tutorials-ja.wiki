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


### 1.2 プロセッサの追加

1. **components**ツールバーのプロセッサアイコン![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/processor_nifi_iot.png)をグラフへドラッグアンドドロップします。

**Add Processor**ウィンドウが表示され、**プロセッサ一覧**、**タグクラウド**、**フィルタバー**の3つの方法で目的のプロセッサを探します

- プロセッサ一覧: 約180のプロセッサがあります
- タグクラウド: カテゴリで絞り込みます
- フィルタバー: 目的のプロセッサを検索します

2. **GetFile**プロセッサを選択すると、簡潔なプロセッサの機能の説明が表示されます。

- **GetFile**はディレクトリ内の車両位置シミュレータデータファイルを取得します。

**Add**ボタンをクリックし、プロセッサをグラフに追加します。

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/add_processor_getfile_nifi-learn-ropes.png)

3. **UnpackContent, ControlRate, EvaluateXPath, SplitXML, UpdateAttribute, EvaluateXPath, RouteOnAttribute, AttributesToJSON, MergeContent, PutFile**プロセッサをプロセッサアイコンを使って追加します。

本データフローにおける各プロセッサの役割は以下のとおりです:

- **UnpackContent** 交通シミュレータZipファイルからフローファイルのコンテンツを解凍します。
- **ControlRate** 交通シミュレータを実行するプロセッサのフローファイルがフローへと転送されるレートを制御します。
- **EvaluateXpath** 各フローファイルが返す車両位置データの最終更新タイムスタンプを抽出します。
- **SplitXML** 親の子要素を複数のフローファイルに分割します。XMLファイル内に車両情報が子要素として含まれるので、各車両要素を個別に保存します。
- **UpdateAttribute** 各フローファイルの名称属性を更新します。
- **EvaluateXpath** 各フローファイルの車両要素から属性を抽出します: 車両ID、方向、緯度、軽度、速度
- **RouteOnAttribute** 車両ID、速度、緯度、軽度、タイムスタンプ、方向がフィルタ条件に一致する場合のみ、フローファイルを後続のフローに流します。
- **AttributesToJSON** フローファイルから属性を抽出し、JSON形式に変換することで、XMLから選択した属性のみのJSON形式を生成します。
- **MergeContent** フローファイルの数をもとに、JSONフローファイルのグループをマージし、単一のフローファイルにまとめます。
- **PutFile** フローファイルのコンテンツをローカルファイルシステム上の指定したディレクトリに書き込みます。

前述の手順に従って、これらのプロセッサを追加します。次の画像のようになります:

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/added_processors_nifi_part1.png)

> 注: プロセッサに関する詳細情報を得るには、ExecuteProcessを右クリックし、**usage**を選択します。アプリケーション内にウィンドウが開き、プロセッサのドキュメンテーションが表示されます。また、プロセッサグループの背景として色付きのラベルを利用する方法は**付録 B**を参照してください。

1.3 一般的なプロセッサの問題を解決する

先程の画像内にある9つのプロセッサの左上には、ワーニングシンボル![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/warning_symbol_nifi_iot.png)が表示されているのに気づいたでしょうか。これらのワーニングシンボルはプロセッサが不正であることを示しています。

1. 問題を解決するには、プロセッサ上でホバリングします、例えば、**GetFile**プロセッサ上でホバリングすると、警告メッセージが表示されます。
このメッセージはこのプロセッサを実行するために必要な情報を示しています。

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/warning_getFile_processor_nifi_lab1.png)

このワーニングメッセージは、プロセッサがデータを取得するディレクトリパスを指定する必要があり、リレーションシップを確立するコネクションが必要であることを示しています。
各プロセッサには各々のアラートメッセージがあります。すべてのワーニングメッセージを除去し、実行可能なデータフローとするために各プロセッサを設定し、接続しましょう。

1.4 プロセッサを設定し接続する

いくつかのプロセッサを追加しました、これらのプロセッサを**Configure Processor**ウィンドウで設定します。ウィンドウには4つのタブ: **Settings, Scheduling, Properties, Comments**があります。
主にPropertiesタブで、プロセッサが正しく動作するために必要な情報を設定することになります。
太字で表示されているプロパティはプロセッサを正しく設定するために必須のプロパティです。
特定のプロパティの詳細情報は、プロパティ名の隣に表示されている![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab1-build-nifi-dataflow/question_mark_symbol_properties_config_iot.png)ヘルプアイコン上にマウスをホバリングすると、プロパティの説明が表示されます。
各プロセッサを設定すると同時に、各プロセッサをリレーションシップで接続し、データフローを完成させましょう。

プロセッサの設定、接続について詳しく知るには、[Hortonworks Apache NiFi User Guide](http://docs.hortonworks.com/HDPDocuments/HDF1/HDF-1.2.0.1/bk_UserGuide/content/ch_UserGuide.html)のBuilding a DataFlow: section 6.2, 6.5を参照してください。



## Step 2: XMLシミュレータデータフローセクションの作成
## Step 3: 重要属性抽出データフローセクションの作成
## Step 4: フィルタ&JSON変換データフローセクションの作成
## Step 5: NiFiデータフローの実行
## まとめ
## 付録 A: NiFiデータフローレビュー
## 付録 B: プロセッサグループのラベル作成
## より理解を深めるために
