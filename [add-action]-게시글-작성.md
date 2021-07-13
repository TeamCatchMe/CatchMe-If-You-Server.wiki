|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/activity/new|add-action|게시글 작성하기|

<br>

![add-action](https://user-images.githubusercontent.com/49263163/125482874-81edc086-d6cf-4326-94dc-70755c68956f.png)

## 🏹 Request Header

```json
{
    "Content-Type":"multipart/form-data"
    "token":"머시기뭐시기"
}
```


## 🏹 Request Body
```json
{
    "activityImage":asdad.jpeg,
    "activityContent":"알렉산더처럼 왕",
    "activityYear":2021,
    "activityMonth":07,
    "activityDay": 01,
    "characterIndex":7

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

***


## 🛡 Response


### 🔵 success 
* 게시글 생성 성공
```JSON
{
    "status": 200,
    "success": true,
    "message": "게시글 생성 성공"
}
```
* 게시글 생성 성공 및 레벨업 
```JSON
{
    "status": 200,
    "success": true,
    "message": "게시글 생성 성공 & 캐릭터 레벨 업"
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