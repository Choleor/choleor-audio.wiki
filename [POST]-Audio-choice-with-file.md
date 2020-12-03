## Audio Choice with file

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /audio/file | send uploaded file on the first page |

### 📧 Request Header
```
Content-Type: application/octet-stream
```

### ✉️ Request Body
```json
{
     "audio_file": "Wav file",
     "extension": "wav"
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
    "audio_id": "12d2dba3-62dd-4208-90ee-8ed860a600c2",
    "duration": 130.51,
    "data" : {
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