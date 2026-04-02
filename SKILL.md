---
name: deep-QA
description: "7단계 코드+데이터 통합 QA 검증 스킬. 구조적 존재(L1-L3)부터 의미적 정합성(L4-L6), 증명(L7)까지 한 번의 패스로 수행. 키워드: 매핑 검증, 값 추적, 필드 연결, 가드 추가, 반영 안 됨, stub 확인, wiring 체크, 데이터 흐름, 스키마 드리프트, 암묵적 가정, deep verify, 전체 검증. NOT for: 크롤러/스크레이퍼 HTTP 에러(pipeline-ops), 배포/인프라, 테스트 실행, git 이력 조회."
---

# Deep QA — 통합 QA 스킬

코드의 **구조적 존재**부터 데이터의 **의미적 정합성**까지, 7단계 피라미드로 검증한다.

## 트리거

- 매핑 함수/변환 로직을 작성하거나 수정할 때
- 새로운 API 연동 코드를 작성할 때
- 값이 API에서 출력까지 어떻게 흘러가는지 추적할 때
- 기능을 구현했는데 프리뷰나 최종 출력에 반영 안 될 때
- string→number 등 타입 변환에서 NaN·0값·undefined 방어가 필요할 때
- GPT/AI 응답 JSON의 필수 필드 누락을 검증할 때
- 구현이 실제로 연결되어 동작하는지 확인할 때 ("stub 아닌지 확인해줘")
- 외부 API 변경 후 영향 범위를 분석할 때
- "전체 검증해줘", "deep QA", "deep verify", "이거 정말 되나?" 요청 시

---

## 검증 모드

모드에 따라 검증 범위가 달라진다. 모든 모드는 7-Level Verification Pyramid를 따른다.

### Quick 모드 (기본)

사용자가 특정 파일/함수/경계를 지정할 때. 지정된 대상에 L1→L7 순차 검증 (실패 시 조기 종료).

### Boundary 모드

특정 데이터 경계(소스→목적)를 집중 검증. 경계의 양쪽 타입을 식별한 뒤 L4→L7 중심으로 검증.

### Pipeline 모드

파이프라인의 모든 데이터 경계 지점을 식별하고, 각 경계에 L1→L7 검증 + 8-Dimension 커버리지 매트릭스 출력.

### Deep 모드

Pipeline + 에이전트 2개 병렬 스폰으로 교차 검증. "deep verify" 또는 경계 지점 10개 이상일 때 사용.

- **Agent A (Boundary Scanner)**: 모든 경계에 7-Level 검증. 각 경계에 `CROSS-REF-{N}` 태그. FP 필터 적용. 출력: `| CROSS-REF | 경계 | L1-L7 | 최저 레벨 |`
- **Agent B (Inversion Verifier)**: 각 CROSS-REF 경계에 L7 하위 4개 검증(Inversion, Swallowing, Assumptions, Drift) 수행. 위험도(HIGH/MEDIUM/LOW) + 영향 범위 평가.
- **크로스 인사이트 합성**: CROSS-REF 태그로 매칭 후 최종 판정:

| Agent A | Agent B | 최종 판정 |
|---------|---------|----------|
| L5 미통과 | 위험도 HIGH | BLOCKER로 승격 |
| L5 미통과 | 위험도 LOW | WARNING 유지 |
| L7 통과 | 고위험 가정 다수 | DEGRADED (가정 의존) |
| 모든 L 통과 | 모든 위험도 LOW | SOUND 확정 |
| 불일치 | — | UNCERTAIN — 수동 확인 필요 |

---

## 7-Level Verification Pyramid

모든 검증은 이 피라미드를 따른다. **상위 레벨이 실패하면 하위 레벨 결과를 신뢰하지 않는다.**

```
L7 Proven      역조건 증명, 가정 탐지, 드리프트
L6 Semantic    도메인 규칙 (가격>0, 비율 범위)
L5 Guarded     엣지 케이스 방어 (null, 0, NaN)
L4 Mapped      필드 매핑 완전성 + 타입 변환 안전
L3 Wired       import/호출/실행 경로 연결
L2 Substantive 실제 코드인가 (stub 아닌가)
L1 Exists      파일/함수/타입 존재
```

### L1 Exists — "존재하는가?"

