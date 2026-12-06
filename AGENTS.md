# 여행 플래너 — 작업 규칙 (Claude Code · Antigravity 공용)

이 폴더는 두 AI 도구가 번갈아 고칩니다. 시작 전에 이 파일을 읽고 지켜 주세요.

## 작업 순서
1. 시작 전: `git pull` (다른 도구가 올린 최신본 받기)
2. 작업 후: 폰 폭(390px)에서 화면 확인 → `git commit` → `git push`
3. 두 도구를 동시에 돌리지 않기. 한쪽이 push한 뒤 다른 쪽 시작.
4. 커밋 메시지는 한국어로 무엇을 바꿨는지 한 줄.

## 구조
- `index.html` 한 파일에 CSS·JS 전부. `sw.js` 오프라인 캐시: 앱 파일을 바꾸면 캐시 이름(`travel-vN`) 숫자를 1 올리기.
- 이 저장소는 **공개**(GitHub Pages: https://abc58255-hub.github.io/travel-app/). 여행 데이터·사진·토큰은 절대 넣지 말 것.
- 데이터: 폰 IndexedDB `travel`(kv `trips`, blobs) → 비공개 저장소 `abc58255-hub/travel-data`의 `trips.json`, `files/<id>`로 동기화.
- `trips.json`은 배열. 여행 + 특수 레코드 `_bucket`(버킷리스트), `_meta`(카테고리·국가 설정).
- 여행 안의 목록(items, books, costs, shop, checks, todos, files, logs, places)은 지우지 말고 `deleted: true` + `updated` 갱신(동기화 병합 때문에). 새 목록 키를 만들면 `SUB_KEYS`에 추가.
- 자동 연동: 예약→일정(`sourceType/sourceId`), 금액→예산(`syncLinkedCost`), 후보지→일정(`placeId`), 일차별 지역 `t.dayRegions[날짜] = [지역…]`, 직접 추가한 지역 `t.extraRegions`.

## 디자인
- 폰(아이폰 홈 화면 앱)이 기준. 좁은 표 금지, 금액은 줄바꿈 금지.
- 지금의 노션·애플풍 미니멀 디자인 유지(사용자가 마음에 들어 함).
- 화면에 "엔터를 누르세요" 같은 설명 문구 넣지 않기.
