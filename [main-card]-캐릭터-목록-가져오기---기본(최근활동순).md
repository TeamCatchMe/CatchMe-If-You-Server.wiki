|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/maincard|main-card|캐릭터 목록 가져오기 - 기본(최근활동순)|

<br>

<img src="https://user-images.githubusercontent.com/54793607/125955958-1eedf199-b273-4ec3-9bac-c2e48022b682.png"/>


## 🏹 Request Header

```
{
    "token" : "token값"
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
    "message": "최근활동순 캐릭터 목록 가져오기 성공",
    "data": [
        {
            "characterName": "16도로 고정된 에어컨",
            "characterIndex": 9,
            "characterImageIndex": 2,
            "characterPrivacy": true,
            "characterLevel": 1,
            "characterBirth": "20210713012228",
            "recentActivityTime": "20210713024557",
            "activityCount": 3
        }, ...
}
```

|데이터|타입|설명|
|------|---|---|
| characterName | String | 캐릭터 이름 |
| characterIndex | Number | 캐릭터 인덱스 |
| characterImageIndex | Number | 캐릭터 이미지 인덱스(종류) |
| characterPrivacy | Boolean | 캐릭터 공개여부 |
| characterLevel | Number | 캐릭터 레벨 |
| characterBirth | String | 캐릭터 생성일 |
| recentActivityTime | String | 캐릭터 활동일 |
| activityCount | Number | 캐릭터가 작성한 게시글 개수 |




### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```