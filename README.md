# 사내 Claude Code 마켓플레이스

팀이 쓸 Claude Code 플러그인을 한곳에 모아 배포한다.
자체 제작 플러그인과 **검증된 외부 플러그인**을 함께 큐레이션한다.

> ⚠️ **이 레포는 작업용 초안이다.** 실제 배포는 사내(enterprise) 레포에서 한다.
> 사내 값(URL·프로젝트 키·채널명 등)은 **여기 커밋하지 말고 사내 레포에서 채운다.**

---

## 구조

```
.claude-plugin/marketplace.json   ← 어떤 플러그인을 팀에 줄지 목록
plugins/
├── bluebull/                     팀의 자비스 — 일하기 위한 모든 것 (자체)
│   ├── onboarding (커맨드)         처음 쓸 때 / 업데이트됐을 때, 설치를 함께 걷는다
│   ├── doctor (커맨드)             제대로 깔렸는지 진단, 없는 것만 보고
│   ├── race / track (커맨드)       개발 프로세스
│   ├── req·design·work·verify·commit (커맨드)  단계별 단독 호출
│   ├── cheatsheet (스킬)           "뭐 할 수 있어?"에 뜬다
│   └── warmup (스킬)               "오늘 뭐하지"에 뜬다
└── atlassian-dc/                 Jira/Confluence DC 연동 (자체, 임시 우회)
docs/INSTALL.md                   폐쇄망에서 mcp-atlassian 설치
```

**`bluebull`이 우산이고, 일하기 위한 것은 전부 그 안에 있다.** 온보딩도 예외가 아니다 — bluebull을 쓸 환경을 갖추는 과정이 곧 온보딩이기 때문이다. 자비스는 슈트 입는 법도 알려준다.

**`atlassian-dc`만 일부러 밖에 뒀다.** 공식 플러그인이 DC를 지원하면 **통째로 버릴 것**이다. 뭉쳐두면 그때 bluebull까지 딸려 나간다.

## 팀원은 뭘 하면 되나

**아무것도 몰라도 된다.** 프로젝트 `.claude/settings.json`에 이걸 넣어두면 자동으로 깔린다:

```json
{
  "extraKnownMarketplaces": {
    "company-plugins": {
      "source": { "source": "github", "repo": "사내조직/레포이름" }
    }
  },
  "enabledPlugins": {
    "bluebull@company-plugins": true,
    "atlassian-dc@company-plugins": true
  }
}
```

팀원이 그 폴더를 신뢰하면 Claude Code가 설치를 제안하고 켠다.
그 다음 **`/bluebull:onboarding`** 을 치면 안내가 시작된다.

> ⚠️ **팀 공지에 `/bluebull:onboarding` 한 줄이 반드시 들어가야 한다.** 신입은 뭘 쳐야 할지 모른다 — 그게 이 스킬이 푸는 문제인데, 정작 스킬을 부르는 법을 모르면 순환이다.
>
> 스킬이라 **"처음이야"라고 자연어로 말해도 뜬다.** 같은 이유로 `cheatsheet`도 스킬이다 — "bluebull 뭐 할 수 있어?"로 열린다. 그래도 공지 한 줄이 제일 확실하다.

> ⚠️ `atlassian-dc`는 `mcp-atlassian`이 미리 설치돼 있어야 동작한다.
> 플러그인이 설치까지 해주지는 않는다. **`docs/INSTALL.md`를 먼저 거쳐야 한다.**

> ⚠️ `bluebull`은 **아직 껍데기다.** 사용자 인터랙션만 있고 사내 값이 안 채워져 있다.
> `plugins/bluebull/CONVENTIONS.md`의 "사내 값" 표를 사내 레포에서 먼저 채워야 한다.
> 설계 근거는 `docs/superpowers/specs/2026-07-17-bluebull-design.md`에 있다.

수동으로 하려면:
```
/plugin marketplace add 사내조직/레포이름
/plugin install bluebull@company-plugins
```

## 외부 플러그인 큐레이션 — 여기가 핵심

외부 플러그인을 팀에 주려면 `marketplace.json`에 추가한다. **`sha`로 커밋을 고정하라:**

```json
{
  "name": "외부플러그인이름",
  "source": {
    "source": "github",
    "repo": "owner/repo",
    "ref": "v2.1.0",
    "sha": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0"
  },
  "description": "왜 이걸 승인했는지 한 줄"
}
```

**`sha`를 박는 이유:** 안 박으면 외부 레포가 바뀔 때 팀 전체에 조용히 반영된다.
누가 뭘 밀어넣었는지 모른 채 사내 코드에 닿는다. **검증한 커밋만 고정해라.**
업데이트는 sha를 바꾸는 커밋으로만 — 그게 곧 승인 기록이 된다.

지원하는 source 종류:

| 위치 | 문법 |
|---|---|
| 이 레포 안 | `"source": "./plugins/이름"` |
| GitHub | `{ "source": "github", "repo": "owner/repo" }` |
| 사내 Git (GitLab/Bitbucket) | `{ "source": "url", "url": "https://gitlab.사내/team/p.git" }` |
| 모노레포 하위 폴더 | `{ "source": "git-subdir", "url": "owner/repo", "path": "tools/plugin" }` |
| npm | `{ "source": "npm", "package": "@acme/plugin", "version": "^2.0.0" }` |

## PAT는 어디에 저장되나

`plugins/atlassian-dc/.claude-plugin/plugin.json`의 `userConfig`에 `"sensitive": true`로 선언되어 있다.
→ macOS 키체인 또는 `~/.claude/.credentials.json`. **레포에는 안 들어간다.**
팀원은 JSON을 직접 편집할 필요가 없다.

## 처음엔 읽기 전용

`atlassian-dc`에 `READ_ONLY_MODE: "true"`가 켜져 있다. 조회만 되고 티켓 생성·수정은 막힌다.
팀이 익숙해진 뒤 그 줄을 지워라.

## 왜 atlassian-dc를 직접 만들었나

Atlassian 공식 MCP 서버는 **Cloud 전용**이다. Data Center는 지원하지 않고 로드맵 약속도 없다
(공식 답변: `atlassian/atlassian-mcp-server` issue #16, 2026-06-26).
공식 레포엔 서버 코드가 없어서 포크해도 고칠 게 없다.

그래서 [`sooperset/mcp-atlassian`](https://github.com/sooperset/mcp-atlassian)을 PAT로 붙이고,
Atlassian 공식 스킬은 툴 이름만 바꿔 재사용한다.

## 할 일

- [ ] `marketplace.json` / `plugin.json`의 `name`·`author` 실제 값으로
- [ ] `userConfig` 문법이 사내 Claude Code 버전에서 되는지 확인 (안 되면 수동 설정 폴백)
- [ ] Atlassian 공식 스킬 가져오기 — 포크(`cruellaDev/atlassian-mcp-server`, `dc-port` 브랜치)에 이식 완료됨. **실제로 쓸 것만**
- [ ] 팀에 줄 외부 플러그인 선정 + sha 고정
- [ ] 온보딩 스킬의 사내 값 채우기 (사내 레포에서만)
- [ ] 사내 레포로 이전

## 라이선스

Apache License 2.0. `LICENSE` 참고.
Atlassian 공식 스킬을 이식해 사용하는 경우 `NOTICE`의 출처 표기를 유지할 것.
