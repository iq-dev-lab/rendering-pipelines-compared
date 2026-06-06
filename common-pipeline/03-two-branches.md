# 두 갈래 — 플랫폼 합성 vs 자체 렌더

---

## 🎯 핵심 질문

- "플랫폼 합성"과 "자체 렌더"는 정확히 무엇이고, 어디서 갈라지는가?
- Browser·Compose·SwiftUI가 한 갈래에, Flutter가 다른 갈래에 속하는 *기준*은 무엇인가?
- 이 분기가 접근성·텍스트 입력·시스템 통합에 어떤 결과를 낳는가?
- 같은 디자인을 두 갈래로 만들면 *어느 단계*에서 차이가 가장 크게 드러나는가?
- 어느 갈래가 "더 낫다"는 질문은 왜 잘못된 질문인가?

---

## 🔍 왜 이게 존재하는가

5단계 파이프라인의 *합성(Composite) 단계*에서 큰 철학적 분기가 일어난다. 두 갈래의 본질은 "**픽셀을 누가 그리는가**"다.

```
┌──────────────────────────────────────────────────────────┐
│  플랫폼 합성 (Platform Compositing)                       │
│  ─ 프레임워크가 *플랫폼 위젯/레이어*를 생성              │
│  ─ OS 합성기가 그 레이어들을 합쳐 픽셀로                 │
│  ─ Browser, Compose, SwiftUI                            │
├──────────────────────────────────────────────────────────┤
│  자체 렌더 (Owned Rendering)                              │
│  ─ 프레임워크가 *비어 있는 Surface*를 받음               │
│  ─ Surface 안의 모든 픽셀을 직접 그림                    │
│  ─ Flutter                                              │
└──────────────────────────────────────────────────────────┘
```

비교 예시 — 같은 "버튼 위에 텍스트" 화면이 합성 단계에서 어떻게 표현되는가:

```
Browser:    <button>OK</button>     → Compositor가 <button> 레이어 + 텍스트 레이어 합침
Compose:    Button { Text("OK") }   → SurfaceFlinger가 앱 Surface + 시스템 UI 합침
SwiftUI:    Button("OK") {}          → Core Animation Render Server가 CALayer 합침
Flutter:    ElevatedButton(...)      → Impeller가 픽셀 그림 → OS는 *비트맵 한 장*만 받음
```

앞 셋은 *위젯의 정체성*이 합성 단계까지 보존되지만, Flutter는 합성 단계 전에 모든 위젯이 *그림 명령*으로 평면화된다.

---

## 😱 흔한 오해

### Before: 오해 1 — "자체 렌더는 항상 더 일관되고, 플랫폼 합성은 항상 더 통합된다"

```dart
// Flutter: "어느 플랫폼에서도 똑같이 보인다" → 좋다
ElevatedButton(onPressed: () {}, child: Text('Pixel-perfect'))
```

```swift
// SwiftUI: "iOS 디자인 시스템에 자동 통합된다" → 좋다
Button("Native feel") {}
```

둘 다 사실이지만 *일관성과 통합은 트레이드오프*다. Flutter 버튼은 어디서나 같지만 iOS 26 새 디자인을 자동으로 따라가지 않는다. SwiftUI 버튼은 OS 업데이트에 따라 자동 변하지만, 그래서 *예측이 어렵다*. "좋다/나쁘다"가 아니라 *무엇을 우선하는가*의 문제다.

### Before: 오해 2 — "Flutter도 결국 OS 합성기를 쓰니까 차이가 없다"

```
Flutter: Impeller → Surface 비트맵 → OS Compositor (그렇다, 마지막엔 OS)
```

마지막 단계에서 OS 합성기가 *Flutter Surface 한 장*을 다른 앱과 합치는 건 맞다. 그러나 *Flutter Surface 안*의 모든 합성은 Impeller가 한다. *Surface 내부의 위계 정보*는 OS가 모른다. 그 결과 OS의 접근성 트리, 자동 채우기, 텍스트 선택 메뉴는 *별도로 다시 구축*되어야 한다.

---

## ✨ 올바른 이해

### After: 올바른 관점 1 — 분기 지점은 정확히 *4단계(합성)의 입력*이다

```
1. Build  ─────────────────────────────────────  4 플랫폼 동일 (선언적)
2. Layout ─────────────────────────────────────  4 플랫폼 동일 (제약→크기)
3. Paint  ─────────────────────────────────────  4 플랫폼 동일 (디스플레이 리스트)
4. Composite ←─── 여기서 갈라진다 ───→
       ├─ Browser/Compose/SwiftUI: 플랫폼 위젯/레이어를 OS에 넘김
       └─ Flutter: 자기가 픽셀로 그리고 비트맵 한 장을 OS에 넘김
5. GPU   ──────────────────────────────────────  4 플랫폼 다시 수렴 (삼각형+텍스처)
```

