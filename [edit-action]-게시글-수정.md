|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/activity/edit|edit-action|게시글 수정하기|

<br>

![edit-action](https://user-images.githubusercontent.com/49263163/125482884-8855724c-b38d-4c96-a7bd-fed93abd42d9.png)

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
    "activityImage":abcde.jpeg,
    "activityContent":"알렉산더처럼 왕",
    "activityYear":"2021",
    "activityMonth":"07",
    "activityDay": "01",
    "characterIndex":7,
    "activityIndex":5
}
```


|데이터|타입|설명|
|:------:|:---:|:---:|
| activityImage | image|수정할 활동 기록 이미지|
| activityContent | string|수정할 활동 내용|
| activityYear | string |수정할 활동 기록 년|
| activityMonth | string |수정할 활동 기록 월|
| activityDay | string |수정할 활동 기록 일|
| characterIndex | int|수정할 활동 캐릭터 인덱스|
| activityIndex | int|수정할 활동 기록 인덱스|



***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "게시글 수정 성공"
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