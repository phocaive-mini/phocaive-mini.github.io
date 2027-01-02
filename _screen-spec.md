# 홈페이지 화면 목록

기존 화면 번호와 범위. 언어별 페이지는 같은 번호를 사용한다.
구성이나 동작을 바꾸면 해당 번호 아래에 공개 가능한 변경 내용을 먼저 적는다.

- H-01 홈
- H-02 비빌로그 소개
- H-03 삐걱삐걱 소개
  - 2027-01-02 확정(6개 언어 같은 뜻)
    - 제목 · 검색 설명문 · 공유 글: 「느려도 괜찮은 등산 기록, 등산 · 둘레길 일기」 방향으로 바꾼다.
    - 첫 화면: 기존 두 줄 아래, 버튼 위에 설명문을 보이는 글로 넣는다.
    - 새 단락 「기록을 깨는 앱이 아니라, 기록을 쌓는 앱」과 「자주 묻는 질문」 6개를 「하산 맛집」과 「문의」 사이에 넣는다. 첫 답만 펼쳐 두고, 답은 모두 HTML 안에 글로 둔다.
    - 아이폰 출시 전: App Store 버튼을 누를 수 없는 「아이폰 준비 중」으로 바꾼다. 출시 날 되돌릴 곳은 맨 아래 목록.
- H-04 모임 초대
  - 2027-01-02 아이폰 출시 전: App Store 버튼을 누를 수 없는 「아이폰 준비 중」으로 바꾼다.
- H-05 비빌로그 약관
- H-06 비빌로그 개인정보 처리방침
- H-07 삐걱삐걱 약관
- H-08 삐걱삐걱 개인정보 처리방침
- H-09 이전 판 약관
- H-10 이전 판 개인정보 처리방침

## 삐걱삐걱 아이폰 출시 날 되돌릴 곳 (H-03 · H-04)

2027-01-02 에 뺀 것. 주소 = `https://apps.apple.com/app/id6841523501` · 앱 번호 = `6841523501`. 되돌린 뒤 이 목록을 지운다.

1. `creakcreak/index.html` 머리: `google-play-app` 줄 아래에 `<meta name="apple-itunes-app" content="app-id=6841523501">`
2. 같은 파일 앱 정보표(JSON-LD): `operatingSystem` 을 `Android, iOS` 로, `installUrl` · `sameAs` 두 목록에 App Store 주소
3. 같은 파일 첫 화면: `<span class="store soon">` 을 App Store 링크 버튼으로(6개 언어 `iosSoon` 과 `.store.soon` 모양도 정리)
4. 같은 파일 질문 「무료인가요?」 답 `a6`: 6개 언어의 「지금은 안드로이드 · 아이폰은 준비 중」 고치기
5. `j/index.html`: 같은 버튼과 `iosSoon` · `.store.soon`
6. `llms.txt`: 첫 소개 「both free on Google Play and the App Store」와 삐걱삐걱 아래 iOS 줄
7. `creakcreak/index.html` 을 고친 뒤 언어별 페이지 다시 만들기(`homepage_lang_pages.mjs` · 사이트맵 날짜도 함께 바뀜)
