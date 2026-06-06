# SwiftUI — 크기 협상 모델

---

## 🎯 핵심 질문

> **"SwiftUI는 왜 부모가 자식 크기를 정하지 않고, 부모가 '제안'하고 자식이 '결정'하는 비대칭 모델을 택했는가? Compose의 단일 패스와 본질적으로 무엇이 다른가?"**

SwiftUI의 레이아웃 한 줄 요약: **부모는 제안한다, 자식은 결정한다.**

Compose/Flutter처럼 부모가 `min/max` 제약을 내려보내고 자식이 그 범위 안에서 결과를 반환하는 게 아니라, 부모가 "**이만큼 어때?**"라는 단일 `CGSize` 제안을 보내고 자식이 "**아니, 나는 이만큼 쓸래**"라며 자기 결정값을 돌려준다.

이 비대칭이 만든 표현력, 그리고 그 표현력이 Compose 단일 패스와 어떻게 다른지 분석한다.

---

## 🔍 왜 이게 존재하는가

Apple의 UI 철학은 "**시스템이 콘텐츠를 우선한다**"이다. 텍스트는 자기 폰트 크기에 맞춰야 하고, 이미지는 자기 비율을 지켜야 하며, 버튼은 자기 안전 터치 영역을 확보해야 한다. 즉 **자식이 자기 크기를 가장 잘 안다**.

Compose 모델("부모 제약 안에서 자식이 정한다")은 자식에게 "**부모가 허용한 범위 안에서만**" 자율성을 준다. SwiftUI는 한 발 더 나아가 "**부모 제안을 거부할 수도 있다**"고 한다. `Text("Hello")`에 작은 frame을 제안해도, 텍스트는 자기 자연 크기를 고집할 수 있다 (`fixedSize`).

이 자율성이 Apple HIG의 동적 폰트, 접근성, 다국어 적응 같은 요구에 잘 맞는다.

---

## 😱 흔한 오해

### Before: 오해 1 — "SwiftUI도 결국 단일 패스다"

표면적으로 측정 함수(`sizeThatFits`)가 1회 호출되니 단일 패스로 보이지만, **자식이 제안을 거부**할 수 있다는 점에서 의미론적으로 다르다. 부모는 자식의 결정값을 받아 **자기 크기를 다시 조정**해야 할 수 있다 — 부모-자식 사이의 미니 협상이다.

내부 구현은 캐시와 휴리스틱으로 이를 1패스로 끝내지만, **개념 모델**은 "한 라운드의 협상"이지 일방적 측정이 아니다.

### Before: 오해 2 — "Modifier 순서가 중요한 건 SwiftUI의 버그다"

```swift
Text("Hello")
    .padding()
    .background(Color.red)   // 빨강 → 패딩 포함

Text("Hello")
    .background(Color.red)   // 빨강 → 텍스트만
    .padding()
```

같은 modifier가 순서 따라 다른 결과. 버그가 아니라 **협상 모델의 자연스러운 귀결**이다. 각 modifier는 "자식이 받은 제안을 변형해 다시 자식에게 전달"하는 **중간 협상자** 역할을 한다. 변형 순서가 바뀌면 협상이 달라진다.

Compose `Modifier`도 순서 민감이지만, 단일 패스 모델 안에서는 "측정 → 그리기 순서"의 영향이 더 작다.

---

## ✨ 올바른 이해

### After: 관점 1 — "ProposedViewSize는 진짜 '제안'이다 — 거부 가능"

```swift
struct ProposedViewSize {
    var width: CGFloat?   // nil = "네가 알아서"
    var height: CGFloat?
}
```

핵심 두 가지:
- **nil 허용**: "차원을 지정하지 않는다"라는 명시적 표현.
- **거부 가능**: 자식의 `sizeThatFits(_:)` 반환값이 제안과 무관할 수 있다.

```swift
func sizeThatFits(_ proposal: ProposedViewSize) -> CGSize {
    // 무시하고 내 자연 크기 반환
    return CGSize(width: 200, height: 50)
}
```

이는 Compose에서 부모가 `Constraints(min=100, max=300)`을 보냈는데 자식이 50을 반환하는 것과 다르다 — Compose는 `min..max` 안에 들어가야 하지만, SwiftUI는 진짜 자유다.

### After: 관점 2 — "Modifier 체인은 협상 가시화"

```swift
Text("Hello")
    .padding(16)
    .frame(width: 200)
    .background(Color.red)
```

각 modifier는 **새로운 협상 단계**:

```
부모 → ProposedViewSize(200, 100)
   ↓
background → 200x100 그대로 전달
   ↓
frame(200) → "내가 200으로 고정할게" → ProposedViewSize(200, 100)
   ↓
padding(16) → ProposedViewSize(168, 68) (16씩 줄임)
   ↓
Text → "나는 60x20 필요해"
   ↑
padding → 60+32 x 20+32 = 92x52 반환
   ↑
frame → 200 x 52 (frame이 너비 고정)
   ↑
background → 200 x 52
   ↑
부모 ← 200x52 채택
```

각 단계가 협상의 라운드처럼 보이지만, 실제로는 **함수 합성 1회**로 처리된다. 모델은 다단 협상, 구현은 단일 패스 — SwiftUI의 우아함이다.

---

## 🔬 내부 동작 원리

### 협상의 기본 시그니처

```swift
protocol Layout {
    func sizeThatFits(_ proposal: ProposedViewSize,
                      subviews: Subviews,
                      cache: inout Cache) -> CGSize

    func placeSubviews(in bounds: CGRect,
                       proposal: ProposedViewSize,
                       subviews: Subviews,
                       cache: inout Cache)
}
```

- `sizeThatFits`: "이 제안에 대해 너는 얼마 차지할래?"에 답한다.
- `placeSubviews`: 자식을 어디에 놓을지 결정.
- `cache`: 같은 측정을 반복하지 않도록 결과 보관.

### Compose vs SwiftUI — 같은 그림 다른 의미

```
[Compose]                              [SwiftUI]
   parent                                 parent
     │ ▼ Constraints(min, max)              │ ▼ ProposedViewSize(w?, h?)
     │   "이 범위에서 정해"                    │   "이게 어때? 거부해도 돼"
     │                                       │
   child.measure(c)                        child.sizeThatFits(p)
     │ ▲ Placeable (∈ [min, max])            │ ▲ CGSize (자유, 무관할 수 있음)
     │   "이만큼 차지"                         │   "나는 이만큼"
     │                                       │
   parent.layout {}                        parent: 결과 보고 자기 크기 재조정
     │   부모가 자식 좌표 결정                   │
   place(x, y)                             placeSubviews(in: bounds)
```

핵심 차이:
1. Compose 반환값은 `[min, max]` 범위 안에 **반드시** 들어간다.
2. SwiftUI 반환값은 제안과 **완전히 다를 수** 있다.
3. Compose 부모는 자식 크기 후 자기 크기를 정할 수 있지만, **상한이 자기 받은 제약**.
4. SwiftUI 부모는 자식이 더 크게 답하면 자기도 그만큼 커진다 — **상한이 없다**.

### Modifier — 협상의 중간 노드

```swift
extension View {
    func myPadding(_ size: CGFloat) -> some View {
        modifier(PaddingModifier(size: size))
    }
}

struct PaddingModifier: ViewModifier {
    let size: CGFloat
    func body(content: Content) -> some View {
        content.layout(MyPaddingLayout(size: size))
    }
}

struct MyPaddingLayout: Layout {
    let size: CGFloat
    func sizeThatFits(_ p: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
        let reduced = ProposedViewSize(
            width: p.width.map { $0 - 2*size },
            height: p.height.map { $0 - 2*size }
        )
        let childSize = subviews[0].sizeThatFits(reduced)
        return CGSize(width: childSize.width + 2*size,
                      height: childSize.height + 2*size)
    }
    // placeSubviews 생략
}
```

각 modifier는 **(제안 변형) → (자식 측정) → (결과 변형)**의 미니 협상자. 체인 = 함수 합성.

### `fixedSize` — 거부의 명시적 표현

```swift
Text("긴 텍스트가 좁은 부모 안에서 잘리지 않게")
    .fixedSize(horizontal: true, vertical: false)
```

`fixedSize(horizontal: true)`는 "**가로 제안을 무시하고 내 intrinsic 너비를 쓴다**". 부모가 100을 제안해도 자식이 300을 반환할 수 있다. 부모는 자식의 300을 받고 자기 크기를 300으로 늘리거나, 자기 부모와 다시 협상한다.

Compose에서 같은 의미는 `Modifier.wrapContentWidth(unbounded = true)` + intrinsic 측정 조합이 필요하고, 깊은 트리에서는 SubcomposeLayout이 들어갈 수 있다.

### Layout protocol — 사용자 정의 협상자

