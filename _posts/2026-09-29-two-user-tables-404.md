---
title: "가입만 한 회원의 프로필이 404 였다 — 사용자가 테이블 둘로 갈려 있었다"
date: 2026-09-29 21:00:00 +0900
project: Pace
tags: [백엔드, FastAPI, 앱]
summary: 가입은 secom_users, 마이페이지는 user_information. 프로필 행이 없으면 API 가 404 를 내고 앱은 그걸 "없는 회원"으로 읽어 화면을 전부 빈칸으로 그렸다. 404 를 회원이 없을 때만 내도록 범위를 줄여서 고쳤다.
---

Pace 안드로이드 앱이 쓸 `/api/mobile` 첫 묶음을 올리는 커밋(`c1236d0`, 32파일 +1507)에 작은 버그 수정이 하나 끼어 있다. 가입만 하고 마이페이지를 한 번도 안 채운 회원은 앱의 마이 화면이 전부 빈칸이었다. 원인은 앱도 화면도 아니라 **404 의 범위**였다.

## 증상 — 가입만 한 회원은 마이 화면이 전부 빈칸이었다

가입 직후 마이 탭에 들어가면 이름·닉네임·이메일·성별·생년월일·전화번호가 모두 비어 있다. 닉네임과 이메일은 가입할 때 받은 값이라 DB 에 분명히 있는데도 안 보인다.

앱 쪽 코드를 보면 왜 그렇게 보이는지는 바로 나온다. `minahflutter/lib/api/pace_api.dart` 의 프로필 조회가 404 를 "프로필 없음"으로 삼켜 `null` 을 돌려준다.

```dart
static Future<Profile?> fetchProfile() async {
  final res = await _send('GET', '/api/mobile/mypage/profile');
  if (res.statusCode == 404) return null;
  _ensureOk(res);
  return Profile.fromJson(_decodeMap(res));
}
```

화면은 그 `null` 을 그대로 받아 각 행을 `p?.name ?? ''` 식으로 그린다(`minahflutter/lib/screens/profile_screen.dart` 의 `_basicView`). 즉 서버가 404 를 내는 순간 앱에는 **회원 자체가 없는 것과 구분이 안 된다.** 빈칸은 증상이고, 결정은 서버가 내린 것이었다.

## 원인 — 사용자 하나가 테이블 둘에 걸쳐 있다

Pace 의 사용자는 테이블 두 개로 나뉘어 있다.

- `secom_users` (`users/app/dtos/user_dto.py`) — 가입·로그인. `id`(정수 PK), `user_id`(로그인 아이디 문자열, unique), `email`, `nickname`, `role`.
- `user_information` (`users/app/dtos/user_information_dto.py`) — 마이페이지 프로필. 회원 1명당 1행이고, `user_id` 가 `secom_users.id` 를 가리키는 FK(`ondelete="CASCADE"`)다. 키·몸무게·선호 운동·건강 특이사항 같은 값이 여기 있다.

그래서 조회가 2단계다. 로그인 아이디 문자열로 `secom_users` 행을 찾고, 그 행의 정수 `id` 로 `user_information` 행을 찾는다. `UserInformationRepository.find_by_login_user_id` 가 하는 일이 정확히 이것이고, **두 단계 중 어느 쪽이 없어도 결과는 `None`** 이었다.

고치기 전 `get_profile` 은 이렇게 생겼다.

```python
async def get_profile(self, login_user_id: str) -> MyPageProfileResponse | None:
    row = await self.find_by_login_user_id(login_user_id)
    if row is None:
        return None
    user = await self._find_user(login_user_id)
    return self._to_profile_response(row, login_user_id, user.nickname if user else None)
```

`None` 이 두 가지 뜻을 겸하고 있다 — "그런 회원이 없다"와 "회원은 있는데 프로필 행이 아직 없다". 라우터(`users/adapter/inbound/api/v1/mobile_mypage_router.py`)는 그 `None` 하나를 받아 404 를 낸다.

```python
profile = await use_case.get_profile(user_id)
if profile is None:
    raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="사용자를 찾을 수 없습니다.")
```

가입만 한 회원은 `secom_users` 에는 있고 `user_information` 에는 없다. 흔한 상태인데 응답은 "사용자를 찾을 수 없습니다"였다. 설계가 아니라 두 단계를 한 `None` 으로 접은 것의 부작용이다.

## 고친 것 — 404 는 회원이 없을 때만

두 단계를 분리해서, 앞 단계가 없을 때만 `None` 을 돌려준다. 뒤 단계가 없으면 가입 때 받은 값만 담아 200 으로 내려보낸다.

