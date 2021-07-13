|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/main|main|캐릭터 정보 가져오기|

<br>

![main](https://user-images.githubusercontent.com/49263163/125482898-da39c168-8e00-48c5-b5b0-1e44702d7210.png)


## 🏹 Request Header

```JSON
{
    "Content-Type":"application/json"
    "token":"뭐시기뭐시기"
}
```


## 🏹 Request Body
```
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "메인 캐릭터 조회 성공",
    "data": [
        {
            "characterName": "피쳐링하는 다이나믹듀오",
            "characterIndex": 7,
            "characterImageIndex": 2,
            "characterLevel": 1,
            "activityCount": 9,
            "countPercentage": 69
        },
        {
            "characterName": "발레리노 부르는 리쌍",
            "characterIndex": 8,
            "characterImageIndex": 2,
            "characterLevel": 1,
            "activityCount": 4,
            "countPercentage": 30
        }
    ]
}
```

|데이터|타입|설명|
|------|---|---|
| characterName | String |캐릭터의 이름|
| characterIndex | Int|캐릭터 인덱스|
| characterImageIndex |Int |캐릭터 이미지|
| characterLevel |Int |캐릭터 레벨|
| activityCount |Int |활동 리포트에 들어갈 캐릭터 총 활동 수|
| countPercentage | Int |활동 리포트에 들어갈 전체중 해당 캐릭터의 활동 퍼센트|





### 🔴 Fail

* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```