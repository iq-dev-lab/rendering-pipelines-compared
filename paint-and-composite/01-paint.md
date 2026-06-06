# 페인트 — 그리기 명령 생성

---

## 🎯 핵심 질문

1. 페인트(Paint) 단계는 실제로 픽셀을 그리는 게 아니라면 무엇을 하는가?
2. Display list / Paint record / Picture는 왜 모든 플랫폼에서 공통적으로 등장하는가?
3. 페인트 순서(stacking order)는 누가 결정하며, z-index와 어떻게 다른가?
4. 부분 무효화(partial invalidation)는 페인트 단계의 무엇을 재사용하는가?
5. 페인트 비용은 어떻게 측정하며, 무엇이 페인트를 비싸게 만드는가?

---

## 🔍 왜 이게 존재하는가

레이아웃이 끝나면 각 요소가 어디에, 얼마만큼 차지하는지가 결정된다. 하지만 화면에 직접 픽셀을 칠하기 전에 한 단계가 더 있다. 바로 **그리기 명령을 기록**하는 단계다.

왜 곧장 GPU로 보내지 않고 중간 단계를 두는가?

- **재사용성**: 같은 요소를 매 프레임 다시 계산할 필요가 없다. 변하지 않은 부분의 그리기 명령은 캐시한다.
- **순서 보존**: stacking context, z-index, BlendMode 같은 복잡한 합성 규칙을 명령 리스트로 직렬화해야 정확히 재현할 수 있다.
- **백엔드 추상화**: Skia는 같은 display list를 Vulkan/Metal/OpenGL 어디로도 보낼 수 있다. Core Animation은 같은 CALayer 트리를 GPU 백엔드 변경 시에도 그대로 쓴다.
- **합성기 분리**: 그리기를 "기록"으로 만들어 두면 다른 스레드/프로세스(Render Server, Compositor Thread)가 그것만 받아 처리할 수 있다.

페인트 단계의 출력은 **"무엇을 어떤 순서로 그릴 것인가"의 명세**다. 픽셀이 아니다.

---

## 😱 흔한 오해

### Before: "페인트 단계가 곧 픽셀 그리기다"

많은 개발자가 "paint = drawing pixels"라고 생각한다. 사실 대부분의 플랫폼에서 페인트 단계는 **명령을 직렬화**할 뿐이고, 실제 래스터화는 그 이후 별도 단계(rasterization)에서 GPU나 별도 스레드에서 일어난다. 그래서 페인트 단계 자체는 의외로 가볍다.

### Before: "z-index가 페인트 순서를 결정한다"

z-index는 stacking context 안에서의 순서일 뿐이다. 진짜 페인트 순서는 stacking context 트리 전체를 traversal한 결과로 결정된다. 부모의 z-index가 자식의 z-index를 잘라낼 수 있고, `opacity < 1`이나 `transform`은 새로운 stacking context를 만들어 순서를 완전히 바꾼다.

---

## ✨ 올바른 이해

### After: 페인트 = "display list 생성"

페인트는 레이아웃 결과를 받아 **그리기 명령의 리스트**를 만드는 단계다. Browser의 `cc::DisplayItemList`, iOS의 CALayer `contents` 갱신용 그리기 콜백, Compose의 `RenderNode` displaylist, Flutter의 `SceneBuilder`/`Picture`. 이름만 다를 뿐 본질은 같다: **immediate-mode 그리기 API 호출을 기록한 불변 객체**.

### After: 페인트 순서 = stacking context 트리의 깊이우선 순회

페인트 순서는 트리 구조다. 각 stacking context는 자기 자식들을 정해진 규칙(배경 → 자식 음수 z → 자식 0 z → 자식 양수 z → 본인 콘텐츠)으로 페인트한다. 이게 모든 플랫폼에서 동일하다. CSS의 stacking context, iOS의 CALayer 트리, Compose의 layout node 트리, Flutter의 RenderObject 트리 — 전부 같은 깊이우선 순회.

---

## 🔬 내부 동작 원리

### 1. Display list라는 공통 중간 표현

```
┌───────────────────────────────────────────────────────────────┐
│  레이아웃 트리                                                  │
│  (위치 + 크기)                                                  │
└────────────────────────────┬──────────────────────────────────┘
                             │  페인트(paint)
                             ▼
┌───────────────────────────────────────────────────────────────┐
│  Display list / Paint record                                  │
│  [drawRect, drawText, clipPath, save, restore, drawImage...]  │
│  → 불변, 직렬화 가능, 캐시 가능                                  │
└────────────────────────────┬──────────────────────────────────┘
                             │  rasterize
                             ▼
                          픽셀
```

