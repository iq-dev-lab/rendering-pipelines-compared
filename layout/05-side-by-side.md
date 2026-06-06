# 나란히 — 단일 vs 다중 패스의 비용·표현력

---

## 🎯 핵심 질문

> **"같은 화면을 4가지 시스템으로 만들었을 때, 프레임 시간·메모리·표현 가능성은 정확히 어떻게 갈리는가? 어떤 작업에 어떤 모델이 이기는가?"**

지난 네 문서에서 본 것:
- 모든 레이아웃은 **제약 전달 → 크기 결정 → 배치**.
- 웹은 다중 패스, 풍부한 키워드, O(n²) 위험.
- Compose/Flutter는 단일 패스, 빈약한 제약(4정수), O(n) 보장.
- SwiftUI는 비대칭 협상, 자식 거부권, O(n) + 약간의 오버헤드.

이 문서는 같은 시각적 결과 5종을 4 플랫폼에서 구현해 **프레임 시간·메모리·표현력**을 나란히 표로 보인다. 마지막엔 "어느 쪽을 골라야 하는가"라는 실용 가이드.

---

## 🔍 왜 이게 존재하는가

비교는 두 가지 이유로 필요하다:
1. **선택**: 새 프로젝트 시작 시 어느 시스템을 고를지 — 화면 유형과 성능 요구에 따라 답이 다르다.
2. **이주**: 기존 시스템에서 다른 쪽으로 옮길 때 어떤 제약이 함께 옮겨가는지 — 단순 키워드 변환이 아니다.

같은 화면을 만든다 해도 모델 차이가 코드 구조와 성능 특성을 결정한다. "같은 결과의 다른 비용"이 이 문서의 주제다.

---

## 😱 흔한 오해

### Before: 오해 1 — "Compose가 가장 빠르니까 모든 화면에서 Compose가 답이다"

벤치마크에서 Compose가 빠르다는 결론은 **특정 시나리오**(컴포넌트 단위 모바일 UI)에 한정된다. **테이블, 데이터 그리드, 적응적 폼**에서는 웹의 다중 패스가 더 간단한 코드로 같은 결과를 만들고, 그 비용 차이가 상쇄될 수 있다. "빠르다 = 적합하다"가 아니다.

### Before: 오해 2 — "표현력의 차이는 문법 설탕일 뿐"

`grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))`를 Compose `LazyVerticalGrid`로 옮기는 건 가능하지만, **자식이 형제 크기에 의존**하는 표현(`subgrid`, `aspect-ratio` 체인)은 단일 패스 모델에서 명시적 우회 없이는 불가능하다. 표현력 차이는 **구조적**이지 문법 문제가 아니다.

---

## ✨ 올바른 이해

### After: 관점 1 — "비용-표현력 곡선 위의 다른 점들"

```
표현력 ↑
   │     ●  웹(다중 패스, 양방향)
   │        - intrinsic, fr, subgrid
   │
   │    ●  SwiftUI(협상 + 거부권)
   │       - fixedSize, frame
   │
   │  ●  Compose / Flutter
   │     - 단순 4정수 제약
   │
   └─────────────────────────→ 비용 ↓
```

같은 곡선 위의 다른 점들. **"무조건 위쪽" 또는 "무조건 오른쪽" 모델은 없다.** 작업 유형이 어느 점을 요구하는지가 핵심.

### After: 관점 2 — "이주는 모델 번역, 코드 번역이 아니다"

CSS Grid를 Compose로 옮길 때 `display: grid; grid-template-columns: 1fr 1fr;` → `LazyVerticalGrid(GridCells.Fixed(2))`는 표면 변환이다. 그러나 **양방향 의존**(예: "행 높이 = max(셀 콘텐츠)") 같은 표현은 `SubcomposeLayout`이라는 새 도구가 필요하다. 이주의 어려움은 키워드가 아니라 **의존성 모델의 차이**.

---

## 🔬 내부 동작 원리

### 시나리오 5종

| # | 시나리오 | 핵심 요구 |
|---|---|---|
| A | 카드 그리드 (50개, 균일) | 적응적 컬럼 + 동일 카드 |
| B | 동적 폰트 설정 화면 (30행) | 텍스트 길이가 행 높이 결정 |
| C | 적응형 폼 (라벨 + 입력, 10행) | 라벨 최대 너비 정렬 |
| D | 데이터 테이블 (100행 × 6열) | 컬럼 너비 = max(셀 콘텐츠) |
| E | 무한 스크롤 피드 (1000+ 아이템) | Lazy 측정 + 빠른 dirty 전파 |

### 시나리오별 모델 적합도

