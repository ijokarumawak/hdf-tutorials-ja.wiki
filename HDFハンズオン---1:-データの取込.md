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