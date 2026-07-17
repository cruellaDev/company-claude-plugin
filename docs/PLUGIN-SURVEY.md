# 공개 플러그인 조사 — Java/Kotlin/Spring/TS/React/K8s/Kafka

> 조사 대상: Claude 공식 마켓플레이스 `claude-plugins-official` **전체 256개**.
> 로컬 캐시의 실제 매니페스트를 읽어 확인했다. 추측 아님.
> 조사일 2026-07-17.

---

## 0. 결론 세 줄

1. **스택 절반이 공백이다.** Spring·Kubernetes·Kafka·Gradle/Maven용 플러그인은 **존재하지 않는다.**
2. **가장 값어치 있는 건 LSP 3종**(Java·Kotlin·TypeScript)이고, **결재가 필요 없다.** 반입만 하면 된다.
3. **개발 워크플로 플러그인 대부분은 스킬뿐이라 네트워크를 안 쓴다.** 결재 없이 오늘 배포 가능하다.

---

## 1. 🟢 결재 불필요 — 지금 배포 가능

**네트워크를 쓰지 않는다.** 마크다운 스킬이거나 로컬 프로세스뿐이다. 프록시 결재 대상이 아니다.

### LSP 3종 — 님 스택에서 가장 값어치 있음

| 플러그인 | 대상 | 제작 |
|---|---|---|
| `jdtls-lsp` | **Java** (Eclipse JDT.LS) | Anthropic 공식 |
| `kotlin-lsp` | **Kotlin** | Anthropic 공식 |
| `typescript-lsp` | **TypeScript/JS/React** (.ts .tsx .js .jsx) | Anthropic 공식 |

**왜 중요한가:** Claude가 코드를 문자열이 아니라 **구조로** 보게 된다 — 정의로 이동, 참조 찾기, 타입 오류 인식. Java/Kotlin 대형 코드베이스에서 이게 있고 없고는 차이가 크다.

> ⚠️ **플러그인은 바이너리를 동봉하지 않는다.** 내용물이 LICENSE와 README뿐이고, `jdtls` / `kotlin-lsp` / `typescript-language-server`가 **PATH에 있다고 가정**만 한다.
> **→ 언어 서버 자체를 별도 반입해야 한다. 결재가 아니라 반입 문제다.**

| 바이너리 | 출처 |
|---|---|
| `jdtls` | Eclipse JDT.LS 배포판 |
| `kotlin-lsp` | JetBrains |
| `typescript-language-server` | npm 패키지 |

### 개발 워크플로 — 스킬만, 네트워크 0

| 플러그인 | 용도 |
|---|---|
| `code-review` | 변경분 코드 리뷰 |
| `pr-review-toolkit` | PR 리뷰 (에이전트 여러 종) |
| `feature-dev` | 기능 개발 워크플로 |
| `code-modernization` | 레거시 현대화 (Java 8→17/21 같은 버전 업리프트 포함) |
| `code-simplifier` | 코드 단순화 |
| `commit-commands` | 커밋·PR 생성 |
| `security-guidance` | 보안 리뷰 |
| `frontend-design` | 프론트엔드 UI 설계 |
| `claude-code-setup` | **코드베이스 분석해서 Claude 설정 추천** — 온보딩에 유용 |
| `claude-md-management` | CLAUDE.md 관리 |
| `skill-creator` / `plugin-dev` | 자체 스킬·플러그인 제작용 |

> `code-modernization`에 Java 버전 업리프트가 들어있다. Spring Boot 2→3 같은 작업이 있으면 볼 만하다.

---

## 2. 🔴 결재 필요 — 외부 API 호출

| 플러그인 | 통신처 | 비고 |
|---|---|---|
| `context7` | `context7.com` + `registry.npmjs.org` | **`CONTEXT7-SECURITY-REVIEW.md` 참고** |
| `serena` | 설치 시 `github.com` + PyPI | 의미 기반 코드 분석. 설치 후엔 로컬 동작 |

**미조사** (로컬 캐시에 없어 매니페스트를 못 읽음): `semgrep`, `sonarqube`, `sourcegraph`, `jfrog`, `sonatype-guide`, `teamcity-cli`.
사내에 해당 서버가 있으면 볼 가치가 있다. **다만 아래 함정을 먼저 읽어라.**

---

## 3. ⚠️ 함정 — `gitlab` 플러그인은 사내 GitLab에 못 쓴다

```json
// gitlab 플러그인의 .mcp.json — 실제 내용
{ "gitlab": { "type": "http", "url": "https://gitlab.com/api/v4/mcp" } }
```

**`gitlab.com`이 하드코딩되어 있다.** 사내 자체호스팅 GitLab을 가리킬 수 없다.
사내 GitLab을 쓴다면 이 플러그인은 **무용지물이다.** 결재 올리지 마라.

> **교훈:** "사내에 그 서버가 있으니 이 플러그인 쓰면 되겠다"는 위험한 추론이다.
> `sonarqube`·`jfrog`·`sourcegraph`도 **호스트 설정이 가능한지 먼저 확인**해야 한다.
> 하드코딩이면 사내 인스턴스엔 못 붙는다. **결재보다 이 확인이 먼저다.**

---

## 4. ❌ 존재하지 않음 — 여기가 진짜 기회

| 스택 | 공개 플러그인 |
|---|---|
| **Spring / Spring Boot** | **없음** |
| **Kubernetes / Helm** | **없음** |
| **Kafka** | **없음** (Oracle Spark 커넥터 관련 1건뿐, 무관) |
| **Gradle / Maven** | **없음** |

256개 중 하나도 없다.

**이건 나쁜 소식이 아니라 방향 지시다.** 설령 있었더라도 범용 "Spring 잘하는 법"이었을 텐데, 그건 모델이 이미 안다. **팀원에게 실제로 값어치 있는 건 사내 관례다:**

- 우리 Spring 프로젝트 레이어 구조와 패키지 규칙
- 우리 Kafka 토픽 네이밍·파티션 전략·컨슈머 그룹 관례
- 우리 K8s 클러스터 배포 절차, 네임스페이스 규칙, 리소스 한도
- 우리 Gradle 멀티모듈 구성

**이건 공개 플러그인에 있을 수가 없고, 자체 스킬로만 만들 수 있다.**
네트워크도 결재도 필요 없다. → 3번 작업(사내 관례 스킬)

---

## 5. 권장 순서

```
[ ] 1. 스킬 전용 플러그인 먼저 배포          ← 결재 0, 오늘 가능
       code-review, pr-review-toolkit, commit-commands, claude-code-setup ...

[ ] 2. LSP 3종 — 언어 서버 바이너리 반입      ← 결재 0, 반입만
       팀 체감 효과가 가장 큼

[ ] 3. 사내 관례 스킬 제작                    ← 결재 0, 공백 메우기
       Spring / Kafka / K8s — 공개 플러그인에 없는 부분

[ ] 4. context7 결재                          ← 리드타임 긺, 병행
       CONTEXT7-SECURITY-REVIEW.md

[ ] 5. sonarqube / jfrog / sourcegraph 조사    ← 사내 서버 있을 때만
       호스트 설정 가능 여부 먼저 확인 (gitlab 함정)
```

**1·2·3은 결재를 기다릴 이유가 전혀 없다.** 4번 하나 때문에 전체를 묶지 마라.

---

## 6. 큐레이션 시 주의

외부 플러그인을 사내 마켓플레이스에 넣을 땐 **`sha`로 커밋을 고정하라.** README 참고.
고정하지 않으면 외부 레포 변경이 팀 전체에 조용히 반영된다.
