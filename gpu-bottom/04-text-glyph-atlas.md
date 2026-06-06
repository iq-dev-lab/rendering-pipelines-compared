# 텍스트 렌더링 — 글리프 아틀라스라는 공통 발명

---

## 🎯 핵심 질문

> 텍스트는 UI의 70% 이상이다. 매 프레임 수천 글자가 그려진다. 그런데 모든 글자가 매번 폰트 파일에서 다시 그려진다면 GPU가 견딜 수 없다. **모든 플랫폼이 어떻게 같은 해결책 — 글리프 아틀라스 — 에 도달했는가?**

---

## 🔍 왜 이게 존재하는가

폰트 파일은 **벡터 형상**이다. "A"는 베지에 곡선과 직선의 집합. 이걸 픽셀로 만드는 것을 **래스터화**라 하고, 폰트 크기·서브픽셀 정렬·hinting에 따라 결과가 달라 비싸다.

만약 매 프레임 매 글자를 래스터화한다면:
- 한 화면 1000자 × 60fps = 초당 60000번 래스터화
- 각각이 수십 마이크로초 → 총 수초의 CPU 시간
- → 절대 60fps 불가

해결책은 **캐싱**. 한 번 래스터화한 글리프를 텍스처에 저장해두고 재사용. 이 텍스처가 **글리프 아틀라스(glyph atlas)**.

이 패턴은 **모든 4플랫폼이 독립적으로 같은 모양으로 발견**했다. 하드웨어의 제약이 같은 답을 강제한다.

---

## 😱 흔한 오해

### Before: "텍스트는 폰트가 그려준다. UI 스택은 그저 호출만 한다."

```
[잘못된 모델]
"Hello" → 폰트 엔진 → 픽셀
```

폰트 엔진(FreeType, CoreText, DirectWrite)이 **벡터 → 비트맵**을 해주는 건 맞다. 그러나 그건 한 글자, 한 크기, 한 번. UI 스택은 그 위에 거대한 캐싱 시스템을 직접 만든다.

### Before: "텍스트는 GPU에서 그저 한 번에 다 그려진다"

GPU가 텍스트를 "이해"하는 건 아니다. GPU는 **글리프 비트맵이 들어 있는 텍스처**와 **그 좌표를 가리키는 쿼드 정점**을 받을 뿐이다. 글자라는 개념이 GPU에 없다.

---

## ✨ 올바른 이해

### After: "글자 = 텍스처 아틀라스의 UV 좌표를 가진 쿼드"

```
폰트 파일 (TTF/OTF)
   │ "A" 형상 = 베지에 곡선들
   ▼ 폰트 엔진 (CoreText / FreeType / HarfBuzz + Skia)
글리프 비트맵 (예: 16×20 픽셀의 grayscale)
   │
   ▼ 아틀라스 매니저
글리프 아틀라스 텍스처 (예: 1024×1024)
   ├── A: uv (0.0, 0.0) ~ (0.016, 0.020)
   ├── B: uv (0.016, 0.0) ~ ...
   ├── ...
   ▼
"Hello" 렌더 = 다섯 쿼드, 같은 아틀라스 텍스처, 각각 다른 UV
   ▼
1 draw call (모두 같은 텍스처/셰이더면)
```

이 한 줄이 핵심이다: **"Hello"를 그리는 일이 결국 1 draw call**. 그래서 텍스트가 GPU 친화적이 된다.

### After: "글리프 아틀라스는 평면 격자가 아니라 동적 패킹된 텍스처"

```
[ 글리프 아틀라스 텍스처 (1024 × 1024) ]

   ┌──┬──┬──┬─────┬────┬──┐
   │A │B │C │  M  │ W  │g │
   ├──┴──┼──┴─────┼────┤j │
   │  K  │   다   │ Z  ├──┤
   ├──┬──┼────────┴────┤y │
   │a │b │   가나다       │  │
   ├──┴──┴────────┬───┤p │
   │   "한글"        │ ?  ├──┤
   ...

각 글리프는 (그리는 크기 + 폰트 + 스타일)별로 다른 슬롯
```

아틀라스는 가득 차면 새 텍스처를 만들거나, LRU로 오래된 글리프를 내보낸다.

---

## 🔬 내부 동작 원리

### 1. Skia (Browser·Flutter 공통)의 글리프 아틀라스

```cpp
// Skia 내부 (의사 코드)
class GrAtlasManager {
    std::vector<GrDrawOpAtlas> fAtlases;  // 여러 장의 아틀라스 텍스처

    AtlasLocator addGlyph(SkGlyph glyph) {
        // 1. 이미 캐시되어 있으면 좌표 반환
        if (auto loc = lookup(glyph)) return loc;

        // 2. 폰트에서 래스터화
        SkMask mask = generateMask(glyph);

        // 3. 빈 슬롯 찾기 (rectangle packing)
        AtlasLocator loc = packer.find(mask.size());

        // 4. 텍스처에 업로드
        glTexSubImage2D(GL_TEXTURE_2D, ..., mask.data);

        return loc;
    }
};
```

