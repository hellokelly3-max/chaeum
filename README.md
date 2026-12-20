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

## 현행 운영 기준 (2026-12-20 기준)

- 요금: 평일·주말·시간대 구분 없음
  - 3~9인실(3인실·4~5인실·6~7인실·7~9인실): 1인 1시간 **2,000원** (30분 단위 1,000원)
  - 10~30인실(10~13인실·12~14인실·15~30인실): 1인 1시간 **2,400원** (30분 단위 1,200원)
- 최소 예약 시간: **1시간 30분**부터 **30분 단위**로 추가 예약 가능 · 예약 공실 시 **5분 전**부터 입실 가능
- 장시간 할인(결제 시간 기준): 3시간 이상 결제 시 10% (3~9인실 1인 1시간 1,800원 · 10~30인실 2,160원), 6시간 이상 결제 시 15% (3~9인실 1인 1시간 1,700원 · 10~30인실 2,040원)
- 정액권(선불권): 10% 할인 판매 · 장시간 할인과 중복 가능 — 3~5인실 최소 10만 원권(9만 원), 6~9인실 최소 15만 원권(13만 5천 원), 10~14인실 최소 40만 원권(36만 원), 15~30인실 최소 50만 원권(45만 원), 카카오톡 ID 7022110 문의
- 직원 상주·카카오톡 답변: **09:30~21:30** / 무인 운영: 21:30~익일 09:30 (직원 근무시간 내 사전 예약 확정 필수)

위 기준을 바꿀 때는 `index.html`(본문·JSON-LD)과 `llms.txt`를 함께 고칩니다.

## 수정 방법

1. `index.html`을 수정한 뒤 `main` 브랜치에 커밋하고, 배포용 `gh-pages` 브랜치에도 같은 커밋을 올립니다.

   ```bash
   git add -A && git commit -m "사이트 수정"
   git push origin main
   git push origin main:gh-pages
   ```

2. 1~2분 뒤 https://hellokelly3-max.github.io/chaeum/ 에 반영됩니다.
3. 룸 정보·요금·운영시간·예약 링크를 바꿀 때는 `index.html`의 표와 JSON-LD, `llms.txt`를 함께 맞춰 주세요.

> 참고: GitHub Pages는 현재 `gh-pages` 브랜치 루트에서 배포됩니다(`main`과 내용 동일). 저장소 Settings → Pages → Build and deployment에서 Source를 `main` / `/(root)`로 바꾸면 `gh-pages` 없이 `main`만으로 배포할 수 있습니다.
