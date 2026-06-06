# React Fiber — VDOM diff + 재조정

---

## 🎯 핵심 질문

- React Fiber는 *어떤 자료구조*이며 왜 그것이 필요했나?
- VDOM 두 트리를 비교한다는 말은 실제로 어떤 알고리즘인가? (O(n³) → O(n) 휴리스틱)
- `key`는 왜 정체성의 핵심이고, 빠뜨리면 어떤 일이 일어나는가?
- "우선순위 스케줄링(time slicing, lanes)"이 다른 플랫폼에는 왜 없는가? — 브라우저라는 환경의 특수성.
- Compose/SwiftUI/Flutter의 답과 비교했을 때 React의 선택은 어떤 트레이드오프를 안고 있나?

---

## 🔍 왜 이게 존재하는가

`Counter`가 매 렌더마다 새로 호출된다는 것은 *매번 새 트리*가 만들어진다는 뜻이다.

```jsx
function App({ items }) {
  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.text}</li>)}
    </ul>
  );
}
```

이 함수가 호출되면 React는 그 결과(JSX → React elements)를 *이전에 만든 트리*와 비교해야 한다. 단, 진짜 DOM과 비교하면 너무 느리다. DOM 노드는 무겁고, prototype chain이 길고, 읽는 것조차 layout을 트리거할 수 있다(reflow).

그래서 React는 **두 개의 가벼운 트리**를 메모리에 유지한다.

```
┌──────────────────┐       ┌──────────────────┐
│  current tree    │ ◄───► │  work-in-progress │
│  (현재 화면)     │       │  (다음 화면 후보) │
└──────────────────┘       └──────────────────┘
       비교(diff) → 변경된 effect만 실제 DOM에 commit
```

이 트리의 노드 하나가 **Fiber**다. Fiber는 단순한 객체이지만, child/sibling/return 포인터로 연결리스트처럼 순회 가능해서 *중간에 멈췄다가 재개*할 수 있다.

---

## 😱 흔한 오해

### Before: "Virtual DOM이 빠른 이유는 DOM보다 가볍기 때문이다"

부분적으로만 맞다. VDOM은 가볍지만, "*가볍다*"는 사실 자체가 빠름의 본질이 아니다. 핵심은 **DOM 변경 횟수를 최소화**하는 것이다. 만약 1000개 노드를 매 프레임 다시 그린다면 VDOM도 DOM만큼 느릴 수 있다. VDOM은 "*실제 DOM 갱신은 비싸니까, 사전에 가벼운 형태로 비교해서 진짜 변경만 골라낸다*"는 발상이다.

### Before: "React는 항상 빠르다 / 항상 느리다"

둘 다 틀렸다. React는 *컴포넌트가 다시 호출되는 빈도와 깊이*에 따라 빠르거나 느릴 수 있다. memoization(`React.memo`, `useMemo`)이 적절하면 Compose에 가까운 효율을 내고, 부적절하면 트리 전체가 매번 재호출된다.

---

## ✨ 올바른 이해

### After: "Fiber = 인터럽트 가능한 작업 단위"

Fiber의 가장 중요한 혁신은 *VDOM diff*가 아니라 **렌더 작업을 쪼갤 수 있게 만든 것**이다. React 15까지는 한 번 렌더가 시작되면 끝날 때까지 메인 스레드를 잡았다. Fiber 이후로는 5ms마다 멈춰 브라우저에게 제어권을 돌려줄 수 있다. 이는 JS 단일 스레드라는 *환경 제약*에 대한 대응이다.

### After: "diff는 O(n³)를 O(n)으로 만든 휴리스틱이다"

두 임의 트리의 최소 편집 거리는 일반적으로 O(n³)이다. React는 두 가지 가정으로 이를 O(n)으로 떨어뜨린다.

1. **타입이 다르면 서브트리 전체를 갈아엎는다.** (`<div>` → `<span>`이 되면 자식들도 새로 만든다.)
2. **같은 부모 아래 형제는 `key`로 매칭한다.** (key가 같으면 같은 노드.)

이는 휴리스틱이지 최적해가 아니다. 그래서 *키*가 그렇게 중요한 것이다.

---

## 🔬 내부 동작 원리

### 1. Fiber 노드의 구조

