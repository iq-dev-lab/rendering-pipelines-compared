# 나란히 — 리스트 1항목 변경을 4플랫폼이 어떻게

---

## 🎯 핵심 질문

- *완전히 같은 시나리오*("100개 리스트의 50번째 항목 텍스트가 바뀐다")를 네 플랫폼이 각각 어떻게 처리하는가?
- 변경의 *파급 범위*가 시각화로 보면 얼마나 다른가?
- 각 플랫폼의 함정(키 누락, memo 누락, stability 실패, 큰 body)이 *이 시나리오*에서 어떻게 드러나는가?
- 네 가지 답을 *하나의 그림*으로 나란히 놓았을 때 무엇이 보이는가?
- 다음 챕터(레이아웃)로 넘어갈 때 *어떤 가정*을 들고 가는가?

---

## 🔍 왜 이게 존재하는가

지금까지 네 플랫폼을 각각 살펴봤다. 이제 *같은 무대* 위에 올려놓고 본다.

**시나리오:**

```
100개 채팅 메시지 리스트.
사용자가 50번째 메시지를 longpress해서 "❤️" 반응을 추가.
→ 50번째 항목의 reaction count: 0 → 1
```

이 한 번의 state 변경이 네 플랫폼에서 어떻게 *좁혀지는지*를 본다.

---

## 😱 흔한 오해

### Before: "어떤 플랫폼이 가장 빠른지 비교하면 된다"

이 시나리오에서 *측정된 시간*만 비교하는 것은 무의미하다. 다음 변수가 모두 다르다.

- JIT vs AOT 컴파일
- ART vs V8 vs Dart VM vs Swift native
- 위젯 인스턴스 비용
- GPU 백엔드(Skia, Metal, CoreAnimation)

같은 시간이 나와도 *내부 동작은 완전히 다를 수 있다*. 우리가 보려는 건 *변경 파급의 형태*다.

### Before: "정답이 있고 나머지는 모방이다"

네 가지 답은 *서로 다른 환경*에서 나왔다. React는 브라우저, Compose는 JVM, SwiftUI는 Swift 강타입, Flutter는 자체 렌더러. 환경이 다르면 답도 다르다. *우열보다는 적합성*이 비교 축.

---

## ✨ 올바른 이해

### After: "같은 문제를 다른 자료구조로 좁힌다"

네 플랫폼 모두 *"50번째 항목만 바꾸고 싶다"*는 똑같은 목표를 향한다. 차이는:

- 누가 추적하는가 (개발자 / 컴파일러 / 런타임 그래프)
- 무엇을 추적하는가 (호출 / 위치 / 의존성 / 타입+key)
- 어디까지 좁힐 수 있는가 (함수 / 그룹 / attribute / RenderObject)

### After: "이 단계의 출력은 *변경된 노드 목록*이다"

빌드/재조정 단계의 결과물은 화면이 아니라 **변경된 노드 목록**이다. 이 목록은 다음 단계(레이아웃)로 전달된다. 어느 플랫폼이든 출력 형태는 같다 — *어디부터 어디까지 다시 측정해야 하는 노드의 집합*.

---

## 🔬 내부 동작 원리

### 1. 시나리오 셋업 (4언어 동시)

```jsx
// React
function MessageList({ messages }) {
  return (
    <ul>
      {messages.map(m => (
        <Message key={m.id} text={m.text} reactions={m.reactions} />
      ))}
    </ul>
  );
}
```

```kotlin
// Compose
@Composable
fun MessageList(messages: List<Message>) {
  LazyColumn {
    items(messages, key = { it.id }) { m ->
      MessageRow(text = m.text, reactions = m.reactions)
    }
  }
}
```

```swift
// SwiftUI
struct MessageList: View {
  let messages: [Message]
  var body: some View {
    List {
      ForEach(messages, id: \.id) { m in
        MessageRow(text: m.text, reactions: m.reactions)
      }
    }
  }
}
```

```dart
// Flutter
class MessageList extends StatelessWidget {
  final List<Message> messages;
  Widget build(BuildContext c) => ListView.builder(
    itemCount: messages.length,
    itemBuilder: (c, i) => MessageRow(
      key: ValueKey(messages[i].id),
      text: messages[i].text,
      reactions: messages[i].reactions,
    ),
  );
}
```

### 2. 50번째 항목의 reaction count가 0 → 1

#### React (memo 적절 시)

```
MessageList 재호출
  └─ messages.map → 100개 React elements 새로 생성
     └─ 49개는 props === 이전, memo가 자식 호출 skip
     └─ 1개(50번째)는 reactions !== 이전, 자식 호출
        └─ Message 렌더 → diff → DOM의 reaction span 텍스트 update
     └─ 50개는 props ===, skip
─────────────────────────────────────────────
재호출 함수: 1 + memo wrapper 100
DOM mutation: 1 (텍스트)
```

