# 셰이더·합성 — 프래그먼트가 만드는 마지막 픽셀

---

## 🎯 핵심 질문

> 반투명 카드, 둥근 모서리, 그림자, 가우시안 블러, 색조 마스크. 이 모든 시각 효과는 어디서 일어나는가? GPU 파이프라인의 **마지막 단계 — 프래그먼트 셰이더와 블렌드 — 가 어떻게 UI의 "마무리"를 책임지는가?**

---

## 🔍 왜 이게 존재하는가

UI 요소 하나하나는 02번 글에서 본 대로 단순한 쿼드다. 그러나 **여러 요소가 겹칠 때** 마법이 시작된다.

- 반투명 위에 반투명
- 그림자 + 본체 + 하이라이트
- 배경 위 블러된 텍스트
- 다크 모드의 색조 합성

이 모든 게 **합성(compositing)**이며, GPU의 마지막 두 단계 — **프래그먼트 셰이더 + 블렌드** — 가 픽셀당 처리한다. 합성을 이해하지 못하면 "왜 이 효과가 느린지", "왜 이 화면이 60fps인데 떨어지는지"가 미궁이다.

---

## 😱 흔한 오해

### Before: "블렌딩은 GPU가 자동으로 해주는 작은 일"

```
[잘못된 인식]
draw call 보내면 → GPU가 알아서 합성 → 끝
```

블렌딩이 자동인 건 맞지만 **공짜는 아니다**. 모든 픽셀에서:
1. 기존 프레임버퍼 픽셀을 **읽음** (메모리 대역폭)
2. 새 픽셀과 **수식대로 합성** (ALU)
3. 결과를 **씀** (메모리 대역폭)

투명 요소가 많은 화면(소셜 앱의 카드 더미, 비디오 위의 컨트롤)은 **오버드로(overdraw)**가 누적되어 GPU 메모리 대역폭이 병목.

### Before: "블러는 그저 셰이더로 픽셀을 흐리는 한 줄"

가우시안 블러는 **다중 패스**다. 한 패스로 풀려면 픽셀당 수십~수백 샘플 — 비현실. 보통:
1. 원본을 작은 텍스처로 다운스케일
2. 가로 블러 패스
3. 세로 블러 패스
4. 결합

이게 여러 번의 GPU 패스를 의미하고, 각 패스는 텍스처 R/W를 동반한다.

---

## ✨ 올바른 이해

### After: "프래그먼트 셰이더가 픽셀당 작은 프로그램이다"

```
한 프래그먼트(픽셀)에 대해:
  입력: 보간된 정점 속성 (UV, 색, 깊이)
       + 텍스처 샘플
       + uniform 상수
  계산: 임의의 산술 (sin, dot, smoothstep, ...)
  출력: vec4 (RGBA)
```

이 출력 vec4가 **블렌드 단계**로 들어가 기존 픽셀과 섞인다.

```
[ 블렌드 수식 (일반 alpha blending) ]

final.rgb = src.rgb * src.a + dst.rgb * (1 - src.a)
final.a   = src.a + dst.a * (1 - src.a)
```

UI의 거의 모든 합성이 이 한 수식. 다양한 블렌드 모드(multiply, screen, overlay, ...)는 이 수식의 변종.

### After: "복잡한 효과 = 여러 셰이더 패스의 조합"

```
[ 그림자 + 둥근 모서리 + 본체 — 한 카드 ]

Pass 1: 그림자 — 가우시안 블러된 alpha mask
   Pass 1a: 사각형을 작은 텍스처로
   Pass 1b: 가로 블러
   Pass 1c: 세로 블러

Pass 2: 본체 — 둥근 모서리 셰이더로 alpha 마스킹

Pass 3: 위 두 결과를 합성 (블렌드)
```

UI 한 카드 = GPU 패스 3~5번. 누적되면 무시 못 함.

---

## 🔬 내부 동작 원리

### 1. 둥근 모서리 — SDF 셰이더 (모든 플랫폼 공통 패턴)

```glsl
// 의사 GLSL — Skia/Compose/Impeller가 비슷한 코드를 런타임 생성
varying vec2 v_uv;          // 0~1, 사각형 안의 좌표
uniform vec2 u_size;        // 사각형 픽셀 크기
uniform float u_radius;     // 모서리 반지름 (픽셀)
uniform vec4 u_color;

float roundedRectSDF(vec2 p, vec2 size, float r) {
    vec2 d = abs(p) - (size - vec2(r));
    return min(max(d.x, d.y), 0.0) + length(max(d, 0.0)) - r;
}

void main() {
    vec2 pos = (v_uv - 0.5) * u_size;
    float dist = roundedRectSDF(pos, u_size * 0.5, u_radius);
    float alpha = smoothstep(0.5, -0.5, dist);  // 안티엘리어싱
    gl_FragColor = vec4(u_color.rgb, u_color.a * alpha);
}
```

**한 쿼드 + 이 셰이더 = 둥근 카드**. 메시는 그냥 사각형, 모서리는 셰이더가 깎는다.

### 2. 가우시안 블러 — 다중 패스 (Skia·Core Animation 비교)

