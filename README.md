# 글자 합체소

글자를 실제 유니코드 글자로 합치는 사이트와 옛한글 키보드(초성 124 · 중성 94 · 종성 137)입니다.

- `index.html`을 웹 서버에 올리면 동작합니다. GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root
- 옛한글 키보드 주소: `index.html#keyboard`
- 완성형(현대 한글)은 NFC로, 옛 자모가 섞인 음절은 첫가끝 자모(U+1100, U+A960, U+D7B0 블록)로 입력합니다.

## 글꼴
`fonts/oldhangul.woff`는 Noto Sans CJK KR에서 한글 자모만 추출한 파일이며 SIL Open Font License 1.1을 따릅니다.
