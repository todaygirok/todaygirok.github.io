# 달이네 꿀템노트 · 무료 반려견 계산기

강아지 집사를 위한 무료 웹 계산기입니다. 설치·회원가입 없이 브라우저에서 바로 사용할 수 있고, 입력한 값은 서버로 전송되지 않습니다(모든 계산은 브라우저 안에서만 이루어집니다).

- 메인: https://todaygirok.github.io/
- 사료량·간식 칼로리 & 사람나이 계산기: https://todaygirok.github.io/dog-calc/

## 기능

1. **하루 적정 사료량 & 간식 칼로리 계산기** — 몸무게, 연령 단계, 중성화 여부, 활동량, 사료 100g당 칼로리를 입력하면 하루 사료 급여량(g), 종이컵 환산(1컵 180ml ≈ 80g), 하루 필요 칼로리(RER·DER), 간식 최대 허용 칼로리(하루 칼로리의 10%)를 계산합니다.
2. **사람나이 변환기** — 소형·중형·대형견과 만 나이를 입력하면 사람 나이 환산값(AAHA·AKC 체격별 환산표 기준)과 생애주기 팁을 보여줍니다.

## 채널

- 유튜브: https://www.youtube.com/@moon_pick_note
- 인스타그램: https://www.instagram.com/moon_pick_note/
- 오늘도기록 스마트스토어: https://smartstore.naver.com/todaygirok

## 구조

- `index.html` — 소개 및 바로가기
- `dog-calc/index.html` — 계산기 (단일 파일, 이미지 base64 내장)
- `assets/og-cover.png` — 공유용 대표 이미지
- `build/` — 생성용 템플릿과 빌드·QA 스크립트 (사이트 동작과 무관)

※ 계산 결과는 참고용이며, 반려견의 건강 상태에 따라 다를 수 있습니다. 급여량은 수의사와 상담해 조정하세요.
