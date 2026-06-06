# 자체 렌더 — Flutter

---

## 🎯 핵심 질문

Flutter 앱을 iOS에서 실행한다. `Text('안녕')`이 화면에 나타난다. 이 글자는 누가 그렸는가?

답은 **`UILabel`도 아니고 Core Text도 아니다**. Flutter 엔진이 들고 다니는 Skia(또는 Impeller)가 직접 그렸다. iOS는 단지 **하나의 `FlutterView`** 안에 그 결과 픽셀을 화면에 띄워줄 뿐이다. 그 안에서 무슨 일이 일어나는지 OS는 모른다.

이게 "자체 렌더"의 정의다. **OS에게 캔버스 하나만 빌리고, 그 안의 모든 픽셀은 엔진이 책임진다.**

> 이 챕터의 질문: **Flutter는 왜 이 길을 택했고, 무엇을 얻고 무엇을 포기했는가? 자체 렌더는 어떻게 동작하는가?**

> 더 깊은 내용은 별도의 [flutter-deep-dive](../../flutter-deep-dive/)에서 다룬다. 여기서는 "왜 자체 렌더인가"에 집중한다.

---

## 🔍 왜 이게 존재하는가

Flutter는 Google이 만든 크로스 플랫폼 UI 프레임워크다. 2015년 처음 공개될 때 가장 큰 논쟁이 이거였다.

> "네이티브 위젯을 안 쓴다고? 미친 거 아니야?"

당시 React Native는 이미 인기를 얻고 있었고, 그 핵심 가치는 "진짜 네이티브 위젯"이었다. Flutter는 정반대로 갔다. **왜?**

### 이유 1 — 픽셀 단위의 일관성

기업 디자인 시스템(Material Design 자체, 또는 자사 브랜드)을 iOS와 Android 양쪽에서 **픽셀 단위로 똑같이** 구현하는 것은 합성파에서는 거의 불가능하다. iOS의 모서리 안티앨리어싱과 Android의 그것은 다르다. 텍스트 baseline이 1픽셀씩 어긋난다. 그림자 알고리즘이 다르다.

Flutter는 이 문제를 **근본적으로 해결**한다. 같은 엔진이 같은 코드로 같은 픽셀을 그리므로, 두 OS의 결과가 비트 단위로(거의) 같다. 디자이너에게 이건 큰 장점이다.

### 이유 2 — 새는 추상화의 제거

합성파는 "두 OS의 위젯을 공통 API로 묶기"라는 영원한 숙제를 가진다. iOS의 `UINavigationController`와 Android의 백 스택을 어떻게 통일할 것인가? 키보드 표시 동작의 차이를 어떻게 숨길 것인가? **이 매핑은 절대 완벽해지지 않는다.**

Flutter는 이 문제를 **회피**한다. 양쪽 OS에 똑같은 자체 위젯을 깔아버린다. 매핑할 게 없다. Flutter의 `Navigator`는 Flutter 위젯이지 OS 위젯이 아니다. 두 OS에서 동작 모델이 동일하다.

### 이유 3 — 60fps의 통제

OS의 위젯은 OS의 스케줄링에 의존한다. iOS의 UIKit은 메인 스레드에서 layout/draw를 한다. Android는 UI 스레드. **이들이 바쁘면 우리 프레임도 늦는다.**

Flutter는 자체 스레드 모델(UI/Raster/Platform/IO)을 가지고, **자체 vsync 동기화**를 한다. 60fps(또는 120fps)을 엔진이 직접 책임진다. OS의 다른 작업과 경쟁하지 않는다.

### 이유 4 — 새 플랫폼으로의 확장

Flutter는 처음부터 "iOS와 Android만이 아닌, 모든 화면"을 노렸다. 데스크톱(Windows, macOS, Linux), 웹, 임베디드(자동차 대시보드, 키오스크). **자체 렌더라면 새 플랫폼이 GL/Vulkan/Metal만 지원하면 어디든 간다**. 합성파는 새 플랫폼마다 위젯 매핑을 새로 만들어야 한다.

