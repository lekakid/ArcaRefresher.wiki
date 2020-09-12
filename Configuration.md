# 설정
리프레셔의 설정에 대한 상세한 안내가 제공됩니다.

## 스크립트 설정
> ![image](https://user-images.githubusercontent.com/1362809/92983952-9aca7580-f4e1-11ea-8269-de0dee390bdd.png)

리프레셔의 기능 설정은 이용자의 편의를 위해 위와 같이 사이트 메뉴에 부착되는 형태로 제공됩니다.

## 설정 저장소
> ![image](https://user-images.githubusercontent.com/1362809/92984024-16c4bd80-f4e2-11ea-9676-76d4c5f51d50.png)

리프레셔가 실제로 설정들을 저장하는 값에 대해서는 스크립트 편집 메뉴의 값에서 볼 수 있습니다.
> 주의) Violentmonkey 이외의 유저스크립트 확장프로그램은 해당 기능을 제공하지 않을 수 있습니다.

오류 발생 시 조치에 도움이 될 수 있게 각 값들이 무엇을 의미하는지는 아래를 참고바랍니다.
|이름|유형|기본값|설명|
|:--:|---|------|---|
|refreshTime|Integer|5|자동 새로고침 반복 시간(0: 사용 안 함)|
|hideRefresher|Bool|false|새로고침 회전 애니메이션을 숨김 유무|
|useShortCut|Bool|false|단축키 설정 사용 유무|
|hideNotice|Bool|false|공지사항 숨김 유무|
|hideAvatar|Bool|false|프로필 아바타 이미지 숨김 유무|
|hideMedia|Bool|false|게시물 본문 이미지, 비디오 숨김 유무|
|hideModified|Bool|false|댓글 *수정됨 표시 숨김 유무|
|hideSideMenu|Bool|false|우측 사이드 메뉴 숨김 유무|
|myImage|HTML_String|''|글 작성 시 자동 첨부되는 이미지, 비디오 HTML 코드|
|blockRatedown|Bool|false|비추천 클릭 시 확인창 사용 유무|
|blockKeyword|Array(String, ...)|[]|뮤트할 키워드 목록|
|blockUser|Array(String, ...)|[]|뮤트할 사용자 목록|
|blockEmoticon|JSON(Bundle_ID_String: {Name_String, Array(Image_ID_String)}, ...)|{}|차단한 아카콘 목록|
|userMemo|JSON(ID: Memo_String, ...)|{}|이용자 메모 목록|
|useAutoRemoverTest|Bool|true|자동 삭제 테스트 사용 유무|
|autoRemoveUser|Array(String, ...)|[]|삭제할 키워드 목록|
|autoRemoveKeyword|Array(String, ...)|[]|삭제할 사용자 목록|
|category|JSON(Channel_Slug_String: {Category_Name: { color, previewFilter_Bool, blockArticle_Bool }, ...}, ...)|{}|채널별 카테고리 설정|