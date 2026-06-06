# 렌더 엔진 — Skia, Core Animation, 그리고 그 사이

---

## 🎯 핵심 질문

> Browser와 Flutter는 같은 Skia를 쓰지만 완전히 다른 제품이다. SwiftUI는 Core Animation을 쓰고, Compose는 Skia/HWUI를 쓴다. **렌더 엔진 한 층 아래로 내려가면** 네 플랫폼은 무엇이 같고 무엇이 다른가?

---

## 🔍 왜 이게 존재하는가

지금까지 우리는 UI 트리 → GPU 명령의 변환을 추적해왔다. 그 사이에 **"렌더 엔진"**이라는 한 층이 있다.

- 위층: UI 프레임워크 (DOM, View, Composable, Widget)
- **중간층: 렌더 엔진 (Skia, Core Animation, HWUI, Impeller)**
- 아래층: GPU API (OpenGL ES, Metal, Vulkan)

이 중간층의 정체와 책임을 명확히 하지 않으면, 같은 "drawRect"가 왜 플랫폼마다 다른 성능 특성을 갖는지 설명되지 않는다.

---

## 😱 흔한 오해

### Before: "렌더 엔진은 그저 GPU API의 얇은 래퍼다"

```
[잘못된 모델]
UI → 렌더 엔진 (얇은 변환 층) → GPU API
```

전혀 그렇지 않다. **Skia 코드베이스는 100만 줄을 넘는다.** Core Animation도 마찬가지. 이들은 단순 래퍼가 아니라 **명령 기록, 배치, 셰이더 합성, 캐싱, 텍스처 관리, 폰트 처리**를 모두 책임지는 거대한 시스템이다.

### Before: "Chrome과 Flutter는 같은 Skia니까 출력 픽셀도 같다"

같은 함수를 같은 입력으로 부르면 결과가 같다 — 맞다. 그러나 두 프레임워크는 **같은 텍스트라도 다른 입력으로 Skia를 부른다**: 폰트 폴백 순서, hinting 옵션, 서브픽셀 anti-aliasing 설정, 색공간 변환. 결과 픽셀이 미묘하게 다르다.

---

## ✨ 올바른 이해

### After: "렌더 엔진은 GPU와 UI 사이의 '의도→명령' 컴파일러다"

```
[올바른 모델]
UI 트리
   │ "이걸 그려줘"
   ▼
[ 렌더 엔진 ]
   - Display List 기록
   - 명령 최적화 (배치, 데드 코드 제거, 클립 합성)
   - 셰이더 선택/생성
   - 텍스처 할당/캐시
   - GPU API로 변환
   │ "이런 vertex/texture/shader/draw call들로"
   ▼
GPU API (OpenGL/Metal/Vulkan)
```

렌더 엔진은 **컴파일러**다. 고수준 명령(drawRect, drawText, clip)을 받아 GPU가 좋아하는 형태(배치된 vertex buffer, 캐시된 셰이더, 묶인 draw call)로 변환한다.

### After: "엔진 비교는 '책임의 경계가 어디에 있는가'의 비교다"

```
┌──────────────────────────────────────────────────┐
│           UI 프레임워크 (Compose, ...)           │
├──────────────────────────────────────────────────┤
│ HWUI    │  Skia   │  Core    │  Impeller        │
│ (Java)  │  (C++)  │  Animation │ (Flutter 신엔진) │
│         │         │  + Render  │                  │
│         │         │  Server    │                  │
├──────────────────────────────────────────────────┤
│   OpenGL ES  │  Metal  │  Vulkan  │  Dawn(WebGPU)│
└──────────────────────────────────────────────────┘
```

같은 추상 수준에서 비교해야 한다.

---

## 🔬 내부 동작 원리

### 1. Skia — Browser와 Flutter의 공통 엔진

```
SkCanvas (API 표면)
    ↓
SkDevice (백엔드 선택)
    ↓
GrContext / GrDirectContext (GPU 컨텍스트)
    ↓
GrRecordingContext (DisplayList/DrawOp 기록)
    ↓
GrOpsTask (op 그래프 + 최적화)
    ↓
배치된 정점/인덱스 버퍼 + 셰이더 + uniform 묶음
    ↓
백엔드별 명령 발행:
    - Ganesh: OpenGL/Vulkan/Metal/D3D
    - Graphite (신규): Vulkan/Metal/Dawn 우선
```

**핵심 능력:**
- **op 배치(coalescing)** — 같은 파이프라인 상태를 쓰는 op들을 한 draw call로 합침.
- **셰이더 즉석 생성** — Paint의 효과 조합에 맞춰 GLSL/MSL을 런타임 생성, 캐시.
- **글리프 아틀라스 관리** — 04번 글에서 깊게.
- **클립 스택 합성** — 중첩된 clipRect/clipPath를 stencil 혹은 mask texture로.

Chrome과 Flutter는 이 엔진의 **같은 함수를 호출한다.** 차이는 호출자.

### 2. Core Animation — SwiftUI의 위임 엔진