이게 Flutter의 결정적 동기였다고 본다 — Google이 Fuchsia OS를 만들면서 Flutter를 함께 만든 게 우연이 아니다.

---

## 😱 흔한 오해

### Before: "Flutter는 무겁다"

"엔진을 들고 다니니까 앱 크기가 크고 느리겠지"라는 인상. 절반만 맞다.

- ✅ 바이너리 크기는 실제로 크다 (+5~15MB 정도 엔진).
- ✅ 첫 프레임까지의 cold start는 합성파보다 살짝 느릴 수 있다.
- ❌ 런타임 성능은 빠르다. 오히려 합성파보다 60fps 유지가 쉽다.
- ❌ 메모리 사용량은 비슷하거나 적다 (위젯 객체가 가벼움).

런타임에서 Flutter는 "한 화면 = 하나의 OpenGL/Metal surface" 모델이라 OS의 합성 비용이 적다.

### Before: "Flutter는 위젯이 진짜가 아니라 그림이라 동작이 가짜다"

Flutter 위젯이 "OS 위젯의 그림자"라는 인상. 동작까지 가짜라는 건 오해다.

`CupertinoButton`을 누르면 진짜로 햅틱 피드백이 일어나고(엔진이 iOS의 햅틱 API를 호출), 스크롤은 iOS의 물리 곡선을 정확히 흉내 낸다(Flutter가 iOS의 ScrollView 물리를 코드로 재구현). **동작은 진짜다.** 그리는 주체만 엔진일 뿐이다.

다만 — 그래서 OS가 새 동작을 추가하면(예: iOS의 새 햅틱 패턴) Flutter가 따라 구현해야 한다.

---

## ✨ 올바른 이해

### After: "자체 렌더는 OS와 협상의 형태가 다르다"

Flutter도 OS와 협상한다. 단지 **협상의 위치**가 다르다.

| 무엇 | 합성파 (RN, SwiftUI 등) | 자체 렌더 (Flutter) |
|---|---|---|
| 위젯 | OS가 제공 | 엔진이 자체 구현 |
| 그래픽 컨텍스트 | OS의 ViewController, Activity | 단 하나의 FlutterView |
| 이벤트 | OS의 위젯이 받음 → 콜백 | OS가 좌표만 전달 → 엔진이 hit test |
| 텍스트 | OS의 텍스트 엔진 | 엔진의 자체 텍스트 엔진 |
| 접근성 | OS 위젯에서 자동 | Semantics Tree를 별도로 제공 |
| 시스템 통합 | 위젯 단위 | 채널(MethodChannel) |
| 폰트 | OS 폰트 | OS 폰트 + 앱 폰트 (자체 fallback) |

**모든 것이 단 하나의 FlutterView 안에서 일어난다.** OS와의 접점은 그 View 하나, 그리고 platform channel이다.

### After: "자체 렌더는 '재발명'이 아니라 '집중된 재구현'이다"

Flutter는 OS의 모든 것을 재발명한 게 아니다. **렌더링과 위젯**만 자체 구현했다.

- 그래픽: 자체 (Skia/Impeller)
- 위젯 라이브러리: 자체 (Material, Cupertino)
- 텍스트 셰이핑: 자체 (HarfBuzz 통합)
- 폰트 fallback: 자체

반면:

- 폰트 파일: OS의 시스템 폰트 사용 가능
- 키보드 IME: OS 위임
- 카메라/마이크: OS 위임 (channel)
- 네트워크: OS 위임 (Dart의 HttpClient → OS socket)
- 파일 시스템: OS 위임

즉 **사용자가 보는 픽셀과 위젯의 동작만** 자체 구현하고, 나머지는 OS에 위임한다. 이게 가능한 가장 작은 자체 렌더의 범위다.

---

## 🔬 내부 동작 원리

### 1. 단 하나의 FlutterView

Flutter 앱이 iOS에서 실행되면 화면에는 단 하나의 위젯이 있다.

```
UIWindow
  └─ UIViewController (FlutterViewController)
       └─ FlutterView  ← 이 안의 모든 픽셀을 엔진이 그림
```

