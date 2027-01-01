# 단산학당 영상관

https://pcwook-dev.github.io/dansan-column/

`main`에 올리면 자동으로 공개됩니다. 화면(`index.html`)은 아래 세 목록 파일을 읽어 채웁니다.

| 파일 | 내용 |
|---|---|
| `columns.json` | 칼럼 영상. 예약 작업이 새 글마다 자동으로 추가합니다. |
| `contents.json` | 고전 영상과 책 홍보 영상 |
| `books.json` | 새 책. 전체 목록은 공식 홈페이지에 있으므로 최근 책 네 권만 둡니다. |

## 영상 추가하기 (`contents.json`)

- `id`: 영문 소문자, 숫자, 하이픈. 공유 링크(`#v-id`)에 쓰이므로 나중에 바꾸지 않습니다.
- `type`: `classic`(고전 영상) 또는 `book`(책 홍보)
- `title`, `book`, `summary`, `hanja`(`[[한자, 독음, 뜻]]`)
- 논어는 `"book": "논어"`와 편 이름 `"part": "學而"`를 넣으면 편별로 묶입니다.
- 영상은 둘 중 하나를 씁니다. 둘 다 있으면 올린 파일을 재생하고, 유튜브는 원본 강의로 연결합니다.
  - 유튜브: `"youtube": "영상ID"`
  - 직접 올린 파일: `"file": "이름"`. `videos/이름.mp4`와 `posters/이름.jpg`가 필요합니다. 한 파일은 25MB 이하로 만들고, 가로 영상이면 `"wide": true`를 더합니다.
- 선택: `date`(2027-01-05), `link`와 `linkText`(책 구매 링크 등)

## 책 추가하기 (`books.json`)

`title`, `label`(표지에 세로로 쓸 짧은 제목), `sub`, `publisher`, `group`(`사서`, `삼경`, `그 밖`), `url`
