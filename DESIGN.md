# Untangle Design System

## Color

### Brand Gradients
| 이름 | 값 |
|------|-----|
| Brand Gradient (Hero, Stats BG) | `linear-gradient(318deg, #479949 22%, #007e9c 100%)` |
| Feature Visual (default) | `linear-gradient(140deg, #4c8d9b 0%, #64b760 100%)` |
| Feature Visual (dark) | `linear-gradient(140deg, #1a3a4a 0%, #2a4a3a 100%)` |

### 기본 색상
| 토큰 | Hex | 용도 |
|------|-----|------|
| `--color-bg` | `#ffffff` | 페이지 배경 |
| `--color-text-primary` | `#161616` | 본문 기본 텍스트 |
| `--color-text-heading` | `#101010` | Feature 제목 |
| `--color-text-body` | `#1b1b1b` | Feature 리스트 항목 |
| `--color-text-muted` | `#6c7275` | Eyebrow, 부제목, 카드 설명 |
| `--color-text-subtle` | `#333` | Feature 설명, FAQ 답변 |
| `--color-text-dim` | `#4d4d4d` | FAQ 아이콘 |
| `--color-border` | `#dfdfdf` | FAQ 구분선 |

### 브랜드 다크 (헤더, CTA 텍스트)
| 토큰 | Hex | 용도 |
|------|-----|------|
| `--color-brand-dark-1` | `#11443a` | Topbar CTA 텍스트 |
| `--color-brand-dark-2` | `#0f2a22` | Contact toggle active 텍스트 |
| `--color-brand-dark-3` | `#14211c` | Input 텍스트 |
| `--color-brand-dark-cta` | `#09251c` | CTA Primary 텍스트, 사전등록 버튼 텍스트 |

### 액센트
| 토큰 | Hex | 용도 |
|------|-----|------|
| `--color-accent-teal` | `#4f8f9b` | Feature 제목 강조 span |
| `--color-accent-check` | `#8dbdc8` | Feature 리스트 체크 아이콘 |
| `--color-accent-yellow` | `#ffe813` | CTA Primary 배경, 사전등록 버튼 배경 |

### 반투명 (White on dark BG)
| 값 | 용도 |
|----|------|
| `rgb(255 255 255 / 12%)` | 헤더 border-bottom, pre-register 카드 배경 |
| `rgb(255 255 255 / 18%)` | 헤더 스크롤 border, input border |
| `rgb(255 255 255 / 24%)` | Topbar CTA border, feature visual 하이라이트 |
| `rgb(255 255 255 / 78%)` | Hero eyebrow, nav 링크 |
| `rgb(255 255 255 / 80%)` | Header nav 링크 |
| `rgb(255 255 255 / 88%)` | Pre-register 본문 |
| `rgb(255 255 255 / 89%)` | Hero body |
| `rgb(255 255 255 / 92%)` | Topbar CTA 배경 |
| `rgb(255 255 255 / 94%)` | Input 배경 |
| `rgb(8 35 29 / 24%)` | 헤더 배경 (기본) |
| `rgb(8 35 29 / 44%)` | 헤더 배경 (스크롤 후) |

### 에러
| 토큰 | Hex | 용도 |
|------|-----|------|
| `--color-error` | `#ffcaca` | 폼 에러 메시지 |

---

## Typography

### Font Family
```
-apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", sans-serif
```
시스템 폰트 스택. 별도 웹폰트 없음.

### Type Scale

| 역할 | Size | Weight | Line-height | Letter-spacing |
|------|------|--------|-------------|----------------|
| Hero 제목 | 60px | 700 | 1.05 | -0.03em |
| Hero eyebrow | 18px | 500 | 1.2 | -0.01em |
| Hero body | 25px | 400 | 1.28 | — |
| Intro 제목 | 56px | — | 1.08 | -0.03em |
| Intro 부제목 | 26px | — | 1.25 | -0.046em |
| Feature h2 | 58px | — | 1.02 | -0.048em |
| Feature eyebrow | 26px | — | 1.2 | — |
| Feature 설명 | 21px | — | 1.45 | — |
| Feature 리스트 | 17px | 500 | 1.5 | — |
| Value card h3 | 31px | — | 1.18 | -0.03em |
| Value card body | 20px | — | 1.55 | — |
| Stats 제목 | 48px | — | 1.08 | -0.03em |
| Stat 수치 | 64px | 700 | 1.0 | -0.04em |
| Stat 설명 | 18px | — | 1.45 | — |
| Brand 로고 | 22px | 700 | — | -0.02em |
| Nav 링크 | 15px | 500 | — | -0.01em |
| Topbar CTA | 15px | 700 | — | — |
| CTA Primary | 19px | 600 | — | — |
| Pre-register 제목 | 28px | 700 | 1.1 | -0.03em |
| Pre-register 본문 | 17px | — | 1.55 | — |
| Pre-register 버튼 | 16px | 700 | — | — |
| Input label | 14px | 600 | 1.2 | — |
| FAQ 제목 | 42px | — | 1.05 | -0.03em |
| FAQ 질문 | 21px | — | 1.3 | — |
| FAQ 답변 | 17px | — | 1.65 | — |

