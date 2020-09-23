## client <------> choleor-audio
## Selected music

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /audio/choice/search | send selected song_id after click next button |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "audio_id": "plqkb0k2b92",
    "title": "Bang Bang",
    "artist": "Ariana Grande, Jessi J, Nicki Minaj"
}
```

### 📧 Response Header
```
Content-Type: multipart/form-data
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 200,
    "message": "검색결과 저장 성공",
    "data" : {
              "audio_file" : "http://www.s3_link.com",
              "audio_id" : "plqkb0k2b92",
              "duration" : 190.30
             }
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