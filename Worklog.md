## TMT Worklog

<details>
<summary>김지은</summary>  
<br/> 

- 메인페이지
  - 지역검색
  - 테마선택
  - 날짜선택
  - 해당하는 여행지목록랜더
  - 카카오 지도(
- 마이페이지
</details>  <br/> 

<details>
<summary>나원빈</summary>  
<br/> 

- 랜딩페이지
  - 로고, 멘트
  - 스크롤 애니메이션, 서비스 소개
  - 스크롤 애니메이션, 각 페이지 소개
  - 추가중 ..
- 로그인/가입(모달)
</details>  <br/> 


<details>
<summary>이유림</summary>  
<br/> 

- 엘라스틱 서치
  - provinceSearch
- 배포
- 디비
- API
  - OAuth         // 로그인 + 회원가입
  -  signIn         // 로그인
  -  signUp         // 회원가입
  -  signOut         // 로그아웃
  -  userInfo         // 회원정보조회
  -  userInfo        // 비밀번호 수정
</details>  <br/> 

<details>
<summary>이상렬</summary>  
<br/> 

- 추천 알고리즘
- 디비
    recommend     // 추천알고리즘
    TripFilterList    // 테마랑 지역코드로 분류해서 리스트
    list         // 장소마다 좋아요 순으로 정렬되게 리스트 렌더
    deleteSpot     // 여행장소 스택 추가
    insertSpot     // 여행장소 스택 제거
    myPage        // 보내야할 정보는 많은데 db에 있는거 보내주기만 하면 됨
    like        // 내가 좋아한 장소 보여주는거  -> 마이페이지에서 사용    
    like         // 2가지 처리 하나는 내가 좋아한 장소를 userData 테이블에 추가(장소명) + place테이블에 좋아요 수 +1
</details>  <br/> 



리액트랑 
순수JS는 app.js에 속할수없다.!
html js파일을 열수는 있다.
-> 경로를 잘 해야한다. 
local3000에 Html이 메인으로 떠야하고
라우터로 3000/map에 react가 떠야한다.
=> 로컬은 문제없을 것 같지만 배포가 걱정이다.
