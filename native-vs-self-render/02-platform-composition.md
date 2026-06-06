# 플랫폼 합성 — Browser·Compose·SwiftUI·RN

---

## 🎯 핵심 질문

"플랫폼 위젯을 제어해 플랫폼 룩앤필을 그대로 얻는다." 한 문장으로 요약되지만, 실제로는 네 가지 다른 모양을 가진다.

- **Browser**는 HTML/CSS로 위젯 트리(DOM)를 기술하고, 브라우저 엔진이 그걸 OS의 그래픽 스택과 자체 합성기로 그린다.
- **Jetpack Compose**는 함수 호출로 Composable 트리를 만들고, Android의 그래픽 스택(Skia, OpenGL/Vulkan)이 그린다.
- **SwiftUI**는 선언적 View 트리를 차분 알고리즘으로 `UIView/UILabel/CALayer`에 매핑한다.
- **React Native**는 JS의 컴포넌트 트리를 진짜 네이티브 위젯(`UIView`, `android.view.View`)으로 변환한다.

각자 매핑 방식과 추상화 두께는 다르지만, **공통점은 "OS의 그래픽/위젯 시스템에 그리는 일을 맡긴다"는 점**이다.

> 이 챕터의 질문: **이 네 갈래는 어떻게 다르고, 어떻게 같은가? 플랫폼 일관성이라는 이득의 정확한 형태는 무엇이고 그 한계는 어디인가?**

---

## 🔍 왜 이게 존재하는가

OS는 이미 위젯 시스템을 가지고 있다. iOS의 UIKit/SwiftUI, Android의 View/Compose, Web의 DOM. 이들은 **수십 년에 걸쳐 다듬어진 자산**이다. 텍스트 렌더링은 정밀하고, 접근성은 자동이고, 시스템 디자인 변경은 무료로 따라간다.

이 자산을 버리는 건 큰 손실이다. 직접 텍스트 엔진을 만들고, 접근성을 새로 구현하고, OS 디자인 변경을 매번 추적하는 비용은 거대하다. 그래서 대부분의 프레임워크는 **이 자산을 활용하는 길**을 택했다.

그러나 "활용한다"는 표현은 모호하다. 활용의 모양에는 스펙트럼이 있다.

```
얕은 활용 ←─────────────────────────────────→ 깊은 활용

React Native    Compose     SwiftUI       Browser
(거의 그대로)   (Skia 직접)  (UIView로 변환) (자체 + OS 혼합)
```

- **React Native**: JS는 명령만 내리고 실제 위젯은 **iOS/Android의 진짜 네이티브 위젯**이다. 가장 얕은 활용. 가장 네이티브.
- **SwiftUI**: 새로운 선언적 API지만 결국 내부적으로 **UIView/CALayer**에 매핑된다. UIKit과 상호운용이 깊다.
- **Compose**: 함수형 API지만 결국 **AndroidView**에 매핑되지 않는 부분은 **Compose 자체의 렌더 노드**로 Skia에 직접 그린다. 합성과 자체 렌더의 중간.
- **Browser**: 가장 복잡하다. `<input>`은 OS 위젯에 가깝게 그리지만, 일반 div는 브라우저 자체 그래픽 스택으로 그린다.

이 스펙트럼 위에 네 프레임워크가 흩어져 있다.

---

## 😱 흔한 오해

### Before: "SwiftUI는 UIKit과 무관한 새 프레임워크다"

WWDC 2019의 발표 때문에 많은 사람이 이렇게 오해한다. 실제로는 정반대다. SwiftUI는 UIKit 위에 얹힌 **얇은 선언적 레이어**다. `Text("Hi")`를 쓰면 내부적으로 `_UIHostingView` 안에 `UILabel`이 생긴다. SwiftUI의 차분 알고리즘이 "어떤 UIView를 만들고 어떤 prop을 변경할지" 결정할 뿐이다.

