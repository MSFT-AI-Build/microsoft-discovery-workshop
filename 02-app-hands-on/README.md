# 섹션 2: Microsoft Discovery App 사용해보기

## 📑 목차

- [개요](#개요)
- [2.1 Discovery 화면 둘러보기](#21-discovery-화면-둘러보기)
- [2.2 Bookshelf 만들기](#22-bookshelf-만들기)
- [2.3 Copilot에게 내 문서 질문하기](#23-copilot에게-내-문서-질문하기)
- [2.4 과학 도구(Agent Plugin) 연동](#24-과학-도구agent-plugin-연동)
- [2.5 Task로 연구 계획 세우기](#25-task로-연구-계획-세우기)
- [2.6 Discovery Engine 실행](#26-discovery-engine-실행)
- [2.7 Notebook에 결과 기록하기](#27-notebook에-결과-기록하기)
- [2.8 dx CLI로 실행하기](#28-dx-cli로-실행하기)
- [2.9 체크리스트](#29-체크리스트)
- [참고 자료](#참고-자료)

---

## 개요

이 섹션에서는 [섹션 1](../01-app-setup/)에서 준비한 Workspace에서 Discovery의 핵심 기능을 순서대로 체험합니다. 소요 시간은 약 30~45분입니다.

| 개념 | 비유 | 역할 |
|------|------|------|
| **Workspace** | 실험 노트 서랍 | 임의의 폴더. 상태는 `.discovery/`에 저장 |
| **Bookshelf** 📚 | 논문을 읽어주는 스마트 캐비닛 | PDF, Markdown, Office, 코드를 인덱싱(시맨틱·키워드·그래프 검색) |
| **Tools** 🔧 | 과학 장비 패널 | PubMed, arXiv 등 MCP 서버를 한 번에 연결 |
| **Tasks** 📋 | 프로젝트 화이트보드 | 의존성을 가진 작업 그래프(DAG) |
| **Engines** 🛞 | 지치지 않는 주니어 연구원 | 여러 단계를 자율 수행하는 장기 실행 에이전트 |
| **Notebooks** 📓 | 실험 일지 | 발견, 결정, 가설을 기록·발행 |

---

## 2.1 Discovery 화면 둘러보기

사이드바에서 **Discovery** 액션 버튼을 선택하면 접이식 패널이 열립니다.

| 패널 | 설명 |
|------|------|
| **Project** | 현재 프로젝트 범위의 파일 자산 (탐색기 형태) |
| **Lab Notebooks** | Jupyter, Markdown, Team Wiki 노트북 생성·관리 |
| **Bookshelf** | 프로젝트 로컬 GraphRAG 기반 지식 베이스 |
| **Tools** | 기본 제공 및 직접 추가한 도구 목록 |
| **Tasks** | Engine이 목표를 분해해 만든 계층형 작업 목록 |
| **Purpose** | Task를 정렬하는 선택적 목표(최종 상태) |
| **Engines** | 기본 제공: *Mission Control*, *Generic Copilot* (둘 다 `copilot-cli` 사용) |
| **Agents** | 업무를 맡길 에이전트 (기본 범용 에이전트 제공) |
| **Dependencies** | 실행에 필요한 구성 요소 상태 |

### 알아두면 좋은 UI 규칙

- **체크박스**: Bookshelf/Tool 소스 옆 체크박스는 GitHub Copilot에 노출할지 여부를 결정합니다. 체크하면 Copilot이 도구로 사용합니다.
- **상태 점(녹/황/적)**: 프로바이더나 소스의 연결 상태입니다.
- **우클릭**: 항목별 컨텍스트 메뉴로 가능한 작업을 확인합니다.

---

## 2.2 Bookshelf 만들기

### Step 1: Bookshelf 생성

1. **Bookshelf** 패널에서 **+** 버튼을 클릭합니다.
2. 이름을 `QuickStart`로 지정합니다.
3. 프로바이더 선택이 나오면 기본값을 사용합니다. (문서를 읽고 인덱싱·검색하는 알고리즘)

### Step 2: 문서 인덱싱

1. 새 Bookshelf를 우클릭하고 **Ingest Documents**를 선택합니다.
2. 파일 2개 이상 또는 폴더를 선택합니다. (PDF, Markdown, Office 문서, 코드 등 텍스트 기반 형식)
3. 인덱싱은 백그라운드에서 진행되며 진행률이 표시됩니다.

> 💡 **샘플 문서 추천**: 본인 분야의 논문 PDF 2~3편, 또는 사내 기술 문서/SOP. 공개 자료가 필요하면 arXiv 논문 PDF를 사용하세요.

> 🔖 Discovery는 **로컬 임베딩 모델**(`all-MiniLM-L6-v2` ONNX)을 포함합니다. API 키 없이 오프라인에서 시맨틱 검색이 가능하며, Azure OpenAI가 설정되어 있으면 더 높은 품질로 그것을 사용합니다.

### Step 3: 확인

인덱싱이 끝나면 문서 수와 **녹색 상태 점**이 표시됩니다.

---

## 2.3 Copilot에게 내 문서 질문하기

1. Bookshelf 패널에서 `QuickStart` **체크박스를 선택**합니다. (Copilot에 도구로 노출)
2. **Copilot Chat**을 엽니다. (Windows: `Ctrl+Alt+I`, 또는 채팅 아이콘)
3. 인덱싱한 문서에서만 답할 수 있는 질문을 합니다.

```
QuickStart Bookshelf에 있는 문서들의 핵심 결론을 요약해줘. 출처도 함께 알려줘.
```

```
이 문서들에서 서로 상충하는 주장이나 한계점이 있다면 정리해줘.
```

Copilot이 Bookshelf를 검색하고 **문서로 연결되는 인용(citation)**과 함께 답변합니다. 인용이 보인다면 내 문서를 근거로 답했다는 증거입니다.

> ⚠️ 체크박스를 해제하면 Copilot은 해당 Bookshelf를 사용할 수 없습니다. 답변이 일반 지식으로만 나온다면 체크 상태를 확인하세요.

---

## 2.4 과학 도구(Agent Plugin) 연동

**Agent Plugin Marketplace**는 과학 기관이 지원하는 무료 MCP 서버를 큐레이션해 제공합니다.

| 분야 | 플러그인 |
|------|---------|
| **생물의학·생명과학** 🧬 | BioMCP (PubMed + 임상시험), RCSB PDB (단백질 구조), UniProt (단백질 서열), NCBI Entrez |
| **물리과학·공학** ⚛️ | NASA PDS (행성 데이터), OPTIMADE (결정 구조·재료과학) |
| **과학 문헌·검색** 📄 | arXiv, bioRxiv / medRxiv |

### Step 1: Marketplace 추가

VS Code 사용자 설정(`settings.json`)에 Agent Plugin Marketplace URL을 추가합니다. (URL은 [Discovery 저장소](https://github.com/microsoft/discovery)에서 확인)

```jsonc
"chat.plugins.marketplaces": [
  // Agent Plugin Marketplace URL
]
```

### Step 2: 플러그인 활성화

1. VS Code의 **Agent Plugins** 패널에서 **arXiv**를 찾아 토글을 켭니다.
2. 시작/중지/재연결은 VS Code 플러그인 호스트가 자동 처리합니다.

### Step 3: 사용해보기

```
Find recent arXiv papers on diffusion models for protein design.
```

> ⚠️ 대부분의 MCP 서버는 외부 API를 호출하므로 **질의 시 인터넷 연결**이 필요합니다. (Discovery 자체는 로컬 실행)

---

## 2.5 Task로 연구 계획 세우기

Task는 단순 체크리스트가 아니라, **명시적 의존성과 상태 머신을 가진 DAG**입니다. "지금 시작 가능한 작업은?", "막혀 있는 작업은?" 같은 질의를 기본 지원합니다.

### 상태 값

| 상태 | 의미 |
|------|------|
| `new` | 생성됨, 미시작 |
| `executing` | 진행 중 |
| `executionDone` | 작업 완료, 검증 대기 |
| `complete` | 검증 완료 |
| `onHold` | 의도적 보류 |
| `failed` | 시도했으나 실패 |
| `incomplete` | 시작했으나 완료하지 않음 |
| `stale` | 오래 방치됨 |
| `flaggedHuman` / `flaggedAi` | 사람/AI의 확인 필요 |
| `removed` | 소프트 삭제 |

> ⚠️ 상태 이름은 정확해야 합니다. `done`, `in-progress`, `closed`, `pending`은 **유효하지 않아** 거부됩니다.

### Step 1: Task 그래프 만들기

Copilot Chat에서 요청합니다.

```
Use the tasks tool to plan a 5-step literature review on solid-state battery cathodes.
Create a parent task and 5 dependent sub-tasks.
```

**Tasks** 패널에 부모 Task, 하위 Task, 의존성이 생성되는 것을 확인합니다.

### Step 2: 시작 가능한 작업 조회

```
What tasks are ready to work on right now?
```

모든 의존 Task가 `complete` 또는 `executionDone`이면 **ready**, 그렇지 않으면 **blocked**입니다.

> 💡 **실습**: 이번 주 실제 업무 하나를 3단계 Task 그래프로 만들고, 가장 먼저 시작할 작업을 물어보세요.

---

## 2.6 Discovery Engine 실행

**Discovery Engine**은 Bookshelf, Agent, Tool을 사용해 다단계 작업을 자율적으로 진행하는 장기 실행 에이전트입니다. ("이 논문들을 훑고 X에 대한 새로운 내용을 요약해줘")

### 자율성 수준

| 수준 | 의미 |
|------|------|
| **Full** | 허용된 도구를 확인 없이 사용 |
| **Supervised** | 각 도구 호출을 제안하고 **사용자 승인을 기다림** — 첫 실행에 권장 |
| **Locked** | 엄격한 화이트리스트의 도구만 사용 |

### Step 1: Engine 정의

`.discovery/config.json`의 `cognition.engines`에 추가합니다. (기존 내용이 있다면 병합)

```jsonc
{
  "cognition": {
    "engines": [
      {
        "definitionId": "research-sweep",
        "displayName": "Research Sweep",
        "adapterKind": "copilot-cli",
        "systemPrompt": "Search bookshelves, synthesize findings, produce a summary.",
        "policy": { "level": "Supervised" }
      }
    ]
  }
}
```

### Step 2: 시작

둘 중 하나를 사용합니다.

- **Command Palette** (`Ctrl+Shift+P`) → `Microsoft Discovery: Start Engine` → `research-sweep`
- **Copilot Chat**: `Start the research-sweep engine and analyze my QuickStart shelf.`

Supervised 모드에서는 각 작업마다 승인/거부 대화상자가 나타납니다. **Engines** 패널에서 언제든 일시정지·재개·중지할 수 있습니다.

> ⚠️ 외부 시스템을 변경하는 도구에 대해 새 Engine을 `Full` 모드로 실행하지 마세요. 프롬프트와 도구를 신뢰할 수 있을 때까지 `Supervised`를 사용합니다.

---

## 2.7 Notebook에 결과 기록하기

Notebook은 연구 **내용**(발견, 결정, 가설, 정리)이 저장되는 곳입니다.

| 형식 | 사용 시점 | 형태 |
|------|----------|------|
| **Jupyter** | 개인 실험 일지, 메모와 실행 셀 혼합 | 노트북 파일 (Finding, Decision, Hypothesis 등 셀 유형) |
| **Wiki** | 팀 공유 지식 | `decisions.md`, `findings.md`, `notes.md` 등 `.md` 폴더 |
| **Brief** | 진행에 따라 자동 갱신되는 요약 | `brief.md` (시스템이 제안, 사용자가 수락/거절) |

### 생성

- **Copilot Chat**: `Create a wiki notebook called Catalyst Study.`
- **사이드바**: **Notebooks** 패널 → **+** → 형식 선택 → 이름 입력

### 내용 추가

- 파일/노트북 편집기에 직접 작성
- Bookshelf 검색 결과 고정(pin)
- Chat에서: `Save this to my notebook: [내용]`
- 노트북의 sources 폴더에 파일 추가 (다음 세션에서 인식)

### 발행

```
Render my Catalyst Study notebook as LaTeX.
```

현재 Wiki 페이지, LaTeX, PowerPoint 개요를 지원합니다.

---

## 2.8 dx CLI로 실행하기

지금까지의 작업은 `dx` CLI로도 동일하게 수행할 수 있어 스크립트/자동화에 유용합니다. (아래는 PowerShell 예시, 경로는 본인 Workspace로 변경)

```powershell
# Workspace 초기화 및 점검
dx init --workspace C:\work\my-project
dx doctor --workspace C:\work\my-project

# Bookshelf
dx bookshelf create papers --workspace C:\work\my-project
dx bookshelf ingest <shelf-id> C:\papers --recursive --workspace C:\work\my-project
dx bookshelf search <shelf-id> "battery electrolyte stability" --workspace C:\work\my-project
dx bookshelf ask "What are the main failure modes?" --shelf <shelf-id> --sources --workspace C:\work\my-project

# Task / Catalog / Engine
dx task create "Review new catalyst results" --priority 2 --workspace C:\work\my-project
dx task graph --workspace C:\work\my-project --output json
dx catalog list --workspace C:\work\my-project
dx engine list-definitions --workspace C:\work\my-project
```

---

## 2.9 체크리스트

- [ ] Bookshelf를 만들고 문서 2개 이상을 인덱싱했다
- [ ] Copilot이 **인용이 포함된** 답변을 반환하는 것을 확인했다
- [ ] 과학 도구(예: arXiv) 하나를 활성화해 질의했다
- [ ] 부모/하위 Task와 의존성이 있는 Task 그래프를 만들었다
- [ ] Supervised 모드로 Engine을 실행하고 작업을 승인/거부해 보았다
- [ ] Notebook을 만들고 결과를 저장했다
- [ ] `dx` 명령으로 같은 작업을 한 번 이상 수행했다

### 🎉 정리

| # | 핵심 교훈 |
|---|----------|
| 1 | **로컬 우선** — 데이터, 인덱스, Task, Notebook이 모두 내 PC에 있고 버전 관리가 가능합니다 |
| 2 | **인용 기반 답변** — Bookshelf로 내 문서를 근거로 한 답을 얻습니다 |
| 3 | **Supervised로 시작** — Engine은 신뢰가 쌓일 때까지 승인 모드로 실행합니다 |
| 4 | **GUI와 CLI는 동일한 SDK** — 반복 작업은 `dx`로 자동화합니다 |

---

## 참고 자료

- [Discovery App Quick Start](https://github.com/microsoft/discovery/blob/main/docs/discovery-app/quickstart.md)
- [Bookshelf and Knowledge Bases](https://learn.microsoft.com/azure/microsoft-discovery/concept-bookshelf-knowledge-bases)
- [Discovery Engine overview](https://learn.microsoft.com/azure/microsoft-discovery/concept-discovery-engine)
- [Tasks and investigations](https://learn.microsoft.com/azure/microsoft-discovery/concept-tasks-investigations)
- [Microsoft Discovery 공식 문서](https://learn.microsoft.com/en-us/azure/microsoft-discovery/)
