# 김지니 작가 포트폴리오 (Kim Jini — Visual Artist)

동양화 작가 김지니의 공식 포트폴리오 홈페이지입니다. GitHub Pages로 공개되어 있습니다.

- 공개 주소: https://jinny595714-svg.github.io/
- 인스타그램: https://instagram.com/j.art5955
- 네이버 블로그: https://blog.naver.com/jnk5955
- 오픈갤러리: https://www.opengallery.co.kr/artist/A1200/
- 퍼블릭갤러리: https://public-gallery-shop.com/product/search.html?keyword=%EA%B9%80%EC%A7%80%EB%8B%88

## 구성

| 파일 | 내용 |
| --- | --- |
| `index.html` | 작품 77점 아카이브, 전시 모습(17개 전시 현장 사진), 판매된 작품(소장·낙찰 29점 전체), 작가노트, 전시·이력(CV), 문의 — 단일 HTML 페이지 |
| `img/` | 작품 이미지 (장지에 채색) |
| `img/exh/` | 전시 모습 현장 사진 17장 (JPEG q85, 최대 변 1200px) |
| `img/sold/` | 아카이브에 없던 판매 작품 이미지 11장 (JPEG q85, 최대 변 1200px) — 블로그 sold out(판매된작품) 카테고리 전체 보강 |
| `robots.txt` | 검색 로봇 허용 및 사이트맵 위치 |
| `sitemap.xml` | 검색엔진 제출용 사이트맵 |

## 빌드 결과물 두 가지 (`tmp_build/build_site.py`)

- **`artist-site/`** — 공개 웹(GitHub Pages) 배포용. 전시 사진은 `img/exh/exh-01.jpg`~`exh-17.jpg`, 새 판매 작품 이미지는 `img/sold/*.jpg` 파일로 lazy 로드.
- **`miniapp-site/`** — Pickle 미니앱(`4cda7e67-196a-43a5-997a-540b05120f09`) 업데이트용. 미니앱은 한 폴더에서 이미지 등 파일을 80개까지만 받아(작품 77장 + 전시 17장 = 94개 초과) 전시 사진이 잘리므로, 같은 빌드가 전시 사진 17장과 `img/sold/` 판매 이미지 11장을 data URI로 인라인한 `miniapp-site/index.html`과 작품 이미지 77장(`miniapp-site/img/`)을 자동 생성한다.
  - 미니앱 업데이트: `mini-app list`로 `seen` 확인 → `mini-app update 4cda7e67-196a-43a5-997a-540b05120f09 --file miniapp-site/index.html --seen <seen>`

## 검색엔진 등록

- 네이버 서치어드바이저: https://searchadvisor.naver.com
- 구글 서치콘솔: https://search.google.com/search-console

소유권 확인 메타태그가 발급되면 `index.html`의 `<head>`에 추가합니다.

## 메타 정보

- `<meta name="description">`, `keywords`, `author`, `robots`
- `<link rel="canonical">`
- Open Graph / Twitter Card (`summary_large_image`)
- JSON-LD 구조화 데이터 (`Person` / `VisualArtist`)
