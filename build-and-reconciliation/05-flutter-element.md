# Flutter — Element 트리 diff + RenderObject 재사용

---

## 🎯 핵심 질문

- 왜 Flutter는 **3중 트리**(Widget / Element / RenderObject)를 도입했는가?
- Widget이 불변(immutable)이라는 것의 *진짜 의미*는 무엇인가?
- Element는 어떻게 Widget의 *정체성을 보유*하면서 RenderObject를 재사용하는가?
- `Key`(특히 `GlobalKey`, `ValueKey`)는 React `key`, Compose `key()`, SwiftUI `id`와 어떻게 같고 다른가?
- React Fiber 트리와 Flutter Element 트리는 *얼마나 닮았는가*? 그리고 *어디서 갈라지는가*?

---

## 🔍 왜 이게 존재하는가

Flutter에서 `build()`는 다음과 같이 *새 Widget 트리를 매번 만든다*.

```dart
class Counter extends StatefulWidget {
  @override State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Hello'),
        Text('Count: $count'),
        ElevatedButton(onPressed: () => setState(() => count++), child: Text('+')),
      ],
    );
  }
}
```

`count`가 바뀔 때마다 *Column, Text 3개, ElevatedButton*을 모두 *새 인스턴스로 할당*한다. 만약 이 위젯들이 그대로 화면이라면 매번 GPU에 새 명령을 보내야 한다. 너무 비싸다.

해법: **3중 트리 분리.**

```
Widget Tree       Element Tree        RenderObject Tree
(불변 청사진)     (영속 정체성)        (실제 레이아웃/페인트)
  ┌──┐               ┌──┐                 ┌──┐
  │W₁│ ──update──►   │E₁│ ────owns────►   │R₁│
  └──┘               └──┘                 └──┘
   ↑                  │                    │
 매 build마다 새로    유지                 유지
```

Widget은 *청사진*, Element는 *정체성과 상태*, RenderObject는 *실제 비싼 객체*. Widget이 새로 만들어져도 Element와 RenderObject는 그대로 재사용된다.

---

## 😱 흔한 오해

### Before: "Flutter는 매번 위젯을 다시 만드니까 느릴 것이다"

Widget 객체 자체는 *매우 가볍다* (Dart는 작은 객체 할당이 빠르고, GC가 generational이라 단명 객체에 강하다). 진짜 비용은 RenderObject 변경인데, *그건 발생하지 않는다*. Widget 재생성 = "차이를 표현하기 위한 비교용 청사진을 새로 그리는 것"일 뿐.

### Before: "StatelessWidget은 Stateless, StatefulWidget은 Stateful이라 다르다"

표면적으로는 그렇지만, *Element 관점에서 보면 둘 다 영속 노드를 가진다*. 차이는 *State 객체를 별도로 보관하는가*뿐. StatelessElement도 트리 안에서 정체성을 유지한다. "Stateless"는 *Widget이 state를 갖지 않는다*는 뜻이지, *Element가 정체성이 없다*는 뜻이 아니다.

---

## ✨ 올바른 이해

### After: "Widget = description, Element = instance, RenderObject = paintable"

이 3분할은 React에서 *JSX 객체 / Fiber / DOM 노드*에 대응한다. 거의 같은 발상.

| | 청사진 | 정체성 | 실제 그릴 것 |
|---|---|---|---|
| React | JSX 객체 | Fiber | DOM 노드 |
| Flutter | Widget | Element | RenderObject |
| Compose | (없음, 함수 호출) | Slot Table 그룹 | LayoutNode |
| SwiftUI | View struct | AttributeGraph 노드 | (비공개) |

### After: "diff는 Widget vs Element 사이에서 일어난다"

새 Widget 트리가 오면, 각 Widget은 그 위치의 기존 Element와 매칭된다. 매칭 규칙은:

1. `runtimeType`이 같고
2. `key`가 같으면

→ 같은 Element로 간주, Widget만 교체. 아니면 *Element 폐기 + 새로 생성*. React의 *type + key* 규칙과 사실상 동일.

---

## 🔬 내부 동작 원리

### 1. 3중 트리의 생명 주기

```
runApp(MyApp())
   │
   ▼
[Widget tree 생성]
   │  새 Widget 객체 트리
   ▼
[Element tree 구성]
   │  각 Widget이 createElement()로 Element 생성
   ▼
[RenderObject tree 구성]
   │  RenderObjectElement만 RenderObject 생성
   ▼
[그 이후 build/rebuild]
   │  Widget만 새로, Element는 update()로 갱신
   ▼
[RenderObject는 updateRenderObject()로 in-place 갱신]
```

