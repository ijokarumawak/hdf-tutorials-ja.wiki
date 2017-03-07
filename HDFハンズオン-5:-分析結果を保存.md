Stormで処理したリアルタイム分析の結果をKafkaトピックから受信し、ファイルシステムに保存しましょう。

## 5-1: 必要なプロセッサを追加する

Reporting ProcessGroup内にプロセッサを追加します。

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/consume-kafka/flow.png)

## 5-2: ConsumeKafka_0_10

| Property | Value |
|----------|-------|
| Kafka Brokers | 0.hdf.aws.mine:6667 |
| Topic Name(s) | report |
| Group ID | nifi |

## 5-3: UpdateAttribute

| Property | Value |
|----------|-------|
| filename | latest.json |
| mime.type | application/json |

## 5-4: PutFile

| Property | Value |
|----------|-------|
| Directory | /opt/hdf-handson/report |
| Conflict Resolution Strategy | replace |

## 5-5: 分析結果を確認しながらテスト

ターミナルを２つ開きます。それぞれ、サーバにSSHでログインし、

一つ目のターミナルでは、次のコマンドでNiFiにHTTPでデータを登録しましょう。curlだと値を変えながら実行するのが多少面倒なので、スクリプトを用意しておきました:

```bash
# /opt/hdf-handson/bin/post-data <name> <age>
/opt/hdf-handson/bin/post-data A 35
```

もう一つのターミナルでは、watchコマンドでファイルを監視しておきましょう:

```bash
watch cat /opt/hdf-handson/report/latest.json
```

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/consume-kafka/test.png)
