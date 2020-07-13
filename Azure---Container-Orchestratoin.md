# Introduct
- 교육 : Container Orchestration : CI/CD Pipeline
- 일시/장소 : 2020 7/13~15. 805호
- Chrome 브라우저 사용
- https://github.com/event-storming/container-orchestration
- 공지 및 익명 게시판 :  https://slido.com/
- 교재 : https://github.com/event-storming/container-orchestration/blob/master/Container_Orchestration(Azure)_v2.5.pdf
  - 실습 스크립트 룩업 (MSA 교육 : https://workflowy.com/s/msa/27a0ioMCzlpV04Ib )



## 실습환경
- 시작 > Docker Desktop
- 시작 > Ubuntu 18.04 LTS > 설치 : MS 로그인 하지 않아도 됨.
## Docker
- Icon Tray > Settings > Expose daemon on tcp://localhost:2375 without TLS 선택



# 1. Linux 명령어
- watch 명령어 : 입력한 명령어의 결과를 일정한 주기 초 단위 모니터링 하기 위한 명령  
 > watch ls
- cat deployment.yaml  | grep "hello"   # 명령어 2 개 이상을 엮어서 앞 명령의 결과를 뒷 명령의 입력으로
- echo "hello, korea" >> deployment2.yaml   # 첫번째 명령의 결과를 두번째 파일의 끝 부분에 추가


# 2. Docker
## 2.1 Docker Image & Container
### Docker & Container 의 차이점 (예상)
- Image 여러 개의 읽기 전용 (Read Only) 레이어로 구성
- Container : Image 위에 R/W 레이어를 두고 , 실행 중 생성 또는 변경 내용 저장
### Docker Image
- 가상머신 생성시 사용하는 ISO 와 유사한 개념의 이미지
- 여러 개의 층으로 된 바이너리 파일로 존재
- 컨테이너 생성시 읽기 전용으로 사용
- 도커 명령어로 레지스트리로부터 다운로드 가능
- 저장소 이름 : 이미지가 저장된 장소 , 이름이 없으면 도커 허브 (Docker 로 인식)
- 이미지 이름 : 이미지 이름 , 생략 불가
- 이미지 버전 : 이미지 버전정보 , 생략 시 latest 로 인식
- 이미지 Path 는 <URL>/<namespace>/<Image_name>:<tag> 형식
- library 는 도커허브 공식 이미지 Namespace 로 , 여기에 사용자 이름이 위치
### Docker Container
- 도커 이미지로 부터 생성
- 격리된 파일시스템 , 시스템 자원 , 네트워크를 사용할 수 있는 독립공간 생성
- 이미지를 읽기 전용으로 사용 , 이미지 변경 데이터는 컨테이너 계층에 저장


# Q&A
## docker가 수행이 안된다면
1. Windows 기능 켜기/끄기 -> Hyper - V 체크 해제 -> 재부팅
2. 1번과 동일하게 Windows 기능 켜기/끄기 -> Hyper - V 체크 후 -> 재부팅
3. gpedit.msc -> 로컬 그룹 정책 편집기에서 "컴퓨터 구성 -> 관리 템플릿 -> 시스템 - Device Guard -> 가상화 기반 보안 켜기 편집(더블클릭) -> 사용안함

