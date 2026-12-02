# 전사 응답 JSON 스키마 (O-3)

- **버전**: schemaVersion 1
- **작성일**: 2026-09-15
- **관련 문서**: REQUIREMENTS.md v0.3
- **역할**: 프록시 ↔ 앱 사이의 응답 계약. Firestore 스키마(O-6)의 입력이 된다.

---

## 1. 설계 원칙

### 1.1 두 소스, 하나의 스키마

유튜브 경로와 업로드 경로는 **처리 방식이 다르지만 응답 형태는 동일**해야 한다. 앱은 `source` 필드 외에는 분기하지 않는다.

| | 유튜브 (F-1) | 업로드 (F-2) |
|---|---|---|
| 1단계 | — | `gemini-3.5-transcribe` → 단어 타임스탬프 |
| 2단계 | 멀티모달 모델에 URL 전달 → JSON | 1단계 결과를 텍스트로 전달 → JSON |
| 타임스탬프 정밀도 | **초 단위** | **밀리초 단위** |

> **정밀도 차이 주의**: 유튜브 경로는 문장 경계가 초 단위라 구간 반복 시 앞뒤가 잘릴 수 있다.
> → 앱에서 재생 시 **시작 −300ms / 종료 +300ms 패딩**을 적용한다. 스키마에는 원본 값을 그대로 저장한다.

### 1.2 LLM이 채우지 않는 필드

REQUIREMENTS 9.4절(LLM 사용 경계)에 따라 **산술 결과는 스키마에 포함하지 않는다.**

| 값 | 출처 |
|---|---|
| `speechSec`, `wpm`, `suggestedReps` | **앱에서 타임스탬프로 계산** |
| `cefr`, `type`, `keywords`, 번역 | LLM (판단 영역) |

`wpm`을 LLM에 물어보면 매번 다른 값이 나온다. 단어 수 ÷ 발화 시간으로 로컬 계산한다.

### 1.3 구조화 출력 강제

프롬프트로만 "JSON으로 답해"라고 하지 말고 **`responseSchema`(구조화 출력)를 지정**한다. 프롬프트 방식은 앞뒤에 설명 문구나 코드펜스가 섞여 파싱이 깨진다.

---

## 2. 스키마 정의

```jsonc
{
  "schemaVersion": 1,
  "source": "YOUTUBE",              // YOUTUBE | UPLOAD
  "sourceRef": "dQw4w9WgXcQ",       // 유튜브 videoId 또는 업로드 파일 UUID
  "language": "en",                 // 감지된 주 언어 (ISO 639-1)
  "type": "DIALOGUE",               // DRILL | SINGLE | DIALOGUE
  "cefr": "A2",                     // A1 | A2 | B1 | B2 | C1 | C2
  "timestampUnit": "SECOND",        // SECOND | MILLISECOND
  "speechStartMs": 1200,            // 첫 단어 시작
  "speechEndMs": 41800,             // 마지막 단어 종료
  "sentences": [
    {
      "index": 0,
      "text": "What are you up to this weekend?",
      "translationKo": "이번 주말에 뭐 해?",
      "transliterationKo": "왓 아 유 업 투 디스 위켄드",
      "startMs": 1200,
      "endMs": 3400,
      "keywords": ["up to", "weekend"],
      "breathGroups": [
        { "text": "What are you up to", "startMs": 1200, "endMs": 2500 },
        { "text": "this weekend?",      "startMs": 2500, "endMs": 3400 }
      ]
    }
  ],
  "expressions": [
    { "text": "be up to", "meaningKo": "~을 하다 (계획)" }
  ],
  "warnings": ["MUSIC_HEAVY"]
}
```

---

## 3. 필드별 명세

### 3.1 최상위

| 필드 | 타입 | 필수 | 사용처 | 비고 |
|---|---|---|---|---|
| `schemaVersion` | int | ✅ | 마이그레이션 | 현재 1 |
| `source` | enum | ✅ | F-1/F-2 분기 | |
| `sourceRef` | string | ✅ | 중복 등록 방지 | 동일 값 재요청 시 캐시 반환 |
| `language` | string | ✅ | 비영어 영상 차단 | `en` 아니면 등록 거부 |
| `type` | enum | ✅ | **4.4 반복 방식 결정** | DRILL은 reps × 0.5 |
| `cefr` | enum | ✅ | **5.2 추천 필터** | A1/A2만 추천 풀 등록 |
| `timestampUnit` | enum | ✅ | 재생 패딩 적용 여부 | SECOND면 ±300ms 패딩 |
| `speechStartMs` | int | ✅ | **4.2 횟수 자동 계산** | |
| `speechEndMs` | int | ✅ | 〃 | |
| `warnings` | string[] | | 사용자 경고 표시 | 아래 3.4 |

### 3.2 sentences[]

