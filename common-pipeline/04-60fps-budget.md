# 60fps 예산 — 16.6ms를 4 플랫폼이 공유하는 공통 통화

---

## 🎯 핵심 질문

- 왜 60fps(16.6ms)가 *플랫폼 독립적인 공통 통화*가 되는가?
- jank의 정의는 모든 플랫폼에서 같은가? 어떻게 측정되는가?
- 4 플랫폼은 같은 16.6ms 예산을 *어떻게 다른 방식*으로 배분하는가?
- 120Hz 디스플레이 시대에 이 예산은 어떻게 변하는가?
- 한 플랫폼에서 익힌 "프레임 예산 사고법"이 다른 플랫폼으로 그대로 전이되는 이유는?

---

## 🔍 왜 이게 존재하는가

화면이 60Hz로 새로고침된다는 것은 디스플레이가 *물리적으로* 1/60초마다 새 픽셀을 요구한다는 뜻이다. 이는 OS, 프레임워크, 언어와 무관한 *하드웨어 제약*이다.

```
1초 / 60 frames ≈ 16.6 ms / frame
```

이 16.6ms 안에 5단계 파이프라인이 모두 끝나야 한다. *못 끝내면 화면이 같은 픽셀을 한 번 더 보여준다* — 이게 jank.

```
정상:    [Frame 0][Frame 1][Frame 2][Frame 3][Frame 4]  (각 16.6ms)
                    ↑        ↑        ↑        ↑
                  vsync    vsync   vsync     vsync

Jank:    [Frame 0][Frame 1................][Frame 2]
                    ↑        ↑        ↑        ↑
                  vsync   *MISS*   vsync     vsync   ← 한 프레임 빠짐
```

비교 — 같은 jank가 4 플랫폼에서 어떻게 *같은 정의*로 나타나는가:

```
Browser:  Performance.now() vsync → 16.6ms 초과 = "long frame"
Compose:  Choreographer doFrame 콜백 → 데드라인 미스 = "jank"
SwiftUI:  CADisplayLink 콜백 → frame drop
Flutter:  vsync 콜백 → "frame skipped" (DevTools에서 빨간 막대)
```

같은 16.6ms, 같은 jank, 다른 이름.

---

## 😱 흔한 오해

### Before: 오해 1 — "각 플랫폼마다 jank의 정의가 다르다"

```kotlin
// "Compose는 데드라인이 다를 거야"
@Composable fun Heavy() { Thread.sleep(20) }  // ← Compose에서는 괜찮을지도?
```

아니다. 모든 플랫폼이 *물리적 vsync*에 묶여 있다. iOS Pro 디스플레이는 120Hz, 일반은 60Hz. 안드로이드는 60/90/120Hz 혼재. *플랫폼이 정한 게 아니라 디스플레이가 정한다*. 16.6ms를 초과하면 어느 플랫폼이든 같은 결과 — 픽셀이 정시에 도착하지 않는다.

### Before: 오해 2 — "GPU가 빠르니까 60fps는 거의 공짜"

```dart
// "Flutter는 Skia/Impeller 쓰니까 안 느려"
ListView(children: List.generate(10000, (i) => HeavyWidget(i)))
```

GPU는 빠르지만 *GPU에 도착하기까지의 단계*가 16.6ms를 다 잡아먹을 수 있다. 4 플랫폼 모두 빌드/레이아웃/페인트가 메인 스레드를 잡고, 합성/래스터만 별도 스레드다. *메인 스레드 한 줄*이 jank의 가장 흔한 원인 — 어느 플랫폼이든.

---

## ✨ 올바른 이해

### After: 올바른 관점 1 — 16.6ms는 *공통 통화*이고, 단계별 예산은 *플랫폼별 환율*이다

```
공통 통화: 16.6 ms / frame

각 플랫폼의 환산 (대략적 권장):
┌──────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│          │ Build   │ Layout  │ Paint   │ Composite│ GPU    │
├──────────┼─────────┼─────────┼─────────┼─────────┼─────────┤
│ Browser  │ ≤3 ms   │ ≤4 ms   │ ≤4 ms   │ 1~2 ms  │ ≤3 ms   │
│ Compose  │ ≤2 ms   │ ≤2 ms   │ ≤2 ms   │ 1~2 ms  │ ≤3 ms   │
│ SwiftUI  │ ≤2 ms   │ ≤2 ms   │ ≤2 ms   │ 1~2 ms  │ ≤3 ms   │
│ Flutter  │ ≤3 ms   │ ≤3 ms   │ ≤3 ms   │ 2~4 ms  │ ≤3 ms   │
└──────────┴─────────┴─────────┴─────────┴─────────┴─────────┘
                                       │
                                       └→ 총합 ≤ 16.6 ms
```

