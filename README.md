# 5분 정보 도구 (web-tools)

`https://tool.5minutes-info.com/` — 설치 없이 브라우저에서 바로 쓰는 무료 웹 도구 모음.

## 구조

| 경로 | 내용 |
|---|---|
| `/` | 도구 허브 (`index.html`) — 앞으로 붙는 도구의 목록 |
| `/text-count/` | 글자수 세기·텍스트 변환 (공백 포함/제외, 단어·줄·문단, UTF-8 바이트, 대소문자·공백 정리·URL/Base64) |
| `/image-convert/` | 이미지 변환·리사이즈 (JPG·PNG·WebP → WebP·JPG·PNG, 최대 20장 ZIP) |
| `/pdf-merge/` | PDF 합치기·병합 (순서 바꿔 한 파일로, 합계 100MB·500페이지·30개) |
| `/pdf-split/` | PDF 분할·페이지 추출 (범위 추출·구간별·N페이지씩) |
| `/og/` | OG 이미지 5장 (1200×630 PNG) — 각 페이지 `og:image` |
| `/sitemap.xml`, `/robots.txt` | 검색엔진용 |
| `/404.html` | 없는 주소 안내 |

## 원칙

- **서버 전송 0.** 모든 계산·변환은 방문자 브라우저 안에서만 이뤄진다. 백엔드도 외부 CDN도 없다.
- **추가 비용 0.** GitHub Pages(public) + 커스텀 도메인만 쓴다.
- 모든 페이지는 **상대경로**로 내부 링크를 건다. 도메인이 바뀌면 각 페이지 head의 도메인 문자열만 바꾸면 된다.
- 새 도구를 붙일 때: `<도구>/index.html` 추가 → 루트 `index.html`·`text-count/index.html`의 `hubnav`, `sitemap.xml`, 그리고 각 페이지 하단 도구 목록의 `hidden`을 해제.

## 배포

`main` 브랜치 루트 = GitHub Pages (CNAME `tool.5minutes-info.com`).
