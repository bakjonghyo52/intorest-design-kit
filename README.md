# 인토레스트 (IntoRest) 디자이너용 키트 · 한글 3D 포스터·유튜브 썸네일·카드뉴스 표지 30종

Korean poster, thumbnail and carousel templates. 10 themes, 30 layouts, editable SVG, PNG and motion assets. PNG · SVG · [MIT](LICENSE)

**어떤 파일을 받나요?** 인쇄용 A3 포스터, 1280×720 썸네일, 1080×1350 카드뉴스 표지 중 하나를 골라 10가지 무드로 만들 수 있습니다. 각 무드에는 2D 일러스트 SVG 6개도 들어 있습니다.

- **바로 편집** — 아래 전체 ZIP을 풀고 `form-studio.html`을 여세요. 예를 들어 ‘여름 세일’은 불꽃(k600) 무드에서 썸네일을 선택하고 제목을 두 줄로 바꿉니다.
- **Figma 작업** — v3.0.0 전체 ZIP의 `moods/k600/form/thumb.svg`를 가져옵니다. 제목을 편집할 때는 해당 TTF를 설치하세요. 저장소의 WebP는 미리보기이며 GitHub의 기본 소스 ZIP과 릴리스 파일의 구성이 다릅니다.
- **조판 학습** — `design-guide.html`은 7가지 배치의 제목·본문·여백을 보여 줍니다. 3D 편집기가 필요한 경우 WebGL2 지원을 확인하세요. 지원하지 않는 환경에서는 완성 PNG와 SVG를 사용할 수 있습니다.

