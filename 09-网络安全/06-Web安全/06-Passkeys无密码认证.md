# Passkeys无密码认证学习文档

> **基于WebAuthn的无密码认证技术**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Passkeys

Passkeys（通行密钥）是基于WebAuthn标准的无密码认证技术，使用生物识别（如指纹、面容）或设备PIN进行身份验证，无需记忆和管理传统密码。

### 1.2 核心优势

| 优势 | 说明 |
|------|------|
| 无密码 | 无需记忆和管理密码，消除密码泄露风险 |
| 抗钓鱼 | 域名绑定，防止钓鱼攻击 |
| 高安全 | 基于公钥加密，私钥永不离开设备 |
| 便捷性 | 使用设备生物识别，一键登录 |

### 1.3 工作原理

```
注册流程：
1. 用户发起注册 → 2. 服务器生成挑战 → 3. 设备创建密钥对
→ 4. 公钥发送到服务器 → 5. 服务器存储公钥

认证流程：
1. 用户发起登录 → 2. 服务器生成挑战 → 3. 设备使用私钥签名
→ 4. 签名发送到服务器 → 5. 服务器验证签名
```

### 1.4 版本信息

| 标准 | 版本 | 说明 |
|------|------|------|
| WebAuthn | Level 3 | W3C标准，最新版本 |
| CTAP | 2.1 | FIDO客户端到认证器协议 |

---

## 二、支持平台

### 2.1 平台认证器

| 平台 | 支持情况 | 认证器 |
|------|----------|--------|
| iOS 16+ | 原生支持 | iCloud Keychain |
| Android 14+ | 原生支持 | Google Password Manager |
| Windows 10+ | 原生支持 | Windows Hello |
| macOS 13+ | 原生支持 | iCloud Keychain |
| Chrome | 支持 | 平台认证器 |
| Safari | 支持 | iCloud Keychain |
| Edge | 支持 | Windows Hello |
| Firefox | 支持 | 平台认证器 |

### 2.2 漫游认证器

| 设备 | 说明 |
|------|------|
| YubiKey | 硬件安全密钥 |
| Titan Key | Google安全密钥 |
| iPhone/iPad | 跨设备认证 |

---

## 三、注册流程实现

### 3.1 服务端：生成注册选项

```javascript
import { generateRegistrationOptions, verifyRegistrationResponse } from '@simplewebauthn/server';

async function startRegistration(userId, userName) {
  const options = await generateRegistrationOptions({
    rpName: 'My App',
    rpID: 'example.com',
    userID: userId,
    userName: userName,
    attestationType: 'none',
    authenticatorSelection: {
      authenticatorAttachment: 'platform',
      userVerification: 'preferred',
      residentKey: 'preferred',
    },
  });

  await saveUserChallenge(userId, options.challenge);
  
  return options;
}
```

### 3.2 前端：创建Passkey

```javascript
import { startRegistration } from '@simplewebauthn/browser';

async function registerPasskey() {
  const options = await fetch('/auth/register/start', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ userId: 'user123', userName: 'user@example.com' }),
  }).then(res => res.json());

  try {
    const attestationResponse = await startRegistration(options);
    
    await fetch('/auth/register/finish', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(attestationResponse),
    });
    
    console.log('Passkey创建成功！');
  } catch (error) {
    console.error('创建失败:', error);
  }
}
```

### 3.3 服务端：验证注册响应

```javascript
async function finishRegistration(userId, response) {
  const currentChallenge = await getUserChallenge(userId);
  
  const verification = await verifyRegistrationResponse({
    response,
    expectedChallenge: currentChallenge,
    expectedOrigin: 'https://example.com',
    expectedRPID: 'example.com',
  });

  if (verification.verified) {
    await saveCredential(userId, {
      id: verification.registrationInfo.credentialID,
      publicKey: verification.registrationInfo.credentialPublicKey,
      counter: verification.registrationInfo.counter,
      deviceType: verification.registrationInfo.credentialDeviceType,
    });
  }

  return { verified: verification.verified };
}
```

---

## 四、认证流程实现

### 4.1 服务端：生成认证选项

```javascript
import { generateAuthenticationOptions, verifyAuthenticationResponse } from '@simplewebauthn/server';

async function startAuthentication(userId) {
  const credentials = await getUserCredentials(userId);
  
  const options = await generateAuthenticationOptions({
    rpID: 'example.com',
    userVerification: 'preferred',
    allowCredentials: credentials.map(cred => ({
      id: cred.id,
      type: 'public-key',
    })),
  });

  await saveUserChallenge(userId, options.challenge);
  
  return options;
}
```

### 4.2 前端：使用Passkey登录

