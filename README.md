<h2 align="center">안녕하세요, 김승현입니다.😊</h2>

<p align="center">
  <b><i>"Stay hungry, stay foolish."</i></b><br>
  <sub>— Steve Jobs</sub>
</p>

<br>

**하나도 현명하지 않아도 좋습니다.**
새로운 걸 보면 "어차피 기존에 있는 것보다 더 나을 순 없어"보단 **"와, 재밌겠네요. 해볼까요!"** 가 먼저 나오는 사람이고 싶습니다.

경제학과를 졸업하고 코드 한 줄 몰랐던 제가 SSAFY 16기에 들어온 것도, 처음 보는 AI 에이전트로 우리은행 경진대회 본선에 나가 장려상을 받은 것도 전부 그 한마디에서 시작됐습니다.

현명하게 따지기보다 먼저 부딪혀 보고, 막히면 **"그럼 지금 내가 할 수 있는 건?"** 을 묻습니다.
늦게 시작한 만큼 매일 합니다. 그 기록은 [TIL](https://github.com/ksh000528-netizen/TIL)에 쌓이고 있어요. 🌱

<br>

## 🛠 Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
</p>

**AI** : LLM API 연동, 프롬프트 설계, Guardrail, 오케스트레이터 · 서브에이전트 · 하네스 구조

<br>

## 🏆 Awards

| 날짜 | 내용 |
|---|---|
| 2026.11 | **WOORI × SSAFY 우리WON뱅킹 아이디어 경진대회 본선 장려상** (우리은행) |

<br>

## 📂 Projects

### ⭐ 대표 프로젝트

| 프로젝트 | 설명 | 기술 |
|---|---|---|
| [**WON 첫집 메이트**](https://github.com/ksh000528-netizen/woori_first) 🏆 | 생애 첫 집 계약부터 잔금 송금까지 챙겨 주는 AI 에이전트 금융 서비스. **우리은행 경진대회 본선 장려상**, 본선 발표 담당 | AI Agent, 서비스 기획 |
| [**TRAVEL MOOD**](https://github.com/ksh000528-netizen/travel-mood) ✈️<br>[▶ 바로 써보기](https://ksh000528-netizen.github.io/travel-mood/) | 분위기 · 기간 · 예산을 고르면 여행지 200곳 중 맞는 3곳을 AI가 추천하고, 코스 · 예산 · 주변 식당과 카페를 지도로 보여 주는 서비스. 지도 서버나 AI가 실패해도 추천이 멈추지 않게 대체 경로 설계 (AI 코어 프로젝트, 1인 개발) | FastAPI, RAG, LLM, OpenStreetMap, Leaflet |
| [**작은 글씨를 읽는 AI**](https://github.com/ksh000528-netizen/small-text-vqa) 🔍 | 사진 속 작은 한국어 글씨를 읽고 4지선다를 푸는 비전-언어 모델 (SSAFY AI 챌린지, 5인 팀). 모델을 키우기보다 원본 해상도 유지 · 정답 토큰만 학습 · 확률 추론으로 입력을 바로잡아 **정확도 0.96127** | Qwen3-VL-8B, LoRA, VLM 파인튜닝 |
| [**동네극장**](https://github.com/ksh000528-netizen/movie) 🎬 | "오늘 강남에서 15시 이후, 19시 전에 끝났으면 해" 한마디로 영화와 관람 시간을 계획해 주는 대화형 AI 에이전트. 분석 → 계획 → 실행 → 판단 단계와 최대 3회 재계획 구현 | FastAPI, LLM, TMDB · KOBIS · Kakao API |
| [**책숲**](https://github.com/ksh000528-netizen/chaeksup) 📚<br>[▶ 바로 써보기](https://ksh000528-netizen.github.io/chaeksup/) | 도서 1만 권 데이터를 차트로 분석하고 같이 읽는 커뮤니티 SPA. 장르 110종을 대분류 10개로 정리하고, 이상치는 지우지 않고 표시만 해서 직접 골라 보게 함 | Vue 3, Chart.js, ECharts |
| **AI 도서 추천 서비스** 🤖 | Django는 화면, FastAPI Proxy는 AI 호출을 맡도록 서버를 나누고, Guardrail로 부적절한 요청을 걸러 API 키를 노출하지 않는 구조 | Django, FastAPI, LLM · 이미지 · TTS |

<br>

### 🧩 SSAFY 관통 프로젝트 (AI 기반 도서 분석과 창작 지원 서비스)

2026.07 ~ 12, 한 주제를 11번에 걸쳐 키워 가며 Python → 웹 → Django → API → AI → Vue까지 쌓았습니다.

| 회차 | 내용 | 기술 |
|:---:|---|---|
| 01 | 도서 JSON 데이터 가공, 생성형 AI로 요약 | Python, LLM |
| 02 | 알라딘 API로 도서 수집 → 통계 · AI 분류 · 음성 변환 | Python, gTTS, LLM |
| 03 | 책 고르기 결정 장애를 덜어 주는 도서 SNS 메인 페이지. 키보드 접근성 · `reduced-motion` 고려 | HTML, CSS |
| 04 | 회원 기능 + 도서 관리, 위키 검색 기반 AI 작가 소개 | Django, LLM |
| 05 | 토스증권 커뮤니티 댓글 크롤링 → 정리 · 요약 · 유사 문장 생성 | Django, Selenium, LLM |
| 06 | 팔로우 · 좋아요 · 쓰레드가 있는 도서 커뮤니티 DB 설계, 테스트 13개 | Django ORM (N:1, M:N) |
| 07 | AI 도서 추천 (텍스트 · 이미지 · 음성), Proxy 서버 · Guardrail | Django, FastAPI |
| 08 | 도서 · 게시글 · 댓글 REST API | Django REST Framework |
| 09 | DOM 조작으로 동적인 화면 만들기 | JavaScript |
| 10 | 팔로우 · 좋아요 · 댓글을 새로고침 없이, 임베딩 기반 연관 도서 추천 | Django, Axios, Playwright |
| 11 | [책숲](https://github.com/ksh000528-netizen/chaeksup) (위 대표 프로젝트) | Vue 3, Chart.js, ECharts |

> 관통 프로젝트 코드는 SSAFY 내부 GitLab에 있어 내용으로 정리했고, 11회차 책숲은 GitHub에 올려 바로 써 볼 수 있게 했습니다.

<br>

### 📝 기록

| 저장소 | 설명 |
|---|---|
| [**TIL**](https://github.com/ksh000528-netizen/TIL) 🌱 | 매일 공부한 내용 기록하기 |

<br>

## 📚 Education

- **삼성 청년 SW·AI 아카데미(SSAFY) 16기** · Python 비전공반 (2026.07 ~)
  관통 프로젝트 11회 + AI 코어 프로젝트 수행 (Python, Django, DRF, FastAPI, Vue, AI)
- **한남대학교 경제학과** 졸업 (2019.03 ~ 2026.02)

<br>

## 📜 Certificates

- ✅ 컴퓨터활용능력 2급 (2026.12)
- ✅ 지게차 운전면허증 (2026.03)
- ✅ 1종 보통 운전면허증 (2021.11)
- ⏳ SQLD · 정보처리기사 · AICE Associate · OPIc IH 준비 중

<br>

## 📫 Contact

- Email : ebsh0528@naver.com
- Instargram : [lv.27_0528](https://www.instagram.com/lv.27_0528/)
