---
title: "웹과 앱을 같은 타일로 — 가짜 숫자는 옮기지 않았다"
date: 2026-11-28 21:00:00 +0900
project: Pace
tags: [프론트, 앱, 디버깅]
summary: 하루 동안 웹 홈·훈련·레슨·커뮤니티를 타일로 바꾸고 앱 홈과 로그인·가입까지 옮겼다. 옮기다 보니 홈에는 넉 달째 그대로인 가짜 숫자가 있었고, 추천 칸은 자기가 보낸 요청을 스스로 취소하고 있었다. 앱은 웹 가입을 부를 수도 없었다.
---

11월 28일 하루 동안 Pace 웹의 홈·훈련·레슨·커뮤니티를 타일 모양으로 바꿨다(PR #13).
같은 날 앱 홈과 로그인·가입도 같은 모양으로 옮겼다(PR #14).
근거 커밋은 웹 `3b9547b` · `d2fa2ad`, 서버 `4d231de`, 앱 `3338f33` · `1180e27` 이다.

화면을 바꾼 이야기는 짧게 하고, 바꾸면서 드러난 세 가지를 주로 적는다.
홈의 가짜 숫자, 스스로 취소하던 추천 요청, 앱이 부를 수 없던 가입이다.

## 타일 하나의 규칙

휴대폰은 2칸, PC 는 4칸 격자다. 큰 초록 칸이 주인공이고 맥박선 무늬가 깔린다.
비어 있는 항목은 점선 칸, 고른 칩은 짙은 초록, 보조 버튼은 검정이다. 색은 원래 쓰던 Pace 색 그대로다.

앱 홈은 웹 홈과 같은 순서, 같은 문구로 만들었다. 오늘의 추천, 오늘 기분, 이번 주, 오늘 기록,
다음 레슨, 최근 운동, 오늘 움직인 사람 순이다. 타일·나란히 두 칸·큰 숫자·맥박선 같은 조각은
`widgets/bento.dart` 에 모았다. 아바타 색은 웹 `avatarColor` 와 같은 규칙을 `theme.avatarColor` 로 옮겼다.

## 가짜 숫자를 뺐다

옛 홈에는 "오늘 몸 상태" 카드가 있었다. 머리에는 작은 글씨로 "워치 미연동"이라고 적혀 있었고,
안에는 숫자가 박혀 있었다.

```tsx
// ── 3. 몸 상태 (워치 미연동 — 더미) ─────────────────────────────
const CONDITION_SCORE = 82
// …
<StatRow Icon={HeartPulse} label="안정시 심박" value="62 bpm" />
<StatRow Icon={Moon} label="수면" value="7시간 12분" />
<StatRow Icon={Flame} label="어제 운동" value="45분" />
```

누가 들어와도 컨디션 82, 심박 62, 수면 7시간 12분이었다. "최근 운동" 카드도 같았다.
`RECENT` 배열에 "어제 · 상체 + 등 루틴 · 45분", "8월 1일 · 가벼운 러닝", "7월 31일 · 전신 스트레칭"이
들어 있었다. 8월 1일과 7월 31일은 넉 달 내내 '최근'이었다.

더 신경 쓰인 건 추천 칸이었다. AI 추천 위에 기분 칩과 함께 "컨디션 82", "수면 7h 12m" 칩이 붙어 있었다.
그런데 추천을 만드는 `buildRecommendation` 이 받는 값은 기분, 오늘 쓴 글, 프로필 셋뿐이다.
화면은 추천이 컨디션과 수면을 보고 골랐다고 말하고 있었지만, 추천은 그 숫자를 본 적이 없다.

세 가지 모두 8월 4일 홈을 처음 만든 커밋(`63a5d58`)에서 왔다. 이번에 이렇게 바꿨다.

- 몸 상태 카드와 컨디션·수면 칩은 뺐다. 웹에는 워치가 없으니 넣을 진짜 값이 없다.
- 최근 운동은 실제 훈련 기록에서 읽는다.
- 다음 레슨은 코치에게 입장 코드를 받은 회원만 읽는다. 코치와 관리자는 레슨이 회원별이라 홈에서 보여 주지 않는다.

앱은 반대로 했다. 앱 홈에는 "오늘 걸음 | 어젯밤 수면" 칸을 **남겼다.** 걸음은 폰 걸음 센서,
수면은 Health Connect 에서 오는 진짜 값이기 때문이다. 워치 자료가 없으면 수면은 눌러서 직접 넣는다.
칸 아래에는 "워치 기록이에요"와 "직접 넣은 기록이에요" 중 하나를 띄워서, 숫자가 어디서 왔는지 보이게 했다.
옛 "어제 운동" 줄은 최근 운동 칸과 겹쳐서 뺐다.

웹과 앱을 "같게" 만드는 날이었는데, 이 칸만은 일부러 다르게 뒀다. 같아야 하는 건 모양이 아니라
숫자의 출처라고 봤다. 웹에서 뺀 이유와 앱에 남긴 이유가 같다.

## 추천 칸이 '고르는 중…'에서 멈췄다

같은 날 고친 버그다(`3b9547b`). 오늘 기분을 이미 남긴 사람이 홈에 다시 오면
추천 칸이 "오늘 운동을 고르는 중…"에서 넘어가지 않았다.

추천을 부르는 effect 는 이렇게 생겼었다.

```tsx
useEffect(() => {
  if (!ready || !mood || recommendation || recommendationLoading) return
  let cancelled = false
  setRecommendationLoading(true)
  void buildRecommendation({ mood, story, profile }).then((next) => {
    if (cancelled) return
    setRecommendation(next)
    setRecommendationLoading(false)
  })
  return () => {
    cancelled = true
  }
}, [ready, mood, story, profile, recommendation, recommendationLoading])
```

effect 가 스스로 켜는 `recommendationLoading` 이 deps 에 들어 있다. 그래서 이렇게 흘러간다.

| 순서 | 일어난 일 | loading | cancelled |
|---|---|---|---|
| 1 | 오늘 기록을 읽어 `mood` 가 채워진다 → effect 가 로딩을 켜고 요청을 보낸다 | true | false |
| 2 | 로딩이 바뀌었으니 다시 그린다 → 앞 effect 의 정리 함수가 돈다 | true | **true** |
| 3 | effect 가 다시 돈다 → 로딩이 true 라 바로 돌아간다 | true | – |
| 4 | 1번의 요청이 도착한다 → `cancelled` 라 버린다 | **true 그대로** | true |

로딩을 끄는 줄이 `cancelled` 검사 뒤에 있어서, 로딩은 영영 켜진 채로 남는다.
늦게 도착한 `profile` 이 deps 를 바꿔도 2~4번이 똑같이 반복된다.

처음 체크인하는 길은 멀쩡했다. 그 길은 effect 가 아니라 제출 함수 안에서 `buildRecommendation` 을
바로 부르기 때문이다. 멈추는 건 "이미 기록하고 다시 들어온" 길뿐이었다. 이 effect 도 8월 4일
`63a5d58` 부터 이 모양이었다.

고친 건 "이번 방문에 한 번만 부른다"를 ref 로 들고 있는 것이다.

```tsx
const requestedRef = useRef(false)

useEffect(() => {
  if (!ready || !mood || recommendation || requestedRef.current) return
  requestedRef.current = true
  setRecommendationLoading(true)
  void buildRecommendation({ mood, story, profile }).then((next) => {
    setRecommendation(next)
    setRecommendationLoading(false)
  })
}, [ready, mood, story, profile, recommendation])
```

ref 는 바뀌어도 다시 그리지 않으므로 effect 를 다시 돌리지 않는다. 체크인 제출 함수도
요청 전에 `requestedRef.current = true` 를 켜서, 두 길이 겹쳐 두 번 부르지 않게 했다.

## 커뮤니티의 React #418

커뮤니티 피드는 로그인한 아이디를 렌더 중에 바로 읽고 있었다.

```tsx
const loggedInId = getLoggedInUserId()   // localStorage
```

서버에는 localStorage 가 없어서 서버가 그린 HTML 은 "비로그인"이고, 브라우저는 "로그인"으로 그린다.
둘이 달라서 하이드레이션 불일치(React #418)가 나고, React 는 화면 전체를 다시 그린다.
첫 그림은 서버와 같은 "비로그인"으로 맞추고, 붙은 뒤에 실제 값으로 바꾸게 했다.

```tsx
const loggedInId = useSyncExternalStore(noopSubscribe, getLoggedInUserId, () => null)
```

세 번째 인자가 서버와 하이드레이션 때 쓰는 값이다.

## 앱으로 옮기며 걸린 것

**큰 글자는 Impeller 가 못 그렸다.** 로그인 인트로는 웹과 같은 시간표다. '오늘의 페이스' 숫자가
굴러가다 멈추고, 그 초록이 `p` 글자 속이었다는 듯 카메라가 빠지며 로그인 화면이 된다.
카메라가 빠지기 전에는 화면이 `p` 기둥 속에 꽉 차도록 `pace` 글자를 수십 배로 키운 상태다.
그 크기로 글자를 그리면 Impeller 가 글자를 그리지 못했다. 커밋에는 "atlas 오류"라고만 적어 뒀다.
그래서 확대 중에는 글자를 그림으로 한 번 그려 두고 그 그림을 키운다.

```dart
// 확대 중: 미리 그린 그림을 키운다. 그림이 흐려지는 큰 배율에서도 기둥 가장자리는
// 또렷하도록 p 기둥(곧은 세로 획)은 사각형으로 한 번 더 그린다.
canvas.drawImageRect(
  img,
  Offset.zero & Size(img.width.toDouble(), img.height.toDouble()),
  dst,
  Paint()..filterQuality = FilterQuality.medium,
);
if (zoom > 2) {
  canvas.drawRect(
    Rect.fromLTRB(g.stemLeft, g.stemTop, g.stemRight, g.stemBottom),
    Paint()..color = PaceColors.green,
  );
}
```

그림을 그만큼 키우면 가장자리가 뭉개진다. 그런데 화면을 덮는 건 결국 `p` 의 세로 기둥이고,
기둥은 곧은 사각형이라 그냥 사각형으로 덧그리면 된다. 기둥의 위치는 `p` 를 그림으로 그려
x-높이 가운데 줄에서 처음 만나는 잉크 구간으로 잰다. 웹 `stemOf` 와 같은 방법이다.

**웹에 있고 앱에 없는 것.** 네이버 로그인은 뺐다. 앱 SDK 도, 모바일 라우트도 없다.
[지난 글](/2026/11/25/browse-stuck-on-login/)의 "로그인 없이 먼저 둘러보기"도 뺐다.
앱에는 둘러볼 화면이 없다. 예전 앱 인트로·시작 화면(`intro_screen.dart` 630줄,
`onboarding_screen.dart` 795줄)은 지웠다.

## 앱은 웹 가입을 부를 수 없었다

앱 안에서 가입하려니 부를 곳이 없었다. 웹의 `/signup` 과 `/signup/check-userid` 는 문서 게이트
(Basic Auth) 뒤에 있다. 웹은 BFF 가 Basic Auth 를 붙여 부르지만 앱에는 그 비밀번호가 없다.
[9월에 앱을 만들 때](/2026/09/30/native-not-webview/) `/api/mobile` 을 따로 연 것과 같은 사정이다.

그래서 앱 인증 라우터 `/api/mobile/auth` 에 두 개를 더했다(`4d231de`).

- `GET /check-userid?userId=` — 웹과 같은 판정, 같은 문구를 돌려준다. SNS 로그인 아이디 자리(`google_` 등)는 막는다.
- `POST /signup` — 웹과 같은 `SignupInteractor` 로 가입하고, 곧바로 모바일 토큰 한 쌍을 준다.

```python
async def signup_with_password(db, user_id, password, email, nickname, device_id) -> TokenPair:
    """웹 `/signup` 과 같은 유스케이스로 가입하고, 바로 로그인한 토큰쌍을 준다.

    가입은 항상 user — 코치·admin 승격은 서버 권위로만(요청으로 자가부여 불가)."""
    try:
        await SignupInteractor(repository=SignupPgRepository(session=db)).save_user(
            UserSchema(userId=user_id, password=password, email=email, nickname=nickname, role="user")
        )
    except ValueError as exc:
        # 소셜 로그인 아이디 자리(google_·kakao_·naver_) 등 — 유스케이스가 거절한 아이디
        raise MobileAuthError(str(exc)) from exc
    except IntegrityError as exc:
        await db.rollback()
        raise SignupConflictError("이미 사용 중인 아이디 또는 이메일입니다.") from exc
    return await login_with_password(db, user_id, password, device_id)
```

라우터는 `MobileAuthError` 를 400 으로, `SignupConflictError` 를 409 로 바꾼다.
(매개변수의 타입 표기는 글에서 줄였다.)

토큰은 기존 `login_with_password` 를 그대로 거쳐서 받는다. 이 함수는 역할을
`resolve_role(..., email_verified=False)` 로 정한다. 그래서 [10월 글](/2026/10/31/who-is-asking/)의
규칙대로, 앱에서 비밀번호로 가입한 계정도 관리자가 될 수 없다. 11/25 에 웹 가입이 바로 로그인되게
고친 것과 같은 모양을 앱에도 준 셈이다.

비밀번호 규칙은 한곳으로 모았다. 웹 `SignupRequest` 의 검사 함수 안에 있던 규칙(허용 문자,
영어 소문자 1자 이상, 특수문자 1자 이상)을 `signup_interactor.check_password_rule` 로 옮기고,
웹과 앱의 요청 모델이 같이 부른다. 규칙 자체는 바꾸지 않았다.

서버가 거절할 때 앱이 보여 주는 문구도 손봤다. 입력 검사(422)의 `msg` 는 우리가 쓴 한국어 문구일 때도 있고,
Pydantic 의 영어 기본 문구일 때도 있다.

```dart
if (msg is String && RegExp('[가-힣]').hasMatch(msg)) {
  return msg.replaceFirst('Value error, ', '');
}
return '입력한 내용을 다시 확인해 주세요.';
```

한글이 섞여 있으면 우리가 쓴 문구이니 그대로 보여 준다. 이때 Pydantic 이 앞에 붙이는 `Value error, ` 만 뗀다.
영어면 일반 안내로 바꾼다. 11/25 에 웹에서 겪은 "영어 오류 문구"가 앱에서 반복되지 않게 하려는 것이다.

테스트는 4개를 더했다. 가입 성공(해시 저장·user·토큰), SNS 아이디 거절, 중복이면 롤백 후 409용 오류,
아이디 확인 문구다. users 테스트 88개가 통과했고 `lint-imports` 계약 5개는 그대로다.
백엔드 컨테이너는 이 코드로 다시 띄웠다.

## 남는 교훈

**가짜 숫자는 자리 표시가 아니라 주장이다.** "워치 미연동"은 작은 회색 글씨였고 82 는 큰 숫자였다.
보는 사람은 큰 쪽을 읽는다. AI 추천 옆의 "컨디션 82" 칩은 추천이 그 값을 봤다고 말하는 것과 같았다.
아직 채울 값이 없는 칸은 숫자를 지어 넣지 말고 빈 칸(점선)으로 두는 게 맞다.

**effect 가 스스로 바꾸는 상태를 deps 에 넣고 정리 함수로 취소하면, effect 는 자기 요청을 취소한다.**
effect 가 읽는 값을 모두 deps 에 넣으라는 lint 규칙(`react-hooks/exhaustive-deps`)을 따르면 자연스럽게 이 모양이 된다.
"한 번만"은 상태가 아니라 ref 로 들고 있어야 한다.

**규칙의 사본이 하나 줄고 하나 늘었다.** 비밀번호의 문자 규칙은 한곳에 모였다. 하지만 "6~16자"는
이제 서버의 웹·앱 요청 모델 두 곳, 웹 가입 화면, 앱 가입 화면까지 네 곳에 있다. 앱 화면에는
"서버 SignupRequest 의 password 길이(6~16)와 같아야 한다"고 출처를 적었지만, 한쪽이 바뀔 때
나머지를 알려 줄 장치는 여전히 없다.

## 못 한 것

- **가입 뒤 10단계 설문이 앱에 없다.** 웹은 가입하면 `/mypage/setup` 으로 가는데, 앱은 바로 홈으로 간다.
- **추천이 프로필 없이 만들어질 수 있다.** 홈은 프로필과 오늘 기록을 동시에 읽고, 기록이 오면 추천을 부른다.
  이제 추천은 한 번만 부르므로, 프로필이 기록보다 늦게 오면 그 추천은 "프로필 정보 없음"으로 만들어지고
  다시 만들지 않는다. 프로필에는 건강 특이사항도 들어 있다.
- **추천을 기다리는 문구는 아직 "기분과 컨디션을 함께 보고 있어요"다.** 컨디션 숫자는 뺐으니 이 문구도
  추천이 실제로 보는 것(기분, 오늘 쓴 글, 프로필)에 맞춰 고쳐야 한다.

**12월 1일 덧붙임.** 위 목록의 뒤 두 가지는 고쳤다(`3add173` · `d8a4be9`).

- 홈은 프로필 요청을 ref 에 들고 있다가, 그 요청이 끝난 뒤에 추천을 만든다. 다시 들어온 경우와
  체크인 직후 모두 같다. 프로필 요청이 실패하면 프로필 없이 이어 간다. 체크인 화면을 띄울지는
  여전히 오늘 기록만 보고 정하므로, 프로필을 기다리느라 첫 화면이 늦어지지는 않는다.
- 기다리는 문구는 웹과 앱 모두 "기분과 일기, 프로필을 함께 보고 있어요."로 바꿨다.

앱은 처음부터 이 순서 문제가 없었다. 앱 홈은 프로필과 오늘 기록을 함께 받은 뒤에 추천을 부르고,
추천도 서버가 프로필을 직접 읽어서 만든다. 웹 수정은 eslint·tsc 만 통과시켰고,
브라우저에서 프로필이 늦게 오는 경우를 만들어 눌러 보지는 않았다.