```python
async def get_profile(self, login_user_id: str) -> MyPageProfileResponse | None:
    user = await self._find_user(login_user_id)
    if user is None:
        return None
    row = await self.find_by_login_user_id(login_user_id)
    if row is None:
        # 가입만 하고 마이페이지를 아직 안 채운 회원 — 가입 때 적은 닉네임·이메일은 보여 준다.
        return MyPageProfileResponse(userId=login_user_id, email=user.email, nickname=user.nickname)
    return self._to_profile_response(row, login_user_id, user)
```

응답 스키마에는 `email` 을 더했다. 마이페이지에서 고치는 값이 아니라 응답 전용 필드다.

```python
class MyPageProfileResponse(BaseModel):
    userId: str
    # 가입 때 적은 이메일(secom_users). 마이페이지에서 고치는 값은 아니라 응답에만 있다.
    email: str | None = None
```

같이 바꾼 게 하나 더 있다. `_to_profile_response` 의 세 번째 인자가 `nickname: str | None` 에서 `user: User` 로 바뀌었다. 닉네임의 출처가 원래 `secom_users.nickname` 인데(저장할 때 거기로 동기화한다) 이메일도 같은 행에서 와야 하니, 닉네임 한 칸만 받아 넘기던 걸 회원 행 전체를 넘기는 쪽으로 돌렸다. 인자 하나 늘리는 것보다 **출처를 하나로 모으는 쪽**이 나중에 또 필드를 꺼낼 때 덜 헷갈린다.

앱은 건드리지 않았다. `404 → null` 분기는 그대로 남아 있고, 이제 그 분기에 걸리는 건 정말로 없는 회원뿐이다.

확인은 저장소 어댑터 테스트 두 개로 했다(`users/tests/adapter/outbound/test_user_information_repository.py`). 세션을 `AsyncMock` 으로 두고 `_find_user`·`find_by_login_user_id` 만 바꿔 끼워 분기만 본다.

- `test_unknown_user_is_none` — 회원이 없으면 `None`(= 404 유지)
- `test_signup_only_user_gets_nickname_and_email` — 회원만 있으면 닉네임·이메일은 채워지고 `name`·`birthDate` 는 `None`

커밋 전체로는 pytest 19개가 돈다. 이 2개 + 모바일 인증 9개 + 추천 유스케이스 8개다.

고치면서 남긴 비용이 있다. 지금 `get_profile` 은 `_find_user` 를 직접 한 번 부르고, 뒤이어 부르는 `find_by_login_user_id` 가 그 안에서 또 한 번 부른다. 회원 행을 두 번 읽는다. 쿼리 하나짜리 손해라 이번엔 두고, 여기 적어 둔다.

## 같이 들어간 것 — /api/mobile 첫 묶음과 구글 로그인

**앱용 라우트를 따로 뒀다.** 웹은 Vercel BFF 가 Basic Auth 로 백엔드를 부르고 사용자는 `X-Pace-Identity` 헤더로 넘어온다. 앱에는 그 헤더도 세션 쿠키도 없다. 그래서 같은 유스케이스를 `/api/mobile` 아래에 한 번 더 걸고, 게이트(`main._AuthMiddleware`)는 `/api/mobile/` 로 시작하는 요청을 Basic Auth 없이 통과시킨 뒤 각 라우터가 모바일 Bearer 토큰으로 막는다. 사용자는 토큰의 `sub` 로만 정한다(`core.matrix.dependencies.get_mobile_user_id`). 웹 라우트를 앱에 그대로 열지 않은 이유가 `mobile_router.py` 모듈 docstring 에 적혀 있다 — BFF 가 `userId` 를 넘겨주는 구조라서, 앱에 열면 `userId` 만 바꿔 남의 기록을 읽을 수 있다. 같은 이유로 프로필 저장은 클라이언트가 보낸 `userId` 를 무시하고 토큰의 사용자로 덮어쓴다.

```python
"""본인 프로필만 저장한다 — 클라이언트가 userId 를 보내도 토큰의 사용자로 덮어쓴다."""
req.userId = user_id
```

