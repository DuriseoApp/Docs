# 둘이서 API 초안 (MVP v0.1)

> 기준 문서: 둘이서 PRD v0.24 (`docs/PRD.md`)
> 함께 보는 문서: `ERD.md` (테이블 정의), `ERD.png` (한눈에 보기)
> 작성일: 2026-10-17 (갱신: 2026-12-12, 기준 PRD v0.24)

이 문서는 둘이서 서버 API의 범위, 권한, 처리 흐름을 정한다. 인증·내 정보 API와 공간·커플 API, 일정 API, 운영(공지 팝업·업데이트 규칙) API의 요청·응답 모양은 3.1, 3.2, 3.3, 3.7에 정했고, 그 밖의 요청·응답 상세 스키마는 서버 코드의 OpenAPI(springdoc) 문서를 단일 기준으로 삼는다. PRD의 ID(FR, D, NFR, Q)와 ERD의 `DB-` 결정을 그대로 참조하며, PRD와 충돌하면 PRD가 우선이다.

---

## 1. 공통 규약

**응답은 성공이면 봉투 없이 리소스를 그대로, 실패면 오류 객체를 돌려준다. 성공·실패는 HTTP 상태 코드로 구분한다.** 앱은 오류의 `code`로 분기하고, `message`는 로그용이다. 사용자에게 보이는 문구는 앱이 `code`에 맞춰 디자인 시스템의 말투(해요체)로 쓴다.

- 모든 경로는 `/api/v1` 아래에 있다
- access 토큰이 필요 없는 경로는 다음뿐이고, 나머지는 access 토큰(`Authorization: Bearer …`)이 필요하다. `POST /auth/switch`도 게스트의 access 토큰이 필요하다
  - `/auth/guest`, `/auth/social`, `/auth/refresh`
  - `/webhooks/kakao/unlink` (Kakao 서버만 부르는 웹훅, 3.6)
  - **공개 조회 3개 (v0.22, D-176, D-177, D-181)**: `GET /app-notices`, `GET /app-update-rules`, `GET /app-notice-images/{fileName}` (3.7). 로그인 전 화면에서도 부른다
  - **관리자 API (`/admin/**`, v0.22, NFR-SEC-04)**: access 토큰을 보지 않고 관리자 키 헤더 `X-Admin-Key`로만 막는다 (R-19, 3.7)
- **공통 요청 헤더 (v0.22, D-182, FR-APP-03.AC1).** 앱은 **모든 API 요청**(로그인 전 경로와 공개 조회 포함)에 아래 네 헤더를 붙인다. 서버는 강제 업데이트 차단(R-20)과 `PUT /me/devices` 저장에 쓴다. 헤더가 없거나 형식이 틀려도 요청을 거부하지 않는다(R-20: 통과).

  | 헤더 | 값 | 예 |
  | --- | --- | --- |
  | `X-Platform` | `ANDROID` \| `IOS` | `ANDROID` |
  | `X-App-Version` | Android versionName, iOS `CFBundleShortVersionString` | `1.0.0` |
  | `X-App-Build` | Android versionCode, iOS `CFBundleVersion` (0~2147483647 정수) | `10` |
  | `X-OS-Version` | Android API 레벨, iOS 메이저 버전 (정수) | `34`, `17` |

  iOS 앱의 값은 PRD D-194다(v0.24). iOS의 `X-OS-Version`은 17.4.1이면 `17`처럼 메이저 버전만 보내고, `CFBundleVersion`은 정수만 쓴다. 서버의 판단(R-20)은 플랫폼과 상관없이 같다.
- JSON 필드는 camelCase, 날짜는 `YYYY-MM-DD`, 일시는 ISO 8601 UTC (`2026-10-17T06:30:00Z`). **일시 형식 (v0.12)**: 요청은 `YYYY-MM-DDTHH:MM:SSZ`만 받고 그 밖의 형식은 400 `VALIDATION_FAILED`(해당 필드, `INVALID`)다. 응답은 항상 초 단위 `Z`로 쓴다
- **날짜 범위는 1950-01-01 ~ 2050-12-31이다 (PRD D-74, R-15).** 일정, 직접 기념일을 만들거나 고칠 때(쓰기) 이 밖의 날짜가 있으면 400 `DATE_OUT_OF_RANGE`다. 날짜 범위 조회(`GET /events`, `/anniversaries`)는 다르다. 월 달력이 앞뒤 달 날짜도 그리므로 1950년 1월이나 2050년 12월에서는 `from`·`to`가 범위 밖으로 나간다. 이때 오류 없이 범위 안으로 잘라서 조회한다(R-15). 처음 만난 날은 1950-01-01보다 앞일 때만 이 코드이고, 오늘보다 뒤(2050년 이후 포함)면 `VALIDATION_FAILED`다. 서비스에서 검사하고 DB CHECK는 두지 않는다 (ERD DB-13)
- access 토큰 1시간, refresh 토큰은 회원 30일·게스트 365일, 사용할 때마다 교체 (PRD D-73, NFR-SEC-01, ERD DB-02). 로그인이 만료된 기기에는 푸시를 보내지 않는다 (R-16, 7장). 교체는 같은 세션 행의 토큰 해시와 만료를 갱신하는 것이라 `sid`는 로그인부터 로그아웃까지 바뀌지 않는다. 이전 refresh 토큰을 다시 보내면 401 `SESSION_INVALID`다
- **토큰 형식 (PRD D-81, NFR-SEC-01).**
  - **access 토큰**은 JWT다. HS256으로 서버 비밀 키로 서명하고, 클레임은 `sub`(사용자 ID, uuid 문자열), `sid`(세션 ID = `auth_sessions.id`), `iat`, `exp`(발급 + 1시간)다. **계정 종류(GUEST·MEMBER)는 토큰에 넣지 않는다.** 연동(`POST /auth/link`) 직후 같은 토큰으로 판단이 바뀌어야 하므로 서버가 요청마다 DB에서 읽는다 (R-14, R-17).
  - **refresh 토큰**은 JWT가 아니라 보안 난수 32바이트를 base64url(패딩 없음)로 인코딩한 43자 무작위 문자열이다. 서버는 원문을 저장하지 않고 SHA-256 16진수 64자 해시만 `auth_sessions.refresh_token_hash`에 저장한다 (ERD DB-02). refresh 토큰은 세션 행으로 확인한다.
  - 요청 헤더는 `Authorization: Bearer <access>`다. `POST /auth/refresh`는 access 토큰 없이 본문 `{refreshToken}`만 보낸다
- **인증 실패 규칙과 검사 순서 (NFR-SEC-01).** access 토큰이 필요한 경로는 아래 순서로 검사하고 처음 걸린 것으로 응답한다. **강제 업데이트 차단(R-20, 426 `APP_VERSION_UNSUPPORTED`)은 이 인증 검사보다 먼저 한다**(로그인 전 요청도 막는다). 예외 경로는 R-20이다.
  1. **형식·서명**: `Authorization` 헤더가 없음, `Bearer <토큰>` 형식이 아님, JWT 형식이 아님, 서명이 틀림, 필요한 클레임(`sub`, `sid`, `iat`, `exp`)이 없거나 값이 틀림 → 401 `SESSION_INVALID`
  2. **만료**: 서명은 맞고 `exp`가 지났음 → 401 `TOKEN_EXPIRED` (앱이 `POST /auth/refresh` 후 재시도)
  3. **세션**: `sid`의 세션이 무효이면 `REPLACED`는 401 `SESSION_REPLACED`, 그 밖의 무효(로그아웃, 탈퇴, 만료)는 401 `SESSION_INVALID` (아래 "한 계정은 한 기기에서만" 항목)
- **한 계정은 한 기기에서만 로그인한다 (PRD D-51).** access 토큰에는 발급한 `auth_sessions.id`가 `sid` 클레임으로 들어 있다. 서버는 서명·만료 검사 뒤(위 검사 순서) 요청마다 그 세션이 무효인지 본다. 무효인 이유가 `REPLACED`(다른 기기 로그인으로 끊김)면 401 `SESSION_REPLACED`, 그 밖의 무효(로그아웃, 탈퇴, 만료)면 401 `SESSION_INVALID`를 돌려준다
- 앱은 401 `SESSION_REPLACED`를 받으면 "다른 기기에서 로그인해서 로그아웃됐어요"를 보여주고 로컬 데이터를 지운 뒤 SCR-START-01로 이동한다 (FR-AUTH-02.AC3). `SESSION_INVALID`는 안내 없이 SCR-START-01로 보낸다. 이전 기기의 access 토큰이 이미 만료됐다면 `POST /auth/refresh`가 같은 기준으로 `SESSION_REPLACED`를 돌려주므로 안내는 그때 뜬다
- **세션이 끝날 때 앱의 소셜 SDK 정리 (앱 동작, 서버 API 없음, FR-AUTH-05, FR-AUTH-06).** 로그아웃(204 뒤), 탈퇴(204 뒤), 세션 끊김(401 `SESSION_REPLACED`·`SESSION_INVALID`)이면 앱은 기기의 소셜 SDK 로그인 상태도 지운다: Kakao SDK 로그아웃(기기의 Kakao 토큰 삭제), Google Credential Manager 자격 증명 상태 지우기. 실패는 무시한다. Kakao 앱 연결 끊기는 서버가 한다 (4.6). 로그아웃·탈퇴 요청이 실패했을 때의 앱 동작은 3.1의 `POST /auth/logout`·`DELETE /me`
- 입력 길이 제한은 NFR-LIMIT-01을 따르고 글자 수는 유니코드 코드 포인트로 센다 (PRD D-82). 넘으면 400 `VALIDATION_FAILED`이며 필드 이름은 `details.fields`에 담는다 (1.1)
- 목록은 커서 페이지네이션 (`cursor`, `size`, 응답의 `nextCursor`). 규칙은 1.1의 "커서·`size` 공통 규칙", 응답 모양은 1.1


### 1.1 응답 형식

`{success, data, error}` 같은 성공 봉투는 두지 않는다. 성공 여부는 HTTP 상태가 이미 알려 주고, 401 `SESSION_REPLACED` 같은 처리를 상태 코드에 걸어 두었기 때문이다. 오류를 200으로 돌려주지 않는다.

| 경우 | 상태 | 본문 |
| --- | --- | --- |
| 단건 조회·생성·수정 | 200 (생성은 201) | 리소스 객체 그대로 `{"id": "…", …}` |
| 페이지가 있는 목록 (`cursor`, `size`를 받는 경로) | 200 | `{"items": [ … ], "nextCursor": "…"}`. 마지막 페이지면 `nextCursor`는 `null`. `cursor`·`size` 규칙은 아래 "커서·`size` 공통 규칙". 개수가 필요한 경로만 `totalCount`를 더한다 (`GET /anniversaries/past`, `GET /memos`) |
| 페이지가 없는 목록 (`GET /events`, `GET /anniversaries`, `GET /memos/pinned`, `GET /app-notices`, `GET /app-update-rules`, `GET /admin/app-notices`, `GET /admin/app-update-rules`) | 200 | `{"items": [ … ]}` |
| 돌려줄 내용이 없는 성공 (삭제, 고정·즐겨찾기 켜고 끄기, 읽음 처리, 로그아웃 등) | 204 | 없음 |
| Kakao 연결 해제 알림 웹훅 (`/webhooks/kakao/unlink`) | 200 | 없음. 위 "204" 규칙의 예외다. Kakao가 3초 안에 `200 OK`를 요구하고 처리 결과·서버 오류와 관계없이 200을 기대한다. 인증 실패만 401 (3.6) |
| 모든 오류 (4xx, 5xx) | 5장의 상태 | 오류 객체 (아래) |

- 최상위는 항상 객체다. 배열을 그대로 돌려주지 않는다 (나중에 필드를 더해도 앱이 깨지지 않게).
- 값이 없는 필드는 빼지 않고 `null`로 보낸다.

**커서·`size` 공통 규칙**

| 항목 | 규칙 |
| --- | --- |
| 적용 경로 | `cursor`, `size`를 받는 모든 경로: `GET /anniversaries/upcoming`, `GET /anniversaries/past`, `GET /memos`, `GET /notifications` |
| `size` | 정수 1 ~ 100. 생략하면 20. 정수가 아니거나 범위 밖이면 400 `VALIDATION_FAILED`(`size`, `INVALID`) |
| `cursor` | 서버가 만든 불투명 문자열. 서버는 3.3 "커서 정렬 키" 표에 적힌 정렬 키를 담는다. 앱은 해석하지 않고 앞 응답의 `nextCursor`를 그대로 보낸다. 생략하면 첫 페이지. 서버가 읽지 못하면 400 `VALIDATION_FAILED`(`cursor`, `INVALID`) |
| 마지막 페이지 | `nextCursor`는 `null` |

**오류 객체**

```json
{
  "code": "VALIDATION_FAILED",
  "message": "nickname: max 10",
  "details": { "fields": [ { "field": "nickname", "reason": "TOO_LONG" } ] },
  "traceId": "8f2c1d…"
}
```

| 필드 | 뜻 |
| --- | --- |
| `code` | 5장의 오류 코드. 앱은 이것으로만 분기한다 |
| `message` | 개발자용 설명. 로그에만 쓰고 화면에 보여주지 않는다. 바뀔 수 있다 |
| `details` | 코드마다 추가 정보. 없으면 `null`. 아래 표에 정한 것만 넣는다 |
| `traceId` | 요청 하나를 가리키는 ID. 서버 로그에서 이 값으로 찾는다. 응답 헤더 `X-Trace-Id`에도 같은 값을 넣는다. |

| `code` | `details` |
| --- | --- |
| `VALIDATION_FAILED`, `DATE_OUT_OF_RANGE` | `{"fields": [{"field": "<요청 필드 이름>", "reason": "<이유>"}]}`. `reason`은 `REQUIRED`(필수값 없음), `TOO_LONG`(길이 초과), `INVALID`(형식·값이 틀림: 종료가 시작보다 이름, 미래의 처음 만난 날, 조회 범위 3개월 초과 등), `OUT_OF_RANGE`(1950-01-01 ~ 2050-12-31 밖) |
| `INVITE_REISSUE_TOO_SOON`, `INVITE_RATE_LIMITED` | `{"retryAfterSeconds": 18}` |
| `APP_VERSION_UNSUPPORTED` (426, v0.22) | `{"ruleId": "<규칙 id>", "title": "<제목 또는 null>", "body": "<본문 또는 null>", "image": "<image 값 또는 null>", "imageAlt": "<이미지 설명 또는 null>"}`. 맞은 `FORCE` 규칙(`AppUpdateRule`, 3.7)의 값이고 규칙에 없는 값은 `null`이다. 앱은 이 값으로 강제 업데이트 팝업을 띄우고, 문구가 없으면 앱 기본 문구를 쓴다 (4.9, D-180) |
| 그 밖의 코드 | `null` |

---

## 2. 서버 권한 검사 규칙

**모든 요청은 먼저 "이 리소스가 요청자의 활성 공간에 있는가"를 검사하고, 아니면 404를 돌려준다.** 403이 아니라 404인 이유는 다른 커플의 리소스가 존재한다는 사실 자체를 알려주지 않기 위해서다 (NFR-SEC-02, ERD DB-05). 이 규칙들은 한 곳(`SpaceAccessPolicy` 같은 단일 컴포넌트)에서 구현하고, 각 규칙마다 허용·거부 테스트를 둔다. **리뷰에서 이 규칙 위반은 항상 Critical이다.**

| ID | 규칙 | 실패 응답 | 근거 |
| --- | --- | --- | --- |
| R-01 | 모든 콘텐츠 조회·변경: 리소스의 `space_id` = 요청자의 활성 공간(`space_members.left_at IS NULL`) | 404 `NOT_FOUND` | NFR-SEC-02 |
| R-02 | 일정 수정·삭제: 요청자 = `author_id`, 또는 `is_together = true` | 403 `NOT_AUTHOR` | D-12, D-34 |
| R-03 | 메모의 제목·본문 수정, 메모 삭제: 요청자 = `author_id` | 403 `NOT_AUTHOR` | D-17 |
| R-04 | 메모 고정·해제: 공간 구성원이면 허용 | (R-01만) | D-21 |
| R-05 | 직접 기념일 수정·삭제: 요청자 = `author_id` | 403 `NOT_AUTHOR` | FR-ANNIV-03 |
| R-06 | 즐겨찾기: 요청자 본인의 행만 만들고 지운다. 목록 조회 시 다른 사용자의 즐겨찾기는 응답에 넣지 않는다 | — | D-24 |
| R-07 | 일정 알림: 요청자 본인의 행만 만들고 바꾼다. 일정 응답에는 요청자의 알림만 넣는다 | — | D-16 |
| R-08 | 처음 만난 날(`PATCH /space`)은 커플 공간의 구성원일 때만 허용한다. 사람 색(`PATCH /space/colors`)은 커플 공간의 구성원이면 허용하고, 개인 공간에서는 자기 색만 바꿀 수 있다 (`together`나 자기 밖 `userId`가 있으면 거부) | 409 `NOT_COUPLE` | FR-COUPLE-04, FR-CAL-04 |
| R-09 | 초대코드 생성·입력: `account_type = MEMBER`이고 개인 공간에 있을 것 | 403 `GUEST_NOT_ALLOWED` / 409 `ALREADY_COUPLED` | D-07 |
| R-10 | 일정 대상: 요청 본문은 `isTogether`만 받고 대상 사용자는 받지 않는다. 개인 공간에서 `isTogether = true`면 거부 | 400 `INVALID_TARGET` | D-34 |
| R-11 | 프로필 사진 조회: 본인 또는 같은 활성 공간의 구성원만 | 404 `NOT_FOUND` | NFR-FILE-01 |
| R-12 | 알림 조회·읽음 처리: `notifications.user_id` = 요청자. 알림 목록은 공간이 아니라 받은 사람 기준이므로 R-01 대신 이 규칙만 적용한다 | 404 `NOT_FOUND` | FR-NOTI-05.AC4 |
| R-13 | 일정 수정에서 `isTogether` 값을 바꾸는 요청은 요청자 = `author_id`일 때만. '함께' 일정을 상대가 수정할 때는 `isTogether`를 바꿀 수 없다 (R-02는 통과해도 R-13에서 거부). 값을 바꾸지 않는 요청은 R-02만 적용한다. 바꾸는 요청인지는 요청의 `isTogether`를 저장된 값과 비교해 정한다. 같은 값을 보내면 바꾸지 않는 요청이라 R-02만 적용한다 | 403 `NOT_AUTHOR` | D-52, FR-CAL-03.AC4 |
| R-14 | 게스트 전용 경로(`POST /auth/link`, `POST /auth/switch`): 요청자 = `account_type = GUEST`. 회원이 부르면 거부하고 아무것도 바꾸지 않는다 | 403 `GUEST_ONLY` | D-67, FR-AUTH-03 |
| R-15 | 날짜 범위: `events`의 시작·종료 날짜(일시는 요청자 `users.time_zone` 기준 날짜), `anniversaries.date`, `spaces.start_date`는 1950-01-01 ~ 2050-12-31 안이어야 한다. 이 검사와 `DATE_OUT_OF_RANGE`는 쓰기(생성·수정) 요청에만 쓴다. 범위 조회(`GET /events`, `GET /anniversaries`)의 `from`·`to`가 이 범위 밖이면 오류 없이 범위 안으로 잘라서 조회한다(`from`은 1950-01-01 이상, `to`는 2050-12-31 이하로). `from` > `to`와 3개월 초과 검사는 요청받은 값 그대로 먼저 하고, 잘라낸 뒤 조회 구간이 비면 빈 목록을 돌려준다. 처음 만난 날(`PATCH /space`)이 오늘보다 뒤면 범위와 관계없이 기존대로 `VALIDATION_FAILED`이고(2050년 이후 포함), `DATE_OUT_OF_RANGE`는 1950-01-01보다 앞일 때 나온다 | 400 `DATE_OUT_OF_RANGE` | D-74, FR-CAL-01.AC6, FR-COUPLE-04.AC3 |
| R-16 | 푸시 전송: 받는 사람에게 유효한 세션(`auth_sessions.revoked_at IS NULL AND expires_at > now`)이 있을 때만 보낸다. 알림 목록 행(`notifications`)은 세션과 관계없이 그대로 만든다. 동기화 신호(6장)는 그대로 보낸다 | (푸시 안 보냄, 오류 아님) | D-73, ERD DB-14, NFR-SEC-01 |
| R-17 | 회원 전용 `POST /auth/logout`: 요청자 = `account_type = MEMBER`. 게스트가 부르면 거부하고 아무것도 바꾸지 않는다. (커플 연결의 회원 전용 검사는 R-09) | 403 `GUEST_NOT_ALLOWED` | FR-AUTH-05, D-07 |
| R-18 | 커플 연결 해제(`DELETE /couple`): 요청자의 활성 공간이 `COUPLE`일 것. 기록 가져오기(`POST /couple/import`): 요청자에게 가져오기 대기 중인 개인 공간이 있을 것(그런 공간은 커플 공간에 있는 동안만 있다, D-78). 게스트·회원 구분 없이 이 조건만 본다. 둘이 동시에 해제하면 두 번째 요청은 잠금 뒤 개인 공간을 보고 `NOT_COUPLE`이다 | 409 `NOT_COUPLE` (`DELETE /couple`) / 409 `NO_IMPORT_PENDING` (`POST /couple/import`) | FR-COUPLE-05, FR-COUPLE-03, D-78 |
| R-19 | 관리자 API(`/admin/**`, 3.7): 요청 헤더 `X-Admin-Key`가 서버 환경변수 `DURISEO_ADMIN_API_KEY`(운영은 Parameter Store `/duriseo/secret/ADMIN_API_KEY`)와 같을 때만 허용한다. 비교는 상수 시간이다. 환경변수가 비어 있으면 `/admin/**`는 모두 404 `NOT_FOUND`다(관리자 API가 꺼짐, 키가 맞아도 같다). 키가 없거나 틀리면 아무것도 바꾸지 않고 401 `ADMIN_KEY_INVALID`다. 관리자 API는 access 토큰을 보지 않고 R-01(활성 공간)도 적용하지 않는다. 키는 로그·문서·응답에 쓰지 않는다 | 404 `NOT_FOUND` (꺼짐) / 401 `ADMIN_KEY_INVALID` | NFR-SEC-04, D-176 |
| R-20 | 강제 업데이트 차단: `/api/v1` 아래 모든 요청에서, 요청 헤더(1장)의 `X-Platform`과 `X-App-Build`가 맞는 `FORCE` 업데이트 규칙(3.7 "업데이트 규칙 맞춤 판단")이 있으면 요청을 처리하지 않고 거부한다. **인증 검사(1장 검사 순서)보다 먼저** 하므로 로그인 전 요청과 만료된 토큰의 요청도 막는다. **예외(검사하지 않음)**: `GET /app-notices`, `GET /app-update-rules`, `GET /app-notice-images/{fileName}`, `/admin/**`. 헬스체크는 `/api/v1` 밖이라 해당 없다. **헤더가 없으면 통과한다**: `X-Platform`과 `X-App-Build`가 하나라도 없거나 읽을 수 없으면(형식이 틀림, 정수 범위 0~2147483647 밖 포함) 통과시킨다. `X-OS-Version`이 없거나 틀리면 `osVersion` 조건이 있는 규칙만 건너뛴다(OS 조건이 없는 규칙은 판단한다). 맞는 규칙이 여럿이면 정렬 첫 번째(`created_at` 오래된 순, 같으면 `id`)를 쓴다. 앱을 막는 공지(`closable: false`)는 서버가 막지 않는다(앱 표시만). 서버는 규칙을 요청마다 DB에서 읽지 않고 최대 30초 메모리에 캐시해도 된다(규칙을 바꾼 뒤 최대 30초는 이전 값으로 판단할 수 있다) | 426 `APP_VERSION_UNSUPPORTED` (`details` = `{ruleId, title, body, image, imageAlt}`, 1.1) | D-180, FR-APP-02.AC6, FR-APP-03.AC1 |

R-01~R-18은 활성 공간·작성자 같은 사용자 권한 규칙이고, R-19(관리자 키)와 R-20(앱 버전 차단)은 그 앞이나 옆에서 요청 전체를 막는 규칙이다. 공개 조회 3개(3.7)는 로그인 없이 부르므로 R-01을 적용하지 않는다(공간의 데이터가 아니다).

앱 화면에서 버튼을 숨기는 것은 사용성을 위한 것이고, 보안은 위 규칙으로만 보장한다.

---

## 3. API 목록

"권한" 열의 R-번호는 2장의 규칙이다.

### 3.1 인증·내 정보

"요청 → 성공" 열은 요청 본문과 성공 상태·응답 본문이다. `AuthTokens`, `Me`는 표 아래에 한 번 정의한다. 오류 응답은 1.1과 5장을 따른다.