| 플랫폼 | 중간 표현 이름 | 구현 |
|--------|---------------|------|
| Browser | DisplayItemList | `cc::DisplayItemList`, paint chunk |
| iOS | (암묵적) CALayer drawing block | Core Animation이 내부적으로 명령을 기록 |
| Compose | RenderNode displaylist | `android.graphics.RenderNode` |
| Flutter | Skia/Impeller Picture | `SceneBuilder.addPicture` |

### 2. 페인트 순서 — stacking context 깊이우선

Browser의 페인트 순서 규칙(CSS 2.1 Appendix E):

```
1. 배경(background) + border
2. 자식 stacking context (z-index < 0)
3. 본인 블록 박스
4. 본인 float
5. 본인 인라인 콘텐츠
6. 자식 stacking context (z-index == 0, auto)
7. 자식 stacking context (z-index > 0)
```

Compose는 modifier 체인의 역순으로 페인트한다(`Modifier.background().padding()`은 background → padding 순서로 그려진다). Flutter는 `RenderObject.paint()`가 자식을 명시적으로 `context.paintChild()`로 호출하는 순서가 곧 페인트 순서다.

### 3. 새로운 stacking context를 만드는 트리거

| 플랫폼 | 트리거 |
|--------|--------|
| Browser | `opacity < 1`, `transform`, `filter`, `position: fixed`, `will-change`, `mix-blend-mode` |
| iOS | `layer.opacity < 1`, `layer.transform != identity`, `layer.mask`, `layer.shouldRasterize` |
| Compose | `Modifier.graphicsLayer { alpha = ... }`, `Modifier.alpha()`, `Modifier.clip()` |
| Flutter | `Opacity` 위젯, `Transform`, `ClipRect`, `RepaintBoundary` |

규칙은 비슷하다: **합성기가 별도로 다뤄야 하는 변형이 있을 때마다 새 stacking context(= 새 페인트 그룹)가 생긴다**.

### 4. 부분 무효화(partial invalidation)

페인트 단계의 핵심 가치는 캐시다. 한 번 만든 display list는 그 stacking context의 내용이 변하지 않는 한 그대로 재사용된다.

```
이전 프레임:
[ctx A: list_A] [ctx B: list_B] [ctx C: list_C]

ctx B의 텍스트만 바뀜 →

이전 프레임:
[ctx A: list_A] [ctx B: list_B*] [ctx C: list_C]
                       ↑ 이것만 다시 페인트
```

- Browser: paint invalidation rect 기반. `LayoutObject::setNeedsPaintInvalidation()`.
- iOS: `setNeedsDisplay` 호출된 layer만 다시 그린다.
- Compose: `Modifier.drawWithCache`, `RenderNode.hasDisplayList()` 캐시.
- Flutter: `RepaintBoundary` 안의 `Picture`만 다시 만든다.

### 5. 페인트 비용은 무엇에 좌우되는가

비싼 그리기 명령들:

- 큰 영역의 그라디언트, 그림자(`box-shadow`, `CALayer.shadowOpacity`)
- 블러(`filter: blur`, `CIFilter`, `RenderEffect.blur`)
- 큰 비트맵의 변형(예: 큰 이미지의 `transform: scale`)
- 텍스트 셰이핑(많은 글꼴, 합성 문자)

페인트 단계 자체는 명령 기록이지만, **나중에 래스터화할 때의 GPU 비용**이 이 명령들로 결정된다. 그래서 페인트 단계에서 "비싼 명령을 너무 많이 기록"하지 않는 것이 중요하다.

---

## 💻 실전 실험

### 실험 1: Browser에서 페인트 시간만 보기

Chrome DevTools → Performance → 기록. 보라색 막대(Paint)와 녹색 막대(Composite)를 구분한다.

```css
.box { transform: translateX(100px); transition: transform 1s; }
/* 이 애니메이션은 paint가 거의 나오지 않는다. composite만 사용. */

.box2 { left: 100px; transition: left 1s; }
/* 이 애니메이션은 매 프레임 layout + paint가 다시 일어난다. */
```

### 실험 2: iOS Instruments → Core Animation

