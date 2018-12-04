    Frost-API v1.0の仕様に合わせて内容の変更が進行中です。v1.0以前の仕様とは互換性はありません。
# Streaming APIs
----
***目次***
- [Request API](api-docs-(ja)-of-Streaming-APIs#request-api)
  - [エンドポイントにリクエストする](api-docs-(ja)-of-Streaming-APIs#エンドポイントにリクエストする)
- [EventStream API](api-docs-(ja)-of-Streaming-APIs#eventstream-api)
  - [イベントストリームを購読する](api-docs-(ja)-of-Streaming-APIs#イベントストリームを購読する)
  - [イベントストリームを購読解除する](api-docs-(ja)-of-Streaming-APIs#イベントストリームを購読解除する)
----
WebSocketプロトコルに従って接続します。  
`wss://(APIサーバのドメイン名)?access_token=(AccessToken)` に接続してください。  

## やり取りされるデータ(イベントオブジェクト)のフォーマットについて
Streaming APIsは、JSONオブジェクトをWebSocketのUTF-8メッセージとしてやり取りすることによって利用されます。  
やり取りされるJSONオブジェクトは、必ず**以下の2つのメンバを含んでいる必要があります**。  

メンバ名|説明
-------|-----------------------------------------------------------
event  | 利用するAPIに関連付いたイベント名を指定します。(イベント名 と呼ばれます)
data   | APIの利用に必要なデータを指定します。(イベントデータ と呼ばれます)

Streaming APIsではこのオブジェクトのことを「イベントオブジェクト」と呼んでいます。  

### イベントオブジェクトの例
```json
{
  "event": "イベント名",
  "data": {
    "イベントデータA": "value"
  }
}
```

## Request API
各エンドポイントへのリクエストをWebSocketのコネクション上から行えるようにするAPIです。  
HTTPリクエストがその都度発生しないため、オーバーヘッドを小さくすることが出来ます。  

### エンドポイントにリクエストする
#### イベント名
`request`
#### イベントデータの構造(リクエスト)
```
{
  id: number | string,
  endpoint: string,
  params: object?
}
```
#### イベントデータの構造(成功時レスポンス)
```
{
  id: number | string,
  resultType: string,
  result: object
}
```
#### イベントデータの構造(エラー時レスポンス)
```
{
  id: number | string,
  error: {reason: string(ReasonId), message: string}
}
```

`id`プロパティに`number`型の値で渡す場合、その値は整数であるべきです。小数を含む数値を渡したいときは文字列にして渡してください。  

#### 例
##### リクエスト
```json
{
  "event":"request",
  "data": {
    "endpoint":"/posting/create-chat",
    "params": {
        "text": "コーヒー1杯で1回です"
    },
    "id": "3"
  }
}
```
##### レスポンス
```json
{
  "event": "request",
  "data": {
    "id": "3",
    "resultType": "posting",
    "result": {
      "createdAt": 1542525441,
      "id": "5bf1120154d6cf2a485bcb6e",
      "text": "コーヒー1杯で1回です",
      "type": "chat",
      "user": {
        "createdAt": 1500702964,
        "description": "コーヒーが好きです",
        "followersCount": 7,
        "followingsCount": 16,
        "iconFileId": "5a813952bf8f203120a6b189",
        "id": "5972e8f4d61aea367cbf6972",
        "name": "香風智乃",
        "postingsCount": {
          "chat": 252
        },
        "screenName": "chino123"
      }
    }
  }
}
```

## EventStream API
リアルタイムにタイムラインや通知を受信するためのAPIです。  

##### sourceNameに指定できる値
- "homeTimeline"
- "notification" (comming soon)

### イベントストリームを購読する
#### イベント名
`eventStream.subscribe`
#### イベントデータの構造(リクエスト)
```
{
  id: number | string,
  sourceName: string
}
```

#### イベントデータの構造(成功時レスポンス)
```
{
  id: number | string,
  result: {message: string}
}
```
#### イベントデータの構造(エラー時レスポンス)
```
{
  id: number | string,
  error: {reason: string(ReasonId), message: string}
}
```

`id`プロパティに`number`型の値で渡す場合、その値は整数であるべきです。小数を含む数値を渡したいときは文字列にして渡してください。  

sourceNameに指定できる値については[こちら](api-docs-(ja)-of-Streaming-APIs#sourceNameに指定できる値)を参照してください。  

#### 例  
##### リクエスト
```json
{
  "event": "eventStream.subscribe",
  "data": {
    "id": "1",
    "sourceName": "homeTimeline"
  }
}
```
##### レスポンス
```json
{
  "event": "eventStream.subscribe",
  "data": {
    "id": "1",
    "result": {
      "message": "subscribed home timeline"
    }
  }
}
```

### イベントストリームを購読解除する
#### イベント名
`eventStream.unubscribe`
#### イベントデータの構造(リクエスト)
```
{
  id: number | string,
  sourceName: string
}
```
#### イベントデータの構造(成功時レスポンス)
```
{
  id: number | string,
  result: {message: string}
}
```
#### イベントデータの構造(エラー時レスポンス)
```
{
  id: number | string,
  error: {reason: string(ReasonId), message: string}
}
```

`id`プロパティに`number`型の値で渡す場合、その値は整数であるべきです。小数を含む数値を渡したいときは文字列にして渡してください。  

sourceNameに指定できる値については[こちら](api-docs-(ja)-of-Streaming-APIs#sourceNameに指定できる値)を参照してください。  

#### 例
##### リクエスト
```json
{
  "event": "eventStream.unsubscribe",
  "data": {
    "id": "2",
    "sourceName": "homeTimeline"
  }
}
```
##### レスポンス
```json
{
  "event": "eventStream.unsubscribe",
  "data": {
    "id": "2",
    "result": {
      "message": "unsubscribed home timeline"
    }
  }
}
```