1. Glob으로 검증 대상 파일 존재 확인
2. Grep으로 핵심 심볼(함수명, 클래스명, 타입명) 존재 확인
3. 없으면 → HOLLOW 판정, 하위 레벨 전부 스킵

### L2 Substantive — "실제 로직인가?"

1. Read로 파일을 열어 내용 확인
2. Stub 판정 패턴:
   - 줄 수 < 10 (설정 파일 제외)
   - TODO, FIXME, PLACEHOLDER, "not yet implemented"
   - return null, return {}, return [], => {}
   - pass (Python), ... (TypeScript placeholder)
   - 핸들러가 console.log만 하거나 e.preventDefault()만 하는 경우
3. 주의: 테스트 헬퍼, 타입 디폴트, fetch로 덮어쓰는 초기값은 stub이 아니다
4. STUB이면 → HOLLOW 판정, 하위 레벨 스킵

### L3 Wired — "연결되어 실행되는가?"

1. Grep으로 대상을 import하는 파일 탐색
2. import뿐 아니라 실제 호출/사용 여부 확인 (import만 하고 미사용 = ORPHANED)
3. 모든 소비 경로 추적: 본 파이프라인, 프리뷰/테스트 스크립트, CLI 엔트리포인트
4. 독립 복제본 탐지: 같은 로직의 다른 구현이 존재하는가? (복제 드리프트)
5. 미연결 → UNWIRED 판정

### L4 Mapped — "매핑이 완전하고 안전한가?"

1. 소스 데이터 타입 정의를 찾는다 (API 응답 타입, DB 모델, dict 키)
2. 목적지 타입 정의를 찾는다
3. 매핑 함수(mapper, transformer, parser, converter)를 식별한다
4. 소스↔목적 필드 diff:
   - 소스에만 있는 필드 → 매핑 누락 후보
   - 목적지에만 있는 필드 → 데이터 출처 확인
5. 타입 변환 추적:
   - string→number: parseInt/parseFloat/Number/int() 후 NaN/None 체크?
   - string→date: Date.parse/new Date/datetime.strptime 후 유효성?
   - any→JSON: JSON.parse/json.loads 후 try-catch/try-except?
   - string 조작: replace/split/slice가 모든 입력 패턴 커버? (예: replace(",","") → "$3,500"에서 "$" 미제거 탐지)
6. 매핑 테이블 출력:

| 소스 필드 | 소스 타입 | 목적 필드 | 목적 타입 | 변환 | 가드 | 상태 |
|-----------|----------|----------|----------|------|------|------|

### L5 Guarded — "엣지 케이스에서 안전한가?"

1. L4에서 확인된 경로의 각 단계에서 엣지 케이스 가드 확인
2. 체크할 엣지 케이스:
   - null/undefined/None → optional chaining(?.) 또는 null 체크
   - 0값 → falsy로 처리되는지 (Python: `if price:` 는 0을 False로)
   - 빈 문자열 → 빈 문자열이 유효한지
   - 빈 배열/리스트 → [0] 접근, .map().join() 등
   - NaN → 산술 연산 후 전파 가능성
   - KeyError/AttributeError → dict 접근 시 .get() vs [] 직접 접근
3. 가드 패턴 확인:
   - try/except 범위가 적절한가 (너무 넓으면 다른 에러 삼킴)
   - except 블록이 유의미한 처리를 하는가 (pass/continue = 삼킴)
   - 기본값이 도메인적으로 합리적인가
4. 가드 없는 엣지 케이스를 보고

### L6 Semantic — "도메인 규칙에 부합하는가?"

1. 도메인 규칙을 코드/주석/변수명에서 추출
2. 규칙이 명시적이지 않으면 데이터 성격에서 추론:
   - 가격/금액: > 0 (또는 >= 0) / 비율/변동률: 합리적 범위 / 날짜: 파싱 가능 + 범위
   - 코드/ID: 포맷 (길이, 패턴) / 수량: 정수, >= 0 / URL: 유효한 형식
3. 값 공간 분석: "이 값이 X일 때 비즈니스 로직이 깨지는가?"
   - 수치: 0, 음수, MAX_INT, NaN, Infinity
   - 문자열: empty, null, 특수문자, 인코딩 문제, 한글/"무료" 같은 비수치
   - 컬렉션: 빈 배열, 단일 원소, 중복
   - Enum: 정의 밖 값, 새로 추가될 수 있는 값
