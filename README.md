<p align="center">
  <img src="assets/app_logo.png" alt="TermZilla Logo" width="110" />
</p>

<h1 align="center">TermZilla</h1>

<p align="center">
  <strong>Enterprise-grade SSH · SFTP · Serial (COM) · Telnet · Local ConPTY Terminal Client for Windows</strong>
</p>

<p align="center">
  <a href="https://github.com/kmsc8888/TermZilla/releases/latest">
    <img src="https://img.shields.io/github/v/release/kmsc8888/TermZilla?style=for-the-badge&color=38BDF8&label=Download%20Latest" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/.NET%20Framework-4.8%20(Zero%20Install)-34D399?style=for-the-badge" alt=".NET Framework 4.8" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0284C7?style=for-the-badge" alt="Windows 10 / 11" />
  <img src="https://img.shields.io/badge/Auto%20Update-SHA--256%20Delta-A78BFA?style=for-the-badge" alt="SHA-256 Delta Auto-Update" />
</p>

---

## 다운로드 및 설치 (Download & Install)

Windows 10 / 11에 기본 내장된 **`.NET Framework 4.8`** 기반 네이티브 앱으로, **별도 런타임 설치 없이** 바로 실행됩니다.

| 배포 형태 | 파일 | 설명 |
|---|---|---|
| **Windows 설치형 (권장)** | [Releases에서 `TermZilla-Setup-x.x.x.exe` 다운로드](https://github.com/kmsc8888/TermZilla/releases/latest) | 사용자 폴더 자동 설치 · 시작 메뉴/바탕화면 바로가기 · `ssh://` 프로토콜 연동 · UAC 없는 자동 업데이트 지원 |
| **포터블 (무설치)** | [Releases에서 `TermZilla-x.x.x-win-x64-portable.zip` 다운로드](https://github.com/kmsc8888/TermZilla/releases/latest) | 압축 해제 후 `TermZilla.exe` 바로 실행 (~5.4 MB) |

### 기존 사용자 업데이트

시작할 때 새 버전 안내가 나타나면 먼저 작업을 저장하세요. 업데이트를 승인하면 변경된 파일만 내려받아 SHA-256 값을 확인하고, 열린 연결을 종료한 뒤 앱을 다시 시작합니다. 안내를 닫았거나 한 버전을 건너뛴 경우 **도움말 → 업데이트 확인**에서 다시 확인할 수 있습니다.

다운로드가 중단되면 기존 버전에서 다시 시도하세요. 앱이 열리지 않으면 [릴리스 목록](https://github.com/kmsc8888/TermZilla/releases)에서 설치 파일을 받아 같은 폴더에 설치하세요. 세션과 설정은 Windows 사용자별로 `%APPDATA%\TermZilla\workspace.json`에 저장됩니다.

---

## 주요 기능

- **멀티 프로토콜**: SSH-2 (Password · Private Key · 2FA Keyboard-Interactive · Jump Host · Local/Remote/SOCKS5 포트 포워딩), 통합 **SFTP 파일 브라우저 (탐색기 드래그 앤 드롭 업로드)**, Windows ConPTY 로컬 터미널(PowerShell/CMD), 시리얼(COM), Telnet
- **파워 유저 터미널 UX**: 마우스 우클릭 복사/붙여넣기 메뉴 및 스마트 모드 원클릭 전환, 드래그 자동 복사, `Alt + 드래그` 사각형 블록 선택, 좌우 분할 화면(Split Panes), 전체 탭 동시 명령 전송(Broadcast), 커스텀 버튼 바 매크로, 실시간 정규식 키워드 하이라이팅, 자동 세션 로깅, 8종 내장 테마
- **강력한 암호화 보안**: Windows DPAPI + 마스터 패스워드 **AES-256-GCM (PBKDF2-SHA256 600,000회)** 이중 암호화 볼트, Ed25519 / RSA OpenSSH 키 생성기 내장, Known Hosts SHA-256 지문 검증 및 MITM 경고

---

## 단축키

| 단축키 | 동작 |
|---|---|
| `Ctrl + N` | 새 세션 만들기 |
| `Ctrl + Q` | 상단 빠른 연결 포커스 |
| `Ctrl + Shift + T` | 로컬 PowerShell 탭 열기 |
| `Ctrl + Shift + C` / `Ctrl + Shift + V` | 터미널 복사 / 붙여넣기 |
| `Alt + 마우스 왼쪽 드래그` | 사각형(컬럼) 블록 선택 |
| `Ctrl + Shift + F` | 터미널 스크롤백 전체 검색 |
| `Ctrl + 마우스 휠` | 터미널 글꼴 크기 조절 |