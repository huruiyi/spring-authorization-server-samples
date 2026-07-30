# Spring Authorization Server Samples 1.0.x

## 项目概览

本目录包含 Spring Authorization Server 的多个示例模块，展示了从简单到复杂的 OAuth2 / OIDC 认证授权场景。

### 模块列表

| 模块 | 端口 | 类型 | 说明 |
|---|---|---|---|
| `default-authorizationserver` | 9000 | 授权服务器 | 最小化配置，JDBC 存储，快速入门 |
| `custom-consent-authorizationserver` | 9000 | 授权服务器 | 自定义授权同意页 |
| `federated-identity-authorizationserver` | 9000 | 授权服务器 | 联合身份认证（支持 Google/GitHub 社交登录） |
| `messages-client` | 8080 | OAuth2 客户端 | 基于 WebClient 的消息客户端 |
| `messages-resource` | 8090 | 资源服务器 | 保护消息 API |

### 版本信息

| 组件 | 版本 |
|---|---|
| Spring Boot | 3.0.11 |
| Spring Security | 6.0.x (随 Boot 管理) |
| Spring Authorization Server | 1.0.4 |
| Java | 17 |

---

## 快速开始

### 构建项目

```bash
# 在 1.0.x 目录下
./gradlew build
```

---

## 测试场景

### 场景一：Default Sample（最简授权服务器）

仅需启动一个模块：

```bash
./gradlew -b samples/default-authorizationserver/default-authorizationserver.gradle bootRun
```

**访问**: `http://127.0.0.1:9000`，使用 `user1` / `password` 登录

---

### 场景二：Custom Consent（自定义授权同意页）

```bash
./gradlew -b samples/custom-consent-authorizationserver/custom-consent-authorizationserver.gradle bootRun
```

**访问**: `http://127.0.0.1:9000`，自定义 OAuth2 授权同意页面

---

### 场景三：Federated Identity（联合身份认证）

```bash
./gradlew -b samples/federated-identity-authorizationserver/federated-identity-authorizationserver.gradle bootRun
```

**访问**: `http://127.0.0.1:9000`，支持通过 Google 或 GitHub 账号登录

> 需要配置 `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` 或 `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` 环境变量。

---

### 场景四：OAuth2 授权码流程（完整链路）

需要同时启动 **3 个模块**：

```bash
# 终端 1：授权服务器
./gradlew -b samples/default-authorizationserver/default-authorizationserver.gradle bootRun

# 终端 2：资源服务器
./gradlew -b samples/messages-resource/messages-resource.gradle bootRun

# 终端 3：消息客户端
./gradlew -b samples/messages-client/messages-client.gradle bootRun
```

**访问**: `http://127.0.0.1:8080`，使用 `user1` / `password` 登录

**数据流**:
```
浏览器 → :8080 (messages-client) → :9000 (授权服务器，登录)
             ← 授权码回调 ←
          → :8090 (资源服务器，获取消息)
```

---

## 自动化测试

项目使用 **HtmlUnit** 进行集成测试。

```bash
# 运行所有模块的测试
./gradlew test

# 运行指定模块测试
./gradlew -b samples/default-authorizationserver/default-authorizationserver.gradle test
./gradlew -b samples/custom-consent-authorizationserver/custom-consent-authorizationserver.gradle test
```

### 已有测试类

| 测试类 | 所属模块 | 测试内容 |
|---|---|---|
| `DefaultAuthorizationServerApplicationTests` | default-authorizationserver | 登录流程集成测试 |
| `DefaultAuthorizationServerConsentTests` | default-authorizationserver | 授权同意页测试 |
| `CustomConsentAuthorizationServerTests` | custom-consent-authorizationserver | 自定义同意页测试 |

---

## 用户凭据

| 用户名 | 密码 |
|---|---|
| `user1` | `password` |

定义位置: `samples/default-authorizationserver/src/main/resources/application.yml`

---

## OAuth2 客户端信息

| 参数 | 值 |
|---|---|
| client-id | `messaging-client` |
| client-secret | `secret` |
| 授权类型 | authorization_code, refresh_token, client_credentials |
| 回调地址 | `http://127.0.0.1:8080/login/oauth2/code/messaging-client-oidc` |

---

## 端口占用总览

```
:8080  messages-client
:8090  messages-resource
:9000  default-authorizationserver / custom-consent-authorizationserver / federated-identity-authorizationserver
```

> ⚠️ 三个授权服务器模块都使用 9000 端口，请勿同时启动。
