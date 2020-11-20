## client <------> choleor-audio
## Audio Choice with youtube url

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /audio/youtube_url | send selected song_id after click next button |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "youtube_url" : "https://www.youtube.com/watch?v=cqjNuSkbO6A"
}
```

### 📧 Response Header
```
Content-Type: application/octet-stream
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 200,
    "audio_id": "cqjNuSkbO6A",
    "duration": 190.30
    "data" :{
              Audio File(확장자는 non-wav일 수 있음, streamHttpresponse 로 바뀔 수 있음)
            }
```

### 🤦 Access Failure (추후 보완)
```json
{
    "status": 400,
    "message": "Not found"
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "Internal sever error"
}
```

### 🤦 Database Error
```json
{
    "status": 600,
    "message": "Database insertion failed"
}
```