# 플랫폼별 jank 도구 — 같은 단계를 어떤 도구로 보는가

---

## 🎯 핵심 질문

> **"빌드·레이아웃·페인트·합성. 이 4단계를 Chrome DevTools, Android Layout Inspector + Macrobenchmark, Xcode Instruments, Flutter DevTools에서 각각 어디를 봐야 하는가? 같은 단계를 보는 같은 자리가 있는가?"**

도구는 다르지만 보는 것은 같다. 각 도구는 자기 이름을 붙여 같은 단계를 보여준다. 이 글은 **도구 → 단계** 매핑을 정리해, 어느 플랫폼에서 일하더라도 "지금 무슨 막대를 보고 있는가"를 5단계의 어휘로 환원할 수 있게 만든다.

---

## 🔍 왜 이게 존재하는가

성능 도구는 화면이 화려해서 처음 보면 무엇을 봐야 할지 모른다. Chrome DevTools Performance 패널은 색색의 막대 수백 개를 한꺼번에 보여준다. Xcode Instruments는 트랙 수십 개. Flutter DevTools는 두 개의 타임라인. 그런데 핵심은 모든 도구에 똑같이 존재한다.

- 각 도구마다 **"한 프레임이 어디서 시간을 썼는가"** 를 보여주는 단일 화면이 있다.
- 그 화면을 5단계로 환원할 수 있다.
- 환원만 되면 도구 간 이동이 쉽다.

이 글은 그 환원표를 만든다.

---

## 😱 흔한 오해

### Before: "Chrome DevTools를 잘 쓰면 다른 도구는 비슷하니까 금방 익힌다"

부분만 맞다. 메인 스레드 타임라인이라는 큰 그림은 비슷하지만, 각 플랫폼이 측정 단위로 삼는 개념이 다르다. Chrome은 "Task", Compose는 "Composition", SwiftUI는 "Transaction", Flutter는 "Frame"이 단위다. 단위가 다르면 검색해야 할 키워드도 다르다. 도구를 익히려면 그 도구가 어떤 추상을 단위로 쓰는지 먼저 알아야 한다.

### Before: "Layout Inspector는 layout만, Instruments는 GPU만 본다"

이름과 실제 기능이 다르다. Android Layout Inspector는 트리 검사 + 리컴포지션 카운트 + 리컴포지션 강조까지 한다 — 사실상 **빌드 단계 디버거**다. Instruments에는 SwiftUI 도구뿐 아니라 Core Animation, Hitches, Metal System Trace 등이 모두 있어서 5단계를 다 본다. 이름에 속지 말고 안에 무엇이 있는지 보라.

---

## ✨ 올바른 이해

### After: "도구를 단계로 환원하라"

각 도구를 다음 표로 환원하면 새 도구도 빠르게 익힌다.

```
       │ 빌드 │ 레이아웃 │ 페인트 │ 합성 │
───────┼──────┼──────────┼────────┼──────┤
어디서?│  ?   │    ?     │   ?    │  ?   │
무엇을?│  ?   │    ?     │   ?    │  ?   │
```

이 표만 채워두면 어떤 도구든 "지금 보고 있는 막대가 어느 단계인가"가 즉시 답이 나온다.

### After: "프로파일링은 항상 release/profile 빌드로"

debug 빌드는 모든 플랫폼에서 거짓말을 한다. Flutter의 debug 빌드는 인터프리터, SwiftUI debug는 Preview/HotReload 오버헤드, Compose debug는 디버거 hooks, React dev 빌드는 추가 검증. 반드시 release/profile에서 측정한다.

---

## 🔬 내부 동작 원리

### 1) Chrome DevTools Performance 패널 — 웹의 5단계 보기

Performance 패널을 켜고 녹화하면 다음 트랙이 보인다.

```
[Chrome DevTools Performance — 단계 매핑]
─────────────────────────────────────────────
Main 트랙
  ├─ Task (회색)         ← 메인 스레드 작업 묶음
  ├─ Scripting (노란색)  ← 빌드 (React render 등)
  ├─ Recalc Style        ← 빌드 끝/레이아웃 시작
  ├─ Layout (보라)       ← 레이아웃 단계
  ├─ Paint (초록)        ← 페인트 단계
  └─ Composite Layers    ← 합성 단계
GPU 트랙                 ← GPU 합성 시간
Frames 트랙              ← 실제 프레임 경계
```

- **어디를 봐야 하나**: 빨간 삼각형(긴 작업) → Frames 트랙의 빨간 프레임 → 해당 시간대 Main 트랙 확대.
- **핵심 기능**: "Bottom-Up" 탭으로 누적 시간 순 정렬, "Call Tree" 탭으로 호출 스택, Performance insights 패널의 LCP/INP 자동 진단.
- **함정**: "Layout"이라는 색깔 막대가 짧다고 레이아웃 문제 없는 게 아니다. forced sync layout은 노란 Scripting 안에 박혀 있다 — DevTools가 "Forced reflow" 경고를 띄워준다.

