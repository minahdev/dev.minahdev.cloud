---
title: "Gemini 챗이 6시간에 11번 실패했다 — 404 는 폴백 조건이 아니었다"
date: 2026-10-01 21:00:00 +0900
project: Pace
tags: [백엔드, FastAPI, 디버깅]
summary: 예비 모델이 404(no longer available)를 내는데 폴백은 429 일 때만 다음 모델로 넘어갔다. 쿼터만 염두에 두고 짠 폴백은 모델이 사라지는 쪽을 못 넘긴다.
---

Pace 챗이 6시간 동안 17번 중 11번 실패했다. 돌아온 것은 502 였다.
후보 모델을 순서대로 시도하는 폴백이 이미 들어가 있었으니 쿼터 문제는 아닐 것 같았는데,
실제로는 그 폴백이 한 바퀴도 더 돌지 않고 있었다.
근거 커밋은 `c1236d0`(백엔드 수정), `7e390e9`(웹 입력창 경로 변경).

## 폴백이 429 만 보고 있었다

`minahai/core/matrix/secret_manager.py` 의 `Keymaker.send_chat()` 은 모델 후보를 순서대로
돌며 처음 성공한 응답을 쓴다. 후보 목록은 `gemini_model_candidates()` 가 만든다 —
기본 모델 + `GEMINI_MODEL_FALLBACKS`(환경변수), 그리고 중복 제거.

고치기 전 루프의 예외 처리는 이랬다.

```python
quota_models: list[str] = []
for model_name in self.gemini_model_candidates():
    try:
        ...
    except Exception as e:
        last_error = e
        if is_gemini_api_key_error(e):
            raise ValueError(_GEMINI_KEY_HELP) from e
        if is_gemini_quota_error(e):
            quota_models.append(model_name)
            continue
        raise          # ← 429 가 아닌 실패는 여기서 끝난다
```

`is_gemini_quota_error()` 는 `"429"`·`"quota"`·`"resource exhausted"` 만 본다.
즉 **다음 후보로 넘어갈 자격이 있는 실패는 쿼터뿐**이었고, 나머지는 마지막 줄 `raise` 로
루프를 깨고 나간다. 밖에서는 `minahai/main.py` 의 챗 핸들러가 그 예외를 그대로
`HTTPException(status_code=502, ...)` 로 감싼다. 폴백이 있는데도 후보 하나에서 끝난 이유다.

## 예비 목록의 두 번째가 죽은 이름이었다

실제로 돌아온 것은 429 가 아니라 404 `no longer available` 이었다. 고치기 전 목록은 이랬다.

```python
_DEFAULT_GEMINI_MODEL = "gemini-2.5-flash"
_DEFAULT_FALLBACK_MODELS = (
    "gemini-2.5-flash-lite,gemini-flash-lite-latest,gemini-2.5-flash"
)
```

`gemini-2.5-flash-lite` 가 내려간 모델이었다. 그래서 경로가 이렇게 된다 —
기본 모델이 쿼터로 막히면 다음 후보로 넘어가고, 그 후보가 404 를 내고, 404 는 넘김 조건이
아니라서 즉시 502. **첫 후보가 막히는 순간 두 번째에서 끝난다.**

목록 자체에도 함정이 있었다. 세 번째 이름 `gemini-2.5-flash` 는 기본 모델과 같은 이름이라
`gemini_model_candidates()` 의 중복 제거가 걷어낸다. 셋으로 적어 둔 목록이 실제로는 둘이었고,
그 둘째가 죽은 이름이었다. 읽을 때는 예비가 두 개 있는 것처럼 보인다.

고친 것은 두 가지다. 먼저 넘김 조건을 하나 더 만들었다.

```python
def is_gemini_model_unavailable_error(exc: BaseException) -> bool:
    """모델이 내려갔거나(404 no longer available) 과부하(503 high demand)라 다른 모델로 넘겨야 하는 오류."""
    raw = str(exc)
    msg = raw.lower()
    return (
        "404" in raw
        or "503" in raw
        or "no longer available" in msg
        or "not found" in msg
        or "high demand" in msg
        or "overloaded" in msg
        or "unavailable" in msg
    )
```

```python
if is_gemini_quota_error(e) or is_gemini_model_unavailable_error(e):
    skipped_models.append(model_name)
    continue
```

변수 이름을 `quota_models` 에서 `skipped_models` 로 바꾼 것도 같은 이유다 — 건너뛴 이유가
더 이상 한도 초과만이 아니다. 최종 실패 메시지의 꼬리말도 "한도 초과로 건너뜀"에서
"한도 초과·사용 불가로 건너뜀"으로 같이 바꿨다.

다음은 목록이다. 죽은 이름을 빼고, 그날 키로 직접 호출해 응답한 이름만 남겼다.

```python
_DEFAULT_FALLBACK_MODELS = (
    # 2026-10-01 키로 확인한 이름만. gemini-2.5-flash-lite 는 "no longer available"(404).
    "gemini-flash-lite-latest,gemini-3.5-flash-lite,gemini-3.5-flash"
)
```

## 두 줄 커밋이 그 앞에 있었다

같은 날 `7e390e9` 은 한 파일에서 두 줄만 바꿨다. 그 두 줄이 이 글의 앞 절반이다.

```diff
-      // Pace AI 는 시맨틱 파이프라인을 쓴다 — 제미나이 FAB 과 같은 두뇌다.
-      const res = await fetch("/api/chat/semantic", {
+      // 시맨틱 파이프라인(/api/chat/semantic)은 서버 PC 에 라우터 모델이 없어 답을 못 한다 → 말풍선과 같은 Gemini 라우트.
+      const res = await fetch("/api/chat/gemini", {
```

