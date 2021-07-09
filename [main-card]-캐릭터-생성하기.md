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
    "characterImageIndex" : 캐릭터 종류 인덱스 (ex 1),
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
    "data": {
        "createdCharacter": {
            "_id": "60e8414be8348a743b34fdbb",
            "user_id": "60e5d3114f37e9b252c608be",
            "character": [
                {
                    "_id": "60e8414be8348a743b34fdbc",
                    "characterName": "여섯번째 친구",
                    "characterIndex": 7,
                    "characterImageIndex": 2,
                    "characterPrivacy": true,
                    "characterLevel": 1,
                    "characterBirth": "20210709213003",
                    "activity": []
                }
            ]
        }
    }
}
```

|데이터|타입|설명|
|------|---|---|
| user_id | String | 로그인 한 유저의 id 값 |
| characterName | String | 생성된 캐릭터 이름 |
| characterIndex | Number | 생성된 캐릭터 인덱스 |
| characterImageIndex | Number | 생성된 캐릭터 종류 인덱스 |
| characterPrivacy | Boolean | 생성된 캐릭터 공개여부 |
| characterLevel | Number | 생성된 캐릭터 레벨 (생성시에는 1이 default|
| characterBirth | String | 캐릭터 생성시간 (YYMMDDHHmmss) |
| activity | 추가예정 | 생성시에는 빈 리스트 |



### 🔴 Fail
* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```