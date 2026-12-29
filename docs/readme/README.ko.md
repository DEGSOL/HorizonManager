# Hovq 1.0.1

[Русский](../../README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [日本語](README.ja.md) · **한국어** · [简体中文](README.zh.md) · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq**는 개인 VPS에 [Horizon](https://github.com/Thysrael/Horizon)을 설치하고 관리하는 Android 앱입니다. SSH 또는 설정된 HTTPS로 서버에 연결해 Horizon과 관리 에이전트를 설치하거나 기존 에이전트에 연결합니다. 소스, AI 제공자와 처리 프로필을 설정하고 수동 또는 예약 수집을 실행하며 다이제스트를 읽을 수 있습니다.

Horizon은 VPS에서 콘텐츠를 수집하고 평가·필터링하며 필요하면 보강하고 중복을 제거해 선택한 언어로 뉴스 다이제스트를 생성합니다.

[APK 다운로드](https://github.com/DEGSOL/HorizonManager/releases/latest) · [전체 릴리스](https://github.com/DEGSOL/HorizonManager/releases)

## 기능

- VPS 관리: 비밀번호/키 SSH, SHA-256 지문 확인, 에이전트 설치 및 업데이트.
- RSS, Telegram, Reddit, Hacker News 등의 소스와 처리 프로필.
- AI 제공자, 모델, API 키, OpenRouter/UnoRouter 카탈로그, 계정에서 지원할 경우 ChatGPT 로그인.
- 수동 또는 예약 실행, 피드, 보관함, 검색, 필터, 즐겨찾기 및 오프라인 읽기.
- 작업 로그, 진단, 제공되는 토큰 통계, 작업 취소, 설정 롤백 및 암호화 백업.

## 작동 방식

Hovq는 SSH 지문을 확인한 뒤 기본적으로 VPS의 `127.0.0.1:18777`로 터널링하므로 에이전트 포트를 인터넷에 공개하지 않습니다. 에이전트(FastAPI/SQLite)는 API, 설정, 비밀 정보, 로그, 작업 대기열과 일정을 관리하고 별도 worker에서 Horizon을 실행합니다. Hovq는 완료된 다이제스트를 동기화하고 오프라인 읽기를 위해 페이지를 캐시합니다.

## 요구 사항 및 설치

- Android 8.0 이상.
- Ubuntu Server 24.04 LTS 또는 Debian 12 VPS, x86_64/ARM64, systemd 및 SSH.
- OS 저장소, GitHub, PyPI 접근. 설치 프로그램은 RAM 432 MiB 이상과 여유 공간 1.5 GiB 이상을 확인하지만 성능을 보장하지는 않습니다.
- SSH 터널 사용 시 Docker와 도메인은 필요하지 않습니다.

1. [최신 릴리스](https://github.com/DEGSOL/HorizonManager/releases/latest)에서 APK를 설치합니다.
2. Hovq에 VPS 주소, SSH 포트, 사용자 이름을 입력하고 비밀번호 또는 개인 키를 선택합니다.
3. SSH SHA-256 지문을 VPS 제공업체 패널과 비교합니다. 알 수 없는 지문은 승인하지 마세요.
4. 설치를 확인하고 필요한 경우 sudo 비밀번호를 입력합니다. SFTP로 파일을 전송하고 systemd, Horizon 및 종속성을 설정합니다. SSH는 `127.0.0.1:18777` 포워딩을 허용해야 합니다. 기존 에이전트에도 연결할 수 있습니다.
5. **설정 → AI 처리**에서 제공자와 모델을 선택하고 API 키를 추가하거나 사용 가능한 ChatGPT 로그인을 진행한 뒤 모델을 테스트합니다.
6. **뉴스 및 소스**에서 RSS 또는 Telegram 등을 추가하고 프로필을 선택합니다.
7. 수동 수집을 실행하고 로그에서 진행 단계를 확인한 뒤 완료된 다이제스트를 피드에서 엽니다.
8. 요일 또는 간격을 설정합니다. 일정은 VPS에서 실행되므로 앱을 열어 둘 필요가 없습니다.

## AI, 알림 및 백업

기사 텍스트는 상세 형식 또는 한 문장 형식으로 설정할 수 있습니다. 초기 평가는 최대 2,000자, 보강은 최대 8,000자를 사용합니다. 토큰 통계는 제공자가 반환할 때 표시됩니다.

**설정 → 인터페이스 → 알림**을 켜고 Android 권한을 허용합니다. 연결이 끊기면 Hovq가 재연결하고 WorkManager가 대체 확인을 수행합니다.

1.0.1 APK는 동일 인증서의 0.4.5–1.0.0 위에 설치할 수 있으며 이전 버전은 새로 설치해야 합니다. 1.0.0/1.0.1에는 에이전트 0.1.26이 포함됩니다. 로컬 백업과 VPS 백업은 별도로 암호화되며 VPS 백업은 전체 시스템 이미지가 아닙니다. 18777 포트를 공개하지 마세요.

## 빌드

JDK 17 또는 21, Android SDK 36, Build Tools 36.0.0:

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

서명 변수: `HM_RELEASE_KEYSTORE`, `HM_RELEASE_KEY_ALIAS`, `HM_RELEASE_STORE_PASSWORD`, `HM_RELEASE_KEY_PASSWORD`.

[아키텍처](../../docs/ARCHITECTURE.md) · [테스트](../../docs/TESTING.md) · [Upstream](../../docs/UPSTREAM.md) · [검증](../../docs/VERIFICATION.md)