| 메서드 | 경로 | 요청 → 성공 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- | --- |
| POST | /auth/guest | 본문 없음 → 201 `AuthTokens` (`isNewUser: true`) | 게스트 시작. 새 사용자라 끊을 이전 세션·기기는 없다 (4.1) | 없음 | FR-AUTH-01 |
| POST | /auth/social | `{provider: "GOOGLE" \| "KAKAO", token: string}` → 200 `AuthTokens` (신규 가입이면 `isNewUser: true`) | 소셜 로그인. 같은 트랜잭션에서 그 사용자의 다른 유효 세션을 `REPLACED`로 끊고 `devices`를 모두 지운다 (4.2). 토큰 검증 실패는 401 `SOCIAL_TOKEN_INVALID` | 없음 | FR-AUTH-02, NFR-SEC-01 |
| POST | /auth/link | `{provider, token}` → 204 (새 토큰 없음, 앱은 `GET /me`로 다시 읽음) | 게스트 → 회원 연동. 같은 기기에서 하므로 현재 세션을 그대로 쓰고, 다른 세션을 끊거나 `devices`를 지우지 않으며 응답에 새 토큰도 담지 않는다 (4.3). 닉네임이 정확히 "게스트"면 소셜 프로필 이름으로 바꾼다 (D-68, D-69). 토큰 검증 실패는 401 `SOCIAL_TOKEN_INVALID`, 그 소셜 계정이 이미 다른 회원이면 409 `SOCIAL_ALREADY_USED`(이때 앱은 4.7로 이어간다), 회원이 부르면 403 `GUEST_ONLY` | R-14 (GUEST만) | FR-AUTH-03, NFR-SEC-01 |
| POST | /auth/switch | `{provider, token}` → 200 `AuthTokens` (`isNewUser: false`) | 게스트 → 기존 회원 계정 로그인. 한 트랜잭션으로 게스트 계정·기록을 탈퇴와 같이 삭제하고 그 소셜 계정의 회원으로 로그인한다 (4.7, ERD DB-12). 새 access·refresh 토큰을 돌려준다. 토큰 검증 실패는 401 `SOCIAL_TOKEN_INVALID`, 회원이 부르면 403 `GUEST_ONLY`, 그 소셜 계정으로 가입한 회원이 없으면 404 `SOCIAL_NOT_REGISTERED`(아무것도 바꾸지 않음) | R-14 (GUEST만) | FR-AUTH-03.AC3, D-67, NFR-SEC-01 |
| POST | /auth/refresh | `{refreshToken: string}` (access 토큰 불필요) → 200 `AuthTokens` (`isNewUser: false`, 새 refresh 토큰) | refresh 토큰 교체 발급 (같은 세션 행을 갱신하므로 `sid`는 그대로). 그 세션이 `REPLACED`로 끊겼으면 401 `SESSION_REPLACED`, 이전 refresh 토큰 재사용을 포함한 그 밖의 무효는 401 `SESSION_INVALID` | refresh 토큰 | NFR-SEC-01, FR-AUTH-02.AC3 |
| POST | /auth/logout | 본문 없음 → 204 | 현재 세션 무효화(`LOGOUT`)와 그 사용자의 `devices` 행 삭제. 이후 그 기기에는 푸시가 가지 않는다. 앱의 "다른 계정으로 로그인"(SCR-COUPLE-01, 회원)은 로그아웃 확인 뒤 이 호출을 하고 SCR-START-01로 이동하는 앱 동작이다 (D-80). **앱 동작 (D-86)**: 쓰기와 같이 온라인에서만 부른다. 오프라인이면 부르지 않고 "인터넷 연결이 필요해요"를 보여준다. 응답이 401 `SESSION_REPLACED`·`SESSION_INVALID`면 이미 끊긴 세션이므로 1장 규칙대로 로컬을 지우고 SCR-START-01로 간다. 그 밖의 오류(5xx 포함)는 공통 오류 안내(D-88)를 보여주고 로그인 상태 그대로 둔다(기기 데이터와 토큰을 지우지 않는다). 204를 받으면 소셜 SDK 상태도 지운다 (1장) | R-17 (MEMBER만) | FR-AUTH-05.AC4, D-86, D-50 |
| GET | /me | → 200 `Me` | 내 정보 + 현재 공간 요약 (종류, 공간 ID, 상대, 사람 색, 처음 만난 날, 연결한 날 `linkedAt`, `importPending`, 가져오기 대기 기록 개수 `importCounts`). SCR-COUPLE-02의 연결 확인 호출로도 쓴다 (4.4) | 로그인 | FR-SET-01, FR-COUPLE-02.AC5 |
| PATCH | /me | `{nickname?: string, timeZone?: string}` → 200 `Me`. 없는 필드는 바꾸지 않는다. `null`을 보내면 400 `VALIDATION_FAILED`(`REQUIRED`) | 닉네임·시간대 변경. 닉네임은 앞뒤 공백을 지운 값으로 저장하고 코드 포인트 1~10개다: 지운 뒤 빈 값이면 400 `VALIDATION_FAILED`(`nickname`, `REQUIRED`), 10개 초과면 `TOO_LONG` (D-82). 시간대는 Java `ZoneId`로 해석되는 IANA 이름만이고 아니면 `VALIDATION_FAILED`(`timeZone`, `INVALID`). 새 사용자는 `Asia/Seoul`로 시작하고 앱이 실행 때 이 경로로 갱신한다. 시간대가 바뀌면 그 사용자의 종일 일정 알림 `fire_at`을 다시 계산한다 (3.3 "다시 계산", FR-CAL-05.AC6). 닉네임이 바뀌어 성공하고 커플 공간이면 상대에게 SYNC `SPACE`/`UPDATED`를 보낸다 (6장). **앱 동작 (Q-19 기본값)**: 앱은 실행·포그라운드 복귀 때 기기 시간대가 서버에 저장된 값과 다르면 이 경로를 다시 시도한다 | 로그인 | FR-AUTH-07, NFR-LIMIT-01, NFR-TIME-01 |
| PUT | /me/profile-image | multipart, 필드 `file` 하나 → 204 | 프로필 사진 업로드·교체. 처리는 8장. `file`이 없으면 400 `VALIDATION_FAILED`(`file`, `REQUIRED`), 10MB 초과나 픽셀 수 상한(25MP) 초과는 413 `IMAGE_TOO_LARGE`, JPEG·PNG가 아니거나 디코드 실패는 415 `IMAGE_TYPE_NOT_ALLOWED`. 앱은 413·415를 D-147 문구로 보인다(5장). 성공하면 커플 공간일 때 상대에게 SYNC `SPACE`/`UPDATED`를 보낸다 (6장) | 로그인 | FR-AUTH-07.AC3, NFR-FILE-01, D-147 |
| DELETE | /me/profile-image | 본문 없음 → 204 (멱등: 사진이 없어도 204) | 프로필 사진 삭제. 성공하면 커플 공간일 때 상대에게 SYNC `SPACE`/`UPDATED`를 보낸다 (6장) | 로그인 | FR-AUTH-07.AC5 |
| GET | /users/{id}/profile-image | → 200 `image/jpeg` (직접 스트리밍) | 프로필 사진 조회. R-11을 요청마다 검사한다. 사진이 없는 경우와 권한이 없는 경우는 둘 다 404 `NOT_FOUND`다. 응답 헤더 `Cache-Control: private, max-age=31536000, immutable`. 앱은 `profileImageVersion`을 `?v=<version>` 캐시 키로 쓴다 | R-11 | FR-AUTH-07, NFR-FILE-01 |
| DELETE | /me | 본문 없음 → 204 | 탈퇴. Kakao 회원이면 서버가 Kakao 앱 연결도 끊는다 (4.6, FR-AUTH-06.AC3). **앱 동작 (D-86)**: `POST /auth/logout`과 같다. 오프라인이면 부르지 않고 "인터넷 연결이 필요해요", `SESSION_REPLACED`·`SESSION_INVALID`면 로컬을 지우고 SCR-START-01, 그 밖의 오류는 공통 오류 안내(D-88)를 보여주고 로그인 상태 그대로 둔다. 204를 받으면 로컬 데이터와 소셜 SDK 상태를 지우고 SCR-START-01로 이동한다 | 로그인 | FR-AUTH-06, FR-AUTH-06.AC5, D-86 |
| PUT | /me/devices | `{fcmToken: string(최대 255), platform?: "ANDROID" \| "IOS", osVersion?: string(최대 20), appVersion?: string(최대 50), appBuild?: integer(0 이상)}` (`platform` 기본 `ANDROID`) → 204 | FCM 토큰 등록·갱신. `fcmToken`이 비었으면 400 `VALIDATION_FAILED`(`fcmToken`, `REQUIRED`), 255자를 넘으면 `TOO_LONG`, `platform`이 두 값이 아니면 `INVALID`. **기기 정보 (v0.22, D-182, FR-APP-03.AC2)**: `osVersion`(`devices.os_version`, Android는 API 레벨 문자열 예 `"34"`)이 20자 초과, `appVersion`(`devices.app_version`, versionName)이 50자 초과면 `TOO_LONG`, `appBuild`(`devices.app_build`)가 정수가 아니거나 0~2147483647 밖이면 `INVALID`(필드 이름은 요청 필드 그대로, 400 `VALIDATION_FAILED`). 이 세 필드는 모두 선택이고 **보낸 값만 저장하며 안 보낸 값은 null로 둔다**(이전 값을 유지하지 않고 등록 때마다 덮어쓴다, ERD DB-22). 앱은 공통 요청 헤더(1장)와 같은 값을 보낸다. 같은 토큰이면 멱등 upsert다. **iOS (v0.24, D-191)**: iOS 앱은 푸시가 없어 이 API를 부르지 않는다(기기 행이 없어 기기 정보도 저장되지 않는다). **앱 동작 (v0.12)**: 로그인 직후, 앱 실행 때, `onNewToken` 때 부르고 알림 권한과 관계없이 등록한다(데이터 메시지는 권한이 필요 없다). 실패하면 다음 실행에서 다시 보내고, 로그아웃되었거나 세션이 끊긴 상태에서는 보내지 않는다. 푸시 전송 때 무효 토큰 응답을 받으면 서버가 이 행을 지운다 (7장). 알림 권한 요청(Android 13 이상)은 앱 동작이라 API가 없고, 시점은 D-144다 (7장) | 로그인 | NFR-SYNC-01, FR-NOTI-01, FR-APP-03, D-182 |
| GET | /me/notification-settings | → 200 `NotificationSettings` | 알림 설정 조회. 게스트를 포함한 로그인 사용자 모두 가능 (D-62) | 로그인 (게스트 포함) | FR-NOTI-02 |
| PATCH | /me/notification-settings | `{eventReminder?, partnerCreated?, memoPinned?, anniversary?}` (boolean) → 200 `NotificationSettings` (전체 설정) | 알림 설정 변경. 부분 수정이고 없는 필드는 바꾸지 않는다. `null`을 보내면 400 `VALIDATION_FAILED`(해당 필드, `REQUIRED`, `PATCH /me`와 같음). 연결·해제 알림은 설정이 없다 (7장) | 로그인 (게스트 포함) | FR-NOTI-02, D-145 |

**공통 응답 모양** (JSON 필드는 camelCase, 일시는 ISO 8601 UTC. 값이 없는 필드는 빼지 않고 `null`로 보낸다, 1.1)

`AuthTokens` (토큰을 주는 `/auth/guest`, `/auth/social`, `/auth/switch`, `/auth/refresh`의 응답 본문)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `accessToken` | string | access JWT (1장) |
| `accessTokenExpiresAt` | 일시 | access 만료 시각 (발급 + 1시간) |
| `refreshToken` | string | refresh 토큰 원문 (43자). 앱은 암호화해 저장한다 |
| `refreshTokenExpiresAt` | 일시 | refresh 만료 시각 (회원 30일, 게스트 365일) |
| `isNewUser` | boolean | 이번 요청으로 사용자가 새로 만들어졌는지. `/auth/guest`는 `true`, `/auth/switch`·`/auth/refresh`는 `false`, `/auth/social`은 신규 가입이면 `true` |

`Me` (`GET /me`, `PATCH /me`의 응답 본문)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `id` | uuid | 사용자 ID |
| `accountType` | `GUEST` \| `MEMBER` | `users.account_type` |
| `nickname` | string | |
| `timeZone` | string | IANA 시간대 (`users.time_zone`) |
| `providers` | (`GOOGLE` \| `KAKAO`)[] | 연결된 로그인 수단. 게스트는 `[]` (FR-SET-01) |
| `hasProfileImage` | boolean | 프로필 사진이 있는지. 이미지는 `GET /users/{id}/profile-image` |
| `profileImageVersion` | string \| null | 사진의 객체 키 uuid (`users.profile_image_key`, 교체마다 새로 만듦). 사진이 없으면 `null`. 앱은 `?v=<version>`을 이미지 캐시 키로 쓴다 |
| `createdAt` | 일시 | 가입일 (`users.created_at` 그대로, not null). 게스트가 연동한 회원은 게스트로 시작한 시각이다(계정이 그대로이므로). 앱은 기기 시간대 날짜로 바꿔 SCR-SET-01 회원 화면에 보여준다 (FR-SET-01) |
| `space` | `MeSpace` | 현재 활성 공간 요약 |

`MeSpace`

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `id` | uuid | 활성 공간 ID |
| `type` | `PERSONAL` \| `COUPLE` | |
| `myColor` | string | 내 사람 색 팔레트 키 (`pick-*`) |
| `partner` | `MePartner` \| null | 커플 공간의 상대. 개인 공간이면 `null` |
| `togetherColor` | string \| null | '함께' 색. 개인 공간이면 `null` |
| `startDate` | 날짜 \| null | 처음 만난 날. 개인 공간이거나 정하지 않았으면 `null` |
| `linkedAt` | 일시 \| null | 커플 공간이 연결된 시각 (`spaces.linked_at`). 유예 기간 안에 복구했으면 다시 연결한 시각이다. 개인 공간이면 `null`. 앱은 기기 시간대 날짜로 바꿔 SCR-SET-01 연결 정보의 "연결한 날"에 보여준다 (FR-SET-01.AC1, D-94) |
| `importPending` | boolean | 가져오기 대기 중인 개인 공간이 있는지 (FR-COUPLE-03, 4.4의 10단계). boolean 그대로 둔다(객체로 바꾸지 않음, 앱 호환) |
| `importCounts` | `ImportCounts` \| null | 가져오기 대기 중인 개인 공간(4.4의 5단계에서 남긴 공간)의 기록 개수. `importPending`이 `false`면 `null` (FR-COUPLE-03.AC1·AC2, D-93) |

`ImportCounts`: `events`(integer), `anniversaries`(integer, 직접 기념일 행 수. 자동 기념일은 저장하지 않으므로 세지 않는다), `memos`(integer). 각각 0 이상이고 합은 1 이상이다(대기 공간은 기록이 있는 공간뿐이다, 4.4의 5단계). 서버는 요청 때 대기 공간의 `events`, `anniversaries`, `memos` 행 수를 세고 따로 저장하지 않는다. 앱은 0개인 종류도 보여준다 (PRD Q-13 기본값).

`MePartner`: `id`(uuid), `nickname`(string), `color`(팔레트 키), `hasProfileImage`(boolean), `profileImageVersion`(string \| null, `Me.profileImageVersion`과 같은 정의)

`NotificationSettings` (`GET`·`PATCH /me/notification-settings`의 응답 본문): `eventReminder`, `partnerCreated`, `memoPinned`, `anniversary` (모두 boolean, 켜짐이 `true`). 연결·해제 알림은 끌 수 없어 필드가 없다 (PRD 8장)

### 3.2 공간·커플

"요청 → 성공" 열은 3.1과 같은 형식이다. `InviteCode`, `CoupleJoinResult`, `Space`는 표 아래에 한 번 정의한다. 오류 응답은 1.1과 5장을 따른다.

| 메서드 | 경로 | 요청 → 성공 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- | --- |
| GET | /space | → 200 `Space` | 현재 공간 상세 (구성원, 사람 색, 처음 만난 날, 연결한 날 `linkedAt`). SCR-SET-01·SCR-SET-03·메모 작성자 닉네임용 | 로그인 | FR-SET-01 |
| PATCH | /space | `{startDate: 날짜}` → 200 `Space` | 처음 만난 날 변경. 지우기는 없다(D-84). 검사 순서는 아래 "공간 변경 규칙" | R-08, R-15 | FR-COUPLE-04.AC1·AC3, D-74, D-84 |
| PATCH | /space/colors | `{members?: [{userId: uuid, color: string}], together?: string}` → 200 `Space` | 사람 색·'함께' 색 변경. 모든 필드 선택, 없는 필드는 바꾸지 않는다. 검사 순서는 아래 "공간 변경 규칙" | R-08 | FR-CAL-04 |
| POST | /invite-codes | 본문 없음 → 201 `InviteCode` | 초대코드 생성·재요청. 재요청하면 이전 코드는 즉시 만료. 마지막 발급 후 60초 안이면 429 `INVITE_REISSUE_TOO_SOON` (`details.retryAfterSeconds`, 계산은 4.4의 1단계) | R-09 | FR-COUPLE-01 |
| GET | /invite-codes/current | → 200 `InviteCode`. 유효한 코드가 없으면 404 `NOT_FOUND` | 내 유효한 초대코드와 남은 시간. `reissueAvailableAt` 전에는 재요청 불가. 유효한 코드가 없으면(만든 적 없음, 만료됨, 무효됨, 사용됨 모두) 404이고 앱은 `POST /invite-codes`를 부른다 (4.4의 1단계) | R-09 | FR-COUPLE-01.AC5, D-42 |
| POST | /couple/join | `{code: string}` → 200 `CoupleJoinResult` | 초대코드로 연결. 서버는 `code`의 공백을 제거하고 대문자로 바꿔서 비교한다. 오류 우선순위와 오입력 제한은 4.4의 2단계. 커밋 뒤 두 사람 기기에 SYNC `SPACE`/`LINKED`를 보낸다 (4.4, 6장) | R-09 | FR-COUPLE-01.AC4, FR-COUPLE-02, FR-COUPLE-06 |
| POST | /couple/import | `{import: boolean}` → 204 | 기록 가져오기 결정. 결정하기 전에는 `GET /me`의 `importPending`이 계속 true라서 앱은 연결 완료 시트를 닫을 수 없고, 다음 실행 때 시트를 다시 띄운다 (4.4). 가져오기 대기 중인 개인 공간이 없으면(해제와 겹친 경우 포함) 409 `NO_IMPORT_PENDING` | R-18 | FR-COUPLE-03 |
| DELETE | /couple | 본문 없음 → 204 | 연결 해제. 가져오기를 정하지 못한 구성원은 원래 개인 공간으로 돌아간다 (4.5의 4단계, D-78). 개인 공간이면 409 `NOT_COUPLE` | R-18 | FR-COUPLE-05 |

**공통 응답 모양** (JSON 필드는 camelCase, 일시는 ISO 8601 UTC. 값이 없는 필드는 빼지 않고 `null`로 보낸다, 1.1)

`InviteCode`

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `code` | string | 6자리 대문자 코드 |
| `expiresAt` | 일시 | 만료 시각 (생성 + 10분) |
| `reissueAvailableAt` | 일시 | 이 시각부터 재요청할 수 있음 (이 코드의 생성 + 60초) |

`CoupleJoinResult`

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `spaceId` | uuid | 연결된(또는 복구된) 커플 공간 ID |
| `restored` | boolean | 유예 기간 안의 이전 커플 공간을 복구했는지 (FR-COUPLE-06) |
| `importPending` | boolean | 요청자에게 가져오기 대기 중인 개인 공간이 있는지 (4.4의 6단계와 같은 정의) |

`Space`

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `id` | uuid | 활성 공간 ID |
| `type` | `PERSONAL` \| `COUPLE` | |
| `togetherColor` | string \| null | '함께' 색 팔레트 키. 개인 공간이면 `null` |
| `startDate` | 날짜 \| null | 처음 만난 날. 개인 공간이거나 정하지 않았으면 `null` |
| `linkedAt` | 일시 \| null | `MeSpace.linkedAt`과 같은 정의 (3.1). 커플 공간이 연결된 시각이고 복구하면 다시 연결한 시각, 개인 공간이면 `null` (D-94) |
| `members` | `SpaceMember`[] | 활성 구성원(`left_at IS NULL`). 개인 공간 1개, 커플 공간 2개. 순서는 뜻이 없고 앱은 `userId`로 나를 찾는다 |

`SpaceMember`: `userId`(uuid), `nickname`(string), `color`(팔레트 키), `hasProfileImage`(boolean), `profileImageVersion`(string \| null, `Me.profileImageVersion`과 같은 정의)

- **팔레트 키 12개** (`design/tokens.json`의 `color.pick` 이름 그대로, 이 순서가 팔레트 순서): `pick-orange`, `pick-rose`, `pick-amber`, `pick-mustard`, `pick-green`, `pick-teal`, `pick-blue`, `pick-purple`, `pick-magenta`, `pick-brown`, `pick-gray`, `pick-ink`. 기본값: 나·만든 사람 `pick-orange`, 입력한 사람 `pick-blue`, 함께 `pick-purple` (FR-CAL-04, D-15)
- **앱 동작: 모르는 팔레트 키.** 앱은 위 12개 밖의 키를 받아도 오류로 보지 않는다. 값은 그대로 저장하고, 그릴 때 그 자리를 기본 사람 색 토큰(나 `person-me`, 상대 `person-partner`, 함께 `person-together`)으로 그리며 디버그 로그만 남긴다 (FR-CAL-04). 서버는 12개 밖의 키를 쓰지 않는다
- `Space`는 `MeSpace`를 대신하지 않는다. `GET /me`의 `MeSpace`는 요약이고 `Space`는 상세다.
- `PATCH /space`, `PATCH /space/colors`의 응답은 바뀐 뒤의 `Space` 전체다.

**공간 변경 규칙**

- `PATCH /space` (D-84) 검사 순서: ① R-08, 개인 공간이면 409 `NOT_COUPLE` → ② `startDate`가 없거나 `null`이면 400 `VALIDATION_FAILED`(`startDate`, `REQUIRED`), 날짜 형식이 아니면 `INVALID` → ③ 요청자의 시간대(`users.time_zone`) 기준 오늘보다 뒤면 400 `VALIDATION_FAILED`(`startDate`, `INVALID`) → ④ 1950-01-01보다 앞이면 400 `DATE_OUT_OF_RANGE`(`startDate`, `OUT_OF_RANGE`). 지우기(`null`)는 없다.
- `PATCH /space/colors` 필드는 모두 선택이다. 같은 색은 허용한다(경고는 앱, FR-CAL-04.AC4). 검사 순서:
  1. `members`와 `together`가 둘 다 없거나 `members`가 빈 배열이고 `together`도 없으면 400 `VALIDATION_FAILED`(`members`, `REQUIRED`). `members`나 `together`, `members[i].userId`, `members[i].color`가 `null`이면 400 `VALIDATION_FAILED`(해당 필드, `REQUIRED`)
  2. 개인 공간인데 `together`가 있거나 `members`에 자기 밖 `userId`가 있으면 409 `NOT_COUPLE` (R-08)
  3. 값 검사, 400 `VALIDATION_FAILED`(`INVALID`): 팔레트 키 12개 밖의 `color`·`together`(필드 `members[i].color`, `together`), 활성 공간 구성원이 아닌 `userId`(다른 공간 사용자도 같은 응답이라 존재를 드러내지 않는다, 필드 `members[i].userId`), 같은 `userId`가 두 번(필드 `members[i].userId`, 두 번째 것)
- `details.fields`의 `field`에서 배열 원소는 `members[0].color`처럼 0부터 센 인덱스로 쓴다 (1.1).
- `POST /couple/import`: R-18이 먼저다. 그다음 `import`가 없거나 `null`이면 400 `VALIDATION_FAILED`(`import`, `REQUIRED`).

### 3.3 일정·기념일

#### 일정

"요청 → 성공" 열은 3.1과 같은 형식이다(`?`는 선택 필드). `Event`, `EventReminder`는 표 아래에 한 번 정의한다. 오류 응답은 1.1과 5장을 따른다.

| 메서드 | 경로 | 요청 → 성공 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- | --- |
| GET | /events?from=&to= | → 200 `{items: Event[]}` (페이지 없음, 1.1) | 날짜 범위의 일정 (최대 3개월). 각 일정에 요청자의 알림만 포함. `from`·`to`가 1950-01-01 ~ 2050-12-31 밖이면 오류 없이 범위 안으로 잘라서 조회한다. 쿼리와 오류는 아래 "조회 규칙" | R-01, R-07, R-15 | FR-CAL-01, FR-CAL-01.AC6 |
| POST | /events | `{title, note?, isAllDay, start, end, isTogether?, notifyPartner?}` → 201 `Event` (`reminder`는 항상 `null`) | 일정 생성. `notifyPartner` 기본 true, 커플 공간에서만 의미 있음. 일정 알림(`event_reminders`)은 만들지 않는다: 기본값은 "없음"이고 `PUT /events/{id}/reminder`로 정한다 (D-59). 시작·종료 날짜가 1950-01-01 ~ 2050-12-31 밖이면 400 `DATE_OUT_OF_RANGE`. 규칙은 아래 "쓰기 규칙" | R-01, R-10, R-15 | FR-CAL-02, FR-NOTI-04, FR-CAL-01.AC6 |
| GET | /events/{id} | → 200 `Event` | 일정 상세 | R-01, R-07 | FR-CAL-03 |
| PATCH | /events/{id} | `{title?, note?, isAllDay?, start?, end?, isTogether?}` → 200 `Event` | 일정 수정 (수정 시에는 상대에게 알림 없음). `isTogether`를 바꾸는 요청은 작성자만 (R-13). 일시를 바꾸면 요청자가 누구든('함께' 일정이면 상대도) 그 일정에 알림을 건 모든 사용자의 알림을 아래 "다시 계산"대로 처리한다. 바뀐 날짜가 1950-01-01 ~ 2050-12-31 밖이면 400 `DATE_OUT_OF_RANGE`. 검사 순서는 아래 "검사 순서" | R-01, R-02, R-13, R-10, R-15 | FR-CAL-03, FR-CAL-05.AC4, FR-CAL-01.AC6 |
| DELETE | /events/{id} | 본문 없음 → 204 | 일정 삭제 | R-01, R-02 | FR-CAL-03 |
| PUT | /events/{id}/reminder | `{option}` → 200 `Event` (바뀐 `reminder` 포함) | 내 알림 설정. 같은 사용자·일정에 행 하나인 upsert라 같은 요청을 다시 보내도 같은 결과다. `option` 값은 아래 "일정 알림 `option`", 시각은 "알림 시각 계산". 끝난 일정에도 설정할 수 있다 (D-90) | R-01, R-07 | FR-CAL-05 |
| DELETE | /events/{id}/reminder | 본문 없음 → 204 | 내 알림 끄기. **알림이 없어도 204다**(멱등) | R-01, R-07 | FR-CAL-05 |

`Event` (응답 본문. 1.1대로 값이 없으면 `null`)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `id` | uuid | |
| `title` | string | 앞뒤 공백을 지운 값 (D-89) |
| `note` | string \| null | 일정 메모 |
| `isAllDay` | boolean | |
| `start` | 날짜 \| 일시 | 종일이면 `YYYY-MM-DD`(`start_date`), 아니면 ISO 8601 UTC 일시(`start_at`) |
| `end` | 날짜 \| 일시 | `start`와 같은 규칙(`end_date` / `end_at`) |
| `isTogether` | boolean | |
| `authorId` | uuid | 작성자. 닉네임은 응답에 넣지 않는다. 앱이 `GET /me`의 `MeSpace`(나는 `Me.id`·`Me.nickname`, 상대는 `partner`)나 `GET /space`의 `members`에서 이 ID로 찾는다 (FR-CAL-03.AC3). 활성 공간 일정의 작성자는 늘 그 공간의 구성원이다(구성원이 탈퇴하면 공간이 해제돼 활성 공간이 아니게 된다) |
| `updatedBy` | uuid \| null | 마지막 수정자. 만든 뒤 수정한 적이 없으면 `null` (`events.updated_by`) |
| `reminder` | `EventReminder` \| null | **요청자 자신의** 알림만 (R-07). 없으면 `null` |
| `createdAt`, `updatedAt` | 일시 | |