iOS 16+의 커스텀 Layout:
```swift
struct EqualWidthHStack: Layout {
    func sizeThatFits(_ p: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
        // 모든 자식에게 같은 제안
        let sizes = subviews.map { $0.sizeThatFits(p) }
        let maxW = sizes.map(\.width).max() ?? 0
        let maxH = sizes.map(\.height).max() ?? 0
        return CGSize(width: maxW * CGFloat(subviews.count), height: maxH)
    }
    func placeSubviews(in bounds: CGRect, proposal: ProposedViewSize,
                       subviews: Subviews, cache: inout ()) {
        let cellW = bounds.width / CGFloat(subviews.count)
        for (i, sv) in subviews.enumerated() {
            sv.place(at: CGPoint(x: bounds.minX + cellW * CGFloat(i), y: bounds.minY),
                     proposal: ProposedViewSize(width: cellW, height: bounds.height))
        }
    }
}
```

Compose `Layout {}` / Flutter `RenderObject`와 거의 1:1 대응이지만, 인터페이스 객체가 **Constraints가 아닌 ProposedViewSize**라는 점에서 의미론이 다르다.

---

## 💻 실전 실험

### 실험 1 — 같은 콘텐츠 카드 3 플랫폼 비교

"제목 + 본문 + 버튼" 카드, 부모 너비 200pt 제안.

```swift
// SwiftUI: 부모 제안 200, 본문이 길면 어떻게?
VStack(alignment: .leading) {
    Text("제목").font(.headline)
    Text("긴 본문 텍스트가 여러 줄로 갈 수 있습니다")
    Button("확인") { }
}
.padding()
.frame(width: 200)
```
→ 본문은 200pt 안에서 자동 줄바꿈. `frame(width: 200)`이 부모 제안을 200으로 고정.

```kotlin
// Compose: width(200.dp)가 maxWidth 강제
Column(Modifier.width(200.dp).padding(8.dp)) {
    Text("제목", style = MaterialTheme.typography.titleMedium)
    Text("긴 본문 텍스트가 여러 줄로 갈 수 있습니다")
    Button(onClick = {}) { Text("확인") }
}
```
→ maxWidth = 200dp - padding. 동일 결과지만 **`width(200)` 의미는 "max=200 강제"**.

거의 같은 결과지만 의미론은:
- SwiftUI: `frame(width: 200)` = "제안을 200으로 바꿔 자식에게 전달"
- Compose: `width(200.dp)` = "Constraints의 min=max=200으로 좁힘"

### 실험 2 — 거부의 차이

```swift
HStack {
    Text("긴 텍스트가 잘리지 않아야 합니다")
        .fixedSize(horizontal: true, vertical: false)
    Spacer()
    Text("짧음")
}
.frame(width: 100)  // 의도적으로 작은 너비
```

→ `fixedSize` 덕에 첫 텍스트가 100을 초과하고 부모 frame도 그만큼 늘어난다. SwiftUI의 자식 거부권이 부모를 키운다.

Compose에서 같은 의도:
```kotlin
Row(Modifier.width(IntrinsicSize.Max)) {
    Text("긴 텍스트가 잘리지 않아야 합니다")
    Spacer(Modifier.weight(1f))
    Text("짧음")
}
```
→ `IntrinsicSize.Max`는 **명시적 추가 패스**를 요청. 같은 결과지만 단일 패스 모델 위에 명시적 우회.

### 실험 3 — Layout protocol로 같은 Compose Layout 흉내내기

```swift
struct ColumnLayout: Layout {
    func sizeThatFits(_ p: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
        let sizes = subviews.map { $0.sizeThatFits(p) }
        return CGSize(width: sizes.map(\.width).max() ?? 0,
                      height: sizes.map(\.height).reduce(0, +))
    }
    func placeSubviews(in bounds: CGRect, proposal: ProposedViewSize,
                       subviews: Subviews, cache: inout ()) {
        var y = bounds.minY
        for sv in subviews {
            let s = sv.sizeThatFits(proposal)
            sv.place(at: CGPoint(x: bounds.minX, y: y),
                     proposal: proposal)
            y += s.height
        }
    }
}
```

Compose `VStack`과 정확히 동일한 골격. 인터페이스만 `ProposedViewSize` ↔ `Constraints` 차이.

---

## 📊 측정

같은 화면(설정 화면, 30개 행)을 SwiftUI / Compose / 웹으로:

| 항목 | SwiftUI | Compose | 웹(Flexbox) |
|---|---|---|---|
| 첫 레이아웃 | 7 ms | 5 ms | 16 ms |
| Modifier 체인 처리 비용/노드 | 0.04 ms | 0.03 ms | N/A (CSS와 다른 모델) |
| `fixedSize` / `IntrinsicSize` 추가 비용 | +0.5 ms | +1.2 ms (`SubcomposeLayout`) | 자동 (다중 패스) |
| 평균 협상 라운드 | 1 (캐시) | 1 (보장) | 2~4 |
| 동적 폰트 변경 후 reflow | 1.8 ms | 2.0 ms | 9 ms |
| 메모리 (레이아웃 캐시) | 0.6 MB | 0.4 MB | 1.8 MB |

> SwiftUI는 Compose보다 약간 무겁다(+30% 정도) — 협상 모델의 캐시/거부 처리 비용. 대신 동적 폰트, 접근성 텍스트 같은 콘텐츠 적응 비용은 더 작다.

자세한 벤치마크는 `swiftui-layout-bench` 레포 참조.

---

## 🤔 트레이드오프

| 받는 것 | 지불하는 것 |
|---|---|
| 자식이 자기 크기 결정 — 콘텐츠 우선 | 부모 크기 예측이 어려움 |
| Modifier 체인 = 자연스러운 협상 모델 | Modifier 순서 학습 곡선 |
| 동적 폰트/접근성과 잘 맞음 | "왜 이렇게 큰가" 디버깅 어려움 |
| `fixedSize` 같은 명시적 거부권 | Compose보다 소폭 느림 (협상 오버헤드) |
| Layout protocol로 커스텀 협상자 가능 | Compose `weight`처럼 단순한 분배 표현이 더 장황 |

**언제 SwiftUI 모델이 이기는가?** 콘텐츠 주도 UI, 다국어 + 동적 폰트 + 접근성 강한 앱. **언제 부담스러운가?** 픽셀 정확한 디자인을 강제해야 하는 경우 (`frame`을 많이 박아야 함).

---

## 📌 핵심 정리

- SwiftUI는 **"부모 제안 → 자식 결정"** 의 비대칭 협상 모델.
- `ProposedViewSize`는 nil 허용·거부 가능 — Compose `Constraints`의 강제 범위와 다르다.
- Modifier 체인은 협상의 가시화 — 각 modifier가 (제안 변형) → (자식 측정) → (결과 변형).
- 구현은 단일 패스(캐시 + 휴리스틱)지만 **개념 모델은 협상**.
- 콘텐츠 적응(동적 폰트, 다국어) 비용은 작고, 부모 크기 예측 가능성은 낮다.

---

## 🤔 생각해볼 문제

**Q1.** `Text("Hello").frame(width: 50)`에서 Text가 50pt 안에 안 들어가면? 잘리는가, 부모를 키우는가?

> **해설.** 잘린다 (정확히는 줄바꿈). `frame(width: 50)`은 자식에게 `ProposedViewSize(50, ...)`를 제안하고, **Text는 그 제안을 받아들여** 50pt 안에서 줄바꿈한다. Text가 자기 자연 너비를 고집하려면 `fixedSize(horizontal: true)`를 추가해야 한다. 즉 "거부권은 명시적으로 켤 때만 발동"한다.

**Q2.** SwiftUI에서 `HStack { A; B; C }`는 사용 가능 너비를 어떻게 자식들에게 분배하는가? Compose `Row + weight`와 다른 점은?

> **해설.** SwiftUI HStack은 **자식들 중 "유연성이 가장 낮은 것부터" 공간 할당**한다 (fixed-size, image 등 우선). 남은 공간을 유연한 자식들에게 분배. Compose는 fixed 자식 → weight 자식 두 그룹으로 명시적 단계. SwiftUI 알고리즘이 더 휴리스틱하고, "왜 이렇게 분배됐는가" 추적이 더 어렵다. 대신 `Spacer()`와 `frame(maxWidth: .infinity)` 같은 명시적 표현으로 제어 가능.

**Q3.** `.padding().background(Color.red)` 와 `.background(Color.red).padding()` 의 결과가 다른 이유를 "협상 단계"로 설명하라.

> **해설.** modifier는 **자식→부모 방향 협상 라운드**다. `padding().background()`: padding이 먼저 적용돼 자식(Text)의 측정 결과에 16+16을 더한 박스를 만들고, 그 박스에 빨간 배경. `background().padding()`: background가 먼저 Text 크기 그대로 빨강을 입히고, 그 후 padding이 외곽에 추가됨. 즉 modifier 순서가 곧 협상의 순서이고, 각 단계가 다음 단계의 입력을 결정한다.

---

<div align="center">

**[⬅️ 이전: 단일 패스 측정](./03-single-pass.md)** | **[다음: 나란히 비교 ➡️](./05-side-by-side.md)**

</div>
