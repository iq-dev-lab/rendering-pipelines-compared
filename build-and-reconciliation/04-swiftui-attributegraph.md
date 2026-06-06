# SwiftUI — AttributeGraph 의존성 추적

---

## 🎯 핵심 질문

- AttributeGraph는 무엇이고, 왜 SwiftUI는 *트리*가 아니라 *그래프*를 선택했는가?
- View가 `struct`(값 타입)인데 정체성은 어떻게 유지되는가?
- `@State`, `@Binding`, `@ObservedObject`는 그래프 위에서 *어떤 역할*인가?
- "body 평가가 invalidate된다"는 말의 정확한 의미는?
- React/Compose와 비교해 SwiftUI는 *가장 좁은 갱신 단위*를 어떻게 달성하는가?

---

## 🔍 왜 이게 존재하는가

SwiftUI의 View는 값 타입(struct)이다.

```swift
struct Counter: View {
    @State var count = 0
    var body: some View {
        VStack {
            Text("Hello")
            Text("Count: \(count)")
            Button("+") { count += 1 }
        }
    }
}
```

`Counter` 인스턴스는 매 평가마다 *새로* 만들어진다. 그러면 `@State var count`는 어디에 저장되는가? View 인스턴스에 있는 것 같지만, 실제로는 *프레임워크가 별도 영역*에 보관한다. 그 영역이 **AttributeGraph**의 노드다.

```
SwiftUI 사용자가 보는 것     실제 프레임워크가 다루는 것
─────────────────────         ────────────────────────
Counter (struct)              AttributeGraph
  └─ @State count              ├─ Counter.body (attribute)
  └─ body                       │   ├─ inputs: count, env, ...
                                │   └─ outputs: rendered subtree
                                ├─ count (state attribute)
                                └─ Text.body × 2, Button.body
```

View는 *그래프를 구성하는 선언*일 뿐이고, 실제 동작은 그래프의 **노드 간 의존성**으로 모델링된다.

---

## 😱 흔한 오해

### Before: "SwiftUI는 매번 모든 View를 다시 만든다, 그래서 느릴 것이다"

`View` struct를 만드는 것은 *값 복사* 수준으로 매우 싸다. 진짜 비용은 `body`를 *평가*하는 것이고, 그건 그래프가 *변경된 입력에 의존하는 노드만* 트리거한다. 평균적으로는 React보다 *훨씬 좁게* invalidate된다.

### Before: "`@State`는 그냥 인스턴스 변수다"

아니다. `@State`는 *property wrapper*로, 안에 *프레임워크가 관리하는 저장소 참조*를 감춘다. struct는 매번 새로 만들어지지만, `@State`가 가리키는 저장소는 *그래프 노드*에 영속적으로 묶여 있다. `$count`로 binding을 만든다는 것은 *그 저장소에 대한 참조*를 전달하는 것.

---

## ✨ 올바른 이해

### After: "View 트리는 *선언*이고, AttributeGraph는 *실행 모델*이다"

개발자가 쓰는 View 트리는 컴파일러가 *AttributeGraph*로 풀어쓴다. 그래프의 노드는 *attribute*(계산 가능한 값), 엣지는 *의존성*. 입력이 바뀌면 *그 노드와 그 노드에 의존하는 노드만* invalidate된다.

### After: "변경 단위는 *body 1개*이지만, 호출되는 body는 *의존성이 닿은 것만*"

SwiftUI는 *body 단위로 평가*한다. Compose의 group보다 약간 굵다. 그러나 그래프가 *어느 body가 어느 state에 의존하는지*를 알고 있어서, 무관한 body는 평가 자체가 일어나지 않는다. 결과적으로 invalidate 범위가 가장 좁은 편.

---

## 🔬 내부 동작 원리

### 1. Attribute = 노드, 의존성 = 엣지

```
       count (@State)
         │
         ▼
   Counter.body  ◄── 입력: count
         │
         ▼
   VStack { Text₁, Text₂, Button }
         │           │       │
         ▼           ▼       ▼
       Text₁.body  Text₂.body  Button.body
       (입력: -)   (입력: count)  (입력: count)
```

`count`가 바뀌면 그래프는 `count`의 dependents 목록을 따라 `Counter.body`, `Text₂.body`, `Button.body`를 invalidate한다. `Text₁.body`(상수 "Hello")는 *건드리지 않는다*. 심지어 *Counter.body 평가가 끝난 뒤* Text₂와 Button만 실제로 다시 평가될 수도 있다 — 그래프가 더 세밀하게 추적했다면.

