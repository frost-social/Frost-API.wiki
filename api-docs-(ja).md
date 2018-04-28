まだ内容は多くありません

### 新しいStatusポストを投稿する

    POST /posts/post_status

#### パラメータ
| パラメータ名 | 型 | 備考 |
|------|------|------|
| text | string | **必須**。ポストの本文を指定します。 |
| attachments | fileId[] | 添付するメディアのIDを配列で指定します。 |

#### リクエスト例
```json
{ "text": "piyo" }
```

#### レスポンス
    status: 200 OK
```json
{
    "postStatus": {
        "createdAt": 1524890102,
        "id": "5ae3f9f630f9d22b8499f162",
        "text": "piyo",
        "type": "status",
        "user": { "ユーザーオブジェクトが入ります" },
        "userId": "5972e8f4d61aea367cbf6972"
    }
}
```
