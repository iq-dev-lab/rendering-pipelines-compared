# 2D도 GPU — 사각형은 삼각형 두 개다

---

## 🎯 핵심 질문

> 빨간 버튼 하나. 사각형이다. 텍스처도 없고, 3D도 아니고, 그저 평평한 직사각형 색칠. 그런데 왜 이게 GPU의 일이 되는가? CPU가 `memset`으로 색칠하면 더 빠르지 않나?

---

## 🔍 왜 이게 존재하는가

"2D는 CPU, 3D는 GPU"는 1990년대 직관이다. 그 시절 GPU는 비싸고 드물고 폴리곤 외엔 잘 못했다. 지금은 정반대다.

- **모든 모바일 디바이스에 GPU가 있다** (Adreno, Mali, Apple GPU).
- **GPU는 픽셀 병렬 처리에 압도적**이다. 1080p 한 프레임 = 200만 픽셀. CPU가 하나씩 칠하면 16ms 안에 끝낼 수 없다.
- **메모리 대역폭이 다르다.** GPU는 텍스처 메모리에 직접 접근, CPU는 시스템 RAM↔GPU 복사가 비싸다.

그래서 빨간 버튼 하나도 GPU에 보낸다. 그 변환을 이해하지 못하면 "왜 단순 화면이 60fps를 못 내지?"가 영원히 미스터리다.

---

## 😱 흔한 오해

### Before: "사각형을 그리려면 사각형 프리미티브가 있어야 한다"

```glsl
// 기대하는 GPU API (없음)
gpu.drawRectangle(x, y, w, h, color);
```

GPU에는 **사각형이 없다**. 원도 없다. 직선조차 없다. GPU가 아는 도형은 **점, 선분, 삼각형** 셋뿐. 그것도 실전에서는 거의 삼각형만 쓴다. "사각형을 그린다"는 표현은 곧 **"삼각형 두 개를 그린다"**의 줄임말.

### Before: "텍스트는 비트맵을 복사하는 거니까 GPU와 무관하다"

텍스트도 결국 **글리프 비트맵을 텍스처에 캐시하고, 그 텍스처를 사각형(=삼각형 두 개)에 입혀서 그린다.** GPU 입장에서 텍스트와 이미지 버튼은 거의 같다. 04번 글에서 깊게.

---

## ✨ 올바른 이해

### After: "모든 2D는 텍스처 입힌 삼각형 쿼드의 변주"

```
빨간 사각형     →  단색 셰이더가 칠한 삼각형 쿼드
이미지         →  이미지 텍스처가 입혀진 삼각형 쿼드
텍스트         →  글리프 아틀라스 텍스처가 입혀진 삼각형 쿼드들
그라디언트     →  보간된 정점 색 또는 그라디언트 셰이더 쿼드
그림자/블러   →  여러 패스의 셰이더가 처리한 쿼드
둥근 모서리   →  프래그먼트 셰이더가 픽셀별로 alpha를 깎은 쿼드
```

**모든 게 쿼드다.** 무엇을 입히고 어떤 셰이더로 칠하느냐만 다르다.

### After: "쿼드 = 삼각형 두 개"

```
   0───────────1            정점 4개:
   │ \        │            v0 = (x,   y)
   │  \       │            v1 = (x+w, y)
   │   \  T1  │            v2 = (x,   y+h)
   │    \     │            v3 = (x+w, y+h)
   │ T0  \    │
   │      \   │            인덱스 (삼각형 두 개):
   │       \  │            T0 = v0, v1, v2
   2────────\─3            T1 = v1, v3, v2
```

이 6개 인덱스(삼각형 둘 × 정점 셋)가 모든 UI의 분자다.

---

## 🔬 내부 동작 원리

### 1. Skia가 "drawRect"를 받았을 때 (Browser·Flutter 공통)

```cpp
// 상위에서 Skia를 호출
SkCanvas* canvas = surface->getCanvas();
SkPaint paint;
paint.setColor(SK_ColorRED);
canvas->drawRect(SkRect::MakeXYWH(10, 20, 100, 50), paint);
```

Skia가 GPU 백엔드(Ganesh/Graphite)에서 하는 일:

```
1. drawRect → DrawOp 생성
2. DrawOp가 정점 데이터로 변환:
   vertices = [
     (10, 20),   (110, 20),
     (10, 70),   (110, 70)
   ]
   color = #FF0000
3. 같은 셰이더/같은 클립을 쓰는 다른 DrawOp들과 배치(batch)
4. Vertex Buffer / Index Buffer에 한꺼번에 업로드
5. glDrawElements(GL_TRIANGLES, 6 * batchCount, ...)
```

핵심: **drawRect 한 줄이 곧 한 draw call이 아니다.** Skia가 모은다.

### 2. Browser·Flutter — Skia의 정점/셰이더 구성

