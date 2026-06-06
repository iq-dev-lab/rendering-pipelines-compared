# iOS Core Animation — 별도 Render Server

---

## 🎯 핵심 질문

1. iOS의 Render Server는 무엇이며 왜 별도 프로세스인가?
2. CALayer 트리가 commit되어 Render Server로 넘어가는 정확한 시점은 언제인가?
3. 왜 iOS는 메인 스레드가 막혀도 애니메이션이 부드러운가?
4. UIView와 CALayer는 어떻게 다르고, 왜 layer 기반인가?
5. 다른 플랫폼의 합성기와 결정적으로 무엇이 다른가?

---

## 🔍 왜 이게 존재하는가

iOS의 합성 모델은 다른 플랫폼과 한 가지 결정적 차이가 있다. **합성기가 앱과 다른 프로세스에서 동작**한다. Render Server(예전 이름 `backboardd`, 현재 `RenderServer` 안에서 동작)라는 시스템 프로세스가 모든 앱의 CALayer 트리를 받아 합성한다.

왜 이런 구조인가?
- **앱 격리**: 한 앱이 멈춰도 시스템 합성은 계속 동작한다. 홈 화면 인디케이터, 시스템 알림은 항상 부드럽다.
- **시스템 UI와 통합 합성**: 상태 바, 키보드, 시스템 메뉴를 앱 콘텐츠와 한 합성기가 같이 다룬다.
- **보안**: 앱이 다른 앱의 화면을 직접 못 본다.
- **메인 스레드 독립성**: 앱의 메인 스레드와 완전히 분리되어 있어 메인 스레드 블록 시에도 진행 중인 애니메이션은 계속 동작.

이 모델 덕에 iOS는 "메인 스레드를 막아도 애니메이션이 계속 부드러운" 거의 유일한 플랫폼이 되었다.

