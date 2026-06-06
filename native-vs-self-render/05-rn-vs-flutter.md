# RN vs Flutter — 같은 목표, 정반대 길

---

## 🎯 핵심 질문

React Native와 Flutter는 둘 다 **크로스 플랫폼 모바일 UI 프레임워크**다. 같은 목표를 노린다 — "한 코드베이스로 iOS와 Android 모두에서 동작하는 앱."

그런데 둘은 **거의 모든 면에서 정반대**다.

| | React Native | Flutter |
|---|---|---|
| 언어 | JavaScript/TypeScript | Dart |
| 위젯 | 진짜 네이티브 위젯 | 엔진이 그리는 그림 |
| 그리는 주체 | iOS/Android의 OS | Flutter 엔진 (Skia/Impeller) |
| 철학 | 플랫폼 합성 | 자체 렌더 |
| 룩앤필 | OS 그대로 | 모방 (Cupertino/Material) |
| 통신 | JS ↔ 네이티브 (브리지/JSI) | Dart ↔ 엔진 (FFI) |

두 프레임워크는 같은 문제를 **정확히 반대 방향**으로 풀었다. 어떻게 이 두 길이 모두 살아남았을까? 무엇이 어느 쪽을 더 적합하게 만드는가?

> 이 챕터의 질문: **같은 크로스 플랫폼이라는 목표에서 어떻게 정반대 결정이 나왔고, 그 결정들이 어떻게 일관된 시스템으로 귀결되는가?**

> 더 깊은 내용은 [react-native-deep-dive](../../react-native-deep-dive/)에서 다룬다. 여기서는 두 진영의 대비에 집중한다.

---

## 🔍 왜 이게 존재하는가

2015년, 두 프로젝트가 비슷한 시기에 시작되었다.

- **React Native** (Facebook, 2015) — "Learn once, write anywhere." React의 컴포넌트 모델로 진짜 네이티브 앱을 만들자.
- **Flutter** (Google, 2015 alpha) — "Beautiful native apps in record time." 픽셀 단위로 통제 가능한 새로운 UI 엔진.

두 팀 다 똑같이 "두 OS에 동시 출시해야 하는데 두 팀을 운영하는 비용이 너무 크다"는 문제를 봤다. 그러나 해결책은 정반대였다.

**Facebook의 진단**: 비용은 코드 중복이지 위젯이 아니다. 위젯은 그대로 두고, **로직과 트리만 공유**하자. → RN.

**Google의 진단**: 두 OS의 위젯 모델 차이 자체가 문제다. 위젯도 통일해야 진짜 일관성이 생긴다. → Flutter.

같은 문제를 다르게 진단했고, 다른 해법이 나왔다.

### 두 회사의 배경 차이

이 결정에는 회사의 사정이 깔려 있다.

- Facebook은 이미 거대한 iOS/Android 앱(Facebook, Instagram)을 가지고 있었다. **기존 네이티브 코드와 섞을 수 있어야 했다**. RN은 "기존 앱의 한 화면만 RN으로" 같은 점진적 도입이 가능하다.
- Google은 **Fuchsia**라는 새 OS를 만들고 있었고, Flutter는 그 OS의 기본 UI였다. 새 OS는 기존 위젯 시스템에 매여 있을 이유가 없다. **처음부터 통일된 자체 렌더**가 자연스러웠다.

기술 결정은 진공에서 일어나지 않는다. **회사가 가진 자산과 노리는 미래**가 결정에 녹아 있다.

---

## 😱 흔한 오해

### Before: "RN이 더 인기다 = RN이 더 좋다"

GitHub 별, 잡 공고 수만 보면 RN이 우세하다. 그러나 인기 ≠ 적합성.

- RN은 **이미 JS/React 인력이 많은 조직**에서 빠르게 채택되었다. 학습 비용이 낮다.
- Flutter는 **Dart라는 진입 장벽**이 있다. 그러나 한번 배운 팀의 만족도는 높다.
- 신규 프로젝트 시작 비율로 보면 Flutter가 빠르게 성장 중이다.

**"우리 팀에 어떤 인력이 있는가"가 종종 기술 선택보다 더 큰 변수**다.

