# 매일 1분 AI 상식 — 강아지 갈림길 퀴즈

풀스크린 2D 갈림길 어드벤처로 풀어보는 AI 상식 퀴즈 게임입니다.
◀ ▲ ▶ 버튼, 화면 드래그, 또는 키보드 화살표 키로 강아지 "멍이"를 조종해
표지판 갈림길을 골라 5문제를 풀고 주인님께 돌아갑니다.

## 플레이

- 라이브: https://insukimee.github.io/daily-ai-quiz/
- 단일 HTML 파일(`index.html`)로 동작하며 별도 서버가 필요 없습니다.
- 원스토어 앱 안에서는 공식 ONE store H5 Game SDK v1.2.0(`https://h5sdk.onestore.net/lib/v1.2.0/onestore-h5-sdk.min.js`)을
  ES 모듈로 불러와 초기화(`createSDK` → `initializeAsync` → `setLoadingProgress(100)` → `startGameAsync`)합니다.
  일반 브라우저에서는 SDK 없이 그대로 동작합니다.

## 기능

- 100문제 풀 · 매판 랜덤 5문제 (안 본 문제 우선)
- 4가지 스테이지 (입문 → 실전 → 고수 자동 난이도, 사기 방어전 등)
- 콤보·XP·하트 시스템, 최고 기록은 브라우저 `localStorage`에만 저장
- 모바일 풀스크린(가로/세로) 및 키보드 조작 지원
