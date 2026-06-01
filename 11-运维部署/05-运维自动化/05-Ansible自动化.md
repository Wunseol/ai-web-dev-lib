# Ansible自动化

> **自动化配置管理**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Ansible官网](https://www.ansible.com/)
> **时效性标注**：Ansible 2.18 (2026年3月)

Ansible是无代理的自动化配置管理工具，用于配置管理、应用部署和任务编排。

---

## 一、是什么

Ansible是Red Hat开发的开源自动化平台，采用无代理（Agentless）架构，通过SSH连接管理节点。使用YAML语法编写Playbook，简单易读，适合配置管理、应用部署、持续交付等场景。

### 核心特点

| 特点 | 说明 |
|------|------|
| 无代理 | 无需在被管理节点安装客户端 |
| 幂等性 | 多次执行结果一致 |
| 声明式 | 描述期望状态 |
| 简单易学 | YAML语法 |
| 模块丰富 | 3000+内置模块 |
| 可扩展 | 自定义模块和插件 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 配置管理 | 服务器配置自动化 |
| 应用部署 | 应用程序部署 |
| 持续交付 | CI/CD流水线 |
| 安全加固 | 批量安全配置 |
| 云编排 | 云资源管理 |
| 网络自动化 | 网络设备配置 |

---

## 二、核心内容

### 2.1 安装方法

#### 控制节点安装

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y ansible

# CentOS/RHEL
sudo yum install -y epel-release
sudo yum install -y ansible

# Fedora
sudo dnf install -y ansible

# macOS
brew install ansible

# 使用pip安装（推荐）
pip install ansible

# 安装特定版本
pip install ansible==2.18.0

# 验证安装
ansible --version
```

#### Windows安装

```powershell
# Windows作为控制节点需要WSL
# 1. 启用WSL
wsl --install

# 2. 在WSL中安装Ansible
sudo apt update
sudo apt install -y ansible
```

### 2.2 核心概念

| 概念 | 说明 |
|------|------|
| Control Node | 控制节点，运行Ansible的机器 |
| Managed Node | 被管理节点，被管理的主机 |
| Inventory | 主机清单 |
| Module | 模块，执行具体任务的单元 |
| Task | 任务，模块的调用 |
| Playbook | 剧本，任务集合 |
| Role | 角色，组织Playbook的方式 |
| Handler | 处理器，响应变化的任务 |
| Variable | 变量，可复用的值 |
| Template | 模板，动态生成配置文件 |

### 2.3 Inventory主机清单

#### 静态Inventory

```ini
# hosts.ini
[webservers]
web1.example.com
web2.example.com ansible_user=admin

[dbservers]
db1.example.com
db2.example.com

[servers:children]
webservers
dbservers

[servers:vars]
ansible_user=root
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

#### YAML格式Inventory

```yaml
# hosts.yml
all:
  children:
    webservers:
      hosts:
        web1.example.com:
        web2.example.com:
          ansible_user: admin
    dbservers:
      hosts:
        db1.example.com:
        db2.example.com:
  vars:
    ansible_user: root
```

#### 动态Inventory

```bash
# AWS动态Inventory
pip install boto3

# 使用插件
# ansible.cfg
[inventory]
enable_plugins = aws_ec2

# aws_ec2.yml
plugin: aws_ec2
regions:
  - us-east-1
filters:
  tag:Environment: production
```

### 2.4 Ad-hoc命令

Ad-hoc命令用于快速执行一次性任务。

```bash
# 基本语法
ansible <pattern> -m <module> -a <args> -i <inventory>

# 测试连接
ansible all -m ping

# 执行命令
ansible all -a "uptime"

# 复制文件
ansible webservers -m copy -a "src=file.txt dest=/tmp/file.txt"

# 安装软件包
ansible all -m apt -a "name=nginx state=present" -b

# 启动服务
ansible webservers -m service -a "name=nginx state=started" -b

# 创建用户
ansible all -m user -a "name=deploy shell=/bin/bash" -b

# 收集信息
ansible all -m setup

# 指定主机
ansible web1.example.com -m ping

# 指定组
ansible webservers -m ping

# 通配符
ansible web* -m ping

# 限制并发
ansible all -m ping -f 10
```

### 2.5 Playbook编写

#### 基本结构

```yaml
# playbook.yml
- name: 部署Web服务器
  hosts: webservers
  become: yes
  vars:
    nginx_port: 80
    doc_root: /var/www/html
  
  tasks:
    - name: 安装Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes
    
    - name: 启动Nginx
      service:
        name: nginx
        state: started
        enabled: yes
    
    - name: 复制配置文件
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: 重启Nginx
    
    - name: 创建文档根目录
      file:
        path: "{{ doc_root }}"
        state: directory
        mode: '0755'
  
  handlers:
    - name: 重启Nginx
      service:
        name: nginx
        state: restarted
```

#### 执行Playbook

```bash
# 执行Playbook
ansible-playbook playbook.yml

# 指定Inventory
ansible-playbook -i hosts.ini playbook.yml

# 检查语法
ansible-playbook --syntax-check playbook.yml

# 模拟执行（Dry-run）
ansible-playbook --check playbook.yml

# 详细输出
ansible-playbook -v playbook.yml

# 限制主机
ansible-playbook --limit web1 playbook.yml

# 指定标签
ansible-playbook --tags install playbook.yml

# 交互式输入变量
ansible-playbook playbook.yml --ask-vault-pass
```

### 2.6 常用模块

#### 包管理模块

```yaml
# apt模块（Debian/Ubuntu）
- name: 安装软件包
  apt:
    name: nginx
    state: present
    update_cache: yes

- name: 安装多个软件包
  apt:
    name:
      - nginx
      - curl
      - wget
    state: present

# yum模块（CentOS/RHEL）
- name: 安装软件包
  yum:
    name: nginx
    state: present

# package模块（跨平台）
- name: 安装软件包
  package:
    name: nginx
    state: present
```

#### 文件管理模块

```yaml
# file模块
- name: 创建目录
  file:
    path: /var/www/html
    state: directory
    mode: '0755'
    owner: www-data
    group: www-data

- name: 创建文件
  file:
    path: /var/www/html/index.html
    state: touch
    mode: '0644'

- name: 删除文件
  file:
    path: /tmp/oldfile
    state: absent

# copy模块
- name: 复制文件
  copy:
    src: files/index.html
    dest: /var/www/html/index.html
    mode: '0644'

- name: 复制内容
  copy:
    content: "Hello World"
    dest: /tmp/hello.txt

# template模块
- name: 部署配置文件
  template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    mode: '0644'
  notify: 重启Nginx
```

#### 服务管理模块

```yaml
# service模块
- name: 启动服务
  service:
    name: nginx
    state: started
    enabled: yes

- name: 停止服务
  service:
    name: nginx
    state: stopped

- name: 重启服务
  service:
    name: nginx
    state: restarted

- name: 重载服务
  service:
    name: nginx
    state: reloaded

# systemd模块
- name: 启动服务
  systemd:
    name: nginx
    state: started
    enabled: yes
    daemon_reload: yes
```

#### 命令执行模块

```yaml
# command模块（无shell）
- name: 执行命令
  command: ls -la /tmp
  register: result

- name: 显示结果
  debug:
    var: result.stdout

# shell模块
- name: 执行Shell命令
  shell: |
    echo "Hello" > /tmp/hello.txt
    cat /tmp/hello.txt
  args:
    chdir: /tmp

- name: 使用管道
  shell: cat /var/log/syslog | grep error
  register: errors

# script模块
- name: 执行脚本
  script: scripts/setup.sh

# raw模块（无Python）
- name: 原始命令
  raw: echo "Hello"
```

#### 用户管理模块

```yaml
# user模块
- name: 创建用户
  user:
    name: deploy
    shell: /bin/bash
    groups: sudo
    append: yes
    password: "{{ 'password' | password_hash('sha512') }}"

- name: 创建用户并设置SSH密钥
  user:
    name: deploy
    shell: /bin/bash
    generate_ssh_key: yes
    ssh_key_bits: 2048

- name: 删除用户
  user:
    name: olduser
    state: absent
    remove: yes

# authorized_key模块
- name: 添加SSH公钥
  authorized_key:
    user: deploy
    key: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
    state: present
```

### 2.7 变量与模板

#### 变量定义

```yaml
# playbook中定义
- name: 使用变量
  hosts: webservers
  vars:
    app_name: myapp
    app_port: 8080

# 变量文件
# vars/main.yml
app_name: myapp
app_port: 8080
db_host: localhost

# 引用变量文件
- name: 使用变量文件
  hosts: webservers
  vars_files:
    - vars/main.yml

# Inventory变量
# host_vars/web1.yml
app_port: 8080

# group_vars/webservers.yml
nginx_port: 80

# 命令行变量
ansible-playbook playbook.yml -e "app_port=9090"
```

#### Jinja2模板

```jinja2
{# templates/nginx.conf.j2 #}
user www-data;
worker_processes {{ ansible_processor_vcpus }};

events {
    worker_connections 1024;
}

http {
    server {
        listen {{ nginx_port }};
        server_name {{ ansible_hostname }};
        
        location / {
            root {{ doc_root }};
            index index.html;
        }
        
        {% for upstream in upstreams %}
        location {{ upstream.path }} {
            proxy_pass http://{{ upstream.backend }};
        }
        {% endfor %}
    }
}
```

#### 条件判断

```yaml
- name: 条件执行
  apt:
    name: nginx
    state: present
  when: ansible_os_family == "Debian"

- name: 多条件
  service:
    name: nginx
    state: started
  when:
    - ansible_os_family == "Debian"
    - nginx_enabled | bool

- name: 使用变量条件
  debug:
    msg: "生产环境"
  when: environment == "production"
```

#### 循环

```yaml
# 基本循环
- name: 安装多个软件包
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - curl
    - wget

# 字典循环
- name: 创建用户
  user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
  loop:
    - { name: 'user1', groups: 'sudo' }
    - { name: 'user2', groups: 'docker' }

# with_items（旧语法）
- name: 安装软件包
  apt:
    name: "{{ item }}"
    state: present
  with_items:
    - nginx
    - curl
```

### 2.8 Role角色

#### Role结构

```
roles/
└── nginx/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    ├── files/
    │   └── index.html
    ├── vars/
    │   └── main.yml
    ├── defaults/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    └── README.md
```

#### Role定义

```yaml
# roles/nginx/tasks/main.yml
- name: 安装Nginx
  apt:
    name: nginx
    state: present

- name: 部署配置
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: 重启Nginx

# roles/nginx/handlers/main.yml
- name: 重启Nginx
  service:
    name: nginx
    state: restarted

# roles/nginx/defaults/main.yml
nginx_port: 80
doc_root: /var/www/html
```

#### 使用Role

```yaml
- name: 部署Web服务器
  hosts: webservers
  become: yes
  roles:
    - nginx
    - { role: mysql, when: db_required }
    - { role: redis, tags: ['cache'] }
```

### 2.9 Vault加密

Ansible Vault用于加密敏感数据。

```bash
# 创建加密文件
ansible-vault create secrets.yml

# 编辑加密文件
ansible-vault edit secrets.yml

# 加密现有文件
ansible-vault encrypt plain.yml

# 解密文件
ansible-vault decrypt secrets.yml

# 查看加密文件
ansible-vault view secrets.yml

# 更改密码
ansible-vault rekey secrets.yml

# 执行加密的Playbook
ansible-playbook playbook.yml --ask-vault-pass

# 使用密码文件
ansible-playbook playbook.yml --vault-password-file ~/.vault_pass
```

```yaml
# secrets.yml（加密后）
db_password: "supersecret"
api_key: "sk-xxxxx"
```

### 2.10 ansible.cfg配置

```ini
# ansible.cfg
[defaults]
inventory = ./hosts.ini
remote_user = root
host_key_checking = False
retry_files_enabled = False
log_path = ./ansible.log
roles_path = ./roles
forks = 5

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
```

---

## 三、学习路径

```
基础安装 → Inventory配置 → Ad-hoc命令 → Playbook编写 → 模块使用 → Role组织 → Vault加密
```

### 3.1 基础安装

**学习内容**：
- 控制节点安装
- SSH免密配置
- 基本命令

**实践项目**：安装Ansible并配置SSH

### 3.2 Inventory配置

**学习内容**：
- 主机清单格式
- 分组管理
- 变量定义

**实践项目**：配置主机清单

### 3.3 Ad-hoc命令

**学习内容**：
- 常用模块
- 命令参数
- 模式匹配

**实践项目**：执行Ad-hoc命令

### 3.4 Playbook编写

**学习内容**：
- YAML语法
- 任务定义
- Handlers使用

**实践项目**：编写部署Playbook

### 3.5 模块使用

**学习内容**：
- 包管理模块
- 文件模块
- 服务模块

**实践项目**：使用常用模块

### 3.6 Role组织

**学习内容**：
- Role结构
- 最佳实践
- Galaxy使用

**实践项目**：创建可复用Role

---

## 四、学习资源

- [Ansible官网](https://www.ansible.com/)
- [Ansible官方文档](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [Ansible中文指南](https://ansible-tran.readthedocs.io/)
- [Ansible最佳实践](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)


---

[← 上一篇](./04-Terraform基础设施.md) | [返回目录](../README.md) | [下一篇 →](./06-CI-CD持续集成.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