### 2) Android Layout Inspector + Macrobenchmark — Compose의 5단계 보기

Compose는 도구가 둘로 나뉜다.

```
[Compose 진단 도구]
─────────────────────────────────────────────
Layout Inspector (Android Studio)
  ├─ 컴포지션 트리           ← 빌드 단계 검사
  ├─ Recomposition count     ← 어느 컴포저블이 몇 번 재구성되었나
  ├─ Recomposition skipping  ← skip된 횟수
  └─ 파라미터 inspection

Macrobenchmark (gradle)
  ├─ FrameTimingMetric       ← 프레임당 시간 분해
  ├─ TraceSectionMetric      ← 사용자 정의 구간
  └─ Perfetto 트레이스       ← UI 스레드 + RenderThread 막대
```

- **빌드 단계 확인**: Layout Inspector의 컴포지션 트리 + recomposition count. 화면에 보이는 카운터가 빠르게 올라가는 컴포저블이 폭주의 진원지.
- **합성 단계 확인**: Macrobenchmark가 만든 Perfetto 트레이스를 열어 RenderThread 트랙을 본다. "DrawFrame" 막대가 길면 합성 비용 폭증.
- **함정**: Recomposition count는 debug 빌드 전용. Macrobenchmark는 release 빌드 전용. 둘은 서로 다른 빌드로 봐야 한다.

### 3) Xcode Instruments — SwiftUI의 5단계 보기

Instruments는 도구가 가장 많고, 그래서 처음에 가장 헷갈린다. SwiftUI용 핵심 도구는 세 개.

```
[Instruments — SwiftUI 5단계 매핑]
─────────────────────────────────────────────
SwiftUI 도구
  ├─ View Body             ← body 호출 시간 (빌드)
  ├─ View Properties       ← @State 등 변경 추적
  └─ Core Animation Commit ← 합성 커밋 시간

Animation Hitches 도구
  └─ Hitch Time Ratio      ← 놓친 프레임 통계

Time Profiler
  └─ 스택 샘플링           ← 모든 단계에서 CPU 시간
```

- **추천 시작점**: Animation Hitches로 어디서 끊겼는지 먼저 본 뒤, 같은 구간을 SwiftUI 도구로 확대.
- **빌드 단계**: "View Body" 트랙에서 호출 빈도가 비정상적으로 높은 뷰를 찾는다.
- **합성 단계**: "Core Animation Commit" 막대 길이. Commit 시간이 길면 `CALayer`가 너무 많거나, 셰도우/마스크가 너무 비싸다.
- **함정**: Instruments는 simulator가 아닌 **실제 디바이스**에서만 의미 있는 수치를 준다. 시뮬레이터는 Mac GPU를 쓰기 때문에 jank가 안 보일 수 있다.

### 4) Flutter DevTools — Flutter의 5단계 보기

Flutter DevTools의 Performance 탭은 가장 단순하다 — 두 개의 막대만 본다.

```
[Flutter DevTools Performance]
─────────────────────────────────────────────
Frames 차트
  ├─ UI 시간 (파란 막대)     ← 빌드 + 레이아웃 + 페인트(레코드)
  └─ Raster 시간 (분홍 막대) ← 페인트(실행) + 합성

Frame Analysis
  ├─ Build                  ← 위젯 빌드 시간
  ├─ Layout                 ← RenderObject layout
  ├─ Paint                  ← Canvas 명령 기록
  └─ Raster                 ← GPU 실제 그리기

Timeline (Perfetto)
  └─ 모든 isolate 트랙
```

- **빠른 진단**: Frames 차트에서 빨간 막대(>16.67ms) 클릭 → Frame Analysis가 어느 하위 단계가 길었는지 자동 분해.
- **UI 시간 길면**: 빌드/레이아웃/페인트 기록 단계. `build()`가 무거운지, `Intrinsic*` 위젯이 있는지 본다.
- **Raster 시간 길면**: GPU가 실제로 그리는 단계. `saveLayer`(`Opacity`/`BackdropFilter`)나 큰 텍스처 업로드 의심.
- **함정**: profile 빌드만 신뢰. debug에선 Flutter가 인터프리터로 도는 구간이 있어 UI 시간이 부풀려진다.

### 5) 4도구 공통 워크플로우

도구는 달라도 jank 추적 순서는 같다.

```
1) 끊긴 프레임을 발견                  (Frames 차트 / Hitches / 빨간 프레임)
        │
        ▼
2) 그 프레임의 단계별 시간 분해        (UI/Raster / Body+Commit / Scripting+Layout+Paint)
        │
        ▼
3) 가장 긴 단계의 원인 좁히기         (recomposition / saveLayer / forced reflow)
        │
        ▼
4) 수정 후 같은 시나리오 재측정       (반드시 동일 빌드 모드, 동일 디바이스)
```

---

## 💻 실전 실험

### 실험 1 — 4도구 환원표 만들기

같은 시나리오(예: 100개 카드 리스트 스크롤)를 4플랫폼에서 측정하고 다음 표를 채운다.