```
SwiftUI View
    ↓
UIView / NSView (UIKit/AppKit으로 변환)
    ↓
CALayer 트리 (각 레이어는 합성 단위)
    ↓
[ 앱 프로세스 경계 ]
    ↓
Render Server (backboardd, WindowServer)
    ↓
Core Animation Render Pipeline
    ↓
Metal Command Buffer
    ↓
MTLCommandQueue → GPU
```

**핵심 차이 (Skia 대비):**
- **프로세스 경계를 건넌다.** 앱은 CALayer 트리를 기술하고, 별도 프로세스(render server)가 합성한다.
- **레이어 단위 합성.** Skia는 명령 단위로 배치하지만, Core Animation은 **레이어 텍스처를 합성**한다.
- **시스템 효과를 OS가 제공.** UIBlurEffect, 시스템 그림자 등은 render server가 처리.
- **앱이 매 프레임 새 명령을 보낼 필요가 없다.** 레이어가 그대로면 합성기가 캐시된 텍스처를 재사용.

이 모델 덕분에 SwiftUI는 **트리가 그대로일 때 0 draw call**이 가능하다 (앱 측에서). render server가 이전 합성 결과를 그냥 재사용.

### 3. Compose — HWUI에서 Skia로 (그리고 RenderEffect)

```
Composable
    ↓
LayoutNode (Compose UI 계층)
    ↓
RecordingCanvas (Android Canvas API 호환)
    ↓
RenderNode (DisplayList 컨테이너)
    ↓
[ RenderThread ]
    ↓
HWUI(Android의 전통 렌더러) 혹은 Skia 백엔드
    ↓
OpenGL ES / Vulkan
```

**최근 변화:** Android는 HWUI에서 점진적으로 Skia 백엔드로 이동. Android 9 이후 `renderengine`이 Skia 기반이고, Compose는 `Modifier.graphicsLayer`와 `RenderEffect`를 통해 Skia/AGSL 셰이더를 노출한다.

Compose의 특이점:
- **Composable이 매 프레임 다시 도는 게 아니다.** 변한 노드만 RenderNode 갱신.
- **RenderNode = 하드웨어 캐시된 DisplayList.** 변하지 않은 노드는 GPU에 이미 있는 명령을 재사용.

### 4. Impeller — Flutter의 새 엔진

```
Flutter Engine (Dart Layer Tree)
    ↓
Impeller (C++)
    ↓ 명령 인코더 — 직접 작성
    ↓ 셰이더 사전 컴파일 (런타임 생성 없음)
Metal (iOS) / Vulkan (Android, Linux) / OpenGL (호환 모드)
```

**Skia와의 차이:**
- **셰이더를 런타임에 만들지 않음.** 빌드 시점에 미리 컴파일 — 첫 프레임 jank 제거.
- **명령 인코더가 Metal/Vulkan에 더 직접적.** 추상화 층이 얇음.
- **테셀레이션이 다름.** 곡선/path를 Skia는 GPU 분할로 처리하기도 하지만 Impeller는 CPU 테셀레이션 위주.

### 5. 나란히 비교 — 같은 화면, 다른 경로

`drawRect(red) + drawText("Hi")`라는 단순 화면.

| 단계 | Skia (Chrome) | Skia (Flutter) | Core Animation (SwiftUI) | HWUI/Skia (Compose) |
|---|---|---|---|---|
| 기록 | SkPicture | SkPicture | CALayer 트리 | RenderNode |
| 최적화 | DrawOp 배치 | DrawOp 배치 | 레이어 캐시 | DisplayList 재사용 |
| 셰이더 | 런타임 생성+캐시 | 런타임 생성+캐시 | 미리 컴파일된 셰이더 풀 | 런타임 생성+캐시 |
| 텍스처 | Skia 아틀라스 | Skia 아틀라스 | CALayer 텍스처 + 시스템 아틀라스 | Skia/HWUI 아틀라스 |
| GPU API | GL/Metal/Vulkan/Dawn | GL/Metal/Vulkan | Metal | GL/Vulkan |
| 발행 단위 | 프로세스 내 | 프로세스 내 | **별도 프로세스 (render server)** | 프로세스 내 (RenderThread) |

가장 큰 구조적 차이는 **누가 GPU에 명령을 보내느냐**.
- 셋(Chrome/Flutter/Compose)은 앱(또는 GPU 프로세스)이 직접 보낸다.
- SwiftUI는 render server에 위임한다.

> **🔗 깊이 위임:** Skia의 op 그래프 최적화 알고리즘, GrOpsTask의 의존성 분석, 셰이더 생성 코드(`SkSLCompiler`) — `gpu-graphics-deep-dive`의 "렌더 엔진 내부" 챕터에서.

---

## 💻 실전 실험

### Skia 디버그 GUI (Chrome / Flutter)

Skia에는 `Viewer`라는 디버그 앱이 있다. Skia 빌드 후:
```bash
out/Debug/viewer --slide GM_drawrect
```
DrawOp들이 어떻게 배치되는지 단계별로 본다.

Flutter:
```bash
flutter run --start-paused --trace-skia-allowlist=draw_picture
```

### Quartz Debug (SwiftUI) — Core Animation 시각화

