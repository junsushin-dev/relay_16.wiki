## 담당 팀원
- J143 이석현
- J105 신준수

## 구현 내용  
- login.html을 통해서 제출된 POST 메시지를 검증
  - DB상에 저장된 유저의 ID / PW 와 검증
  - api 호출 경로: /api/login/signin 에 POST 메시지
    - POST 메시지 body 형식: {"user_id": "jk", "user_pwd": "relay16"}
    - 리턴되는 메시지 형식: "발급된토큰"

- ID / PW가 일치할 경우 jwt 토큰 발급 (user_id와 secret key를 이용)
  - 발급된 토큰은 client의 cookie에 저장됨

- cookie에 저장된 토큰을 이용하여 main.html 페이지에서 유저의 닉네임을 표시
  - 토큰을 decoding 할 경우 sign 시에 사용한 user_id를 추출 가능
  - user_id를 이용하여 DB의 users table에 Query 하여 유저정보 수령
  - api 호출 경로: /api/login/getUser 에 GET 메시지
    - GET 메시지 body 형식: 없음 (cookie의 토큰 자동 전송)
    - 리턴되는 메시지 형식: {"nickname": "김정"}

## 사용된 기술  
- jsonwebtoken: json 기반 토큰 발급 라이브러리
- sequelize: DB 호출