`FlutterView`는 iOS의 `UIView` 한 종류다. 그 안에는 OpenGL 또는 Metal layer가 있다. 엔진은 이 layer에 그린다. iOS의 입장에서 보면 "그냥 큰 UIView 한 개"가 있을 뿐이다.

Android에서도 같다. `FlutterView`는 `android.view.SurfaceView`(또는 `TextureView`)이고, 그 위에 엔진이 그린다.

### 2. 네 가지 트리

Flutter 안에서는 네 개의 트리가 공존한다.

```
Widget Tree       (선언, 매 빌드마다 새로 만들어짐, 가벼움)
   ↓
Element Tree      (위 두 트리 사이의 연결, 라이프사이클 관리)
   ↓
RenderObject Tree (실제 layout/paint 담당, 무거움, 가능하면 재사용)
   ↓
Layer Tree        (Skia로 보낼 합성 정보)
```

핵심: **Widget은 값(value)이고 RenderObject가 객체(object)다.** Widget을 매 프레임 새로 만들어도 비용이 적은 이유는, RenderObject는 거의 재사용되기 때문이다.

이 구조는 SwiftUI와 매우 유사하다. SwiftUI의 View ↔ UIView 관계가 Flutter의 Widget ↔ RenderObject 관계와 같다. 차이는 SwiftUI의 UIView는 OS 위젯이고, Flutter의 RenderObject는 자체 객체라는 점.

### 3. Skia/Impeller로의 변환

RenderObject가 paint를 호출하면 Skia 명령이 발행된다.

```
paint(Canvas canvas) {
  canvas.drawRRect(rrect, paint);  // 모서리 둥근 사각형
  canvas.drawParagraph(paragraph, offset);  // 텍스트
}
```

이 Canvas는 Flutter의 추상화지만 결국 Skia의 `SkCanvas` 위에 매핑된다. `SkCanvas`는 Skia의 백엔드(Metal/Vulkan/OpenGL)에 따라 GPU 명령으로 변환된다.

iOS 17부터는 기본 백엔드가 Impeller로 바뀌었다. Impeller는 Flutter 팀이 만든 Metal 전용 렌더러로, **셰이더 컴파일 jank**를 해결하기 위해 모든 셰이더를 사전 컴파일한다.

```
Flutter Canvas API
   ↓
Skia (SkCanvas, SkPaint)
   ↓
Skia 백엔드 (Metal/Vulkan/OpenGL)
   ↓
GPU
```

또는 Impeller 경로:

```
Flutter Canvas API
   ↓
Impeller (자체 렌더러)
   ↓
Metal (iOS) / Vulkan (Android 신버전)
   ↓
GPU
```

### 4. 입력 이벤트의 자체 hit test

탭이 일어났을 때.

```
사용자가 (x, y)를 탭
   │
   ▼
iOS UIKit이 FlutterView.hitTest 호출
   │
   ▼
FlutterView가 좌표를 엔진으로 전달
   │
   ▼
엔진의 GestureBinding이 RenderObject 트리 탐색
   │   (RenderBox.hitTest를 재귀적으로 호출)
   ▼
충돌한 위젯들의 GestureRecognizer가 경쟁
   │
   ▼
승자가 onTap 콜백 발화
```

핵심: **iOS는 좌표만 알려준다.** 그 안에서 누구를 맞췄는지는 엔진이 자체 트리로 탐색한다. UIKit의 `hitTest:withEvent:`는 호출되지 않는다(`FlutterView` 자신만 받고 끝).

### 5. 접근성 — 두 번째 트리

가장 까다로운 부분이다. iOS의 VoiceOver는 `UIView`의 접근성 속성을 읽는다. 그러나 Flutter는 `UIView`가 하나뿐이다. 어떻게 위젯별 접근성을 노출할까?

답: **Semantics Tree**를 별도로 만들어 OS에 제공한다.

```
RenderObject Tree   →  렌더용 (픽셀)
Semantics Tree      →  접근성용 (의미)
```

