|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/activity/add|add-action|게시글 작성하기|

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
    "date":"2021.07.06",
    "content":"오늘은 신나게 놀았어요.",
    "image":"asdad.jpeg"

}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "게시글 작성 성공",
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