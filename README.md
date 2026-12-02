# 나가볼까? 랜딩 페이지

정적 사이트(HTML 한 장 + assets)라 빌드 없이 Vercel 에 바로 올라가요.

## 구조
- `index.html` : 페이지 전체 (스타일 · 스크립트 포함)
- `assets/screens/` : 앱 화면 13장 (Figma 「최종」 페이지에서 추출)
- `assets/img/` : 기장 루미 10종 · 섬 5종 · 엠블럼 · 여권 · QR
- `assets/favicon.png`

## 로컬에서 보기
```bash
npx serve .
# 또는 python3 -m http.server 8000
```

## Vercel 배포
1. GitHub 에 새 레포 만들기 (예: `nagabolkka-landing`) → 이 폴더 내용 그대로 push
2. vercel.com → Add New → Project → 레포 Import
3. Framework Preset : **Other** · Build Command 비움 · Output Directory 비움 → Deploy
4. Settings → Domains 에서 주소 바꾸기 (예: `about-nagabolkka.vercel.app`)

## 수정할 때
- 앱 주소 : `https://nagabolkka.vercel.app` (index.html 에서 검색)
- 문구는 index.html 안에서 바로 고치면 돼요