iOS 16까지의 SwiftUI는 거의 100% UIKit 위에서 돌았다. iOS 17부터 일부 컴포넌트가 자체 렌더로 옮겨가기 시작했지만, 본질적으로 SwiftUI는 **UIKit 위젯을 합성하는 엔진**이다.

### Before: "Compose는 Android View 시스템을 대체한다"

또 다른 오해. Compose가 `android.view.View`를 완전히 버린 줄 안다. 그렇지 않다.

Compose UI는 결국 단 하나의 `AndroidComposeView`(또는 `ComposeView`)라는 **View 객체** 안에서 동작한다. 그 안에서 Compose는 자체 트리(`LayoutNode`, `Modifier`)를 가지고 Skia로 직접 그린다. 그러나 외부 세상은 여전히 View 시스템이다. 키보드, 접근성, 윈도우 매니저는 모두 `android.view.View`를 통해 통신한다.

즉 Compose는 **자체 렌더의 요소를 가진 합성파**다. 안쪽은 직접 그리지만, 바깥쪽은 OS 위젯과 협력한다.

---

## ✨ 올바른 이해

### After: "플랫폼 합성은 단일 기법이 아니라 여러 모드의 스펙트럼이다"

플랫폼 합성을 정확히 이해하려면 **세 가지 차원**으로 분해해야 한다.

1. **API의 모양**: 명령형(UIKit 직접)인가, 선언형(SwiftUI, Compose, RN)인가?
2. **위젯 매핑의 두께**: 1:1로 OS 위젯에 매핑되는가, 자체 위젯이 따로 있는가?
3. **그리는 주체**: OS의 위젯이 직접 그리는가, 프레임워크가 Skia를 호출해 그리는가?

| 프레임워크 | API | 위젯 매핑 | 그리는 주체 |
|---|---|---|---|
| UIKit | 명령형 | OS 위젯 자체 | iOS Core Animation |
| SwiftUI | 선언형 | 차분 → UIView | iOS Core Animation |
| Android View | 명령형 | OS 위젯 자체 | Android HWUI/Skia |
| Compose | 선언형 | LayoutNode → 직접 그림 | Compose가 Skia 호출 |
| React Native | 선언형 | JS → 네이티브 위젯 1:1 | iOS/Android가 직접 그림 |
| Browser | 선언형(HTML) | DOM → 렌더 트리 | 브라우저 엔진 (Skia) |

이 표가 합성파 안의 차이를 드러낸다. **모두 "OS의 위젯 시스템과 협력"하지만, 협력의 형태가 다르다.**

### After: "플랫폼 일관성은 자동이 아니라 협상의 결과다"

"네이티브 위젯을 쓰면 자동으로 플랫폼 일관성을 얻는다"는 말은 절반만 맞다.

- ✅ 기본 컨트롤(버튼, 텍스트필드, 스위치)은 자동으로 OS 스타일이 된다.
- ❌ 커스텀 디자인을 입히는 순간 그 일관성은 깨진다.
- ❌ 두 OS의 위젯 모델 차이는 프레임워크가 흡수해야 한다(예: iOS의 `UINavigationController` ↔ Android의 `Fragment`/`Activity`).
- ❌ 두 OS에 모두 있는 것 같은 위젯도 사실은 다르다(예: iOS의 푸시 뷰 vs Android의 풀스크린 전환).

그래서 합성파 프레임워크들은 **추상화 레이어**를 둔다. RN의 `Navigator`, Compose의 `NavHost`, SwiftUI의 `NavigationStack`은 모두 "양쪽 OS의 비슷하지만 다른 개념"을 공통 API로 묶는다. 이 묶기 작업이 합성파의 핵심 비용이다.

---

## 🔬 내부 동작 원리

### 1. Browser — 두 시스템의 혼합

Browser는 가장 복잡하다. 네 가지가 한 페이지 안에 공존한다.