Instruments의 Core Animation 도구로 "Color Hits Green and Misses Red"를 켜면 어떤 layer가 캐시 히트인지 보인다. `shouldRasterize = true`로 설정한 layer는 한 번만 페인트되고 이후 캐시된다.

```swift
view.layer.shouldRasterize = true
view.layer.rasterizationScale = UIScreen.main.scale
// 페인트 결과를 비트맵으로 캐시. 변하지 않는 복잡한 layer에 효과적.
```

### 실험 3: Flutter `RepaintBoundary` 확인

`debugRepaintRainbowEnabled = true`를 켜면 매 프레임 다시 페인트되는 영역이 무지개색으로 깜빡인다. `RepaintBoundary`로 감싼 부분은 안 깜빡인다.

---

## 📊 측정

같은 카드 100개 리스트를 스크롤할 때(중급 디바이스 기준):

| 플랫폼 | 페인트 시간/프레임 | display list 캐시 히트율 | 비고 |
|--------|------------------|------------------------|------|
| Chrome (transform 스크롤) | 0.3~0.8ms | ~95% | 합성기 스레드만 작동 |
| iOS UIKit (UITableView) | 0.5~1.5ms | ~90% | `shouldRasterize` 시 거의 0 |
| Jetpack Compose (LazyColumn) | 0.8~2.0ms | ~80% | RenderNode 재사용 |
| Flutter (ListView.builder) | 1.0~2.5ms | ~85% | RepaintBoundary로 향상 |

페인트는 일반적으로 전체 프레임 시간(16.67ms)의 5~15%를 차지한다. 레이아웃과 비슷한 수준이지만, **불필요한 페인트 무효화가 발생하면 급격히 증가**한다.

---

## 🤔 트레이드오프

- **캐시 vs 메모리**: display list와 그 결과 비트맵을 캐시하면 빠르지만 메모리를 먹는다. `shouldRasterize`는 5MB짜리 layer를 GPU 메모리에 영구 보관할 수 있다.
- **세밀한 무효화 vs 코드 복잡도**: `RepaintBoundary`를 모든 곳에 두면 메모리·합성 비용이 늘어난다. 적절히 두는 것이 기술이다.
- **즉시 모드 vs 보존 모드**: Flutter는 매 프레임 위젯 트리를 다시 만들지만 RenderObject 트리는 보존한다. 페인트는 보존 모드의 캐시 덕에 빠르다.

---

## 📌 핵심 정리

1. 페인트 ≠ 픽셀 그리기. **그리기 명령의 직렬화**다.
2. 모든 플랫폼이 display list류의 중간 표현을 가진다. 이름만 다르다.
3. 페인트 순서는 stacking context 트리의 깊이우선 순회로 결정된다.
4. `opacity`, `transform`, `filter` 등은 새 stacking context를 만들고, 보통 합성기로 분리된다.
5. 부분 무효화는 변하지 않은 stacking context의 display list를 재사용하는 것이다.

---

## 🤔 생각해볼 문제

**Q1.** Chrome에서 `box-shadow`를 애니메이션하면 왜 느려지는가? Paint와 Composite 중 어디서 비용이 발생하는가?

해설: `box-shadow`는 매 프레임 페인트(블러 명령 기록 + 래스터화)가 다시 일어난다. 합성기 단계로 분리되지 않는다. 대안은 그림자를 별도 레이어로 분리하고 `transform`으로 움직이거나, 미리 렌더한 SVG로 처리하는 것.

**Q2.** iOS에서 `shouldRasterize = true`가 항상 좋은가?

해설: 아니다. 자주 변하는 layer에 적용하면 매 변경마다 비트맵을 다시 만들어야 해서 오히려 느려진다. 또 1024×1024를 넘는 layer는 GPU 캐시 한계를 넘어 비효율적이다.

**Q3.** Flutter에서 `Opacity` 위젯이 비싸다는 말은 무슨 뜻인가?

해설: `Opacity`는 자식 전체를 별도 layer로 페인트한 뒤 합성기 단계에서 알파 곱셈을 한다. 자식이 크면 그 큰 영역을 매 프레임 다시 페인트하게 된다. 대안은 자식에 색 자체의 알파를 적용하거나, `RepaintBoundary`와 같이 쓰는 것.

---

<div align="center">

**[⬅️ 이전 챕터: 나란히 비교](../layout/05-side-by-side.md)** | **[다음: 합성 ➡️](./02-composite.md)**

</div>