```
Fiber {
  type:          'div' | Component
  key:           string | null
  stateNode:     실제 DOM/인스턴스 참조
  child:         첫 자식 Fiber
  sibling:       다음 형제 Fiber
  return:        부모 Fiber
  alternate:     반대편 트리의 짝
  flags:         Placement | Update | Deletion | ...
  lanes:         우선순위 비트마스크
}
```

`child`/`sibling`/`return` 포인터로 연결된 *연결리스트*라서, 재귀 호출 스택을 쓰지 않고도 트리를 순회할 수 있다. 이게 *중단/재개*의 핵심이다.

### 2. 두 단계: Render Phase와 Commit Phase

```
사용자 액션
   │
   ▼
[Render Phase]  ◄── 인터럽트 가능
   ├─ 컴포넌트 함수 호출 → JSX
   ├─ work-in-progress 트리 구축
   └─ effect list 작성 (어떤 DOM 작업이 필요한지)
   │
   ▼
[Commit Phase]  ◄── 동기적, 인터럽트 불가
   ├─ DOM mutation 실행
   ├─ ref 설정
   └─ useEffect 콜백 큐
```

Render Phase는 여러 번 시도되고 폐기될 수 있다(concurrent rendering). Commit Phase는 한 번에, 동기적으로. 이 분리는 *부작용 없는 함수형 컴포넌트*가 전제다.

### 3. diff 알고리즘 — 같은 위치의 형제들

```jsx
// 이전
<ul>
  <li key="a">A</li>
  <li key="b">B</li>
  <li key="c">C</li>
</ul>

// 이후
<ul>
  <li key="c">C</li>
  <li key="a">A</li>
  <li key="b">B</li>
</ul>
```

React는 `<ul>` 아래 자식들을 `key`로 매칭한다. 결과: **DOM 노드 3개를 그대로 둔 채, 순서만 재배치**. key가 없었다면 텍스트 노드 3개의 내용을 모두 갈아엎었을 것이다.

### 4. 우선순위 스케줄링 — Lanes

React 18부터는 작업을 *Lane*(우선순위 비트마스크)으로 분류한다.

- `SyncLane` — 사용자 입력 직접 반응
- `InputContinuousLane` — 드래그 등 연속 입력
- `DefaultLane` — 일반 업데이트
- `TransitionLane` — `startTransition`으로 표시한 낮은 우선순위

높은 우선순위 작업이 들어오면 진행 중이던 낮은 우선순위 트리는 *버려지고* 다시 시작한다. 이 메커니즘은 *브라우저의 단일 스레드* 환경에서만 의미가 있다. Flutter는 Dart 자체 isolate가 있고 GPU 스레드가 따로 돌기 때문에 같은 문제를 다른 층에서 해결한다.

### 5. 나란히 — React vs Compose vs Flutter의 같은 시점 비교

```
[React]
  매 setState → 부모부터 자식 함수 다시 호출 → diff
  ▶ 호출 단위: 컴포넌트 함수
  ▶ skip 도구: React.memo, useMemo, useCallback

[Compose]
  state.value = ... → 그 state를 *읽은* 함수만 재호출
  ▶ 호출 단위: @Composable 함수의 group
  ▶ skip은 컴파일러가 자동

[Flutter]
  setState() → 해당 Element 서브트리만 dirty 표시 → build()
  ▶ 호출 단위: StatefulWidget.build
  ▶ skip 도구: const 위젯, RepaintBoundary
```

같은 "변경 → 다시 그리기" 문제인데, React만 *부모가 호출되면 자식도 기본적으로 다시 호출*된다. 이게 React 성능 튜닝의 가장 흔한 함정이다.

---

## 💻 실전 실험

### 실험 1 — key 빠뜨리기

```jsx
const [items, setItems] = useState(['A', 'B', 'C']);
// key 없이 <li>{x}</li> 렌더링
setItems(['C', 'A', 'B']);
```

DevTools Profiler로 보면 *3개 노드 모두 update*된다. `key={x}`를 붙이면 *0개 노드 update*, 순서만 재배치.

### 실험 2 — React.memo 효과 측정

```jsx
const Heavy = React.memo(function Heavy({ data }) {
  // ...
});
```

부모 state가 바뀌어도 `data`가 ===로 같으면 `Heavy`는 *함수 호출 자체가 skip*된다. Compose가 컴파일러 단에서 공짜로 해주는 일을 React에서는 개발자가 명시해야 한다.

### 실험 3 — startTransition으로 우선순위 분리