| 필드 | 타입 | 필수 | 사용처 |
|---|---|---|---|
| `index` | int | ✅ | 카운트 단위 (4.3절: 문장 1개 = 1카운트) |
| `text` | string | ✅ | 자막 표시, L2 채점 기준 |
| `translationKo` | string | ✅ | **왕초보 튜닝** — 한글 뜻 병기 |
| `transliterationKo` | string | | 한글 음차 표기 옵션 |
| `startMs` / `endMs` | int | ✅ | 구간 반복 재생 |
| `keywords` | string[] | ✅ | **L2 부분 점수 채점** |
| `breathGroups` | array | | `type=SINGLE`일 때만 필수 |

**`keywords` 규칙**
- 문장당 **2~4개**. 너무 많으면 왕초보 점수가 다시 낮아진다
- 관사·전치사 단독 금지. 의미 단위(내용어 또는 덩어리 표현)만
- 반드시 `text` 안에 실제로 등장하는 표현이어야 한다 (4.2절 검증 참조)

**`breathGroups` 규칙**
- `type=SINGLE`(긴 문장 1회 발화) 영상에서 부분 반복에 사용 (REQUIREMENTS 4.4절)
- 각 그룹은 **1.5~3초**를 목표로 분할
- 그룹 타임스탬프 합은 문장 범위를 벗어나지 않아야 한다

### 3.3 expressions[] — F-8 (v2)

v1에서도 **응답에는 포함시키되 저장만** 한다. 나중에 별도 재호출로 소급 추출하면 비용이 두 배가 된다.

| 필드 | 타입 | 비고 |
|---|---|---|
| `text` | string | 표제형(lemma). 예: `be up to` |
| `meaningKo` | string | 한글 뜻 |

### 3.4 warnings[] enum

| 값 | 의미 | 앱 동작 |
|---|---|---|
| `MUSIC_HEAVY` | 배경음악이 커서 전사 신뢰도 낮음 | 등록 시 경고 표시 |
| `MULTIPLE_SPEAKERS` | 화자 3인 이상 | 정보 표시만 |
| `FAST_SPEECH` | 발화 속도 과다 | 재생속도 0.5x 권장 안내 |
| `LOW_CONFIDENCE` | 전사 신뢰도 낮음 | 수동 수정 유도 |

---

## 4. 검증 규칙

### 4.1 원칙

> **LLM 출력을 신뢰하지 않는다.** 앱은 저장 전에 아래를 전부 검사하고, 실패 시 저장하지 않는다.

### 4.2 필수 검증 항목

| # | 규칙 | 실패 시 |
|---|---|---|
| V-1 | `sentences`가 비어 있지 않음 | 등록 거부 |
| V-2 | 각 문장의 `startMs < endMs` | 해당 문장 제외 |
| V-3 | `startMs`가 index 순으로 **단조 증가** | 정렬 후 재검사 |
| V-4 | 모든 타임스탬프가 영상 길이 이내 | 초과분 클램프 |
| V-5 | `keywords`의 각 항목이 `text`에 실제 포함 (대소문자·구두점 무시) | 미포함 항목 제거 |
| V-6 | `keywords` 제거 후 0개가 되면 → 내용어 상위 2개로 **로컬 대체** | |
| V-7 | `cefr`, `type`, `warnings`가 정의된 enum 값 | 미지정 값은 각각 `B1`, `DIALOGUE`, 무시로 폴백 |
| V-8 | `type=SINGLE`인데 `breathGroups` 없음 | `type=DIALOGUE`로 강등 |
| V-9 | `language != "en"` | 등록 거부, 사용자 안내 |

### 4.3 실패 처리

1. JSON 파싱 실패 → **1회 재요청** (동일 입력, temperature 낮춤)
2. 재요청도 실패 → 사용자에게 "스크립트 추출 실패" 안내 + **수동 문장 입력** 화면 제공
3. 전사 자체는 성공했으나 검증에서 문장이 모두 탈락 → 2번과 동일 처리

> 수동 입력 경로는 선택이 아니라 **필수**다. 이게 없으면 추출 실패 영상은 학습에 쓸 수 없다.

### 4.6 단어별 시각 (v0.6.8)

전체 스크립트 화면은 🎧를 누르고 있는 동안 소리에 맞춰 글자를 칠한다. 그 기준이 `Sentence.words`
(`text`, `startMs`, `endMs`, 영상 시작부터의 ms)다.

- **다시 받아 적지 않는다.** 지금 문장(사용자가 지우고 고친 그대로)을 프롬프트에 넣고, 모델은
  띄어쓰기 단위 토큰마다 말한 시각만 답한다(`WordAlignment`, 별도 응답 스키마). 그래서 이미
  저장한 영상에도 편집을 잃지 않고 붙는다. 유튜브는 URL, 기기 영상은 앱에 저장한 파일을 올린다.
- 스크립트 화면을 열 때 단어 시각이 없는 문장이 있고 API 키·회선이 있으면 한 번 자동으로 받는다.
  받는 사이에 문장 글이 바뀌었으면 그 문장에는 붙이지 않는다.
