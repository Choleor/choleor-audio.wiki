## Interval choice

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /audio/detail | Get skeletal data from interval choice |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
     "audio_id" : "plqkb0k2b92",
     "start_sec" : 35.73,
     "end_sec" : 120.64
}
```

### 📧 Response Header
```
Content-Type: application/json
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 200,
    "message": "Information send success",
    "data" : {
              "start_audio_slice_id" : "plqkb0k2b92_5",
              "end_audio_slice_id": "plqkb0k2b92_17",
              "interval_number" : 13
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