System Preferences → Quartz Debug → "Show Beam Sync"·"Flash Screen Updates" 켜기.
어떤 CALayer가 다시 합성되었는지 화면 위에 색으로 표시된다.

### Compose Layout Inspector + GPU Renderer Profile

Android Studio:
```
View → Tool Windows → Layout Inspector
```
RenderNode 트리를 본다. 어떤 노드가 캐시 hit인지 표시됨.

Developer Options → "Profile GPU rendering" → 막대 그래프로 단계별 시간.

### Xcode Metal System Trace

Instruments → Metal System Trace → SwiftUI 앱 캡처. 어떤 명령이 render server에서 왔는지, 어떤 게 앱 프로세스에서 왔는지 구분됨.

---

## 📊 측정

같은 "리스트 + 이미지 + 텍스트" 화면, 60fps 기준 1프레임:

| 엔진 | 평균 draw call | 셰이더 캐시 hit | 첫 프레임 셰이더 컴파일 |
|---|---|---|---|
| Skia (Chrome) | 30~80 | 95%+ | 발생 가능 (jank) |
| Skia (Flutter, Ganesh) | 5~20 | 95%+ | 발생 가능 (jank) |
| Impeller (Flutter 신) | 5~20 | 100% (사전) | 없음 |
| Core Animation (SwiftUI) | 1~5 (앱 측) | N/A (시스템 셰이더) | 거의 없음 |
| Skia (Compose) | 10~30 | 95%+ | 발생 가능 |

SwiftUI가 "앱 측 draw call이 적은" 이유: render server가 캐시된 레이어 텍스처를 재사용. 트리가 안 바뀌면 앱은 명령을 보내지 않아도 된다.

---

## 🤔 트레이드오프

| 차원 | Skia (자체 엔진) | Core Animation (OS 위임) |
|---|---|---|
| **렌더 일관성** | 모든 OS에서 같은 픽셀 | OS 버전마다 다를 수 있음 |
| **시스템 통합** | 시스템 폰트/효과 직접 구현 | 자동 합 |
| **셰이더 컴파일 jank** | 위험 (Impeller로 해결 시도) | 시스템이 미리 처리 |
| **다른 프로세스 합성** | 불가 | 가능 (render server) |
| **업그레이드 주기** | 앱 갱신 = 엔진 갱신 | OS 갱신 시 자동 혜택 |
| **메모리 모델** | 앱이 모든 텍스처 보유 | 합성 텍스처는 render server에 |

---

## 📌 핵심 정리

1. **렌더 엔진은 컴파일러다.** UI 의도 → GPU 명령.
2. **Skia는 Browser와 Flutter의 공통 분모.** 같은 코드가 다른 호출자에서 돈다.
3. **Core Animation은 위임 모델.** 별도 프로세스가 합성, 앱은 트리만 기술.
4. **Compose는 RenderNode로 캐시.** 변하지 않은 노드는 GPU에 그대로.
5. **Impeller는 Flutter의 응답.** 셰이더 사전 컴파일로 첫 프레임 jank 제거.

---

## 🤔 생각해볼 문제

**Q1.** SwiftUI 앱이 "앱 측 draw call 1~5"로 측정된다는 건 GPU가 거의 일을 안 한다는 뜻인가?

> **해설.** 전혀. **render server는 별도로 GPU에 명령을 보낸다.** Xcode Frame Capture로 앱을 캡처하면 적게 보이지만, **render server 자체를 캡처하면(또는 Metal System Trace로 시스템 전체를 보면)** GPU 일이 거기에 다 있다. 일이 다른 프로세스로 옮겨졌을 뿐이고 GPU 총 부하는 비슷하다.

**Q2.** Skia를 쓰는 Chrome과 Flutter가 같은 텍스트를 다르게 그릴 수 있는 이유는?

> **해설.** Skia 호출 전의 **입력 준비**가 다르다. (1) 폰트 폴백 정책 — Chrome은 Blink의 폰트 매칭, Flutter는 자체 매칭. (2) text shaping 옵션 — kerning, ligature, 언어별 처리. (3) hinting/subpixel 설정. 같은 Skia API를 다른 매개변수로 부르면 결과 픽셀이 다르다. 04번 글에서 자세히.

**Q3.** Impeller가 셰이더를 사전 컴파일한다면, 런타임에 새 셰이더 조합이 필요한 효과(예: 사용자 정의 RuntimeEffect)는 어떻게 처리되나?

> **해설.** 두 가지 접근. (1) **표현 가능한 효과를 제한한다** — Impeller는 미리 정의된 효과 조합만 지원하고, 임의의 RuntimeEffect는 별도 경로(셰이더 런타임 컴파일 허용)로 처리. (2) **uniform 파라미터로 변형** — 새 셰이더 없이 같은 셰이더에 다른 값으로 다른 결과. 대부분의 UI 효과는 (2)로 충분하다. 사용자 정의 셰이더는 트레이드오프를 받아들임 (첫 사용 시 jank).

---

<div align="center">

**[⬅️ 이전: 2D도 GPU](./02-2d-is-gpu.md)** | **[다음: 글리프 아틀라스 ➡️](./04-text-glyph-atlas.md)**

</div>
