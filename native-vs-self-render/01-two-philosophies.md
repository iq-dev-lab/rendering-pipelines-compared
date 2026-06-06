# 두 철학 — 플랫폼 합성 vs 자체 렌더

---

## 🎯 핵심 질문

크로스 플랫폼 UI 프레임워크를 만든다고 하자. 같은 코드로 iOS와 Android 양쪽에서 동작해야 한다. 어떻게 그릴 것인가?

선택은 사실상 **두 가지뿐**이다.

1. **플랫폼 위젯을 합성한다** — iOS에서는 `UIView`, Android에서는 `android.view.View`를 만들어 OS에게 "이걸 그려줘"라고 위임한다. 프레임워크는 위젯 트리를 관리할 뿐 픽셀에는 손대지 않는다.
2. **자체 캔버스에 직접 그린다** — 화면 전체에 큰 `Surface` 하나를 깔고, 엔진이 모든 픽셀을 Skia/Impeller로 직접 칠한다. 플랫폼 위젯은 단 하나, 그 캔버스를 담는 컨테이너뿐이다.

같은 "크로스 플랫폼"이라는 목표를, **정반대 방향**으로 푸는 두 갈래다. Browser·Jetpack Compose·SwiftUI·React Native는 1번. Flutter는 2번.

> 이 챕터의 질문: **왜 이 두 갈래가 갈렸고, 각각 무엇을 얻고 무엇을 잃는가?**

---

## 🔍 왜 이게 존재하는가

크로스 플랫폼 UI는 본질적으로 불가능에 가까운 문제다. iOS의 버튼은 Apple Human Interface Guidelines를 따라 특정 모서리 곡률, 특정 폰트, 특정 햅틱을 가진다. Android의 버튼은 Material Design의 ripple 효과, 다른 폰트, 다른 그림자를 가진다. **같은 "버튼"이 두 OS에서 다르게 보이고 다르게 동작한다.**

이 차이를 어떻게 다룰 것인가? 두 가지 철학이 있다.

### 철학 A — "플랫폼을 존중하라"

> 사용자는 자기 OS의 버튼이 어떻게 생겼는지 안다. 그 기대를 깨지 마라. OS가 그리게 두고, 우리는 그 위에 추상화만 얹자.

이 입장에서 크로스 플랫폼 프레임워크의 역할은 **공통 API**를 제공하는 것이다. 픽셀은 OS가 그린다. React Native가 가장 대표적이다. `<Button>`을 쓰면 iOS에서는 진짜 `UIButton`이, Android에서는 진짜 `android.widget.Button`이 만들어진다.

Browser도 이 범주에 가깝다. `<input type="button">`은 OS의 네이티브 버튼처럼 보이도록 렌더 엔진이 OS의 테마를 흉내 낸다(혹은 직접 호출한다). 사용자는 "이건 내 OS의 일부야"라고 느낀다.

### 철학 B — "픽셀을 우리가 책임진다"

> 플랫폼 일관성은 환상이다. 우리 앱은 우리 앱처럼 보여야 하고, 어느 OS에서든 똑같이 동작해야 한다. 픽셀까지 우리가 통제하지 않으면 그 일관성은 절대 못 얻는다.

이 입장에서는 OS의 위젯을 신뢰하지 않는다. OS가 버전 업데이트로 버튼 모양을 바꾸면? 우리 디자인이 깨진다. OS의 텍스트 렌더링 버그가 있으면? 우리 앱에 영향이 간다. 차라리 **우리가 직접 그리자**.

Flutter가 이 입장의 대표주자다. Flutter 앱에서 보이는 모든 버튼, 모든 텍스트, 모든 그림자는 Flutter 엔진(Skia 또는 Impeller)이 직접 그린 것이다. iOS의 `UIButton`은 단 하나도 없다.