이 갈라짐을 한 단계로 보는 게 핵심이다. 빌드/레이아웃/페인트 단계에서는 *동일한 모델*로 4 플랫폼을 비교할 수 있다.

### After: 올바른 관점 2 — 갈래마다 "*공짜로 얻는 것*"과 "*직접 만들어야 하는 것*"이 다르다

| 항목 | 플랫폼 합성 (Browser/Compose/SwiftUI) | 자체 렌더 (Flutter) |
|---|---|---|
| 접근성 트리 | OS가 자동 추출 | 직접 노출해야 함 (SemanticsNode) |
| 텍스트 선택 메뉴 | OS 위젯 재사용 | 직접 만들어야 함 |
| 자동 채우기 | OS 자동 | 직접 연결해야 함 |
| 시스템 폰트 렌더링 | OS 텍스트 엔진 | 직접 셰이핑 (HarfBuzz) |
| OS 디자인 업데이트 반영 | 자동 | 수동 (위젯 업데이트) |
| 픽셀 동일성 (크로스 플랫폼) | 어려움 | 쉬움 |
| 새 효과(블러 등) 추가 | OS 지원 대기 | 즉시 구현 가능 |

이 트레이드오프 표가 *두 갈래의 본질*이다.

---

## 🔬 내부 동작 원리

### 1. 플랫폼 합성 — "위젯의 정체성이 합성기까지 보존된다"

```
SwiftUI 예시:

  Button("OK")
       ↓ body 평가
  _UIHostingView 안의 ViewGraph
       ↓ 페인트
  CALayer 트리:
    ┌─────────────────┐
    │ CALayer (button)│  ← OS가 "이건 버튼이다"를 안다
    │   ├─ background │
    │   └─ Text Layer │  ← OS가 "여기 텍스트 OK가 있다"를 안다
    └─────────────────┘
       ↓
  Render Server (backboardd) — Core Animation
       ↓
  OS 합성기가 다른 앱과 함께 합성 → Metal
```

```
Compose 예시:

  Button { Text("OK") }
       ↓ Composition
  LayoutNode 트리
       ↓ Draw
  RenderNode 트리:
    ┌─────────────────┐
    │ RenderNode      │
    │   ├─ 배경       │
    │   └─ Text       │  ← AccessibilityNode가 "OK"를 안다
    └─────────────────┘
       ↓
  HWUI (Hardware UI) → SurfaceFlinger
       ↓
  OS 합성기가 시스템 UI와 합성 → Vulkan/GL
```

```
Browser 예시:

  <button>OK</button>
       ↓
  DOM 트리 → Render Tree
       ↓
  Compositor Layers:
    ┌─────────────────┐
    │ Layer (button)  │  ← 접근성 트리도 동시에 구축
    │   ├─ background │
    │   └─ Text       │
    └─────────────────┘
       ↓
  cc::LayerTreeHost → Viz Compositor → GPU
```

공통점: *합성 단계의 입력이 트리/레이어 구조*. OS와 프레임워크가 *합성 단계의 의미*를 공유한다.

### 2. 자체 렌더 — "위젯의 정체성이 페인트 이후 평면화된다"

```
Flutter 예시:

  ElevatedButton(child: Text('OK'))
       ↓ build
  Widget Tree → Element Tree → RenderObject Tree
       ↓ paint
  Layer Tree:
    ┌──────────────────────────┐
    │ PictureLayer             │  ← 그냥 "그림 명령"
    │   draw_rrect(...)        │
    │   draw_paragraph("OK")   │
    └──────────────────────────┘
       ↓
  Impeller가 픽셀로 그림
       ↓
  Flutter Surface (비트맵 한 장)
       ↓
  OS는 *비트맵*만 받음 → 다른 앱과 합성
```

OS가 보는 건 "Flutter 앱"이라는 *불투명 비트맵*뿐. "OK 텍스트"가 어디에 있는지 알 수 없다.

해결책: Flutter는 별도의 *Semantics 트리*를 OS의 접근성 시스템에 노출한다. 이는 *렌더링 트리와 분리된 두 번째 트리*다 — 자체 렌더의 비용.

```dart
// Flutter의 명시적 Semantics
Semantics(
  label: 'OK button',
  button: true,
  child: ElevatedButton(...)
)
```

자세한 내부는 `flutter-deep-dive`의 "Semantics와 Platform Channel" 섹션 참조.

