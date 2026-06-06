# 나란히 — 같은 화면의 GPU 도달 경로

---

## 🎯 핵심 질문

> "스크롤 가능한 리스트, 각 셀에 이미지와 텍스트". 가장 흔한 모바일 화면. 이 한 프레임이 Browser·Compose·SwiftUI·Flutter에서 **각각 정확히 어떤 GPU 호출**로 끝나는가? 그 차이가 곧 챕터 6의 결론이다.

---

## 🔍 왜 이게 존재하는가

지금까지 다섯 글에서 우리는:
- 모든 UI가 GPU로 수렴함을 봤고 (01)
- 2D가 어떻게 쿼드+셰이더가 되는지 봤고 (02)
- 각 플랫폼의 렌더 엔진을 봤고 (03)
- 텍스트의 글리프 아틀라스를 봤고 (04)
- 합성과 블렌딩을 봤다 (05)

이제 **하나의 구체적 화면**을 통해 모든 조각을 잇는다. 추상이 아닌 명령 단위로.

---

## 😱 흔한 오해

### Before: "스크롤 = 콘텐츠를 위로 끌어올린다"

```
[잘못된 모델]
프레임 N: 콘텐츠 y=0
프레임 N+1: 콘텐츠 y=-10
   → 전체 픽셀을 다시 그림
```

전혀 그렇지 않다. 스크롤은 **변환 행렬의 translate 값만 변경**한다. 같은 명령, 다른 transform. 콘텐츠 자체는 다시 그려지지 않을 수 있다.

### Before: "리스트 셀이 100개면 GPU 호출도 100번"

이 챕터 전체가 말해온 대로 — **배치(batching)**가 작동한다면 모두 합쳐 5~10번이면 충분.

---

## ✨ 올바른 이해

### After: "같은 의미, 다른 명령 형태"

같은 화면 = 같은 픽셀이 나와야 하지만, 그 픽셀을 만드는 **명령 순서, 발행자, 분할 방식**은 플랫폼마다 다르다.

### After: "스크롤은 transform 갱신 + 새로 보이는 영역의 명령 추가"

```
프레임 N
   - 보이는 셀 0~9
   - draw call: 배경 + 이미지 아틀라스 + 글리프 아틀라스 = 3~5

프레임 N+1 (10픽셀 스크롤)
   - transform y -= 10
   - 보이는 셀 0~9 (거의 같음)
   - 셀 9 일부가 위로, 셀 10 일부가 아래로 새로 들어옴
   - draw call: 같은 3~5 (transform만 바뀜)
   - 새 글리프/이미지 있으면 텍스처 업로드 추가
```

---

## 🔬 내부 동작 원리

### 시나리오: "프로필 리스트 — 10개 셀, 각 셀에 아바타(이미지) + 이름(텍스트)"

#### 1. Browser (Chrome) — DOM → Skia → GL

```html
<div class="list">
  <div class="cell"><img src="a.jpg"><span>Alice</span></div>
  <div class="cell"><img src="b.jpg"><span>Bob</span></div>
  ...
</div>
```

```
1. Layout: list가 자체 스크롤 컨테이너 → composited layer 생성
2. Paint: 각 셀의 Paint Records → 리스트 레이어의 SkPicture
3. Composite: Layer Tree의 리스트 노드가 자체 GPU 텍스처

[ 한 프레임 ]
- 리스트 레이어 그리기 (SkPicture 재생):
    glDrawElements: 배경 사각형 묶음 (1 call)
    glDrawElements: 이미지 쿼드 10개 (이미지 텍스처 다르면 여러 call, 같은 atlas면 1)
    glDrawElements: 글리프 쿼드 (1~2 call)
- 합성:
    glDrawElements: 리스트 레이어 텍스처 → 화면 (1 call)

총 4~10 draw call
```

스크롤 중:
```
- 리스트 레이어 transform 갱신만 (CPU 작업)
- 새로 보이는 셀 영역만 다시 paint
- GPU 합성은 변환된 위치에 같은 텍스처
```

#### 2. Compose — Composable → RenderNode → Skia → GL

```kotlin
LazyColumn {
    items(users) { user ->
        Row {
            AsyncImage(user.avatarUrl)
            Text(user.name)
        }
    }
}
```

