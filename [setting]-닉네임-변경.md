|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/setting/nickname|setting|닉네임 변경|

<br>

![setting_editname-end](https://user-images.githubusercontent.com/49263163/125944844-57631c48-7feb-40c3-8711-bfb39db908b0.png)

## 🏹 Request Header

```json
{
    "Content-Type":"application/json"
    "token":"머시기뭐시기"
}
```


## 🏹 Request Body
```json
{
    "nickname" : "@꿍@루@"
}
```
|데이터|타입|설명|
|------|---|---|
| nickname | string |변경할 닉네임|


***


## 🛡 Response


### 🔵 success 

* 현재 닉네임과 동일한 경우 - 변경 실패
```JSON
{
    "status": 200,
    "success": false,
    "message": "현재와 같은 닉네임"
}
```

* 닉네임 변경 성공
```JSON
{
    "status": 200,
    "success": true,
    "message": "닉네임 수정 완료",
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