# ✈️ 나가볼까? - 랜딩페이지

> **나가볼까?** 의 서비스 소개 랜딩 페이지 레포지토리입니다.
프레임워크 · 빌드 없이 HTML · CSS · Vanilla JS 한 장으로 만든 정적 페이지이며, Vercel 로 배포합니다.

**🔗 랜딩 페이지 → [https://nagabolkka-air.vercel.app](https://nagabolkka-air.vercel.app/)**

<br>

<img src="docs/screenshots/01-hero.webp" width="820" alt="출발 전광판 히어로" />

<br>

## 🌙 Concept

**"스크롤하면 밤에서 아침으로 날아가요."**

맨 위는 방 안의 깜깜한 밤하늘이고, 아래로 내릴수록 새벽 → 아침 하늘을 지나 마지막에 해가 떠요.
방 안에서 바깥으로 나가는 과정을 스크롤 자체로 느끼도록, 페이지 전체를 **마음 군도 항공의 비행 한 편**으로 구성했습니다.

| 섹션 | 비행 단계 | 내용 |
|---|---|---|
| **Hero** | 출발 전광판 | 편명 NG001~005 가 스플릿 플랩처럼 넘어가며 맞춰지고, 「내 방 → 창가 · BOARDING」 이 깜빡입니다. |
| **Announcement** | 기장 루미의 기내 방송 | 방송 문장이 한 줄씩 나타나고, 고립 · 은둔 청년 통계를 비행 계기판처럼 보여 줍니다. |
| **Route** | 다섯 섬 항로 | 쉼 → 용기 → 발견 → 연결 → 꿈. 점선 항로를 따라 비행기가 스크롤에 맞춰 날아갑니다. |
| **Check-in** | 탑승 수속 | 절취선으로 나뉜 탑승권 한 장에 출국 심사 · 탑승하기 · 입국 심사 3단계를 담았습니다. |
| **In-flight service** | 기내 서비스 | 루미 동행 통화 · 출국 전 연습실 · 동네 지도 · 루미의 엽서 · 기분 잉크 (벤토 그리드) |
| **Passport** | 나의 여권 | 스크롤하면 여권 표지가 3D 로 펼쳐지고 도장이 하나씩 찍힙니다. |
| **Safety** | 안전 안내서 | 통화 미저장 · 위치 미저장 · 위기 시 도움 연결 · 기록 암호화, 상담 전화 바로 걸기 |
| **FAQ** | 짐 찾는 곳 | 수하물 태그 모양 아코디언 |
| **Arrival** | 도착 · 07:30 AM | 해가 뜨는 하늘 아래 시작 버튼 · QR · 홈 화면 추가 방법 |

<br>

## 📸 Screenshots

| 기내 방송 | 다섯 섬 항로 |
| :---: | :---: |
| <img src="docs/screenshots/02-announce.webp" width="400"> | <img src="docs/screenshots/03-route.webp" width="400"> |
| **탑승 수속** | **기내 서비스** |
| <img src="docs/screenshots/04-checkin.webp" width="400"> | <img src="docs/screenshots/05-menu.webp" width="400"> |
| **나의 여권** | **안전 안내서** |
| <img src="docs/screenshots/06-passport.webp" width="400"> | <img src="docs/screenshots/07-safety.webp" width="400"> |
| **도착** | **모바일** |
| <img src="docs/screenshots/08-arrival.webp" width="400"> | <img src="docs/screenshots/09-mobile.webp" width="180"> |

<br>

## 🧩 Implementation

| 구분 | 구현 방식 |
|---|---|
| **구성** | `index.html` 한 파일에 마크업 · 스타일 · 스크립트를 모두 두고, 이미지는 `assets/` 에서 불러옵니다. 빌드 과정이 없어 파일을 고치고 push 하면 바로 배포됩니다. |
| **밤 → 아침 배경** | 섹션마다 위 · 아래 색을 다음 섹션과 이어지는 그라데이션으로 두어, 스크롤할수록 밤 네이비 → 새벽 보라 → 아침 하늘색으로 자연스럽게 바뀝니다. 별은 JS 로 무작위 위치에 만들고 CSS 로 반짝입니다. |
| **출발 전광판** | 편명 · 게이트 글자를 한 칸씩 `<b>` 로 만들고, 무작위 글자를 짧게 돌리다 실제 글자로 멈추는 스플릿 플랩 효과를 줍니다. 시계는 현재 시각입니다. |
| **나타나기 효과** | `IntersectionObserver` 로 화면에 들어온 요소에만 클래스를 붙여 나타나게 하고, 기내 방송 문장 · 통계 게이지도 이때 시작합니다. |
| **항로 비행기** | SVG 곡선 항로의 `getTotalLength()` · `getPointAtLength()` 로 스크롤 진행률에 맞는 위치와 진행 방향 각도를 구해 비행기를 옮깁니다. |
| **여권 펼치기** | 여권 섹션을 화면 높이의 2배로 두고 안쪽을 `position: sticky` 로 고정합니다. 스크롤 진행률에 따라 표지를 `rotateY` 로 돌리고(`perspective` · `backface-visibility`), 도장을 하나씩 찍습니다. |
| **반응형** | 980px 이하에서는 전광판 열을 줄이고, 항로는 세로 목록으로, 탑승권 · 벤토 · 여권은 한 줄로 바꿉니다. 여권은 펼친 상태로 보여 줍니다. |
| **접근성** | 기기의 「동작 줄이기」 설정이 켜져 있으면(`prefers-reduced-motion`) 애니메이션을 끄고 모든 내용을 바로 보여 줍니다. 상담 전화는 `tel:` 링크로 바로 걸 수 있습니다. |
| **이미지** | 앱 화면 13장 · 기장 루미 · 다섯 섬 · 엠블럼 · 여권은 Figma 「최종」 디자인에서 추출해 WebP 로 넣었습니다. |

<br>

## 🛠️ Tech Stack

**Markup · Style · Script**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Font**

![Pretendard](https://img.shields.io/badge/Pretendard-1C2A5E?style=flat-square)
![Space Mono](https://img.shields.io/badge/Space_Mono-F2C66D?style=flat-square&logo=googlefonts&logoColor=1C2A5E)

**Deploy · Design**

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

<br>

## 📁 Project Structure

```
├── index.html            # 페이지 전체 (마크업 · 스타일 · 스크립트)
├── assets/
│   ├── favicon.png
│   ├── img/              # 기장 루미 10종 · 다섯 섬 · 엠블럼 · 여권 · QR
│   └── screens/          # 앱 화면 13장 (출국 심사 · 홈 · 탑승권 · 통화 · 입국 심사 등)
└── docs/
    └── screenshots/      # README 용 캡처
```

<br>

## 🚀 Getting Started

### 📦 Install

```bash
git clone https://github.com/nagabolkka/nagabolkka-landing.git
cd nagabolkka-landing
```

### ▶️ Run

```bash
python3 -m http.server 8000   # http://localhost:8000
# 또는
npx serve .
```

- `index.html` 을 바로 더블클릭해도 열리지만, 실제 배포와 같게 보려면 로컬 서버로 여는 것을 권장합니다.
- 항로 비행기 · 여권 펼치기는 직접 스크롤해야 움직입니다.

<br>

## 🌐 Deployment

- Vercel 에 GitHub 레포 연결
  - `main` push → 운영 배포
- Framework Preset **Other** · Build Command · Output Directory 비움 (정적 파일 그대로 배포)
- 주소는 Vercel **Domains** 에서 관리합니다.
- 앱 주소(`https://nagabolkka.vercel.app`)가 바뀌면 `index.html` 에서 검색해 모두 바꿉니다.

<br>

## 🤝 Convention

### 💬 Commit

`이모지 Type: 내용` (이슈 번호 없음)

| Type | Usage |
|---|---|
| ✨ Feat | 새 섹션 · 기능 |
| 🐛 Fix | 버그 수정 |
| ♻️ Refactor | 리팩토링 |
| 🔧 Settings | 설정 파일 |
| 🧹 Chore | 기능 변화 없는 정리 |
| 🚀 Deploy | 배포 |
| 📝 Docs | 문서 · 문구 |