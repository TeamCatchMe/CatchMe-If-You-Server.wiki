|메소드|경로|뷰|설명|
|------|---|---|---|
|post|/maincard/create|main-card|캐릭터 생성하기|

<br>
![add-catchu - 2](https://user-images.githubusercontent.com/54793607/125955007-0104c058-671a-4742-b5c7-d35edda575d7.png)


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