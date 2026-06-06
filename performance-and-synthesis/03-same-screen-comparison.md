# 같은 화면 비교 — 4플랫폼으로 만든 스크롤 + 애니메이션

---

## 🎯 핵심 질문

> **"동일한 UI — 스크롤되는 카드 리스트 + 카드 안의 페이드/스케일 애니메이션 — 을 Browser·Compose·SwiftUI·Flutter로 각각 구현하면, 단계별 프레임 비용은 어떻게 다른가? 같은 UI인데 왜 다를까?"**

아래에 같은 사양의 4 구현(Browser/Compose/SwiftUI/Flutter)을 코드 스니펫으로 나란히 싣고, 그 구현을 단계별로 측정해 **같은 시각적 결과**가 **다른 단계 분포**로 만들어지는 양상을 보여준다.

---

## 🔍 왜 이게 존재하는가

말로 비교하면 끝없는 종교 전쟁이 된다. "Compose가 빠르다", "SwiftUI가 native라 좋다", "Flutter가 일관성 있다" 같은 주장은 화면 한 장의 측정 앞에서 더 구체적인 대화로 바뀐다. 이 챕터의 목적은 어느 것이 "이긴다"고 선언하는 것이 아니라, 같은 화면도 5단계 안에서 시간이 다르게 분포한다는 것을 보여주는 것이다.

---

## 😱 흔한 오해

### Before: "벤치마크는 절대 수치로 비교한다"

각 플랫폼이 도는 디바이스, OS 버전, 빌드 모드가 다르면 절대값 비교는 의미 없다. 같은 디바이스에서 같은 빌드 모드(release/profile)로 측정해도, 측정 도구의 오버헤드 자체가 다르다. 의미 있는 비교는 **단계 분포의 형태**, 즉 "어디에 시간이 몰리는가"다.

### Before: "한 번 측정하면 결론이 난다"

성능 측정은 한 번으로 끝나지 않는다. 첫 프레임, 평균, p95, p99가 다 다르다. 첫 실행 시에는 셰이더 컴파일, JIT 워밍업, 폰트 로딩이 끼어 있다. 의미 있는 비교는 **워밍업 후 30초 이상의 분포**다.

---

## ✨ 올바른 이해

### After: "같은 화면, 다른 단계 분포"

같은 카드 리스트라도 다음과 같이 단계가 다르게 분포한다 — 측정 결과는 기기마다 다르지만 **분포의 모양**은 비슷한 경향을 보인다.

```
[같은 화면, 4플랫폼의 단계 분포 — 예시 모양]
              빌드  레이아웃  페인트  합성
Browser     : ███   █          ██     █
Compose     : ██    ██         █      █
SwiftUI     : ██    █          █      ██
Flutter     : ██    ██         █      █
```

(절대 막대 길이가 아니라 **상대 비중**으로 읽는다.)

### After: "분포가 다른 이유는 아키텍처 차이"

- Browser는 JS 엔진 위에 가상 DOM이 있어 빌드 비중이 크다.
- Compose는 measure/layout 패스가 한 번 보장이라 레이아웃이 안정적.
- SwiftUI는 Core Animation/Metal에 의존해 합성이 길어질 수 있다.
- Flutter는 자체 Skia/Impeller 엔진에 모든 단계를 직접 통과시켜 분포가 평탄.

---

## 🔬 내부 동작 원리

### 사양 정의 — "같은 화면"의 정의

```
[테스트 화면 사양]
- 카드 200개 (각 카드 = 이미지 + 제목 + 부제 + 버튼)
- 세로 스크롤
- 각 카드는 화면 진입 시 0.3초 페이드 + 스케일(0.95 → 1.0)
- 60fps 목표, 16.67ms 예산
- 3초간 가운데 속도로 스크롤
- 측정 대상: p50/p95/p99 프레임 시간, 놓친 프레임 비율
```

### 1) Browser/React 구현

```jsx
function CardList({ items }) {
  return (
    <div style={{ height: '100vh', overflow: 'auto' }}>
      {items.map(item => (
        <Card key={item.id} item={item} />
      ))}
    </div>
  );
}

const Card = React.memo(function Card({ item }) {
  return (
    <div className="card fade-in">
      <img src={item.image} loading="lazy" />
      <h3>{item.title}</h3>
      <p>{item.subtitle}</p>
      <button>Open</button>
    </div>
  );
});
```

```css
.card { will-change: opacity, transform; }
.fade-in { animation: fade 0.3s ease-out; }
@keyframes fade {
  from { opacity: 0; transform: scale(0.95); }
  to   { opacity: 1; transform: scale(1.0); }
}
```

- **단계 비중**: 빌드(가상 DOM diff) 큼, 레이아웃 작음(고정 크기), 페인트 중간, 합성 작음(CSS 애니메이션이 GPU 합성).
- **함정**: `will-change`를 안 주면 페인트 비중이 커진다. 줘도 너무 많이 주면 GPU 메모리 폭증.

### 2) Compose 구현

