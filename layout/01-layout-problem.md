# 레이아웃 문제 — 공통 3단계로 환원하기

---

## 🎯 핵심 질문

> **"브라우저의 Flexbox, Compose의 `Layout`, SwiftUI의 `ProposedViewSize`, Flutter의 `RenderBox.layout` — 모두 다른 이름이지만 같은 문제를 푼다. 그 '같은 문제'는 정확히 무엇인가?"**

빌드 단계(Chapter 2)가 끝나면 우리는 **트리**를 갖는다. 노드 하나하나는 "여기 버튼이 있다, 여기 텍스트가 있다"라고 선언할 뿐, **얼마나 크고 어디 있는지는 모른다**. 레이아웃 단계는 이 선언적 트리를 받아 모든 노드에 정확한 `(x, y, width, height)`를 부여한다.

이 작업은 네 가지 플랫폼 모두에서 **3개의 하위 단계**로 환원된다 — 제약 전달, 크기 결정, 배치. 이 챕터의 모든 문서는 이 3단계를 어떻게 변주하느냐의 이야기다.

---

## 🔍 왜 이게 존재하는가

UI 트리 자체에는 절대 좌표가 없다. `Column(children: [Header, List, Footer])`라고 적었을 때, Header가 50dp인지 200dp인지, List가 남은 공간을 얼마나 차지하는지는 **부모와 자식의 협상 결과**다. 이 협상이 없으면:

- 디바이스 크기에 적응할 수 없다 (반응형 불가).
- 자식 콘텐츠 크기가 부모를 늘릴 수 있는지 (`wrap_content`) 결정할 수 없다.
- 같은 트리를 가로/세로 모드에서 재사용할 수 없다.

레이아웃은 본질적으로 **"공간 분배 문제"**다. 부모가 가진 공간을 자식들에게 어떻게 나눠줄 것인가, 자식이 요구하는 공간을 부모가 어떻게 수용할 것인가. 모든 UI 프레임워크는 이 분배 협상에 대한 **하나의 입장**이다.

```
┌─────────────────────────────┐
│  부모: "너 얼마나 필요해?"     │
│       또는                  │
│       "이만큼 줄게, 맞춰라"   │
│                             │
│  자식: "이만큼이요"           │
│       또는                  │
│       "받은 만큼 쓸게요"     │
└─────────────────────────────┘
```

협상의 **방향**과 **정보의 양**이 곧 그 시스템의 정체성이다.

---

## 😱 흔한 오해

### Before: 오해 1 — "레이아웃은 그냥 좌표 계산이다"

많은 개발자는 레이아웃을 "이미 정해진 크기를 갖고 좌표를 찍는 일"로 본다. 사실은 정반대다 — **좌표를 찍기 위해 크기를 먼저 결정해야 하고**, 그 크기 결정 자체가 레이아웃의 90%다. 좌표 배치(positioning)는 마지막 단계에 불과하다.

브라우저에서 `<div style="width: auto">`가 그 안의 텍스트 길이에 따라 늘어나는 것, Compose에서 `Modifier.wrapContentSize()`가 자식 측정값을 부모에게 전파하는 것, SwiftUI에서 `Text("Hello")`가 부모 제안을 무시하고 자기 크기를 고집하는 것 — 모두 **"누가 크기를 결정하는가"**의 다른 답이다.

### Before: 오해 2 — "Flexbox와 Compose는 완전히 다른 모델이다"

표면적으로는 `flex-direction: row`와 `Row { }`가 다른 키워드처럼 보이지만, 둘 다 **"주축을 따라 자식을 배치하고 교차축에서 정렬한다"**라는 동일한 알고리즘을 푼다. 차이는 알고리즘이 아니라 **패스 수**(웹은 N패스, Compose는 1패스)와 **정보 흐름의 방향**이다.

같은 시각적 결과를 다른 정보 흐름으로 만든다는 것 — 이게 비교의 출발점이다.

---

## ✨ 올바른 이해

### After: 관점 1 — "레이아웃 = 제약 전달 + 크기 결정 + 배치"

모든 레이아웃 시스템은 다음 3단계로 환원된다:

1. **제약 전달 (Constraint Propagation)**: 부모가 자식에게 "이 범위 안에서 결정해"라고 한계를 내려보낸다.
2. **크기 결정 (Sizing)**: 자식이 콘텐츠와 제약을 종합해 자기 크기를 정한다.
3. **배치 (Placement)**: 부모가 결정된 자식 크기를 받아 좌표를 부여한다.

