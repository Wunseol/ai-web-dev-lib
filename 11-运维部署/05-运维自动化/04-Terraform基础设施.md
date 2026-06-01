# Terraform基础设施

> **基础设施即代码(IaC)**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Terraform官网](https://www.terraform.io/)
> **时效性标注**：Terraform 1.14 (2026年4月)

Terraform是基础设施即代码(IaC)工具，用于安全高效地构建、更改和版本化基础设施。

---

## 一、是什么

Terraform是HashiCorp公司开发的开源基础设施即代码工具，使用声明式配置文件管理基础设施资源。支持多云平台，实现基础设施的版本控制和自动化管理。

### 应用场景

| 场景 | 说明 |
|------|------|
| 多云部署 | AWS、Azure、GCP等 |
| 基础设施管理 | 服务器、网络、存储 |
| 环境复制 | 快速创建相同环境 |
| 资源编排 | 复杂资源依赖管理 |
| GitOps | 基础设施版本控制 |
| 合规审计 | 变更追踪和审计 |

### 核心优势

| 优势 | 说明 |
|------|------|
| 多云支持 | 统一语法管理多云资源 |
| 声明式配置 | 描述期望状态而非步骤 |
| 执行计划 | 变更前预览影响 |
| 资源图 | 自动处理依赖关系 |
| 状态管理 | 跟踪资源状态 |
| 模块化 | 可复用配置组件 |

---

## 二、核心内容

### 2.1 安装方法

#### Windows安装

```powershell
# 方式一：使用Chocolatey
choco install terraform

# 方式二：使用winget
winget install HashiCorp.Terraform

# 方式三：手动安装
# 1. 下载：https://www.terraform.io/downloads
# 2. 解压到PATH目录
# 3. 验证安装
terraform version
```

#### macOS安装

```bash
# 方式一：使用Homebrew
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# 方式二：使用MacPorts
sudo port install terraform

# 验证安装
terraform version
```

#### Linux安装

```bash
# Ubuntu/Debian
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

# CentOS/RHEL/Fedora
sudo dnf config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo dnf -y install terraform

# Arch Linux
sudo pacman -S terraform

# 验证安装
terraform version
```

### 2.2 核心概念

| 概念 | 说明 |
|------|------|
| Provider | 云服务提供商插件 |
| Resource | 基础设施资源 |
| Data Source | 查询已有资源 |
| Variable | 输入变量 |
| Output | 输出值 |
| Module | 可复用配置模块 |
| State | 资源状态文件 |
| Workspace | 状态隔离环境 |

### 2.3 基本工作流

#### 初始化

```bash
# 初始化工作目录
terraform init

# 升级Provider
terraform init -upgrade

# 指定插件目录
terraform init -plugin-dir=/path/to/plugins
```

#### 计划

```bash
# 生成执行计划
terraform plan

# 保存计划到文件
terraform plan -out=tfplan

# 针对特定目标
terraform plan -target=aws_instance.web

# 销毁计划
terraform plan -destroy
```

#### 应用

```bash
# 应用变更
terraform apply

# 应用保存的计划
terraform apply tfplan

# 自动批准
terraform apply -auto-approve

# 并行度控制
terraform apply -parallelism=5
```

#### 销毁

```bash
# 销毁所有资源
terraform destroy

# 自动批准
terraform destroy -auto-approve

# 针对特定资源
terraform destroy -target=aws_instance.web
```

### 2.4 HCL语法

Terraform使用HCL（HashiCorp Configuration Language）语法。

#### 基本结构

```hcl
# Provider配置
terraform {
  required_version = ">= 1.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

# 资源定义
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  
  tags = {
    Name = "WebServer"
  }
}

# 数据源
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*"]
  }
}

# 变量定义
variable "instance_type" {
  description = "EC2实例类型"
  type        = string
  default     = "t3.micro"
}

# 输出定义
output "instance_ip" {
  description = "实例公网IP"
  value       = aws_instance.web.public_ip
}
```

#### 变量类型

```hcl
# 字符串
variable "name" {
  type    = string
  default = "hello"
}

# 数字
variable "port" {
  type    = number
  default = 8080
}

# 布尔值
variable "enabled" {
  type    = bool
  default = true
}

# 列表
variable "availability_zones" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b"]
}

# 映射
variable "tags" {
  type = map(string)
  default = {
    Environment = "dev"
    Project     = "myapp"
  }
}

# 对象
variable "config" {
  type = object({
    name = string
    port = number
  })
  default = {
    name = "app"
    port = 8080
  }
}
```

#### 表达式

```hcl
# 条件表达式
instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"

# for表达式
availability_zones = [for az in var.zones : "${var.region}${az}"]

# splat表达式
instance_ids = aws_instance.web[*].id

# 动态块
resource "aws_security_group" "web" {
  dynamic "ingress" {
    for_each = var.ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

### 2.5 多云支持

#### AWS Provider

```hcl
provider "aws" {
  region = "us-east-1"
  
  default_tags {
    tags = {
      Environment = "production"
      ManagedBy   = "terraform"
    }
  }
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.public.id
}
```

#### Azure Provider

```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "main" {
  name     = "myResourceGroup"
  location = "East US"
}

resource "azurerm_virtual_machine" "web" {
  name                  = "web-vm"
  location              = azurerm_resource_group.main.location
  resource_group_name   = azurerm_resource_group.main.name
  network_interface_ids = [azurerm_network_interface.main.id]
  vm_size               = "Standard_DS1-v2"
}
```

#### GCP Provider

```hcl
provider "google" {
  project = "my-project-id"
  region  = "us-central1"
}

resource "google_compute_instance" "web" {
  name         = "web-server"
  machine_type = "e2-medium"
  zone         = "us-central1-a"
  
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }
  
  network_interface {
    network = "default"
  }
}
```

#### 阿里云 Provider

```hcl
provider "alicloud" {
  region = "cn-hangzhou"
}

