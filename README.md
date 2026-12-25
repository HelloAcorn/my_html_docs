# my_html_docs

티스토리 글에 넣는 HTML 자료를 모아 두는 저장소입니다. 글마다 폴더를 하나씩 만들고, 그 안에 `index.html`을 둡니다.

## 자료 목록

| 폴더 | 내용 | 주소 |
|---|---|---|
| `rag` | RAG가 답을 찾는 과정 (클릭해서 넘기는 8장면, 청크 사이즈와 k를 바꿔 볼 수 있음) | https://helloacorn.github.io/my_html_docs/rag/ |

## 티스토리에 넣기

글쓰기 화면에서 HTML 블록을 추가하고 아래 코드를 붙여넣습니다.

```html
<style>.html-doc{container-type:inline-size}.html-doc iframe{display:block!important;width:100%!important;height:min(900px,178vw)!important;max-height:none!important;border:0!important}@container (min-width:855px){.html-doc iframe{height:56.25cqw!important}}</style>
<div class="html-doc"><iframe src="https://helloacorn.github.io/my_html_docs/rag/" width="100%" height="900"></iframe></div>
```

높이를 `<iframe style="...">`에 직접 적으면 안 됩니다. 티스토리가 저장할 때 iframe의 `style`과 `title`을 지웁니다. 위 코드처럼 `<style>`로 따로 적으면 남습니다. (2026-12-25 확인)

글이 들어가는 칸이 좁으면 세로 화면, 855px보다 넓으면 가로 화면으로 나옵니다. `@container`가 붙은 부분이 넓을 때 높이를 맞춰 줍니다.

## 새 자료 추가하기

1. 영문 이름으로 폴더를 만들고 `index.html`을 넣습니다. 예: `embedding/index.html`
2. 커밋하고 1~2분쯤 기다리면 `https://helloacorn.github.io/my_html_docs/폴더이름/`으로 열립니다.
3. 위 코드에서 `src` 주소만 바꿔 티스토리에 넣습니다.

## 주의할 점

- 이미 글에 넣은 폴더는 이름을 바꾸거나 지우지 않습니다. 글에서 자료가 보이지 않게 됩니다.
- 파일을 수정하면 그 자료를 넣은 글에도 바뀐 내용이 나옵니다.
- 공개 저장소이므로 비밀번호, API 키, 회사 자료는 올리지 않습니다.

## 글꼴

`rag`에는 Jua(Woowa Brothers)와 Pretendard(Kil Hyung-jin)에서 쓰인 글자만 추려 넣었습니다. 두 글꼴 모두 SIL Open Font License 1.1을 따릅니다.
