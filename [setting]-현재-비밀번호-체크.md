|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/setting/password|setting|헌재 비밀번호 체크|

<br>

![setting_editpw-curr](https://user-images.githubusercontent.com/49263163/125944842-3bb34ca5-c895-45d3-8d7a-f37cb765f1b8.png)


## 🏹 Request Header

```json
{
    "Content-Type":"application/json"
    "jwt":"머시기뭐시기"
}
```


## 🏹 Request Body
```json
{
    "password" : "test111"
}
```

|데이터|타입|설명|
|------|---|---|
| password | string |확인할 현재 비밀번호|


***


## 🛡 Response


### 🔵 success 

* 비밀번호 불일치
```JSON
{
    "status": 200,
    "success": false,
    "message": "현재 비밀번호와 일치하지 않습니다.",
    "data": {
        "check": "false"
    }
}
```

* 비밀번호 일치
```JSON
{
    "status": 200,
    "success": true,
    "message": "현재 비밀번호와 일치합니다",
    "data": {
        "check": "true"
    }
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