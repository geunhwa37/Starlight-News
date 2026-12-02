<div align="center">

<img src="docs/media/cover.png" alt="별빛뉴스 · 뉴스를 따라, 흐름을 잇는" width="780" />

# 별빛뉴스

**지식 그래프 기반 뉴스 탐색·개인화 추천 서비스**

<img src="https://img.shields.io/badge/SSAFY-특화_프로젝트_우수상-7470C9?style=flat-square" alt="SSAFY 특화 프로젝트 우수상" />

**2026.08 – 2026.09** &nbsp; | &nbsp; **6인 팀 프로젝트** &nbsp; | &nbsp; **Big Data · Recommendation**

[소개 영상](#서비스-소개-영상) &nbsp; · &nbsp; [시연 시나리오](exec/별빛뉴스_시연%20시나리오.md) &nbsp; · &nbsp; [프로젝트 노션](https://app.notion.com/p/w0nni/3bc57dcf909180258d98e5e91404f95c)

</div>

---

## 목차

[프로젝트 소개](#프로젝트-소개) · [팀 구성](#팀-구성) · [기술 스택](#기술-스택) · [시스템 아키텍처](#시스템-아키텍처) · [주요 기능](#주요-기능) · [핵심 기술](#핵심-기술) · [프로젝트 산출물](#프로젝트-산출물)

## 프로젝트 소개

**별빛뉴스는 여러 언론사의 기사를 사건 단위로 연결하고, 지식 그래프 탐색과 개인화 추천을 제공하는 뉴스 서비스입니다.**

사건에 연결된 인물·기관·장소·주장과 관련 기사를 따라 맥락을 탐색합니다. 읽기·탐색 기록은 개인 지식 그래프와 뉴스 리포트로 이어지고, 관심사에 맞는 다음 사건을 추천받을 수 있습니다.

| 맥락 탐색 | 개인화 추천 | 읽기 기록 |
| :---: | :---: | :---: |
| 사건·인물·주장을 연결한 뉴스 그래프 | 콘텐츠·협업 필터링을 결합한 사건 추천 | 개인 지식 그래프와 뉴스 소비 리포트 |

## 팀 구성

<table align="center">
<tr>
<td align="center" width="230"><img src="docs/media/team/kim-chaewon.png" alt="김채원" width="140" /><br /><strong>김채원</strong><br /><sub>Backend · Spring</sub></td>
<td align="center" width="230"><img src="docs/media/team/lee-geunhwa.png" alt="이근화" width="140" /><br /><strong>이근화</strong><br /><sub>Backend · FastAPI</sub></td>
<td align="center" width="230"><img src="docs/media/team/choi-jiwoo.png" alt="최지우" width="140" /><br /><strong>최지우</strong><br /><sub>Backend</sub></td>
</tr>
</table>

<table align="center">
<tr>
<td align="center" width="230"><img src="docs/media/team/jung-soohwan.png" alt="정수환" width="140" /><br /><strong>정수환</strong><br /><sub>Frontend · PM</sub></td>
<td align="center" width="230"><img src="docs/media/team/kim-kangmin.png" alt="김강민" width="140" /><br /><strong>김강민</strong><br /><sub>Infra · AI</sub></td>
<td align="center" width="230"><img src="docs/media/team/park-shinyoung.png" alt="박신영" width="140" /><br /><strong>박신영</strong><br /><sub>Frontend · AI</sub></td>
</tr>
</table>

## 기술 스택

### Frontend

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React" /> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" /> <img src="https://img.shields.io/badge/Three.js-222222?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />

React Router · JavaScript · 3D 그래프 시각화

### Backend

<img src="https://img.shields.io/badge/Java%2021-D97920?style=flat-square" alt="Java 21" /> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />

Spring Security · JPA · Flyway · Python · Pydantic

### Data · AI

<img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />

KPF-BERT · KF-DeBERTa 기반 KG 추출기 · KURE-v1 · Transformers

### Infra

<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins" /> <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />

AWS EC2 · Docker Compose · GitLab Webhook

## 시스템 아키텍처

<img src="docs/media/architecture.svg" alt="별빛뉴스 시스템 아키텍처" width="900" />

| 구성 | 역할 |
| --- | --- |
| React · Three.js | 사용자 화면과 뉴스·개인 지식 그래프 시각화 |
| Spring Boot | 서비스 API·인증·기사 수집·배치 실행·MySQL·Redis 관리 |
| FastAPI | 기사 분석 조율·Event 통합·Neo4j 적재·추천 계산 |
| AI Worker | 뉴스 분류·지식 그래프 추출·Event 임베딩 생성 |

## 주요 기능

### 01. 오늘의 트렌드 · 분야별 탐색

최근 기사에서 집계한 주요 사건을 확인하고, 관심 분야의 Event에서 뉴스 탐색을 시작합니다.

<p align="center"><img src="docs/media/screens/trends.svg" alt="최근 주요 사건을 보여주는 오늘의 트렌드" width="560" /></p>

### 02. 사건 중심 지식 그래프

사건에서 인물·기관·장소·시점·주장으로 그래프를 확장합니다. 연결된 노드를 선택하면 해당 사건과 관련 기사를 함께 확인할 수 있습니다.

<p align="center"><img src="docs/media/screens/explore.svg" alt="사건과 주변 지식을 연결한 그래프" width="560" /></p>

<details>
<summary><strong>관련 기사 화면 보기</strong></summary>

<p align="center"><img src="docs/media/screens/articles.svg" alt="선택한 사건과 관련된 기사 목록 · 소개용 예시" width="560" /></p>

</details>

### 03. 개인화 사건 추천

읽은 사건과 유사한 콘텐츠, 비슷한 취향의 사용자 이력을 함께 반영해 추천합니다. 이미 읽은 사건과 비선호 분야를 제외하고, 동일 Story의 반복 노출을 조정합니다.

<p align="center"><img src="docs/media/screens/recommendations.svg" alt="사용자 관심사에 맞춘 사건 추천 · 소개용 예시" width="560" /></p>

### 04. 개인 지식 그래프 · 읽기 기록

읽은 기사와 탐색한 노드를 개인 지식 그래프로 축적합니다. 열람 이력과 저장한 기사를 다시 확인하고, 관심사를 이어서 탐색할 수 있습니다.

<p align="center"><img src="docs/media/screens/personal-graph.svg" alt="개인 지식 그래프와 사건별 읽기 기록" width="560" /></p>

### 05. 뉴스 소비 리포트

최근 읽은 기사 수, 언론사별 소비 비율과 분야별 읽기 변화를 확인합니다. 자주 접한 Entity와 새롭게 발견한 관심사를 리포트로 제공합니다.

<p align="center"><img src="docs/media/screens/report.svg" alt="뉴스 읽기 기록을 정리한 소비 리포트" width="560" /></p>

## 핵심 기술

### KF-DeBERTa 기반 뉴스 지식 그래프 추출

- KF-DeBERTa의 문맥 표현 위에 구간 추출·역할 연결·개체/사건 동일성 판정 모듈을 구성한 기사 단위 KG 모델
- 기사에서 Event·Entity·Statement·Time과 주체(ACTOR)·대상(TARGET)·장소(PLACE) 등의 관계 추출
- 실제 사건과 주장·전망을 구분하고, 추출된 내용의 원문 구간을 근거로 보존해 서비스용 Node·Edge로 변환

### KPF-BERT 뉴스 분류 · KURE-v1 사건 임베딩

- KPF-BERT로 대분류·소분류·지역을 예측하고 서비스 Topic으로 정규화
- 긴 기사는 겹치는 토큰 구간으로 나누어 분류하고, 구간별 예측 확률을 집계해 기사 전체 분야 결정
- KURE-v1으로 Event 문장을 1024차원 벡터로 변환해 동일 사건 후보 검색과 콘텐츠 기반 추천에 활용

### Event 통합 · 콘텐츠·협업 필터링 기반 추천

- Event 임베딩·시점·참여 개체를 비교해 여러 기사의 동일 사건을 통합하고 관련 사건을 Story로 연결
- 읽은 사건의 임베딩으로 계산한 콘텐츠 점수와 유사 사용자의 소비 이력을 활용한 협업 점수를 가중합
- Holdout 평가와 NDCG@10·Recall@10으로 추천 순위를 평가하고 결합 가중치 조정

### AI 추론 워커 · 그래프 서비스 연동

- Spring Boot의 기사 수집·분석 배치에서 FastAPI를 호출하고, AI 분석 결과를 Neo4j 지식 그래프로 적재
- 모델은 별도 CPU 추론 워커에서 초기화 후 재사용하고, FastAPI는 분석 요청·결과 처리와 그래프·추천 로직 담당
- Neo4j의 사건·개체 관계를 Three.js로 시각화해 주변 노드 탐색·관련 기사 조회·개인 지식 그래프로 연결

[분석·그래프·추천 기술 상세](docs/TECHNICAL_GUIDE.md) · [AI 실행 문서](ai/README.md)

## 프로젝트 산출물

<details>
<summary><strong>발표 자료 · 시연</strong></summary>

[최종 발표 PDF · 114쪽](docs/media/presentation.pdf)

[시연 시나리오](exec/별빛뉴스_시연%20시나리오.md)

</details>

[사용자 요구사항 ↗](https://app.notion.com/p/w0nni/3bc57dcf90918145a30ecc845196c8ae)

[API 명세 ↗](https://app.notion.com/p/w0nni/3bc57dcf909181fcb46bcf345858f805)

[DB · ERD ↗](https://app.notion.com/p/w0nni/3bc57dcf9091816780cffed9e08aa7c1)

[추천 알고리즘 ↗](https://app.notion.com/p/w0nni/3d057dcf90918084a3aaee154cd34407)

[개발 문서 ↗](https://app.notion.com/p/w0nni/063fa14402524517819eb87a60f850cf)

<details>
<summary><strong>실행 · 배포 · 검증</strong></summary>

[로컬 실행·배포·환경 변수](docs/TECHNICAL_GUIDE.md#로컬-실행) · [AI Worker](ai/README.md)

```bash
# Spring Boot
cd backend/spring
./gradlew test

# FastAPI
cd backend/fastapi
pytest

# Frontend
cd frontend
npm run lint
npm run build
```

파트별 명령은 해당 디렉터리에서 실행합니다. AI 모델 가중치는 별도의 모델 Volume이 필요합니다.

</details>

<details>
<summary><strong>디렉터리 구조</strong></summary>

```text
Starlight-News/
├── frontend/          # 웹 · 그래프 시각화
├── backend/spring/    # 서비스 API · 기사 수집 · 배치
├── backend/fastapi/   # 기사 분석 조율 · 그래프 적재 · 추천
├── ai/                # AI 추론 워커
├── ai_research/       # 모델 연구와 평가 기록
├── infra/             # 배포 · Nginx · Jenkins
├── exec/              # 시연 시나리오 · 환경 변수 예시
└── docs/              # 기술 문서 · 발표 자료 · 화면
```

</details>

## 서비스 소개 영상

<p class="video-fallback" align="center"><a href="docs/media/intro.mp4"><img src="docs/media/intro-preview.gif" alt="별빛뉴스 소개 영상 미리보기 · 클릭하면 전체 영상 재생" width="640" /><br /><strong>▶ 전체 소개 영상 보기</strong></a></p>