`EventReminder`: `option`(string, 아래 "일정 알림 `option`" 6개 중 하나), `fireAt`(일시. 이미 지난 시각일 수 있다, D-90). `sent_at`은 내보내지 않는다.

**조회 규칙** (`GET /events`)

| 항목 | 규칙 |
| --- | --- |
| 쿼리 | `from`, `to` 모두 필수, `YYYY-MM-DD`. `to`는 포함한다 |
| 오류 | 없으면 400 `VALIDATION_FAILED`(`from`/`to`, `REQUIRED`), 날짜 형식이 아니면 (`from`/`to`, `INVALID`), `from` > `to`이면 (`to`, `INVALID`), `to` > `from` + 3개월(달력 월로 더함, `from.plusMonths(3)`)이면 (`to`, `INVALID`) |
| 검사와 잘라내기 | 위 검사는 요청받은 값 그대로 먼저 하고, 그 뒤 1950-01-01 ~ 2050-12-31로 잘라낸다. 잘라낸 구간이 비면 `{items: []}` (R-15) |
| 걸치는 일정 | 범위에 하루라도 걸치는 일정. 종일: `start_date <= to AND end_date >= from`. 시간 일정: 요청자 `users.time_zone` 기준 `from` 00:00 ~ `to` 다음 날 00:00을 UTC로 바꿔 `start_at < 끝 AND end_at >= 시작` |
| 정렬 | 시작 날짜(종일은 `start_date`, 시간 일정은 요청자 시간대로 바꾼 `start_at`의 날짜) 오름차순 → 같은 날이면 종일 먼저 → 시간 일정은 `start_at` → `id`. 이 서버 정렬은 바꾸지 않는다. 앱의 날짜 목록 표시 순서(D-119, FR-CAL-01 AC2: 기념일 → 종일 → 시간 일정(카드에 보이는 시각) → 메모)는 이 서버 정렬과 다르고, 앱이 맞춘다 |
| 시간대 (Q-19 기본값) | 날짜 나눔(시간 일정이 걸치는 날, 시작 날짜)은 서버에 저장된 사용자 시간대(`users.time_zone`) 기준이다. 기기 시간대와 어긋날 수 있어 앱은 월 조회를 앞뒤 하루 여유를 두고 요청한다(`to` ≤ `from` + 3개월 상한 안). 새 API는 없다 |

**쓰기 규칙** (`POST`·`PATCH /events`)

| 항목 | 규칙 |
| --- | --- |
| `POST` 필수 | `title`, `isAllDay`, `start`, `end`. 없거나 `null`이면 400 `VALIDATION_FAILED`(해당 필드, `REQUIRED`) |
| `POST` 선택 | `note` 생략·`null` → null. `isTogether` 생략 → false. `notifyPartner` 생략 → true. `isTogether`·`notifyPartner`에 `null`을 보내면 `REQUIRED` (`PATCH /me`의 `null` 규칙과 같다) |
| `PATCH` | 부분 수정: 없는 필드는 바꾸지 않는다. `note: null`이면 일정 메모를 지운다. 그 밖의 필드에 `null`을 보내면 `REQUIRED`. `notifyPartner`는 받지 않는다(무시, 수정은 알리지 않음) |
| 제목 (D-89) | 앞뒤 공백을 지운 값으로 저장. 지운 뒤 빈 값이면 (`title`, `REQUIRED`), 코드 포인트 50개 초과면 (`title`, `TOO_LONG`) — 길이는 지운 뒤 센다 |
| 일정 메모 | 코드 포인트 1000개 초과면 (`note`, `TOO_LONG`) |
| 종일·시간 짝 | `isAllDay = true`면 `start`·`end`가 `YYYY-MM-DD`, `false`면 1장의 UTC 일시. 맞지 않으면 (`start` 또는 `end`, `INVALID`). `PATCH`에서 `isAllDay`를 바꾸면 `start`·`end`를 같은 요청에 함께 보내야 하고 빠지면 (빠진 필드, `REQUIRED`). `isAllDay`가 없는 `PATCH`의 `start`·`end`는 저장된 종류에 맞아야 한다 |
| 순서 | 종료가 시작보다 이르면 (`end`, `INVALID`). 같으면 저장한다 |
| 날짜 범위 (R-15) | `start`·`end` 각각 400 `DATE_OUT_OF_RANGE`(`start`/`end`, `OUT_OF_RANGE`). 둘 다 밖이면 둘 다 담는다. `VALIDATION_FAILED`가 하나라도 있으면 그것만 응답하고 `DATE_OUT_OF_RANGE`는 그 뒤에 본다(한 응답에 두 코드를 섞지 않는다) |
| 모르는 필드 | 무시한다. 대상 사용자 필드(`targetUserId` 등)도 무시라 효과가 없다 (R-10, ERD DB-06) |
| `details.fields` | 틀린 필드를 모두 담는다 |

**검사 순서** (단위 2의 R-08 → 400 순서와 같은 방식)

- `PATCH /events/{id}`: R-01(404 `NOT_FOUND`) → R-02(403 `NOT_AUTHOR`) → R-13(403 `NOT_AUTHOR`) → R-10(400 `INVALID_TARGET`) → 값 검사(400 `VALIDATION_FAILED`) → 날짜 범위(400 `DATE_OUT_OF_RANGE`)
- `DELETE /events/{id}`: R-01 → R-02
- `POST /events`: R-10 → 값 검사 → 날짜 범위
- `PUT`·`DELETE /events/{id}/reminder`: R-01 → 값 검사
- 권한 없는 사용자에게 필드 오류를 보여주지 않는다. `isTogether`가 `null`이면 (`isTogether`, `REQUIRED`), boolean이 아닌 값(문자열 등)이면 (`isTogether`, `INVALID`)이고, 둘 다 R-13·R-10은 건너뛰고 값 검사에서 응답한다.

**일정 알림 `option`**

| 일정 종류 | 값 (ERD `ck_event_reminders_option` 그대로) | 화면 |
| --- | --- | --- |
| 시간 일정 | `AT_TIME`, `MIN_10`, `HOUR_1`, `DAY_1` | 정시, 10분 전, 1시간 전, 1일 전 |
| 종일 일정 | `ALLDAY_9AM`, `ALLDAY_PREV_9AM` | 당일 오전 9시, 1일 전 오전 9시 |

- 일정 종류와 맞지 않거나 모르는 값: 400 `VALIDATION_FAILED`(`option`, `INVALID`). 없거나 `null`: (`option`, `REQUIRED`).
- "없음"은 `DELETE /events/{id}/reminder`뿐이다. `NONE` 같은 값은 없다.
- `PUT`은 멱등 upsert다 (같은 사용자·일정에 행 하나, ERD `uq_event_reminders_event_user`).

**알림 시각 계산** (D-90, FR-CAL-05.AC5)

| `option` | `fire_at` |
| --- | --- |
| `AT_TIME` | `start_at` |
| `MIN_10` | `start_at` − 10분 |
| `HOUR_1` | `start_at` − 1시간 |
| `DAY_1` | `start_at` − 24시간 (서머타임이 있는 날도 24시간) |
| `ALLDAY_9AM` | `start_date` 09:00, **알림 주인**(`event_reminders.user_id`)의 `users.time_zone` 기준 → UTC |
| `ALLDAY_PREV_9AM` | (`start_date` − 1일) 09:00, 같은 시간대 기준 → UTC |

- 저장할 때(`PUT`, 아래 "다시 계산" 모두) 계산한 `fire_at` <= 지금이면 행은 저장하고 `sent_at` = 지금으로 기록해 보내지 않는다. 미래면 `sent_at` = null. 끝난 일정에도 `PUT`은 된다.

**다시 계산** (D-91, FR-CAL-05.AC4·AC6. 모두 같은 트랜잭션)

| 언제 | 처리 |
| --- | --- |
| `PATCH`로 `isAllDay`가 바뀜 | 그 일정의 `event_reminders`를 **모든 사용자 것** 삭제한다. 응답의 `reminder`는 `null` |
| `PATCH`로 `start`가 바뀜 (종류는 그대로) | 그 일정의 모든 행의 `fire_at`을 새 `start`로 다시 계산하고, `sent_at`은 위 규칙(지났으면 지금, 미래면 null)으로 다시 정한다. 이미 보낸 알림도 새 시각이 미래면 다시 보낸다 |
| `end`·제목·메모·대상만 바뀜 | 알림은 그대로 (`fire_at`은 시작 기준) |
| 사용자의 `time_zone`이 바뀜 (`PATCH /me`, 단위 1의 `UserTimeZoneChanged`) | 그 사용자의 행 중 `option`이 `ALLDAY_9AM`·`ALLDAY_PREV_9AM`이고 `sent_at IS NULL`인 것만 새 시간대로 다시 계산한다(지났으면 `sent_at` = 지금). 시간 일정 알림은 그대로. 저장 때 이미 지나 `sent_at`이 찍힌 행은 다시 계산하지 않는다. D-91의 "아직 보내지 않은"은 `sent_at IS NULL`로 읽는다 (리드 보충) |

**일정 저장 순서 (앱 동작, FR-CAL-02.AC6, D-108)**: 작성 화면에서 알림을 골랐으면 앱은 `POST /events` 201 뒤 `PUT /events/{id}/reminder`를 보낸다. `PUT`만 실패하면 일정은 그대로 두고 다시 `POST`하지 않는다(화면을 닫고 공통 오류). 수정은 `PATCH` 성공 뒤 바뀐 알림만 `PUT`(또는 "없음"이면 `DELETE …/reminder`)한다. `isAllDay`를 바꾼 `PATCH`는 서버가 모든 알림을 지우므로(D-91) 새로 고른 알림은 그 뒤 `PUT`으로 다시 건다.

**상대 일정 추가 알림** (7장 "상대 활동 알림" 줄, D-92)

- 제목 "[작성자 닉네임]님이 일정을 추가했어요", 본문 "[날짜] · [일정 제목]" (PRD 8장).
- [날짜]: 종일은 `start_date`, 시간 일정은 받는 사람(상대)의 `users.time_zone`으로 바꾼 `start_at`의 날짜. 서식 "M월 d일 (E)", 요일은 한국어 한 글자(월~일), 연도 없음, 앞자리 0 없음. 예: "10월 17일 (토) · 1박 2일 여행". 여러 날 일정도 시작 날짜만 쓴다.
- 행: `type = PARTNER_CREATED`, `target_type = EVENT`, `target_id` = 일정 ID, `space_id` = 커플 공간. 개인 공간이거나 `notifyPartner = false`면 만들지 않는다.

#### 기념일

"요청 → 성공" 열은 일정과 같은 형식이다(`?`는 선택 필드). `Anniversary`, `AnniversaryOccurrence`는 표 아래에 한 번 정의한다. 오류 응답은 1.1과 5장을 따른다.

| 메서드 | 경로 | 요청 → 성공 | 권한 | FR |
| --- | --- | --- | --- | --- |
| GET | /anniversaries?from=&to= | → 200 `{items: AnniversaryOccurrence[]}` (페이지 없음, 1.1) | R-01, R-15 | FR-ANNIV-01~04, FR-CAL-01, FR-CAL-01.AC6 |
| GET | /anniversaries/upcoming?cursor=&size= | → 200 `{items: AnniversaryOccurrence[], nextCursor}` | R-01 | FR-ANNIV-02, FR-ANNIV-04.AC1·AC2·AC4·AC5, D-75 |
| GET | /anniversaries/past?cursor=&size= | → 200 `{items: [{anniversaryId, name, date, authorId}], nextCursor, totalCount}` | R-01 | FR-ANNIV-04.AC3, D-71 |
| POST | /anniversaries | `{name, date, repeatsYearly?}` → 201 `Anniversary` | R-01, R-15 | FR-ANNIV-03, FR-CAL-01.AC6 |
| PATCH | /anniversaries/{id} | `{name?, date?, repeatsYearly?}` → 200 `Anniversary` | R-01, R-05, R-15 | FR-ANNIV-03 |
| DELETE | /anniversaries/{id} | 본문 없음 → 204 | R-01, R-05 | FR-ANNIV-03 |

- `GET /anniversaries?from=&to=`는 **캘린더용**이다. 날짜 범위의 자동 + 직접 기념일을 합쳐 날짜순으로 돌려주고(`kind: AUTO` 또는 `CUSTOM`), D-N 계산(`daysLeft`)을 포함한다. 범위는 최대 3개월이고 넘으면 400 `VALIDATION_FAILED`, `from`·`to`가 1950-01-01 ~ 2050-12-31 밖이면 오류 없이 범위 안으로 잘라서 조회한다. 개인 공간과 처음 만난 날이 없는 커플 공간에는 `AUTO`가 없고 `CUSTOM`만 나온다 (FR-ANNIV-04.AC2, AC4). 쿼리와 오류는 아래 "조회 규칙". `daysLeft`는 서버에 저장된 사용자 시간대 기준이고, 앱은 어긋남을 줄이려고 월 조회를 앞뒤 하루 여유로 요청한다(3개월 상한 안, Q-19 기본값). 새 API는 없다.
- `GET /anniversaries/upcoming?cursor=&size=`는 **기념일 목록(SCR-ANNIV-01)용**이다. 요청자 시간대 기준 오늘(포함)부터 2050-12-31까지의 자동·직접 기념일 발생일을 날짜순으로 돌려준다. 매년 반복하는 기념일은 해마다 한 항목이다. 항목은 `AnniversaryOccurrence`이고 `daysLeft`는 오늘이면 0이다(앱이 "D-day"로 표시). 정렬은 `date` 오름차순 → 3.3 "같은 날 순서". 커서는 이 정렬 키를 1.1 "커서·`size` 공통 규칙"대로 담는다. 처음 만난 날이 없는 커플과 개인 공간에는 `AUTO` 항목이 없다. 앱이 처음 만난 날 입력 안내를 보여주는 것은 커플이고 처음 만난 날이 없을 때만이고, 개인 공간은 `AUTO`만 없을 뿐 안내도 없다 (FR-ANNIV-04.AC2, AC4).
- `GET /anniversaries/past?cursor=&size=`는 **"지난 기념일"용**이다. `repeats_yearly = false`이고 `date`가 오늘(요청자 시간대)보다 앞인 직접 기념일만, 날짜 최근 순으로 돌려준다. 응답에 `totalCount`(조건에 맞는 지난 1회성 직접 기념일 전체 개수, 페이지와 관계없음)도 넣는다. 앱은 접힌 행 "지난 기념일 N개"에 쓰고 0이면 행을 숨긴다 (D-71). 정렬은 `date` 내림차순 → 같은 `date`면 `anniversaryId` 내림차순이다. 커서 (`date`, `anniversaryId`)는 같은 방향으로 "이 값보다 작은 것"을 비교한다 (3.3 "커서 정렬 키"). 1.1 "커서·`size` 공통 규칙"대로 쓴다. 수정·삭제는 `PATCH`·`DELETE /anniversaries/{id}`(R-05)로 한다.
- 날짜가 1950-01-01 ~ 2050-12-31 밖인 쓰기는 400 `DATE_OUT_OF_RANGE`다 (R-15).

`Anniversary` (직접 기념일. `POST`·`PATCH` 응답)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `id` | uuid | |
| `name` | string | 앞뒤 공백을 지운 값 (D-104) |
| `date` | `YYYY-MM-DD` | 등록한 날짜. 매년 반복이면 이 날짜의 해부터 해마다 발생한다 |
| `repeatsYearly` | boolean | |
| `authorId` | uuid | 작성자. 닉네임은 넣지 않는다(`Event.authorId`와 같은 방식) |
| `createdAt`, `updatedAt` | 일시 | |

- `updatedBy`는 없다 (ERD에 컬럼이 없고 만들지 않는다).

`AnniversaryOccurrence` (발생일 한 건. 캘린더용과 `upcoming`이 같은 모양)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `anniversaryId` | uuid \| null | 직접 기념일의 `id`. 자동은 `null` |
| `kind` | string | `AUTO` 또는 `CUSTOM` |
| `name` | string | 자동은 D-105 이름("100일", "1주년"), 직접은 `Anniversary.name` |
| `date` | `YYYY-MM-DD` | 이 발생의 날짜 (2월 29일 규칙 적용, 아래 "자동 기념일 계산") |
| `daysLeft` | integer | `date` − 요청자 `users.time_zone`의 오늘. 오늘이면 0. 캘린더용에서는 지난 날짜가 음수다. `upcoming`은 늘 0 이상 |
| `repeatsYearly` | boolean | 직접 기념일의 값. 자동은 `false` (`upcoming`도 같다) |
| `authorId` | uuid \| null | 직접 기념일의 작성자. 자동은 `null` |

**조회 규칙** (`GET /anniversaries`. 일정 조회 규칙과 같다)

| 항목 | 규칙 |
| --- | --- |
| 쿼리 | `from`, `to` 모두 필수, `YYYY-MM-DD`. `to`는 포함한다 |
| 오류 | 없으면 400 `VALIDATION_FAILED`(`from`/`to`, `REQUIRED`), 날짜 형식이 아니면 (`from`/`to`, `INVALID`), `from` > `to`이면 (`to`, `INVALID`), `to` > `from` + 3개월(`from.plusMonths(3)`)이면 (`to`, `INVALID`) |
| 검사와 잘라내기 | 위 검사는 요청받은 값 그대로 먼저 하고, 그 뒤 1950-01-01 ~ 2050-12-31로 잘라낸다. 잘라낸 구간이 비면 `{items: []}` (R-15) |
| 항목 | 범위 안의 모든 발생일(자동 + 직접). 기념일 없는 날은 항목이 없다 |
| 정렬 | `date` 오름차순 → 아래 "같은 날 순서" |

**쓰기 규칙** (`POST`·`PATCH /anniversaries`. 일정 쓰기 규칙과 같은 방식)

| 항목 | 규칙 |
| --- | --- |
| `POST` 필수 | `name`, `date`. 없거나 `null`이면 400 `VALIDATION_FAILED`(해당 필드, `REQUIRED`) |
| `POST` 선택 | `repeatsYearly` 생략 → true (ERD 기본값, 새 기념일 화면의 "매년 반복" 켜짐 기본값 D-122과 같다). `null`이면 (`repeatsYearly`, `REQUIRED`) |
| `PATCH` | 부분 수정. 없는 필드는 바꾸지 않는다. 어떤 필드든 `null`이면 `REQUIRED` |
| `PATCH` 매년 반복의 `date` (D-156) | 앱은 사용자가 바꾼 필드만 보낸다. 날짜를 바꾸지 않으면 `date`를 빼고 보내며, 그러면 등록일이 그대로다. 날짜를 바꾸면 고른 날이 새 등록일이다. `GET /anniversaries`와 캘린더 응답의 `date`는 매년 반복이면 그 해의 발생일이라 등록일이 아니므로, 받은 `date`를 그대로 `PATCH`에 보내면 안 된다(등록일이 발생일로 바뀐다). 바꾼 것이 없으면 앱은 요청 없이 닫는다. 새 필드·경로·오류 코드는 없다 |
| `PATCH` 같은 값 (D-123) | 보낸 값이 모두 저장값과 같으면 200 + 현재 값을 돌려주고 `updated_at`을 유지하며 변경 이벤트·SYNC를 보내지 않는다. 새 오류 코드는 없다. 값 검사는 그대로 먼저 한다 |
| 개수 상한 (D-123) | 직접 기념일 개수 상한은 없다 |
| 이름 (D-104) | 앞뒤 공백을 지운 값으로 저장. 지운 뒤 빈 값이면 (`name`, `REQUIRED`), 코드 포인트 30개 초과면 (`name`, `TOO_LONG`). 길이는 지운 뒤 센다 (NFR-LIMIT-01, D-82) |
| 날짜 | `YYYY-MM-DD`가 아니면 (`date`, `INVALID`). 범위 밖이면 400 `DATE_OUT_OF_RANGE`(`date`, `OUT_OF_RANGE`, R-15) |
| `repeatsYearly` 타입 | boolean이 아니면 (`repeatsYearly`, `INVALID`) (일정 `isTogether`와 같다) |
| 코드 순서 | `VALIDATION_FAILED`가 하나라도 있으면 그것만 응답하고 `DATE_OUT_OF_RANGE`는 그 뒤에 본다 |
| 모르는 필드 | 무시한다 (`spaceId`, `authorId` 등도 효과 없음) |
| `details.fields` | 틀린 필드를 모두 담는다 |

**검사 순서** (일정과 같은 원칙: 권한 없는 사용자에게 필드 오류를 보여주지 않는다)

- `POST /anniversaries`: R-01(활성 공간에 만든다) → 값 검사(400 `VALIDATION_FAILED`) → 날짜 범위(400 `DATE_OUT_OF_RANGE`)
- `PATCH /anniversaries/{id}`: R-01(404 `NOT_FOUND`) → R-05(403 `NOT_AUTHOR`) → 값 검사 → 날짜 범위
- `DELETE /anniversaries/{id}`: R-01 → R-05
- 다른 공간·없는 ID·UUID 형식이 아닌 ID는 같은 404다 (ERD DB-05). 자동 기념일은 ID가 없어 이 경로로 가리킬 수 없다 (FR-ANNIV-02 AC3).

**자동 기념일 계산과 같은 날 순서** (ERD DB-01. 자동 기념일은 저장하지 않고 처음 만난 날로 계산한다)

| 항목 | 규칙 | 관련 ID |
| --- | --- | --- |
| 일수 기념일 | 처음 만난 날 + (N − 1)일, N = 100, 200, …, 1000 (10개). 이름 "N일" (예: "100일") | FR-ANNIV-02.AC1·AC2·AC4, D-23, D-105 |
| 주년 | 처음 만난 날 + N년 (N ≥ 1). 이름 "N주년" (예: "1주년"). 처음 만난 날이 2월 29일이고 그 해가 윤년이 아니면 2월 28일 | FR-ANNIV-02.AC1·AC4·AC5, D-105, D-106 |
| 직접, 매년 반복 | 등록한 `date`의 해부터 해마다 한 번. 2월 29일은 윤년이 아닌 해에 2월 28일. 등록한 해보다 앞의 해에는 없다 | FR-ANNIV-03.AC3, FR-ANNIV-04.AC1 |
| 직접, 1회 | `date` 하루 | |
| 범위 | 1950-01-01 ~ 2050-12-31 안의 발생일만. 개인 공간과 처음 만난 날이 없는 커플 공간에는 자동이 없다 | D-74, FR-ANNIV-04.AC2·AC4 |
| 같은 날 순서 | ① 자동 일수 ② 자동 주년 ③ 직접 기념일(`anniversaryId` 오름차순). ① → ②는 D-106, 자동 → 직접은 Q-15 기본값, 직접끼리는 "늘 같은 순서"(Q-15)를 `anniversaryId`로 맞춘다 | FR-ANNIV-04.AC5, D-106, Q-15 |
| 커서 정렬 키 | 아래 "커서 정렬 키" 표 | |

**커서 정렬 키** (1.1 "커서·`size` 공통 규칙"이 가리키는 표. 커서는 불투명이고 앱은 해석하지 않는다)

| 경로 | 정렬 | 커서 키 | 다음 페이지 |
| --- | --- | --- | --- |
| `GET /anniversaries/upcoming` | `date` 오름차순 → 순번 오름차순 → `anniversaryId` 오름차순 | (`date`, 같은 날 순번, `anniversaryId`). 순번은 ① = 0, ② = 1, ③ = 2. 자동은 `anniversaryId`가 `null`이어도 순번으로 갈린다 | 커서 키보다 큰 것 |
| `GET /anniversaries/past` | `date` 내림차순 → `anniversaryId` 내림차순 (최신순을 끝까지 뒤집은 순서) | (`date`, `anniversaryId`) | 커서 키보다 **작은** 것 (`date`, `anniversaryId` 모두 내림차순 방향으로 비교) |
| `GET /memos` (`view` = `newest`, `favorites`) | `created_at` 내림차순 → `id` 내림차순. `favorites`의 `created_at`은 메모의 작성 시각이다(즐겨찾기한 시각이 아님) | (`created_at`, `id`) | 커서 키보다 **작은** 것 |
| `GET /memos` (`view` = `oldest`) | `created_at` 오름차순 → `id` 오름차순 | (`created_at`, `id`) | 커서 키보다 **큰** 것 |
| `GET /notifications` | `created_at` 내림차순 → `id` 내림차순 | (`created_at`, `id`) | 커서 키보다 **작은** 것 |

- `GET /memos`·`GET /notifications`의 `id` 비교는 PostgreSQL `uuid` 비교다 (아래 "uuid 비교"와 같다).

- **리드 보충 (순서 사용)**: 앱은 캘린더용 `GET /anniversaries`, `upcoming`, `past` 응답의 **순서를 그대로** 쓴다. Room에는 응답 배열의 위치(여러 페이지면 페이지를 이어 붙인 순서)를 함께 저장하고, 앱이 이름 등으로 다시 정렬하지 않는다.
- **리드 보충 (uuid 비교)**: 직접 기념일끼리 `anniversaryId`를 비교할 때는 PostgreSQL `uuid` 비교(부호 없는 바이트 순)를 쓴다. 정렬과 커서 비교 모두 같다.

- 지금 규칙에서 ①과 ②가 같은 날이 되는 경우는 없다(일수는 +99 … +999일, 주년은 +365일 이상이라 겹치지 않는다). 이 순서는 규칙이 바뀔 때를 위한 안전장치다. 같은 날 여러 항목은 자동 + 직접, 직접 + 직접에서 실제로 생긴다.
- 자동 → 직접 순서는 PRD Q-15 기본값이다. 사람이 다르게 정하면 이 표를 고친다.

### 3.4 메모

