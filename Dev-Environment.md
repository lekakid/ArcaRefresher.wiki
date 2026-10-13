권장 개발 환경
---
 - [VSCode](https://code.visualstudio.com/)
 - [Node.js v22](https://nodejs.org/ko/download/archive/v22.23.3)

![image](https://user-images.githubusercontent.com/1362809/191440285-4c237ed0-102a-4293-b732-455bdd4b7b32.png)  
다른 개발 환경에서는 미리 세팅해둔 사항이 정상 동작하지 않을 수 있으니 VSCode 사용을 권장합니다.  
Extensions 메뉴에서 @recommended를 입력해 확인하실 수 있습니다.

주요 패키지
---
### [React](https://18.react.dev/)
UI 구성은 React 라이브러리를 기반으로 만들어졌습니다.  

### [Material UI](https://mui.com/material-ui/getting-started/)
주요 컴포넌트 구현에 MUI v9를 사용합니다. 

### [Redux](https://redux.js.org/introduction/getting-started)
monkey 계열 확장 프로그램 저장소 기능과 Redux를 연동하여 데이터를 관리하고 있습니다.  



프로젝트 다운로드
---
1. 프로젝트를 로컬에 저장합니다.
```sh
git clone https://github.com/lekakid/ArcaRefresher.git
```

2. 패키지를 설치합니다.
```sh
npm install
```


프로젝트 디버그 (Tampermonkey)
---

1. 아래의 명령어를 입력해 개발 서버를 실행합니다.
```sh
npm run dev
```

2. [자동으로 열린 창](http://localhost:3000/)에서 설치를 허용합니다.
<img width="624" height="404" alt="image" src="https://github.com/user-attachments/assets/c03d3fe8-b55a-4a39-849c-cebbcde148e0" />



3. 코드 수정 후 저장 해 수정사항이 반영되는지 확인합니다.


프로젝트 빌드
---
1. 아래의 명령어를 입력합니다.
```sh
npm run build
```

2. 생성된 /dist/ArcaRefresher.user.js 파일을 확장프로그램에 추가하여 사용합니다.  
![image](https://user-images.githubusercontent.com/1362809/191660939-2f1cbfb0-f1db-4325-a6e7-4dc7c6b7bdbd.png)