### 3. 두 갈래의 *텍스트 입력* 비교

텍스트 입력은 두 갈래의 차이가 가장 극적으로 드러나는 곳.

```
Browser/Compose/SwiftUI:
  <input> / TextField / TextField 가 *OS 텍스트 엔진*에 연결
  → 자동 채우기, IME, 받아쓰기, 텍스트 선택 메뉴 자동
```

```
Flutter:
  TextField는 Flutter Surface 안의 *그려진 위젯*
  → IME, 자동 채우기 모두 Platform Channel로 *명시적 연결*
  → 텍스트 선택 핸들도 Flutter가 그림
```

이 차이 때문에 Flutter는 iOS/Android의 새 텍스트 기능(예: iOS의 라이브 텍스트, Android의 자동 채우기)을 *수동으로 따라잡아야* 한다. 반면 SwiftUI/Compose는 OS 업데이트 시 자동으로 얻는다.

### 4. 두 갈래의 *애니메이션* 비교

```
SwiftUI / Compose / Browser:
  transform / opacity 애니메이션 → 합성기가 *레이어 속성*만 변경
  → 페인트 단계 재실행 없음 → 매우 저렴
```

```
Flutter:
  같은 transform 애니메이션도 자체 합성기가 *프레임마다 합성*
  → 항상 자기 파이프라인이 돈다
```

Flutter는 이 비용을 *최적화된 합성기*로 상쇄한다(Impeller는 셰이더 미리 컴파일, raster cache 등). 결과적으로 둘 다 60fps를 달성하지만 *작동 방식이 다르다*. 자세한 내용은 `flutter-deep-dive`와 `swiftui-internals-deep-dive`의 합성 챕터 참조.

---

## 💻 실전 실험

### 실험 1: 같은 디자인의 텍스트 필드를 4 플랫폼에서 만들고 OS 자동 채우기 테스트

```html
<input type="email" autocomplete="email">
```
```kotlin
TextField(value = email, onValueChange = {}, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email))
```
```swift
TextField("Email", text: $email).textContentType(.emailAddress)
```
```dart
TextField(autofillHints: [AutofillHints.email])
```

iCloud Keychain / Google 비밀번호 관리자가 *얼마나 자연스럽게* 동작하는지 비교. 자체 렌더 Flutter가 가장 손이 많이 가는 걸 확인.

### 실험 2: 같은 화면을 OS의 *접근성 검사기*로 분석

- macOS: Accessibility Inspector
- Android: Accessibility Scanner
- 두 갈래에서 *얼마나 자세한 트리*가 노출되는지 비교
- Flutter는 `flutter run --profile`에서 Semantics 디버그 모드를 켜고 비교

### 실험 3: 같은 카드 리스트의 스크롤 애니메이션 *합성 비용* 측정

- SwiftUI: Instruments → Core Animation → "Color Hits Green and Misses Red"
- Compose: Layout Inspector → "Display layer borders"
- Flutter: DevTools → Performance → "Show raster cache"
- 같은 동작에서 *합성기가 얼마나 많은 작업*을 하는지 측정

---

## 📊 측정

| 항목 | Browser | Compose | SwiftUI | Flutter |
|---|---|---|---|---|
| 합성 방식 | 플랫폼 합성 | 플랫폼 합성 | 플랫폼 합성 | 자체 렌더 |
| 합성기 | cc/Viz | HWUI/SurfaceFlinger | Core Animation/RenderServer | Impeller |
| 접근성 트리 | 자동 | 자동 | 자동 | 수동 (Semantics) |
| 텍스트 엔진 | OS | OS | OS | HarfBuzz/Skia |
| OS 디자인 자동 반영 | 부분 | ✅ | ✅ | ❌ |
| 크로스 플랫폼 픽셀 동일성 | ❌ | N/A | N/A | ✅ |
| 평균 합성 시간 | 1~2ms | 1~2ms | 1~2ms | 2~4ms |
| 텍스트 첫 렌더 | 빠름 | 빠름 | 빠름 | 더 느림 (폰트 셰이핑) |

---

## 🤔 트레이드오프

✅ **플랫폼 합성의 장점**
- 접근성, 자동 채우기, IME 통합이 *공짜*
- OS 디자인 업데이트 자동 반영
- 텍스트 렌더링이 OS 수준으로 *완성도 높음*
- 합성기가 OS와 *자원 공유*

❌ **플랫폼 합성의 단점**
- 픽셀 단위 일관성 어려움
- OS가 지원하지 않는 효과는 못 씀
- OS 버전 차이로 *예측 불가*한 차이 발생

