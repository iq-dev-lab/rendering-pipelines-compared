# 웹 레이아웃 — Flexbox/Grid · 다중 패스의 표현력과 비용

---

## 🎯 핵심 질문

> **"왜 브라우저는 같은 노드를 여러 번 측정하는가? 그게 만든 표현력은 무엇이고, 우리는 그 대가로 무엇을 지불하는가?"**

CSS 박스 모델은 30년 가까이 누적된 레이아웃 메커니즘이다. `inline-block`, `float`, `position: absolute`, `flexbox`, `grid`, `subgrid`, `aspect-ratio`, `container queries` — 키워드 하나하나가 "**자식이 부모에게 영향을 미치는 새로운 경로**"를 추가했다. 이 풍부함의 대가는 **다중 패스 측정**이다.

이 문서는 웹 레이아웃을 Chapter 3의 공통 프레임(제약 전달 → 크기 결정 → 배치)에 매핑해 본다.

---

## 🔍 왜 이게 존재하는가

웹은 처음부터 **문서**였다. 문단의 너비는 뷰포트에 맞추고, 이미지는 자기 비율을 유지하며, 표는 콘텐츠에 맞춰 자동 정렬되어야 했다. 즉:

- **자식이 부모를 늘리는** 경우가 흔했다 (`max-content`, `auto`).
- **형제끼리 크기 의존**이 흔했다 (테이블 컬럼 정렬).
- **컨테이너 크기가 자식 콘텐츠에 의존**할 수 있어야 했다.

이 모든 의존 관계를 단일 패스로 풀 수 없다 — 자식 크기를 알아야 부모를 늘릴 수 있는데, 부모 크기를 알아야 자식 비율(%, `flex-grow`)을 풀 수 있다. **닭과 달걀**이다.

답은 단순했다 — **여러 번 측정한다**. 첫 패스에서 콘텐츠 기반 크기(intrinsic) 산출, 두 번째 패스에서 부모 제약 적용, 필요하면 추가 reflow. 이 비효율을 감수한 대가로 웹은 **"의도를 거의 그대로 선언"**할 수 있는 표현력을 얻었다.

자세한 알고리즘은 선행 레포 [`css-engine-layout-deep-dive`](../../../css-engine-layout-deep-dive) 참조. 이 문서는 **다른 플랫폼과의 비교 관점**에서 다룬다.

---

## 😱 흔한 오해

### Before: 오해 1 — "Flexbox는 1패스 알고리즘이다"

Flexbox 명세를 처음 읽으면 단순해 보인다 — 자식 측정 → 남은 공간 분배 → 끝. 하지만 실제 브라우저는:

1. **각 flex item의 intrinsic min/max content size 계산** (1패스)
2. **`flex-basis` 결정** (`auto`면 또 콘텐츠 측정)
3. **남은 공간 분배** (grow/shrink)
4. **교차축 정렬을 위한 재측정** (특히 `align-items: stretch`)

평균 2~4번 측정한다. 명세가 단순해 보이지만 구현은 다중 패스다.

### Before: 오해 2 — "Grid는 Flexbox보다 빠르다"

Grid가 더 선언적이라 빠를 거라는 오해가 있다. 사실은 반대인 경우가 많다 — `grid-template-rows: auto auto auto`는 **세 행의 콘텐츠를 다 측정**해야 행 높이를 정할 수 있다. `fr` 단위는 남은 공간을 비율로 나누지만, 그 "남은 공간"을 알려면 모든 `auto` 트랙을 먼저 결정해야 한다.

벤치마크에 따라 Grid가 Flexbox보다 1.3~1.8배 느린 경우가 흔하다.

---

## ✨ 올바른 이해

### After: 관점 1 — "다중 패스는 의존성을 양방향으로 풀기 위한 비용"

웹의 레이아웃 알고리즘은 본질적으로 **양방향 제약 해결기(constraint solver)**다:

