# 공개 플러그인 조사 — 사내 스택 기준

> 조사 대상: Claude 공식 마켓플레이스 `claude-plugins-official` **전체 256개**.
> 로컬 캐시의 실제 매니페스트를 읽어 확인했다. 추측 아님.
> 확인 못 한 것은 **[미확인]** 으로 표시했다.
> 조사일 2026-07-17.

---

## 0. 전제 — 사내 스택

```
코드        Bitbucket Data Center
이슈        Jira Data Center
위키        Confluence Data Center
CI/CD       Jenkins (사내 호스팅)
아티팩트     JFrog Artifactory (self-hosted)
            → PyPI / npm / Maven 리모트 저장소 프록시함 ✅
GitHub      Copilot용 지급 계정. 코드 호스트 아님
```

> **Jenkins에 "DC"는 없다.** 오픈소스라 처음부터 자체호스팅이고, Cloud/DC 이원화는 Atlassian 제품에만 있는 개념이다. 그냥 사내 Jenkins다. 그래서 DC 문제와 무관하다.

---

## 1. 결론 세 줄

1. **사내 스택 대응 플러그인은 사실상 없다.** Bitbucket·Jenkins·Spring·K8s·Kafka 전부 **0개**. `jfrog` 하나뿐이다.
2. **그 `jfrog` 하나는 쓸 수 있고 결재도 필요 없다.** 통신 상대가 사내 Artifactory다.
3. **값어치는 스택별 플러그인이 아니라 LSP 3종 + 스킬 전용 플러그인에 있다.** 전부 결재 불필요.

---

## 2. 🟢 결재 불필요 — 사내 통신 or 네트워크 0

### `jfrog` — 사내 스택 중 유일한 대응 플러그인

```json
// jfrog 플러그인의 .mcp.json — 실제 내용
{ "jfrog": { "type": "http", "url": "${JFROG_URL}/mcp" } }
```

**`JFROG_URL`이 변수다.** 사내 Artifactory를 가리킬 수 있다.
→ **통신 상대가 사내 서버이므로 프록시 결재 대상이 아니다.**

| 항목 | 내용 |
|---|---|
| 제작 | JFrog Ltd. 공식 |
| 라이선스 | Apache-2.0 |
| 설정 | `JFROG_URL`, `JFROG_ACCESS_TOKEN` |
| 기능 | Artifactory 저장소·빌드·권한 관리, 보안 감사, CVE 조회, 큐레이션 정책 |
| 요구사항 | `jf` CLI, `jq`, `curl`이 PATH에 있어야 함 |

> **[미확인]** MCP 레이어는 `${JFROG_URL}/mcp` 엔드포인트를 요구한다.
> **사내 self-hosted Artifactory 버전이 이걸 제공하는지 확인이 필요하다.**
> 없어도 무용지물은 아니다 — 이 플러그인은 **`jf` CLI + REST/GraphQL 기반 스킬 레이어를 따로 갖고 있어서** MCP 없이도 동작한다.

### LSP 3종 — 팀 체감이 가장 큰 부분

| 플러그인 | 대상 | 제작 |
|---|---|---|
| `jdtls-lsp` | **Java** (Eclipse JDT.LS) | Anthropic 공식 |
| `kotlin-lsp` | **Kotlin** | Anthropic 공식 |
| `typescript-lsp` | **TypeScript/JS/React** (.ts .tsx .js .jsx) | Anthropic 공식 |

Claude가 코드를 문자열이 아니라 **구조로** 본다 — 정의로 이동, 참조 찾기, 타입 오류 인식.
Java/Kotlin 대형 코드베이스에서 차이가 크다. **런타임 네트워크 0. 결재 불필요.**

> ⚠️ **플러그인은 바이너리를 동봉하지 않는다.** 내용물이 LICENSE와 README뿐이고,
> `jdtls` / `kotlin-lsp` / `typescript-language-server`가 **PATH에 있다고 가정**만 한다.
> **→ 언어 서버 반입이 필요하다. 결재가 아니라 조달 문제다.**

| 바이너리 | 조달 경로 |
|---|---|
| `typescript-language-server` | npm → **Artifactory npm-remote로 해결 가능** ✅ |
| `jdtls` | Eclipse JDT.LS 배포판 — **[미확인]** Artifactory Maven-remote로 되는지 확인 필요 |
| `kotlin-lsp` | JetBrains 배포 — **[미확인]** 조달 경로 확인 필요 |

### 스킬 전용 — 오늘 배포 가능

네트워크를 쓰지 않는다. 마크다운뿐이라 결재 대상이 아니다.

| 플러그인 | 용도 |
|---|---|
| `code-review` | 변경분 코드 리뷰 |
| `pr-review-toolkit` | PR 리뷰 (에이전트 여러 종) |
| `feature-dev` | 기능 개발 워크플로 |
| `code-modernization` | 레거시 현대화. **Java 8→17/21, Spring Boot 2→3 업리프트 포함** |
| `code-simplifier` | 코드 단순화 |
| `commit-commands` | 커밋·PR 생성 |
| `security-guidance` | 보안 리뷰 |
| `frontend-design` | 프론트엔드 UI 설계 |
| `claude-code-setup` | **코드베이스 분석 후 Claude 설정 추천** — 온보딩에 유용 |
| `claude-md-management` | CLAUDE.md 관리 |
| `skill-creator` / `plugin-dev` | 자체 스킬·플러그인 제작용 |

