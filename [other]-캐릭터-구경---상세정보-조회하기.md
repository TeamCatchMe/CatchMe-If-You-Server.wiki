|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/other/detail/:user_id/:characterIndex|other|캐릭터 구경하기 - 상세정보 조회하기|

<br>

<img src="https://user-images.githubusercontent.com/54793607/125955954-c9f1754a-784e-4967-90fa-4b558ee12749.png"/>


## 🏹 Request Header

```
{
    "token":"token값"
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
    "message": "구경하기 캐릭터 상세정보 가져오기 성공",
    "data": {
        "user_id": "60ed5733e7e5153a28c736c7",
        "characterName": "넷플이 너무 재밌는 넷플처돌이",
        "characterIndex": 2,
        "characterImageIndex": 1,
        "characterPrivacy": false,
        "characterLevel": 1,
        "characterBirth": "20210713115150",
        "activityCount": 0,
        "activity": [],
        "recentActivityTime": "20210713115150"
    }
}
```

|데이터|타입|설명|
|------|---|---|
| user_id | String | user_id 값 |
| characterName | String | 캐릭터 이름 |
| characterIndex | Number | 캐릭터 인덱스 |
| characterImageIndex | Number | 캐릭터 이미지 인덱스 |
| characterPrivacy | Boolean | 캐릭터 공개여부 (true: 비공개, false: 공개) |
| characterLevel | Number | 캐릭터 레벨 |
| characterBirth | String | 캐릭터 생성일 |
| activityCount | Number | 해당 캐릭터가 작성한 게시글 수 |
| activity | Array | 해당 캐릭터가 작성한 게시글 |
| recentActivityTime | String | 해당 캐릭터 최근 활동 시간 |



### 🔴 Fail

* 캐릭터 데이터가 없을 때

```
{
       "status": 400,
       "success": false,
       "message": "캐릭터 데이터가 존재 하지 않습니다.",
       "data": null,
}
```

* 서버 내부 오류

```
{
       "status": 500,
       "success": false,
       "message": "서버 내부 오류",
}
```