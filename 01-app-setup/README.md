# 섹션 1: Microsoft Discovery App 설치 및 준비

## 📑 목차

- [Microsoft Discovery 소개](#microsoft-discovery-소개)
- [1.1 사전 요구 사항 확인](#11-사전-요구-사항-확인)
- [1.2 설치 파일 다운로드](#12-설치-파일-다운로드)
- [1.3 설치 및 실행](#13-설치-및-실행)
- [1.4 워크스페이스 셋업](#14-워크스페이스-셋업)
- [1.5 체크리스트](#15-체크리스트)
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

## 1.3 설치 및 실행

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

![01_discovery_app_ui](../image/01_discovery_app_ui.png)

| 플랫폼 | 실행 방법 |
|--------|----------|
| Windows | 시작 메뉴 → **Microsoft Discovery** |
| macOS | App Launcher → **Discovery** |
| RHEL | 메뉴에서 실행하거나 `discovery-app --mode science` / `discovery-app --mode developer` |

앱을 실행하면 위와 같은 Discovery UX 가 나타납니다. Microsoft Discovery App 은 VS Code 의 Fork 버전이므로 VS Code 의 인터페이스가 반영될 수 있습니다.

---

## 1.4 워크스페이스 셋업

### Step 1: Project 생성

Microsoft Discovery App 화면에서 New Project 버튼을 클릭하면 Workspace 경로 하위에 신규 프로젝트를 생성할 수 있습니다.

![02_discovery_app_project](../image/02_discovery_app_project.png)

새로 폴더를 만들거나 기존 폴더를 선택해서 Discovery Project 를 시작합니다.

### Step 2: Project 설정

프로젝트를 생성하면 Discovery 환경 셋업을 진행할 수 있습니다. 

![03_discovery_app_setup](../image/03_discovery_app_setup.png)

Microsoft Discovery 는 코드 기반 환경 설정을 제공합니다. 가장 쉽게 시작하는 방법은 GitHub Copilot 과 같은 코딩 에이전트 기반으로 환경 셋업을 시작하는 것입니다.

### Step 3: GitHub 계정으로 로그인

본 Hands on Lab 에서는 GitHub Copilot 을 이용한 Microsoft Discovery 사용을 진행합니다.

![04_discovery_app_ghcp](../image/04_discovery_app_ghcp.png)

앱이 요청하면 **GitHub 계정**으로 로그인합니다. Discovery는 이 계정의 GitHub Copilot 구독을 사용합니다.

> ⚠️ 로그인이 되지 않으면 해당 계정의 **Copilot 구독이 활성 상태**인지 먼저 확인하세요. (조직에서 할당받은 경우 조직 정책에서 Copilot 사용이 허용되어야 합니다.)

### Step 4: GitHub Copilot 기반 프로젝트 셋업

![05_discovery_app_interactive_setup](../image/05_discovery_app_interactive_setup.png)

GitHub Copilot 기반의 Setup 을 진행하게되면 우측의 채팅 패널에서 기본 환경 설정을 진행합니다.

기본 설정대로 GitHub Copilot 이 작업을 마무리하게 만듭니다.

---

## 1.5 체크리스트

- [ ] GitHub Copilot 구독이 활성 상태임을 확인했다
- [ ] 플랫폼에 맞는 설치 파일을 내려받아 설치했다
- [ ] GitHub 계정으로 Discovery에 로그인했다
- [ ] Discovery App을 실행했다
- [ ] 새 Project를 만들고 Workspace 경로에 폴더가 생성되었다
- [ ] GitHub Copilot 기반 프로젝트 셋업(채팅 패널)을 완료했다

✅ 모두 완료했다면 [섹션 2: Microsoft Discovery App 사용해보기](../02-app-hands-on/)로 이동하세요.

---

## 참고 자료

- [Install Microsoft Discovery (공식 설치 가이드)](https://github.com/microsoft/discovery/blob/main/docs/discovery-app/install.md)
- [Microsoft Discovery 다운로드](https://github.com/microsoft/discovery)
- [Microsoft Discovery 공식 문서](https://learn.microsoft.com/en-us/azure/microsoft-discovery/)
