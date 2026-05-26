# ml-intern-cc — Project Plan

**Created**: 2026-05-27
**Status**: v0.1 spec / Phase 0 about to start
**Owner**: YuBeomGon
**Upstream reference**: [huggingface/ml-intern](https://github.com/huggingface/ml-intern)

---

## 1. 목적

Hugging Face `ml-intern` 프로젝트의 **원리**(ML 도메인 시스템 프롬프트 + HF 생태계 도구 + 안전한 워크플로)를 Claude Code 위에 **plugin 형태로 재구현**.

- LLM API 과금 0 (Claude Max 구독으로 정액화)
- 설치 한 번 → 어디서든 사용 가능
- ml-intern의 자체 agent loop / LiteLLM 통합 / ToolRouter / ContextManager 는 **가져가지 않음** (Claude Code 본체가 이미 제공)
- 가져가는 것: ML 워크플로 시스템 프롬프트, HF 도메인 도구, 안전 게이트 (inspect → smoke test → train → eval)

## 2. 환경 진단 (2026-05-27)

| 항목 | 상태 |
|---|---|
| Claude 구독 | Max (claude.ai firstParty 인증, API key 불필요) |
| GPU | NVIDIA GeForce RTX 2080 Ti, 11,264 MiB |
| Python | anaconda3 python3 |
| uv | ✅ `/home/beomgon/.local/bin/uv` |
| huggingface_hub 패키지 | ❌ (의존성으로 자동 설치 예정) |
| HF_TOKEN | ❌ (install 시 안내) |
| gh CLI | ❌ (필요 시 사용자 설치) |
| 기존 `~/.claude/` | plugins/, skills/, commands/, hooks/, agents/ 모두 활성 |

## 3. 결정사항 (확정)

| # | 항목 | 결정 |
|---|---|---|
| 1 | 배포 방식 | (a) GitHub repo 공개. `claude plugin install <URL>` |
| 2 | `ml-intern` 셸 래퍼 | (b) 미포함. `claude` 본체 + skill/slash command만 |
| 3 | 학습 실행 | (a) 하이브리드 — 로컬 + HF Jobs. **모델-크기 정적 임계값 없음** |
| 4 | Skill 자동 활성화 | (a) 키워드 자동 (fine-tune / train / dataset 등) |
| 5 | Hook 강도 | (b) 가벼움. `hf jobs run/submit`만 confirmation gate, 로컬 학습은 차단 없음 |
| 6 | v0.1 도구 수 | **7개** |
| 7 | MCP library | **fastmcp** (ml-intern과 동일) |
| 8 | GitHub repo / push | 사용자 본인 처리. 로컬 작업만 수행 |

## 4. ★ 동적 GPU 라우팅 (정적 임계값 절대 금지)

ml-intern을 옮길 때 가장 큰 함정은 "≤3B 로컬 / 7B+ 원격" 같은 **정적 모델-크기 임계값**을 시스템 프롬프트에 박는 것. 이게 잘못된 이유:

- 같은 사용자 환경에서도 다른 프로세스가 VRAM 점유 시 가용량이 매번 다름
- 같은 모델도 quant/batch/seq_len/lora_rank 조합에 따라 VRAM 요구가 1.5~4배 변동
- 사용자가 다른 머신(16/24/40GB+)에서 쓸 수도 있음
- 다중 GPU / MIG / shared VRAM 환경에서 산술적 추정만으론 빗나감

**핵심 원칙**: 어떤 정적 임계값도 시스템 프롬프트나 코드에 박지 않는다. **매 작업마다 실측**.

### 라우팅 알고리즘

```
1. gpu_status()
     → {name, n_gpus, total_vram_gb[], free_vram_gb[]}
2. hf_repo_files(model_id)
     → {param_count, dtype, safetensors_size_bytes, has_tokenizer, ...}
3. estimate_vram(model, config)
     base       = param_count × bytes_per_param   (fp32=4, fp16=2, int8=1, int4=0.5)
     activations≈ batch × seq_len × hidden_dim × layers × overhead
     optimizer  = params × 8 (Adam full) or × 0.5 (LoRA adapter only)
     grad_ckpt  = false → activations × 2
                  true  → activations × √layers
     total = base + activations + optimizer (학습 시)
4. compare to free_vram_gb
   - fits → 로컬 경로. smoke_test_runner로 1-2 step 실측 검증
   - doesn't fit → 사용자에게 선택지 제시:
       (a) 더 강한 quantization (fp16 → int4)
       (b) batch ↓ / seq ↓ / lora_rank ↓
       (c) gradient checkpointing 켜기
       (d) 더 작은 호환 모델 (시스템 프롬프트가 비슷한 후보 제시)
       (e) HF Jobs (dry_run → 비용 추정 → 사용자 명시 승인)
5. 사용자 선택 → smoke_test_runner로 실측 검증 성공 시 → 본 학습 시작
```

**시스템 프롬프트엔 위 알고리즘의 *흐름*만 기술. 구체적 GB 숫자나 모델 크기 임계값은 절대 박지 않음.**

## 5. 범위 (v0.1 MVP)

### 5.1 MCP 도구 7개 (fastmcp)

| # | 이름 | 역할 | 핵심 의존성 |
|---|---|---|---|
| 1 | `gpu_status` | torch.cuda + nvidia-smi 통합. 동적 VRAM 측정 | torch, pynvml |
| 2 | `hf_inspect_dataset` | split/feature/sample 확인 | datasets, huggingface_hub |
| 3 | `hf_docs_search` | transformers/trl/peft API 검색 | huggingface_hub, whoosh (BM25) |
| 4 | `hf_papers_search` | HF papers 검색 | huggingface_hub |
| 5 | `hf_repo_files` | model card, config, safetensors index → 파라미터 수 추출 | huggingface_hub |
| 6 | `smoke_test_runner` ★ | 미니 학습 1-2 step. peak VRAM + loss + 시간 측정. 본 학습 직전 게이트 | transformers, peft, trl, torch |
| 7 | `hf_jobs_submit` | dry_run 강제 모드. apply=true는 별도 호출 + hook 차단 대상 | huggingface_hub |

### 5.2 슬래시 커맨드 4개

`/finetune`, `/inspect`, `/smoke-test`, `/eval`

### 5.3 학습 템플릿 2개

| 템플릿 | 대상 |
|---|---|
| `qlora_small.py.tmpl` | 로컬 QLoRA SFT (TRL 기반) |
| `hf_jobs_sft.py.tmpl` | HF Jobs 원격 GPU용 |

### 5.4 스킬 1개

`skills/ml-intern/SKILL.md` — ml-intern v3 시스템 프롬프트의 워크플로 정신 + 동적 라우팅 규칙

### 5.5 컨트랙트 (JSON Schema)

`contracts/dataset_contract.json`, `train_config.schema.json`, `result.schema.json`

## 6. 아키텍처

```
ml-intern-cc/
├── plugin.json                         # Claude Code plugin 매니페스트
├── README.md
├── LICENSE                             # Apache 2.0 (ml-intern과 동일)
├── docs/
│   └── PLAN.md                         # 이 문서
├── skills/
│   └── ml-intern/
│       ├── SKILL.md
│       └── workflows/
│           ├── finetune.md
│           ├── inspect-dataset.md
│           └── evaluate.md
├── commands/
│   ├── finetune.md
│   ├── inspect.md
│   ├── smoke-test.md
│   └── eval.md
├── mcp/
│   └── hf-tools/
│       ├── pyproject.toml
│       ├── README.md
│       └── src/
│           └── hf_tools/
│               ├── __init__.py
│               ├── server.py           # FastMCP entrypoint
│               └── tools/
│                   ├── __init__.py
│                   ├── gpu_status.py
│                   ├── inspect_dataset.py
│                   ├── docs_search.py
│                   ├── papers.py
│                   ├── repo_files.py
│                   ├── smoke_test.py
│                   └── jobs_submit.py
├── templates/
│   ├── qlora_small.py.tmpl
│   └── hf_jobs_sft.py.tmpl
├── contracts/
│   ├── dataset_contract.json
│   ├── train_config.schema.json
│   └── result.schema.json
├── hooks/
│   └── pre-tool-use.sh                 # hf jobs run/submit confirmation
├── install.sh                          # 의존성 설치 + HF_TOKEN 안내
└── .gitignore
```

## 7. Phase별 일정

### Phase 0: 사전 조사 (1-2h)

| Task | 내용 |
|---|---|
| 0.1 | Plugin 매니페스트 포맷 조사 (`~/.claude/plugins/` 기존 plugin) |
| 0.2 | ml-intern 시스템 프롬프트(`agent/prompts/system_prompt_v3.yaml`) 추출 + 동적 라우팅 규칙 추가한 초안 작성 |
| 0.3 | fastmcp 버전 결정 + 최소 동작 예제 확인 |
| 0.4 | HF_TOKEN 셋업 흐름 결정 (install.sh / skill 본문 / 별도 setup command) |

**Gate**: plugin.json 포맷이 명확해질 때까지 Phase 1 시작 금지.

### Phase 1: 골격 + skill (3-4h)

| Task | 내용 |
|---|---|
| 1.1 | repo 골격: plugin.json, README, LICENSE, .gitignore |
| 1.2 | skills/ml-intern/SKILL.md (Phase 0.2 기반) |
| 1.3 | commands/ 4개 슬래시 커맨드 |
| 1.4 | templates/ 2개 학습 템플릿 |
| 1.5 | install.sh |

**Gate**: `claude plugin install ./` → slash command 보임.

### Phase 2: MCP server (6-9h)

| Task | 내용 |
|---|---|
| 2.1 | mcp/hf-tools/ pyproject.toml + fastmcp server skeleton |
| 2.2 | `gpu_status` + 테스트 |
| 2.3 | `hf_inspect_dataset` + 테스트 |
| 2.4 | `hf_repo_files` + 테스트 |
| 2.5 | `hf_docs_search` + 테스트 |
| 2.6 | `hf_papers_search` + 테스트 |
| 2.7 | `smoke_test_runner` + 테스트 (★ subprocess 격리, peak VRAM, 타임아웃) |
| 2.8 | `hf_jobs_submit` (dry_run 강제) + 테스트 |
| 2.9 | plugin.json에 MCP server 등록 |

**Gate**: Claude 안에서 자연어 요청 → MCP tool 호출 → 결과 반환.

### Phase 3: Contracts + hooks (2-4h)

| Task | 내용 |
|---|---|
| 3.1 | contracts/ 3개 JSON Schema |
| 3.2 | reports/runs/ 자동 기록 메커니즘 (hook vs skill 가이드) |
| 3.3 | hooks/pre-tool-use.sh — hf jobs run/submit confirmation |

### Phase 4: E2E + 배포 준비 (2-3h)

| Task | 내용 |
|---|---|
| 4.1 | E2E 시나리오: 빈 디렉토리 → `/finetune` → inspect → 동적 라우팅 → smoke test → 50 step 학습 → report |
| 4.2 | README.md (설치, 사용, 제한사항) |
| 4.3 | git tag v0.1.0 |
| 4.4 | 클린 디렉토리에서 plugin install 테스트 |

**총 14-21h. 세션 분할 권장.**

## 8. 성공 기준 (Definition of Done)

1. ✅ `claude plugin install <local-path-or-url>` 한 줄로 설치
2. ✅ 빈 디렉토리에서 `claude` → 자연어 요청 → skill 자동 활성화
3. ✅ 워크플로 자동 진행: inspect → 동적 라우팅 → smoke test → 본 학습 → report
4. ✅ 매 작업마다 `gpu_status` + `hf_repo_files` 실측. **정적 모델-크기 임계값 없음**
5. ✅ HF Jobs 호출 조건: (a) 사용자 명시 요청 또는 (b) 동적 검사 결과 로컬 불가 + 사용자 명시 승인. 항상 dry_run 우선
6. ✅ smoke_test_runner가 peak VRAM 측정 → OOM 사전 차단
7. ✅ `reports/runs/<timestamp>/metrics.json` 자동 생성
8. ✅ LLM API 청구 0 (Max 구독 사용)

## 9. 리스크 & 대응

| 리스크 | 영향 | 대응 |
|---|---|---|
| Plugin 매니페스트 포맷 변동 | Phase 1 차단 | Phase 0.1 조사. 안 되면 loose user-level skill+MCP fallback |
| `smoke_test_runner` subprocess 복잡함 | Phase 2.7 슬립 | v0.1은 단일 step만, 30s 타임아웃 |
| HF Hub rate limit (token 없을 때) | docs/papers 실패 | install.sh에서 HF_TOKEN 셋업 강제 안내 |
| MCP server 의존성 충돌 | 사용자 환경 오염 | uv tool 또는 plugin 전용 venv |
| Claude Code rate limit (Max도 한도 있음) | 긴 세션 끊김 | skill 본문에 "단계별로 끊어 진행" 명시 |
| HF Jobs 비용 사고 | $$$ | dry_run 강제 + PreToolUse hook + skill 가이드 |
| `gpu_status` 다중 GPU/MIG 잘못 읽음 | 라우팅 오판 | n_gpus 리턴, 사용자가 명시 GPU 지정 가능 |
| VRAM 추정 부정확 | OOM/낭비 | 추정 + smoke_test_runner 실측 2단계 |

## 10. Open Items

- [ ] GitHub repo 이름 (현재 placeholder: `ml-intern-cc`). 사용자 push 시 결정.
- [ ] v0.2: ml-intern의 17개 도구 중 추가 포팅 (research, sandbox 등)
- [ ] v0.2: Trackio 실험 추적 통합

## 11. 변경 이력

| 날짜 | 변경 |
|---|---|
| 2026-05-27 | 초안. 결정 1-8 확정. 동적 GPU 라우팅 도입. 도구 7개, fastmcp 확정 |

---

**다음 작업**: Phase 0.1 — `~/.claude/plugins/` 기존 plugin 구조 조사