**Skia (Browser·Flutter):**
```
원본 텍스처 (1024×1024)
   ↓ 다운스케일 (256×256으로)
   ↓ 가로 블러 셰이더 (9-tap 가우시안)
중간 텍스처 1
   ↓ 세로 블러 셰이더
중간 텍스처 2
   ↓ 본체 위에 블렌드
```

```glsl
// 가로 블러 (9-tap)
varying vec2 v_uv;
uniform sampler2D u_tex;
uniform float u_texelW;

void main() {
    vec4 sum = vec4(0.0);
    sum += texture2D(u_tex, v_uv + vec2(-4.0 * u_texelW, 0)) * 0.05;
    sum += texture2D(u_tex, v_uv + vec2(-3.0 * u_texelW, 0)) * 0.09;
    sum += texture2D(u_tex, v_uv + vec2(-2.0 * u_texelW, 0)) * 0.12;
    sum += texture2D(u_tex, v_uv + vec2(-1.0 * u_texelW, 0)) * 0.15;
    sum += texture2D(u_tex, v_uv + vec2( 0.0 * u_texelW, 0)) * 0.18;
    sum += texture2D(u_tex, v_uv + vec2( 1.0 * u_texelW, 0)) * 0.15;
    // ... 대칭
    gl_FragColor = sum;
}
```

**Core Animation (SwiftUI):**
```swift
UIVisualEffectView(effect: UIBlurEffect(style: .systemMaterial))
   ↓
시스템이 같은 다중 패스 블러를 적용
   ↓
앱은 셰이더를 직접 안 본다 — render server가 처리
```

Apple은 블러 스타일을 표준화해서 앱이 직접 만들 필요가 없게 했다. 그러나 GPU 안에서 일어나는 일은 같다.

### 3. 마스킹 — clipPath / clipShape

```
[ 원형 마스크 안에 이미지 ]

방법 A (스텐실 버퍼):
  Pass 1: 원형을 stencil buffer에 그림 (마스크)
  Pass 2: 이미지를 그리되 stencil이 통과된 픽셀만

방법 B (텍스처 마스크 + 셰이더):
  마스크 텍스처 생성 (원형 alpha)
  이미지 셰이더가 alpha를 마스크 텍스처에서 가져옴
```

Skia는 케이스에 따라 둘을 섞어 쓴다. clipRect는 보통 시저(scissor test) — GPU 하드웨어 직접 지원. clipPath는 stencil 혹은 마스크 텍스처.

### 4. 합성의 마지막 — Compositor가 묶는 패스

```
[ 화면 전체 합성 ]

레이어 1 (배경): 텍스처 A
레이어 2 (콘텐츠): 텍스처 B (반투명)
레이어 3 (헤더): 텍스처 C
   ↓
Compositor가 화면 프레임버퍼에 순서대로 그림
   ↓
각 레이어 그리기 = 한 쿼드 + 텍스처 + 블렌드
   ↓
최종 화면
```

**SwiftUI/Browser는 이 합성기가 강하다.** 레이어를 텍스처로 미리 만들어두고 합성만 매 프레임 — 효율적. **Flutter/Compose는 같은 명령을 매 프레임 다시 보내는 경우가 더 많다** — 단순하지만 잠재적으로 더 많은 작업.

### 5. 셰이더 캐시와 컴파일 jank

새 셰이더 조합이 처음 쓰일 때:
```
1. 런타임에 GLSL/MSL 코드 생성
2. 드라이버에 컴파일 요청 (수~수십 ms)
3. 첫 사용 직후에야 그릴 수 있음
```

이게 **첫 프레임 jank의 큰 원인**. 해결책:
- **Skia (Chrome/Flutter Ganesh):** SkSL 캐시 — 앱 종료 시 컴파일된 셰이더를 저장.
- **Impeller (Flutter):** 빌드 시점 사전 컴파일. 모든 셰이더가 이미 컴파일됨.
- **Core Animation:** OS가 미리 컴파일된 셰이더 풀 유지.
- **Compose:** Android의 GPU 셰이더 캐시 + RenderNode 재사용.

> **🔗 깊이 위임:** 가우시안 분해, IIR(infinite impulse response) 블러, KAWASE 블러, premultiplied vs straight alpha의 수학 — `gpu-graphics-deep-dive` "합성" 챕터.

---

## 💻 실전 실험

### Chrome — 셰이더 조합 보기

```
chrome://flags → "show paint rects"
chrome://gpu → 셰이더 캐시 통계
chrome://tracing → "skia" 카테고리 — 셰이더 컴파일 이벤트
```

### Flutter — Skia 셰이더 워밍업

```bash
# 1. 앱을 실행하며 셰이더 캐시 수집
flutter run --cache-sksl --purge-persistent-cache

# 2. 모든 화면 한 번씩 들어가서 셰이더 트리거
# 3. 캐시 추출
flutter screenshot --type=skia --observatory-uri=...

# 4. 다음 빌드에 포함
flutter build apk --bundle-sksl-path=cache.sksl
```

### SwiftUI — Instruments Time Profiler + Metal System Trace

