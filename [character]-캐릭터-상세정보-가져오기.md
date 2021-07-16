|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/character/:characterIndex|character|캐릭터 상세정보 가져오기|

<br>

<img src="https://user-images.githubusercontent.com/54793607/125955948-3c6272a6-13aa-4994-a2a4-8fac800684fe.png"/>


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
    "message": "캐릭터 상세정보 불러오기 성공",
    "data": {
        "character": {
            "characterName": "쌀 가져와야하는 해리",
            "characterIndex": 2,
            "characterImageIndex": 3,
            "characterPrivacy": true,
            "characterLevel": 1,
            "characterBirth": "20210713053538",
            "activityCount": 4,
            "activity": [
                {
                    "_id": "60ed2840d7f9f035a9885b85",
                    "activityIndex": 1,
                    "activityContent": "오늘은 준비한 쌀을 배달해야 해요.",
                    "activityImage": "https://catchmeserver.s3.us-east-2.amazonaws.com/uploads/1626155072275_1625503512932%20%281%29.jpeg",
                    "activityYear": "2021",
                    "activityMonth": "07",
                    "activityDay": "13"
                }, ...
            ],
            "recentActivityTime": "20210714053031"
        },
        "characterActivitiesCount": 4,
        "catchRate": 25
    }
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
| activityCount | Number | 캐릭터가 작성한 게시글 개수 |
| activity | Array | 캐릭터가 작성한 게시글 |
| recentActivityTime | String | 캐릭터가 마지막에 활동한 시간 |
| characterActivitiesCount | Number | 캐릭터가 작성한 게시글 수 |
| catchRate | Number | 캐릭터가 작성한 게시글의 비율 |



### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```