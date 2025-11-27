### Frontend & Core Connections Architecture

  이 문서는 프로젝트의 프론트엔드 아키텍처와 백엔드 핵심 서비스(인증, LangGraph)와의
  연동 구조를 설명합니다.

####  1. 전체 아키텍처 개요 (High-Level View)

  본 프로젝트는 사용자 인터페이스, 비즈니스 로직, AI 엔진이 명확하게 분리된 3-Tier  
  아키텍처를 따릅니다.

   1. Presentation Layer (Frontend):
       * Streamlit으로 구축되었으며, 사용자와의 모든 상호작용을 담당합니다.
       * app/frontend/ 디렉터리에 위치합니다.

   2. Application Layer (Backend):
       * FastAPI로 구축된 API 서버입니다.
       * 사용자 인증, 데이터베이스 통신, LangGraph 파이프라인 호출 등 핵심 비즈니스
         로직을 처리합니다.
       * app/api/, app/auth.py, app/dao/ 등에 관련 코드가 있습니다.

   3. AI Core Layer (Language Model Engine):
       * LangGraph를 사용하여 복잡한 LLM 워크플로우를 관리합니다.
       * 사용자 쿼리 분석, 정보 검색, 최종 답변 생성 등의 AI 로직을 수행합니다.
       * app/langgraph/ 디렉터리에 위치합니다.

  이러한 분리 구조는 각 파트의 독립적인 개발과 유지보수를 용이하게 합니다.

####  2. 프론트엔드 상세 아키텍처 (`app/frontend/`)

  프론트엔드는 Streamlit의 멀티페이지 앱 기능을 기반으로, 재사용 가능한 컴포넌트와
  명확한 관심사 분리(Separation of Concerns)를 통해 설계되었습니다.

   * `app.py` (메인 진입점):
       * Streamlit 앱의 시작점입니다.
       * 전역적인 설정(페이지 타이틀, 아이콘 등)과 세션 상태 초기화를 담당합니다.

   * `src/pages/` (페이지 컴포넌트):
       * 각 페이지(login.py, chat.py, my_page.py)는 독립적인 Streamlit 스크립트로
         구성됩니다.
       * 사용자 인증 상태에 따라 특정 페이지 접근을 제어하는 로직이 포함되어
         있습니다. (예: session_manager를 통해 로그인 여부 확인)

   * `src/backend_service.py` (API 통신 계층):
       * 프론트엔드와 백엔드를 잇는 가장 중요한 브릿지 역할을 합니다.
       * requests 또는 httpx 같은 라이브러리를 사용하여 FastAPI 엔드포인트(로그인,
         회원가입, 챗봇 응답 등)를 호출하는 함수들을 모아놓은 모듈입니다.
       * 이를 통해 UI 코드(pages/, widgets/)에서 API 통신 로직을 완전히 분리하여
         코드의 가독성과 재사용성을 높입니다.

   * `src/utils/session_manager.py` (세션 및 상태 관리):
       * Streamlit의 st.session_state를 효과적으로 관리하기 위한 래퍼(Wrapper)      
         모듈입니다.
       * 사용자의 로그인 상태, 인증 토큰(JWT), 사용자 정보 등을 세션에 저장하고     
         조회하는 역할을 합니다.
       * 페이지 이동 시에도 상태가 유지되도록 하여 인증 플로우의 핵심을 담당합니다. 

   * `src/widgets/` (재사용 UI 컴포넌트):
       * 사이드바(sidebar.py), 인증 위젯(auth_widgets.py), 정책 카드(policy_card.py)
         등 여러 페이지에서 공통으로 사용되는 UI 요소들을 모듈화했습니다.

   * `styles/` 및 `templates/` (커스텀 UI/UX):
       * 기본 Streamlit 위젯을 넘어선 맞춤형 디자인을 위해 CSS 파일(custom.css 등)과
         HTML 템플릿(policy_card.html 등)을 사용합니다.
       * st.markdown(unsafe_allow_html=True)와 파일 로더 유틸리티를 결합하여
         동적이고 미려한 UI를 구현합니다.

####  3. 핵심 기능 연동 흐름 (Integration Flow)

  A. 사용자 인증 (Login/Signup) 흐름

   1. [Frontend] 사용자가 login.py 페이지에서 아이디와 비밀번호를 입력합니다.
   2. [Frontend] auth_widgets.py의 로그인 버튼 클릭 시 backend_service.py에 정의된
      login_user() 함수를 호출합니다.
   3. [API Call] backend_service.py는 FastAPI 서버의 POST /api/v1/user/login
      엔드포인트로 HTTP 요청을 보냅니다.
   4. [Backend] app/api/v1/user.py가 요청을 받아 app/auth.py의 인증 로직을
      실행합니다.
   5. [Backend/DB] app/auth.py는 app/dao/db_user_utils.py를 통해 데이터베이스에서
      사용자 정보를 조회하고 비밀번호를 검증합니다.
   6. [Backend] 인증 성공 시, JWT(JSON Web Token)를 생성하여 API 응답으로
      반환합니다.
   7. [Frontend] backend_service.py가 토큰을 수신하면, session_manager.py를 통해
      st.session_state에 토큰과 로그인 상태를 저장합니다.
   8. [Frontend] 사용자는 chat.py와 같은 로그인 전용 페이지로 리디렉션됩니다.

  B. LangGraph 채팅 연동 흐름

   1. [Frontend] 사용자가 chat.py 페이지의 입력창에 메시지를 입력하고 전송합니다.
   2. [Frontend] 해당 메시지는 backend_service.py에 정의된 get_chat_response()와
      같은 함수로 전달됩니다. 이 때, session_manager를 통해 가져온 인증 토큰을 HTTP
      헤더에 포함시킵니다.
   3. [API Call] backend_service.py는 FastAPI 서버의 POST /api/v1/chat 엔드포인트로
      메시지와 인증 토큰을 포함한 요청을 보냅니다.
   4. [Backend] app/api/v1/chat.py는 인증 미들웨어를 통해 토큰을 검증하고, 유효한
      경우 요청을 처리합니다.
   5. [Backend/AI] chat.py API는 수신된 메시지를 app/langgraph/에 정의된 LangGraph
      파이프라인의 진입점(entry point)으로 전달합니다.
   6. [AI Core] LangGraph는 query_router, policy_retriever, llm_answer_creator 등
      정의된 노드(Node)들을 순차적/조건부로 실행하여 최종 답변을 생성합니다.
   7. [Backend] LangGraph에서 생성된 답변은 다시 chat.py API로 반환되고, 최종적으로
      프론트엔드에 HTTP 응답으로 전송됩니다.
   8. [Frontend] chat.py 페이지는 backend_service.py를 통해 받은 답변을 채팅 UI에
      표시합니다.