예산 비율은 다르지만 *총합은 동일*. 이게 통화 비유의 핵심.

### After: 올바른 관점 2 — 각 플랫폼의 *예산 보호 메커니즘*은 같은 구조

```
┌────────────────────────────────────────────────┐
│ Vsync ─→ 메인 스레드 작업 ─→ 합성 스레드 ─→ 픽셀│
│                ↑                ↑                │
│            데드라인          데드라인              │
└────────────────────────────────────────────────┘

Browser:  RequestAnimationFrame → Compositor Commit Deadline
Compose:  Choreographer → RenderThread Sync
SwiftUI:  CADisplayLink → CATransaction Commit
Flutter:  vsync → Raster Thread Sync
```

모두 *vsync 신호를 받아 메인 스레드 작업을 시작하고, 데드라인 전에 합성 스레드로 결과를 넘긴다*. 이 구조는 4 플랫폼이 사실상 동일하다. 자세한 vsync 처리는 각 deep dive 레포의 "Scheduler" 챕터 참조.

---

## 🔬 내부 동작 원리

### 1. Vsync 수신 — 모두 같은 신호로 깨어난다

```
디스플레이 → SurfaceFlinger/Core Animation/DWM
            ↓ vsync 신호 (60/120Hz)
   ┌────────┼────────┬────────┐
Browser  Compose  SwiftUI  Flutter
   ↓        ↓        ↓        ↓
rAF()  Choreographer CADisplayLink scheduleFrame
```

vsync는 *OS가 디스플레이에서 받아 프레임워크에 전달*하는 신호다. 모든 플랫폼이 같은 신호를 듣는다.

### 2. 메인 스레드 단계 — jank의 90%가 여기

```
SwiftUI 16.6ms 분해 (이상적):
┌──────────────────────────────────────────────────────┐
│ body 평가  │ ViewGraph diff │ Layout │ DisplayList   │
│  0.5~1ms   │   0.5~1ms      │ 1~2ms  │  0.5~1ms     │
└──────────────────────────────────────────────────────┘
            여기서 모든 게 끝나야 함 (≈4~5ms)
            ↓
      Render Server에 commit
```

```
Compose 16.6ms 분해 (이상적):
┌──────────────────────────────────────────────────────┐
│ Composition │ Measure │ Layout │ Draw (RenderNode)   │
│   1~2ms     │ 0.5~1ms │ 0.5~1ms│  1~2ms              │
└──────────────────────────────────────────────────────┘
            ≈4~5ms
            ↓
      RenderThread sync
```

```
Flutter 16.6ms 분해 (이상적):
┌──────────────────────────────────────────────────────┐
│  build()    │ Layout │ Paint │ Compositing (UI thr)  │
│   1~3ms     │ 1~3ms  │ 1~3ms │     0.5~1ms           │
└──────────────────────────────────────────────────────┘
            ≈5~10ms  ← 메인 스레드 (UI Thread)
            ↓
      Raster Thread (Impeller)
```

Flutter는 *UI Thread와 Raster Thread*라는 명시적 두 스레드 모델을 가진다. UI Thread는 빌드~페인트, Raster Thread는 GPU 명령 변환과 제출.

### 3. 합성 스레드 단계 — 데드라인 두 번째

```
   메인 스레드: build/layout/paint → commit
                                       ↓
   합성 스레드: rasterize → submit → GPU
                                       ↓
                                  display
```

합성 스레드도 다음 vsync 전에 끝나야 한다. *메인이 빨라도 합성이 느리면 여전히 jank*. Flutter에서 가장 흔히 보이는 jank가 이 패턴 — "Raster" 막대가 빨갛게 보임.

### 4. 120Hz의 새 통화 — 8.3ms

```
60Hz: 16.6 ms/frame  ←  지금까지의 통화
120Hz: 8.3 ms/frame  ←  ProMotion, Pixel 6 Pro 이후
```

같은 작업을 *절반 시간 안에* 해야 한다. 4 플랫폼 모두 *동적 리프레시 레이트*를 도입했다:

