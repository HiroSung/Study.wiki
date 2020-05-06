# 1. 스프링과 스프링 부트 소개

## 1.1 Spring & Spring Boot

### 1.1.1 스프링 프레임워크
#### 정의 
- java 엔터프라이즈 개발을 편하게 해주는 오픈소스 경량급 애플리케이션 프레임워크.
#### 특징
1. 컨테이너 역할
    - Spring 컨테이너는 java lifecycle 관리.
2. DI 지원
    - 설정 파일이나 어노테이션을 통해서 객체 간의 의존관계를 설정할 수 있도록 하고 있음.
3. AOP 지원
4. POJO 지원
5. 트랜잭션 처리를 위한 일관된 방법을 지원
    - JDBC, JTA
6. 영속성과 관련된 다양한 API 지원

### 1.1.2 스프링과 메이븐
- 메이븐은 빌드 툴
- 개발 환경
> JDK 설치 : https://www.oracle.com/java/technologies/javase/jdk12-archive-downloads.html
> _Intelij 설치 : https://www.jetbrains.com/ko-kr_

## 1.2 Spring Boot
### 1.2.1 차세대 스프링 프레임워크
    - 스프링 기반 production-ready 어플리케이션 개발
    - Convention over Configuration : 내가 필요한 부분만 설정하여 사용하겠다. 설정을 미리 함.
    - 톰캣이 내장되어 단독으로 실행 가능
    - 설정을 최대한 줄이고 xml 설정 파일 필요 없음.
![Spring Boot](https://github.com/HiroSung/Study/blob/master/RestfulAPI/images.jpg)

### 1.2.2 시작하기
1. http://start.spring.io 에서 설정하여 초기 설정 파일 다운 받기
    - 다운받아 압축을 풀면 pom.xml 파일을 사용함.
    - 스케폴딩 기능을 이용하여 기본설정으로 프로젝트를 만들 수 있음.
    - InteliJ - Import > pom.xml 파일이 있는 폴더를 선택하고 시작.
2. Spring Boot CLI

## 1.3 실습 : 첫 번째 엔드 포인트
    - SOA : 서비스들을 조합하여 웹서비스형태로 사용함.
    - Web Service : 서비스 지향적 분산 컴퓨팅 기술의 일종으로 SOAP, WSDL, UDDI 등의 형태로 구성됨.
    - RESTful Web Service 
    - End Point : 서비스를 이용할 수 있는 주소.  http URI 로 되어 있음.

### 1.3.1 End Point 란?
- 서비스를 이용할 수 있는 주소
- 오픈 API 주소
- API는 머신이, 웹사이트는 사람이 사용하는 것임.

# 2. REST와 Resource 이해
## 2.1 툴
    - RestFul API 테스트 툴 : PostMan
## 2.2 웹 서비스
- 두 엔드포인트간 메시지 전달 방식
- IoT의 증가로 API 필요성 증가
- Use Cases : 과금 가능

## 2.3 REST 원리 및 원칙(제약조건)
- Client-Server 기반
- HTTP 전송규약 사용
    - https://developer.mozilla.org/ko/docs/Web/HTTP/Status
- **Stateless**
    - 그전에는 statefull (상태가 있도록) 하게 개발하였음. 그래서 Cache를 사용할 수 없음.
    - REST는 Cache를 사용할 수 있음.
- **Cacheable**
    - 그래서, 성능이 빨라질 수 있음.
    - 단점은 매번 세션을 체크 해야 하므로 서버 성능 요구됨.
- Layered System
    - proxy를 사용함.
    - 여러개의 모듈이 인점한 서비스 간에만 통신을 하도록 함.
- **Representation **of Resouces
    - URI 와 리소스가 매핑되됨
- 구현의 자유
    - 다양한 방식으로 구현될 수 있는 아키텍처 스타일

## 2.4 HTTP
### 2.4.1 컨텐트 타입
### 2.4.2 Http Methods
- GET / POST / HEAD / TRACE ...
### 2.4.3 Status Code
- 성공 : 2**
- 에러 : 4** (Client), 5**(Server)
- 리다이렉트 : 3**

### 2.4.4 URI
- 파라미터가지 포함된 정보
- EndPoint라고 하면 URI를 말함.

### 2.4.5 데이터는 왕
- 소프트웨어는 대체되어도 수년간 쌓인 데이터는 대체할 수 없음
    - SOAP : 동작과 프로세싱에 집중
    - REST : 데이터에 집중
- 서버가 보내준 데이터는 Resource가 아니라 Representation(표현) 이다.

## 2.5 REST API 사례

## 2.6 Uniform Interface
1. 
2. 
3. Self-Descriptive message & API
    - REST는 Stateless 하기 때문에 클라이언트-서버간 충분한 설명적인 메시지가 필요 : http method, http state code, http hedder
4. HATEOAS (헤이터스)
    - RESTful API 최고 레벨
    - 하나의 URL에 여러개의 수행이 가능하도록 사용하기 위한 서비스
    - 클라이언트가 서버에 요청시 서버는 요청에 의존되는 URI를 Response에 포함시켜 반환한다. 


# 3. RESTful API 디자인 가이드





KITRI / 2020.05.06~08
Spring RESTful API Service 개발
김순곤 / soongon@hucloud.co.kr

