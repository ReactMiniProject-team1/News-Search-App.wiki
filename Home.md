# 🖥️ News Search App
The New York Times API를 사용한 뉴스 기사 검색 웹앱을 리액트로 개발하는 미니 프로젝트의 기록입니다.

# ✅ 요구사항

### 필수 요구사항 - Routing

- [ ] "/" url에서는 기사 검색 페이지 랜더한다.
- [ ] "/clip" url에서 내가 clip한 기사 페이지 랜더한다.
- [ ] 그 외 url은 "/"로 redirect 진행한다.

### 필수 요구사항 - input

- [ ] 마지막 타이핑 이후 0.5초 동안 추가 입력이 없으며, input value가 있는 경우 검색 api 호출한다.
- [ ] 최대 5개까지 search history 저장한다. (브라우저 종료해도 지속)
- [ ] search history가 존재하고 input에 focus 중이면 search history 노출한다.

### 필수 요구사항 - news list

- [ ] "/"와 "/clip"은 기사 리스트를 렌더한다.
- [ ] 기사 리스트는 다음 내용을 포함하는 기사 카드를 렌더한다. (타이틀 / 날짜 / clip하기 버튼 / 자세히 보기 버튼)
- [ ] infinite scroll (스크롤이 마지막에 닿았을 때 다음 페이지 요청)
- [ ] 첫 페이지가 화면의 높이를 모두 채우지 못한 경우에도 페이지 요청

### 필수 요구사항 - clip

- [ ] 기사 카드의 clip버튼을 클릭하여 해당 기사를 즐겨찾기한다.
- [ ] clip된 기사들은 "/clip"에서 확인할 수 있다.
- [ ] clip된 기사들은 브라우저를 재시작하여도 유지된다.
- [ ] 기사를 unclip 하면 더는 "/clip"에서 확인할 수 없다.

# 🎨 Design Prototype

- main page

![image](https://user-images.githubusercontent.com/107878466/186591222-06aeb8a0-1999-4084-895a-d12bfabf4c11.png)

- clipped page

![image](https://user-images.githubusercontent.com/107878466/186596013-46941b4e-489b-42b2-b4be-3c2662f301f0.png)
