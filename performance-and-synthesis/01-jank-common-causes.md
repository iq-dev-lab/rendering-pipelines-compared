# jank의 공통 원인 — 어느 단계에서 프레임 예산이 깨지는가

---

## 🎯 핵심 질문

> **"60fps라면 한 프레임에 16.67ms. 그 시간을 초과하는 jank는 결국 빌드·레이아웃·페인트·합성 중 어디서 터지는가? 그 분류는 4플랫폼 공통인가?"**

Browser·Compose·SwiftUI·Flutter 모두 다른 언어, 다른 런타임, 다른 GPU 백엔드를 쓰지만 **프레임을 만드는 5단계**는 동일하다. 그래서 jank가 터지는 자리도 결국 같은 단계로 분류된다. 이 글은 각 단계별로 "어떤 작업이 너무 무거우면 16.67ms를 잡아먹는가"를 4플랫폼 공통의 언어로 정리한다.

---

## 🔍 왜 이게 존재하는가

화면이 갑자기 끊겨 보이면 보통 "느려졌다"라고 말한다. 하지만 렌더링 엔지니어는 "어느 단계에서 늦었는가"를 묻는다. 이 질문이 중요한 이유는, **수정 위치가 단계마다 완전히 다르기 때문**이다.

- 빌드 단계가 늦으면 → 상태 구독 범위 축소, 불필요한 재구성 제거
- 레이아웃이 늦으면 → 트리 깊이, intrinsic 측정, 강제 동기 reflow 제거
- 페인트가 늦으면 → 그림자/블러/오프스크린 레이어, 텍스트 렌더링 비용
- 합성이 늦으면 → 레이어 수, 오버드로우, GPU 메모리 대역

만약 빌드가 원인인데 페인트만 들여다본다면 시간만 낭비한다. 그래서 **단계별 분류**가 모든 성능 작업의 출발점이 된다. 그리고 이 분류는 신기한 정도로 4플랫폼이 일치한다 — 같은 5단계를 거치니까.

---

## 😱 흔한 오해

### Before: "프레임 드랍은 GPU가 느려서 생긴다"

대부분의 jank는 **GPU 이전 단계**에서 터진다. Chrome DevTools의 Performance 패널을 처음 켜본 개발자는 거의 항상 "스크립트 실행이 너무 길어서" 프레임이 깨졌다는 사실을 발견한다. Compose에서도 마찬가지로 recomposition이 폭주해 GPU는 한가한데 CPU 쪽에서 막힌다. GPU는 빠르다. 문제는 GPU에 도달하기 전에 CPU가 너무 많은 일을 한다는 것이다.

### Before: "프레임워크별로 jank 원인이 완전히 다르다"

표면 증상은 다르게 보인다. Compose는 "리컴포지션 폭주", React는 "리렌더 폭포", SwiftUI는 "Diffable 갱신 지연", Flutter는 "build 메서드 폭주"라고 부른다. 하지만 본질은 **"빌드 단계 입력이 너무 많거나 너무 자주 변한다"** 로 같다. 단계로 환원하면 4플랫폼이 같은 언어를 쓰게 된다.

---

## ✨ 올바른 이해

### After: "jank는 5단계 어딘가에서 16.67ms를 초과한 사건"

프레임 타임라인은 어디서 시간이 흘렀는지 보여주는 자료다. 빌드 12ms + 레이아웃 3ms + 페인트 2ms + 합성 1ms = 18ms. 이 프레임은 빌드 단계가 주범이다. 이렇게 **단계별로 시간을 나누는 습관**이 성능 작업의 시작이다.

### After: "원인 분류는 플랫폼 무관, 수정 방법은 플랫폼 종속"

분류는 공통. 수정은 다르다. "빌드가 무겁다"라는 진단까지는 같은 어휘로 가능하지만, 그것을 고치는 도구는 Compose면 `derivedStateOf`, SwiftUI면 `@StateObject` 분리, Flutter면 `const` 위젯, Browser면 `React.memo` 같은 식으로 갈라진다. **공통 진단 → 플랫폼 종속 처방** 이 올바른 사고 순서다.

---

## 🔬 내부 동작 원리

### 1) 빌드 단계 jank — "트리를 너무 자주, 너무 넓게 만든다"

```
[빌드 단계 jank의 공통 패턴]
   상태 변경 1회
        │
        ▼
   ┌─────────────────────────┐
   │  영향 범위가 루트까지   │  ← 구독 범위가 너무 넓음
   │  올라가서 트리 전체     │
   │  재구성                 │
   └─────────────────────────┘
        │
        ▼
   16.67ms 초과 → jank
```