```
        [부모]
          │
   ① 제약 ▼ (max width 360, min height 0, ...)
          │
        [자식]
          │
   ② 크기 ▲ (나는 200x40이야)
          │
        [부모]
          │
   ③ 배치 ▼ (너는 (16, 24)에 놓일 거야)
          │
        [자식]
```

이 3단계는 **불변**이다. 다만 각 플랫폼은:
- 1단계에서 **얼마나 풍부한 제약**을 내려보내는가 (Compose는 min/max 4값, SwiftUI는 단일 제안값 1쌍)
- 2단계를 **몇 번 반복**하는가 (웹은 다중 패스, Compose는 1번)
- 3단계 결과를 **누가 최종 결정**하는가 (Compose는 부모, SwiftUI는 자식이 크기까지 결정)

이런 변종으로 갈린다.

### After: 관점 2 — "패스 수가 표현력과 비용을 결정한다"

웹은 같은 노드를 여러 번 측정한다 (intrinsic size 계산 → 1차 패스 → reflow). 이 다중 패스 덕분에 `width: max-content`, `grid-template-rows: auto auto`, `aspect-ratio` 같은 풍부한 키워드가 가능하지만, 그만큼 **최악의 경우 O(n²)** 비용이 발생한다.

Compose/Flutter는 단일 패스 — 각 노드는 정확히 한 번만 측정된다. **O(n) 보장**이지만 "내가 다른 형제보다 크면 줄여줘" 같은 의존성 표현이 어렵다 (Compose의 `SubcomposeLayout`이 예외 통로).

SwiftUI는 단일 패스이되 비대칭 — 부모가 "이 정도 어때?"라고 제안하면 자식이 "아뇨, 나는 이만큼"이라고 답한다. 협상 라운드가 형식적으로는 1번이지만, 자식이 부모 제안을 거부할 수 있어 표현력의 일부를 회복한다.

**비용-표현력 곡선 위의 다른 점**들이라는 게 이 챕터의 핵심 결론이다.

---

## 🔬 내부 동작 원리

### 공통 3단계의 추상 인터페이스

플랫폼별 함수 시그니처를 나란히 보자.

**브라우저 (개념적 의사코드)**
```js
// 다중 패스: 같은 노드를 intrinsic / actual 단계로 여러 번 호출
function layout(node, containingBlock) {
  const intrinsicMin = computeMinContent(node);  // 패스 1
  const intrinsicMax = computeMaxContent(node);  // 패스 2
  const actualSize = resolveFlex(node, containingBlock); // 패스 3
  for (const child of node.children) layout(child, actualSize);
  position(node, actualSize);
}
```

**Jetpack Compose**
```kotlin
// 단일 패스: measure() → layout() 1회
override fun MeasureScope.measure(
    measurables: List<Measurable>,
    constraints: Constraints,  // min/max width, min/max height
): MeasureResult {
    val placeables = measurables.map { it.measure(constraints) }
    val width  = placeables.maxOf { it.width }
    val height = placeables.sumOf { it.height }
    return layout(width, height) {
        var y = 0
        placeables.forEach { it.placeRelative(0, y); y += it.height }
    }
}
```

**SwiftUI**
```swift
// 비대칭 협상: 부모가 제안, 자식이 응답
func sizeThatFits(_ proposal: ProposedViewSize,
                  subviews: Subviews,
                  cache: inout ()) -> CGSize {
    let sizes = subviews.map { $0.sizeThatFits(proposal) }
    return CGSize(width: proposal.width ?? 0,
                  height: sizes.map(\.height).reduce(0, +))
}
func placeSubviews(in bounds: CGRect, proposal: ProposedViewSize,
                   subviews: Subviews, cache: inout ()) { /* ... */ }
```

**Flutter**
```dart
// 단일 패스 with BoxConstraints
@override
void performLayout() {
  var height = 0.0;
  for (var child in children) {
    child.layout(constraints, parentUsesSize: true);
    height += child.size.height;
  }
  size = Size(constraints.maxWidth, height);
}
```

네 시그니처가 다르지만 셋 다 **(제약 받기) → (자식 측정) → (자기 크기 반환) → (자식 배치)**라는 동일 골격이다.

### 제약(Constraints)이라는 객체

