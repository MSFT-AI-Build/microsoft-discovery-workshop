# Microsoft Discovery Hands-on Workshop

> Microsoft Discovery App 설치부터 Bookshelf, Tool, Task, Engine, Notebook 활용까지 — 연구자와 엔지니어를 위한 실습 중심 워크샵입니다.

---

## 소개

Microsoft Discovery는 **에이전트 오케스트레이션, 고급 추론, 그래프 기반 지식 기반, 고성능 컴퓨팅**을 결합하여 과학 연구 및 R&D 워크플로를 가속하는 확장형 플랫폼입니다. 두 가지 경험으로 제공됩니다.

| 경험 | 설명 | 시작점 |
|------|------|--------|
| 🖥️ **Microsoft Discovery App** | 개인 평가용 로컬 데스크톱 클라이언트 (Azure 구독 불필요) | [microsoft/discovery](https://github.com/microsoft/discovery) |
| ☁️ **Microsoft Discovery (Azure)** | Azure 기반 팀 규모의 클라우드 서비스 | [Microsoft Learn](https://learn.microsoft.com/en-us/azure/microsoft-discovery/) |

본 워크샵은 먼저 **Microsoft Discovery App**을 설치하고, 로컬에서 핵심 개념을 직접 체험하는 데 집중합니다.

### 💡 이 워크샵을 통해 얻을 수 있는 것

- ✅ Microsoft Discovery App **설치 및 환경 검증** (`dx doctor`)
- ✅ Workspace와 `.discovery/` 구조 이해
- ✅ 나만의 문서로 **Bookshelf** 구축 및 인용 기반 질의
- ✅ 과학 도구(MCP) 연동, **Task 그래프** 계획, **Discovery Engine** 실행
- ✅ **Notebook**으로 연구 결과 기록 및 발행

---

## 대상

| 역할 | 관련 섹션 | 주요 관심사 |
|------|-----------|------------|
| 연구자 / 과학자 | 섹션 1, 2 | 문헌 지식화, 연구 계획, 결과 기록 |
| R&D 엔지니어 | 섹션 1, 2 | 도구 연동, 에이전트 기반 자동화 |
| 플랫폼 / IT 담당자 | 섹션 1 | 설치 요건, 배포 및 검증 |

---

## 워크샵 리소스

| 항목 | 설명 |
|------|------|
| **운영체제** | Windows 11 (x64/Arm64), macOS (Apple Silicon), 또는 RHEL x64 |
| **GitHub 계정 + Copilot 구독** | 필수. Discovery는 GitHub Copilot으로 대화·에이전트 기능을 구동합니다 |
| **디스크 여유 공간** | 약 3 GB + Bookshelf용 추가 공간 |
| **VS Code** *(선택)* | Agent Plugin Marketplace 설정 시 사용 |
| **샘플 문서** | PDF, Markdown 등 2개 이상 (논문 또는 사내 문서) |

---

## 워크샵 구성

| # | 섹션 | 설명 | 난이도 |
|---|------|------|--------|
| 1 | [Microsoft Discovery App 설치 및 준비](./01-app-setup/) | 요구 사항 확인, 설치 파일 다운로드·설치, GitHub 로그인, `dx` CLI 검증, Workspace 생성 및 의존성 준비 | ⭐ |
| 2 | [Microsoft Discovery App 사용해보기](./02-app-hands-on/) | UI 둘러보기, Bookshelf 구축 및 질의, 과학 도구 연동, Task 그래프, Discovery Engine, Notebook, `dx` CLI | ⭐⭐ |

---

## 워크샵 상세 안내

### 📘 섹션 1 — Microsoft Discovery App 설치 및 준비

플랫폼별 설치 파일을 내려받아 설치하고, GitHub 계정으로 로그인합니다. `dx --version`, `dx doctor`로 환경을 검증하고, 첫 Workspace를 만들어 의존성(Clio Copilot Plugin, GraphRAG Zero, Doc-cracker OCR, ONNX 임베딩 모델) 설치까지 마칩니다.

### 📗 섹션 2 — Microsoft Discovery App 사용해보기

Discovery 사이드바의 구성 요소를 둘러본 뒤, Bookshelf를 만들어 문서를 인덱싱하고 Copilot에게 **인용이 포함된 답변**을 받아봅니다. 이어 Agent Plugin Marketplace의 과학 도구, DAG 기반 Task, Supervised 모드의 Engine, Notebook 발행까지 연구 흐름 전체를 체험합니다.

---

## 참고 자료

- [microsoft/discovery (App 배포 및 문서)](https://github.com/microsoft/discovery)
- [Microsoft Discovery 공식 문서 (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/microsoft-discovery/)
- [Discovery App Quick Start](https://github.com/microsoft/discovery/blob/main/docs/discovery-app/quickstart.md)
- [Microsoft Discovery Discussions](https://techcommunity.microsoft.com/category/azure/discussions/microsoft-discovery-discussions)
