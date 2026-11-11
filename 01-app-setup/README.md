# 섹션 1: Microsoft Discovery App 설치 및 준비

## 📑 목차

- [Microsoft Discovery 소개](#microsoft-discovery-소개)
- [1.1 사전 요구 사항 확인](#11-사전-요구-사항-확인)
- [1.2 설치 파일 다운로드](#12-설치-파일-다운로드)
- [1.3 설치 및 로그인](#13-설치-및-로그인)
- [1.4 설치 검증 (dx CLI)](#14-설치-검증-dx-cli)
- [1.5 Workspace 생성 및 의존성 준비](#15-workspace-생성-및-의존성-준비)
- [1.6 업그레이드 및 삭제](#16-업그레이드-및-삭제)
- [1.7 문제 해결](#17-문제-해결)
- [1.8 체크리스트](#18-체크리스트)
- [참고 자료](#참고-자료)

---

## Microsoft Discovery 소개

Microsoft Discovery는 과학·엔지니어링 R&D를 위한 AI 기반 플랫폼으로, 두 가지 형태로 제공됩니다.

| 구분 | Microsoft Discovery App | Microsoft Discovery (Azure) |
|------|------------------------|-----------------------------|
| **형태** | 로컬 데스크톱 클라이언트 | Azure 클라우드 서비스 |
| **대상** | 개인 평가·학습 | 팀·엔터프라이즈 규모 |
| **필요 자원** | GitHub Copilot 구독 | Azure 구독, Supercomputer, Workspace, Project 등 |
| **데이터 위치** | 내 PC (`.discovery/` 폴더) | Azure 리소스 |

> 본 워크샵은 **Microsoft Discovery App**을 다룹니다. Azure 기반 서비스 배포는 [Microsoft Learn 퀵스타트](https://learn.microsoft.com/en-us/azure/microsoft-discovery/quickstart-infrastructure)를 참고하세요.

---

## 1.1 사전 요구 사항 확인

| 요구 사항 | 설명 |
|-----------|------|
| **운영체제** | Windows 11 (x64/Arm64), macOS (Apple Silicon), RHEL x64 |
| **GitHub Copilot 구독** | **필수.** Discovery는 Copilot을 사용해 대화·에이전트 기능을 구동합니다 |
| **GitHub 계정** | 로그인에 사용. (에이전트/스타터 킷에 기여할 때만 별도로 필요) |
| **디스크 공간** | 설치 약 3 GB + Bookshelf용 여유 공간 |
| **네트워크** | 설치 시 Microsoft 엔드포인트에서 서명된 구성 요소를 내려받습니다. 설치 후에는 로컬에서 실행되며, 일부 Agent Plugin만 인터넷을 호출합니다 |
| **관리자 권한** | Windows는 관리자 실행, Linux는 `sudo` 필요 |

> ⚠️ 사내 보안 정책으로 외부 다운로드가 제한된 경우 사전에 `aka.ms` 및 Microsoft 엔드포인트 허용 여부를 확인하세요.

---

## 1.2 설치 파일 다운로드

[microsoft/discovery](https://github.com/microsoft/discovery) 저장소의 다운로드 페이지에서 **User Installer**를 플랫폼에 맞게 선택합니다.

또는 [다음 링크](https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-discovery-and-discovery-app)를 통해서도 바이너리를 다운로드 받을 수 있습니다.

| 플랫폼 | 다운로드 링크 | 설치 파일 형식 |
|--------|--------------|---------------|
| Windows x64 | [x64](https://aka.ms/discovery/download/preview/x64/current) | `.exe` |
| Windows Arm64 | [Arm64](https://aka.ms/discovery/download/preview/arm64/current) | `.exe` |
| macOS (Apple Silicon) | [macOS](https://aka.ms/discovery/download/preview/osx/current) | `.dmg` |
| RHEL x64 | [RHEL](https://aka.ms/discovery/download/preview/rhel/current) | `.tar.gz` (RPM 포함) |

> 💡 저장소는 현재 버전과 직전 버전 1개만 제공합니다. 워크샵 중 문제가 생기면 이전 버전(`.../previous`)을 사용할 수 있습니다.

---

## 1.3 설치 및 로그인

### Step 1: 설치 프로그램 실행

**Windows**

1. 다운로드한 `.exe`를 **마우스 오른쪽 클릭 → 관리자 권한으로 실행**합니다.
2. 설치 마법사의 기본값(권장)을 따라 진행합니다.

**macOS**

1. `.dmg`를 열고 **Discovery** 앱을 **Applications** 폴더로 드래그합니다.

**RHEL**

1. 다운로드한 `tar.gz`를 풀고 포함된 RPM으로 설치 스크립트를 실행합니다.

   ```bash
   sudo ./install-discovery-app --rpm <rpm-file>
   ```

### Step 2: 앱 실행

| 플랫폼 | 실행 방법 |
|--------|----------|
| Windows | 시작 메뉴 → **Microsoft Discovery** |
| macOS | App Launcher → **Discovery** |
| RHEL | 메뉴에서 실행하거나 `discovery-app --mode science` / `discovery-app --mode developer` |

### Step 3: GitHub 계정으로 로그인

앱이 요청하면 **GitHub 계정**으로 로그인합니다. Discovery는 이 계정의 GitHub Copilot 구독을 사용합니다.

> ⚠️ 로그인이 되지 않으면 해당 계정의 **Copilot 구독이 활성 상태**인지 먼저 확인하세요. (조직에서 할당받은 경우 조직 정책에서 Copilot 사용이 허용되어야 합니다.)

---

## 1.4 설치 검증 (dx CLI)

설치 프로그램은 `dx` CLI를 사용자 PATH에 자동으로 추가합니다. **새 터미널**을 열어 확인합니다.

```powershell
dx --version
dx doctor --workspace .
```

`dx doctor`는 모든 의존성, 모델 라우트, 프로바이더를 점검하고 준비 상태를 알려줍니다.

> 💡 **새 설치 직후에는 노란색 경고가 몇 개 있는 것이 정상입니다.** 예를 들어 Copilot에 로그인하기 전이거나 Azure OpenAI를 지정하지 않았다면 *LLM route가 구성되지 않았다*는 경고가 표시됩니다. 로컬 임베딩은 이 경고와 무관하게 동작합니다.

### (선택) Azure OpenAI를 모델로 사용하기

Copilot 대신 Azure OpenAI 모델을 쓰려면 `dx workspace config llm set-azure-openai …` 명령으로 설정하고 아래로 확인합니다.

```powershell
dx workspace config llm show --workspace .
dx workspace config llm test --workspace .
```

---

## 1.5 Workspace 생성 및 의존성 준비

**Workspace**는 디스크의 임의 폴더이며, Discovery의 모든 상태는 그 안의 `.discovery/` 폴더에 저장됩니다.

```
📁 my-discovery-workspace/
 └── 📂 .discovery/
      ├── config.json       ← 엔진, 모델, 프로바이더 설정
      ├── bookshelves/      ← 인덱싱된 지식
      ├── tasks/            ← Task 그래프 (DAG)
      ├── notebooks/        ← 연구 결과 및 문서
      └── engines/          ← Discovery Engine 상태
```

### Step 1: Workspace 만들기

1. Discovery 앱에서 **Create a new Workspace**를 클릭합니다.
2. 워크샵용 빈 폴더(예: `C:\work\discovery-workshop`)를 선택합니다.

### Step 2: 의존성 설치 대기

Dependencies 패널에서 아래 구성 요소가 모두 설치될 때까지 기다립니다. 각 항목에 진행률이 표시됩니다.

| 의존성 | 역할 |
|--------|------|
| **Clio Copilot plugin** | Engine을 구동하는 플러그인 |
| **GraphRAG Zero runtime** | 지식 인덱싱(Bookshelf) 런타임 |
| **Doc-cracker OCR runtime** | 스캔 문서·이미지 인식 (OCR) |
| **ONNX embedding model** | 로컬 임베딩 모델 (`all-MiniLM-L6-v2`) — 오프라인·API 키 없이 시맨틱 검색 |

### Step 3: 다시 검증

```powershell
dx doctor --workspace C:\work\discovery-workshop
```

의존성 항목이 모두 정상(녹색)으로 표시되는지 확인합니다.

> 💡 `.discovery/`는 모두 일반 파일입니다. Workspace 폴더에서 `git init`을 하면 Bookshelf, Task, Notebook을 코드처럼 버전 관리할 수 있습니다.

---

## 1.6 업그레이드 및 삭제

### 업그레이드

1. 최신 설치 파일을 내려받습니다.
2. 실행 중인 Discovery를 종료합니다.
3. 새 설치 프로그램을 실행합니다. 구성 요소가 제자리에서 업데이트되며 `.discovery/` 상태는 유지됩니다.
4. 앱을 다시 열고 `dx --version`으로 확인합니다.

### 삭제

| 플랫폼 | 방법 |
|--------|------|
| Windows | 설정 → 앱 → 설치된 앱 → *Microsoft Discovery* → 제거 |
| macOS | Applications에서 Discovery를 휴지통으로 이동 |
| RHEL | `sudo dnf autoremove -y discovery-app` |

(선택) Workspace 상태를 지우려면 각 프로젝트의 `.discovery/` 폴더를 삭제합니다.

---

## 1.7 문제 해결

| 증상 | 해결 방법 |
|------|----------|
| 설치 중 권한 오류 | 관리자 권한으로 설치 프로그램을 다시 실행 |
| 로그인되지 않음 | GitHub Copilot 구독이 활성 상태인지 확인 |
| `dx`를 찾을 수 없음 | 새 터미널을 열기. 그래도 안 되면 로그아웃/로그인 |
| `dx doctor`의 LLM route 경고 | 첫 실행 시 정상. Discovery에서 Copilot에 로그인하거나 Azure OpenAI 설정 |
| 기타 | `dx doctor --workspace .` 결과를 첨부해 [Discussions](https://techcommunity.microsoft.com/category/azure/discussions/microsoft-discovery-discussions)에 문의 |

---

## 1.8 체크리스트

- [ ] GitHub Copilot 구독이 활성 상태임을 확인했다
- [ ] 플랫폼에 맞는 설치 파일을 내려받아 설치했다
- [ ] GitHub 계정으로 Discovery에 로그인했다
- [ ] `dx --version`이 정상 출력된다
- [ ] 새 Workspace를 만들고 `.discovery/` 폴더가 생성되었다
- [ ] 4개 의존성(Clio, GraphRAG Zero, Doc-cracker, ONNX)이 모두 설치되었다
- [ ] `dx doctor --workspace .`에서 치명적 오류가 없다

✅ 모두 완료했다면 [섹션 2: Microsoft Discovery App 사용해보기](../02-app-hands-on/)로 이동하세요.

---

## 참고 자료

- [Install Microsoft Discovery (공식 설치 가이드)](https://github.com/microsoft/discovery/blob/main/docs/discovery-app/install.md)
- [Microsoft Discovery 다운로드](https://github.com/microsoft/discovery)
- [Microsoft Discovery 공식 문서](https://learn.microsoft.com/en-us/azure/microsoft-discovery/)
