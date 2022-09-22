기여를 처음 시작하시는 분은 [개발 환경 문서](../Dev-Environment)를 참고바랍니다.


프로젝트 폴더 구조
---
### src
![image](https://user-images.githubusercontent.com/1362809/191680617-c909da32-23e5-4544-9fbc-b76ffc6e5df0.png)

- component: feature, menu 이하 여러곳에서 공통으로 사용되는 컴포넌트 모음
- core: 리프레셔 구현에 필요한 핵심 파일 모음
- feature: 리프레셔 각종 기능 모듈 모음
- func: 다양한 곳에서 활용되는 함수 모음
- menu: 기능 모듈이 제공하는 설정이나 메뉴 등을 구현
- util: 기능 모듈에서 공통적으로 사용하는 훅 등의 구현에 사용되는 모듈 모음

index.jsx를 기준으로 번들링을 시작합니다.  
App.jsx 부터 본격적인 리액트 컴포넌트 구조로 들어갑니다.



컴포넌트 렌더링 구조
---
작성 중...