```
시나리오: 카드 100개 스크롤 3초
────────────────────────────────────────────
플랫폼   │ 끊긴 프레임 │ 가장 긴 단계 │ 도구의 어디서 봤나
─────────┼─────────────┼─────────────┼──────────────────
Browser  │     ?       │      ?      │  Performance 패널 ?
Compose  │     ?       │      ?      │  Macrobench / ?
SwiftUI  │     ?       │      ?      │  Hitches / ?
Flutter  │     ?       │      ?      │  Frame Analysis ?
```

표를 채우는 행위 자체가 도구 학습이 된다.

### 실험 2 — "거짓 jank" 만들어 도구가 잡는지 확인

각 플랫폼에서 일부러 200ms `Thread.sleep` 또는 `await Future.delayed`를 메인 스레드에 끼워 넣어본다. 모든 도구가 다음과 같이 잡아야 한다.

- Chrome: 빨간 삼각형 + Long Task 경고
- Android Studio: Macrobenchmark의 frameDurationMs 200+
- Instruments: Hitches에 200ms 이벤트
- Flutter DevTools: Frames 차트 빨간 막대 200ms

도구가 이걸 못 잡으면 측정 설정이 잘못된 것이다(예: 잘못된 빌드 모드, 잘못된 디바이스).

---

## 📊 측정

| 도구 | 단위 | 빌드 단계 트랙 | 합성 단계 트랙 |
|------|------|---------------|---------------|
| Chrome DevTools | Task/Frame | Scripting (노랑) | GPU + Composite Layers |
| Android Layout Inspector + Macrobench | Composition/Frame | Recomposition count | RenderThread DrawFrame |
| Xcode Instruments | Body 호출/Frame | SwiftUI View Body | Core Animation Commit |
| Flutter DevTools | Frame | Build (UI 시간 내) | Raster 시간 |

**공통 KPI**: 프레임 시간 분포 (p50/p95/p99), 놓친 프레임 비율, 가장 긴 단계.

---

## 🤔 트레이드오프

- **녹화는 오버헤드를 만든다.** Performance 녹화 중에는 실제보다 5~20% 느려진다. 절대 수치가 아닌 **상대 비교**로 본다.
- **debug vs release 차이가 크다.** 측정은 release/profile에서만. 단, recomposition count 같은 일부 진단은 debug 전용.
- **시뮬레이터 vs 실 디바이스.** Instruments는 실 디바이스 필수. Chrome은 데스크톱 vs 모바일 throttling이 필요.
- **도구가 많아질수록 학습 비용 증가.** 4도구 모두를 깊게 익힐 필요는 없다 — 5단계 환원표만 정확하면 필요할 때 그 도구만 다시 본다.

---

## 📌 핵심 정리

- 도구는 다르지만 보는 단계는 같다 — 빌드/레이아웃/페인트/합성.
- Chrome DevTools = Scripting + Layout + Paint + Composite.
- Layout Inspector + Macrobenchmark = 빌드(컴포지션) + 합성(Perfetto).
- Instruments = SwiftUI(빌드) + Hitches(전체) + Time Profiler(CPU).
- Flutter DevTools = UI 시간(빌드/레이아웃/페인트 기록) + Raster 시간(합성).
- 워크플로우는 4도구 모두 동일: 끊긴 프레임 찾기 → 단계 분해 → 원인 좁히기 → 재측정.

---

## 🤔 생각해볼 문제

**Q1.** Chrome DevTools에서 노란 Scripting이 길고, 그 안에 보라 "Layout"이 박혀 있다. 무슨 일인가?
> 강제 동기 레이아웃(forced sync layout). 스크립트가 DOM에 쓰고 → 바로 `offsetWidth` 같은 측정값을 읽어 브라우저가 reflow를 강제로 실행하게 했다. 읽기와 쓰기를 분리하거나 `requestAnimationFrame`으로 미룬다.

**Q2.** Flutter에서 UI 시간 8ms, Raster 시간 18ms. 어디를 손봐야 하나?
> Raster. GPU가 그리는 시간이 길다. `BackdropFilter`, `Opacity`, `ShaderMask` 같은 `saveLayer` 트리거가 화면에 보이는지 본다. 큰 이미지가 압축 해제 중일 수도 있다(`precacheImage`로 미리 로드).

**Q3.** Compose 앱에서 Layout Inspector의 recomposition count가 빠르게 올라가는 컴포저블을 찾았다. 다음 단계는?
> 해당 컴포저블이 읽는 상태를 좁혀야 한다. `derivedStateOf`로 파생 상태를 잘게 쪼개거나, 큰 객체 전체 대신 필요한 필드만 받는 컴포저블로 분리한다. `@Stable` 어노테이션으로 컴파일러에게 안정성 힌트를 줄 수도 있다.

---

<div align="center">

**[⬅️ 이전: jank의 공통 원인](./01-jank-common-causes.md)** | **[다음: 같은 화면 비교 ➡️](./03-same-screen-comparison.md)**

</div>
