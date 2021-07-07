|메소드|경로|뷰|설명|
|------|---|---|---|
|post|/login|login|로그인|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```
{
    "Content-Type":"application/json"
    "jwt":"머시기뭐시기"
}
```


## 🏹 Request Body

```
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
               "token": "ddasdadawdafawfhawifhawifhawldhafajhfakjfhkjaefhakejfhaefkjahakjfh"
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