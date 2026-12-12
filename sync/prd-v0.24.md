# PRD v0.24 영향 분석

> 상태: PR 완료
> 이전 버전: v0.23 → 새 버전: v0.24
> 브랜치: sync/prd-v0.24
> PR: https://github.com/DuriseoApp/Docs/pull/31

이 파일은 `/prd-sync` 팀원들이 읽는 계약이다. 여기 적힌 이름과 할 일을 그대로 따른다.

## 1. 바뀐 ID

| ID | 변경 | 내용 |
| --- | --- | --- |
| D-25 | 수정 | 상태를 "변경: D-191 (PRD v0.24)"로 |
| D-191 | 추가 | iOS 앱: Android와 같은 기능, Google·Kakao·게스트 로그인. Apple 로그인·푸시 제외 → FCM 등록·알림 권한·SCR-SET-02·푸시 누르기·데이터 메시지 없음. [업데이트]는 App Store |
| D-192 | 추가 | iOS 구조: iOS 17, SwiftUI, SPM 로컬 패키지, 생성자 주입, `@Observable` Store(MVI), URLSession, Keychain |
| D-193 | 추가 | iOS 광고: AdMob 세 곳, ATT 없음, App Store 한국만 |
| D-194 | 추가 | iOS 헤더 값: `X-Platform: IOS`, `X-App-Version` = `CFBundleShortVersionString`, `X-App-Build` = `CFBundleVersion`(정수), `X-OS-Version` = iOS 메이저 버전 정수. `IOS` 규칙의 `osVersion`은 iOS 메이저 버전 |
| D-195 | 추가 | iOS 빌드 `Debug`·`NoAdsDebug`·`Release`, 번들 ID `com.duriseo.ios` |
| NFR-PLAT-01 | 수정 | "Android 전용" → "Android 앱" |
| NFR-PLAT-02 | 추가 | iOS 17, Swift + SwiftUI |
| NFR-PRIV-04 | 수정 | iOS는 ATT 없음, IDFA 미전달, App Store 개인정보 정보 |
| FR-SET-01.AC3 | 추가 | iOS는 알림 설정 항목 숨김 |
| FR-SET-02.AC6 | 추가 | iOS 문의 메일 "iOS 버전: …", 앱 정보 카드는 버전만 |
| 6.6 머리 | 수정 | iOS는 FR-NOTI-01~03 적용 안 함, 04·05는 그대로 |
| 3장 범위 | 수정 | 플랫폼 행 추가, 범위 밖 "iOS 앱" → "iOS의 Apple 로그인과 푸시 알림" |
| Q-26 | 추가 | iOS의 Play 인앱 업데이트·[앱 종료]·문의 메일 처리 (기본값 있음) |
| Q-27 | 추가 | iOS 동기화: 앱으로 돌아올 때 다시 불러옴 (기본값 있음) |
| Q-28 | 추가 | Apple 로그인·푸시는 출시 준비 전에 다시 정함 |

## 2. 문서별 할 일

| 문서 | 담당 | 할 일 |
| --- | --- | --- |
| docs/ERD.md (+ erd.html) | 리드 | 헤더 v0.24. `devices.platform` 설명의 "iOS 대비 (PRD D-25)" → "iOS 앱은 v0.24에서 푸시가 없어 행을 만들지 않음 (D-191)". `devices.os_version`, `app_update_rules.os_min/os_max`에 "iOS는 메이저 버전 (D-194)". erd.html 머리의 "PRD v0.22 · 2026-11-25" → "PRD v0.24 · 2026-12-12" (테이블 변화 없음, PNG 다시 만들지 않음) |
| docs/API.md | 리드 | 헤더 v0.24. 1장 헤더 표에 iOS 값(D-194). 3.1 `PUT /me/devices`: iOS 앱은 v0.24에서 부르지 않음(D-191). 3.7 `osVersion`·맞춤 판단에 iOS 메이저 버전. 7장 알림 권한 줄에 iOS 없음 |
| docs/SCREENS.md | 리드 | 헤더 v0.24. 공통 규칙에 "iOS 차이" 줄 (알림 권한 없음, 알림 설정 숨김). SCR-SET-01 구성·문의하기·앱 정보, SCR-SET-02 iOS 없음, SCR-APP-01·02의 iOS 버튼(Q-26), 업데이트 팝업 진입의 OS 버전 |
| 디자인 변경 요청서 | 리드 | 있음: `design/change-requests/prd-v0.24.md` (iOS 강제 업데이트 [업데이트] 한 칸, iOS 앱을 막는 공지 버튼 없음, iOS 전체 메뉴에서 알림 설정 행 없음). 캔버스 반영은 iOS 화면 작업 때 `/design-sync` |

## 3. 이름 확정

| 종류 | 이름 | 정의 | 관련 ID |
| --- | --- | --- | --- |
| 요청 헤더 값 | `X-Platform: IOS` | iOS 앱 | D-194 |
| 요청 헤더 값 | `X-OS-Version` (iOS) | iOS 메이저 버전 정수, 예 `17` | D-194 |
| 요청 헤더 값 | `X-App-Build` (iOS) | `CFBundleVersion`, 0~2147483647 정수 | D-194 |
| 번들 ID | `com.duriseo.ios` | 세 빌드 공통 | D-195 |
| 빌드 | `Debug`, `NoAdsDebug`, `Release` | Android `debug`·`noAdsDebug`·`release` 대응 | D-195 |
| 문구 | "iOS 버전: …" | 문의 메일 둘째 줄 | FR-SET-02.AC6 |

## 4. 위험 항목

- [ ] DB 마이그레이션 필요: 없음 (설명만 바뀜)
- [ ] 데이터 삭제: 없음
- [ ] 권한 변경: 없음
- [ ] 앱 호환성이 깨지는 API 변경: 없음. 서버 코드 변경 없음 (`IOS` 값은 이미 받음)
- [x] 개인정보 처리 변경: iOS 앱이 생겨 App Store 앱 개인정보 정보 작성이 필요(출시 단위). 개인정보처리방침의 기기 정보 문구는 "OS 버전"이라 그대로 맞음
- 참고(서버 확인): iOS Google 로그인은 서버가 검증하는 같은 서버 클라이언트 ID로 ID 토큰을 받아야 한다(iOS SDK의 `serverClientID`). iOS 레포 기반 단위에서 확인

## 5. 열린 질문

- 없음 (Q-26~Q-28은 기본값 있음)

## 6. 검수 기록

| 회차 | 판정 | Critical | 비고 |
| --- | --- | --- | --- |
| 1 | 통과 | 0 | 리드 단독 진행(변경이 문구 수준이고 사용량을 아끼려고 팀원·review 서브에이전트 생략). `check-ids.sh` 통과, 서버 코드와 대조해 `IOS` 값·`MemoResponse`·`NotificationResponse` 확인 |
