# 블록 대시 레이스 — 작업 메모

- 게임 전체는 `public/index.html` 한 파일 (Three.js r128, Firebase RTDB). 배포 저장소는 GitHub `realisco220614-star/block-dash` (GitHub Pages).
- 사용자는 초등 교사. 답변은 한국어로, 쉬운 말로.

## 맵 추가 규칙 (사용자 요청으로 정함)

- **맵이 3개 이상이 되는 순간**(3번째 맵을 추가할 때) 아래 두 가지를 사용자가 따로 말하지 않아도 함께 적용한다. → 지각 대소동(school) 추가 때 적용 완료: `MAP_BUILD`/`ensureMap`/`disposeMap`, `MAP_LIST`/`mapCards`. 새 맵은 `MAP_BUILD`와 `MAP_LIST`에 넣으면 된다.
  1. **고른 맵만 만들기**: 지금은 게임 시작 때 모든 맵(`buildGhost()` 등)을 미리 만든다. 맵을 고를 때 그 맵만 만들고, 다른 맵의 지오메트리·텍스처·머티리얼은 `dispose()`해서 태블릿 메모리를 맵 1개 수준으로 유지한다. 온라인에서는 `meta.map`이 바뀔 때, 혼자 연습은 시작할 때 만든다.
  2. **맵 카드 고르기 화면**: 지금은 맵 버튼이 한 줄(`MAP_OPTS`, `#soloMapSeg`, `#hMapSeg`)이라 4개부터 작은 폰에서 잘린다. 그림·이름이 있는 카드로 고르는 화면으로 바꾼다.
- 맵 개수는 3~5개를 권장했다. Firebase 사용량은 맵 개수와 무관하다(판 수·인원으로 정해짐).
- `database.rules.json`의 `meta.map` 검증(지금 `^(sky|ghost|school)$`)에 새 맵 이름을 추가해야 한다. 규칙이 바뀌면 사용자에게 Firebase 콘솔에 다시 붙여 넣으라고 알리고, 규칙 복사 아티팩트도 갱신한다.

## 이미지(텍스처) 넣을 때

- 사용자가 ChatGPT/Gemini로 만든 이미지를 주면 그대로 쓰지 말고 **512~1024px로 줄이고 JPG/WebP로 압축**(장당 100~300KB 목표)해서 `public/` 아래 맵별 폴더에 넣는다.
- 그 맵을 고를 때만 불러온다(위 "고른 맵만 만들기"와 함께).
