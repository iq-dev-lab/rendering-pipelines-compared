# Browser 레이어 — 승격과 합성

---

## 🎯 핵심 질문

1. Browser에서 "레이어 승격(layer promotion)"은 정확히 무엇이며 어떻게 일어나는가?
2. `will-change`, `transform`, `opacity`가 왜 특별한 트리거가 되었는가?
3. 승격된 레이어가 메인 스레드를 건너뛴다는 말의 정확한 의미는?
4. 너무 많은 레이어 승격이 왜 오히려 해로운가?
5. 다른 플랫폼과 비교했을 때 Browser 합성기의 특수성은 무엇인가?

---

## 🔍 왜 이게 존재하는가

Chrome/Safari/Firefox의 합성기는 **별도 스레드**(Chrome의 경우 Compositor Thread, 또는 GPU 프로세스의 일부)에서 동작한다. 이 합성기에 일을 시키려면 페인트 결과가 **별도의 레이어**로 분리되어 있어야 한다.

기본적으로 모든 DOM은 하나의 큰 페인트 그룹에 그려진다. 작은 div 하나가 움직인다고 전체 페이지를 다시 페인트할 수는 없다. 그래서 브라우저는 일부 요소를 **별도 GPU 텍스처**로 분리해 둔다. 이걸 "레이어 승격(layer promotion)"이라고 한다.

승격된 요소:
- 자기 자신의 비트맵을 GPU 텍스처로 가진다.
- 메인 스레드 페인트와 독립적으로 합성기가 transform/opacity를 변경할 수 있다.
- 그 결과 메인 스레드가 바빠도 60fps 애니메이션이 가능하다.

이건 Browser-rendering deep dive 레포의 핵심 주제다. 여기서는 4플랫폼 비교 관점에서 요약한다.

