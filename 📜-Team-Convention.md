### Commit Convention

- Prefix
  - Feat : 코드나 테스트를 추가했을 때
  - Fix : 버그를 수정했을 때
  - Remove : 코드를 제거했을 때
  - Update : 코드보다는 문서나 라이브러리 등을 보완했을 때
  - Docs : 문서를 수정했을 때
  - Style : (CSS등) 코드 포맷팅에 대한 부분 변경을 했을 때
  - Rename : 이름을 변경했을 때
  - Move : 코드를 이동할 때
  - Refac : 코드 리팩토링

### Code Convention
- 함수식 설정
```js
export default function Header() {
    return (
      <HeaderWrapper></HeaderWrapper>
    );
}
```
- 스타일 컴포넌트`<ItemSt />`와 컴포넌트`<Item />`명명 방식

- .prettierrc
```js
{
  "singleQuote": false,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80
}
```