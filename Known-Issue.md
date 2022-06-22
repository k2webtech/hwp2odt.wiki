## 알려진 이슈

- 그리기 개체의  "개체 요소 속성" 중  "개체 생성 시 초기 폭", "개체 생성 시 초기 높이" 값이 문단 프레임 크기보다 큰 경우,\
  LibreOffice에서 그리는 개체 위치가 한컴Office에서의 위치와 다름 \
  (LibreOffice는 그리기 개체를 TextContent로 인식하면서 한컴오피스 방식과 차이가 있음)

- 묶음개체에 내 개체의 좌표값을 계산하지 못해 화면에서 엉뚱한 곳에 그림.\
  (회전 개체의 translation matrix, scale matrix, rotation matrix로부터 그려야 할 좌표를 계산하지 못함) \
  v0.4.4 에서 개선됨