```
DOM (<div>, <input>, <canvas>, <iframe>)
  │
  ▼
렌더 트리 / 레이아웃 트리
  │
  ▼  각 요소가 어떻게 그려질지 다름:
  │
  ├─ 일반 <div>: 브라우저 엔진이 Skia(Chrome)/Core Graphics(Safari)로 직접 그림
  ├─ <input>:   OS 네이티브 컨트롤 흉내 (또는 호출)
  ├─ <canvas>:  앱이 직접 그림 (2D context 또는 WebGL)
  └─ <iframe>:  별도 프로세스의 다른 페이지 합성
```

그래서 같은 페이지 안에서 "OS 위젯처럼 보이는 폼"과 "완전히 커스텀한 SVG 차트"가 공존한다.

### 2. Jetpack Compose — Skia에 직접 그리지만 View 시스템 안에서

Compose의 구조.

```kotlin
@Composable
fun Greeting(name: String) {
  Text("Hello, $name")
}
```

내부적으로:

```
Greeting() 호출
  │
  ▼
SlotTable에 노드 기록
  │
  ▼
LayoutNode 트리 (자체 트리, View와 다름)
  │
  ▼
Compose의 측정/배치 (자체 알고리즘)
  │
  ▼
DrawScope → Skia Canvas 명령
  │
  ▼
AndroidComposeView (하나의 android.view.View)
  │
  ▼
HWUI / RenderThread → GPU
```

Compose는 **View 시스템과 다른 자체 트리를 가지지만, 그 트리는 최종적으로 하나의 View 안에 들어간다**. 그래서 "Compose 안의 위젯"은 외부에서 보면 View 하나로 보인다. 접근성 노드는 Compose가 직접 만들어 OS에 제공한다.

### 3. SwiftUI — UIView로의 차분 매핑

SwiftUI의 핵심은 **차분(diff)** 알고리즘이다.

```swift
struct Greeting: View {
  let name: String
  var body: some View {
    Text("Hello, \(name)")
  }
}
```

내부적으로:

```
Greeting(name: "Alice") 호출
  │
  ▼
View 그래프 (Swift 구조체 트리, 매번 새로 만들어짐)
  │
  ▼
이전 트리와 비교 (값 타입의 동등성 비교)
  │
  ▼
변경된 부분만 UIView/CALayer에 반영
  │
  ▼
UIKit이 layout/draw 수행
  │
  ▼
Core Animation → GPU
```

핵심 통찰: **SwiftUI의 View는 객체가 아니라 값**이다. 매 프레임 새로 만들어진다. 비싼 건 UIView니까 그건 재사용한다. 어떤 UIView를 어떻게 업데이트할지가 차분 결과다.

### 4. React Native — JS 트리를 네이티브 트리로 변환

RN은 가장 "순수한" 플랫폼 합성이다.

```jsx
<View>
  <Text>Hello</Text>
</View>
```

내부적으로 (新 아키텍처, Fabric 기준):

```
JS의 React 트리
  │
  ▼
Fabric Renderer (C++)
  │
  ▼
Shadow Tree (C++ 측에 1:1 그림자 트리)
  │
  ▼  Yoga로 레이아웃 계산
  │
  ▼
Mount Operations
  │
  ▼
iOS: UIView/UILabel 직접 생성/업데이트
Android: android.view.View 직접 생성/업데이트
```

JS는 "어떤 위젯을, 어떤 prop으로" 만들지만 결정한다. 진짜 위젯은 네이티브다. **iOS의 `UIButton`은 진짜 `UIButton`**이고, 거기에 Apple의 모든 동작(haptic, accessibility, dynamic type)이 자동으로 따라온다.

### 5. 합성 단계의 차이

플랫폼 합성파 안에서도 합성 단계는 다르다.

```
Browser:    레이어 트리 → 자체 합성기 → OS의 GL surface
SwiftUI:    UIView 트리 → Core Animation의 CALayer 트리 → GPU
Compose:    LayoutNode → RenderNode 트리 → HWUI → GPU
RN:         네이티브 위젯 트리 → 각 OS의 합성기 → GPU
```

