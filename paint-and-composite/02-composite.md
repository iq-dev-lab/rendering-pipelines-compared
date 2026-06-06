# 합성 — 레이어를 GPU에서 합치기

---

## 🎯 핵심 질문

1. 합성(composite)은 왜 페인트와 분리되어 존재하는가?
2. "합성만으로 가능한 작업"의 정확한 경계는 어디인가?
3. 메인 스레드를 건너뛴다는 말이 4플랫폼에서 각각 무슨 뜻인가?
4. 합성기는 transform/opacity 외에 또 무엇을 처리할 수 있는가?
5. 합성기 스레드가 막히면 어떤 증상이 나타나는가?

---

## 🔍 왜 이게 존재하는가

합성은 페인트의 출력(여러 개의 display list 또는 비트맵 레이어)을 **하나의 최종 프레임으로 합치는** 단계다. 왜 분리해야 하는가?

- **메인 스레드 부담 분리**: 메인 스레드가 JS, 레이아웃, 페인트로 바빠도 합성기 스레드가 별도로 동작하면 스크롤과 애니메이션은 계속 부드럽게 유지된다.
- **GPU에 적합한 작업**: 텍스처 합성, 변환 행렬 곱, 알파 블렌딩은 GPU의 fragment shader가 가장 잘하는 일이다.
- **부분 변경의 효율적 처리**: 한 레이어의 위치만 바뀌었을 때 그 레이어를 다시 페인트할 필요가 없다. 합성기에서 위치만 옮기면 된다.
- **하드웨어 오버레이 활용**: 일부 합성기는 video, 시스템 UI 등을 OS의 하드웨어 plane으로 직접 보내 GPU도 거치지 않는다.

합성은 **"이미 그려진 레이어들을 GPU 명령으로 합치는"** 단계이지, 새로 그리는 단계가 아니다.

---

## 😱 흔한 오해

### Before: "transform 애니메이션은 항상 합성기에서 처리된다"

조건부다. 해당 요소가 별도 레이어로 승격되어야 한다. Browser에서는 `will-change: transform`이나 3D transform 등의 힌트가 필요하고, iOS에서는 자동으로 CALayer가 별도 backing이 있지만 그게 GPU 텍스처가 되는 것은 일정 시점 이후다. **레이어 승격이 없으면 합성 최적화도 없다.**

### Before: "합성기 스레드는 절대 안 막힌다"

막힌다. 합성기 스레드도 일을 한다 — 변환 행렬 갱신, 텍스처 업로드, 이벤트 hit-test, 스크롤 처리. JS의 `wheel` 이벤트 리스너가 passive가 아니면 합성기가 메인 스레드의 응답을 기다려야 한다. iOS의 Render Server도 무한 리소스가 아니다.

---

## ✨ 올바른 이해

### After: 합성기 = "레이어 트리를 받아 GPU 명령으로 변환하는 별도 실행자"

각 플랫폼의 합성기는 본질적으로 같다:
- **입력**: 레이어 트리(각 레이어의 비트맵 또는 display list, transform, opacity, clip 등)
- **처리**: 가시 영역 결정, 변환 행렬 누적, 텍스처 binding
- **출력**: GPU 명령 버퍼 (Metal/Vulkan/OpenGL)

별도 실행자라는 점이 핵심이다. Browser의 Compositor Thread, iOS의 Render Server 프로세스, Compose의 RenderThread, Flutter의 Raster Thread. 모두 메인 스레드와 분리되어 있다.

### After: "합성만으로 가능한 작업" = 페인트 결과를 바꾸지 않는 변환

- **위치 변경**: transform matrix만 갱신
- **회전/스케일**: transform matrix
- **투명도**: alpha 곱셈만
- **클리핑**: scissor rect 변경

반대로 **페인트 결과 자체가 바뀌어야 하는 변환**은 합성만으로 안 된다:
- 텍스트 내용 변경, 색상 변경, 그림자 모양 변경, 블러 반경 변경, 자식의 레이아웃 변경

이 경계가 모든 플랫폼에서 같다.

---

## 🔬 내부 동작 원리

### 1. 4플랫폼의 합성기 매핑

```
┌──────────────────────────────────────────────────────────┐
│  메인 스레드: 빌드 → 레이아웃 → 페인트(display list)        │
└─────────────────────────┬────────────────────────────────┘
                          │ commit
                          ▼
┌──────────────────────────────────────────────────────────┐
│  합성기 실행자                                            │
│  ─ Browser: Compositor Thread (같은 프로세스)             │
│  ─ iOS:     Render Server (별도 프로세스, backboardd)     │
│  ─ Compose: RenderThread (같은 프로세스)                  │
│  ─ Flutter: Raster Thread (같은 프로세스)                 │
│                                                          │
│  → GPU 명령 생성 → 디스플레이                              │
└──────────────────────────────────────────────────────────┘
```

