# 선언적 UI의 수렴 — React·Compose·SwiftUI·Flutter는 왜 같은 모델로 모였는가

---

## 🎯 핵심 질문

- 왜 2013년 이후 거의 모든 새 UI 프레임워크는 `UI = f(state)`로 수렴했는가?
- React가 시작한 패러다임을 Compose·SwiftUI·Flutter는 *왜* 채택했는가, 단순한 유행인가?
- "선언적"이라는 같은 단어 아래에서 네 프레임워크의 의미는 어떻게 다른가?
- 이 수렴이 *비교를 의미 있게* 만드는 이유는 무엇인가?
- 선언적 모델이 5단계 파이프라인의 어느 단계와 가장 깊이 결합되는가?

---

## 🔍 왜 이게 존재하는가

2010년대 초까지 UI는 *명령형*이었다. 버튼을 만들고, 핸들러를 달고, 상태가 바뀌면 위젯을 직접 수정했다.

```java
// Android (View 시스템, 명령형)
TextView text = findViewById(R.id.label);
button.setOnClickListener(v -> {
    counter++;
    text.setText("Count: " + counter);  // ← 직접 위젯 수정
});
```

```swift
// iOS UIKit (명령형)
@IBOutlet var label: UILabel!
@IBAction func tapped() {
    counter += 1
    label.text = "Count: \(counter)"  // ← 직접 위젯 수정
}
```

```javascript
// jQuery 시대 웹 (명령형)
$('#btn').click(() => {
    counter++;
    $('#label').text('Count: ' + counter);  // ← 직접 DOM 수정
});
```

문제: 상태가 N개, 위젯이 M개라면 N×M 가지 동기화 경로가 생긴다. *상태와 화면이 어긋날 자유도*가 폭발한다. 버그의 90%가 이 어긋남에서 나왔다.

React가 2013년에 제안한 해법: "**화면을 상태의 함수로 정의해라. 변화는 프레임워크가 계산한다.**" `view = render(state)`. 같은 입력에는 같은 출력. 동기화는 사람이 아니라 diff 알고리즘이 한다.

이후 10년에 걸쳐 Compose·SwiftUI·Flutter가 *독립적으로* 같은 결론에 도달했다. 이 수렴이 우연이 아니라 *동일 문제에 대한 동일 해법*이라는 게 이 문서의 주장이다.

---

## 😱 흔한 오해

### Before: 오해 1 — "선언적 UI는 React가 발명했고 나머지는 따라한 것"

```javascript
// React 2013
function Counter({ count }) {
  return <div>{count}</div>;
}
```

이걸 보고 "Compose, SwiftUI는 React의 모방"이라 단정하는 시각. 사실 선언적 UI의 뿌리는 더 깊다 — Elm(2012), Reactive Cocoa(2012), HTML+CSS 자체가 선언적 모델이다. React는 *명령형이 지배하던 JS 생태계에서* 선언적 모델을 대중화시킨 *촉매*였다. Compose·SwiftUI·Flutter는 각각 자기 플랫폼의 명령형 한계를 *독립적으로* 깨려고 시도한 결과다.

### Before: 오해 2 — "선언적이라고 하지만 결국 내부는 명령형"

```kotlin
// Compose: 내부적으로는 Canvas.drawRect() 같은 명령형 API를 부른다
@Composable
fun Box(modifier: Modifier) {
    Layout(...) { /* 결국 명령형 그리기 */ }
}
```

이건 *맞지만 잘못된 결론*을 부른다. "어차피 내부가 명령형이면 선언적 껍데기는 의미 없다"는 결론. 핵심은 *경계*다. 개발자의 사고 모델과 프레임워크 내부 모델은 다를 수 있고, 다른 게 정상이다. 어셈블리어가 결국 트랜지스터를 켜고 끄는 것이라고 해서 C 언어가 의미 없는 게 아니다.

---

## ✨ 올바른 이해

### After: 올바른 관점 1 — 선언적 UI는 *동일한 4가지 약속*을 공유한다

