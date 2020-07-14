Day2

# Azure 실습 
- Azure는 구독 기반에 과금 차징을 함.
- AZure 포탈에서 리소스 그룹 > 쿠버네티스 서비스 생성 > 컨테이너 레지스트리 생성
- Azure (http://portal.azure.com) : admin5@gkn2019hotmail.onmicrosoft.com / skcc*
- 리소스 그룹명 : admin5-Resource_Group
- Kubernetes 서비스 : admin5-k8s
- Azure 컨테이너 레지스트리 : admin5acr, admin5acr.azurecr.io

# 복습
1. Dockerfile 생성
2. docker build
  > docker build -t admin5acr.azurecr.io/my-nginx:v2
3. docker images 확인
  > docker images
4. docker를 리파지토리에 push
  > docker push admin5acr.azurecr.io/my-nginx:v2

