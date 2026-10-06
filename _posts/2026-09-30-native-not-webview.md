---
title: "WebView 로 감싸지 않고 다시 그렸다 — 치수는 눈대중이 아니라 실측이다"
date: 2026-09-30 21:00:00 +0900
project: Pace
tags: [앱, Flutter, 백엔드]
summary: 웹이 이미 도는데 45파일 24,912줄을 들여 Flutter 로 다시 그렸다. 결정을 가른 건 디자인이 아니라 센서와 인증이었고, 치수는 웹을 390px 폭에서 뽑아서 옮겼다.
---

`pace.minahdev.cloud` 는 이미 Next.js 로 돌고 있었다. 안드로이드 앱을 내려면
그 주소를 WebView 로 감싸는 길이 제일 짧다. 그 길을 안 골랐다.
근거 커밋은 `9b2204d`(45파일 +24,912) 와 `c1236d0`(32파일 +1,507) 다.

## WebView 를 감싸지 않은 까닭

이유는 두 개였고, 둘 다 화면 품질이 아니었다.

하나는 **센서**다. 앱의 홈 카드가 보여줄 값이 Health Connect 의 걸음·수면·안정시 심박과
폰 걸음 센서다. 매니페스트에 들어간 권한이 그 목록 그대로다.

```xml
<uses-permission android:name="android.permission.health.READ_STEPS"/>
<uses-permission android:name="android.permission.health.READ_SLEEP"/>
<uses-permission android:name="android.permission.health.READ_HEART_RATE"/>
<uses-permission android:name="android.permission.health.READ_RESTING_HEART_RATE"/>
<uses-permission android:name="android.permission.health.READ_EXERCISE"/>
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION"/>
```

웹 화면에는 이 값을 넣을 자리가 없다. WebView 를 쓰면 네이티브에서 읽어
웹으로 밀어 넣는 다리를 따로 만들어야 하고, 그 다리가 곧 두 번째 구현이 된다.

다른 하나는 **인증**이다. 웹은 Next BFF 가 Basic Auth 로 백엔드를 부르고 브라우저는
세션 쿠키를 쓴다. 앱에는 둘 다 없다. `/api/mobile/inbody` 라우터 docstring 이
그 사정을 그대로 적어 뒀다.

> 웹 라우트(today_story_router·train_log_router)는 Vercel BFF 가 userId 를 넘겨주는
> 구조라 앱에 그대로 열면 userId 만 바꿔 남의 기록을 읽을 수 있다.

즉 WebView 로 감싸도 서버 쪽은 어차피 새로 열어야 했다. 앱이 가져가야 할 일이
UI 복붙이 아니라 신원 모델이었다는 뜻이다.

작업 기록에는 제스처·스크롤·키보드·오프라인 같은 WebView 의 대가도 적혀 있는데,
그건 이 저장소에서 확인되는 근거가 아니다 — 측정한 게 아니라 통념이다.
실제로 결정을 가른 것은 위 둘이다.

## 치수는 눈대중이 아니라 390px 실측이다

"웹과 똑같이"를 눈으로 맞추면 화면마다 2~3px 씩 어긋나고, 그게 쌓이면 다른 앱이 된다.
그래서 웹 화면을 390x844 로 띄워 렌더된 값을 뽑고, 그 숫자를 Flutter 로 옮겼다.
커밋에 남은 증거는 그 **값과 출처 주석**이다. `login_screen.dart` 머리말이 대표적이다.

```dart
/// 치수·색은 pace.minahdev.cloud/login 을 390px 폭에서 실측한 값이다
/// (shadcn 회색 토큰이라 pace 팔레트와 다르다). 성공하면 `true` 로 pop 한다.
```

색은 두 묶음으로 갈라 뒀다. `theme.dart` 의 `PaceColors` 는 웹 `globals.css` 의
`--color-pace-*` 와 같은 값이고, 웹 컴포넌트가 리터럴로 박아 둔 색은 "리터럴" 묶음에
같은 이름으로 따로 둔다 — `navBorder`, `bellIcon`, `chevron`, `sheetBlock` 같은 것들이다.
로그인·레슨 화면은 웹이 shadcn 토큰을 쓰므로 pace 팔레트가 아니라 그 화면의
렌더 값(`--background`, `--border`, `--muted-foreground` …)을 파일 안에 따로 적었다.
서체는 웹과 같은 Pretendard 정적 OTF 5웨이트를 `pubspec.yaml` 에 묶었다.