| 약속 | Compose | SwiftUI | Flutter | React |
|---|---|---|---|---|
| 1. UI는 상태의 함수 | `@Composable fun` | `var body: some View` | `Widget build()` | `function Component()` |
| 2. 변경은 프레임워크가 계산 | Recomposition | DiffableData | Element diff | Reconciliation |
| 3. 트리는 가볍게 재생성 | Slot Table | ViewGraph | Widget Tree | Virtual DOM |
| 4. 무거운 객체는 보존 | LayoutNode | ViewGraph node | RenderObject | DOM/Host |

```kotlin
@Composable fun Counter(count: Int) { Text("Count: $count") }
```
```swift
struct Counter: View { let count: Int; var body: some View { Text("Count: \(count)") } }
```
```dart
class Counter extends StatelessWidget { final int count; Widget build(c) => Text("Count: $count"); }
```
```javascript
function Counter({ count }) { return <Text>Count: {count}</Text>; }
```

네 코드는 *놀랍게 닮았다*. 우연이 아니라 같은 4가지 약속의 표현이기 때문.

### After: 올바른 관점 2 — 선언적 모델은 5단계 중 "빌드" 단계의 *언어*다

```
   상태 변경
      ↓
┌────────────────────┐
│ 빌드(Build)        │ ← 여기가 선언적 모델의 영역
│   "UI = f(state)"  │
└────────────────────┘
      ↓
   레이아웃 / 페인트 / 합성 / GPU  ← 이 이후는 명령형 / 시스템 영역
```

선언적 모델이 약속하는 건 *빌드 단계의 작성 경험*뿐이다. 레이아웃 이후는 어느 플랫폼이든 시스템이 결정한다. 그래서 *후행 단계는 그대로 비교 가능*하고, *선행(빌드) 단계만 표면이 다르다*.

---

## 🔬 내부 동작 원리

### 1. 같은 문제, 네 가지 메모이제이션 전략

선언적 UI의 핵심 도전은 "*UI를 매번 다시 만들면 너무 비싸다*"다. 네 프레임워크는 모두 *결과를 캐싱*해 해결한다 — 캐싱 단위만 다르다.

```
React:    컴포넌트 인스턴스 + Hook 슬롯
Compose:  Slot Table의 Group ID + remember 슬롯
SwiftUI:  AttributeGraph 노드 + @State 박스
Flutter:  Element 트리 + State 객체
```

```
   상태 변경
       ↓
  ┌─────────────┐     ┌─────────────┐
  │ 새 트리 생성 │ ──→ │ 이전 트리 비교│ ──→ "이 부분만 갱신"
  └─────────────┘     └─────────────┘
        가벼움             diff 알고리즘
```

자세한 내부 메커니즘은 `jetpack-compose-internals-deep-dive`(Slot Table), `swiftui-internals-deep-dive`(AttributeGraph), `flutter-deep-dive`(Element diff) 참조.

### 2. 같은 위험, 네 가지 함정

선언적 UI는 *재호출이 자주 일어나는* 모델이라 "*재호출이 비싸지면*" 무너진다. 네 프레임워크 모두 *안정성(stability)*과 *동등성(equality)*이라는 같은 문제를 안는다.

```kotlin
// Compose: Stable 아닌 람다 → 매번 재구성
Button(onClick = { vm.click() }) { ... }  // ← 람다 인스턴스가 매번 새것
```

```swift
// SwiftUI: View가 새로 만들어지면 child의 @State도 재생성 위험
struct Parent: View {
    var body: some View { Child(id: UUID()) }  // ← id 매번 바뀜 → child 폐기/재생성
}
```

```dart
// Flutter: Key 없는 리스트 → diff가 잘못된 매칭
ListView(children: items.map((i) => CardWidget(i)).toList())  // ← Key 없음
```

```jsx
// React: 매번 새 객체를 prop으로 → memo 무력화
<Child style={{ color: 'red' }} />  // ← style 객체 매번 새것
```

*표면 문법은 다르지만 함정은 정확히 같은 자리*에 있다.

### 3. 같은 진화: "Hook" 또는 그 사촌

상태를 어디에 둘 것인가? React가 Hook을 도입한 뒤(2018), 다른 셋도 *기능적으로 같은 메커니즘*에 도달했다.

