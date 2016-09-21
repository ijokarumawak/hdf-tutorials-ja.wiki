# チュートリアル 3: NextBusライブストリームの取込

## はじめに

このチュートリアルでは、車両位置情報XMLのシミュレーションデータを生成するデータフローセクションを、NextBus San Francisco Muni AgencyのOceanView路線からのライブストリームデータをNiFiデータフローに取り込む新しいセクションで置き換えます。

このチュートリアルでは、データフローのNextBus SF Muniライブストリーム取込セクションを構築します:

![](https://raw.githubusercontent.com/hortonworks/tutorials/hdp-2.5/assets/learning-ropes-nifi-lab-series/lab3-ingest-nextbus-live-stream-nifi-lab-series/complete_dataflow_lab3_live_stream_ingestion.png)

[Lab3-NiFi-Learn-Ropes.xml](https://raw.githubusercontent.com/hortonworks/tutorials/hdp/assets/learning-ropes-nifi-lab-series/lab3-template/Lab3-NiFi-Learn-Ropes.xml)テンプレートファイルをダウンロードして利用しても良いですし、スクラッチでデータフローを作成する場合はチュートリアルに進みましょう。

## 事前準備

- 「チュートリアル 0: NiFiのダウンロード、インストール、起動」を完了していること
- 「チュートリアル 1: シンプルなNiFiデータフロー構築」を完了していること
- 「チュートリアル 2: 地理情報でデータフローをエンリッチメント」を完了していること

## 概要

- NextBus Live Feed
- Step 1: NextBus Live Streamをデータフローに追加する
- Step 2: NiFiデータフローを実行する
- まとめ
- さらに理解を深めるために

## NextBus Live Feed



## Step 1: NextBus Live Streamをデータフローに追加する
## Step 2: NiFiデータフローを実行する


## まとめ

おめでとうございます！
NextBus APIを利用し、XMLライブフィードを車両ロケーションデータに結合する方法を学習しました。
GetHTTPプロセッサの利用方法も学び、ライブストリームをNextBus San Francisco MuniからNiFiへ取り込むことができました!

## さらに理解を深めるために

- [NextBus XML Live Feed](https://www.nextbus.com/xmlFeedDocs/NextBusXMLFeed.pdf)
- [Hortonworks NiFi User Guide](http://docs.hortonworks.com/HDPDocuments/HDF1/HDF-1.2.0.1/bk_UserGuide/content/index.html)
- [Hortonworks NiFi Developer Guide](http://docs.hortonworks.com/HDPDocuments/HDF1/HDF-1.2.0.1/bk_DeveloperGuide/content/index.html)
