# 공통 다섯 단계 — 선언/빌드 → 측정/레이아웃 → 페인트 → 합성 → GPU 래스터

---

## 🎯 핵심 질문

- Browser, Jetpack Compose, SwiftUI, Flutter 네 플랫폼은 정말 *같은* 5단계 파이프라인을 공유하는가?
- 각 플랫폼은 이 5단계를 어떤 이름으로 부르며, 단계 사이의 경계는 어디에 그어지는가?
- "빌드"와 "레이아웃" 사이, "페인트"와 "합성" 사이의 경계가 흐릿한 플랫폼은 어디인가?
- 왜 GPU 래스터화 단계는 4 플랫폼이 *거의 동일*하게 수렴하는가?
- 한 단계에서의 비용이 다른 단계로 전이되는 메커니즘은 무엇인가?

---

## 🔍 왜 이게 존재하는가

UI 프레임워크 비교 글은 보통 "Compose는 좋고 UIKit은 명령형이다" 같은 표면적 비교에 머문다. 그러나 픽셀이 화면에 도달하기까지의 *길*은 어느 플랫폼이든 놀랍게 닮아 있다.

```
선언/빌드(Build)  →  측정/레이아웃(Layout)  →  페인트(Paint)  →  합성(Composite)  →  GPU 래스터(Raster)
   "무엇을"           "어디에/얼마나 크게"      "어떻게 그릴지"     "층을 합쳐서"        "픽셀로"
```

이 다섯 단계가 *왜* 보편적인가? 화면에 무언가를 그리려면 (1) 무엇을 그릴지 결정해야 하고 (2) 좌표와 크기를 정해야 하며 (3) 그리기 명령을 만들어야 하고 (4) 겹치는 층을 합쳐야 하고 (5) 결국 GPU가 픽셀을 채워야 하기 때문이다. 이는 OS, 언어, 프레임워크의 선택을 넘어선 *물리적 제약*에 가깝다.

비교 예시 — 같은 "버튼을 빨갛게" 동작이 네 플랫폼에서 어떻게 표현되는가:

```kotlin
// Jetpack Compose — 선언/빌드 단계
Button(onClick = {}, colors = ButtonDefaults.buttonColors(containerColor = Color.Red)) { Text("OK") }
```

```swift
// SwiftUI — 선언/빌드 단계
Button("OK") {}.tint(.red)
```

```dart
// Flutter — 선언/빌드 단계
ElevatedButton(style: ElevatedButton.styleFrom(backgroundColor: Colors.red), onPressed: () {}, child: Text('OK'))
```

```html
<!-- Browser — 선언/빌드 단계 -->
<button style="background:red">OK</button>
```

표면 문법은 다르지만 이후 4단계(레이아웃→페인트→합성→GPU)는 놀랄 만큼 비슷한 경로를 따른다. 이 레포는 그 *공통 경로*를 추적하는 것이 목적이다.

---

## 😱 흔한 오해

### Before: 오해 1 — "각 플랫폼은 완전히 다른 방식으로 그린다"

신입 개발자는 흔히 Compose의 Slot Table, SwiftUI의 AttributeGraph, Flutter의 Element/RenderObject 트리를 보고 "완전히 다른 세계"라고 느낀다. 그래서 한 플랫폼의 성능 직관을 다른 플랫폼에 적용하는 것을 두려워한다.

```kotlin
// "Compose는 Recomposition이라는 자기만의 신비한 메커니즘이 있다"고 믿는 경우
@Composable
fun Screen(state: State) {
    // 이게 내부적으로 어떻게 도는지 다른 플랫폼과 무관하다고 가정
}
```

실제로 Recomposition은 React의 reconciliation, SwiftUI의 body 재호출, Flutter의 build 메서드 재실행과 *같은 단계*다. 이름만 다르고 역할은 동일하다.

### Before: 오해 2 — "GPU는 플랫폼마다 다르게 쓴다"

```swift
// "Metal을 쓰니까 SwiftUI가 더 빠르다"고 단언하는 경우
Rectangle().fill(.red)  // "이건 Metal로 직접 그리니까..."
```

Compose는 Skia(→Vulkan/OpenGL), SwiftUI는 Metal, Flutter는 Impeller(→Metal/Vulkan), Browser는 SwiftShader/ANGLE을 거쳐 GPU에 도달한다. *최종 GPU 명령*은 결국 삼각형 + 텍스처 + 셰이더로 수렴한다. 차이는 추상화 계층의 두께지 GPU 활용도가 아니다.

---

## ✨ 올바른 이해

### After: 올바른 관점 1 — 5단계는 *기능적 분해*이지 *구현 단위*가 아니다