**버텍스 셰이더 (의사 GLSL):**
```glsl
attribute vec2 a_position;   // 사각형 모서리 좌표
attribute vec4 a_color;      // 단색 (혹은 보간)
uniform mat4 u_mvp;          // 카메라/뷰포트 변환

varying vec4 v_color;

void main() {
    gl_Position = u_mvp * vec4(a_position, 0.0, 1.0);
    v_color = a_color;
}
```

**프래그먼트 셰이더 (의사 GLSL):**
```glsl
varying vec4 v_color;

void main() {
    gl_FragColor = v_color;   // 단순 사각형: 그저 색을 뱉음
}
```

빨간 버튼은 정말 이게 전부다. 둥근 모서리가 추가되면 프래그먼트 셰이더가 거리 계산을 끼워넣는다 (05번 글).

### 3. Core Animation·Metal (SwiftUI) — CALayer가 쿼드가 되는 방식

SwiftUI의 빨간 사각형:
```swift
Rectangle().fill(Color.red).frame(width: 100, height: 50)
```

이게 CALayer가 되고, **render server**(`backboardd`)가 다음을 수행:

```
CALayer.backgroundColor = redCGColor
   ↓
CA::Render::Layer가 quad 메시 보유 (4 vertices, 2 triangles)
   ↓
Metal Pipeline:
   - Vertex Function: in.position → world → clip
   - Fragment Function: return float4(1, 0, 0, 1)
   ↓
MTLRenderCommandEncoder.drawIndexedPrimitives(
    type: .triangle,
    indexCount: 6,
    indexType: .uint16,
    indexBuffer: ...,
    indexBufferOffset: 0)
```

Metal Shading Language로 쓴 프래그먼트 함수:
```metal
fragment float4 fillFragment(VertexOut in [[stage_in]],
                              constant float4 &color [[buffer(0)]]) {
    return color;
}
```

Skia의 GLSL과 거의 1:1 대응이다. 다른 언어, 같은 의미.

### 4. Compose — RenderNode가 쿼드로 분해되는 길

Compose:
```kotlin
Box(Modifier.size(100.dp, 50.dp).background(Color.Red))
```

```
LayoutNode (100×50)
   ↓ DrawModifier가 RecordingCanvas에 명령 기록
RecordingCanvas (Android Canvas API)
   ↓ DisplayList로 직렬화
RenderNode.endRecording() — Java 쪽 끝
   ↓ RenderThread가 받아 처리
HWUI(과거) 혹은 Skia(현재) 백엔드
   ↓
Vertex/Index Buffer로 변환 + 셰이더 선택
   ↓
glDrawElements(GL_TRIANGLES, 6, ...)
```

Compose가 직접 GL을 부르지는 않는다. Android의 RenderThread가 한다. 그러나 **결과 GL 호출은 Skia 백엔드라면 Chrome과 거의 같다**.

### 5. 이미지/그라디언트로의 확장

```
[ 단색 사각형 ]
   vertices(4) + index(6) + uniform color → 1 draw call

[ 이미지 표시 ]
   vertices(4) + uv 좌표(4) + index(6) + texture sampler → 1 draw call

[ 선형 그라디언트 ]
   방법 A: vertex color 4개를 다르게 → fragment에서 보간
   방법 B: 그라디언트 셰이더를 따로 + 한 색 텍스처
   둘 다 1 draw call

[ 둥근 모서리 + 그림자 ]
   sdf(부호 거리 함수) 기반 셰이더 → fragment에서 alpha 마스킹
   1 draw call (대부분의 엔진이 이렇게 함)
```

복잡한 시각 효과의 대부분이 **"같은 사각형 쿼드 + 더 영리한 셰이더"**로 처리된다. 메시를 늘리는 대신 셰이더로 푼다.

> **🔗 깊이 위임:** 정점 버퍼의 메모리 레이아웃, 인덱스 vs 비인덱스, GPU 캐시 친화적 정점 배치 — 이 모든 것은 `gpu-graphics-deep-dive` 레포의 "Vertex Specification" 챕터에서 다룬다.

---

## 💻 실전 실험

### Skia 셰이더 보기 (Chrome / Flutter)

Chrome:
```
chrome://flags → "Enable Skia debug" 켜기
chrome://gpu → 셰이더 캐시 통계 확인
```

Flutter:
```bash
flutter run --trace-skia
# 또는
flutter run --cache-sksl  # 셰이더 캐시 수집
```

이 캐시를 들여다보면 **앱이 실제로 쓰는 셰이더 종류가 의외로 적다** — 보통 10~30개. 같은 셰이더가 1000번 재사용된다는 뜻이고, 이게 GPU 효율의 비결.

### Xcode "Quartz Debug" (SwiftUI)

System Preferences에서 Quartz Debug 활성화 → 색상 깜박임으로 어느 사각형이 다시 그려졌는지 시각화. 단색 영역도 결국 쿼드로 매 프레임 그려지는 것을 본다.

### Compose Layout Inspector + GPU Profiler

Android Studio:
```
Profiler → GPU Rendering
```

