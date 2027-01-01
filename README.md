# 단산학당 영상관

https://pcwook-dev.github.io/dansan-column/

쉽게 풀어 만든 영상과 책 홍보 영상만 모읍니다. 원본 강의, 책 목록, 강좌 신청은 공식 홈페이지 https://dansan.co.kr 에 있습니다.
`main`에 올리면 자동으로 공개됩니다.

| 파일 | 내용 |
|---|---|
| `columns.json` | 칼럼 영상. 예약 작업이 새 글마다 자동으로 추가합니다. |
| `contents.json` | 쉽게 푼 고전 영상과 책 홍보 영상 |

## 영상 추가하기 (`contents.json`)

- `id`: 영문 소문자, 숫자, 하이픈. 공유 링크(`#v-id`)에 쓰이므로 나중에 바꾸지 않습니다.
- `type`: `classic`(고전) 또는 `book`(책 홍보)
- `book`: 고전은 논어, 맹자, 대학, 중용, 시경, 서경, 주역, 천자문, 한시 가운데 하나. 책 홍보는 책 제목.
- `title`, `summary`, `hanja`(`[[한자, 독음, 뜻]]`)
- `file`: `videos/이름.mp4`(25MB 이하)와 `posters/이름.jpg`(9:16)의 이름. 가로 영상이면 `"wide": true`를 더합니다.
- `youtube`: 영상 ID. `file`이 있으면 "원본 강의 듣기" 단추가 되고, 없으면 이 영상을 재생합니다.
- `soon`: `true`이면 아직 준비 중인 영상이라 목록에 나오지 않습니다.
- 선택: `date`(2027-01-05), `link`와 `linkText`(책 구매 링크 등)
