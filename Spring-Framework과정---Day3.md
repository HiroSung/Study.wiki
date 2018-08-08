# Day3

## Ch09. 파일 업로드/다운로드
- multipart/form-data 구조
  + 요청 header 에 content-type : [구분자의 정보]
  + 구분자가 본문에 들어가서 구분자가 하나의 파트가 됨.
  + 문자파트, 바이너리파트, 문자파트 .. 그래서, multi-part임.
  + <form **enctype="multipart/form-data"**> ... <input type="text" 문자> <input type="file"  바이너리>
- 예제는 ajax로 문자파트와 바이너리파트를 보내는 것임.
- file upload 사용 하려면 
  + pom.xml 에 commons-fileupload 설정이 필요함.
  + servlet-context.xml 파일에 bean 추가



