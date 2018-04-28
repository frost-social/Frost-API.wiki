まだ内容は多くありません

### 新しいStatusポストを投稿する

    POST /posts/post_status

#### Body Parameters

- `text`: string
- `attachments` (optional): fileId[]

#### Request
```json
{ "text": "piyo" }
```

#### Response
```json
{
    "postStatus": {
        "createdAt": 1524890102,
        "id": "5ae3f9f630f9d22b8499f162",
        "text": "piyo",
        "type": "status",
        "user": { "..." },
        "userId": "5972e8f4d61aea367cbf6972"
    }
}
```