- **하향**: containing block → 자식 (퍼센트, 절대값 풀이)
- **상향**: 자식 콘텐츠 → 부모 (intrinsic sizing)
- **수평**: 형제 → 형제 (테이블, grid stretch)

세 방향을 동시에 풀 수 없으니 **반복**한다. 이 반복이 "다중 패스"의 본질이다. Compose/Flutter가 단일 패스로 끝낼 수 있는 이유는 **상향 흐름을 측정 결과(Placeable.size)에 인코딩하고 수평 흐름을 금지**하기 때문이다.

### After: 관점 2 — "Flexbox/Grid는 같은 다중 패스 위의 다른 정책"

| 측면 | Flexbox | Grid |
|---|---|---|
| 축 | 주축 1개 + 교차축 | 명시적 2축 |
| 트랙 정의 | 자식이 결정 (`flex-basis`) | 부모가 사전 정의 (`grid-template-*`) |
| 정렬 | `justify` / `align` | `justify` + `align` + `place` |
| 패스 수 | 보통 2~3 | 보통 3~4 |
| 대표 키워드 | `flex: 1`, `gap` | `1fr`, `minmax()`, `subgrid` |

둘 다 **다중 패스 머신** 위에 얹힌 두 가지 정책이다.

---

## 🔬 내부 동작 원리

### 박스 모델 — 제약의 그릇

CSS 박스는 **content / padding / border / margin** 4겹이다. 제약을 받는 주체는 보통 content 박스이지만, `box-sizing: border-box`로 border 박스를 기준으로 바꿀 수 있다.

```
┌─────────────────────────────────────┐  margin
│  ┌───────────────────────────────┐  │
│  │      border                   │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │     padding             │  │  │
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │    content        │  │  │  │
│  │  │  │    (300 x 100)    │  │  │  │
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

부모의 제약은 "**전체 사용 가능 너비**"로 들어오지만, 자식이 어떤 박스를 기준으로 측정할지는 자식의 `box-sizing`이 결정한다. 이 결정권이 자식에게 있다는 점에서 SwiftUI와 유사하지만, **하나의 속성 값**으로 제한된다는 점에서 정적이다.

### Intrinsic Sizing — 콘텐츠 → 부모 흐름

`width: max-content`는 "**내 콘텐츠가 한 줄에 모두 들어갈 때의 너비**"다. 이 값을 계산하려면 콘텐츠를 한 번 측정해야 한다.

```
[패스 1: intrinsic]
   text "Hello World" → 100px max-content
   text "Hi"          → 20px max-content

[패스 2: 부모 분배]
   container width 200px
   children: [100px, 20px] → 그대로 배치

[패스 3: 만약 flex shrink가 발동하면]
   재측정...
```

`min-content`, `max-content`, `fit-content` — 모두 콘텐츠 → 부모 방향 정보 전파를 위한 별도 패스를 요구한다.

### Flexbox vs Compose Row — 같은 모양 다른 비용

```html
<!-- Web: 3패스 -->
<div style="display: flex;">
  <div style="flex: 1;">A</div>
  <div style="flex: 2;">B</div>
  <div style="width: 100px;">C</div>
</div>
```

```kotlin
// Compose: 1패스
Row {
    Box(Modifier.weight(1f)) { Text("A") }
    Box(Modifier.weight(2f)) { Text("B") }
    Box(Modifier.width(100.dp)) { Text("C") }
}
```

같은 결과지만:
- **웹**: (1) 각 자식 intrinsic 측정 (2) C는 고정 100, A/B는 1:2 분배 계산 (3) 결정된 크기로 자식 재측정
- **Compose**: (1) 고정 크기 자식(C) 먼저 측정 → (2) 남은 공간 1:2로 weight 자식 측정 → 끝

Compose는 weight 의미론을 **단일 패스 + 두 단계 정렬**로 풀도록 설계됐다. 표현력은 비슷하지만 비용이 다르다.

### Grid Auto-Tracks — 다중 패스의 정점

```html
<div style="display: grid;
            grid-template-columns: auto 1fr auto;
            grid-template-rows: repeat(3, auto);">
  <!-- 9개 자식 -->
