
# [0. HOME](#0-home)
  * [개요](#--)
  * [기능](#--)
    + [활용 기술](#-----)
    + [실현영상](#----)
# [1.1 CI](#11-ci)
- [Jenkins 작업](#jenkins---)
  * [0. 사전작업](#0-------)
    + [Jenkins 설정](#jenkins---)
    + [Environment](#environment)
  * [1. Git clone](#1-git-clone)
  * [2. Build JAR by Gradle](#2-build-jar-by-gradle)
  * [3. Build Image](#3-build-image)
  * [4. Push Image to ECR](#4-push-image-to-ecr)
  * [5. build manifest](#5-build-manifest)
    + [5.1 deployment.yaml](#51-deploymentyaml)
    + [5.2 service.yaml](#52-serviceyaml)
    + [5.3 ingress.yaml](#53-ingressyaml)
- [종합코드](#----)

# [1.2 CD](#12-cd)
  * [1. 설정](#1---)
  * [2. 결과](#2---)
# [1.3 AutoScaling](#13-autoscaling)
  * [1. Initial state](#1-initial-state)
  * [2. CLI를 통하여 autoscale](#2-cli------autoscale)
  * [3. 과부하 작업](#3-------)
  * [4. autoscale 확인](#4-autoscale---)
- [Reference](#reference)
# [2. 백엔드](#2----)
- [I. 아키텍쳐 설계](#i--------)
  * [전체 아키텍쳐](#-------)
- [II. 기능](#ii---)
  * [리뷰 기능](#-----)
# [2.1 API](#21-api)
- [1. 회원인증 API](#1------api)
- [2. 회원인증 API 활용 - NavigationBar](#2------api------navigationbar)
  * [2.1 비회원도 사용 가능한 서비스인 경우 - 영화 리뷰 리스트](#21--------------------------------)
  * [2.2 비회원이 사용 불가능한 서비스인 경우 - 리뷰 등록](#22-----------------------------)
- [3. API 활용 종합 예 - 리뷰 리스트](#3-api-----------------)
# [3. Issue](#3-issue)
  * [3.1 영화의 리뷰 평균 점수 조회](#31----------------)
    + [기존](#--)
    + [개선안](#---)
  * [3.2 1 + N 문제](#32-1---n---)
    + [기존](#---1)
    + [개선안](#----1)
  * [3.3 Stream 리팩토링 적용](#33-stream--------)
    + [기존 코드](#-----)
    + [적용 후](#----)
    + [Test](#test)
# [4. 패치내역](#4-----)
- [1.2](#12)
  * [1. 외부 서버 API 통신 -> Local 서버 API 통신](#1-------api-------local----api---)
  * [2. **Exception Control** 방식 개선](#2---exception-control--------)
  * [3. 코드 리팩토링](#3--------)
    + [2.1. **stream, lambda** 적용](#21---stream--lambda-----)
    + [2.2 기타 수정 내역](#22---------)


# 0. HOME
## 개요
<img width="895" alt="image" src="https://user-images.githubusercontent.com/46098949/168469922-b1528ae7-249a-4bdd-8bde-369f9222a3eb.png">

- 이 프로젝트는 [MSA, CI/CD를 접목시킨 영화리뷰 사이트](https://github.com/K5S-TEAM)에서 **리뷰 기능**을 담당하는 리뷰 서버입니다

## 기능
- 리뷰조회:
  - 마이페이지 내 리뷰 조회(`/reviews/short-my`)
  - 회원의 리뷰 조회(`/reviews/my`)
  - 영화의 리뷰 조회(`/movies/{movieId}/reviews`)
- 리뷰 등록(`/reviews/new`)
- 리뷰 수정(`/reviews/{reviewId}/edit`)
  - 마이페이지 내 리뷰 수정
  - 회원의 리뷰 수정
  - 영화의 리뷰 수정
- 리뷰 삭제(`/reviews/{reviewId}/cancel`)
  - 마이페이지 내 리뷰 조회
  - 회원의 리뷰 조회
  - 영화의 리뷰 조회
- API
  - 인증서버: 회원 인증
  - Member서버: 회원 닉네임 조회
  - 영화서버: 영화 이름 조회
  - 영화서버: 영화 리뷰 평균점수 전송
  - ...


---
### 활용 기술
`#Spring` `#Java` `#JPA` `#Mysql` `#Thymeleaf` `#Git` `#AWS` `#Jenkins` `#Docker` `#Kubernetes`

### 실현영상
  [![youtube](http://img.youtube.com/vi/Xyd8f97MVls/0.jpg)](https://youtu.be/Xyd8f97MVls?t=0s) 






# 1.1 CI
Jenkins의 Pipeline을 활용하여 CI 작업진행

# Jenkins 작업
## 0. 사전작업
### Jenkins 설정
**Github Repository 연결**
<img width="1097" alt="image" src="https://user-images.githubusercontent.com/46098949/166137370-8ee4a4f3-1191-4790-9f52-e4b16bd4edce.png">

**GIT_TOCKEN**
- 값은 Git의 `Personal Access Token`이다
<img width="554" alt="image" src="https://user-images.githubusercontent.com/46098949/166137267-df8b4631-1780-42e3-96a3-68cdc8f5c89e.png">

**Hook:프로젝트 작업내역을 Push할때마다 CI실행**  
<img width="339" alt="image" src="https://user-images.githubusercontent.com/46098949/166137410-345f8e1f-46e5-4959-953f-ab7bcfc0bd0c.png">


### Environment
```shell
environment {
        GIT_ID = "chanyoung-dev"
        GIT_URL_JENKINS = "github.com/K5S-TEAM/HotMovie.git"
        GIT_URL_ARGO = "github.com/K5S-TEAM/argo-cd.git"
        GIT_CREDENTIALS_ID = "[Personal access tokens]"
        AWS_REGION = "ap-northeast-2"
        AWS_CREDENTIALS_ID = "AWS-Credentials"
        ECR_BASE_URL = "262213740647.dkr.ecr.ap-northeast-2.amazonaws.com"
        ECR_IMAGE_URL = "262213740647.dkr.ecr.ap-northeast-2.amazonaws.com/k5s_review"
        IMAGE_TAG = "latest"
    }
```

## 1. Git clone
프로젝트 코드 Clone
```shell
git url: "https://$GIT_URL_JENKINS",
                            branch: "master"
                            credentialsId: "$GIT_CREDENTIALS_ID"
                        env.cloneResult=true
```

## 2. Build JAR by Gradle
프로젝트 코드를 실행할수 있도록 Java 실행파일인 `JAR`로 Build한다

> 선행작업
Jar 빌드할때는 Spring 설정파일인 `application.yml`를 참고하여 빌드한다  
`application.yml`안에는 DB 비밀번호나 여러가지 보안데이터가 적혀있기때문에  Github에서 관리하지않고 따로 관리해야한다  
관리 위치는 jenkins서버내에서 특정루트(`/home/ec2-user/k5s/review/application.yml`)로 정한다


```shell
sh "sudo cp /home/ec2-user/k5s/review/application.yml /var/lib/jenkins/workspace/k5s-review/src/main/resources/"
                        sh "chmod +x gradlew"
                        sh "./gradlew clean build -x test"
                        sh "ls -al ./build"
                        env.gradleBuildResult=true
```






## 3. Build Image
도커를 이용하여 JAR파일을 이미지화한다
```shell
sh """
                        #!/bin/bash
                        cat>Dockerfile<<-EOF
FROM openjdk:11-jre-slim
COPY ./build/libs/k5smovie-review.jar app.jar
EXPOSE 8080
EXPOSE 8081
EXPOSE 3306
ENTRYPOINT ["java", "-jar", "app.jar"]
EOF
                        """
                        k5s_image = docker.build("$ECR_IMAGE_URL")
                        env.imageBuildResult=true
```

## 4. Push Image to ECR
생성한 이미지를 AWS ECR에 Push
```bash
docker.withRegistry("https://$ECR_BASE_URL", "ecr:$AWS_REGION:$AWS_CREDENTIALS_ID") {
                            k5s_image.push("v${currentBuild.number}")
                            k5s_image.push("latest")
                    }
```
<p align="center">
<img width="1025" alt="image" src="https://user-images.githubusercontent.com/46098949/166135409-de51d709-acfb-4c29-8577-6cd87fa336d0.png">
</p>

## 5. build manifest
Kubernetes manifest파일을 [github 저장소](https://github.com/K5S-TEAM/argo-cd/tree/review)에 추가

```bash
git url: "https://$GIT_URL_ARGO",
                            branch: "review"
                            credentialsId: "$GIT_CREDENTIALS_ID"
                        sh "rm -rf /var/lib/jenkins/workspace/${currentBuild.projectName}/*"
                        sh """
                        #!/bin/bash
                        cat>deployment.yaml<<-EOF
...
EOF
                        cat>service.yaml<<-EOF
...
EOF
                        cat>ingress.yaml<<-EOF
...
EOF"""
                        sh """
                        git add deployment.yaml
                        git add service.yaml
                        git add ingress.yaml
                        git commit -m "update deployment image_version ${currentBuild.number}"
                        git push https://$GIT_ID:$GIT_TOCKEN@$GIT_URL_ARGO
                        """
                        sh "rm -rf /var/lib/jenkins/workspace/${currentBuild.projectName}/*"
                        env.buildManifestResult=true
                    }
```
<p align="center">
<img align="center" width="536" alt="image" src="https://user-images.githubusercontent.com/46098949/166135520-446e1994-efbd-4091-9704-bdbba6e29a1d.png">
</p>

### 5.1 deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: k5smovie-review-deploy
  labels:
    app: k5smovie-review-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: k5smovie-review
  template:
    metadata:
      labels:
        app: k5smovie-review
    spec:
      containers:
      - name: review-spring-boot
        image: $ECR_IMAGE_URL:v${currentBuild.number}
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8080
        - containerPort: 8081
        - containerPort: 3306
        resources:
          requests:
            cpu: "150m"
          limits:
            cpu: "300m"
```

### 5.2 service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: k5smovie-review-svc
  labels:
    app: k5smovie-review-svc
spec:
  type: NodePort
  selector:
    app: k5smovie-review
  ports:
    - name: http
      protocol : TCP
      port : 80
      targetPort : 8080
    - name: https
      protocol : TCP
      port : 443
      targetPort : 8443
```

### 5.3 ingress.yaml
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: k5smovie-review-ingress # 인그레스 이름 정하기
  namespace: default    # 설치할 네임스페이스
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/group.name: k5s-ingress
    alb.ingress.kubernetes.io/group.order: '1'
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-northeast-2:262213740647:certificate/2641b952-9b2c-445b-aa14-06392dba0155
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}, {"HTTP":80}]'
    alb.ingress.kubernetes.io/ssl-redirect: '443'
spec:
  rules:
  - http:
      paths:
        - path: /movies/*/reviews/*
          pathType: ImplementationSpecific
          backend:
            service:
              name: k5smovie-review-svc
              port:
                number: 80
        - path: /movies/*/reviews
          pathType: ImplementationSpecific
          backend:
            service:
              name: k5smovie-review-svc
              port:
                number: 80
        - path: /reviews/*
          pathType: ImplementationSpecific
          backend:
            service:
              name: k5smovie-review-svc
              port:
                number: 80
```


# 종합코드
```shell
pipeline {
    agent any

    environment {
        GIT_ID = "chanyoung-dev"
        GIT_URL_JENKINS = "github.com/K5S-TEAM/HotMovie.git"
        GIT_URL_ARGO = "github.com/K5S-TEAM/argo-cd.git"
        GIT_CREDENTIALS_ID = "[Personal access tokens]"
        AWS_REGION = "ap-northeast-2"
        AWS_CREDENTIALS_ID = "AWS-Credentials"
        ECR_BASE_URL = "262213740647.dkr.ecr.ap-northeast-2.amazonaws.com"
        ECR_IMAGE_URL = "262213740647.dkr.ecr.ap-northeast-2.amazonaws.com/k5s_review"
        IMAGE_TAG = "latest"
    }

    stages {
        stage('Git Clone') {
            steps {
                script {
                    try {
                        git url: "https://$GIT_URL_JENKINS",
                            branch: "master"
                            credentialsId: "$GIT_CREDENTIALS_ID"
                        env.cloneResult=true
                    } catch (error) {
                        print(error)
                        env.cloneResult=false
                        currentBuild.result = 'FAILURE' 
                    }
                }
            }
            post {
                success {
                    echo "Repository clone success !"
                }
                failure{
                    echo "Repository clone failure !"
                }
            }
        }
        stage('Build JAR by Gradle'){
            when {
                expression {
                    return env.cloneResult ==~ /(?i)(Y|YES|T|TRUE|ON|RUN)/
                }                
            }
            steps {
                script {
                    try {
                        sh "sudo cp /home/ec2-user/k5s/review/application.yml /var/lib/jenkins/workspace/k5s-review/src/main/resources/"
                        sh "chmod +x gradlew"
                        sh "./gradlew clean build -x test"
                        sh "ls -al ./build"
                        env.gradleBuildResult=true
                    } catch (error) {
                        print(error)
                        echo "Remove Deploy Files"
                        sh './gradlew clean'
                        env.gradleBuildResult=false
                        currentBuild.result = 'FAILURE'
                    }
                }
            }
            post {
                success {
                    echo "Gradle jar build success !"
                }
                failure{
                    echo "Gradle jar build failure !"
                }
            }
        }
        stage('Build Image'){
            when {
                expression {
                    return env.gradleBuildResult ==~ /(?i)(Y|YES|T|TRUE|ON|RUN)/
                }                
            }
            steps {
                script {
                    try {
                        sh """
                        #!/bin/bash
                        cat>Dockerfile<<-EOF
FROM openjdk:11-jre-slim
COPY ./build/libs/k5smovie-review.jar app.jar
EXPOSE 8080
EXPOSE 8081
EXPOSE 3306
ENTRYPOINT ["java", "-jar", "app.jar"]
EOF
                        """
                        k5s_image = docker.build("$ECR_IMAGE_URL")
                        env.imageBuildResult=true
                    } catch (error) {
                        print(error)
                        echo "Remove Deploy Files"
                        sh './gradlew clean'
                        env.imageBuildResult=false
                        currentBuild.result = 'FAILURE'
                    }
                }
            }
            post {
                success {
                    echo "image success !"
                }
                failure{
                    echo "image failure !"
                }
            }
        }
        stage('Push Image to ECR'){
            when {
                expression {
                    return env.imageBuildResult ==~ /(?i)(Y|YES|T|TRUE|ON|RUN)/
                }                
            }
            steps {
                script {
                    try {
                       docker.withRegistry("https://$ECR_BASE_URL", "ecr:$AWS_REGION:$AWS_CREDENTIALS_ID") {
                            k5s_image.push("v${currentBuild.number}")
                            k5s_image.push("latest")
                        }
                        env.ecrPushResult=true
                    } catch (error) {
                        print(error)
                        echo "Remove Deploy Files"
                        sh './gradlew clean'
                        env.ecrPushResult=false
                        currentBuild.result = 'FAILURE'
                    }
                }
            }
            post {
                success {
                    echo "ECR Push success !"
                }
                failure{
                    echo "ECR Push failure !"
                }
            }
        }
        stage('build manifest'){
            when {
                expression {
                    return env.ecrPushResult ==~ /(?i)(Y|YES|T|TRUE|ON|RUN)/
                }                
            }
            steps {
                script {
                    try {
                        git url: "https://$GIT_URL_ARGO",
                            branch: "review"
                            credentialsId: "$GIT_CREDENTIALS_ID"
                        sh "rm -rf /var/lib/jenkins/workspace/${currentBuild.projectName}/*"
                        sh """
                        #!/bin/bash
                        cat>deployment.yaml<<-EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: k5smovie-review-deploy
  labels:
    app: k5smovie-review-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: k5smovie-review
  template:
    metadata:
      labels:
        app: k5smovie-review
    spec:
      containers:
      - name: review-spring-boot
        image: $ECR_IMAGE_URL:v${currentBuild.number}
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8080
        - containerPort: 8081
        - containerPort: 3306
        resources:
          requests:
            cpu: "150m"
          limits:
            cpu: "300m"
EOF
                        cat>service.yaml<<-EOF
apiVersion: v1
kind: Service
metadata:
  name: k5smovie-review-svc
  labels:
    app: k5smovie-review-svc
spec:
  type: NodePort
  selector:
    app: k5smovie-review
  ports:
    - name: http
      protocol : TCP
      port : 80
      targetPort : 8080
    - name: https
      protocol : TCP
      port : 443
      targetPort : 8443
    
EOF
                        cat>ingress.yaml<<-EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: k5smovie-review-ingress # 인그레스 이름 정하기
  namespace: default    # 설치할 네임스페이스
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/group.name: k5s-ingress
    alb.ingress.kubernetes.io/group.order: '1'
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-northeast-2:262213740647:certificate/2641b952-9b2c-445b-aa14-06392dba0155
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}, {"HTTP":80}]'
    alb.ingress.kubernetes.io/ssl-redirect: '443'
spec:
  rules:
  - http:
      paths:
        - path: /movies/*/reviews/*
          pathType: ImplementationSpecific
          backend:
            service:
              name: k5smovie-review-svc
              port:
                number: 80  # (이부분도 고정)
        - path: /movies/*/reviews
          pathType: ImplementationSpecific
          backend:
            service:
              name: k5smovie-review-svc
              port:
                number: 80  # (이부분도 고정)
        - path: /reviews/*
          pathType: ImplementationSpecific
          backend:
            service:
              name: k5smovie-review-svc
              port:
                number: 80  #
EOF"""
                        sh """
                        git add deployment.yaml
                        git add service.yaml
                        git add ingress.yaml
                        git commit -m "update deployment image_version ${currentBuild.number}"
                        git push https://$GIT_ID:$GIT_TOCKEN@$GIT_URL_ARGO
                        """
                        sh "rm -rf /var/lib/jenkins/workspace/${currentBuild.projectName}/*"
                        env.buildManifestResult=true
                    } catch (error) {
                        print(error)
                        echo "Remove Deploy Files"
                        sh './gradlew clean'
                        env.buildManifestResult=false
                        currentBuild.result = 'FAILURE'
                    }
                }
            }
            post {
                success {
                    echo "build manifest success !"
                }
                failure{
                    echo "build manifest failure !"
                }
            }
        }
    }
}
```

## 1.2 CD
Argo를 이용하여 CD 작업 진행
## 1. 설정
<img width="1211" alt="image" src="https://user-images.githubusercontent.com/46098949/166139159-a4f39ba5-72d8-4fd9-b518-f1b420cad981.png">

## 2. 결과
<img width="1331" alt="image" src="https://user-images.githubusercontent.com/46098949/166139008-87b27c56-94ed-4b7f-bebe-ba1729fdac35.png">

- 실제 bastion host내 svc, pods, deployment
```zsh
[ec2-user@ip-10-0-1-214 ~]$ kubectl get pods | grep review
k5smovie-review-deploy-579f588469-7xq2x               1/1     Running   0          43m
k5smovie-review-deploy-579f588469-xlzlb               1/1     Running   0          41m
[ec2-user@ip-10-0-1-214 ~]$ kubectl get all | grep review
pod/k5smovie-review-deploy-579f588469-7xq2x               1/1     Running   0          44m
pod/k5smovie-review-deploy-579f588469-xlzlb               1/1     Running   0          42m
service/k5smovie-review-svc               NodePort    172.20.156.151   <none>        80:31680/TCP,443:31619/TCP   49m
deployment.apps/k5smovie-review-deploy               2/2     2            2           49m
replicaset.apps/k5smovie-review-deploy-579f588469               2         2         2       49m
```


# 1.3 AutoScaling
CPU에게 과부하를 주어 autoscaling 기능이 제대로 동작하는지 확인


## 1. Initial state
deployment의 설정은 다음과 같다
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: k5smovie-review-deploy
  labels:
    app: k5smovie-review-deploy
spec:
  replicas: 2
  ...
        resources:
          requests:
            cpu: "150m"
          limits:
            cpu: "300m"
```
- request를 150밀리코어(0.15CPU)로 해놓고 limit를 300밀리코어(0.3CPU)로 설정하였다
- 즉, CPU 사용이 300밀리코어를 초과하는 경우 pod가 Restart되기때문에 이를 방지하기 위해 AutoScale를 적용한다
- Kubernetes AutoScale에는 HPA, VPA, CA 가 있다. 이 중 **HPA(Horizontal Pod AutoScaler)** 로 테스트하기로 결정하였다


```shell
[ec2-user@ip-10-0-1-214 ~]$ kubectl get pods | grep review
k5smovie-review-deploy-579f588469-7xq2x               1/1     Running   0          59m
k5smovie-review-deploy-579f588469-xlzlb               1/1     Running   0          58m
```
- 현재 ReplicaSet을 2로 설정했기때문에 파드는 2개가 뜬 상태

## 2. CLI를 통하여 autoscale
```shell
$ kubectl autoscale deployment k5smovie-review-deploy --cpu-percent=50 --min=2 --max=5
```
**Scale Out 조건으로 모든 pod의 평균 CPU가 임계치(request기준 50% = 75m)에 도달할경우 Scale Out한다**
- [오토스케일링 알고리즘의 작동 방식](https://kubernetes.io/ko/docs/tasks/run-application/horizontal-pod-autoscale/#%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98-%EC%84%B8%EB%B6%80-%EC%A0%95%EB%B3%B4) 참조


deploy상태확인
```shell
[ec2-user@ip-10-0-1-214 ~]$ kubectl get hpa | grep review
k5smovie-review-deploy               Deployment/k5smovie-review-deploy               2%/50%    2         5         2          44h
```


## 3. 과부하 작업
```shell
kubectl run -i     --tty load-generator     --rm --image=busybox     --restart=Never     -- /bin/sh -c "while sleep 0.01; do wget -q -O- https://k5smovie.ga/movies/190721/reviews; done"
```

## 4. autoscale 확인
```shell
[ec2-user@ip-10-0-1-214 ~]$ kubectl get hpa -w | grep review
k5smovie-review-deploy               Deployment/k5smovie-review-deploy               91%/50%   2         5         3          44h
k5smovie-review-deploy               Deployment/k5smovie-review-deploy               99%/50%   2         5         4          44h
k5smovie-review-deploy               Deployment/k5smovie-review-deploy               116%/50%   2         5         4          44h
k5smovie-review-deploy               Deployment/k5smovie-review-deploy               136%/50%   2         5         5          44h
```


<img width="1335" alt="image" src="https://user-images.githubusercontent.com/46098949/166139821-a8184f02-b3f7-4b41-b237-3ce3d49987d6.png">
pod가 5개까지 성공적으로 늘어남

# Reference
- [공식문서 - Horizontal Pod Autoscaling](https://kubernetes.io/ko/docs/tasks/run-application/horizontal-pod-autoscale)  
- [공식문서 - HorizontalPodAutoscaler 연습
](https://kubernetes.io/ko/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)  
- [블로그 - Kubernetes 자원할당](https://waspro.tistory.com/578)  
- [블로그 - Kubernetes Monitoring - HPA 살습](https://waspro.tistory.com/578)  
- [HPA, CA, VPA](https://kimjingo.tistory.com/166)

# 2. 백엔드
# I. 아키텍쳐 설계
쿠버네티스를 활용한 서비스에 중심을 두어, 파드라는 오브젝트의 장점을 최대화 하기 위해 **MSA**를 채택
- 전체 서비스를 기능 중심으로 분할
<img width="477" alt="image" src="https://user-images.githubusercontent.com/46098949/167524551-bc62b5c6-6e62-45d1-a89d-99edd062f484.png">

- 분할된 기능들 각각의 서버 구현
- 개개의 서버를 파드로 쿠버네티스에 동작
## 전체 아키텍쳐
<img width="958" alt="image" src="https://user-images.githubusercontent.com/46098949/168465567-2f5c8df9-676a-43a9-95f0-627871115e68.png">


# II. 기능
## 리뷰 기능
- 리뷰조회:
  - 마이페이지 내 리뷰 조회(`/reviews/short-my`)
  - 회원의 리뷰 조회(`/reviews/my`)
  - 영화의 리뷰 조회(`/movies/{movieId}/reviews`)
- 리뷰 등록(`/reviews/new`)
- 리뷰 수정(`/reviews/{reviewId}/edit`)
  - 마이페이지 내 리뷰 수정
  - 회원의 리뷰 수정
  - 영화의 리뷰 수정
- 리뷰 삭제(`/reviews/{reviewId}/cancel`)
  - 마이페이지 내 리뷰 조회
  - 회원의 리뷰 조회
  - 영화의 리뷰 조회
- API
  - 회원 인증
  - 회원 닉네임 조회
  - 영화 이름 조회
  - 영화 리뷰 평균점수 전송
  - ...


# 2.1 API
- MSA 방식이기때문에 서버와 서버끼리 원하는 데이터를 통신한다
- `WebClient`를 사용하여 통신
- WebClient는 `WebClientService`로 Config구성
  ```java
    @Service
    public class WebClientService {
    
        @Value("${msa.auth}")
        String authServerUrl; //인증 서버
    
        @Value("${msa.movie}")
        String movieServerUrl; //영화 서버
    
        @Value("${msa.member}")
        String memberServerUrl; //회원 서버
    
        public WebClient setAuthWebClient(){
            WebClient webClient = WebClient.builder().baseUrl(authServerUrl).build();
            return webClient;
        }
    
        public WebClient setMovieWebClient(){
            WebClient webClient = WebClient.builder().baseUrl(movieServerUrl).build();
            return webClient;
        }
    
        public WebClient setMemberWebClient(){
            WebClient webClient = WebClient.builder().baseUrl(memberServerUrl).build();
            return webClient;
        }
    
    }
  ```

- API는 아래와 같다
  <img width="1243" alt="image" src="https://user-images.githubusercontent.com/46098949/167545409-56c74748-e397-4d2e-9b29-c61e5c4b1a26.png">
  - 예시: 리뷰리스트
    <img width="1348" alt="image" src="https://user-images.githubusercontent.com/46098949/167616939-79bf4f53-bd55-4763-a73e-7513e53d7590.png">
    - 상세코드: [맨 아래 하단](#3-api-----------------)
    

>*여러 API가 있지만 이 중에서 회원인증 API 설명*
  
  
  
---
   
# 1. 회원인증 API
> 회원인증API는 토큰(`accessToken`)을 이용해 비회원/회원 식별 후 `memberId`와 `memberName`을 반환한다  
> Request는 `accessToken`  
> Response는 `memberId`와 `memberName`

  **RequestDto**
  ```java
  @Getter
  public class AuthenticationRequestDto {
      // jwt 인증 토큰
      String accessToken;
  
      public AuthenticationRequestDto(String accessToken) {
          this.accessToken = accessToken;
      }
  }
  ```

  **ResponseDto**
  ```java
  @Getter
  public class AuthenticationResponseDto {
      Long id; // memberId
      String name; // memberName
  
      public AuthenticationResponseDto() {
      }
  
      public AuthenticationResponseDto(Long id) {
          this.id = id;
      }
  
  }
  ```
        
        
  **API**
  ```Java
  public AuthenticationResponseDto requestAuthentication(String accessToken) {
    
        if (accessToken == null) {
            throw new InvalidAuthenticationException("토큰 값이 없습니다");
        }
    
        AuthenticationRequestDto dto = new AuthenticationRequestDto(accessToken);
    
        AuthenticationResponseDto result = webClientService.setAuthWebClient().post()
                .uri("/auth/access-token-valid")
                .body(Mono.just(dto), AuthenticationRequestDto.class)
                .retrieve()
                .onStatus(HttpStatus::is4xxClientError, error -> Mono.error(new InvalidAuthenticationException("인증 정보가 존재하지 않습니다.")))
                .onStatus(HttpStatus::is5xxServerError, error -> Mono.error(new InvalidAuthenticationException("인증 정보가 존재하지 않습니다.")))
                .bodyToMono(AuthenticationResponseDto.class)
                .timeout(Duration.ofSeconds(5))
                .onErrorMap(TimeoutException.class, ex -> new InvalidAuthenticationException("연결시간초과"))
                .block();
    
        return result;
  }       
  ```
# 2. 회원인증 API 활용 - NavigationBar
<img width="1677" alt="image" src="https://user-images.githubusercontent.com/46098949/167546971-3b593cfd-87ce-41d9-a441-b007b0eb13bf.png">
<img width="1638" alt="image" src="https://user-images.githubusercontent.com/46098949/167547004-807d33c1-e221-48a7-96c3-675db1986595.png">

> NavigationBar에는 `memberName`이 필요하다  

- ## 2.1 비회원도 사용 가능한 서비스인 경우 - 영화 리뷰 리스트
  
  
  <img width="1239" alt="image" src="https://user-images.githubusercontent.com/46098949/167594821-153d393c-f259-4335-a68f-8d56e176694d.png">

  **Controller**
  ```java
  @Controller
  @RequiredArgsConstructor
  @RequestMapping("/movies/{movieId}/reviews")
  public class ReviewListController {
    ...
  
     /**
     * 영화에 따른 리뷰 리스트
     */
    @GetMapping
    public String list(@CookieValue(value = "accessToken", required = false) String accessToken, @PathVariable("movieId") Long movieId, Model model) {

        /**
         * NavgationBar에서 표기될 memberName
         * 자신이 쓴 리뷰를 판단할 수 있는 memberId
         **/
        MemberDto member = memberService.findMember(accessToken);
        model.addAttribute("memberName", member.getName());
        model.addAttribute("memberId", member.getId());

        ...

        return "movies/reviews/list";
    }
  
     ...
  }
  
  ```
  **Service**
  ```java
  /**
   * 어떤 회원이 로그인했는지 확인
   */
  @Transactional
  public MemberDto findMember(String accessToken) {
      try {
          /** 인증서버 통신 시작 **/
          AuthenticationResponseDto authenticationResponseDto = authAPI.requestAuthentication(accessToken);
          // 성공할 경우
          return new MemberDto(authenticationResponseDto.getId(),authenticationResponseDto.getName());
      } catch (InvalidAuthenticationException e) {
          // 실패할 경우
          return new MemberDto(null, null);
      }
  }
  ```


- ## 2.2 비회원이 사용 불가능한 서비스인 경우 - 리뷰 등록
  
  
  <img width="1360" alt="image" src="https://user-images.githubusercontent.com/46098949/167584113-750165f4-61ef-45ab-b0a1-4339ecf26d87.png">

  **Controller**
  ```java
  @Controller
  @RequiredArgsConstructor
  @RequestMapping("/movies/{movieId}/reviews")
  public class ReviewListController {
    
    /**
     * 영화 리뷰 쓰기
     */
    @GetMapping("/new")
    public String write(@CookieValue(value = "accessToken", required = false) String accessToken, @PathVariable("movieId") Long movieId, Model model, ReviewForm form){


        /**
         * 회원 비회원 식별
         * 비회원일 경우 NoLoginException
         * 회원일 경우 Navgationbar에 memberName 표시
         **/
        headerService.loadHeader(accessToken, model);
        ...
        return "movies/reviews/new";
    }
    
    ...

  }
  ```

  **Service**
  ```java
  @Service
  @RequiredArgsConstructor
  public class HeaderService {
  
    private final AuthAPI authAPI;
  
      /**
     * 회원 비회원 식별
     * 비회원일 경우 NoLoginExcetion
     * 회원일 경우 return memberName
     */
    public void loadHeader(String accessToken, Model model){
        try {
            /** 인증서버와 API 통신 **/
            AuthenticationResponseDto authenticationResponseDto = authAPI.requestAuthentication(accessToken);
            //성공시
            model.addAttribute("memberName", authenticationResponseDto.getName());
        } catch(InvalidAuthenticationException e) {
            //실패시
            throw new NoLoginException("비회원입니다", e);
        }
    }
  
  }
  ```
  
  
  **ExceptionHandler**
  ```java
  @Controller
  @RequiredArgsConstructor
  @RequestMapping("/movies/{movieId}/reviews")
  public class ReviewListController { 
    ...

    /**
     * 비회원이 회원전용기능을 사용하는 경우
     */
    @ExceptionHandler
      public String noLoginExceptionHandler(NoLoginException e) {
          return "redirect:/reviews/login";
      }
    ...
  }
  ```
# 3. API 활용 종합 예 - 리뷰 리스트
<img width="1347" alt="image" src="https://user-images.githubusercontent.com/46098949/167610613-ac0c6657-3e7c-4f49-a5a4-137120374991.png">

```java
@Controller
@RequiredArgsConstructor
@RequestMapping("/movies/{movieId}/reviews")
public class ReviewListController {

    ...

    /**
     * 영화에 따른 리뷰 리스트
     */
    @GetMapping
    public String list(@CookieValue(value = "accessToken", required = false) String accessToken, @PathVariable("movieId") Long movieId, Model model) {

        /**
         * 회원 찾기
         * 회원 인증 API
         * NavgationBar에서 표기될 memberName
         * 자신이 쓴 리뷰를 판단할 수 있는 memberId
         **/
        MemberDto member = memberService.findMember(accessToken);
        model.addAttribute("memberName", member.getName());
        model.addAttribute("memberId", member.getId());

        /**
         *  영화이름 찾기
         *  영화이름찾기 API
         *  영화가 없거나 영화 서버 연결이 안될 경우 영화찾기 에러 ViewPage 이동
         * */
        String movieName = movieService.findMovieName(movieId);
        model.addAttribute("movieName", movieName);
        model.addAttribute("movieId", movieId);

        /** 리뷰 리스트 조회 **/
        List<Review> reviews = reviewService.findReviews(movieId);
        model.addAttribute("reviews", reviews);

        /**
         * 리뷰 작성자의 닉네임찾기
         * 회원 닉네임찾기 API
         * 회원서버로부터 응답을 못 받는 경우 닉네임 필드값은 id값으로 출력
         **/
        HashMap<Long, String> nickNames = memberService.findNickNamesInHTML(reviews);
        model.addAttribute("nickNames", nickNames);

        return "movies/reviews/list";
    }

    ...

    /**
     * 비회원이 회원전용기능을 사용하는 경우
     */
    @ExceptionHandler
    public String noLoginExceptionHandler(NoLoginException e) {
        return "redirect:/reviews/login";
    }


    /**
     * 영화가 없는 경우거나 영화서버 오류인 경우
     */
    @ExceptionHandler
    public String noMovieExceptionHandler(NoMovieException e) {
        return "movies/reviews/error";
    }
}
```

---

# 3. Issue
## 3.1 영화의 리뷰 평균 점수 조회
상황: 리뷰 등록/수정/삭제될시 변경/추가된 점수를 영화서버에 전송해야한다
<img width="877" alt="image" src="https://user-images.githubusercontent.com/46098949/168468367-f2673655-e7fc-4984-a0b1-f3fefe5dd30f.png">

### 기존
  - 리뷰 테이블에서 `SELECT`를 이용하여 리뷰 평균 점수를 구함
    ``` 
    리뷰 평균 점수 = 리뷰 점수 합계(SELECT sum(score) FROM review_db.review;) / 리뷰의 갯수 합계(SELECT count(*) FROM review_db.review;)
    ``` 
    평균 점수를 구한 뒤, Movie 서버에 점수를 API 통신을 통해 전달.

### 개선안  
  - 트래픽 과부하시 매번 `SQL count, sum` 로직을 사용하기때문에 테이블 전체를 스캔한다. 이를 개선하기 위해 따로 `Movie Table`을 만든다.  
    **Movie Entity**
    ```java
    @Entity
    @Getter
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    public class Movie {

        @Id
        @Column(name = "movie_id")
        private Long id;

        private String name;

        private int num = 0;

        private double sumScore = 0;

        @Transient
        private double averageScore;

        //==Movie가 삭제되면 review들도 삭제된다==//
        @OneToMany(mappedBy = "movie", cascade = CascadeType.ALL)
        private List<Review> reviews = new ArrayList<>();

        ...
        
        public void createAverageScore(int score){
            this.sumScore += score;
            this.num += 1;
            this.averageScore = (sumScore/num);
        }

        //== 생성 메서드 ==//
        public static Movie createMovie(String name, Long id){
            Movie movie = new Movie();
            movie.name = name;
            movie.id = id;
            return movie;
        }


        //==비지니스 로직==//
        /** 리뷰 점수 삭제 */
        public void deleteReview(int score) {
            this.num -= 1;
            this.sumScore -= score;

            if(num != 0) {
                this.averageScore = (sumScore / num);
            }
            else {
                this.averageScore = 0.00; /**리뷰 갯수가 0일 경우 분모에 0이 올순 없다**/
            }
        }

        /** 리뷰 점수 수정 */
        public void updateReview(int prevScore, int score) {
            this.sumScore -= prevScore;
            this.sumScore += score;
            this.averageScore = (sumScore / num);
        }
    }

    ```
  - Test
    ```java
    @Test
    public void 영화점수로직(){
        //Given
        Member member = createMember("emrhssla@naver.com", LocalDate.of(2019,11,12));
        Long movieId = movieService.register("Inception", 10L);
        Member member2 = createMember("emrhssla@gmail.com", LocalDate.of(2019,11,12));
        int score = 2;
        int score2 = 9;

        //When
        Long reviewId = reviewService.register("Inception", member.getId(), movieId, "이게 영화냐",score);
        Long reviewId2 = reviewService.register("Inception", member2.getId(), movieId, "너무재밌어요", score2);

        //Then
        Review getReview = reviewRepository.findOne(reviewId);
        Review getReview2 = reviewRepository.findOne(reviewId2);
        Movie movie = movieRepository.findOne(movieId);
        assertEquals("멤버2의 리뷰 점수는 9점과 같다", 9, getReview2.getScore());
        assertEquals("리뷰가 늘어나야한다.",2, movie.getReviews().size());
        assertEquals("리뷰의 점수 종합은 각 멤버 점수의 합이어야한다.",2 + 9, movie.getSumScore(),0.0001);
        assertEquals("리뷰의 평균 점수는 총점/갯수이다.",11.0/2, movie.getAverageScore(),0.0001);
    }
 

    ```   
## 3.2 1 + N 문제
  상황: 회원이 쓴 리뷰(마이페이지 내 리뷰)를 조회하는 상황  
  <img width="753" alt="image" src="https://user-images.githubusercontent.com/46098949/168564620-a25ede02-996e-498c-a5e1-2e4716b53d03.png">
  - 영화의 이름도 같이 출력되어야한다
  - 영화 테이블  
    <img width="219" alt="image" src="https://user-images.githubusercontent.com/46098949/168565428-4d035ada-dc08-49a5-8503-d9961870e5ab.png">
  - 리뷰 테이블  
    <img width="177" alt="image" src="https://user-images.githubusercontent.com/46098949/168565521-4af6b4ae-a1cb-4785-ba3a-6b5c2cadb97c.png">
  - 리뷰 Table와 영화 Table을 N:1로 연관관계매핑을 하였지만, 리뷰 조회시 무분별한 `SELECT * from movie where movie.id = review.movie.id`을 방지하기 위해 LAZY을 사용
    ```java
    public class Review {

    @Id
    @GeneratedValue
    @Column(name = "review_id")
    private Long id;

    ...
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "movie_id")
    private Movie movie;

    ...
    }
    ```
  ### 기존
  ```sql
  select r from reviews r where r.memberId = :memberId
  ```    
  - 위 sql로 회원이 쓴 리뷰들을 뽑고 각 리뷰가 쓰여진 영화를 `review.movie.name`를 통해서 찾는다 
  - 하지만, 결국 `review.movie.name`부분에서 `SELECT * from movie where movie.id = review.movie.id`를 또 날리기때문에 1+N문제 발생
  ### 개선안
  ```sql
  select distinct r from Review r left join fetch r.movie where r.memberId = :memberId
  ```
  - `fetch join`으로 SQL문 하나로 movie테이블정보까지 한꺼번에 조회한다
  
## 3.3 Stream 리팩토링 적용
- 리뷰 리스트를 보면 아래 그림처럼 닉네임이 나타난다
- 이 경우 닉네임을 데이터베이스에서 찾는 것이 아니라 *회원 서버*에게 API 요청을 한다
- 코드가 난잡해보여 `Stream`, `Lamda`를 적용
  
  <img width="356" alt="image" src="https://user-images.githubusercontent.com/46098949/169694605-b1da912b-3eb5-4e91-9781-82d03ab113e3.png">

  ### 기존 코드
  ```java
  /**
    *
    * 리뷰 리스트에서 review를 쓴 멤버 id 값에 따라 멤버 name이 보이게 한다
    */
  public HashMap<Long, String> findNickNamesInHTML(List<Review> reviews){

        //리뷰 리스트에 있는 id값을 리스트로 담기
        List<Long> ids = new ArrayList<>();
        reviews.forEach((review) ->{
            ids.add(review.getMemberId());
        });

        HashMap<Long, String> memberMap = new HashMap<>();

        //member Server에게 Request(id list)하고 Response(Map[id, nickName])을 받는다
        try {
            memberAPI.requestNicknames(ids).forEach((memberIdNicknameDto) ->{
                memberMap.put(memberIdNicknameDto.getId(), memberIdNicknameDto.getNickname());
            });
        }
        catch (NoNicknamesException e){
            ids.forEach((id) ->{
                memberMap.put(id, String.valueOf(id));
            });
        }

        return memberMap;
  }

  ```
  
  ### 적용 후
  ```Java
  /**
    * 리뷰 리스트에서 review를 쓴 멤버 id 값에 따라 멤버 name이 보이게 한다
    */
  public Map<Long, String> findNickNamesInHTML(List<Review> reviews){
        
        //리뷰 리스트에 있는 id값을 리스트로 담기
        List<Long> ids = reviews.stream().map(Review::getMemberId).collect(Collectors.toList());

        //member Server에게 Request(id list)하고 Response(Map[id, nickName])을 받는다
        try {
            return memberAPI.requestNicknames(ids)
                    .stream()
                    .collect(Collectors.toMap(MemberIdNicknameDto::getId,MemberIdNicknameDto::getNickname));
        }
        catch (NoNicknamesException e){
            return ids.stream().collect(Collectors.toMap(x -> x, String::valueOf, (key1,key2)->key2));
        }
  }
  ```

  ### Test
  ```java
  @Test
  public void 닉네임조회리팩토링_적용전/후(){

        StopWatch stopWatch = new StopWatch();
        log.info("start - stream적용 전/후");
        stopWatch.start();

        ...기존코드/적용후코드...


        stopWatch.stop();
        log.info("result: {}", stopWatch.getTotalTimeSeconds());

        assertEquals("멤버의 id 수는 같다", memberMap.size(), memberIdList.size());

  }

  ```
  상세코드 보기 -> [code](https://github.com/K5S-TEAM/HotMovie/commit/12db320e7940483ed5fb2ad97f3067a96755e991#diff-834485cb7cb58c59bc104f9b8b519d67b3b61f4da1b0aa23f05f92272b43fff2)

  <p align="center">
    <img width="381" alt="image" align="center" src="https://user-images.githubusercontent.com/46098949/169695011-074d002b-f45a-40da-81a6-daddeeafacde.png">
    <img width="381" alt="image" align="center" src="https://user-images.githubusercontent.com/46098949/169695062-a8c4fcc6-b08b-41b7-9f4e-cb2bb815d0d0.png">
  </p>
  <p align="center">
    <figcaption align="center">리팩토링 적용 전ㅤㅤㅤ/ </figcaption>
    <figcaption align="center">ㅤㅤㅤ리팩토링 적용 후</figcaption>
  </p>


---



# 4. 패치내역
# 1.2
## 1. 외부 서버 API 통신 -> Local 서버 API 통신 
프로젝트가 끝나 AWS 지원이 중단되어서
기존: 여러개의 EC2를 이용한 외부서버 API 통신 -> 수정 후: 1개의 EC2에 `localhost:8080,8081,8082` 에 따라 나누어 서버개발
- API서버와 연결이 안될시
  - `MemberAPI` -> 닉네임을 `id`값으로 표기
  - `MovieAPI` -> 방문한 영화페이지가 아니면 영화페이지를 찾을 수 없다는 `View`를 띄운다
  - `AuthAPI` -> 비회원으로 처리

## 2. **Exception Control** 방식 개선
- API 통신을 할 타 서버(회원, 영화, ..)가 다음과 같은 문제일때 서로 다른 Exception이 터진다
    - 1. 타 서버가 **localhost**인데 서버가 꺼진 경우 -> `WebClientRequestException`
    - 2. 타 서버가 **외부 서버**이면서 서버가 꺼진 경우 ->  `TimeoutException`
    - 위와 같은 `Exception`이 터졌을 경우 `ExceptionControl`로 해결
- **ExceptionControl**
  ```java
  public class ExceptionControl {

    protected static boolean ConnectionError(Throwable throwable) {
        return throwable instanceof TimeoutException || throwable instanceof WebClientRequestException;
    }
  }
 
  ```
- **타 서버**
  ```java
                 .onStatus(HttpStatus::is5xxServerError, error -> Mono.error(new InvalidAuthenticationException("인증 정보가 존재하지 않습니다.")))
                .bodyToMono(AuthenticationResponseDto.class)
                .timeout(Duration.ofSeconds(5))
                //.onErrorMap(TimeoutException.class, ex -> new InvalidAuthenticationException("연결시간초과"))
                .onErrorMap(ExceptionControl::ConnectionError, ex -> new InvalidAuthenticationException("서버와 연결이 초과"))
                .block();

        return result;
  ```


## 3. 코드 리팩토링 
- ### 2.1. **stream, lambda** 적용 
  - `MemberService`의 `findNickNamesInHTML`함수를 클린 코드로 리팩토링
  - 기존코드
    ```java
    public HashMap<Long, String> findNickNamesInHTML(List<Review> reviews){

      //리뷰 리스트에 있는 id값을 리스트로 담기
      List<Long> ids = new ArrayList<>();
      reviews.forEach((review) ->{
          ids.add(review.getMemberId());
      });

      HashMap<Long, String> memberMap = new HashMap<>();

      //member Server에게 Request(id list)하고 Response(Map[id, nickName])을 받는다
      try {
          memberAPI.requestNicknames(ids).forEach((memberIdNicknameDto) ->{
              memberMap.put(memberIdNicknameDto.getId(), memberIdNicknameDto.getNickname());
          });
      }
      catch (NoNicknamesException e){
          ids.forEach((id) ->{
              memberMap.put(id, String.valueOf(id));
          });
      }

      return memberMap;
    }
    ```
  - 수정코드
    ```java
    public Map<Long, String> findNickNamesInHTML(List<Review> reviews){
      
      //리뷰 리스트에 있는 id값을 리스트로 담기
      List<Long> ids = reviews.stream().map(Review::getMemberId).collect(Collectors.toList());

      //member Server에게 Request(id list)하고 Response(Map[id, nickName])을 받는다
      try {
          return memberAPI.requestNicknames(ids)
                  .stream()
                  .collect(Collectors.toMap(MemberIdNicknameDto::getId,MemberIdNicknameDto::getNickname));
      }
      catch (NoNicknamesException e){
          return ids.stream().collect(Collectors.toMap(x -> x, String::valueOf, (key1,key2)->key2));
      }
    }

    ```
  - [작업상세설명 및 TEST-WIKI](https://github.com/K5S-TEAM/HotMovie/wiki/3.-Issue#33-stream-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%EC%A0%81%EC%9A%A9)
- ### 2.2 기타 수정 내역
  - Dirty Code를 최대한 Clean Code로 바꿔보자  
  - 작업 내역
    - [x] [Controller Mapping URI 전면 수정](https://github.com/K5S-TEAM/HotMovie/commit/09c4b2c19ea13d7fae2adc044993984769139375) 
    - [x] [edit View 통일](https://github.com/K5S-TEAM/HotMovie/commit/a1d3a79a8eb8c6c164f3db8aa647dca093e28229)
    - [x] [WebClient 설정파일 추가](https://github.com/K5S-TEAM/HotMovie/commit/5c0ca52ade5fafa7deed2cfb924b7ac17e3e0785)
    - [x] [LoginController Refactoring](https://github.com/K5S-TEAM/HotMovie/commit/320c90a83c0669d54de69d0d51a070526ee13897)
    - [x] [Exception Refactoring](https://github.com/K5S-TEAM/HotMovie/commit/c48f8805db0576c7aa07d347c5b505af298865c4) 


