한국소프트웨어산업협회. 8/6 ~ 8/10 09~18시. 신용권 강사.

### 준비

#### 파일
- SpringProgramming.zip 파일을 c:\SpringProgramming 폴더를 만들어 압축을 풀어준다.
- apache,tomcat, eclipse, jdk1.8, sqldeveloper 프로그램이 존재함.
- 복사하여 소스를 작성하지 말고 직접 코딩하여 실습 참여 요청.

#### 이클립스 수행

- Window > Show View > Problems 선택하여 오류사항 확인
- Maven이 설정되어 있으면  PJT 선택 후, 마우스 오른쪽 > Maven > Update Project 선택하여 다시 update 하면 됨
- 그래도 안되면, C:\SpringProgramming\add_repo_lib\add.bat 파일을 수행함.
  <pre>
  # Maven 관련 jar 파일을 설치함
  ../apache-maven-3.5/bin/mvn install:install-file -Dfile=ojdbc6.jar -DgroupId=com.oracle -DartifactId=ojdbc6 -Dversion=11.2.0.1.0 -Dpackaging=jar
  </pre>   
- Oracle 관련 warning은 추후 해결 예정.
- 기본브라우저는 chrome 으로 함.
- Server가 있으면 삭제하고 다시 생성함. (Project Explorer과 Server View에서 확인)
- 이클립스 'SpringMVCProject' 선택하고 상단에 'Run'를 수행함. 그러면 서버가 수행되며서 크롬브라우져가 수행됨. 

  > http://loalhost:8080/myapp/
  > context는 myapp 이다.
  > E > Properties > WebServer Setting > context > Spring PJT명과 동일하게 변경 => 'SpringMVCProject'

- S > Tomcat 선택 > 마우스 오른쪽 > Add & Remove 선택하여 기존 것 remove 하고 새로 PJT 선택하여 추가하고 완료함
- 서버 run > 크롬이 수행되고 Context가 변경된것을 확인함.

### Ch01. 개발 환경 구축
- Properties Editor : *.properties 파일은 ascii 파일임. UTF-8로 해야 한글이 깨지지 않고 관리하게 됨.

#### PJT 생성
- File > New > Projects > Spring - Spring Legacy Project > SpringMVC Project (template 선택) > 'Next' > WebApplication Package 이름 : 사용할 도메인 이름 입력. com.mycompany.myapp 
- 결정된 JDK, WAS, Servlet Verion 설정해야 함.
- 
  <pre>
  SpringMVCProject01
    -- Deployment Descriptor  : /SpringMVCProject01/src/main/webapp/WEB-INF/web.xml 내용
    -- Spring Elements : /SpringMVCProject01/src/main/webapp/WEB-INF/spring/root-context.xml, /SpringMVCProject01/src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml 파일에 대한 내용
    -- Java Resources : /SpringMVCProject01/src 밑에 있는 java(*.java) 파일과 resource(*.properties, *.xml)파일 내용. 하나의 war로 생성시 WEB-INF/classes 폴더에 통합됨  > A
    -- JavaScript Resources
    -- Deployed Resources : /SpringMVCProject01/src/main/webapp 폴더 내용
  </pre>
  <pre>
  WebApplication (WAR~.war)
      - [common]                                      ┐  URL로 접근 가능
      - [resources]   : css, javascript, img 등 저장  ┘
      - [WEB-INF]                                    ─  URL로 접근 불가
            - [classes]   < A
            - [lib]   
            - web.xml   : DD
  </pre>