| 메서드 | 경로 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- |
| GET | /memos?view=&cursor=&size= | → 200 `{items: Memo[], nextCursor, totalCount, favoriteCount}`. 고정되지 않은 메모 목록(고정 메모는 `favorites`에도 나오지 않는다, D-130). `view` = `newest`(기본), `oldest`, `favorites`. 정렬·커서는 3.3 "커서 정렬 키": `newest`·`favorites`는 (`created_at`, `id`) 내림차순에서 커서보다 작은 것, `oldest`는 오름차순에서 큰 것. `totalCount` = 요청한 `view`의 전체 개수(고정 제외), `favoriteCount` = 내 즐겨찾기 중 고정되지 않은 것의 개수 | R-01, R-06 | FR-MEMO-01 |
| GET | /memos/pinned | → 200 `{items: Memo[]}`. 고정 메모 전체, `pinned_at` 내림차순 → `id` 내림차순. 앱은 3개만 보여주고 4개 이상이면 "더보기" | R-01 | FR-MEMO-05 |
| GET | /memos/dated?from=&to= | 삭제됨 (PRD v0.21, D-174). 캘린더에 메모를 보이지 않는다. | — | FR-CAL-01.AC2 |
| POST | /memos | `{title?, body?, notifyPartner?}` → 201 `Memo`. 제목·본문 규칙은 아래 "메모 쓰기 규칙" | R-01 | FR-MEMO-02, FR-NOTI-04 |
| GET | /memos/{id} | → 200 `Memo` (요청자의 즐겨찾기 여부 `isFavorite` 포함) | R-01, R-06 | FR-MEMO-03 |
| PATCH | /memos/{id} | `{title?, body?}` → 200 `Memo`. 부분 수정(아래 "메모 쓰기 규칙"). 저장값과 같은 값만 보내면 200 + 현재 값, `updated_at` 유지, 변경 이벤트·SYNC 없음 (D-123) | R-01, R-03 | FR-MEMO-03 |
| DELETE | /memos/{id} | 본문 없음 → 204. 메모 삭제 | R-01, R-03 | FR-MEMO-03 |
| PATCH | /memos/{id}/checklist-items/{itemId} | 삭제됨 (PRD v0.4). 체크리스트가 범위 밖이 됨 | — | FR-MEMO-04 |
| PUT, DELETE | /memos/{id}/pin | 본문 없음 → 204. 고정·해제. 둘 다 멱등이다(D-134). 이미 고정인 메모의 `PUT`은 `pinned_at`·`pinned_by`를 바꾸지 않고 알림도 보내지 않는다. 미고정에서 고정으로 바뀔 때마다 상대에게 `MEMO_PINNED` 알림을 만든다(고정 → 해제 → 고정을 반복하면 매번, 자기가 쓴 메모도 고정하지 않은 쪽에게, 해제는 알림 없음, D-135). SYNC `MEMO`는 6장 | R-01, R-04 | FR-MEMO-05 |
| PUT, DELETE | /memos/{id}/favorite | 본문 없음 → 204. 즐겨찾기·해제. 둘 다 멱등이다(D-134). 본인 값이라 SYNC 신호가 없다 (6장) | R-01, R-06 | FR-MEMO-06 |

`Memo` (`/memos`, `/memos/pinned`의 `items`와 상세·생성·수정 응답이 같은 모양. 1.1대로 값이 없으면 `null`)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `id` | uuid | |
| `title` | string \| null | 앞뒤 공백을 지운 값. 없으면 `null` |
| `body` | string \| null | 본문 전체. 공백·줄바꿈뿐이었으면 `null`. 미리보기는 앱이 자른다 |
| `authorId` | uuid | 작성자. 닉네임은 넣지 않는다(`Event.authorId`와 같은 방식) |
| `isPinned` | boolean | 고정 여부 |
| `pinnedAt` | 일시 \| null | 고정한 시각. 고정이 아니면 `null` |
| `isFavorite` | boolean | **요청자 기준** 즐겨찾기 여부 (R-06) |
| `createdAt`, `updatedAt` | 일시 | |

**메모 쓰기 규칙** (`POST`·`PATCH /memos`, D-132)

| 항목 | 규칙 |
| --- | --- |
| 제목 | 앞뒤 공백을 지운 값으로 저장. 코드 포인트 50개 초과면 (`title`, `TOO_LONG`) — 길이는 지운 뒤 센다 |
| 본문 | 공백·줄바꿈은 보존한다. 공백·줄바꿈뿐이면 빈 값(`null`)으로 본다. 5000개 초과면 (`body`, `TOO_LONG`) |
| 둘 다 비면 | 제목과 본문이 모두 빈 값이면 `title`·`body` 둘 다 (`REQUIRED`)로 400 `VALIDATION_FAILED`. 저장하지 않는다 |
| `PATCH` | 부분 수정. 생략한 필드는 그대로, `title`·`body`의 `null`은 지움. 결과(수정 뒤)가 제목·본문 둘 다 비면 `REQUIRED` |
| 검사 순서 | R-01(404 `NOT_FOUND`) → R-03(403 `NOT_AUTHOR`, `PATCH`만) → 값 검사(400 `VALIDATION_FAILED`) |
| 모르는 필드 | 무시한다. 요청에 `memoDate`가 와도 오류 없이 무시한다(PRD v0.21에서 삭제된 필드, 일정·기념일 쓰기의 "모르는 필드"와 같다) |

**앱 동작 (3.4 목록 저장)**: 앱은 응답 순서를 위치와 함께 `view`별로 Room에 저장하고 다시 정렬하지 않는다. 고정·즐겨찾기·삭제·작성 성공 뒤에는 해당 `view`의 첫 페이지와 `/memos/pinned`를 다시 불러온다. 화면의 개수 표시: 핀 N = `/memos/pinned`의 `items` 길이, "전체 메모 N개" = 현재 `view`의 `totalCount`, "★ 즐겨찾기 N" = `favoriteCount`. 고정·즐겨찾기가 204(본문 없음)로 성공하면, 앱은 상세를 저장해 둔 메모에 한해 `GET /memos/{id}`로 다시 받아 저장값(`pinnedAt`, `isFavorite`)을 갱신한다 (D-160).

### 3.5 알림 목록

알림 목록은 푸시 설정(`/me/notification-settings`)과 별개로, 받은 알림을 받은 사람마다 30일 동안 보관한 기록이다 (D-39, ERD DB-07). 본인 것만 보인다 (R-12).

| 메서드 | 경로 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- |
| GET | /notifications?cursor=&size= | 최근 30일 내 알림, 최신순. 항목 `{id, type, title, body, targetType, targetId, read, createdAt}`. `created_at > now − 30일`로 거른다(D-141, ERD DB-19). 정렬·커서는 (`created_at`, `id`) 내림차순에서 커서보다 작은 것 (3.3 "커서 정렬 키") | R-12 | FR-NOTI-05.AC2 |
| GET | /notifications/unread-count | `{count}`. 캘린더 앱바 알림 버튼의 점 표시용. 목록과 같이 `created_at > now − 30일`인 안 읽은 알림만 센다 (D-141) | R-12 | FR-CAL-01.AC4 |
| PUT | /notifications/{id}/read | 본문 없음 → 204. 읽음 처리. 이미 읽음이어도 204(멱등, `read_at` 유지). 푸시를 눌렀을 때도 앱이 `notificationId`로 부른다 (D-142) | R-12 | FR-NOTI-05.AC3 |

- 03:00 KST 정리 작업은 30일 지난 행의 물리 삭제일 뿐이다. 조회와 안 읽음 개수의 30일 경계는 이 작업과 관계없이 위 조건으로 정해진다 (7장, ERD DB-19).

- `type`: `EVENT_REMINDER`, `PARTNER_CREATED`, `MEMO_PINNED`, `ANNIVERSARY`, `COUPLE_LINKED`, `COUPLE_UNLINKED`
- `targetType`: `EVENT`, `MEMO`, `ANNIVERSARY`, `SETTINGS` (FR-NOTI-03의 이동 대상). `COUPLE_LINKED`, `COUPLE_UNLINKED`(해제·탈퇴로 인한 해제 모두)는 `SETTINGS`이고 `targetId`는 null이다. 앱은 누르면 설정(SCR-SET-01)으로 이동한다. 푸시를 눌러도 같다 (D-85). 그 밖에 이동 대상이 없으면 `targetType`, `targetId`는 둘 다 null
- 다른 사람의 알림 ID나 없는 ID는 404 `NOT_FOUND`로 같게 응답한다 (R-12)
- `title`, `body`는 알림을 만들 때 서버가 PRD 8장 "알림 문구" 표대로 채워 저장한다. 푸시에도 같은 값을 보낸다 (D-46). 이름·제목이 나중에 바뀌어도 이미 만든 알림은 그대로다
- 기념일 알림 행: 자동 기념일은 `target_type` `ANNIVERSARY` + `target_id` null, 직접 기념일은 `ANNIVERSARY` + 기념일 id다. 앱은 둘 다 SCR-ANNIV-01로 보낸다 (D-138).
- 대상 일정·메모가 지워져도 알림은 지우지 않는다. 앱은 알림을 누르면 먼저 `PUT /notifications/{id}/read`를 부르고, 대상 조회(`GET /events/{id}`, `GET /memos/{id}`)가 404면 "삭제된 일정이에요"·"삭제된 메모예요"를 보여주고 목록에 머문다 (FR-NOTI-05.AC5, D-43). 푸시를 눌러 들어온 경우의 이동(홈을 뒤에 두기, 삭제된 대상, 세션 없음)은 앱 동작이다 (D-143)

### 3.6 웹훅

앱이 아니라 외부 서비스가 부르는 경로다.

| 메서드 | 경로 | 요청 → 성공 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- | --- |
| GET, POST | /webhooks/kakao/unlink | Kakao가 보내는 값(아래) → 200, 본문 없음 | Kakao 연결 해제 알림. 사용자가 Kakao 계정 설정에서 둘이서와의 연결을 끊으면 Kakao가 서버를 부른다. 탈퇴처럼 처리한다 (4.8). 전체 주소는 `https://<서버 주소>/api/v1/webhooks/kakao/unlink`다. **access 토큰이 필요 없는 경로**다 (1장) | Kakao 어드민 키 (아래 인증) | FR-AUTH-06.AC4, D-87 |

- **요청 (Kakao 문서 "연결 해제 웹훅" 기준, 2026-10-27 확인)**: 헤더 `Authorization: KakaoAK <대표 어드민 키>`. 값 `app_id`(필수), `user_id`(필수, Kakao 회원번호), `referrer_type`(필수: `ACCOUNT_DELETE`, `FORCED_ACCOUNT_DELETE`, `UNLINK_FROM_ADMIN`, `UNLINK_FROM_APPS`, `INCOMPLETE_SIGN_UP`), `group_user_token`(그룹 앱일 때만, 쓰지 않음). Kakao는 GET(쿼리 문자열)이나 POST(`application/x-www-form-urlencoded`)로 보낼 수 있어 같은 경로에서 둘 다 받는다. `referrer_type` 값으로 동작을 나누지 않는다(모든 값을 같게 처리). 서버가 `DELETE /me`에서 Kakao 연결 끊기 API로 끊은 경우에는 Kakao가 보내지 않는다.
- **인증 (NFR-SEC-01)**: ① `Authorization` 헤더가 정확히 `KakaoAK ` + 서버 설정의 Kakao 어드민 키와 같은지 상수 시간으로 비교한다. ② `app_id`가 서버 설정의 Kakao 앱 ID(4.2에서 `access_token_info`의 `app_id`와 비교하는 값과 같다)와 같은지 본다. 하나라도 틀리면 401 `WEBHOOK_UNAUTHORIZED`이고 아무것도 바꾸지 않는다. 헤더 값과 키는 로그에 쓰지 않는다. 새 비밀값은 없다(기존 Kakao 앱 ID·어드민 키 설정을 쓴다).
- **응답**: 성공은 200, 본문 없음, 3초 안에. 1.1의 "204" 규칙의 예외다. Kakao가 사용자가 없거나 오류가 나도 200으로 답하라고 요구하므로, 4.8의 모든 결과(아무것도 안 함, 서버 오류 포함)가 200이다. **200이 아닌 것은 인증 실패(401 `WEBHOOK_UNAUTHORIZED`)뿐이다.** 이 경로는 1.1의 오류 형식 중 이 401만 쓴다.
- 앱은 이 경로를 부르지 않고 `WEBHOOK_UNAUTHORIZED`를 받을 일도 없다.

### 3.7 운영: 공지 팝업·업데이트 규칙 (FR-APP-01, FR-APP-02, D-176~D-181, D-183)

공지 팝업(`AppNotice`, 이전 이름 "장애 팝업")과 업데이트 규칙(`AppUpdateRule`)은 따로 설정한다. 둘 다 Firebase Remote Config와 이 서버 두 곳에서 설정할 수 있고, 값의 모양이 같다. 어느 팝업을 띄울지는 앱이 판단한다(4.9). 관리 웹 페이지는 없고 운영자가 관리자 API를 curl로 부른다 (D-176).

**공개 조회 (access 토큰 불필요, R-20 검사 예외)**

| 메서드 | 경로 | 요청 → 성공 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- | --- |
| GET | /app-notices | → 200 `{"items": [AppNotice]}` | **지금 유효한 것만**, 모든 플랫폼(앱 플랫폼으로 거르지 않는다. 거르는 것은 앱). 정렬은 `created_at` 오래된 순, 같으면 `id` | 없음 | FR-APP-01, D-176 |
| GET | /app-update-rules | → 200 `{"items": [AppUpdateRule]}` | **모든 규칙**(기간이 없다), 모든 플랫폼. 같은 정렬 | 없음 | FR-APP-02, D-177 |
| GET | /app-notice-images/{fileName} | → 200 이미지 바이트 | 공지 이미지. 응답 헤더 `Cache-Control: public, max-age=86400`. `fileName`은 `{uuid}.{png\|jpg\|webp}`다. 없거나 형식이 틀리면 404 `NOT_FOUND`. 8장 | 없음 | D-181 |

**관리자 API (헤더 `X-Admin-Key`, R-19)**

| 메서드 | 경로 | 요청 → 성공 | 설명 | 권한 | FR |
| --- | --- | --- | --- | --- | --- |
| GET | /admin/app-notices | → 200 `{"items": [AppNotice]}` | 끝난 것·아직 시작 안 한 것 포함 전부. 같은 정렬 | R-19 | D-176 |
| PUT | /admin/app-notices/{id} | `AppNotice`에서 `id`를 뺀 본문 → 200 `AppNotice` | 없으면 만들고 있으면 바꾼다(upsert, 멱등). `id`는 경로로만 받고 본문의 `id`는 무시한다. 경로 `id`가 `AppNotice.id` 규칙에 맞지 않으면 400 `VALIDATION_FAILED`(`id`, `INVALID`) | R-19 | D-176 |
| DELETE | /admin/app-notices/{id} | 본문 없음 → 204 | 없으면 404 `NOT_FOUND` | R-19 | D-176 |
| GET | /admin/app-update-rules | → 200 `{"items": [AppUpdateRule]}` | 전부 | R-19 | D-177 |
| PUT | /admin/app-update-rules/{id} | `AppUpdateRule`에서 `id`를 뺀 본문 → 200 `AppUpdateRule` | upsert. 위와 같은 규칙 | R-19 | D-177 |
| DELETE | /admin/app-update-rules/{id} | 본문 없음 → 204 | 없으면 404 `NOT_FOUND` | R-19 | D-177 |
| POST | /admin/app-notice-images | multipart, 필드 `file` 하나 (PNG·JPEG·WebP, 1MB 이하) → 201 `{"url": "https://<API 도메인>/api/v1/app-notice-images/<fileName>"}` | 공지 이미지 업로드. 돌려받은 `url`을 `AppNotice.image`·`AppUpdateRule.image`에 넣는다. `file`이 없으면 400 `VALIDATION_FAILED`(`file`, `REQUIRED`), 1MB 초과이거나 픽셀 수가 25MP를 넘으면 413 `IMAGE_TOO_LARGE`(D-189), PNG·JPEG·WebP가 아니거나 디코드 실패는 415 `IMAGE_TYPE_NOT_ALLOWED`. 서버 설정 `PUBLIC_BASE_URL`이 비어 있으면 응답 `url`을 만들 수 없으므로 500 `INTERNAL_ERROR`(설정 오류, 파일은 저장하지 않음). 저장은 8장 | R-19 | D-181 |
| DELETE | /admin/app-notice-images/{fileName} | 본문 없음 → 204 | 없으면 404 `NOT_FOUND`. 이 이미지를 쓰는 팝업이 있어도 막지 않는다(그 팝업은 이미지 없이 보이고, 제목이 없는 팝업이면 `imageAlt`가 제목 자리에 보인다, D-181, D-183). 자동으로 지우는 작업은 없다 (8장) | R-19 | D-181 |

- 관리자 API는 키가 없거나 틀리면 401 `ADMIN_KEY_INVALID`, 환경변수가 비어 있으면 모두 404 `NOT_FOUND`다 (R-19). 키 검사가 경로 존재·본문 검사보다 먼저다(키가 틀린 요청에는 `NOT_FOUND`나 `VALIDATION_FAILED`로 경로·필드 정보를 알려 주지 않는다).
- 관리자 API는 R-20(강제 업데이트 차단) 대상이 아니다. 규칙을 잘못 넣어 모든 사용자를 막았을 때도 운영자가 규칙을 지울 수 있어야 하기 때문이다.
- `DELETE /admin/app-notices/{id}`, `DELETE /admin/app-update-rules/{id}`, `DELETE /admin/app-notice-images/{fileName}`은 `id`·`fileName` 형식이 틀린 값이어도 404 `NOT_FOUND`다(`PUT`은 위대로 400).
- **정수 범위**: `appBuild`(3.1), `build.value`·`build.min`·`build.max`·`build.values[]`, `osVersion.min`·`osVersion.max`는 0~2147483647이어야 한다. 넘으면 400 `VALIDATION_FAILED`(해당 필드, `INVALID`). 요청 헤더 `X-App-Build`·`X-OS-Version`이 이 범위를 넘으면 "읽을 수 없음"으로 보고 R-20대로 처리한다(빌드는 통과, OS는 `osVersion` 조건이 있는 규칙만 건너뜀).
- 관리자 API의 쓰기(`PUT`·`DELETE`)는 동기화 신호(6장)와 알림(7장)을 보내지 않는다. 앱은 실행·복귀 때 새로 읽는다 (4.9).

**응답·값 모양** (JSON 필드는 camelCase, 일시는 ISO 8601 UTC. 값이 없는 필드는 빼지 않고 `null`로 보낸다, 1.1. 필드는 ERD `app_notices`·`app_update_rules` 컬럼과 대응한다: `link_text` ↔ `linkText`, `starts_at` ↔ `startsAt`, `build_op`·`build_value`·`build_min`·`build_max`·`build_values` ↔ `build`, `os_min`·`os_max` ↔ `osVersion`)

`AppNotice`

| 필드 | 타입 | 규칙 |
| --- | --- | --- |
| `id` | string | 1~50자, `[a-z0-9_-]`만. 두 곳(Remote Config, 서버)에서 같은 공지는 같은 값 (`app_notices.id`, 운영자가 정하는 문자열 PK) |
| `closable` | boolean | 필수. `false` = 앱을 막는 공지(닫을 수 없음, [앱 종료]), `true` = 알리는 공지 (`app_notices.closable`. 이전 `type` 필드는 없다) |
| `title` | string \| null | 1~40자. `null`이면 이미지만 넣은 팝업(아래 "제목·본문·이미지 조합 검사") |
| `body` | string \| null | 1~500자. 줄바꿈 `\n` 허용. `title`이 `null`이면 `null`이어야 한다 |
| `image` | string \| null | `preset:maintenance`·`preset:error`·`preset:update`·`preset:notice` 또는 `https://` 주소(500자 이하) |
| `imageAlt` | string \| null | 1~100자. 이미지 설명. 제목이 없는 팝업은 필수이고, 앱이 이미지를 받지 못하면 제목 자리에 보여준다 (D-183) |
| `linkText` | string \| null | 1~20자. `linkUrl`과 둘 다 있어야 버튼이 보인다 |
| `linkUrl` | string \| null | `https://` 주소, 500자 이하 |
| `platform` | `"ANDROID"` \| `"IOS"` \| null | null이면 모든 플랫폼 |
| `startsAt` | 일시 \| null | null이면 지금 바로 |
| `endsAt` | 일시 \| null | null이면 끝 없음. `startsAt`보다 뒤여야 한다 |

`AppUpdateRule`

| 필드 | 타입 | 규칙 |
| --- | --- | --- |
| `id` | string | `AppNotice.id`와 같은 규칙 |
| `mode` | `"FORCE"` \| `"RECOMMEND"` | 필수 |
| `platform` | `"ANDROID"` \| `"IOS"` | 필수 |
| `build` | object | 필수. `op`: `EQ`·`LTE`·`GTE`(→ `value` 필수), `RANGE`(→ `min`·`max` 필수, `min` ≤ `max`, 양 끝 포함), `IN`(→ `values` 필수, 1~50개). 쓰지 않는 필드는 `null`. 값은 0 이상 정수(versionCode). 모양: `{"op": "RANGE", "value": null, "min": 5, "max": 9, "values": null}` |
| `osVersion` | object \| null | `{"min": integer \| null, "max": integer \| null}`, 둘 중 하나 이상 정수, 양 끝 포함. 규칙의 `platform`이 `ANDROID`면 API 레벨, `IOS`면 iOS 메이저 버전(D-194). `null`이면 OS 조건 없음 |
| `title` | string \| null | 1~40자. `null`이면 이미지만 넣은 팝업 |
| `body` | string \| null | 1~500자. `title`이 `null`이면 `null`이어야 한다 |
| `image` | string \| null | `AppNotice.image`와 같은 규칙. `null`이면 앱은 `preset:update`를 쓴다 (FR-APP-02.AC7). 단 `title`이 `null`이면 `https://` 이미지가 필요하다 |
| `imageAlt` | string \| null | `AppNotice.imageAlt`와 같은 규칙 (D-183) |

**제목·본문·이미지 조합 검사 (`AppNotice`, `AppUpdateRule` 공통, D-183)**

| 경우 | 응답 |
| --- | --- |
| `title`이 `null`이고 `image`가 `https://`가 아님(`null`, `preset:`) | 400 `VALIDATION_FAILED` (`image`, `REQUIRED`). `preset:`만으로 제목 없는 팝업은 안 된다 |
| `title`이 `null`이고 `imageAlt`가 없음 | 400 `VALIDATION_FAILED` (`imageAlt`, `REQUIRED`) |
| `title`이 `null`인데 `body`가 있음 | 400 `VALIDATION_FAILED` (`title`, `REQUIRED`). 본문만 있고 제목 없음은 안 된다 |
| `title`·`body`·`imageAlt`·`linkText`가 빈 문자열(`""`) | 400 `VALIDATION_FAILED` (해당 필드, `INVALID`). 빈 문자열은 `null`로 보지 않는다 |

제목이 있고 본문이 `null`인 것은 허용한다.

**관리자 API 본문 검사**: 틀린 필드를 모두 `details.fields`에 담아 400 `VALIDATION_FAILED`로 돌려준다 (1.1). 필드 이름은 요청 필드 그대로이고 중첩 필드는 `build.op`, `build.value`, `build.values`, `osVersion.min`처럼 점으로 잇는다(배열 원소는 `build.values[0]`처럼 0부터 센 인덱스). 제목·본문·이미지 조합은 위 표를 따른다. `reason`은 필수값 없음·조건에 필요한 값 없음 `REQUIRED`(`closable`이 없거나 `null`도 `REQUIRED`, boolean이 아니면 `INVALID`), 길이·개수 초과 `TOO_LONG`(`imageAlt` 100자 포함), 그 밖(`mode`·`platform`·`build.op`가 모르는 값, `id` 문자 규칙, `image` 형식, `linkUrl`이 `https://`가 아님, `endsAt`이 `startsAt`보다 이르거나 같음, `build.min` > `build.max`, `osVersion`의 `min`·`max`가 둘 다 `null`, 음수, 일시 형식) `INVALID`다. `build.op`에 맞지 않는 필드(예: `EQ`인데 `min`이 있음)가 `null`이 아니면 `INVALID`다. **세부 (v0.23, D-177)**: `build.op`가 `RANGE`이고 `min` > `max`면 (`build.min`, `INVALID`), `IN`의 `values`가 빈 배열이면 (`build.values`, `REQUIRED`), `osVersion`이 객체인데 `min`·`max`가 둘 다 `null`이면 (`osVersion`, `INVALID`)다. `osVersion.min` > `osVersion.max`는 거부하지 않는다. 저장은 되지만 맞는 기기가 없고, 앱도 그 규칙을 맞지 않는 규칙으로 본다. `linkText`와 `linkUrl`은 하나만 있어도 저장은 하되(버튼만 안 보임) 각각의 규칙은 검사한다. 일시는 1장 형식(`YYYY-MM-DDTHH:MM:SSZ`)만 받는다. 모르는 필드는 무시한다.

**"지금 유효함" 판단 (공지 팝업, D-176)**: `GET /app-notices`는 아래 기간 조건을 만족하는 행만 돌려준다. 플랫폼은 서버가 거르지 않고 앱이 `platform IS NULL OR platform = 앱 플랫폼`으로 거른다.

```
(startsAt IS NULL OR startsAt <= now) AND (endsAt IS NULL OR now < endsAt)
```

업데이트 규칙에는 기간이 없다. 규칙을 지우면 끝난다.

**업데이트 규칙 맞춤 판단 (D-177, D-180)**: 규칙이 요청(앱)에 **맞는 규칙**이려면 아래를 모두 만족해야 한다. 앱(4.9)과 서버(R-20)가 같은 식을 쓴다.

| 조건 | 판단 |
| --- | --- |
| 플랫폼 | `rule.platform` = 요청의 `X-Platform`(앱의 플랫폼) |
| 빌드 | 요청의 빌드 번호 `b`(`X-App-Build`)에 대해 `EQ`: `b = value`, `LTE`: `b <= value`, `GTE`: `b >= value`, `RANGE`: `min <= b <= max`, `IN`: `b`가 `values`에 있음 |
| OS 버전 | `osVersion`이 `null`이면 통과. 있으면 요청의 OS 버전 `v`(`X-OS-Version`, Android API 레벨·iOS 메이저 버전)에 대해 (`min`이 `null`이거나 `v >= min`) AND (`max`가 `null`이거나 `v <= max`). 서버에서 `X-OS-Version`이 없거나 틀리면 `osVersion`이 있는 규칙은 맞지 않는 것으로 보고 건너뛴다 |

