<div align="center">

# 헤디 (HEADY)

**확정된 변경을, 영향받는 팀에만, 확인까지**

프로젝트 문서가 바뀌면 승인된 최신본(HEAD)만 기준으로 삼고, 영향받는 팀을 AI가 추천해 알리고, 팀별 확인까지 추적하는 문서 관리 서비스입니다.

![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16_+_pgvector-4169E1?logo=postgresql&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?logo=celery&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)

<img src="docs/images/assistant.jpg" width="720" alt="AI 어시스턴트가 남은 할 일을 출처와 함께 답하고, 볼 수 없는 문서는 소유 팀만 안내하는 화면">

</div>

## 1. 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.11.05 – 진행 중 (최종 발표 2026.12.30) |
| 구성 | SKN35 최종 프로젝트, 5인 팀 |
| 내 역할 | **백엔드 (박찬룡, [chan3623](https://github.com/chan3623))**: 인증, 회사·프로젝트·팀 관리, 감사 로그, AI 챗봇 |
| 규모 | 백엔드 단위 테스트 1,067개 통과 (2개 건너뜀) |

**직접 작성한 코드 비율** (`git blame` 기준, 2026.12.23)

| 모듈 | 비율 | 내용 |
| --- | --- | --- |
| `app/auth` | 100% | 이메일 인증, 로그인, 토큰 재발급, 직원 초대 |
| `app/organizations` | 99% | 회사, 부서, 직원 관리와 엑셀 일괄 등록 |
| `app/assistant` | 97% | LangGraph 챗봇: 질문 분류, 조회 도구, 답변 검증 |
| `app/audit` | 90% | 열람, 다운로드, 승인, 반려 기록 |
| `app/projects` | 82% | 프로젝트, 팀, 역할(PM·PL·멤버), 초대 |

챗봇의 답변이 근거와 뜻까지 맞는지 LLM으로 대조하는 단계는 팀원이 추가했습니다. 문서 처리 파이프라인, 문서 검색(RAG), 영향 팀 판정 모델, MCP 서버, 배포는 팀원이 맡았습니다. 전체 역할은 [팀원과 역할](#팀원과-역할)에 있습니다.

## 2. 주요 기능

| HEAD 문서 | 변경 알림과 확인 |
| --- | --- |
| <img src="docs/images/documents.jpg" alt="승인된 최신 문서 목록 화면"> | <img src="docs/images/notifications.jpg" alt="팀에 온 문서 변경 알림 화면"> |
| **감사 로그** | **조직 관리** |
| <img src="docs/images/audit.jpg" alt="문서 열람과 다운로드 기록 화면"> | <img src="docs/images/settings.jpg" alt="프로젝트 팀과 팀원 관리 화면"> |

- **HEAD 문서**: 승인된 버전만 최신본이 됩니다. 검토 중인 문서는 챗봇과 MCP에 나오지 않습니다.
- **영향 팀 추천**: 바뀐 내용을 읽고 모든 팀을 판정해 추천합니다. 확정은 사람이 합니다.
- **변경 알림**: 영향 팀에 3줄 요약을 보내고, 확인할 때까지 2일마다 다시 알립니다.
- **AI 어시스턴트**: 최신본, 변경 이력, 내 할 일, 옛 값이 남은 문서를 출처와 함께 답합니다.
- **권한**: 회사 권한, 프로젝트 역할, 문서 공개 범위를 서버가 요청마다 확인합니다.
- **MCP 연결**: Claude, ChatGPT 같은 외부 AI 도구에서도 같은 문서를 조회합니다.

화면의 회사, 사람, 문서는 평가용 가상 데이터이고, 챗봇 답변은 외부 LLM 없이 DB 조회로 만든 것입니다.

## 3. 기술 스택

| 영역        | 기술                                                                               |
| ----------- | ---------------------------------------------------------------------------------- |
| 백엔드      | Python 3.12, FastAPI, SQLAlchemy 2 (async) + asyncpg, Alembic, Pydantic, uv        |
| 인증        | JWT(PyJWT) + Argon2, 이메일 인증(aiosmtplib)                                       |
| 비동기 작업 | Celery + Redis, Celery Beat                                                        |
| 프론트엔드  | React 19, TypeScript 6.0, Vite, Tailwind CSS v4, React Router, TanStack Query, MSW |
| DB          | PostgreSQL 16 + pgvector (로컬은 Docker Compose)                                   |
| 저장소      | AWS S3 (버전 관리 + 수명 주기 규칙 + 서버 측 암호화)                               |
| 문서 추출   | Docling (+ HWPX 전용 파서)                                                         |
| 에이전트    | LangGraph                                                                          |
| 임베딩      | EmbeddingGemma (자체 서버 실행)                                                   |
| AI 판정     | 플래그십 LLM, 경량 LLM(GPT-6 Luna, Decisions API), scikit-learn 경량 ML           |
| AI 추적     | LangSmith (챗봇 그래프·LLM·검색, 개발·시연용) · 판정은 실험 기록 파일 (12/10 결정) |
| MCP         | Python MCP SDK                                                                     |

## 4. 시스템 구조

```mermaid
flowchart TB
    subgraph Client
        WEB[팀원 웹 · React<br/>제출·승인·확인·챗봇]
        GUEST[게스트 웹<br/>외부 협력사 · 공유 문서만]
        MCPC[MCP 클라이언트<br/>Claude · Cursor · Codex]
    end

    subgraph Access["Access — 인증·권한·입력 가드레일을 먼저 판정"]
        AUTH[인증<br/>로그인 토큰 · MCP 개인 토큰]
        RBAC[권한 RBAC<br/>역할 × 공개 범위 4단계]
        GUARD[입력 가드레일<br/>파일 검증 · 질문 인젝션 · 호출 제한]
    end

    subgraph Interface["Interface — 같은 선상에서 Application service 호출"]
        ROUTER[FastAPI 라우터]
        MCPT[MCP 도구 4종<br/>search_head · get_document<br/>get_change_history · list_my_pending]
    end

    subgraph App["Application — 서비스 계층, 흐름의 주인 (DB 상태값)"]
        DOC[documents<br/>업로드·버전·HEAD]
        ANA[analysis<br/>LLM 제안 → 제출자 확정]
        APV[approvals<br/>본인 제외 승인·반려 사유]
        NTF[notifications<br/>확인 응답·2일 리마인드]
        CHAT[chat<br/>HEAD 질의·출처 필수]
    end

    subgraph Exec["실행 — 시키는 일만 한다"]
        CEL[Celery 워커<br/>추출 → 비교 → 영향 팀 판정<br/>승인 후 임베딩]
        LG[LangGraph<br/>챗봇·MCP 질의 응답<br/>요약·검증 에이전트]
        INT[Intelligence<br/>EmbeddingGemma · 판정 LLM · 생성 LLM]
        SAFE[Safety<br/>PII 마스킹 · 권한 필터 검색<br/>출처 없으면 답변 안 함]
    end

    subgraph Data["Data — 저장소 하나 (그래프 DB 없음)"]
        PG[(PostgreSQL + pgvector<br/>문서·버전·권한·알림·감사·벡터)]
        S3[(S3<br/>원본 · 서버 측 암호화)]
        RD[(Redis<br/>Celery 작업 큐)]
    end

    subgraph Ops["Ops — 전 레이어 관측"]
        LF[LangSmith<br/>챗봇 추적]
        AUD[감사·추론 로그]
        ADM[어드민]
        BEAT[Celery Beat]
    end

    LLM[[외부 LLM API]]

    Client --> Access --> Interface --> App --> Exec --> Data
    SAFE -.마스킹 후 호출.-> LLM
    Ops -.관측.- App
```

**챗봇의 처리 순서** (직접 구현)

```mermaid
flowchart LR
    Q[질문] --> R[질문 분류]
    R -->|이력 · 할 일 · 최신본 등| T[DB 조회 도구]
    R -->|문서 내용| S[문서 검색]
    T --> G[답변 작성]
    S --> G
    G --> V{근거 검증}
    V -->|통과| A[출처와 함께 답변]
    V -->|실패| G
    V -->|두 번 실패| X[원문만 표시]
```

## 5. 문제 해결

직접 맡은 부분에서 고른 사례입니다.

### 틀린 답의 원인은 AI가 아니라 조회 도구였다

- **문제**: 첫 평가에서 답변의 25%가 틀렸습니다. 질문 분류는 152개 중 146개가 맞았는데도 "배송비 정책 바뀐 적 있어?"에 무관한 최근 변경 목록을 보여줬습니다.
- **원인**: 조회 도구가 문서 이름과 기간으로만 걸러, 질문의 주제를 반영하지 못했습니다.
- **해결**: 질문에서 주제어를 뽑아 변경 이력을 거르고, 최신본, 내 할 일, 영향 질문의 도구를 차례로 보강했습니다.

| 질문 152개 | 첫 평가 | 개선 후 |
| --- | --- | --- |
| 맞음 + 일부 맞음 | 68% | **91%** |
| 틀림 | 25% | **2%** |

가상 프로젝트 2개로 잰 값이며 채점은 LLM이 했습니다. 사람 채점과의 일치율은 아직 재지 않았습니다. 완전히 맞은 답은 43%에서 66%로 올랐습니다. ([평가 기록](영향팀판정_테스트결과/챗봇_검증결과.md))

### 가정 질문의 검색 시간 12.8초 → 2.8초

- **문제**: "주문번호 형식이 바뀌면 어느 팀이 고쳐야 해?" 같은 질문은 검색어마다 순위를 다시 매겨(재랭킹) 오래 걸렸습니다.
- **해결**: 검색어별 후보를 먼저 모아 겹치는 문단을 빼고, 재랭킹을 한 번만 하도록 바꿨습니다. 권한 조건은 후보를 모으는 쿼리에 그대로 적용됩니다.

### 볼 수 없는 문서가 답변에 섞이지 않게

- **방법**: 다른 팀의 내부 문서는 답변을 만든 뒤가 아니라 DB 조회 단계에서 제외합니다.
- **확인**: 볼 수 있는 문서의 정답을 별도 SQL로 계산해 멤버 51명의 결과와 대조했습니다. 검색 결과 약 2만 건, 도구 호출 612회, 숨김 문서를 겨냥한 질문 100개에서 위반이 없었습니다.

### 토큰을 동시에 재발급하면 로그아웃되는 문제

- **문제**: 같은 리프레시 토큰으로 요청이 겹치면 여러 건이 성공하지만, DB에는 마지막 토큰만 남습니다. 나머지를 받은 화면은 다음 재발급 때 로그아웃됩니다.
- **해결**: "DB의 토큰이 아직 기존 값일 때만 교체"하는 조건부 UPDATE로 바꿨습니다.

| 동시 재발급 10건을 20회 | 수정 전 방식 | 현재 |
| --- | --- | --- |
| 성공 응답 (한 회차) | 3~5건 | **1건** |
| 그중 쓸 수 있는 토큰 | 1개 | 1개 |

## 6. 실행 방법

### 사전 준비

- Python 3.12, [uv](https://docs.astral.sh/uv/), Node.js 24 LTS
- Docker Desktop (로컬 PostgreSQL + pgvector 실행용)

### 1. 환경 변수

```bash
# macOS (zsh)
cp .env.example .env
```

```powershell
# Windows (PowerShell)
copy .env.example .env
```

`.env`에서 최소한 아래 값을 채웁니다. 백엔드는 `POSTGRES_*` 값으로 DB 주소를 직접 만듭니다.

| 변수                                                  | 설명                                                               |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | 로컬 DB 계정 (Docker Compose와 공용)                               |
| `POSTGRES_HOST` / `POSTGRES_PORT`                     | 기본 `localhost` / `5432`                                          |
| `JWT_SECRET_KEY`                                      | `openssl rand -hex 32`로 생성                                      |
| `MAIL_ENABLED`                                        | `false`면 인증번호를 메일 대신 서버 콘솔에 출력 (로컬 개발 기본값) |

### 2. 백엔드 (DB·Redis·API·워커 한 번에)

macOS·Windows 모두 같은 명령입니다. Docker Desktop을 켠 뒤 실행하세요.

```bash
cd backend
uv sync                     # 처음 한 번, 그리고 의존성이 바뀌었을 때
uv run python dev.py
```

`dev.py`가 차례로 띄우는 것:

1. DB(PostgreSQL + pgvector)·Redis: `docker compose up -d`. 준비될 때까지 기다리고, 이미 떠 있으면 그대로 씁니다.
2. API: `uvicorn --reload` (코드가 바뀌면 자동으로 다시 뜸)
3. 워커: Celery (문서 파싱·변경 분석·3줄 요약·영향 팀 판정)

- 끄기: `Ctrl+C` 한 번으로 API·워커가 함께 꺼집니다. DB·Redis는 켜진 채로 두며, 끄려면 프로젝트 루트에서 `docker compose stop`을 실행합니다.
- **워커는 코드가 바뀌어도 자동으로 다시 뜨지 않습니다.** 파서·분석·판정 코드(`app/pipeline`, `app/worker`, `app/intelligence`)를 고쳤으면 `Ctrl+C` 후 다시 실행하세요.
- 워커가 없으면 문서 제출 화면이 오류 없이 "분석 중"에서 멈춥니다. 따로 띄울 때는 `backend/`에서 아래 명령을 실행합니다.
  `uv run celery -A app.worker.celery_app worker -Q analyze,parse,default --pool=threads -c 4 -l info`
- 8000 포트를 이미 쓰고 있으면 실행을 멈추고 알려 줍니다. 포트를 바꾸려면 `uv run python dev.py --port 8001`
- API 문서(Swagger): http://localhost:8000/docs
- DB를 처음 만들 때 `docker/postgres/init/`의 확장·스키마·시드가 자동으로 들어갑니다.
- 임베딩 스키마는 Compose의 `migrate` 서비스가 적용합니다(`docker compose wait migrate`로 확인). 운영에서는 마이그레이션이 성공한 뒤 API와 워커가 시작됩니다.

`dev.py`의 워커는 임베딩 큐(`embedding`)를 구독하지 않습니다. 승인 문서의 임베딩까지 로컬에서 실행하려면 `dev.py`를 띄운 채 다른 터미널의 백엔드 디렉터리에서 임베딩 워커와 Beat를 실행합니다. 운영 Compose는 문서 처리와 임베딩을 별도 워커로 실행합니다.

```bash
uv run celery -A app.worker.celery_app worker -Q embedding -c 1 -l info
uv run celery -A app.worker.celery_app beat -l info
```

임베딩 모델은 EmbeddingGemma 하나입니다. Hugging Face 접근 권한이 필요하고, 임베딩 큐(`-Q embedding`)를 구독하는 워커가 있어야 승인 후 임베딩이 실행됩니다. 모델 변경은 체크포인트 커밋으로 추적하며 `EMBEDDING_REVISION`으로 고정할 수 있습니다.

청크 출처의 `original_span`은 승인 파일을 파싱한 원문 블록 또는 셀 기준의 문자 범위입니다. `masked_span`은 마스킹된 파싱본 기준입니다. XLSX 출처의 `location.sheet_number`는 숨김·빈 시트를 포함한 통합 문서 내 순번입니다. 적재된 적이 있는 과거 승인본도 정기 재적재에서 원본 출처 좌표를 복원합니다.

### 3. 프론트엔드

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

백엔드 API가 준비되기 전에는 MSW 목업 응답으로 동작합니다. 자세한 내용은 [`frontend/README.md`](frontend/README.md)를 참고하세요.

## 7. 한계와 개선 계획

| 현재 한계 | 개선 계획 |
| --- | --- |
| 배포 서버에서 문서 내용 질문이 15~30초 걸림 (로컬 4~5초) | CPU에서 도는 재랭커의 설정과 서버 사양 검토 |
| 영향 질문은 완전히 맞은 답이 30~39% (고칠 항목 ID를 빠뜨림) | 팀별 문서 후보를 고르는 기준 조정 |
| 챗봇 채점을 LLM에만 맡김 | 일부를 사람이 채점해 일치율 측정 |
| 게스트의 '외부 공유' 문서 열람이 챗봇에 없음 | 게스트 권한 추가 후 접근 검증 확대 |

## 8. 상세 자료

<details>
<summary><b>기획 배경: 해결하려는 문제와 기능</b></summary>

#### 변경 전파 누락

> "이거 바뀐 거 아셨어요?" — 납품 사흘 전에 듣는 말

```
01 고객      무료배송 기준 5만 → 7만 원
02 기획      정의서 수정, 메신저로 몇 명에게만
03 개발·QA   여전히 5만 원 기준
04 납품 직전  불일치 발견 → 재작업
```

- 목표를 못 이룬 프로젝트의 **47%**가 요구사항 관리 부실을 주원인으로 꼽음 (PMI, _Pulse of the Profession: Requirements Management_, 2014)
- 늦게 발견할수록 비싸다: 납품 후 수정은 설계 단계보다 크게 비쌈, 작은 시스템도 약 5배 (Boehm & Basili, _IEEE Computer_, 2001)

#### 원인 → 기능

목표는 **모든 팀이 같은 HEAD(승인된 최신본)를 보는 것**. 이를 막는 원인에서 기능을 파생했습니다.

| 원인                      | 기능                                                                                         |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| 어느 게 최신본인지 모른다 | **HEAD**(승인된 버전만 기준) · **HEAD 덮어쓰기 검사**(3자 비교) · **챗봇·MCP**(HEAD만 근거)  |
| 누가 영향받는지 모른다    | **AI 영향 팀 추천**: 모든 팀을 판정해 제안 → 제출자가 빼거나 추가                            |
| 받았는지 모른다           | **검증된 3줄 요약** · **"작업 필요" / "영향 없음" 응답** · 미확인 빨간 점 · **2일 리마인드** |

#### HEAD란?

**HEAD = 지금 모두가 따르는 승인된 최신본**

```
HEAD v1 (무료배송 5만 원) → 제출본 "v2 검토 중" (7만 원으로 수정) → 승인 → HEAD v2 (무료배송 7만 원)
```

1. 승인된 버전만 HEAD가 된다 · **본인 승인 금지**
2. 검토 중인 제출본은 챗봇·MCP가 보지 않는다
3. 고친 **기준 버전**이 현재 HEAD와 다르면 덮어쓰기 경고

#### 무엇이 다른가

진짜 경쟁자는 지금 쓰는 메신저 공지입니다.

|                 | 메신저 공지                 | Confluence 구독       | **헤디**                        |
| --------------- | --------------------------- | --------------------- | ------------------------------- |
| 누구에게        | 보내는 사람이 기억나는 대로 | 구독자가 미리 골라 둠 | **바뀐 내용을 읽고 AI가 판정**  |
| 무엇이 바뀌었나 | 보내는 사람이 요약          | 파일을 직접 비교      | **검증된 3줄 요약 + 바뀐 문단** |
| 전달 이후       | 읽음 표시뿐                 | 알 수 없음            | **팀별 확인 응답 · 리마인드**   |
| 나중에 찾기     | 대화방 스크롤               | 검색 (초안 섞임)      | **HEAD만 근거로 답변**          |

Rovo·Glean 같은 AI 검색 도구는 사람이 물어봐야 답하는 **pull**형이고, 헤디는 변경이 확정되면 영향 팀을 찾아 먼저 알리는 **push**형입니다.

</details>

<details>
<summary><b>서비스 흐름과 AI 설계 원칙</b></summary>

```mermaid
flowchart LR
    A[파일 제출<br/>v1을 받아 고침] --> B[바뀐 문단 · 덮어쓰기 검사]
    B --> C[AI: 모든 팀 판정<br/>영향 팀 추천 + 3줄 요약]
    C --> D[제출자 확인<br/>팀 빼기·추가 = 승인 요청]
    D --> E{승인자 검토<br/>본인 승인 금지}
    E -- 반려 --> A
    E -- 승인 --> F[HEAD v2 반영]
    F --> G[확정 팀에 3줄 요약 알림]
    G --> H{영향 팀 응답}
    H -- 2일 미확인 --> K[리마인드]
    K --> H
    H -- 작업 필요 / 영향 없음 --> I[확인 현황 기록]
    F -.-> J[챗봇 · MCP는 v2 기준으로 답변]
```

**AI는 제안까지만, 확정은 늘 사람이.** 흐름은 DB 상태값(분석 중 → 승인 대기 → 승인 → 반영 → 알림 완료)으로 관리되어, 서버가 재시작돼도 대기 상태가 그대로 남습니다.

#### AI 설계 원칙: 놓치는 게 더 비싸다

QA팀을 빼먹으면 납품 직전 테스트 재작업, 팀을 하나 더 넣으면 '영향 없음' 클릭 한 번.

| 영역      | 결정                                                                                                             |
| --------- | ---------------------------------------------------------------------------------------------------------------- |
| 영향 팀   | 후보를 좁히지 않고 **모든 팀 판정** · AI 추천이 기본값, 제출자가 빼거나 추가                                     |
| 3줄 요약  | 요약 에이전트와 검증 에이전트 분리(누락·환각 검사), 재작성 최대 2회. **실패하면 지어내지 않고 바뀐 위치만** 표시 |
| 리마인드  | 확인할 때까지 2일마다 다시 알림                                                                                  |
| 알림 피로 | '영향 없음' 응답 비율을 함께 추적                                                                                |
| 권한      | 모델에 맡기지 않고 **DB 규칙으로만** 판정, 검색 단계부터 필터                                                    |
| 출처      | 챗봇 답변에 문서명·HEAD 버전·구간 필수. 출처를 댈 수 없으면 답하지 않음                                          |
| 기록      | 영향 판정 입력·출력·근거와 제출자 수정 내역을 추론 로그로 기록                                                   |

#### 권한: 시스템 권한 × 프로젝트 역할 × 문서 공개 범위

| 구분               | 값                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| 시스템 권한 (회사) | 어드민(시스템·유저 관리) · 매니저(프로젝트 생성) · 일반 사용자                                          |
| 프로젝트 역할      | 오너(PM: 설정·승인자 지정) · 팀장(PL: 팀원 초대·승인) · 멤버(제출·확인 응답) · 게스트(외부 공유만 열람) |
| 문서 공개 범위     | 사내 공개 · **프로젝트 내부(기본)** · 팀 내부 · 외부 공유                                               |

화면에서 숨기는 건 편의일 뿐, 모든 요청에서 서버가 권한을 다시 확인합니다. 게스트는 MCP를 쓸 수 없습니다.

</details>

<details>
<summary><b>레이어별 역할과 기술 결정 (11월 기준)</b></summary>

**순서가 정해진 일은 워크플로우로, 판단이 필요한 일만 에이전트로.**
흐름은 백엔드(FastAPI)가 지휘하고, Celery 워커와 LangGraph는 실행만 합니다.



| 레이어                | 역할                                                            | 하지 않는 일               |
| --------------------- | --------------------------------------------------------------- | -------------------------- |
| FastAPI + DB 상태값   | 문서 상태 전이, 권한 판정                                       | 오래 걸리는 작업 직접 실행 |
| Celery                | 파싱·변경 분석·영향 판정·요약 등 긴 작업 실행                   | 다음 단계 결정             |
| LangGraph             | 질의 의도 분기, 권한 필터·출처 검증 강제, 요약·검증 재작성 루프 | 승인 흐름                  |
| PostgreSQL + pgvector | 정형 데이터·문서 참조 관계·임베딩을 한 트랜잭션으로             | 별도 그래프 DB             |
| S3                    | 원본 파일 보관                                                  | —                          |

#### 기술 결정 (멘토링 후 덜어냄)

| 영역      | 결정                                      | 이유                                                                                       |
| --------- | ----------------------------------------- | ------------------------------------------------------------------------------------------ |
| 백엔드    | Django → **FastAPI**                      | 계산보다 LLM·파일·알림 대기가 많아 비동기                                                  |
| 저장소    | MySQL + Neo4j → **PostgreSQL + pgvector** | 권한 필터를 검색과 같은 쿼리에. 참조 거리는 참조 테이블 + 재귀 쿼리로 충분                 |
| 작업 큐   | **Celery** 후보                           | 12월 첫 주 부하 테스트로 확정                                                              |
| 판정 모델 | 미리 정하지 않음                          | 후보 4개(규칙 / 경량 ML / 경량 LLM / 플래그십 LLM) 비교, 정답지에서 놓친 팀이 가장 적은 것 |

</details>

<details>
<summary><b>데이터 모델 (11/23 ERD 초안)</b></summary>

```mermaid
erDiagram
    company ||--o{ department : has
    company ||--o{ user : employs
    company ||--o{ project : owns
    department ||--o{ user : includes
    project ||--o{ project_member : has
    user ||--o{ project_member : joins
    project ||--o{ document : contains
    document ||--o{ document_version : versions
    user ||--o{ document_version : creates
    project ||--o{ wait_approval : queues
    user ||--o{ notification : receives

    company { int company_id PK
        varchar name
        varchar email_domain }
    department { int dept_id PK
        int company_id FK
        varchar name }
    user { int user_id PK
        int company_id FK
        int dept_id FK
        varchar email
        enum user_type
        yn is_deleted }
    project { int project_id PK
        int company_id FK
        varchar name
        enum status }
    project_member { int project_member_id PK
        int project_id FK
        int user_id FK
        enum role
        yn is_approval }
    document { int document_id PK
        int project_id FK
        int created_user FK
        varchar name
        int current_version_id }
    document_version { int version_id PK
        int document_id FK
        int version_number
        int base_version_id
        varchar s3_path
        varchar file_hash
        enum document_grade }
    wait_approval { int wait_id PK
        int user_id FK
        int project_id FK
        varchar s3_path }
    notification { int notification_id PK
        int to_user_id FK
        int from_user_id FK
        text content
        yn is_read }
    email_verification { int email_verification_id PK
        varchar email
        varchar code_hash
        enum purpose }
```

> 11/23 기준 초안이며 보완 중입니다. `base_version_id`가 덮어쓰기 검사의 기준 버전, `document_grade`가 공개 범위 4단계입니다.

</details>

<details>
<summary><b>검증 계획</b></summary>

**검증 시나리오를 먼저 설계했습니다.** 문제를 만든 사람과 채점하는 사람을 나눕니다.

| 데이터         | 내용                                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------------------------ |
| 평가용 산출물  | 가상 SI 프로젝트(PMO + 6팀), 14종 문서, 버전 v1~v3                                                                 |
| 질문셋         | 챗봇·MCP 답변 평가용 질문 96개                                                                                     |
| 영향 판정 정답 | 변경 × 팀 쌍 라벨 (예: CHG-001 무료배송 5만 → 7만: 디자인·주문결제·공통기술·QA 영향 있음 / 회원상품·PMO 영향 없음) |
| 최종 테스트셋  | 사람이 직접 작성, 작성자가 아닌 2명이 독립 라벨링 (Cohen's kappa), 테스트 전 동결                                  |

| 지표                         | 최소 기준                                                          |
| ---------------------------- | ------------------------------------------------------------------ |
| **영향 판정 재현율 (1순위)** | 0.9 이상 · 가설: 사람 판정 대비 영향 팀 누락 절반 이하             |
| 챗봇 권한 위반율             | 0%                                                                 |
| 출처 표시율                  | 100%                                                               |
| 요약 누락률·환각률           | 1차 측정 후 확정 (일부러 틀린 요약을 넣어 검증 에이전트 성능 확인) |
| 영향 팀 제안 시간            | 제출 후 30초 이내                                                  |
| 알림 도착 시간               | 승인 후 1분 이내                                                   |

흐름 검증은 제출자·승인자·팀원 역할 봇이 시나리오를 반복해 끝까지 연결되는지 확인합니다.

</details>

<details>
<summary><b>폴더 구조</b></summary>

```
├─ backend/
│  └─ app/
│     ├─ main.py · api.py       # FastAPI 앱, /api/v1 라우터 묶음
│     ├─ core/                  # 설정, 보안(JWT·비밀번호), 공통 예외·enum
│     ├─ db/                    # Base, 세션, 전체 모델 import
│     ├─ auth/                  # 인증 · 이메일 인증 · 메일 발송
│     ├─ organizations/         # 회사 · 부서 · 사용자
│     ├─ projects/              # 프로젝트 · 멤버
│     ├─ documents/             # 문서 제출 (업로드·다운로드)
│     └─ pipeline/              # 순수 함수: parsing · normalizing · chunking · entities · diff
├─ frontend/                    # Vite + React + TS (src/: api · mocks · pages · components · hooks)
├─ data/docset/                 # 가상 프로젝트 합성 데이터셋 (DATA-01), build_docset.py로 생성
├─ docker/postgres/init/        # DB 초기화 SQL (pgvector 확장)
└─ docker-compose.yml           # 로컬 PostgreSQL
```

기능 모듈은 `router.py`(HTTP) / `service.py`(유스케이스·트랜잭션) / `repository.py`(DB 접근) / `models.py` / `schemas.py`로 나눕니다.
`pipeline/`은 FastAPI·SQLAlchemy에 의존하지 않는 순수 Python으로 유지합니다.

</details>

### 팀원과 역할

| 이름   | 주 담당                          | 보조                |
| ------ | -------------------------------- | ------------------- |
| 박수휘 | 문서 처리 파이프라인, 프론트엔드 | AI(LLM·에이전트)    |
| 정은미 | AI(LLM·에이전트·RAG)             | 문서 처리           |
| 박찬룡 | 백엔드, MCP 서버                 | 프론트엔드          |
| 최우석 | 배포·인프라                      | 백엔드, 판정·검증   |
| 차윤정 | 영향 판정·평가                   | MCP 서버, 문서 처리 |

> 11/17 파트 분담 기준. 이후 실제 구현 담당은 일부 바뀌었습니다 (예: MCP 서버는 최우석). LLM·에이전트 작업은 팀원 전원이 함께합니다.

#### 협업 규칙

- 브랜치: 개인 이름 브랜치 → `dev` → `main` (`main`·`dev` 직접 push 금지, PR로 병합)
- 커밋: `feat` / `fix` / `docs` / `add` + `: 내용` (예: `feat: DOCX 문단 분할 추가 (CHG-01)`)
- 이슈는 `.github/ISSUE_TEMPLATE` 사용, PR 본문에 이슈 번호와 기능 ID 기재

### 관련 문서

| 문서 | 내용 |
| --- | --- |
| [챗봇 평가 기록](영향팀판정_테스트결과/챗봇_검증결과.md) | 질문셋, 채점 방법, 단계별 전후 비교 |
| [HTTPS 배포 가이드](docs/deployment-https.md) | Nginx와 Certbot 설정, 검증 절차 |
| [MCP OAuth 서버](docs/MCP_OAuth.md) | 외부 AI 도구의 인증 방식과 경로 |
| [프론트엔드 안내](frontend/README.md) | 화면 실행과 코드 품질 명령 |
| [평가용 데이터셋](data/docset/README.md) | 가상 프로젝트 문서의 구성과 생성 방법 |