텍스트 그리기:
```cpp
void SkCanvas::drawTextBlob(const SkTextBlob& blob, ...) {
    for (auto& run : blob.runs()) {
        for (auto& glyph : run.glyphs()) {
            AtlasLocator loc = atlasManager.addGlyph(glyph);
            // 쿼드 정점 + UV 추가
            vertexBuffer.push(makeQuad(glyph.position, glyph.size, loc.uv));
        }
    }
    // 같은 아틀라스/셰이더면 한 번에
    glDrawElements(GL_TRIANGLES, vertexBuffer.size(), ...);
}
```

Chrome과 Flutter는 이 코드를 공유한다.

### 2. Core Animation (SwiftUI) — CoreText + 텍스처 아틀라스

```
SwiftUI Text("Hello")
   ↓
NSAttributedString (UIKit 표현)
   ↓
CoreText (글리프 인덱스 + 위치)
   ↓
CTLineRef / CTRunRef
   ↓ render server가 처리
시스템 글리프 캐시 (프로세스 간 공유)
   ↓
Metal Texture (글리프 아틀라스)
   ↓
MTLRenderCommandEncoder.drawIndexedPrimitives(...)
```

**SwiftUI의 특이점:** 글리프 캐시가 **시스템 차원**이다. 여러 앱이 같은 폰트의 같은 글리프를 공유할 수 있다. 메모리 효율은 매우 좋지만, render server 프로세스의 책임 증가.

### 3. Compose — Android의 텍스트 경로

```
Compose Text("Hello")
   ↓
TextLayoutResult (Compose의 텍스트 모델)
   ↓
android.graphics.Paragraph (HWUI/Skia)
   ↓
글리프 정보 + 위치
   ↓
Skia 글리프 아틀라스 (위 1번과 동일)
   ↓
glDrawElements
```

Android는 Skia 백엔드로 거의 통일된 상태. Compose 텍스트 = Chrome 텍스트의 사촌.

### 4. 글리프 아틀라스의 공통 도전 — "동적 패킹"

아틀라스 텍스처는 **2D 직사각형 채우기 문제**다.

```
[ 충돌 회피 패킹 알고리즘 — Skelf 트리 / Shelf 알고리즘 ]

쉘프 1:  [ A ][ B ][ C ][ D ]....빈공간....
쉘프 2:  [ M ][ 가 ][ 나 ]....빈공간....
쉘프 3:  [ y ][ p ][ q ]......................

새 글리프 들어옴 → 가장 잘 맞는 shelf 찾기
   - 충분한 공간 있는 shelf 발견 → 거기 넣기
   - 없으면 새 shelf 만들기 (높이는 새 글리프 높이)
   - 텍스처도 가득 → 새 텍스처 한 장 추가 OR LRU 제거
```

Skia, Core Animation, HWUI 모두 shelf 패킹의 변종을 쓴다.

### 5. SDF 글리프 — 확대해도 깨지지 않는 텍스트

큰 텍스트(예: 헤드라인)에서는 **Signed Distance Field**를 쓰기도 한다.

```
[ 일반 비트맵 글리프 ]            [ SDF 글리프 ]
픽셀 = 흑/회/백 농도             픽셀 = 글자 윤곽까지의 거리

확대 시 → 흐려짐                  확대 시 → 셰이더가 거리에서 윤곽 재구성
                                  → 어떤 크기에도 선명
```

프래그먼트 셰이더:
```glsl
varying vec2 v_uv;
uniform sampler2D u_sdf;

void main() {
    float dist = texture2D(u_sdf, v_uv).r;
    float alpha = smoothstep(0.5 - fwidth(dist), 0.5 + fwidth(dist), dist);
    gl_FragColor = vec4(0, 0, 0, alpha);
}
```

게임 UI(Unity, Unreal)는 거의 SDF. 모바일 UI는 텍스트 크기가 다양하지 않아서 일반 비트맵 아틀라스가 효율적이라 SDF는 선택적.

> **🔗 깊이 위임:** SDF 생성 알고리즘, hinting의 수학, 폰트 grid fitting — `gpu-graphics-deep-dive` "텍스트 렌더링" 챕터.

---

## 💻 실전 실험

### Chrome — 글리프 아틀라스 시각화

```
chrome://gpu → "GPU Driver Bug Workarounds" 아래 텍스처 정보
chrome://tracing → "skia" 카테고리 → atlas upload 이벤트
```

페이지를 스크롤하며 새 글자가 나올 때마다 텍스처 업로드가 발생한다.

### Flutter — Skia tracing

```bash
flutter run --trace-skia --trace-skia-allowlist=glyph_run
```

DevTools의 Timeline에서 글리프 업로드 이벤트를 본다.

### SwiftUI — Instruments "Core Animation Glyph Cache"

Instruments → Core Animation → Glyph Cache 항목. 시스템 글리프 캐시의 hit/miss 통계.

### Compose — Layout Inspector + Profile

