# IoT安全最佳实践

> **IoT安全最佳实践**：物联网安全防护、设备认证与数据加密

> **官方文档**：[OWASP IoT Top 10](https://owasp.org/www-project-internet-of-things/) · [NIST IoT安全](https://www.nist.gov/programs-projects/internet-things-iot) · [IoT安全基金会](https://www.iotsecurityfoundation.org/)
> **文档版本**：v1.0
> **更新时间**：2026-05-06

⚠️ **安全警告**：
- IoT设备是网络攻击的高价值目标
- 默认密码是最大的安全隐患
- 固件更新是安全防护的关键环节
- 数据传输必须加密

---

## 一、IoT安全威胁

### 1.1 威胁分类

| 威胁类别 | 攻击方式 | 影响 |
|----------|----------|------|
| 设备劫持 | 默认密码、固件漏洞 | 设备失控、数据泄露 |
| 中间人攻击 | 网络嗅探、ARP欺骗 | 数据窃取、篡改 |
| 拒绝服务 | 流量洪泛、资源耗尽 | 服务中断 |
| 数据泄露 | 未加密传输、存储暴露 | 隐私泄露 |
| 供应链攻击 | 恶意固件、后门 | 全面沦陷 |

### 1.2 OWASP IoT Top 10

| 排名 | 风险 | 说明 |
|------|------|------|
| 1 | 弱密码 | 默认或易猜测的密码 |
| 2 | 不安全的网络服务 | 不必要的开放端口 |
| 3 | 不安全的生态接口 | API缺乏认证 |
| 4 | 缺乏安全更新机制 | 无法远程更新固件 |
| 5 | 使用不安全组件 | 过时的第三方库 |
| 6 | 隐私保护不足 | 过度收集用户数据 |
| 7 | 不安全的数据传输 | 未加密通信 |
| 8 | 缺乏设备管理 | 无法监控设备状态 |
| 9 | 不安全的默认配置 | 开放调试接口 |
| 10 | 缺乏物理加固 | 可被物理篡改 |

---

## 二、设备认证

### 2.1 认证方式

| 方式 | 安全等级 | 适用场景 | 复杂度 |
|------|----------|----------|--------|
| 用户名密码 | 低 | 简单场景 | 低 |
| Token认证 | 中 | API调用 | 低 |
| X.509证书 | 高 | 企业级部署 | 高 |
| 硬件安全模块 | 极高 | 高安全要求 | 极高 |

### 2.2 MQTT TLS认证

```python
import paho.mqtt.client as mqtt
import ssl

client = mqtt.Client(client_id="secure_device_001")

client.tls_set(
    ca_certs="/etc/ssl/certs/ca.crt",
    certfile="/etc/ssl/certs/device.crt",
    keyfile="/etc/ssl/private/device.key",
    cert_reqs=ssl.CERT_REQUIRED,
    tls_version=ssl.PROTOCOL_TLSv1_2
)

client.tls_insecure_set(False)
client.connect("mqtt.example.com", 8883, 60)
```

### 2.3 X.509证书管理

```python
from cryptography import x509
from cryptography.x509.oid import NameOID
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
import datetime

def generate_device_cert(device_id, ca_key, ca_cert):
    device_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)

    subject = x509.Name([
        x509.NameAttribute(NameOID.COMMON_NAME, device_id),
        x509.NameAttribute(NameOID.ORGANIZATION_NAME, "IoT Corp"),
    ])

    cert = x509.CertificateBuilder().subject_name(
        subject
    ).issuer_name(
        ca_cert.subject
    ).public_key(
        device_key.public_key()
    ).serial_number(
        x509.random_serial_number()
    ).not_valid_before(
        datetime.datetime.utcnow()
    ).not_valid_after(
        datetime.datetime.utcnow() + datetime.timedelta(days=365)
    ).add_extension(
        x509.BasicConstraints(ca=False, path_length=None), critical=True
    ).sign(ca_key, hashes.SHA256())

    return device_key, cert
```

---

## 三、数据加密

### 3.1 传输加密

| 协议 | 加密方式 | 适用场景 |
|------|----------|----------|
| MQTT | TLS 1.2/1.3 | 传感器数据传输 |
| CoAP | DTLS 1.2/1.3 | 受限设备 |
| HTTP | HTTPS/TLS 1.3 | API通信 |
| WebSocket | WSS | 实时数据流 |

### 3.2 端到端加密

```python
from cryptography.fernet import Fernet
import json

key = Fernet.generate_key()
cipher = Fernet(key)

def encrypt_payload(data):
    json_data = json.dumps(data).encode()
    return cipher.encrypt(json_data)

def decrypt_payload(encrypted_data):
    json_data = cipher.decrypt(encrypted_data)
    return json.loads(json_data.decode())

data = {"temperature": 25.5, "humidity": 60.2}
encrypted = encrypt_payload(data)
decrypted = decrypt_payload(encrypted)
```

### 3.3 数据存储加密

```python
import hashlib
import base64

def hash_device_id(device_id, salt="iot_salt_2026"):
    combined = f"{device_id}{salt}".encode()
    return hashlib.sha256(combined).hexdigest()

def mask_sensitive_data(data, fields):
    masked = data.copy()
    for field in fields:
        if field in masked:
            value = str(masked[field])
            masked[field] = value[:2] + "***" + value[-2:]
    return masked

original = {"device_id": "sensor_001", "location": "building_A", "user": "zhang_san"}
masked = mask_sensitive_data(original, ["user"])
print(masked)
```

---

## 四、固件安全

### 4.1 固件签名验证

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, utils

def sign_firmware(firmware_data, private_key):
    signature = private_key.sign(
        firmware_data,
        padding.PSS(
            mgf=padding.MGF1(hashes.SHA256()),
            salt_length=padding.PSS.MAX_LENGTH
        ),
        hashes.SHA256()
    )
    return signature

def verify_firmware(firmware_data, signature, public_key):
    try:
        public_key.verify(
            signature,
            firmware_data,
            padding.PSS(
                mgf=padding.MGF1(hashes.SHA256()),
                salt_length=padding.PSS.MAX_LENGTH
            ),
            hashes.SHA256()
        )
        return True
    except Exception:
        return False
```

### 4.2 OTA安全更新

```python
import requests
import hashlib

class SecureOTAUpdater:
    def __init__(self, firmware_url, expected_hash):
        self.firmware_url = firmware_url
        self.expected_hash = expected_hash

    def download_and_verify(self):
        response = requests.get(self.firmware_url)
        firmware = response.content

        actual_hash = hashlib.sha256(firmware).hexdigest()
        if actual_hash != self.expected_hash:
            raise ValueError("固件哈希校验失败!")

        return firmware

    def apply_update(self, firmware):
        with open("/tmp/firmware.bin", "wb") as f:
            f.write(firmware)
        print("固件已下载并验证，准备重启更新")
```

---

## 五、网络安全

### 5.1 网络隔离

| 区域 | 说明 | 安全策略 |
|------|------|----------|
| 设备层 | IoT设备 | 专用VLAN、MAC白名单 |
| 边缘层 | 网关设备 | 防火墙、流量监控 |
| 云端层 | 云平台 | WAF、DDoS防护 |

### 5.2 防火墙规则

```bash
# 只允许MQTT流量
sudo iptables -A INPUT -p tcp --dport 8883 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 1883 -s 10.0.1.0/24 -j ACCEPT

# 禁止设备直接访问互联网
sudo iptables -A FORWARD -s 10.0.1.0/24 -d 0.0.0.0/0 -j DROP

# 允许网关转发
sudo iptables -A FORWARD -s 10.0.1.0/24 -d 10.0.2.0/24 -j ACCEPT
```

### 5.3 入侵检测

```python
from collections import defaultdict
import time

class IoTIntrusionDetector:
    def __init__(self, max_requests=100, window=60):
        self.max_requests = max_requests
        self.window = window
        self.request_log = defaultdict(list)

    def check(self, device_id):
        now = time.time()
        self.request_log[device_id] = [
            t for t in self.request_log[device_id]
            if now - t < self.window
        ]
        self.request_log[device_id].append(now)

        if len(self.request_log[device_id]) > self.max_requests:
            print(f"警告: 设备 {device_id} 请求频率异常!")
            return True
        return False

detector = IoTIntrusionDetector(max_requests=100, window=60)
```

---

## 六、安全检查清单

### 6.1 设备上线前

- [ ] 修改默认密码
- [ ] 启用TLS加密通信
- [ ] 配置设备证书
- [ ] 关闭不必要的端口和服务
- [ ] 启用安全启动（Secure Boot）
- [ ] 配置固件签名验证

### 6.2 运行期间

- [ ] 定期更新固件
- [ ] 监控设备行为异常
- [ ] 审计API访问日志
- [ ] 检查证书有效期
- [ ] 扫描网络安全漏洞

### 6.3 事件响应

- [ ] 建立安全事件响应流程
- [ ] 准备设备隔离方案
- [ ] 配置远程禁用能力
- [ ] 保留安全日志

---

## 七、学习资源

- [OWASP IoT Top 10](https://owasp.org/www-project-internet-of-things/)
- [NIST IoT安全指南](https://www.nist.gov/programs-projects/internet-things-iot)
- [IoT安全基金会](https://www.iotsecurityfoundation.org/)
- [Cryptography文档](https://cryptography.io/)

---

> **详细学习请参考**: [Agent安全与MCP安全](../../09-网络安全/04-Agent安全/01-Agent安全与MCP安全.md) · [数据隐私保护](../../09-网络安全/02-数据安全/01-数据隐私保护.md) · [端侧小模型部署](./01-端侧小模型部署.md)

[← 上一篇](02-MCP与IoT集成.md) | [返回目录](../README.md) | [下一篇 →](04-IoT项目实战案例.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
