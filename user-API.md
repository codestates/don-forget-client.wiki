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