Browser와 RN은 OS의 합성기를 그대로 쓴다. SwiftUI는 Core Animation을 통한다. Compose는 RenderNode라는 Android의 합성 단위를 활용한다. **모두 OS의 합성 인프라 위에서 동작한다**는 공통점이 있다.

---

## 💻 실전 실험

### 실험 1 — "어디까지가 네이티브인가" 추적하기

iOS에서 SwiftUI로 만든 화면을 Xcode의 **Debug View Hierarchy**로 열어보자. SwiftUI의 `Text("Hi")` 안에 진짜 `UILabel`이 있는지, 아니면 `_UITextLayoutFragmentView` 같은 새 클래스인지 확인한다.

```swift
struct ContentView: View {
  var body: some View {
    VStack {
      Text("Hi")
      Button("Tap") { }
    }
  }
}
```

iOS 16에서는 거의 UIKit 위젯이 그대로 보인다. iOS 17부터는 SwiftUI 전용 클래스가 일부 등장한다. **합성파가 시간이 지나며 점점 자체 렌더 쪽으로 이동하는 흥미로운 변화**다.

### 실험 2 — 같은 디자인을 네 프레임워크로

"가운데에 둥근 모서리 빨간 버튼"을 네 프레임워크로 그린다.

```jsx
// React Native
<View style={{borderRadius: 12, backgroundColor: 'red', padding: 16}}>
  <Text style={{color: 'white'}}>Tap</Text>
</View>
```

```swift
// SwiftUI
Text("Tap").padding(16).background(Color.red).cornerRadius(12).foregroundColor(.white)
```

```kotlin
// Compose
Box(Modifier.background(Color.Red, RoundedCornerShape(12.dp)).padding(16.dp)) {
  Text("Tap", color = Color.White)
}
```

```html
<!-- HTML/CSS -->
<div style="background:red;border-radius:12px;padding:16px;color:white">Tap</div>
```

겉보기엔 같다. 그러나 픽셀 단위로 비교하면 **모서리 안티앨리어싱**이 다르다. iOS Core Animation의 모서리 알고리즘과 Skia의 알고리즘이 다르고, 같은 Skia라도 RN(네이티브 위젯의 mask), Compose(자체 Path), Browser(CSS round)는 다른 경로로 그린다.

### 실험 3 — OS 시스템 폰트의 영향

iOS 13 → 17에서 시스템 폰트(San Francisco)가 미세하게 업데이트되었다. 합성파 프레임워크의 텍스트는 이 변화를 **즉시** 받는다. 같은 앱을 iOS 13과 iOS 17에서 비교하면 같은 코드인데도 미세하게 다르다 — 이게 플랫폼 합성의 핵심 특성이다.

---

## 📊 측정

| 항목 | RN | SwiftUI | Compose | Browser |
|---|---|---|---|---|
| 위젯 인스턴스 = OS 위젯 | 1:1 | 차분 후 매핑 | 0:0(자체 트리) | 부분 |
| 그리는 주체 | OS 위젯 | UIView/CALayer | Compose → Skia | 브라우저 엔진 |
| 접근성 자동화 | 100% | 100% | 직접 제공 필요 | 100% (HTML 시맨틱) |
| OS 디자인 즉시 반영 | 가장 빠름 | 빠름 | 중간 | 빠름 |
| 커스텀 디자인 자유도 | 낮음 | 중간 | 높음 | 매우 높음 |
| 메모리(빈 화면) | 보통 | 보통 | 보통+ | 큼(브라우저 자체) |

---

## 🤔 트레이드오프

