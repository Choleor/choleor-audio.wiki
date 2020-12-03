## client <------> choleor-audio
## Audio Choice with meta information

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /audio/meta | send artist and title information after click next button |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "title": "Bang Bang",
    "artist": "Ariana Grande, Jessi J, Nicki Minaj"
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
    "audio_id" : "plqkb0k2b92",
    "duration" : 190.30,
    "data": {
              "Audio File in octet-stream"
            }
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