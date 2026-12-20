# 신촌 채움 모임공간 스터디룸 — 공식 홈페이지

- 배포 주소: https://hellokelly3-max.github.io/chaeum/
- 네이버 플레이스: https://m.place.naver.com/place/37891263/home
- 네이버 예약: https://m.booking.naver.com/booking/10/bizes/246717/search

순수 HTML/CSS 정적 페이지로 GitHub Pages에 배포합니다. 빌드 과정은 없습니다.

## 파일

- `index.html` — 랜딩 페이지 (LocalBusiness·WebSite·FAQPage JSON-LD 포함)
- `llms.txt` — AI 에이전트용 마크다운 요약
- `robots.txt` — 검색엔진·AI 크롤러 허용 및 사이트맵
- `sitemap.xml` — 사이트맵
- `favicon.svg` — 파비콘

## 수정 방법

1. `index.html`을 수정한 뒤 `main` 브랜치에 커밋하고, 배포용 `gh-pages` 브랜치에도 같은 커밋을 올립니다.

   ```bash
   git add -A && git commit -m "사이트 수정"
   git push origin main
   git push origin main:gh-pages
   ```

2. 1~2분 뒤 https://hellokelly3-max.github.io/chaeum/ 에 반영됩니다.
3. 룸 정보·운영시간·예약 링크를 바꿀 때는 `index.html`의 표와 JSON-LD, `llms.txt`를 함께 맞춰 주세요.

> 참고: GitHub Pages는 현재 `gh-pages` 브랜치 루트에서 배포됩니다(`main`과 내용 동일). 저장소 Settings → Pages → Build and deployment에서 Source를 `main` / `/(root)`로 바꾸면 `gh-pages` 없이 `main`만으로 배포할 수 있습니다.
