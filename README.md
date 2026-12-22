# DrSongCalc (Mobile PWA Edition)

**DrSongCalc PWA**는 Windows 데스크톱 버전(`calc.py`)의 모든 의학·날짜·수액 계산 기능을 스마트폰(iPhone · Galaxy)은 물론 **폴더블(iPhone Duo · Galaxy Fold)과 태블릿** 환경까지 하나의 코드로 대응하도록 설계한 **100% 오프라인 Progressive Web App**입니다. 별도의 앱스토어 심사나 설치 파일 없이 브라우저에서 **홈 화면에 추가** 한 번으로 네이티브 앱처럼 실행할 수 있습니다.

* **최신 버전**: `v10` (`drsongcalc-pwa-v10`)
* **제작자**: 내과 송선생 (`EDUCERE Co., Ltd.`)
* **참고 문헌**: [MDCalc](https://www.google.com/search?q=https%3A%2F%2Fwww.mdcalc.com%2F), [GlobalRPH](https://globalrph.com/dilution/)
* **지원 환경**: iPhone (`393×844`), Galaxy (`360×780`), iPhone Duo · Galaxy Fold 펼침 및 가로모드 (`≥ 680px` 2단 Split View), 태블릿 및 데스크톱 브라우저

## 1. 기술 스택 및 설계 원칙

외부 CDN, 프레임워크, 백엔드 서버 없이 순수 HTML/CSS/JS와 Service Worker만으로 구성해 한 번 설치하면 비행기 모드나 병원 원내 오프라인 환경에서도 완벽하게 동작합니다.

| 구분 | 사용 기술 | 채택 이유 |
| :--- | :--- | :--- |
| 프런트엔드 | Vanilla HTML5 / CSS3 / ES6+ (단일 `index.html`) | 빌드 도구·외부 CDN 의존성 Zero, 100% 오프라인 독립 구동 |
| 반응형 / 폴더블 | CSS Container Queries (`@container app`) + Viewport Segments | 기기 모델 분기 없이 화면 너비(`680px`)와 하드웨어 힌지에 따라 1단 ↔ 2단 자동 전환 |
| 오프라인 캐시 | Service Worker (`sw.js`, Cache-First 전략) | 최초 1회 접속 후 네트워크 없이 즉시 구동 및 버전별 캐시 자동 갱신 |
| 설치 메타데이터 | Web App Manifest (`manifest.json`) | 홈 화면 아이콘, 단독 실행(`standalone`), 자유 회전(`orientation: any`), 중립 하단 바 색상(`#FFFFFF`) |
| 데이터 저장 | 브라우저 `localStorage` | ICU 병원별 조제 프리셋 및 선택한 테마 영구 보존 |
| 아이콘 / 그래픽 | 모노라인 Inline SVG + 5종 PNG 아이콘 (`icons/`) | 이모지·외부 폰트 아이콘 배제, iOS·Android 해상도 및 Adaptive Icon 대응 |

## 2. 저장소 폴더 구조

GitHub Pages 루트 배포 기준 파일 구성은 다음과 같습니다.

```text
DrSongCalc-PWA/
├── README.md
├── index.html                  # 전체 UI, 계산 엔진, 스프링 모션, 폴더블 반응형이 통합된 단일 웹앱
├── manifest.json               # PWA 설치 정보 (앱 이름, 아이콘, standalone, orientation: any, theme_color)
├── sw.js                       # 오프라인 캐시 관리용 Service Worker (drsongcalc-pwa-v10)
└── icons/
    ├── icon-32.png             # 브라우저 파비콘 (32×32)
    ├── icon-180.png            # iOS 홈 화면용 apple-touch-icon (180×180, 흰 배경 고정)
    ├── icon-192.png            # Android 기본 앱 아이콘 (192×192)
    ├── icon-512.png            # Android 고해상도 스플래시·설치 아이콘 (512×512)
    └── icon-512-maskable.png   # Android 원형·스쿼클 잘림 방지 안전 여백 아이콘 (512×512)
```

## 3. 탑재 기능 및 반응형 UX 구조

PC 버전의 3가지 모드와 4가지 컬러 테마를 모바일 한 손 조작과 폴더블 대화면 양쪽에 맞게 재구성했습니다.

| 모드 | 구성 및 반응형 UX 특징 |
| :--- | :--- |
| **기본 계산기 (5탭)** | `일반`, `기간`, `N일 후`, `N일 전`(`YYYY-MM-DD` 덮어쓰기 입력 + `시작일부터 1일/0일` 토글), `의학` 7종(Cockcroft-Gault CrCl, 2021 CKD-EPI eGFR + KDIGO G1–G5, Adrogué-Madias Na 교정, 스테로이드 등가 용량, BMI & Mosteller BSA, FENa, TTKG). 넓은 화면에서는 최대 `620px` 중앙 정렬 |
| **중환자실 (ICU · 16종)** | 가나다순 그룹 목록, 양방향 `용량 ↔ 속도(mL/hr)` 계산, 접이식 조제 조성 설정, 병원별 프리셋 `localStorage` 저장, Amiodarone `5% DW` 고정, EMR 오더 원탭 복사 |
| **주사제 희석 (44종)** | 가나다순 그룹 목록(`철 수크로스` 포함), 체중·CrCl 입력 시 키보드가 닫히지 않도록 결과값·배지·EMR 오더만 인플레이스 실시간 갱신, 수액 제한 토글 지원 |
| **4가지 컬러 테마** | `기본 블루` (`#2563EB`), `핑크& 그레이` (Hallym Pink `#EA6176` + Gray `#727171`), `미니홈피` (체크무늬 배경 + 스카이 틸 + 오렌지 토글), `오렌지` (`#E86A28` + 다크 차콜) |

### 폴더블(iPhone Duo · Galaxy Fold) · 가로모드 자동 적응 구조

* **접힘 / 일반 스마트폰 세로 (`< 680px`)**: 하단 떠 있는 캡슐형 탭바 + ICU·주사제 2단계 푸시 네비게이션(목록 → `< 뒤로` 상세).
* **펼침 / 태블릿 / 가로모드 (`≥ 680px`, `@container app`)**:
  * 하단 탭바가 \*\*좌측 세로 Liquid Glass 사이드 레일(`78px`)\*\*로 이동해 세로 작업 공간을 확보합니다.
  * ICU(16종)·주사제 희석(44종) 화면은 **왼쪽 약물 목록(41%) + 오른쪽 상세 계산기·EMR 오더(59%)** 2단 Split View로 자동 전환되며, 좌·우 패널이 각각 독립적으로 세로 스크롤됩니다.
  * 듀얼 세그먼트 폴더블 브라우저(`@media (horizontal-viewport-segments: 2)`)에서는 `env(viewport-segment-width)`를 읽어 하드웨어 힌지 경계를 자동으로 회피합니다.
  * 넓은 화면에서 좁은 화면으로 접거나 세로로 회전할 때 `ResizeObserver`가 상세 스택 상태를 깔끔하게 정리해 목록 터치가 정상 유지됩니다.
* **터치·단독 실행 풀스크린**: `@media (display-mode: standalone), (pointer: coarse)` 조건으로 모바일·폴더블 기기는 접든 펼치든 항상 `100vw × 100dvh` 풀스크린으로 동작하며, 데스크톱 마우스 환경에서만 해상도 미리보기 툴바(`iPhone` / `Galaxy` / `Fold·Duo` / `전체화면`)가 표시됩니다.

## 4. UI 디자인 엔지니어링 및 모션 최적화

### Apple HIG 2-레이어 Liquid Glass 설계

* **콘텐츠 레이어 vs. 기능 레이어 분리**: 계산기 카드와 약물 목록은 가독성이 높은 불투명 카드와 소프트 그림자(`--shadow-card`)로 두고, 화면 위에 떠 있는 **상단 헤더**와 **하단 캡슐 탭바 / 좌측 사이드 레일**에만 CSS 기반 Liquid Glass(`backdrop-filter` + `0.5px` 상단 하이라이트)를 적용했습니다.
* **조작 순간 유리 촉감**: 토글 스위치 노브와 5단 세그먼트 탭은 누르고 있는 순간(`:active`)에만 살짝 확대되며 반투명 유리 하이라이트가 살아납니다.
* **4개 테마 대비 보정 및 접근성**: 체크무늬가 있는 `미니홈피` 테마에서는 유리 불투명도를 높여 대비를 확보했고, `prefers-reduced-transparency`, `prefers-reduced-motion`, `prefers-contrast` 미디어 쿼리를 모두 지원합니다.
* **긴 텍스트·숫자 방어**: 모든 Flex/Grid 자식에 `min-width: 0`을 적용하고, 단일 행 제목은 말줄임(`text-overflow: ellipsis`), 다중 행 오더·배지는 `word-break: keep-all` + `overflow-wrap: anywhere`, 계산기 결과 숫자는 자릿수에 따른 자동 폰트 축소(`36px → 28px → 22px`)를 적용했습니다.

### 고주사율(120Hz · 144Hz) 스프링 물리 및 모바일 GPU 최적화

* **Twitter iOS 스타일 런칭 스플래시**: 앱 실행 시 자동으로 엠블럼 페이드인 → 수축 → 확대 전환이 재생됩니다.
* **2ms 고정 서브스텝 스프링 엔진 (`createSpring`)**: `requestAnimationFrame` 내부에서 2ms 단위로 물리 적분을 수행하고 정지 임계값을 정밀화(`0.002`)해 60Hz·120Hz·144Hz 화면 모두에서 동일한 탄성과 매끄러운 감속을 유지합니다.
* **연속 전환 UI**: 500% 너비의 5단 탭 수평 트랙과 `clip-path: inset(...)` 활성 표시기가 1:1로 동기화되며, 좌측 드로어(8px 클릭·드래그 구분 히스테리시스)와 바텀시트 모두 중간에 손가락으로 가로챌 수 있는 인터럽터블 스프링으로 동작합니다.
* **모바일 Chrome 120Hz 프레임 방어**: 모바일 뷰포트(`@media (pointer: coarse), (max-width: 768px)`)에서는 헤더·내비게이션 블러 반경을 `10~12px`로 경량화하고, 94% 불투명 드로어의 실시간 블러를 생략하며, 스크롤 영역에 `contain: layout style paint`와 `will-change: transform`을 적용해 프레임 드랍을 최소화했습니다.

## 5. 버전 히스토리 (v1 \~ v10)

| 버전 | 주요 변경 및 개선 사항 |
| :--- | :--- |
| **v1** | PC 버전(`calc.py`)을 100% 오프라인 모바일 PWA로 최초 포팅. 이모지·단색 테두리 제거 및 모노라인 SVG·소프트 그림자 개편, ICU 16종·주사제 44종 2단계 Master-Detail 푸시 네비게이션, 5단 탭 연속 스프링 트랙, 고해상도 아이콘 5종·`manifest.json`·오프라인 `sw.js` 최초 배포 |
| **v2** | 갤럭시(Android) 하단 내비게이션 바가 테마 변경 후에도 파란색으로 고정되던 현상 해결 (`manifest.json` 및 `meta theme-color`를 `#FFFFFF`로 중립화) |
| **v3** | 주사제 희석 상세 화면에서 체중·CrCl 입력 시 화면 전체가 재렌더링되며 모바일 키보드가 닫히던 버그 수정 (입력창을 유지한 채 결과값·배지·EMR 오더만 인플레이스 실시간 갱신) |
| **v4** | Apple HIG 2-레이어 Liquid Glass 업그레이드 (떠 있는 캡슐형 하단 탭바, 상단 얇은 글래스 헤더, 토글·탭 터치 순간 유리 하이라이트, 4개 테마 대비 보정) 및 120Hz·144Hz 대응 2ms 고정 서브스텝 스프링 물리 엔진 적용 |
| **v5** | 안드로이드 모바일 Chrome 120Hz 프레임 드랍 개선 (모바일 블러 반경 `10~12px` 경량화, 드로어 드래그 중 실시간 블러 제거, 스크롤·애니메이션 레이어 GPU 격리) |
| **v6** | 폴더블(iPhone Duo · Galaxy Fold) 및 태블릿 대응 (`@container app (min-width: 680px)` 기반 좌측 세로 Liquid Glass 사이드 레일, ICU·주사제 2단 Split View, 하드웨어 힌지 여백, 터치·`standalone` 풀스크린, `manifest.json` `orientation: any` 회전 해제, PC 미리보기 `Fold / Duo` 버튼 추가) |
| **v7** | 2단 Split View 최초 진입 시 우측 상세 패널이 비어 있던 초기화 버그 수정 (`initApp`에서 ICU·주사제 초기 상세 화면 사전 렌더링) 및 넓은 화면 좌측 엣지 스와이프 폭 조정 |
| **v8** | 가로·폴더블(`≥ 680px`) 화면에서 숨겨진 비활성 모드(`#pane-iv` 등)의 패널이 기본 계산기 터치를 가로채던 버그 수정 (비활성 `.mode-pane`에 `visibility: hidden` 적용, 활성 모드에만 `pointer-events: auto` 허용) |
| **v9** | 가로·펼침 2단 화면에서 세로·접힘 1단 화면으로 복귀 시 약물 목록 터치가 막히던 버그 수정 (스택 컨테이너 `contain` 제거, 닫힌 상세 패널 `visibility: hidden` 처리, `ResizeObserver`로 2단→1단 전환 시 `.in-detail` 상태 자동 초기화) |
| **v10** | 2단 Split View CSS Grid에서 좌측 약물 목록·우측 상세 패널의 세로 스크롤이 잠기던 문제 해결 (`grid-template-rows: minmax(0, 1fr)` + `min-height: 0; overflow: hidden`) 및 2단 좌측 `체중 (kg)`·`CrCl` 입력 필 여백 보정 |

## 6. GitHub Pages 배포 및 스마트폰 설치 가이드

### Step 1. GitHub Pages 배포

1. GitHub에서 **Public** 저장소를 생성합니다 (`<본인아이디>.github.io`로 만들면 루트 주소 `https://<본인아이디>.github.io`로 배포됩니다).
2. 저장소 루트에 `index.html`, `manifest.json`, `sw.js`와 `icons/` 폴더(PNG 5개)를 업로드합니다.
3. 저장소 상단 **Settings → Pages**에서 **Branch**를 `main` / `/ (root)`로 설정하고 **Save**를 누릅니다.
4. 1\~2분 뒤 **Actions** 탭의 `pages build and deployment`가 완료되면 배포된 `https://` 주소로 접속합니다.

### Step 2. 스마트폰 홈 화면에 추가 (앱 설치)

* **iPhone (Safari)**: 배포 주소 접속 → 하단 **공유 버튼** → **홈 화면에 추가**
  * *(선택 사항: iPhone Pro 120Hz 화면에서 JS 스프링 애니메이션까지 120fps로 쓰려면 `설정 → 앱 → Safari → 고급 → 기능 플래그 → Prefer Page Rendering Updates near 60fps`를 끌 수 있습니다.)*
* **Galaxy / 폴더블 (Chrome · 삼성 인터넷)**: 배포 주소 접속 → 브라우저 메뉴 → **앱 설치** 또는 **홈 화면에 추가**
  * 세로 고정 상태에서도 갤럭시 퀵패널의 \*\*`내비게이션 바에 회전 버튼 표시`\*\*가 켜져 있으면 가로로 눕힐 때 회전 제안 아이콘이 표시됩니다.

## 7. 업데이트 및 프리셋 보존 안내

* **코드·UI 업데이트 시**: `index.html`을 수정한 뒤 `sw.js` 상단의 `CACHE_NAME` 버전(예: `drsongcalc-pwa-v10` → `drsongcalc-pwa-v11`)을 올려 GitHub 루트에 덮어씁니다.
* **사용자 재설치 불필요**: 앱을 삭제할 필요 없이 배포 1\~2분 뒤 앱을 완전히 종료했다가 다시 실행하면 새 버전이 자동 반영되며, 저장해 둔 ICU 프리셋과 테마 설정도 그대로 유지됩니다.
* **아이콘·`manifest.json` 변경 시**: OS가 설치 시점에 아이콘과 회전·바 색상을 캐시하므로 홈 화면 아이콘을 삭제한 뒤 다시 추가해야 반영됩니다. *(주의: iOS에서는 홈 화면 웹앱을 삭제하면 해당 앱의 `localStorage` 프리셋도 함께 초기화됩니다.)*