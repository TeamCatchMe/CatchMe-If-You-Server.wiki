|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/signup|signup|회원가입|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```
```


## 🏹 Request Body
```json
{
    "email" : "hoho@test.com",
    "nickname" : "테스트다",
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
    "message": "회원가입 성공"

}
```

|데이터|타입|설명|
|------|---|---|
| | ||



### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```