각 플랫폼은 5단계를 자기 식대로 묶거나 쪼갠다. 예를 들어 Browser는 "Layout"과 "Paint" 사이에 "Layerization"을 별도 단계로 두지만, SwiftUI는 그것을 합성 단계 안에 흡수한다. 그래도 *기능*은 모두 존재한다.

```
공통 5단계 ─┬─ Browser:   Style → Layout → Paint → Composite → Raster
            ├─ Compose:   Composition → Measure/Layout → Draw → CA Layer → Skia/GPU
            ├─ SwiftUI:   body → ViewGraph Layout → DisplayList → CALayer → Metal
            └─ Flutter:   build → Layout → Paint → Layer Tree → Impeller/GPU
```

### After: 올바른 관점 2 — 단계 간 경계가 "*공유 자원*"을 결정한다

빌드 단계가 메인 스레드인지 별도 스레드인지, 페인트가 즉시 모드인지 보존 모드인지가 그 플랫폼의 성능 프로파일을 결정한다.

```
       메인 스레드             |             별도 스레드
─────────────────────────────────────────────────────────
Browser:    JS + Style + Layout + Paint     |  Composite + Raster (Compositor Thread)
Compose:    Composition + Layout + Draw     |  RenderThread (HWUI/Skia)
SwiftUI:    body + Layout + DisplayList     |  Render Server (backboardd)
Flutter:    build + Layout + Paint(on UI)   |  Raster Thread (Impeller)
```

흥미롭게도 "어디에 선을 긋는가"는 모두 다르지만, 모두 *합성 이후*는 별도 스레드라는 공통 패턴을 가진다.

---

## 🔬 내부 동작 원리

### 1단계: 선언/빌드 (Build) — "무엇을 그릴 것인가"

상태(state)로부터 UI 노드 트리를 만드는 단계.

```
Compose:  @Composable 함수 호출 → Slot Table 갱신 → LayoutNode 트리
SwiftUI:  body 평가 → ViewGraph 노드 → AttributeGraph 의존성 갱신
Flutter:  build() 호출 → Widget → Element diff → RenderObject 갱신
Browser:  HTML 파싱 + JS DOM 변경 → Style 재계산 → Render Tree
```

핵심 차이: Browser는 *명령형 DOM 변경*을 흡수해야 하지만, 나머지 셋은 *선언형 재호출*을 흡수한다. 그래서 Browser만 "DOM Mutation Observer"라는 별도 레이어를 가진다. 자세한 내부는 `browser-rendering-deep-dive`, `jetpack-compose-internals-deep-dive` 참조.

### 2단계: 측정/레이아웃 (Layout) — "어디에, 얼마나 크게"

```
┌─────────────────────────────────────────────────────────┐
│ Constraint(부모→자식) + Size(자식→부모) + Position(부모) │
└─────────────────────────────────────────────────────────┘
        ↑ 이 3요소는 4 플랫폼 모두 동일
```

```kotlin
// Compose: Measurable.measure(Constraints) → Placeable
// 자식이 부모 Constraints를 받아 자신의 크기를 돌려준다 — Single-pass
```

```swift
// SwiftUI: sizeThatFits(proposedSize) → size
// 부모가 "이만큼 줄게" 제안 → 자식이 "이만큼 쓸게" 응답 — Negotiation
```

```dart
// Flutter: layout(Constraints, parentUsesSize) → Size
// 부모 Constraints, 자식 Size — Compose와 동일 모델 (사실상 형제)
```

```css
/* Browser: 박스 모델 + Flex/Grid 알고리즘 — Multi-pass 가능 */
.box { width: 100px; }
```

Browser는 *멀티 패스*가 흔하고 (intrinsic size 계산 등), Compose/Flutter는 *싱글 패스*를 원칙으로 한다. SwiftUI는 "Layout protocol"이 도입된 이후 명시적으로 협상 모델을 노출한다.

### 3단계: 페인트 (Paint) — "어떻게 그릴지 명령을 만든다"

여기서 모든 플랫폼이 *디스플레이 리스트*(Display List)를 만든다. 즉시 픽셀을 그리는 게 아니라 "그릴 명령의 목록"을 만든다.

```
Compose:  Canvas API 호출 → DisplayList (RenderNode)
SwiftUI:  Shape/Path → CALayer의 displayList
Flutter:  Canvas → SceneBuilder → LayerTree
Browser:  PaintRecord (Skia SkPicture)
```

핵심: *이 단계까지는 GPU와 무관*하다. 모두 CPU 위에서 "그릴 명령"을 직렬화한다. 자세한 페인트 명령 구조는 `gpu-graphics-deep-dive`에서 깊이 다룬다.