### Before: "Flutter는 디자인 자유도가 높아 항상 더 예쁘다"

자유도 ≠ 예쁨. Flutter로 만든 앱이 못생긴 경우도 많다. 디자인 자유는 디자이너의 책임을 키울 뿐이다.

오히려 RN처럼 OS의 디자인 시스템을 강제로 받으면 **하한선**이 보장된다. 디자이너가 없는 팀에서는 OS의 룩앤필을 그대로 따르는 게 더 낫다.

---

## ✨ 올바른 이해

### After: "두 결정은 모든 하위 결정으로 일관되게 퍼진다"

RN과 Flutter의 결정은 한 곳에서 끝나지 않는다. **모든 하위 결정에 일관되게 퍼진다**.

**RN의 결정의 연쇄:**

1. 네이티브 위젯을 쓴다 →
2. JS는 명령만 내리는 역할 →
3. 두 세계 사이에 브리지(나중에 JSI)가 필요 →
4. JS와 네이티브가 다른 스레드 →
5. 비동기 통신 모델 →
6. 일부 인터랙션이 한 박자 늦을 수 있음 →
7. 신 아키텍처(Fabric)로 동기 통신 시도 →
8. 그래도 OS 위젯을 그대로 받는 정체성은 유지

**Flutter의 결정의 연쇄:**

1. 자체 렌더한다 →
2. 엔진이 필요 →
3. 엔진은 메인 스레드와 별개 (UI/Raster 스레드) →
4. Dart가 직접 엔진과 통신 (FFI) →
5. 위젯이 매우 가벼움 (값 타입) →
6. RenderObject 트리로 진짜 layout/paint →
7. 60fps을 엔진이 직접 통제 →
8. 단점: OS 통합이 plat ch 명시 통로로

각 결정이 다른 결정을 끌어들인다. 그래서 두 시스템은 **부분적으로 섞을 수 없다**. RN 안에 Flutter를 넣거나 Flutter 안에 RN을 넣을 수 없다.

### After: "두 시스템의 차이는 '신뢰의 위치'에 있다"

핵심을 한 줄로: **RN은 OS의 위젯을 신뢰하고, Flutter는 자기 엔진을 신뢰한다.**

- RN은 Apple과 Google이 다음 OS에서도 위젯을 잘 만들 거라고 믿는다.
- Flutter는 자기 엔진이 어느 OS의 위젯보다 더 일관되고 통제 가능하다고 믿는다.

이 신뢰의 위치가 모든 차이의 뿌리다.

---

## 🔬 내부 동작 원리

### 1. 위젯 트리의 종착지

```
React Native:
  JSX
    │
    ▼
  React Tree (JS)
    │
    ▼  (JSI / Fabric)
    ▼
  Shadow Tree (C++)
    │
    ▼
  Yoga 레이아웃
    │
    ▼
  네이티브 위젯 트리  ←━━━ 여기가 종착지
    │
    ▼
  iOS Core Animation 또는 Android HWUI
    │
    ▼
  GPU


Flutter:
  Dart 코드
    │
    ▼
  Widget Tree (Dart, 값)
    │
    ▼
  Element Tree (Dart, lifecycle)
    │
    ▼
  RenderObject Tree (Dart, layout/paint)
    │
    ▼
  Layer Tree (Skia 명령)  ←━━━ 여기가 종착지
    │
    ▼
  Skia/Impeller
    │
    ▼
  Metal / Vulkan / OpenGL
    │
    ▼
  GPU
```

차이가 명확하다. **RN은 위젯 트리가 OS 위젯에 도달**하고, **Flutter는 위젯 트리가 GPU 명령에 도달**한다. 두 경로의 종착지가 다르다.

### 2. 통신 모델

**RN의 통신 (신 아키텍처)**:

```
JS 스레드 (Hermes JS Engine)
   │
   │ JSI (직접 함수 호출, 동기 가능)
   │
Native 스레드 (UI 스레드)
   │
   │ Fabric Renderer (C++)
   │
Shadow Tree → Mount → UIView/View
```

신 아키텍처에서는 JS가 네이티브 함수를 직접 호출한다(JSI). 옛 브리지 모델에서는 모든 통신이 직렬화된 메시지 큐였다.