**추천은 유스케이스 + 어댑터로 짰다.** 기분·일기·프로필로 오늘 운동 하나를 고르는 기능인데, 모델 호출을 `TextGenerationPort`(프롬프트 하나 → 본문 하나) 뒤에 두고 Gemini 구현을 `adapter/outbound/llm/gemini_text_adapter.py` 에 뒀다. 포트를 낀 이유는 세 가지다. 첫째, `.importlinter` 에 "Routers must not import outbound adapters directly" contract 가 있어서 라우터가 어댑터를 직접 알 수 없고 조립은 `dependencies/recommendation_provider.py` 가 한다. 둘째, 유스케이스 테스트 8개가 `FakeGenerator` 로 돈다 — 모델도 키도 네트워크도 없이 파싱·기분 추정·폴백 규칙만 본다. 셋째, 모델이 죽어도 응답이 나가야 한다. `TextGenerationError` 나 JSON 파싱 실패는 전부 기분별 폴백 문구로 떨어지고 `from_ai=False` 로 표시된다. 바깥세상에서 실패하는 건 어댑터 쪽에 모아 두고, 유스케이스는 "실패하면 무엇을 내보낼지"만 정하게 하는 배치다.

**구글 로그인은 서버가 구글에 물어 검증한다.** 앱이 받은 ID 토큰을 `/api/mobile/auth/google` 로 보내면 서버가 구글 tokeninfo 엔드포인트에 GET 해서, 200 이 아니면 거절하고 `aud` 가 웹과 같은 클라이언트 ID 가 아니면 거절하고 `email_verified` 가 true 가 아니면 거절한다. 서명·만료 판정은 구글이 한다. 계정은 웹과 같은 `google_{회원번호}` 를 쓰고 없으면 그 자리에서 만든다(비밀번호 칸은 로그인 차단용 자리표시자). 권한 규칙이 로그인 방식마다 다른 것도 웹과 맞췄다 — 구글은 이메일이 검증된 계정이라 allowlist 에 있으면 admin 이 될 수 있고, 아이디·비밀번호 로그인은 `email_verified=False` 로 계산해 항상 `user` 다.

**첫 구글 로그인 시도가 실패한 건 서버 탓이 아니었다.** 실기기에서 첫 시도가 한 번 실패하고 두 번째에 됐다. 서버 로그로는 토큰을 발급해 준 요청이었고, 폰 쪽에서 응답을 못 받았다. 와이파이와 셀룰러가 전환되는 사이에 끊긴 것으로 보인다. 그래서 네트워크 실패에 한해 짧게 쉬고 한 번 더 보낸다.

```dart
/// 로그인 교환 요청. 와이파이↔셀룰러 전환처럼 응답이 오다 끊긴 경우가 실제로 있었다
/// (서버는 200 을 줬는데 앱은 못 받음). 발급은 여러 번 해도 무해하므로 네트워크
/// 실패에 한해 짧게 쉬고 한 번 더 보낸다.
```

재시도 자리가 생각보다 넓다. 작업 기록에는 구글 로그인 재시도로 적혀 있었지만, 실제로 들어간 곳은 로그인 교환 공통부(`AuthApi._postWithRetry`, 시도 2회·요청당 15초 타임아웃)여서 카카오·아이디 로그인에도 똑같이 걸린다. HTTP 상태코드는 재시도하지 않는다 — 네트워크 예외만이다. 401 을 다시 보내 봐야 또 401 이고, 토큰 발급은 여러 번 해도 무해하지만 로그인 실패를 두 번 세는 건 무해하지 않다.

## 남는 교훈

404 는 "그 자원이 없다"는 말이다. "그 자원의 속을 아직 안 채웠다"는 말이 아니다. 둘을 같은 코드로 내보내면 클라이언트는 구분할 방법이 없고, 결국 자기 멋대로 하나를 고른다. 여기서는 `null` 을 골랐고 그게 화면의 빈칸이 됐다.

한 개념이 테이블 둘로 갈려 있으면 **어느 쪽의 부재를 404 로 볼지 API 가 정해 줘야 한다.** `secom_users` 는 계정이고 `user_information` 은 그 계정의 선택적 확장이다. 둘을 같은 레벨로 다루는 순간 "사용자가 없다"가 두 가지 뜻이 된다. 정하지 않으면 리포지터리의 `None` 하나가 그 결정을 대신 내린다.

클라이언트의 `상태코드 → 의미` 분기는 서버가 의미를 바꾸면 조용히 따라 바뀐다. 이번엔 다행히 바뀐 방향이 맞아서 앱을 안 고쳐도 됐지만, 그건 운이었다. 404 의 뜻을 서버에서 줄일 때 그 코드를 읽고 있는 클라이언트 분기를 같이 봐야 한다.

아직 안 한 것: 회원 행을 두 번 읽는 쿼리 정리, 워치로 수면·심박 확인, Play 내부 테스트.
