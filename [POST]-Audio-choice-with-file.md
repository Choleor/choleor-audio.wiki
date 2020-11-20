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
     "audio_file": filename.mp3(or .wav / .webm),
     "extension": "mp3"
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
    "audio_id": "12d2dba3-62dd-4208-90ee-8ed860a600c2",
    "duration": 130.51,
    "data" : {
              audio_file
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