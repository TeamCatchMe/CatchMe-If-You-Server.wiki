|메소드|경로|뷰|설명|
|------|---|---|---|
|post|/user/login|login|로그인|

<br>

![login](https://user-images.githubusercontent.com/49263163/125482890-84054aba-7794-4396-9dc4-bdee7dabe2f7.png)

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

* 이메일이 존재하지 않는 경우
```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 이메일 입니다"
}
```


* 비밀번호 틀린 경우
```json
{
    "status": 400,
    "success": false,
    "message": "비밀번호가 일치하지 않습니다."
}
```

### 🔴 Fail



* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```