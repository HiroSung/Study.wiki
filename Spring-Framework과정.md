한국소프트웨어산업협회. 8/6 ~ 8/10 09~18시. 신용권 강사.

# Day1 

## 준비

### 파일

- SpringProgramming.zip 파일을 c:\SpringProgramming 폴더를 만들어 압축을 풀어준다.
- apache,tomcat, eclipse, jdk1.8, sqldeveloper 프로그램이 존재함.
- 복사하여 소스를 작성하지 말고 직접 코딩하여 실습 참여 요청.

### 이클립스 수행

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
- Eclipse Marketplace에서 STS, Properties Editor 설치
- Properties Editor : *.properties 파일은 ascii 파일임. UTF-8로 해야 한글이 깨지지 않고 관리하게 됨.


***

## Ch01. 개발 환경 구축

### PJT 생성
- File > New > Projects > Spring - Spring Legacy Project > SpringMVC Project (template 선택) > 'Next' > WebApplication Package 이름 : 사용할 도메인 이름 입력. com.mycompany.myapp 
- 결정된 JDK, WAS, Servlet Verion 설정해야 함.
- 프로젝트 설명
  <pre>
  SpringMVCProject01
    -- Deployment Descriptor  : /SpringMVCProject01/src/main/webapp/WEB-INF/web.xml 내용. Servlet 2.5 버젼을 사용함.
    -- Spring Elements : /SpringMVCProject01/src/main/webapp/WEB-INF/spring/root-context.xml, /SpringMVCProject01/src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml 파일에 대한 내용
    -- Java Resources : /SpringMVCProject01/src 밑에 있는 java(*.java) 파일과 resource(*.properties, *.xml)파일 내용. 하나의 war로 생성시 WEB-INF/classes 폴더에 통합됨  > A
    -- JavaScript Resources
    -- Deployed Resources : /SpringMVCProject01/src/main/webapp 폴더 내용
  </pre>

- PJT선택 후 > 마우스 오른쪽 Export - WAR File 선택하여 파일을 생성하면 아래와 같은 구조로 되어 있음.
  <pre>
  WebApplication (WAR~.war)
      - [common]                                      ┐  URL로 접근 가능
      - [resources]   : css, javascript, img 등 저장  ┘
      - [WEB-INF]                                    ─  URL로 접근 불가
            - [classes]   < A
            - [lib]   
            - web.xml   : DD
  </pre>
