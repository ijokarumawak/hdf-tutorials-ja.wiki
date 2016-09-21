# チュートリアル 2: 地理情報でデータフローをエンリッチメント

## はじめに

このセクションでは、車両フィルタリングデータフローに地理的な位置情報エンリッチメントを施します。
複数のシステム間での自動化、管理された情報のフロー、そしてデータフローのモニタリングや調査用のNiFiの機能について、深い理解を得ることができるでしょう。
この改良を追加するには、Google Places Nearby APIをNiFiから利用し、車両の移動に応じて周辺情報を表示します。
NiFiでは他のテクノロジーをデータ処理に簡単に利用することができるので、外部APIの利用も実現可能なデザインパターンです。

このチュートリアルでは、地理的位置情報エンリッチメントセクションをデータフローに追加します:

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab2-geo-location-enrichment-nifi-lab-series/complete_dataflow_lab2_geoEnrich.png)

[Lab2-NiFi-Learn-Ropes.xml](https://raw.githubusercontent.com/hortonworks/tutorials/hdp/assets/learning-ropes-nifi-lab-series/lab2-template/Lab2-NiFi-Learn-Ropes.xml)テンプレートファイルを利用しても良いですし、スクラッチでデータフローを作成する場合は、チュートリアルに進みましょう。

## 事前準備

- 「チュートリアル 0: NiFiのダウンロード、インストール、起動」を完了していること
- 「チュートリアル 1: シンプルなNiFiデータフロー構築」を完了していること

## OUTLINE

- Google Places API
- Step 1: NiFiでHTTP URLを作成するためのAPIキーの取得
- Step 2: 地理的位置情報エンリッチメントデータフローセクションの作成
- Step 3: NiFiデータフローの実行
- まとめ
- さらに理解を深めるために

## Google Places API

Google Places API Web ServiceはHTTPリクエストを利用し、施設、地理的位置情報、著名なPoint of Interestといった場所に関する情報を返します。Places APIには6種類のリクエストがあります: Place Searches, Place Details, Place Add, Place Photos, Place Autocomplete, Query Autocomplete。これらのリクエストの詳細は[Introducing the API](https://developers.google.com/places/web-service/intro)をご覧ください。

すべてのリクエストはHTTPリクエストでアクセスし、JSONかXMLのレスポンスが返ります。

Places APIを利用する上で必要となるコンポーネントは何でしょう?

- https:// プロトコル
- APIキー

## Step 1: NiFiでHTTP URLを作成するためのAPIキーの取得

これから作成するデータフローでは、変化する車両のロケーション付近の情報を検索し、データをエンリッチメントするのがミッションです。
このデータから２つのパラメータを取得します: 近辺施設の名称とSan Francisco Muni Transit Agencyです。
よってNiFiからNearby Search HTTPリクエストを利用します。

NiFiで必要なNearby Searchリクエストは下記形式のHTTP URLです:
```
https://maps.googleapis.com/maps/api/place/nearbysearch/output?parameters
```

`output`は`json`か`xml`の２つの形式が指定できます。チュートリアルではjsonを利用します。

Nearby Searchリクエストを実行するために必要なパラメータを取得しましょう。

1. クォータ管理でこのアプリケーションを特定するため、そしてアプリケーションから追加したPlacesが直ちにアプリケーション(NiFi)から利用できるよういするために、[APIキーを取得](https://developers.google.com/places/web-service/get-api-key)しましょう。

2. 標準のGoogle Places APIを利用します。青い**Get A Key**ボタンをクリックし、API Web Serviceをアクティベートします。

3. **Select a project where your application will be registered**と記載されたウィンドウが表示されます、`Create a new project`を選択します。このアプリケーション用のプロジェクトを作成します。
**Continue**をクリックします。
数秒待つと、新しい画面がロードされます。

4. 名前フィールドに**Server key 1**とある画面が表示されます、青い**Create**ボタンをクリックします。

5. 以下の表に示すように、ユニークなAPIキーが表に表示されます:

**表1: APIキーテーブルの例**

|名前|作成日|タイプ|キー|
|----|----|----|----|
|Server Key 1|June 14, 2016|Server|AIzaSyDY3asGAq-ArtPl6J2v7kcO_YSRYrjTFug|

HTTPリクエスト用APIキーが用意できました。
他にも必要なパラメータとして: **location**があります。チュートリアル1のおかげで、longitude、latitudeはすでに抽出済です。そして**radius**ですが、距離であり、50,000メートルを超えることはありません。
そして任意のパラメータである**type**を、検索対象の場所の種別を指定するために利用します。

6. 後ほど、**InvokeHTTP**のプロパティ値として利用できるように、以下のパラメータでHTTP URLを作成してみましょう。

- API Key = AIzaSyDY3asGAq-ArtPl6J2v7kcO_YSRYrjTFug
- Latitude = ${Latitude}
- Longitude = ${Longitude}
- radius = 500
- type = neighborhood

```
https://maps.googleapis.com/maps/api/place/nearbysearch/json?location=${Latitude},${Longitude}&radius=500&type=neighborhood&key=AIzaSyDY3asGAq-ArtPl6J2v7kcO_YSRYrjTFug
```

> 注: 上記URL内のAPIキーはご自身のものに置換してください。

## Step 2: 地理的位置情報エンリッチメントデータフローセクションの作成

地理的位置情報エンリッチメントをデータフローに追加するには、6つのプロセッサが必要です。
各プロセッサはエンリッチしたデータを宛先に転送する際に重要な役割を担います:

- **InvokeHTTP** HTTPリクエストを実行し、Google Places APIから車両ロケーション付近の場所データを取得します。
- **EvaluateJsonPath** neighborhoods_nearbyとcityデータ要素をJSONから抽出します。
- **RouteOnAttribute** neighborhoods_nearbyとcityが空でないフローファイルをルーティングします。
- **AttributesToJSON** JSONコンテンツを結合し、フローファイルをマージします。
- **PutFile** エンリッチしたフローファイルの地理的位置情報コンテンツをローカルファイルシステムに保存します。

### 2.1 学習の目的: データフローに地理的エンリッチメントの追加

- 地理的エンリッチメントAPIデータの取込、フィルタ、保存に利用するプロセッサを追加/設定/結合する
- 問題が発生したら解決する
- データフローを実行する

### InvokeHTTP



## Step 3: NiFiデータフローの実行
## まとめ
## さらに理解を深めるために
