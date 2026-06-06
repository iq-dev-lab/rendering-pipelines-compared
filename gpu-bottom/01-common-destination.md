# 공통 종착점 — 모든 UI는 GPU로 수렴한다

---

## 🎯 핵심 질문

> Browser, Compose, SwiftUI, Flutter — 네 플랫폼은 서로 다른 언어, 서로 다른 추상화, 서로 다른 트리 구조를 갖는다. 그런데 왜 결국 같은 **GPU draw call** 한 줌으로 끝나는가? 이 "수렴"은 우연인가, 아니면 하드웨어가 강제한 필연인가?

---

## 🔍 왜 이게 존재하는가

지난 다섯 챕터에서 우리는 4플랫폼을 **공통 5단계**(Element → Layout → Paint → Composite → Display)로 비교해왔다. 추상화의 모양은 모두 달랐다.

- Browser: DOM → CSSOM → Layout Tree → Paint Records → Layer Tree
- Compose: Composable → Node Tree → Measure/Layout → Canvas → RenderNode
- SwiftUI: View Graph → AttributeGraph → CALayer Tree → Core Animation
- Flutter: Widget → Element → RenderObject → Layer → Scene

그러나 마지막 단계 — **Display로 픽셀이 나가기 직전** — 에 무엇이 일어나는지 들여다보면, 네 플랫폼은 거의 구분이 안 된다. 모두 다음 세 가지로 환원된다.

```
삼각형 (Vertex Buffer)
   +
텍스처 (Texture Atlas / Image)
   +
셰이더 (Vertex Shader + Fragment Shader)
   ↓
프레임버퍼 (Framebuffer)
```

이는 **하드웨어의 명령**이다. GPU는 다른 언어를 모른다. OpenGL ES·Metal·Vulkan·Direct3D의 표면은 다르지만, 그 안에서 도는 실리콘은 모두 같은 일을 한다 — 정점을 변환하고, 래스터화하고, 프래그먼트당 셰이더를 실행하고, 블렌드한다.

따라서 **이 챕터는 "UI 추상화의 도착점"에 관한 것**이다. 그리고 동시에 다음 레포로의 다리이기도 하다: `rendering-pipelines-compared`가 4플랫폼을 비교하며 끝나는 지점이, `gpu-graphics-deep-dive` 레포가 시작되는 지점이다.

---

## 😱 흔한 오해

### Before: "2D UI는 GPU와 무관하다 — CPU가 픽셀을 칠한다"

```
[잘못된 모델]
UI 코드 → CPU 그리기 함수 (drawRect, fillRect) → 픽셀 버퍼 → 화면
```

2000년대 초의 모델이다. 그 시절 Windows GDI, X11, 초기 Android는 실제로 CPU가 픽셀을 채웠다. 하지만 2010년 이후 — iPhone 4 Retina, Chrome GPU acceleration, Android Hardware Acceleration(API 11) — **모든 주요 UI 스택은 GPU 렌더링이 기본**이다.

지금 "drawRect"라는 함수를 호출해도, 그것은 즉시 픽셀을 칠하지 않는다. **명령을 큐에 적어 놓고**, 프레임 끝에 GPU가 일괄 실행한다.

### Before: "GPU는 3D 게임용이지 UI용이 아니다"

```
[잘못된 분류]
GPU = 3D 게임, 셰이더, 폴리곤
CPU = 2D UI, 텍스트, 버튼
```

GPU는 그저 **수많은 ALU와 텍스처 유닛이 있는 병렬 프로세서**다. 삼각형이 3D 캐릭터든 버튼의 사각형이든 GPU 입장에서는 구분이 없다. 픽셀 100만 개를 동시에 처리하는 일에 GPU만 한 게 없다. 그래서 UI 스택은 — 살고 싶다면 — GPU로 갈 수밖에 없다.

---

## ✨ 올바른 이해

### After: "UI는 GPU의 입력을 만드는 컴파일러다"

```
[올바른 모델]
UI 코드  →  Render Tree  →  Display List  →  GPU Command Buffer
(선언)     (구조)           (의도)            (실리콘에 가까운 명령)
                                              ↓
                                          GPU 실행
                                              ↓
                                          Framebuffer
                                              ↓
                                          Compositor → Display
```

