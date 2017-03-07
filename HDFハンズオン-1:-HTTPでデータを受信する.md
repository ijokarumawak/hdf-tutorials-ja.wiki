## 1-1: NiFiのUIを表示する

それでは、NiFiのUIからデータを受信するためのフローを構築していきましょう！
NiFiのUIはAmbariのNiFiサービスにあるQuick Linkから表示できます:

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/ambari/quick-links.png)

## 1-2: Process Group"HTTP API"を作成する

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/add-process-group.png)

この後の操作はHTTP APIの中で行います。

## 1-3: `HandleHttpRequest`プロセッサを追加する

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/search-processors.png)


追加したHandleHttpRequestプロセッサを右クリックし、`Configure`を選択、`PROPERTIES`タブからプロセッサの設定を行います。
HTTPリクエストを受信するポートを80から9095に変更しましょう。

| Property | Value |
|----------|-------|
| Listening Port | 9095 |

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/configure-processor.png)

プロセッサには警告アイコンが表示され、`success`のリレーションがないことと、`HTTP Context Map`が未設定と警告が出ます。
とりあえずそのままにして、次のプロセッサを追加しましょう。

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/processor-config-error.png)

## 1-4: `ReplaceText`を追加する

| Property | Value |
|----------|-------|
| Replacement Value | {"Result": "OK"} |
| Replacement Strategy | Always Replace |

## 1-5: `HandleHttpResponse`を追加する

| Property | Value |
|----------|-------|
| HTTP Status Code | 202 |

## 1-6: 3つのプロセッサをつなぐ

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/connected-processors.png)

## 1-7: LogAttributeにFailureを流す

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/failure-to-logattribute.png)


## 1-8: 不要なRelationshipをAuto-Terminateする

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/auto-terminate.png)

- HandleHttpResponse: success
- LogAttribute: success

## 1-9: Http Context Mapを作成する

HandleHttpResponseの`HTTP Context Map`から、`Create new service...`を選択し、StandardHttpContextMapを作成します。

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/create-new-service.png)


再びHandleHttpResponseの設定画面が表示されるので、`HTTP Context Map`の右側に表示される右矢印をクリックしましょう。表示されるダイアログは、「ControllerServiceの設定に移る前に、プロセッサを保存しますか?」というものです。Yesをクリックしましょう。

ControllerServiceとは、複数のプロセッサで共有して利用するコンポーネントです。
HandleHttpRequestはHTTPリクエストを受信すると、StandardHttpContextMapにリクエストを保存し、下流のデータフローへ受信したデータを流します。その後、今回の例ではReplaceTextを利用してレスポンスのボディを設定しています。最後にHandleHttpResponseでレスポンスを返すという仕組みです。HandleHttpRequest/Response間には任意のプロセッサを配置することができます。

Controller Servicesタブの稲妻アイコンをクリックして、StandardHttpContextMapを有効化しましょう。

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/enable-service.png)

同様にHandleHttpRequestの`HTTP Context Map`でも同じControllerServiceを指定します。
これでプロセッサに必要な設定が完了しました。

## 1-9: フローを開始し、cURLでテスト

キャンバスの空白部分をクリックし、選択を解除してから、操作パレットのスタートアイコンをクリックして、すべてのプロセッサを起動しましょう。

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/start-processors.png)


サーバにSSHログインし(またはお使いのPCから)、以下のコマンドでHTTPリクエストを送信して、結果を確認しましょう:

```bash
$ curl -i -XPOST -H "Content-type: application/json" -d '{"name": "C", "age": 20}' localhost:9095

HTTP/1.1 202 Accepted
Date: Mon, 06 Mar 2017 07:27:48 GMT
Transfer-Encoding: chunked
Server: Jetty(9.3.9.v20160517)

{"Result": "OK"}
```

NiFiのUIに戻ってみると、HandleHttpRequestからHandleHttpResponseまでの正常ルートを1件のデータが通ったことが確認できます。

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/http-post/flow-statistics.png)


### まとめクイズ

- NiFiでは処理を行う小粒のモジュールのことを何と呼びますか?
- NiFiでControllerServiceとはどのようなものですか? どういうときに必要になりますか?
- NiFi内部を流れるデータオブジェクトは何と呼びますか?