# Agent Summit releases

[English](README.md) | 한국어

Agent Summit 설치 파일과 업데이트만 올리는 저장소입니다. 소스 코드는 비공개입니다.

## 설치

**Pre-release** 표시가 있는 릴리스는 베타입니다. 새로 설치할 때는 보통 그 표시가 없는 가장 최근 릴리스를 받으세요. 이미 설치한 앱은 베타든 아니든 가장 새 판을 설정 > 업데이트에서 알립니다. Mac에서 이 페이지로 받은 베타는 Apple 공증 전까지 열리지 않을 수 있습니다.

### Windows

1. [Releases](https://github.com/EvanHexX/agent-summit-releases/releases)에서 가장 최근 `win-v…` 릴리스를 엽니다.
2. `AgentSummit-win-Setup.exe`를 받아 실행합니다.
3. "Windows의 PC 보호" 창이 뜨면 **추가 정보** → **실행**을 누릅니다(코드 서명이 아직 없습니다).

설치한 뒤에는 앱이 이 저장소의 `latest-win.json`을 보고 새 판을 알려 줍니다(설정 > 업데이트 > 공개 릴리스).

### Mac (Apple Silicon)

1. 가장 최근 `mac-v…` 릴리스에서 zip을 받아 풀고, `Agent Summit.app`을 응용 프로그램 폴더로 옮깁니다.
2. 처음 열 때 막히면 **시스템 설정 → 개인정보 보호 및 보안**에서 **그래도 열기**를 누릅니다(ad hoc 서명).

## 버전 파일

- `latest-win.json`, `latest-mac.json`: 각 플랫폼의 최신 공개 판(버전, 요약, 설치 파일 주소와 SHA-256). 한 플랫폼만 낼 때는 그 파일만 바뀝니다.
- `"version": "0.0.0"`은 아직 공개 판이 없다는 뜻입니다.
