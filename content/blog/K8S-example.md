---
external: false
title: K8S 示例
description: K8S演示示例，简单使用
date: 2026-12-07
---

# 构建一个K8S的集群实例
## 环境配置

拉取kindest的Docker镜像
```shell
docker pull kindest/node
# 如果失败可以指定比较老的版本
docker pull kindest/node:v1.31.0
```

下载完检查
```shell
docker images kindest/node
```

安装Kind
```shell
# 还有别的方式安装，这里是go的示例
go install sigs.k8s.io/kind@latest
```

创建Kubernetes集群
```shell
kind create cluster --name my-cluster --image kindest/node:v1.31.0
# 删除集群命令
kind delete cluster --name my-cluster
```

查看集群
```shell
kind get clusters
```

列出当前集群上下文
```shell
kubectl config get-contexts
```

切换集群上下文
```shell
kubectl config use-context my-cluster
```

查看某个集群内部的节点情况
```shell
kubectl get nodes
```

## Hello示例
下载 Http Echo 镜像
```shell
docker pull hashicorp/http-echo:1.0.0
```

将Http Echo镜像载入集群
```shell
kind load docker-image hashicorp/http-echo:1.0.0 --name my-cluster
```

创建YAML文件

可以创建一个yaml文件（hello-world.yaml），也可以development.yaml和service.yaml分开创建
```yaml
# ==========================
# 1. 创建 Deployment
# ==========================
apiVersion: apps/v1
kind: Deployment

metadata:
  name: hello-world

spec:
  replicas: 2

  selector:
    matchLabels:
      app: hello-world

  template:
    metadata:
      labels:
        app: hello-world

    spec:
      containers:
        - name: http-echo
          image: hashicorp/http-echo:1.0.0
          imagePullPolicy: IfNotPresent

          args:
            - "-text=HelloWorld"
            - "-listen=:5678"

          ports:
            - containerPort: 5678

---
# ==========================
# 2. 创建 Service
# ==========================
apiVersion: v1
kind: Service

metadata:
  name: hello-world

spec:
  type: ClusterIP

  selector:
    app: hello-world

  ports:
    - port: 80
      targetPort: 5678
      protocol: TCP
```

使用apply命令应用到k8s
```shell
kubectl apply -f hello-world.yaml
```

查看Development、Pods和Service的状态
```shell
kubectl get deployments, pods, service
```

服务已经在K8S集群内部运行，现在做端口转发
```shell
kubectl port-forward service/hello-world 8080:80
```

现在可以访问8080端口尝试