**Flutter의 통신**:

```
Dart 코드 (Dart VM)
   │
   │ FFI (직접 함수 호출, 항상 동기)
   │
Flutter Engine (C++)
   │
   │ Skia
   │
GPU
```

Flutter는 처음부터 Dart와 엔진이 같은 프로세스의 같은 메모리 공간을 공유했다. FFI는 함수 포인터를 직접 호출하므로 **항상 동기, 즉시**다.

OS 기능 통합은:

```
Dart 코드
   │
   │ MethodChannel (비동기)
   │
Platform Side (Swift/Kotlin)
   │
OS API
```

OS 통합은 **명시적인 채널**을 거친다. RN의 NativeModule과 비슷하지만, Flutter는 이 채널이 모든 OS 통합의 유일한 통로다.

### 3. 스레드 모델

```
RN:
  - JS Thread:        React 코드, 비즈니스 로직
  - UI Thread:        네이티브 위젯, layout, paint
  - Shadow Thread:    Yoga 레이아웃 계산
  - Background:       이미지, 네트워크

Flutter:
  - UI Thread:        Dart 코드, Widget/Element/RenderObject
  - Raster Thread:    Skia 명령 → GPU 발행
  - Platform Thread:  OS와의 통신
  - IO Thread:        이미지 디코딩, 파일
```

**비슷한 듯 다르다.**

RN은 "JS와 네이티브가 다른 스레드"가 본질적 분리다. Flutter는 "Dart와 raster가 다른 스레드"가 본질적 분리다.

차이의 효과: Flutter의 raster 스레드는 GPU 발행만 전담하므로 **vsync에 정확히 맞춰 프레임을 낼 수 있다**. RN은 네이티브 위젯의 layout이 UI 스레드에서 일어나는데 그 스레드가 JS 결과를 기다려야 할 때가 있어 jank의 원인이 된다(신 아키텍처가 줄였다).

### 4. 한 화면을 빌드하는 한 사이클

같은 일이 두 프레임워크에서 어떻게 일어나는지 평행하게 보자.

**RN — 카운터 +1을 누름**

```
1. 사용자 탭
2. iOS의 UIButton이 탭 감지 → RN 브리지 → JS
3. JS: setState 호출
4. React가 트리 재빌드
5. 변경된 부분만 Shadow Tree에 반영
6. Yoga가 레이아웃 계산
7. Mount Operation 생성
8. UI 스레드에서 UILabel.text 변경
9. iOS Core Animation이 다음 vsync에 그림
```

**Flutter — 카운터 +1을 누름**

```
1. 사용자 탭
2. iOS가 FlutterView에게 좌표만 전달
3. Flutter 엔진이 hit test → GestureDetector
4. Dart: setState 호출
5. Element 트리 마킹 (dirty)
6. 다음 frame에서 Widget 재빌드
7. 변경된 RenderObject만 paint
8. Layer Tree 갱신
9. Raster 스레드가 Skia 명령 → GPU
10. 다음 vsync에 화면 갱신
```

비슷한 단계지만 **누가 그리는가**가 다르다. RN은 iOS Core Animation이 그리고, Flutter는 자기 엔진이 GPU에 발행한다.

### 5. 시스템 위젯 통합의 차이

**RN — 지도 위젯**

```jsx
import MapView from 'react-native-maps';
<MapView region={...} />
```

내부적으로 iOS의 `MKMapView`가 진짜로 화면에 박힌다. 다른 RN 위젯과 자연스럽게 섞인다. Apple Maps의 모든 기능이 그대로 동작.

**Flutter — 지도 위젯**

```dart
GoogleMap(initialCameraPosition: ...)
```

내부적으로 `PlatformView` 메커니즘이 동작한다. iOS의 `MKMapView`(또는 Google Maps SDK View)를 **Flutter View 안에 끼워 넣어야 한다**. 이게 까다롭다.

방식 두 가지:

1. **Hybrid Composition**: 네이티브 View를 별도 surface에 그리고 Flutter가 합성. 비용 큼.
2. **Texture View**: 네이티브가 텍스처에 그리고 Flutter가 그 텍스처를 합성. 입력 처리가 복잡.

