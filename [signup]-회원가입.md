|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/user/signup|signup|회원가입|

<br>

![signup](https://user-images.githubusercontent.com/49263163/125482897-2c83ee92-1f5e-4c55-a691-175d91198222.png)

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



### 🔴 Fail

* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```