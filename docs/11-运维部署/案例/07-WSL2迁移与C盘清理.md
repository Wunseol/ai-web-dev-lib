# WSL2 迁移与 C 盘清理实战文档（含 PandaWiki 场景）

这份文档帮你把从问题排查到根治方案，整理成一份可复用的操作指南，以后遇到同类问题直接照着做就行。

---

## 一、问题背景：为什么 C 盘会被 WSL2 占满？

你在 Windows 上通过 WSL2 部署了 Ubuntu + Docker + PandaWiki，WSL2 的虚拟磁盘文件 `ext4.vhdx` 默认存在 C 盘，会随着镜像、容器、日志和缓存的增加持续膨胀，即使你删除了文件，空间也不会自动释放，最终导致 C 盘容量不足。

---

## 二、核心目标

1. 彻底释放被 WSL2 占用的 C 盘空间
2. 将 WSL2 数据迁移到 D 盘，避免后续再占用 C 盘
3. 保留所有现有数据（包括 PandaWiki 配置和知识库）

---

## 三、完整操作流程（你已经成功执行的方案）

### 步骤 1：导出 WSL2 Ubuntu 备份

以管理员身份打开 PowerShell，执行以下命令，将当前完整的 Ubuntu 环境打包成备份文件：

powershell

```
wsl --export Ubuntu D:\Ubuntu_WSL.tar
```

- 说明：这个命令会把你的整个 Ubuntu 环境（包括 Docker、PandaWiki 所有数据）打包成一个 `.tar` 文件，存到 D 盘，耗时根据数据大小而定。
- 注意：过程中出现 `pax format cannot archive` 是临时文件警告，不影响最终备份的有效性，看到「操作成功完成」即可继续。

### 步骤 2：注销 C 盘的旧 Ubuntu 实例

备份完成后，删除 C 盘上的 WSL2 虚拟磁盘：

powershell

```
wsl --unregister Ubuntu
```

- 效果：执行后，C 盘上的 `ext4.vhdx` 文件会被直接删除，**C 盘空间会瞬间释放**。

### 步骤 3：将备份导入 D 盘自定义位置

先在 D 盘手动创建好存放目录（比如 `D:\WSL\Ubuntu`），再执行导入命令：

powershell

```
wsl --import Ubuntu D:\WSL\Ubuntu D:\Ubuntu_WSL.tar --version 2
```

- 说明：这个命令会把刚才备份的 `.tar` 文件，导入到 D 盘的 `D:\WSL\Ubuntu` 目录下，重建 WSL2 虚拟磁盘，版本指定为 WSL2。
- 效果：导入完成后，WSL2 的所有数据都将存储在 D 盘，不再占用 C 盘。

### 步骤 4：验证迁移结果

1. 进入 WSL2 环境：
   
   powershell
   
   ```
   wsl
   ```

2. 查看终端提示符，确认默认用户是否正确：
   
   - 正常情况：提示符显示 `administrator@DESKTOP-xxx`，说明默认用户和备份时一致，无需额外配置。
   - 异常情况：如果显示 `root@DESKTOP-xxx`，需要手动设置默认用户（见下文补充步骤）。

---

## 四、迁移后关键验证：恢复 PandaWiki 服务

迁移完成后，直接启动服务即可，无需重新部署：

1. 进入 PandaWiki 安装目录：
   
   bash
   
   运行
   
   ```
   cd /data/pandawiki
   ```

2. 启动所有服务：
   
   bash
   
   运行
   
   ```
   docker compose up -d
   ```

3. 检查服务状态：
   
   bash
   
   运行
   
   ```
   docker compose ps
   ```
   
   所有容器状态显示 `Up` 即为正常，此时可以通过原访问地址正常登录 PandaWiki。

---

## 五、可选优化步骤：给 D 盘瘦身（清理 Docker 垃圾）

迁移完成后，建议清理 Docker 无用数据，释放 D 盘空间：

bash

运行

```
# 清理所有停止的容器、无用镜像、网络和构建缓存
docker system prune -a
```

输入 `y` 确认执行，可根据数据量释放数 GB 空间。

---

## 六、补充说明：默认用户配置（你本次无需执行）

如果迁移后默认变成 root 用户，可在 WSL 内执行以下命令，恢复默认用户（替换为你的用户名）：

bash

运行

```
sudo usermod -l 你的用户名 $USER
```

执行后重启 WSL 即可生效。

---

## 七、后续预防方案：限制 WSL2 最大内存与虚拟内存

为了避免后续 D 盘空间被 WSL2 无限占用，可在 Windows 用户目录创建 `.wslconfig` 文件限制资源：

1. 路径：`C:\Users\你的用户名\.wslconfig`

2. 写入内容：
   
   ini
   
   ```
   [wsl2]
   memory=4GB
   swap=2GB
   localhostForwarding=true
   ```

3. 生效方式：执行 `wsl --shutdown` 重启 WSL2。

---

## 八、常见问题排查

1. **导入报错「同名发行版已存在」**
   
   - 原因：WSL2 不允许同名发行版共存。
   - 解决：先执行 `wsl --unregister Ubuntu` 删除旧实例，再执行导入命令。

2. **PandaWiki 启动失败**
   
   - 排查：先执行 `sudo service docker start` 启动 Docker，再执行 `docker compose up -d`。

3. **迁移后无法访问服务**
   
   - 排查：确认防火墙放行 2443 端口，或执行 `sudo ufw allow 2443/tcp` 临时放行。

---

这份文档已经把你的操作过程和关键步骤整理清楚了，需要我帮你补充一份「迁移失败回滚方案」，防止后续操作出问题吗？