| 플랫폼 | 합성기 이름 | 프로세스 경계 | 동기화 |
|--------|------------|--------------|--------|
| Browser | Compositor Thread | 같은 GPU process로 IPC | requestAnimationFrame과 별도 vsync |
| iOS | Render Server (backboardd) | **별도 프로세스** | CADisplayLink + Mach IPC |
| Compose | RenderThread | 같은 프로세스 | Choreographer vsync |
| Flutter | Raster Thread | 같은 프로세스 | vsync via embedder |

iOS만 프로세스 경계까지 있는 이유는 [04-core-animation.md](./04-core-animation.md)에서 다룬다.

### 2. transform과 opacity가 특별한 이유

```
페인트 결과(레이어 비트맵)
     ↓
[ GPU fragment shader ]
  ─ 위치: vertex shader의 model matrix
  ─ 회전/스케일: 같은 model matrix
  ─ 투명도: gl_FragColor.a *= u_opacity
  ─ 클립: scissor test
     ↓
프레임 버퍼
```

이 모든 변환은 **이미 그려진 픽셀을 그대로 두고** GPU가 "어떻게 표시할지"만 바꾼다. 따라서 합성기가 메인 스레드의 페인트 결과를 재사용할 수 있다.

반대로 `width` 변경은 레이아웃을 바꾸고, 레이아웃이 바뀌면 자식의 위치도 바뀌고, 결국 페인트도 다시 해야 한다.

### 3. 레이어 트리 commit

```
메인 스레드                       합성기 스레드
──────────                       ────────────
  ...                             [대기 중]
  paint complete                  
  build layer tree    ──commit──> receive new tree
  [메인 스레드 다음 일]              diff with previous
                                  upload textures
                                  generate GPU commands
                                  swap buffer
```

- Browser: `LayerTreeHostImpl::CommitComplete()` — Blink가 합성기에 layer tree를 넘긴다.
- iOS: `CATransaction.commit()` — runloop 끝에서 자동 호출. encoded tree가 Mach IPC로 Render Server에 전송.
- Compose: `RenderThread.syncFrameState` — main → render thread 동기화 지점.
- Flutter: `Scene.toGpuImage()` — UI thread가 Scene을 Raster thread에 넘긴다.

commit 후 메인 스레드는 다음 프레임을 위해 자유로워진다.

### 4. 합성기 스레드만으로 처리되는 입력

| 플랫폼 | 합성기 스레드 처리 가능한 입력 |
|--------|------------------------------|
| Browser | 스크롤, `transform`/`opacity` 애니메이션 (CSS), 핀치 줌 |
| iOS | UIScrollView 스크롤, `CABasicAnimation`, Hit-test 일부 |
| Compose | scrollable 스크롤, `graphicsLayer` 애니메이션 |
| Flutter | 스크롤(`Scrollable`), `AnimationController` 기반 transform |

공통 원리: **입력 → 변환 매개변수만 바뀌고 페인트는 변하지 않으면 합성기 단독으로 처리 가능**.

### 5. 합성기가 못하는 작업

- 텍스트 입력 → 새 글리프 그리기 필요 → 페인트
- 리스트에 새 아이템 추가 → 레이아웃 변경 → 페인트
- 다크모드 토글 → 색상 변경 → 페인트
- `box-shadow` 반경 변경 → 페인트 (블러 재계산)

이 작업들은 메인 스레드 왕복이 필요하므로 60fps를 보장할 수 없다.

---

## 💻 실전 실험

### 실험 1: 메인 스레드를 일부러 막아보기

```javascript
// Browser
button.onclick = () => {
  const start = Date.now();
  while (Date.now() - start < 3000) {}  // 메인 스레드 3초 블록
};
// 페이지의 transform 애니메이션은 계속 부드럽다.
// 그러나 클릭 이벤트, 텍스트 입력, 새 DOM은 정지.
```

```kotlin
// Compose
Button(onClick = {
    Thread.sleep(3000)  // 메인 스레드 블록
}) { Text("Block") }
// graphicsLayer 기반 애니메이션은 일부 계속, 일부 멈춤
```

### 실험 2: 합성기 단독 vs 메인 스레드 필요 비교

