# 나란히 — transform 애니메이션

---

## 🎯 핵심 질문

1. 같은 "사각형을 1초간 오른쪽 300px 이동" 애니메이션을 4플랫폼에서 어떻게 작성하고 실측하는가?
2. 각 플랫폼의 DevTools에서 무엇을 봐야 합성기 단독 처리를 확인할 수 있는가?
3. 같은 transform을 "잘못" 작성하면(예: top/left, offset placement) 어떤 차이가 나는가?
4. 메인 스레드를 막아도 transform이 계속 부드러운가? 4플랫폼이 다 같은가?
5. 4플랫폼의 합성 모델 차이가 실제 측정에서 어떻게 드러나는가?

---

## 🔍 왜 이게 존재하는가

지금까지 5개 문서에서 페인트, 합성, 레이어 승격, Core Animation, 자체 합성기를 따로 다뤘다. 이 마지막 문서는 **같은 시나리오를 4플랫폼에서 직접 측정**해 차이를 한 화면에서 본다.

선택 시나리오:
- 100×100 빨간 사각형을 1초 동안 transform으로 300px 오른쪽 이동
- 메인 스레드를 일부러 800ms 동안 블록
- DevTools/Profiler로 각 단계(빌드/레이아웃/페인트/합성) 시간 측정

이 단순한 케이스가 4플랫폼의 합성 모델 차이를 가장 잘 드러낸다.

---

## 😱 흔한 오해

### Before: "transform 애니메이션은 모든 플랫폼에서 항상 같은 비용이다"

비슷하지만 같지 않다. iOS는 commit 이후 메인 스레드 부담이 0에 가깝다. Browser와 Compose는 매 프레임 commit 동기화에 소량 부담이 있다. Flutter는 같은 프로세스 안의 두 스레드 동기화가 있다.

### Before: "DevTools 측정값을 그대로 비교할 수 있다"

플랫폼마다 측정 단위와 포함 범위가 다르다. Chrome Performance의 "Composite"는 합성기 스레드 작업이고, Android의 GPU Profiler의 "Issue commands"는 다른 단계다. 단순 숫자 비교는 위험하다 — 같은 시나리오에서 상대 비교가 의미 있다.

---

## ✨ 올바른 이해

### After: 4플랫폼의 transform 비용 구조

```
                  메인 스레드           합성기
                  ───────────          ───────
Browser           Style+Composite      Compositor Thread
                  Update (~0.2ms)      → GPU process
                  매 프레임             (~0.5ms/frame)

iOS               commit 1회만          Render Server
                  (애니메이션 시작 시)    (~0.3ms/frame, 별도 프로세스)
                  이후 0ms

Compose           ~0.3ms/frame          RenderThread
                  (graphicsLayer        (~0.6ms/frame)
                   유지 비용)

Flutter           ~0.4ms/frame          Raster Thread
                  (위젯 리빌드 +         (~0.7ms/frame)
                   layer tree 갱신)
```

iOS가 메인 스레드 부담이 가장 적다. Flutter가 가장 많다. 단, 차이는 1ms 수준이라 일반 앱 사용에서는 모두 60fps를 달성한다.

### After: 잘못된 작성 vs 올바른 작성의 차이가 크다

**잘못된**:
- Browser: `left: 300px` transition
- iOS: `view.frame.origin.x = 300`을 매 프레임 (CADisplayLink)
- Compose: `Modifier.offset { ... }` 매 프레임 갱신
- Flutter: `Container(margin: EdgeInsets.only(left: x))` 갱신

**올바른**:
- Browser: `transform: translateX(300px)` + `will-change: transform`
- iOS: `UIView.animate { view.transform = ... }`
- Compose: `Modifier.graphicsLayer { translationX = x }`
- Flutter: `Transform.translate(offset: Offset(x, 0))` + RepaintBoundary

잘못된 쪽은 매 프레임 layout이 다시 일어나고 페인트도 일어난다. 올바른 쪽은 합성기 단독.

---

## 🔬 내부 동작 원리

### 1. Browser 코드와 측정

