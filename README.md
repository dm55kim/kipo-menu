# kipo Menu (다국어 모바일 메뉴)

QR 코드로 접속하는 kipo 요리 메뉴판입니다. English / 中文 / 日本語 / 한국어를 지원합니다.

- 주소: https://dm55kim.github.io/kipo-menu/
- 언어별 바로가기: 주소 뒤에 `#en`, `#zh`, `#ja`, `#ko`

## 수정 방법

1. `index.html`을 열고 연필 아이콘(Edit)을 누릅니다.
2. `const MENU = [` 아래에서 메뉴를 찾아 수정합니다.
   - 가격: `price: "18,800"`의 숫자만 바꾸면 모든 언어에 반영됩니다.
   - `star: true`는 ★ 표시, `isNew: true`는 NEW 표시입니다.
3. **Commit changes**를 누르면 1~2분 뒤 사이트에 반영됩니다.

> 저장소 이름을 바꾸거나 삭제하면 주소가 바뀌어 인쇄된 QR이 작동하지 않습니다.