[웹폰트 · npm](https://www.npmjs.com/package/intorest-font) · [설치용 서체](https://github.com/bakjonghyo52/intorest-font/releases/latest) · [디자인 키트](https://github.com/bakjonghyo52/intorest-design-kit) · [AI 스킬](https://github.com/bakjonghyo52/intorest-skill)

[전체 ZIP 받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Mood-Kits.zip) · [디자인 가이드](https://intorest.tech/design-kit.html#design-kit) · [인토레스트 폰트](https://github.com/bakjonghyo52/intorest-font)
![3D 포스터, 썸네일, 카드뉴스 시안](preview.jpg)

## 완성 시안과 입체 소재

무드마다 A3 포스터, 유튜브 썸네일, 카드뉴스 표지가 있습니다. 무드별 ZIP의 form 폴더에서 꺼내 쓰세요.

| 파일 | 쓰는 곳 |
|---|---|
| poster, thumb, card `.png` | 완성 화면. 3508×4961, 1280×720, 1080×1350 |
| poster, thumb, card `.svg` | Figma와 Illustrator. 배경, 제목, 그림, 작은 글자가 따로 나뉘고 제목은 글자로 남아 있음 |
| type, object `.png` | 다른 시안이나 사진에 얹는 소재. 2400×2400, 투명 배경 |
| type, object `.mp4` | 영상 편집. 1080×1080, 30fps, 끊김 없는 6초 또는 8초 반복 |

시안의 행사 이름, 날짜, 장소는 예시입니다. 실제 내용으로 바꿔 쓰세요.

전체 ZIP을 풀고 **폼 스튜디오**(`form-studio.html`)를 여세요. 제목, 작은 글자, 색, 그림의 크기와 각도를 바꿔 PNG, SVG, 영상으로 저장합니다. 인터넷 연결 없이 WebGL2를 지원하는 최신 브라우저에서 작동합니다.

웹에는 [form.js](form.js) 하나만 연결하면 됩니다. 외부 라이브러리가 필요 없습니다.

```js
const engine = IRForm.make()          // WebGL2가 없으면 null
await IRForm.fonts('k600', '여름 세일')
canvas.width = 1280; canvas.height = 720
IRForm.compose(engine, canvas, 'k600', 'thumb', {copy: ['여름', '세일'], samples: 32})
```

## 디자인 가이드

전체 ZIP을 풀고 **design-guide.html**을 브라우저에서 여세요. 무드 10종에 포스터 3종(그림·제목·일정 중심), 유튜브 썸네일, 카드뉴스, 릴스 커버, 발표 표지를 조합할 수 있습니다.

1. 무드와 배치를 고르고 제목, 본문, 캡션, 그림과 장식, 여백의 치수를 확인하세요.
2. 번호를 누르면 해당 요소가 강조됩니다. SVG 받기를 누르면 치수 표시가 없는 편집용 파일이 저장됩니다.
3. Figma에는 [figma](figma)의 윤곽선 SVG를 불러오세요. 제목을 직접 수정하려면 [examples](examples)의 HTML을 편집하세요. 각각 9개이며 카드뉴스 3장을 포함합니다. 웹폰트가 연결되도록 fonts 폴더 위치는 유지하세요.

## 무드별 다운로드
| 견본 | 무드 | 서체 | 추천 작업 | ZIP |
|---|---|---|---|---|
| <img width="96" src="moods/k200/form/object.webp" alt="궤도"> | [궤도](moods/k200/README.txt) | 기본체 200 | 전시 포스터, 앨범 커버, 향·주얼리 브랜드 필름 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Slanted-200.zip) |
| <img width="96" src="moods/k300/form/object.webp" alt="바람"> | [바람](moods/k300/README.txt) | 기본체 300 | 여행, 봄·여름 캠페인, 항공·레저, 릴스 커버 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Slanted-300.zip) |
| <img width="96" src="moods/k400/form/object.webp" alt="산책"> | [산책](moods/k400/README.txt) | 기본체 400 | 카페, 동네 행사, 로컬 브랜드, 에세이 카드뉴스 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Slanted-400.zip) |
| <img width="96" src="moods/k500/form/object.webp" alt="리듬"> | [리듬](moods/k500/README.txt) | 기본체 500 | 공연·페스티벌, 플레이리스트 썸네일, 음악 채널 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Slanted-500.zip) |
| <img width="96" src="moods/k600/form/object.webp" alt="불꽃"> | [불꽃](moods/k600/README.txt) | 기본체 600 | 유튜브 썸네일, 세일·오픈 공지, 스포츠, 숏폼 첫 장면 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Slanted-600.zip) |
| <img width="96" src="moods/b200/form/object.webp" alt="제도"> | [제도](moods/b200/README.txt) | 바른체 200 | 건축·인테리어, 기술 백서, 발표 표지, 전시 안내 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Upright-200.zip) |
| <img width="96" src="moods/b300/form/object.webp" alt="유리"> | [유리](moods/b300/README.txt) | 바른체 300 | 뷰티, 스킨케어, 앱 소개, 음료 패키지 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Upright-300.zip) |
| <img width="96" src="moods/b400/form/object.webp" alt="안내"> | [안내](moods/b400/README.txt) | 바른체 400 | 행사 안내, 매장 사인, 지도, 이용 방법 카드 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Upright-400.zip) |
| <img width="96" src="moods/b500/form/object.webp" alt="블록"> | [블록](moods/b500/README.txt) | 바른체 500 | 교육, 아동, 디자인 행사, 로고와 발표 자료 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Upright-500.zip) |
| <img width="96" src="moods/b600/form/object.webp" alt="도장"> | [도장](moods/b600/README.txt) | 바른체 600 | 패키지 스티커, 가격표, 이벤트 배지, 상품 상세 | [받기](https://github.com/bakjonghyo52/intorest-design-kit/releases/download/v3.0.0/IntoRest-Kit-Upright-600.zip) |

## 파일 고르기
- 포스터에는 objects 폴더의 투명 SVG 6개와 lettering 폴더의 글자 윤곽을 사용하세요. 새 제목은 fonts 폴더의 TTF를 설치해 입력하세요.
- 웹에는 motion 폴더의 움직이는 SVG를, 영상 편집에는 1080×1080, 30fps, 3초 MP4를 사용하세요. 글자와 그림이 따로 들어 있습니다.
- Figma에서는 palette.svg를 열고 웹에서는 tokens.css를 불러오세요. README.txt에 무드별 조합법과 네 가지 색상 코드가 있습니다.
- 글꼴의 저작권과 MIT 이용 조건은 각 무드의 fonts/LICENSE.txt에서 확인하세요.
[AI 에이전트 스킬](https://github.com/bakjonghyo52/intorest-skill)과 함께 사용하려면 원하는 무드의 파일과 원고를 에이전트에 제공하세요.

## 컨트리뷰터

[@bakjonghyo52](https://github.com/bakjonghyo52) · [@bbang-heeyeon](https://github.com/bbang-heeyeon)
