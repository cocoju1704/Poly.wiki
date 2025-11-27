# DB + 메모리 포함 전체 flowchart

# 메인 파이프라인

## 설계 원칙

1. **서로 다른 작업은 서로 다른 노드로 분리(LangGraph 기본 원칙)**
    1. 디버깅 및 분석 시 용이
2. **단, 한 번의 LLM 호출로 해결이 가능한 다른 두 작업은 하나의 노드로 통합**
    1. 수행 시간 및 LLM 토큰 절약
3. **가정: 모든 정상적인 유저 입력은 정보 입력/정책 요청/복합 입력 중 하나이다.**

## 핵심 단계별 역할 요약

| 단계 | **노드** | LLM | 주요 기능 |
| --- | --- | --- | --- |
| 1 | **🎥session_orchestrator** | X | 세션 생성/삭제 |
| 2 | **🎮query_router** | GPT-4o | [유저 정보 추출]/[사용]/[정책 RAG] 필요여부 판단해서 각각 태그 부여 |
| 3 | **💉info_extractor** | GPT-4o | 쿼리에서 유저 정보 추출 및 제거 |
| 4 | **🏗️user_context_node** | X | user 정보 조립/기존 메시지 조립 |
| 5 | **🔎policy_retriever** | GPT-4o | 유저 정보 + 쿼리 기반 정책 검색 |
| 6 | **🔠llm_answer_creator** | Gemini-2.0-flash | 회수된 정책 리스트 내에서 collection 기반 top-k개 정책으로 답변 생성 |
| 7 | 💾**persist_pipeline** | BGE-M3-KO | 메모리상의 정보를 데이터베이스에 업로드하여 장기 기억 |

## 🎥Session_Orchestrator(세션 관리자)

- 세션 생성/불러오기/삭제
- 유저가 저장 요청 시 persist_pipeline 발동

## 🎮Query_Router(라우터)

- 유저 쿼리를 분석해 종류를 구분 후 이에 맞게 태그 부여

### 태그 종류

| 이름 | 설명 | 작용 효과 |
| --- | --- | --- |
| **save_info** | 저장할 유저 정보가 존재하는 쿼리인가? | False 시 info_extractor 스킵 |
| **use_info** | 답변 생성 시 유저 정보가 사용되어야하는 쿼리인가? | False 시 llm_answer_creator에서 유저 정보 미사용 |
| **use_rag** | 답변 생성 시 정책 RAG가 필요한 쿼리인가? | False 시 policy_retriever 스킵 |

|<img width="828" height="414" alt="image (6)" src="https://github.com/user-attachments/assets/f6d4ac1e-82e6-49e7-a90b-08fa617db298" />|<img width="825" height="408" alt="image (1)" src="https://github.com/user-attachments/assets/77480d74-91f6-4af8-9ed7-aea0ae73b530" />|
| --- | --- |
## Info_Extractor(정보 추출기)

- 유저 쿼리에서 정보를 포함한 부분을 추출 및 제거해 정책 요청만 남긴다.
    - 이유: RAG 입력 쿼리 종류를 “정책 요청” 쿼리로 통일하기 위해서
    - 정책 요청이 “자기 맞춤형 정책 요청”인 경우, 이를 synthetic query로 변환
- 유저 정보는 각각 종류에 따라 Profile/Collection에 저장


|<img width="652" height="397" alt="image (2)" src="https://github.com/user-attachments/assets/ef6681a1-a9f7-4cf8-a67a-59930a716039" />|<img width="840" height="428" alt="image (3)" src="https://github.com/user-attachments/assets/d7db8e9e-9f01-4698-9f56-33b407989970" />|
| --- | --- |


## User_Context_Node(컨텍스트 조립기)

- DB Profile + 메모리 Profile 병합 및 자연어 변환
- rolling_summary(이전 대화내역 요약) 업데이

## Policy_Retriever(정책 검색기)

- 총 5단계를 통해 정책 retrieve

| 단계 | 설계 이유 | 사용 데이터 |
| --- | --- | --- |
| **지역 기반 하드 필터링** | 자신의 거주구 외 정책은 어차피 대상이 아니기 때문 | profile_region |
| **Rule-Based 필터링** | profile 정보는 AND 형태로 지원자격에 존재. 따라서 조건 검사로 해당하지 않는 정책 제외 | region 외 다른 프로필. 해당 조건 없으면 스킵 |
| **Vector Search** | 쿼리의 내용이 보통 정책 제목에 나와있음 | 쿼리 vs 정책 제목 임베딩 |
| **BM25 Re-Ranking** | collection 정보는 or 형태로 지원자격에 존재. 따라서 BM25로 키워드 많이 존재할수록 고평가 | collection |
| **Hybrid Score** | 유사도 + BM25로 최종 점수 |  |

