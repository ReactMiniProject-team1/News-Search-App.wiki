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

# 🛠️ 기능

- routes
  - main page와 clipped page로 나눈다.
- axio
  - get api로 데이터를 받아온다.
  - post api로 받아온 데이터를 보여준다.
- setTimeout()
  - 검색시 0.5초를 계산한다.
- Intersection Observer API
  - 무한 스크롤이 가능하다.
- toggle
  - 모든 기사에 clip 버튼을 생성한다.
- href, target
  - 모든 기사에 해당 페이지 링크 연결하여 새 페이지로 연다.
- local storage
  - 클립된 뉴스를 저장한다.
- redux toolkit
  - 상태 관리를 한다.

# 🎨 Design Prototype

- main page

![image](https://user-images.githubusercontent.com/107878466/186591222-06aeb8a0-1999-4084-895a-d12bfabf4c11.png)

- clipped page

![image](https://user-images.githubusercontent.com/107878466/186596013-46941b4e-489b-42b2-b4be-3c2662f301f0.png)

# 📜 git commit rules

- Feat : 코드나 테스트를 추가했을 때
- Fix : 버그를 수정했을 때
- Remove : 코드를 제거했을 때
- Update : 코드보다는 문서나 라이브러리 등을 보완했을 때
- Docs : 문서를 수정했을 때
- Style : 코드 포맷팅에 대한 부분 변경, CSS 등
- Rename : 이름을 변경했을 때
- Move : 코드를 이동할 때
- refac : 코드 리팩토링

