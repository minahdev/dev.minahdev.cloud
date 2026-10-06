---
title: "마이 페이지 아래가 통째로 안 그려지던 것 — stretch 와 무한 제약"
date: 2026-09-30 21:00:00 +0900
project: Pace
tags: [앱, Flutter, 디버깅]
summary: ListView 안의 Row 에 준 crossAxisAlignment.stretch 가 무한 높이를 요구해 레이아웃이 터졌고, 그 뒤 위젯이 전부 사라졌다. 증상은 "내용이 부족한 화면"처럼 보였다.
---

웹 Pace 의 마이 페이지를 Flutter 로 옮긴 뒤, 앱 마이 탭에 **초록 프로필 카드 하나만**
뜨고 그 아래가 비었다. 키·몸무게·BMI 요약 3칸, 기본 정보, 코치 도구, 신체·운동 습관,
로그아웃 버튼, `pace v1.0.0` 까지 — 코드에는 다 있는데 화면에는 없었다.
근거 커밋은 `9b2204d`, 파일은 `minahflutter/lib/screens/profile_screen.dart`.

## 없는 기능을 만들었다

처음엔 증상을 **"내용이 부족하다"**로 읽었다. 초록 카드만 있고 아래가 허전하니
요약 카드를 하나 만들어 채웠다. 만들고 보니 여전히 그 아래가 안 나왔고, 그제야
"덜 만든 게 아니라 안 그려지는 것"이라는 쪽으로 의심이 옮겨 갔다. 만든 카드는 되돌렸다.

되돌린 자리는 커밋에 안 남는다. 지금 파일 머리에 적힌 화면 순서는 웹과 같은 덩어리뿐이다.

```dart
// 마이 — 웹 components/mypage/my-profile.tsx 이식.
// 초록 프로필 카드 → 요약 3칸 → 기본 정보 / 코치 도구 / 운영 / 신체·운동 습관 → 로그아웃.
```

빈 화면을 "덜 만들었다"로 읽으면 **없는 기능을 만들게 된다.** 이 우회로가 이 버그에
쓴 시간의 절반이다.

## 제약은 위에서 내려오고, 크기는 아래서 올라온다

Flutter 레이아웃은 한 번의 아래위 왕복이다. 부모가 자식에게 `BoxConstraints`
(최소·최대 너비와 높이)를 내려보내고, 자식은 그 안에서 자기 `Size` 를 정해 올려보낸다.
자식은 제약을 받기만 하고 부모가 그 크기로 자리를 잡는다. 그래서 **크기를 정할 수 없는
제약이 내려오면 그 자리에서 레이아웃이 실패한다.**

`ListView` 는 스크롤 방향으로 끝이 없다. 자식에게 내려보내는 세로 제약이
`maxHeight: infinity` 다. 세로로 얼마든 길어져도 되니 스크롤이 되는 것이고,
이게 ListView 가 ListView 인 이유다.

문제의 한 줄은 그 ListView 의 두 번째 자식, `Row` 에 있었다.

```dart
Row(
  crossAxisAlignment: CrossAxisAlignment.stretch,  // 교차축 = 세로
  ...
)
```

`Row` 의 교차축은 세로다. `stretch` 는 자식에게 교차축을 꽉 채우라고 — 교차축으로
**tight 한** 제약을 준다는 뜻이다. 그 교차축 최대값이 무한이면 "무한 높이로 커져라"가 된다.
자식은 올려보낼 크기를 정할 수 없고, 레이아웃은 거기서 끝난다. 그리고 터진 것은
그 Row 하나가 아니었다. ListView 가 children 을 끝내지 못해 **그 아래 전부**가 사라졌다.
증상이 "카드 하나만 나온다"로 보인 까닭이다.

같은 파일에서 `stretch` 는 세 번 더 쓰이는데 아무 문제가 없다(`_card`, `_coachTools`,
`_adminCard` — 각각 551·948·976번째 줄). 전부 **Column** 이다. Column 의 교차축은
가로고, ListView 가 주는 가로 제약은 유한하다. 같은 한 줄이 Column 에서는 안전하고
Row 에서는 터진다. 축이 다르기 때문이다.

## 렌더 트리를 덤프하고 나서야 보였다

화면만 보고는 "안 그려졌다"와 "데이터가 없다"를 구분할 수 없었다. `debugDumpRenderTree()`
로 렌더 트리를 찍어 실제 상태를 보고서야 찾았다. 그 호출은 코드에 안 남아 있다 —
그때만 쓰고 지운 한 줄이다.

