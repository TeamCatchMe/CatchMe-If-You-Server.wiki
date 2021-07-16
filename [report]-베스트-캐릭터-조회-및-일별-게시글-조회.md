|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|report/:activityYear/:activityMonth|report|베스트 캐릭터 조회 및 일별 게시글 조회|

<br>
<img src="https://user-images.githubusercontent.com/54793607/125955963-3fe7eeab-e989-4bc7-bfb2-68bf0ad78cc0.png"/>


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
    "message": "월별 게시글 데이터 불러오기 성공",
    "data": {
        "characterName": "쌀 가져와야하는 해리",
        "characterIndex": 2,
        "characterImageIndex": 3,
        "characterLevel": 1,
        "catching": 4,
        "activitiesOfMonth": [
            {
                "activityIndex": 4,
                "activityYear": "2021",
                "activityMonth": "07",
                "activityDay": "09",
                "characterIndex": 1
            },
            {
                "activityIndex": 3,
                "activityYear": "2021",
                "activityMonth": "07",
                "activityDay": "11",
                "characterIndex": 1
            },..
        ],
        "characterIndexArr": [
            1,
            2,
            1,
            1,
            1,
            4,
            1,
            2
        ],
        "characterLevelArr": [
            1,
            1,
            1,
            2,
            1,
            1,
            1
        ]
    }
}
```

|데이터|타입|설명|
|------|---|---|
| characterName | String | 캐릭터 이름 |
| characterIndex | Number | 캐릭터 인덱스 |
| characterImageIndex | Number | 캐릭터 이미지 인덱스 |
| characterLevel | Number | 캐릭터 레벨 |
| catching | Number | 해당 캐릭터가 해당 월에 작성한 게시글 수 |
| activitiesOfMonth | Array | 해당 캐릭터가 해당 월에 작성한 게시글 |
| characterIndexArr | Array | 게시글이 있는 날의 게시글 수가 가장 높은 캐릭터의 인덱스 |
| characterLevelArr | Array | 캐릭터 인덱스 마다의 캐릭터 레벨 |

### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```