화면에 막대 그래프가 뜨고 각 막대는 한 프레임. 막대의 노란 부분이 "Draw" 시간이다. 단색 사각형이라도 0이 아니다.

---

## 📊 측정

빈 흰 화면 위에 빨간 사각형 1개:

| 플랫폼 | draw call | 셰이더 수 | GPU 시간 |
|---|---|---|---|
| Chrome | 2 (배경 + 사각형) | 1 | < 0.5ms |
| Compose | 1~2 | 1 | < 0.5ms |
| SwiftUI | 1 (Core Animation 합성) | 1 | < 0.3ms |
| Flutter | 1 (배치됨) | 1 | < 0.4ms |

흥미로운 비교: 사각형 1000개 (격자):

| 플랫폼 | draw call | 메모 |
|---|---|---|
| Chrome | 보통 5~20 | 타일/레이어로 묶임 |
| Compose | 1~3 | RenderNode가 잘 묶음 |
| SwiftUI | 1000 근접 | CALayer 1000개 만들면 합치기 어려움 |
| Flutter | 1~2 | Skia가 같은 셰이더로 batch |

**SwiftUI의 약점이 보인다.** CALayer 폭증은 곧 draw call 폭증. SwiftUI에서 "drawingGroup()" 모디파이어를 쓰는 이유.

---

## 🤔 트레이드오프

| 차원 | 메시를 늘리기 | 셰이더에 맡기기 |
|---|---|---|
| **정점 수** | 많음 | 적음 (쿼드 하나) |
| **fragment 비용** | 낮음 | 픽셀당 계산 비쌈 |
| **메모리 대역폭** | vertex buffer 큼 | 균형 |
| **유연성** | 미리 결정 | 런타임 파라미터로 변형 |

UI에서는 **셰이더 쪽이 거의 항상 이긴다**. UI 요소는 픽셀 수가 적고(=fragment 비용이 작음), 모양이 다양해서(런타임 파라미터 필요) 셰이더가 이긴다.

---

## 📌 핵심 정리

1. **GPU는 사각형을 모른다.** 삼각형 두 개로 표현.
2. **모든 2D는 텍스처 입힌 쿼드**의 변주: 단색, 이미지, 텍스트, 그라디언트, 그림자, 둥근 모서리 모두.
3. **Skia를 쓰는 Browser/Flutter**는 거의 같은 GLSL을 실행한다.
4. **SwiftUI는 Core Animation 통한 Metal**, Compose는 HWUI/Skia 경유 GL.
5. **draw call 수는 배치 효율의 함수**. 화면 복잡도가 아니다.

---

## 🤔 생각해볼 문제

**Q1.** 단색 사각형이 1000개 있어도 Skia/Flutter는 draw call 한 번에 처리할 수 있는데, SwiftUI에서 CALayer 1000개는 안 묶인다. 같은 GPU인데 왜?

> **해설.** 묶이는 단위가 **누구의 책임**이냐의 차이. Skia/Flutter는 자체 엔진이 "이 1000개는 같은 셰이더, 같은 클립이니 한 번에"라고 결정한다. SwiftUI에서 CALayer는 각자가 독립된 합성 단위 — Core Animation은 트리를 평탄화하지 않고 합성한다. `drawingGroup()`은 명시적으로 "이 서브트리는 한 텍스처로 평탄화하라"는 지시.

**Q2.** "셰이더로 둥근 모서리 그리기"가 "메시로 작은 삼각형 잔뜩 만들기"보다 빠른 이유를 정점/프래그먼트 비용으로 설명하라.

> **해설.** 버튼 한 모서리를 메시로 표현하면 32개 정점 × 4모서리 = 약 100~200 정점. 셰이더로 하면 4 정점 + SDF(signed distance field) 계산. UI 요소는 화면에서 1만~5만 픽셀 정도이고, 정점 변환 비용은 매우 작은 반면 픽셀당 SDF는 GPU의 ALU가 거의 공짜로 처리한다. **fragment shader는 무료에 가깝다(병렬)**, 정점은 직렬적이다. 그래서 셰이더가 이긴다.

**Q3.** "텍스트도 결국 텍스처 입힌 쿼드"라면 텍스트 렌더링이 이미지보다 비싸야 할 이유가 없어야 한다. 그런데 실전에서는 텍스트가 자주 GPU 병목이다. 무엇 때문인가?

> **해설.** 두 가지. (1) **글리프 아틀라스 업데이트** — 처음 보는 글자는 폰트에서 새로 래스터화해서 텍스처에 업로드해야 한다. CPU 부담 + GPU 텍스처 업로드 = 비쌈. (2) **여러 텍스처/셰이더 전환** — 글자 수가 많고 폰트가 다양하면 아틀라스가 여러 장으로 갈리고 texture binding이 늘어난다. 04번 글에서 자세히.

---

<div align="center">

**[⬅️ 이전: 공통 종착점](./01-common-destination.md)** | **[다음: 렌더 엔진 ➡️](./03-render-engines.md)**

</div>
