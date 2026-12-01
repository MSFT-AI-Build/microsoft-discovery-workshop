# 섹션 2: Microsoft Discovery App 사용해보기

## 📑 목차

- [개요](#개요)
- [2.1 Discovery 화면 둘러보기](#21-discovery-화면-둘러보기)
- [2.2 Bookshelf 만들기](#22-bookshelf-만들기)
- [2.3 Copilot에게 내 문서 질문하기](#23-copilot에게-내-문서-질문하기)
- [2.4 Tool 연동하기](#24-tool-연동하기)
- [2.5 Task로 연구 계획 세우기](#25-task로-연구-계획-세우기)
- [2.6 Purpose 정의하기](#26-purpose-정의하기)
- [2.7 Agent 만들고 활용하기](#27-agent-만들고-활용하기)
- [2.8 Task에 Agent 할당하기](#28-task에-agent-할당하기)
- [2.9 Discovery Engine 실행](#29-discovery-engine-실행)
- [2.10 Notebook에 결과 기록하기](#210-notebook에-결과-기록하기)
- [2.11 체크리스트](#211-체크리스트)
- [참고 자료](#참고-자료)

---

## 개요

이 섹션에서는 [섹션 1](../01-app-setup/)에서 준비한 Workspace에서 Discovery의 핵심 기능을 순서대로 체험합니다. 소요 시간은 약 30~45분입니다.

**진행 흐름**: Bookshelf(2.2~2.3) → Tool(2.4) → Task(2.5) → Purpose(2.6) → Agent(2.7~2.8) → Engine(2.9) → Notebook(2.10)

| 개념 | 설명 |
|------|------|
| **Workspace** | 프로젝트의 기반이 되는 임의의 폴더. 모든 상태는 `.discovery/`에 저장됩니다 |
| **Bookshelf** 📚 | PDF, Markdown, Office, 코드를 인덱싱해 시맨틱·키워드·그래프 검색과 인용 기반 답변을 제공하는 지식 베이스 |
| **Tools** 🔧 | PubMed, arXiv 등 MCP 서버를 연결해 Copilot과 Agent가 호출할 수 있게 하는 외부 기능 |
| **Tasks** 📋 | 의존성과 상태를 가진 작업 그래프(DAG) |
| **Purpose** 🎯 | Task를 정렬하는 목표(최종 상태)와 달성 여부를 판단하는 Outcome |
| **Agents** 🤖 | 역할, 지침, 사용할 Tool 범위가 정의된 작업 수행자 |
| **Engines** 🛞 | 여러 단계를 자율적으로 수행하는 장기 실행 에이전트 |
| **Notebooks** 📓 | 발견, 결정, 가설을 기록하고 발행하는 연구 문서 |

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
- **프로젝트 구성하기 Tip**: Microsoft Discovery App 은 Code 기반의 환경 설정을 지원합니다. 워크샵의 대부분의 설정은 GitHub Copilot 을 통해 채팅 인터페이스로 구성해볼 수 있습니다.

---

## 2.2 Bookshelf 만들기

### Step 1: Bookshelf 생성

![06_discovery_app_bookshelf](../image/06_discovery_app_bookshelf.png)

1. **Bookshelf** 패널에서 **+** 버튼을 클릭합니다.
2. 이름을 `agentic-research`로 지정합니다.
3. 프로바이더 선택이 나오면 기본값을 사용합니다. (문서를 읽고 인덱싱·검색하는 알고리즘)

> 💡 문서 소스는 사용 사례에 따라 **Files, Folder, URL, Workspace** 중에서 선택할 수 있습니다.

### Step 2: 문서 인덱싱

1. 새 Bookshelf를 우클릭하고 **Ingest Documents**를 선택합니다.
2. 소스 유형(Files, Folder, URL, Workspace)을 고르고 파일 2개 이상 또는 폴더를 선택합니다. (PDF, Markdown, Office 문서, 코드 등 텍스트 기반 형식)
3. 인덱싱은 백그라운드에서 진행되며 진행률이 표시됩니다.

> 💡 **샘플 문서 추천**: 본인 분야의 논문 PDF 2~3편, 또는 사내 기술 문서/SOP. 공개 자료가 필요하면 arXiv 논문 PDF를 사용하세요.

> 🔖 Discovery는 **로컬 임베딩 모델**(`all-MiniLM-L6-v2` ONNX)을 포함합니다. API 키 없이 오프라인에서 시맨틱 검색이 가능하며, Azure OpenAI가 설정되어 있으면 더 높은 품질로 그것을 사용합니다.

### Step 3: 확인

인덱싱이 끝나면 문서 수와 **녹색 상태 점**이 표시됩니다. 이 상태가 되어야 다음 단계에서 Copilot이 문서를 검색할 수 있습니다.

---

## 2.3 Copilot에게 내 문서 질문하기

### Step 1: Bookshelf를 Copilot에 노출

Bookshelf 패널에서 `agentic-research` **체크박스를 선택**합니다. (Copilot에 도구로 노출)

### Step 2: 질문하기

**Copilot Chat**을 엽니다. (Windows: `Ctrl+Alt+I`, 또는 채팅 아이콘) 인덱싱한 문서에서만 답할 수 있는 질문을 합니다.

```
agentic-research Bookshelf에 있는 문서들의 핵심 결론을 요약해줘. 출처도 함께 알려줘.
```

```
이 문서들에서 서로 상충하는 주장이나 한계점이 있다면 정리해줘.
```

Copilot이 Bookshelf를 검색하고 **문서로 연결되는 인용(citation)**과 함께 답변합니다. 인용이 보인다면 내 문서를 근거로 답했다는 증거입니다.

> ⚠️ 체크박스를 해제하면 Copilot은 해당 Bookshelf를 사용할 수 없습니다. 답변이 일반 지식으로만 나온다면 체크 상태를 확인하세요.

---

## 2.4 Tool 연동하기

**Tool**은 Copilot과 Agent가 호출할 수 있는 외부 기능(MCP 서버 등)입니다. **Tools** 패널에는 카탈로그에 등록된 플러그인이 나열되며, 상태에 따라 *Discovered*(발견됨) / *In scope*(사용 범위에 포함)로 표시됩니다.

### Step 1: Tool 소스 추가

![07_discovery_app_tools](../image/07_discovery_app_tools.png)

1. **Tools** 패널 상단의 **+** 버튼을 클릭합니다.
2. 도구 소스 유형을 선택합니다.

| 소스 유형 | 설명 |
|-----------|------|
| **MCP Server** | HTTP 엔드포인트 또는 로컬 stdio 명령으로 실행되는 MCP 서버 |
| **Online Repository** | GitHub URL 또는 `owner/repo` 형식의 저장소 |
| **Local Folder** | 내 PC의 폴더 |

3. 사용할 Tool 옆 체크 표시(In scope)를 확인합니다. 범위에 포함된 Tool만 Copilot과 Agent가 사용할 수 있습니다.

### Step 2: 과학 도구(Agent Plugin) 활성화

**Agent Plugin Marketplace**는 과학 기관이 지원하는 무료 MCP 서버를 큐레이션해 제공합니다.

| 분야 | 플러그인 |
|------|---------|
| **생물의학·생명과학** 🧬 | BioMCP (PubMed + 임상시험), RCSB PDB (단백질 구조), UniProt (단백질 서열), NCBI Entrez |
| **물리과학·공학** ⚛️ | NASA PDS (행성 데이터), OPTIMADE (결정 구조·재료과학) |
| **과학 문헌·검색** 📄 | arXiv, bioRxiv / medRxiv |

VS Code 사용자 설정(`settings.json`)에 Marketplace URL을 추가합니다. (URL은 [Discovery 저장소](https://github.com/microsoft/discovery)에서 확인)

```jsonc
"chat.plugins.marketplaces": [
  // Agent Plugin Marketplace URL
]
```

VS Code의 **Agent Plugins** 패널에서 **arXiv**를 찾아 토글을 켭니다. 시작/중지/재연결은 플러그인 호스트가 자동 처리합니다.

### Step 3: 사용해보기

```
Find recent arXiv papers on diffusion models for protein design.
```

> ⚠️ 대부분의 MCP 서버는 외부 API를 호출하므로 **질의 시 인터넷 연결**이 필요합니다. (Discovery 자체는 로컬 실행)

---

## 2.5 Task로 연구 계획 세우기

Task는 단순 체크리스트가 아니라, **명시적 의존성과 상태 머신을 가진 DAG**입니다. "지금 시작 가능한 작업은?", "막혀 있는 작업은?" 같은 질의를 기본 지원합니다.

### Step 1: Task 만들기

![08_discovery_app_tasks](../image/08_discovery_app_tasks.png)

**Tasks** 패널의 **Create task...**를 선택하거나 Copilot Chat에서 요청합니다.

```
Use the tasks tool to plan a 5-step literature review on solid-state battery cathodes.
Create a parent task and 5 dependent sub-tasks.
```

Task를 열면 상세 화면에서 다음 항목을 관리할 수 있습니다.

| 영역 | 설명 |
|------|------|
| **Validation Requirements** | Task가 완료되었다고 판단할 검증 조건 |
| **Subtasks** | 하위 Task와 진행률 (예: 0/4) |
| **Dependencies** | `Blocked By`(선행 Task) / `Blocking`(후행 Task) |
| **Key Details · State** | 상태, 우선순위, 부모 Task, 상태 변경 |
| **Assignment** | 사용자 또는 Agent에게 할당 ([2.8](#28-task에-agent-할당하기) 참고) |
| **Labels / Related Tasks** | 분류용 레이블, 관련 Task |

### Step 2: 시작 가능한 작업 조회

```
What tasks are ready to work on right now?
```

모든 의존 Task가 `complete` 또는 `executionDone`이면 **ready**, 그렇지 않으면 **blocked**입니다.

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

> 💡 **실습**: 이번 주 실제 업무 하나를 3단계 Task 그래프로 만들고, 가장 먼저 시작할 작업을 물어보세요.

---

## 2.6 Purpose 정의하기

**Purpose**는 Task를 정렬하는 선택적 목표(최종 상태)입니다. 프로젝트가 "무엇을 달성하면 성공인가"를 먼저 정의하면 Task와 Agent가 같은 방향으로 움직입니다.

![09_discovery_app_purpose](../image/09_discovery_app_purpose.png)

**Purpose** 패널의 *Define what success looks like to get started*를 선택하면 **Define Purpose** 화면이 열립니다.

| 항목 | 설명 |
|------|------|
| **Purpose title** | 짧은 레이블 |
| **Statement** | 성공했을 때의 모습 |
| **Why this matters** | 이 목적이 중요한 이유 |
| **Outcomes** | 달성 여부를 판단할 구체적 결과 목록 (`+ Add`) |
| **Progress** | 준비된 Outcome 비율 |

입력 내용은 입력을 멈춘 뒤 자동 저장됩니다. **Run Grade**로 Outcome 달성 여부를 평가하고, **Summary**와 **History**로 결과와 이력을 확인합니다.

> 💡 Outcome은 "문헌 10편 이상 정리", "핵심 가설 3개 도출"처럼 **검증 가능한 문장**으로 작성하세요.

---

## 2.7 Agent 만들고 활용하기

**Agent**는 특정 역할과 사용할 Tool 범위가 정의된 작업 수행자입니다. Agent 정의는 `*.agent.md` 파일(YAML 머리말 + 지침)로 관리됩니다.

### Step 1: 기본 제공 Agent 확인

**Agents** 패널의 **Local Catalog**에서 사용 가능한 Agent를 확인합니다.

| Agent | 역할 |
|-------|------|
| **batteries-included** | 파일 접근, Task 인식, Agent 오케스트레이션을 갖춘 범용 시작 Agent |
| **project-setup-orchestrator** | 대화형 질문으로 프로젝트 셋업을 안내 |
| **vision-orchestrator** | Vision Case 컨텍스트로 과학자의 분석을 코칭 |
| **agentic-grader** | Purpose의 Outcome을 증거 기반으로 평가 |

### Step 2: Agent 정의 확인 및 작성

![10_discovery_app_agent](../image/10_discovery_app_agent.png)

Agent Customizations 화면(Agents, Skills, Instructions, Prompts, Hooks, MCP Servers, Plugins)에서 Agent를 열거나 새로 만듭니다. 아래는 Bookshelf를 검색해 요약하는 `research-agent` 예시입니다.

```markdown
---
name: research-agent
description: "search bookshelf and summarize findings"
tools:
  - "*"
  - "discovery-app.discovery-app/bookshelf"
  - "discovery-app.discovery-app/tasks"
  - "discovery-app.discovery-app/toolCatalog"
  - "discovery.tools.*"
---

You are a research agent to perform task
```

| 필드 | 설명 |
|------|------|
| `name` / `description` | Agent 이름과 설명 (할당 목록에 표시) |
| `tools` | 사용할 수 있는 Tool 범위. Bookshelf, Tasks, Tool Catalog 등을 허용 |
| 본문 | Agent의 역할과 행동 지침 (시스템 프롬프트) |

> 💡 처음에는 `tools` 범위를 필요한 항목으로 좁히고, 동작을 확인한 뒤 넓혀가세요.

---

## 2.8 Task에 Agent 할당하기

2.5에서 만든 Task를 2.7의 Agent에게 맡겨 봅니다.

![11_discovery_app_task_agent](../image/11_discovery_app_task_agent.png)

### Step 1: Agent 할당

1. **Tasks** 패널에서 Task를 열거나 항목의 Agent 실행 버튼을 선택합니다.
2. **Select agent to assign** 목록에서 `research-agent`를 선택합니다.
### Step 2: 수행 및 검증

1. Agent가 Bookshelf와 Tool을 사용해 Task를 수행하고, 진행에 따라 Task 상태가 갱신됩니다.
2. 완료 후 Task의 **Validation Requirements**와 Purpose의 **Outcome**을 기준으로 결과를 검증합니다.

### 전체 연결 구조

| 요소 | 연결 방식 |
|------|----------|
| **Purpose** | 달성할 최종 상태를 정의 |
| **Task** | Purpose를 향한 작업 단위와 의존성 |
| **Agent** | Task를 수행하는 주체 |
| **Tool / Bookshelf** | Agent가 사용하는 도구와 지식 |

---

## 2.9 Discovery Engine 실행

![12_discovery_app_engine](../image/12_discovery_app_engine.png)

**Discovery Engine**은 Bookshelf, Agent, Tool을 사용해 다단계 작업을 자율적으로 진행하는 장기 실행 에이전트입니다. 논문 정리뿐 아니라 복잡한 장기 Task와 실험에도 실행해 볼 수 있습니다.

### 자율성 수준(Policy)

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
- **Copilot Chat**: `Start the research-sweep engine and analyze my agentic-research shelf.`

Supervised 모드에서는 각 작업마다 승인/거부 대화상자가 나타납니다. **Engines** 패널에서 언제든 일시정지·재개·중지할 수 있습니다.

> ⚠️ 외부 시스템을 변경하는 도구에 대해 새 Engine을 `Full` 모드로 실행하지 마세요. 프롬프트와 도구를 신뢰할 수 있을 때까지 `Supervised`를 사용합니다.

---

## 2.10 Notebook에 결과 기록하기

Notebook은 연구 **내용**(발견, 결정, 가설, 정리)이 저장되는 곳입니다.

| 형식 | 사용 시점 | 형태 |
|------|----------|------|
| **Jupyter** | 개인 실험 일지, 메모와 실행 셀 혼합 | 노트북 파일 (Finding, Decision, Hypothesis 등 셀 유형) |
| **Wiki** | 팀 공유 지식 | `decisions.md`, `findings.md`, `notes.md` 등 `.md` 폴더 |
| **Brief** | 진행에 따라 자동 갱신되는 요약 | `brief.md` (시스템이 제안, 사용자가 수락/거절) |

### Step 1: 생성

- **Copilot Chat**: `Create a wiki notebook called Catalyst Study.`
- **사이드바**: **Notebooks** 패널 → **+** → 형식 선택 → 이름 입력

### Step 2: 내용 추가

- 파일/노트북 편집기에 직접 작성
- Bookshelf 검색 결과 고정(pin)
- Chat에서: `Save this to my notebook: [내용]`
- 노트북의 sources 폴더에 파일 추가 (다음 세션에서 인식)

### Step 3: 발행

```
Render my Catalyst Study notebook as LaTeX.
```

발행 형식은 Wiki 페이지, LaTeX, PowerPoint 개요를 지원합니다.

---

## 2.11 체크리스트

- [ ] Bookshelf를 만들고 문서 2개 이상을 인덱싱했다
- [ ] Copilot이 **인용이 포함된** 답변을 반환하는 것을 확인했다
- [ ] 과학 도구(예: arXiv) 하나를 활성화해 질의했다
- [ ] 부모/하위 Task와 의존성이 있는 Task 그래프를 만들었다
- [ ] Purpose의 Statement와 Outcome을 정의했다
- [ ] Agent 정의를 확인하고 Task에 Agent를 할당했다
- [ ] Supervised 모드로 Engine을 실행하고 작업을 승인/거부해 보았다
- [ ] Notebook을 만들고 결과를 저장했다

### 🎉 정리

| # | 핵심 교훈 |
|---|----------|
| 1 | **로컬 우선** — 데이터, 인덱스, Task, Notebook이 모두 내 PC에 있고 버전 관리가 가능합니다 |
| 2 | **인용 기반 답변** — Bookshelf로 내 문서를 근거로 한 답을 얻습니다 |
| 3 | **Supervised로 시작** — Engine은 신뢰가 쌓일 때까지 승인 모드로 실행합니다 |
| 4 | **Purpose → Task → Agent** — 목표를 정의하고 작업으로 나눈 뒤 Agent에게 맡깁니다 |

---

## 참고 자료

- [Discovery App Quick Start](https://github.com/microsoft/discovery/blob/main/docs/discovery-app/quickstart.md)
- [Bookshelf and Knowledge Bases](https://learn.microsoft.com/azure/microsoft-discovery/concept-bookshelf-knowledge-bases)
- [Discovery Engine overview](https://learn.microsoft.com/azure/microsoft-discovery/concept-discovery-engine)
- [Tasks and investigations](https://learn.microsoft.com/azure/microsoft-discovery/concept-tasks-investigations)
- [Microsoft Discovery 공식 문서](https://learn.microsoft.com/en-us/azure/microsoft-discovery/)