증상은 Pace AI 입력창이 무엇을 물어도 "DB에서 ... 관련 정보를 찾을 수 없습니다"만 답하는
것이었다. 그 입력창은 `/api/chat/semantic` → 백엔드 `/api/semantic/chat` →
`SemanticChatInteractor` 로 간다. 인터랙터는 먼저 의도를 분류하고(`crud`/`rag`/`gemini`),
`rag` 면 근거를 찾고, 근거가 없으면 환각 대신 그 문구를 돌려준다.

분류를 맡는 어댑터는 `OllamaIntentRepository` 이고, 모델은
`SEMANTIC_ROUTER_MODEL` 기본값 `qwen2.5:1.5b` 다. 서버 PC 의 Ollama 에 그 모델이 없었다.
PC 사양을 생각해 모델을 받지 않기로 하고, 입력창을 말풍선과 같은 Gemini 라우트로 돌렸다.
요청·응답 형식이 같게 맞춰져 있어서 바꿀 것이 `fetch` 경로 한 줄뿐이었다. 앱도 같다 —
`minahflutter/lib/screens/pace_ai_screen.dart` 가 `PaceApi.chatGemini()`(`/api/mobile/chat`)
를 부른다. `chatSemantic()` 은 클라이언트에 남아 있지만 지금 부르는 데가 없다.

**작업 기록과 코드가 어긋난 지점이 하나 있다.** 커밋 메시지와 손으로 적어 둔 기록에는
"분류가 늘 RAG 폴백으로 빠졌다"고 썼는데, 그 엔드포인트가 쓰는 어댑터의 분류 실패 폴백은
`_FALLBACK = "gemini"` 다. 파일 머리말에 이유까지 적혀 있다 — `rag` 로 보내면 검색 단계에서
또 Ollama(임베딩)를 불러 결국 실패하므로, Ollama 가 필요 없는 `gemini` 로 보낸다는 것이다.
`rag` 로 가는 길은 예외 경로가 아니라 두 곳의 **기본값**이다. 분류가 성공했는데 응답에
`destination` 키가 없을 때의 `decision.get("destination", "rag")`, 그리고 PoC 엔드포인트
`/semantic/route` 의 `destination, entities = "rag", []`.

그리고 `gemini` 로 폴백됐더라도 그 경로는 이번 수정의 혜택을 못 받는다. 시맨틱 파이프라인의
생성 어댑터 `LangchainChatRepository` 는 `ChatGoogleGenerativeAI(model=...)` 를 하나 만들어
쓰고 후보 목록을 돌지 않는다. 커밋 메시지가 "'찾을 수 없습니다'나 생성 단계 오류"라고 적은
두 번째 것이 그쪽이다.

덧붙이면, 그 경로가 뒤졌을 근거도 Pace 데이터가 아니다. `ChatContextPort` 구현이
`SoccerContextRepository` 이고, 그 뒤는 moneyball 의 선수 검색(bge-m3 임베딩 + pgvector,
코사인 거리 0.50 관련도 게이트)이다. 운동·식단 질문에 맞을 근거가 애초에 없다.

## 고치고도 남은 구멍

- **웹 챗은 아직 후보 목록이 없다.** `minahview/app/api/chat/gemini/route.ts` 는 백엔드를
  거치지 않고 Google SDK 를 직접 부르며, 모델은 `process.env.GEMINI_MODEL ?? "gemini-2.5-flash"`
  하나다. 이번 수정은 백엔드 `Keymaker` 쪽이라 앱(`/api/mobile/chat`)과 백엔드 챗 핸들러만
  혜택을 받는다. 웹은 기본 모델이 내려가면 같은 자리에서 또 502 를 낸다.
- **영수증 OCR 어댑터에는 같은 버그가 남아 있다.** 후보 목록을 도는 곳은 세 군데인데
  (`send_chat`, 추천의 `GeminiTextAdapter`, 영수증의 `MaryGeminiOcrAdapter`),
  마지막 하나는 아직 `is_gemini_quota_error()` 만 본다. 새로 쓴 추천 어댑터 머리말에는
  "Mary OCR 어댑터와 같은 방식"이라고 적혀 있지만 지금은 같지 않다.
- **이 경로를 덮는 테스트가 없다.** pytest 19개가 초록이고 lint-imports contract 5개도
  유지되지만, `send_chat()` 을 부르는 테스트는 없다. 모델 이름이 다시 내려가도 테스트는
  초록일 것이다.
- **상태 코드를 예외 문자열에서 찾는다.** `"404" in str(exc)` 식이고 `"not found"`,
  `"unavailable"` 처럼 넓은 단어가 섞여 있다. 모델 생애주기와 무관한 실패까지 다음 후보로
  넘기면, 원인이 "후보를 전부 건너뜀" 메시지에 묻힌다. 지금은 그대로 두었다.

## 남는 교훈

외부 모델 API 는 쿼터보다 **모델 생애주기**로 더 자주 깨진다. 429 는 기다리면 풀리지만
404 는 기다려도 안 풀리는데, 폴백 조건을 429 로만 잡으면 영구적인 쪽을 못 넘는다.
넘어갈 조건은 "일시적 실패"가 아니라 "이 후보로는 안 되는 실패" 전부여야 한다.

한 번도 불리지 않은 예비는 예비가 아니다. 목록의 둘째 이름은 기본 모델이 쿼터에 걸리기
전까지 호출된 적이 없고, 그 사이에 내려갔다. 평소 안 타는 경로에 적어 둔 이름은
**살아 있는지 주기적으로 확인해야 하는 설정값**이다.

그리고 목록은 읽은 대로 동작하지 않는다. 중복 제거가 세 번째 이름을 걷어내 둘로 만들고
있었다. 폴백의 길이는 적어 둔 줄 수가 아니라 실제로 남는 후보 수다.
