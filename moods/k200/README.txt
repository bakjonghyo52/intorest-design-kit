인토레스트 무드 키트 · 궤도 (기본체 200 ExtraLight)

얇은 사선이 밤하늘의 궤적처럼 지나갑니다. 큰 화면에 글자 하나만 띄울 때 어울립니다.

[들어 있는 파일]
  form/       완성 시안 poster, thumb, card (PNG와 편집용 SVG)
              입체 소재 type, object (진주 새틴). 2400px 투명 PNG와 8초 반복 MP4
  objects/orbit.svg  공전 궤도
  objects/constellation.svg  별자리
  objects/crescent.svg  초승달
  objects/comet.svg  혜성
  objects/ringed-planet.svg  고리 행성
  objects/moon-phases.svg  달의 위상
  lettering/  '공전' 레터링 SVG (글자는 윤곽선)
  motion/     글자 모션과 오브젝트 모션. SVG 원본과 1080x1080, 30fps, 3초 반복 MP4
  palette.svg, tokens.css  색상
  fonts/      IntoRest-ExtraLight.ttf 와 라이선스

[크기 맞추기]
오브젝트를 글자 크기와 같은 수치로 두면 기본 선의 두께가 글자의 획과 맞습니다.
글자가 400px이면 SVG도 400 x 400px로 놓으세요.

[색상]
바탕 #11143a  글자 #f5f1ff  강조 #c3b2ff  보조 #6f7dff

[추천] 전시 포스터, 앨범 커버, 향·주얼리 브랜드 필름
[짝짓기] 제목은 화면 폭의 60% 이상으로 키우고 여백을 절반 넘게 둡니다.
[피할 것] 작은 썸네일과 복잡한 사진 위. 획이 배경에 묻힙니다.
[입체 움직임] 고리가 글자를 감싸고 위성이 8초에 한 바퀴 돕니다.

Figma와 Illustrator에서는 objects와 lettering의 SVG를 끌어다 놓으세요.
움직이는 SVG는 브라우저에서 재생됩니다. 편집 프로그램에는 MP4를 넣으세요.
글꼴 MIT License · https://intorest.tech/font.html


form 폴더의 SVG는 backdrop, title-behind, object, text 층으로 나뉩니다. 제목을 고치려면 fonts 폴더의 TTF와 Pretendard를 먼저 설치하세요.
SVG에서는 제목 위에 떨어지는 그림자가 빠집니다. 그림자까지 필요하면 PNG를 쓰거나 전체 ZIP의 form-studio.html에서 제목을 바꿔 저장하세요.