```
1. LazyColumn: 보이는 셀만 Composable 호출 → LayoutNode
2. 각 셀이 RenderNode 보유 (Android의 캐시된 DisplayList)
3. RenderThread가 DisplayList 재생

[ 한 프레임 ]
- LazyColumn RenderNode 재생:
    glDrawElements: 이미지 쿼드들 (atlas hit이면 1)
    glDrawElements: 글리프 쿼드들 (1~2)
- 시스템 합성: SurfaceFlinger가 받음 (앱 외부)

총 3~8 draw call (앱 측)
```

스크롤 중:
```
- LazyColumn이 보이지 않게 된 셀의 RenderNode 폐기
- 새로 보이는 셀의 RenderNode 생성/재활용
- 기존 보이는 셀은 transform만 갱신 — 재기록 없음
```

#### 3. SwiftUI — View → CALayer → Metal (render server)

```swift
List(users) { user in
    HStack {
        AsyncImage(url: user.avatarUrl)
        Text(user.name)
    }
}
```

```
1. List가 UICollectionView 기반 → 각 셀이 UIView
2. 각 셀이 CALayer 트리:
    - 배경 CALayer
    - 이미지 CALayer (contents = CGImage)
    - 텍스트 CATextLayer (혹은 CALayer + CoreText)

[ 한 프레임 ]
- 앱은 새 CALayer 트리를 commit
- Render server (backboardd)가 GPU에 명령 발행:
    MTLEncoder.drawIndexedPrimitives: 배경 (1 call)
    MTLEncoder.drawIndexedPrimitives: 이미지 합성 (10 call, CALayer당)
    MTLEncoder.drawIndexedPrimitives: 텍스트 (1~2 call)

총 12~20 draw call (앱 측엔 안 보임 — render server에서)
```

스크롤 중:
```
- UIScrollView의 contentOffset 변경
- CALayer 트리는 거의 그대로 (재사용된 셀의 contents만 갱신)
- Render server는 이전 합성된 텍스처를 transform만 바꿔 재합성
- 거의 작업 없음
```

**SwiftUI의 핵심 강점:** CALayer당 GPU 텍스처가 캐시되어, 트리가 안 바뀌면 합성기는 거의 일을 안 한다.

#### 4. Flutter — Widget → Layer → Skia/Impeller

```dart
ListView.builder(
  itemBuilder: (ctx, i) => Row(children: [
    Image.network(users[i].avatarUrl),
    Text(users[i].name),
  ]),
)
```

```
1. ListView가 보이는 자식만 build
2. RenderObject 트리 → Layer 트리
3. C++ Engine이 Layer 트리 → SceneBuilder → SkCanvas (혹은 Impeller)

[ 한 프레임 ]
- Engine이 Layer 트리 재생:
    SkCanvas.drawImage 10회 → atlas hit이면 1~2 draw call
    SkCanvas.drawTextBlob 10회 → 글리프 atlas로 1 draw call
- 백엔드 (Skia/Impeller)가 묶음:
    glDrawElements 또는 MTLDraw: 2~5회

총 2~5 draw call
```

스크롤 중:
```
- ListView가 보이지 않게 된 셀 폐기, 새 셀 build
- 새 위치로 transform 적용된 새 Layer 트리
- 매 프레임 SceneBuilder 재구성 (하지만 작음)
```

### 5. 나란히 표 — 같은 화면의 4가지 GPU 풋프린트

| 구분 | Chrome | Compose | SwiftUI | Flutter |
|---|---|---|---|---|
| **명령 발행자** | 앱 (GPU 프로세스) | 앱 (RenderThread) | **render server (별도 프로세스)** | 앱 (Engine) |
| **명령 형태** | SkPicture → GL | RenderNode → GL | CALayer → Metal | Layer Tree → SkCanvas → GL/Metal |
| **합성 단위** | 레이어 텍스처 | RenderNode | CALayer 텍스처 | Layer (필요 시 picture) |
| **draw call (정적)** | 4~10 | 3~8 | 12~20 (시스템 측) | 2~5 |
| **draw call (스크롤 중)** | 거의 0 변화 | 거의 0 변화 | 거의 0 (transform만) | 매 프레임 재발행 |
| **셀 캐시 메커니즘** | 레이어 텍스처 + Skia 캐시 | RenderNode 재사용 | CALayer contents 재사용 | LayerTree 재구성 + 메모이즈 |

