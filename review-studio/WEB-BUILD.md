# /review-studio/ 웹 배포본 안내

이 폴더는 미니앱 `minnot-review-studio/index.html`(앱 안에서 쓰는 '리뷰 사진 & 멘트')을
일반 브라우저에서도 쓸 수 있게 배포한 복사본입니다.
원본 미니앱을 고쳐서 다시 복사할 때는 아래 세 가지를 다시 넣어 주세요. (2026-12-16 배포)

1. `<head>`의 `<meta name="robots" content="noindex, nofollow" />` — 검색에 안 잡히게
2. 저장 모달(`#saveModal`) 안내문의 `.modal-note` 한 줄
   "카톡 내 브라우저라면 다른 브라우저(사파리·크롬)로 열면 저장이 더 안정적입니다."
3. `#btnCopyReview`는 `navigator.clipboard.writeText()`를 먼저 시도하고,
   실패하면 `ta.select()` + `document.execCommand('copy')`로 넘어가게

QR은 `https://dmsal12549-sketch.github.io/review/?b=...`(짧은 링크)를 담고,
고객은 그 주소에서 문구 복사 → 네이버 리뷰 작성으로 이어집니다.