### 2. Identity — `id`와 위치

View struct는 매번 새로 만들어지므로 인스턴스 ID로는 정체성을 잡을 수 없다. 대신 SwiftUI는 **구조적 정체성(structural identity)**을 쓴다.

- *같은 위치에 같은 타입*이면 같은 View로 간주.
- `ForEach`에서는 `id:`로 *명시적 정체성* 부여.
- `.id(value)` modifier로 강제 재생성 가능.

```swift
ForEach(items, id: \.id) { item in
    Row(item: item)
}
```

`id`가 바뀌면 *기존 그래프 노드를 폐기*하고 새로 만든다. 이는 React `key`, Compose `key()`, Flutter `Key`와 동일한 역할.

### 3. `@State` / `@Binding` / `@ObservedObject` — 그래프 진입점

```swift
@State          // 그래프 안에 저장된 attribute
@Binding        // 다른 attribute에 대한 참조
@ObservedObject // 외부 ObservableObject의 변경 신호를 그래프로 끌어옴
@Environment    // 그래프의 상속되는 컨텍스트 attribute
```

모든 property wrapper는 *그래프에 의존성을 등록*하는 메커니즘이다. body 안에서 `count`를 읽는 순간, 그래프는 "이 body는 count에 의존"이라는 엣지를 기록한다.

### 4. 나란히 — SwiftUI vs Compose vs React

```
[React]
  변경 감지: 부모 함수 호출 → 자식 함수 호출 (memo 없으면)
  단위:     컴포넌트 함수 1회 호출
  추적:     없음 (개발자가 memo로 명시)

[Compose]
  변경 감지: state 읽은 group만 재호출 (컴파일러 자동)
  단위:     restartable group
  추적:     Snapshot 시스템이 read 추적

[SwiftUI]
  변경 감지: 입력 attribute 변경 → 의존 body invalidate
  단위:     body 1개
  추적:     AttributeGraph가 read 추적 (컴파일러 + 런타임)
```

세 가지 모두 *읽기 추적*이라는 동일한 기법을 쓰는데, *추적의 입도*가 다르다. SwiftUI가 가장 세밀하다 — body 단위가 아니라 *attribute 단위*로 의존성을 추적할 수 있다(예: `count`가 바뀌었는데 `Text("Count: \(count)")`의 *문자열 attribute*만 다시 계산).

### 5. 왜 그래프인가 — 비-트리 의존성

`@Environment`, `@ObservedObject`는 *트리 구조를 따르지 않는 의존성*이다. 한 ObservableObject가 트리의 여러 곳에서 구독될 수 있다. 트리 자료구조로는 이런 *교차 의존성*을 표현하기 어려워서, 그래프(DAG)가 자연스러운 선택.

> AttributeGraph의 내부 구현(`AGGraph`, `AGAttribute`, `AGSubgraph` 등 비공개 API)과 `_VariadicView` 메커니즘은 [swiftui-internals-deep-dive]의 "AttributeGraph reverse engineering" 챕터로 위임. 본 문서는 *왜 그래프가 답인가*에 집중.

---

## 💻 실전 실험

### 실험 1 — `Self._printChanges()`

```swift
struct Counter: View {
    @State var count = 0
    var body: some View {
        let _ = Self._printChanges()
        VStack { ... }
    }
}
```

콘솔에 어떤 입력 변화로 body가 재평가되었는지 출력된다. 무관한 state 변경 시 메시지가 *나타나지 않는다*는 점을 확인.

### 실험 2 — `@State` vs `@StateObject` vs `@ObservedObject`

같은 ObservableObject를 세 가지 방식으로 보유시키고 부모 재평가 시 동작 차이 관찰. `@StateObject`는 *그래프 노드에 묶여* 유지되고, `@ObservedObject`는 *외부 참조*라 부모가 재평가될 때 새로 들어올 수 있다.

### 실험 3 — `EquatableView`로 강제 비교

```swift
struct Row: View, Equatable {
    let item: Item
    static func == (lhs: Self, rhs: Self) -> Bool { lhs.item.id == rhs.item.id }
    var body: some View { ... }
}

// 사용
EquatableView(content: Row(item: item))
```

