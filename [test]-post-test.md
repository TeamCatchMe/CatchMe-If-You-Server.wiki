|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/buddy|main|버디 정보 조회|

<br>

[여기에는 해당 뷰 사진 올라감]


## 🏹 Request Header

```
{
    "Content-Type":"application/json"
    "jwt":"머시기뭐시기"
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
    "message": "버디 정보 조회 성공",
    "data": {
               "name": "버디",
               "age" : 9,
               "cute" : 100,
               "friend" : "최영재"
 
    }
}
```

|데이터|타입|설명|
|------|---|---|
| name | STRING |버디 이름 정보|
| age | INT |버디 나이 정보|
| cute |INT|버디 귀여움 수치|
| friend | STRING |버디 친구 이름 정보|


### 🔴 Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```