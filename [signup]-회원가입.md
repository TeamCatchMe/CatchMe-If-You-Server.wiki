|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/signup|signup|회원가입|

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
{
}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "회원가입 성공",
    "data": {
       "token": "dwijdiafjalfjaiwlzxv"
    }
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