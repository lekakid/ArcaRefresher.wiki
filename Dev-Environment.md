권장 개발 환경
---
 - [VSCode](https://code.visualstudio.com/)
 - [Node.js v16.19.1](https://nodejs.org/download/release/v16.19.1/node-v16.19.1-x64.msi)

![image](https://user-images.githubusercontent.com/1362809/191440285-4c237ed0-102a-4293-b732-455bdd4b7b32.png)  
다른 개발 환경에서는 미리 세팅해둔 사항이 정상 동작하지 않을 수 있으니 VSCode 사용을 적극 권장합니다.  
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
1. 프로젝트를 로컬에 저장합니다.
```sh
cd [저장 프로젝트 경로]
git clone https://github.com/lekakid/ArcaRefresher.git
```

2. 패키지를 설치합니다.
```sh
npm install
```
> 현재 패키지 중 peerDeps 문제가 있는 관계로 'npm install --legacy-peer-deps'를 사용바랍니다.



프로젝트 디버그
---
1. 아래의 명령어를 입력해 디버그 코드를 생성합니다.
```sh
npm run dev
```

2. 생성된 /dist/ArcaRefresher.proxy.user.js 파일을 확장 프로그램에 추가합니다.  
![image](https://user-images.githubusercontent.com/1362809/224226171-69a5adb8-35ff-43c2-938b-a74856db82ee.png)


3. 간단한 코드 수정 후 새로고침을 해서 수정사항이 반영되는지 확인 후 디버그 작업을 하면 됩니다.


프로젝트 빌드
---
1. 아래의 명령어를 입력합니다.
```sh
npm run build
```

2. 생성된 /dist/ArcaRefresher.user.js 파일을 확장프로그램에 추가하여 사용합니다.  
![image](https://user-images.githubusercontent.com/1362809/191660939-2f1cbfb0-f1db-4325-a6e7-4dc7c6b7bdbd.png)