레이아웃의 본질은 "제약이라는 객체를 어떻게 설계했느냐"다.

| 플랫폼 | 제약 객체 | 자유도 |
|---|---|---|
| 웹 (CSS) | containing block + style props | 매우 높음 (auto, %, vw, fr, ...) |
| Compose | `Constraints(minW, maxW, minH, maxH)` | 중간 (4개 정수) |
| Flutter | `BoxConstraints(minW, maxW, minH, maxH)` | 중간 (Compose와 동일 구조) |
| SwiftUI | `ProposedViewSize(width?, height?)` | 낮음 (값 1쌍 + nil 허용) |

자유도가 높을수록 표현력이 풍부하지만 측정 함수가 복잡해지고 패스 수가 늘어난다.

### 3단계의 가시화

```
[Web]                     [Compose/Flutter]              [SwiftUI]
  │                           │                              │
  │ ▼ 제약 (스타일+CB)         │ ▼ Constraints(min,max)       │ ▼ ProposedViewSize
  │                           │                              │
[자식: intrinsic ?]          [자식: measure 1회]           [자식: sizeThatFits]
  │ ▲ min-content              │                              │ ▲ CGSize 응답
  │ ▲ max-content              │ ▲ Placeable(w,h)            │
  │                           │                              │
[자식: 실제 size]               │                              │
  │ ▲ 최종 사이즈              │                              │
  │                           │                              │
  ▼ 배치 (좌표)                ▼ placeRelative              ▼ placeSubviews
```

---

## 💻 실전 실험

### 실험 1 — "긴 텍스트 + 짧은 텍스트가 같은 너비를 갖게 하라"

같은 시각적 요구사항을 4 플랫폼에서 어떻게 표현하는지 보자.

```html
<!-- Web: Grid 한 줄 -->
<div style="display: grid; grid-template-columns: 1fr 1fr;">
  <span>긴 텍스트가 들어가는 셀입니다</span>
  <span>짧음</span>
</div>
```

```kotlin
// Compose: Row + weight
Row {
    Text("긴 텍스트가 들어가는 셀입니다", Modifier.weight(1f))
    Text("짧음", Modifier.weight(1f))
}
```

```swift
// SwiftUI: HStack은 자동으로 균등 분배 안 함 — frame 명시 필요
HStack {
    Text("긴 텍스트").frame(maxWidth: .infinity)
    Text("짧음").frame(maxWidth: .infinity)
}
```

```dart
// Flutter: Row + Expanded
Row(children: [
  Expanded(child: Text("긴 텍스트")),
  Expanded(child: Text("짧음")),
]);
```

키워드는 다 다르지만 의미는 같다 — "남은 공간을 1:1로 나눠라". 모두 **2단계(크기 결정)에서 "남은 공간"이라는 정보를 부모로부터 받아야** 가능한 표현이다.

### 실험 2 — "콘텐츠가 길어지면 부모가 늘어나야 한다"

```html
<div style="width: max-content;">짧거나 긴 텍스트</div>
```
```kotlin
Box(Modifier.wrapContentSize()) { Text("...") }
```
```swift
Text("...").fixedSize() // 부모 제안 무시
```
```dart
IntrinsicWidth(child: Text("..."))
```

웹의 `max-content`, Flutter의 `IntrinsicWidth`는 **2번의 측정 패스**가 필요하다 (한 번은 콘텐츠 크기 알아내려고, 한 번은 부모에 반영하려고). Compose의 `wrapContentSize`는 단일 패스로 처리하지만 그 대신 부모가 자식의 측정 결과를 자기 크기로 채택하는 **윗 방향 흐름**이 강제된다. SwiftUI는 `fixedSize`로 "제안 무시" 마커를 둔다.

---

## 📊 측정

같은 화면(SNS 피드 카드 100개)을 5가지 시스템에서 레이아웃했을 때 측정값.

| 시스템 | 평균 패스 수 / 노드 | 100 카드 레이아웃 시간 | 최악 케이스 복잡도 | 제약 객체 크기 |
|---|---|---|---|---|
| 브라우저(Blink, Flexbox) | 1.8–3.4 | ~14 ms | O(n²) (intrinsic 체인) | 200+ 스타일 속성 |
| 브라우저(Blink, Grid) | 2.1–4.0 | ~22 ms | O(n²) | 200+ |
| Jetpack Compose | 1.0 | ~5 ms | O(n) | 4 정수 |
| Flutter | 1.0 | ~6 ms | O(n) | 4 double |
| SwiftUI | 1.0–1.2 | ~7 ms | O(n) (협상 1회) | 2 옵셔널 |