### 4단계: 합성 (Composite) — "층을 합친다"

```
┌──────────────┐
│ Layer A (배경)│ ← 별도 텍스처
├──────────────┤
│ Layer B (스크롤)│ ← 별도 텍스처 (transform만 변경)
├──────────────┤
│ Layer C (FAB)  │ ← 별도 텍스처
└──────────────┘
   └→ 합성기가 Z-order + transform + opacity로 합침
```

여기서 *플랫폼 합성 vs 자체 합성*의 큰 분기가 일어난다(03 문서 주제).

```
Browser:  Compositor (Chrome Viz / cc::LayerTreeHost)
Compose:  HWUI → SurfaceFlinger (OS 합성기)
SwiftUI:  Core Animation → Render Server (OS 합성기)
Flutter:  자체 Layer Tree → Impeller가 모든 픽셀
```

### 5단계: GPU 래스터화 (Raster) — "픽셀로"

```
GLSL/MSL/SPIR-V 셰이더 + VBO(삼각형) + 텍스처
            ↓
       GPU 파이프라인
            ↓
       프레임버퍼 → 디스플레이
```

여기서는 4 플랫폼이 *거의 동일*하다. 모두 결국 삼각형을 래스터하고 텍스처를 샘플링한다. 차이는 셰이더 작성 주체뿐:

| 플랫폼 | 추상화 | 백엔드 |
|---|---|---|
| Browser | Skia | Vulkan/Metal/GL/ANGLE |
| Compose | Skia (Android Graphics) | Vulkan/OpenGL ES |
| SwiftUI | Core Animation | Metal |
| Flutter | Impeller | Metal/Vulkan |

---

## 💻 실전 실험

### 실험 1: 같은 화면을 4 플랫폼에서 그려보고 각 단계 시간 측정

조건: 300개의 카드가 있는 LazyList, 같은 시각 디자인.

```bash
# Browser: Chrome DevTools Performance 탭, "Rendering" 트랙
# Compose: Android Studio Profiler + composition tracing
# SwiftUI: Instruments → SwiftUI 템플릿
# Flutter: DevTools → Performance + Frame Analysis
```

측정 방법: 동일 입력 (스크롤 100ms), 단계별 ms를 기록.

예상 결과: 빌드 단계는 플랫폼별 차이가 크지만(Compose 강점), 합성 이후는 비슷하게 수렴.

### 실험 2: 페인트 단계만 무겁게 만들어 GPU 병목으로 옮겨보기

```kotlin
// Compose: 1000개의 그라디언트
repeat(1000) { Box(Modifier.background(Brush.radialGradient(...))) }
```

```dart
// Flutter: 1000개의 BackdropFilter
ListView(children: List.generate(1000, (_) => BackdropFilter(filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10), child: ...)))
```

페인트는 가볍지만 GPU에서 무거워지는 효과(블러, 그라디언트, opacity)를 추가하면, 어느 플랫폼이든 GPU 단계가 병목이 된다는 것을 확인할 수 있다.

---

## 📊 측정

| 단계 | Browser (Chrome) | Compose | SwiftUI | Flutter |
|---|---|---|---|---|
| 빌드 | Style: 1~3ms | Composition: 0.5~2ms | body: 0.3~1.5ms | build: 1~3ms |
| 레이아웃 | 2~5ms | 0.5~1.5ms | 0.5~1.5ms | 1~3ms |
| 페인트 | Paint: 1~4ms | Draw: 0.5~2ms | DisplayList: ~1ms | Paint: 1~3ms |
| 합성 | Composite: 1~2ms | HWUI: 1~2ms | RenderServer: 1~2ms | Raster: 2~4ms |
| GPU | 1~3ms | 1~3ms | 1~3ms | 1~3ms |
| **합계** | ~10ms | ~6ms | ~6ms | ~10ms |

(M2 / Pixel 7 / iPhone 14 동일 디자인, 단순 리스트 기준의 *경향성*)

자세한 벤치마크 방법론은 후속 챕터(`benchmarking/`)에서 다룬다.

---

## 🤔 트레이드오프

✅ **공통 모델로 보는 장점**
- 한 플랫폼에서 익힌 성능 직관(예: "레이아웃 횟수 줄이기")이 다른 플랫폼으로 *전이* 가능
- 디버깅 시 "지금 어느 단계가 느린가"를 묻는 사고 도구가 동일
- 신규 플랫폼(예: React Native Fabric)을 만나도 5단계 프레임으로 빠르게 매핑