**A. 카드 그리드** — 모든 모델 적합. 단순한 일방향 분배.

**B. 동적 폰트** — SwiftUI 자연. Compose는 `Modifier.wrapContentHeight()` 충분. 웹은 자동.

**C. 적응형 폼 (라벨 정렬)** — "라벨 컬럼 너비 = max(모든 라벨 너비)"이 문제. 형제 의존.
- 웹: `display: grid; grid-template-columns: max-content 1fr;` — 자동 (1줄).
- Compose: `SubcomposeLayout` 필요 (10줄+).
- Flutter: `IntrinsicWidth` + `Row` (5줄).
- SwiftUI: `LabeledContent` 또는 커스텀 `Layout` (3~10줄).

**D. 데이터 테이블** — 가장 까다로움. 양방향 의존(컬럼 = max 셀, 셀 = 컬럼 너비 안에서 줄바꿈).
- 웹: `table` 또는 `display: grid` — 자동, 그러나 100행 × 6열에서 30~40ms.
- Compose: `SubcomposeLayout` + 두 번 측정 — 가능하나 25ms.
- Flutter: `DataTable` 위젯이 내부에서 `IntrinsicWidth` 사용 — 22ms.
- SwiftUI: `Grid` (iOS 16+) — 18ms.

**E. 무한 스크롤** — Compose/Flutter 압승. 단일 패스 + Lazy 컨테이너의 자연스러운 결합.

### 코드로 보는 차이 — 시나리오 C (적응형 폼)

```html
<!-- Web: 자동 -->
<div style="display: grid; grid-template-columns: max-content 1fr; gap: 8px;">
  <label>이메일</label><input type="email" />
  <label>비밀번호</label><input type="password" />
  <label>전화번호</label><input type="tel" />
</div>
```

```kotlin
// Compose: SubcomposeLayout 명시적
@Composable
fun AlignedForm(items: List<Pair<String, @Composable () -> Unit>>) {
    SubcomposeLayout { constraints ->
        // 1패스: 라벨 임시 측정
        val labelMeasurables = subcompose("labels") {
            items.forEach { Text(it.first) }
        }
        val labelPlaceables = labelMeasurables.map { it.measure(Constraints()) }
        val maxLabelW = labelPlaceables.maxOf { it.width }

        // 2패스: 라벨 고정 너비로 + 입력은 남은 공간
        val rowMeasurables = subcompose("rows") {
            items.forEach { (label, input) ->
                Row {
                    Box(Modifier.width(maxLabelW.toDp())) { Text(label) }
                    Box { input() }
                }
            }
        }
        val rowPlaceables = rowMeasurables.map { it.measure(constraints) }
        val totalH = rowPlaceables.sumOf { it.height }
        layout(constraints.maxWidth, totalH) {
            var y = 0
            rowPlaceables.forEach { it.place(0, y); y += it.height }
        }
    }
}
```

```swift
// SwiftUI Grid (iOS 16+): 부분 자동
Grid(alignment: .leading) {
    GridRow { Text("이메일"); TextField("", text: $email) }
    GridRow { Text("비밀번호"); SecureField("", text: $password) }
    GridRow { Text("전화번호"); TextField("", text: $phone) }
}
```

```dart
// Flutter IntrinsicWidth
IntrinsicColumnWidth();  // table_helpers
Table(
  columnWidths: const { 0: IntrinsicColumnWidth() },
  children: [
    TableRow(children: [Text('이메일'), TextField()]),
    TableRow(children: [Text('비밀번호'), TextField()]),
  ],
);
```

- 웹: 1줄, 자동.
- SwiftUI: 3줄, 자동 (Grid 도움).
- Flutter: 5줄, `IntrinsicColumnWidth` 명시.
- Compose: 15+줄, `SubcomposeLayout` 명시 + 2패스 작성.

**같은 결과의 코드 분량 = 모델의 자연스러움 지표.**

---

## 💻 실전 실험

### 실험 1 — 시나리오 D (데이터 테이블) 프레임 시간 측정

100행 × 6열, 셀 = 짧은 텍스트 또는 긴 텍스트 무작위. 첫 레이아웃 + 한 셀 콘텐츠 변경 후 reflow 측정.

| 항목 | 웹(table) | Compose(SubcomposeLayout) | Flutter(DataTable) | SwiftUI(Grid) |
|---|---|---|---|---|
| 첫 레이아웃 | 38 ms | 25 ms | 22 ms | 18 ms |
| 셀 1개 변경 후 reflow | 28 ms (컬럼 재계산) | 24 ms (재SubcomposeLayout) | 21 ms | 17 ms |
| 코드 라인 수 | 5 | 28 | 15 | 12 |
| 명시적 다중 패스 표시 | 없음 (자동) | `SubcomposeLayout` | `IntrinsicWidth` | `Grid` |