> **패턴:** 큰 제목일수록 letter-spacing을 강하게 음수(-0.03 ~ -0.048em)로 설정해 밀도감을 높임.

---

## Spacing & Layout

### 컨테이너
| 이름 | Max-width | Padding |
|------|-----------|---------|
| `.container` | 1240px | 0 30px (mobile: 0 20px) |
| `.container-narrow` | 980px | 0 30px (mobile: 0 20px) |
| `.container-faq` | 940px | 0 30px (mobile: 0 20px) |

### 섹션 Padding
| 섹션 | Desktop | Mobile |
|------|---------|--------|
| Hero | 179px top / 180px bottom (content) | 126px top / 26px bottom |
| Intro | 60px top / 38px bottom | 54px top / 24px bottom |
| Features | 22px top / 58px bottom | 30px top / 26px bottom |
| Stats | 64px top / 72px bottom | 48px top / 56px bottom |
| FAQ | 72px top / 46px bottom | 54px top / 22px bottom |

### 그리드 Gap
| 컴포넌트 | Gap |
|----------|-----|
| Hero (2-col) | 10px |
| Value grid (3-col) | 32px |
| Feature (2-col) | 30px |
| Stats grid (3-col) | 24px |
| Pre-register fields | 14px |

---

## Border Radius

| 컴포넌트 | Radius |
|----------|--------|
| Hero 섹션 하단 | `0 0 40px 40px` |
| Feature visual card | `24px` |
| Feature visual (mobile) | `18px` |
| Pre-register 카드 | `24px` (mobile: `18px`) |
| Pre-register 버튼 | `14px` |
| Pre-register 입력 | `14px` |
| CTA Primary | `4px` |
| Topbar CTA | `999px` (pill) |
| Contact toggle 컨테이너 | `999px` |
| Contact toggle 버튼 | `999px` |

---

## Shadow & Blur

### Box Shadow
| 컴포넌트 | 값 |
|----------|-----|
| 헤더 (기본) | `0 10px 30px rgb(0 0 0 / 10%)` |
| 헤더 (스크롤) | `0 16px 36px rgb(0 0 0 / 16%)` |
| Topbar CTA | `0 8px 18px rgb(0 0 0 / 12%)` |
| CTA Primary | `0 0 10px rgb(0 0 0 / 50%)` |
| Pre-register 카드 | `0 20px 50px rgb(0 0 0 / 12%)` |

### Drop Shadow (img filter)
| 컴포넌트 | 값 |
|----------|-----|
| Hero 폰 이미지 | `drop-shadow(0 22px 45px rgb(0 0 0 / 18%))` |
| Feature 이미지 | `drop-shadow(0 22px 42px rgb(0 0 0 / 16%))` |
| Feature 이미지 (mobile) | `drop-shadow(0 18px 30px rgb(0 0 0 / 14%))` |

### Backdrop Filter
| 컴포넌트 | 값 |
|----------|-----|
| 헤더 (기본) | `blur(18px)` |
| 헤더 (스크롤) | `blur(22px)` |
| Pre-register 카드 | `blur(14px)` |

---

## Breakpoints

| 이름 | 기준 | 주요 변화 |
|------|------|-----------|
| Large | `≤ 1240px` | 폰트 축소, Hero 컬럼 축소 |
| Tablet | `≤ 1024px` | Hero 1-col, Value/Feature 세로 정렬, Stats 2-col |
| Mobile | `≤ 767px` | Nav 숨김, 전체 모바일 타이포, Stats 1-col |

---

## 아이콘 스타일

SVG 아이콘 (Value Card 3종):
```css
fill: none;
stroke: currentColor;
stroke-width: 1.8;
stroke-linecap: round;
stroke-linejoin: round;
```
크기: 64×64px (mobile: 48×48px)

---

## 컴포넌트 패턴 요약

### CTA Primary
- 배경: `#ffe813` (Yellow)
- 텍스트: `#09251c` (Dark)
- Radius: `4px`
- Shadow: `0 0 10px rgb(0 0 0 / 50%)`
- 내부 Arrow: 원형 border (`999px`), 22×22px

### Topbar CTA (Header)
- 배경: `rgb(255 255 255 / 92%)`
- 텍스트: `#11443a`
- Border: `1px solid rgb(255 255 255 / 24%)`
- Radius: `999px` (pill)

### Feature Visual Card
- 최소 높이: 560px (mobile: 360px)
- Radial + linear gradient 이중 배경으로 상단 하이라이트 연출
- 이미지: `drop-shadow` + `overflow: hidden`으로 컷아웃 효과

### Pre-register 카드
- Frosted glass: `background: rgb(255 255 255 / 12%)` + `backdrop-filter: blur(14px)`
- 테두리: `1px solid rgb(255 255 255 / 18%)`
- Gradient BG 위에 올라가는 반투명 카드
