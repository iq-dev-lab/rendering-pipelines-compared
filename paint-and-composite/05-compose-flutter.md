# Compose/Flutter 합성 — Skia/Impeller·repaint boundary

---

## 🎯 핵심 질문

1. Compose와 Flutter가 "자체 합성기"를 가졌다는 말은 무슨 뜻인가?
2. `RepaintBoundary`와 `Modifier.graphicsLayer`는 정확히 무엇을 하는가?
3. Skia/Impeller는 합성 단계의 어디에 속하는가?
4. 자체 합성기가 OS 합성기와 어떻게 결합하는가?
5. 플랫폼 합성기 대비 자체 합성기의 장단점은?

---

## 🔍 왜 이게 존재하는가

Jetpack Compose와 Flutter는 **OS의 합성기에만 의존하지 않고 자체 합성기를 가진다**. 이유는:

- **위젯/Composable 자체가 OS의 view가 아니다**. 수천 개의 Composable이 OS layer로 매핑되면 너무 비싸다. 그래서 트리 내부적으로 합성하고, OS에는 최종 결과 한 묶음만 넘긴다.
- **플랫폼 독립성**: 같은 코드가 Android, iOS, Web, Desktop에서 동작하려면 OS 합성기에 의존하지 않는 자체 합성 단계가 필요하다 (특히 Flutter).
- **부분 무효화 제어**: 자체 합성기가 있으면 어떤 부분만 다시 그릴지 정밀하게 제어 가능하다 (`RepaintBoundary`).