그래프가 자동으로 추적하지 못하는 경우 *명시적 동등성*으로 body 평가를 skip할 수 있다. React.memo의 SwiftUI 대응.

---

## 📊 측정

100개 항목 `List`에서 1개 항목의 텍스트 변경

| 시나리오 | 재평가되는 body | 비고 |
|---|---|---|
| `id` 적절 + 단순 state | 1 | 가장 좁은 갱신 |
| 부모에 큰 body | 1 + 부모 1 | 부모 body가 함께 평가될 수 있음 |
| `ObservedObject` 미세분리 | 객체 변경 시 구독한 모든 view | objectWillChange 한 번에 전부 |

> 측정 도구와 시그니처 분석은 [swiftui-internals-deep-dive]의 "Instruments: SwiftUI template" 챕터.

---

## 🤔 트레이드오프

| 측면 | ✅ SwiftUI의 장점 | ❌ 단점 |
|---|---|---|
| 갱신 단위 | 가장 좁음 (attribute 단위까지) | 그래프 구축/유지 비용 |
| 모델 | 의존성이 명시적 | AttributeGraph가 비공개 → 디버깅 어려움 |
| 정체성 | 구조적 정체성으로 자동 | 큰 body는 단위가 굵어져 함정 |
| 통합 | Combine/Observation과 자연 결합 | ObservedObject 단위가 너무 굵을 수 있음 |

---

## 📌 핵심 정리

1. SwiftUI는 트리가 아니라 **AttributeGraph (DAG)**를 실행 모델로 쓴다.
2. View struct는 *그래프를 구성하는 선언*일 뿐, 정체성은 *구조적 위치*가 보유.
3. `@State`/`@Binding`/`@ObservedObject`는 *그래프 의존성 등록 메커니즘*.
4. 입력 attribute 변경 → 의존 노드만 invalidate. *4 플랫폼 중 가장 좁은 단위*.
5. `id`/`ForEach.id`/`.id()`는 React `key`, Compose `key()`, Flutter `Key`와 동형.
6. 비-트리 의존성(`@Environment`, ObservableObject) 때문에 *그래프*가 필연.
7. 깊은 구현은 [swiftui-internals-deep-dive]로 위임. 본 챕터는 *4 플랫폼 비교에서의 위치*.

---

## 🤔 생각해볼 문제

**Q1.** SwiftUI가 트리 대신 그래프를 고른 본질적 이유는?

> 해설: 트리는 *부모-자식*만 표현하지만, SwiftUI는 `@Environment`(상속), `@ObservedObject`(외부 참조), `PreferenceKey`(자식→부모 역방향) 등 *트리 구조를 벗어나는 의존성*이 많다. 이런 교차 엣지를 자연스럽게 표현하려면 DAG가 필요하다. Compose도 비슷한 기능(`CompositionLocal`)이 있지만, 트리 위에 *추가 인덱스*를 두는 방식.

**Q2.** SwiftUI에서 body가 *지나치게 자주* 재평가되는 흔한 원인 3가지는?

> 해설:
> 1. *큰 ObservableObject* — 한 곳이 바뀌면 구독한 모든 view 재평가. `Published` 분리 또는 작은 ObservableObject로 쪼개야.
> 2. *클로저가 매번 새 인스턴스* — `Equatable`이 깨져 그래프가 skip 판단을 못 함.
> 3. *큰 부모 body* — `body` 한 함수에 너무 많이 넣으면 입력 변화가 모두 한 단위로 묶임. 작은 자식 View로 분리.

**Q3.** Compose의 Slot Table과 SwiftUI의 AttributeGraph는 *근본적으로 같은 것*인가?

> 해설: 비슷한 문제(읽기 추적 + 좁은 invalidation)에 대한 다른 답이다. Slot Table은 *호출 위치* 기반의 *위치 인덱스*, AttributeGraph는 *값 의존성* 기반의 *그래프*. 둘 다 컴파일러 + 런타임 협력이 필요하다는 점은 같다. 그러나 자료구조의 형태가 다르고, 그래서 표현 가능한 의존성의 종류가 다르다(SwiftUI가 더 일반적, Compose가 더 효율적).

---

<div align="center">

**[⬅️ 이전: Compose Slot Table](./03-compose-slot-table.md)** | **[다음: Flutter Element ➡️](./05-flutter-element.md)**

</div>
