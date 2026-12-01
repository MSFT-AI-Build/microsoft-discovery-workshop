# Microsoft Discovery Hands-on Workshop

![00_discovery_intro](image/00_discovery_intro.jpg)

> Microsoft Discovery App 설치부터 Bookshelf, Tool, Task, Agent, Engine, Notebook 활용, 그리고 **고객 연구 워크로드 적용**까지 — 연구자와 엔지니어를 위한 실습 중심 워크샵입니다.

---

## 소개

Microsoft Discovery는 **에이전트 오케스트레이션, 고급 추론, 그래프 기반 지식 기반, 고성능 컴퓨팅**을 결합하여 과학 연구 및 R&D 워크플로를 가속하는 확장형 플랫폼입니다. 두 가지 경험으로 제공됩니다.

| 경험 | 설명 | 시작점 |
|------|------|--------|
| 🖥️ **Microsoft Discovery App** | 개인 평가용 로컬 데스크톱 클라이언트 (Azure 구독 불필요) | [microsoft/discovery](https://github.com/microsoft/discovery) |
| ☁️ **Microsoft Discovery (Azure)** | Azure 기반 팀 규모의 클라우드 서비스 | [Microsoft Learn](https://learn.microsoft.com/en-us/azure/microsoft-discovery/) |

본 워크샵은 **Microsoft Discovery App**을 설치하고 핵심 개념을 직접 체험(섹션 1~2)한 뒤, **Solution Engineer와 함께 고객의 실제 연구 주제에 적용(섹션 3)**하는 데 집중합니다. 섹션 3이 이 워크샵의 핵심입니다.

### 💡 이 워크샵을 통해 얻을 수 있는 것

- ✅ Microsoft Discovery App **설치 및 로그인, 프로젝트 셋업**
- ✅ 나만의 문서로 **Bookshelf** 구축 및 인용 기반 질의
- ✅ 과학 도구(MCP) 연동, **Task · Purpose · Agent** 구성, **Discovery Engine** 실행
- ✅ **Notebook**으로 연구 결과 기록 및 발행
- ⭐ **고객의 연구 주제와 데이터**로 Discovery 환경을 함께 구성하고 가치를 검증

---

## 대상

| 역할 | 관련 섹션 | 주요 관심사 |
|------|-----------|------------|
| 연구자 / 과학자 | 섹션 1, 2, 3 | 문헌 지식화, 연구 계획, 결과 기록, 내 연구에 적용 |
| R&D 엔지니어 | 섹션 1, 2, 3 | 도구 연동, 에이전트 기반 자동화 |
| 플랫폼 / IT 담당자 | 섹션 1 | 설치 요건 및 환경 준비 |
| Solution Engineer | 섹션 1, 2, 3 | 섹션 3 진행 주도, 고객 시나리오 구성 |

---

## 워크샵 리소스

| 항목 | 설명 |
|------|------|
| **운영체제** | Windows 11 (x64/Arm64), macOS (Apple Silicon), 또는 RHEL x64 |
| **GitHub 계정 + Copilot 구독** | 필수. Discovery는 GitHub Copilot으로 대화·에이전트 기능을 구동합니다 |
| **디스크 여유 공간** | 약 3 GB + Bookshelf용 추가 공간 |
| **VS Code** *(선택)* | Agent Plugin Marketplace 설정 시 사용 |
| **샘플 문서** | PDF, Markdown 등 2개 이상 (논문 또는 사내 문서). 섹션 3은 고객이 연구 주제와 자료 3~5건을 사전에 준비 |

---

## 워크샵 구성

| # | 섹션 | 설명 | 난이도 |
|---|------|------|--------|
| 1 | [Microsoft Discovery App 설치 및 준비](./01-app-setup/) | 요구 사항 확인, 설치 파일 다운로드·설치, GitHub 로그인, 프로젝트 셋업 | ⭐ |
| 2 | [Microsoft Discovery App 사용해보기](./02-app-hands-on/) | UI 둘러보기, Bookshelf, Tool, Task, Purpose, Agent, Discovery Engine, Notebook (Hands-on Lab) | ⭐⭐ |
| 3 | [고객 연구 워크로드에 적용하기](./03-app-research/) ⭐ **핵심** | Solution Engineer 주도로 고객의 연구 주제와 데이터에 Discovery 적용 | ⭐⭐⭐ |

---

## 워크샵 상세 안내

### 📘 섹션 1 — Microsoft Discovery App 설치 및 준비

플랫폼별 설치 파일을 내려받아 설치하고 앱을 실행합니다. GitHub 계정으로 로그인한 뒤, 새 Project를 만들고 GitHub Copilot 기반으로 프로젝트 셋업을 마칩니다.

### 📗 섹션 2 — Microsoft Discovery App 사용해보기 (Hands-on Lab)

Discovery 사이드바의 구성 요소를 둘러본 뒤, Bookshelf를 만들어 문서를 인덱싱하고 Copilot에게 **인용이 포함된 답변**을 받아봅니다. 이어 Tool 연동, DAG 기반 Task, Purpose, Agent 정의와 할당, Supervised 모드의 Engine, Notebook 발행까지 연구 흐름 전체를 체험합니다.

### 📙 섹션 3 — 고객 연구 워크로드에 적용하기 ⭐ 핵심

> 👤 **Solution Engineer 주도**로 진행됩니다.

섹션 2가 Discovery App 자체를 익히는 Hands-on Lab이었다면, 섹션 3은 **고객과 고객의 워크로드를 직접 함께 구성**하는 세션입니다. 고객의 연구 주제로 Purpose를 정의하고, 고객 문서로 Bookshelf를 만들고, 필요한 Tool을 연동해 Task와 Agent를 구성한 뒤, 결과를 Notebook에 기록하며 적용 가치와 다음 단계를 논의합니다.

---

## 참고 자료

- [microsoft/discovery (App 배포 및 문서)](https://github.com/microsoft/discovery)
- [Microsoft Discovery 공식 문서 (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/microsoft-discovery/)
- [Discovery App Quick Start](https://github.com/microsoft/discovery/blob/main/docs/discovery-app/quickstart.md)
- [Microsoft Discovery Discussions](https://techcommunity.microsoft.com/category/azure/discussions/microsoft-discovery-discussions)
