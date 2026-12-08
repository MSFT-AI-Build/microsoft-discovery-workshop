# 섹션 2: Microsoft Discovery App 사용해보기

## 📑 목차

- [개요](#개요)
- [2.1 Discovery 화면 둘러보기](#21-discovery-화면-둘러보기)
- [2.2 Bookshelf 만들기](#22-bookshelf-만들기)
- [2.3 Copilot에게 내 문서 질문하기](#23-copilot에게-내-문서-질문하기)
- [2.4 Tool 연동하기](#24-tool-연동하기)
- [2.5 Agent 만들고 활용하기](#25-agent-만들고-활용하기)
- [2.6 Session에 Agent 할당하기](#26-session에-agent-할당하기)
- [2.7 체크리스트](#27-체크리스트)
- [참고 자료](#참고-자료)

---

## 개요

이 섹션에서는 [섹션 1](../01-app-setup/)에서 준비한 Workspace에서 Discovery의 핵심 기능을 순서대로 체험합니다. 소요 시간은 약 30~45분입니다.

**진행 흐름**: 화면 이해(2.1) → Bookshelf(2.2~2.3) → Tool(2.4) → Agent(2.5~2.6)

| 개념 | 설명 | 예시 |
|------|------|------|
| **Workspace** | 프로젝트의 기반이 되는 임의의 폴더. 설정과 상태는 모두 `.discovery/`에 저장되어 폴더째 공유·버전 관리할 수 있습니다 | `~/research/protein-design` 폴더를 열면 그 자체가 하나의 Discovery 프로젝트 |
| **Bookshelf** 📚 | PDF, Markdown, Office, 코드를 인덱싱해 시맨틱·키워드·그래프 검색과 인용(Citation) 기반 답변을 제공하는 프로젝트 로컬 지식 베이스 | 논문 PDF 3편을 넣고 "세 논문의 공통 결론은?"이라고 질문 |
| **Tools** 🔧 | PubMed, arXiv 등 MCP 서버나 Skill을 연결해 Copilot과 Agent가 호출할 수 있게 하는 외부 기능 | arXiv MCP 서버로 최신 논문 검색 |
| **Agents** 🤖 | 역할, 지침, 사용할 Tool 범위가 정의된 작업 수행자(`*.agent.md`) | "문헌 리뷰어" 에이전트: Bookshelf와 arXiv만 사용, 항상 출처 표기 |

**한눈에 보는 관계**: *Bookshelf(지식)*와 *Tools(기능)*를 *Agent(역할)*에게 부여하고, Session에서 Agent에게 작업을 맡깁니다.

---

## 2.1 Discovery 화면 둘러보기

사이드바에서 **Discovery** 액션 버튼을 선택하면 접이식 패널이 열립니다.

| 패널 | 설명 |
|------|------|
| **Project** | 현재 프로젝트 범위의 파일 자산 (탐색기 형태) |
| **Bookshelf** | 프로젝트 로컬 GraphRAG 기반 지식 베이스 |
| **Tools** | 기본 제공 및 직접 추가한 도구 목록 |
| **Agents** | 업무를 맡길 에이전트 (기본 범용 에이전트 제공) |
| **Dependencies** | 실행에 필요한 구성 요소 상태 |

### 알아두면 좋은 UI 규칙

- **체크박스**: Bookshelf/Tool 소스 옆 체크박스는 GitHub Copilot에 노출할지 여부를 결정합니다. 체크하면 Copilot이 도구로 사용합니다.
- **상태 점(녹/황/적)**: 프로바이더나 소스의 연결 상태입니다.
- **우클릭**: 항목별 컨텍스트 메뉴로 가능한 작업을 확인합니다.
- **프로젝트 구성하기 Tip**: Microsoft Discovery App 은 Code 기반의 환경 설정을 지원합니다. 워크샵의 대부분의 설정은 GitHub Copilot 을 통해 채팅 인터페이스로 구성해볼 수 있습니다.

---

## 2.2 Bookshelf 만들기

BookShelf 는 Microsoft Discovery 에서 사용하는 GraphRAG 기반의 프로젝트 로컬 지식베이스 입니다.

Discovery 는 Research 지원을 위해 다음과 같은 핵심 기능을 지원합니다.

* 인덱싱 : PDF, Markdown, Office 문서, 코드 등을 수집(Ingestion: Files/Folder/URL/Workspace)해서 인덱싱합니다.
* 검색 : Semantic, Keyword, Graph Search 를 지원합니다.
* 인용 기반 답변 : Copilot 이 문서를 근거로 Citation(출처)을 표시하도록 합니다.

**GraphRAG 쉽게 이해하기**: 일반 검색은 문서 조각만 찾지만, GraphRAG는 문서 속 개념과 관계(예: *논문 A가 방법 B를 개선*)를 그래프로 연결합니다. 그래서 "여러 논문에 걸친 공통점/상충점" 같은 종합 질문에 강합니다.

### Step 1: Bookshelf 생성

![06_discovery_app_bookshelf](../image/06_discovery_app_bookshelf.png)

1. **Bookshelf** 패널에서 **+** 버튼을 클릭합니다.
2. 이름을 `agentic-research`로 지정합니다.
3. BookShelf 에서 사용할 기반 모델을 선택할 수 있습니다. Embedding 은 Copilot 기반의 모델이 선택되지만 답변에 대해서는 GitHub Copilot 이 제공하는 수많은 모델 중 하나를 선택해서 생성합니다.


### Step 2: 문서 소스 선택 및 완료

![07_discovery_app_bookshelf_files](../image/07_discovery_app_bookshelf_files.png)

1. Files 탭으로 이동해서 소스 유형(Files, Folder, URL, Workspace)을 고르고 여러 개의 파일들과 외부 인터넷 소스를 선택합니다. (PDF, Markdown, Office 문서, 코드 등 텍스트 기반 형식)
2. 구성된 설정을 확인 후 생성합니다.

> 💡 **샘플 문서 추천**: 본인 분야의 논문 PDF 2~3편, 또는 사내 기술 문서/SOP. 공개 자료가 필요하면 arXiv 논문 PDF를 사용하세요.

> 🔖 Discovery는 **로컬 임베딩 모델** 을 자체적으로 포함합니다. API 키 없이 오프라인에서 시맨틱 검색이 가능하며, Azure OpenAI가 설정되어 있으면 더 높은 품질로 그것을 사용합니다.

### Step 3: 확인

인덱싱이 끝나면 문서 수와 **녹색 상태 마크** 가 표시됩니다. 이 상태가 되어야 다음 단계에서 Copilot이 문서를 검색할 수 있습니다.

---

## 2.3 Copilot에게 내 문서 질문하기

### Step 1: Bookshelf 를 Knowledgebase 로 Copilot 에 질문하기

![07_discovery_app_bookshelf_query](../image/07_discovery_app_bookshelf_query.png)

1. Discovery App 좌측의 New Session 을 클릭합니다.
2. Discovery App 은 기본적으로 Bookshelf 에 대해 Indexing 을 하고 있기 때문에 내용을 참고할 수 있습니다.
3. 채팅 인터페이스를 통해 Copilot 을 통해 Bookshelf 를 이용해봅니다.

채팅 예시 : 

```
agentic-research Bookshelf에 있는 문서들의 핵심 결론을 요약해줘. 출처도 함께 알려줘.
```

```
이 문서들에서 서로 상충하는 주장이나 한계점이 있다면 정리해줘.
```

Copilot이 Bookshelf를 검색하고 **문서로 연결되는 인용(citation)**과 함께 답변합니다. 인용이 보인다면 내 문서를 근거로 답했다는 증거입니다.

> ⚠️ Bookshelf 를 Agent 를 만들어서 작업을 일임하는 경우 Discovery Bookshelf 를 실행할 수 있는 Tool 을 포함시켜줘야합니다. Interactive Chat 의 경우 툴이 내장되어있어서 별도로 설정해줘야하는 부분은 없습니다.

---

## 2.4 Tool 연동하기


**Tool**은 Copilot과 Agent가 호출할 수 있는 외부 기능(Skills, MCP 서버 등)입니다. **Agent Capabilities > Tools** 패널에는 카탈로그에 등록된 플러그인이 나열됩니다.

### Step 1: Built-In Tool 확인 및 추가

![08_discovery_app_tools](../image/08_discovery_app_tools.png)

1. AI Capabilities 버튼을 클릭하고 Tools 를 선택합니다.
2. Available 탭을 선택하면 기본적으로 제공되지만 활성화되지 않은 Tool 목록을 확인하실 수 있습니다. 기본적으로 GitHub Copilot 활용을 위한 Awesome-copilot Toolkit 이 제공됩니다.
3. 사용 사례에 맞게 ... 버튼을 클릭해서 Tool 들을 Install 해보세요!

> ⚠️ Discovery App 의 기능 사용을 위한 Tool 들은 기본적으로 App 에 내장되어 있으므로 별도로 설정하실 부분은 없습니다. GitHub Copilot 은 내장된 Tool 들을 이용해서 Discovery App 전체에 대해 작업을 수행할 수 있습니다.


### Step 2: Tool 추가

![09_discovery_app_tools_new](../image/09_discovery_app_tools_new.png)

1. Discovery App 에서 참조 가능한 외부 Tool 들을 연동할 수 있습니다.

| 소스 유형 | 설명 | 권장 사례 |
|-----------|------|-----|
| **HTTP MCP Server** | 원격/네트워크 엔드포인트(URL)로 동작하는 MCP 서버(SSE). URL 과 필요 시 인증 헤더를 등록해 연결합니다. | 팀/조직이 공유하는 서버를 사용하는 경우. 인증 및 보안 매커니즘이 제공되는 경우.
| **stdio MCP Server** | PC 에서 명령어로 프로세스를 실행하고 표준입출력(stdin/stdout)으로 통신하는 MCP 서버 | 네트워크 노출이 없고 로컬 파일/도구를 쓸 수 있는 런타임 환경.
| **Skills Folder** | SKILL.md 를 포함한 로컬 폴더를 등록하는 방식입니다. | 원격지 서버 없이 파일만으로 기능을 확장하고 Git 기반 버전 관리가 용이한 경우.


**MCP(Model Context Protocol)란?** AI가 외부 도구·데이터를 호출하는 표준 규약입니다. USB처럼 한 번 연결하면 어떤 MCP 지원 클라이언트에서도 같은 도구를 쓸 수 있습니다. 예: arXiv MCP 서버를 등록하면 "최신 논문 찾아줘"가 실제 arXiv 검색으로 이어집니다.

### Step 3: 사용해보기

1. New Session 을 열어 등록된 Tool 들을 활용할 수 있도록 질의를 수행합니다. AI Capabilities 에 등록된 Tool 은 Agent Session 이 사용 가능합니다.

```
Find recent arXiv papers on diffusion models for protein design.
```

> ⚠️ Remote MCP 서버를 연동하는 경우 인터넷 연결과 (종류에 따라) 보안 인증이 필요할 수 있습니다.

---

## 2.5 Agent 만들고 활용하기

![10_discovery_app_agent](../image/10_discovery_app_agent.png)

**Microsoft Discovery Agent**는 Discovery 플랫폼에서 과학 연구 작업을 대신 수행할 수 있는 AI 어시스턴트입니다.
자연어 지침으로 동작을 정의하며, 추론 루프 & 에이전트 팀 & 연구 도구 & 지식 베이스와 같은 과학 연구 기능과 결합하여 동작할 수 있습니다.
Discovery App 에서 내부적으로 Agent 정의는 `*.agent.md` 파일(YAML 머리말 + 지침)로 관리됩니다.

### Step 1: Agent 정의 확인 및 작성

![11_discovery_app_agent_new](../image/11_discovery_app_agent_new.png)

1. AI capabilities > Agent 탭을 클릭해서 Agent 화면으로 진입한 뒤 Create Agent 버튼을 클릭해서 에이전트 생성을 시작합니다.

2. 에이전트 생성 시 식별할 수 있는 레이블과 함께 Prompt Instruction 을 기본으로 부여할 수 있습니다. AGENTS.md 파일 기반으로 동작하는 별도의 독립 에이전트입니다.

3. Tools 에 에이전트가 갖고 동작할 수 있는 Tool 들을 정의할 수 있습니다. Bookshelf 기반 동작을 수행하기 위해서 Tool 들을 등록해줍니다.

**Agent 정의 예시** (`literature-reviewer.agent.md`):

```markdown
---
name: literature-reviewer
description: 논문을 요약하고 근거를 정리하는 문헌 리뷰어
tools: [bookshelf, arxiv]
---
Bookshelf와 arXiv만 근거로 사용하고, 모든 주장에 출처를 표기하세요.
결과는 "핵심 주장 / 근거 / 한계" 3개 항목으로 정리하세요.
```

> 💡 처음에는 `tools` 범위를 필요한 항목으로 좁히고, 동작을 확인한 뒤 넓혀가세요.

---

## 2.6 Session에 Agent 할당하기

Session 에서 수행할 작업을 Agent 에 맡길 수 있습니다.

![12_discovery_app_session_agent](../image/12_discovery_app_session_agent.png)

### Step 1: Agent 할당

1. New Session 을 클릭한 뒤 신규 세션을 생성합니다.
2. + 버튼을 누르고 Agent 를 클릭해서 이전에 생성한 에이전트 또는 기본 제공되는 Scientific Reasoning 에이전트를 선택합니다.
3. 작업물을 위한 추가 프롬프트를 입력하고 세션을 시작합니다.
4. Microsoft Discovery 는 비정형으로 쉽게 확장 가능한 세션을 구성할 수 있게 지원합니다. 프롬프트 기반으로 자유롭게 에이전트 세션을 실행합니다.

```
생성된 에이전트는 일반적인 프롬프트를 정의하고, Session 내 프롬프트에 개별 작업에 대한 디테일을 부여하는 것이 여러 사용 사례를 효율적으로 커버할 수 있는 방법이 됩니다.
사용 사례에 맞게 재사용 가능하도록 에이전트를 설계하고, 세션을 관리하세요!
```

---


## 2.7 체크리스트

- [ ] Discovery 사이드바의 주요 패널(Bookshelf, Tools, Agents 등)과 UI 규칙을 확인했다
- [ ] Bookshelf를 만들고 문서 2개 이상을 인덱싱했다 (녹색 상태 확인)
- [ ] Copilot이 **인용이 포함된** 답변을 반환하는 것을 확인했다
- [ ] Tool(예: arXiv MCP 서버)을 추가·활성화해 Session에서 질의했다
- [ ] Agent를 만들고 필요한 Tool 범위(예: Bookshelf)를 지정했다
- [ ] 새 Session에 Agent를 할당해 작업을 실행했다

---

## 참고 자료

- [Bookshelf and Knowledge Bases](https://learn.microsoft.com/azure/microsoft-discovery/concept-bookshelf-knowledge-bases)
- [Microsoft Discovery 공식 문서](https://learn.microsoft.com/en-us/azure/microsoft-discovery/)
