# 경찰과 도둑 — 위치 기반 즉시 매칭형 멀티플레이 게임

## 팀 소개

고급모바일프로그래밍 7분반<br>
팀명 : 넷트워크

- 2471407 [전다연](https://github.com/wjsekdus)
- 2411218 [나현빈](https://github.com/andyhbna)
- 2271020 [서지우](https://github.com/JiWoo0408)
- 2271353 [최승호](https://github.com/choeseungho)

## 프로젝트 소개

고급모바일프로그래밍 팀 **넷트워크** 프로젝트. 서로 500m 이내에 있는 사용자 4명을 경찰 2명과 도둑 2명으로 배정해, 집결 없이 각자의 현재 위치에서 시작하는 30분 경기입니다. 발표용 프로토타입은 Android 앱과 Ktor 서버를 대상으로 하며, 저장소의 iOS 실행 코드는 실기기에서 미검증입니다.

> 이 문서는 팀 저장소 `main`의 구현을 기준으로 합니다. 4인 위치 매칭, 역할 배정, 준비 30초, 역할별 위치 공유, QR 체포·호송·감옥 자동 수감·구출, 미션·구역 축소·과속, 승패·무효 판정, 재접속·서버 재시작 복구를 **서버가 판정**하고 앱이 실제 서버 상태로 화면을 그립니다. 경기 중 연결이 끊겨도 마지막 위치의 시각을 보면서 지도를 움직일 수 있고, 재접속하면 서버 상태를 다시 가져옵니다. 서버가 끊김을 감지한 뒤 3분 동안 돌아오지 못하면 해당 경기는 무효입니다. 자동 테스트·실기기 검증 범위는 [TEST_REPORT.md](docs/testing/TEST_REPORT.md)를 참고하세요. Mock 경기는 서버 없이 화면만 볼 때 쓰는 개발 모드 전용 기능입니다.

## 문서 목록

| 문서 | 내용 |
|---|---|
| [ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md) | 전체 구조, Clean Architecture, MVVM, Koin, 서버 패키지, 클라이언트 동기화 |
| [DATABASE.md](docs/architecture/DATABASE.md) | 테이블(V1+V2), ERD, 고유 제약, 트랜잭션, 재시작 복구 |
| [API.md](docs/api/API.md) | REST / WebSocket / 개발 API 계약, 이벤트·공개 범위 |
| [GAME_LOGIC.md](docs/development/GAME_LOGIC.md) | 매칭·역할·상태 머신·체포/구출·승패·동시성 규칙 |
| [GAME_CONFIG.md](docs/development/GAME_CONFIG.md) | 확정 규칙 vs 임시(PROVISIONAL) 설정과 환경 변수 |
| [RUN_GUIDE.md](docs/development/RUN_GUIDE.md) | Windows 에서 서버·앱 실행, 4인/1인(봇) 테스트 절차 |
| [SERVER_SETUP.md](docs/development/SERVER_SETUP.md) | PostgreSQL·H2, 환경 변수, 기기별 서버 주소와 터널 |
| [CODE_GUIDE.md](docs/development/CODE_GUIDE.md) | 코드 학습 가이드(핵심 클래스, 요청 흐름, 기능 변경 방법, 테스트 위치) |
| [TEAM_ANALYSIS_GUIDE.md](docs/development/TEAM_ANALYSIS_GUIDE.md) | 4명 영역 분담, 버그 후보, 실습 과제 |
| [UI_STRUCTURE.md](docs/development/UI_STRUCTURE.md) | 화면별 Composable, ViewModel, 상태, Mock 여부 |
| [VERSIONS.md](docs/development/VERSIONS.md) | 라이브러리 버전과 선정 근거 |
| [IMPLEMENTATION_AUDIT.md](docs/IMPLEMENTATION_AUDIT.md) | 구현 점검 기록 |
| [TODO.md](docs/development/TODO.md) | 4인 분담안, 구현 결과와 후속 작업 |
| [TEST_REPORT.md](docs/testing/TEST_REPORT.md) | 실제 실행한 테스트 결과 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 브랜치·커밋·PR·리뷰 규칙 |
| [AI_GUIDE.md](docs/ai/AI_GUIDE.md) | AI 가 만든 코드의 범위와 검토 방법 |

## 개발 환경

| 항목 | 기준 |
|---|---|
| OS | Windows 10/11 (서버·Android 개발), macOS (iOS 빌드 시 필요) |
| JDK | 21 (Android Studio 내장 JBR 21 또는 Oracle/Temurin 21) |
| IDE | Android Studio 2025.3 이상 (Kotlin Multiplatform 플러그인 권장) |
| Android SDK | compileSdk / targetSdk 37, minSdk 26 (SDK Manager에서 Platform 37 설치) |
| DB | PostgreSQL 16/17 (Docker 선택) 또는 로컬 체험용 H2 |
| iOS | macOS + Xcode 필요 — **팀 `main` iOS 앱 전체 빌드·실기기 미검증** |

## 기술 스택

| 구분 | 핵심 기술 |
|---|---|
| 앱 | ![Kotlin Multiplatform](https://img.shields.io/badge/-Kotlin%20Multiplatform-7F52FF?style=flat&logo=kotlin&logoColor=white) ![Compose Multiplatform](https://img.shields.io/badge/-Compose%20Multiplatform-4263AE?style=flat&logo=jetbrains&logoColor=white) |
| 서버·통신 | ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) ![Ktor](https://img.shields.io/badge/-Ktor-171717?style=flat&logo=ktor&logoColor=white) ![REST API](https://img.shields.io/badge/-REST%20API-475569?style=flat) ![WebSocket](https://img.shields.io/badge/-WebSocket-5D3C88?style=flat) |
| 데이터베이스 | ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) |
| 지도·위치 | ![네이버 지도 Android SDK](https://img.shields.io/badge/-NAVER%20Maps%20SDK-03C75A?style=flat&logo=naver&logoColor=white) ![Fused Location](https://img.shields.io/badge/-Fused%20Location-1B6E4A?style=flat&logo=android&logoColor=white) |
| QR | ![CameraX](https://img.shields.io/badge/-CameraX-176344?style=flat&logo=android&logoColor=white) ![ZXing](https://img.shields.io/badge/-ZXing-475569?style=flat) |

**보조 기술**

- **UI·구조:** Material 3, MVVM과 계층형 구조, Koin, Coroutines·Flow
- **데이터·저장:** kotlinx.serialization, Multiplatform Settings, Android Keystore, Exposed, Flyway, HikariCP
- **빌드·테스트:** Gradle, GitHub Actions, JUnit 4·5, Kotlin Test, Ktor Test, Robolectric

*iOS Keychain은 구현 코드가 있으나 실기기 미검증입니다.*<br>
라이브러리 버전은 [VERSIONS.md](docs/development/VERSIONS.md)를 참고하세요.

## 프로젝트 구조

```text
PoliceAndThief/
├── shared/        서버·앱 공용 API 계약(DTO), 상태 enum, 게임 규칙 상수, 검증, 거리 계산
├── composeApp/    Android·iOS 공용 앱 코드 (KMP 라이브러리)
│   └── src/
│       ├── commonMain/kotlin/com/nettwork/policethief/
│       │   ├── presentation/  화면(Compose), ViewModel, UiState, Navigation, Theme
│       │   ├── domain/        Entity, Repository 인터페이스, UseCase
│       │   ├── data/          Repository 구현, Remote(API/WebSocket), Local, Mapper, Mock
│       │   ├── platform/      GPS·권한·보안저장소·지도·QR·백그라운드 위치 "인터페이스"
│       │   ├── di/            Koin 모듈
│       │   └── config/, core/ 앱 설정, 시계
│       ├── androidMain/   Android 구현 (Fused Location, Keystore, 네이버 지도 SDK, Foreground Service, CameraX + ZXing)
│       ├── iosMain/       iOS 구현 (Core Location, Keychain, QR) — 실기기 미검증
│       └── commonTest/    공통 로직 테스트
├── androidApp/    Android 실행 앱(Activity, Manifest, BuildConfig) + Robolectric UI 테스트
├── iosApp/        Xcode 프로젝트(SwiftUI에서 Compose 화면 호출) — 팀 main 전체 빌드 미검증
├── server/        Ktor 서버 (auth, location, event(WebSocket), game, notification …)
├── docs/          개발 문서
├── .github/workflows/  CI
├── docker-compose.yml  (선택) PostgreSQL
└── gradle/libs.versions.toml  버전 카탈로그
```

## 빠른 실행 (Windows)

### 1) 서버

```powershell
# gradlew.bat이 있는 저장소 루트에서 실행
if (-not (Test-Path server\.env)) { Copy-Item server\.env.example server\.env }  # PNT_DB_PASSWORD 등 수정
# PostgreSQL 준비 (택1) — 자세한 방법: docs/development/SERVER_SETUP.md
#   a) Docker:  $env:PNT_DB_PASSWORD="비밀번호"; docker compose up -d
#   b) 설치형 PostgreSQL 에서 police_thief DB/사용자 생성
#   c) PostgreSQL 없이 체험: server\.env 의 H2 설정 주석을 풀어 사용
.\gradlew.bat :server:run
```

확인: 브라우저에서 `http://localhost:8080/api/health` → `{"status":"UP","database":"UP",...}`

### 2) Android 앱

1. Android Studio에서 `gradlew.bat`이 있는 저장소 루트를 엽니다(Gradle Sync).
2. 서버 주소를 `local.properties` 에 지정합니다(없으면 에뮬레이터 기본값 `http://10.0.2.2:8080`).
   ```properties
   naver.map.clientId=발급받은_Client_ID
   pnt.serverUrl=http://10.0.2.2:8080
   ```
   네이버 클라우드에서 Android 앱 패키지 `com.nettwork.policethief`를 등록한 Client ID를 사용합니다. 실제 기기는 [실행 가이드](docs/development/RUN_GUIDE.md#5-앱이-서버를-찾는-방법)의 주소를 사용합니다.
3. 실행 구성 `androidApp` 을 선택하고 Run. 명령줄: `.\gradlew.bat :androidApp:installDebug`
4. 개발 빌드는 앱의 **설정 → 개발자 테스트 모드** 에서 서버 주소, 테스트 좌표, Mock 게임 역할을 바꿀 수 있습니다.

### 3) iOS 실행 준비 (macOS 필요, 미검증)

1. Mac 에 Xcode 와 JDK 21 설치 → `iosApp/iosApp.xcodeproj` 열기.
2. 개인 설정은 `iosApp/Configuration/Local.xcconfig`에 `TEAM_ID`(실기기 서명 시), `SERVER_BASE_URL`을 설정합니다(`https:/$()/주소` 형식).
3. 시뮬레이터 선택 후 Run (빌드 단계에서 `./gradlew :composeApp:embedAndSignAppleFrameworkForXcode` 가 실행됨).
4. iOS 지도는 도식 지도로 표시합니다. QR 이미지·스캔과 백그라운드 위치 코드가 있으나, 팀 `main`의 전체 앱 빌드와 실기기 동작은 미검증입니다. Kotlin 교차 컴파일은 [테스트 기록](docs/testing/TEST_REPORT.md)에 따로 표시합니다.

## 테스트

```powershell
.\gradlew.bat :server:test                      # 서버 (H2 + 임베디드 PostgreSQL)
.\gradlew.bat :shared:jvmTest                   # 공유 계약·규칙
.\gradlew.bat :composeApp:testAndroidHostTest   # 앱 공통 로직(commonTest)
.\gradlew.bat :androidApp:testDebugUnitTest     # Robolectric UI 흐름 + 클라이언트–서버 통합
.\gradlew.bat :androidApp:assembleDebug         # Android 빌드
```

팀 `main` `f6da1fd`의 [CI 결과](https://github.com/wjsekdus/Team_Network/actions/runs/46537058586)와 이전 실행 결과는 [TEST_REPORT.md](docs/testing/TEST_REPORT.md)를 보세요.

`server/.env`, `local.properties`, `iosApp/Configuration/Local.xcconfig` 는 `.gitignore` 로 제외됩니다. 비밀번호·토큰을 다른 파일에 적지 마세요.