## LLM_Answer_Creator(답변 생성기)

- policy_retriever에서 검색된 정책들 기반으로 답변에 사용될 최종 정책 선정
- 유저 정보 + 컨텍스트 + 정책 RAG로 답변 생성

# 데이터베이스 & 메모리 구조

|<img width="625" height="976" alt="image (4)" src="https://github.com/user-attachments/assets/ba124afd-73a6-4070-849e-6731de81f55b" />|<img width="320" height="691" alt="image (5)" src="https://github.com/user-attachments/assets/bbcec713-965a-42ee-9465-16d0ab3b18ba" />|
| --- | --- |

## 데이터베이스

### 유저 정보 관련

| 이름 | 설명 | 저장 형식 | 저장 방식 |
| --- | --- | --- | --- |
| Profile | 필드별로 입력 형식이 정해져있는 정적 데이터 | 나이/성별/지역/소득분위/건강보험/기초수급/요양등급/임신여부 | update |
| Collections | 이벤트성 정보 | False 시 llm_answer_creator에서 유저 정보 미사용 | upsert |

### 정책 관련

**정책 필드**

| **이름** | 설명 | 추출방식 |
| --- | --- | --- |
| **id** | 고유 정책번호 | 순차적 부여 |
| **title** | 제목 | LLM 요약 |
| **requirements** | 자격요건 | LLM 요약 |
| **benefits** | 혜택 내용 | LLM 요약 |
| **raw_text** | 문서 원문 전체 | 크롤링 |
| **url** | 문서 링크 | 크롤링 |
| **policy_id** | 동일 정책 id | 상위 문서 없으면 id와 동일.
 있으면 상위 문서의 id |
| **region** | 지역 | url 기반 추출 |
| **sitename** | 사이트명 | url 기반 추출 |
| **weight** | 우선도 | region 기반 |
| **eval_target** | 자격요건 요약 점수 | LLM 평가 |
| **eval_content** | 혜택 요약 점수 | LLM 평가 |
| **llm_reinforced** | LLM 보강된 문서 | dbreinforcer가 부여 |
| **llm_sources** | 보강에 사용된 문서들 |  |

**정책 임베딩**

| **이름** | 설명 |
| --- | --- |
| **id** | 데이터 고유번호 |
| **doc_id** | 원본 문서번호 |
| **field** | 제목/자격/혜택 중 어느 필드 임베딩인지 |
| **embedding** | 실제 임베딩 벡터값 |

### 세션 관련

| **이름** | 설명 | 저장 형식 |
| --- | --- | --- |
| **conversation** | 이전 세션 대화 요약 | 텍스트 |
| **conversation_embedding** | 요약의 임베딩. 현 세션에서 이전 대화 내용 참고 시 사용 | 임베딩 |
| **messages** | 여태까지 대화 내용 전체 저장. 사용되지는 않고 로그 보관용 | 텍스트 |

## 메모리(=State)

| **이름** | 설명 | 작용 효과 |
| --- | --- | --- |
| **Ephemeral_Profile** | 현재 쿼리에서 추출된 Profile | DB에 저장된 Profile과 충돌 비교 |
| **Collection_L0** | 현재 쿼리에서 추출된 Collections | BM25 ReRanking시 가중치 높음 |
| **Collection_L1** | 이전 대화에서 추출된 Collections | BM25 ReRanking시 가중치 중간 |
| **Collection_L2** | DB에서 불러온 Collections. | BM25 ReRanking시 가중치 낮음 |
| **Profile_summary** | 메모리 Profile & DB Profile Merge 후 문장형으로 가공 | 답변 생성기에서 문장형 입력이 더 높은 정확도를 보장 |
| **rolling_summary** | 요약된 이전 대화내용 | 15턴 이후 대화내역 요약 |
| **Rag_Snippets** | RAG로 가져온 정책 리스트 | LLM이 Rerank시 사용 |
| **Search Text** | 유저 정보 + 이전 대화 + 현재 쿼리 | LLM 답변 생성 시 사용 |
| **save_info** | 추출할 정보가 있는 쿼리인지 | 라우터에서 부여 |
| **use_info** | 답변 생성 시 유저 정보를 사용해야 하는 쿼리인지 | 라우터에서 부여 |
| **use_rag** | 답변 생성 시 RAG 결과를 사용해야 하는 쿼리인지 | 라우터에서 부여 |