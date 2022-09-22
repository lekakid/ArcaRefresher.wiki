사용 애플리케이션
---
 - [VSCode](https://code.visualstudio.com/)
 - [Git](https://git-scm.com/downloads)
 - [SourceTree](https://www.sourcetreeapp.com/): Git을 GUI 환경에서 사용할 수 있습니다.
 - [Node.js v12.18.3](https://nodejs.org/download/release/v12.18.3/node-v12.18.3-x64.msi): 프로젝트 코드를 빌드하는데 사용됩니다.

![image](https://user-images.githubusercontent.com/1362809/191440285-4c237ed0-102a-4293-b732-455bdd4b7b32.png)  
VSCode가 아니어도 상관은 없지만, 프로젝트 내에 환경설정을 공유해두었기 때문에 사용을 추천드립니다.  
Extensions 메뉴에서 @recommended를 입력해 확인하실 수 있습니다.

라이브러리
---
### React
본 프로젝트는 React 라이브러리를 기반으로 만들어졌습니다.  
React에 대해서 잘 모르시는 분은 [공식 자습서](https://ko.reactjs.org/tutorial/tutorial.html)를 참고바랍니다.

### Material UI
주요 컴포넌트 구현에 라이브러리인 MUI v4를 사용합니다.  
이에 대한 문서는 [이곳](https://v4.mui.com/getting-started/usage/)을 참고바랍니다.



프로젝트 사전 준비
---
1. 프로젝트는 아래의 Git 명령어를 통해서 로컬에 저장하실 수 있습니다.
```sh
cd [저장 프로젝트 경로]
git clone https://github.com/lekakid/ArcaRefresher.git
```

2. VSCode에서 폴더를 선택하여 프로젝트를 열어서 사용합니다.  
이 프로젝트에는 별도의 프로젝트 파일이 존재하지 않습니다.

3. 아래의 명령어를 입력하여 프로젝트에 사용하는 노드 모듈을 설치합니다.
```sh
npm install
```



프로젝트 디버그
---
1. 아래의 명령어를 입력해 디버그 코드를 생성합니다.
```sh
npm run dev
```

2. 생성된 /dist/ArcaRefresher.debug.user.js 파일을 확장 프로그램에 추가하여 사용합니다.  
![image](https://user-images.githubusercontent.com/1362809/191445750-ec6d515b-12bd-48e2-b230-48de40a02cba.png)


### 브라우저 디버그 환경 관련
Violentmonkey는 구조상 이 디버그 스크립트를 바로 사용할 수 없습니다.  
Tampermonkey 환경에서 테스트바랍니다.
둘 다 동작하지 않을 경우 [대안 확장 프로그램](https://chrome.google.com/webstore/detail/orangemonkey/ekmeppjgajofkpiofbebgcbohbmfldaf)을 첨부하였으니 참고바랍니다.


### 빌드 파일과 무슨 차이가 있는가?
빌드 파일과 달리 디버그 기능이 포함된 원본에 가까운 코드로 번들링이 진행됩니다.
콘솔창에서 디버그 메세지가 뜰 경우 오류 추적이 용이합니다.


프로젝트 빌드
---
1. 아래의 명령어를 입력합니다.
```sh
npm run build
```

2. 생성된 /dist/ArcaRefresher.user.js 파일을 확장프로그램에 추가하여 사용합니다.  
![image](https://user-images.githubusercontent.com/1362809/191660939-2f1cbfb0-f1db-4325-a6e7-4dc7c6b7bdbd.png)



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