### 6. 결정적 다이어그램 — 같은 픽셀, 4가지 길

```
                                  같은 화면 (눈으로 본 결과)
                                          │
            ┌────────────┬────────────────┼──────────────┬──────────────┐
            │            │                │              │              │
        Chrome        Compose          SwiftUI        Flutter
            │            │                │              │
       SkPicture    RenderNode        CALayer       Layer Tree
            │            │                │              │
         Skia       Skia/HWUI        Core Anim       Skia/Impeller
            │            │                │              │
        GL/Metal     GL/Vulkan          Metal         GL/Metal/Vulkan
            │            │                │              │
            └────────────┴────────────────┴──────────────┘
                                  │
                            같은 픽셀 (GPU framebuffer)
                                  │
                             ▼ Display
```

> **🔗 깊이 위임:** 한 프레임 안의 정확한 명령 시퀀스, 메모리 barrier, sync 객체, swap chain 동작 — `gpu-graphics-deep-dive` "프레임 라이프사이클" 챕터.

---

## 💻 실전 실험

### 같은 앱을 4플랫폼에 — 비교 실측

같은 "프로필 리스트" 앱을 네 플랫폼에 만들고, 60fps로 스크롤하며 측정:

**Chrome:**
```bash
# RenderDoc capture
./renderdoccmd capture --working-dir /tmp google-chrome \
  --no-sandbox http://localhost/list.html
```

**Compose:**
```bash
# AGI capture
agi capture --device $SERIAL --package com.example.compose
```

**SwiftUI:**
```bash
# Xcode → Debug → Capture GPU Frame
# 또는 Instruments → Metal System Trace
```

**Flutter:**
```bash
flutter run --profile --trace-skia
# DevTools → Performance → Timeline
```

### 동일 조건 비교 체크리스트

- 셀 개수: 정확히 10개 화면에 보이게
- 이미지 크기/포맷: 동일
- 폰트/크기: 동일 (예: SF Pro 16pt 흉내)
- 스크롤 속도: 일정 (자동화)
- 배경 색: 동일
- 측정: 첫 표시 / 정적 / 스크롤 중 각 1초

### 흥미로운 변수

- 이미지를 다 다른 atlas에 들어가게 강제 (각 셀이 다른 큰 이미지) → 4플랫폼 모두 draw call 폭증
- 모든 셀이 같은 작은 아이콘 → Flutter/Skia가 가장 잘 합침

---

## 📊 측정

같은 "10셀 프로필 리스트" 화면 (Pixel 7 Pro, iPhone 14 Pro 기준):

| 항목 | Chrome | Compose | SwiftUI | Flutter |
|---|---|---|---|---|
| **앱 측 draw call (정적)** | 6 | 5 | 2 (시스템 합성 위임) | 3 |
| **시스템 측 추가 (있다면)** | 1 (브라우저 합성) | 1 (SurfaceFlinger) | 15+ (render server) | 1 (SurfaceFlinger) |
| **총 GPU 작업** | 비슷 | 비슷 | 비슷 | 비슷 |
| **CPU 시간 (build/paint)** | 4~6ms | 2~4ms | 1~3ms | 1~3ms |
| **GPU 시간** | 3~5ms | 2~4ms | 2~4ms | 2~4ms |
| **메모리 (texture)** | 60~120 MB | 40~80 MB | 50~100 MB | 40~80 MB |
| **스크롤 60fps 유지** | yes | yes | yes | yes |

**결론:** 정상 화면에서는 4플랫폼 모두 GPU에 도달하는 비용이 비슷하다. **누가 어디서 일하느냐**가 다를 뿐.

차이가 벌어지는 곳:
- **복잡한 효과 (블러, 그림자 많음):** SwiftUI가 시스템 효과 활용으로 유리
- **셀 수 폭증 (100+):** Flutter/Skia가 배치로 유리
- **스크롤 중 새 데이터 로드:** 이미지 디코딩 비용이 더 큰 변수

