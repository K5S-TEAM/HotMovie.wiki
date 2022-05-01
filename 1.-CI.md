- [CI](#ci)
  * [개요](#--)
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
  * [종합코드](#----)
- [CD](#cd)
  * [개요](#---1)
  * [1. 설정](#1---)
  * [2. 결과](#2---)



## 개요
Jenkins의 Pipeline을 활용하여 CI 작업진행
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


## 종합코드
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


## 개요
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
