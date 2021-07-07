|메소드|경로|뷰|설명|
|------|---|---|---|
|post|/user/login|login|로그인|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```

```


## 🏹 Request Body

```json
{
    "email": "hoho@test.com",
    "password" : "test111"
}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImVtYWlsIjoiaG9ob0B0ZXN0LmNvbSJ9LCJpYXQiOjE2MjU2ODUwNzMsImV4cCI6MTYyNjg5NDY3M30.JcixuhbQljIrEqInJ6S3gJ63TTO8_po10atfsSGU0Iw"
    }
}
```

|데이터|타입|설명|
|------|---|---|
| token | STRING | 로그인 성공 시 유저의 토큰 값|



### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```