# Day4

## Ch11. 데이터베이스 연동
- WAS에 위치
  + tomcat 설치폴더 /conf/server.xml의 
    <Resource name="jdbc/spring" auth="Container"  : 이름
		type="javax.sql.DataSource"   : 객체타입 (Inerface)
		driverClassName="oracle.jdbc.OracleDriver"  : 구현객체. 톰캣은 tomcat-dbcp lib를 통해서 connection을 관리함
		url="jdbc:oracle:thin:@localhost:1521:orcl" 
		username="spring"
		password="12345" 
		initialSize="1"
		maxTotal="10"
		maxIdle="1"/>
  + web appl에서 참고하기 위해서는 context.xml에서
	<ResourceLink 
		name="jdbc/spring"   : web appl에서 참고하는 이름
		global="jdbc/spring" 
		type="javax.sql.DataSource"/> 
  + tomcat/conf 폴더의 몇개의 파일을 이클립스 서버에서 수행시 복사해서 가져가게됨.  그래서, conf 변경시 이클립스의 서버를 지우고 다시 등록해야 함.
  + web application에서 설정. 
- Ch11BoardDao.java에 SQL, conn등 설정하는데 이러한 형태로 활용되지 않음.  그래서, Service에 정의해서 사용하고, jdbc template를 사용함. RuntimeException 발생(rollback처리함)
- Spring JDBC지원 API : JDBC Template 
  + JDBC Template의 특징
    * 중복되는 JDBC코드를 줄여준다.
    * try-catch-finally를 하지 않는다.   DataAccessException을 throws함.
    * **Spring의 트랜잭션 관리**를 사용할 수 있다.
    * 행검색 메소드
    * 삽입,수정,삭제 메소드 
    * 스칼라값 리턴 메소드
  + 그래서 mybatis, ibatis를 사용하지 않고 jdbc template를 많이 활용함
  + pom.xml에 spring-jdbc이 의존성 설정이 되어 있어야 함.
  + WEB-INF/spring/root-context.xml 파일에 아래와 같이 설정되어 있어야 함.
    	<!-- Jdbc Template -->
	<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
		<property name="dataSource" ref="dataSource"/>
	</bean>
  + RowMapper  : DB의 행을 객체로 매핑함
- DAO(Data Access Object) 작성
  + DAO 클래스의 작성요령 (p.44 중요)
    * CRDU의 메소드만 작성한다.
    * 테이블당 1개씩 작성하는 것을 원칙으로 함.  단 2테이블에 하나의 DAO를 만들 수 있음.
- Ch11BoardDao.java
  + jdbcTemplate.query
  + jdbcTemplate.queryForObject

## Ch12. ORM 연동
- 


- Service 클래스 작성


Q] Service 객체의 존재의이유?
