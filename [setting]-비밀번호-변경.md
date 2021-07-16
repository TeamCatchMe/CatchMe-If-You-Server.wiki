|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/setting/password|setting|비밀번호 변경|

<br>

![setting_editpw-end](https://user-images.githubusercontent.com/49263163/125944838-d3ebc9b0-127e-4091-af21-6ab1d33fba64.png)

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
| password | string |변경할 비밀번호|


***


## 🛡 Response


### 🔵 success 

* 현재 비밀번호와 똑같은 경우
```JSON
{
    "status": 200,
    "success": false,
    "message": "현재 비밀번호와 똑같습니다."
}
```

* 비밀번호 변경 성공
```JSON
{
    "status": 200,
    "success": true,
    "message": "비밀번호 변경 성공"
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