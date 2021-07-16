
## 📍BaseURL: http://52.14.194.163:5000 
<br>

![00 banner](https://user-images.githubusercontent.com/49263163/124420354-4e1a9880-dd9a-11eb-823f-d9a89b4a979b.png)



### **📌 API 목록**
***




### **login** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----: | :-----:  | :-----:  | :-----:  |:-----:  |
| POST | [로그인하기](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Blogin%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8) | 최영재 | /user/login |✅|



<br>

### **signup** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----:  |  :-----:  | :-----:  | :-----:  |:-----:  |
| POST | [이메일 중복 체크](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bsignup%5D-%EC%9D%B4%EB%A9%94%EC%9D%BC-%EC%A4%91%EB%B3%B5-%EC%B2%B4%ED%81%AC) | 최영재 | /user/emailcheck |✅|
| POST | [회원가입](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bsignup%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) | 최영재 | /user/signup |✅|


<br>

### **main** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----:  |  :-----:  | :-----:  | :-----:  |:-----:  |
| GET | [캐릭터 정보 가져오기](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bmain%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EC%A0%95%EB%B3%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0) | 최영재 | /main |✅|


<br>

### **add-action** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----:  |  :-----:  | :-----:  | :-----:  |:-----:  |
| POST | [게시글 작성](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Badd-action%5D-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%9E%91%EC%84%B1) | 최영재 | /activity/new |✅|


<br>

### **character** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----: |  :-----: | :-----: | :-----: |:-----:  |
| GET | [캐릭터 상세 정보 가져오기](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bcharacter%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EC%83%81%EC%84%B8%EC%A0%95%EB%B3%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0) | 권세훈 | /character/:characterIndex |✅|
| POST | [캐릭터 수정하기](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bcharacter%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0) | 권세훈 | /character/edit |✅|

<br>

### **edit-action** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----: |  :-----: | :-----: | :-----: |:-----:  |
| POST | [게시글 수정](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bedit-action%5D-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%88%98%EC%A0%95) | 최영재 | /activity/edit | ✅ |
| POST | [게시글 삭제](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bedit-action%5D-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%82%AD%EC%A0%9C) | 최영재 | /activity/delete | ✅ |


<br>

### **main-card** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----: |  :-----: | :-----: | :-----: |:-----:  |
| GET | [캐릭터 목록 가져오기 - 기본(최근활동순)](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bmain-card%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EB%AA%A9%EB%A1%9D-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0---%EA%B8%B0%EB%B3%B8(%EC%B5%9C%EA%B7%BC%ED%99%9C%EB%8F%99%EC%88%9C)) | 권세훈 | /maincard |✅|
| GET | [캐릭터 목록 가져오기 - 최다활동순](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bmain-card%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EB%AA%A9%EB%A1%9D-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0---%EC%B5%9C%EB%8B%A4%ED%99%9C%EB%8F%99%EC%88%9C) | 권세훈 | /maincard/most |✅|
| GET | [캐릭터 목록 가져오기 - 최근생성순](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bmain-card%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EB%AA%A9%EB%A1%9D-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0---%EC%B5%9C%EA%B7%BC%EC%83%9D%EC%84%B1%EC%88%9C) | 권세훈 | /maincard/recent |✅|
| POST | [캐릭터 생성하기](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bmain-card%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0) | 권세훈 | /maincard/create |✅|
<br> 

### **report** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----: |  :-----: | :-----: | :-----: |:-----:  |
| GET | [베스트 캐릭터 조회 및 일별 게시글 조회](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Breport%5D-%EB%B2%A0%EC%8A%A4%ED%8A%B8-%EC%BA%90%EB%A6%AD%ED%84%B0-%EC%A1%B0%ED%9A%8C-%EB%B0%8F-%EC%9D%BC%EB%B3%84-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%A1%B0%ED%9A%8C) | 권세훈 | /report/:activityYear/:activityMonth |✅|

<br>

### **other** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----: |  :-----: | :-----: | :-----: |:-----:  |
| GET | [구경하기](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bother%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EA%B5%AC%EA%B2%BD%ED%95%98%EA%B8%B0) | 권세훈 | /other |✅|
| GET | [구경하기 캐릭터 상세정보 조회](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bother%5D-%EC%BA%90%EB%A6%AD%ED%84%B0-%EA%B5%AC%EA%B2%BD---%EC%83%81%EC%84%B8%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | 권세훈 | /other/detail/:user_id/:characterIndex |✅|

<br>

### **setting** 
| Method | 기능 | 담당자 | URL  | 완성 |
| :-----: |  :-----: | :-----: | :-----: |:-----:  |
| POST | [닉네임 변경](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bsetting%5D-%EB%8B%89%EB%84%A4%EC%9E%84-%EB%B3%80%EA%B2%BD) | 최영재 | /setting/nickname | ✅ |
| POST | [비밀번호 변경](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bsetting%5D-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EB%B3%80%EA%B2%BD) | 최영재 | /setting/password | ✅ |
| POST | [현재 비밀번호 체크](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bsetting%5D-현재-비밀번호-체크) | 최영재 | /setting/passwordcheck | ✅ |
| POST | [회원 탈퇴](https://github.com/TeamCatchMe/CatchMe-If-You-Server/wiki/%5Bsetting%5D-%ED%9A%8C%EC%9B%90-%ED%83%88%ED%87%B4) | 최영재 | /setting/withdraw | ✅ |


<br>