이게 자체 렌더의 본질적 약점이다. **"엔진 안의 세계"와 "OS 위젯의 세계"를 섞는 비용이 크다.**

RN에서는 무료인 것이 Flutter에서는 비싼 작업이 된다.

---

## 💻 실전 실험

### 실험 1 — 같은 앱을 두 프레임워크로

간단한 카운터 + 리스트 + 디테일 화면을 RN과 Flutter로 만들어 비교:

- 코드 라인 수
- 앱 크기
- Cold start
- 60fps 유지율
- 시각적 일치도 (iOS vs Android 픽셀 diff)

예상되는 결과:

| | RN | Flutter |
|---|---|---|
| 코드 줄 수 | 비슷 | 비슷 |
| 앱 크기 | 5~8MB | 15~20MB |
| Cold start | 빠름 | 약간 느림 |
| 60fps | 좋음 (신 아키텍처) | 매우 좋음 |
| iOS vs Android 픽셀 diff | 큼 (OS가 다르니) | 거의 없음 |

### 실험 2 — OS 깊이 통합 비교

같은 기능(예: 네이티브 지도 + 카메라 미리보기 + Apple Sign-In)을 두 프레임워크로:

- RN은 대부분 즉시 동작 (네이티브 위젯 그대로).
- Flutter는 PlatformView 또는 Channel을 손수 연결.

코드 작성과 디버깅 시간을 비교하면 RN이 명백히 빠르다. 단, 단순 UI 화면이면 Flutter가 더 빠를 수 있다(핫리로드가 더 강력).

### 실험 3 — OS 새 버전에서의 변화

iOS 시뮬레이터를 다음 베타로 올린다. 두 앱을 모두 실행:

- RN 앱: 자동으로 새 OS의 디자인 미세 변경을 받음 (UIButton 모서리 등).
- Flutter 앱: 변하지 않음.

상황에 따라 RN의 자동 추종이 장점일 수도, 단점일 수도 있다 (디자이너가 옛 디자인을 의도했다면 RN의 변화가 버그).

---

## 📊 측정

| 척도 | React Native | Flutter |
|---|---|---|
| 앱 크기 (Hello World) | 5~10MB | 15~20MB |
| Cold start (저사양) | 300~800ms | 600~1500ms |
| Steady state 메모리 | 80~120MB | 60~100MB |
| 60fps 유지율 (긴 리스트) | 90~95% (신 아키) | 95~99% |
| 이미지 디코딩 속도 | OS 자체 | 엔진 자체 |
| 네이티브 위젯 통합 비용 | 낮음 | 높음 |
| 핫리로드 속도 | 빠름 | 매우 빠름 |
| 시각적 OS 일치도 | 99%+ | 90~95% |
| 시각적 크로스 OS 일치도 | 60~80% | 99%+ |

---

## 🤔 트레이드오프

| 관점 | RN이 유리 | Flutter가 유리 |
|---|---|---|
| 디자인 정체성 | OS 룩앤필 | 강한 자체 브랜드 |
| 팀 인력 | JS/React 인력 보유 | Dart 학습 가능 |
| 출시 시간 | 기존 네이티브 코드와 섞기 | 백지부터 |
| 픽셀 일관성 | 덜 중요 | 매우 중요 |
| 네이티브 위젯 의존 | 지도, 카메라 등 | 자체 UI 중심 |
| 앱 크기 제약 | 엄격 | 여유 |
| 새 플랫폼 확장 | 모바일 중심 | 데스크톱/웹/임베디드 |
| 접근성 자동화 | 강함 | 수동 작업 필요 |
| OS 신 기능 채택 | 즉시 | Flutter 팀 대기 |
| 60fps 안정성 | 신 아키로 개선 | 엔진이 통제 — 안정적 |

---

## 📌 핵심 정리