---

## 3. ❌ 존재하지 않음

| 스택 | 공개 플러그인 |
|---|---|
| **Bitbucket** (DC/Cloud 무관) | **0개** |
| **Jenkins** | **0개** |
| **Spring / Spring Boot** | **0개** |
| **Kubernetes / Helm** | **0개** |
| **Kafka** | **0개** (Oracle Spark 커넥터 1건뿐, 무관) |
| **Gradle / Maven** | **0개** |
| Bamboo | 0개 |

256개 전수 검색 결과다.

### 대안

- **Bitbucket** — 공식 Atlassian MCP는 **Bitbucket Cloud만** 지원한다 (DC 아님). `sooperset/mcp-atlassian`도 Jira/Confluence 전용이다. → **git CLI로 충분한지 먼저 판단하라.** Claude Code는 Bash로 `git`을 이미 쓴다. PR 조회·생성이 꼭 필요하면 Bitbucket DC REST API를 얇게 감싸는 자체 스킬이 답이다.
- **Jenkins** — 사내 서버라 결재는 무관하다. 필요하면 Jenkins REST API나 CLI를 감싸는 자체 스킬.
- **Spring / K8s / Kafka** — 아래 4번.

---

## 4. 공백이 가리키는 방향

**플러그인이 없는 게 나쁜 소식이 아니다.**
설령 있었어도 범용 "Spring 잘하는 법"이었을 텐데, 그건 모델이 이미 안다.

**팀원에게 실제로 값어치 있는 건 사내 관례다:**

- 우리 Spring 프로젝트 레이어 구조·패키지 규칙
- 우리 Kafka 토픽 네이밍·파티션 전략·컨슈머 그룹 관례
- 우리 K8s 네임스페이스 규칙·배포 절차·리소스 한도
- 우리 Gradle 멀티모듈 구성
- 우리 Bitbucket PR 규칙·리뷰 관행
- 우리 Jenkins 파이프라인 구조

**이건 공개 플러그인에 있을 수가 없고, 자체 스킬로만 만들 수 있다.**
네트워크도 결재도 필요 없다.

---

## 5. ⚠️ 큐레이션 시 반드시 확인할 것

**"사내에 그 서버가 있으니 이 플러그인 쓰면 되겠다"는 위험한 추론이다.**
호스트가 하드코딩된 플러그인은 사내 인스턴스에 못 붙는다. **결재보다 이 확인이 먼저다.**

실제 사례 — 같은 종류인데 정반대다:

```json
// ✅ jfrog — 변수. 사내 서버 가능
{ "jfrog":  { "url": "${JFROG_URL}/mcp" } }

// ❌ gitlab — 하드코딩. 사내 GitLab 불가
{ "gitlab": { "url": "https://gitlab.com/api/v4/mcp" } }

// ❌ github — 외부 고정. Copilot 엔드포인트 경유
{ "github": { "url": "https://api.githubcopilot.com/mcp/" } }
```

`.mcp.json`의 `url`이 `${변수}`면 사내 가능, 도메인이 박혀 있으면 불가다. **1분이면 확인된다.**

---

## 6. 🔴 결재 필요

| 플러그인 | 통신처 | 비고 |
|---|---|---|
| `context7` | `context7.com` + `registry.npmjs.org` | `CONTEXT7-SECURITY-REVIEW.md` 참고 |
| `serena` | 설치 시 `github.com` + PyPI | 의미 기반 코드 분석. 설치 후 로컬 동작 |

> **[미확인]** `sonarqube`는 마켓플레이스에 있으나 **사내에서 쓰는지 확인 안 됐다.**
> 쓴다면 5번의 확인부터 하라.

---

## 7. 권장 순서

```
[ ] 1. 스킬 전용 플러그인 배포              ← 결재 0, 오늘 가능
[ ] 2. LSP 3종 — 언어 서버 조달              ← 결재 0. Artifactory로 상당 부분 해결
[ ] 3. jfrog 플러그인                        ← 결재 0. /mcp 엔드포인트 유무만 확인
[ ] 4. 사내 관례 스킬 제작                   ← 결재 0. 공백 메우기 (4번 섹션)
[ ] 5. context7 결재                         ← 리드타임 긺, 병행
```

**1~4는 결재를 기다릴 이유가 전혀 없다.** 5번 하나 때문에 전체를 묶지 마라.

---

## 8. Artifactory가 프록시한다 — 별건이지만 중요

사내 Artifactory가 PyPI/npm/Maven 리모트를 프록시한다는 게 확인됐다.

**`docs/INSTALL.md`는 이 방식으로 이미 다시 썼다** — Artifactory 경유가 섹션 2의 주 경로이고,
휠 반입은 섹션 2-C 폴백으로 내려갔다.

```bash
pipx install --index-url https://<artifactory호스트>/artifactory/api/pypi/<repo>/simple mcp-atlassian
```

`typescript-language-server`(npm)도 같은 경로로 풀린다 — LSP 3종 조달이 여기서 해결된다.