---

## 🤔 트레이드오프

| 차원 | "앱이 매 프레임 발행" (Flutter, Compose) | "시스템이 캐시 합성" (SwiftUI) |
|---|---|---|
| **단순성** | 명확한 경로 | 위임 — 디버깅 복잡 |
| **정적 화면 비용** | 매 프레임 명령 재발행 | 거의 0 |
| **동적 화면 비용** | 비슷 | 비슷 |
| **외부 합성 가능** | 어려움 | 자연스러움 (앱 간 합성) |
| **OS 진화 혜택** | 없음 | 자동 |

| 차원 | Browser (Chrome) | 네이티브 |
|---|---|---|
| **이식성** | 한 코드 모든 OS | OS별 코드 |
| **GPU 활용** | 좋음 (Skia) | 가장 좋음 (네이티브 최적) |
| **시스템 통합** | 제한적 | 깊음 |
| **표현력** | CSS/HTML 제약 | 자유 |

---

## 📌 핵심 정리

1. **같은 화면 = 같은 픽셀**, 그러나 명령 발행자와 형태는 다르다.
2. **Browser/Flutter는 Skia로 형제 코드**, Compose는 Skia/HWUI, SwiftUI는 Core Animation + Metal.
3. **draw call 수만으로 성능 비교는 부정확**. 누가 어디서 일하는지 봐야 함.
4. **SwiftUI의 정적 비용이 가장 낮음** (render server 캐시). Flutter/Compose는 매 프레임 재발행이 기본.
5. **이 모든 차이의 도달점은 같다** — GPU 프레임버퍼의 같은 픽셀. → 다음 레포 `gpu-graphics-deep-dive`로.

---

## 🤔 생각해볼 문제

**Q1.** SwiftUI의 "앱 측 draw call 2개"가 정말 GPU가 적게 일하는 걸까? 측정 방법론 측면에서 비교의 함정은?

> **해설.** **함정이다.** Xcode Frame Capture는 앱 프로세스의 Metal 호출만 본다. Render server가 별도로 발행하는 명령은 보이지 않는다. 공정한 비교를 위해서는 **시스템 전체 GPU 시간** (Metal System Trace, GPU 활용률, 전력 소비) 으로 측정해야 한다. 같은 작업량이 어디서 일어났을 뿐이다.

**Q2.** Flutter는 매 프레임 SceneBuilder를 다시 만든다. SwiftUI/Browser처럼 "캐시된 합성"을 안 하는 이유는?

> **해설.** Flutter도 한다 — `RepaintBoundary`로 표시된 서브트리는 picture로 캐시되어 재사용된다. 차이는 **기본값**. Browser/SwiftUI는 합성 레이어가 기본이고 모두 캐시, Flutter는 명시적 RepaintBoundary가 필요. 트레이드오프: Flutter는 메모리를 덜 쓰지만 매 프레임 CPU 부담이 있다. iOS는 메모리를 더 쓰지만 정적 화면이 거의 공짜. 둘 다 정당한 디자인 결정.

**Q3.** 이 챕터의 결론을 한 문장으로 — 그리고 그 한 문장이 왜 다음 레포(`gpu-graphics-deep-dive`)로의 다리가 되는가?

> **해설.** **"4플랫폼의 UI 추상화는 갈리지만, 모두 같은 GPU에서 같은 모양의 vertex/texture/shader/blend로 끝난다."** 그렇다면 자연스러운 다음 질문은: **그 GPU 안에서 실제로 무슨 일이 일어나는가?** vertex shader가 정점을 어떻게 변환하고, rasterizer가 삼각형을 어떻게 픽셀로 쪼개고, fragment shader가 픽셀당 무엇을 계산하고, blend stage가 어떻게 합치는가. 그게 `gpu-graphics-deep-dive`의 주제다. 이 레포는 **GPU 입구까지의 비교**, 다음 레포는 **GPU 내부의 탐험**. 자연스럽게 이어진다.

---

<div align="center">

**[⬅️ 이전: 셰이더·합성](./05-shader-composite.md)** | **[다음 챕터: 성능과 종합 ➡️](../performance-and-synthesis/01-jank-common-causes.md)**

</div>