4. Cross-boundary 계약:
   - API snake_case ↔ 코드 camelCase → 변환 레이어?
   - 외부 시스템 응답 구조 vs 코드 기대 → 일치?

### L7 Proven — "증명할 수 있는가?"

L7은 4가지 하위 검증을 수행한다. 이전 레벨에서 "OK" 판정을 받은 항목도 여기서 뒤집힐 수 있다.

**7a. Inversion (역조건 검증)**

모든 "OK" 판정에 대해 역조건을 테스트한다. "맞나?"가 아닌 "틀리면?"을 묻는다.

| 원래 판정 | 역조건 질문 | 확인 방법 |
|-----------|-----------|----------|
| "필드 X 매핑됨" | "target.X에 source.X 외의 값이 할당되는 경로?" | Grep: 다른 할당 |
| "가드 존재" | "가드 후 값이 다시 오염되는 지점?" | Trace: 가드 이후 재할당 |

L4-L6에서 OK로 판정된 **모든 항목**에 대해 최소 1개의 역조건을 테스트해야 한다.

**7b. Swallowing (삼킴 패턴 탐지)**

| 패턴 | 심각도 | 이유 |
|------|--------|------|
| `except Exception: pass` | BLOCKER | 오류 완전 삼킴, silent failure |
| `except Exception: continue` | WARNING | 루프 아이템 스킵, 데이터 손실 가능 |
| `except Exception as e: log(e)` | INFO | 로깅 있으나 값 복구 없음 |
| `.get(key)` 후 None이 출력에 "None" 문자열로 | BLOCKER | silent data corruption |

**7c. Assumptions (암묵적 가정 탐지)**

코드에 검증이 **없는** 곳에서 암묵적 가정을 역추론한다.

| 코드 패턴 | 암묵적 가정 | 깨지는 조건 |
|-----------|------------|-----------|
| `data["key"]` (get 미사용) | key가 항상 존재 | API 스키마 변경 |
| `items[0]` (length 미확인) | 배열이 비어있지 않음 | 검색 결과 0건 |
| `price / quantity` (0 미확인) | quantity > 0 | 무료 상품, 데이터 오류 |
| `name.split("-")[1]` | "-"가 포함됨 | 형식 변경 |

**7d. Drift (스키마 드리프트 취약도)**

| 취약 요소 | 탐지 방법 | 등급 |
|-----------|----------|------|
| 하드코딩 CSS 셀렉터 | Grep: querySelector/select/find 인자가 상수 | 🔴 높음 |
| API 응답 필드 직접 접근 | dict[key] 패턴 vs .get(key) | 🔴 높음 |
| 고정 URL 패턴 / 정규식 파싱 | Grep: URL 상수, re.compile | 🟡 중간 |
| 스키마 검증 후 사용 | validation/assert 통과 후 접근 | 🟢 안전 |

---

## 8-Dimension Quality Matrix

Pipeline/Deep 모드에서 전체 매트릭스를 출력한다.

| 차원 | 질문 | 관련 Level |
|------|------|-----------|
| D1 **존재 완전성** | 필요한 아티팩트가 존재하고 실체가 있는가? | L1, L2 |
| D2 **연결 완전성** | 모든 아티팩트가 실행 경로에 연결되는가? | L3 |
| D3 **필드 완전성** | 소스의 모든 필수 필드가 목적에 매핑되는가? | L4 |
| D4 **타입 안전** | 타입 변환에 파싱+검증이 있는가? | L4, L5 |
| D5 **값 안전** | 엣지 케이스와 도메인 규칙이 지켜지는가? | L5, L6 |
| D6 **키 일관성** | 조인 키 포맷이 양쪽에서 일치하는가? | L4 |
| D7 **직렬화 보존** | JSON/전달 과정에서 필드 유실 없는가? | L3, L4 |
| D8 **드리프트 내성** | 외부 시스템 변경에 얼마나 견고한가? | L7 |

---

## 3축 결함 분류

모든 결함을 3개 축으로 분류한다. 결합 표기: `L4/BLOCKER/HIGH`