엔진은 Semantics Tree를 iOS의 `UIAccessibilityElement` 배열, Android의 `AccessibilityNodeInfo` 트리로 변환해서 OS에 제공한다. VoiceOver는 마치 위젯들이 진짜인 것처럼 읽을 수 있다.

비용: 위젯 작성자가 `Semantics(label: '...', child: ...)`로 의미를 직접 명시해야 한다. 빠뜨리면 스크린리더가 침묵한다. 합성파에서는 OS 위젯이 자동으로 처리해주는 부분이라 이게 자체 렌더의 큰 운영 비용이다.

---

## 💻 실전 실험

### 실험 1 — 위젯이 그림인지 진짜인지 확인

iOS에서 Flutter 앱을 실행하고 Xcode의 **Debug View Hierarchy**를 연다. 화면에 100개의 위젯이 있어도 UIView 트리에는 단 하나의 `FlutterView`만 보인다. 이게 자체 렌더의 가장 명확한 증거다.

같은 화면을 RN으로 만들면 100개의 `UIView`, `UILabel`, `UIButton`이 트리에 모두 보인다.

### 실험 2 — 같은 코드, 두 OS, 픽셀 비교

```dart
Container(
  width: 200,
  height: 100,
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(16),
    boxShadow: [BoxShadow(blurRadius: 8, color: Colors.black26)],
  ),
  child: Center(child: Text('Hi', style: TextStyle(fontSize: 24))),
)
```

이걸 iOS와 Android에서 캡처하고 diff를 떠보자. **거의 같은 픽셀**이 나온다 (시스템 폰트가 다른 경우는 텍스트만 다름).

같은 디자인을 SwiftUI와 Compose로 각각 만들어 비교하면 모서리 안티앨리어싱과 그림자 알고리즘 차이로 픽셀이 어긋난다. **Flutter의 일관성이 가장 강력한 지점이다.**

### 실험 3 — OS 디자인 업데이트가 안 따라온다

iOS 시뮬레이터를 iOS 16 → 17로 업그레이드한다. 같은 Flutter 앱을 두 버전에서 실행하고 캡처를 비교한다. `CupertinoButton`의 모양은 **거의 동일**하다 — 엔진이 그리는 모양은 SDK에 박제되어 있기 때문이다.

같은 실험을 SwiftUI/RN 앱으로 하면, iOS 17의 새 컴포넌트 스타일이 자동으로 반영되어 모양이 살짝 달라진다. 이게 자체 렌더의 가장 큰 약점이다.

---

## 📊 측정

| 항목 | 값 |
|---|---|
| Flutter 엔진 크기 | iOS ~5MB, Android ~6MB |
| Hello World 앱 크기 | iOS ~15MB, Android ~10MB |
| Cold start (저사양) | 600~1500ms |
| 빈 화면 메모리 | 30~60MB |
| 60fps jank 빈도 | Impeller 도입 후 매우 낮음 |
| 텍스트 셰이핑 정확도 | 거의 OS 수준 (특수 스크립트 일부 차이) |
| Semantics Tree 오버헤드 | 위젯 트리 빌드의 ~5-15% |

---

## 🤔 트레이드오프

| 축 | 자체 렌더 (Flutter) |
|---|---|
| 크로스 플랫폼 일관성 | ✅ 최강 — 픽셀까지 같음 |
| 디자인 제어력 | ✅ 완전 — 모든 픽셀이 우리 것 |
| 60fps 보장 | ✅ 엔진이 직접 — 유리 |
| 새 플랫폼 확장 | ✅ Surface + GPU만 있으면 |
| 플랫폼 룩앤필 | ❌ 흉내일 뿐 — OS 업데이트 안 따라옴 |
| 바이너리 크기 | ❌ 엔진 동봉 — 5~15MB 더 |
| Cold start | ❌ 엔진 초기화 비용 |
| 접근성 | ❌ Semantics를 직접 구성 |
| 시스템 색상/폰트 | ❌ 명시적으로 가져와야 함 |
| OS 새 기능 채택 | ❌ Flutter 팀이 따라잡을 때까지 대기 |