게임 엔진(Unity, Unreal)도 이 철학이다. UI까지 게임처럼 자체 렌더한다. 그래서 게임 UI는 어느 플랫폼에서든 똑같이 보인다.

---

## 😱 흔한 오해

### Before: "Flutter는 네이티브 위젯을 쓴다"

많은 개발자가 Flutter의 `Cupertino` 위젯이 진짜 iOS `UIKit`을 쓴다고 착각한다. 아니다. `CupertinoButton`은 **Flutter 엔진이 그린 iOS 버튼처럼 생긴 그림**이다. 픽셀 단 하나도 `UIButton`이 그린 게 아니다.

이게 왜 중요한가? iOS 17에서 Apple이 버튼 디자인을 살짝 바꿨다고 하자. 진짜 `UIButton`을 쓰는 React Native 앱은 그 변화를 자동으로 받는다. Flutter 앱은? Flutter SDK가 업데이트되어 `CupertinoButton`의 모양을 따라잡을 때까지 옛날 iOS 16 디자인을 그대로 보여준다.

### Before: "React Native는 자바스크립트 엔진이 그린다"

또 다른 흔한 오해. React Native가 JS로 렌더링한다고 생각하는 사람이 많다. 아니다. RN의 JS 코드는 **위젯 트리를 기술**할 뿐, 실제 렌더링은 **네이티브 위젯**이 한다.

`<View>` → iOS의 `UIView`, Android의 `android.view.ViewGroup`.
`<Text>` → iOS의 `UILabel`(또는 텍스트 렌더링 노드), Android의 `TextView`.

JS 쪽에서 일어나는 일은 "어떤 위젯을, 어디에, 어떤 prop으로 만들지" 결정하는 것뿐이다. 그림 그리는 일은 100% 네이티브 OS의 몫이다. 그래서 RN 앱은 진짜로 네이티브 룩앤필을 가진다.

---

## ✨ 올바른 이해

### After: "프레임워크는 그리는 주체와 추상화의 위치를 선택한다"

크로스 플랫폼 UI 프레임워크를 정확히 이해하려면, **두 질문**을 분리해야 한다.

1. **누가 픽셀을 그리는가?** — OS의 위젯 시스템인가, 프레임워크 자체의 엔진인가?
2. **추상화는 어디에 있는가?** — 공통 API → 플랫폼 위젯 매핑인가, 공통 위젯 → 공통 렌더러인가?

| 프레임워크 | 픽셀을 그리는 주체 | 추상화 위치 |
|---|---|---|
| Browser (Chrome/Safari) | OS의 그래픽 스택 + 엔진의 합성 | HTML/CSS → 렌더 트리 → 레이어 |
| Jetpack Compose | Android의 Skia (플랫폼이 제공) | Composable → SlotTable → Canvas |
| SwiftUI | iOS의 Core Animation/Metal | View → 변경 차분 → UIView/CALayer |
| React Native | iOS/Android의 네이티브 위젯 | JS 컴포넌트 → Shadow Tree → Native View |
| Flutter | Flutter 엔진(Skia/Impeller) | Widget → Element → RenderObject → Layer |

이 표가 핵심이다. **앞 네 줄은 모두 "플랫폼 위젯/플랫폼 그래픽 스택"에 위임**한다. 마지막 한 줄, Flutter만 다르다. Flutter는 OS에게 "이 영역에 그릴 권한을 달라"고만 요청하고, **그 안의 모든 픽셀은 엔진이 직접 칠한다**.

### After: "두 철학은 같은 비용을 다른 쪽에서 지불한다"

세상에 공짜 점심은 없다. 두 철학 모두 비용을 지불하는데, 그 비용의 위치가 다르다.

- **플랫폼 합성**은 그리는 비용을 OS에 떠넘기는 대신, **플랫폼 차이를 흡수하는 비용**을 프레임워크가 진다. iOS와 Android의 View 모델이 다르므로 매핑 레이어가 복잡해진다.
- **자체 렌더**는 매핑 비용을 없애는 대신, **렌더링 비용**을 직접 진다. 엔진을 만들어야 하고, 폰트도 직접 처리해야 하고, 접근성도 처음부터 다시 구현해야 한다.