- **Servlet 버젼 설정**
  * 어떤 버젼의 Servlet를 사용할지는 [Tomcat](http://tomcat.apache.org/whichversion.html)에서 확인
  * web.xml 페이지의 상단에서 확인함.
  * 최신 것으로 변경하고자 하면 설치한 Tomcat 폴더에서 C:\SpringProgramming\apache-tomcat-9.0\webapps\ROOT\WEB-INF\web.xml 파일의 상단정보를 복사하여 변경하면 됨.
  * PJT선택 > properties > Java compler - 1.8로 변경, PJT선택 > properties > Project Facets : servlet v4.0, JDK 1.8로 변경

### Maven
- 빌드 툴 + 의존적인 LIB 관리
- C:\Users\Administrator\.m2 폴더에 maven job 파일이 저장됨. C:\Users\Administrator\.m2\repository MAVEN 중앙저장소에 다운로드 받은 파일들이 저장됨.
- **http://search.maven.org/  에서 설치된 Lib 파일을 검색할 수 있음**.
  * spring-core 로 검색해 보면 Latest 버젼확인할 수 있음.
- MAVEN 설정파일 pom.xml
  * 프로젝트 기본설정, 빌드설정, PJT관계설정, 빌드환경
  * Effective POM의 내용은 수정이 불가하나, 프로젝트별 파일에 복사하여 설정하면 가능함. (재정의)

  ` pom.xml 내용` <br>
  `    <groupId>com.mycompany</groupId>   `<br>
  `    <artifactId>myapp</artifactId>     : context`<br>

  <pre>
        pom.xml 내용
        <groupId>com.mycompany</groupId>   
	<artifactId>myapp</artifactId>     : context
	<name>SpringMVCProject01</name>
	<packaging>war</packaging>         : 최종적인 산출물 파일
	<version>1.0.0-BUILD-SNAPSHOT</version> : lib로 만들기 전 다른 PJT에 참조하고자 할때, Version 별로 참조한 PJT에서 다운받을 수 있음.
        <properties>   : 변수 태그 정의  <변수명>변수값</변수명>
		<java-version>1.6</java-version>
		<org.springframework-version>3.1.1.RELEASE</org.springframework-version> : spring f/w 버젼 확인
		<org.aspectj-version>1.6.10</org.aspectj-version> : 
		<org.slf4j-version>1.6.6</org.slf4j-version>  : log4j 
                ==> 버전의 내용을 확인해서 아래와 같이 변경함
		<java-version>1.8</java-version>
		<org.springframework-version>5.0.8.RELEASE</org.springframework-version>
		<org.aspectj-version>1.9.1</org.aspectj-version>
		<org.slf4j-version>1.7.25</org.slf4j-version>

        </properties>
        <dependencies>  : 의존성 lib 정의. [Dependencies], [Dependency Hierarchy] 에서 확인 가능함.
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>${org.springframework-version}</version>
			<exclusions>   : 제외해라.  commons-logging 을 사용하지 않고 log4j를 사용하겠다는 것임.
				<!-- Exclude Commons Logging in favor of SLF4j -->
				<exclusion>
					<groupId>commons-logging</groupId>
					<artifactId>commons-logging</artifactId>
				 </exclusion>
			</exclusions>
			<scope>runtime</scope>  : 해당 파일을 언제까지 사용할것인가 정의. runtime이면 최종 산출물까지 적용함.
		</dependency>

		<!-- Servlet -->
		<dependency>     : Servlet 버젼. artifactId가 변경됨.
			<groupId>javax.servlet</groupId>
			<artifactId>javax.servlet-api</artifactId>   : http://search.maven.org에서  'javax.servlet-api'로 검색 (이름이 변경됨)
			<version>4.0.1</version>
			<scope>provided</scope>  : 개발하는 동안만 추가
		</dependency>
		<dependency>          : JSP 버젼. artifactId가 변경됨.
			<groupId>javax.servlet.jsp</groupId>
			<artifactId>javax.servlet.jsp-api</artifactId>
			<version>2.1</version>
			<scope>provided</scope>
		</dependency>
		<dependency>   : JSTL 버젼
			<groupId>javax.servlet</groupId>
			<artifactId>jstl</artifactId>
			<version>1.2</version>
		</dependency>

		<!-- Test -->  : 단위테스트
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.7</version>
			<scope>test</scope>  : 테스트 까지는 추가.사용되고, 최종산출물에서는 제외됨.
		</dependency>        

        </dependencies>
    <build>
        <plugins>
            <plugin>
                <artifactId>maven-eclipse-plugin</artifactId>
                <version>2.9</version>
                <configuration>
                    <additionalProjectnatures>
                        <projectnature>org.springframework.ide.eclipse.core.springnature</projectnature>
                    </additionalProjectnatures>
                    <additionalBuildcommands>
                        <buildcommand>org.springframework.ide.eclipse.core.springbuilder</buildcommand>
                    </additionalBuildcommands>
                    <downloadSources>true</downloadSources>
                    <downloadJavadocs>true</downloadJavadocs>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>2.5.1</version>
                <configuration>
                    <source>1.6</source>
                    <target>1.6</target>
                    <compilerArgument>-Xlint:all</compilerArgument>
                    <showWarnings>true</showWarnings>
                    <showDeprecation>true</showDeprecation>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>1.2.1</version>
                <configuration>
                    <mainClass>org.test.int1.Main</mainClass>
                </configuration>
            </plugin>
        </plugins>
    </build>
  </pre>

- Spring F/W : https://spring.io/projects/spring-framework#learn
  * 최근 버젼 및 doc 확인
- JUnit 테스트는 위해서 Spring 5.0은 JUnit  4.1 이상 사용해야 함.   
- javax.servlet, javax.servlet.jsp 버전 및 scope 값 확인
- build > plugin > maven-compiler-plugin  version의 java 버젼 확인

## 