### DB
- table 2개 (users, interests)
- PK, FK 이용

### 회원 가입
- 기본적으로 _UserRestController -- UserService -- UserRepository -- DB_ layer로 구성
- JoinRequest(@RequestBody와 매칭되는 부분), JoinResult(user와 interests로 구성)
- `User` 에서 우선은 `seq` 를 제외한 나머지 모든 변수의 타입은 String

### 로그인
- `AuthenticationRequest` 를 통해 요청에 매칭
- 로그인에 성공하면 session에 key : userId, value : user 하여 보내줌.
- 유저 정보 요청시 url에 포함된 userId를 통해 세션에서 user 객체를 가져오고, DB에서 id로 찾은 유저객체와 같다면 유저 정보 조회를 가능토록 함

### 테스트
- Service 중심
- 포스트맨 이용


### 개방형 API
- 응답 데이터는 Json으로
- [swagger](https://signup11.herokuapp.com/swagger-ui.html) 에서 API에 대한 정보를 확인할 수 있음.
- `https://signup11.herokuapp.com/api/email/{email}` email 부분에 `test@gmail.com` 넣었을 때, 아래와 같은 결과를 얻을 수 있음.
- `{"success": true, "response": true, "error": null}
   `
   
