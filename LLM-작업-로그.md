# 🤖 LLM 작업 로그

> Claude Code로 진행한 작업들의 구조·의사결정·트러블슈팅 기록입니다. 코드만 봐서는 알기 어려운 "왜 이렇게 했는지"를 남깁니다.

---

## 2026-08 · macOS 사파리 익스텐션 (#125 / PR #126)

### 구조

- iOS `SafariExtension`의 핸들러(`SafariWebExtensionHandler`)와 웹 익스텐션 리소스(manifest/JS/CSS)를 **복사 없이 그대로 재사용**하는 `MacSafariExtension` 타겟을 `TapTapMac` 프로젝트에 추가.
- 번들 ID: debug `com.Nbs.dev.taptap.macOS.safariExtension` / release `com.Nbs.dev.ADA.macOS.safariExtension` (맥 앱 ID 프리픽스 필수 — 앱스토어 검증).
- Info.plist는 iOS와 동일한 `NSExtension` + `com.apple.Safari.web-extension` 방식 (Xcode 최신 macOS 템플릿도 동일, ExtensionKit 아님).

### 왜 Core를 소스로 직접 컴파일하나

Tuist(4.202.5)의 GraphLinter가 **macOS appExtension → staticFramework 의존을 허용하지 않는다** (iOS는 허용, 최신 버전도 동일). 그래서 `.core()` 타겟 의존 대신 `../Core/Sources/**`를 익스텐션 소스에 포함시켰고, 공유 핸들러의 `import Core`는 `#if os(iOS)` 가드로 감쌌다. `canImport(Core)`는 빌드 순서에 따라 결과가 달라져서(경고 발생) 쓰지 않았다.

### 지뢰: nativeMessaging 권한

`browser.runtime.sendNativeMessage`는 manifest `permissions`에 **`"nativeMessaging"`이 선언돼 있어야** 동작한다. 없으면 조용히 거부되고 네이티브 프로세스가 아예 실행되지 않는다 (`log show --predicate 'process == "MacSafariExtension"'`으로 확인 가능). 기존 iOS manifest에도 누락돼 있었는데 native 호출을 실제로 쓰는 곳이 없어 드러나지 않았던 것.

### macOS 입력 대응 (iOS 영향 격리)

macOS 분기는 전부 `!('ontouchend' in window)` 가드로 격리:

| 파일 | 문제 | 대응 |
|---|---|---|
| `gesture.js` | `touchend` 더블탭만 리슨 → 마우스에서 무반응 | `dblclick`을 동일 로직에 연결 |
| `sentence.js` | `event.changedTouches[0]` 좌표만 읽음 | 마우스 이벤트면 이벤트 자체에서 좌표 |
| `memo.js` | `display:none` 상태의 `focus()`는 무시됨 → 입력 불가 | 표시 후 재포커스 (iOS는 사용자가 탭해서 무증상이던 버그) |
| `tooltip.js` | 툴팁 mousedown에 이어지는 click이 "외부 클릭"으로 오인돼 메모창 즉시 닫힘 | 400ms 외부 클릭 무시 창(`_suppressClickUntil`) |

### 하이라이트 자동 동기화 (macOS 전용)

- 페이지의 모든 하이라이트/메모 변경이 지나가는 choke point는 `highlight.js`의 `_updateSharedDom` → 여기서 300ms 디바운스로 `syncHighlights` 메시지 발송 (URL, 제목, og:image, 하이라이트 전체).
- 핸들러는 URL로 `ArticleItem`을 찾아 **전체 교체** 방식으로 저장 (수정/삭제 동기화 자동 해결). 링크가 없으면 미분류로 자동 생성하되, 하이라이트 0개면 생성하지 않음 (페이지 방문만으로 링크가 쌓이는 것 방지).
- 색상→타입(What/Why/Detail), 메모→`Comment` 매핑은 iOS `ShareViewController`와 동일 규칙.
- iOS는 기존 공유하기 흐름 유지 (자동 동기화 적용 여부는 추후 논의).

### QA에서 잡은 공통 버그: 메모 ID 타입 불일치

