    内容を充実させるために加筆が求められています。
# Streaming APIs
----
***目次***
- [Request API](api-docs-(ja)-of-Streaming-APIs#request-api)
- [Event API](api-docs-(ja)-of-Streaming-APIs#event-api)
----
WebSocketプロトコルに従って接続します。  
`wss://(APIのURL)?access_token=(AccessToken)`に接続してください。  
Streaming APIsでは共通して、以下に示す形式のJSONデータをWebSocketのUTF-8メッセージとしてリクエストします。  

### JSONデータに含める必要のあるプロパティ
- "type" プロパティ:
  利用するAPIの種類を表します。  
- "data" プロパティ:
  送信するパラメータを表します。  

### リクエスト例
```json
{
  "type":"rest",
  "data": {
    "endpoint":"/",
    "method":"get"
  } 
}
```

## Request API
各エンドポイントへのリクエストをストリーミング上から行えるようにするAPIです。  
HTTPリクエストがその都度発生しないため高速です。  

[執筆中]

## Event API
リアルタイムにタイムラインや通知を受信するためのAPIです。  

[執筆中]
