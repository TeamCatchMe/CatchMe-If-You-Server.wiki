|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/test|test|test용 get 요청|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```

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
    "message": "test 조회 성공",
    "data": [
              {
               "hello": "안녕하세요",
               "image" : "http://imgurl.jpeg",
               "message" : "성공"
              },
{
               "hello": "안녕하세요",
               "image" : "http://imgurl.jpeg",
               "message" : "성공"
              },
{
               "hello": "안녕하세요",
               "image" : "http://imgurl.jpeg",
               "message" : null
              },
]
}
```

|데이터|타입|설명|
|------|---|---|
| hello | STRING |그냥 string |
| image | STRING |테스트용 image url|
| message | STRING |그냥 string|

마지막 data의 message는 null 값을 넣어뒀음

### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```