resource "alicloud_instance" "web" {
  image_id        = "ubuntu_22-04-x64-20G_alibase_20230208.vhd"
  instance_type   = "ecs.n4.small"
  security_groups = [alicloud_security_group.default.id]
}
```

### 2.6 模块

#### 模块结构

```
modules/
└── vpc/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── README.md
```

#### 模块定义

```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block = var.cidr_block
  
  tags = {
    Name = var.name
  }
}

# modules/vpc/variables.tf
variable "cidr_block" {
  type = string
}

variable "name" {
  type = string
}

# modules/vpc/outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}
```

#### 使用模块

```hcl
module "vpc" {
  source     = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
  name       = "main-vpc"
}

resource "aws_subnet" "public" {
  vpc_id = module.vpc.vpc_id
  cidr_block = "10.0.1.0/24"
}
```

### 2.7 状态管理

#### 本地状态

```hcl
# terraform.tfstate 默认本地存储
terraform {
  # 状态文件：terraform.tfstate
  # 备份文件：terraform.tfstate.backup
}
```

#### 远程状态

```hcl
# S3后端
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

# Terraform Cloud
terraform {
  cloud {
    organization = "my-org"
    workspaces {
      name = "my-workspace"
    }
  }
}
```

#### 状态命令

```bash
# 查看状态
terraform state list

# 查看特定资源
terraform state show aws_instance.web

# 移动资源
terraform state mv aws_instance.web aws_instance.server

# 删除资源状态
terraform state rm aws_instance.web

# 导入现有资源
terraform import aws_instance.web i-1234567890abcdef0
```

### 2.8 Workspace

```bash
# 创建工作空间
terraform workspace new dev

# 列出工作空间
terraform workspace list

# 切换工作空间
terraform workspace select prod

# 删除工作空间
terraform workspace delete dev
```

```hcl
# 使用工作空间区分环境
resource "aws_instance" "web" {
  count         = terraform.workspace == "prod" ? 3 : 1
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = terraform.workspace == "prod" ? "t3.large" : "t3.micro"
  
  tags = {
    Environment = terraform.workspace
  }
}
```

---

## 三、学习路径

```
基础安装 → HCL语法 → Provider使用 → 资源管理 → 模块化 → 状态管理 → 多云实践
```

### 3.1 基础安装

**学习内容**：
- 各平台安装方法
- 基本命令使用
- 工作目录结构

**实践项目**：安装并初始化Terraform

### 3.2 HCL语法

**学习内容**：
- 语法结构
- 变量和输出
- 表达式

**实践项目**：编写基础配置文件

### 3.3 Provider使用

**学习内容**：
- Provider配置
- 多云Provider
- 认证方式

**实践项目**：配置AWS/Azure Provider

### 3.4 资源管理

**学习内容**：
- 资源定义
- 依赖关系
- 数据源

**实践项目**：创建云资源

### 3.5 模块化

**学习内容**：
- 模块结构
- 模块复用
- 模块版本

**实践项目**：封装可复用模块

### 3.6 状态管理

**学习内容**：
- 状态存储
- 远程后端
- 状态锁定

**实践项目**：配置远程状态存储

---

## 四、学习资源

- [Terraform官网](https://www.terraform.io/)
- [Terraform官方文档](https://developer.hashicorp.com/terraform/docs)
- [Terraform Registry](https://registry.terraform.io/)
- [Terraform最佳实践](https://www.terraform-best-practices.com/)
- [Terraform中文指南](https://lonegunmanb.github.io/introduction-terraform/)


---

[← 上一篇](./03-Ubuntu系统管理.md) | [返回目录](../README.md) | [下一篇 →](./05-Ansible自动化.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
