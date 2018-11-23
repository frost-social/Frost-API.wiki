    内容の書き換えが進行中です。
# Streaming APIs
----
***目次***
- [Request API](api-docs-(ja)-of-Streaming-APIs#request-api)
- [Event API](api-docs-(ja)-of-Streaming-APIs#event-api)
----
WebSocketプロトコルに従って接続します。  
`wss://(APIサーバのドメイン名)?access_token=(AccessToken)`に接続してください。  
Streaming APIsでは共通して、以下に示す形式のJSONデータをWebSocketのUTF-8メッセージとしてリクエストします。  

### Streaming APIsでやり取りされるデータのフォーマットについて
Streaming APIsは、JSONデータをWebSocketのUTF-8メッセージとしてやり取りすることによって利用されます。
やり取りされるJSONデータは、以下のメンバを含んでいる必要があります。

メンバ名|説明
-------|-----------------------------------------------------------
type   |利用するAPIの名前を指定します。(API名 と呼ばれます)
data   |各APIの利用に必要なデータを指定します。(プロパティ と呼ばれます)

- 例 (Request APIの場合)
```json
{
  "type":"request",
  "data": {
    "endpoint":"/posting/create-chat",
    "params": {
        "text": "hello"
    },
    "id": "1"
  }
}
```

## Request API
各エンドポイントへのリクエストをストリーミング上から行えるようにするAPIです。  
HTTPリクエストがその都度発生しないため、オーバーヘッドを小さくすることが出来ます。  

### エンドポイントにリクエストする
#### API名
    request
#### プロパティ
プロパティ名|型            |必須
-----------|--------------|------
id         |int or string |True
endpoint   |string        |True
params     |object        |False

- 例
```json
{
  "type":"request",
  "data": {
    "endpoint":"/posting/create-chat",
    "params": {
        "text": "hello"
    },
    "id": "1"
  }
}
```

## Event API
リアルタイムにタイムラインや通知を受信するためのAPIです。  

### イベントストリームを購読する
#### API名
    event.subscribe
#### プロパティ
プロパティ名|型            |必須
-----------|--------------|------
id         |int or string |True
sourceName |string        |True

- 例
```json
{
  "type": "event.subscribe",
  "data": {
    "id": "1",
    "sourceName": "homeTimeline"
  }
}
```

### イベントストリームを購読解除する
#### API名
    event.unubscribe
#### プロパティ
プロパティ名|型            |必須
-----------|--------------|------
id         |int or string |True
sourceName |string        |True

- 例
```json
{
  "type": "event.unsubscribe",
  "data": {
    "id": "1",
    "sourceName": "homeTimeline"
  }
}
```

[執筆中]