```kotlin
@Composable
fun CardList(items: List<Item>) {
  LazyColumn {
    items(items, key = { it.id }) { item ->
      Card(item)
    }
  }
}

@Composable
fun Card(item: Item) {
  var visible by remember { mutableStateOf(false) }
  LaunchedEffect(Unit) { visible = true }
  val alpha by animateFloatAsState(if (visible) 1f else 0f)
  val scale by animateFloatAsState(if (visible) 1f else 0.95f)

  Row(
    Modifier
      .graphicsLayer { this.alpha = alpha; scaleX = scale; scaleY = scale }
      .fillMaxWidth().padding(8.dp)
  ) {
    AsyncImage(model = item.image, contentDescription = null)
    Column { Text(item.title); Text(item.subtitle) }
    Button(onClick = {}) { Text("Open") }
  }
}
```

- **단계 비중**: 빌드(Composer 재구성) 중간, 레이아웃(LazyColumn 측정) 중간, 페인트 작음, 합성(graphicsLayer = RenderNode) 작음.
- **포인트**: `graphicsLayer`로 별도 RenderNode를 만들어 합성으로 애니메이션을 처리 — 레이아웃을 무효화하지 않는다.

### 3) SwiftUI 구현

```swift
struct CardList: View {
  let items: [Item]
  var body: some View {
    ScrollView {
      LazyVStack {
        ForEach(items) { item in
          CardView(item: item)
        }
      }
    }
  }
}

struct CardView: View {
  let item: Item
  @State private var visible = false
  var body: some View {
    HStack {
      AsyncImage(url: item.imageURL)
      VStack { Text(item.title); Text(item.subtitle) }
      Button("Open") {}
    }
    .opacity(visible ? 1 : 0)
    .scaleEffect(visible ? 1 : 0.95)
    .onAppear {
      withAnimation(.easeOut(duration: 0.3)) { visible = true }
    }
  }
}
```

- **단계 비중**: 빌드(body) 중간, 레이아웃 작음, 페인트 작음, 합성(Core Animation) 약간 큼 — 모든 셀이 CALayer 위에 그려지고 Core Animation이 트랜잭션을 커밋해야 한다.
- **포인트**: `.opacity`/`.scaleEffect`는 CALayer 속성으로 매핑되어 GPU 합성에서 처리. body 재호출은 발생하지 않는다.

### 4) Flutter 구현

```dart
class CardList extends StatelessWidget {
  final List<Item> items;
  const CardList({super.key, required this.items});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: items.length,
      itemBuilder: (_, i) => CardWidget(item: items[i]),
    );
  }
}

class CardWidget extends StatefulWidget {
  final Item item;
  const CardWidget({super.key, required this.item});
  @override
  State<CardWidget> createState() => _CardWidgetState();
}

class _CardWidgetState extends State<CardWidget>
    with SingleTickerProviderStateMixin {
  late final AnimationController _c =
      AnimationController(vsync: this, duration: const Duration(milliseconds: 300))..forward();
  @override
  Widget build(BuildContext context) {
    return FadeTransition(
      opacity: _c,
      child: ScaleTransition(
        scale: Tween(begin: 0.95, end: 1.0).animate(_c),
        child: Row(children: [
          Image.network(widget.item.image),
          Column(children: [Text(widget.item.title), Text(widget.item.subtitle)]),
          TextButton(onPressed: () {}, child: const Text('Open')),
        ]),
      ),
    );
  }
}
```

- **단계 비중**: 빌드(위젯 트리) 중간, 레이아웃(RenderObject 측정) 중간, 페인트 중간, 합성 작음.
- **포인트**: `FadeTransition`/`ScaleTransition`은 Tween 값을 RenderObject에 직접 반영 — `setState`를 부르지 않아 빌드를 재실행하지 않는다.

### 5) 분포 비교 — 같은 화면, 다른 모양

```
[프레임 한 장의 단계 분포 — 4플랫폼 (예시 추세)]

Browser  ┃ █████ Scripting  █ Layout  ██ Paint    █ Composite
Compose  ┃ ████ Composition  ██ Layout  █ Draw    █ RenderThread
SwiftUI  ┃ ████ Body        █ Layout   █ Paint    ██ Commit
Flutter  ┃ ████ Build       ██ Layout  █ Paint    █ Raster
         └──────────────────────────────────────────────────
         0ms                                            16.67ms
```

이 모양은 디바이스/측정 도구에 따라 달라지지만, 경향은 동일하게 관찰된다.

---

## 💻 실전 실험

### 실험 1 — 동일 사양으로 4플랫폼 측정

위 4 구현 코드 스니펫을 같은 디바이스(혹은 같은 시뮬레이션)에서 측정한다. 동일 사양: 카드 200개, 60fps 목표, 5초간 자동 스크롤 + 페이드/스케일 애니메이션.

```
측정 절차
1) release/profile 빌드
2) 첫 3초는 워밍업으로 버림
3) 다음 30초간 일정 속도 스크롤
4) p50/p95/p99 프레임 시간 기록
5) 가장 긴 단계 기록
```

