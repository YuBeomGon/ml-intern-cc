# Phase 0.1 — Claude Code Plugin 포맷 조사 결과

**Date**: 2026-05-27
**Source**: `~/.claude/plugins/marketplaces/claude-plugins-official/` (Anthropic official plugins) + `~/.claude/plugins/cache/.../superpowers/5.1.0/` (커뮤니티 plugin)

## 1. 표준 디렉토리 구조

```
my-plugin/
├── .claude-plugin/
│   ├── plugin.json              # 메인 매니페스트 (필수)
│   └── marketplace.json         # marketplace에 등재 시 (옵션)
├── .mcp.json                    # MCP 서버 선언 (루트, .claude-plugin과 형제)
├── commands/                    # 슬래시 커맨드. <name>.md 파일들
│   └── my-command.md
├── agents/                      # 서브에이전트 정의 (옵션)
│   └── my-agent.md
├── skills/                      # 스킬. 각 스킬은 자신의 디렉토리
│   └── my-skill/
│       └── SKILL.md             # frontmatter (name, description) + 본문
├── hooks/                       # 훅 설정 + 스크립트
│   ├── hooks.json               # 훅 선언
│   └── my-hook.sh
├── README.md
└── LICENSE
```

## 2. `plugin.json` 스키마

**최소 형태** (Anthropic official 표준):
```json
{
  "name": "my-plugin",
  "description": "한 줄 설명",
  "author": { "name": "Author", "email": "x@example.com" }
}
```

**확장 형태** (superpowers, 커뮤니티 plugin):
```json
{
  "name": "my-plugin",
  "description": "...",
  "version": "0.1.0",
  "author": { "name": "...", "email": "..." },
  "homepage": "https://github.com/...",
  "repository": "https://github.com/...",
  "license": "Apache-2.0",
  "keywords": ["ml", "fine-tuning"]
}
```

핵심: `plugin.json`은 매우 미니멀. 슬래시 커맨드/스킬/에이전트/MCP/훅은 **매니페스트에 별도로 등록할 필요 없음** — 표준 디렉토리에 파일만 두면 Claude Code가 자동 발견.

## 3. `.mcp.json` 스키마 (★ 이게 핵심)

**stdio (Python/Node/그외 로컬 프로세스, fastmcp 포함)**:
```json
{
  "<server-name>": {
    "command": "uv",
    "args": ["run", "--directory", "${CLAUDE_PLUGIN_ROOT}/mcp/hf-tools", "python", "-m", "hf_tools.server"]
  }
}
```

**HTTP 원격**:
```json
{
  "<server-name>": {
    "type": "http",
    "url": "https://mcp.example.com/api",
    "headers": { "Authorization": "Bearer ${TOKEN}" }
  }
}
```

두 가지 변형 형태 모두 허용됨:
- 단순: `{ "<name>": { ... } }`
- 래퍼: `{ "mcpServers": { "<name>": { ... } } }`

→ **단순 형태가 더 일반적**. fakechat 플러그인만 래퍼 사용.

**환경 변수 치환:**
- `${CLAUDE_PLUGIN_ROOT}` — plugin이 설치된 디렉토리 절대 경로. **stdio MCP 서버 경로 지정에 필수**
- `${ENV_VAR}` — shell 환경변수 (예: `${HF_TOKEN}`, `${TFE_TOKEN}`)

**예제 (실제 사용):**
- `serena`: `uvx --from git+... serena start-mcp-server`
- `terraform`: `docker run -i --rm hashicorp/terraform-mcp-server:0.4.0`
- `playwright`: `npx @playwright/mcp@latest`
- `firebase`: `npx -y firebase-tools@latest mcp`

→ `uv run --directory ${CLAUDE_PLUGIN_ROOT}/mcp/hf-tools` 패턴이 우리 케이스에 가장 적합.

## 4. `skills/<name>/SKILL.md` 스키마

```markdown
---
name: skill-name
description: 한 줄 설명. Use when ... (트리거 키워드 포함이 권장됨)
---

# Skill Title

본문 (markdown). 자유 형식.
```

키워드 자동 활성화는 `description` 안의 단어 매칭으로 동작. → 우리 skill description에 "fine-tune", "training", "dataset", "huggingface" 등 명시.

## 5. `commands/<name>.md` 슬래시 커맨드

단순 markdown. 첫 줄에 설명, 그 아래 사용법 + 동작 가이드. 파일명이 슬래시 명령 이름이 됨 (`commands/finetune.md` → `/finetune`).

확인된 예 (`code-review/commands/code-review.md`): 모델에게 줄 instruction을 그대로 markdown으로 작성.

## 6. `hooks/hooks.json` 스키마

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "<regex-or-tool-name>",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/my-hook.sh\" <args>",
            "async": false
          }
        ]
      }
    ]
  }
}
```

**이벤트 종류 (확인 필요)**: `SessionStart`, `PreToolUse`, `PostToolUse`, `clear`, `compact` 등.
- superpowers는 `SessionStart`만 사용
- 우리는 `PreToolUse` + matcher: `Bash` → `hf jobs run/submit` 패턴 차단에 사용

## 7. 우리 ml-intern-cc 적용

### 7.1 `.claude-plugin/plugin.json`

```json
{
  "name": "ml-intern-cc",
  "description": "ML engineering agent for Claude Code — Hugging Face ecosystem tools, dynamic GPU-aware fine-tuning workflow. Use when user asks to fine-tune, train, inspect dataset, or work with HF models.",
  "version": "0.1.0",
  "author": { "name": "YuBeomGon", "email": "beomgon.yu@gmail.com" },
  "license": "Apache-2.0",
  "keywords": ["ml", "fine-tuning", "huggingface", "lora", "qlora", "training"]
}
```

### 7.2 `.mcp.json`

```json
{
  "hf-tools": {
    "command": "uv",
    "args": [
      "run",
      "--directory", "${CLAUDE_PLUGIN_ROOT}/mcp/hf-tools",
      "python", "-m", "hf_tools.server"
    ]
  }
}
```

### 7.3 `hooks/hooks.json`

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/check-hf-jobs.sh\"",
            "async": false
          }
        ]
      }
    ]
  }
}
```

훅 스크립트는 `hf jobs run`/`hf jobs submit` 패턴 감지 시 exit code 비제로로 사용자 confirmation 강제.

## 8. 결론 & Phase 1 영향

- **PLAN.md §6 아키텍처 수정 필요**: `plugin.json` 위치를 루트 → `.claude-plugin/plugin.json`으로
- `.mcp.json`은 루트 (`.claude-plugin`의 형제) — PLAN.md에는 이미 그렇게 그려져 있음 (mcp/hf-tools/는 별도 디렉토리)
- `hooks/`는 `hooks/hooks.json` + 실행 스크립트 둘 다 필요
- Skills/commands/agents는 매니페스트 등록 불필요, 디렉토리에 두면 자동 발견
- `uv run --directory ${CLAUDE_PLUGIN_ROOT}/mcp/hf-tools` 패턴이 fastmcp 서버 띄우는 데 적합 → Phase 0.3에서 검증

## 9. Open Questions (Phase 0.3에서 해소)

- [ ] `uv run --directory` 가 plugin 설치 시점에 자동으로 의존성 설치(`uv sync`)를 수행하는가? 아니면 `install.sh`에서 명시적으로 미리 해야 하는가?
- [ ] fastmcp 의 entrypoint가 `python -m hf_tools.server`로 stdio 모드 자동 진입하는가?
- [ ] `${CLAUDE_PLUGIN_ROOT}` 가 정확히 무엇으로 치환되는가? (`.claude/plugins/cache/...` 경로?)