각 플랫폼이 만드는 것은 **GPU가 먹을 수 있는 명령**이다. 그 명령의 형태가 OpenGL이든 Metal이든 Vulkan이든, 본질은 같다: `glDrawElements`, `MTLRenderCommandEncoder.draw`, `vkCmdDraw`.

### After: "Skia가 두 번 등장한다 — Browser와 Flutter"

흥미로운 사실. 네 플랫폼 중 둘은 **같은 렌더 엔진**을 쓴다.

| 플랫폼 | 렌더 엔진 | GPU API |
|---|---|---|
| Browser (Chrome) | Skia | OpenGL ES / Metal / Vulkan / Dawn(WebGPU) |
| Compose | Skia (Android) + AGSL | OpenGL ES / Vulkan |
| SwiftUI | Core Animation + Metal | Metal |
| Flutter | Skia (Impeller로 전환 중) | OpenGL ES / Metal / Vulkan |

Browser(Chrome)와 Flutter, Compose의 일부 — 셋 다 Skia를 공유한다. **Compose의 텍스트 그리기와 Chrome의 텍스트 그리기는 결국 같은 Skia 함수를 호출한다**. 추상화는 갈리지만 바닥에서는 형제 코드가 돈다.

---

## 🔬 내부 동작 원리

### 1. UI → GPU 변환의 공통 흐름

```
[ 어떤 플랫폼이든 거치는 5계단 ]

  ┌──────────────────────────────────┐
  │ 1. 상위 표현 (선언적 UI)         │  Composable / View / Widget
  └─────────────┬────────────────────┘
                ↓
  ┌──────────────────────────────────┐
  │ 2. 트리 구조 (Layout + Paint)    │  RenderObject / RenderNode / CALayer
  └─────────────┬────────────────────┘
                ↓
  ┌──────────────────────────────────┐
  │ 3. Display List / Picture        │  SkPicture / DisplayList / Scene
  │    (그릴 명령의 기록)             │
  └─────────────┬────────────────────┘
                ↓
  ┌──────────────────────────────────┐
  │ 4. GPU Command Buffer            │  glDrawElements / MTLRenderCmd
  │    (드라이버 호출)                │
  └─────────────┬────────────────────┘
                ↓
  ┌──────────────────────────────────┐
  │ 5. GPU 실행 + Framebuffer        │  vertex → raster → fragment → blend
  └──────────────────────────────────┘
```

3단계에서 4단계로 넘어가는 순간이 "GPU 바닥에 닿는 지점"이다. 이 챕터의 나머지 글에서 다룰 핵심이 모두 이 사이에 있다.

### 2. Browser와 Flutter 나란히 — Skia를 공유

**Browser (Chrome Compositor → Skia → GPU):**
```
LayerTree
   ↓ 각 레이어가 자신의 SkPicture 보유
SkPicture (그릴 명령 기록)
   ↓ ganesh / graphite 백엔드
SkSurface (GPU 텍스처)
   ↓ Skia가 draw call 생성
glDrawElements / MTLDraw
```

**Flutter (Engine → Skia → GPU):**
```
Layer Tree (Dart)
   ↓ C++ Engine으로 전달
SceneBuilder → SkCanvas
   ↓ 동일한 Skia 함수 호출
SkSurface (GPU 텍스처)
   ↓
glDrawElements / MTLDraw (혹은 Impeller의 자체 명령)
```

두 스택 모두 `SkCanvas::drawRect`, `SkCanvas::drawTextBlob`을 같은 의미로 호출한다. 차이는 **그 위에서 누가 SkCanvas에게 명령을 주느냐** 뿐이다.

### 3. SwiftUI와 Compose 나란히 — 자기 엔진을 가짐

**SwiftUI (View → CALayer → Core Animation → Metal):**
```
View 그래프 (AttributeGraph)
   ↓
CALayer Tree (Core Animation)
   ↓ render server (backboardd)가 처리
Metal Command Buffer
   ↓
MTLRenderCommandEncoder.draw(...)
```