> 자세한 메커니즘은 [browser-rendering-deep-dive](https://github.com/your-org/browser-rendering-deep-dive)의 Compositor 챕터 참조.

---

## 😱 흔한 오해

### Before: "will-change: transform을 모든 곳에 쓰면 빠르다"

오히려 느려질 수 있다. 모든 요소가 자기 GPU 텍스처를 가지면:
- VRAM이 폭증한다 (1080p 전체 화면 텍스처 ≈ 8MB)
- 합성기가 매 프레임 더 많은 텍스처를 다뤄야 한다
- 텍스트 sub-pixel rendering이 깨질 수 있다 (별도 layer는 sub-pixel 정렬이 불가능)

### Before: "GPU 가속을 켜면 모든 게 빨라진다"

GPU 가속은 합성 단계에 한정된다. 페인트(텍스트 셰이핑, path 래스터화)는 여전히 CPU에서 일어난다 (Skia 기본). GPU 가속이 도움 안 되는 작업도 많다.

---

## ✨ 올바른 이해

### After: 레이어 승격 = "이 요소를 합성기 전용으로 분리"

```
승격 전:
[페이지 전체가 하나의 텍스처]
  → header, content, sidebar 모두 같이 페인트
  → 어느 하나 변경 = 전체 영역 invalidation

승격 후:
[Layer A: 본문]
[Layer B: 승격된 sidebar]
[Layer C: 승격된 헤더]
  → sidebar의 transform 변경 = Layer B의 위치만 GPU에서 갱신
  → 페인트 0회
```

### After: `will-change`는 "힌트"이지 강제가 아니다

`will-change: transform`은 브라우저에게 "곧 transform이 바뀔 것"을 미리 알려준다. 브라우저는 이를 보고:
1. 해당 요소를 별도 레이어로 만든다 (페인트 캐시).
2. 합성기에 미리 전달한다.
3. 실제 변경 시 즉시 합성기 단독 처리.

힌트 없이 transform이 갑자기 시작되면 **첫 프레임에 레이어 승격 비용**(페인트 + 텍스처 업로드)이 발생해 jank가 보인다.

---

## 🔬 내부 동작 원리

### 1. 레이어 승격 트리거

| 트리거 | 이유 |
|--------|------|
| `transform: translateZ(0)` 또는 3D transform | GPU 변환 행렬 필요 → 별도 레이어 |
| `will-change: transform` 또는 `opacity` | 명시적 힌트 |
| `position: fixed` | 스크롤 시 위치 고정 → 합성기가 처리 |
| `<video>`, `<canvas>` | 자체 GPU 텍스처 |
| `filter`, `backdrop-filter` | GPU 셰이더 필요 |
| `mix-blend-mode` | 별도 페인트 결과 필요 |
| `overflow: scroll` (일부) | 합성기 스크롤 활성화 |

### 2. 승격 후의 합성기 단독 처리

```css
.movable {
  will-change: transform;
  transition: transform 1s;
}
.movable.active {
  transform: translateX(300px);
}
```

```
JS에서 classList.add("active") 호출
  ↓
Style 계산: transform: translateX(300px) (메인 스레드)
  ↓
Composite Update: 합성기에 새 transform 값 전달 (메인 스레드, 매우 짧음)
  ↓
[메인 스레드 끝]
  ↓
합성기 스레드: 매 vsync마다 transform 보간 → GPU 명령 → 디스플레이
  ↑
  매 프레임 메인 스레드 개입 없음
```

여기서 핵심은 **레이아웃과 페인트가 단 한 번도 호출되지 않는다**는 점이다. transform 값만 변경되는 transition을 위해 브라우저는 "Composite-only update" 경로를 만들어 두었다.

### 3. 합성기 단독으로 처리 가능한 CSS 속성

| 속성 | 합성기 단독? | 비고 |
|------|------------|------|
| `transform` | O | translate/scale/rotate 모두 |
| `opacity` | O | 0~1 보간 |
| `filter` | △ | 일부만, blur는 비쌈 |
| `clip-path` | △ | 모양에 따라 |
| `width`/`height` | X | 레이아웃 재계산 |
| `top`/`left` | X | 레이아웃 |
| `background-color` | X | 페인트 재계산 |
| `box-shadow` | X | 페인트 + 블러 |

### 4. Chrome의 Compositor Thread vs 다른 플랫폼

```
Chrome 아키텍처:
┌─────────────────────────────────────────────┐
│ Renderer Process                            │
│  ┌──────────────┐    ┌────────────────────┐ │
│  │ Main Thread  │ ─→ │ Compositor Thread  │ │
│  │ (Blink, V8)  │    │ (cc::LayerTreeHost)│ │
│  └──────────────┘    └─────────┬──────────┘ │
└─────────────────────────────────┼───────────┘
                                  │ IPC
                                  ▼
                       ┌────────────────────┐
                       │ GPU Process        │
                       │ (Display Compositor│
                       │  + GPU driver)     │
                       └────────────────────┘
```

- Compositor Thread는 layer tree를 받아 viewport 변환을 적용하고 GPU process로 보낸다.
- GPU process가 실제 OpenGL/Vulkan/Metal 명령을 실행한다.
- 보안 격리 때문에 분리되어 있지만 합성기 자체는 Compositor Thread다.

비교:
- **iOS**: Render Server라는 별도 프로세스 — Chrome의 GPU process와 유사한 격리
- **Compose**: RenderThread (같은 프로세스 별도 스레드)
- **Flutter**: Raster Thread (같은 프로세스 별도 스레드)

### 5. 레이어 트리의 commit

```
메인 스레드:
  paint complete → cc::LayerTreeHost::Commit() 호출
     ↓ (스레드 동기화)
Compositor Thread:
  cc::LayerTreeHostImpl::ActivateSyncTree() 
     ↓
  매 vsync: DrawAndSwap()
```

commit은 메인 스레드를 짧게 멈춘다(보통 1ms 이하). 이후 메인 스레드는 자유롭게 다음 작업을 한다.

---

## 💻 실전 실험

### 실험 1: 레이어 시각화

Chrome DevTools → Rendering → **Layer borders** 켜기. 노란 테두리가 승격된 레이어다.

```html
<div class="card">평범한 카드</div>
<div class="card" style="will-change: transform">승격된 카드</div>
```

두 번째 카드만 노란 테두리가 보인다.

### 실험 2: Performance 패널로 합성 비용 확인

DevTools Performance에서 transform 애니메이션을 기록하면:
- 보라색(Layout): 거의 없음
- 녹색(Paint): 첫 프레임만
- 파란색(Composite): 매 프레임

`left` 애니메이션으로 바꾸면 Layout과 Paint가 매 프레임 나타난다.

### 실험 3: will-change 남용의 비용

```html
<!-- 1000개 요소에 will-change -->
<div style="will-change: transform"></div>
... × 1000
```

GPU 메모리 사용량과 합성 시간을 비교하면 will-change가 무료가 아님을 확인할 수 있다. DevTools Memory → JS heap이 아닌 GPU memory를 보자.

---

## 📊 측정

| 시나리오 | Layout/프레임 | Paint/프레임 | Composite/프레임 | 총 |
|---------|--------------|-------------|-----------------|-----|
| `left` 애니메이션 | 3.2ms | 2.5ms | 0.4ms | 6.1ms |
| `transform` (승격 X) | 0ms | 1.8ms | 0.5ms | 2.3ms |
| `transform` + will-change | 0ms | 0ms (이후) | 0.5ms | 0.5ms |
| 메인 스레드 블록 중 transform | — | — | 0.5ms | 60fps 유지 |
| 메인 스레드 블록 중 left | — | — | — | 정지 |

`transform` + `will-change`가 압도적으로 효율적이다.

---

## 🤔 트레이드오프

- **승격의 메모리 비용**: 각 레이어는 자기 비트맵이 있다. 1080p 화면 가득한 레이어 = 약 8MB. 모바일에서 10개 = 80MB의 GPU 메모리.
- **텍스트 렌더링 품질**: 승격된 레이어는 sub-pixel 정렬이 깨질 수 있어 텍스트가 흐릿할 수 있다. `transform: translateZ(0.001px)` 같은 트릭 사용.
- **명시성의 책임**: iOS는 자동이지만 Browser는 개발자가 will-change를 명시해야 한다. 잊으면 jank, 남용하면 메모리 문제.

---

## 📌 핵심 정리

1. Browser 합성은 "레이어 승격"을 통해 메인 스레드를 건너뛴다.
2. `transform`, `opacity`, `will-change`가 가장 흔한 승격 트리거다.
3. 승격된 요소의 transform/opacity 애니메이션은 메인 스레드 부담 없이 60fps로 동작한다.
4. 승격은 GPU 메모리를 쓰므로 남용하면 역효과.
5. Chrome의 Compositor Thread는 별도 스레드이지만 GPU process와 추가 IPC가 있다.

---

## 🤔 생각해볼 문제

**Q1.** 다음 CSS 중 어떤 게 레이어 승격을 일으키지 않는가? `transform: translateY(10px)`, `top: 10px`, `opacity: 0.5`, `will-change: transform`.

해설: `top: 10px`은 레이아웃 속성이라 승격을 일으키지 않는다. transform/opacity/will-change는 모두 승격 후보.

**Q2.** 왜 Chrome은 모든 요소를 자동 승격하지 않는가?

해설: GPU 메모리 비용, 텍스트 렌더링 품질, 합성기의 처리 부하 때문이다. iOS는 layer 단위가 명시적이라 자동이 가능하지만, Browser는 모든 DOM이 layer가 아니다. 개발자가 힌트를 줘야 한다.

**Q3.** `transform: translateZ(0)` 트릭은 왜 작동했는가?

해설: 3D transform은 GPU 변환 행렬이 필요해서 브라우저가 강제로 별도 레이어로 만든다. translateZ(0)은 시각적 효과 없이 이 조건만 충족시키는 트릭이었다. 지금은 `will-change: transform`이 의도를 더 명확히 표현해 권장.

---

<div align="center">

**[⬅️ 이전: 합성](./02-composite.md)** | **[다음: Core Animation ➡️](./04-core-animation.md)**

</div>