### 실험 2 — "최악" 만들기

같은 화면에 일부러 다음을 넣고 어느 플랫폼이 어디서 가장 무너지는지 본다.

- 카드마다 `box-shadow`/`Modifier.shadow`/`.shadow`/`BoxShadow` 4개씩 → 페인트 비용 폭증
- 카드 내부에 `BackdropFilter`(Flutter) / `.blur`(SwiftUI) / `Modifier.blur`(Compose) / `filter: blur` (Browser) → saveLayer/오프스크린 패스
- 카드 안에서 `setState`/`mutableStateOf`/`@Published`를 매 16ms마다 갱신 → 빌드 폭주

각 플랫폼의 약점이 다르게 드러난다.

### 실험 3 — "최적화" 적용

같은 화면에 다음을 적용해 개선폭을 본다.

- Browser: `React.memo`, `content-visibility: auto`, virtualized list
- Compose: `key`, `LazyColumn` + `derivedStateOf`, `graphicsLayer` 활용
- SwiftUI: `EquatableView`, `id(_)` 안정화, `drawingGroup()`
- Flutter: `const`, `RepaintBoundary`, `AutomaticKeepAliveClientMixin`

---

## 📊 측정

| 플랫폼 | 가장 비중 큰 단계 (경향) | 가장 비중 작은 단계 |
|--------|----------------------|--------------------|
| Browser/React | 빌드(Scripting) | 합성(GPU) |
| Compose | 빌드 + 레이아웃 | 페인트 |
| SwiftUI | 빌드 + 합성(Commit) | 레이아웃 |
| Flutter | 빌드 + 레이아웃 + 페인트가 비교적 평탄 | (없음 — 분포 평탄) |

**경향 설명** (이유):
- Browser는 JS의 빌드(가상 DOM)가 크다.
- Compose는 measure/layout이 의무라 안정적.
- SwiftUI는 Core Animation에 모든 그리기를 위임해 commit이 길어질 수 있다.
- Flutter는 자체 엔진으로 5단계를 직접 통과해 분포가 평탄하다.

---

## 🤔 트레이드오프

- **분포 평탄 vs 한 단계 폭주**: Flutter는 분포가 평탄해 "어디를 고쳐야 할지" 모를 때 어려움. Browser는 빌드가 명확히 크기 때문에 가지치기 효과가 크다.
- **합성 위임 vs 직접 그리기**: SwiftUI는 Core Animation 덕분에 GPU 합성이 매끄럽지만 commit 비용이 따라온다. Flutter는 직접 그려 일관성을 얻지만 GPU 메모리/대역 직접 책임.
- **벤치마크 일반화의 한계**: 카드 200개 + 페이드/스케일이라는 특정 시나리오의 결과다. 화면이 바뀌면 분포도 바뀐다.
- **측정 비용**: 4플랫폼 동시 측정은 비용이 크다. 보통 가장 자주 쓰는 플랫폼 하나만 깊게 보고 나머지는 분기점에서만 확인한다.

---

## 📌 핵심 정리

- 같은 화면도 4플랫폼에서 단계 분포가 다르다.
- Browser는 빌드 비중이 크고, SwiftUI는 합성 비중이 크고, Flutter는 분포가 평탄하다.
- 절대값 비교는 위험, 분포 모양과 가장 긴 단계 비교가 유의미하다.
- 측정은 release/profile, 워밍업 후, 같은 디바이스에서.
- 결국 "어느 단계에서 시간을 쓰는가"가 플랫폼의 성격을 가장 잘 보여준다.

---

## 🤔 생각해볼 문제

**Q1.** 같은 카드 화면을 React로 만들었을 때 Scripting이 길다. 어디부터 보는가?
> React DevTools Profiler. 카드 컴포넌트가 매 프레임 리렌더되는지, `React.memo` 적용 후에도 props 비교가 새 객체를 만드는지 확인. 자식 props로 inline 객체/함수를 넘기지 않는지 본다.

**Q2.** SwiftUI 카드 리스트에서 Commit이 길다. 가장 먼저 의심할 것은?
> 셀 안의 그림자/블러/마스크. CALayer가 오프스크린 렌더 패스를 만들면 commit이 길어진다. `drawingGroup()`으로 일부 영역을 비트맵 캐시로 합치거나, 그림자를 단순화한다.

**Q3.** Flutter에서 분포가 평탄해서 어디를 고칠지 어렵다. 어떻게 좁히는가?
> Frame Analysis가 자동 분해해주는 Build/Layout/Paint/Raster 중 가장 긴 것부터. 다음에 Perfetto 트레이스로 그 단계 내부의 가장 비싼 함수를 찾는다. 그래도 평탄하면 화면 전체를 단순화하면서 한 컴포넌트씩 추가해 분기점을 찾는다.

---

<div align="center">

**[⬅️ 이전: jank 도구](./02-jank-tools.md)** | **[다음: 트레이드오프 종합 ➡️](./04-tradeoffs-summary.md)**

</div>