- 응답은 그대로 믿지 않는다: 빈 글자 제거, 시작순 정렬, 겹침은 다음 단어 시작에서 끊음
  (`WordTimeline.sanitize`). 문장 토큰과는 정규화(소문자, 문장부호 제거) 후 순서대로 짝짓고,
  짝이 안 맞는 토큰("11" ↔ "eleven")은 앞뒤 시각 사이를 글자 수로 나눈다. 하나도 안 맞거나
  단어 시각이 없으면 문장 구간을 글자 수에 비례해 나눈다.
- 편집 화면에서 문장 글을 고치면 그 문장의 단어 시각은 버린다. 시작·끝만 옮겼으면 이어받는다.
- 문장의 한 곳을 누르면 그 글자가 든 단어의 시작(`WordTimeline.timeAtChar`)부터 문장 끝까지
  들려준다. 누르고 있지 않아도 되며, 끝까지 들으면 🎧를 뗐을 때처럼 되감긴다. 되감는 중에도 된다.

### 4.5 기기 영상 전사 (v0.6.5)

기기에서 고른 영상(F-2)도 같은 스키마로 전사한다. 모델이 가져갈 URL이 없으므로 Files API로
먼저 올린다(재개 가능 업로드 → 처리 완료(`ACTIVE`)까지 대기 → `file_data.file_uri`로 전사 →
올린 파일 삭제). 300MB를 넘는 영상은 올리지 않는다.

- 모델은 **소리와 화면을 함께** 본다. 입혀진 자막은 철자·고유명사·문장 경계를 바로잡는
  보조로만 쓰고, 받아 적는 기준과 시각은 소리다. 한국어 자막은 `translationKo`의 참고로만 쓴다.
- `source = UPLOAD`, `sourceRef`는 앱이 만든 UUID(계획 ID `UP_…`).
- 영상 전사(유튜브·기기 모두)의 `timestampUnit`은 `SECOND`로 채운다. 모델이 영상을 보고 적은
  시각은 초 단위로만 맞다. 이 필드는 응답 스키마에 없어서, v0.6.4까지는 검증기가 `MILLISECOND`로
  폴백해 재생 패딩(±300ms)이 붙지 않았고 매번 폴백 수선이 기록됐다.

### 4.4 사용자 교정 (v0.6.2)

전사가 성공해도 인사말·구독 요청처럼 따라 할 필요 없는 문장이 섞이고, 문장 경계가 조금씩
어긋난다. 분석 직후와 저장된 영상 모두 같은 화면에서 고친다.

- **삭제**: 문장 단위로 지운다. 바로 되돌릴 수 있다.
- **미리듣기**: 세션과 같은 구간(`SECOND` 단위면 ±300ms 패딩 포함)을 재생한다.
- **±0.5초**: 시작·끝을 옮기면 바로 다시 들려준다.
- 저장은 수동 입력과 같이 §4.2 검증을 다시 통과한다. 입력칸에 없는 값(`transliterationKo`,
  `keywords`, `breathGroups`, `type`, `cefr`, `expressions`)은 원래 전사에서 이어받는다.
  문장을 고쳤으면 그 문장의 발음·호흡 조각은 버린다(더는 맞지 않는다).
- 발화 구간(`speechStartMs`~`speechEndMs`)은 남은 문장으로 다시 잡는다 — 반복 횟수 계산의 기준이다.
- 저장된 영상을 고치면 번호가 바뀐다. 외운 문장·이어서 하기 자리·완주 기록을 새 번호로 옮긴다
  (`ValidationResult.Accepted.sourceIndexes`, `PlanEdit`). 하던 문장을 지웠으면 다음 문장의
  1회차에서 잇는다.

---

## 5. 프롬프트 요건 (요약)

구조화 출력을 쓰므로 프롬프트는 짧게 유지한다. 반드시 포함할 지시:

1. 학습자가 **영어 왕초보(A1~A2)**임을 명시 → `translationKo`를 직역체가 아닌 자연스러운 구어체로
2. `type` 분류 기준 3종의 정의를 명시 (DRILL / SINGLE / DIALOGUE)
3. `keywords`는 **문장에 실제 등장하는 표현만** (환각 방지)
4. 숫자 계산·요약·조언을 하지 말 것 (스키마 필드만 채움)
5. 노래 가사, 음악이 주된 영상은 `MUSIC_HEAVY` 경고를 붙일 것

---

## 6. 후속 영향

| 문서 | 영향 |
|---|---|
| REQUIREMENTS O-6 | Firestore 문서 구조를 이 스키마에 맞춰 설계 (sentences는 서브컬렉션 권장 — 문장 진행도가 문장별로 갱신되므로) |
| REQUIREMENTS 4.2 | `speechSec = speechEndMs - speechStartMs`로 확정 |
| REQUIREMENTS 6 (L2) | 채점 기준은 `keywords` 배열 |
| REQUIREMENTS 7.2 (F-7) | 3단계 모드의 자막 표시는 `text` / `translationKo` 조합 |
