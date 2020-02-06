# 교육과정
- 실습 ] 다건 DataCollection처리 
  - 공통코드 처리
  - 조회시 다건 데이터 처리
- gridView 상세설명 
  - 편집기능, 다건 데이터 연동
  - Property, Event, API
  - Master & Detail 처리
- Q&A 및 샘플설명, WebSquare5 관련 site 소개

# 교육환경구성
- WRM.zip 을 C:\에 WRM 폴더 만들어서 옮기고 7zip으로 여기에 풀기 함.
- C:\WRM\DOC\기본교육문서 교육 자료
- websquare.exe 실행
  - workspace 지정 : default 사용
  - ws5 만 교육에서 사용함.
  - 오른쪽 Servers - WSS 선택 마우스 오른쪽 서버 start : 혹시나 port 가 충돌이 되는 경우 port 를 변경하면됨.
  - Design View 화면 클릭 : 상단에 빨간 아이콘 클릭 - 브라우저의 화면이 조회됨

# 개요 (01_이론.pdf)
- WS5는 이전의 버젼과 다름.
- 화면 호출시 WebSquare5 Engine 실행 단계 (p12)
- HTLM 소스 구조 vs WebSquare5 소스 구조 (p16~17)
  - ws5는 Model 영역이 head에 더 구성되어짐. 
  - head.Model
    - dataColletction
    - workflowCollection : 주고받는 데이터 통신 정의
    - submission
  - body.UI
    - 컴포넌트 단위로 화면이 그려짐.
- **프로젝트 시작 전 최소 체크 사항** (p22)
  - IE9 이하 버젼은 멀티업로드 기능은 Flash 로 제공됨. (HTML5 공식적인것임)
  - 대용량/다국어/웹접근성 - 교육 안함. 자료에서 확인하거라~

# WebSquare5 Studio
- Eclipse Oxygen + plugin 형태로 제공된것임.
- Perspective View
  - WebSquare Designer
  - WebSquare Developer
    - Project View 
      - Java Resources : java program (spring 기반)
      - WebContent : webroot
    - Design View
      - 5개의 tab으로 구성됨.
      - Design : 그림을 그림. 왼쪽에 Palette. 80여개의 comp.있음. 검색 가능.
      - Script : 스크립트함수를 만드는 것임. 
        - 전역변수/지역변수 선언을 잘 해야 함. 메모리관리가 중요함.
        - onpageunload 시 사용했던 변수와 method 등... 메모리에 올라간 것을 삭제해야하는데. 번거롭지! 그래서, scwin. 이라는 object를 만들고 onpageunload 시 scwin 만 delete 하도록 함. 그런데, ws를 사용하면 engine에서 처리하게 됨.
        - scwin 은 메모리를 한곳에 관리하고자 하는 것임.
        - /ws5/WebContent/websquare/config.xml 파일에서 
```xml
    <spa>
        <onpageunload value=""/> 
        <variable value="scwin,swing" clone="com" />  
        <scriptCache value="true"/> 
    </spa>
```
    - DataCollection : dataMap, dataList 형태로 생성 가능.
      - 단건은 dataMap, 여러개인 경우는 dataList
      - linkeddatalist : 가져온 데이터 재활용위해. 분류만 사용하고자 할때. 요즘은 사용하지 않음. API 형태로 사용 가능하여 사용하지 않음.
      - aliasMap : 화면에 Frame 생성하여 가능. 부모창에 A map 생성하고, 자식은 alias.A 로 사용할 수 있음.
    - submission : 통신 정의. Mode/Method/Media Type ... 등등
      - submission View 
    - Source
      - 모든 정의를 하나의 xml로 만들어줌.
      - 여기서 코딩하면 안됨.
  - 기본브라우저 

# 컴포넌트
- 이벤트/API/속성으로 제어함.
- property
  - 정적 제어.
  - 컴포넌트 선택하고 property view에서 속성 정보를 볼 수 있음.
- 이벤트
  - 버튼과 같은... trigger
    1) property view 에서 빨간[E] 누르면 됨.
    2) Degisn에서 컴포넌트 선택하고 마우스 오른쪽 - 이벤트 선택하면 됨  
- API
  - 컴포넌트를 동적으로 제어하고자 할때 script에서 정의함.
        


질문.
부모에서 자식의 data를 사용할 수 있는지? (aliasmap)
      