### 2. Element가 하는 일

```dart
abstract class Element {
  Widget _widget;           // 현재 들고 있는 청사진
  Element? _parent;
  List<Element> _children;  // 자식들

  void update(Widget newWidget) {
    _widget = newWidget;
    // child들 재귀적으로 update
  }

  void mount(Element? parent, dynamic slot) { ... }
  void unmount() { ... }
  void markNeedsBuild() { ... }
}
```

Element는 *영속*하다. `update`로 새 Widget을 받아들이되, 자신의 정체성은 유지. *React Fiber의 update와 거의 같은 모델*.

### 3. `Widget.canUpdate(oldWidget, newWidget)`

```dart
static bool canUpdate(Widget oldWidget, Widget newWidget) {
  return oldWidget.runtimeType == newWidget.runtimeType
      && oldWidget.key == newWidget.key;
}
```

이게 Flutter diff의 *핵심 1줄*이다. type이 다르거나 key가 다르면 → 새 Element. 같으면 → 기존 Element 재사용. React의 *두 가지 가정*과 동일.

### 4. Key의 종류와 역할

```dart
ValueKey('user-123')     // 값 기반 정체성
ObjectKey(user)          // 참조 기반
UniqueKey()              // 매 build마다 다른 값(강제 재생성)
GlobalKey()              // 트리 전역 정체성 (위치 이동 가능!)
```

`GlobalKey`는 다른 플랫폼에 없는 강력함이다 — *트리의 한 위치에서 다른 위치로 Element를 옮길 수 있다*. State와 함께 통째로 이동. 모달 dismiss 시 inner state 보존 등에 쓰임.

### 5. 나란히 — Flutter vs React vs Compose

```
[React Fiber]
  Widget ≈ JSX         Element ≈ Fiber        RenderObject ≈ DOM
  diff: 두 Fiber 트리 비교
  단위: 컴포넌트 함수 호출
  skip: React.memo (수동)

[Flutter Element]
  Widget(매번 새로) → Element(영속) → RenderObject(영속)
  diff: Widget이 같은 위치 Element에 흡수
  단위: build() 호출
  skip: const Widget, RepaintBoundary

[Compose]
  함수 호출 → Slot Table 그룹 → LayoutNode
  diff: 거의 없음 (덮어쓰기)
  단위: restartable group
  skip: 컴파일러 자동
```

React와 Flutter는 *구조적으로 가장 닮았다*. 둘 다 "*불변 청사진 ↔ 영속 정체성 노드 ↔ 무거운 실 객체*" 3분할. 차이는:

- React Fiber는 *연결리스트*, Flutter Element는 *전형적 트리*.
- React는 *render phase 인터럽트 가능*, Flutter는 *동기적 build*.
- Flutter는 *RenderObject 명시적*, React는 *DOM에 위임*.

### 6. RenderObject 재사용 — 비용의 진짜 무게

```dart
class RenderParagraph extends RenderBox {
  TextSpan _text;
  void updateText(TextSpan newText) {
    if (newText == _text) return;
    _text = newText;
    markNeedsLayout();    // 레이아웃만 다시
    markNeedsPaint();     // 페인트도 다시
  }
}
```

RenderObject는 *내부 상태가 두꺼운* 객체다 (텍스트 painter, layout cache, picture handle 등). Widget을 새로 만들어도 *이 객체는 재사용*되고, *변경된 필드만 갱신*된다. 이게 Flutter의 성능 비결.

> Element 생명주기, slot 시스템, BuildOwner의 dirty list 관리, RenderObject parent/child protocol은 [flutter-deep-dive]의 "Three trees" 챕터로 위임. 본 문서는 *4 플랫폼 비교에서의 Flutter 위치*에 집중.

---

## 💻 실전 실험

### 실험 1 — `const` Widget의 위력

```dart
// Bad
Column(children: [Text('Hello'), Text('Count: $count')]);

// Good
Column(children: [const Text('Hello'), Text('Count: $count')]);
```

`const`로 마킹된 Widget은 *컴파일 타임 상수*라 인스턴스가 항상 같다. `canUpdate` 단계에서 즉시 동일하다고 판단되어 자식 재귀가 끊긴다. React `memo`와 같은 효과를 *문법적으로* 얻는다.

### 실험 2 — `GlobalKey`로 State 이동

```dart
final GlobalKey<FormState> formKey = GlobalKey<FormState>();
```

같은 `formKey`를 다른 위치에서 사용하면 *Element 자체가 그 위치로 이동*한다. Form의 입력값 등이 함께 이동. 다른 플랫폼에 직접 대응 없음.

### 실험 3 — `RepaintBoundary`로 RenderObject 재사용 강화

