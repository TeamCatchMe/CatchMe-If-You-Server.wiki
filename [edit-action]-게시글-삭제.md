|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/activity/delete|edit-action|게시글 삭제하기|

<br>

![activity_delete](https://user-images.githubusercontent.com/49263163/125510801-3fc64352-5e32-44bd-8a84-9b7a35fb293f.png)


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
    "characterIndex" : 4,
    "activityIndex" : 5
}
```

|데이터|타입|설명|
|:------:|:---:|:---:|
| characterIndex | int |캐릭터 인덱스|
| activityIndex |int |삭제할 활동 기록 인덱스|
***


## 🛡 Response


### 🔵 success 
* 게시글 삭제 성공
```JSON
{
    "status": 200,
    "success": true,
    "message": "게시글 삭제 성공",
}
```

* 삭제 성공 & 캐릭터 레벨 다운
```JSON
{
    "status": 222,
    "success": true,
    "message": "게시물 삭제 성공 && 캐릭터 레벨 다운"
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