#### Compose

```
state.value = newMessages → Snapshot이 read를 추적
  → 50번째 MessageRow의 reactions를 읽었던 group이 dirty
  → recomposer가 그 group만 재실행
  → LayoutNode의 텍스트만 갱신
─────────────────────────────────────────────
재호출 @Composable: 1 (50번째 MessageRow 안의 reaction Text)
LayoutNode update: 1
```

#### SwiftUI

```
@State 변경 → AttributeGraph가 의존 attribute 무효화
  → 50번째 ForEach.id에 해당하는 MessageRow.body invalidate
  → body 평가 → reaction Text의 attribute만 변경
  → 해당 RenderHost만 갱신
─────────────────────────────────────────────
재평가 body: 1
RenderHost mutation: 1
```

#### Flutter

```
setState() → Element의 markNeedsBuild
  → 50번째 MessageRow의 Element만 dirty list
  → 다음 frame에서 build() 호출
  → 새 Widget 트리 ↔ Element 비교 (canUpdate=true)
  → reaction Text의 RenderObject updateRenderObject 호출
  → markNeedsPaint
─────────────────────────────────────────────
새 Widget 생성: 1 subtree
Element update: 1
RenderObject 변경: 1 (텍스트)
```

### 3. 변경 파급 시각화

```
              전체 트리 100노드 중 다시 방문되는 비율

React        [▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] (1% + memo overhead)
Compose      [▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] (1%)
SwiftUI      [▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] (1%, attribute 단위는 더 작음)
Flutter      [▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] (1%)
```

이상적 조건에서는 *모두 1%*에 수렴한다. 그러나 *조건이 깨졌을 때*의 모습이 다르다.

### 4. 함정 발동 시

각 플랫폼의 *전형적 실수*가 같은 시나리오에서 어떻게 다르게 폭발하는가.

#### React: memo 누락

```
MessageList 재호출
  └─ 100개 Message 모두 자식 호출 (memo 없으니)
  └─ 99개는 결과가 동일해서 DOM 변경은 없지만
  └─ 함수 호출 100회 + JSX 객체 100개 GC
─────────────────────────────────────────────
재호출 함수: 100
DOM mutation: 1
GC 압박: 큼
```

#### Compose: stability 추론 실패

```
Message가 @Stable이 아니라 컴파일러가 "변경 가능성 있음"으로 판단
  → 50개 정도가 보수적으로 recompose
  → 결과적으로 LayoutNode 변경은 1개지만 함수 호출은 많음
─────────────────────────────────────────────
재호출 @Composable: ~50
LayoutNode update: 1
```

#### SwiftUI: 큰 ObservableObject

```
모든 messages가 하나의 ChatStore.messages에 들어 있고
@ObservedObject로 ChatStore를 구독
  → objectWillChange 발신 → ChatStore를 구독한 모든 view invalidate
  → 100개 MessageRow가 다 재평가
─────────────────────────────────────────────
재평가 body: 100+
실제 변경된 attribute: 1
```

#### Flutter: const 누락 + ValueKey 누락

```
ListView.builder는 화면 안 항목만 그리지만, 그 안에서
const 없는 정적 텍스트들이 매번 새 Widget으로 생성
Key가 없어 ListView가 위치 매칭 → 스크롤 + 변경 동시일 때 잘못 매칭
─────────────────────────────────────────────
새 Widget: 화면 내 전부
Element update: 화면 내 전부 (RenderObject 재사용은 됨)
```

### 5. 핵심 관찰 — *이상 상태에서는 비슷, 실수 시에는 다르게 폭발*

| 플랫폼 | 함정의 *심각도* | 함정의 *발견 난이도* |
|---|---|---|
| React | 높음 (트리 전체 재호출) | 보통 (DevTools Profiler) |
| Compose | 보통 (group 단위) | 어려움 (stability 추론은 비가시) |
| SwiftUI | 매우 높음 (객체 단위 무효화) | 매우 어려움 (그래프 비공개) |
| Flutter | 보통 (Widget만 비싸짐) | 쉬움 (Rebuilds DevTools) |

---

## 💻 실전 실험

### 실험 1 — 4 플랫폼에서 동일 시나리오 재현

각 플랫폼의 리스트 컴포넌트에서 *변경 카운터*를 켜고 50번째 항목의 reactions를 바꾼다. 카운트가 1이 나오는지, 100이 나오는지로 *이상/실수* 상태를 판별.

- React: Profiler "Highlight updates when components render"
- Compose: Layout Inspector "Recomposition Counts"
- SwiftUI: `Self._printChanges()` + Instruments SwiftUI template
- Flutter: DevTools "Performance" → "Rebuilds"

### 실험 2 — 일부러 함정을 만들기

