まだ内容は多くありません。充実させるために加筆が求められています。  

## 概要
**運用中のAPIは、まもなく OAuth 2.0(Authorization Code Grant)に対応する見込みです。**  

AccessTokenを利用することで付与(Grant)されているスコープ範囲の操作が可能になります。必要なスコープの詳細はそれぞれのエンドポイントの項目を参照してください。  

## アクセス方法
アクセス方法を選択可能です:
- HTTPによるRESTfulなアクセス
  - 一般的な方法です。  
  リクエストの`Authorization: Bearer`ヘッダーにAccessTokenを付加してください。
- WebSocket接続によるアクセス
  - HTTPリクエストがその都度発生しないため高速です。
  - 以下の形式で接続してください:  
  `wss://(APIのURL)?access_token=(AccessToken)`

## オブジェクト
## User
```json
{
    "user": {
        "createdAt": 1500702964,
        "description": "コーヒーが好きです",
        "followersCount": 3,
        "followingsCount": 5,
        "iconFileId": "5a813952bf8f203120a6b189",
        "id": "5972e8f4d61aea367cbf6972",
        "name": "香風智乃",
        "postsCount": {
            "status": 173
        },
        "screenName": "chino"
    }
}
```

## エンドポイント
----
***目次***
- [新しいstatusポストを投稿する](api-docs-(ja)#新しいstatusポストを投稿する)
----

### 新しいStatusポストを投稿する

    POST /posts/post_status

#### 必要なスコープ
- `post.write`

#### パラメータ
| パラメータ名 | 型 | 備考 |
|------|------|------|
| text | string | **必須**。ポストの本文を指定します。 |
| attachments | fileId[] | 添付するメディアのIDを配列で指定します。 |

#### リクエスト例
```json
{ "text": "コーヒー1杯で1回です" }
```

#### レスポンス
    status: 200 OK
```json
{
    "postStatus": {
        "createdAt": 1524890102,
        "id": "5ae3f9f630f9d22b8499f162",
        "text": "コーヒー1杯で1回です",
        "type": "status",
        "user": { "Userオブジェクトが入ります" },
        "userId": "5972e8f4d61aea367cbf6972"
    }
}
```
