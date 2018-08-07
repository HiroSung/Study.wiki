# Day2

## Ch02. 컨트롤러와 요청매핑

### 컨트롤러와 요청 매핑
- @Controller과 @RequestMapping을 Annotation 적용
- <annotation-driven/>에 의해 자동으로 컨트롤 빈으로 관리됨 (/WEB-INF/spring/appServlet/servlet-context.xml 정의)

### HTTP 전송 방식별 요청 매핑
- @RequestMapping의 method속성으로 GET 또는 POST지정
  + @RequestMapping(value="/getMethod", method=RequestMethod.**GET**)
  + @RequestMapping(value="/postMethod", method=RequestMethod.**POST**)

## Ch03. 요청 파라미터
- 요청 파라미터값 얻기
  + **@RequestParam("파라미터명")** String 변수명 { ... }
 
- 필수 요청 파라미터
  + public String method3(@RequestParam(required=true) String 변수명) { ... }

- 디폴트 값
  + null인 경우는 변환시 오류가 발생하므로 초기값 설정을 두어서 처리 하도록 함

- 객체(Command Object)로 받기
  + 데이터를 하나의 객체로 정의하여 받음

