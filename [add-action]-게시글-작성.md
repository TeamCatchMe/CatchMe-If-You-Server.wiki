|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/activity/new|add-action|게시글 작성하기|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```JSON
{
    "Content-Type":"multipart/form-data"
    "token":"머시기뭐시기"
}
```


## 🏹 Request Body
```JSON
{
    "activityImage":asdad.jpeg,
    "activityContent":"알렉산더처럼 왕",
    "activityYear":2021,
    "activityMonth":07,
    "activityDay": 01,
    "characterIndex":7

}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "게시글 생성 성공"
}
```

### 🔴 Fail

* 서버 에러

```JSON
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```