**Remote Config 값과 모양이 같다 (D-176, D-177)**: Remote Config 키 `app_notices`와 `app_update_rules`의 값은 JSON 문자열이고, 서버 조회 응답과 같은 모양 `{"items": [AppNotice, ...]}`, `{"items": [AppUpdateRule, ...]}`다. 그래서 앱은 두 곳의 값을 같은 코드로 읽고 판단한다. 다른 점은 서버의 `GET /app-notices`가 서버에서 "지금 유효함"으로 이미 거른 것만 주지만, Remote Config 값은 거르지 않은 목록이라 앱이 같은 식으로 기간을 판단한다는 것뿐이다. Remote Config 사용자 지정 신호(custom signal)와 콘솔 조건은 쓰지 않는다(규칙 판단은 앱과 서버가 한다).

---

## 4. 핵심 흐름

여러 테이블을 함께 바꾸는 흐름은 모두 한 트랜잭션에서 처리한다. 커플 연결처럼 두 사람이 동시에 움직일 수 있는 흐름은 행 잠금(`SELECT … FOR UPDATE`)으로 순서를 보장한다.

### 4.1 게스트로 시작 (FR-AUTH-01)

1. 앱이 `POST /auth/guest`를 호출한다.
2. 서버가 `users`(GUEST, 닉네임 "게스트"), `notification_settings`, `spaces`(PERSONAL), `space_members`(색 주황)를 만든다.
3. 201과 `AuthTokens`(3.1)를 돌려준다. access 토큰(`sid` = 새 세션 ID)과 refresh 토큰(365일), `isNewUser: true`가 들어 있다. refresh 토큰은 무작위 문자열이고 서버는 해시만 저장한다 (1장, D-81). 앱은 refresh 토큰을 암호화해 저장한다.
4. 로그인 3종(게스트 시작, 소셜 로그인, 게스트 → 기존 계정 로그인)은 모두 4.2의 "이전 세션·기기 정리"를 같은 코드로 처리한다 (ERD DB-12). 게스트 시작은 방금 만든 사용자라 끊을 세션과 지울 기기가 없을 뿐이다. 게스트 → 기존 계정 로그인은 4.7이다. 게스트 연동(4.3)은 이 정리를 하지 않는다.
5. 앱을 지운 게스트의 서버 데이터는 API가 지우지 않는다. 유효한 세션이 없어진 게스트를 정리 작업이 탈퇴와 같이 삭제한다 (PRD Q-11, ERD 4.4 정리 작업).

### 4.2 소셜 로그인 (FR-AUTH-02)

1. 앱이 Google SDK에서 ID 토큰, Kakao SDK에서 액세스 토큰을 받아 `POST /auth/social`로 보낸다.
2. 서버가 제공자에게 검증한다 (NFR-SEC-01). 토큰이 어긋나면 401 `SOCIAL_TOKEN_INVALID`로 거부하고 아무것도 바꾸지 않는다.
   - **Google**: ID 토큰의 서명(구글 공개키), `iss`, `aud`(둘이서 앱의 클라이언트 ID), `exp`를 확인한다. `iss`는 `accounts.google.com`과 `https://accounts.google.com` 두 값 모두 허용한다. 통과하면 토큰의 사용자 ID를 `provider_user_id`로 쓰고, 프로필 이름은 같은 ID 토큰의 `name` 클레임에서 읽는다.
   - **Kakao**: `GET https://kapi.kakao.com/v1/user/access_token_info`로 토큰을 확인하고, 응답의 `app_id`가 서버에 설정된 둘이서 앱 ID와 같은지 본다. 같을 때만 응답의 사용자 ID를 `provider_user_id`로 쓴다. 다른 앱에서 발급된 토큰은 여기서 걸러진다. 프로필 이름이 필요한 경우에만(아래 3단계의 신규 가입, 4.3의 "게스트" 닉네임 교체) 토큰 확인 다음에 `GET https://kapi.kakao.com/v2/user/me`를 호출해 `kakao_account.profile.nickname`**만** 받는다. 기존 회원의 로그인에서는 이 호출을 하지 않고 `access_token_info` 확인만 한다. 이메일 등 다른 값은 받거나 저장하지 않는다 (NFR-PRIV-01). Kakao Developers에서 동의항목 "닉네임"이 켜져 있어야 한다 (사람이 할 일).
   - **제공자 장애와 거부**: Google 공개키를 받지 못함, Kakao가 5xx를 돌려주거나 시간이 초과됨(`access_token_info`와 `v2/user/me` 둘 다)은 사용자의 토큰이 틀린 것이 아니므로 500 `INTERNAL_ERROR`로 응답하고 아무것도 바꾸지 않는다. `access_token_info`가 토큰을 거부(4xx)하면 401 `SOCIAL_TOKEN_INVALID`다. `SOCIAL_TOKEN_INVALID`는 이 `access_token_info` 단계의 거부에만 쓴다. 토큰 확인을 이미 통과한 뒤 `v2/user/me`가 4xx를 돌려주면(동의항목 "닉네임"이 꺼진 경우 등) 로그인을 거부하지 않고 "이름을 받지 못함"으로 보아 "사용자"를 쓴다 (D-69).
3. `social_accounts`에 있으면 그 사용자로 로그인한다. 없으면 MEMBER 사용자와 개인 공간을 만들고 `isNewUser: true`를 돌려준다. 닉네임 기본값은 소셜 프로필 이름(Google `name`, Kakao `kakao_account.profile.nickname`)에서 앞뒤 공백을 지운 값이고, 코드 포인트 10개를 넘으면 앞 10개만 쓴다 (FR-AUTH-07.AC1, D-56, D-82). 소셜 계정에서 이름을 받지 못했거나 공백뿐이면 "사용자"를 쓴다 (D-69). 앱은 이때 SCR-COUPLE-01을 띄운다 (PRD D-31).
4. **이전 세션·기기 정리 (D-51)**: (`POST /auth/switch`도 4.7에서 같은 코드를 쓴다.) 3단계와 같은 트랜잭션에서 그 사용자의 다른 유효한 `auth_sessions`를 모두 `revoked_at` = 지금, `revoked_reason = REPLACED`로 바꾸고, 그 사용자의 `devices` 행을 모두 지운다. 새 세션의 `AuthTokens`(3.1)를 200으로 돌려준다.
5. 앱은 로그인 직후 `PUT /me/devices`로 새 기기의 FCM 토큰을 다시 등록한다. 이전 기기는 푸시를 받지 못하고, 다음 요청에서 401 `SESSION_REPLACED`를 받아 "다른 기기에서 로그인해서 로그아웃됐어요"를 보여준 뒤 SCR-START-01로 이동한다 (1장).

### 4.3 게스트 → 회원 연동 (FR-AUTH-03)

1. 게스트가 `POST /auth/link`로 소셜 토큰을 보낸다. 4.2의 2단계처럼 검증한다. Kakao `GET /v2/user/me`는 4단계에서 닉네임이 정확히 "게스트"라 소셜 프로필 이름으로 바꿔야 할 때만 부른다. 이 호출이 4xx를 주면 연동을 거부하지 않고 이름을 받지 못한 것으로 보아 "사용자"를 쓰고(D-69), 5xx·시간 초과면 500 `INTERNAL_ERROR`로 거부하고 아무것도 바꾸지 않는다. 토큰이 틀리면 401 `SOCIAL_TOKEN_INVALID`, 제공자 장애면 500 `INTERNAL_ERROR`이고 아무것도 바꾸지 않는다.
2. `social_accounts`에 행을 넣는다. UNIQUE 위반이면 409 `SOCIAL_ALREADY_USED`로 거부하고 아무것도 바꾸지 않는다 (PRD Q-01). 이때 앱은 "이미 가입된 계정이에요" 안내를 보여주고 4.7의 흐름으로 이어간다 (FR-AUTH-03.AC2).
3. `users.account_type`을 MEMBER로 바꾼다. 사용자 ID와 모든 데이터는 그대로다. 계정 종류는 access 토큰에 들어 있지 않고 서버가 DB에서 읽으므로 같은 access 토큰으로 바로 회원으로 판단한다 (1장). 다음 토큰 갱신부터 회원 만료 정책(30일)을 쓴다.
4. **닉네임 (D-68, D-69, D-82)**: 같은 트랜잭션에서 `users.nickname`이 정확히 "게스트"면 소셜 프로필 이름(앞뒤 공백을 지우고 코드 포인트 앞 10개)으로 바꾼다. 프로필 이름이 없거나 공백뿐이면 "사용자"로 바꾼다. "게스트"가 아닌 닉네임(사용자가 직접 바꾼 것)은 그대로 둔다. 응답은 204이고 새 토큰이 없으므로 앱은 연동 뒤 `GET /me`로 닉네임을 다시 읽는다.
5. 연동은 같은 기기에서 하므로 4.2의 4단계(이전 세션 `REPLACED`, `devices` 삭제)를 하지 않는다. 현재 세션과 `sid`, 등록된 FCM 토큰을 그대로 쓰고 응답에 새 토큰을 담지 않는다. 앱도 토큰을 바꾸거나 `PUT /me/devices`를 다시 부를 필요가 없다.
6. **앱 동작 (D-79)**: 게스트가 커플 연결 메뉴의 [로그인하고 연결하기]로 연동을 시작했으면, 연동이 끝난 뒤 SCR-COUPLE-01(회원 화면)로 이동한다. API는 달라지지 않는다.

### 4.4 커플 연결과 기록 가져오기 (FR-COUPLE-01~03, 06)

1. A가 `POST /invite-codes`를 호출한다. 서버는 A의 가장 최근 코드 `created_at` + 60초가 `<= now`인지 먼저 본다(R-09 검사 뒤). 아니면 429 `INVITE_REISSUE_TOO_SOON`과 `details.retryAfterSeconds`를 돌려준다. `retryAfterSeconds` = (가장 최근 `created_at` + 60초 − 지금)을 초 단위로 올림한 값이고 최소 1이다. 지났으면 같은 트랜잭션에서 A의 사용되지 않은 이전 코드 모두(만료됐어도 `used_at`과 `revoked_at`이 null인 것 포함)에 `revoked_at`을 기록하고(부분 UNIQUE `creator_user_id` WHERE `used_at IS NULL AND revoked_at IS NULL`을 지키기 위해), 6자리 새 코드(`expires_at` = 지금 + 10분)를 만들어 201과 `InviteCode`(`code`, `expiresAt`, `reissueAvailableAt` = 생성 + 60초, 3.2)를 돌려준다. **유효한 코드**는 `used_at IS NULL AND revoked_at IS NULL AND expires_at > now`다(`expires_at <= now`면 만료). 앱은 `GET /invite-codes/current`로 남은 시간과 `reissueAvailableAt`을 다시 읽을 수 있다. 요청자의 유효한 코드가 있으면 200 `InviteCode`이고, 없으면(만든 적 없음, 만료됨, 무효됨, 사용됨 모두) 404 `NOT_FOUND`다 (FR-COUPLE-01). 코드가 만료되면 앱이 SCR-COUPLE-02를 보고 있는 동안(또는 다시 들어왔을 때) `current`가 404이므로 `POST /invite-codes`를 호출해 새 코드를 받는다. 만료 시점에는 마지막 발급 후 10분이 지났으므로 429가 나지 않는다. 서버에 따로 자동 발급 작업은 두지 않는다 (FR-COUPLE-01.AC5, D-42). **앱 동작 (D-95, 오프라인)**: 첫 `GET /invite-codes/current`·`POST /invite-codes`가 오프라인이면 코드 칸을 빈 칸으로 두고 "인터넷 연결이 필요해요"를 보여준다 (FR-COUPLE-01.AC6). 8단계의 5초 `GET /me` 확인은 오프라인이면 안내 없이 건너뛰고, [연결 확인하기]는 "인터넷 연결이 필요해요"를 보여준다 (FR-COUPLE-02.AC5).
2. B가 `POST /couple/join`으로 코드를 보낸다. 서버는 `code`의 공백을 제거하고 대문자로 바꾼 뒤 비교한다 (FR-COUPLE-01.AC4). 아래 표의 순서대로 검사하고 처음 걸린 것으로 응답한다.

   | 순서 | 조건 | 응답 | 실패로 셈 |
   | --- | --- | --- | --- |
   | 1 | R-09: 게스트 | 403 `GUEST_NOT_ALLOWED` | 아니오 |
   | 2 | R-09: 요청자가 이미 커플 공간 | 409 `ALREADY_COUPLED` | 아니오 |
   | 3 | `code`가 없음·null·공백만 있음 | 400 `VALIDATION_FAILED` (`code`, `REQUIRED`) | 아니오 |
   | 4 | 오입력 제한 (아래) | 429 `INVITE_RATE_LIMITED` | 아니오 |
   | 5 | 공백 제거·대문자 변환 뒤 6자리가 아니거나 코드에 쓰는 31자 집합 밖의 글자가 있음 | 404 `INVITE_NOT_FOUND` | 예 |
   | 6 | 그 코드가 없음 | 404 `INVITE_NOT_FOUND` | 예 |
   | 7 | 만든 사람 = 요청자 (만료·사용 여부와 관계없이) | 409 `INVITE_SELF` | 예 |
   | 8 | 사용된 코드 | 409 `INVITE_USED` | 예 |
   | 9 | 만든 사람이 지금 커플 공간에 있음 (탈퇴 때 지워진 초대코드는 조회되지 않아 6번의 404 `INVITE_NOT_FOUND`, 연결로 이미 무효가 된 코드는 남아 있어 10번의 409 `INVITE_EXPIRED`, ERD 4.3) | 409 `INVITE_UNAVAILABLE` | 예 |
   | 10 | 만료됨 또는 무효 (`revoked_at` 있음) | 409 `INVITE_EXPIRED` | 예 |

   - **오입력 제한 (NFR-SEC-03, D-83)**: 최근 1시간을 지금부터 거꾸로 센다(미끄러지는 창). 요청자의 `invite_code_attempts` 중 `succeeded = false`이고 `attempted_at > now − 1시간`인 행이 10개 이상이면 429 `INVITE_RATE_LIMITED`다. `details.retryAfterSeconds` = (그 실패 중 **10번째로 최근** 실패의 `attempted_at` + 1시간 − 지금)을 초 단위로 올림한 값이고 최소 1이다.
   - **시도로 남기는 것**: 실패는 위 표의 5~10번(형식이 틀린 코드를 포함해 연결에 쓸 수 없는 모든 코드)이다. 실패 기록은 오류 응답 전에 시도 행만 커밋하고 연결은 바꾸지 않는다(응답이 오류여도 남는다). 성공은 연결 트랜잭션 안에서 `succeeded = true`로 남긴다. **남기지 않는 것**: 1~3번(R-09 거부, `VALIDATION_FAILED`)과 4번(429 `INVITE_RATE_LIMITED` 자체).
   - 7~10번은 코드 행을 잠근 뒤(`SELECT … FOR UPDATE`) 검사한다. 9번을 10번보다 먼저 보는 이유: 4.4의 5단계 "다른 코드 무효화" 때문에 만든 사람이 다른 사람과 연결되면 그 코드에 `revoked_at`이 생겨 10번이 나오게 되는데, 그러면 FR-COUPLE-02.AC3의 "사용할 수 없는 코드"가 깨진다. 만든 사람이 연결을 해제해 다시 개인 공간이면 9번에 걸리지 않고 10번(만료된 코드)이 된다.
3. 위 표를 통과하면 A와 B가 MEMBER이고 둘 다 개인 공간에 있는 것이다. 실패마다 다른 오류 코드를 돌려준다 (FR-COUPLE-02.AC2, 5장). 재요청이나 연결로 무효가 된 코드(`revoked_at` 있음)는 만료와 같은 `INVITE_EXPIRED`로 응답한다 (PRD D-47).
4. **복구 확인**: `purge_at`이 지나지 않았고 이전 구성원이 정확히 A와 B인 UNLINKED 커플 공간이 있으면, 그 공간을 다시 ACTIVE로 바꾸고 두 사람의 `space_members.left_at`과 공간의 `unlinked_at`, `purge_at`을 비우고 `linked_at` = 지금(다시 연결한 시각)으로 바꾼다 (FR-COUPLE-06, D-94, ERD 4.2·DB-17). 새 커플 공간을 만들 때는 `linked_at` = 지금으로 넣는다. 없으면 새 커플 공간과 구성원(A 주황, B 파랑, 함께 보라)을 만든다.
5. 입력한 코드를 사용 처리하고(`used_at`, `used_by_user_id`), **A와 B의 다른 유효한 코드(`used_at IS NULL AND revoked_at IS NULL`, 만료됐어도 포함)에 `revoked_at` = 지금을 기록한다** (ERD DB-16: 연결 뒤 남은 코드가 해제 직후 다시 쓸 수 있는 코드가 되지 않게. 연결 중인 사람의 코드를 넣으면 `INVITE_UNAVAILABLE`). A와 B 각자의 개인 공간을 정한다 (D-78).
   - 혼자 쓴 기록(`events`, `anniversaries`, `memos`)이 있으면 소속에 `left_at`을 기록하고 공간은 지우지 않는다 (가져오기 대기).
   - 혼자 쓴 기록이 없으면 그 개인 공간을 같은 트랜잭션에서 바로 지운다. 그래서 가져오기 대기 중인 개인 공간은 기록이 있는 공간뿐이다.
6. 200과 `CoupleJoinResult`(`spaceId`, `restored`, `importPending`, 3.2)를 돌려준다. `importPending`은 요청자에게 가져오기 대기 중인 개인 공간(5단계에서 남긴 공간)이 있을 때만 true다. `importPending`이 true일 때 앱이 읽는 `GET /me`의 `MeSpace.importCounts`는 같은 공간의 `events`, `anniversaries`, `memos` 개수다 (3.1, D-93). `CoupleJoinResult`에는 개수를 넣지 않고, 앱은 연결 뒤 `GET /me`로 읽는다. A와 B 두 사람 각자에게 `notifications`(`COUPLE_LINKED`, `space_id` null, `target_type` `SETTINGS`, `target_id` null) 행을 만들고, 두 사람 모두에게 푸시를 보낸다 (PRD 8장, 7장, D-85).
7. **커밋이 끝난 뒤** 두 사람의 기기 모두에 동기화 신호 `{"type":"SYNC","resource":"SPACE","action":"LINKED"}`를 보낸다 (6장). 보통의 신호는 다른 구성원에게만 가지만 이 신호는 입력한 B에게도 간다 (D-48).
8. **앱 동작** (D-48, FR-COUPLE-02.AC1·AC5): 두 사람 모두 SCR-CAL-01로 이동하고 그 위에 연결 완료 시트(SCR-COUPLE-04)가 뜬다.
   - B: `POST /couple/join` 응답을 받으면 바로 이동한다.
   - A(코드를 만든 쪽): 신호를 받으면 `GET /me`로 확인하고, 공간 종류가 COUPLE이면 이동한다. 신호가 늦거나 오지 않을 때를 대비해 SCR-COUPLE-02가 열려 있는 동안 5초마다 `GET /me`를 부른다. [연결 확인하기]도 같은 `GET /me`다. 아직 개인 공간이면 "아직 연결되지 않았어요"를 보여준다. 서버에 따로 대기 상태나 폴링 전용 경로는 없다.
   - 앱이 꺼져 있었으면 다음 실행 때 `GET /me`의 활성 공간 ID가 기기에 저장한 확인한 공간 ID와 다른 것을 보고(4.5의 6단계와 같은 방식) SCR-CAL-01과 시트를 띄운다. 서버는 시트를 봤는지를 저장하지 않는다.
   - **기기에 저장한 확인한 공간 ID (D-98, FR-COUPLE-03.AC6, 리드 보충)**: 앱이 기기에 저장하는 값이고 서버에는 없다. 저장 시점은 아래 세 가지뿐이다.
     1. `GET /me`가 개인 공간(`PERSONAL`)을 돌려줄 때마다 그 공간 ID로 저장한다(처음 설치·로그인 포함).
     2. `GET /me`의 커플 공간 ID가 저장값과 다르면 연결 완료 시트를 띄우고, 사용자가 시트를 닫거나 [시작하기]를 마쳤을 때 커플 공간 ID로 바꾼다. 그 전에는 바꾸지 않는다.
     3. 해제를 알고 앱을 초기화할 때(4.5의 6단계) 새 개인 공간 ID로 바꾼다. 그래서 같은 해제로 초기화가 반복되지 않는다. 단 초기화 뒤 `GET /me`가 이미 커플 공간이면(앱이 꺼진 사이 해제되고 다른 사람과 연결됨) 저장값을 null로 두고, "저장값 null + 커플 + `importPending`이면 연결 완료 시트"로 SCR-CAL-01에서 시트를 띄운다 (D-125).
     
     처음 로그인한 기기에서 `GET /me`가 처음부터 커플 공간을 돌려주면(저장값 없음) 변화로 보지 않고 `importPending`만 본다. FR-COUPLE-03.AC6 확인: 처음 연결한 사용자는 연결 전에 개인 공간 ID가 1번으로 저장돼 있으므로, 연결 뒤 커플 공간 ID가 저장값과 달라 시트가 뜨고, 기록이 없어도 시트를 닫기 전에 앱을 끄면 저장값이 그대로라 다음 실행 때 시트가 다시 뜬다.
9. 시트에서 두 사람은 각자 `POST /couple/import`로 고른다. 가져오기 대기 중인 개인 공간이 없으면(이미 정했거나 연결 해제와 겹친 경우 포함) 409 `NO_IMPORT_PENDING`이고 아무것도 바꾸지 않는다 (R-18). `import`가 없거나 `null`이면 400 `VALIDATION_FAILED`(`import`, `REQUIRED`)이고 R-18이 먼저다. 성공은 204다. `import: true`면 자기 개인 공간의 `events`, `anniversaries`, `memos`의 `space_id`를 커플 공간으로 바꾼 뒤 개인 공간을 지운다. `false`면 개인 공간을 지운다 (FR-COUPLE-03). 처음 만난 날은 같은 시트에서 정하며, 건너뛰어도 된다. 서버 저장은 `PATCH /space`이고, 칸을 채우는 시트의 [저장]은 서버를 부르지 않는다 (아래 [시작하기] 순서). 오늘보다 뒤의 날짜는 400 `VALIDATION_FAILED`, 1950-01-01보다 앞의 날짜는 400 `DATE_OUT_OF_RANGE`로 거부한다 (FR-COUPLE-04.AC3, D-74, R-15). 정한 뒤에는 다른 날로 바꿀 수만 있고 지울 수 없다(`null`은 400 `VALIDATION_FAILED`, D-84). 앱은 기록 선택을 [가져오기]로 미리 선택해 보여주고, [시작하기] 전에는 시트를 닫지 못하게 한다 (D-76, 앱 동작).
   - **[시작하기] 순서 (앱 동작, D-98, FR-COUPLE-04.AC4)**: ① 처음 만난 날을 골랐으면 `PATCH /space` ② 기록 선택이 있으면 `POST /couple/import` ③ 시트를 닫고 확인한 공간 ID를 커플 공간 ID로 바꿔 저장한다(8단계 저장 시점 2). 되돌릴 수 없는 삭제를 마지막에 하려는 순서다. 중간에 실패하면 거기서 멈추고 공통 오류(D-88)를 보여주며 시트는 그대로 둔다(다시 누르면 처음부터 하고, 같은 날짜의 `PATCH /space`는 무해하다).
   - **`NO_IMPORT_PENDING` (앱 동작, D-103)**: ②에서 409 `NO_IMPORT_PENDING`을 받으면 이미 정한 것으로 보고 ③으로 간 뒤 `GET /me`를 다시 읽는다. 해제와 겹친 경우면 이 읽기에서 공간이 바뀐 것을 알고 4.5의 6단계 초기화로 이어진다. 이 `GET /me` 다시 읽기는 **리드 보충**이다(근거: FR-COUPLE-03, 해제와 겹친 `NO_IMPORT_PENDING`을 앱이 알아채야 함).
10. `importPending`은 6단계와 같은 정의다: 가져오기 대기 중인 개인 공간(소속에 `left_at`이 있는 PERSONAL 공간, 곧 기록이 있는 공간)이 남아 있을 때만 true다. true인 사람은 고르기 전에는 시트를 닫을 수 없다(혼자 쓴 기록이 없는 사람은 대기 공간이 없어 false이고 바로 닫을 수 있다). `importPending`이 true인 동안 `GET /me`의 `importCounts`는 그 대기 공간의 개수를 계속 돌려주고(`false`면 `null`), 앱은 시트와 "혼자 쓴 기록을 삭제할까요?" 다이얼로그의 [N]에 쓴다 (D-93). 고르지 않고 앱을 껐다가 다시 열었을 때 대기 공간이 남아 있으면 `GET /me`의 `importPending`이 계속 true이므로 앱이 시트를 다시 띄워 묻는다 (FR-COUPLE-03.AC4). 고르기 전에 연결이 해제되면 4.5의 4단계가 이 공간을 되살린다 (D-78).
11. 알림 권한 (앱 동작, API 없음, D-144): 연결 완료 시트를 닫은 직후 묻는다. 일정 알림 설정·커플 연결·직접 기념일 저장 세 시점이 공통 플래그 하나를 쓰고 이미 물었으면 다시 묻지 않으며, 거부한 뒤 재요청·안내는 없다.
12. **낡은 로컬 상태 (앱 동작, D-95)**: `POST /invite-codes`·`GET /invite-codes/current`·`POST /couple/join`이 409 `ALREADY_COUPLED`나 403 `GUEST_NOT_ALLOWED`를 주면 앱은 공통 오류(D-88)를 보여준 뒤 `GET /me`를 다시 읽는다(로컬 정보가 낡은 경우. 공간이 바뀌었으면 시트나 4.5의 6단계 초기화로 이어진다). `POST /couple/join`의 `VALIDATION_FAILED`(`code`, `code`가 아예 없거나 `null`·공백만 있을 때)는 공통 오류다. 앱은 오류의 `code`로 문구를 고른다. 초대코드 오류 코드와 PRD FR-COUPLE-02 "초대코드 오류 문구" 표 6줄의 대응은 다음과 같다(문구는 PRD가 기준이다).

    | 오류 코드 | PRD 표의 경우 |
    | --- | --- |
    | `INVITE_NOT_FOUND` | 존재하지 않는 코드("없는 코드예요…"). 형식이 틀린 코드(6자리가 아님, 31자 집합 밖의 글자)도 서버가 이 코드로 주므로 같은 문구다 |
    | `INVITE_EXPIRED` | 만료된 코드. 재요청·자동 재발급·연결로 바뀐 이전 코드(`revoked_at` 있음)도 포함 |
    | `INVITE_USED` | 이미 사용된 코드 |
    | `INVITE_SELF` | 자신이 만든 코드 |
    | `INVITE_UNAVAILABLE` | 사용할 수 없는 코드 (만든 사람이 다른 사람과 연결 중) |
    | `INVITE_RATE_LIMITED` | 입력 제한. 문구의 [N]분은 `details.retryAfterSeconds`를 분으로 올림(최소 1)한 값 |

    위 6개 밖의 오류(`VALIDATION_FAILED`, 5xx 등)는 공통 오류(D-88), 오프라인은 "인터넷 연결이 필요해요"다.