블러가 들어간 화면을 캡처. Metal Trace에서 다중 패스가 보인다.

### Compose — Android GPU Profile

```
adb shell setprop debug.hwui.profile visual_bars
```
GPU 막대 그래프에 단계별 시간이 표시. 보라색이 블러/효과 패스 시간.

---

## 📊 측정

화면 하나 (반투명 카드 5개, 각각 그림자):

| 플랫폼 | 패스 수 | GPU 시간 | 메모리 대역폭 추정 |
|---|---|---|---|
| Chrome | 8~15 | 3~6ms | 400~800 MB/s |
| Compose | 6~12 | 2~5ms | 300~600 MB/s |
| SwiftUI | 5~10 (시스템 효과 활용) | 2~4ms | 300~500 MB/s |
| Flutter | 6~12 | 2~5ms | 300~600 MB/s |

**관찰:** SwiftUI가 작은 이유는 시스템 블러를 활용할 때 render server가 합성을 최적화하기 때문. **사용자 정의 블러는 비슷**.

블러 1개 vs 그림자 5개 비교:

| 효과 | GPU 시간 |
|---|---|
| 전체화면 가우시안 블러 1개 | 3~5ms |
| 작은 그림자 5개 | 1~2ms |

**큰 영역의 블러가 가장 비싸다.** 픽셀 수가 패스마다 들어가므로.

---

## 🤔 트레이드오프

| 차원 | 셰이더로 효과 | 미리 그린 텍스처 |
|---|---|---|
| **메모리** | 작음 | 큼 (텍스처) |
| **런타임 GPU** | 매 프레임 비쌈 | 합성만 |
| **유연성** | 런타임 파라미터 자유 | 정적 |
| **품질** | 픽셀 정확 | 스케일 시 흐림 |

| 차원 | 시스템 효과 (iOS UIBlurEffect) | 사용자 정의 효과 |
|---|---|---|
| **OS 통합** | 자동 다크모드, 접근성 | 직접 구현 |
| **성능** | OS 최적화 | 본인 책임 |
| **외관 일관성** | OS 표준 | 자유 |
| **이식성** | iOS 종속 | 자체 코드면 모든 OS |

---

## 📌 핵심 정리

1. **프래그먼트 셰이더 + 블렌드가 UI의 마무리.** 모든 시각 효과의 종착점.
2. **둥근 모서리·그림자·블러는 셰이더 다중 패스.** 메시가 아니라 픽셀 계산.
3. **블러는 비싸다.** 다운스케일 + 가로 + 세로 다중 패스, 대역폭 부담.
4. **셰이더 컴파일은 jank의 큰 원인.** 사전 컴파일/캐시가 답.
5. **SwiftUI는 시스템 효과로 절약**, 다른 플랫폼은 자체 셰이더 비용.

---

## 🤔 생각해볼 문제

**Q1.** 그림자를 "픽셀 정확 가우시안" 대신 "스프라이트 텍스처(미리 그린 그림자 이미지)"로 처리하면 어떤 트레이드오프가 생기나?

> **해설.** GPU 시간은 1 draw call로 줄어든다. 그러나 (1) 모서리 반지름·블러 양·색이 바뀌면 새 스프라이트 필요 — 유연성 손실. (2) 동적 크기 카드에는 9-slice 분할 필요. (3) 메모리에 그림자 텍스처 보유. 디자인이 정적이고 화면 카드가 많다면 스프라이트가 큰 이득. 디자인이 자주 변하면 셰이더가 낫다.

**Q2.** "전체화면 가우시안 블러"가 가장 비싼 효과인 이유를 메모리 대역폭으로 설명하라.

> **해설.** 1080p 화면 = 200만 픽셀. 4바이트(RGBA) = 8MB 한 장. 다중 패스 가우시안 = (가로 패스 R + W) + (세로 패스 R + W) = 약 4 × 8MB = 32MB 대역폭. 60fps면 **초당 약 1.9GB**. 모바일 GPU의 메모리 대역폭은 25~100GB/s — 한 효과가 2~8%를 잡아먹는다. 다른 일 다 합치면 빠듯. 그래서 작은 텍스처로 다운스케일해 패스를 진행한다.

**Q3.** 셰이더 컴파일 jank를 "정상 사용 중 0"으로 만드는 가장 안전한 전략은?

> **해설.** **앱 시작 시 워밍업.** 사용자에게 보이지 않는 1×1 픽셀 영역에 앱이 쓸 모든 셰이더 조합을 한 번씩 그려서 컴파일을 강제. 메모리/시간 비용은 시작 시 한 번만 발생, 이후 정상 사용에는 컴파일 없음. Flutter의 `--cache-sksl`, iOS의 시스템 셰이더 풀이 결국 같은 아이디어 — 다만 누가 언제 어떻게 워밍업을 하느냐만 다를 뿐.

---

<div align="center">

**[⬅️ 이전: 글리프 아틀라스](./04-text-glyph-atlas.md)** | **[다음: GPU 도달 경로 나란히 ➡️](./06-side-by-side.md)**

</div>
