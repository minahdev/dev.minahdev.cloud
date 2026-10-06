---
title: "걸음 수가 삼성헬스와 다르던 것 — Health Connect 는 남이 올린 것만 읽는다"
date: 2026-10-01 21:00:00 +0900
project: Pace
tags: [앱, Flutter, 디버깅]
summary: Health Connect 는 센서가 아니라 저장소다. 실시간 숫자는 폰 걸음 센서로 세고, 앱 켜기 전 걸음은 Health Connect 합계로 기준점만 올렸다.
---

Pace 앱 홈의 「오늘 몸 상태」 카드는 오늘 걸음·어젯밤 수면·안정시 심박을 보여 준다.
웹에는 없고 앱에만 있는 카드다. 근거 커밋은 `9b2204d`
(`minahflutter/lib/health_connect.dart`, `step_counter.dart`).

## 증상 둘 — 숫자가 틀리고, 움직이지 않았다

실기기에 올려 보니 두 가지가 동시에 틀렸다. 걸음 수가 **삼성헬스 화면과 달랐고**,
걸어도 **바로 올라가지 않았다.** 증상은 둘인데 원인은 하나였다. 숫자가 오는 경로다.

`health_connect.dart` 맨 위에 그 경로를 적어 뒀다.

```
// 경로: 폰 만보계 / 갤럭시 워치 → 삼성헬스 → Health Connect → 여기. 앱은 읽기만 한다.
```

Health Connect 는 측정하지 않는다. **다른 앱이 올려 준 기록을 보관하는 저장소**다.
언제 올릴지는 삼성헬스가 정하고, 앱은 그 시점을 당길 수 없다. 그래서 값이 밀리고,
밀린 값은 삼성헬스 자기 화면과 다르게 보인다. 이름이 "Health Connect" 라서
"건강 데이터는 여기 다 있다"고 생각한 것이 출발점의 오해였다.

## 센서로 세고, Health Connect 로 기준점만 올린다

실시간은 폰 걸음 센서(`pedometer`)에서 가져온다. 센서는 걷는 즉시 올라간다.
그런데 센서가 주는 값은 "부팅 후 누적 걸음"이라 그대로 오늘 걸음이 아니다.
그래서 `step_counter.dart` 는 기준점 둘(`sensorBase`, `todayBase`)을 폰에 저장하고
`todayBase + (지금 센서값 - sensorBase)` 를 오늘 걸음으로 본다.

문제는 **앱을 켜기 전에 걸은 걸음**이다. 센서 구독은 앱이 살아 있는 동안만 들어오므로,
센서만 쓰면 아침에 걸은 몇 천 보가 0 부터 다시 시작한다. 반대로 Health Connect 만 쓰면
숫자는 맞지만 실시간이 안 된다. 그래서 둘을 합쳤다 —
Health Connect 의 오늘 합(`getTotalStepsInInterval(midnight, t)`)을 `seed()` 로 넣고,
그 값이 센서로 센 값보다 크면 그만큼 기준점을 **올린다.**

```dart
void _recompute() {
  final sensorNow = _sensorNow;
  if (sensorNow == null) return;
  var live = _todayBase + (sensorNow - _sensorBase);
  if (_seed > live) {
    _todayBase += _seed - live;
    live = _seed;
  }
  _lastLive = live;
  unawaited(_persist());
  onChange(live);
}
```

올리기만 하고 **내리지는 않는다.** Health Connect 쪽이 늦게 따라오는 경우가 많은데,
작은 값을 그대로 반영하면 화면의 걸음 수가 뒤로 간다. 홈은 30초마다
(`_healthRefresh`) 다시 읽어 `seed()` 를 계속 넣으므로, 앱을 켜 둔 채 걸으면
센서가 끌고 가고 Health Connect 가 뒤에서 바닥을 받친다.

경계 둘도 따로 처리했다. 날짜가 바뀌면 그 시점 센서값을 새 `sensorBase` 로 잡고
오늘을 0 에서 시작한다. 재부팅으로 누적값이 줄어들면(`event.steps < _sensorBase`)
지금까지 센 걸음(`_lastLive`)을 `todayBase` 로 옮기고 기준점만 다시 잡는다 —
그러지 않으면 재부팅 때 음수가 나온다.

권한을 거절해도 카드는 산다. `StepCounter.start()` 는
`Permission.activityRecognition` 이 거절되면 구독하지 않고 false 를 돌려주고,
홈은 `_liveSteps ?? _health.steps` 로 Health Connect 값만 쓴다. 실시간은 포기하고
숫자는 보여 주는 쪽을 골랐다.

목표치는 폰에만 둔다. 하루 걸음 목표(`HealthPrefs`, 기본 10000보)는 서버 프로필에 없는
항목이라 `SharedPreferences` 에 저장하고 마이 화면에서 고친다. 걸음·수면·심박 중
백엔드로 올라가는 값은 하나도 없다 — `pace_api.dart` 에 그런 호출이 없다.

## 들어온 것 넷, 그리고 "어제 운동"

Health Connect 에서 읽는 것은 걸음·수면·안정시 심박·어제 운동 넷이다.
`HealthService.read()` 는 네 항목을 **각각 try 로 감싼다.** 하나가 실패해도 나머지는
채워지게 하려고 그렇게 했다. 쓰기 권한은 요청하지 않는다.

