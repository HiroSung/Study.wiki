# Day5

## Ch13. AOP/트랜잭션/예외처리
- Pointcut
  + Annotation으로 생성자,클래스,메소드 위에 항상 정의되어야 함.
  + @Pointcut("execution(public * controller.Ch13Controller.*(..))")
    public 메소드가 Ch13Controller에 정의된 모든 메소드와 변수가 수행될때 정의
    메소드 이름은 중요하지 않고 리턴타입이 Pointcut을 사용할 메소드가 리턴하는 타입이 중요하다.
- 설정
  + servlet-context.xml 에 namespace 선언 하고 아래항목 추가
	<!-- AOP -->
	<aop:aspectj-autoproxy/>
  + pom.xml에 의존성 선언. AOP는 spring f/w이 아니기 때문에 의존성 설정을 해야 함.
		<!-- Spring AOP -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-aop</artifactId>
			<version>${org.springframework-version}</version>
		</dependency>
		<dependency>
		    <groupId>org.aspectj</groupId>
		    <artifactId>aspectjweaver</artifactId>
		    <version>1.9.1</version>
		</dependency>



## TO-DO

* Trans관련 AOP 모듈은 10일 진행