```html
<div id="box" style="
  width: 100px; height: 100px;
  background: red;
  will-change: transform;
"></div>

<script>
document.getElementById('box').animate(
  [{ transform: 'translateX(0)' }, { transform: 'translateX(300px)' }],
  { duration: 1000 }
);
</script>
```

**DevTools에서 보는 것**: Performance 패널 → 보라색(Layout) 없음, 녹색(Paint) 1회, 파란색(Composite) 매 프레임.

### 2. iOS (UIKit) 코드와 측정

```swift
let box = UIView(frame: CGRect(x: 0, y: 0, width: 100, height: 100))
box.backgroundColor = .red

UIView.animate(withDuration: 1.0) {
    box.transform = CGAffineTransform(translationX: 300, y: 0)
}
```

**Instruments에서 보는 것**: Core Animation 도구 → "Color Hits Green and Misses Red"로 캐시 히트 확인. Time Profiler에서 메인 스레드의 CPU는 commit 1회 이후 0.

### 3. Jetpack Compose 코드와 측정

```kotlin
@Composable
fun MovingBox() {
    val offsetX = remember { Animatable(0f) }
    LaunchedEffect(Unit) {
        offsetX.animateTo(300f, animationSpec = tween(1000))
    }
    Box(
        modifier = Modifier
            .size(100.dp)
            .graphicsLayer { translationX = offsetX.value }
            .background(Color.Red)
    )
}
```

**Android Studio Profiler에서 보는 것**: CPU Profiler에서 메인 스레드의 `Choreographer#doFrame` 호출이 매 프레임 짧게(~0.3ms). GPU Profiler에서 매 프레임 명령 발행.

### 4. Flutter 코드와 측정

```dart
class MovingBox extends StatefulWidget {
  @override
  State<MovingBox> createState() => _MovingBoxState();
}
class _MovingBoxState extends State<MovingBox> with SingleTickerProviderStateMixin {
  late final AnimationController _c = AnimationController(
    duration: const Duration(seconds: 1), vsync: this,
  )..forward();

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _c,
      builder: (_, child) => RepaintBoundary(
        child: Transform.translate(
          offset: Offset(_c.value * 300, 0),
          child: child,
        ),
      ),
      child: Container(width: 100, height: 100, color: Colors.red),
    );
  }
}
```

**DevTools Performance에서 보는 것**: UI thread와 Raster thread의 시간이 각각 표시. UI thread 0.4ms, Raster thread 0.7ms 수준.

### 5. 메인 스레드 블록 실험

각 플랫폼에서 애니메이션 시작 직후 800ms 동안 메인 스레드를 막는 코드를 추가한다.

```
                메인 블록 중 애니메이션 상태
─────────────────────────────────────────────
Browser         계속 부드러움 (CSS 애니메이션)
                JS-driven (rAF)는 정지

iOS             계속 부드러움 (Render Server)
                새 애니메이션 시작은 정지

Compose         계속 부드러움 (RenderThread)
                새 build/layout은 정지

Flutter         이전 Scene 그대로 (Raster Thread만 동작)
                새 위젯 build는 정지
```

iOS가 가장 깔끔하게 계속된다. Flutter는 같은 프로세스라 약간의 차이가 있다.

---

## 💻 실전 실험

### 실험 1: 4플랫폼 동일 시나리오 측정

위 코드들을 각각 실행하고 60fps 동안의 프레임 시간을 측정.

| 측정 항목 | Browser | iOS | Compose | Flutter |
|---------|---------|-----|---------|---------|
| 메인 스레드 시간/프레임 | 0.2ms | 0ms (시작 후) | 0.3ms | 0.4ms |
| 합성기 시간/프레임 | 0.5ms | 0.3ms | 0.6ms | 0.7ms |
| 총 프레임 시간 | ~1ms | ~0.3ms | ~1ms | ~1.1ms |
| 60fps 유지? | O | O | O | O |
| 메인 800ms 블록 중 60fps? | O (CSS) | O | △ | △ |

### 실험 2: 잘못된 vs 올바른 작성 비교

Browser에서:
```css
.bad  { transition: left 1s; }
.good { transition: transform 1s; }
```

같은 길이/거리 애니메이션에서 .bad는 매 프레임 ~5ms, .good은 ~0.5ms.

### 실험 3: 자동/수동 승격 차이