- **Browser/React**: 부모에서 `useState`가 바뀌면 자식 전체가 리렌더. `React.memo` 미사용 시 수천 개 노드가 다시 만들어진다.
- **Compose**: `mutableStateOf`를 컴포저블 외부에서 자주 갱신하면 해당 상태를 읽는 모든 함수가 재실행. Compose Compiler가 `@Stable`/`@Immutable`을 추론 못 하면 더 광범위하게 무효화.
- **SwiftUI**: `@Published` 프로퍼티 하나가 바뀌면 `ObservedObject`를 보유한 뷰 전체가 `body`를 다시 계산. `EquatableView`로 가지치기 안 하면 동일.
- **Flutter**: `setState` 호출 시 그 `State`를 가진 `StatefulWidget`의 자식 트리 전체가 `build`. `const` 생성자 없는 위젯은 리빌드된다.

**공통 진단**: "상태 변경 → 빌드 트리 폭주"
**공통 처방 추상**: "구독을 잘게 쪼개고, 변경 영향 범위를 좁힌다"

### 2) 레이아웃 단계 jank — "측정을 두 번 이상 한다"

```
[레이아웃 jank의 공통 패턴]
   intrinsic 측정 요청
        │
        ▼
   자식의 자식의 자식까지
   재귀적으로 measure
        │
        ▼
   같은 노드를 여러 번 measure
   (O(n²) 또는 그 이상)
```

- **Browser**: `offsetWidth`를 읽으면 강제 동기 레이아웃(forced sync layout). 스타일 변경 직후 측정값을 읽으면 reflow가 한 번 더 돈다.
- **Flutter**: `IntrinsicHeight`/`IntrinsicWidth`는 자식 트리 전체를 한 번 더 측정. 깊은 트리에서 사용하면 O(n²).
- **Compose**: `SubcomposeLayout` 남용 시 자식 컴포지션을 재실행하면서 측정. `Modifier.layout`에서 측정값을 부모와 다르게 보고하면 부모가 재측정.
- **SwiftUI**: `GeometryReader` 안에서 사이즈를 보고 다시 레이아웃을 트리거하면 무한 루프. iOS 16부터 `Layout` 프로토콜은 캐시를 통해 이를 완화하지만, 잘못 작성하면 여전히 폭주.

### 3) 페인트 단계 jank — "한 픽셀에 너무 여러 번 칠한다"

- **Browser**: `box-shadow`, `filter: blur()`, 큰 `border-radius`는 페인트 비용 폭증. Performance 패널에서 "Paint" 막대가 길어진다.
- **Compose**: `Modifier.shadow`, `BlurredEdgeTreatment`는 별도 RenderEffect/Layer 생성. 매 프레임 다시 그리면 GPU와 CPU 모두 부담.
- **SwiftUI**: `.shadow`, `.blur`는 오프스크린 렌더 패스를 만들 수 있다. List 셀 안에서 쓰면 셀 수만큼 비용 누적.
- **Flutter**: `BackdropFilter`, `Opacity` 위젯은 saveLayer를 호출 — 별도 비트맵을 만들어 합성. Skia의 `saveLayer`는 가장 비싼 호출 중 하나.

```
[페인트 jank 분류]
   ┌──────────────────────────────┐
   │  saveLayer / 오프스크린 패스 │  ← 가장 비쌈
   ├──────────────────────────────┤
   │  shadow / blur / 큰 그림자   │
   ├──────────────────────────────┤
   │  복잡한 path / 그라데이션    │
   ├──────────────────────────────┤
   │  단순 fill / stroke          │  ← 가장 쌈
   └──────────────────────────────┘
```

### 4) 합성 단계 jank — "레이어가 너무 많거나, GPU 대역이 모자라거나"

- **Browser**: `will-change`를 남발하면 GPU 메모리 폭증. 작은 화면에서도 텍스처 수십 MB.
- **Compose/Android**: `RenderNode` 트리가 깊으면 GPU 합성기가 한 프레임에 처리하지 못해 합성 단계가 길어짐.
- **SwiftUI/UIKit**: `CALayer` 수가 수천을 넘으면 Core Animation의 commit이 길어진다 — Instruments의 Core Animation 도구로 보면 "Commit" 막대가 길게 늘어난다.
- **Flutter**: Impeller로 바뀌면서 셰이더 컴파일 jank는 줄었지만, `RepaintBoundary`를 너무 많이 두면 GPU 텍스처가 늘어 합성 비용 증가.

### 5) 메인 스레드 차단 — 단계와 무관한 공통 적

빌드/레이아웃/페인트/합성 어느 단계도 아닌, **메인 스레드를 막는 행위** 자체가 모든 단계를 지연시킨다.

- **Browser**: 메인 스레드 동기 `fetch`, 큰 JSON `JSON.parse`, 거대한 동기 콜백
- **Compose**: UI 스레드에서 IO, `runBlocking`
- **SwiftUI**: 메인 액터에서 무거운 디코딩
- **Flutter**: UI isolate에서 큰 `jsonDecode` — `compute()`로 별도 isolate에 보내야 함