가장 손이 많이 간 건 하단 탭의 돌출 홈 버튼이다. 웹은 `-mt-[22px]` 한 줄인데,
Flutter 에는 "흐름에서 차지하는 높이"와 "그려지는 높이"를 따로 주는 문법이 없다.

```dart
// 웹 -mt-[22px]: 52px 원이 바 위로 22px 넘어간다. 흐름에서는 30px 만 차지한다.
SizedBox(
  height: 30,
  child: OverflowBox(
    maxHeight: 52,
    alignment: Alignment.bottomCenter,
    child: Container(width: 52, height: 52, /* … */),
  ),
),
```

같은 방식으로 탭 슬롯의 `flex-1 max-w-[104px]` 는 `Expanded` + `ConstrainedBox(maxWidth: 104)`,
프로필 시트의 `overflow-y-auto` 는 높이 88% 를 넘길 때 스크롤로 받는 것까지 옮겼다.
로고의 심전도 선은 이미지로 넣지 않고 웹 SVG 의 `viewBox 0 0 46 24` 좌표 7개와
`stroke 3.2` 를 `CustomPainter` 로 다시 그렸다 — 그릴 크기를 46 으로 나눈 비율만 곱한다.

**치수만 옮긴 게 아니다.** 체크인 기분 선택지 8개는 웹 `MOOD_OPTIONS` 와 같은 문자열·같은 순서다
(서버가 그 문자열을 그대로 저장하므로 순서를 바꾸면 데이터가 틀어진다).
아이콘도 웹과 같은 lucide 이름, 날짜 문구도 웹 `todayLabel()` 과 같은 "9월 29일 화요일" 형식이다.

한 가지 밝혀 둘 것이 있다. 값을 뽑는 데 쓴 스크립트(puppeteer)는 **저장소에 없다.**
커밋에 남은 것은 뽑아낸 숫자와 "실측" 주석뿐이라, 다음에 웹이 바뀌면 같은 작업을
처음부터 다시 하게 된다. 스크립트를 커밋해 두지 않은 건 이 작업의 빈 구멍이다.

## 앱은 웹 라우트를 쓸 수 없다 — `/api/mobile` 을 따로 열었다

백엔드 쪽(`c1236d0`)은 use case 를 그대로 재사용하고 입구만 하나 더 냈다.
문서 게이트 미들웨어가 `/api/mobile/` 로 시작하는 요청을 Basic Auth 없이 통과시키고,
대신 라우터가 모바일 Bearer 토큰을 검증한다.

```python
# 모바일 앱은 Basic Auth·세션 쿠키가 없다. 자체 Bearer 토큰으로 라우터에서 인증한다.
if request.url.path.startswith("/api/mobile/"):
    return await call_next(request)
```

토큰 검증은 `core/matrix/dependencies.py` 에 모았다. `get_current_mobile_user` 는
쿠키를 보지 않고 Bearer 만 받고, 웹 토큰과 서명 키가 달라 둘은 서로 통과하지 못한다.
"누구의 기록인가"는 `get_mobile_user_id`(토큰의 `sub`)가 정하고 — 요청 본문의 userId 를
절대 믿지 않는다 — 코치·관리자 전용 라우트는 토큰의 `roles` 를 보는 `MobileRoleChecker` 로 막는다.
날씨·채팅처럼 웹과 완전히 같은 핸들러는 다시 쓰지 않고 `app.add_api_route` 로
`/api/mobile` 아래에 한 번 더 걸면서 `dependencies=[Depends(get_current_mobile_user)]` 만 얹었다.

앱 쪽 `PaceApi._send` 는 모든 요청에 `Bearer` 와 `X-Device-Id` 를 붙이고, 401 이면
refresh 로 한 번 갱신해 같은 요청을 다시 보낸다. 여러 요청이 동시에 401 을 받아도
갱신은 한 번만 돌게 `Future` 하나를 공유한다.

