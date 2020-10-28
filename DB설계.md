## Schema

![](https://i.imgur.com/Voobj8j.png)

### Schema Description

 + user : 사용자들의 기본적인 정보들을 담고 있는 DB입니다. 비밀번호는 암호화 저장을 합니다.
 + schedule : 사용자가 기록한 스케줄을 정리해 놓은 DB입니다.
 + event_type : 경조사 기록에 필요한 생일, 결혼식 등을 기록하는 타입을 정리한 DB입니다.
 + gift_review : 사용자들이 don-forget 선물 검색 후 상품 클릭 조회수를 기록하는 DB입니다.
 + password_quetion : 비밀번호가 기억이 안나 로그인 못할 경우, 기존 정해놓은 비밀번호 찾기 질문을 주어 새로운 비밀번호를 만들기 위해 필요한 DB입니다.