**Compose (Composable → RenderNode → HWUI/Skia → GL/Vulkan):**
```
Composable
   ↓
LayoutNode + RenderNode (Android의 RecordingCanvas)
   ↓ HWUI 혹은 Skia가 백엔드
DisplayList → Skia
   ↓
glDrawElements (OpenGL ES) 혹은 vkCmdDraw (Vulkan)
```

SwiftUI는 Core Animation이라는 OS 수준 컴포지터에 위임한다. Compose는 RenderThread에서 직접 Skia를 호출한다. 다른 길이지만 **종착점은 같은 모양의 GPU 명령**.

### 4. GPU 파이프라인 자체 (4플랫폼 공통)

```
[ GPU 내부 — 어디서 와도 같은 단계 ]

Vertex Buffer        Texture(s)
     │                   │
     ▼                   │
┌──────────────┐         │
│Vertex Shader │  (정점 변환 — 위치, UV, 색)
└──────┬───────┘         │
       ▼                 │
┌──────────────┐         │
│Rasterizer    │  (삼각형 → 프래그먼트)
└──────┬───────┘         │
       ▼                 ▼
┌────────────────────────────┐
│ Fragment Shader            │  (픽셀당 색 계산 — 텍스처 샘플, 셰이더)
└──────┬─────────────────────┘
       ▼
┌──────────────┐
│ Blend Stage  │  (기존 픽셀과 합성 — alpha blending)
└──────┬───────┘
       ▼
   Framebuffer
       ▼
   Compositor → Display
```

이 그림이 **이 챕터 전체의 기준선**이다. 02번 글에서 사각형이 어떻게 정점/텍스처가 되는지, 04번 글에서 텍스트가 어떻게 텍스처 아틀라스로 들어가는지, 05번 글에서 블렌딩이 어떻게 프래그먼트 셰이더 끝단을 차지하는지 — 모두 이 다이어그램의 어느 박스에 들어간다.

### 5. 다음 레포로의 다리

`gpu-graphics-deep-dive`(별도 레포)는 이 다이어그램의 **각 박스 안쪽**을 다룬다. 정점 변환의 행렬, 래스터화의 스캔라인 알고리즘, 프래그먼트 셰이더의 GLSL/MSL 문법, 깊이 테스트, 멀티샘플 안티엘리어싱 — 그 모든 것이 그쪽 레포의 주제다.

이 챕터는 **"UI가 그 박스 입구까지 어떻게 도달하는가"**만 다룬다. 깊이 위임의 경계가 명확하다.

---

## 💻 실전 실험

### RenderDoc (Windows, Linux — Chrome / Flutter Desktop)

크롬을 RenderDoc에 붙이면 한 프레임의 모든 GPU 호출을 잡을 수 있다.

```bash
# Chrome을 GPU 디버깅 모드로
./renderdoccmd capture --working-dir /tmp \
  /path/to/chrome --use-gl=angle --disable-gpu-sandbox \
  https://example.com
```

결과는 프레임당 수십~수백 개의 `glDrawElements`. 각각이 Skia가 합친 "타일" 하나에 해당한다.

### Xcode Frame Capture (iOS — SwiftUI)

Xcode에서 실행 중 **Debug → Capture GPU Frame**.

화면 한 프레임의 Metal Command Buffer가 통째로 보인다. SwiftUI 앱에서 가장 흔한 호출:

```
MTLRenderCommandEncoder.setRenderPipelineState(_:)
MTLRenderCommandEncoder.setFragmentTexture(_:index:)
MTLRenderCommandEncoder.drawIndexedPrimitives(...)
```

CALayer 하나당 한 번씩 발행되는 경우가 많다.

### Android GPU Inspector (AGI — Compose, Flutter Android)

AGI는 OpenGL ES와 Vulkan을 모두 캡처한다.

```bash
# AGI 설치 후
agi capture --device <serial> --package com.example.compose
```

Compose 화면의 한 프레임은 보통 `glDrawElements` 5~20회 + 텍스처 업로드 수 회로 구성된다. Flutter는 Impeller로 전환된 경우 자체 명령 인코더를 사용한다.

---

## 📊 측정

