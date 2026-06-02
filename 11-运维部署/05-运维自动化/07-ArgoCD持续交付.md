# ArgoCD持续交付

> **ArgoCD持续交付**：GitOps持续交付工具，Kubernetes原生

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[ArgoCD](https://argo-cd.readthedocs.io/)

---

## 一、ArgoCD是什么

### 1.1 定义

ArgoCD是Kubernetes原生的GitOps持续交付工具，以声明式方式管理Kubernetes应用部署。最新版本ArgoCD 3.x通过监控Git仓库中的应用定义（YAML/Helm/Kustomize），自动将集群状态同步到期望状态，实现声明式GitOps、自动同步、多集群管理等核心能力，是云原生持续交付的事实标准。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| GitOps | Git作为唯一事实来源 |
| 声明式 | 描述期望状态，自动收敛 |
| 自动同步 | Git变更自动部署到集群 |
| 多集群 | 管理多个Kubernetes集群 |
| RBAC | 细粒度权限控制 |
| UI可视化 | Web界面展示应用状态 |
| 多工具支持 | Helm/Kustomize/Ksonnet/Jsonnet |
| 回滚 | 一键回滚到任意历史版本 |
| SSO集成 | OIDC/SAML/LDAP认证 |
| Webhook | Git变更触发同步 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| Kubernetes持续交付 | Git提交自动部署到K8s |
| 多环境管理 | dev/staging/prod统一管理 |
| 多集群部署 | 跨集群应用分发 |
| GitOps实践 | 基础设施和应用配置版本化 |
| 合规审计 | Git历史即部署审计日志 |
| 微服务部署 | 大规模微服务持续交付 |

---

## 二、核心概念

### 2.1 GitOps

GitOps是将Git仓库作为应用和基础设施定义的唯一事实来源的运维方法论。ArgoCD持续监控Git仓库，当检测到期望状态与集群实际状态不一致时，自动或手动将集群状态同步到Git定义的期望状态。所有变更通过Git提交触发，确保可审计、可回滚。

### 2.2 Application CRD

Application是ArgoCD的核心CRD（Custom Resource Definition），定义了一个Kubernetes应用的部署来源和目标。

| 字段 | 说明 |
|------|------|
| spec.source | Git仓库地址、路径、分支/标签 |
| spec.destination | 目标集群和命名空间 |
| spec.project | 所属ArgoCD项目 |
| spec.syncPolicy | 同步策略（自动/手动） |
| status.sync.status | 同步状态（Synced/OutOfSync） |
| status.health.status | 健康状态（Healthy/Degraded） |

### 2.3 同步策略

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| 手动同步 | 需手动触发同步 | 生产环境 |
| 自动同步 | Git变更自动部署 | 开发/测试环境 |
| 自动自愈 | 集群漂移自动修复 | 严格GitOps |
| Prune | 自动删除多余资源 | 清理废弃资源 |

### 2.4 多集群管理

ArgoCD支持管理多个Kubernetes集群。通过将外部集群的kubeconfig注册到ArgoCD，可以在一个ArgoCD实例中管理所有集群的应用部署，实现集中化的多集群持续交付。

### 2.5 RBAC

ArgoCD提供细粒度的RBAC权限控制，基于Project隔离应用，支持按项目、集群、命名空间、操作类型设置权限。

| 角色 | 权限 |
|------|------|
| admin | 完全管理权限 |
| operator | 同步和回滚权限 |
| viewer | 只读查看权限 |
| developer | 特定项目操作权限 |

---

## 三、安装与使用

### 3.1 安装ArgoCD

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 3.2 获取初始密码

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

### 3.3 访问UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

访问 https://localhost:8080，用户名 `admin`。

### 3.4 CLI安装

```bash
# macOS
brew install argocd

# Linux
curl -sLO https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

# Windows
winget install Argoproj.Argocd
```

### 3.5 CLI登录

```bash
argocd login localhost:8080
```

### 3.6 创建应用（CLI）

```bash
argocd app create guestbook \
  --repo https://github.com/argoproj/argocd-example-apps.git \
  --path guestbook \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default
```

### 3.7 创建应用（YAML）

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
    name: guestbook
    namespace: argocd
spec:
    project: default
    source:
        repoURL: https://github.com/argoproj/argocd-example-apps.git
        targetRevision: HEAD
        path: guestbook
    destination:
        server: https://kubernetes.default.svc
        namespace: default
    syncPolicy:
        automated:
            prune: true
            selfHeal: true
        syncOptions:
            - CreateNamespace=true
```

```bash
kubectl apply -f application.yaml
```

### 3.8 Helm应用部署

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
    name: nginx-ingress
    namespace: argocd
spec:
    project: default
    source:
        repoURL: https://kubernetes.github.io/ingress-nginx
        chart: ingress-nginx
        targetRevision: 4.10.0
        helm:
            values: |
                controller:
                  replicaCount: 2
                  service:
                    type: LoadBalancer
    destination:
        server: https://kubernetes.default.svc
        namespace: ingress-nginx
    syncPolicy:
        automated:
            prune: true
            selfHeal: true
        syncOptions:
            - CreateNamespace=true
```

### 3.9 Kustomize应用部署

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
    name: kustomize-app
    namespace: argocd
spec:
    project: default
    source:
        repoURL: https://github.com/example/kustomize-app.git
        targetRevision: main
        path: overlays/production
        kustomize:
            namePrefix: prod-
    destination:
        server: https://kubernetes.default.svc
        namespace: production
```

### 3.10 多集群注册

```bash
argocd cluster add production-cluster

argocd cluster add staging-cluster
```

### 3.11 同步操作

```bash
argocd app sync guestbook

argocd app sync guestbook --prune

argocd app rollback guestbook

argocd app get guestbook
```

### 3.12 Project管理

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
    name: team-frontend
    namespace: argocd
spec:
    description: Frontend team project
    sourceRepos:
        - "https://github.com/team-frontend/*"
    destinations:
        - namespace: frontend-*
          server: https://kubernetes.default.svc
    clusterResourceWhitelist:
        - group: ""
          kind: Namespace
    roles:
        - name: developer
          policies:
              - p, proj:team-frontend:developer, applications, get, team-frontend/*, allow
              - p, proj:team-frontend:developer, applications, sync, team-frontend/*, allow
```

---

## 四、与Jenkins/GitHub Actions对比

| 维度 | ArgoCD | Jenkins | GitHub Actions |
|------|--------|---------|----------------|
| 定位 | GitOps持续交付 | 通用CI/CD | CI/CD平台 |
| 部署方式 | 声明式GitOps | 脚本式Pipeline | YAML工作流 |
| K8s原生 | ✅ CRD驱动 | ❌ 需插件 | ❌ 需Action |
| 自动同步 | ✅ Git变更自动部署 | ❌ 需手动/触发器 | ❌ 需Workflow |
| 配置漂移检测 | ✅ 自动检测 | ❌ | ❌ |
| 回滚 | ✅ 一键Git回滚 | ⚠️ 需重新部署 | ⚠️ 需重新部署 |
| 多集群 | ✅ 原生支持 | ⚠️ 需配置 | ❌ |
| UI | ✅ 可视化状态 | ✅ Blue Ocean | ✅ |
| 学习曲线 | 中 | 高 | 低 |
| 生态 | K8s生态 | 插件丰富 | Marketplace |
| 适用场景 | K8s GitOps | 通用CI/CD | GitHub项目CI/CD |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| K8s应用持续交付 | ArgoCD | GitOps最佳实践 |
| 多环境管理 | ArgoCD + ApplicationSet | 统一管理dev/staging/prod |
| 多集群部署 | ArgoCD | 集中式多集群管理 |
| 通用CI/CD | Jenkins/GitHub Actions | 构建测试+ArgoCD部署 |
| GitHub项目CI | GitHub Actions + ArgoCD | Actions构建，ArgoCD部署 |
| 配置漂移防护 | ArgoCD自愈模式 | 自动修复集群漂移 |
| 微服务部署 | ArgoCD + Helm/Kustomize | 大规模微服务管理 |
| GitOps合规 | ArgoCD | Git审计即部署审计 |

---

## 六、学习资源

- [ArgoCD官方文档](https://argo-cd.readthedocs.io/)
- [ArgoCD GitHub](https://github.com/argoproj/argo-cd)
- [GitOps原则](https://opengitops.dev/)
- [ArgoCD示例应用](https://github.com/argoproj/argocd-example-apps)
- [ArgoCD ApplicationSet](https://argocd-applicationset.readthedocs.io/)
- [Argo Rollouts](https://argoproj.github.io/rollouts/)

---

[← 上一篇](06-CICD持续集成.md) | [返回目录](../README.md) | [下一篇 →](08-OpenTofu基础设施.md)