- React: `Message`에서 `React.memo` 제거
- Compose: `Message`를 `class Message(...)` (non-data)로 바꿔 stability 깨기
- SwiftUI: 전체를 하나의 `@ObservedObject`로 묶기
- Flutter: `const` 제거 + `ValueKey` 제거

같은 시나리오에서 *재호출 카운트가 얼마나 폭발하는지* 측정.

### 실험 3 — 변경 파급 시각화 도구

각 플랫폼의 개발자 도구를 동시에 띄워, 같은 액션에 대해 *어디까지 빨갛게 칠해지는지* 비교. 자세한 도구별 설정은 각 deep dive 레포 참조.

---

## 📊 측정

이상 상태에서 50번째 항목 reaction 1 증가 (개념적 비교)

| 플랫폼 | 재방문 단위 수 | 실제 GPU 변경 | 함정 시 폭발 |
|---|---|---|---|
| React | 1 (memo OK) | 1 텍스트 노드 | × 100 |
| Compose | 1 (stability OK) | 1 텍스트 | × 50 |
| SwiftUI | 1 (id + 좁은 ObservedObject) | 1 attribute | × 100+ |
| Flutter | 1 (const + key) | 1 RenderObject 텍스트 | × 화면 내 전부 |

---

## 🤔 트레이드오프

| | ✅ 이상 상태에서 강한 점 | ❌ 함정 시 약점 |
|---|---|---|
| React | 모델 단순, 도구 우수 | memo가 수동 |
| Compose | 컴파일러 자동 skip | stability 비가시 |
| SwiftUI | 가장 좁은 invalidation 가능 | ObservableObject 굵기 함정 |
| Flutter | const + key로 명시적 제어 | 3중 트리 학습 곡선 |

---

## 📌 핵심 정리

1. *이상 조건에서는 네 플랫폼이 비슷하게 좁은 갱신*을 달성한다 — 모두 "1개 노드만 변경"으로 수렴.
2. 함정이 발동했을 때의 *폭발 형태*가 플랫폼마다 다르다. 이 형태가 그 플랫폼의 *위험 영역*.
3. React의 위험은 *호출 폭발*, Compose는 *stability 함정*, SwiftUI는 *과한 객체 결합*, Flutter는 *Widget GC + Key 누락*.
4. 빌드/재조정 단계의 *출력*은 어느 플랫폼이든 "*변경된 노드 집합*"이라는 동일한 형태로 다음 단계에 넘겨진다.
5. "어느 것이 빠른가"가 아니라 "*어느 함정에 강한가, 어느 도구로 발견하는가*"가 실용적 비교 축.
6. 각 플랫폼은 *각자의 환경 제약*에 적응한 답이며, 베껴오는 데에 한계가 있다 (예: Compose의 컴파일러 magic은 React에 그대로 못 옮긴다).
7. 다음 챕터(레이아웃)에서는 *변경된 노드 집합*을 입력으로 받아 *각 노드의 크기와 위치*를 다시 계산하는 단계로 이어진다.

---

## 🤔 생각해볼 문제

**Q1.** *왜 이상 조건에서 네 플랫폼이 비슷한 결과로 수렴*하는가? 환경/언어가 다른데?

> 해설: 문제가 같기 때문이다. "변경된 단 하나의 노드만 다시 그린다"는 목표는 *어느 자료구조든 정답이 1*이다. 자료구조 차이가 드러나는 곳은 *비-이상 조건*(실수, edge case, 큰 스케일)이다. 그래서 "벤치마크 1개로 우열을 가린다"는 비교는 거의 항상 무의미하다.

**Q2.** 만약 *5번째 플랫폼*이 등장한다면, Chapter 2의 어떤 좌표를 추가로 점유할 수 있을까?

> 해설: 빈 좌표 중 하나는 *시그널 단위*(Solid.js, Svelte 5의 runes). 위 네 플랫폼은 모두 *함수/뷰* 단위인데, 시그널은 *값 단위*로 더 세분화된 갱신을 한다. 또 다른 좌표는 *서버 컴포넌트*(React Server Components) — *빌드 단계 자체를 다른 머신*에서 처리하는 분할.

**Q3.** 빌드/재조정 단계의 *결과물이 "변경된 노드 집합"*이라는 추상화는 다음 단계(레이아웃)에 어떤 가정을 강제하는가?

> 해설: 레이아웃 엔진은 *전체 트리가 아니라 dirty 노드 집합만* 다시 측정할 수 있어야 한다. 그러려면 *부분 레이아웃이 일관성을 유지*해야 한다 (자식의 크기 변경이 부모에게 어디까지 전파되는가). 다음 챕터에서 이 *부분-전체 일관성*이 4 플랫폼 각각 어떻게 해결되는지 본다.

---

<div align="center">

**[⬅️ 이전: Flutter Element](./05-flutter-element.md)** | **[다음 챕터: 레이아웃 ➡️](../layout/01-layout-problem.md)**

</div>
