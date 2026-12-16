## 서관우

가천대학교 컴퓨터공학 · 4학년 진학 예정

LLM 에이전트와 데이터 기반 웹 서비스를 만듭니다.
기획부터 배포까지 혼자 해본 경험과, Issue·PR 기반 팀 협업 경험이 있습니다.

<br>

### 기술

| 분야 | 사용 기술 |
| --- | --- |
| AI · LLM | LangChain, LangGraph, OpenAI API |
| 데이터 · ML | pandas, scikit-learn, 추천 시스템 |
| 웹 · 백엔드 | Streamlit, Express, Prisma, MySQL |
| 협업 | Git, GitHub Issue·PR, pytest |

<br>

### 프로젝트

#### [보험사기 조사 지원 AI 도구](https://github.com/p-project-team4/insurance-agent)
`2026.11 – 진행 중` · 팀 4인 · 프론트엔드 담당

조사 담당자가 자연어로 질문하면 조회 결과와 근거를 함께 보여주는 도구
- Streamlit 조사 워크벤치 화면 설계·구현
- 회신 보고서 초안 생성, 다음 질문 추천, 오류 유형별 안내

`Streamlit` `Python` `pytest`

#### [학원 평가 도우미](https://github.com/640woo-cloud/academy-agent)
`2026.11` · 개인 · [배포 사이트](https://academy-agent-202439689.streamlit.app)

시험지와 OMR을 올리면 자동 채점하고 결과를 챗봇으로 묻는 웹 서비스
- 정답 PDF 파싱, OMR 채점, 엑셀 성적 리포트 생성
- 에이전트 도구 6종으로 수치를 실제 데이터에서만 계산, 프롬프트 인젝션 방어

`LangChain` `Streamlit` `pdfplumber` `pandas`

#### [아티스트 추천 시스템](https://github.com/640woo-cloud/music-recommender)
`2026.10 – 11` · 팀 4인 · 데이터 전처리 · 평가 담당

청취 이력과 음악 특성으로 새 아티스트 10명을 추천
- Last.fm 약 1,900만 행과 Spotify 데이터 전처리·매칭
- 추천 방식 3가지를 Precision@10, Recall@10으로 비교 평가

`pandas` `scikit-learn` `Jupyter`

#### [밥친구 Micro SNS](https://github.com/jihyeok1022/meomeok)
`2026.11` · 팀 6인 · 백엔드 담당

함께 밥 먹을 사람을 구하는 소셜 서비스
- DB 연결, 로그인 인증, 프로필·리뷰 기능, 트랜잭션 SQL 구현

`MySQL` `Python` `Streamlit`

#### [Todo 웹앱](https://github.com/640woo-cloud/todo-app-day14)
`2026.08` · 개인

할 일 관리 REST API와 웹 화면
- CRUD API 구현과 Railway 배포

`Express` `Prisma` `Node.js`