### 4.5 연결 해제 (FR-COUPLE-05)

1. 둘 중 한 명이 `DELETE /couple`을 호출한다. 요청자의 활성 공간이 `COUPLE`이 아니면 409 `NOT_COUPLE`이다 (R-18). 둘이 동시에 해제하면 두 번째 요청은 잠금 뒤 개인 공간을 보고 `NOT_COUPLE`이다. 앱은 `NOT_COUPLE`을 이미 해제된 것으로 보고 6단계의 앱 초기화를 한다 (D-37, FR-COUPLE-05.AC3). 그 밖의 `DELETE /couple` 실패(오프라인, 오류)는 D-124대로 처리한다: 오프라인이면 "인터넷 연결이 필요해요", 오류면 공통 오류를 보여주고 둘 다 확인 다이얼로그를 닫으며 연결은 그대로다. 401 `SESSION_*`은 SCR-START-01로 간다 (FR-COUPLE-05.AC6). `DELETE /couple`뿐 아니라 `PATCH /space`, `PATCH /space/colors`의 409 `NOT_COUPLE`도 앱은 상대가 먼저 해제한 것으로 보고 같은 초기화를 한다 (FR-COUPLE-05.AC5, D-103). 성공은 204다.
2. 커플 공간을 UNLINKED로 바꾸고 `unlinked_at` = 지금, `purge_at` = 지금 + 30일로 기록한다. 두 구성원의 소속에 `left_at`을 기록한다.
3. 그 공간의 `event_reminders`를 삭제한다 (더 이상 볼 수 없는 일정의 알림이 가지 않도록). 같은 트랜잭션에서 그 공간의 `notifications`(`space_id` = 해제한 공간)도 두 사람 모두 삭제한다 (PRD D-45). 이 뒤에 만드는 `COUPLE_UNLINKED` 알림은 `space_id`가 null이라 남는다.
4. 두 사람 각자의 개인 공간을 정한다 (D-78).
   - **가져오기 대기 중인 개인 공간이 남아 있는 구성원**(소속에 `left_at`이 있는 PERSONAL 공간. 4.4의 5단계에서 기록이 있어 남겨 둔 공간뿐이다. ERD 4.2와 같은 조건): 새 개인 공간을 만들지 않고 그 공간의 `space_members.left_at`을 비워 다시 활성 공간으로 쓴다. 혼자 쓴 기록이 그대로 돌아오고, 사람 색도 소속 행이 그대로라 이전 값이다. 그 사람의 `GET /me`의 `importPending`은 false가 된다.
   - **그 밖의 구성원**(그런 개인 공간이 남아 있지 않은 경우): 새 빈 개인 공간을 만든다. 사람 색은 기본값(주황)으로 시작한다.
5. 상대에게 `COUPLE_UNLINKED` 알림(`space_id` null, `target_type` `SETTINGS`, `target_id` null, D-85)을 만들고, 상대 기기에 동기화 신호(`SPACE`, `UNLINKED`)와 해제 푸시를 보낸다 (7장). 탈퇴(4.6)로 인한 해제면 같은 `COUPLE_UNLINKED` 타입에 탈퇴 전용 문구를 쓴다: 제목 "[상대 이름]님이 탈퇴해 연결이 해제됐어요", 본문 "함께 쓴 기록은 더 이상 볼 수 없어요" (PRD 8장, D-53). 복구 안내("30일 안에 다시 연결하면…")는 넣지 않는다.
6. **앱 초기화** (PRD D-37): 해제한 사람은 응답을 받은 직후, 상대는 신호를 받거나 다음 실행 시 `GET /me`로 해제를 확인하면(아래 두 조건 중 하나라도 맞을 때, 이 감지를 먼저 하고 4.4의 8단계 저장 시점 1은 그 뒤에 한다), 로그인 정보를 뺀 로컬 데이터를 지우고 재시작해 자동 로그인한 뒤 SCR-COUPLE-01(연결 방법 선택)로 이동한다. 초기화한 뒤 이동처는 `GET /me` 결과로 정한다 (D-125, FR-COUPLE-05.AC3): 개인 공간이면 SCR-COUPLE-01, 이미 다른 사람과 커플이면 SCR-CAL-01 + 연결 완료 시트다. 후자를 위해 초기화 때 확인한 공간 ID는 null로 두고 "저장값 null + 커플 + `importPending`이면 시트"로 판단한다(4.4의 8단계). 개인 공간이면 확인한 공간 ID를 새 개인 공간 ID로 바꾼다(4.4의 8단계 저장 시점 3, 리드 보충). SYNC `LINKED`도 같은 경로다. **"재시작"의 뜻 (D-103, FR-COUPLE-05.AC3)**: 앱 프로세스를 끄지 않고, 토큰·소셜 SDK 상태는 두고 Room·설정을 지운 뒤 화면 이동 기록을 SCR-COUPLE-01 하나로 다시 만드는 것이다. 그 뒤 `GET /me`로 새 개인 공간을 채운다.
   - **해제 감지 조건 (리드 보충, 근거: FR-COUPLE-05.AC3)**: ① `GET /me`의 활성 공간 ID가 기기에 저장한 확인한 공간 ID와 다르다. ② 기기에 저장된 내 정보(Room)의 활성 공간 `type`이 `COUPLE`인데 `GET /me`가 `PERSONAL`을 준다. 둘 중 하나라도 맞으면 해제로 보고 초기화한다. ②가 필요한 이유: 연결 완료 시트를 닫기 전(확인한 공간 ID가 아직 개인 공간 P)에 상대가 해제하면 4단계(D-78)가 같은 개인 공간 P를 되살려 ID가 저장값과 같아지므로 ①만으로는 해제를 알 수 없다. ①②를 보는 것은 4.4의 8단계 저장 시점 1보다 먼저다.

### 4.6 탈퇴 (FR-AUTH-06)

`DELETE /me`는 한 트랜잭션에서 ERD 4.3의 순서로 처리한다: 연결 해제 → 속했던 커플 공간 `purge_at`을 +90일로 연장 → 개인 공간 삭제 → 사용자 익명화. **Kakao 연결 끊기 (FR-AUTH-06.AC3)**: 탈퇴 트랜잭션이 **커밋된 뒤에** 호출한다. `social_accounts.provider`가 `KAKAO`면 트랜잭션 안에서 행을 지우기 전에 `provider_user_id`를 읽어 두고, 커밋 뒤 Kakao 연결 끊기 API(`POST https://kapi.kakao.com/v1/user/unlink`, `target_id_type=user_id`, `target_id` = 읽어 둔 `provider_user_id`)를 서버의 Kakao 어드민 키로 호출한다. 어드민 키는 서버 설정값이며 문서와 로그에 쓰지 않는다. 호출이 실패하거나 시간이 초과돼도 이미 끝난 탈퇴를 되돌리지 않고 실패했다는 사실만 로그에 남긴다(키·토큰 제외). 외부 호출은 트랜잭션 밖이라 응답이 길어지지 않도록 짧은 제한 시간을 둔다. Google 회원과 게스트(4.7 포함)는 이 단계가 없다. 커플 공간에 있던 사용자가 탈퇴하면 연결 해제 단계에서 상대에게 4.5의 5단계처럼 `COUPLE_UNLINKED` 알림·푸시·동기화 신호(`SPACE`, `UNLINKED`)를 보내되 문구는 탈퇴 전용(탈퇴해 연결이 해제됐어요, 복구 안내 없음)을 쓴다 (D-53). 문구의 [상대 이름]은 받는 사람 기준의 상대, 곧 탈퇴하는 사용자의 익명화 전 닉네임이다. 성공하면 204(본문 없음)를 돌려주고, 앱은 응답 후 로컬 데이터를 모두 지우고 소셜 SDK 로그인 상태도 지운 뒤(1장) SCR-START-01로 이동한다. 요청이 실패했을 때의 앱 동작은 3.1의 `DELETE /me`다 (D-86). **Kakao 연결 해제 알림(4.8)으로 일어난 탈퇴**는 이 절의 순서를 그대로 쓰되 Kakao가 이미 연결을 끊은 뒤이므로 **Kakao 연결 끊기 API를 부르지 않는다**.

### 4.7 게스트 → 기존 계정 로그인 (FR-AUTH-03.AC2~AC3, D-67)

게스트가 연동하려는 소셜 계정이 이미 회원이면, 게스트로 쓴 기록을 지우고 그 계정으로 로그인한다. 데이터는 합치지 않는다 (PRD Q-01). 게스트는 로그아웃이 없어 원래 계정으로 돌아갈 길이 이것뿐이다.

1. **앱 흐름**: `POST /auth/link`가 409 `SOCIAL_ALREADY_USED`를 돌려주면 앱은 "이미 가입된 계정이에요" 다이얼로그와 [그 계정으로 로그인]을 보여준다. 누르면 "게스트로 쓴 기록은 모두 삭제돼요" 확인 다이얼로그를 한 번 더 보여주고, 확인하면 같은 소셜 토큰으로 `POST /auth/switch`를 호출한다(소셜 SDK 토큰을 다시 받아도 된다). 두 다이얼로그 어디서든 취소하면 아무것도 호출하지 않고 게스트로 계속 쓴다.
2. 서버가 게스트의 access 토큰을 확인한다(R-14, 회원이면 403 `GUEST_ONLY`). 4.2의 2단계처럼 소셜 토큰을 검증한다. 토큰이 틀리면 401 `SOCIAL_TOKEN_INVALID`, 제공자 장애면 500 `INTERNAL_ERROR`로 거부하고 아무것도 바꾸지 않는다. 이 경로는 닉네임이 필요 없으므로 Kakao는 `access_token_info` 확인만 하고 `GET /v2/user/me`는 부르지 않는다.
3. `social_accounts`에서 그 소셜 계정을 찾는다. 없으면 404 `SOCIAL_NOT_REGISTERED`로 거부하고 아무것도 바꾸지 않는다. 앱은 이때 `POST /auth/link`로 연동하면 된다.
4. **한 트랜잭션으로 처리한다 (ERD DB-12)**. 트랜잭션 안에서 먼저 `social_accounts`를 다시 조회하고 대상 회원 행을 잠근다(`SELECT … FOR UPDATE`). 3단계 조회와 트랜잭션 사이에 그 회원이 탈퇴했을 수 있기 때문이다. 행이 없거나 탈퇴한 회원이면 롤백하고 404 `SOCIAL_NOT_REGISTERED`를 돌려준다. 이때 게스트 계정은 그대로 남는다. 확인이 끝나면 다음을 처리한다:
   1. 게스트 사용자를 4.6의 탈퇴와 같이 처리한다: 게스트의 세션을 `WITHDRAWN`으로 끊은 뒤 삭제하고, 개인 공간과 기록을 삭제하고, 사용자를 익명화한다. 게스트는 커플 공간에 들어갈 수 없으므로 연결 해제 단계와 Kakao 연결 끊기는 없다.
   2. 4.2의 "이전 세션·기기 정리"를 같은 코드로 처리한다: 그 회원의 다른 유효한 세션은 `REPLACED`, `devices`는 모두 삭제.
   3. 그 회원의 새 세션을 만든다.
5. 200과 `AuthTokens`(3.1)를 돌려준다(`isNewUser: false`, 새 access·refresh 토큰). 트랜잭션이 실패하면 게스트 계정도 그대로 남는다.
6. **앱 동작**: 앱은 게스트의 토큰과 로컬 데이터를 지우고 새 토큰을 저장한 뒤 `PUT /me/devices`로 FCM 토큰을 다시 등록하고, `GET /me`로 그 계정의 현재 상태(개인 공간·커플 공간, `importPending`)로 이동한다. 이전 게스트 access 토큰으로 다시 요청하면 401 `SESSION_INVALID`다 (1장).
7. 다른 기기에서 그 회원 계정에 로그인해 있었다면 그 기기는 4단계의 2번(이전 세션 정리) 때문에 다음 요청에서 401 `SESSION_REPLACED`를 받는다 (1장).

### 4.8 Kakao 연결 해제 알림 (FR-AUTH-06.AC4, D-87)

사용자가 Kakao 계정 설정에서 둘이서와의 연결을 끊으면 Kakao가 `GET`·`POST /webhooks/kakao/unlink`를 부른다 (3.6). 아래를 모두 한 트랜잭션에서 처리한다. 요청 형식과 인증은 3.6이다.

1. **인증**: 3.6의 ①②(어드민 키 헤더, `app_id`) 중 하나라도 틀리면 아무것도 바꾸지 않고 401 `WEBHOOK_UNAUTHORIZED`다. 통과한 뒤에는 어떤 결과든 200(본문 없음)이다.
2. **입력 검사**: `user_id`가 없거나 비었으면 아무것도 바꾸지 않고 200이다. 경고 로그만 남긴다.
3. **사용자 찾기**: `social_accounts`에서 `provider = KAKAO`, `provider_user_id = user_id`인 행을 찾는다. 없으면 200이고 아무것도 하지 않는다(모르는 사용자, 이미 탈퇴함, 같은 알림을 두 번 받음, 서버가 `DELETE /me`에서 연결 끊기를 불러 온 알림).
4. **잠금**: 그 사용자 행을 잠근다(`SELECT … FOR UPDATE`, 탈퇴와 같은 잠금). 잠근 뒤 행이 없어졌거나 `deleted_at`이 있으면 200이다.
5. **Google도 쓰는 회원** (`KAKAO` 밖의 `social_accounts`, 곧 `GOOGLE`이 있음): **`KAKAO` 행만 지우고** 200이다. 세션·기기·데이터는 그대로이고 `Me.providers`에서 `KAKAO`가 빠진다 (ERD DB-15).
6. **Kakao만 쓰는 회원**: **`DELETE /me`와 같은 탈퇴(4.6, ERD 4.3)**를 한다. 커플이면 연결 해제와 상대에게 탈퇴 전용 `COUPLE_UNLINKED` 알림·푸시·동기화 신호, 속했던 커플 공간 `purge_at` +90일, 개인 공간 삭제, 익명화, 세션 `WITHDRAWN` 무효화 뒤 삭제 순이다. **커밋 뒤 Kakao 연결 끊기 API는 부르지 않는다**(이미 끊김). 200을 돌려준다.
7. **서버 오류**: 처리 중 오류가 나면 트랜잭션을 롤백하고 **그래도 200**으로 답한다(200이 아니면 Kakao가 웹훅을 끌 수 있다). 처리하지 못한 알림은 ERROR 로그에 Kakao `user_id`, `referrer_type`, `traceId`를 남기고 운영자가 처리한다(`docs/DEPLOY.md`). 키·헤더 값은 로그에 쓰지 않는다.
8. **앱 동작**: 탈퇴된 사용자의 기기는 세션이 지워져 다음 요청에서 401 `SESSION_INVALID`를 받고 안내 없이 SCR-START-01로 이동한다 (1장). 기기의 소셜 SDK 정리도 1장을 따른다.

같은 알림이 여러 번 와도 결과가 같다(멱등, 3단계). Kakao Developers의 앱 › 웹훅 › 연결 해제 웹훅에 서버 주소를 등록하는 것은 사람이 할 일이다(서버 배포 뒤).

### 4.9 앱 실행 때 팝업 확인 (FR-APP-01, FR-APP-02)

공지 팝업과 업데이트 팝업을 띄울지는 앱이 판단한다. 서버가 하는 일은 공개 조회 3개(3.7)와 강제 업데이트 차단(R-20, 426)이다. 로그인 전 화면에서도 같다. 아래는 서버 API와 닿는 순서이고 화면은 SCR-APP-01, SCR-APP-02다.

1. **확인 시점 (D-178)**: 앱 실행, 앱으로 돌아올 때, 앱을 쓰는 중 Remote Config 값이 바뀔 때(앱의 실시간 리스너), 서버가 426을 줄 때다. 서버는 푸시나 SYNC 신호로 팝업을 알리지 않는다(6장의 "공지 팝업·업데이트 규칙" 줄). **앱을 쓰는 중이나 앱으로 돌아올 때 공지가 내려간 것을 알면(Remote Config 값 변경, 다시 불러온 결과에서 사라짐) 떠 있던 팝업을 바로 닫는다.**
2. **두 곳 동시 요청**: 앱 실행 때 Firebase Remote Config(`app_notices`, `app_update_rules`, 실행 때 가져오기 간격 5분)와 서버 `GET /app-notices`, `GET /app-update-rules`를 **동시에** 부른다. 서버 요청은 access 토큰 없이 공통 요청 헤더(1장)만 붙인다. 앱은 서버 응답을 **3초까지만** 기다리고, 3초 안에 답이 없거나 오류가 나면(5xx, 오프라인 포함) 기다리지 않고 Remote Config 값만으로 정한다. Remote Config를 받지 못하면 마지막으로 받아 둔 값을 쓰고, 두 곳 모두 없으면 팝업을 띄우지 않는다 (FR-APP-01.AC6). **Remote Config 대기 (D-190 ①)**: 실행 때 Remote Config도 **3초까지만** 기다린다. 늦으면 마지막으로 받아 둔 값으로 먼저 정하고, 나중에 도착한 값이 다르면 그 값으로 다시 정한다. 공개 조회가 `APP_VERSION_UNSUPPORTED`를 받는 일은 없다(R-20 예외).
3. **같은 `id`는 하나로 본다**: 두 곳에 같은 `id`가 있으면 **Remote Config 값**을 쓴다 (D-178). 공지 팝업과 업데이트 규칙은 `id` 이름 공간이 따로다.
4. **앱이 거르고 판단한다**: 공지 팝업은 `platform`과 기간(3.7 "지금 유효함")으로, 업데이트 규칙은 3.7 "업데이트 규칙 맞춤 판단"으로 고른다. 앱의 플랫폼·빌드 번호(versionCode)·OS 버전(Android API 레벨)을 쓴다.
5. **표시 순서 (D-178)**: 한 번에 하나만 보인다. 순서는 **강제 업데이트 → 앱을 막는 공지(`closable: false`) → 권장 업데이트 → 알리는 공지(`closable: true`)**이고, 같은 종류끼리는 Remote Config 목록 순서, 그다음 서버 목록 순서다. 닫을 수 있는 팝업을 닫으면 다음 것을 보이고, 이미 떠 있는 팝업보다 앞 순서의 팝업이 생기면 그것으로 바꾼다. 닫기 규칙과 "오늘 하루 안 보기"(`id`별, 기기 단위)는 앱이 기기에 저장하고 서버에는 없다 (D-179). 강제 업데이트는 "오늘 하루 안 보기"로 숨기지 못한다 (FR-APP-02.AC4).
6. **앱을 막는 공지와 강제 업데이트의 [앱 종료] (D-179)**: 닫을 수 없고 뒤로 가기도 닫지 않는다. 버튼은 [앱 종료](강제 업데이트는 [앱 종료]·[업데이트])이고 누르면 앱을 끈다. 다음 실행 때 2단계부터 다시 확인한다. 다시 불러오는 버튼은 없고 서버는 별도 처리가 없다.
   - **이미지만 넣은 팝업 (`title`이 `null`, D-183)**: `https://` 이미지를 받지 못하면 `imageAlt`를 제목 자리에 보여준다.
7. **서버가 426을 줄 때 (R-20, D-180, FR-APP-02.AC6)**: 어느 API 요청이든(로그인 전 `POST /auth/*` 포함) 응답이 426 `APP_VERSION_UNSUPPORTED`이면 앱은 지금 화면 위에 강제 업데이트 팝업(SCR-APP-02)을 바로 띄운다. `details`(`ruleId`, `title`, `body`, `image`, `imageAlt`, 1.1)의 값을 쓰고, 문구가 없으면(`title`·`body`가 `null`) 앱 기본 문구(제목 "업데이트가 필요해요", 본문 "새 버전으로 업데이트해야 계속 쓸 수 있어요.", D-180)를, `image`가 `null`이면 `preset:update`를 쓴다. 규칙이 이미지만 넣은 것이면(`title` `null`) 이미지와 `imageAlt`로 그린다. 이 응답은 로그인이 끊긴 것(401)이 아니므로 로컬 데이터와 토큰을 지우지 않고, 공통 오류 안내(D-88)도 따로 보이지 않는다. 앱은 업데이트 전까지 요청을 더 보내지 않아도 된다. 426을 막은 요청은 서버가 아무것도 바꾸지 않았다(인증보다 먼저 거절하므로 쓰기가 일어나지 않는다).
   - **426 팝업 유지 (D-190 ②)**: 이 팝업은 앱이 살아 있는 동안 유지한다. 서버 목록(`GET /app-update-rules`)을 받았는데 그 목록에 그 규칙(`ruleId`)이 없고 이 앱에 맞는 다른 강제 규칙(`FORCE`)도 없을 때만 닫는다. 목록을 받지 못했으면 닫지 않는다.
   - **링크 버튼 복귀 (D-190 ③④, FR-APP-01.AC7)**: 팝업의 링크 버튼으로 앱 밖에 나갔다 돌아온 한 번은 "돌아옴 확인"(1단계)을 하지 않는다. 돌아올 때 서버 요청이 실패하면(5xx, 오프라인 포함) 떠 있는 서버 공지를 닫지 않는다. 서버 공지를 닫는 때는 Remote Config에서 사라졌을 때와 받은 서버 목록에 없을 때뿐이다.
8. **헤더 없는 요청은 막지 않는다**: 이 기능이 생기기 전 앱(출시 전이라 없음)이나 헤더를 읽을 수 없는 요청은 통과한다 (R-20). 서버는 Remote Config 규칙을 모르므로 서버 규칙(`app_update_rules`)만으로 막는다. 앱을 막는 공지(`closable: false`)는 앱 표시만이고 서버가 API를 막지 않는다.

---

## 5. 오류 코드