| 플랫폼 | 도구 | 본 화면(중간 복잡도) draw call | 텍스처 메모리 |
|---|---|---|---|
| Chrome | chrome://tracing + RenderDoc | 30~80회 | 50~200 MB (탭당) |
| Compose | AGI + Perfetto | 10~30회 | 30~80 MB |
| SwiftUI | Xcode Frame Capture | 15~40회 | 40~120 MB |
| Flutter | DevTools + AGI | 5~25회 (배치 잘됨) | 30~100 MB |

핵심 패턴 — **draw call 수는 플랫폼보다 "얼마나 잘 배치(batch)했느냐"에 더 좌우된다.** Flutter가 일반적으로 적은 이유는 Skia가 같은 텍스처/셰이더를 쓰는 명령을 적극 합치기 때문.

---

## 🤔 트레이드오프

| 차원 | 자체 엔진 (Flutter, Compose) | OS 엔진 위임 (SwiftUI) |
|---|---|---|
| **이식성** | 모든 OS에 같은 픽셀 | OS와 함께 진화 |
| **OS 통합** | 시스템 폰트/이펙트 별도 구현 | 자동으로 합 |
| **업그레이드** | 엔진 갱신 = 앱 갱신 | OS 갱신 시 자동 혜택 |
| **성능 제어** | 끝까지 자기 책임 | OS가 최적화 |
| **디버깅** | 도구가 통일적 | OS 도구가 강력 |

이 트레이드오프는 03번 글에서 더 깊게 다룬다.

---

## 📌 핵심 정리

1. **모든 UI는 결국 GPU에서 끝난다.** Vertex + Texture + Shader → Framebuffer.
2. **추상화는 갈리지만 종착점은 같다.** OpenGL/Metal/Vulkan은 표면 차이.
3. **Skia가 두 번 등장한다.** Browser와 Flutter가 형제 코드를 공유.
4. **이 챕터는 "도달 경로"만 다룬다.** GPU 내부는 `gpu-graphics-deep-dive`에 위임.
5. **draw call 수는 플랫폼이 아니라 배치 전략의 함수**다.

---

## 🤔 생각해볼 문제

**Q1.** Skia가 Chrome과 Flutter에 모두 들어 있다면, 두 플랫폼의 텍스트 렌더링 품질이 같아야 하지 않나? 실제로는 미묘하게 다른 경우가 있는데 왜인가?

> **해설.** 두 곳 모두 Skia를 쓰지만 **글리프 형상 추출(font shaping)** 단계는 다르다. Chrome은 HarfBuzz + Skia, Flutter도 HarfBuzz를 쓰지만 폰트 폴백 정책, hinting 옵션, 서브픽셀 정렬 설정이 다르다. Skia에 도달하기 직전의 매개변수가 픽셀을 결정한다. 04번 글에서 자세히.

**Q2.** SwiftUI는 왜 자체 렌더 엔진을 만들지 않고 Core Animation을 거치는가? Apple이 통합 엔진을 만들 능력이 없어서는 분명히 아닐 텐데.

> **해설.** Apple은 **CALayer를 OS 합성기의 단위로 표준화**해두었다. SwiftUI도, UIKit도, 다른 프로세스의 뷰도 모두 CALayer로 표현된다. 합성기(`backboardd`)가 프로세스 경계를 가로질러 합칠 수 있는 유일한 표준이다. SwiftUI가 자체 엔진을 만들면 그 통합을 잃는다. 통합의 가치 > 엔진 자유도.

**Q3.** Flutter가 Skia에서 Impeller로 옮긴다는 것은 "GPU 바닥에 더 가까이" 가려는 의도다. 무엇을 얻고 무엇을 잃는가?

> **해설.** **얻는 것:** 셰이더 사전 컴파일(첫 프레임의 jank 제거), 더 예측 가능한 메모리, Metal/Vulkan 네이티브 활용. **잃는 것:** Skia 생태계와의 호환 일부, 이미 검증된 코드 경로 포기, 안정화 비용. Flutter는 "프레임 보장"을 더 중시한다고 판단했다. 05번 글의 셰이더 컴파일 항목 참고.

---

<div align="center">

**[⬅️ 이전 챕터: RN vs Flutter](../native-vs-self-render/05-rn-vs-flutter.md)** | **[다음: 2D도 GPU ➡️](./02-2d-is-gpu.md)**

</div>