**축 1 — 심각도** (핵심 질문: "Silent인가?")
- **BLOCKER**: 잘못된 값이 최종 출력에 **조용히** 도달
- **WARNING**: 예외로 잡히거나 로그에 남음
- **INFO**: 기능 영향 없음

**축 2 — 신뢰도**
- **HIGH**: 코드에서 직접 확인 (타입 불일치, 매핑 누락, 빈 구현)
- **MEDIUM**: 코드 패턴에서 추론 (가드 부재, 범위 체크 없음)
- **LOW**: 런타임 데이터에 의존 (외부 API 응답, 실제 데이터 분포)

**축 3 — Level** (L1~L7)

**승격/강등 규칙:**
- 승격: 같은 값에 대해 여러 경계에서 동일 결함 → 한 단계 승격
- 승격: Deep에서 Agent B가 높은 영향 확인 → 한 단계 승격
- 강등: 테스트 코드에서만 발견 → INFO로 강등
- 제외: FP 필터 해당 → 보고하지 않음 (태그는 보존)

---

## Verify Loop Protocol

### Step 1: Scan

L1→L7 순서대로 체크. 각 의심 지점을 `{위치, 레벨, 차원, 설명, 근거}` 구조로 기록.

### Step 2: Filter (False Positive 제외)

아래 규칙에 해당하면 결함에서 제외한다. 제거해도 `[FP-XX]` 태그로 보존한다.

**구조적 FP:**
- **FP-S1**: 빈 값(`[]`, `{}`, `null`)이 fetch/setState/dispatch로 즉시 덮어쓰이면 FP. 조건부 덮어쓰기이면 FP 아님.
- **FP-S2**: test/, mock/, fixture/, debug_ 경로의 하드코딩 값은 severity 하향. 생산 모듈을 import하는 테스트는 제외 안 함.
- **FP-S3**: 프레임워크가 보장하는 값의 검증 부재는 FP. 외부 API 응답은 프레임워크 보장 아님.

**데이터 FP:**
- **FP-D1**: 변환(parseInt, Number, int()) 직후 검증(isNaN, try/except)이 같은 블록에 있으면 FP.
- **FP-D2**: `?.` 또는 `.get(key, default)`로 접근하는 필드의 nullable 경고는 FP. 결과값을 non-null 컨텍스트에서 사용하면 FP 아님.
- **FP-D3**: typeof/isinstance/Array.isArray 조건문 **내부**의 변수 사용은 FP.
- **FP-D4**: `??`/`||`/`or`로 디폴트 설정 + 디폴트가 도메인적으로 합리적이면 FP. 비합리적 디폴트(가격 0, 수량 -1)이면 FP 아님.
- **FP-D5**: 모든 호출 경로에서 상위 검증이 실행되면 FP. 일부 경로만이면 FP 아님.

**통합 FP:**
- **FP-U1**: 같은 함수 스코프 내에서 write→read가 보장되면 FP. 조건부 write + 무조건 read이면 FP 아님.

### Step 3: Classify

남은 의심 지점에 3축 분류 (Level × Severity × Confidence) + 8-Dimension 태그.

### Step 4: Cross-check + Self-check

**4a. Cross-check:**
같은 데이터 값의 다른 경계에서 동일 문제 재현 확인. 재현됨 → 심각도 승격, 신뢰도 HIGH. 역방향: "이 결함이 없다면 어떤 증거가 있어야 하는가?" → 그 증거를 찾아본다.

**4b. Self-check (반드시 수행):**

```
Self-check 체크리스트:
□ 보고한 파일:라인이 실제로 존재하는가? → Read로 재확인
□ 보고한 소스→목적 매핑이 정확한가? → 양쪽 코드를 재읽기
□ "매핑 누락"이라 했는데 다른 경로로 매핑되는 것은 아닌가?
□ "가드 없음"이라 했는데 상위 함수에서 이미 검증하는 것은 아닌가?
□ FP 제외 규칙 9개를 다시 한번 적용했는가?
```

Self-check에서 오판 발견 시 `[SELF-CHECK RETRACTED]` 태그로 철회.

### Step 5: Verdict

최하위 실패 레벨로 판정:

