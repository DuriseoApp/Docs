# 디자인 변경 요청서: PRD v0.24

> 상태: 요청 중
> 기준 문서: 둘이서 PRD v0.24 (`docs/PRD.md` D-191, FR-SET-01 AC3, FR-SET-02 AC6, Q-26), `docs/SCREENS.md` 공통 "iOS 차이"·SCR-SET-01·SCR-APP-01·SCR-APP-02, `sync/prd-v0.24.md`
> 작성일: 2026-12-12

claude.ai 프로젝트 채팅에서 "디자인 반영해줘"라고 하면 `/design-sync`가 아래 내용대로 디자인 캔버스를 고치고, 이 파일의 상태를 "반영 완료"로 바꿔요. iOS 화면을 만들기 시작할 때 반영하면 돼요.

이전 요청서(v0.3~v0.23)는 모두 반영 완료예요 (최신은 2026-11-28, 캔버스 버전 53, `design/change-requests/archive/prd-v0.23.md`).

이번 변경은 iOS 앱에만 있는 상태 이미지 세 개예요. Android 화면은 바뀌지 않아요.

---

## 디자인 변경 내용

```
PRD가 v0.24로 바뀌어서 iOS 앱을 만들어. iOS는 Android와 같은 화면이고, 아래 세 상태만 iOS용 이미지가 따로 필요해.
디자인 시스템의 토큰과 컴포넌트만 써 줘. 새 토큰은 없어. 새 토큰이나 새 컴포넌트가 필요해 보이면 만들기 전에 물어봐 줘.
기존 화면은 지우지 말고, 새 상태 보드를 각 화면 줄에 추가해 줘. 항목 번호는 아래 "반영 확인" 표와 같아.

[추가]
1. SCR-SET-01 전체 메뉴 · iOS (`SCR-SET-01--ios.png`) — PRD FR-SET-01 AC3, FR-SET-02 AC6
   - `SCR-SET-01.png`에서 "설정" 섹션의 "알림 설정" 행만 빼 줘. "설정" 섹션에는 연결 정보·계정 행이 남아.
   - 앱 정보 카드는 앱 버전만 보이는 모양이야(`SCR-SET-01--update-unknown.png`과 같음).
2. SCR-APP-02 업데이트 팝업 · 강제 · iOS (`SCR-APP-02--force-ios.png`) — PRD Q-26, D-191
   - `SCR-APP-02--force.png`에서 [앱 종료 | 업데이트] 두 칸을 [업데이트] 한 칸(패널 폭, 주 버튼 모양 그대로)으로 바꿔 줘. 나머지는 같아.
3. SCR-APP-01 공지 팝업 · 앱을 막는 공지 · iOS (`SCR-APP-01--block-ios.png`) — PRD Q-26
   - 앱을 막는 공지 보드(`SCR-APP-01--block.png`)에서 [앱 종료] 버튼과 버튼 영역을 빼 줘. 본문(또는 링크 버튼)이 패널의 마지막 요소가 되고 아래 여백은 패널의 다른 여백과 같게 해 줘. 링크 버튼이 있는 경우는 그대로 보여 줘.
```

## 반영 확인

| 번호 | 화면 | 이미지 | 상태 |
| --- | --- | --- | --- |
| 1 | SCR-SET-01 iOS | `design/screens/SCR-SET-01--ios.png` | 요청 중 |
| 2 | SCR-APP-02 강제 iOS | `design/screens/SCR-APP-02--force-ios.png` | 요청 중 |
| 3 | SCR-APP-01 앱을 막는 공지 iOS | `design/screens/SCR-APP-01--block-ios.png` | 요청 중 |
