## UR1
||Method|URI|Feat|
|----|----|----|----|
|1|POST|/user/signup/|회원가입|
|2|POST|/user/signin/|로그인|
|3|POST|/user/signout/|로그아웃|
|4|POST|/user/confirmuser/:id|로그인 후, 비밀번호 변경 시, 현재 비밀번호 확인|
|5|POST|/user/changepassword/:id|로그인 후, 비밀번호 변경|
|6|POST|/user/changename/:id|로그인 후, 이름 변경|
|7|POST|/user/findpassword/stepone|로그인 전, 비밀번호 재설정 시, 비밀번호 찾기 질문 가져오기|
|8|POST|/user/findpassword/resetpassword|로그인 전, 비밀번호 재설정|

----
<br>

### 1. 회원가입
+ **URI**
```
POST /user/signup/
```

+ **시나리오**
  + DB에 이메일 중복 있는지 확인
  + 이름∙이메일∙비밀번호∙비밀번호찾기질문∙비밀번호찾기답 DB에 저장
  + 비밀번호는 암호화하여 저장

+ **Request**
```
{ name, email, password, type, password_answer }
```

+ **Response**
```
201:Created
{ "message" : "completely signed up" }

409:Conflict
{ "message" : "Already existed user" }
```
----
<br>

### 2. 로그인
+ **URI**
```
POST /user/signin/
```

+ **시나리오**
  + 소셜로그인인지 아닌지 확인
  + 이메일과 암호화된 비밀번호로 유저 확인하여 로그인

+ **Request**
```
{ email, password }
```

+ **Response**
```
200:OK
{ 
  "id" : "user_id",
  "email" : "user_email"
}

401:Unauthorized
{ "message" : "Invalid user" }
```
----
<br>

### 3. 로그아웃
+ **URI**
```
POST /user/signout/
```

+ **시나리오**
  + 세션만료, 로그인

+ **Request**
```
{ Authorization }
```

+ **Response**
```
200:OK
{ "message" : "successfully signed out" }
```