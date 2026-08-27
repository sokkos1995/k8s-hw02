# Домашнее задание к занятию «Базовые объекты K8S»

### Цель задания

В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Pod с приложением и подключиться к нему со своего локального компьютера. 

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).
2. Установленный локальный kubectl.
3. Редактор YAML-файлов с подключенным Git-репозиторием.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. Описание [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) и примеры манифестов.
2. Описание [Service](https://kubernetes.io/docs/concepts/services-networking/service/).

------

### Задание 1. Создать Pod с именем hello-world

1. Создать манифест (yaml-конфигурацию) Pod.
2. Использовать image - gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Подключиться локально к Pod с помощью `kubectl port-forward` и вывести значение (curl или в браузере).

```bash
kubectl apply -f pod.yaml
kubectl get po

kubectl port-forward hw2 3000:8080
curl 127.0.0.1:3000

Hostname: hw2

Pod Information:
        -no pod information available-

Server values:
        server_version=nginx: 1.12.2 - lua: 10010

Request Information:
        client_address=127.0.0.1
        method=GET
        real path=/
        query=
        request_version=1.1
        request_scheme=http
        request_uri=http://127.0.0.1:8080/

Request Headers:
        accept=*/*  
        host=127.0.0.1:3000  
        user-agent=curl/8.7.1  

Request Body:


kubectl describe pod hw2
Name:             hw2
Namespace:        default
Priority:         0
Service Account:  default
Node:             microk8s/10.0.1.3
Start Time:       Thu, 27 Aug 2026 09:25:27 +0300
Labels:           app=pods-for-hw02
Annotations:      cni.projectcalico.org/containerID: c1011e6284bf197e030987269ced7718ed180ec260485c6b8b3ed369c5f32e08
                  cni.projectcalico.org/podIP: 10.1.128.201/32
                  cni.projectcalico.org/podIPs: 10.1.128.201/32
Status:           Running
IP:               10.1.128.201
IPs:
  IP:  10.1.128.201
Containers:
  hw2:
    Container ID:   containerd://c65c6b4fe9998508345a1653a06897b6cf2376d15538bb243bf23d0b157ba0f9
    Image:          gcr.io/kubernetes-e2e-test-images/echoserver:2.2
    Image ID:       gcr.io/kubernetes-e2e-test-images/echoserver@sha256:e9ba514b896cdf559eef8788b66c2c3ee55f3572df617647b4b0d8b6bf81cf19
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Thu, 27 Aug 2026 09:25:42 +0300
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-v6rj4 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  kube-api-access-v6rj4:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:                      <none>
```


------

### Задание 2. Создать Service и подключить его к Pod

1. Создать Pod с именем netology-web.
2. Использовать image — gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Создать Service с именем netology-svc и подключить к netology-web.
4. Подключиться локально к Service с помощью `kubectl port-forward` и вывести значение (curl или в браузере).

```bash
kubectl apply -f service.yaml
kubectl describe svc netology-web

Name:                     netology-web
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=pods-for-hw02
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.152.183.199
IPs:                      10.152.183.199
Port:                     <unset>  8080/TCP
TargetPort:               8080/TCP
Endpoints:                10.1.128.201:8080
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>

kubectl port-forward service/netology-web 3000:8080
Forwarding from 127.0.0.1:3000 -> 8080
Forwarding from [::1]:3000 -> 8080
Handling connection for 3000

curl 127.0.0.1:3000


Hostname: hw2

Pod Information:
        -no pod information available-

Server values:
        server_version=nginx: 1.12.2 - lua: 10010

Request Information:
        client_address=127.0.0.1
        method=GET
        real path=/
        query=
        request_version=1.1
        request_scheme=http
        request_uri=http://127.0.0.1:8080/

Request Headers:
        accept=*/*  
        host=127.0.0.1:3000  
        user-agent=curl/8.7.1  

Request Body:
        -no body in request-
```

------

### Правила приёма работы

1. Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода команд `kubectl get pods`, а также скриншот результата подключения.
3. Репозиторий должен содержать файлы манифестов и ссылки на них в файле README.md.

------

### Критерии оценки
Зачёт — выполнены все задания, ответы даны в развернутой форме, приложены соответствующие скриншоты и файлы проекта, в выполненных заданиях нет противоречий и нарушения логики.

На доработку — задание выполнено частично или не выполнено, в логике выполнения заданий есть противоречия, существенные недостатки.