> 자세한 메커니즘과 IPC 프로토콜은 [uikit-core-animation-deep-dive](https://github.com/your-org/uikit-core-animation-deep-dive) 레포 참조.

---

## 😱 흔한 오해

### Before: "UIView가 화면에 그린다"

UIView는 단지 CALayer의 래퍼다. 실제 시각적 표현은 CALayer가 가진다. UIView를 만드는 즉시 `view.layer`라는 CALayer가 생기고, 모든 시각 속성(frame, background, transform)은 layer로 전달된다. UIView는 이벤트 처리, layout 코드 등 비시각 책임을 가진다.

### Before: "CABasicAnimation은 매 프레임 메인 스레드를 호출한다"

아니다. animation 객체를 layer에 추가하는 순간 그 정보가 Render Server로 commit되고, 이후 Render Server가 vsync마다 보간한다. 메인 스레드 콜백은 시작/완료 외엔 없다.

---

## ✨ 올바른 이해

### After: CALayer 트리 = "Render Server에 보내는 직렬화된 명세"

CALayer는 단순한 컨테이너가 아니라 **Render Server에 commit될 데이터의 표현**이다. layer의 모든 속성(position, transform, opacity, contents, mask)은 commit 시점에 직렬화되어 Render Server로 전송된다.

```
앱 프로세스                        Render Server 프로세스
─────────────                     ──────────────────────
UIView, CALayer                    CALayer (mirror)
  (앱 코드가 수정)                   (실제 합성)
       │                                   ▲
       │ CATransaction.commit()            │
       └──── Mach IPC (직렬화) ─────────────┘
```

### After: 애니메이션은 "Render Server에 위임"

```swift
UIView.animate(withDuration: 1.0) {
    redView.transform = CGAffineTransform(translationX: 200, y: 0)
}
```

이 코드가 하는 일:
1. animation 객체 생성 (시작값, 끝값, duration, timing)
2. redView.layer에 animation 추가
3. CATransaction.commit() (현재 runloop 끝에 자동)
4. animation 명세 전체가 Render Server로 전송
5. **앱은 다음 작업으로**. animation은 Render Server가 vsync마다 보간.

메인 스레드가 sleep해도 위 (5) 단계 이후는 영향받지 않는다.

---

## 🔬 내부 동작 원리

### 1. UIView와 CALayer의 관계

```
UIView (앱 코드용 인터페이스)
  ├─ layer: CALayer ◄── 실제 합성 모델
  ├─ subviews
  ├─ gestureRecognizers
  └─ event handling

CALayer (합성 모델)
  ├─ position, bounds, transform
  ├─ contents (CGImage/IOSurface 등)
  ├─ opacity, mask, cornerRadius
  └─ sublayers
```

UIView의 모든 시각 속성 변경은 사실 `view.layer`의 변경이다. `view.transform = ...`는 내부적으로 `view.layer.transform = ...`이다.

### 2. CATransaction과 commit 타이밍

```swift
// 명시적 트랜잭션
CATransaction.begin()
CATransaction.setAnimationDuration(0.5)
view.layer.opacity = 0.0
view.layer.transform = CATransform3DMakeScale(0.5, 0.5, 1)
CATransaction.commit()
```

```
runloop의 한 사이클:
  ┌─────────────────────────────────────────┐
  │ 이벤트 처리 (touch, timer)               │
  │   ↓                                     │
  │ 앱 코드 실행 (layout, layer 수정)         │
  │   ↓                                     │
  │ (암묵적 CATransaction이 모든 변경 수집)   │
  │   ↓                                     │
  │ runloop 끝 직전: CATransaction.commit() │
  │   ↓                                     │
  │ 변경된 layer tree → Mach IPC → Render Server│
  └─────────────────────────────────────────┘
```

이 commit이 핵심이다. 한 runloop 동안의 모든 변경이 묶여서 한 번에 Render Server로 간다.

### 3. Render Server의 역할

```
Render Server 프로세스 내부:
  ┌─────────────────────────────────────────┐
  │ 모든 앱의 CALayer 트리 모음              │
  │   App A의 트리                          │
  │   App B의 트리 (백그라운드)              │
  │   시스템 UI 트리 (상태 바, 알림)         │
  │                                         │
  │ vsync (60Hz/120Hz) 마다:                │
  │   1. 각 layer의 현재 시간 기준 속성 계산  │
  │      (애니메이션 보간)                   │
  │   2. 가시 영역 결정                      │
  │   3. GPU 명령 생성 (Metal)              │
  │   4. 프레임 버퍼 교체                    │
  └─────────────────────────────────────────┘
```

### 4. 다른 플랫폼과의 비교

```
                 합성기 위치           메인 블록 시 애니메이션
─────────────────────────────────────────────────────────
iOS              별도 프로세스         O (Render Server가 보간)
Browser          별도 스레드 (+ GPU process)  O (Compositor Thread)
Compose          별도 스레드           O (RenderThread)
Flutter          별도 스레드           △ (이미 commit된 것만)
```

iOS의 결정적 강점은 **commit된 애니메이션 명세 전체가 별도 프로세스에 있다**는 점이다. 앱이 죽지 않는 한 끝까지 실행된다.

### 5. backing store와 IOSurface

CALayer의 `contents`는 CGImage가 아니라 IOSurface라는 GPU/CPU 공유 메모리 객체로 저장된다.

```swift
view.layer.contents = someImage.cgImage
```

내부에서 IOSurface로 변환되어 Render Server와 공유된다. **Mach IPC로 비트맵을 복사하지 않고**, 메모리 공유 핸들만 전달하면 Render Server가 같은 메모리를 GPU 텍스처로 binding한다. 큰 이미지도 commit 비용이 거의 일정한 이유다.

---

## 💻 실전 실험

### 실험 1: 메인 스레드 블록 중 애니메이션

```swift
UIView.animate(withDuration: 3.0) {
    self.redView.center = CGPoint(x: 300, y: self.redView.center.y)
}
// 즉시 메인 스레드 블록
let start = Date()
while Date().timeIntervalSince(start) < 3.0 {}
// redView는 3초 동안 부드럽게 이동한다!
```

Browser나 Compose에서도 비슷한 실험이 가능하지만 iOS만큼 깨끗하게 분리되지 않는다(특히 합성기 commit이 막힐 수 있음).

### 실험 2: CABasicAnimation 직접 사용

```swift
let anim = CABasicAnimation(keyPath: "transform.translation.x")
anim.fromValue = 0
anim.toValue = 200
anim.duration = 1.0
redView.layer.add(anim, forKey: "moveX")
redView.layer.transform = CATransform3DMakeTranslation(200, 0, 0)
```

이 코드는 한 번 commit되고 끝. Render Server가 알아서 1초 동안 보간.

### 실험 3: Layer Speed Trick

```swift
// CALayer의 시간을 멈춰 애니메이션 검사
redView.layer.speed = 0
redView.layer.timeOffset = 0.5  // 애니메이션의 중간 시점
```

애니메이션 일시 정지/재개에 사용. Render Server가 layer의 timeSpace를 따로 가지고 있음을 보여준다.

---

## 📊 측정

| 시나리오 | 메인 스레드 CPU | Render Server CPU | 60fps 유지 |
|---------|---------------|------------------|-----------|
| `view.transform` 단일 변경 | 0.1ms (commit) | 0.3ms/프레임 | O |
| CABasicAnimation (1초) | 0.1ms (시작 시) | 0.3ms/프레임 | O |
| 메인 스레드 2초 블록 중 진행 중 애니메이션 | — | 0.3ms/프레임 | O |
| 메인 스레드 블록 중 새 애니메이션 시작 시도 | 블록됨 | — | X (블록 끝나야 시작) |
| 큰 이미지 contents 갱신 | 0.5ms (IOSurface) | 0.4ms | O |

표의 마지막 줄에 주목: 큰 이미지를 보내도 commit이 빠른 이유는 IOSurface 공유 메모리 덕분.

---

## 🤔 트레이드오프

- **commit 비용 vs 격리**: 모든 변경을 Render Server에 전송해야 하므로 매 frame layer 수천 개를 변경하면 IPC 부담이 크다. 일반 앱에서는 무시할 수준.
- **메인 스레드 독립성 vs 동기화**: 메인 스레드가 layer의 "현재 값"을 즉시 알기 어렵다. `presentationLayer`(현재 보이는 값)와 `modelLayer`(commit된 값)가 분리된 이유.
- **자동 승격의 편의 vs 제어**: 모든 view가 layer를 가지므로 별도 승격 코드가 없다. Browser 대비 편하지만 합성 비용이 자동으로 누적될 수 있다.

---

## 📌 핵심 정리

1. iOS의 합성기 = Render Server, **별도 프로세스**다. 다른 플랫폼의 별도 스레드와 다르다.
2. CALayer 트리는 CATransaction.commit() 시점에 직렬화되어 Render Server로 전송된다.
3. 한 번 commit된 애니메이션은 메인 스레드와 무관하게 끝까지 실행된다.
4. IOSurface 공유 메모리로 큰 콘텐츠도 commit이 가볍다.
5. 모든 UIView는 layer가 있으므로 별도 승격 코드가 없다.

---

## 🤔 생각해볼 문제

**Q1.** `view.frame.origin.x = 100`을 호출한 직후 `view.frame.origin.x`을 읽으면 100이 나온다. 그런데 화면에는 아직 반영 안 됐다. 왜?

해설: 읽는 값은 modelLayer(commit 대상)이다. 화면의 값은 presentationLayer로 별도. commit 후 다음 vsync까지 둘이 다를 수 있다. 진행 중 애니메이션의 실제 위치를 알려면 `view.layer.presentation()?.frame`.

**Q2.** 왜 iOS 앱은 메인 스레드를 길게 막아도 진행 중인 애니메이션이 계속 작동하지만, 새 애니메이션은 시작 못하는가?

해설: 진행 중 애니메이션은 이미 Render Server에 commit되어 있다. 새 애니메이션을 시작하려면 메인 스레드가 코드를 실행하고 commit해야 하므로 메인 스레드 의존.

**Q3.** SwiftUI의 합성 모델은 UIKit과 같은가?

해설: 같다. SwiftUI도 결국 UIView/CALayer로 백킹한다(macOS는 NSView). SwiftUI의 새로움은 빌드 단계(declarative diff)에 있고, 합성은 동일한 Core Animation 기반이다.

---

<div align="center">

**[⬅️ 이전: Browser 레이어](./03-browser-layers.md)** | **[다음: Compose/Flutter 합성 ➡️](./05-compose-flutter.md)**

</div>