같은 "크로스 플랫폼"이라는 결과를, 한쪽은 **위로 추상화**하고 다른 쪽은 **아래로 통일**해서 얻는다.

---

## 🔬 내부 동작 원리

### 1. 위젯 트리의 종착지

두 철학의 가장 큰 구조적 차이는 **위젯 트리가 어디에 도착하느냐**다.

**플랫폼 합성 (React Native)**

```
JS 쪽:  <View>
          <Text>Hi</Text>
        </View>
            │
            ▼  (브리지/JSI)
네이티브: UIView
            └─ UILabel("Hi")     ← iOS가 진짜로 그린다
         또는
          ViewGroup
            └─ TextView("Hi")    ← Android가 진짜로 그린다
```

위젯 트리는 **네이티브 위젯 트리**로 변환되고, 거기서 끝난다. 그 다음의 layout/paint/composite는 모두 OS가 한다.

**자체 렌더 (Flutter)**

```
Dart:   Container(
          child: Text("Hi"),
        )
            │
            ▼
Element: ContainerElement
            └─ TextElement
            │
            ▼
RenderObject: RenderConstrainedBox
            └─ RenderParagraph
            │
            ▼
Layer:  ContainerLayer
            └─ PictureLayer (Skia 명령들)
            │
            ▼
GPU:    Flutter 엔진이 Metal/Vulkan/OpenGL로 직접 발행
```

위젯 트리는 **Skia/Impeller 명령**까지 내려간다. OS는 그 결과 픽셀 버퍼를 화면에 띄울 뿐, 위젯의 존재를 모른다.

### 2. 텍스트 렌더링의 위치

텍스트는 두 철학의 차이를 가장 잘 드러내는 영역이다.

**플랫폼 합성**

```swift
// SwiftUI — Text는 결국 UILabel 또는 Core Text 호출
Text("안녕")
  .font(.system(size: 17))
```

iOS의 Core Text가 한글 자모 조합, 줄바꿈, 양방향 텍스트(BiDi)를 모두 처리한다. 우리는 폰트 렌더링 코드를 한 줄도 안 짠다.

**자체 렌더**

```dart
// Flutter — Text는 Skia의 SkParagraph로 직접 그려진다
Text('안녕', style: TextStyle(fontSize: 17))
```

Flutter는 자체 텍스트 엔진(`libtxt` → 이후 Skia의 `SkParagraph`)을 가진다. HarfBuzz로 shaping, ICU로 줄바꿈, 자체 폰트 fallback. **OS의 텍스트 스택과 별개**다. 그래서 같은 폰트라도 미세하게 다르게 렌더된다.

### 3. 입력 이벤트의 라우팅

탭이 일어났을 때 누가 받느냐도 다르다.

**플랫폼 합성**

```
사용자 탭
   │
   ▼
OS의 hit test (UIKit/Android View 시스템)
   │
   ▼
UIView.hitTest() → 해당 View가 이벤트 받음
   │
   ▼
프레임워크가 콜백 발화 (onPress 등)
```

OS가 hit test를 한다. 우리 프레임워크는 OS가 "이 View가 맞았어"라고 알려준 후에 콜백을 부른다.

**자체 렌더**

```
사용자 탭
   │
   ▼
OS가 단 하나의 FlutterView에게 좌표 (x, y) 전달
   │
   ▼
Flutter 엔진이 자체 hit test
   │   (RenderObject 트리를 좌표로 탐색)
   ▼
GestureDetector가 이벤트 받음 → onTap 발화
```

OS는 좌표만 던진다. **hit test도 자체 구현**한다. RenderObject 트리를 좌표로 탐색해서 누가 맞았는지 찾는다.