```javascript
const [count, setCount] = useState(0);                   // React
```
```kotlin
var count by remember { mutableStateOf(0) }              // Compose
```
```swift
@State private var count = 0                             // SwiftUI
```
```dart
// Flutter는 StatefulWidget으로 시작했지만 flutter_hooks/Riverpod이 같은 모델로 진화
final count = useState(0);
```

모두 "함수가 매번 호출되어도 *상태는 호출 사이에 보존된다*"라는 약속을 제공한다. 보존 메커니즘은 다르지만(슬롯 인덱스 vs @State 박스 vs Element 위치) 사용자 경험은 같다.

### 4. 같은 출력: 5단계 파이프라인의 "빌드" 입력으로 들어간다

```
@Composable      ──┐
var body         ──┤──→  [트리]  ──→  레이아웃 → 페인트 → 합성 → GPU
Widget build()   ──┤
function()       ──┘
```

표면 언어가 무엇이든 결과물은 *불변 트리 또는 그래프 하나*. 이 출력 동질성 덕분에 우리는 *이후 4단계*를 같은 프레임으로 비교할 수 있다.

---

## 💻 실전 실험

### 실험 1: 같은 카운터를 4 플랫폼에서 작성하고 "재호출 빈도" 측정

```kotlin
// Compose
@Composable fun App() {
    var n by remember { mutableStateOf(0) }
    Log.d("BUILD", "App called")           // 출력 횟수 관찰
    Column { Text("$n"); Button({ n++ }) { Text("+") } }
}
```

```swift
// SwiftUI
struct App: View {
    @State var n = 0
    var body: some View {
        let _ = print("body called")        // 출력 횟수 관찰
        VStack { Text("\(n)"); Button("+") { n += 1 } }
    }
}
```

```dart
// Flutter
class _S extends State<App> {
    int n = 0;
    Widget build(c) {
        print("build called");              // 출력 횟수 관찰
        return Column(children: [Text("$n"), TextButton(onPressed: () => setState(() => n++), child: Text("+"))]);
    }
}
```

측정 포인트: 버튼을 10번 누르면 *어느 함수가 몇 번 호출되는가*. Compose의 *Restartable* 단위, SwiftUI의 *body* 단위, Flutter의 *build* 단위가 어떻게 다른지 직접 비교.

### 실험 2: "Stable 아닌 람다"의 비용 측정

같은 화면에서 콜백을 (a) 매번 새 람다, (b) `remember`/`useCallback`/`@MainActor` 으로 안정화해 비교. 4 플랫폼 모두에서 *재호출 수*가 차이 나는지 측정.

---

## 📊 측정

| 항목 | React | Compose | SwiftUI | Flutter |
|---|---|---|---|---|
| 출시 | 2013 | 2021 | 2019 | 2018 |
| 빌드 함수명 | `function()` | `@Composable fun` | `var body` | `Widget build()` |
| 트리 보존 단위 | Fiber | Slot Group | Attribute node | Element |
| 상태 API | useState | remember | @State | StatefulWidget |
| Diff 단위 | Component | Group | Subgraph | Element |
| Stable 자동 추론 | ❌ (memo 수동) | ✅ (compiler) | ✅ (Equatable) | ❌ (key 수동) |
| 빌드 단계 평균 시간 | 1~3ms | 0.5~2ms | 0.3~1.5ms | 1~3ms |

수치는 단순 화면 기준 *경향성*이며, 자세한 측정은 후속 챕터(`build-and-reconciliation/`).

---

## 🤔 트레이드오프

✅ **선언적 모델의 공통 장점**
- 상태-화면 불일치 버그가 *구조적으로* 제거됨
- 컴포넌트 단위 재사용/테스트가 쉬워짐
- 빌드 단계 코드가 *결정적*이라 추론과 디버깅이 단순
- 4 플랫폼 간 멘탈 모델 *이식성*이 커짐

❌ **공통 단점**
- 재호출 비용 관리(stability, memoization)라는 *새로운 종류의 문제*가 생김
- 명령형이면 단순했을 일들(에니메이션, 포커스 이동)이 "선언으로 표현하기" 위해 우회 API 필요
- 내부 메커니즘이 복잡해 *마법처럼* 보일 때가 있음