| HTTP | code | 언제 | 관련 |
| --- | --- | --- | --- |
| 400 | VALIDATION_FAILED | 요청 일시가 `YYYY-MM-DDTHH:MM:SSZ` 형식이 아님 (해당 필드, `INVALID`, 1장), 프로필 사진 `file` 없음 (`PUT /me/profile-image`, `file`, `REQUIRED`), `PATCH /me/notification-settings`의 필드가 `null` (`REQUIRED`), 메모 쓰기: 제목 앞뒤 공백을 지운 뒤 50자 초과 (`title`, `TOO_LONG`)·본문 5000자 초과 (`body`, `TOO_LONG`)·결과가 제목·본문 둘 다 빔 (`title`·`body`, `REQUIRED`, 3.4), 필수값 누락, 길이 초과(닉네임은 앞뒤 공백을 지운 뒤 코드 포인트 10개, D-82), 닉네임이 지운 뒤 빈 값 (`PATCH /me`, `nickname`, `REQUIRED`), `PATCH /me`에 `null`을 보냄 (`REQUIRED`), 시간대가 IANA 이름이 아님 (`PATCH /me`, `timeZone`, `INVALID`), `fcmToken`이 비었음 (`PUT /me/devices`, `fcmToken`, `REQUIRED`), 255자 초과 (`TOO_LONG`), `platform`이 `ANDROID`·`IOS`가 아님 (`INVALID`), 종료가 시작보다 이름 (`POST/PATCH /events`, `end`, `INVALID`), 날짜 범위 조회에서 `from` > `to`이거나 범위가 3개월 초과 (`GET /events`), `GET /events`의 `from`·`to`가 없음 (`REQUIRED`)이거나 날짜 형식이 아님 (`INVALID`), `GET /anniversaries`의 `from`·`to`가 없음 (`REQUIRED`)·날짜 형식이 아님 (`INVALID`)·`from` > `to`이거나 범위가 3개월 초과 (`to`, `INVALID`), 기념일 쓰기의 이름이 앞뒤 공백을 지운 뒤 빈 값 (`POST/PATCH /anniversaries`, `name`, `REQUIRED`)·30자 초과 (`TOO_LONG`), `date` 형식 (`INVALID`), 필수 필드 없음·`null` (`REQUIRED`), `repeatsYearly`가 boolean이 아님 (`INVALID`, 3.3), `cursor`를 읽지 못함·`size`가 1 ~ 100의 정수가 아님 (`cursor`/`size`, `INVALID`, 1.1), 일정 쓰기의 제목이 지운 뒤 빈 값 (`title`, `REQUIRED`)·50자 초과 (`TOO_LONG`)·메모 1000자 초과 (`note`, `TOO_LONG`), `isAllDay`와 `start`·`end` 형식이 맞지 않음 (`INVALID`), 일정 필수 필드 없음·`null` (`REQUIRED`), 일정 알림 `option`이 없음·`null` (`REQUIRED`)이거나 일정 종류와 맞지 않음·모르는 값 (`PUT /events/{id}/reminder`, `option`, `INVALID`, 3.3), 처음 만난 날이 오늘보다 뒤 (`PATCH /space`, 2050년 이후 날짜도 이 코드), `startDate`가 없거나 `null`(`PATCH /space`, `startDate`, `REQUIRED`, 지우기 없음 D-84)이거나 날짜 형식이 아님 (`INVALID`), `code`가 없음·null·공백만 있음 (`POST /couple/join`, `code`, `REQUIRED`), `import`가 없거나 `null` (`POST /couple/import`, `import`, `REQUIRED`), `PATCH /space/colors`의 `members`·`together`가 둘 다 없음·`members`가 빈 배열(`members`, `REQUIRED`)이거나 `null` 필드(`REQUIRED`), 팔레트 키 12개 밖의 색, 활성 공간 구성원이 아닌 `userId`, 같은 `userId`가 두 번 (`INVALID`, 필드 이름은 `members[0].color`처럼 0부터 센 인덱스, 3.2), `PUT /me/devices`의 새 필드 형식 (`osVersion` 20자 초과·`appVersion` 50자 초과 `TOO_LONG`, `appBuild`가 정수가 아니거나 0~2147483647 밖 `INVALID`, 3.1), **관리자 API 본문 규칙 위반 (v0.22, `PUT /admin/app-notices/{id}`·`PUT /admin/app-update-rules/{id}`: `id`·`closable`·`mode`·`platform`·`title`·`body`·`image`·`imageAlt`·`linkText`·`linkUrl`·`startsAt`·`endsAt`·`build.*`·`osVersion.*`의 `REQUIRED`·`TOO_LONG`·`INVALID`, `POST /admin/app-notice-images`의 `file` 없음 `REQUIRED`, 3.7)** | FR-CAL-02.AC3, NFR-LIMIT-01, D-82, NFR-TIME-01, NFR-SYNC-01, FR-CAL-01.AC2, FR-COUPLE-04.AC1·AC3, D-84, FR-COUPLE-02, FR-COUPLE-03, FR-CAL-04, FR-ANNIV-03, D-104, FR-APP-03, D-176, D-177, D-182 |
| 400 | DATE_OUT_OF_RANGE | 날짜가 1950-01-01 ~ 2050-12-31 밖: `POST/PATCH /events`(`start`/`end` 각각, 둘 다 밖이면 둘 다 담는다), `POST/PATCH /anniversaries`(`date`), `PATCH /space`(`startDate`가 1950-01-01보다 앞일 때). 일정·기념일 쓰기는 `VALIDATION_FAILED`가 하나라도 있으면 그것만 응답하고 이 코드는 그 뒤에 본다(3.3 검사 순서). 미래의 처음 만난 날은 `VALIDATION_FAILED`. 쓰기(생성·수정) 요청에만 쓴다. 범위 조회(`GET /events`, `/anniversaries`)의 `from`·`to`가 밖이면 이 오류 없이 범위 안으로 잘라서 조회한다 | R-15, D-74, FR-CAL-01.AC6 |
| 400 | INVALID_TARGET | 개인 공간에서 '함께' 일정을 만들려 함 | R-10 |
| 401 | TOKEN_EXPIRED | access 토큰의 서명은 맞고 `exp`가 지남 (앱이 refresh 후 재시도). 검사 순서는 형식·서명 → 만료 → 세션이라, 서명이나 형식이 틀린 토큰은 만료 여부와 관계없이 `SESSION_INVALID`다 | 1장, NFR-SEC-01 |
| 401 | SESSION_INVALID | `Authorization` 헤더가 없음, `Bearer` 형식이 아님, access 토큰의 서명이 틀림, 클레임이 없거나 틀림. 또는 세션이 무효: refresh 토큰 만료·무효(이미 교체된 이전 refresh 토큰 재사용 포함), 로그아웃·탈퇴(Kakao 연결 해제 알림으로 인한 탈퇴 포함, 4.8)로 끊긴 세션의 토큰 (시작 화면으로). 다른 기기 로그인으로 끊긴 경우는 `SESSION_REPLACED` | 1장, NFR-SEC-01 |
| 401 | SESSION_REPLACED | 다른 기기 로그인으로 이 기기의 세션이 끊김. 앱은 "다른 기기에서 로그인해서 로그아웃됐어요"를 보여주고 로컬 데이터를 지운 뒤 SCR-START-01로 이동 | D-51, FR-AUTH-02.AC3 |
| 401 | ADMIN_KEY_INVALID | 관리자 API(`/admin/**`)의 `X-Admin-Key` 헤더가 없거나 틀림. 아무것도 바꾸지 않는다. 키가 비어 있어 관리자 API가 꺼져 있으면 이 코드가 아니라 404 `NOT_FOUND`다. 앱은 이 코드를 받을 일이 없다 | R-19, NFR-SEC-04, D-176 |
| 401 | WEBHOOK_UNAUTHORIZED | 웹훅 요청의 인증 실패: `Authorization`이 `KakaoAK <어드민 키>`가 아니거나 `app_id`가 둘이서 앱 ID가 아님 (`POST /webhooks/kakao/unlink`). 아무것도 바꾸지 않는다. 앱은 이 코드를 받을 일이 없다 | D-87, NFR-SEC-01 |
| 401 | SOCIAL_TOKEN_INVALID | 소셜 토큰 검증 실패: Google은 서명·`iss`(허용값 `accounts.google.com`, `https://accounts.google.com` 두 가지가 아님)·`aud`·`exp`, Kakao는 `app_id`가 맞지 않거나 `access_token_info`가 토큰을 거부(4xx)함 (`/auth/social`, `/auth/link`, `/auth/switch`). 이 코드는 `access_token_info` 단계의 거부에만 쓴다: 확인 뒤 `v2/user/me`가 4xx를 주면 거부하지 않고 닉네임을 "사용자"로 쓴다 (D-69). 제공자 장애는 이 코드가 아니라 500 `INTERNAL_ERROR` | NFR-SEC-01 |
| 403 | NOT_AUTHOR | 작성자가 아닌 수정·삭제, 작성자가 아닌 사용자의 일정 대상(`isTogether`) 변경 (저장된 값과 다른 값을 보낼 때만. 같은 값은 R-02만 적용, R-13) | R-02, R-03, R-05, R-13 |
| 403 | GUEST_NOT_ALLOWED | 게스트가 회원 전용 기능(커플 연결, `/auth/logout`)을 부름. 커플 연결 경로(`POST /invite-codes`, `GET /invite-codes/current`, `POST /couple/join`)에서는 앱이 로컬이 낡은 것으로 보고 공통 오류를 보여준 뒤 `GET /me`를 다시 읽는다 (4.4의 12단계) | R-09, R-17, D-07, FR-AUTH-05, D-95 |
| 403 | GUEST_ONLY | 게스트만 부를 수 있는 경로(`/auth/link`, `/auth/switch`)를 회원이 부름. `GUEST_NOT_ALLOWED`와 반대 경우다 | R-14, D-67, FR-AUTH-03 |
| 404 | NOT_FOUND | 없거나 다른 공간의 리소스. 요청자의 유효한 초대코드가 없을 때의 `GET /invite-codes/current`도 이 코드다(앱은 `POST /invite-codes`를 부른다). **운영 (v0.22)**: 관리자 환경변수가 비어 있어 `/admin/**`가 꺼진 경우(R-19), `DELETE /admin/app-notices/{id}`·`/admin/app-update-rules/{id}`·`/admin/app-notice-images/{fileName}`에 없는 대상, `GET /app-notice-images/{fileName}`에 없는 파일 | R-01, FR-COUPLE-01.AC5, R-19, D-176, D-177, D-181 |
| 404 | INVITE_NOT_FOUND | 존재하지 않는 초대코드. 공백 제거·대문자 변환 뒤 6자리가 아니거나 코드에 쓰는 31자 집합 밖의 글자가 있는 입력도 이 코드이고 오입력으로 센다 (`POST /couple/join`). 코드를 만든 사람이 탈퇴하면 그 사람의 초대코드는 탈퇴 때 지워져 조회되지 않으므로 이 코드다 (ERD 4.3) | FR-COUPLE-02.AC2, D-83 |
| 404 | SOCIAL_NOT_REGISTERED | `/auth/switch`에서 그 소셜 계정으로 가입한 회원이 없음. 아무것도 바꾸지 않으며 앱은 `/auth/link`로 연동하면 된다 | D-67, FR-AUTH-03.AC3 |
| 409 | NO_IMPORT_PENDING | `POST /couple/import`를 불렀는데 가져오기 대기 중인 개인 공간이 없음(이미 정했거나, 연결 해제와 겹침). 아무것도 바꾸지 않는다. 앱은 이미 정한 것으로 보고 `GET /me`를 다시 읽는다. 해제와 겹쳤으면 거기서 공간이 바뀐 것을 알고 4.5의 6단계 초기화로 이어진다 (4.4의 9단계). `POST /couple/import`는 `NOT_COUPLE`을 주지 않는다 | R-18, FR-COUPLE-03, D-78, D-103 |
| 409 | INVITE_EXPIRED | 만료된 코드(`expires_at <= now`), 또는 재요청으로 바뀐 이전 코드·연결로 무효가 된 코드(`revoked_at` 있음, 만든 사람이 탈퇴해도 연결로 이미 무효가 된 코드는 남아 있어 이 코드, ERD 4.3). 만든 사람이 연결 중이면 이 코드가 아니라 `INVITE_UNAVAILABLE`이 먼저다 (4.4의 2단계 순서) | FR-COUPLE-01.AC2, FR-COUPLE-02.AC2 (D-47) |
| 409 | INVITE_USED | 이미 사용된 코드 | FR-COUPLE-02.AC2 |
| 409 | INVITE_SELF | 자신이 만든 코드 (만료·사용 여부와 관계없이) | FR-COUPLE-02.AC2 |
| 409 | INVITE_UNAVAILABLE | 코드를 만든 사람이 지금 커플 공간에 있음 (탈퇴한 사람의 코드는 지워져 `INVITE_NOT_FOUND`). 만든 사람이 연결을 해제해 다시 개인 공간이면 이 코드가 아니라 `INVITE_EXPIRED`다 | FR-COUPLE-02.AC3, DB-16 |
| 409 | ALREADY_COUPLED | 요청자가 이미 커플 공간에 있음 (`POST /invite-codes`, `GET /invite-codes/current`, `POST /couple/join`). 앱은 로컬이 낡은 것으로 보고 공통 오류를 보여준 뒤 `GET /me`를 다시 읽는다 (4.4의 12단계) | R-09, D-95 |
| 409 | NOT_COUPLE | 커플 공간이 필요한 요청을 개인 공간에서 보냄: `PATCH /space`, 개인 공간에서 `together`나 자기 밖 `userId`가 있는 `PATCH /space/colors`, `DELETE /couple`. 이 세 경로 모두 앱은 이미 해제된 것으로 보고 앱 초기화를 한다 (4.5의 1·6단계, D-103). `POST /couple/import`는 이 코드를 주지 않고 `NO_IMPORT_PENDING`이다 | R-08, R-18, FR-COUPLE-05.AC3·AC5 |
| 409 | SOCIAL_ALREADY_USED | 연동하려는 소셜 계정이 이미 다른 회원 (`/auth/link`). 앱은 "이미 가입된 계정이에요"와 [그 계정으로 로그인]을 보여주고 확인 뒤 `/auth/switch`를 호출한다 (4.7) | FR-AUTH-03.AC2, AC3, D-67 |
| 413 | IMAGE_TOO_LARGE | 프로필 사진 원본 10MB 초과, 또는 픽셀 수 상한(25MP) 초과 (`PUT /me/profile-image`). 새 코드는 없고 재사용한다. 10MB 초과는 앱이 D-147 문구 "10MB 이하의 사진을 골라 주세요"로 보인다. 앱은 25MP를 넘는 사진을 줄여서 올리므로(D-153) 픽셀 수 초과는 보통 생기지 않고, 생기면 공통 오류로 보인다. **공지 이미지 (v0.22, v0.23)**: 관리자 API `POST /admin/app-notice-images`의 파일이 1MB 초과이거나 픽셀 수가 25MP를 넘어도 같은 코드다(D-189. 앱이 받을 일이 없고 운영자가 본다) | NFR-FILE-01, D-147, D-153, D-181, D-189 |
| 415 | IMAGE_TYPE_NOT_ALLOWED | JPEG·PNG가 아님, 또는 디코드 실패. 형식은 Content-Type이 아니라 실제 디코드로 판정한다. 앱은 D-147 문구 "JPEG나 PNG 사진만 쓸 수 있어요"로 보인다. **공지 이미지 (v0.22)**: 관리자 API `POST /admin/app-notice-images`의 파일이 PNG·JPEG·WebP가 아니거나 디코드 실패여도 같은 코드다(허용 형식이 다르고 앱이 받을 일이 없다) | NFR-FILE-01, D-147, D-181 |
| 426 | APP_VERSION_UNSUPPORTED | 요청 헤더(1장)의 플랫폼·빌드 번호·OS 버전이 서버의 `FORCE` 업데이트 규칙에 맞음 (`/api/v1` 아래 모든 요청. 예외: `GET /app-notices`, `GET /app-update-rules`, `GET /app-notice-images/{fileName}`, `/admin/**`). 인증 검사보다 먼저 한다. `details` = `{ruleId, title, body, image, imageAlt}` (1.1). 앱은 강제 업데이트 팝업을 띄운다 (4.9). 헤더가 없으면 이 코드를 주지 않고 통과시킨다 | R-20, D-180, FR-APP-02.AC6 |
| 429 | INVITE_RATE_LIMITED | 최근 1시간(지금부터 거꾸로) 초대코드 오입력 실패 10번 (`POST /couple/join`). `details.retryAfterSeconds` = 10번째로 최근 실패의 시각 + 1시간까지 남은 초(올림, 최소 1). 이 429 자체는 실패로 세지 않는다 (4.4의 2단계) | NFR-SEC-03, FR-COUPLE-02.AC4, D-83 |
| 429 | INVITE_REISSUE_TOO_SOON | 초대코드를 마지막 발급 후 60초 안에 재요청 (`POST /invite-codes`). `details.retryAfterSeconds` = 최근 `created_at` + 60초까지 남은 초(올림, 최소 1) | FR-COUPLE-01.AC3 |
| 500 | INTERNAL_ERROR | 서버 내부 오류. 소셜 제공자 장애도 포함한다: Google 공개키를 받지 못함, Kakao(`access_token_info`, `v2/user/me`)가 5xx를 돌려주거나 시간이 초과됨 (`/auth/social`, `/auth/link`, `/auth/switch`, 아무것도 바꾸지 않음). `details`는 `null`이고 `traceId`로 서버 로그를 찾는다. 앱은 공통 오류 안내를 보여준다(D-88). 단 `POST /webhooks/kakao/unlink`는 처리 중 서버 오류여도 이 코드 대신 200을 돌려준다 (3.6, 4.8). **공지 이미지 업로드 (v0.23)**: `POST /admin/app-notice-images`에서 서버 설정 `PUBLIC_BASE_URL`이 비어 있으면 이 코드다(설정 오류, 파일은 저장하지 않음. 운영자가 본다) | 1.1, NFR-SEC-01, D-88, D-181 |

---

## 6. 동기화 신호 (NFR-SYNC-01)

공간의 데이터가 바뀌면 서버는 그 공간의 **다른** 구성원 기기에 FCM 데이터 메시지를 보낸다. 사용자에게 보이는 알림이 아니며, 앱은 받은 즉시 해당 데이터를 다시 불러온다.

```json
{"type": "SYNC", "resource": "EVENT", "id": "0192…", "action": "UPDATED"}
```

- `resource`: `EVENT`, `ANNIVERSARY`, `MEMO`, `SPACE`(처음 만난 날, 사람 색, 구성원 변경, 닉네임·사진 변경), `NOTIFICATION`
- `MEMO` `CREATED`·`UPDATED`·`DELETED`는 메모 생성·수정·삭제·고정·해제 때 보낸다. 즐겨찾기(`PUT`·`DELETE /memos/{id}/favorite`)는 본인 값이라 신호를 보내지 않는다 (D-134). 저장값과 같은 값만 보낸 `PATCH`(직접 기념일·메모)도 신호가 없다 (D-123)
- `SPACE` `UPDATED`는 `PATCH /me`(닉네임), `PUT·DELETE /me/profile-image` 성공 때 커플 공간이면 상대에게도 보낸다. 앱은 받으면 `GET /me`·`GET /space`를 다시 읽는다
- `action`: `CREATED`, `UPDATED`, `DELETED`, `UNLINKED`(`SPACE`만, 앱 초기화 신호. `id`는 해제된 공간 id, D-160), `LINKED`(`SPACE`만, 커플 연결 완료 신호)
- `SPACE` `UNLINKED`는 `{"type": "SYNC", "resource": "SPACE", "action": "UNLINKED", "id": "<해제된 공간 id>"}`처럼 `id`에 해제된 커플 공간의 id를 싣는다. `id`가 없는 신호는 `LINKED`뿐이다 (D-160).
- `LINKED`는 위 원칙(다른 구성원에게)의 예외다. 커플 연결 커밋 뒤 **두 사람의 기기 모두**에 `{"type": "SYNC", "resource": "SPACE", "action": "LINKED"}`를 보낸다 (`id` 없음). 앱은 받으면 `GET /me`로 확인하고 SCR-CAL-01과 연결 완료 시트로 이동한다 (4.4, D-48)
- `NOTIFICATION`은 위 원칙(공간의 다른 구성원에게)의 예외다. 알림 목록에 행이 생기면 **받는 사람 본인 기기**로 `{"type": "SYNC", "resource": "NOTIFICATION", "id": "<알림 ID>", "action": "CREATED"}`를 보낸다. 푸시를 끈 종류도 보낸다. 앱은 `GET /notifications/unread-count`를 다시 부르고, 알림 목록이 열려 있으면 첫 페이지도 다시 부른다 (D-141)
- 공지 팝업·업데이트 규칙(3.7)을 바꿔도(관리자 API 쓰기 포함) 동기화 신호를 보내지 않는다. 앱은 Remote Config 실시간 업데이트와 실행·돌아올 때 확인으로 안다 (PRD D-178, 4.9)
- 자동 기념일 신호: 처음 만난 날이 바뀌면(`PATCH /space`) 신호는 `SPACE`/`UPDATED` 하나이고 `ANNIVERSARY` 신호는 보내지 않는다. 앱은 `SPACE`/`UPDATED`를 받으면 공간 정보와 함께 기념일도 다시 불러온다. `ANNIVERSARY` 신호는 직접 기념일의 생성·수정·삭제에만 쓴다 (FR-COUPLE-04.AC1, FR-ANNIV-02.AC3)
- 일정 알림(`PUT`·`DELETE /events/{id}/reminder`)은 요청자 본인의 값이라 동기화 신호를 보내지 않는다. `PATCH /events/{id}`가 다른 사용자의 알림을 지우거나 다시 계산해도 신호는 `EVENT`/`UPDATED` 하나다 (3.3)
- 커밋이 끝난 뒤에 보낸다 (트랜잭션이 실패하면 보내지 않음). 전송 실패는 재시도하지 않는다: 앱이 화면 진입 시 다시 불러오므로 (NFR-SYNC-02). FCM 우선순위는 SYNC가 normal, 보이는 푸시(7장)가 high다

**SYNC 수신 시 앱 동작** (NFR-SYNC-01·02, 2026-11-08 사용자 결정)

- 프로세스가 살아 있을 때만 처리하고 아니면 무시한다(다음 진입 때 NFR-SYNC-02로 다시 읽는다).
- 연속으로 온 신호는 1초 안에 온 것을 모아 한 번만 처리한다.
- `EVENT`·`MEMO`: `id`로 단건 `GET`한다. `DELETED`면 기기에서 지운다. `ANNIVERSARY`: 보이는 범위와 `upcoming`·`past`를 다시 조회한다. `SPACE` `UPDATED`: `GET /me`·`GET /space`·기념일을 다시 읽는다. `LINKED`·`UNLINKED`: `GET /me`를 읽은 뒤 4.5의 6단계 경로로 간다(D-125). `NOTIFICATION`: 위 항목대로다.

---

## 7. 알림 발송

**모든 알림 작업은 받는 사람마다 `notifications` 행을 먼저 만들고, 푸시는 아래 두 조건을 모두 채울 때만 보낸다.** ① 받는 사람에게 유효한 세션이 있다(`auth_sessions.revoked_at IS NULL AND expires_at > now`, R-16, D-73, ERD DB-14). 로그인이 만료된 기기에는 푸시를 보내지 않는다. ② 그 종류의 푸시 설정이 켜져 있다. 연결·해제 알림만 ②를 보지 않고 설정과 관계없이 항상 푸시한다(①은 똑같이 본다). 푸시를 끈 종류나 유효 세션이 없는 사람의 알림도 알림 목록에는 남는다 (FR-NOTI-05.AC1, D-39). `notifications` 행을 만들 때 받는 사람 본인 기기로 동기화 신호 `NOTIFICATION`도 보낸다 (6장). 동기화 신호는 사용자에게 보이는 푸시가 아니라서 ①의 대상이 아니다.

**푸시 전송 형식 (D-136, D-142)**: 보이는 푸시도 data 메시지로 보내고 앱이 알림을 그린다(알림 채널 5개: "일정 알림", "상대 일정·메모 추가", "메모 고정", "기념일", "연결·해제"). data 키는 `type`(값 `"PUSH"`), `notificationId`(알림 id), `kind`(`notifications.type` 값), `title`, `body`(8장·PRD 알림 문구), `targetType`, `targetId`(탭 이동 대상)다. FCM data는 문자열만 담으므로 값이 없는 키(`body`, `targetType`, `targetId`)는 `null`이나 빈 문자열로 보내지 않고 키를 넣지 않는다. 앱은 키가 없으면 값이 없는 것으로 읽는다 (D-160). FCM 우선순위는 푸시 high, SYNC normal이다. 사용자가 푸시를 누르면 앱이 `notificationId`로 `PUT /notifications/{id}/read`를 부른다 (3.5). 채널 ID와 FCM TTL은 이 문서에서 정하지 않는다.

**푸시 실패**: 푸시는 재시도하지 않는다(알림 목록에 남으므로). 무효 토큰 응답(`UNREGISTERED` 등)이면 그 `devices` 행을 삭제하고, 일시 오류는 무시하고 로그만 남긴다.

알림 권한(Android 13 이상)은 앱 동작이라 API가 없다. iOS 앱은 v0.24에서 푸시가 없어 알림 권한을 묻지 않는다 (D-191). 시점은 연결 완료 시트를 닫은 직후이고 일정 알림 설정·커플 연결·직접 기념일 저장이 공통 플래그 하나를 쓰며 거부 뒤 재요청·안내는 없다 (D-70, D-144).

| 작업 | 주기 | 내용 | 관련 |
| --- | --- | --- | --- |
| 일정 알림 | 1분마다 | `fire_at <= now`이고 `sent_at`이 없는 `event_reminders`마다 `notifications`(`EVENT_REMINDER`) 행을 만들고 `sent_at` 기록. 사용자의 `event_reminder` 설정이 켜져 있고 유효 세션이 있을 때만 푸시. **지연 한도 (D-137, D-90의 취지)**: `fire_at`이 `now` − 10분보다 오래 지났으면 `notifications` 행은 만들되 푸시는 생략하고 `event_reminders.sent_at`을 기록한다(`notifications`에는 `sent_at`이 없다). `fire_at`은 저장할 때 3.3 "알림 시각 계산"으로 정해 두고, 저장할 때 이미 지난 시각이면 `sent_at`을 그때 기록해 이 작업이 보내지 않는다 (D-90). 일정 시작이 바뀌면 `PATCH /events/{id}`가, 사용자 시간대가 바뀌면 `PATCH /me`가 3.3 "다시 계산"대로 `fire_at`·`sent_at`을 다시 정해 두고(이미 보낸 알림도 새 시각이 미래면 다시 보냄), 종일 ↔ 시간 일정으로 바뀌면 그 일정의 알림 행을 모두 지운다 (D-91). 본문은 "[알림 시점] · [시작 시각]"이다: `AT_TIME` "지금", `MIN_10` "10분 뒤", `HOUR_1` "1시간 뒤", `DAY_1` "내일", `ALLDAY_9AM` "오늘 · 하루 종일", `ALLDAY_PREV_9AM` "내일 · 하루 종일"(종일은 문구 그대로, 시각 없음). [시작 시각]은 "오후 7:30" 형식이고 알림을 설정한 본인의 `users.time_zone` 기준이다 (D-139) | FR-CAL-05, D-90, D-91, D-137, D-139 |
| 기념일 알림 | 매시 정각 | **판정 (D-138, ERD DB-18)**: 사용자 현지 시(hour)가 9인 사용자 중 오늘 아직 안 보낸 사용자를 매시 처리한다. 중복은 컬럼 없이 사용자 현지 오늘 구간에 같은 (user, type, 제목) 행이 있으면 건너뛴다. 기념일마다 1행·1푸시다. 행의 `target_type`은 `ANNIVERSARY`이고 `target_id`는 자동 기념일이면 null, 직접 기념일이면 기념일 id다(앱은 둘 다 SCR-ANNIV-01로 보냄). 각 사용자의 시간대로 지금이 오전 9시인 사용자에게, 오늘이 기념일(자동·직접)이면 `notifications`(`ANNIVERSARY`) 행을 만들고 설정이 켜져 있고 유효 세션이 있을 때만 푸시. 처음 만난 날이 없는 커플과 개인 공간에는 자동 기념일이 없다 (FR-ANNIV-04.AC4). 제목은 둘 다 "오늘은 [기념일 이름]이에요". 자동 기념일의 [기념일 이름]은 3.3 "자동 기념일 계산"의 이름이다(예: "오늘은 1주년이에요", D-105). 처음 만난 날이 2월 29일이면 윤년이 아닌 해의 주년 알림은 2월 28일 오전 9시다 (D-106). 본문은 자동 기념일이면 "함께한 지 D+[N]" (N = 그날의 D+ 값, 처음 만난 날 = D+1). 직접 기념일이면 `repeats_yearly`이고 올해가 등록한 `date`의 해보다 뒤일 때 "[N]번째 맞는 날이에요" (N = 올해 − 등록 연도 + 1), 그 밖에는 "오늘이에요" | D-32, D-55 |
| 상대 활동 알림 | 즉시 | 커플 공간에서 `notifyPartner = true`로 일정·메모를 만들었을 때(`PARTNER_CREATED`), 메모를 고정했을 때(`MEMO_PINNED`) 상대의 `notifications` 행을 만들고(고정은 미고정 → 고정으로 바뀔 때마다 보낸다. 고정 → 해제 → 고정을 반복하면 매번, 자기가 쓴 메모도 고정하지 않은 쪽에게 간다. 이미 고정인 메모의 `PUT`과 해제는 알림이 없다, D-134, D-135. 메모 제목이 없으면 알림 제목·본문에 쓰는 "첫 줄"은 본문에서 앞뒤 공백을 지운 뒤 첫 비어 있지 않은 줄을 50 코드 포인트까지 쓰고 넘으면 49자 + "…"이다, D-131), 상대의 `partner_created`, `memo_pinned` 설정이 켜져 있고 유효 세션이 있을 때만 푸시. 일정 추가 알림 본문의 [날짜]는 시작 날짜를 "10월 17일 (토)" 서식으로 쓴다: 종일은 `start_date`, 시간 일정은 받는 사람의 `users.time_zone`으로 바꾼 날짜이며 여러 날 일정도 시작 날짜만 쓴다 (3.3 "상대 일정 추가 알림", D-92) | D-27, D-35, D-92 |
| 연결·해제·탈퇴 알림 | 즉시 | 연결 완료: 두 사람 각자에게 `notifications`(`COUPLE_LINKED`, `space_id` null) 행을 만들고 두 사람 모두에게 푸시. 해제: 상대에게만 `notifications`(`COUPLE_UNLINKED`, `space_id` null) 행을 만들고 푸시. 탈퇴로 인한 해제: 상대에게만 같은 `COUPLE_UNLINKED` 타입으로 만들되 제목 "[상대 이름]님이 탈퇴해 연결이 해제됐어요", 본문 "함께 쓴 기록은 더 이상 볼 수 없어요" (복구 안내 없음). [상대 이름]은 탈퇴 직전 닉네임을 익명화 전에 읽어 쓰고, 알림 `title`·`body`는 만든 시점의 문자열로 고정이라 이후 닉네임이 바뀌어도 바뀌지 않는다 (D-140). 모두 설정과 관계없이 항상 푸시(받는 사람에게 유효 세션이 있을 때). Kakao 연결 해제 알림(4.8)으로 일어난 탈퇴 해제도 같다. 연결·해제 알림 행(탈퇴 해제 포함)은 `target_type` = `SETTINGS`, `target_id` = null이고 알림 목록의 `targetType`은 `SETTINGS`다. 알림 목록 행과 푸시를 누르면 설정(SCR-SET-01)으로 이동한다 (3.5, D-85) | PRD 8장, D-53, D-85, FR-AUTH-06.AC2·AC4, FR-NOTI-03 |
| 알림 목록 정리 | 매일 03:00 KST | `created_at`이 30일 지난 `notifications` 물리 삭제. 정리 작업은 물리 삭제일 뿐이고, 조회·안 읽음 개수의 30일 경계는 `created_at > now − 30일` 조건으로 정한다(3.5, D-141, ERD DB-19). ERD의 정리 작업이 하며 API는 별도로 지우지 않는다 | FR-NOTI-05.AC2, ERD DB-07, DB-19 |
| 로그인 만료 기기 정리 | 매일 | 만료된 세션을 지운 뒤 유효 세션이 없는 사용자의 `devices`를 지운다. ERD 4.4의 정리 작업이 하며 API는 별도로 지우지 않는다. 정리 전에도 푸시는 R-16으로 막힌다 | D-73, ERD DB-14 |