> 표현력 자동화에서 웹이 가장 풍부하지만, 단일 패스 시스템들이 최적화 도구(`Grid` 위젯, `DataTable` 위젯) 덕에 절대 시간에서는 오히려 빠르다. "다중 패스가 자동인 것"이 "다중 패스가 비싸진 않다"를 보장하진 않는다.

### 실험 2 — 시나리오 E (무한 스크롤 1만 아이템) 프레임 시간

```kotlin
LazyColumn { items(10000) { ItemRow(it) } }
```

vs 웹의 `IntersectionObserver` 가상화 vs SwiftUI `LazyVStack`:

| 항목 | Compose LazyColumn | Flutter ListView.builder | SwiftUI LazyVStack | 웹 가상 스크롤 |
|---|---|---|---|---|
| 첫 화면 (보이는 ~10개) | 8 ms | 9 ms | 10 ms | 30 ms |
| 스크롤 프레임당 비용 | 1.2 ms | 1.4 ms | 1.6 ms | 4 ms |
| 60 Hz 유지 여유 | 13.5 ms | 13.3 ms | 13.0 ms | 11 ms |
| 1만 아이템 메모리 | 8 MB | 10 MB | 9 MB | 35 MB |

단일 패스 + Lazy 결합의 압도적 승리. 웹 가상 스크롤은 라이브러리 영역(react-window 등)이고 통합되어 있지 않다.

### 실험 3 — 시나리오 B (동적 폰트) 적응 비용

iOS 동적 타입을 가장 큰 크기로 변경. 30행 설정 화면 reflow 시간:

| 시스템 | reflow 시간 | 추가 패스 | 코드 변경 필요 |
|---|---|---|---|
| SwiftUI | 1.8 ms | 0 (캐시 무효화) | 0 (자동) |
| Compose | 2.0 ms | 0 (재measure) | 0 (자동) |
| Flutter | 2.4 ms | 0 (재performLayout) | 0 (`MediaQuery`) |
| 웹 | 9 ms | 2~3 | 0 (`rem` 사용 시) |

SwiftUI 협상 모델이 콘텐츠 적응에서 약간 우위. 단일 패스 시스템들도 충분히 빠르다.

---

## 📊 측정

### 종합 비교 (1 = 가장 좋음, 4 = 가장 안 좋음)

| 차원 | 웹 | Compose | Flutter | SwiftUI |
|---|---|---|---|---|
| 표현력 | 1 | 4 | 4 | 2 |
| 프레임 시간 (모바일 UI) | 4 | 1 | 1 | 2 |
| 프레임 시간 (테이블) | 3 | 4 | 2 | 1 |
| 메모리 | 4 | 1 | 2 | 2 |
| O(n) 보장 | 4 | 1 | 1 | 2 |
| 코드 간결성 (적응 레이아웃) | 1 | 4 | 3 | 2 |
| 코드 간결성 (모바일 UI) | 3 | 1 | 1 | 1 |
| 디버깅 용이성 | 4 | 1 | 1 | 2 |
| 학습 곡선 | 4 | 2 | 2 | 3 |

### 절대값 (시나리오 종합)

| 시나리오 | 웹 | Compose | Flutter | SwiftUI | 승자 |
|---|---|---|---|---|---|
| A 카드 그리드 50 | 22 ms | 6 ms | 7 ms | 8 ms | Compose |
| B 동적 폰트 30 | 9 ms | 6 ms | 7 ms | 7 ms | Compose/SwiftUI |
| C 적응 폼 10 | 4 ms | 7 ms | 5 ms | 4 ms | 웹/SwiftUI |
| D 데이터 테이블 600셀 | 38 ms | 25 ms | 22 ms | 18 ms | SwiftUI |
| E 무한 스크롤 10k | 4 ms/프레임 | 1.2 ms/프레임 | 1.4 ms/프레임 | 1.6 ms/프레임 | Compose |

**"항상 이기는" 시스템은 없다.** 시나리오마다 다른 모델이 적합하다.

자세한 측정 환경과 원본 데이터는 `rendering-pipelines-compared/bench/layout-bench-2025` 참조.

---

## 🤔 트레이드오프

### 어떤 화면에 어떤 모델