```javascript
import { startAuthentication } from '@simplewebauthn/browser';

async function loginWithPasskey() {
  const options = await fetch('/auth/login/start', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ userId: 'user123' }),
  }).then(res => res.json());

  try {
    const authenticationResponse = await startAuthentication(options);
    
    const result = await fetch('/auth/login/finish', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(authenticationResponse),
    }).then(res => res.json());

    if (result.verified) {
      console.log('登录成功！');
    }
  } catch (error) {
    console.error('登录失败:', error);
  }
}
```

### 4.3 服务端：验证认证响应

```javascript
async function finishAuthentication(userId, response) {
  const currentChallenge = await getUserChallenge(userId);
  const credential = await getCredential(response.id);
  
  const verification = await verifyAuthenticationResponse({
    response,
    expectedChallenge: currentChallenge,
    expectedOrigin: 'https://example.com',
    expectedRPID: 'example.com',
    authenticator: {
      credentialID: credential.id,
      credentialPublicKey: credential.publicKey,
      counter: credential.counter,
    },
  });

  if (verification.verified) {
    await updateCredentialCounter(credential.id, verification.authenticationInfo.newCounter);
  }

  return { verified: verification.verified };
}
```

---

## 五、条件式UI（自动填充）

### 5.1 概述

条件式UI允许浏览器在检测到用户名输入框时，自动提示使用已保存的Passkey登录。

### 5.2 实现方法

```html
<input type="text" name="username" autocomplete="username webauthn">
```

```javascript
async function setupConditionalUI() {
  const options = await generateAuthenticationOptions({
    rpID: 'example.com',
    userVerification: 'preferred',
  });

  const credential = await navigator.credentials.get({
    mediation: 'conditional',
    publicKey: options,
  });

  if (credential) {
    const response = credentialToJSON(credential);
    await verifyAuthentication(response);
  }
}
```

---

## 六、服务端库选择

### 6.1 Node.js

| 库 | 说明 |
|------|------|
| @simplewebauthn/server | 简单易用，推荐 |
| node-webauthn-verify | 轻量级 |
| fido2-lib | 功能完整 |

### 6.2 Python

| 库 | 说明 |
|------|------|
| py_webauthn | 官方推荐 |
| django-fido | Django集成 |

### 6.3 Java

| 库 | 说明 |
|------|------|
| webauthn-server | Yubico官方 |
| spring-security-webauthn | Spring集成 |

---

## 七、数据库设计

### 7.1 用户凭证表

```sql
CREATE TABLE authenticators (
  id VARCHAR(255) PRIMARY KEY,
  user_id VARCHAR(255) NOT NULL,
  credential_id VARCHAR(255) NOT NULL,
  public_key TEXT NOT NULL,
  counter INTEGER DEFAULT 0,
  transports TEXT,
  device_type VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_used_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 7.2 用户挑战表

```sql
CREATE TABLE challenges (
  id VARCHAR(255) PRIMARY KEY,
  user_id VARCHAR(255) NOT NULL,
  challenge TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

## 八、安全最佳实践

### 8.1 挑战管理

- 每次请求生成新的随机挑战
- 挑战有效期设置为60-120秒
- 验证后立即删除挑战

### 8.2 域名验证

- 严格验证origin和rpID
- 使用HTTPS
- 配置正确的域名

### 8.3 计数器验证

- 存储并验证认证器计数器
- 检测计数器回滚（可能表示克隆）

### 8.4 用户验证

- 优先要求userVerification
- 根据安全级别调整策略

---

## 九、常见问题

### 9.1 Passkey可以跨设备使用吗？

可以。iCloud Keychain和Google Password Manager支持跨设备同步Passkey。

### 9.2 用户丢失设备怎么办？

建议用户注册多个Passkey（如手机+硬件密钥），或提供备用恢复方式。

### 9.3 可以强制使用Passkey吗？

可以。在注册时设置`authenticatorAttachment: 'platform'`强制使用平台认证器。

---

## 十、学习路径

```
1. 理解WebAuthn标准 → 2. 实现注册流程 → 3. 实现认证流程
→ 4. 添加条件式UI → 5. 处理边缘情况 → 6. 安全加固
```

---

## 十一、学习资源

### 官方文档

| 资源 | 链接 |
|------|------|
| WebAuthn规范 | https://www.w3.org/TR/webauthn-3/ |
| passkeys.dev | https://passkeys.dev/ |
| WebAuthn.io演示 | https://webauthn.io/ |
| Apple Passkeys | https://developer.apple.com/passkeys/ |
| Google Passkeys | https://developers.google.com/identity/passkeys |

### 开发工具

| 工具 | 说明 |
|------|------|
| SimpleWebAuthn | https://simplewebauthn.dev/ |
| WebAuthn调试器 | https://webauthn.me/ |


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[← 上一篇](./05-HTTPS与SSL.md) | [返回目录](../README.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