- RN과 Flutter는 **같은 목표(크로스 플랫폼)**를 **정반대 철학**으로 푼다.
- RN = 플랫폼 합성: OS 위젯을 신뢰, JS는 명령만.
- Flutter = 자체 렌더: 엔진을 신뢰, 모든 픽셀을 자체 발행.
- 결정은 회사 배경과 연결되어 있다 — Facebook의 기존 앱, Google의 새 OS.
- 두 결정은 모든 하위 결정으로 일관되게 퍼진다 — 통신 모델, 스레드 모델, 위젯 통합 비용.
- 핵심 차이는 **"신뢰의 위치"** — OS 위젯인가, 자기 엔진인가.
- 어느 게 더 좋다가 아니라 **제품 가치와 팀 자산에 맞춰 선택**.
- 두 진영 모두 서로의 강점을 흡수하며 진화 중 — 좌표는 매년 움직인다.

> 더 깊은 내용 — RN의 JSI/Fabric/TurboModule, 신 아키텍처의 동작, Hermes JS 엔진 등은 [react-native-deep-dive](../../react-native-deep-dive/) 참조.

---

## 🤔 생각해볼 문제

**Q1.** RN의 신 아키텍처(Fabric, JSI)는 Flutter의 동기 호출 모델에 가까워지려는 시도다. 그렇다면 RN과 Flutter는 결국 비슷해지는가?

> **표면적으로는 가까워진다.** 통신 지연이 줄고, 동기 호출이 가능해지고, 60fps 안정성이 높아진다. 그러나 **그리는 주체**는 여전히 다르다. RN의 신 아키텍처에서도 UILabel을 그리는 건 iOS Core Animation이다. Flutter는 자기 엔진이 그린다. 즉 **메시지 전달 효율**의 격차는 줄지만, **픽셀의 출처**라는 본질적 정체성은 그대로다. 좌표 한 축(통신 모델)은 가까워지고, 다른 축(렌더 주체)은 그대로.

**Q2.** "Flutter는 같은 코드로 두 OS에서 똑같이 보인다"는 장점은 정말 항상 장점인가? 단점이 될 수 있는 시나리오는?

> **단점이 되는 시나리오들:** (a) **메모, 시계, 설정 같은 시스템 앱**처럼 사용자가 "OS의 일부"로 인지하는 카테고리. 양쪽 OS에서 똑같으면 오히려 어색하다. (b) **각 OS의 새 디자인 트렌드를 따라야 하는 앱**. iOS 17의 visionOS 영향이 이미 iOS 디자인에 들어왔는데 Flutter 앱은 옛날 디자인에 머문다. (c) **OS 위젯의 미묘한 동작**이 중요한 앱 — iOS의 ScrollView 물리, Android의 EdgeEffect 같은 것. Flutter는 흉내 내지만 100%는 아니다. (d) **접근성이 결정적**인 정부/금융 앱 — 합성파의 자동 접근성이 훨씬 안전. **즉 "OS와 분리된 정체성"이 약한 제품에서는 Flutter의 일관성이 오히려 손해**다.

**Q3.** 만약 우리가 새 회사를 차리고 모바일 앱을 만든다면, 무엇을 기준으로 RN과 Flutter 중 결정할까? 기술 외 요소를 포함해 답해보자.

> **답은 "기술이 아니라 자산과 미래"다.** 결정 순서: (1) **팀에 어떤 인력이 있나** — React/JS 인력이 많으면 RN, 그렇지 않으면 Flutter도 좋다. (2) **제품 정체성이 OS 일부인가 독립 브랜드인가** — 브랜드면 Flutter, OS 일부면 RN. (3) **기존 네이티브 앱이 있나** — 있고 점진적 도입이라면 RN(섞기 쉬움). (4) **앞으로 확장할 플랫폼** — 데스크톱/웹/임베디드까지면 Flutter, 모바일만이면 RN. (5) **접근성 요구 수준** — 엄격하면 RN. (6) **OS 신 기능을 빠르게 따라가야 하나** — 그렇다면 RN. 이 여섯을 보면 답이 나온다. **둘 다 충분히 좋은 도구**이고, 잘못된 선택보다 **결정 후 일관되게 진행**하는 게 더 중요하다.

---

<div align="center">

**[⬅️ 이전: 트레이드오프](./04-tradeoffs.md)** | **[다음 챕터: GPU 바닥 ➡️](../gpu-bottom/01-common-destination.md)**

</div>
