# Context7 프록시 허용 요청 — 보안 검토 자료

> 결재 상신용 기술 자료.
> 아래 내용은 **소스 코드를 직접 읽고 확인**했다. 출처는 각 항목에 표기했다.
> 확인하지 못한 것은 **[미확인]** 으로 표시했다. 그대로 두고 결재에 올려라 — 모르는 것을 아는 것처럼 쓰면 검토가 무의미해진다.
>
> 검토 대상: `upstash/context7` — **커밋 `eb7ac502f6e83692363375d3088d550afa298a60`**
> (날짜가 아니라 커밋으로 고정한다. 그래야 검토자가 같은 코드를 볼 수 있다.)
> 재현: `git clone https://github.com/upstash/context7 && git checkout eb7ac502f6e83692363375d3088d550afa298a60`

---

## 1. 요청 내용 요약

| | |
|---|---|
| **소프트웨어** | Context7 MCP Server (`@upstash/context7-mcp`) |
| **라이선스** | **MIT** (소스 전체 공개: `github.com/upstash/context7`) |
| **용도** | 오픈소스 라이브러리 공식 문서를 최신 상태로 조회 |
| **요청 사항** | 아래 도메인 프록시 허용 |
| **동작 위치** | 개발자 PC의 **로컬 프로세스** (stdio) |

### 허용 요청 도메인

| 도메인 | 용도 | 필수 여부 |
|---|---|---|
| `context7.com` | 문서 조회 API (`/api/v2/libs/search`, `/api/v2/context`) | **필수** |
| `registry.npmjs.org` | 프로그램 자체를 내려받음 (`npx -y @upstash/context7-mcp`) | 조건부 — 아래 참고 |

> **`registry.npmjs.org`를 빼고 싶다면:** 패키지를 사전 반입해 로컬 설치하면 npm 접근이 불필요해진다.
> 기본 설치 방식이 `npx -y`라 실행할 때마다 npm에서 받아오는 구조다. 이건 **프록시 허용 범위를 줄이고 싶을 때 협상 카드**가 된다.

---

## 2. 무엇이 전송되는가 (소스 확인 결과)

### 전송되는 것

**요청 URL 파라미터** (출처: `packages/mcp/src/lib/api.ts:116-155`)

| 항목 | 내용 |
|---|---|
| `query` | 조회하려는 질문/주제 문자열 |
| `libraryName` / `libraryId` | 라이브러리 이름·ID (예: `/vercel/next.js`) |

**요청 헤더** (출처: `packages/mcp/src/lib/encryption.ts:36-58`)

| 헤더 | 내용 |
|---|---|
| `X-Context7-Source` | 고정값 `mcp-server` |
| `X-Context7-Server-Version` | 서버 버전 |
| `X-Context7-Client-IDE` / `-Client-Version` | 사용 중인 IDE 종류·버전 |
| `X-Context7-Transport` | 전송 방식 |
| `mcp-session-id` | 세션 식별자 |
| `mcp-client-ip` | 클라이언트 IP — **암호화 여부는 아래 참고** |
| `Authorization` | API 키 설정 시에만 |

> **클라이언트 IP:** 암호화 함수가 있으나 `CLIENT_IP_ENCRYPTION_KEY`가 없으면 **평문으로 폴백**한다
> (출처: `encryption.ts:14-18`). 다만 로컬 stdio 실행 시 이 값이 채워지는지는 **[미확인]** 이다.
> 정확히 확인하려면 프록시 로그에서 실제 요청 헤더를 보면 된다.

### 전송되지 않는 것 — 근거 있음

**이 프로그램은 소스 코드를 읽을 능력이 없다.**

파일시스템 접근 코드를 전수 검사한 결과, 존재하는 것은 두 개뿐이다 (출처: `packages/mcp/src/lib/`):

```
api.ts:60        커스텀 CA 인증서 파일 읽기 (사내 인증서용, 아래 4번)
constants.ts:6   자기 자신의 package.json (버전 표시용)
```

**소스 파일을 읽는 코드, 디렉터리를 훑는 코드, 작업 폴더에 접근하는 코드가 없다.**
(`readFile`/`readdir`/`glob`/`process.cwd` 전수 검색 결과)

즉 **프로그램이 자동으로 사내 코드를 수집해 보내는 경로는 존재하지 않는다.**

---

## 3. ⚠️ 실제 리스크 — 여기가 검토의 핵심

**`query` 문자열은 AI 모델이 작성한다.** 프로그램이 정하는 게 아니다.

따라서 이론상 모델이 질문에 사내 코드 조각을 포함시킬 수 있다.
개발사도 이 점을 인지하고 있으며, 툴 정의에 다음 지시를 **명시적으로 박아두었다**
(출처: `packages/mcp/src/index.ts:175, 239`):

> "The query is sent to the Context7 API for processing. **Do not include any sensitive or confidential information such as API keys, passwords, credentials, personal data, or proprietary code in your query.**"

**단, 이것은 모델에 대한 '지시'이지 기술적 '차단'이 아니다.**
지시를 어기는 경우가 이론상 가능하며, 이를 프로그램이 강제로 막지는 않는다.

### 이 리스크를 어떻게 볼 것인가

| 관점 | 내용 |
|---|---|
| 설계 의도 | 라이브러리 이름 + 질문 주제만 보내도록 설계됨. 코드 전송은 용도가 아님 |
| 실제 전송량 | 질문 한 문장 수준 (예: "How to configure Kafka consumer group in Spring Boot") |
| 최악의 경우 | 모델이 지시를 어기고 질문에 코드 스니펫을 붙임 |
| 비교 대상 | **Claude Code 자체가 이미 사내 코드를 Anthropic API로 전송한다.** 그게 이미 승인된 상태라면, Context7이 추가하는 노출면은 그보다 작다 |

