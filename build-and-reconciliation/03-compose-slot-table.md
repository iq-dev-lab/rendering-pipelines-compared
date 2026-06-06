# Compose — Slot Table 위치 기억

---

## 🎯 핵심 질문

- Slot Table은 무엇이고, *왜 gap buffer*인가? (텍스트 에디터 자료구조가 UI에 등장하는 이유)
- "호출 위치(positional memoization)"가 정체성이라는 말의 정확한 의미는?
- `remember`는 어떻게 *같은 자리*에 같은 값을 돌려주는가?
- 컴파일러는 `@Composable` 함수에 무엇을 박아 넣는가? — `$composer`, `restartable`, `skippable`.
- React Fiber와 비교해 왜 Compose는 *자동으로* 적은 함수만 재호출되는가?

---

## 🔍 왜 이게 존재하는가

다음 함수를 보자.

```kotlin
@Composable
fun Greeting(name: String) {
    val time = remember { System.currentTimeMillis() }
    Text("Hello $name, started at $time")
}
```

`Greeting("Ada")`가 두 번 호출된다. 두 번째 호출에서 `time`은 *첫 번째와 같은 값*이어야 한다. 어떻게? React라면 `useState`/`useMemo`로 컴포넌트 인스턴스에 매단다. 하지만 `@Composable`은 그냥 함수다 — 인스턴스가 없다.

해답: **호출이 일어난 *위치*를 키로 쓴다.** 코드의 어느 자리에서 호출되었는지가 정체성이다. 이를 보관하는 자료구조가 **Slot Table**이다.

```
호출 트리                Slot Table (1D 배열)
─────────                ───────────────────
Greeting("Ada")          [ group(Greeting),
  └─ remember             remember-slot=12345...,
  └─ Text                  group(Text), ...
                          ]
```

함수를 한 번 호출하면 Slot Table의 "현재 커서"가 앞으로 진행하면서 슬롯을 읽거나 쓴다. 두 번째 호출에서는 같은 커서 경로를 따라가며 *이미 있는 값을 재사용*한다.

---

## 😱 흔한 오해

### Before: "`remember`는 변수처럼 그냥 값을 저장한다"

표면적으로는 그렇게 보이지만, `remember`의 본질은 **호출 위치를 키로 한 캐시 조회**다. 같은 함수를 두 곳에서 호출하면 두 개의 다른 슬롯에 저장된다. 같은 자리에서 조건문에 따라 분기하면 *어느 분기였는지*에 따라 다른 슬롯이 된다 — 그래서 `key()`가 필요해진다.

### Before: "Compose는 React보다 무조건 빠르다"

조건부로 맞다. Compose는 *변경 감지를 컴파일러가 자동화*하기 때문에 평균적으로는 React보다 함수 호출을 적게 한다. 하지만 Slot Table 유지 비용, `MutableState` 구독 추적 비용은 그만큼 든다. 작은 트리에서는 React와 큰 차이가 없다.

---

## ✨ 올바른 이해

### After: "함수 호출 = 트리 구성 = 슬롯 진입"

`@Composable` 함수를 호출한다는 것은 *Slot Table의 한 그룹에 진입*한다는 뜻이다. 함수가 끝나면 그룹을 닫는다. 함수 내부의 `remember`, 자식 `@Composable` 호출 모두 *그 그룹 안의 슬롯*이 된다. 즉 함수 호출 트리와 Slot Table은 *같은 것의 두 표현*이다.

### After: "리컴포지션은 *부분 재실행*이다"

`MutableState`의 값이 바뀌면, 그 state를 읽었던 *최근접 restartable group*만 다시 실행된다. 부모 함수는 호출되지 않는다. 이게 React와의 가장 큰 차이다 — React는 변경된 컴포넌트의 *경로 위 부모들*도 호출되지만, Compose는 *해당 그룹*만 호출된다.

---

## 🔬 내부 동작 원리

### 1. Slot Table = Gap Buffer

Slot Table은 텍스트 에디터에서 흔히 쓰이는 **gap buffer** 자료구조다.

```
[ A B C D E _ _ _ _ F G H ]
              ↑gap
```