✅ **자체 렌더의 장점**
- 어디서나 *동일한 픽셀*
- 새 효과를 *프레임워크 업데이트만으로* 추가
- 합성기 동작이 *완전히 예측 가능*
- 디자인 시스템 일관성 (특히 브랜드 중심 앱)

❌ **자체 렌더의 단점**
- 접근성, IME, 자동 채우기 *직접 구축*
- 텍스트 렌더링 디테일 따라잡기 어려움
- OS 새 기능에 *지연* 발생
- 합성기 비용이 *항상 발생*

언제 어느 쪽을 택할까:
- *OS 통합과 자연스러움*이 우선 → 플랫폼 합성 (Compose/SwiftUI/Browser)
- *브랜드 일관성과 픽셀 정확성*이 우선 → 자체 렌더 (Flutter)
- *웹 콘텐츠*가 핵심 → Browser (당연)
- *게임/그래픽 중심* → 자체 렌더 또는 더 낮은 레이어(Metal/Vulkan 직접)

---

## 📌 핵심 정리

1. **합성 단계가 두 갈래의 분기점**이다. 빌드/레이아웃/페인트는 동일 모델로 비교 가능.
2. **Browser·Compose·SwiftUI는 *플랫폼 합성*** — 위젯 정체성이 합성기까지 보존.
3. **Flutter는 *자체 렌더*** — 페인트 이후 모든 것이 픽셀로 평면화.
4. **분기의 비용은 OS 통합**이다 — 접근성·IME·자동 채우기·텍스트 메뉴.
5. **분기의 보상은 일관성**이다 — 픽셀 단위 통제와 크로스 플랫폼 동일성.
6. **GPU 단계에서 두 갈래는 다시 수렴**한다 — 결국 삼각형과 텍스처.
7. **"어느 쪽이 낫다"는 잘못된 질문** — 무엇을 *공짜로 얻고 무엇을 직접 만들지*의 선택.

---

## 🤔 생각해볼 문제

**Q1.** Browser는 "플랫폼 합성"으로 분류했지만, Canvas API나 WebGL을 쓰면 *자체 렌더에 가까워진다*. 같은 Browser 안에서 두 갈래가 공존하는 이 상황은 무엇을 시사하는가?

**Q2.** React Native는 어느 갈래에 속하는가? Fabric 아키텍처 이후 변화는?

**Q3.** Flutter가 iOS의 *라이브 텍스트* 같은 OS 신기능을 따라잡는 데 시간이 걸린다. 만약 Flutter가 *부분적으로* 플랫폼 합성을 채택한다면 (예: TextField만 OS 위젯) 어떤 새로운 문제가 생길까?

> 💡 **해설**
>
> **Q1.** Browser 자체가 *두 갈래를 모두 지원하는 메타 플랫폼*이라는 점을 시사한다. `<input>`은 플랫폼 합성, `<canvas>`는 자체 렌더에 가깝다. 흥미롭게도 Flutter Web은 *Canvas 백엔드*와 *HTML 백엔드*를 모두 가진다 — 자체 렌더 Flutter를 플랫폼 합성 Browser 위에서 자체 렌더로 다시 돌리는 셈. 결국 *두 갈래는 한 플랫폼 안에서도 선택의 문제*다.
>
> **Q2.** React Native는 *플랫폼 합성*이다 — 핵심 위젯이 UIKit/Android View로 매핑된다. Fabric은 *동기적 layout과 더 빠른 bridge*를 도입했지만 *합성 갈래는 여전히 플랫폼 합성*. 그래서 RN은 OS 통합이 좋고, 픽셀 일관성은 Flutter보다 약하다. *동일 갈래의 다른 표현*이라는 점에서 RN은 Compose/SwiftUI와 더 가깝고, Flutter와는 멀다.
>
> **Q3.** 하이브리드는 *합성 단계 중간 평탄화* 문제를 만든다. OS의 TextField는 OS 합성기에 있어야 하는데 Flutter는 자기 Surface 안에서 합성을 끝낸다. 결과: TextField 위에 Flutter 위젯을 겹치거나 transform을 줄 때 *Z-order 또는 픽셀 동기화 문제*가 발생. PlatformView가 정확히 이 문제를 가진다 — 스크롤 동기화 지연, 합성 모드(virtual display vs hybrid composition) 트레이드오프 등. *부분 채택의 비용*은 일관성 손실이다.

---

<div align="center">

**[⬅️ 이전: 선언적 UI의 수렴](./02-declarative-convergence.md)** | **[다음: 60fps 예산 ➡️](./04-60fps-budget.md)**

</div>