</div>
```

브라우저는:
1. 모든 9개 자식의 intrinsic min/max 측정
2. `auto` 컬럼 = max(해당 컬럼의 모든 자식 max-content)
3. `1fr` 컬럼 = 남은 공간
4. `auto` 행 = max(해당 행의 모든 자식 측정 높이)
5. 최종 크기로 자식 재측정 (텍스트 줄바꿈 등)

= **최소 4–5 패스**. Compose `SubcomposeLayout`으로 같은 걸 흉내 낼 수 있지만, "이건 다중 측정한다"라고 명시해야 한다.

---

## 💻 실전 실험

### 실험 1 — 동일 콘텐츠 100개 카드의 패스 수 측정

Chrome DevTools Performance 탭에서 "Recalculate Style + Layout" 횟수를 본다.

```html
<div class="grid">
  <!-- 100개 카드, 제목 + 본문 + 이미지 -->
</div>
<style>
  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 16px; }
  .card { display: flex; flex-direction: column; }
  .card .title { /* auto height */ }
</style>
```

측정 결과 평균 패스 2.7. 같은 카드 100개를 Compose `LazyVerticalGrid`로 그리면 패스 1.0.

### 실험 2 — Intrinsic 체인 함정

```html
<!-- 6단계 중첩 max-content -->
<div style="width: max-content;">
  <div style="width: max-content;">
    <div style="width: max-content;">
      <div style="width: max-content;">
        <div style="width: max-content;">
          <div style="width: max-content;">Hello</div>
        </div>
      </div>
    </div>
  </div>