단일 서버 인스턴스를 가정한다 (ERD DB-03). 서버를 여러 대로 늘리면 스케줄러 중복 실행 방지(예: ShedLock)가 필요하다.

---

## 8. 프로필 사진·공지 이미지 저장

### 8.1 프로필 사진

- 업로드된 이미지는 서버에서 긴 변 512px JPEG로 다시 인코딩하고, 원본과 EXIF(촬영 위치 포함)는 버린다 (NFR-FILE-01)
- 저장소는 인터페이스로 감싸 개발 환경은 로컬 디스크, 운영 환경은 Amazon S3(서울 리전 ap-northeast-2)를 쓴다
- 객체 키는 `profile/{userId}/{uuid}.jpg`로 매번 새로 만들어 캐시 문제를 피하고, 교체 시 이전 파일을 지운다. `{uuid}`는 올릴 때마다 새로 만드는 무작위 UUID다. 이 uuid가 API의 `profileImageVersion`이다 (`users.profile_image_key`)
- **재인코딩 순서 (v0.12)**: 실제 디코드로 형식을 판정한다(JPEG·PNG가 아니거나 디코드 실패는 415 `IMAGE_TYPE_NOT_ALLOWED`). 원본이 10MB를 넘거나 픽셀 수가 25MP를 넘으면 413 `IMAGE_TOO_LARGE`다. 회전(Orientation)을 픽셀에 적용한 뒤 메타를 제거하고, 투명한 부분은 흰 배경(`surface-0`)에 합성한 다음 긴 변 512px JPEG로 저장한다
- **교체·삭제**: DB 커밋 뒤 이전 키를 best-effort로 지우고, 실패는 아래 정리 작업이 회수한다. 탈퇴는 탈퇴 이벤트의 이전 사진 키로 즉시 지운다
- **미참조 파일 정리 (ERD 4.4)**: 스토리지 목록을 훑어 `users.profile_image_key`에 없고 마지막 수정이 24시간 지난 객체만 삭제한다. **`profile/` 접두어의 객체만 본다 (v0.22).** 공지 이미지(`notice/` 접두어, 8.2)는 이 작업이 지우지 않는다

### 8.2 공지 이미지 (v0.22, D-181)

공지 팝업·업데이트 규칙의 `image`에 쓰는 이미지다 (3.7). 프로필 사진과 같은 스토리지(개발은 로컬 디스크, 운영은 S3 서울 리전)를 같은 인터페이스로 쓰고, 접두어로 나눈다.

- 업로드는 `POST /admin/app-notice-images`(관리자 키, R-19). 형식은 PNG·JPEG·WebP, 1MB 이하, 픽셀 수 25MP 이하다 (v0.23, D-189). **프로필 사진과 달리 다시 인코딩하지 않고 원본 그대로 저장한다**(투명 PNG·WebP를 지키기 위해). 형식은 Content-Type이 아니라 실제 디코드로 판정하고, 디코드 실패는 415 `IMAGE_TYPE_NOT_ALLOWED`, 1MB 초과나 픽셀 수 25MP 초과는 413 `IMAGE_TOO_LARGE`다(D-189, 프로필 사진 8.1과 같은 상한). 서버 설정 `PUBLIC_BASE_URL`이 비어 있으면 아래 `url`을 만들 수 없으므로 500 `INTERNAL_ERROR`(설정 오류)이고 파일은 저장하지 않는다.
- 객체 키는 `notice/{uuid}.{png|jpg|webp}`다. `fileName` = `{uuid}.{ext}`이고 매번 새 uuid를 만든다(교체는 새로 올리고 `image`를 바꾼 뒤 옛 것을 지운다). 판정한 형식에 따라 확장자는 `png`(PNG), `jpg`(JPEG), `webp`(WebP)다.
- 조회는 `GET /app-notice-images/{fileName}`이고 **로그인이 필요 없다**(로그인 전 화면에서도 보인다). 응답은 이미지 바이트와 `Content-Type`(확장자에 맞춤), `Cache-Control: public, max-age=86400`, `X-Content-Type-Options: nosniff`다. `fileName`이 `{uuid}.{png|jpg|webp}` 형식이 아니면 스토리지를 찾지 않고 404 `NOT_FOUND`다(경로 이동 방지).
- 업로드 응답의 `url`은 `https://<API 도메인>/api/v1/app-notice-images/<fileName>`이다. 운영자는 이 값을 `image`에 넣고, 사진은 EXIF를 지우지 않으므로 운영자가 올리는 이미지에는 개인정보(촬영 위치 등)가 없는 것을 쓴다.
- **자동으로 지우지 않는다 (ERD DB-21)**: 이 이미지는 DB에 행이 없고 `app_notices`·`app_update_rules`의 `image` 문자열이 가리키기만 한다. 팝업을 지워도 이미지는 남고, 정리 작업은 없다. 지우려면 `DELETE /admin/app-notice-images/{fileName}`를 부른다. 프로필 사진의 미참조 파일 정리(8.1)는 `profile/` 접두어만 보므로 이 이미지를 지우지 않는다.

---

## 9. PRD 추적표 (API)

| FR 영역 | API | 흐름·규칙 |
| --- | --- | --- |
| FR-AUTH-01~05 | /auth/*, /me | 1장(`sid`, 세션 검사, 세션이 끝날 때 소셜 SDK 정리), 4.1~4.3, 5장, 3.1 `Me.createdAt` |
| FR-AUTH-02.AC3 한 기기 로그인 (D-51) | /auth/guest, /auth/social, /auth/switch, /auth/refresh (/auth/link는 정리 안 함) | 1장, 4.1, 4.2, 4.3, 4.7, 401 `SESSION_REPLACED` |
| FR-AUTH-03 게스트 → 회원 연동 (D-67, D-68, D-79) | POST /auth/link, POST /auth/switch | 4.3 (닉네임, 연동 뒤 SCR-COUPLE-01), 4.7, R-14 (403 `GUEST_ONLY`), 409 `SOCIAL_ALREADY_USED`, 404 `SOCIAL_NOT_REGISTERED`, ERD DB-12 |
| FR-AUTH-05 로그아웃 (D-50, D-80, D-86) | POST /auth/logout | R-17 (게스트는 403 `GUEST_NOT_ALLOWED`), `devices` 삭제, "다른 계정으로 로그인"은 같은 호출 (앱 동작). AC4: 온라인에서만, 오프라인·서버 오류면 로그아웃하지 않음, 이미 끊긴 세션이면 SCR-START-01 (3.1 앱 동작, D-88) |
| FR-AUTH-06 탈퇴 | DELETE /me, POST·GET /webhooks/kakao/unlink | 4.6 (AC3 Kakao 연결 끊기), 7장 (탈퇴 전용 해제 알림). AC4 Kakao 연결 해제 알림 = 탈퇴처럼, Google도 쓰면 `KAKAO` 행만 삭제 (3.6, 4.8, D-87, 401 `WEBHOOK_UNAUTHORIZED`). AC5: 온라인에서만, 오프라인·서버 오류면 탈퇴하지 않음 (3.1 앱 동작, D-86) |
| FR-AUTH-07 프로필 (AC6~AC9, D-146~D-149) | /me, /me/profile-image, /users/{id}/profile-image | R-11, 8장, 닉네임 코드 포인트 10개·앞뒤 공백 제거 (D-82), 이름 없으면 "사용자" (D-69, 4.2, 4.3), `profileImageVersion`, 413·415 사진 오류 문구 D-147 (5장), 닉네임·사진 변경 SYNC `SPACE`/`UPDATED` (6장). 저장 순서(이름 `PATCH /me` → 사진 `PUT`/`DELETE`)·로그인 계정 표시·사진 선택은 앱 동작 |
| FR-AUTH-08 이용 동의, FR-AUTH-09 앱 밖 계정 삭제 요청 | API 없음(앱·웹) | |
| Q-11 게스트 정리 | API 없음 (정리 작업) | 4.1의 5단계, ERD 4.4 |
| FR-AUTH-04 게스트 제한 (AC2 연결 메뉴, D-07) | API 변경 없음 | 게스트의 연결 정보 행도 SCR-COUPLE-01(게스트 모양)로 가는 앱 동작. 403 `GUEST_NOT_ALLOWED`는 R-09 |
| FR-COUPLE-01~02, 06 | /invite-codes, /invite-codes/current, /couple/join, GET /me | 3.2 (`InviteCode`, `CoupleJoinResult`), 4.4 (재요청 계산, `current` 404, 오류 우선순위, 다른 유효 코드 무효화 DB-16, 1단계 오프라인 안내 D-95, 12단계 낡은 로컬 상태), 6장(`LINKED`), R-09 |
| FR-COUPLE-02.AC4 오입력 제한 (D-83, NFR-SEC-03) | POST /couple/join | 4.4의 2단계 (최근 1시간 실패 10번의 미끄러지는 창, 형식 오류도 실패, `retryAfterSeconds` 계산), 429 `INVITE_RATE_LIMITED` |
| FR-COUPLE-03 | /couple/import, GET /me | 3.1 (`MeSpace.importCounts`, `ImportCounts`, D-93, Q-13), 4.4의 5·6·8·9·10단계 (빈 개인 공간은 바로 삭제, `importPending` 정의, 개수, AC6 확인한 공간 ID 저장 시점 D-98, 9단계 [시작하기] 순서), R-18, 409 `NO_IMPORT_PENDING` (D-76은 앱 동작) |
| FR-COUPLE-04 | GET·PATCH /space | 3.2 (`Space`, 지우기 없음 D-84, 검사 순서), R-08, R-15, 4.4의 9단계(미래 날짜 거부, 1950년 이전 `DATE_OUT_OF_RANGE`, AC4 시트의 [저장]은 서버를 부르지 않고 [시작하기]에서 저장 D-98) |
| FR-COUPLE-05 (AC3 D-125, AC6 D-124) | DELETE /couple | R-18 (409 `NOT_COUPLE`), 4.5 (6단계 초기화 뒤 이동처는 `GET /me`로, 1단계 해제 실패 처리), 4.4의 8단계 (알림 삭제 포함, 4단계의 가져오기 대기 중 개인 공간 되살리기 D-78, 1단계 `PATCH /space`·`PATCH /space/colors`의 `NOT_COUPLE`도 초기화 AC5, 6단계 앱 초기화와 "재시작"의 뜻 AC3, D-103) |
| FR-CAL-01~03 | /events, GET /notifications/unread-count | R-01, R-02, R-10, R-12, R-13, 3.3 (`Event`, 조회 규칙, 쓰기 규칙, 검사 순서 R-01 → R-02 → R-13 → R-10 → 값 → 날짜 범위) |
| FR-CAL-02.AC1 제목 (D-89) | POST·PATCH /events | 3.3 쓰기 규칙 (앞뒤 공백 제거, 지운 뒤 빈 값은 `REQUIRED`, 50자 초과는 `TOO_LONG`) |
| FR-CAL-01.AC6 날짜 범위 1950~2050 (D-74) | POST/PATCH /events, /anniversaries, PATCH /space | R-15, 1장, 쓰기는 400 `DATE_OUT_OF_RANGE`, 범위 조회(GET /events, /anniversaries)는 `from`·`to`를 범위 안으로 잘라서 조회, ERD DB-13 |
| FR-CAL-04 사람 색 | PATCH /space/colors | R-08, 3.2 (팔레트 키 12개, 검사 순서, `members[i].color` 필드 이름, 모르는 팔레트 키 앱 동작). AC2 [완료]에서 한 번 저장(D-100)과 AC7 기본 색으로 되돌리기(D-101)는 앱 동작이라 API 변경 없음. `NOT_COUPLE`은 4.5 초기화 |
| FR-CAL-05 일정 알림 | /events/{id}/reminder, PATCH /events/{id} | R-07, 7장, 3.3 (`EventReminder`, `option` 6개, 알림 시각 계산 AC5 D-90, 다시 계산 AC4·AC6 D-91, `PUT` 200 `Event`, `DELETE` 멱등 204), 6장 (알림 변경은 동기화 신호 없음) |
| FR-NOTI-04 상대 일정 추가 알림 (D-92) | POST /events (`notifyPartner`) | 3.3 "상대 일정 추가 알림" (본문 [날짜] 서식), 7장 |
| FR-ANNIV-01~04 | /anniversaries | R-01, R-05, 7장 (기념일 알림 문구) |
| FR-ANNIV-04 기념일 목록 (D-71, D-75) | GET /anniversaries/upcoming, GET /anniversaries/past, GET /anniversaries?from=&to= (캘린더용, 3개월) | R-01, R-05, `GET /anniversaries/past`의 `totalCount`, FR-ANNIV-04.AC4 처음 만난 날이 없으면 `AUTO` 없음, 3.3 (`AnniversaryOccurrence`, 조회 규칙), 1.1 커서·`size` 규칙 |
| FR-ANNIV-02.AC4·AC5 자동 기념일 이름·2월 29일 (D-105, D-106) | GET /anniversaries, GET /anniversaries/upcoming | 3.3 "자동 기념일 계산과 같은 날 순서" (이름 "N일"·"N주년", 비윤년 주년은 2월 28일), 7장 기념일 알림 이름 |
| FR-ANNIV-03.AC1 직접 기념일 이름·날짜 필수 (D-104) | POST·PATCH /anniversaries | 3.3 (`Anniversary`, 쓰기 규칙: 앞뒤 공백 제거, 지운 뒤 빈 값 `REQUIRED`, 30자 초과 `TOO_LONG`), 검사 순서 R-01 → R-05 → 값 → 날짜 범위, 5장 |
| FR-ANNIV-04.AC5 같은 날 순서 (D-106, Q-15) | GET /anniversaries, GET /anniversaries/upcoming | 3.3 "같은 날 순서"(자동 일수 → 자동 주년 → 직접), 커서 정렬 키(날짜, 순번, `anniversaryId`) |
| FR-CAL-02.AC6 일정 저장 순서 (D-108) | POST /events, PUT·DELETE /events/{id}/reminder | 3.3 "일정 저장 순서" (앱 동작, 서버 변경 없음) |
| 커서·`size` 공통 규칙 | GET /anniversaries/upcoming·past, GET /memos, GET /notifications | 1.1 (`size` 1 ~ 100 기본 20, 불투명 `cursor`, 400 `VALIDATION_FAILED`) |
| FR-COUPLE-04.AC1, FR-ANNIV-02.AC3 자동 기념일 동기화 | PATCH /space | 6장 (`SPACE`/`UPDATED`만 보내고 `ANNIVERSARY` 신호는 직접 기념일에만) |
| FR-MEMO-01~03 (D-130~D-132, D-123) | /memos | R-03, 3.4 (`Memo`, `totalCount`·`favoriteCount`, 메모 쓰기 규칙, 같은 값 `PATCH`), 3.3 커서 정렬 키 |
| FR-MEMO-04 | 삭제됨 (PRD v0.4). PATCH /memos/{id}/checklist-items/{itemId} 삭제됨 | |
| FR-MEMO-05 (AC5, D-134, D-135, D-160) | /memos/pinned, /memos/{id}/pin | R-04, 3.4 (멱등 204, 고정할 때마다 `MEMO_PINNED`), 6장 (`MEMO` 신호), 3.4 (204 뒤 `GET /memos/{id}` 다시 받기) |
| FR-MEMO-06 (AC2, D-134) | /memos/{id}/favorite, ?view=favorites | R-06, 멱등 204, 동기화 신호 없음 (6장) |
| FR-NOTI-01~04 | /me/devices, /me/notification-settings (게스트 포함, D-62), notifyPartner | 6장, 7장, R-16 (유효 세션이 있을 때만 푸시, D-73), 알림 권한은 앱 동작 (D-70, D-144), 3.1 (`NotificationSettings`, `PUT /me/devices` 앱 동작), 7장 푸시 전송 형식·실패 (D-136) |
| FR-NOTI-02 AC2 (D-145) | GET·PATCH /me/notification-settings | 3.1 (부분 수정, `null`은 `REQUIRED`, 응답은 전체 설정). 저장 방식·실패 처리는 앱 동작 |
| FR-CAL-05 AC7 (D-137) | 일정 알림 스케줄러 | 7장 (10분 넘게 지난 알림은 푸시 생략, `event_reminders.sent_at` 기록) |
| FR-ANNIV-01 AC3, FR-ANNIV-02 AC6 (D-116, D-117) | API 변경 없음 | 앱이 계산·표시 (D+N) |
| FR-ANNIV-03 AC4~AC6 (D-122, D-121, D-123, D-156) | POST·PATCH /anniversaries | 3.3 쓰기 규칙 (`repeatsYearly` 기본 true, 같은 값 `PATCH`, 매년 반복 `date` D-156, 개수 상한 없음) |
| FR-CAL-01 AC2·AC8, FR-CAL-02 AC6, FR-CAL-03 AC7 | API 변경 없음 | 3.3 정렬 주석 (서버 정렬과 앱 표시 순서 구분, D-119), 앱 동작 (D-118, D-120, D-121) |
| NFR-SYNC-01 (D-134, D-160, Q-19) | SYNC 신호 | 6장 (`SPACE` `UNLINKED`의 `id`, 즐겨찾기 신호 없음, `SPACE` 닉네임·사진, 수신 시 앱 동작), 3.3 Q-19 기본값 |
| NFR-TIME-01 (일시 형식) | 전 경로 | 1장 (요청 `...Z`만, 응답 초 단위 `Z`) |
| NFR-FILE-01 (D-147) | /me/profile-image | 8.1 (재인코딩, 정리 작업은 `profile/` 접두어만), 413·415 (5장) |
| FR-NOTI-03 AC2·AC3, FR-NOTI-05 AC2·AC5~AC7 (D-141~D-143) | /notifications | 3.5 (30일 경계, 멱등 읽음), 6장 (`NOTIFICATION` 열린 목록 갱신), 7장 |
| NFR-SEC-01 토큰·세션 (D-73, D-81) | /auth/*, 푸시 전송 | 1장 토큰 수명·토큰 형식(access JWT, refresh 무작위 문자열)·인증 실패 규칙과 검사 순서, 3.1 `AuthTokens`·`Me`, 4.2 (Google `iss` 두 값, Kakao `v2/user/me`, 제공자 장애는 500 `INTERNAL_ERROR`), R-16, 7장, ERD DB-02, DB-14 |
| NFR-LIMIT-01 글자 수 기준 (D-82) | PATCH /me, 소셜 프로필 이름 | 1장(코드 포인트로 센다), 3.1 `PATCH /me`(앞뒤 공백 제거, 빈 값은 `REQUIRED`, 초과는 `TOO_LONG`), 4.2의 3단계, 4.3의 4단계 |
| NFR-PRIV-01 소셜 개인정보 최소 수집 | /auth/social, /auth/link | 4.2 (Kakao는 `kakao_account.profile.nickname`만 받음, 동의항목 "닉네임") |
| FR-NOTI-03 푸시를 눌렀을 때 (D-85, D-160) | GET /notifications (`targetType`) | 3.5 (연결·해제 알림은 `SETTINGS`, `targetId` null), 7장 (빈 값 키 생략) |
| FR-NOTI-05 알림 목록 | /notifications, /notifications/unread-count, /notifications/{id}/read | R-12, 3.5, 6장, 7장 |
| FR-SET-01 | GET /me, GET /space | 3.1 `Me.createdAt` (가입일), 3.1 `MeSpace.linkedAt` (연결한 날, D-94), 3.2 `Space`, `Space.linkedAt` |
| D-57 메모 작성자 닉네임 | API 변경 없음 | 앱이 `GET /space`의 구성원 닉네임을 메모의 `author_id`와 맞춰 채운다 |
| FR-SET-02 정보 | API 없음(앱·웹) | AC4 [업데이트]는 Play 인앱 업데이트(유연)라 서버 API 없음 (D-151). 강제 업데이트는 FR-APP-02 |
| FR-AD-01~04 광고 (D-184~D-187) | API 변경 없음(앱만) | 광고는 앱이 Google AdMob에서 직접 받고 서버에 저장하지 않는다. 새 경로·필드·오류 코드 없음 |
| FR-AUTH-10 최근 로그인 수단 안내 (D-188) | API 변경 없음(앱만) | 기기에 기억하고 앱이 안내한다. 서버 변경 없음, 새 경로·필드·오류 코드 없음 |
| FR-APP-01 공지 팝업 (D-176, D-178, D-179, D-181, D-183, D-189, D-190) | GET /app-notices, GET /app-notice-images/{fileName}, GET·PUT·DELETE /admin/app-notices, POST·DELETE /admin/app-notice-images | 1장 (로그인 불필요 경로), R-19, 3.7 (`AppNotice`의 `closable`·`imageAlt`, 제목·본문·이미지 조합 검사 D-183, "지금 유효함", Remote Config 값과 같은 모양), 4.9 (두 곳 동시 요청, 서버 3초, 같은 `id`는 Remote Config 값, 표시 순서, [앱 종료], 이미지만 넣은 팝업), 8.2 (공지 이미지 저장, 25MP 상한 D-189, `PUBLIC_BASE_URL` 비면 500), 4.9 (AC6 Remote Config 3초 D-190 ①, AC7 서버 실패 때 서버 공지 유지·링크 복귀 한 번 건너뛰기 D-190 ③④), 3.7 관리자 본문 검사 세부, 5장 `ADMIN_KEY_INVALID`·`VALIDATION_FAILED`·`IMAGE_TOO_LARGE`·`IMAGE_TYPE_NOT_ALLOWED`·`INTERNAL_ERROR` |
| FR-APP-02 강제·권장 업데이트 (D-177, D-178, D-180, D-190) | GET /app-update-rules, GET·PUT·DELETE /admin/app-update-rules, 모든 `/api/v1` 요청 (426) | R-20 (인증보다 먼저, 예외 경로, 헤더 없으면 통과), 3.7 (`AppUpdateRule`, 맞춤 판단), 4.9의 7단계 (426을 받았을 때, AC6 팝업 유지, 서버 목록을 받았는데 그 `ruleId`도 이 앱에 맞는 다른 강제 규칙도 없을 때만 닫음 D-190 ②), 3.7 관리자 본문 검사 세부(`build.min`·`build.values`·`osVersion`), 1.1 `details`, 5장 `APP_VERSION_UNSUPPORTED` |
| FR-APP-03 기기 정보 (D-182, NFR-PRIV-03) | 공통 요청 헤더 4개, PUT /me/devices | 1장 (공통 요청 헤더), 3.1 `PUT /me/devices` (`osVersion`·`appVersion`·`appBuild`, 보낸 값만 저장), ERD DB-22. `devices` 행이 지워질 때(로그아웃·탈퇴·새 로그인) 함께 지워진다 (4.2, 3.1 `POST /auth/logout`) |
| NFR-SEC-04 관리자 API | /admin/** | R-19 (`X-Admin-Key`, 상수 시간 비교, 환경변수가 비면 404), 5장 `ADMIN_KEY_INVALID`, 3.7 |
| NFR-PRIV-03 기기 정보 처리 | PUT /me/devices | 3.1 (OS 버전·앱 버전·빌드 번호만 저장), 1장 공통 요청 헤더. 개인정보처리방침과 Remote Config 위탁은 `legal/privacy.md`이고 API 변경은 없다 |