예외를 하나 뚫었다. `/uploads/*` 는 게이트에서 열어 뒀다. 앱의 이미지 로더가
Basic Auth 헤더를 못 붙이기 때문이다. 파일명이 UUID 라서 추측으로는 못 찾고,
웹은 여전히 BFF 프록시로 읽는다. 공개로 연 건 이 경로 하나뿐이다.

로그인 교환 요청에만 재시도를 붙였다. 와이파이↔셀룰러 전환 때 서버는 200 을 줬는데
앱이 못 받은 일이 실제로 있었고, 토큰 발급은 여러 번 해도 무해하다. 네트워크 실패에
한해 1초 쉬고 한 번 더 보내는 것으로 끝낸다(`attempts = 2`).

## 빌드에서 걸린 것들

화면보다 빌드에서 더 막혔다.

- **`permission_handler` 를 `12.0.1` 로 못 박았다.** 캐럿을 뺀 고정이다.
  13 이 `compileSdk 37` 을 요구해서 올리지 못했는데, 이 사정은 커밋에 주석으로
  남기지 않아 지금 코드에는 핀만 보인다.
- **`minSdk` 를 26 으로 올렸다.** `flutter.minSdkVersion` 을 쓰던 자리를 숫자로 바꿨다.

  ```kotlin
  // Health Connect(걸음·수면)가 Android 8(26)+ 이고 health 플러그인도 26 을 요구한다.
  minSdk = 26
  ```

- **`MainActivity` 를 `FlutterActivity` → `FlutterFragmentActivity` 로 바꿨다.**
  health 플러그인이 권한 창을 `registerForActivityResult` 로 띄우기 때문이다.
  이걸 모르면 권한 창에서 바로 죽는데, 원인이 화면 코드 어디에도 없다.
- 권한 창의 "개인정보 처리방침" 링크를 받는 인텐트 필터와, Android 14+ 심사에서
  요구하는 `ViewPermissionUsageActivity` 별칭도 매니페스트에 같이 넣었다.
- **못 붙인 것 하나.** 함수 길이·복잡도를 수치로 강제하려고 `dart_code_metrics` 를
  넣으려 했는데 `analyzer_plugin` 버전이 `custom_lint` 0.7.x 와 영구 충돌해서
  `pub get` 자체가 실패한다(그 패키지는 개발도 멈췄다). 하네스는 `custom_lint` 만 남겼고
  수치 강제는 포기했다.

비밀값(카카오 앱 키, 구글 클라이언트 ID)은 코드에 넣지 않고 `key.properties` 와
`--dart-define` 으로만 주입한다. 서버 주소도 `String.fromEnvironment('PACE_API_BASE')` 라
빌드할 때 넣는다.

검증은 `flutter analyze` 이슈 0, 백엔드 `pytest` 19개 통과, `lint-imports` contract 5개 유지다.

## 남는 교훈

**"웹과 똑같이"는 치수 얘기가 아니다.** 선택지 문자열, 그 순서, 날짜 문구,
실패했을 때 어디로 가는지까지 같아야 같은 앱이다. 치수는 뽑아서 옮기면 되지만
나머지는 웹 코드를 읽어야 나온다.

**옮긴 값에는 출처를 적어 둬야 한다.** `-mt-[22px]`, `max-w-[104px]`, `--muted-foreground`
같은 원본 표기를 주석에 남긴 덕에 어느 숫자가 웹에서 온 것이고 어느 것이 Flutter 사정인지
구분이 된다. 숫자만 남으면 반년 뒤에는 전부 눈대중과 같아진다.

**그리고 값을 뽑은 도구를 커밋했어야 했다.** 실측은 한 번 하면 끝나는 일이 아니라
웹이 바뀔 때마다 다시 하는 일인데, 이번엔 결과만 남겼다.

마지막으로, 플랫폼을 하나 더 늘리는 비용은 화면 수가 아니라 **신원 모델 수**로 센다.
이번에 들인 24,912줄 중에 정말 어려웠던 쪽은 UI 가 아니라
"이 요청이 누구인가"를 웹과 다른 방식으로 다시 세운 1,507줄이었다.
