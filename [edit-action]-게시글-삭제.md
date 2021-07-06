|메소드|경로|뷰|설명|
|------|---|---|---|
|DELETE|/action/delete|edit-action|게시글 삭제하기|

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
    "message": "게시글 삭제 성공",
    "data": {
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