### 4. 접근성 (Accessibility) 노드

가장 까다로운 부분.

**플랫폼 합성**: 네이티브 위젯이 자동으로 접근성 노드가 된다. iOS의 VoiceOver, Android의 TalkBack이 `UIButton`을 만나면 "버튼"이라고 자동으로 읽는다. 공짜.

**자체 렌더**: Flutter는 위젯 트리를 별도로 **Semantics Tree**로 변환해 OS에게 제공한다. 즉 두 트리를 유지한다 — 그리는 트리(RenderObject)와 읽어주는 트리(Semantics). 빠뜨리면 스크린리더가 동작하지 않는다.

---

## 💻 실전 실험

### 실험 1 — "같은 버튼"이 정말 같은가?

iOS 시뮬레이터에서 React Native와 Flutter로 똑같이 "OK"라는 기본 버튼을 만들어 화면 캡처하고 픽셀 비교를 해보자.

```jsx
// React Native
<Button title="OK" onPress={handle} />
```

```dart
// Flutter (Cupertino)
CupertinoButton(child: Text('OK'), onPressed: handle)
```

겉보기엔 같지만, RN은 진짜 `UIButton`이라 Apple이 iOS를 업데이트하면 따라간다. Flutter는 SDK 버전에 박제된 모양이다. iOS 베타에서 두 앱을 같이 띄워보면 미세한 차이(폰트 weight, 모서리 반경)가 보일 수 있다.

### 실험 2 — 텍스트의 자모 조합 차이

한글 "ㄱㅏㄴ" → "간" 조합을 빠르게 입력했을 때 두 프레임워크가 어떻게 보여주는지 비교한다. iOS의 Core Text는 IME의 미완성 글자(composing)에 밑줄을 자동으로 긋는다. Flutter는 같은 동작을 하지만, 폰트 메트릭이 살짝 다를 수 있어 baseline이 1픽셀 정도 어긋날 수 있다.

### 실험 3 — OS 다크 모드 전환

iOS에서 시스템 다크 모드를 토글해보자.

- **SwiftUI/Compose/RN**: 시스템 색상(`UIColor.label`, `colorScheme`)을 쓴 위젯은 자동으로 색이 바뀐다.
- **Flutter**: `MediaQuery.platformBrightness`를 감지해서 **앱이 직접** 색을 바꿔야 한다. 시스템 색상을 직접 쓰는 개념이 없다(엔진이 OS 색을 모름).

---

## 📊 측정

| 항목 | 플랫폼 합성 | 자체 렌더 |
|---|---|---|
| 첫 프레임 latency | OS 위젯 생성 비용 | 엔진 초기화 + Skia 워밍업 |
| 메모리 (빈 앱) | ~10MB (OS 위젯) | ~30-50MB (엔진 + 폰트 atlas) |
| 바이너리 크기 | 작음 (OS 의존) | 큼 (+5~15MB 엔진) |
| 텍스트 렌더 정확도 | OS 기본 = 100% | 자체 = 미세 차이 |
| 60fps 보장 난이도 | OS 스케줄링에 의존 | 엔진이 직접 제어 → 유리 |
| 새 OS 디자인 반영 | 즉시 (재컴파일 없이) | SDK 업데이트 필요 |

특히 마지막 줄이 결정적이다. iOS 19에서 모든 버튼이 새 모양이 된다면, RN 앱은 **재빌드도 없이** 새 디자인을 받는다. Flutter는 Flutter 팀이 따라잡아 새 SDK를 내고, 우리가 그걸로 다시 빌드해야 한다.

---

## 🤔 트레이드오프