❌ **공통 모델의 한계**
- 단계 사이 경계가 흐릿한 곳(예: Compose의 Layout+Draw 융합)에서는 단순화가 거짓말이 된다
- Browser의 "Style Recalc"처럼 한 플랫폼 고유의 비용 단계가 시야에서 빠질 수 있음
- 동시성 모델(메인/RenderThread/RasterThread)은 5단계만으로 설명되지 않음

언제 5단계 프레임을 쓸 것인가:
- 처음 한 플랫폼에서 다른 플랫폼으로 옮겨갈 때: 강추
- 성능 문제를 *어느 단계*에 귀속시킬지 분류할 때: 강추
- 그러나 한 플랫폼 깊이 최적화할 때는 그 플랫폼의 *고유 모델*로 들어가야 한다 (각 deep dive 레포 참조)

---

## 📌 핵심 정리

1. **5단계는 보편적이다** — 빌드/레이아웃/페인트/합성/GPU는 UI 그리기의 *물리적 분해*에 가깝다.
2. **이름은 다르고 역할은 같다** — Recomposition·body·build는 모두 "빌드" 단계의 다른 이름이다.
3. **합성 이전은 메인 스레드, 이후는 별도 스레드**라는 패턴은 4 플랫폼에서 반복된다.
4. **GPU 단계는 수렴한다** — 삼각형+텍스처+셰이더라는 공통 어휘로.
5. **단계 경계가 곧 성능 프로파일** — 어디서 단계를 묶고 쪼개는가가 그 플랫폼의 강·약점을 결정한다.
6. **Browser만 명령형 흡수 레이어를 가진다** — DOM Mutation이라는 특수 과제 때문.
7. **이 5단계는 이 레포의 *목차*다** — 이후 모든 챕터는 단계 하나를 4 플랫폼 단면으로 비교한다.

---

## 🤔 생각해볼 문제

**Q1.** Compose의 Layout과 Draw는 같은 노드(`LayoutNode`)가 양쪽 책임을 진다. 이것은 5단계 모델에서 "단계 경계가 흐릿"한 예다. 이 융합이 성능에 어떤 이점과 위험을 줄까?

**Q2.** Flutter는 합성기를 OS에 위임하지 않고 Impeller가 모든 픽셀을 그린다. 같은 디자인을 그릴 때 SwiftUI(Core Animation 합성)와 Flutter는 *합성 단계*에서 정확히 무엇이 다른가?

**Q3.** Browser의 "Layout Thrashing"은 JS가 레이아웃 결과를 동기적으로 읽어 레이아웃이 반복 실행되는 현상이다. Compose/SwiftUI/Flutter에는 동일한 함정이 있을까? 있다면 어떤 형태일까?

> 💡 **해설**
>
> **Q1.** Compose의 LayoutNode는 measure/layout/draw를 같은 객체가 갖는다. 이점은 캐시 지역성(한 노드의 데이터가 같은 메모리에 모임)과 단계 사이 데이터 직렬화 비용 제거다. 위험은 "draw만 다시 하고 싶어도" 변경 추적이 layout 단계와 얽혀 더 큰 무효화로 번질 수 있다는 점이다. 이는 SwiftUI가 ViewGraph로 layout/draw를 *그래프 노드 단위*로 분리한 것과 대조된다.
>
> **Q2.** SwiftUI는 페인트 결과를 CALayer 트리로 만들고, Render Server(backboardd)가 OS 합성기에 위임한다. 즉 *합성기가 OS의 다른 앱 레이어와 함께 동작*한다. Flutter는 Impeller가 자기 Surface 안의 모든 픽셀을 그리고 그 결과 비트맵 하나를 OS 합성기에 넘긴다. 결과: SwiftUI는 transform-only 변경에서 매우 싸지만(레이어 transform만 갱신), Flutter는 항상 자기 합성기가 한 번 돈다.
>
> **Q3.** 있다. Compose에서 `Modifier.onGloballyPositioned`로 좌표를 읽고 상태를 갱신하면 같은 프레임에 재측정이 트리거될 수 있다. SwiftUI에서 `GeometryReader` 안에서 size에 따라 state를 set하면 무한 루프 위험. Flutter에서는 `LayoutBuilder` 안에서 setState를 잘못 호출하면 같은 함정. 이름만 다르고 패턴은 같다 — "*레이아웃 결과를 읽고 다시 레이아웃을 유발*"하는 모든 사이클은 어디서든 함정이다.

---

<div align="center">

**[🏠 홈으로](../README.md)** | **[다음: 선언적 UI의 수렴 ➡️](./02-declarative-convergence.md)**

</div>
