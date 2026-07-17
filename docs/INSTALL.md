# 설치 — 포크 레포를 보라

폐쇄망에서 `mcp-atlassian`을 설치하는 절차는 **이 문서에 중복해두지 않는다.**
같은 문서를 두 곳에 두면 갈라진다. 실제로 갈라졌다 (28줄).

**정본:** [`cruellaDev/atlassian-mcp-server`](https://github.com/cruellaDev/atlassian-mcp-server) 의
`dc-port` 브랜치 → **`INSTALL-CLOSED-NETWORK.md`**

요약하면:

| | |
|---|---|
| 주 경로 | 사내 Artifactory의 PyPI 리모트 경유. **반입 불필요, 한 줄로 끝난다** |
| 폴백 | Docker 레지스트리 → 휠 113개(26MB) 반입 |
| 인증 | Jira/Confluence **개인 PAT** (Jira DC 8.14+, Confluence 6.0+) |

```bash
pipx install --index-url https://<artifactory호스트>/artifactory/api/pypi/<repo>/simple mcp-atlassian
```

> ⚠️ **이 플러그인은 mcp-atlassian을 설치해주지 않는다.** 위 절차를 먼저 거쳐야 동작한다.

같은 레포의 **`HANDOVER.md`** 에 이식 규칙과 확인된 사실이 전부 있다. 거기부터 읽어라.
