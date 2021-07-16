|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/character/edit|character|캐릭터 수정하기|

<br>
<img src="https://user-images.githubusercontent.com/54793607/125955952-3e65ac9d-03db-43fc-ac5a-a7e56f425c7c.png"/>


## 🏹 Request Header

```
{
    "token":"token값"
}
```


## 🏹 Request Body
```
{
    "characterIndex" : 2,
    "characterName" : "뒷정리를 잘 안하는 누누씨",
    "characterPrivacy" : true
}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "캐릭터 수정 성공"
}
```

|데이터|타입|설명|
|------|---|---|
| | ||



### 🔴 Fail

* 캐릭터 인덱스 입력 오류

```
{
    "status": 400,
    "success": false,
    "message": "실패 - 존재하지 않는 캐릭터 인덱스 입력"
}
```

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류"
}
```
