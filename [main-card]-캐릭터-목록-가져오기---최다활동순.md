|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/maincard/most|main-card|캐릭터 목록 가져오기 - 최다활동순|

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
}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "최근생성순 캐릭터 목록 가져오기 성공",
    "data": {
        "recent_characters": [
            {
                "_id": "60e83d3dc39f6e6c08e76374",
                "user_id": "60e5d3114f37e9b252c608be",
                "character": [
                    {
                        "_id": "60e83d3dc39f6e6c08e76375",
                        "characterName": "다섯번째 친구",
                        "characterIndex": 6,
                        "characterImageIndex": 2,
                        "characterPrivacy": true,
                        "characterLevel": 1,
                        "characterBirth": "20210709211245",
                        "activity": []
                    }
                ]
            },
            {
                "_id": "60e83d38c39f6e6c08e7636f",
                "user_id": "60e5d3114f37e9b252c608be",
                "character": [
                    {
                        "_id": "60e83d38c39f6e6c08e76370",
                        "characterName": "네번째 친구",
                        "characterIndex": 5,
                        "characterImageIndex": 2,
                        "characterPrivacy": true,
                        "characterLevel": 1,
                        "characterBirth": "20210709211240",
                        "activity": []
                    }
                ]
            }, ... (생략)
        ]
    }
}
```

|데이터|타입|설명|
|------|---|---|
| status | Number | 응답 코드 |
| success | Boolean | 성공 여부 |
| message | String | 서버 응답 메세지 |
| _id | String | 객체마다의 id값 (무시) |
| characterName | String | 캐릭터 이름 |
| characterIndex | Number | 캐릭터 인덱스 (생성시마다 1씩 증가) |
| characterImageIndex | Number | 캐릭터 종류 |
| characterPrivacy | Boolean | 캐릭터 공개여부 |
| characterLevel | Number | 캐릭터 레벨 |
| activity | 추가예정 | 해당 캐릭터가 작성했던 게시글이 여기로 들어갑니다 |



### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```