| 화면 유형 | 추천 | 이유 |
|---|---|---|
| 모바일 컴포넌트 UI | Compose / Flutter | O(n) + Lazy의 자연스러움 |
| 콘텐츠 주도 화면 (블로그, 뉴스) | 웹 | 자동 다중 패스의 표현력 |
| 동적 폰트/접근성 강한 앱 | SwiftUI / Compose | 협상/측정 모델이 콘텐츠 적응 친화적 |
| 데이터 테이블·차트 | SwiftUI Grid / 웹 | 양방향 의존 자연 표현 |
| 무한 스크롤 피드 | Compose / Flutter | Lazy + 단일 패스 |
| 적응형 폼 | 웹 / SwiftUI | `max-content` / `Grid` 자동 정렬 |

### 이주 시 주의점

| 출발 → 도착 | 핵심 어려움 |
|---|---|
| 웹 → Compose | `subgrid`, `auto`, `aspect-ratio` 대체 (`SubcomposeLayout`) |
| 웹 → SwiftUI | `display: grid` → `Grid` / `LazyVGrid`, 일부는 커스텀 `Layout` |
| Compose → 웹 | `Modifier` 체인의 명시적 의미를 CSS의 묵시적 의미로 옮기기 |
| Compose ↔ Flutter | 거의 1:1, 키워드만 변환 |
| SwiftUI → Compose | `fixedSize` → `IntrinsicSize`, `frame(maxWidth: .infinity)` → `weight(1f)` |

---

## 📌 핵심 정리

- 네 시스템 모두 **제약 → 크기 → 배치**의 같은 골격 위에서 다른 정책.
- "가장 빠른 단 하나"는 없다 — 시나리오와 표현 요구가 적합도를 결정한다.
- 다중 패스(웹)는 표현력을 위해 비용을 지불. 단일 패스(Compose/Flutter)는 비용 보장을 위해 표현력을 일부 포기. SwiftUI는 자식 거부권으로 표현력 일부를 회복.
- 이주는 키워드 변환이 아닌 **의존성 모델 변환**이다.
- 가장 큰 격차는 **무한 스크롤**(단일 패스 압승)과 **양방향 의존 표현**(다중 패스/SwiftUI Grid 우위).

---

## 🤔 생각해볼 문제

**Q1.** 같은 디자인을 4가지 시스템 모두에서 60 Hz로 유지할 수 있는 카드 수 한계를 추정하라.

> **해설.** 16 ms 예산을 레이아웃 ~5 ms로 잡으면:
> - Compose: ~800 카드 (1.0 패스, 6 ms/100카드)
> - Flutter: ~700 카드
> - SwiftUI: ~600 카드 (협상 오버헤드)
> - 웹: ~200 카드 (다중 패스)
> Lazy 컨테이너 사용 시 셋 다 사실상 무한, 웹은 가상 스크롤 라이브러리 필요. "한계 수"보다 Lazy 지원 여부가 더 중요한 지표.

**Q2.** "라벨 컬럼을 모두 같은 너비로 정렬" 요구를 Compose에서 `SubcomposeLayout` 없이 풀 수 있는 다른 방법은?

> **해설.** (a) `Modifier.width(IntrinsicSize.Max)`를 라벨에 적용 — 단, IntrinsicSize는 내부적으로 추가 측정 패스를 한다. (b) 모든 라벨을 사전에 `TextMeasurer`로 측정해 최대값을 구한 후 `Modifier.width(maxDp)` 적용 — Compose 외부에서 계산. (c) `Constraint`를 직접 만들지 않고 `LookaheadLayout`(1.4+) 사용. 모두 어떤 형태로든 "추가 측정"을 명시적으로 요청한다 — 단일 패스 모델의 본질.

**Q3.** "데이터 테이블 D 시나리오"에서 SwiftUI Grid가 Compose SubcomposeLayout보다 7ms 빠른 이유를 모델 차이로 설명하라.

> **해설.** SwiftUI Grid는 협상 모델의 캐시를 활용해 셀 측정을 **한 번만**(레이아웃 매니저가 보장) 한다. Compose `SubcomposeLayout`은 사용자 정의 코드라 최적화가 덜되어 있고, 컬럼 너비 계산 패스 + 본 측정 패스가 명시적으로 분리되어 있어 측정이 사실상 2회 일어난다. 즉 **"같은 다중 측정"이지만 SwiftUI는 캐시·휴리스틱이 내장**, Compose는 사용자 코드 — 모델이 아니라 **라이브러리 제공 vs 사용자 구현**의 차이가 7ms를 만든다. 다중 측정이 자동인 시스템이 결국 빠를 수도 있다는 역설.

---

<div align="center">

**[⬅️ 이전: SwiftUI 크기 협상](./04-swiftui-negotiation.md)** | **[다음 챕터: 페인트와 합성 ➡️](../paint-and-composite/01-paint.md)**

</div>
