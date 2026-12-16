## 서관우

### 근거 있는 답을 내는 AI 서비스를 만듭니다.

LLM이 그럴듯하게 지어내지 않도록, **데이터에서 직접 계산하고 근거를 함께 보여주는 구조**를 고민합니다.
가천대학교 소프트웨어학과 · 4학년 진학 예정

<br>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
</p>

<br>

### 지금 하고 있는 것

- **보험사기 조사 지원 AI 도구** — 조사 워크벤치 화면을 계속 개선하고 있습니다.
- **데이콘 HUMAN IN THE LOOP 해커톤** — 1인 참가 (2026.12 – 2027.01)

<br>

### 프로젝트

#### [보험사기 조사 지원 AI 도구](https://github.com/p-project-team4/insurance-agent)
`2026.11 –` 진행 중 · 팀 4인 · 프론트엔드 담당

조사 담당자가 자연어로 질문하면 **조회 결과와 그 근거**를 함께 보여주는 도구.
AI는 판단하지 않고, 조사자가 검증할 수 있는 근거를 정리하는 데 집중했습니다.
- Streamlit 조사 워크벤치 화면 설계·구현 (질의 카드, 근거 패널, 조회 이력)
- 회신 보고서 초안 자동 생성, 다음 질문 추천, 오류 유형별 안내
- Issue → 브랜치 → PR → 리뷰 흐름으로 협업, pytest로 화면 로직 테스트

`Streamlit` `Python` `pytest`

#### [학원 평가 도우미](https://github.com/640woo-cloud/academy-agent)
`2026.11` 개인 · Streamlit Community Cloud 배포

시험지와 OMR을 올리면 자동 채점하고, 결과를 챗봇으로 물어볼 수 있는 웹 서비스.
챗봇이 점수나 통계를 **지어내지 않도록 모든 수치를 실제 채점 데이터에서 계산**하게 만들었습니다.
- 정답 PDF 파싱, OMR 채점, 엑셀 성적 리포트 생성
- LangChain 에이전트에 데이터 조회 도구 6종 연결
- 프롬프트 인젝션 방어, 스트리밍으로 20초 이내 응답

`LangChain` `Streamlit` `pdfplumber` `pandas`

#### [아티스트 추천 시스템](https://github.com/640woo-cloud/music-recommender)
`2026.10 – 11` 팀 4인 · 데이터 전처리 · 평가 담당

청취 이력과 음악 특성으로 아직 듣지 않은 아티스트 10명을 추천.
감으로 고르지 않고 **같은 데이터 분할과 같은 지표로 추천 방식을 비교**했습니다.
- Last.fm 청취 기록 약 1,900만 행과 Spotify 오디오 특성 전처리·매칭
- 인기순 · 협업 필터링 · 콘텐츠 기반 추천을 Precision@10, Recall@10으로 비교

`pandas` `scikit-learn` `Jupyter`

#### [밥친구 Micro SNS](https://github.com/jihyeok1022/meomeok)
`2026.11` 팀 6인 · 백엔드 담당

함께 밥 먹을 사람을 구하는 소셜 서비스
- DB 연결, 로그인 인증, 프로필·리뷰 기능, 참여 승인 트랜잭션 SQL 구현

`MySQL` `Python` `Streamlit`

#### [Todo 웹앱](https://github.com/640woo-cloud/todo-app-day14)
`2026.08` 개인

할 일 관리 REST API와 웹 화면
- Express + Prisma로 CRUD API 구현, Railway 배포

`Express` `Prisma` `Node.js`