Android Studio Layout Inspector에서 Text 컴포넌트 선택 → "Drawing details". GPU 캡처에서 `glTexSubImage2D` 호출이 글리프 업로드.

---

## 📊 측정

"리스트에 500자 텍스트가 있는 화면":

| 플랫폼 | 최초 표시 | 스크롤 중 (새 글자 거의 없음) | 메모리 (아틀라스) |
|---|---|---|---|
| Chrome | 글리프 업로드 10~50회 | 0 (캐시 hit) | 4~16 MB |
| Compose | 글리프 업로드 5~30회 | 0 | 2~8 MB |
| SwiftUI | 시스템 캐시 활용 (낮음) | 0 | 시스템 공유 |
| Flutter | 5~30회 | 0 | 2~8 MB |

**핵심 관찰:** 정상 사용에서 아틀라스는 **워밍업 후 거의 정적**이다. 새 화면에 새 글자가 등장할 때만 비용 발생.

**병리 케이스:** 매 프레임 폰트 크기를 미세하게 바꾸는 애니메이션 (예: 1.0 → 1.001 → 1.002 ...). 각 크기마다 새 글리프 슬롯이 필요 — 아틀라스 폭발. 보통 정수/주요 크기로 스냅하거나 변환 행렬로 처리해 회피.

---

## 🤔 트레이드오프

| 차원 | 아틀라스 캐시 | 매번 래스터화 |
|---|---|---|
| **첫 글자 비용** | 비쌈 (래스터+업로드) | 비쌈 (매번) |
| **반복 글자 비용** | 거의 0 | 비쌈 (매번 동일) |
| **메모리** | 4~16 MB | 0 |
| **확대/회전** | 품질 저하 가능 | 항상 선명 |

| 차원 | 비트맵 아틀라스 | SDF 아틀라스 |
|---|---|---|
| **메모리** | 글리프당 크면 큼 | 글리프 하나로 모든 크기 |
| **확대 품질** | 흐림 | 선명 |
| **셰이더 비용** | 단순 텍스처 샘플 | 거리 계산 |
| **본문 텍스트** | 적합 | 과잉 |
| **헤드라인/게임** | 부적합 | 적합 |

---

## 📌 핵심 정리

1. **글리프 아틀라스는 4플랫폼 공통의 발명.** 하드웨어 제약이 같은 답을 강제.
2. **글자 = 텍스처 아틀라스의 UV를 가진 쿼드.** GPU는 글자 개념을 모른다.
3. **Skia (Chrome/Flutter)와 HWUI/Skia (Compose)는 거의 같은 아틀라스 코드.**
4. **Core Animation은 시스템 차원 글리프 캐시.** 프로세스 간 공유.
5. **워밍업 후엔 거의 정적.** 새 글자가 추가될 때만 비용.

---

## 🤔 생각해볼 문제

**Q1.** 글리프 아틀라스가 가득 차서 새 텍스처를 만드는 순간, 같은 텍스트 한 줄도 두 텍스처에 걸쳐서 그려져야 할 수 있다. 그러면 draw call이 늘어나나?

> **해설.** 그렇다. 한 줄 안에서 글자가 두 아틀라스를 가리키면, 텍스처를 두 번 바인딩해야 하므로 **2 draw call**이 된다. 그래서 좋은 글리프 매니저는 **자주 함께 쓰이는 글리프를 같은 아틀라스에 모은다**. Skia는 폰트/크기별로 아틀라스를 분리하지만, 같은 폰트의 같은 크기는 한 곳에 모이도록 노력한다.

**Q2.** SwiftUI의 시스템 글리프 캐시(여러 앱 공유)는 큰 장점처럼 들리지만, 보안/프라이버시 측면에서 문제가 될 수 있는가?

> **해설.** 가능한 우려. **타이밍 사이드채널** — 다른 앱이 캐시 hit/miss 시간을 측정해서 우리 앱이 어떤 글자를 그렸는지 추측. 실제 iOS는 이 위험을 인지하고, 캐시 접근은 sandbox 너머 직접 측정이 어렵게 설계되어 있다. 또한 sensitive한 글자(비밀번호)는 시스템이 secure input 모드로 별도 처리.

**Q3.** 텍스트 렌더링에서 가장 큰 jank의 원인은 무엇이며, 어떻게 회피할 수 있나?

> **해설.** 두 가지. (1) **글리프 아틀라스 cold start** — 앱 시작 직후 모든 글자가 새로 래스터화/업로드. 회피: 자주 쓰는 문자(예: ASCII 전체, 한글 상용 2350자)를 앱 시작 시 미리 그려서 캐시 워밍. (2) **셰이더 컴파일** — 텍스트 셰이더(특히 SDF, 색 emoji)가 첫 사용 시 컴파일. 회피: Flutter라면 `--cache-sksl`, Impeller라면 사전 컴파일. iOS는 시스템이 처리.

---

<div align="center">

**[⬅️ 이전: 렌더 엔진](./03-render-engines.md)** | **[다음: 셰이더·합성 ➡️](./05-shader-composite.md)**

</div>