언제 명령형으로 회귀하는가:
- Compose: `Modifier.drawWithCache`로 캔버스 직접 그리기
- SwiftUI: `UIViewRepresentable`로 UIKit 끌어오기
- Flutter: `CustomPainter`, `RenderBox` 직접 구현
- React: `useRef`로 DOM 직접 조작

즉, *완전한 선언만이 정답*은 아니고, *명령형 탈출구*는 4 플랫폼 모두 제공한다.

---

## 📌 핵심 정리

1. **선언적 UI는 동시다발적 수렴이다** — 유행이 아니라 같은 문제에 대한 동일 해법.
2. **공통 4약속**: UI=f(state), 변경 자동 계산, 가벼운 트리, 무거운 객체 보존.
3. **차이는 빌드 단계 표면에 국한**된다 — 레이아웃 이후 4단계는 같은 프레임으로 비교 가능.
4. **공통 함정**: stability/equality. 표면 문법이 달라도 함정 위치는 같다.
5. **공통 진화**: 상태 후크 (useState ↔ remember ↔ @State).
6. **공통 탈출구**: 4 플랫폼 모두 *명령형으로 내려가는 문*을 제공.
7. **이 수렴이 이 레포의 정당성**이다 — 비교 가능하려면 비교 대상이 *같은 모델*이어야 한다.

---

## 🤔 생각해볼 문제

**Q1.** Compose는 컴파일러가 *자동으로* stability를 추론하지만, React는 수동 `memo`/`useMemo`가 필요하다. 이 차이는 두 프레임워크의 *언어적 토대* 때문이다. 왜 컴파일러 추론이 JS에서 어려운가?

**Q2.** SwiftUI의 `@State`와 Compose의 `remember`는 "*함수가 다시 호출되어도 보존되는 상태*"라는 같은 약속을 제공한다. 그러나 보존 메커니즘은 다르다. 두 방식의 차이가 *for 루프 안의 상태*에서 어떻게 드러나는가?

**Q3.** 선언적 UI는 빌드 단계의 약속이지만, 애니메이션은 *시간에 따라 매 프레임* 빌드 단계가 다시 도는 것을 의미한다. Compose `animateFloatAsState`, SwiftUI `withAnimation`, Flutter `AnimationController`는 어떻게 *60번/초 재호출*을 감당하는가?

> 💡 **해설**
>
> **Q1.** JS는 동적 타입이라 컴파일 타임에 "이 함수의 입력이 동일한가"를 *정확히* 결정할 수 없다. Kotlin은 정적 타입 + `data class`로 구조적 동등성이 잘 정의되고, Compose 컴파일러 플러그인이 모든 매개변수 타입을 검사해 Stable 여부를 추론할 수 있다. SwiftUI도 Swift의 `Equatable` 자동 합성 덕분에 유사한 추론이 가능하다. JS의 동등성은 참조 비교가 기본이고, 깊은 비교는 런타임 비용이 커서 React는 사용자에게 책임을 넘긴다.
>
> **Q2.** Compose `remember`는 *Slot Table의 호출 위치(인덱스)*로 상태를 찾는다 — `for (i in 0..n)` 안의 `remember`는 i에 따라 다른 슬롯을 차지한다. SwiftUI `@State`는 *View 인스턴스에 박스로 부착*되므로 ForEach 안에서는 id로 매핑해야 한다. 결과: Compose는 *동적 개수*에 자연스럽지만, SwiftUI는 명시적 id가 필요. Flutter는 Element 트리 위치로 매핑하므로 `Key`가 같은 역할을 한다.
>
> **Q3.** 모두 *상태 객체*를 도입해 매 프레임 새 값을 emit한다. 상태 객체는 "이 컴포저블/뷰/위젯만 다시 빌드해라"라는 *세밀 무효화*를 가능하게 한다. Compose는 `State<Float>` 읽기를 추적하는 그 컴포저블만 무효화. SwiftUI는 AttributeGraph가 의존 노드만 무효화. Flutter는 `AnimatedBuilder`가 자신의 build만 다시 호출. 즉, *전체 트리 재빌드가 아닌 핀포인트 재빌드*가 60fps 애니메이션의 비결이다.

---

<div align="center">

**[⬅️ 이전: 공통 다섯 단계](./01-five-stages.md)** | **[다음: 두 갈래 ➡️](./03-two-branches.md)**

</div>
