# 단산학당 영상관

https://pcwook-dev.github.io/dansan/

옛글 한 장을 영상 한 편으로 만나는 곳입니다. 고전관(`classic`), 책관(`book`), 칼럼관(`columns.json`)으로 나뉘고, 쉽게 풀어 만든 영상과 책 홍보 영상만 겁니다. 원본 강의, 책 목록, 강좌 신청은 공식 홈페이지 https://dansan.co.kr 에 있습니다.
`main`에 올리면 자동으로 공개됩니다.

| 파일 | 내용 |
|---|---|
| `columns.json` | 칼럼 영상. 예약 작업이 새 글마다 자동으로 추가합니다. |
| `contents.json` | 고전관 영상과 책관 영상 |
| `books.json` | 책관에 나오는 책 소개. 새 책은 맨 앞에 추가합니다. |

## 영상 추가하기 (`contents.json`)

- `id`: 영문 소문자, 숫자, 하이픈. 공유 링크(`#v-id`)에 쓰이므로 나중에 바꾸지 않습니다.
- `type`: `classic`(고전) 또는 `book`(책 홍보)
- `book`: 고전은 `lectures/index.json`의 `name` 가운데 하나(논어, 맹자, 시경, 한시 등). 책 홍보는 `books.json`의 `title`과 똑같은 책 제목.
- `title`, `summary`, `hanja`(`[[한자, 독음, 뜻]]`)
- `file`: `videos/이름.mp4`(25MB 이하)와 `posters/이름.jpg`(9:16)의 이름. 가로 영상이면 `"wide": true`를 더합니다.
- `youtube`: 바탕이 된 원본 강의 ID(`lectures/`에서 찾습니다). 넣으면 원본 강의 목록에 "영상 있음" 표시가 붙습니다. `file`이 있으면 "원본 강의 듣기" 단추가 되고, 없으면 이 영상을 재생합니다.
- `soon`: `true`이면 아직 만들지 않은 영상이라 카드로 나오지 않습니다. 영상을 올릴 때 `file`을 넣고 `soon`을 지웁니다.
- `date`: 올린 날(2027-01-05). 첫 화면 '새로 걸린 영상'에 고전, 책, 칼럼에서 가장 최근 영상이 한 편씩 나옵니다.
- 선택: `link`와 `linkText`(책 구매 링크 등)

## 책 추가하기 (`books.json`)

- `title`, `sub`(부제), `about`(한 줄 소개), `cover`(`covers/이름.jpg`, 세로 표지)
- `status`: `출간 준비 중`처럼 쓰고, 책이 나오면 지웁니다.
- `link`: 서점 주소. 넣으면 "책 사러 가기" 단추가 생깁니다. 문구는 `linkText`로 바꿉니다.
- 영상이 아직 없으면 책 소개만 나오고, `contents.json`에 영상을 올리면 그 옆에 함께 나옵니다.

## 원본 강의 목록 (`lectures/`)

단산학당 유튜브(@DansanAcademy) 재생목록을 책과 편으로 나눠 정리한 것입니다. 앞으로 쉬운 영상을 만들 차례표로도 씁니다.

- `index.json`: 책 이름, 한자, 파일 이름(`slug`), 강의 수. 화면에 나오는 순서이기도 합니다.
- `cheonjamun.json`(천자문)은 화면에서 뺐습니다. 다시 넣으려면 `index.json`에 추가합니다.
- `책.json`: `parts`는 `[편 이름, [[유튜브 ID, 강의 제목], ...]]`의 목록입니다. 강의를 더하면 `index.json`의 `count`도 고칩니다.
