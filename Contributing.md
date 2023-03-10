기여하기에 앞서 가급적이면 [개발 환경](./Dev-Environment)을 준수해주시기 바랍니다.


프로젝트 폴더 구조
---
![image](https://user-images.githubusercontent.com/1362809/191680617-c909da32-23e5-4544-9fbc-b76ffc6e5df0.png)

- component: feature, menu 이하 여러곳에서 공통으로 사용되는 컴포넌트 모음
- core: 리프레셔 구현에 필요한 핵심 파일 모음
- feature: 리프레셔 각종 기능 모듈 모음
- func: 다양한 곳에서 활용되는 함수 모음
- menu: 기능 모듈이 제공하는 설정이나 메뉴 등을 구현
- util: 기능 모듈에서 공통적으로 사용하는 훅 등의 구현에 사용되는 모듈 모음



컴포넌트 렌더링 구조
---
![image](https://user-images.githubusercontent.com/1362809/191890910-f0a23b36-ecf7-4d2b-bd10-53896e692c0e.png)

유틸 컴포넌트 > 기능 컴포넌트 > 각종 메뉴 컴포넌트 순으로 렌더링합니다.  
기능 컴포넌트는 feature/index 에서 구조를 확인하실 수 있습니다.  
메뉴 컴포넌트는 menu/index 에서 구조를 확인하실 수 있습니다.



기능 폴더의 구조
---
![image](https://user-images.githubusercontent.com/1362809/224220092-1d982136-de84-40c9-b1cd-875880615f03.png)
```bash
_Template
|-- ArticleMenu.jsx
|-- ConfigMenu
|   |-- View.jsx
|   `-- index.jsx
|-- ContextMenu.jsx
|-- Feature.jsx
|-- FeatureInfo.jsx
`-- slice.jsx
```
~Menu로 끝나는 컴포넌트들은 2개 이상의 파일로 구성할 필요가 있다면 폴더로 묶고 index.jsx를 작성합니다.  
Feature.jsx에 주요 기능을 작성합니다.


설정 데이터의 관리
---
> 💡 redux slice의 기본적인 작성법은 [Redux Toolkit 문서](https://redux.js.org/tutorials/fundamentals/part-8-modern-redux#using-createslice)를 참고바랍니다.

slice.jsx의 defaultStorage 오브젝트가 저장되는 설정의 기본값입니다.
```js
const defaultStorage = {
  myNewConfig: 'hello!',
};
```

initialState에서 사용자가 저장한 설정값을 불러와 병합합니다.  
그 후 Redux 관리 하에 제어됩니다.
```js
const initialState = {
  storage: getValue(Info.ID, defaultStorage),
  // 이 아래에 인터페이스 제어용 state 추가
  show: true,
};
```

각 slice들의 storage에 변화가 있을 때마다 monkey 저장소에 저장합니다.
```js
// core/store.jsx
let prevState = store.getState();

store.subscribe(() => {
  const currentState = store.getState();

  Object.entries(currentState)
    .filter(([, value]) => !!value.storage)
    .forEach(([key, value]) => {
      if (prevState[key].storage !== value.storage)
        setValue(key, value.storage);
    });

  prevState = currentState;
});
```


리듀서 작성 시 storage를 제어하는 경우 리듀서의 이름을 $로 시작해야합니다.
```js
export const slice = createSlice({
  name: Info.ID,
  initialState,
  reducers: {
    // 아래와 같이 추가합니다.
    toggleShow(state) {
      state.show = !state.show;
    },
    // storage를 제어하는 리듀서는 탭간 동기화 구분을 위해 이름을 $로 시작해야합니다!!
    $setMyNewConfig(state, action) {
      state.storage.myNewConfig = action.payload;
    },
  },
});
```


오른쪽 클릭 메뉴 구현 구조
---
작성 중...