정적 검사로는 안 잡힌다는 것도 적어 둔다. 같은 커밋에서 `flutter analyze` 이슈는 0이었다.
타입도 맞고 인자도 맞다. 틀린 것은 **런타임에 내려오는 제약**뿐이다.
그리고 이 버그는 9월 30일 이식한 뒤로 내내 그 상태였다. 고친 자리에 그 사실을 적어 뒀다.

```dart
// ListView 안에서는 세로가 무한대라 stretch 만 쓰면 레이아웃이 터지고 이 아래가 전부 안 그려진다
// (09-30 이식 뒤 내내 그랬음). IntrinsicHeight 로 세 칸 높이를 맞춘다(웹 grid 와 같음).
```

## IntrinsicHeight — 웹에서 공짜였던 것

고친 방법은 `IntrinsicHeight` 로 감싸는 것이다.

```dart
Widget _stats(Profile? p, double? bmi) => IntrinsicHeight(
  child: Row(
    crossAxisAlignment: CrossAxisAlignment.stretch,
    children: [
      Expanded(child: _statCell('키', plainNum(p?.heightCm), 'cm')),
      const SizedBox(width: 10),
      Expanded(child: _statCell('몸무게', plainNum(p?.weightKg), 'kg')),
      const SizedBox(width: 10),
      Expanded(child: /* 초록 BMI 칸 */),
    ],
  ),
);
```

`IntrinsicHeight` 는 자식들에게 "내용대로면 높이가 얼마냐"를 먼저 물어, 그 중 가장 큰 값으로
Row 에 **유한한** tight 높이를 내려준다. 그러면 `stretch` 는 무한이 아닌 값을 채우라는
뜻이 되고, 세 칸 높이도 맞는다.

애초에 왜 `stretch` 였나 하면, 웹에서 그게 공짜였다.

```tsx
<div className="mt-3.5 grid grid-cols-3 gap-2.5">
```

CSS grid 는 같은 행 칸의 높이를 기본으로 맞춘다. 초록 BMI 칸에는 판정 한 줄
(`저체중`·`정상`·`과체중`·`비만`)이 더 붙어 더 높은데, 웹에서는 테두리 두 칸이 알아서
따라 높아졌다. 그 공짜를 Flutter 로 그대로 옮기려다 Row + stretch 를 쓴 것이다.
치수를 웹에서 뽑아 맞추는 작업이었으니 당연한 선택이었고, 당연하게 쓸 수 없는 한 줄이었다.

그리고 `IntrinsicHeight` 는 공짜가 아니다. 자식을 재는 패스가 한 번 더 늘고(내용 높이 질의 →
본 레이아웃), 중첩하면 그만큼 곱으로 늘어난다. 여기서는 칸 셋짜리 한 줄이라 받아들였다.
높이를 숫자로 박으면 재는 패스는 없어지지만 글자 크기나 판정 문구가 바뀌면 다시 깨진다.
긴 스크롤 목록의 매 항목에 쓸 물건은 아니다.

## 못 한 것

회귀를 막아 줄 테스트는 못 붙였다. `minahflutter/test/` 에는 `widget_test.dart` 하나가
있는데 `flutter create` 가 만들어 준 카운터 스모크 테스트 그대로다 —
`find.byIcon(Icons.add)` 를 찾는, Pace 화면과 아무 상관 없는 테스트다.
이번 검증은 `flutter analyze` 이슈 0, 백엔드 `pytest` 19개 통과, 웹 eslint·tsc 통과였고
그 중 어느 것도 이 버그를 잡아 주지 않는다. "그려지는지"를 보는 테스트는 위젯 테스트인데
그게 없다.

## 남는 교훈

**화면이 비면 "덜 만들었나"보다 "안 그려졌나"를 먼저 본다.** Flutter 의 레이아웃 실패는
그 위젯만 조용히 빠지는 게 아니라 **같은 목록의 뒤쪽을 통째로 지운다.** 그래서 증상이
기능 누락처럼 보이고, 기능 누락으로 읽으면 없는 기능을 만들게 된다.

**`stretch` 를 쓸 때는 교차축에 내려오는 제약을 본다.** Column 의 교차축(가로)은 보통 유한하고,
Row 의 교차축(세로)은 스크롤 안에서 무한하다. 같은 속성이 축에 따라 안전하거나 터진다.

**웹에서 공짜인 배치는 Flutter 에서 값이 붙는다.** CSS grid 의 행 높이 맞춤처럼 브라우저가
기본으로 해 주던 것은, 옮길 때마다 Flutter 의 무엇으로 바꿀지 — 그리고 그 비용을 낼지 —
정해야 한다. 픽셀을 맞추는 이식일수록 그 기본값들이 조용히 숙제로 남는다.