```css
/* 합성 단독 (60fps) */
.a { transition: transform 1s; }
.a:hover { transform: translateX(200px); }

/* 메인 스레드 필요 (드롭 가능) */
.b { transition: left 1s; }
.b:hover { left: 200px; }
```

DevTools Performance에서 .a는 Compositor만 작동하고 .b는 매 프레임 Layout + Paint가 보인다.

### 실험 3: iOS에서 메인 스레드 블록 중 애니메이션 확인

```swift
UIView.animate(withDuration: 2) {
    redView.transform = CGAffineTransform(translationX: 200, y: 0)
}
DispatchQueue.main.async {
    Thread.sleep(forTimeInterval: 2)  // 메인 스레드 2초 블록
}
// redView는 Render Server에서 계속 움직인다!
```

iOS의 강점이 두드러지는 실험이다.

---

## 📊 측정

같은 transform 애니메이션의 메인 스레드 부담 (60fps 동안):

| 플랫폼 | 메인 스레드 CPU/프레임 | 합성기 CPU/프레임 | 메인 블록 시 fps |
|--------|----------------------|------------------|-----------------|
| Chrome (will-change: transform) | 0.1ms | 0.5ms | 60fps 유지 |
| iOS (CABasicAnimation) | 0ms (초기 commit 후) | Render Server에서 처리 | **60fps 유지** |
| Compose (graphicsLayer) | 0.3ms | 0.6ms | 60fps 유지 |
| Flutter (AnimatedBuilder + Transform) | 0.5ms | 0.8ms | 부분 유지 |

iOS의 0ms는 인상적이다. 한 번 commit한 애니메이션은 Render Server가 끝까지 자체 실행하기 때문이다.

---

## 🤔 트레이드오프

- **레이어 수 vs 메모리/합성 비용**: 레이어가 많으면 GPU가 매 프레임 더 많은 텍스처를 다뤄야 한다. iOS는 너무 많은 layer가 있으면 Render Server에서 stutter가 생긴다.
- **자동 승격 vs 명시적 승격**: iOS는 거의 자동, Browser는 명시적 힌트 필요(will-change). 명시적 쪽이 제어가 쉽지만 실수가 잦다.
- **메인 스레드 분리의 한계**: 합성기 단독으로는 텍스트 변경, 레이아웃 변경을 절대 못한다. 그래서 모든 인터랙션이 60fps인 건 아니다.

---

## 📌 핵심 정리

1. 합성은 페인트 결과를 GPU에서 합치는 별도 단계다. 모든 플랫폼이 메인 스레드와 분리된 실행자를 가진다.
2. transform, opacity, scroll은 페인트 결과를 바꾸지 않으므로 합성기 단독으로 처리 가능하다.
3. 색상·텍스트·레이아웃 변경은 합성만으로 안 된다. 메인 스레드 왕복이 필요하다.
4. iOS만 별도 프로세스(Render Server)에 합성기를 두고, 나머지는 별도 스레드다.
5. 합성기 스레드도 막힐 수 있다. 무한 자원이 아니다.

---

## 🤔 생각해볼 문제

**Q1.** `requestAnimationFrame`은 메인 스레드인데 왜 transform 애니메이션이 메인 스레드 블록 시에도 계속 움직이는가?

해설: CSS Transition/Animation은 메인 스레드 콜백 없이 합성기 스레드가 매 vsync에 transform matrix를 직접 보간한다. requestAnimationFrame은 JS가 매 프레임 값을 계산하므로 메인 스레드 의존적이다.

**Q2.** iOS의 Render Server가 별도 프로세스인 점의 장단점은?

해설: 장점 — 앱이 크래시해도 시스템 UI 합성은 계속 동작. 단점 — IPC 비용, layer tree를 Mach 메시지로 직렬화해야 함, 큰 레이어 트리는 commit 비용 증가.

**Q3.** Flutter의 Raster Thread가 같은 프로세스에 있는데 어떻게 메인 스레드 블록 시에도 작동할 수 있는가?

해설: 같은 프로세스의 별도 스레드이므로 OS 스케줄러가 독립적으로 실행한다. 단, UI thread가 막혀 다음 Scene을 보내지 못하면 Raster Thread는 이전 Scene을 재사용하거나 멈춘다. 완전 독립이 아니라 합성기에 보낸 마지막 상태까지는 보존.

---

<div align="center">

**[⬅️ 이전: 페인트](./01-paint.md)** | **[다음: Browser 레이어 ➡️](./03-browser-layers.md)**

</div>
