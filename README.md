# Next-Move-Theory-Canon-and-Skills-Project

Last updated: 2026-12-20

> **Fork note**: 이 저장소는 Ivan Zamesin의 공개 저장소 [`zamesin/Next-Move-Theory-Canon-and-Skills`](https://github.com/zamesin/Next-Move-Theory-Canon-and-Skills)의 canon과 `nmt-*` 스킬을 프로젝트 루트 구조로 담은 파생 저장소다. 원문 README는 [`NextMoveTheory-README.md`](NextMoveTheory-README.md)에 보존되어 있다. 방법론과 스킬의 저작·출처는 Ivan Zamesin에게 있다.

Next Move Theory와 Advanced Jobs To Be Done(AJTBD) 방법론 문서(canon) 및 이를 Claude Code·Codex에서 실행하는 `nmt-*` 스킬 모음이다.

## 주요 기능 / 용도

- **방법론 canon** — `Next-Move-Theory-Canon/` 아래 23개 Markdown 문서. 핵심 문서:
  - `Next-Move-Theory-Canon/Next-Move-Theory/nmt-key-theses.md` — Next Move Theory 통합 문서
  - `Next-Move-Theory-Canon/Advanced-Jobs-To-Be-Done/ajtbd-key-theses.md` — AJTBD 핵심 문서
  - `Next-Move-Theory-Canon/Algorithms/the-algorithm.md` — 알고리즘 본문
  - `Next-Move-Theory-Canon/Riskiest-Assumption-Test/rat-key-theses.md` — Riskiest Assumption Test
  - `Next-Move-Theory-Canon/ABCDX-Segmentation/abcdx-segmentation-key-theses.md` — ABCDX 세그멘테이션
  - `Next-Move-Theory-Canon/HowTos/basic-ajtbd-interview-guide-and-principles.md` — 인터뷰 가이드
- **스킬** — `.claude/skills/`(Claude Code용, `/nmt-…` 호출)와 `.agents/skills/`(Codex용, `$nmt-…` 호출)에 같은 8개 스킬이 있다. 각 스킬은 `Next-Move-Theory-Canon/` 문서를 상대 경로로 읽는다.

| 스킬 | 용도 |
|---|---|
| `nmt-chat` | 제품·전략·세그먼트·가치·가격·성장·포지셔닝·B2B·방법론 질문에 canon을 근거로 답하는 대화형 조언 |
| `nmt-diagnose` | 출시된 제품을 약 15개 이하의 적응형 질문으로 진단하고 다음 행동으로 연결 |
| `nmt-market-research` | 시장 규모와 세그먼트를 평가해 GO / NARROW / PIVOT 1페이지 결과 생성 |
| `nmt-craft-value-proposition` | 선택한 세그먼트와 Job의 가치 제안, RAT 카드, PRD용 구현 스펙 작성 |
| `nmt-product-requirements` | 세그먼트와 가치를 build-ready PRD로 전환 |
| `nmt-craft-go-to-market` | 랜딩 페이지 카피, 광고·크리에이티브, 채널·성장 계획 작성 |
| `nmt-analyze-interviews` | 보유한 고객 인터뷰 파일에서 AJTBD 구조(세그먼트·Job·가치 가설 등) 추출 |
| `nmt-upgrade` | 설치된 canon과 스킬을 공식 installer로 갱신 |

- **파이프라인** — `nmt-market-research` → `nmt-craft-value-proposition` → `nmt-product-requirements` 또는 `nmt-craft-go-to-market`. 대화형 진입점은 `nmt-chat`, `nmt-diagnose`.
- **공유 계약 문서** — `.claude/skills/PRODUCER-CONTRACT.md`, `.claude/skills/READABILITY-CONTRACT.md`(및 `.agents/skills/`의 동일 파일), 4개 producer 스킬의 `references/glossary.md`.
- **에이전트 규칙** — `CLAUDE.md`와 `AGENTS.md`에 `<!-- Next-Move-Theory-Rules:start -->` … `<!-- Next-Move-Theory-Rules:end -->` 마커 사이의 규칙 블록이 들어 있다.

## 사용법

이 저장소는 스킬이 프로젝트 루트에 설치된 형태(`.claude/skills/`, `.agents/skills/`, `Next-Move-Theory-Canon/`)다. 프로젝트 루트에서 스킬을 호출한다.

```text
/nmt-chat            # Claude Code
$nmt-chat            # Codex

/nmt-market-research a tool that drafts SOC 2 evidence for early-stage SaaS
```

- producer 스킬은 **Quick**(기본, 인터넷 없음)과 **Deep**(웹 조사 포함) 모드를 안내한다.
- 실행 결과는 기본으로 `Skills-Results/...` 아래에 저장되며, `.gitignore`가 `Skills-Results/*`를 제외한다.
- 설치 버전은 `.nmt-version`에 기록되어 있다(현재 `0.6.16`). 스킬은 시작 시 `https://nextmovetheory.com/version?skill=<name>`으로 best-effort 버전 확인을 시도하고, 실패하면 조용히 넘어간다.
- 업데이트는 `nmt-upgrade` 스킬이 안내하는 공식 installer 명령을 사용한다. 이 저장소 자체에는 installer 파일이 없다.

```bash
# nmt-upgrade 스킬에 적힌 공식 installer 명령
curl -fsSL https://nextmovetheory.com/install.sh | bash
```

```powershell
# Windows / PowerShell (nmt-upgrade 스킬에 적힌 명령)
irm https://nextmovetheory.com/install.ps1 | iex
```

## 저장소 구조

```text
Next-Move-Theory-Canon-and-Skills-Project/
├── Next-Move-Theory-Canon/        # 방법론 canon (23개 .md)
│   ├── Advanced-Jobs-To-Be-Done/
│   ├── ABCDX-Segmentation/
│   ├── Riskiest-Assumption-Test/
│   ├── Next-Move-Theory/
│   ├── HowTos/
│   └── Algorithms/
├── .claude/skills/                # Claude Code 스킬 (nmt-* 8개)
│   ├── nmt-*/SKILL.md
│   ├── nmt-*/references/glossary.md
│   ├── PRODUCER-CONTRACT.md
│   └── READABILITY-CONTRACT.md
├── .agents/skills/                # Codex 스킬 (같은 8개 구성)
├── CLAUDE.md                      # NMT 규칙 블록 + 커스텀 리서치 품질 규칙
├── AGENTS.md                      # NMT 규칙 블록
├── NextMoveTheory-README.md       # upstream 원문 README
├── .nmt-version                   # 설치 버전 (0.6.16)
└── .gitignore                     # Skills-Results/* 제외
```

## 요구사항 / 주의사항

- 이 저장소에는 `install.sh`, `install.ps1` 설치 스크립트와 `LICENSE` 파일이 없다. 업데이트는 `nmt-upgrade` 스킬이 안내하는 외부 installer를 사용한다.
- `NextMoveTheory-README.md`의 License 섹션은 canon과 스킬을 **CC BY-NC-SA 4.0**으로 명시하고 있으나, 이 저장소에는 별도 `LICENSE` 파일이 없다. 저작·출처는 Ivan Zamesin과 upstream 저장소에 있다.
- 스킬의 출력은 결론이 아니라 **가설**이다. 수치는 LLM 추정값이며 검증 경로가 함께 제시되므로, 비용이 큰 결정 전에 실제로 검증해야 한다.
- `.claude/skills/`와 `.agents/skills/`는 같은 스킬 구성을 담지만 `SKILL.md` 내용은 호출 방식(`/nmt-…` vs `$nmt-…`) 등 에이전트별 차이가 있다.
- `CLAUDE.md`에는 NMT 규칙 블록 바깥에 한국어 커스텀 리서치 품질 규칙(`<!-- Custom-Research-Rules:start -->` … `end`)이 추가되어 있고, `AGENTS.md`에는 없다.
- 이 저장소가 담는 범위는 canon과 스킬 파일이며, 웹사이트·강의·유료 제품은 포함하지 않는다.

## 출처

- 방법론·스킬 저작: Ivan Zamesin — [nextmovetheory.com](https://nextmovetheory.com/), [X](https://x.com/zamesin), [LinkedIn](https://www.linkedin.com/in/ivan-zamesin/)
- upstream 저장소: <https://github.com/zamesin/Next-Move-Theory-Canon-and-Skills>
- 원문 문서: [`NextMoveTheory-README.md`](NextMoveTheory-README.md)
