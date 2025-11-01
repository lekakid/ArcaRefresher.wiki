개요
---
보안상의 이유로 제한하는 기능이 있으며 리프레셔를 정상적으로 사용하려면 설정을 일부 변경해야합니다.

클립보드 접근권한 (파이어폭스 127 버전 미만)
---
오른쪽 클릭 메뉴의 클립보드 복사를 지원합니다.

1. 주소창에 about:config을 입력합니다.
1. dom.events.asyncClipboard.clipboardItem 값을 더블 클릭하여 true로 수정합니다.
![image](https://user-images.githubusercontent.com/1362809/190956579-f0c5c36c-31c2-46d2-8694-bf627e7db0ff.png)

서비스워커 등록허용
---
보안상의 이유로 제한되는 서비스 워커에 예외 설정을 추가해 이미지 다운로드 기능을 지원합니다.

1. 파이어폭스 설정창을 엽니다.
1. 쿠키 및 사이트 데이터 항목을 찾습니다.  
![image](https://user-images.githubusercontent.com/1362809/190957001-757940a4-80d9-4bbd-80a8-a38f2c1365b3.png)
1. 예외 관리를 열어 https://jimmywarting.github.io 를 입력 후 세션 허용을 해줍니다.  
![image](https://user-images.githubusercontent.com/1362809/190957121-13f1da13-7657-4560-ab1e-3d3e7b6cab32.png)
1. 변경 내용 저장을 눌러 설정을 저장합니다.