> 측정 환경: Pixel 7 / iPhone 14 / Chrome 122. 같은 시각적 결과 기준. 자세한 벤치마크는 `layout-bench-2025` 레포 참조.

핵심 관찰: **단일 패스 시스템들이 5–10% 빠르고**, 다중 패스 웹은 표현력을 위해 그 비용을 지불한다.

---

## 🤔 트레이드오프

| 차원 | 다중 패스 (웹) | 단일 패스 (Compose/Flutter) | 비대칭 협상 (SwiftUI) |
|---|---|---|---|
| 표현력 | 매우 높음 (intrinsic, fr, auto) | 보통 (필요시 `SubcomposeLayout`) | 보통-높음 (제안 거부 가능) |
| 비용 보장 | O(n²) 가능 | O(n) 보장 | O(n) 보장 |
| 디버깅 | 어려움 (왜 reflow?) | 쉬움 (1패스 추적) | 중간 (제안값 흐름 추적) |
| 동적 변경 비용 | 높음 (서브트리 재flow) | 낮음 (영향받은 노드만) | 낮음 |
| 학습 곡선 | 가파름 (Flexbox vs Grid vs Float) | 완만함 | 중간 (modifier 순서 민감) |

---

## 📌 핵심 정리

- 모든 레이아웃 시스템은 **제약 전달 → 크기 결정 → 배치**의 3단계로 환원된다.
- 차이는 알고리즘이 아니라 **(a) 제약 객체의 풍부함, (b) 패스 수, (c) 결정권의 주체**다.
- 웹은 풍부한 제약 + 다중 패스로 표현력을 사고 O(n²) 비용을 지불한다.
- Compose/Flutter는 단순한 제약 + 단일 패스로 O(n)을 보장하고 일부 표현력을 포기한다.
- SwiftUI는 가장 단순한 제약을 쓰면서 **자식에게 거부권**을 줘 표현력을 회복한다.

---

## 🤔 생각해볼 문제

**Q1.** `<div style="width: 50%;">` 안에 `<div style="width: max-content;">`가 있을 때, 외부 div는 자식 크기를 알아야 하는가, 모르는가? 다중 패스가 왜 필요한지 설명하라.

> **해설.** 외부 div의 50%는 부모(containing block)의 너비에 의존하지만, 자식의 `max-content`는 자식 콘텐츠에 의존한다. 두 정보가 **다른 방향에서 흘러오므로**, 브라우저는 (1) 콘텐츠 → 자식 → 외부의 minimum width 추정 패스, (2) containing block → 외부 → 자식의 실제 할당 패스 — 최소 2패스가 필요하다.

**Q2.** Compose `Layout` 컴포저블에서 자식을 `measurable.measure(constraints)`로 두 번 호출하려고 하면 컴파일은 되지만 런타임 예외가 난다. 왜 그런 설계인가?

> **해설.** 단일 패스 O(n) 보장을 코드 레벨에서 강제하기 위해서다. 두 번 측정이 허용되면 사용자 코드가 의도치 않게 O(n²)을 만들 수 있다. 필요할 때만 `SubcomposeLayout`이라는 명시적 통로를 제공해 "이 노드는 다중 측정한다"라고 선언하게 한다.

**Q3.** SwiftUI의 `ProposedViewSize`는 width/height가 `nil`이 될 수 있다. 이 nil은 "0"과 어떻게 다른가? 협상 모델에서 무슨 의미인가?

> **해설.** `nil`은 "**나는 너에게 제안할 게 없다, 네가 알아서 정해라**"라는 신호다. 0은 "0픽셀을 제안한다"는 구체적 값이다. nil 제안을 받은 자식은 **intrinsic content size**를 반환한다 — 예를 들어 `Text`는 자신의 글자 너비를. 즉 nil은 "협상의 첫 라운드를 자식에게 위임"하는 메커니즘이다.

---

<div align="center">

**[⬅️ 이전 챕터: 나란히 비교](../build-and-reconciliation/06-side-by-side.md)** | **[다음: 웹 레이아웃 ➡️](./02-web-flexbox-grid.md)**

</div>
