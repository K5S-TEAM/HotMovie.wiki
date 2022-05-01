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