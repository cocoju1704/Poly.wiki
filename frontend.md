### 통신 흐름 다이어그램 
`backend_service.py`는 프론트엔드의 모든 API 요청을 전담하는 'API 클라이언트
  모듈'

```
+-----------------------------------+
    3 |  Streamlit Frontend      |                      |  FastAPI Backend
      |
    4 |--------------------------|
      |-----------------------------------|
    5 |                          |                      |
      |
    6 |  1. UI Event 발생        |                      |
      |
    7 | (버튼 클릭, 텍스트 입력) |                      |
      |
    8 |  (e.g., pages/login.py)  |                      |
      |
    9 |           |              |                      |
      |                                                                             
   10 |           v              |                      |
      |
   11 |  2. API 함수 호출        |  3. HTTP Request     |
      |
   12 | (backend_service.py)     | ———————————————————> | 4. API Endpoint 수신
      |
   13 |                          | (e.g., POST /login)  | (e.g., api/v1/user.py)
      |
   14 |                          |                      |          |
      |
   15 |                          |                      |          v
      |
   16 |                          |                      | 5. 내부 로직 처리
      |
   17 |                          |                      | (DB 조회, LangGraph 연동  등
      |
   18 |                          |                      |          |
      |
   19 |                          |                      |          v
      |
   20 |  8. UI 업데이트          |  7. HTTP Response    | 6. 결과 반환
      |
   21 | (결과 표시, 페이지 이동) | <——————————————————— | (e.g., JSON {token: ...}) 
      |
   22 |                          |                      |
      |
   23 +--------------------------+
      +-----------------------------------+
```

### 실제 예시: 로그인 흐름

   1. [Frontend] 사용자가 login.py 페이지에서 아이디/비밀번호를 입력하고 '로그인'
      버튼을 누릅니다.
   2. [Frontend] 버튼의 콜백 함수는 backend_service.py에 있는 login(username,
      password) 함수를 호출합니다.
   3. [Frontend -> Backend] backend_service.py는
      requests.post("http://127.0.0.1:8000/api/v1/user/login", json=...) 와 같은
      코드를 실행하여, 백엔드 서버로 HTTP POST 요청을 보냅니다.
   4. [Backend] FastAPI 서버는 app/api/v1/user.py에 정의된 /login 라우트(route)를
      찾아 해당 함수를 실행합니다.
   5. [Backend] 라우트 함수는 DB에서 사용자 정보를 검증하고, 성공 시 JWT(인증
      토큰)를 생성합니다.
   6. [Backend -> Frontend] FastAPI는 { "access_token": "...", "token_type":
      "bearer" } 와 같은 JSON 형태의 HTTP 응답을 프론트엔드로 보냅니다.
   7. [Frontend] backend_service.py는 이 응답을 받아 JSON 데이터를 파싱하여 토큰을
      추출하고, login.py로 반환합니다.
   8. [Frontend] login.py는 받은 토큰을 st.session_state에 저장하고, 채팅 페이지로
      이동시키는 등 UI를 업데이트합니다.

  채팅 기능 역시 마찬가지입니다. 사용자가 메시지를 보내면 backend_service.py가
  /api/v1/chat 엔드포인트로 요청을 보내고, 백엔드는 LangGraph 처리 결과를 받아 다시
  프론트엔드에 응답으로 보내주는 구조입니다. 여기서 중요한 점은, 로그인 후 모든
  요청에는 발급받은 JWT를 HTTP 헤더에 담아 보내야 서버가 "아, 이 사용자는 인증된
  사용자로구나"라고 인식할 수 있다는 것입니다.