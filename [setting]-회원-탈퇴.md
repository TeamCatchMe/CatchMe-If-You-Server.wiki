|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/setting/withdraw|setting|회원 탈퇴하기|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```json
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
    "message": "회원 탈퇴 성공",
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