커서(gap) 위치에서 삽입/삭제는 O(1), 다른 위치는 gap을 이동시켜야 한다. UI 트리도 *연속적으로 순회*되므로 gap buffer가 잘 맞는다. 트리를 위에서 아래로 훑는 동안 gap이 *함께 이동*한다.

### 2. 컴파일러가 박는 것 — `$composer`

```kotlin
// 개발자가 쓰는 코드
@Composable fun Greeting(name: String) {
    Text("Hello $name")
}

// 컴파일러가 변환한 후 (개념)
fun Greeting(name: String, $composer: Composer, $changed: Int) {
    $composer.startRestartGroup(키=호출위치해시)
    if ($changed and 0b0001 != 0 || $composer.changed(name)) {
        Text("Hello $name", $composer, ...)
    } else {
        $composer.skipToGroupEnd()  // ← 자동 skip
    }
    $composer.endRestartGroup()?.updateScope { ... }
}
```

`$changed` 비트마스크는 *각 파라미터가 바뀌었는지*를 호출자가 알려준다. 바뀌지 않았다면 통째로 skip. 이게 `React.memo`를 *컴파일러가 모든 함수에 자동으로* 붙이는 것에 해당한다.

### 3. 호출 위치 키 (positional key)

```kotlin
Column {
    Text("A")  // key = (Column$1, Text$1)
    Text("B")  // key = (Column$1, Text$2)
}
```

같은 `Text`를 두 번 호출했어도 *위치가 다르면 다른 슬롯*. 컴파일러가 각 호출 사이트마다 고유 키를 부여한다.

조건 분기:

```kotlin
if (cond) Text("A") else Text("B")
```

이건 *같은 슬롯*에서 분기가 바뀐 것. 그래서 `cond`가 토글되면 슬롯 안의 내용이 교체된다. 만약 *같은 슬롯을 다른 정체성으로* 보고 싶다면 `key(cond)`로 감싸 분리해야 한다.

### 4. 리스트와 `key()`

```kotlin
LazyColumn {
    items(list, key = { it.id }) { item ->
        Row(...)
    }
}
```

`key`가 없으면 슬롯은 *위치*만으로 매칭된다. 리스트 중간 삽입 시 이후 항목이 전부 *다른 슬롯*으로 인식되어 `remember` 상태가 어긋난다. React/Flutter의 key 누락 함정과 *정확히 같은 문제, 같은 해법*.

### 5. 나란히 — React Fiber vs Compose Slot Table

```
[React Fiber]
  자료구조:  객체 트리 두 벌 (current + work-in-progress)
  정체성:    JSX 트리 위치 + key
  변경 감지: 부모부터 자식까지 재호출 → memo로 잘라냄
  메모리:    트리 2배, GC 압박

[Compose Slot Table]
  자료구조:  1D gap buffer (단일)
  정체성:    호출 위치 해시 + key()
  변경 감지: state 읽은 그룹만 재호출 (컴파일러 자동)
  메모리:    1배, GC 최소
```

핵심 차이: React는 *두 트리를 비교*하지만, Compose는 *같은 슬롯 위에 덮어쓰면서 바뀐 곳만 표시*한다. 그래서 Compose는 별도 diff 패스가 거의 없다.

> Slot Table의 자세한 메모리 레이아웃, group/node slot 구조, anchor/movable content는 [jetpack-compose-internals-deep-dive]의 "SlotTable internals" 챕터로 위임. 본 문서는 *왜 그게 React/SwiftUI/Flutter의 답과 다른가*에 집중.

---

## 💻 실전 실험

### 실험 1 — Layout Inspector로 recomposition count 보기

Android Studio Layout Inspector에서 "Recomposition Counts"를 켠다. state를 바꾸며 어느 `@Composable`만 카운트가 올라가는지 본다. *변경된 state를 읽은 함수*만 증가한다.

### 실험 2 — `@Stable` annotation 차이

```kotlin
class User(val name: String)
// vs
@Stable class User(val name: String)
```

`@Stable`이 없으면 컴파일러는 *바뀌었을 수도 있다*고 가정해 skip하지 않는다. data class는 자동 stable로 추론된다. Compose 성능 튜닝 = *stability* 튜닝이라 해도 과언이 아니다.

### 실험 3 — `key()`로 정체성 분리