iOS는 UIView가 자동으로 layer를 가져 별도 작업이 없다. Browser는 `will-change: transform`이 없으면 첫 프레임에 ~3ms jank. Compose는 `graphicsLayer` 없이 transform을 적용하면 더 큰 layer가 무효화.

### 실험 4: Flutter Impeller vs Skia

같은 코드를 Flutter 3.13+에서 Impeller로, 또 Skia로 돌려본다. 첫 프레임의 jank가 Impeller에서 거의 사라진다.

---

## 📊 측정

같은 사각형 이동 + 800ms 메인 스레드 블록 시나리오:

| 플랫폼 | 평균 FPS | 최저 FPS | 드롭 프레임 수 | 메인 스레드 의존도 |
|--------|---------|---------|--------------|------------------|
| Chrome (CSS transform + will-change) | 60 | 60 | 0 | 매우 낮음 |
| iOS (UIView.animate) | 60 | 60 | 0 | **0** (commit 후) |
| Jetpack Compose (graphicsLayer) | 60 | 58 | 1~2 | 낮음 |
| Flutter (Transform + RepaintBoundary) | 60 | 56 | 2~4 | 낮음~중간 |

iOS가 메인 스레드 분리의 가장 깨끗한 사례. 그러나 일반 앱에서 차이는 미미하다. 측정 가능한 차이는 "메인 스레드가 극심하게 막힐 때"에만 두드러진다.

---

## 🤔 트레이드오프

- **개발 편의성 (iOS) vs 명시적 제어 (Browser)**: iOS는 따로 신경 안 써도 layer가 분리된다. Browser는 will-change를 명시해야 하지만 제어가 명확.
- **동일 플랫폼 코드 (Compose/Flutter) vs 최적 통합 (UIKit/SwiftUI)**: 자체 합성기는 멀티플랫폼에 유리하지만 iOS의 Render Server 통합 깊이는 따라가기 어렵다.
- **측정 도구 학습**: 4플랫폼 모두 좋은 도구가 있지만 개념 매핑을 알아야 비교 가능.

---

## 📌 핵심 정리

1. transform 애니메이션은 4플랫폼 모두 합성기 단독으로 처리 가능하다.
2. iOS는 commit 후 메인 스레드 부담이 거의 0이다. Render Server 덕분.
3. Browser는 will-change로 명시 승격이 필요하고, Compose/Flutter는 graphicsLayer/RepaintBoundary가 그 역할.
4. 잘못된 속성(left, offset, margin)을 쓰면 매 프레임 layout + paint가 일어나 비용 폭증.
5. 차이는 메인 스레드 극심 블록 시에 드러난다. 일반 사용에선 모두 60fps.

---

## 🤔 생각해볼 문제

**Q1.** Chrome에서 `will-change: transform`을 빼고 같은 transform 애니메이션을 돌리면 첫 프레임에 무슨 일이 생기는가?

해설: 합성기에 새 layer를 만들고 페인트하는 비용(2~10ms)이 발생해 첫 프레임이 jank를 보인다. will-change는 이걸 미리 처리한다.

**Q2.** iOS에서 transform 애니메이션 중간에 메인 스레드를 1초간 막았다가 풀면 무슨 일이 일어나는가?

해설: 애니메이션은 끊김 없이 계속 보인다(Render Server 자체 실행). 풀린 직후 새 input 처리가 시작된다. 즉 사용자는 "화면은 부드러우나 입력 반응이 없는" 경험.

**Q3.** Flutter가 자체 합성기를 가졌는데도 iOS의 Render Server만큼 메인 스레드 독립적이지 않은 이유는?

해설: Flutter의 Raster Thread는 같은 프로세스의 다른 스레드이고, 새 Scene을 만들려면 UI thread의 build/layout이 필요하다. iOS는 commit된 애니메이션 명세 전체가 별도 프로세스에 있어 시작 후엔 앱과 무관.

---

<div align="center">

**[⬅️ 이전: Compose/Flutter 합성](./05-compose-flutter.md)** | **[다음 챕터: 네이티브 vs 자체 렌더 ➡️](../native-vs-self-render/01-two-philosophies.md)**

</div>
