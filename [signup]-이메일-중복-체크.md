|메소드|경로|뷰|설명|
|------|---|---|---|
| POST |/emailcheck|/user/emailcheck|회원가입 시 이메일 중복 체크|

<br>

![email-check](https://user-images.githubusercontent.com/49263163/125482893-888b2794-d0a1-4785-979c-731e62869b5e.png)

## 🏹 Request Header

```

```


## 🏹 Request Body
```
{
    "email":"hoho@naver.com"
}
```

***


## 🛡 Response


### 🔵 success 
* 통신 성공 - 중복된 이메일 없는 경우
```JSON
{
    "status": 200,
    "success": true,
    "message": "사용 가능한 이메일 입니다.",
    "data": {
        "duplicate": "available"
    }
}
```
* 통신 성공 - 중복된 이메일이 있는 경우
```JSON
{
    "status": 200,
    "success": true,
    "message": "이미 사용중인 이메일입니다.",
    "data": {
        "duplicate": "unavailable"
    }
}
```

|데이터|타입|설명|
|------|---|---|
| duplicate |String|email 사용 가능 여부|



### 🔴 Fail

* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```