> 더 깊은 내용은 [flutter-deep-dive](https://github.com/dev-book-lab/flutter-deep-dive)와 [jetpack-compose-internals-deep-dive](https://github.com/dev-book-lab/jetpack-compose-internals-deep-dive) 참조.

---

## 😱 흔한 오해

### Before: "Compose는 그냥 View를 만든다"

아니다. Compose의 합성기는 LayoutNode 트리를 RenderNode로 직접 변환한다. Android의 `RenderNode`는 OS API이지만 View 계층 구조와 다르다. 하나의 ComposeView 안에서 모든 Composable이 단일 RenderNode 트리로 그려진다.

### Before: "Flutter는 모든 위젯을 매 프레임 다시 그린다"

아니다. 위젯 트리는 매 프레임 다시 만들 수 있지만 RenderObject 트리는 보존된다. 그리고 페인트는 RenderObject 단위로 캐시된다. 특히 `RepaintBoundary`로 둘러싼 부분은 변경 시에만 다시 페인트된다.

---

## ✨ 올바른 이해

### After: 자체 합성기 = "프레임워크의 layer tree를 OS layer로 최소화"

```
                    ┌─────────────────────────┐
                    │ Composable / Widget 트리 │
                    │ (수천 개)                │
                    └──────────┬──────────────┘
                               │ 자체 페인트
                               ▼
                    ┌─────────────────────────┐
                    │ 자체 layer 트리          │
                    │ (RenderNode/Layer)      │
                    │ — 자체 합성기가 합침      │
                    └──────────┬──────────────┘
                               │
                               ▼
                    ┌─────────────────────────┐
                    │ OS surface 1개          │
                    │ (Surface/MTKView)       │
                    └──────────┬──────────────┘
                               │
                               ▼
                    ┌─────────────────────────┐
                    │ OS 합성기                │
                    │ (SurfaceFlinger /       │
                    │  Render Server)         │
                    └─────────────────────────┘
```

Compose/Flutter의 합성기는 **수천 개의 자기 layer를 합쳐 OS surface 하나로 만든다**. OS 합성기는 이 surface를 다른 앱 surface(상태 바, 키보드 등)와 합친다.

### After: `RepaintBoundary` / `graphicsLayer` = "부분 캐시 경계"

이 modifier들이 하는 일:
1. 이 위젯/Composable의 페인트 결과를 별도 layer/RenderNode로 분리
2. 자식만 변경되면 그 layer만 다시 페인트
3. 부모만 transform 바뀌면 layer는 그대로, 위치만 갱신

Browser의 layer 승격과 거의 같은 개념이다.

---

## 🔬 내부 동작 원리

### 1. Compose의 합성 경로

```kotlin
@Composable
fun Card() {
    Box(
        modifier = Modifier
            .graphicsLayer { alpha = 0.5f; translationX = 100f }
            .background(Color.Red)
    ) { ... }
}
```

```
LayoutNode 트리
    │
    │ paint
    ▼
RenderNode (Android Framework)
    │ — graphicsLayer modifier가 RenderNode 경계를 만든다
    │
    ▼
HardwareRenderer (RenderThread)
    │
    ▼
SurfaceFlinger (OS 합성기)
```

`Modifier.graphicsLayer`는 별도 RenderNode를 만든다. RenderNode는 display list를 가지고, 그것이 RenderThread에서 GPU 명령으로 변환된다. transform/alpha/translation 같은 graphicsLayer 매개변수는 RenderNode 수준에서 합성되므로 자식의 페인트를 건드리지 않는다.

### 2. Flutter의 합성 경로

```dart
RepaintBoundary(
  child: Transform.translate(
    offset: Offset(100, 0),
    child: MyCard(),
  ),
)
```

```
Widget 트리 (매 프레임 재생성 가능)
    │
    │ build
    ▼
RenderObject 트리 (보존됨)
    │
    │ paint → SceneBuilder
    ▼
Layer 트리 (Picture, TransformLayer, OpacityLayer 등)
    │
    │ Skia/Impeller 가 합성
    ▼
Surface (Metal/Vulkan)
    │
    ▼
OS 합성기 (SurfaceFlinger or Render Server)
```

`RepaintBoundary`는 별도 `OffsetLayer`를 만들어 그 아래의 페인트 결과를 캐시한다. `Transform`은 `TransformLayer`로 행렬만 갱신한다.

### 3. graphicsLayer 코드 비교

**Compose**:
```kotlin
Box(
    modifier = Modifier.graphicsLayer {
        translationX = animatedX
        alpha = animatedAlpha
        rotationZ = animatedRotation
    }
) { Text("Hello") }
```

**Flutter**:
```dart
RepaintBoundary(
  child: Transform.translate(
    offset: Offset(animatedX, 0),
    child: Opacity(
      opacity: animatedAlpha,
      child: Transform.rotate(
        angle: animatedRotation,
        child: Text("Hello"),
      ),
    ),
  ),
)
```

**iOS (비교용)**:
```swift
helloLabel.layer.transform = CATransform3DConcat(
    CATransform3DMakeTranslation(animatedX, 0, 0),
    CATransform3DMakeRotation(animatedRotation, 0, 0, 1)
)
helloLabel.layer.opacity = Float(animatedAlpha)
```

세 코드 모두 같은 일을 한다: **레이어 수준의 transform/opacity 변경**. 페인트 재실행 없음.

### 4. Skia vs Impeller

Flutter는 두 가지 렌더링 백엔드를 가진다.

| 항목 | Skia | Impeller |
|------|------|---------|
| 단계 | 페인트 + 합성 모두 담당 | 페인트 + 합성 모두 담당 |
| 셰이더 컴파일 | 런타임 (jank 유발 가능) | AOT 컴파일 |
| 백엔드 | OpenGL/Vulkan/Metal | Metal(iOS) / Vulkan(Android) |
| 상태 | 모든 플랫폼 | iOS 기본(3.13+), Android 기본 도입 중 |

Impeller는 Flutter의 합성기를 더 예측 가능하게 만들기 위해 도입되었다. 핵심 변화는 **shader warmup 없이 매끄러운 첫 프레임**이다.

### 5. 플랫폼 합성기와의 결합

```
Android:
  Compose의 RenderNode들 → HardwareRenderer (RenderThread)
       → 한 개의 Surface
       → SurfaceFlinger (OS 합성기)
       → 다른 앱 surface, status bar 등과 합성 → 화면

Flutter on iOS:
  Skia/Impeller가 합성 → 한 개의 CAMetalLayer
       → Core Animation Render Server
       → 시스템 UI와 합성 → 화면
```

즉 자체 합성은 **OS 합성기의 한 입력**일 뿐이다. OS 합성기는 항상 위에 있다.

---

## 💻 실전 실험

### 실험 1: Compose에서 graphicsLayer 효과

```kotlin
@Composable
fun MovingCard() {
    var offset by remember { mutableStateOf(0f) }
    LaunchedEffect(Unit) {
        animate(0f, 300f, animationSpec = tween(1000)) { v, _ -> offset = v }
    }
    Box(
        modifier = Modifier
            .graphicsLayer { translationX = offset }  // 합성기 단독 처리
            .background(Color.Red)
            .size(100.dp)
    )
}
```

`graphicsLayer { translationX = offset }` 대신 `offset { IntOffset(offset.toInt(), 0) }`로 바꾸면 layout 단계가 매 프레임 호출된다. 차이를 Android Studio의 GPU Profiler로 확인 가능.

### 실험 2: Flutter `RepaintBoundary` 효과

```dart
class CardList extends StatelessWidget {
  Widget build(BuildContext c) => ListView.builder(
    itemCount: 1000,
    itemBuilder: (_, i) => RepaintBoundary(child: HeavyCard(index: i)),
  );
}
```

`debugRepaintRainbowEnabled = true`로 켜고 스크롤하면, RepaintBoundary 없는 버전은 매 프레임 전체가 무지개색, 있는 버전은 새로 보이는 카드만 색이 바뀐다.

### 실험 3: Compose vs Flutter transform 애니메이션

같은 transform 애니메이션을 두 플랫폼에서 60fps로 돌리고 메인 스레드 CPU를 비교한다. 두 플랫폼 모두 합성기 단독 처리되지만 Flutter는 매 프레임 build/layout이 있는 위젯이 섞이면 메인 스레드 CPU가 더 높다.

---

## 📊 측정

| 시나리오 | 메인 스레드/프레임 | RenderThread / Raster Thread | 비고 |
|---------|------------------|-----------------------------|------|
| Compose `graphicsLayer` transform | 0.2ms | 0.5ms | RenderNode 위치만 갱신 |
| Compose `offset { ... }` (잘못된 선택) | 1.5ms (layout) | 0.5ms | 매 프레임 layout 호출 |
| Flutter `Transform` + `RepaintBoundary` | 0.3ms | 0.7ms | TransformLayer 매개변수만 |
| Flutter `Transform` 단독 (RepaintBoundary 없음) | 0.4ms | 1.5ms | 부모 영역 다시 페인트 |
| iOS CABasicAnimation (참고) | 0ms (commit 이후) | Render Server에서 | 메인 스레드 완전 분리 |

iOS의 0ms가 두드러진다. Compose/Flutter는 같은 프로세스 안에서 다른 스레드를 쓰므로 약간의 동기화 비용은 항상 있다.

---

## 🤔 트레이드오프

- **자체 합성의 유연성 vs 메모리**: 더 많은 layer를 자유롭게 만들 수 있지만 각 layer는 backing texture를 가진다. RepaintBoundary 남용은 GPU 메모리 폭증.
- **자체 합성 vs OS 통합**: Flutter의 페이지 전환 애니메이션은 자체 합성이라 OS 시스템 UI와 정확히 동기화하기 어렵다(iOS 키보드 등). Compose는 Android의 일부이라 통합이 더 자연스럽다.
- **세밀한 제어 vs 학습 곡선**: Browser의 `will-change`처럼, RepaintBoundary와 graphicsLayer는 알아야 쓸 수 있다. 자동이 아님.

---

## 📌 핵심 정리

1. Compose와 Flutter는 자체 합성기를 가진다 — 수천 개의 자기 layer를 OS surface 한 개로 합친다.
2. `Modifier.graphicsLayer`(Compose)와 `RepaintBoundary`+`Transform`(Flutter)이 layer 경계를 만든다.
3. transform/opacity 변경은 자체 합성기 단독으로 처리된다 (페인트 0회).
4. Skia/Impeller는 페인트와 합성을 모두 담당하는 그래픽 백엔드다.
5. 자체 합성 결과는 항상 OS 합성기 위에서 다시 한 번 합성된다.

---

## 🤔 생각해볼 문제

**Q1.** Compose의 `Modifier.offset { ... }`과 `Modifier.graphicsLayer { translationX = ... }`는 화면상 같은 결과인데 왜 성능이 다른가?

해설: `offset`은 layout placement 단계에서 위치를 결정해 layout 재호출이 필요하다. `graphicsLayer`는 RenderNode의 변환 행렬만 갱신하므로 페인트와 layout이 영향 없다.

**Q2.** Flutter에서 `RepaintBoundary`를 모든 자식에 두면 빠른가?

해설: 아니다. 각 RepaintBoundary는 별도 layer + backing 텍스처를 만든다. 메모리 폭증과 합성기 부하 증가로 오히려 느려질 수 있다. 변경 빈도가 다른 자식에만 두는 게 원칙.

**Q3.** Flutter Impeller가 Skia 대비 첫 프레임이 부드러운 이유는?

해설: Skia는 셰이더를 런타임에 컴파일해서 첫 등장 시 jank(수십 ms)가 발생할 수 있었다. Impeller는 셰이더를 AOT로 미리 컴파일하고 런타임 컴파일을 피한다. 또한 Metal/Vulkan 명령 생성 경로가 더 단순.

---

<div align="center">

**[⬅️ 이전: Core Animation](./04-core-animation.md)** | **[다음: transform 나란히 비교 ➡️](./06-side-by-side.md)**

</div>