> 🛑 **마지막 항목이 이 결재의 핵심 논점이지만, 확인 전에는 쓰지 마라.**
>
> "Claude Code가 이미 코드를 보내니 Context7은 노출면을 늘리지 않는다"는 논리는
> **사내 Claude 승인 범위에 코드 전송이 포함돼 있을 때만** 성립한다. **[미확인 — 회사 정책]**
>
> **이걸 먼저 확인하라. 결재 문서를 쓰기 전에.**
> 확인 결과에 따라:
>
> | 사내 Claude 승인 범위 | 이 논점 |
> |---|---|
> | 코드 전송 포함해 승인됨 | **써라.** 가장 강한 논거다 |
> | 승인 범위가 불명확/제한적 | **쓰지 마라.** 오히려 "Claude Code 자체를 재검토하자"로 불이 번진다 |
>
> 아래 5번 결재 문구 초안은 이 논점을 **일부러 빼고** 썼다. 확인되면 그때 넣어라.

### 리스크 완화 수단

| 수단 | 방법 |
|---|---|
| 프록시 로그 감사 | 요청이 `context7.com`으로만 가는지, `query` 내용이 뭔지 로그로 확인 가능 (HTTPS 검사 시) |
| 도메인 최소화 | 패키지 사전 설치로 `registry.npmjs.org` 제외 |
| 시범 운영 | 소수 인원에게 먼저 허용하고 프록시 로그로 실제 전송 내용 검증 후 확대 |

---

## 4. 사내 인프라 호환성 — 좋은 소식

Context7은 **기업 환경을 명시적으로 지원한다** (출처: `packages/mcp/src/lib/api.ts:57-75`, env 전수 조사):

| 환경 | 지원 |
|---|---|
| **HTTP 프록시** | `HTTP_PROXY` / `HTTPS_PROXY` 환경변수 지원 ✅ |
| **사내 CA 인증서** (TLS 검사) | `NODE_EXTRA_CA_CERTS` 로 사내 인증서 주입 가능 ✅ |
| API 키 | `CONTEXT7_API_KEY` (선택) |
| 엔드포인트 변경 | `CONTEXT7_API_URL` 로 override 가능 |

**사내 프록시가 TLS 인스펙션을 하더라도 `NODE_EXTRA_CA_CERTS`로 사내 CA를 넣으면 동작한다.**
프록시 허용만 나면 기술적 걸림돌은 없다.

---

## 5. 결재 요청 문구 (초안)

> **요청:** 개발 생산성 도구 Context7의 외부 도메인 접속 허용
>
> **대상 도메인:** `context7.com` (필수), `registry.npmjs.org` (조건부)
>
> **용도:** 오픈소스 라이브러리(Spring, React, Kafka 등)의 공식 문서를 최신 버전으로 조회.
> AI 코딩 도구가 오래된 정보로 잘못된 코드를 생성하는 문제를 줄임.
>
> **전송 데이터:** 라이브러리 이름과 질문 주제 문자열.
> 소스 코드를 자동 수집·전송하는 기능은 **소스 코드 검토 결과 존재하지 않음** (파일시스템 접근 코드 없음).
> 단, 질문 문자열은 AI가 작성하므로 지시 위반 시 코드 조각이 포함될 가능성은 이론상 존재함.
> 도구 자체에 "기밀 정보·독점 코드를 질문에 포함하지 말 것"이 명시되어 있음.
>
> **소프트웨어 성격:** MIT 라이선스, 소스 전체 공개, 개발자 PC 로컬 프로세스로 동작.
>
> **사내 인프라 호환:** 프록시 및 사내 CA 인증서 지원 확인됨.
>
> **완화 방안:** 시범 인원 대상 선허용 후 프록시 로그로 실제 전송 내용 검증, 이후 확대.

---

## 6. 결재가 거부되면

**Context7 없이도 팀은 굴러간다.** 이건 있으면 좋은 것이지 없으면 막히는 게 아니다.
거부되면 이 플러그인만 빼고 나머지를 배포하면 된다.

**중요:** 스킬·커맨드만 있는 플러그인은 네트워크를 쓰지 않으므로 **결재 대상이 아니다.**
Context7 결재를 기다리느라 나머지 배포를 멈추지 마라. 분리해서 진행하라.

---

## 부록. 검증 방법 (검토자용)

보안팀이 직접 확인하려면:

```bash
# 소스 받기 — 검토 시점과 같은 커밋으로 고정해야 아래 줄번호가 맞는다
git clone https://github.com/upstash/context7.git
cd context7 && git checkout eb7ac502f6e83692363375d3088d550afa298a60 && cd ..

# 파일시스템 접근 코드 전수 검사 — CA 인증서와 자기 package.json 외에 없어야 정상
grep -rnE "readFile|readdir|glob|process\.cwd" context7/packages/mcp/src/

# 외부 통신 엔드포인트 확인
grep -rn "fetch(\|new URL(" context7/packages/mcp/src/lib/api.ts

# 전송 헤더 확인
grep -n -A22 "function generateHeaders" context7/packages/mcp/src/lib/encryption.ts

# 툴이 모델에게 주는 지시 확인
grep -n "Do not include any sensitive" context7/packages/mcp/src/index.ts
```