```
Browser:  CSS @media (refresh-rate)
Compose:  android:preferredDisplayModeId / setFrameRate()
SwiftUI:  CADisplayLink.preferredFrameRateRange
Flutter:  flutter_displaymode 패키지 (현재 자동)
```

흥미롭게도 *애니메이션 없는 정적 화면*은 1Hz까지 떨어뜨려 배터리를 아낀다. 예산은 *상황별 가변 통화*가 되었다.

### 5. *Frame Pacing* — 일정한 속도가 빠른 속도보다 중요

평균 12ms로 그리지만 *가끔 25ms*가 나오는 앱은, 일정하게 14ms로 그리는 앱보다 *더 끊겨 보인다*. 인간 시각이 *변동성에 더 민감*하기 때문.

```
A: 12, 12, 25, 12, 12 ms  → jank로 인식 ❌
B: 14, 14, 14, 14, 14 ms  → 부드럽게 인식 ✅
```

4 플랫폼 모두 *Frame Pacing 라이브러리*를 가진다 (Android Game SDK, CADisplayLink, Flutter Frame Pacing). 자세한 내용은 `gpu-graphics-deep-dive` "Vsync와 Frame Pacing" 참조.

---

## 💻 실전 실험

### 실험 1: 메인 스레드를 10ms 막아 jank 만들기

```kotlin
// Compose
@Composable fun Janky() {
    Thread.sleep(20)
    Text("hello")
}
```

```swift
// SwiftUI
var body: some View {
    let _ = Thread.sleep(forTimeInterval: 0.02)
    Text("hello")
}
```

```dart
// Flutter
Widget build(BuildContext c) {
    sleep(Duration(milliseconds: 20));
    return Text("hello");
}
```

```javascript
// Browser
function Component() {
    const start = performance.now();
    while (performance.now() - start < 20) {}
    return <div>hello</div>;
}
```

각 플랫폼의 *프로파일러가 어떻게 jank를 시각화*하는지 비교. 모두 "빨간 막대" 형태로 비슷하게 보임.

### 실험 2: 같은 리스트의 스크롤 fps 측정

300개 카드를 60fps 디스플레이에서 빠르게 스크롤하며:

- Browser: Chrome `chrome://tracing` 또는 DevTools Performance
- Compose: Android Studio "Frame timeline" + `dumpsys gfxinfo`
- SwiftUI: Instruments "Animation Hitches"
- Flutter: DevTools "Frame analysis"

*어느 단계가 16.6ms를 초과*하는지 비교.

### 실험 3: 120Hz 디스플레이에서 8.3ms 도전

같은 화면을 ProMotion iPhone, 120Hz Pixel에서 측정. *동일 코드가 60Hz 디스플레이에서는 부드럽지만 120Hz에서는 jank*인 경우를 찾아본다.

---

## 📊 측정

| 항목 | Browser | Compose | SwiftUI | Flutter |
|---|---|---|---|---|
| 프레임 예산 (60Hz) | 16.6ms | 16.6ms | 16.6ms | 16.6ms |
| 프레임 예산 (120Hz) | 8.3ms | 8.3ms | 8.3ms | 8.3ms |
| Vsync 신호원 | 브라우저 컴포지터 | Choreographer | CADisplayLink | Embedder |
| 메인 스레드 작업 | JS+Style+Layout+Paint | Composition+Layout+Draw | body+Layout+DisplayList | build+Layout+Paint |
| Frame Pacing API | requestAnimationFrame | Choreographer | CADisplayLink | SchedulerBinding |
| Jank 보고 도구 | DevTools | Profiler/Perfetto | Instruments | DevTools |
| 자동 가변 리프레시 | 부분 | ✅ | ✅ (ProMotion) | ✅ |

---

## 🤔 트레이드오프

✅ **공통 16.6ms 사고법의 장점**
- 한 플랫폼에서 익힌 "단계별 예산" 직관이 전이
- 디버깅 시 "어느 단계가 예산 초과인가" 질문이 보편적
- 성능 목표를 *플랫폼 독립적*으로 설정 가능

❌ **공통 통화의 한계**
- 같은 16.6ms라도 *어디서 쓰느냐*는 플랫폼별 강점이 다름 (Compose는 빌드에서 절약, Flutter는 페인트에서 절약)
- 메인 스레드 모델이 다르면 단순 합이 안 맞을 수 있음
- 가변 리프레시 시대에는 "60fps만 지키면 끝"이 더 이상 충분치 않음

