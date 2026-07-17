# 사내 Claude Code 플러그인

팀원이 Claude Code로 사내 Jira/Confluence(Data Center)를 쓰게 해주는 플러그인.
Claude Code가 처음인 사람을 위한 온보딩 스킬을 포함한다.

> ⚠️ **이 레포는 작업용 초안이다.** 실제 배포는 사내(enterprise) 레포에서 한다.
> 사내 값(URL·프로젝트 키·채널명 등)은 **여기 커밋하지 말고 사내 레포에서 채운다.**

---

## 뭐가 들어있나

```
.claude-plugin/plugin.json    설치 시 팀원에게 PAT를 묻고, MCP 서버를 붙이고, 스킬을 등록
skills/onboarding/            Claude Code가 처음인 팀원을 1:1로 안내
docs/INSTALL.md               폐쇄망에서 mcp-atlassian 설치하는 법
```

## 왜 이런 게 필요한가

Atlassian 공식 MCP 서버는 **Cloud 전용**이다. Data Center는 지원하지 않고 로드맵 약속도 없다
(공식 답변: `atlassian/atlassian-mcp-server` issue #16, 2026-06-26).

그래서 서드파티 [`sooperset/mcp-atlassian`](https://github.com/sooperset/mcp-atlassian)을 PAT로 붙이고,
Atlassian 공식 스킬은 툴 이름만 바꿔 재사용한다.

## 설치 순서

**팀원은 1번을 먼저 거쳐야 한다.** 플러그인이 mcp-atlassian을 설치해주지는 않는다.

1. **`docs/INSTALL.md`** — mcp-atlassian 설치 (폐쇄망이면 휠 반입 필요)
2. 플러그인 설치 → Claude가 Jira 주소와 PAT를 물어본다
3. Claude에게 `/onboarding` 또는 "처음이야" 라고 말하면 안내 시작

## PAT는 어디에 저장되나

`plugin.json`의 `userConfig`에 `"sensitive": true`로 선언되어 있다.
→ macOS 키체인 또는 `~/.claude/.credentials.json`에 저장된다. **레포에는 들어가지 않는다.**

팀원은 JSON을 직접 편집할 필요가 없다.

## 처음엔 읽기 전용

`plugin.json`에 `READ_ONLY_MODE: "true"`가 켜져 있다. 조회만 되고 티켓 생성·수정은 차단된다.
팀이 익숙해진 뒤 그 줄을 지워라.

## 할 일

- [ ] `plugin.json`의 `name` / `author` 를 실제 값으로
- [ ] `userConfig` 문법이 사내 Claude Code 버전에서 동작하는지 확인 (안 되면 수동 설정으로 폴백)
- [ ] Atlassian 공식 스킬 이식 (`DC-PORTING.md` 참고) — **실제로 쓸 것만**
- [ ] 온보딩 스킬의 사내 값 채우기 (사내 레포에서만)
- [ ] 사내 레포로 이전

## 라이선스

Apache License 2.0. `LICENSE` 참고.
Atlassian 공식 스킬을 이식해 사용하는 경우 `NOTICE`의 출처 표기를 유지할 것.