---

## 💻 실전 실험

### 실험 1 — 단계별 시간 분해 표 만들기

같은 앱의 jank 프레임 하나를 골라 다음 표를 4플랫폼 도구로 채워본다.

```
프레임 #1234 (총 22ms, 5.3ms 초과)
────────────────────────────────────
빌드     :  ████████████ 12ms
레이아웃 :  ███ 3ms
페인트   :  ██ 2ms
합성     :  █████ 5ms
────────────────────────────────────
주범: 빌드 (전체의 55%)
```

이 표만 그려도 "어디를 고칠지" 결정이 거의 끝난다.

### 실험 2 — 일부러 jank 만들기

각 플랫폼에서 의도적으로 다음을 트리거하고 어느 단계 막대가 길어지는지 본다.

1. 루트에 매 16ms마다 `setState` → 빌드 막대가 늘어남
2. 깊은 트리에 `IntrinsicHeight` 또는 `offsetWidth` 읽기 → 레이아웃 막대가 늘어남
3. 화면 가득한 그림자 + 블러 → 페인트 막대가 늘어남
4. 1000개의 `RepaintBoundary` 또는 `will-change` → 합성 막대가 늘어남

같은 입력 → 같은 단계가 늘어나는 것을 직접 확인하면 "공통 분류"가 머리에 박힌다.

---

## 📊 측정

| 단계 | Browser 신호 | Compose 신호 | SwiftUI 신호 | Flutter 신호 |
|------|------------|-------------|-------------|-------------|
| 빌드 | Long Task, Scripting | Recomposition Count | body 호출 수 | Build 시간 |
| 레이아웃 | Layout, Recalc Style | Measure/Layout 시간 | 레이아웃 패스 횟수 | Layout 시간 |
| 페인트 | Paint, Composite Layers | Draw 시간 | Render Server | Raster 시간 |
| 합성 | GPU 막대 | RenderThread | Commit | GPU 시간 |

핵심 KPI는 어디서나 같다: **p50/p95/p99 프레임 시간**과 **놓친 프레임 수**.

---

## 🤔 트레이드오프

- **세분화된 구독은 빌드 jank를 줄이지만 코드 복잡도를 늘린다.** 모든 상태를 잘게 쪼개면 가독성이 떨어진다.
- **레이어 분리는 페인트 비용을 줄이지만 합성 비용과 메모리를 늘린다.** `will-change` 남용은 그래서 위험하다.
- **메인 스레드를 비우면 반응성은 좋아지지만 동시성 버그 가능성이 증가한다.**
- **공통 분류는 진단을 빠르게 하지만, 처방은 플랫폼별로 학습해야 한다.** 한 플랫폼의 처방을 다른 플랫폼에 그대로 옮기면 종종 실패한다.

---

## 📌 핵심 정리

- jank는 5단계 중 한 곳에서 16.67ms를 깬 사건이다.
- 4플랫폼의 jank 원인 분류는 같다: 빌드 폭주, 레이아웃 재측정, 페인트 오프스크린, 합성 레이어 과다, 메인 스레드 차단.
- 진단까지는 공통 어휘로, 처방부터는 플랫폼별 도구로 간다.
- 단계별 시간 분해 표 한 장이 모든 성능 작업의 출발점이다.

---

## 🤔 생각해볼 문제

**Q1.** Performance 패널에서 한 프레임의 Scripting이 14ms로 가장 길다. 이때 가장 먼저 의심해야 할 단계는?
> 빌드 단계. Scripting은 React/Vue/Svelte 등 프레임워크가 가상 트리를 만드는 시간을 대부분 포함한다. 컴포넌트 트리에서 어느 서브트리가 반복 렌더되는지 React DevTools Profiler로 확인한다.

**Q2.** Flutter에서 UI 시간은 짧은데 Raster 시간만 길다. 어느 단계가 주범인가?
> 페인트 또는 합성. UI 시간은 빌드+레이아웃에 해당하고 Raster 시간은 페인트+합성에 해당한다. `BackdropFilter`/`Opacity`/`ShaderMask` 같은 saveLayer 트리거를 확인하거나, `RepaintBoundary`가 과도하게 많지 않은지 본다.

**Q3.** SwiftUI 앱에서 스크롤 시 jank가 있다. 빌드 단계 의심이 1순위인 이유는?
> SwiftUI의 `body`는 작은 상태 변경에도 자주 호출된다. 스크롤 중에는 화면에 보이는 셀이 계속 새로 생성/소멸하기 때문에 빌드 빈도가 가장 높다. `EquatableView`나 `@StateObject` 분리로 빌드 가지치기를 시도한다.

---

<div align="center">

**[⬅️ 이전 챕터: GPU 도달 경로 나란히](../gpu-bottom/06-side-by-side.md)** | **[다음: jank 도구 ➡️](./02-jank-tools.md)**

</div>