**핵심 트레이드오프**: **"OS의 자산을 포기하는 대가로 통제를 얻는다."** 이 거래가 가치 있는지는 제품의 성격에 달려 있다.

---

## 📌 핵심 정리

- Flutter는 **자체 렌더** 철학의 대표주자다. OS에게 캔버스 하나만 빌리고 모든 픽셀을 엔진이 그린다.
- 이유: 픽셀 단위 일관성, 새는 추상화 회피, 60fps 통제, 새 플랫폼 확장 용이.
- 위젯/그래픽/텍스트는 자체 구현하고, 그 외(키보드, 카메라, 네트워크)는 OS 위임.
- 네 트리(Widget → Element → RenderObject → Layer)가 협력하여 Skia/Impeller에 그린다.
- 단 하나의 FlutterView 안에서 모든 일이 일어남 — OS는 그 View의 존재만 안다.
- 접근성을 위해 Semantics Tree를 별도로 유지 (수동 작업).
- **OS 자산을 포기한 대가로 통제와 일관성을 얻는다.**

> 더 깊은 내용 — Element/RenderObject 라이프사이클, Compositor 스레드 모델, Impeller의 사전 컴파일 셰이더, Platform Channel의 비동기 모델 등은 [flutter-deep-dive](../../flutter-deep-dive/) 참조.

---

## 🤔 생각해볼 문제

**Q1.** Flutter가 자체 렌더를 한다면, OS의 새 폰트(예: iOS의 새 시스템 폰트)는 어떻게 받는가?

> Flutter는 OS의 폰트 파일은 **그대로 사용한다**. iOS의 `SF Pro` 폰트는 시스템에 설치된 파일이고, Flutter 엔진의 `libtxt`/`SkParagraph`는 그 폰트 파일을 읽어 셰이핑한다. 즉 **폰트 데이터는 OS, 셰이핑/렌더는 엔진**. 그래서 새 폰트는 OS 업데이트로 자동 반영되지만, 그 폰트로 그린 결과의 미세한 모양(hinting, subpixel)은 다를 수 있다.

**Q2.** Flutter가 "엔진이 모든 픽셀을 그린다"고 했는데, 그렇다면 OS의 상태 바, 키보드, 알림은 어떻게 그려지는가?

> 그것들은 **Flutter가 그리지 않는다**. OS의 위젯이다. Flutter의 `FlutterView`는 화면의 일부일 뿐이고, 상태 바/홈 인디케이터/키보드는 그 View 위에 OS가 덧칠한다. 키보드가 올라오면 Flutter는 화면 영역이 줄어든 것을 `MediaQuery.viewInsets`로 통지받고, **자기 영역 안에서만** 다시 그린다. 즉 Flutter의 자체 렌더 범위는 **자기 View 안**이다.

**Q3.** Flutter 위젯의 `CupertinoButton`이 진짜 `UIButton`이 아닌데, 사용자는 왜 거의 구분하지 못하는가? 그리고 어떨 때 구분이 가능한가?

> 일반적인 시각/촉각 경험은 Flutter 팀이 정교하게 흉내 냈기 때문에 구분이 어렵다. 그러나 다음 경우엔 차이가 드러난다 — (a) iOS의 새 OS 버전에서 디자인이 바뀌었는데 Flutter SDK가 안 따라잡았을 때, (b) 시스템 폰트가 OS 업데이트로 미세하게 변했을 때, (c) Apple만 알 수 있는 내부 햅틱/사운드 패턴, (d) 접근성에서 `Semantics`를 빠뜨렸을 때(스크린리더 사용자에게 즉시 들킴). 즉 **눈에 띄지 않는 것은 시각 디자인이고, 들키기 쉬운 것은 접근성과 시스템 통합**이다.

---

<div align="center">

**[⬅️ 이전: 플랫폼 합성](./02-platform-composition.md)** | **[다음: 트레이드오프 ➡️](./04-tradeoffs.md)**

</div>
