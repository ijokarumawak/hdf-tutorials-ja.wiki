## 2-1: データ変換処理をデザインする

POSTで受信したデータをKafkaに登録する前に整形しましょう。
ここでは次のようなデータ変換を行います:

| FlowFile | Attributes | Content | memo |
|----------|------------|---------|------|
| POSTで受信したJSON | | {"name": "C", "age": 20} | |
| EvaluateJsonPath | message.key=C, message.value=20 | (同上) | JSONからname, ageをkey, valueとして抽出 |
| ReplaceText | message.key=C, message.value=20 | 20 | message.valueでコンテンツを上書き |
| KafkaにPublishするメッセージ | message.key=C | 20 | 最終的に必要な形 |

最終的なデータ形式を定めてから、入力データをどう変換すればその形になるのかを考えると良いでしょう。

## 2-2: 必要なプロセッサを配置する

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/extract-json/flow.png)

- TODO: Output Portの説明

## 2-3: EvaluateJsonPathの設定

- Dynamic property

| Property | Value |
|----------|-------|
| Destination | flowfile-attribute |
| message.key | $.name |
| message.value | $.age |

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/extract-json/evaluate-json-config.png)

## 2-4: ReplaceTextの設定

| Property | Value |
|----------|-------|
| Replacement Value | ${message.value} |
| Replacement Strategy | Always Replace |

## 2-5: EvalueateJsonPath、ReplaceTextを起動して動作確認

右クリックから`List queue`を選択すると、キューに溜まったFlowFileが確認できます。
インフォメーションアイコンをクリックして、FlowFileのAttributeやContentが期待通りに変換されているか確認しましょう。

![](https://github.com/ijokarumawak/hdf-tutorials-ja/blob/master/images/nifi/extract-json/list-queue.png)

## クイズ

- 「HandleHttpRequestから２つの`success`が出力されているのは何かにおうな...」と感じた方はするどいですね！このフローでは今追加した２つめのルートの結果にかかわらず、HandleHttpResponseは正常の結果を返してしまいます。ハンズオンとしてはエラー処理まで実装していると時間が足りないので割愛しますが、プロダクションシステムでは的確にエラーハンドリングも実装しておきたいところです。どのようにフローをデザインすると良いでしょうか?