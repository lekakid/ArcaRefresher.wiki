# 기능 소개
아카라이브의 기능을 미리보는 GIF 이미지와 설명이 제공됩니다.

## 게시판 조회 시
### 일정 시간 간격 자동 새로고침
> ![새로고침](https://user-images.githubusercontent.com/1362809/90130796-07006f00-dda6-11ea-9243-57ffaa539db0.gif)

3/5/10초 간격으로 게시물을 갱신해줍니다.

> ![관리 중 새로고침 중지](https://user-images.githubusercontent.com/1362809/90131571-509d8980-dda7-11ea-886d-fd1f2754db7a.gif)

채널 관리자가 이용 시 게시물 삭제 작업을 시작하면 일시중지됩니다.

### 채널 상단 공지사항 숨김
> ![공지사항 접기](https://user-images.githubusercontent.com/1362809/90131246-c6edbc00-dda6-11ea-984f-f9d9fe4ceff1.gif)

채널 상단의 공지사항 접기 버튼을 눌러 접어둘 수 있습니다.

### 특정 카테고리 게시물 미리보기 차단
> ![미리보기 숨기기](https://user-images.githubusercontent.com/1362809/90132313-868f3d80-dda8-11ea-815a-71a75fa7fa18.gif)

지정한 카테고리의 미리보기가 뜨지 않도록 할 수 있습니다.

## 게시물 조회 시
### 게시물 및 댓글 작성자 프로필 아바타 숨김
> ![image](https://user-images.githubusercontent.com/1362809/90133348-40d37480-ddaa-11ea-968c-7cbf9d86d84f.png)

게시물이나 댓글 작성자 옆에 나오는 프로필 아바타를 숨길 수 있습니다.

### 본문 이미지 숨기기
> ![본문 이미지 숨기기](https://user-images.githubusercontent.com/1362809/90134076-8e9cac80-ddab-11ea-9483-fe7f35889013.gif)

게시물 내 본문 이미지를 숨길 수 있습니다.

### 미디어 컨텐츠 우클릭 메뉴
> ![image](https://user-images.githubusercontent.com/1362809/90134562-5184ea00-ddac-11ea-98a8-8627ee36a894.png)

> ![image](https://user-images.githubusercontent.com/1362809/90135302-7168dd80-ddad-11ea-9157-820d703692fa.png)

게시물에 첨부된 동영상, 이미지 관련 우클릭 메뉴를 지원합니다.

### 댓글 *수정됨 표시 숨기기
> ![image](https://user-images.githubusercontent.com/1362809/90135534-c3a9fe80-ddad-11ea-8b7d-c424a0e1de3c.png)

댓글 수정 시 남는 *수정됨 표시를 숨길 수 있습니다.

### 댓글 새로고침 버튼 추가
> ![image](https://user-images.githubusercontent.com/1362809/90135609-e20ffa00-ddad-11ea-943d-08f9b685aa11.png)

댓글 목록 최상단과 최하단에 새로고침 버튼을 추가해줍니다.

## 게시물 작성 시
### 게시물 작성 시 저장한 미디어 컨텐츠 자동으로 추가
> ![자짤](https://user-images.githubusercontent.com/1362809/90135933-5ea2d880-ddae-11ea-9768-42561ff1c1f7.gif)

게시물 조회 중 특정 이미지나 동영상을 자짤로 등록할 수 있습니다.  
자짤로 등록한 컨텐츠는 게시물 작성 시 자동으로 최상단에 첨부됩니다.

### 클립보드 이미지를 즉시 업로드
> ![클립보드 업로드](https://user-images.githubusercontent.com/1362809/90136437-22bc4300-ddaf-11ea-851b-c353fee92de5.gif)

클립보드에 복사한 이미지를 즉시 업로드할 수 있습니다.

## 기타
### 상단 헤더 고정
> ![고정 헤더](https://user-images.githubusercontent.com/1362809/90136617-6911a200-ddaf-11ea-8bd3-0b05a84233b2.gif)

사이트 헤더를 항상 화면 최상단에 고정 시켜줍니다.

### 차단 기능
> ![차단](https://user-images.githubusercontent.com/1362809/90137429-91e66700-ddb0-11ea-8209-89e19348c917.gif)

> ![아카콘 차단](https://user-images.githubusercontent.com/1362809/90137919-3f597a80-ddb1-11ea-8ed7-e4451263ac0a.gif)

이용자, 키워드, 아카콘을 차단할 수 있습니다.  

정규표현식으로 구현되었으며 응용 시 적은 키워드로 다양한 대상을 차단하는 것이 가능합니다.

* [위키피디아 정규표현식](https://ko.wikipedia.org/wiki/%EC%A0%95%EA%B7%9C_%ED%91%9C%ED%98%84%EC%8B%9D)
* [Mozilla Dev Net 문서](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/%EC%A0%95%EA%B7%9C%EC%8B%9D)

### 단축키로 빠른 이동
#### 게시판에서
|단축키|기능|
|:-----:|----|
|W|게시물 작성|
|E|헤드라인 전환|
|D|이전 페이지|
|F|다음 페이지|

#### 게시물 보기에서
|단축키|기능|
|:-----:|----|
|A|게시판으로|
|R|댓글 목록으로 스크롤|
|W|댓글 입력창으로 이동|
