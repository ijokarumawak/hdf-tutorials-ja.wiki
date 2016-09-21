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