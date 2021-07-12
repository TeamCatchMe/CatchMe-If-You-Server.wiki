|메소드|경로|뷰|설명|
|------|---|---|---|
|post|/maincard/create|main-card|캐릭터 생성하기|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```
{
   "token" : "token값"
}
```


## 🏹 Request Body

```json
{
    "characterName" : "캐릭터 이름",
    "characterImageIndex" : 캐릭터 이미지 인덱스(종류) ex) 1,
    "characterPrivacy" : true/false
}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "캐릭터 생성 성공",
}
```

|데이터|타입|설명|
|------|---|---|
| | |  |




### 🔴 Fail
* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```