| 축 | 얻는 것 | 잃는 것 |
|---|---|---|
| OS 위젯 활용 | 검증된 텍스트/접근성/입력 | 자유로운 픽셀 제어 |
| 플랫폼 룩앤필 | 사용자 친숙함 | 크로스 플랫폼 일관성 |
| OS 업데이트 추종 | 자동 | 통제 불가 (Apple/Google이 결정) |
| 두 OS 매핑 | 빠른 출시 | 두 모델의 차이가 새는 추상화 |
| 자체 렌더 도입(Compose) | 더 자유로운 디자인 | 접근성을 직접 만들어야 함 |

**합성파의 본질적 약점**: 두 OS의 위젯 모델이 다른 한, 매핑 추상화는 새는 추상화(leaky abstraction)일 수밖에 없다. iOS의 `UINavigationController`와 Android의 백 스택은 비슷해 보이지만 다르고, 그 차이를 완벽히 숨길 수는 없다.

---

## 📌 핵심 정리

- 플랫폼 합성파는 **OS의 위젯/그래픽 시스템**에 그리는 일을 위임한다.
- 네 갈래(Browser, Compose, SwiftUI, RN)는 모두 합성파지만, 매핑 두께와 그리는 주체에서 차이가 있다.
- RN이 가장 "네이티브 1:1"이고, Compose는 자체 렌더에 가장 가깝다.
- **얻는 것**: 플랫폼 룩앤필, OS 업데이트 자동 추종, 접근성/텍스트 무료.
- **잃는 것**: 픽셀 제어력, 크로스 플랫폼 일관성, 디자인 시스템 강제력.
- 두 OS 매핑은 새는 추상화 — 비슷해 보이지만 다른 개념을 공통 API로 묶는 일에 비용이 든다.

---

## 🤔 생각해볼 문제

**Q1.** SwiftUI는 처음에 UIKit 위에 얹혔는데, 점점 자체 렌더 컴포넌트가 늘어나고 있다. 왜 이 방향으로 가는가?

> UIKit은 명령형이고 SwiftUI는 선언형이다. 차분 결과를 UIView에 반영하는 비용이 적지 않다. 또 SwiftUI만의 새 기능(예: `.matchedGeometryEffect`)을 UIKit에 매핑하기 어렵다. Apple은 점진적으로 SwiftUI를 **독립적인 자체 렌더 시스템**으로 전환하고 있고, 이는 Flutter와 같은 방향이다. 즉 **선언형 API는 자체 렌더와 친화적**이다.

**Q2.** Compose가 "Skia로 직접 그린다"는 점에서 Flutter와 비슷한데, 왜 우리는 Compose를 합성파로 분류하는가?

> Compose는 **View 시스템 안에서** 동작한다. 외부 세계(키보드, 접근성, 윈도우 매니저)는 여전히 `android.view.View`로 본다. 또 Compose는 Android에서 OS가 제공하는 Skia를 쓴다 — 엔진을 들고 다니지 않는다. Flutter는 자체 Skia 빌드를 들고 다니며, OS는 단지 surface 하나만 제공한다. **"누가 그래픽 스택을 들고 다니는가"**가 갈림길이다.

**Q3.** React Native가 진짜 네이티브 위젯을 쓴다면, 왜 RN 앱은 "100% 네이티브 앱처럼 보이지 않는다"는 평을 받는가?

> 위젯은 네이티브지만 **레이아웃은 Yoga(Flexbox)**다. iOS의 Auto Layout이 아니다. 또 **JS 브리지 지연** 때문에 일부 인터랙션(스크롤 중 상태 변화)이 한 박자 늦는다. **애니메이션이 JS 스레드에 의존**할 때 부드럽지 않다. 즉 픽셀은 네이티브여도, **연결의 매끄러움**에서 차이가 난다. 신 아키텍처(Fabric+JSI+Hermes)는 이 격차를 줄이고 있다.

---

<div align="center">

**[⬅️ 이전: 두 철학](./01-two-philosophies.md)** | **[다음: 자체 렌더 Flutter ➡️](./03-self-render-flutter.md)**

</div>