```kotlin
for (item in items) {
    key(item.id) {
        Row { Text(item.name) }
    }
}
```

`key()` 없이도 동작하지만, 리스트 중간 삭제/삽입 시 `remember`된 상태(애니메이션 진행도 등)가 엉뚱한 항목으로 옮겨간다. React의 `key`와 *정확히 같은 역할*.

---

## 📊 측정

100개 항목 `LazyColumn`에서 가운데 1개 항목의 텍스트 변경

| 시나리오 | 재호출되는 @Composable | 메모리 변동 |
|---|---|---|
| `@Stable` + key 적절 | 1 | 0 |
| stable 추론 실패 | ~3 (해당 row 주변) | 작음 |
| key 누락 + 삽입 | 삽입 위치 이후 전부 | 큼 |

> 상세 프로파일링: [jetpack-compose-internals-deep-dive]의 "Recomposer/Snapshot" 챕터.

---

## 🤔 트레이드오프

| 측면 | ✅ Compose의 장점 | ❌ 단점 |
|---|---|---|
| 자동 skip | 컴파일러가 stability 추적 → memo 불필요 | stability 추론 실패 시 침묵의 성능 저하 |
| 메모리 | Slot Table 1벌, GC 최소 | 위치 기반이라 디버깅 난이도 ↑ |
| 학습 | `@Composable` = 함수, 모델 단순 | `remember`/`key()`의 의미 깊이 이해 필요 |
| 도구 | Layout Inspector recomposition count 강력 | React DevTools보다 생태계 얕음 |

---

## 📌 핵심 정리

1. Slot Table은 **호출 위치 기반 메모리**다. 자료구조는 gap buffer.
2. 컴파일러가 모든 `@Composable`에 `$composer` 인자를 박아 *자동 skip* 코드를 생성한다.
3. `remember`는 *변수*가 아니라 *호출 위치 키 캐시*다.
4. 리컴포지션 단위는 *state를 읽은 가장 가까운 restartable group*이다.
5. `key()`는 React `key`, Flutter `Key`와 같은 문제의 같은 답 — *위치 ≠ 정체성*일 때 필요.
6. React가 *두 트리를 비교*한다면, Compose는 *하나의 슬롯 테이블을 덮어쓴다*.
7. 깊은 구현은 [jetpack-compose-internals-deep-dive]에 위임. 본 챕터의 역할은 *4 플랫폼 중 Compose의 위치 잡기*.

---

## 🤔 생각해볼 문제

**Q1.** 왜 Compose는 *gap buffer*를 선택했나? 트리 구조를 그대로 메모리에 두면 안 되는가?

> 해설: 가능하지만 비효율적이다. 트리 노드 객체를 매번 할당하면 GC 압박이 크다. 1D gap buffer는 *연속 메모리*에 슬롯을 두어 캐시 친화적이고, 트리 순회 패턴이 *위→아래 선형*이라 gap 이동 비용도 작다. 이는 텍스트 에디터에서 gap buffer를 쓰는 이유와 같다.

**Q2.** `key()`를 빠뜨렸을 때 발생하는 문제를 React의 `key` 누락과 비교하라.

> 해설: 본질적으로 같다 — *위치를 정체성으로 오인*해, 항목이 재배치되면 *상태가 엉뚱한 항목으로 이동*한다. React에서는 DOM 노드와 그 안의 input 상태가 어긋나고, Compose에서는 `remember`된 값이 다른 항목에 가 붙는다. 같은 문제의 동형 사상.

**Q3.** Compose가 컴파일러 지원 없이 (예: Kotlin 표준 라이브러리만으로) 같은 동작을 구현할 수 있을까?

> 해설: 어렵다. 핵심은 *호출 위치별 키 생성*인데, 이는 컴파일 타임에 코드 위치 정보를 박지 않으면 런타임에는 함수 호출과 그 위치를 연결할 수 없다 (스택 트레이스로 가능하지만 너무 비싸다). React가 `useState` 호출 *순서*에 의존한 것도 같은 제약의 다른 답.

---

<div align="center">

**[⬅️ 이전: React Fiber](./02-react-fiber.md)** | **[다음: SwiftUI AttributeGraph ➡️](./04-swiftui-attributegraph.md)**

</div>