| 판정 | 조건 | 후속 |
|------|------|------|
| **SOUND** | L1-L7 전부 통과 | 검증 완료 보고 |
| **DEGRADED** | L1-L4 통과, L5-L6 일부 실패 | 엣지케이스 위험 테이블, 리뷰 후 진행 가능 |
| **BROKEN** | L1-L3 통과, L4+ 실패 | BLOCKER 수정 필수, 수정 후 재검증 |
| **UNWIRED** | L1-L2 통과, L3 실패 | 연결 작업 필요 |
| **HOLLOW** | L1/L2 실패 | 구현 필요 |

L7 결과에 따른 조정:
- L7에서 역조건 실패 발견 → 해당 레벨 재평가 (승격 가능)
- L7에서 고위험 가정 다수 → DEGRADED → BROKEN 승격 가능

### Regression Gate (재검증 시)

1. 이전 ISSUES 항목들을 재검증 (해결되었는지)
2. 이전 SOUND 경계도 샘플링 재검증 (수정이 다른 곳을 깨뜨리지 않았는지)
3. 새로 깨진 항목 → "REGRESSION" 태그 + BLOCKER

---

## Structured Return

모든 리포트에 다음 2개 섹션이 **필수** 포함된다:

```
### L7 Inversion 검증
| 원래 판정 | 역조건 질문 | 확인 결과 | 판정 변경 |
|-----------|-----------|----------|----------|
Inversion 결과: {N}건 중 {M}건 유지, {K}건 판정 변경

### Self-check 결과
- 보고 결함: {N}건
- Self-check 확인: {M}건
- 철회 [SELF-CHECK RETRACTED]: {K}건
- FP 제외 [FP-XX]: {J}건
```

### 판정별 출력 형식

**공통 헤더** (모든 판정에 포함):
```
## {emoji} {VERDICT} — {모드}: {대상}
검증 범위: {경계 N개, 필드 M개}
레벨 커버리지: L1~L7 각각 ✅/⚠️/❌
```

**SOUND** (`✅`): "모든 검증 항목 통과. FP 제외: {N}건." + 드리프트 내성 등급(🟢/🟡/🔴)

**DEGRADED** (`⚠️`): 결함 카운트 + 수정 액션 테이블. "리뷰 후 진행 가능."
```
| # | 위치 | Level | 차원 | 결함 | 심각도 | 신뢰도 | 수정 제안 |
```

**BROKEN** (`🔴`): 결함 카운트 + BLOCKER 수정 필수 테이블. "수정 후 재검증 필요."
```
| # | 위치 | Level | 차원 | 결함 | 신뢰도 | 수정 제안 |
```

**UNWIRED** (`🔌`): 연결 안 된 지점 테이블. "연결 작업 후 재검증 필요."
```
| # | 아티팩트 | 상태 | 원인 | 수정 제안 |
```

**HOLLOW** (`⬜`): 미구현 항목 테이블. "구현 필요."
```
| # | 대상 | 상태 | 필요 작업 |
```

---

## 안티패턴

1. **SUMMARY/문서 신뢰 금지** — 문서가 "완료"라 해도 코드를 직접 확인하라.
2. **import만 확인 금지** — import 존재 ≠ 사용됨. 실제 호출 확인하라.
3. **단일 경로 확인 금지** — 프리뷰, 테스트, 본 파이프라인 등 모든 소비 경로를 확인하라.
4. **소스 미확인 매핑 금지** — 소스 타입을 Read로 읽지 않고 매핑 검증하지 마라.
5. **가드 과잉 제안 금지** — L5 미통과이면서 신뢰도 MEDIUM 이상인 지점만 가드 제안.
6. **Deep 단일 에이전트 결론 금지** — 한 에이전트만으로 BLOCKER 판정하지 마라. 크로스 검증 후 판정.

### 리포트 완성도 체크리스트

리포트 제출 전 확인:
- [ ] 7-Level 커버리지 (L1~L7 각각 ✅/⚠️/❌)
- [ ] L7 Inversion 검증 테이블
- [ ] Self-check 결과
- [ ] 5-State Verdict
- [ ] 수정 액션 테이블 (BROKEN/DEGRADED 시)

---

## 다른 스킬과의 역할 분담

- **pipeline-ops**: 파이프라인 실행 오류, 장애 진단, HTTP 에러 → deep-QA 검증 중 실행 오류 발생 시 라우팅
- **reframe**: 방향 자체에 의문이 생기면 라우팅