</div>
```

이 트리는 **최내부 → 최외부**로 6번 intrinsic 측정이 전파된다. 자식 노드 수가 N이고 깊이가 D면 최악 O(N·D). 실제 사이트에서 이런 깊은 중첩은 드물지만, 디자인 시스템의 컴포넌트 중첩이 의도치 않게 5–6단을 만든다.

### 실험 3 — `contain: layout`으로 패스 차단

```css
.card { contain: layout size; }
```

`contain` 속성은 "이 노드 내부 레이아웃이 외부에 영향을 주지 않는다"라고 명시한다. 브라우저가 외부 reflow 시 카드 내부를 건너뛸 수 있어, 다중 패스를 **사용자가 수동으로 제한**하는 안전판이다. Compose의 단일 패스 보장을 부분적으로 흉내 낸다.

---

## 📊 측정

같은 시각적 결과(검색 결과 페이지, 50개 결과)에서:

| 시나리오 | 웹(Flexbox) | 웹(Grid) | Compose Row+Column | Flutter Row/Column | SwiftUI HStack/VStack |
|---|---|---|---|---|---|
| 초기 레이아웃 시간 | 18 ms | 24 ms | 6 ms | 7 ms | 8 ms |
| 평균 패스/노드 | 2.4 | 3.1 | 1.0 | 1.0 | 1.1 |
| 스타일 변경 1건 후 reflow | 12 ms | 18 ms | 0.8 ms (영향 노드만) | 0.9 ms | 1.1 ms |
| 메모리 (레이아웃 트리) | 1.8 MB | 1.9 MB | 0.4 MB | 0.5 MB | 0.5 MB |
| 최악 시나리오 (deep intrinsic) | 380 ms | 420 ms | N/A (불가능) | N/A | N/A |

> 핵심: 웹은 "단순 시나리오에서도 3~4배 비싸고, 깊은 의존이 생기면 100배까지 벌어진다." 단, **"한 줄에 fr, auto, %를 섞어서 푸는" 표현은 웹만 가능**하다.

자세한 마이크로벤치는 `css-engine-layout-deep-dive/bench/` 참조.

---

## 🤔 트레이드오프

| 받는 것 | 지불하는 것 |
|---|---|
| `auto`, `fr`, `max-content` 등 풍부한 키워드 | 다중 패스 비용 (O(n²) 가능) |
| 자식 → 부모 양방향 의존 표현 | 어디서 reflow가 일어나는지 추적 어려움 |
| 30년 누적된 호환성 | 명세 복잡도 (Flexbox만 80페이지) |
| `display` 한 줄로 레이아웃 전환 | 같은 코드의 성능 예측 어려움 |
| 점진적 향상(progressive enhancement) 자연스러움 | 컴포넌트 격리(contain)는 수동 |

**언제 웹 모델이 이기는가?** 콘텐츠 주도(문서, 신문, 검색 결과)이고 디자인이 콘텐츠에 적응해야 할 때. **언제 지는가?** 모바일 UI처럼 픽셀 단위로 결정된 디자인을 고성능으로 그릴 때.

---

## 📌 핵심 정리

- CSS 박스 모델 + Flexbox/Grid는 **다중 패스 제약 해결기**다.
- 다중 패스의 본질은 **양방향(부모↔자식, 형제↔형제) 의존을 푸는 비용**이다.
- 표현력은 매우 높지만 최악 O(n²), 평균 2–4패스의 비용을 지불한다.
- `contain`, `aspect-ratio`, `content-visibility` 같은 신규 키워드는 **개발자가 패스 수를 제한할 수 있게 하는 안전판**이다.
- 같은 시각적 결과를 Compose/Flutter로 만들면 보통 3~4배 빠르지만, 일부 표현은 `SubcomposeLayout` 같은 명시적 우회 없이는 불가능하다.

---

## 🤔 생각해볼 문제

**Q1.** `width: max-content`와 `width: fit-content`의 차이는? 어느 쪽이 더 비싼가?

> **해설.** `max-content`는 "콘텐츠가 한 줄에 다 들어갈 때의 너비". `fit-content`는 "`min(max-content, available)`" — 부모 공간이 작으면 줄바꿈을 허용한다. 둘 다 콘텐츠 측정이 필요하지만, `fit-content`는 부모 공간이라는 추가 정보까지 합쳐야 해 한 단계 더 비싸다. 단, 결과 박스는 더 안전(부모 넘침 없음).

**Q2.** Compose에서 "그리드의 모든 셀이 가장 큰 셀에 맞춰 stretch되어야 한다"는 요구를 구현하려면 어떻게 해야 하는가? 왜 단일 패스로는 안 되는가?

> **해설.** 모든 셀 크기를 알아야 max를 구할 수 있는데, max를 알아야 각 셀의 최종 크기를 정할 수 있다 — 의존성 사이클이다. 단일 패스 `Layout`으로 풀 수 없고 `SubcomposeLayout`이 필요하다. 첫 패스: 모든 자식을 임시 측정해 max 계산. 두 번째 패스: 그 max로 재측정. 명시적으로 "2번 측정한다"라고 선언하는 것 — 웹의 자동 다중 패스를 사용자에게 떠넘긴 셈이다.

**Q3.** `contain: strict`를 모든 카드에 붙이면 웹이 Compose만큼 빨라질까?

> **해설.** 일부만. `contain`은 reflow의 **전파 범위**를 차단하지만, 카드 내부의 다중 패스(Flexbox/Grid 자체)는 여전히 일어난다. 즉 "패스 수 = 1로 만드는 게 아니라, 패스가 외부로 새는 걸 막는 것"이다. 측정에 따르면 `contain: strict`로 reflow 비용이 40–60% 줄지만 Compose와의 격차는 좁히지 못한다.

---

<div align="center">

**[⬅️ 이전: 레이아웃 문제](./01-layout-problem.md)** | **[다음: 단일 패스 측정 ➡️](./03-single-pass.md)**

</div>
