|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/report|report|베스트 캐릭터 조회 및 일별 게시글 조회|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```
{
    "token" : "token값"
}
```


## 🏹 Request Body
```
{
    "activityYear" : "YYYY", ex) 2021
    "activityMonth" : "MM" ex) 07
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
        "characterOfMonth": [
            {
                "activityIndex": 13,
                "activityContent": "테스트를224qwe12341244",
                "activityImage": "https://catchmeserver.s3.us-east-2.amazonaws.com/uploads/1626103421518_0%2A2N7lkafdkuhSLzrw.jpeg",
                "activityYear": "2021",
                "activityMonth": "07",
                "activityDay": "01",
                "characterIndex": 7
            }, ...
        ],
        "catching": 13,
        "activitiesOfMonth": [
            {
                "_id": "60e9c52bfc8fec0c01a942e2",
                "user_id": "60e5d3114f37e9b252c608be",
                "activityIndex": 8,
                "activityContent": "백예린, 이럴거면 그러지말지",
                "activityImage": "test",
                "activityYear": "2021",
                "activityMonth": "07",
                "activityDay": "01",
                "characterIndex": 1
            }, ... 
        ]
    }
}
```

|데이터|타입|설명|
|------|---|---|
| activityIndex | Number | 활동 인덱스 |
| activityContent | String | 활동 내용 |
| activityImage | String | 활동 사진 S3 링크 |
| activityYear | String | 활동 날짜 연 (YYYY) |
| activityMonth | String | 활동 날짜 월 (MM)|
| activityDay | String | 활동 날짜 일 (DD)|
| characterIndex | Number | 캐릭터 인덱스 |
| catching | Number | 해당 캐릭터의 당월 활동 수 (=캐칭) |



### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```