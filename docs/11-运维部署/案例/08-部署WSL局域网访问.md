其他机器无法访问[WeKnora](http://192.168.105.250/platform/knowledge-bases)

我来帮你一步步解决「其他机器无法访问 WeKnora」的问题，核心原因是 **WSL2 的网络转发和端口未开放**，按下面的步骤操作即可。

---

## 🔍 问题诊断

从你提供的两张截图可以看出：

- WSL 内 WeKnora 服务正常运行，IP 为 `192.168.105.250`
- Windows 主机的局域网 IP 为 `192.168.75.185`，WSL 与 Windows 之间是 NAT 网络，外部机器无法直接访问 WSL 的 IP

---

## ✅ 解决方案：端口转发 + 防火墙放行

### 步骤 1：在 Windows 上配置端口转发（关键）

1. 以管理员身份打开 **PowerShell**

2. 执行以下命令，将 Windows 主机的 80 端口转发到 WSL 的 80 端口：
   
   powershell
   
   ```powershell
   netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=80 connectaddress=192.168.105.250 connectport=80
   ```
   
   这条命令的作用是：所有访问 Windows 主机 80 端口的请求，都会转发到 WSL 内的 WeKnora 服务。

3. 验证转发是否生效：
   
   powershell
   
   ```powershell
   netsh interface portproxy show all
   ```
   
   能看到 `Listen on 0.0.0.0:80` 即可。![](C:\Users\Administrator\AppData\Roaming\marktext\images\2026-05-08-17-14-59-image.png)

---

### 步骤 2：在 Windows 防火墙中放行 80 端口

1. 以管理员身份打开 PowerShell，执行以下命令放行 80 端口：
   
   powershell
   
   ```powershell
   New-NetFirewallRule -DisplayName "WeKnora HTTP" -Direction Inbound -LocalPort 80 -Protocol TCP -Action Allow
   ```

2. 验证规则是否添加成功：
   
   powershell
   
   ```powershell
   Get-NetFirewallRule -DisplayName "WeKnora HTTP"
   ```

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2026-05-08-17-16-00-image.png)

---

### 步骤 3：其他机器访问方式

现在，同一局域网内的其他机器，直接访问你的 **Windows 主机 IP** 即可：

plaintext

```plaintext
http://192.168.75.185
```

（不需要加端口，默认 80）

---

## 💡 补充说明与常见问题

1. **为什么不能直接访问 `192.168.105.250`？**这是 WSL2 的 NAT 网络限制：WSL 的 IP 是虚拟内网 IP，只有 Windows 主机能直接访问，其他局域网机器无法直接连接。

2. **如果需要 HTTPS 访问（443 端口）**可以用同样的方式转发 443 端口：
   
   powershell
   
   ```powershell
   netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=443 connectaddress=192.168.105.250 connectport=443
   New-NetFirewallRule -DisplayName "WeKnora HTTPS" -Direction Inbound -LocalPort 443 -Protocol TCP -Action Allow
   ```

3. **WSL 重启后端口转发会失效？**是的，WSL 重启后 IP 可能变化，端口转发规则需要重新执行。可以写一个 PowerShell 脚本，每次启动 WSL 后自动配置。

---

## 📌 快速验证

1. 先在 Windows 主机上访问 `http://192.168.75.185`，确认能打开 WeKnora 页面
2. 再用其他局域网机器访问同一地址，即可正常使用

需要我帮你写一个「开机自动配置端口转发」的 PowerShell 脚本，省去每次重启 WSL 后手动配置的麻烦吗？