메모 id는 저장 시 `Date.now()` **숫자**지만 DOM `dataset`을 거치면 **문자열**이 된다. `saveMemo`/`deleteMemo`의 `===` 비교가 항상 실패해 **수정·삭제가 localStorage에 반영되지 않았다** (화면 캡슐만 갱신돼 정상처럼 보임). iOS에도 있던 버그 — 공유 저장 시 수정 전 메모가 앱에 들어가고 있었다. `String(a) === String(b)` 비교로 수정.

---

## 2026-08 · Design QA 워크플로우 (#127 / PR #128)

### 피그마 MCP px 대조 방법

1. 프레임 링크(또는 피그마에서 선택) → `get_metadata`로 노드별 x/y/width/height 추출
2. 코드의 `.padding`/`.frame` 값과 표로 대조 → 어긋난 항목만 수정
3. 색상은 `get_variable_defs`(디자인 토큰) 또는 스크린샷 픽셀 샘플링으로 확인
4. 일러스트 등 자산은 `download_assets` 2x export 후 crop → 이미지셋 추가

예시: 사이드바 행(240×36)에서 링크 수 텍스트가 우측 정렬돼 있어 호버 시 ⋮(x=210 고정)와 위치가 어긋나 보였던 것을 시안대로 좌측 정렬(x=210 시작)로 수정.

### 잡은 것들

- 사이드바 폭 290→272, 헤더 로고+토글 한 행
- "카테고리" divider가 안 보이던 원인: 스티키 헤더 스크림(48pt)이 `.frame(height: 40)` 기본 **가운데 정렬로 위로 4pt 오버플로**해 1px divider를 덮음 → `alignment: .top`으로 해결
- `.plain` 버튼은 라벨의 불투명 픽셀만 히트 영역 → 투명 배경 행은 `contentShape` 필수 ("모두 보기" 행)
- 링크 추가하기: `MacBackForwardButton` 재사용, 안내 모달(`AddLinkNoticePopover`) + "다시 보지 않기"(`@AppStorage`)
- 카테고리 수정: `AddCategoryPopover` 타이틀 파라미터화로 재사용, 중복 검사는 자기 자신 제외

---

## 2026-08 · macOS TestFlight (v1.1.0)

- 파이프라인: `tuist generate` → `fastlane macos beta version:X.Y.Z` (match appstore + installer 인증서 → 아카이브 → 업로드)
- **지뢰 1: 익스텐션-앱 버전 불일치.** 앱 익스텐션의 `CFBundleShortVersionString`은 부모 앱과 일치해야 한다. `TapTapMac` 타겟이 Tuist 기본 Info.plist(1.0/1)를 쓰고 있어 `$(MARKETING_VERSION)` 주입이 앱에는 적용되지 않았고 export가 거부됨 → 앱 타겟 `infoPlist`에 `CFBundleShortVersionString`/`CFBundleVersion` 키 명시로 해결.
- **지뢰 2: 익스텐션 프로파일에 App Groups 누락.** 번들 ID를 등록만 하고 App Groups capability를 켜지 않으면 match가 만든 프로파일에 `com.apple.security.application-groups` entitlement가 없어 export가 거부된다 (`doesn't support the ... App Group`). 해결 절차:
  1. **capability 활성화는 ASC API로 가능**: `POST /v1/bundleIdCapabilities` (`capabilityType: APP_GROUPS`). 단, 이 상태의 프로파일은 `TEAMID.*` 와일드카드만 담겨서 `group.*` 형식 그룹은 **여전히 거부**된다.
  2. **특정 그룹 연결은 API 미지원** (`/v1/appGroups` 없음) → 개발자 포털에서 식별자 → App Groups → Configure → 그룹 체크 (수동 필수).
  3. `MATCH_FORCE=true fastlane macos release`로 프로파일 재생성 → entitlement에 그룹이 명시됐는지 확인: `security cms -D -i <profile> | plutil -extract Entitlements xml1 -o - -`
- **결과**: v1.1.0 (build 1) 업로드 성공 (2026-08-07). 버전 키 수정은 PR #129.