| 축 | 플랫폼 합성 (Browser/Compose/SwiftUI/RN) | 자체 렌더 (Flutter) |
|---|---|---|
| 룩앤필 | 플랫폼 네이티브 (자동) | 우리가 정한 디자인 (자동으로 통일) |
| 일관성 | 플랫폼별로 다름 | 모든 플랫폼에서 똑같음 |
| OS 업데이트 추종 | 자동 | SDK 의존 (지연) |
| 픽셀 제어력 | 제한적 (OS 위젯 한계) | 완전 |
| 텍스트/폰트 처리 | OS가 알아서 | 직접 구현 |
| 접근성 | 자동 | 수동 (Semantics) |
| 바이너리 크기 | 작음 | 큼 |
| 새 OS 위젯 채택 | 빠름 | 늦음 |
| 디자인 시스템 강제 | 어려움 | 쉬움 |

요약: **플랫폼을 따라갈 것인가, 우리만의 일관성을 가질 것인가**의 선택이다.

---

## 📌 핵심 정리

- 크로스 플랫폼 UI는 두 갈래로 갈렸다: **플랫폼 합성** vs **자체 렌더**.
- 합성파(Browser, Compose, SwiftUI, RN)는 **OS의 위젯을 제어**해 플랫폼 룩앤필을 그대로 얻는다.
- 자체 렌더파(Flutter)는 **엔진이 모든 픽셀을 직접 그려** 크로스 플랫폼 일관성과 완전한 제어를 얻는다.
- 두 철학은 같은 비용을 다른 위치에서 지불한다 — 추상화 위인가, 통일 아래인가.
- React Native와 Flutter는 같은 "크로스 플랫폼"인데 정반대 철학이다(5장에서 자세히).

---

## 🤔 생각해볼 문제

**Q1.** 게임은 거의 모두 "자체 렌더" 방식이다. 왜 게임에서는 이 방식이 자연스럽고, 비즈니스 앱에서는 논쟁의 대상인가?

> 게임은 **자체 세계**가 콘셉트의 일부다. 마인크래프트가 iOS와 Android에서 다르게 보이면 오히려 이상하다. 반면 메모 앱은 사용자가 "OS의 일부"로 인지하므로 플랫폼 룩앤필이 자연스럽다. 즉 **제품의 정체성이 OS와 분리되어 있는가**가 기준이다.

**Q2.** 만약 Apple이 내일부터 모든 앱에 새로운 디자인 언어를 강제한다면(예: visionOS 스타일), 합성파 프레임워크와 자체 렌더 프레임워크 각각 어떤 대응 비용이 들까?

> 합성파(SwiftUI, RN)는 OS 위젯이 자동으로 바뀌므로 거의 무료다. 단, 커스텀 디자인을 한 부분은 손봐야 한다. 자체 렌더(Flutter)는 **엔진의 모양 라이브러리 전체**를 다시 그려야 한다. Flutter 팀의 부담이 크고, 앱 개발자도 SDK 업데이트를 기다려야 한다. 이게 Flutter가 "OS 디자인을 따라가는 것"보다 "고유 디자인을 가진 앱"에 더 어울리는 이유다.

**Q3.** Browser는 두 철학 중 어디에 속하는가? 명확하지 않다면 왜인가?

> Browser는 **하이브리드**다. `<input>` 같은 폼 요소는 OS의 네이티브 컨트롤을 쓰거나 흉내 낸다(플랫폼 합성에 가까움). 그러나 `<canvas>`, `<svg>`, CSS로 그린 일반 div는 브라우저 엔진(Blink/WebKit)이 Skia/Core Graphics로 직접 그린다(자체 렌더에 가까움). 결국 Browser는 **두 모드를 한 페이지 안에 섞는** 독특한 시스템이다. 그래서 우리는 Browser를 "주로 합성파"에 두지만, GPU 단계로 가면 결국 자체 렌더와 거의 같은 길을 걷는다.

---

<div align="center">

**[⬅️ 이전 챕터: transform 나란히 비교](../paint-and-composite/06-side-by-side.md)** | **[다음: 플랫폼 합성 ➡️](./02-platform-composition.md)**

</div>
