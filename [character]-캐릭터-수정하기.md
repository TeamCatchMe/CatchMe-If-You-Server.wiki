|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/character/edit|character|캐릭터 수정하기|

<br>

[여기에는 해당 뷰 사진 올라감]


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