```jsx
const [query, setQuery] = useState('');
const [results, setResults] = useState([]);

function handle(e) {
  setQuery(e.target.value);              // 긴급
  startTransition(() => {
    setResults(search(e.target.value));  // 비긴급
  });
}
```

입력은 즉시 반영되고, 결과 리스트는 인터럽트 가능한 백그라운드에서 갱신된다. Compose/SwiftUI에는 직접 대응하는 API가 없는데, *그쪽은 애초에 메인 스레드를 막지 않기 때문*이다.

---

## 📊 측정

100개 리스트에서 중간 1개 항목 교체 시 (대략적 비교)

| 시나리오 | DOM mutations | Render Phase 시간 |
|---|---|---|
| key 있음 + memo 적절 | 1 | ~0.3ms |
| key 있음 + memo 없음 | 1 | ~3ms (함수 100회 호출) |
| key 없음 | ~50 (위치 이후 전부) | ~3ms |
| 전체 unmount/remount | 100 | ~10ms |

> 자세한 측정 방법은 [browser-rendering-deep-dive] 레포의 "Fiber profiling" 챕터 참조.

---

## 🤔 트레이드오프

| 측면 | ✅ React Fiber의 장점 | ❌ 단점 |
|---|---|---|
| 디버깅 | VDOM이 plain JS 객체라 inspect 쉬움 | 트리가 두 벌이라 메모리 2배 |
| 인터럽트 | 단일 스레드 환경에서 유일한 답 | 추적이 어려워짐 (어떤 update가 어디로 갔는지) |
| 학습 | 모델이 단순(diff) | memo/key를 모르면 성능 함정 즉시 |
| 유연성 | JSX → 임의 트리 자유롭게 | Compose만큼 자동 skip 안 됨 |

---

## 📌 핵심 정리

1. Fiber는 *자료구조*(연결리스트 노드) + *알고리즘*(인터럽트 가능한 순회)의 결합이다.
2. VDOM diff는 O(n) 휴리스틱이며, *타입*과 *key* 두 가정 위에 서 있다.
3. `key`는 정체성의 핵심이며, 형제 단위 재배치의 정확성을 결정한다.
4. Render Phase / Commit Phase 분리가 concurrent rendering의 토대다.
5. Lanes 기반 우선순위 스케줄링은 *브라우저 단일 스레드* 환경의 대응책이다.
6. React는 *기본적으로 자식까지 재호출*되며, 이를 잘라내려면 memoization을 명시해야 한다 — Compose와의 가장 큰 행동 차이.
7. 깊은 동작 원리는 [browser-rendering-deep-dive]의 Fiber 챕터로 위임. 본 문서는 *비교 관점*에서의 위치 잡기.

---

## 🤔 생각해볼 문제

**Q1.** React가 Compose처럼 컴파일러로 state 추적을 자동화하지 않은 이유는?

> 해설: 역사적으로 JSX는 *순수 JS의 함수 호출*이라는 단순성을 유지하려 했다. 컴파일러가 state 읽기를 추적하려면 언어 확장이 필요한데, React는 "그냥 JS"라는 정체성을 포기하기 어려웠다. 최근의 React Compiler가 바로 이 방향으로 가고 있다 — Compose가 처음부터 한 일을 React는 10년 후에 따라가는 셈.

**Q2.** Fiber의 인터럽트 메커니즘이 SwiftUI나 Flutter에는 왜 없는가?

> 해설: SwiftUI는 Swift 컴파일러가 매우 좁은 의존성만 invalidate하므로 작업 자체가 짧다. Flutter는 Dart isolate와 GPU 스레드 분리로 메인 스레드 점유 문제가 적다. *문제가 없으면 답도 없다.* Fiber의 lanes는 환경의 함수.

**Q3.** `key={index}`가 안티패턴인 이유를 정체성 관점에서 설명하라.

> 해설: key는 *논리적 정체성*이어야 한다. `index`는 위치이지 정체성이 아니다. 리스트 앞에 항목 1개를 삽입하면 모든 index가 1씩 밀려, React는 "전부 다른 항목"으로 인식해 상태/DOM이 어긋난다. 같은 함정이 Compose의 `key()` 누락, Flutter의 `Key` 누락에서도 동일하게 발생한다.

---

<div align="center">

**[⬅️ 이전: 공통 문제](./01-common-problem.md)** | **[다음: Compose Slot Table ➡️](./03-compose-slot-table.md)**

</div>