- **수면** — 어젯밤을 자정 -6시간(어제 18시)부터로 잡고 그 뒤 `SLEEP_SESSION` 을 합친다.
  워치가 없으면 비니까 직접 입력(`HealthPrefs.manualSleep`, 일자별로 폰에 저장)을 뒀다.
  Health Connect 값이 들어오면 그게 우선이다(`_health.sleep ?? _manualSleep`).
- **안정시 심박** — 삼성헬스가 `RESTING_HEART_RATE` 를 따로 주지 않는 경우가 있어,
  없으면 오늘 `HEART_RATE` 중 최저값으로 대신한다.
- **어제 운동** — 어제 00:00~오늘 00:00 의 `WORKOUT` 세션 합. 종류는 우리말로 바꾸고
  여러 개면 "러닝 외 1" 로 적는다.

그 "어제 운동"이 실기기에서 계속 비어 있었다. 시간 범위를 의심해 두 번 읽고,
권한도 다시 확인했지만 코드에는 문제가 없었다. 원인은 코드 밖이었다.
**삼성헬스는 Health Connect 공유를 켠 뒤에 생긴 운동만 올린다.** 켜기 전 기록은
올라오지 않는다. 고칠 것이 없었고, 고치지 않고 넘어갔다.

대신 칸이 비어 보이지 않게 폴백을 뒀다. Health Connect 운동이 없으면 Pace 훈련 기록의
어제 행을 쓰고, 그것도 없으면 "기록 없음".

```dart
String _yesterdayMinutes() {
  final workout = _health.yesterdayWorkout;
  if (workout != null) {
    final label = _health.yesterdayWorkoutLabel;
    return '${workout.inMinutes}분${label == null ? '' : ' · $label'}';
  }
  final key = dateKey(DateTime.now().subtract(const Duration(days: 1)));
  for (final log in _logs) {
    if (log.date == key) {
      return log.exerciseMinutes == null ? '기록함' : '${log.exerciseMinutes}분';
    }
  }
  return '기록 없음';
}
```

카드의 오른쪽 글자도 상태를 그대로 말한다. Health Connect 가 없으면
"Health Connect 설치"(`installHealthConnect()` 로 Play 화면), 권한이 없으면 "연결하기",
정상이면 "삼성헬스". 권한 여부를 안드로이드가 `null`(알 수 없음)로 주면 없는 것으로 본다.

못 한 것도 적어 둔다. 수면과 안정시 심박이 실제로 채워지는 것은 **워치로 아직 확인하지
못했다.** 폰만으로는 비어 있는 경우가 정상인지 코드 문제인지 구분이 안 되는 자리다.

## minSdk 26 · FlutterFragmentActivity

`health` 플러그인을 넣자 안드로이드 쪽 요구가 둘 따라왔다. 기능 코드보다 이쪽이 먼저
빌드를 막았다.

```kotlin
// health 플러그인이 Health Connect 권한 창을 registerForActivityResult 로 띄우므로
// FlutterActivity 가 아니라 FlutterFragmentActivity 여야 한다(플러그인 README).
class MainActivity : FlutterFragmentActivity()
```

그리고 `minSdk` 를 `flutter.minSdkVersion` 에서 `26` 으로 고정했다 —
Health Connect 자체가 Android 8(26)+ 이고 플러그인도 26 을 요구한다.
`permission_handler` 는 캐럿 없이 `12.0.1` 로 박아 뒀다. 상위 버전이 더 높은
compileSdk 를 요구해서 빌드가 깨졌고, 지금은 올릴 이유가 없어 고정해 뒀다.

매니페스트에는 읽기 권한 다섯(`READ_STEPS`, `READ_SLEEP`, `READ_HEART_RATE`,
`READ_RESTING_HEART_RATE`, `READ_EXERCISE`)과 센서용 `ACTIVITY_RECOGNITION` 을 넣고,
Health Connect 설치 여부를 보려고 `com.google.android.apps.healthdata` 패키지 쿼리를
더했다. Android 11+ 에서는 이 쿼리가 없으면 설치돼 있어도 안 보인다.
권한 창의 처리방침 링크를 받는 `ACTION_SHOW_PERMISSIONS_RATIONALE` 인텐트 필터와,
Android 14+ 용 `ViewPermissionUsageActivity` 별칭도 플러그인 README 대로 넣었다.

## 남는 교훈

숫자가 안 맞으면 로직보다 **경로**를 먼저 그린다. 이번 건은 계산이 틀린 게 아니라
숫자가 오는 곳이 측정기가 아니었다. 플랫폼 API 이름이 데이터의 출처를 말해 주지 않는다.

실시간이 필요하면 **재는 쪽**에 붙고, 지난 값이 필요하면 **보관하는 쪽**에 붙는다.
둘을 합칠 때는 어느 쪽이 더 믿을 만한지를 한 줄 규칙으로 못박는다 —
여기서는 "Health Connect 는 올리기만 한다"가 그 규칙이고, 그 한 줄이 숫자가 뒤로 가는
버그를 미리 막았다.

고칠 것이 없다는 결론도 기록에 남길 값이 있다. "어제 운동"은 코드가 아니라 삼성헬스의
공유 정책이 원인이었다. 적어 두지 않으면 다음에 또 같은 파일을 열어 같은 범위를
두 번 읽는다.
