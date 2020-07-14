Day2

# Azure 실습 
- Azure는 구독 기반에 과금 차징을 함.
- AZure 포탈에서 리소스 그룹 > 쿠버네티스 서비스 생성 > 컨테이너 레지스트리 생성
- Azure (http://portal.azure.com) : admin5@gkn2019hotmail.onmicrosoft.com / skcc*
- 리소스 그룹명 : admin5-Resource_Group
- Kubernetes 서비스 : admin5-k8s
- Azure 컨테이너 레지스트리 : admin5acr, admin5acr.azurecr.io

# 복습
```console
# az account set --subscription "종량제1"
# az aks get-credentials --resource-group admin5-Resource_Group --name admin5-k8s
# az acr login --name admin5acr
# az aks update -n admin5-k8s -g admin5-Resource_Group --attach-acr admin5acr

# nano Dockerfile - Dockerfile 생성
# docker build -t admin5acr.azurecr.io/my-nginx:v2   - docker build
# docker images    : docker images 확인
# docker push admin5acr.azurecr.io/my-nginx:v2   : docker를 리파지토리에 push
# kubectl create deploy my-nginx --image=admin5acr.azurecr.io/my-nginx:v2 -  AZure portal 에서 확인
# kubectl create -f nginx.yaml
# kubectl apply -f nginx.yaml
# kubectl 동사 목적어
# kubectl get nodes   - 클러스터에 만들어 진 노드의 수 (worker nodes. VM. 서버)
# kubectl get pod
# kubectl get pod -o wide  - Output을 좀더 많이 출력. node 정보도 같이 보여짐.
```

#1. Kubernetes Basic Objects
##1.1 Master가 하는일
- 컨테이너의 자동 배포
- Self Healing - Nonn Terminating
##1.2 이미지를 통한 어플리케이션 배포
```console
# kubectl create deploy my-nginx --image=admin5acr.azurecr.io/my-nginx:v2
# kubectl expose deploy my-nginx --type=LoadBalancer --port=80  : 외부에 오픈. type 을 LoadBalancer로 주어야 External IP로 되어야 함.
skccadmin@SKCC18D00132:~/container-orchestration/yaml$ kubectl get all
NAME                                    READY   STATUS    RESTARTS   AGE
pod/my-nginx-74dcffd6ff-xcp4h           1/1     Running   0          3m5s
pod/nginx-deployment-54f57cf6bf-78pp9   1/1     Running   0          27m
pod/nginx-deployment-54f57cf6bf-svn8x   1/1     Running   0          18m

NAME                 TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)        AGE
service/kubernetes   ClusterIP      10.0.0.1      <none>         443/TCP        38m
service/my-nginx     LoadBalancer   10.0.159.90   40.82.129.79   80:30236/TCP   13s

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-nginx           1/1     1            1           3m5s
deployment.apps/nginx-deployment   2/2     2            2           27m

NAME                                          DESIRED   CURRENT   READY   AGE
replicaset.apps/my-nginx-74dcffd6ff           1         1         1       3m5s
replicaset.apps/nginx-deployment-54f57cf6bf   2         2         2       27m
```
- External IP 로 브라우저에서 조회하면 index.html 내용이 조회됨. http://40.82.129.79
## 1.3 Cloud Trouble Shooting
1. kubectl describe pod pod명 : 어떻게 생성되었는지 이력
2. kubectl logs pod명 -f : kube로그로 확인
3. kubectl exec -it pod명 -- /bin/bash : POD로그 확인

## 1.4 클라우드 서비스 성능 확인
- Azure Portal 에서 >  쿠버네티스 서비스 > 나의 클러스터서비스 선택 > 노드풀 > 내가 선택한 "admin5-k8s | 노드 풀" 선택하면 상세 내용 조회 가능.
- RAM(GiB) : 1초/1byte가 돈이기 때문에 정확한 사이즈를 표현하기 위해서 사용하는 단위임. Gibibyte.


#2.