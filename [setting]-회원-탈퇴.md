|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/setting/withdraw|setting|회원 탈퇴하기|

<br>

![setting_withdrawal-2](https://user-images.githubusercontent.com/49263163/125944835-910d1bf1-4038-4832-b860-441f7c345851.png)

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