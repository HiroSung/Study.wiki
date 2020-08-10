# Intro
- final Assessment : 9/7~
  - CQRS View를 만들어야 함.
  - 시나리오 > BackLog > 이벤트스토밍 하게 개발

- CNA  온라인  Lab  교재 : http://msaschool.io
  - 설계/구현/운영단계의 구현 부터 진행 예정

- 이벤트 스토밍 온라인 : http://msaez.io/
- 로컬 개발에 필요한 설치SW
  . windows : JDK, IntelliJ
  . CNA 클라우드 실행환경 : Local Ubuntu 18.04

# Day1
## EventStorming
- [MSA School - 일반적인 CNA 구현](http://msaschool.io/#/%EC%84%A4%EA%B3%84--%EA%B5%AC%ED%98%84--%EC%9A%B4%EC%98%81%EB%8B%A8%EA%B3%84/04_%EA%B5%AC%ED%98%84/03_%EC%9D%BC%EB%B0%98%EC%A0%81%EC%9D%B8%20CNA%20%EA%B5%AC%ED%98%84)
- bounded context  단위로 서비스의 단위를 구성함.
- **EventStorming의 마지막은 **
  - Policy는 누가 할 것인지 작업이 필요함. ==> **Context Mapping**
  - Event와  Policy간에 연결을 하면 Pub/Sub 이 생성됨. ==> 비동기. Wating 없음. 호출하고 끝남. Queue모듈이 필요함.
  - Event와 Command간에 연결하면 Req/Res  ==> 동기. Wating.
- 
  
