# RAG 기반 그룹 위키 검색 에이전트 (Backend)

> Kotlin · Spring Boot · Spring Security · JWT · Redis · PostgreSQL · Coroutines · Redis Streams · Spring Batch

---

## 📌 프로젝트 개요

그룹(회사 팀 · 스터디 · 개인 공간)에 문서를 업로드하면 Python FastAPI RAG 엔진이 벡터 인덱싱하고,
사용자가 자연어로 질의하면 AI가 내가 속한 그룹에 공개된 문서만으로 답변하는 위키 검색 시스템입니다.
그룹은 누구나 만들 수 있고, 만든 사람(OWNER)이 이메일로 멤버를 추가하거나 제외합니다.

- **Python FastAPI AI 서버 저장소**: [rag_wiki_project_backend_ai](https://github.com/well0924/rag_wiki_project_backend_ai)
- **Next.js 프론트 저장소**: [rag_wiki_front](https://github.com/well0924/rag_wiki_front)
- **의사결정 기록**: [decision-log](docs/decision-log.md) (선택지와 고른 이유, 감수한 점)

---

## 🎬 데모

https://github.com/user-attachments/assets/f9cc87d5-f28d-4cdc-8244-68a9f2909103

> 배속 영상(약 37초)입니다. 왼쪽 창은 demo-a, 오른쪽 창은 demo-b입니다.

| 항목 | 내용                                                                |
|---|-------------------------------------------------------------------|
| 배포 주소 | https://rag-wiki-front.vercel.app/                                |
| 운영 시간 | 비용 절감을 위해 **매일 새벽 2시에 서버를 중지**합니다. 접속이 안 되면 아침 8시 이후에 다시 시도해 주세요. |

**영상에서 보여 주는 것**

| 계정 | 소속 그룹 |
|---|---|
| demo-a | 경영지원팀(OWNER), 플랫폼개발팀(OWNER) |
| demo-b | 플랫폼개발팀(MEMBER) |

1. **같은 질문, 다른 권한:** 두 계정이 동시에 "연차는 며칠이야?" → demo-a는 `연차_휴가_규정 · 경영지원팀` 출처와 함께 답하고, 경영지원팀이 아닌 demo-b는 **찾을 수 없다고 답함**
2. demo-a가 플랫폼개발팀에 문서 2개를 업로드 → "2개를 플랫폼개발팀에 공개했습니다", 처리 상태 `COMPLETED`
3. demo-a: "캐시 기본 TTL은 얼마야?" → **방금 올린 문서**를 출처로 "10분"
4. demo-b: 같은 질문 → 같은 플랫폼개발팀 멤버라 **바로 같은 답**
5. demo-b: "주차 규정은 어떻게 돼?" → 어느 문서에도 없어서 지어내지 않고 찾을 수 없다고 답함 (환각 방지)

> 검색은 질문한 사람이 읽을 수 있는 문서만 후보로 남긴 뒤에 합니다. 모델에게 "비공개 내용은 말하지 마"라고 지시하는 방식이 아닙니다.

**직접 체험해 보기**
1. 회원가입 후 그룹을 만듭니다. 만든 사람이 OWNER가 됩니다.
2. TXT, MD, PDF, DOCX 문서를 그룹에 공개해 업로드합니다. 상태가 `COMPLETED`가 되면 검색할 수 있습니다.
3. 문서 내용을 질문해 보고, 문서에 없는 내용도 물어보세요. 근거가 없으면 지어내지 않고 찾을 수 없다고 답합니다.
4. 다른 계정을 하나 더 만들어 그룹에 넣거나 빼면서 같은 질문을 하면, 권한에 따라 답이 갈리는 것을 확인할 수 있습니다.

---

## 🛠️ 기술 스택

| 구분 | 기술 |
|---|---|
| Language | Kotlin |
| Framework | Spring Boot 3.x |
| Security | Spring Security + JWT + Redis Blacklist + Google OAuth2 |
| DB | PostgreSQL (+ pgvector, 벡터 테이블은 AI 서버 소유) |
| Cache / MQ | Redis (캐시, Refresh Token, Blacklist, 로그인 교환 코드, Streams) |
| Async | Kotlin Coroutines |
| ORM | Spring Data JPA (Hibernate 6) |
| Batch | Spring Batch (벡터 DB 정합성 배치) |
| Test | JUnit5 · Mockito-Kotlin · SpringBootTest |
| CI / 배포 | GitHub Actions · Jib · GHCR · Docker Compose · Caddy |

---

## 🏗️ 전체 아키텍처

![rag_wiki 배포 구조](docs/images/architecture.png)

> 점선 상자는 아직 구현 전(예정)입니다. 데이터 구조(ERD), 권한 규칙, 회원·그룹·문서 수명주기, Redis 키 구조는 [비즈니스 로직 상세](docs/business-logic.md)에 정리했습니다.
> 사내 부서 위키에서 범용 그룹 워크스페이스로 바꾸면서 권한 모델이 어떻게 달라졌는지는 [권한 모델 변경](docs/permission-model-change.md)에 있습니다.

| 구분 | Spring Boot (이 저장소) | FastAPI (AI 서버) |
|---|---|---|
| 인증 / 권한 | JWT, 구글 로그인, 그룹(OWNER / MEMBER) 권한 판정 | 전달받은 그룹 ID로 검색 범위 제한 |
| 문서 | 업로드 검증, 텍스트 추출, 원본 저장, 상태 관리 | 청킹, 임베딩, pgvector 적재 |
| 검색 | 검색 기록 / 피드백 저장 | 벡터 검색, LLM 답변 생성, 환각 방지 |

---

## 📁 패키지 구조

```
wiki_project/
├── common/
│   ├── exception/            ← 공통 예외, 에러코드
│   └── batch/                ← documentHardDeleteJob (벡터 DB 정합성 배치)
├── member/
│   ├── application/          ← MemberService, AuthService, GroupService(OWNER 권한), MemberQueryService, AdminService
│   ├── domain/               ← MemberModel(data class), Entity, Mapper
│   └── infrastructure/
│       ├── security/         ← JWT, Filter, Provider, OAuth2, 로그인 교환 코드
│       └── repository/
├── document/
│   ├── application/          ← DocumentService (코루틴 + Redis Streams), FileStorage, 멈춤 문서 스케줄러
│   ├── infrastructure/       ← 텍스트 추출기, 로컬 파일 저장소, FastAPI 클라이언트
│   └── domain/
└── searchhistory/
    ├── application/          ← SearchUsecase (RAG 파이프라인 파사드), 검색 기록 / 피드백
    └── domain/
```

---

## 🔐 인증 시스템

### 설계 포인트

Spring Security를 기본 설정 없이 전부 커스텀했습니다.
라이브러리 내부(`ProviderManager`, `AuthenticationProvider`) 동작 방식을 직접 분석하고 아래 구조를 설계했습니다.

```mermaid
flowchart TD
    R["요청"] --> JE["JwtExceptionFilter<br/>JWT 예외 → JSON 응답 변환"]
    JE --> JA["JwtAuthenticationFilter<br/>토큰 검증 + Redis 블랙리스트 조회"]
    JA --> CTL["컨트롤러"]
    AI["AI 서버 콜백"] --> IK["InternalApiKeyFilter<br/>공유 키 검증 → ROLE_INTERNAL"]
    IK --> CTL
    L["로그인 요청"] --> CAM["CustomAuthenticationManager"]
    CAM --> P1["CustomAuthenticationProvider<br/>일반 ID/PW 로그인"]
    CAM --> P2["GoogleOAuth2AuthenticationProvider<br/>소셜 로그인 + JIT 가입"]
```

### 주요 전략

| 전략 | 내용 |
|---|---|
| **JWT Blacklist** | 로그아웃/탈퇴 시 Access Token을 Redis에 TTL로 등록하여 재사용 차단 |
| **RTR** | 재발급 시 구 Refresh Token 교체. 불일치 시 탈취 의심으로 토큰/캐시 즉시 파기 |
| **Redis 캐시** | `UserCacheData(MemberModel + groupIds + isAdmin)` 통합 캐싱으로 매 요청 DB I/O 방지 |
| **관리자 범위 제한** | `isAdmin`은 관리자 화면(`/admin/**`)과 검색 품질 지표에만 사용. 문서 열람·다운로드·검색은 관리자도 소속 그룹 기준 |
| **Soft Delete 가드** | 일반/소셜 로그인 양쪽 Provider에서 동일한 탈퇴 계정 차단 로직 적용 |
| **내부 API 분리** | AI 서버 전용 API(`/api/v1/internal/**`)는 공유 키로만 접근, 외부에서는 Caddy가 경로 자체를 차단 |

### 구글 로그인 — 일회용 코드 교환

로그인 성공 후 토큰을 리다이렉트 URL에 그대로 실으면 브라우저 기록, 서버 접근 로그, `Referer` 헤더로 토큰이 새어 나갑니다.
그래서 URL에는 **30초 동안 한 번만 쓸 수 있는 코드**만 싣고, 프론트가 POST 요청으로 토큰과 교환합니다.

```mermaid
sequenceDiagram
    autonumber
    participant B as 브라우저
    participant SB as Spring Boot
    participant G as Google
    participant R as Redis

    B->>SB: GET /oauth2/authorization/google
    SB-->>B: Google 로그인 화면으로 리다이렉트
    B->>G: 로그인 / 동의
    G-->>B: /login/oauth2/code/google?code=...
    B->>SB: 인가 코드 전달
    SB->>G: 토큰 + 사용자 정보 조회
    SB->>SB: 이메일 인증 여부 / 허용 도메인 검사, JIT 가입
    SB->>R: SET oauth2:code:{난수} = 토큰 세트 (TTL 30초)
    SB-->>B: 프론트 /oauth2/redirect?code={난수}
    B->>SB: POST /api/v1/auth/oauth2/token {code}
    SB->>R: GET + DEL (Lua, 원자적 1회 사용)
    SB-->>B: accessToken, refreshToken
```

| 항목 | 내용 |
|---|---|
| 코드 | 256bit `SecureRandom` 난수 (URL-safe Base64), 30초 TTL |
| 1회 사용 | `GET`과 `DEL`을 Lua 스크립트로 묶어 동시에 두 번 요청해도 한 번만 성공 (`GETDEL`은 Redis 6.2+ 전용이라 Lua로 대체) |
| 이메일 인증 | `email_verified`가 아닌 구글 계정은 거부 (회원을 이메일로 식별하므로 기존 계정 탈취 방지) |
| 허용 도메인 | `SSO_ALLOWED_DOMAINS=company.com` 지정 시 해당 Google Workspace(`hd`) 소속 계정만 가입/로그인. 비우면 모든 구글 계정 허용 (시연용 기본값) |
| 실패 처리 | 거부 사유를 `OAuth2FailureHandler`가 받아 프론트 로그인 화면에 메시지로 표시 |

---

## 📄 문서 업로드 파이프라인

```mermaid
sequenceDiagram
    autonumber
    participant C as 컨트롤러
    participant S as DocumentService
    participant FS as 파일 저장소
    participant DB as PostgreSQL
    participant RS as Redis Streams
    participant AI as FastAPI 워커

    C->>C: 인증 / 그룹 권한 검증 (동기 영역)
    C->>S: 불변 Command 전달
    Note over S: withContext(Dispatchers.IO) — 여기서부터 비동기
    S->>S: 확장자 화이트리스트 + 텍스트 추출 (TXT, MD, PDF, DOCX)
    S->>FS: 원본 저장 (documents/{UUID}.{ext})
    S->>DB: 문서 메타데이터 + 그룹 권한 저장 (UPLOADED)
    S->>RS: XADD document:upload:stream (MAXLEN ~1000)
    S-->>C: documentId 즉시 응답
    RS-->>AI: 비동기 소비
    AI->>S: PATCH /api/v1/internal/documents/{id}/status (PROCESSING → COMPLETED)
```

Spring MVC 위에서 코루틴을 사용할 때 `ThreadLocal` 기반의 SecurityContext가 스레드 전환 시 유실되는 문제를,
**인증 완료 후 불변 Command 객체만 비동기 영역으로 전달**하는 방식으로 해결했습니다.

### 업로드 제한

여러 파일을 고르면 프론트가 **파일 1개당 요청 1번**으로 차례대로 보냅니다. 한 파일이 실패해도 나머지는 올라가고, 파일마다 결과가 따로 보입니다. ([결정 기록](docs/decision-log.md))

| 항목 | 제한 | 검사 위치 |
|---|---|---|
| 형식 | TXT, MD, PDF, DOCX | 프론트 + 서버 (확장자 화이트리스트) |
| 파일 크기 | 5MB | 프론트 + 서버 (`spring.servlet.multipart.max-file-size`, 환경변수로 조정) |
| 한 번에 고를 수 있는 파일 | 5개 | 프론트 |
| 제목 | 100자 | 프론트 + 서버 |
| 추출된 글자 수 | 200,000자 | 서버 (넘으면 저장 전에 거부 → 임베딩 비용과 처리 시간 상한) |

### 실패 대응

| 상황 | 처리 |
|---|---|
| 파일 형식 오류 / 텍스트 없음 / 글자 수 초과 | 저장 전에 검증·추출을 끝내고 거부 → 원본, DB, 스트림 어디에도 남지 않음 |
| 원본 저장 후 DB 저장 실패 | 저장한 원본 파일 삭제 (고아 파일 방지) |
| DB 저장 후 Streams 발행 실패 | 문서를 `FAILED`로 전환하고 503 응답 (UPLOADED 방치 방지) |
| AI 서버 처리 실패 | AI 서버가 최대 3회 재시도 후 DLQ로 격리, 재시도 성공 시 `FAILED → COMPLETED` 복구 |
| 상태 콜백이 끝내 오지 않음 | `StuckDocumentScheduler`가 30분 넘게 UPLOADED/PROCESSING인 문서를 `FAILED` 처리 |
| 스트림 무한 증가 | XADD 시 `MAXLEN ~1000` 근사 트리밍으로 최근 약 1,000건만 유지 |

```mermaid
stateDiagram-v2
    [*] --> UPLOADED: 업로드
    UPLOADED --> PROCESSING: 워커 처리 시작
    PROCESSING --> COMPLETED: 인덱싱 성공
    PROCESSING --> FAILED: 인덱싱 실패
    UPLOADED --> FAILED: 발행 실패 / 30분 초과
    FAILED --> PROCESSING: 워커 재시도
    FAILED --> COMPLETED: 늦게 도착한 성공 콜백
```

---

## 🔍 검색 파이프라인

```mermaid
sequenceDiagram
    autonumber
    participant FE as 프론트
    participant SB as Spring Boot
    participant AI as FastAPI
    participant DB as PostgreSQL

    FE->>SB: POST /api/v1/search {query}
    SB->>SB: 인증 캐시(없으면 DB)에서 소속 그룹 확인
    SB->>AI: POST /api/v1/rag/search (query, userGroupIds)
    AI-->>SB: answer + referencedChunkIds + sources
    SB->>DB: search_history 저장
    SB-->>FE: historyId + answer + sources (출처 문서, 유사도)
    FE->>SB: PATCH /api/v1/search-histories/{id}/feedback (👍 / 👎)
```

- 권한 필터, 유사도 하한, 출처 인용 강제 등 **환각 방지**는 AI 서버에서 처리합니다. ([AI 서버 README](https://github.com/well0924/rag_wiki_project_backend_ai#환각hallucination-방지))
- 응답의 `sources`로 프론트가 답변 근거 문서와 유사도를 보여 줍니다. 원문은 다운로드 API(`GET /api/v1/documents/{id}/download`, 소속 그룹 검사)로 받을 수 있고, 프론트의 다운로드 버튼은 아직 없습니다.
- 검색 기록과 피드백은 관리자 화면에서 품질이 낮은 답변(👎)을 찾아 문서를 보강하는 데 사용합니다.
- 관리자 화면의 품질 지표(`GET /api/v1/search-histories/admin/stats`)는 피드백을 남긴 검색만 분모로 👍 / 👎 비율을 계산하고, 피드백이 없으면 비율을 비워 둡니다.
- 검색 컨트롤러는 `suspend` 함수라 Spring MVC 비동기 요청으로 처리됩니다. 비동기 요청 시간 제한(`spring.mvc.async.request-timeout`, 70초)을 AI 서버 호출 제한(WebClient 60초)보다 길게 두고, 그래도 넘으면 503과 재시도 안내 메시지를 반환합니다.

### 검색 품질 평가와 개선

시연 준비 중 "배포는 언제 해?"는 답하는데 "정기 배포는 언제 해?"는 관련 문서를 찾지 못하는 경우를 발견했습니다.
정답 문서의 유사도(0.276)가 유사도 하한(0.3)보다 낮았기 때문입니다. 바로 고치기보다 평가셋을 만들어 먼저 측정했습니다.

- **측정:** 평가셋 50문항 (문서와 다른 표현, 권한 밖 문서, 어디에도 없는 질문 포함)
- **원인:** 실패 10건 중 8건은 순위가 아니라 점수가 하한에 못 미친 경우였습니다. 문서 전체가 청크 1개라 여러 주제가 섞여 점수가 흐려졌습니다.
- **개선:** 마크다운 제목(#, ##) 단위로 청크를 나누고, 점수가 전체적으로 오른 만큼 하한을 0.3 → 0.32로 다시 맞췄습니다.

| | 정답 문서 검색률(hit@3) | 거절 정확도 | 권한 누수 |
|---|---|---|---|
| 개선 전 | 74% | 83% | 0건 |
| 개선 후 | **92%** | 83% | 0건 |

> 운영 서버에서 같은 평가셋으로 측정했습니다. 남은 실패 5건은 모두 질문의 단어가 문서와 다른 경우라, 키워드 검색 혼합이 다음 후보입니다.

자세한 평가 방법과 하한별 결과는 [AI 서버 README](https://github.com/well0924/rag_wiki_project_backend_ai#-검색-평가), 
결정 과정은 [결정 기록](docs/decision-log.md)에 있습니다.

---

## 🗂️ Spring Batch — 벡터 DB 정합성 관리

### 설계 배경

RDB와 Vector DB를 분리한 구조에서 문서 삭제 시 정합성 문제가 발생합니다.
Soft Delete로 표시된 문서의 벡터 청크와 원본 파일이 남아 있으면 저장 공간이 낭비되고,
검색 쿼리의 필터가 하나라도 빠지면 삭제된 문서가 답변에 섞일 수 있습니다.
`documentHardDeleteJob`이 매일 03:00에 실행되어 이를 정리합니다.

### 처리 흐름

```mermaid
flowchart TD
    RD["READER<br/>JpaPagingItemReader<br/>isDeleted = true 문서를 100건 단위 조회"] --> PR["PROCESSOR<br/>WebClient → DELETE /api/v1/rag/vector/clear/{id}<br/>pgvector 청크 삭제 후 원본 파일 삭제"]
    PR -->|성공| WR["WRITER<br/>권한 매핑 + 문서 RDB Hard Delete"]
    PR -->|실패| SK["Writer 미실행 · 청크 롤백<br/>RDB 데이터 보존 → 다음 실행에서 재시도"]
```

### 핵심 설계 포인트

| 항목 | 내용 |
|---|---|
| **처리 순서** | Vector DB 삭제 선행 후 RDB Hard Delete — 순서 역전 시 고아 벡터 청크 잔존 위험 |
| **청크 크기** | 100건 단위 트랜잭션으로 메모리 부하 분산 |
| **페이지 고정** | 처리한 행이 삭제되어 조회 결과가 앞당겨지므로 항상 0페이지를 읽도록 고정 (페이지 건너뜀 방지) |
| **안전 장치** | Processor 실패 시 Writer 미실행 → RDB 데이터 보존 |
| **트랜잭션 관리** | `PlatformTransactionManager` 위임으로 수동 begin/commit 제거 |

> Soft Delete 이후 배치 실행 전까지 벡터 청크가 잔존하지만,
> AI 서버의 검색 쿼리가 `documents.is_deleted = false` 조건으로 즉시 제외하므로 검색 결과에 노출되지 않습니다.

---

## 🔥 트러블슈팅

### 1. UserGroupMemberId 복합키 인덱스 최적화

```kotlin
class UserGroupMemberId(
    var member: Long? = null,  // 선두 컬럼 → user_id 단일 조건 조회 시 PK 인덱스 활용
    var group: Long? = null
) : Serializable
```

`member(user_id)`를 복합 PK의 선두 컬럼으로 배치하여 PostgreSQL B-Tree 인덱스의
**Index Only Scan**을 유도했습니다. 별도 인덱스 없이 `user_id` 단일 조건 조회가 가능합니다.

### 2. MemberModel data class 전환

초기 설계에서 `class`로 작성된 도메인 모델이 `copy()` 미사용으로 인해
상태 변경 메서드마다 `isDeleted` 등 필드가 누락되는 버그가 잠재되어 있었습니다.

`data class`로 전환하여 `copy()`를 통한 불변 복사본 반환으로 리팩터링했습니다.

```kotlin
// 변경 전 - 필드 누락 위험
fun withdraw(): MemberModel {
    return MemberModel(id, email, password, userName, role, createdAt, LocalDateTime.now())
    // isDeleted 누락 → Soft Delete 미작동
}

// 변경 후
fun withdraw(): MemberModel {
    check(!this.isDeleted) { "이미 탈퇴한 회원입니다." }
    return copy(isDeleted = true, updatedAt = LocalDateTime.now())
}
```

### 3. Redis 캐시 구조 개선

초기에 `MemberModel`만 캐싱하여 캐시 히트 시에도 `groupIds` 조회를 위해 DB를 재조회하는 문제가 있었습니다.

`UserCacheData`로 통합하여 캐시 히트 시 DB 조회를 완전히 우회하도록 개선했습니다.

```kotlin
data class UserCacheData(
    val member: MemberModel,
    val groupIds: List<Long>,
    val isAdmin: Boolean
)
```

### 4. 소셜 로그인 토큰의 URL 노출

초기에는 로그인 성공 후 `/oauth2/redirect?accessToken=...&refreshToken=...`으로 토큰을 직접 넘겼습니다.
이 방식은 토큰이 브라우저 방문 기록과 서버 접근 로그에 남고, 다른 사이트로 이동할 때 `Referer` 헤더로도 전달될 수 있습니다.
Redis에 토큰을 보관하고 30초짜리 일회용 코드만 넘긴 뒤 POST로 교환하도록 바꿨습니다. ([구글 로그인 — 일회용 코드 교환](#구글-로그인--일회용-코드-교환))

### 5. 첫 검색만 시간 초과로 실패

서버를 켠 뒤 첫 검색에서 `AsyncRequestTimeoutException`이 발생했습니다.
`suspend` 컨트롤러는 Spring MVC 비동기 요청으로 처리되는데, 비동기 요청의 기본 시간 제한(30초)이 AI 서버 호출 제한(WebClient 60초)보다 짧았습니다.
여기에 AI 서버가 첫 요청 때 임베딩 모델을 불러오느라 응답이 늦어지면서 30초를 넘겼습니다.

| 조치 | 내용 |
|---|---|
| 시간 제한 정렬 | `spring.mvc.async.request-timeout=70s`로 WebClient(60초)보다 길게 설정 |
| 실패 응답 | 시간 초과 시 500 대신 503과 "잠시 후 다시 시도" 안내 (`GlobalExceptionHandler`) |
| 원인 제거 | AI 서버가 기동 시 임베딩 모델을 미리 불러오도록 변경 (AI 서버 저장소) |

### Redis CLI 한글 깨짐 (Windows PowerShell)

Windows PowerShell 기본 인코딩(CP949)과 Python Worker의 UTF-8 디코딩 불일치로 한글이 깨지는 현상 발생.

```powershell
chcp 65001  # UTF-8로 전환 후 redis-cli 실행
```

Worker에 인코딩 Fallback도 추가하여 운영 환경과 무관하게 방어 처리했습니다.

### Mockito + Kotlin Non-Null NPE

`any()`가 null을 반환하여 Kotlin non-null 타입에서 NPE 발생.
`mockito-kotlin` 라이브러리로 교체하여 해결했습니다.

### 코루틴 suspend 함수 단위 테스트

AssertJ의 `assertThatThrownBy` 람다 안에서 `suspend` 함수 호출 불가 문제.
`org.junit.jupiter.api.assertThrows`로 전환하여 해결했습니다.

---

## ✅ 테스트

| 테스트 | 내용 |
|---|---|
| `MemberModelTest` / `UserGroupModelTest` | 도메인 비즈니스 규칙 단위 테스트 |
| `AdminServiceTest` | 관리자 권한 승격, 그룹 지정, 강제 탈퇴 |
| `UserGroupServiceTest` | 그룹 생성·수정·삭제, 그룹 이름은 내가 만든(OWNER) 그룹 안에서만 중복 불가, OWNER만 멤버 추가(이메일)·제외 가능, OWNER는 제외 불가, 그룹 밖 사용자의 멤버 조회 차단 |
| `MemberQueryServiceTest` | 관리자도 일반 회원과 같이 소속 그룹 ID만 받음 |
| `GlobalExceptionHandlerTest` | 검증 실패 400, 내부 예외 메시지 숨김, 비동기 시간 초과 503 |
| `AuthServiceTest` | 로그인, 토큰 재발급, 탈취 의심 강제 파기, 소셜 로그인 코드 교환 |
| `JwtTokenProviderTest` / `CustomUserDetailsServiceTest` | 토큰 발급·검증, 캐시 히트 시 DB 미조회 |
| `CustomOAuth2UserServiceTest` | 이메일 미인증 거부, 허용 도메인(Workspace) 제한 |
| `OAuth2SuccessHandlerTest` / `OAuth2LoginCodeRepositoryTest` | 리다이렉트 URL에 토큰 미포함, 코드 1회 사용·TTL (실제 Redis) |
| `DocumentServiceTest` | 업로드 검증, 글자 수 상한(초과 시 저장 없이 거부), 원본 저장/롤백, 발행 실패 시 FAILED, 권한 가드, 다운로드 |
| `DocumentTextExtractorTest` / `LocalFileStorageTest` | 형식별 텍스트 추출, 경로 조작 차단 |
| `DocumentHardDeleteJobTest` | 청크 크기(100) 초과 시에도 페이지 건너뜀 없이 전부 영구 삭제 |
| `StuckDocumentSchedulerTest` | 시간 초과 문서 FAILED 처리 |
| `InternalDocumentApiSecurityTest` | 내부 API 공유 키 인증 |
| `PythonClientConfigTest` / `SearchUsecaseTest` / `SearchHistoryServiceTest` | AI 서버 응답 파싱(sources 포함), 출처별 공개 그룹 이름(근거 없으면 조회 생략), 검색 기록 / 피드백, 품질 지표 비율(피드백 0건이면 비율 없음) |
| `DocumentPermissionRepositoryTest` | 출처의 공개 그룹 이름은 요청자가 속한 그룹만 반환 (다른 그룹 이름 노출 방지) |
| `UserGroupMemberRepositoryTest` | 복합키 저장 및 인덱스 조회, OWNER 기준 그룹 이름 중복 조회 (남의 그룹·MEMBER 그룹·수정 중인 자기 그룹 제외) |

---

## 🚀 CI / 배포

```mermaid
flowchart LR
    PR["PR / main push"] --> CI["CI<br/>pgvector + Redis 서비스 위에서 전체 테스트"]
    D["deploy 워크플로<br/>(수동 실행)"] --> JIB["Jib 이미지 빌드<br/>ghcr.io/well0924/wiki-backend"]
    JIB --> OPEN["보안 그룹에 러너 IP 임시 허용<br/>(SSH 22)"]
    OPEN --> EC2["EC2 단일 서버<br/>docker compose pull backend && up -d"]
    EC2 --> CLOSE["러너 IP 허용 제거<br/>(실패해도 항상 실행)"]
```

SSH(22)는 평소 관리자 IP에만 열어 둡니다. GitHub Actions 러너는 실행할 때마다 IP가 바뀌므로, 배포하는 동안만 그 IP를 보안 그룹에 추가하고 끝나면 지웁니다. 22번을 전체에 여는 방법 대신 이 방식을 고른 이유는 [결정 기록](docs/decision-log.md)에 있습니다.

`deploy/` 디렉터리에 단일 서버 구성이 있습니다.

| 파일 | 내용 |
|---|---|
| `docker-compose.yml` | Caddy, Spring Boot, FastAPI, PostgreSQL(pgvector), Redis(AOF) |
| `Caddyfile` | 자동 HTTPS, `/api/v1/internal/*` 외부 차단 |
| `.env.example` | 서버 환경변수 예시 (`SSO_ALLOWED_DOMAINS` 등) |
| `setup-ec2.sh` | Docker 설치, 디렉터리 / 업로드 볼륨 준비 |

---

## 🔗 관련 저장소

- Python FastAPI RAG 서버: [rag_wiki_project_backend_ai](https://github.com/well0924/rag_wiki_project_backend_ai)
- Next.js 프론트: [rag_wiki_front](https://github.com/well0924/rag_wiki_front)
