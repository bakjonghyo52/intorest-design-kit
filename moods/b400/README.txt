인토레스트 무드 키트 · 안내 (바른체 400 Regular)

표지판처럼 중립적인 굵기입니다. 핀, 화살표, 입장권처럼 뜻이 분명한 기호와 씁니다.

[들어 있는 파일]
  form/       완성 시안 poster, thumb, card (PNG와 편집용 SVG)
              입체 소재 type, object (도장 철판). 2400px 투명 PNG와 6초 반복 MP4
  objects/pin.svg  위치 핀
  objects/turn.svg  방향 전환
  objects/ticket.svg  입장권
  objects/clock.svg  시계
  objects/calendar.svg  달력
  objects/exit.svg  출구
  lettering/  '출구' 레터링 SVG (글자는 윤곽선)
  motion/     글자 모션과 오브젝트 모션. SVG 원본과 1080x1080, 30fps, 3초 반복 MP4
  palette.svg, tokens.css  색상
  fonts/      IntoRestUpright-Regular.ttf 와 라이선스

[크기 맞추기]
오브젝트를 글자 크기와 같은 수치로 두면 기본 선의 두께가 글자의 획과 맞습니다.
글자가 400px이면 SVG도 400 x 400px로 놓으세요.

[색상]
바탕 #ffd21f  글자 #141414  강조 #ffffff  보조 #0b7a53

[추천] 행사 안내, 매장 사인, 지도, 이용 방법 카드
[짝짓기] 기호 하나와 단어 하나를 같은 높이로 나란히 둡니다.
[피할 것] 뜻 없이 장식으로만 쓰는 화살표.
[입체 움직임] 음절이 한 자씩 뒤집혀 다음 표지로 넘어갑니다.

Figma와 Illustrator에서는 objects와 lettering의 SVG를 끌어다 놓으세요.
움직이는 SVG는 브라우저에서 재생됩니다. 편집 프로그램에는 MP4를 넣으세요.
글꼴 MIT License · https://intorest.tech/font.html


form 폴더의 SVG는 backdrop, title-behind, object, text 층으로 나뉩니다. 제목을 고치려면 fonts 폴더의 TTF와 Pretendard를 먼저 설치하세요.
SVG에서는 제목 위에 떨어지는 그림자가 빠집니다. 그림자까지 필요하면 PNG를 쓰거나 전체 ZIP의 form-studio.html에서 제목을 바꿔 저장하세요.