언제 16.6ms 예산이 *충분치 않은가*:
- 120Hz 게이밍 앱: 8.3ms
- VR/AR: 11.1ms (90Hz) 또는 5.5ms (180Hz)
- 입력 응답성: 100ms 이내 (별도 예산)

언제 16.6ms 예산을 *덜 신경 써도 되는가*:
- 정적 폼 화면 (애니메이션 없음 → 가변 리프레시가 알아서 절약)
- 백그라운드 작업 (vsync와 무관)

---

## 📌 핵심 정리

1. **16.6ms는 디스플레이가 정한 *하드웨어 통화*** — OS/프레임워크와 무관.
2. **Jank의 정의는 4 플랫폼에서 동일** — "데드라인 안에 픽셀 못 만듦".
3. **메인 스레드 + 합성 스레드 두 데드라인** 구조는 4 플랫폼 공통.
4. **단계별 예산 비율은 다르고 총합은 같다** — 각 플랫폼의 강점이 다르게 분포.
5. **120Hz는 새 통화(8.3ms)** — 가변 리프레시로 일부 완화.
6. **Frame Pacing이 평균 속도보다 중요** — 변동성이 jank의 핵심 인지 신호.
7. **이 통화 덕분에 *비교가 의미 있다*** — 같은 자원 제약 아래 다른 전략을 비교하는 셈.

---

## 🤔 생각해볼 문제

**Q1.** Flutter는 UI Thread와 Raster Thread 두 데드라인을 가진다. SwiftUI/Compose의 모델과 *어떻게 다르고 같은가*? 두 모델에서 jank의 *원인 분석*은 어떻게 달라지는가?

**Q2.** Browser의 `requestAnimationFrame`은 *vsync에 직접 묶이지 않는다* — 브라우저가 합성기 스케줄에 맞춰 호출한다. 이게 60fps 보장에 어떤 차이를 만드는가?

**Q3.** 같은 화면을 만들 때 Compose는 메인 스레드 시간이 적고 Flutter는 더 많다 — 그런데 두 앱 모두 60fps를 달성한다. 이게 모순이 아닌 이유는?

> 💡 **해설**
>
> **Q1.** SwiftUI/Compose도 사실 두 스레드를 쓴다 (메인 + Render Server / RenderThread). 차이는 *책임 분담*이다. Flutter Raster Thread는 페인트 결과를 GPU 명령으로 변환 + 제출까지 한다. SwiftUI Render Server는 *별도 프로세스*에 있고 합성/제출을 한다. 결과 jank 분석: Flutter는 DevTools에서 UI/Raster 막대가 *분리되어* 표시되어 원인 파악이 직관적. SwiftUI는 Instruments의 "Animation Hitches"가 *통합 뷰*를 보여줘 원인이 합성/페인트 중 어디인지 추가 분석이 필요.
>
> **Q2.** rAF는 *브라우저가 합성 가능할 때* 호출되는 약속이다 — vsync와 동기화되지만 정확히 vsync에 묶이진 않는다. 이점: 합성기가 *바쁘면 rAF를 미뤄* 메인 스레드가 헛수고하지 않게 한다. 단점: *정확한 프레임 타이밍 제어*가 어렵다. 게임/애니메이션 라이브러리는 이걸 보정하려고 `performance.now()` 기반 자체 보간을 한다. 네이티브 플랫폼은 vsync에 더 *직접적*으로 묶여 있어 타이밍 제어가 정밀하지만 그 대신 스케줄 유연성이 낮다.
>
> **Q3.** 16.6ms는 *총합* 예산이고, Flutter는 *합성 스레드도 자기가 GPU에 제출*하므로 메인 시간 + 합성 시간이 *분리되어 병렬화* 된다. Compose는 메인이 짧지만 SurfaceFlinger 합성도 *비동기*로 일어난다. 즉, 두 앱 모두 *각 스레드 데드라인을 분리해* 16.6ms 안에 들어가면 된다. 메인 절대시간만 봐선 모순처럼 보이지만, *파이프라인 병렬화*를 고려하면 자연스럽다. 자세한 파이프라인 도식은 다음 챕터 `build-and-reconciliation`에서.

---

<div align="center">

**[⬅️ 이전: 두 갈래](./03-two-branches.md)** | **[다음: 비교 프레임 ➡️](./05-comparison-frame.md)**

</div>