```dart
RepaintBoundary(child: HeavyChart(...))
```

해당 서브트리를 *별도 layer로 격리*해, 부모가 다시 그려져도 이 layer는 캐시된 비트맵을 그대로 재사용. 빌드/재조정 단계가 아니라 합성 단계의 최적화지만, *Widget/Element 변경의 파급을 끊는 효과*가 있다.

---

## 📊 측정

100개 항목 `ListView`에서 1개 항목 변경

| 시나리오 | 새로 만들어진 Widget | 재구성된 Element | RenderObject 변경 |
|---|---|---|---|
| `const` + `Key` 적절 | 변경 항목 주변만 | 0 | 1 |
| `const` 없음 | 전체 | ~3 | 1 |
| `Key` 누락 + 삽입 | 전체 | 삽입 이후 전부 | 다수 |
| `GlobalKey` 이동 | 적음 | 1 (이동) | 0 (재사용) |

> Flutter DevTools의 "Rebuilds" 탭으로 직접 확인 가능. 자세한 방법은 [flutter-deep-dive].

---

## 🤔 트레이드오프

| 측면 | ✅ Flutter의 장점 | ❌ 단점 |
|---|---|---|
| 모델 | 청사진/정체성/실 객체 분리가 명확 | 트리가 3중이라 학습 부담 |
| 재사용 | RenderObject 재사용으로 GPU 비용 작음 | Widget GC 압박 (Dart는 잘 처리하지만) |
| 정체성 | `GlobalKey`로 위치 이동까지 가능 | 잘못 쓰면 다중 트리 일관성 깨짐 |
| 자동화 | `const`로 컴파일 타임 skip | 자동 stability 추적은 Compose보다 약함 |

---

## 📌 핵심 정리

1. Flutter는 **Widget(불변) / Element(영속) / RenderObject(실 객체)** 3중 트리다.
2. Widget은 매 build마다 새로 만들어지지만, *Element와 RenderObject는 재사용*된다.
3. `canUpdate` = *runtimeType + key* 비교 → React diff와 동형.
4. `Key`는 React `key`, Compose `key()`, SwiftUI `id`와 같은 역할 (+ `GlobalKey`로 더 강력).
5. `const` Widget은 컴파일 타임 메모이제이션 — *React.memo의 문법적 버전*.
6. RenderObject는 *내부 상태가 무거운* 객체로, *in-place 갱신*이 핵심 성능 비결.
7. React Fiber와 *가장 닮은* 모델 — 차이는 인터럽트 가능성과 RenderObject의 명시성.
8. 깊은 내부는 [flutter-deep-dive]에 위임. 본 챕터는 *4 플랫폼 횡단 비교의 한 칸*.

---

## 🤔 생각해볼 문제

**Q1.** Flutter가 굳이 *3중 트리*로 분리한 이유는? *2중*(Widget + RenderObject)으로도 충분하지 않을까?

> 해설: Element가 빠지면 *정체성*이 어디에도 없다. Widget은 매번 새로 만들어져 ID로 추적 불가능, RenderObject는 *그릴 것*이라 다양한 Widget 종류(StatelessWidget 등 RenderObject 없는 것)를 포괄 못 함. Element는 *두 트리 사이의 안정적 중간층*. React Fiber와 정확히 같은 역할.

**Q2.** `GlobalKey`로 Element를 이동시키는 기능은 다른 플랫폼에서 어떻게 흉내내는가?

> 해설: 직접적 대응이 없다. SwiftUI의 `matchedGeometryEffect`는 *시각적 전환*이지 *정체성 이동*이 아니다. React에서는 *상태를 부모로 끌어올린 뒤* 자식 위치를 바꿔야 한다 (state lifting). Compose도 비슷. `GlobalKey`는 Flutter 특유의 강력한(그리고 위험한) 도구.

**Q3.** "Widget 매번 새로 만들기"가 비싸지 않은 이유를 GC 관점에서 설명하라.

> 해설: Dart의 GC는 generational이며 *단명 객체에 최적화*되어 있다. Widget은 거의 즉시 collect되는 *young generation* 객체. 또 Widget은 *value-like*해서 alias가 적고 회수가 빠르다. 게다가 *비싼 객체(RenderObject)는 재사용*이므로 진짜 비용은 옮겨가지 않는다. "다 다시 만든다"는 *모델적 단순성*이고 *실제 성능*은 별도 트랙.

---

<div align="center">

**[⬅️ 이전: SwiftUI AttributeGraph](./04-swiftui-attributegraph.md)** | **[다음: 나란히 비교 ➡️](./06-side-by-side.md)**

</div>
