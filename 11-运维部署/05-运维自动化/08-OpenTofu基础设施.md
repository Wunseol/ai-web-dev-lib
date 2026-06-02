# OpenTofu基础设施

> **OpenTofu基础设施**：Terraform开源替代，基础设施即代码

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[OpenTofu](https://opentofu.org/)

---

## 一、OpenTofu是什么

### 1.1 定义

OpenTofu是Terraform的开源替代项目，由Linux基金会托管，是Terraform社区在HashiCorp更改许可（BSL）后的官方分支。最新版本OpenTofu 1.9+完全兼容Terraform的HCL语法和Provider生态，保持100%开源（MPL 2.0），是基础设施即代码（IaC）领域的开源首选方案。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 开源许可 | MPL 2.0，完全开源可商用 |
| Terraform兼容 | HCL语法和Provider完全兼容 |
| 社区治理 | Linux基金会，社区驱动 |
| Provider生态 | 复用Terraform Registry全部Provider |
| State管理 | 兼容Terraform状态文件 |
| 模块化 | 兼容Terraform模块 |
| 加密State | 原生支持状态文件加密 |
| 测试框架 | 内置基础设施测试 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 多云部署 | AWS/Azure/GCP/阿里云统一管理 |
| 基础设施管理 | 服务器/网络/存储声明式管理 |
| 环境复制 | 快速创建一致的dev/staging/prod |
| GitOps | 基础设施版本控制和审计 |
| 合规审计 | 变更追踪和审批流程 |
| 开源合规 | 避免BSL许可限制 |

---

## 二、核心概念

### 2.1 HCL语言

OpenTofu使用HCL（HashiCorp Configuration Language）作为配置语言，与Terraform完全兼容。HCL兼具JSON的机器可读性和人类可读性，支持变量、条件、循环等编程特性。

| 概念 | 说明 |
|------|------|
| Provider | 云服务提供商插件 |
| Resource | 基础设施资源定义 |
| Data Source | 查询已有资源 |
| Variable | 输入变量 |
| Output | 输出值 |
| Module | 可复用配置模块 |
| State | 资源状态文件 |
| Locals | 局部值计算 |

### 2.2 Provider

Provider是OpenTofu与云服务交互的插件，每个Provider封装了特定云平台的API。OpenTofu完全复用Terraform Registry的Provider生态，支持数千种Provider。

| Provider | 说明 |
|----------|------|
| aws | Amazon Web Services |
| azurerm | Microsoft Azure |
| google | Google Cloud Platform |
| alicloud | 阿里云 |
| kubernetes | Kubernetes |
| helm | Helm Chart |
| docker | Docker |
| github | GitHub |

### 2.3 State管理

State文件记录了基础设施的当前状态，OpenTofu通过对比期望配置和实际状态来决定需要执行的操作。

| 存储方式 | 说明 | 适用场景 |
|----------|------|----------|
| 本地文件 | terraform.tfstate | 个人开发 |
| S3后端 | AWS S3 + DynamoDB锁 | 团队协作 |
| OSS后端 | 阿里云OSS + TableStore锁 | 国内团队 |
| HTTP后端 | 自定义HTTP端点 | 企业定制 |
| PG后端 | PostgreSQL数据库 | 企业级 |

### 2.4 模块化

模块是可复用的OpenTofu配置包，支持输入变量和输出值，便于组织和管理复杂基础设施。

```
modules/
├── vpc/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── versions.tf
├── ecs/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── rds/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

### 2.5 计划与应用

OpenTofu采用两步执行模式：plan（计划）生成变更预览，apply（应用）执行实际变更。这确保了变更的可预测性和安全性。

| 命令 | 说明 |
|------|------|
| tofu plan | 生成执行计划，预览变更 |
| tofu apply | 执行变更，创建/修改/删除资源 |
| tofu plan -destroy | 预览销毁计划 |
| tofu apply -auto-approve | 跳过确认直接执行 |

---

## 三、安装与使用

### 3.1 安装OpenTofu

```bash
# macOS
brew install opentofu

# Ubuntu/Debian
sudo apt-get install -y lsb-release gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://get.opentofu.org/opentofu.gpg | sudo tee /etc/apt/keyrings/opentofu.gpg >/dev/null
curl -fsSL https://packages.opentofu.org/opentofu/tofu/gpgkey | sudo gpg --dearmor -o /etc/apt/keyrings/opentofu.gpg >/dev/null
sudo chmod a+r /etc/apt/keyrings/opentofu.gpg
echo "deb [signed-by=/etc/apt/keyrings/opentofu.gpg] https://packages.opentofu.org/opentofu/tofu/any/ any main" | sudo tee /etc/apt/sources.list.d/opentofu.list
sudo apt-get update && sudo apt-get install -y tofu

# Windows
winget install OpenTofu.Tofu

# 验证安装
tofu version
```

### 3.2 基本配置

```hcl
terraform {
  required_version = ">= 1.8.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

variable "aws_region" {
  description = "AWS区域"
  type        = string
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2实例类型"
  type        = string
  default     = "t3.micro"
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  subnet_id     = aws_subnet.public.id

  tags = {
    Name = "web-server"
  }
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

output "instance_ip" {
  description = "实例公网IP"
  value       = aws_instance.web.public_ip
}
```

### 3.3 执行工作流

```bash
tofu init

tofu plan

tofu plan -out=tfplan

tofu apply tfplan

tofu destroy
```

### 3.4 远程State配置

```hcl
terraform {
  backend "s3" {
    bucket         = "my-tofu-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "tofu-locks"
  }
}
```

### 3.5 模块使用

```hcl
module "vpc" {
  source     = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
  name       = "main-vpc"
}

module "web_server" {
  source         = "./modules/ec2"
  instance_type  = "t3.micro"
  subnet_id      = module.vpc.public_subnet_id
  ami            = data.aws_ami.ubuntu.id
}
```

### 3.6 加密State（OpenTofu特有）

```hcl
terraform {
  encryption {
    key_provider "pbkdf2" "mykey" {
      passphrase = var.encryption_passphrase
      key_length = 32
      iterations = 600000
      salt_length = 32
      hash_algorithm = "sha256"
    }

    method "aes_gcm" "mymethod" {
      keys = key_provider.pbkdf2.mykey
    }

    state {
      method = method.aes_gcm.mymethod
      enforced = true
    }

    plan {
      method = method.aes_gcm.mymethod
      enforced = true
    }
  }
}
```

### 3.7 环境变量管理

```bash
export TF_VAR_aws_region="us-west-2"
export TF_VAR_instance_type="t3.small"
export AWS_ACCESS_KEY_ID="your_access_key"
export AWS_SECRET_ACCESS_KEY="your_secret_key"

tofu plan
```

### 3.8 Workspace管理

```bash
tofu workspace new dev
tofu workspace new staging
tofu workspace new prod

tofu workspace list
tofu workspace select prod

tofu plan -var-file="prod.tfvars"
```

---

## 四、与Terraform对比

| 维度 | OpenTofu | Terraform |
|------|----------|-----------|
| 许可证 | MPL 2.0（开源） | BSL 1.1（源码可用） |
| 治理 | Linux基金会/社区 | HashiCorp |
| HCL语法 | ✅ 完全兼容 | ✅ |
| Provider生态 | ✅ 复用Terraform Registry | ✅ |
| 状态文件 | ✅ 兼容 | ✅ |
| 加密State | ✅ 原生支持 | ❌ |
| 测试框架 | ✅ 内置 | ✅ (1.6+) |
| CLI命令 | tofu | terraform |
| 商用限制 | 无 | BSL有竞争限制 |
| 社区活跃 | 快速增长 | 成熟稳定 |
| 企业支持 | 社区/第三方 | HashiCorp官方 |
| 迁移成本 | 极低（别名即可） | - |

### 迁移方式

```bash
alias tofu=terraform
```

或使用脚本批量替换：

```bash
find . -name "*.sh" -exec sed -i 's/terraform/tofu/g' {} +
find . -name "*.tf" -exec sed -i 's/terraform/tofu/g' {} +
```

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| 开源合规需求 | OpenTofu | MPL 2.0无商用限制 |
| 新项目启动 | OpenTofu | 开源优先 |
| 现有Terraform项目 | 评估后迁移 | 迁移成本极低 |
| 企业级支持需求 | Terraform Cloud | HashiCorp官方支持 |
| State加密 | OpenTofu | 原生加密支持 |
| 多云管理 | 两者均可 | Provider生态相同 |
| GitOps | OpenTofu + ArgoCD | 开源GitOps全栈 |
| CI/CD集成 | 两者均可 | 命令行兼容 |

---

## 六、学习资源

- [OpenTofu官网](https://opentofu.org/)
- [OpenTofu GitHub](https://github.com/opentofu/opentofu)
- [OpenTofu官方文档](https://opentofu.org/docs/)
- [OpenTofu迁移指南](https://opentofu.org/docs/intro/migration/)
- [Terraform Registry](https://registry.terraform.io/)
- [OpenTofu社区](https://github.com/opentofu/community)

---

[← 上一篇](07-ArgoCD持续交付.md) | [返回目录](../README.md)
