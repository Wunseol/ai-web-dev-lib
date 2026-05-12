# 案例：Kubernetes部署微服务

> **Kubernetes 1.35+ + Helm 4.x + GitHub Actions 实战**

> **文档版本**：v1.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

将一个微服务应用部署到 Kubernetes 集群，使用 Helm 管理应用包，通过 GitHub Actions 实现 CI/CD 自动化部署。通过本案例，你将从零搭建 K8s 集群，编写资源清单和 Helm Chart，配置 Ingress 路由和持久化存储，最终实现微服务的滚动更新与回滚。

### 1.2 技术栈

| 技术             | 版本        | 维护状态 | 官方文档                                                          | 说明                          |
| -------------- | --------- | ---- | ------------------------------------------------------------- | --------------------------- |
| Kubernetes     | 1.35/1.36 | 活跃维护 | [kubernetes.io](https://kubernetes.io/)                       | 容器编排平台                      |
| Helm           | 4.1.1     | 活跃维护 | [helm.sh](https://helm.sh/)                                   | K8s包管理器，⚠️ 从3.x升级到4.x有破坏性变更 |
| kubectl        | 匹配K8s版本   | 活跃维护 | [kubectl文档](https://kubernetes.io/docs/reference/kubectl/)    | K8s命令行工具                    |
| kind           | 0.27+     | 活跃维护 | [kind.sigs.k8s.io](https://kind.sigs.k8s.io/)                 | 本地K8s集群工具                   |
| GitHub Actions | -         | 活跃维护 | [docs.github.com/actions](https://docs.github.com/en/actions) | CI/CD平台                     |
| Docker         | 29.x      | 活跃维护 | [docs.docker.com](https://docs.docker.com/)                   | 容器运行时                       |

> ⚠️ **时效性提示**：以上版本信息基于文档编写时验证，各工具版本迭代较快，请以官方文档最新版本为准。标注⚠️的项目表示存在重大Breaking Change，需特别注意。

---

## 二、环境准备

### 2.1 kubectl 安装

**Windows（使用 winget）：**

```bash
winget install Kubernetes.kubectl
```

**macOS：**

```bash
brew install kubectl
```

**Linux：**

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

参照 [kubectl 安装文档](https://kubernetes.io/docs/tasks/tools/#kubectl)。

### 2.2 kind 安装

**Windows：**

```bash
winget install Kubernetes.kind
```

**macOS：**

```bash
brew install kind
```

**Linux：**

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.27.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

参照 [kind 安装文档](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)。

> 也可以使用 minikube 替代 kind。参照 [minikube 安装文档](https://minikube.sigs.k8s.io/docs/start/)。

### 2.3 Helm 安装

**Windows：**

```bash
winget install Helm.Helm
```

**macOS：**

```bash
brew install helm
```

**Linux：**

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

参照 [Helm 安装文档](https://helm.sh/docs/intro/install/)。

### 2.4 版本检查

```bash
kubectl version --client
kind version
helm version
docker version --format '{{.Client.Version}}'
```

预期输出示例：

```
Client Version: v1.36.0
kind v0.27.0 go1.24.1 windows/amd64
v4.1.1
29.1.0
```

### 2.5 常见问题

| 问题                  | 原因                 | 解决方案                                                          |
| ------------------- | ------------------ | ------------------------------------------------------------- |
| `kubectl` 不是内部或外部命令 | 未安装或未加入 PATH       | 重新安装，确认 PATH 配置                                               |
| kind 创建集群失败         | Docker 未运行         | 启动 Docker Desktop                                             |
| Helm 3.x 命令在 4.x 报错 | ⚠️ Helm 4.x 有破坏性变更 | 参照 [Helm 4.x 迁移指南](https://helm.sh/docs/topics/v4-migration/) |
| kubectl 版本与集群不匹配    | 客户端与服务端版本差异        | kubectl 版本应与集群版本差一个次版本以内                                      |

---

## 三、从零搭建

### 3.1 创建本地 K8s 集群

```bash
kind create cluster --name microservice-demo --config kind-config.yaml
```

创建 `kind-config.yaml`：

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
```

**为什么这样做？**

- `extraPortMappings` 将控制平面节点的 80/443 端口映射到宿主机，使 Ingress Controller 可从宿主机访问。参照 [kind Ingress 文档](https://kind.sigs.k8s.io/docs/user/ingress/)
- 配置 3 个节点（1 control-plane + 2 worker）模拟真实集群拓扑
- `ingress-ready=true` 标签用于标识可部署 Ingress 的节点

验证集群：

```bash
kubectl cluster-info
kubectl get nodes
```

预期输出：

```
NAME                                  STATUS   ROLES           AGE   VERSION
microservice-demo-control-plane       Ready    control-plane   60s   v1.36.0
microservice-demo-worker              Ready    <none>          30s   v1.36.0
microservice-demo-worker2             Ready    <none>          30s   v1.36.0
```

### 3.2 创建 Namespace

```bash
kubectl create namespace demo
```

或使用资源清单 `namespace.yaml`：

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
```

```bash
kubectl apply -f namespace.yaml
```

**为什么这样做？** Namespace 用于在同一集群中实现资源隔离。不同团队或环境（dev/staging/prod）可以使用不同 Namespace，避免资源命名冲突。参照 [Kubernetes Namespace 文档](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)。

### 3.3 部署微服务应用

本案例包含三个微服务：

| 服务            | 功能         | 端口   |
| ------------- | ---------- | ---- |
| api-gateway   | API网关，路由请求 | 8080 |
| user-service  | 用户管理服务     | 8081 |
| order-service | 订单管理服务     | 8082 |

#### 3.3.1 创建 ConfigMap

创建 `configmap.yaml`：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: demo
data:
  USER_SERVICE_URL: "http://user-service:8081"
  ORDER_SERVICE_URL: "http://order-service:8082"
  LOG_LEVEL: "info"
  DB_HOST: "postgres-service"
  DB_PORT: "5432"
  DB_NAME: "microservice_demo"
```

```bash
kubectl apply -f configmap.yaml
```

**为什么这样做？** ConfigMap 将非敏感配置与容器镜像解耦。修改配置只需更新 ConfigMap，无需重新构建镜像。参照 [Kubernetes ConfigMap 文档](https://kubernetes.io/docs/concepts/configuration/configmap/)。

#### 3.3.2 创建 Secret

创建 `secret.yaml`：

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
  namespace: demo
type: Opaque
data:
  DB_USER: YXBwdXNlcg==
  DB_PASSWORD: c2VjcmV0cGFzc3dvcmQ=
stringData:
  JWT_SECRET: "my-jwt-secret-key-change-in-production"
```

> ⚠️ **安全提示**：`data` 中的值需要 Base64 编码。上面的 `YXBwdXNlcg==` 是 `appuser` 的 Base64 编码，`c2VjcmV0cGFzc3dvcmQ=` 是 `secretpassword` 的 Base64 编码。生产环境切勿将 Secret 明文提交到版本控制，应使用 [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) 或 [External Secrets Operator](https://external-secrets.io/) 等方案。

```bash
kubectl apply -f secret.yaml
```

**为什么这样做？** Secret 用于存储敏感信息（密码、密钥、证书等），与 ConfigMap 分开管理。Secret 在 etcd 中以 Base64 编码存储，可以配合 RBAC 控制访问权限。⚠️ 注意 Base64 不是加密，生产环境应启用 [etcd 加密](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)。参照 [Kubernetes Secret 文档](https://kubernetes.io/docs/concepts/configuration/secret/)。

#### 3.3.3 创建 Deployment

创建 `user-service-deployment.yaml`：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: demo
  labels:
    app: user-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: user-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: ghcr.io/example/user-service:1.0.0
          ports:
            - containerPort: 8081
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secret
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 8081
            initialDelaySeconds: 15
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8081
            initialDelaySeconds: 5
            periodSeconds: 5
```

```bash
kubectl apply -f user-service-deployment.yaml
```

**为什么这样做？**

- **replicas: 2**：运行 2 个副本保证高可用，一个 Pod 故障时服务不中断
- **strategy: RollingUpdate**：滚动更新策略，`maxSurge: 1` 表示更新时最多多出 1 个 Pod，`maxUnavailable: 0` 表示更新过程中不允许有 Pod 不可用，确保零停机部署
- **envFrom**：从 ConfigMap 和 Secret 批量注入环境变量，避免在 Deployment 中硬编码配置
- **resources**：设置资源请求和限制，防止 Pod 占用过多资源影响其他服务。参照 [Kubernetes 资源管理](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- **livenessProbe / readinessProbe**：存活探针检测容器是否健康（不健康则重启），就绪探针检测容器是否就绪（未就绪则从 Service 移除）。参照 [Kubernetes 探针文档](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

创建 `order-service-deployment.yaml`：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: demo
  labels:
    app: order-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: ghcr.io/example/order-service:1.0.0
          ports:
            - containerPort: 8082
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secret
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 8082
            initialDelaySeconds: 15
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8082
            initialDelaySeconds: 5
            periodSeconds: 5
```

```bash
kubectl apply -f order-service-deployment.yaml
```

创建 `api-gateway-deployment.yaml`：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: demo
  labels:
    app: api-gateway
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-gateway
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
        - name: api-gateway
          image: ghcr.io/example/api-gateway:1.0.0
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secret
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

```bash
kubectl apply -f api-gateway-deployment.yaml
```

#### 3.3.4 创建 Service

创建 `services.yaml`：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: demo
spec:
  type: ClusterIP
  selector:
    app: user-service
  ports:
    - port: 8081
      targetPort: 8081

---
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: demo
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
    - port: 8082
      targetPort: 8082

---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
  namespace: demo
spec:
  type: ClusterIP
  selector:
    app: api-gateway
  ports:
    - port: 8080
      targetPort: 8080
```

```bash
kubectl apply -f services.yaml
```

**为什么这样做？**

- **type: ClusterIP**：默认 Service 类型，分配集群内部 IP，仅在集群内可访问。微服务间通信使用 ClusterIP 即可
- **selector**：通过标签选择器关联到对应的 Deployment Pod
- **port / targetPort**：`port` 是 Service 暴露的端口，`targetPort` 是容器监听的端口

参照 [Kubernetes Service 文档](https://kubernetes.io/docs/concepts/services-networking/service/)。

#### 3.3.5 创建 PersistentVolume 和 PersistentVolumeClaim

创建 `storage.yaml`：

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/postgres

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: demo
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

```bash
kubectl apply -f storage.yaml
```

**为什么这样做？**

- **PersistentVolume (PV)**：集群级别的存储资源，由管理员预先配置或通过 StorageClass 动态创建
- **PersistentVolumeClaim (PVC)**：用户对存储的请求，K8s 自动将 PVC 绑定到满足条件的 PV
- **accessModes: ReadWriteOnce**：存储可被单个节点以读写模式挂载。其他模式包括 `ReadOnlyMany`（多节点只读）和 `ReadWriteMany`（多节点读写）
- **hostPath**：仅用于本地开发，生产环境应使用 NFS、云盘等网络存储或 StorageClass 动态供给

参照 [Kubernetes 存储文档](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)。

#### 3.3.6 部署 Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

等待 Ingress Controller 就绪：

```bash
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

**为什么这样做？** kind 官方推荐使用 NGINX Ingress Controller，上面使用的是 kind 专用的部署清单，已针对 kind 的 Docker 网络做了适配。参照 [kind Ingress 文档](https://kind.sigs.k8s.io/docs/user/ingress/#ingress-nginx)。

#### 3.3.7 创建 Ingress

创建 `ingress.yaml`：

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: demo
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/use-regex: "true"
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /api/users(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: user-service
                port:
                  number: 8081
          - path: /api/orders(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: order-service
                port:
                  number: 8082
          - path: /(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: api-gateway
                port:
                  number: 8080
```

```bash
kubectl apply -f ingress.yaml
```

**为什么这样做？**

- **ingressClassName: nginx**：指定使用 NGINX Ingress Controller。⚠️ 旧版本使用 `kubernetes.io/ingress.class` 注解，1.18+ 推荐使用 `spec.ingressClassName` 字段
- **path + rewrite-target**：`/api/users(/|$)(.*)` 匹配以 `/api/users/` 开头的路径，`rewrite-target: /$2` 将路径重写为去掉 `/api/users/` 前缀后的部分
- **rules**：定义路由规则，将不同路径的请求转发到不同 Service

参照 [Kubernetes Ingress 文档](https://kubernetes.io/docs/concepts/services-networking/ingress/) 和 [NGINX Ingress Controller 文档](https://kubernetes.github.io/ingress-nginx/)。

#### 3.3.8 配置 TLS

创建 `ingress-tls.yaml`：

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress-tls
  namespace: demo
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/use-regex: "true"
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - demo.example.com
      secretName: demo-tls-secret
  rules:
    - host: demo.example.com
      http:
        paths:
          - path: /api/users(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: user-service
                port:
                  number: 8081
          - path: /api/orders(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: order-service
                port:
                  number: 8082
          - path: /(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: api-gateway
                port:
                  number: 8080
```

**为什么这样做？**

- **tls**：指定 TLS 配置，`secretName` 引用包含 TLS 证书和私钥的 Secret
- **cert-manager.io/cluster-issuer**：使用 [cert-manager](https://cert-manager.io/docs/) 自动从 Let's Encrypt 获取和续期证书。⚠️ 需要先安装 cert-manager
- 生产环境必须启用 HTTPS，Ingress TLS 配置是最常见的实现方式

### 3.4 使用 Helm 管理应用

#### 3.4.1 创建 Helm Chart

```bash
helm create microservice-demo
```

**为什么这样做？** `helm create` 生成标准的 Chart 目录结构，包含模板文件和默认配置，是创建 Chart 的推荐方式。参照 [Helm 创建 Chart 文档](https://helm.sh/docs/topics/charts/)。

#### 3.4.2 Chart 目录结构

```
microservice-demo/
├── Chart.yaml
├── Chart.lock
├── values.yaml
├── charts/
│   └── postgresql-16.x.x.tgz
├── templates/
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── pvc.yaml
│   ├── hpa.yaml
│   ├── NOTES.txt
│   └── tests/
│       └── test-connection.yaml
└── .helmignore
```

**各文件作用：**

| 文件                       | 说明                          |
| ------------------------ | --------------------------- |
| `Chart.yaml`             | Chart 元数据（名称、版本、依赖等）        |
| `values.yaml`            | 默认配置值，可通过 `--set` 或 `-f` 覆盖 |
| `templates/`             | K8s 资源模板，使用 Go template 语法  |
| `templates/_helpers.tpl` | 可复用的模板片段（命名模板）              |
| `templates/NOTES.txt`    | 安装后显示的使用说明                  |
| `charts/`                | 依赖的子 Chart                  |

#### 3.4.3 编写 Chart.yaml

编辑 `microservice-demo/Chart.yaml`：

```yaml
apiVersion: v2
name: microservice-demo
description: A microservice demo application deployed on Kubernetes
type: application
version: 1.0.0
appVersion: "1.0.0"
maintainers:
  - name: demo-team
dependencies:
  - name: postgresql
    version: "16.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
```

**为什么这样做？**

- **apiVersion: v2**：⚠️ Helm 4.x 要求使用 apiVersion v2（Helm 3 也支持 v2）。v1 仅用于 Helm 2 兼容
- **type: application**：区分应用 Chart（application）和库 Chart（library）
- **version**：Chart 版本，遵循 [SemVer 2](https://semver.org/) 规范，每次修改 Chart 必须递增
- **appVersion**：应用版本，与 Chart 版本独立
- **dependencies**：声明子 Chart 依赖，`condition` 控制是否启用

参照 [Helm Chart.yaml 文档](https://helm.sh/docs/topics/charts/#the-chartyaml-file)。

#### 3.4.4 编写 values.yaml

编辑 `microservice-demo/values.yaml`：

```yaml
global:
  environment: development

apiGateway:
  replicaCount: 2
  image:
    repository: ghcr.io/example/api-gateway
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    port: 8080
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 256Mi
  livenessProbe:
    httpGet:
      path: /health
      port: 8080
    initialDelaySeconds: 15
    periodSeconds: 10
  readinessProbe:
    httpGet:
      path: /ready
      port: 8080
    initialDelaySeconds: 5
    periodSeconds: 5

userService:
  replicaCount: 2
  image:
    repository: ghcr.io/example/user-service
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    port: 8081
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 256Mi

orderService:
  replicaCount: 2
  image:
    repository: ghcr.io/example/order-service
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    port: 8082
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 256Mi

ingress:
  enabled: true
  className: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/use-regex: "true"
  tls: false
  host: ""

config:
  logLevel: info

secrets:
  dbUser: YXBwdXNlcg==
  dbPassword: c2VjcmV0cGFzc3dvcmQ=
  jwtSecret: "my-jwt-secret-key-change-in-production"

postgresql:
  enabled: true
  auth:
    postgresPassword: "postgrespwd"
    username: "appuser"
    password: "secretpassword"
    database: "microservice_demo"
  primary:
    persistence:
      enabled: true
      size: 1Gi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

**为什么这样做？**

- **分层配置**：按服务分组，结构清晰，便于独立调整每个服务的参数
- **pullPolicy: IfNotPresent**：本地开发使用 `IfNotPresent` 避免重复拉取，生产环境建议使用 `Always` 确保使用最新镜像
- **ingress.enabled**：通过布尔值控制是否创建 Ingress 资源，不同环境可灵活开关
- **postgresql.enabled**：子 Chart 条件开关，本地开发可启用内置 PostgreSQL，生产环境可关闭并使用外部数据库
- **autoscaling**：HPA 配置，默认关闭，生产环境按需启用

参照 [Helm values 文档](https://helm.sh/docs/chart_template_guide/values_files/)。

#### 3.4.5 编写 Deployment 模板

编辑 `microservice-demo/templates/deployment.yaml`：

```yaml
{{- range $service, $config := .Values }}
{{- if and (kindIs "map" $config) (hasKey $config "image") }}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ $service }}
  namespace: {{ $.Release.Namespace }}
  labels:
    app: {{ $service }}
    chart: {{ $.Chart.Name }}-{{ $.Chart.Version }}
    release: {{ $.Release.Name }}
spec:
  replicas: {{ $config.replicaCount }}
  selector:
    matchLabels:
      app: {{ $service }}
      release: {{ $.Release.Name }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: {{ $service }}
        release: {{ $.Release.Name }}
    spec:
      containers:
        - name: {{ $service }}
          image: "{{ $config.image.repository }}:{{ $config.image.tag }}"
          imagePullPolicy: {{ $config.image.pullPolicy }}
          ports:
            - containerPort: {{ $config.service.port }}
          envFrom:
            - configMapRef:
                name: {{ $.Chart.Name }}-config
            - secretRef:
                name: {{ $.Chart.Name }}-secret
          {{- if hasKey $config "resources" }}
          resources:
            {{- toYaml $config.resources | nindent 12 }}
          {{- end }}
          {{- if hasKey $config "livenessProbe" }}
          livenessProbe:
            {{- toYaml $config.livenessProbe | nindent 12 }}
          {{- end }}
          {{- if hasKey $config "readinessProbe" }}
          readinessProbe:
            {{- toYaml $config.readinessProbe | nindent 12 }}
          {{- end }}
{{- end }}
{{- end }}
```

**为什么这样做？**

- **range 循环**：遍历 values.yaml 中的所有服务配置，自动为每个服务生成 Deployment，避免重复编写
- **`$.Release.Namespace`**：使用 `$` 访问根上下文，因为在 `range` 循环中 `.` 的作用域会改变
- **`$.Chart.Name`、`$.Chart.Version`**：引用 Chart 元数据，用于标签和命名
- **条件渲染 `if hasKey`**：只在配置存在时才渲染 resources 和 probes，使模板更灵活
- **`toYaml | nindent`**：将 Go 结构转为 YAML 并正确缩进，是 Helm 模板的常用模式

参照 [Helm 模板指南](https://helm.sh/docs/chart_template_guide/getting_started/)。

#### 3.4.6 编写 Service 模板

编辑 `microservice-demo/templates/service.yaml`：

```yaml
{{- range $service, $config := .Values }}
{{- if and (kindIs "map" $config) (hasKey $config "image") }}
---
apiVersion: v1
kind: Service
metadata:
  name: {{ $service }}
  namespace: {{ $.Release.Namespace }}
  labels:
    app: {{ $service }}
    release: {{ $.Release.Name }}
spec:
  type: ClusterIP
  selector:
    app: {{ $service }}
    release: {{ $.Release.Name }}
  ports:
    - port: {{ $config.service.port }}
      targetPort: {{ $config.service.port }}
      protocol: TCP
{{- end }}
{{- end }}
```

#### 3.4.7 编写 Ingress 模板

编辑 `microservice-demo/templates/ingress.yaml`：

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Chart.Name }}-ingress
  namespace: {{ .Release.Namespace }}
  labels:
    chart: {{ .Chart.Name }}-{{ .Chart.Version }}
    release: {{ .Release.Name }}
  annotations:
    {{- toYaml .Values.ingress.annotations | nindent 4 }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  {{- if .Values.ingress.tls }}
  tls:
    - hosts:
        - {{ .Values.ingress.host }}
      secretName: {{ .Chart.Name }}-tls
  {{- end }}
  rules:
    {{- if .Values.ingress.host }}
    - host: {{ .Values.ingress.host }}
    {{- end }}
      http:
        paths:
          - path: /api/users(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: userService
                port:
                  number: {{ .Values.userService.service.port }}
          - path: /api/orders(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: orderService
                port:
                  number: {{ .Values.orderService.service.port }}
          - path: /(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: apiGateway
                port:
                  number: {{ .Values.apiGateway.service.port }}
{{- end }}
```

#### 3.4.8 编写 ConfigMap 和 Secret 模板

编辑 `microservice-demo/templates/configmap.yaml`：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Chart.Name }}-config
  namespace: {{ .Release.Namespace }}
data:
  USER_SERVICE_URL: "http://userService:{{ .Values.userService.service.port }}"
  ORDER_SERVICE_URL: "http://orderService:{{ .Values.orderService.service.port }}"
  LOG_LEVEL: {{ .Values.config.logLevel | quote }}
  ENVIRONMENT: {{ .Values.global.environment | quote }}
```

编辑 `microservice-demo/templates/secret.yaml`：

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ .Chart.Name }}-secret
  namespace: {{ .Release.Namespace }}
type: Opaque
data:
  DB_USER: {{ .Values.secrets.dbUser }}
  DB_PASSWORD: {{ .Values.secrets.dbPassword }}
stringData:
  JWT_SECRET: {{ .Values.secrets.jwtSecret | quote }}
```

#### 3.4.9 编写 HPA 模板

编辑 `microservice-demo/templates/hpa.yaml`：

```yaml
{{- if .Values.autoscaling.enabled }}
{{- range $service, $config := .Values }}
{{- if and (kindIs "map" $config) (hasKey $config "image") }}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ $service }}-hpa
  namespace: {{ $.Release.Namespace }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ $service }}
  minReplicas: {{ $.Values.autoscaling.minReplicas }}
  maxReplicas: {{ $.Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ $.Values.autoscaling.targetCPUUtilizationPercentage }}
{{- end }}
{{- end }}
{{- end }}
```

**为什么这样做？** HPA（Horizontal Pod Autoscaler）根据 CPU 利用率等指标自动扩缩 Pod 副本数。⚠️ `autoscaling/v2` 从 K8s 1.23 成为稳定 API，旧版 `autoscaling/v2beta2` 在 1.26 中已移除。参照 [Kubernetes HPA 文档](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)。

#### 3.4.10 更新子 Chart 依赖

```bash
cd microservice-demo
helm dependency update
```

**为什么这样做？** `helm dependency update` 根据 `Chart.yaml` 中的 `dependencies` 下载子 Chart 到 `charts/` 目录，并生成 `Chart.lock` 锁定版本。参照 [Helm 依赖管理文档](https://helm.sh/docs/topics/charts/#chart-dependencies)。

#### 3.4.11 使用 Helm 部署

```bash
helm install microservice-demo ./microservice-demo \
  --namespace demo \
  --create-namespace
```

**为什么这样做？**

- `helm install`：首次安装 Chart 到集群
- `--namespace demo`：指定部署到 demo 命名空间
- `--create-namespace`：如果命名空间不存在则自动创建

### 3.5 CI/CD 到 K8s 的部署流水线

#### 3.5.1 GitHub Actions 工作流

创建 `.github/workflows/deploy-k8s.yml`：

```yaml
name: Deploy to Kubernetes

on:
  push:
    branches: [main]
    tags: ['v*']

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ${{ github.repository }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    strategy:
      matrix:
        service:
          - name: api-gateway
            dockerfile: ./services/api-gateway/Dockerfile
          - name: user-service
            dockerfile: ./services/user-service/Dockerfile
          - name: order-service
            dockerfile: ./services/order-service/Dockerfile
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/${{ matrix.service.name }}
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=semver,pattern={{version}}

      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ${{ matrix.service.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up kubectl
        uses: azure/setup-kubectl@v4
        with:
          version: "v1.36.0"

      - name: Set up Helm
        uses: azure/setup-helm@v4
        with:
          version: "v4.1.1"

      - name: Configure kubeconfig
        run: |
          mkdir -p $HOME/.kube
          echo "${{ secrets.KUBE_CONFIG }}" | base64 -d > $HOME/.kube/config

      - name: Deploy with Helm
        run: |
          helm upgrade microservice-demo ./microservice-demo \
            --namespace demo \
            --install \
            --wait \
            --timeout 5m \
            --set apiGateway.image.tag=${{ github.sha }} \
            --set userService.image.tag=${{ github.sha }} \
            --set orderService.image.tag=${{ github.sha }} \
            --set global.environment=production

      - name: Verify deployment
        run: |
          kubectl rollout status deployment/api-gateway -n demo --timeout=120s
          kubectl rollout status deployment/user-service -n demo --timeout=120s
          kubectl rollout status deployment/order-service -n demo --timeout=120s
          kubectl get pods -n demo
          kubectl get ingress -n demo

  rollback:
    if: failure()
    needs: deploy
    runs-on: ubuntu-latest
    steps:
      - name: Set up kubectl
        uses: azure/setup-kubectl@v4
        with:
          version: "v1.36.0"

      - name: Configure kubeconfig
        run: |
          mkdir -p $HOME/.kube
          echo "${{ secrets.KUBE_CONFIG }}" | base64 -d > $HOME/.kube/config

      - name: Rollback Helm release
        run: |
          helm rollback microservice-demo -n demo
```

**为什么这样做？**

- **matrix strategy**：并行构建三个微服务的 Docker 镜像，缩短 CI 时间
- **docker/metadata-action**：自动生成镜像标签（Git SHA、分支名、语义化版本），确保镜像可追溯
- **docker/build-push-action**：构建并推送镜像，`cache-from/cache-to` 使用 GitHub Actions 缓存加速构建
- **helm upgrade --install**：如果 Release 不存在则安装，存在则升级，是幂等部署的标准做法
- **--wait --timeout 5m**：等待所有 Pod 就绪，超时则部署失败
- **rollback job**：部署失败时自动回滚到上一个版本，`if: failure()` 确保只在 deploy 失败时触发

参照 [GitHub Actions 文档](https://docs.github.com/en/actions) 和 [Helm 升级文档](https://helm.sh/docs/helm/helm_upgrade/)。

#### 3.5.2 配置 GitHub Secrets

在 GitHub 仓库 Settings → Secrets and variables → Actions 中添加：

| Secret 名称      | 说明                         |
| -------------- | -------------------------- |
| `KUBE_CONFIG`  | kubeconfig 文件的 Base64 编码内容 |
| `GITHUB_TOKEN` | 自动提供，用于推送镜像到 GHCR          |

获取 kubeconfig 的 Base64 编码：

```bash
cat ~/.kube/config | base64 -w 0
```

> ⚠️ **安全提示**：kubeconfig 包含集群访问凭证，务必妥善保管。生产环境建议使用 [AWS IAM Roles](https://docs.aws.com/eks/latest/userguide/iam-roles-for-service-accounts.html) 或 [GCP Workload Identity](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity) 等方案替代长期凭证。

---

## 四、工具使用详解

### 4.1 Kubernetes 核心资源

#### 4.1.1 Deployment

**核心功能（参照 [Deployment 文档](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)）：**

| 功能   | 说明             | 关键字段                          |
| ---- | -------------- | ----------------------------- |
| 副本管理 | 维持指定数量的 Pod 副本 | `spec.replicas`               |
| 滚动更新 | 零停机更新 Pod      | `spec.strategy.rollingUpdate` |
| 回滚   | 回退到历史版本        | `kubectl rollout undo`        |

**滚动更新策略：**

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

| 参数             | 含义                    | 示例值说明                  |
| -------------- | --------------------- | ---------------------- |
| maxSurge       | 更新时允许超出期望副本数的最大 Pod 数 | 1 表示最多多出 1 个 Pod       |
| maxUnavailable | 更新时允许不可用的最大 Pod 数     | 0 表示不允许任何 Pod 不可用（零停机） |

**回滚操作：**

```bash
kubectl rollout history deployment/user-service -n demo
kubectl rollout undo deployment/user-service -n demo
kubectl rollout undo deployment/user-service -n demo --to-revision=2
kubectl rollout status deployment/user-service -n demo
```

#### 4.1.2 Service

**三种类型（参照 [Service 文档](https://kubernetes.io/docs/concepts/services-networking/service/)）：**

| 类型           | 说明                      | 访问范围             |
| ------------ | ----------------------- | ---------------- |
| ClusterIP    | 分配集群内部 IP（默认）           | 仅集群内部            |
| NodePort     | 在每个节点上开放端口（30000-32767） | 集群外部通过节点 IP:Port |
| LoadBalancer | 创建外部负载均衡器（云环境）          | 互联网（需云平台支持）      |

**Service 发现机制：**

```bash
kubectl exec -it deploy/api-gateway -n demo -- nslookup user-service.demo.svc.cluster.local
```

K8s 内部 DNS 格式为 `<service-name>.<namespace>.svc.cluster.local`，同 Namespace 下可直接使用服务名访问。

#### 4.1.3 Ingress

**核心功能（参照 [Ingress 文档](https://kubernetes.io/docs/concepts/services-networking/ingress/)）：**

| 功能     | 说明               | 关键字段                   |
| ------ | ---------------- | ---------------------- |
| 路由规则   | 基于 HTTP 路径/主机名路由 | `spec.rules`           |
| TLS 配置 | HTTPS 终止         | `spec.tls`             |
| 注解     | 控制器特定配置          | `metadata.annotations` |

**常用 Ingress 注解（NGINX）：**

| 注解                                              | 说明           | 文档                                                                                                            |
| ----------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| `nginx.ingress.kubernetes.io/rewrite-target`    | 路径重写         | [Rewrite 文档](https://kubernetes.github.io/ingress-nginx/examples/rewrite/)                                    |
| `nginx.ingress.kubernetes.io/ssl-redirect`      | 强制 HTTPS 重定向 | [SSL 文档](https://kubernetes.github.io/ingress-nginx/user-guide/tls/)                                          |
| `nginx.ingress.kubernetes.io/proxy-body-size`   | 请求体大小限制      | [注解文档](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/)                |
| `nginx.ingress.kubernetes.io/cors-allow-origin` | CORS 配置      | [CORS 文档](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/#enable-cors) |

#### 4.1.4 ConfigMap 和 Secret

**ConfigMap 用法（参照 [ConfigMap 文档](https://kubernetes.io/docs/concepts/configuration/configmap/)）：**

| 使用方式   | 说明                       | 示例                          |
| ------ | ------------------------ | --------------------------- |
| 环境变量   | 将 ConfigMap 中的键值对注入为环境变量 | `envFrom.configMapRef`      |
| 单个环境变量 | 引用 ConfigMap 中的特定键       | `valueFrom.configMapKeyRef` |
| 挂载为文件  | 将 ConfigMap 挂载为 Volume   | `volumes.configMap`         |

**Secret 用法（参照 [Secret 文档](https://kubernetes.io/docs/concepts/configuration/secret/)）：**

| 类型                             | 说明        | 使用场景        |
| ------------------------------ | --------- | ----------- |
| Opaque                         | 通用 Secret | 密码、密钥       |
| kubernetes.io/tls              | TLS 证书    | Ingress TLS |
| kubernetes.io/dockerconfigjson | 镜像拉取凭证    | 私有镜像仓库      |
| kubernetes.io/basic-auth       | 基本认证      | 用户名密码       |

> ⚠️ **Secret 安全建议**：启用 [etcd 静态加密](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)，配置 [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) 限制 Secret 访问，使用 [External Secrets Operator](https://external-secrets.io/) 对接外部密钥管理系统。

#### 4.1.5 PersistentVolume 和 PersistentVolumeClaim

**核心概念（参照 [PV/PVC 文档](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)）：**

| 概念                          | 说明                                            |
| --------------------------- | --------------------------------------------- |
| PersistentVolume (PV)       | 集群级存储资源，由管理员配置或动态创建                           |
| PersistentVolumeClaim (PVC) | 用户对存储的请求                                      |
| StorageClass                | 存储类，定义动态供给方式                                  |
| accessModes                 | 访问模式：ReadWriteOnce、ReadOnlyMany、ReadWriteMany |

**动态供给示例：**

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
provisioner: rancher.io/local-path
parameters:
  path: /data
reclaimPolicy: Delete
volumeBindingMode: Immediate
```

> ⚠️ **reclaimPolicy**：`Delete` 表示删除 PVC 时同时删除 PV 和数据，`Retain` 表示保留数据。生产数据库建议使用 `Retain`。

#### 4.1.6 Namespace

**核心功能（参照 [Namespace 文档](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)）：**

| 功能   | 说明                                  |
| ---- | ----------------------------------- |
| 资源隔离 | 同名资源可存在于不同 Namespace                |
| 权限控制 | 配合 RBAC 限制用户访问范围                    |
| 资源配额 | 使用 ResourceQuota 限制 Namespace 资源使用  |
| 网络策略 | 使用 NetworkPolicy 控制 Namespace 间网络访问 |

**常用命令：**

```bash
kubectl get namespaces
kubectl config set-context --current --namespace=demo
kubectl get resourcequota -n demo
```

### 4.2 Helm 详解

#### 4.2.1 Helm 命令

**核心命令（参照 [Helm 命令文档](https://helm.sh/docs/helm/)）：**

| 命令                 | 说明            | 示例                                   |
| ------------------ | ------------- | ------------------------------------ |
| `helm install`     | 安装 Chart      | `helm install myapp ./chart -n demo` |
| `helm upgrade`     | 升级 Release    | `helm upgrade myapp ./chart -n demo` |
| `helm rollback`    | 回滚 Release    | `helm rollback myapp 1 -n demo`      |
| `helm uninstall`   | 卸载 Release    | `helm uninstall myapp -n demo`       |
| `helm list`        | 列出 Release    | `helm list -n demo`                  |
| `helm status`      | 查看 Release 状态 | `helm status myapp -n demo`          |
| `helm history`     | 查看 Release 历史 | `helm history myapp -n demo`         |
| `helm template`    | 本地渲染模板        | `helm template myapp ./chart`        |
| `helm lint`        | 检查 Chart 问题   | `helm lint ./chart`                  |
| `helm show values` | 查看 Chart 默认值  | `helm show values ./chart`           |

#### 4.2.2 模板语法

**常用模板函数和对象（参照 [Helm 模板文档](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/)）：**

| 语法                                      | 说明                 | 示例                                      |
| --------------------------------------- | ------------------ | --------------------------------------- |
| `{{ .Values.xxx }}`                     | 引用 values.yaml 中的值 | `{{ .Values.apiGateway.replicaCount }}` |
| `{{ .Release.Name }}`                   | Release 名称         | `{{ .Release.Name }}`                   |
| `{{ .Release.Namespace }}`              | Release 命名空间       | `{{ .Release.Namespace }}`              |
| `{{ .Chart.Name }}`                     | Chart 名称           | `{{ .Chart.Name }}`                     |
| `{{ .Chart.Version }}`                  | Chart 版本           | `{{ .Chart.Version }}`                  |
| `{{ .Values.xxx \| quote }}`            | 将值用双引号包裹           | `"value"`                               |
| `{{ .Values.xxx \| toYaml }}`           | 转为 YAML 格式         | 用于嵌套结构                                  |
| `{{ toYaml .Values.xxx \| nindent 4 }}` | 转 YAML 并缩进 4 空格    | 常用于 resources、annotations               |
| `{{ include "template.name" . }}`       | 引用命名模板             | 复用模板片段                                  |

**内置对象（参照 [Helm 内置对象文档](https://helm.sh/docs/chart_template_guide/builtin_objects/)）：**

| 对象              | 说明                                               |
| --------------- | ------------------------------------------------ |
| `.Release`      | Release 信息（Name、Namespace、IsInstall、IsUpgrade 等） |
| `.Values`       | values.yaml 中的值                                  |
| `.Chart`        | Chart.yaml 中的元数据                                 |
| `.Files`        | Chart 中的文件（不含模板）                                 |
| `.Capabilities` | K8s 集群能力信息                                       |

#### 4.2.3 条件和循环

**条件渲染：**

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
# ...
{{- end }}
```

**if/else：**

```yaml
{{- if eq .Values.global.environment "production" }}
  replicas: {{ .Values.apiGateway.replicaCount }}
{{- else }}
  replicas: 1
{{- end }}
```

**range 循环：**

```yaml
{{- range $service, $config := .Values }}
{{- if and (kindIs "map" $config) (hasKey $config "image") }}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ $service }}
# ...
{{- end }}
{{- end }}
```

**with 作用域：**

```yaml
{{- with .Values.apiGateway.resources }}
resources:
  {{- toYaml . | nindent 12 }}
{{- end }}
```

> ⚠️ **注意**：在 `with` 块中，`.` 的作用域变为 `with` 的参数，无法直接访问根上下文。需要使用 `$` 访问根上下文，如 `$.Values`。

参照 [Helm 流控制文档](https://helm.sh/docs/chart_template_guide/control_structures/)。

#### 4.2.4 子 Chart（依赖管理）

**在 Chart.yaml 中声明依赖：**

```yaml
dependencies:
  - name: postgresql
    version: "16.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
    alias: postgresql
```

**子 Chart 的值覆盖：**

在父 Chart 的 `values.yaml` 中，以子 Chart 名称作为顶层键：

```yaml
postgresql:
  enabled: true
  auth:
    postgresPassword: "postgrespwd"
  primary:
    persistence:
      size: 1Gi
```

**依赖管理命令：**

```bash
helm dependency update ./microservice-demo
helm dependency build ./microservice-demo
helm dependency list ./microservice-demo
```

参照 [Helm 依赖管理文档](https://helm.sh/docs/topics/charts/#chart-dependencies)。

#### 4.2.5 ⚠️ Helm 4.x 与 3.x 的关键差异

| 对比项                   | Helm 3.x              | Helm 4.x      |
| --------------------- | --------------------- | ------------- |
| Chart.yaml apiVersion | 支持 v1 和 v2            | 仅支持 v2        |
| 存储后端                  | Secrets（默认）           | Secrets + 自定义 |
| Go 模板引擎               | text/template         | ⚠️ 可能引入新模板函数  |
| 删除策略                  | `helm uninstall` 保留历史 | ⚠️ 行为可能变更     |
| OCI 支持                | 实验性                   | 正式支持          |

参照 [Helm 4.x 迁移指南](https://helm.sh/docs/topics/v4-migration/)。

### 4.3 kubectl 常用命令

**资源操作（参照 [kubectl 文档](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)）：**

| 类别  | 命令                                                        | 说明     |
| --- | --------------------------------------------------------- | ------ |
| 查看  | `kubectl get pods -n demo`                                | 列出 Pod |
| 查看  | `kubectl describe pod <name> -n demo`                     | 查看详情   |
| 查看  | `kubectl logs <pod-name> -n demo`                         | 查看日志   |
| 查看  | `kubectl logs -f <pod-name> -n demo`                      | 实时跟踪日志 |
| 操作  | `kubectl apply -f file.yaml`                              | 应用配置   |
| 操作  | `kubectl delete -f file.yaml`                             | 删除资源   |
| 操作  | `kubectl scale deployment <name> --replicas=3 -n demo`    | 扩缩副本   |
| 调试  | `kubectl exec -it <pod-name> -n demo -- sh`               | 进入容器   |
| 调试  | `kubectl port-forward svc/user-service 8081:8081 -n demo` | 端口转发   |
| 部署  | `kubectl rollout status deployment/<name> -n demo`        | 查看部署状态 |
| 部署  | `kubectl rollout undo deployment/<name> -n demo`          | 回滚部署   |
| 部署  | `kubectl rollout history deployment/<name> -n demo`       | 查看部署历史 |

---

## 五、运行与验证

### 5.1 验证集群状态

```bash
kubectl get nodes
kubectl get namespaces
```

### 5.2 验证 Helm 部署

```bash
helm list -n demo
helm status microservice-demo -n demo
```

### 5.3 验证 Pod 状态

```bash
kubectl get pods -n demo
kubectl get pods -n demo -o wide
```

预期输出：

```
NAME                            READY   STATUS    RESTARTS   AGE
api-gateway-xxxxxxxxxx-xxxxx    1/1     Running   0          2m
api-gateway-xxxxxxxxxx-xxxxx    1/1     Running   0          2m
user-service-xxxxxxxxxx-xxxxx   1/1     Running   0          2m
user-service-xxxxxxxxxx-xxxxx   1/1     Running   0          2m
order-service-xxxxxxxxxx-xxxxx  1/1     Running   0          2m
order-service-xxxxxxxxxx-xxxxx  1/1     Running   0          2m
```

### 5.4 验证 Service

```bash
kubectl get svc -n demo
```

### 5.5 验证 Ingress

```bash
kubectl get ingress -n demo
```

### 5.6 功能验证清单

| 序号  | 验证项          | 操作方式                                                                                          | 预期结果                                |
| --- | ------------ | --------------------------------------------------------------------------------------------- | ----------------------------------- |
| 1   | 集群就绪         | `kubectl get nodes`                                                                           | 所有节点 STATUS 为 Ready                 |
| 2   | Pod 运行       | `kubectl get pods -n demo`                                                                    | 所有 Pod STATUS 为 Running，READY 为 1/1 |
| 3   | Service 可达   | `kubectl port-forward svc/api-gateway 8080:8080 -n demo`                                      | 本地可访问 8080 端口                       |
| 4   | Ingress 路由   | `curl http://localhost/api/users/`                                                            | 请求正确路由到 user-service                |
| 5   | ConfigMap 注入 | `kubectl exec -it deploy/api-gateway -n demo -- env \| grep LOG_LEVEL`                        | 输出 `LOG_LEVEL=info`                 |
| 6   | 滚动更新         | `helm upgrade microservice-demo ./microservice-demo -n demo --set apiGateway.image.tag=1.1.0` | Pod 逐步替换，无停机                        |
| 7   | 回滚           | `helm rollback microservice-demo 1 -n demo`                                                   | 恢复到版本 1                             |
| 8   | 扩缩容          | `kubectl scale deployment user-service --replicas=3 -n demo`                                  | Pod 数量变为 3                          |

### 5.7 滚动更新验证

```bash
helm upgrade microservice-demo ./microservice-demo \
  -n demo \
  --set apiGateway.image.tag=1.1.0 \
  --set userService.image.tag=1.1.0 \
  --set orderService.image.tag=1.1.0

kubectl rollout status deployment/api-gateway -n demo
kubectl rollout status deployment/user-service -n demo
kubectl rollout status deployment/order-service -n demo
```

### 5.8 回滚验证

```bash
helm history microservice-demo -n demo
helm rollback microservice-demo 1 -n demo
helm status microservice-demo -n demo
```

### 5.9 清理资源

```bash
helm uninstall microservice-demo -n demo
kubectl delete namespace demo
kind delete cluster --name microservice-demo
```

---

## 六、常见问题

### Q1: Pod 一直处于 Pending 状态

**原因**：资源不足或 PVC 未绑定。

**排查步骤**：

```bash
kubectl describe pod <pod-name> -n demo
```

查看 Events 部分，常见原因：

- 节点资源不足：调整 `resources.requests` 或增加节点
- PVC 未绑定：检查 PV 是否可用，StorageClass 是否正确
- 节点选择器不匹配：检查 `nodeSelector` 和 `affinity` 配置

### Q2: Pod 一直处于 CrashLoopBackOff 状态

**原因**：容器启动后立即退出。

**排查步骤**：

```bash
kubectl logs <pod-name> -n demo
kubectl logs <pod-name> -n demo --previous
```

常见原因：

- 应用启动失败：检查日志中的错误信息
- 健康检查失败：调整 `livenessProbe` 的 `initialDelaySeconds`
- 环境变量缺失：检查 ConfigMap 和 Secret 是否正确注入

### Q3: Service 无法访问 Pod

**原因**：标签选择器不匹配。

**排查步骤**：

```bash
kubectl get endpoints <service-name> -n demo
```

如果 Endpoints 为 `<none>`，说明 Service 的 `selector` 与 Pod 的 `labels` 不匹配。检查两边的标签是否一致。

### Q4: Ingress 返回 502/503

**原因**：后端 Service 不可达或 Pod 未就绪。

**排查步骤**：

1. 检查 Service 是否有 Endpoints：`kubectl get endpoints -n demo`
2. 检查 Pod 是否通过 readinessProbe：`kubectl describe pod <name> -n demo`
3. 检查 Ingress Controller 日志：`kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx`

### Q5: Helm 升级后 Pod 未更新

**原因**：Deployment 模板未变化，K8s 不会触发滚动更新。

**解决方案**：在 Deployment 注解中添加 `checksum/config`，ConfigMap 变化时自动触发更新：

```yaml
annotations:
  checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```

### Q6: ⚠️ Helm 3.x 命令在 4.x 中报错

**原因**：Helm 4.x 有破坏性变更。

**常见问题**：

- Chart.yaml 中 `apiVersion: v1` 不再支持，必须使用 `v2`
- 部分命令参数变更

参照 [Helm 4.x 迁移指南](https://helm.sh/docs/topics/v4-migration/)。

### Q7: kubectl 连接集群超时

**原因**：kubeconfig 配置错误或集群不可达。

**排查步骤**：

```bash
kubectl cluster-info
kubectl config view
```

确认 kubeconfig 中的 server 地址和证书正确。

### Q8: kind 集群创建失败

**原因**：Docker 未运行或端口冲突。

**解决方案**：

1. 确保 Docker Desktop 正在运行
2. 检查 80/443 端口是否被占用：`netstat -ano | findstr :80`
3. 尝试删除旧集群重建：`kind delete cluster --name microservice-demo`

---

## 七、学习要点总结

| 技术点              | 本案例中的使用                 | 关键收获                                                                 |
| ---------------- | ----------------------- | -------------------------------------------------------------------- |
| Kubernetes 1.35+ | 集群搭建、资源清单编写、服务部署        | 核心资源类型（Deployment/Service/Ingress/PV/PVC/ConfigMap/Secret/Namespace） |
| Helm 4.x         | Chart 编写、模板语法、依赖管理、部署管理 | ⚠️ Helm 4.x 破坏性变更、模板函数、条件循环、子 Chart                                  |
| kubectl          | 集群管理、资源操作、调试排障          | 常用命令、rollout 管理、日志查看                                                 |
| GitHub Actions   | CI/CD 流水线、镜像构建、自动部署     | matrix 构建、Helm 部署、自动回滚                                               |
| Ingress          | HTTP 路由、TLS 配置          | 路径重写、注解配置、cert-manager 集成                                            |
| 滚动更新与回滚          | 零停机部署、版本回退              | maxSurge/maxUnavailable 策略、helm rollback                             |

**核心学习路径**：

```
集群搭建 → 资源清单编写 → Service网络 → Ingress路由 → Helm Chart → CI/CD流水线 → 滚动更新与回滚
```

**版本注意事项**：

- ⚠️ Helm 4.x 与 3.x 有破坏性变更，Chart.yaml 必须使用 apiVersion v2
- ⚠️ Kubernetes API 版本迭代频繁，使用前确认 API 是否仍可用（如 `autoscaling/v2beta2` 已移除）
- ⚠️ Secret 的 Base64 编码不是加密，生产环境必须启用 etcd 加密
- ⚠️ kind 的 `extraPortMappings` 配置可能因 kind 版本不同而变化

---

[← 返回导航](../README.md)
