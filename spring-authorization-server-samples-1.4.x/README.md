# Spring Authorization Server Samples 1.4.x

## 项目概览

本目录包含 Spring Authorization Server 的多个示例模块，展示了从简单到复杂的 OAuth2 / OIDC 认证授权场景。

### 模块列表

| 模块 | 端口 | 类型 | 说明 |
|---|---|---|---|
| `default-authorizationserver` | 9000 | 授权服务器 | 最小化配置，内存中注册客户端，快速入门 |
| `demo-authorizationserver` | 9443 | 授权服务器 | 完整功能，支持社交登录（Google/GitHub）、HTTPS |
| `demo-client` | 8080 | OAuth2 客户端 | 基于 Spring Security OAuth2 Client 的 Web 应用 |
| `messages-resource` | 8443 | 资源服务器 | 保护消息 API，HTTPS + mTLS |
| `users-resource` | 8091 | 资源服务器 | 用户信息 API，支持 client_credentials |
| `backend-for-spa-client` | 8080 | BFF 网关 | Spring Cloud Gateway，为 SPA 前端代理请求 |
| `spa-client` | 4200 | SPA 前端 | Angular 单页应用，需 `ng serve` 启动 |
| `x509-certificate-generator` | — | 工具 | 生成 X.509 证书 |

### 版本信息

| 组件 | 版本 |
|---|---|
| Spring Boot | 3.2.2 |
| Spring Security | 6.3.7 |
| Spring Authorization Server | 1.4.8 |
| Spring Cloud | 2023.0.2 |
| Java | 17 |

---

## 快速开始

### 构建项目

```bash
# 在 1.4.x 目录下
./gradlew build
```

---

## 测试场景

### 场景一：Default Sample（最简授权服务器）

仅需启动一个模块：

```bash
./gradlew -b samples/default-authorizationserver/default-authorizationserver.gradle bootRun
```

**访问**: `http://127.0.0.1:9000`

**测试方式**:
- 浏览器访问 `http://127.0.0.1:9000`，使用 `user1` / `password` 登录
- 使用 curl 测试 OAuth2 端点：
  ```bash
  # 设备授权端点
  curl -X POST http://127.0.0.1:9000/oauth2/device_authorization
  ```

---

### 场景二：Demo Sample（OAuth2 授权码流程）

需要同时启动 **3 个模块**，分别在 3 个终端中运行：

```bash
# ============ 终端 1：授权服务器 (端口 9443, HTTPS) ============
./gradlew -b samples/demo-authorizationserver/demo-authorizationserver.gradle bootRun

# ============ 终端 2：资源服务器 (端口 8443, HTTPS) ============
./gradlew -b samples/messages-resource/messages-resource.gradle bootRun

# ============ 终端 3：客户端应用 (端口 8080) ============
./gradlew -b samples/demo-client/demo-client.gradle bootRun
```

**访问**: `http://127.0.0.1:8080`，使用 `user1` / `password` 登录

**数据流**:
```
浏览器 → :8080 (demo-client) → :9443 (授权服务器，登录)
            ← 授权码回调 ←
         → :8443 (资源服务器，获取消息)
```

---

### 场景三：SPA Sample（Backend For Frontend 架构）

需要同时启动 **4 个模块**，分别在 4 个终端中运行：

```bash
# ============ 终端 1：授权服务器 (端口 9443, HTTPS) ============
./gradlew -b samples/demo-authorizationserver/demo-authorizationserver.gradle bootRun

# ============ 终端 2：资源服务器 (端口 8443, HTTPS) ============
./gradlew -b samples/messages-resource/messages-resource.gradle bootRun

# ============ 终端 3：BFF 网关 (端口 8080) ============
./gradlew -b samples/backend-for-spa-client/backend-for-spa-client.gradle bootRun

# ============ 终端 4：SPA 前端 (端口 4200) ============
cd samples/spa-client
ng serve
```

**前置条件**: 本地需安装 Angular CLI（`npm install -g @angular/cli`）

**访问**: `http://127.0.0.1:4200`，使用 `user1` / `password` 登录

**架构**:
```
浏览器(SPA) → :4200 ──session cookie──→ :8080 (BFF网关)
                                          ├── /userinfo → :9443 (授权服务器)
                                          └── /messages → :8443 (资源服务器)
```

---

### 场景四：Users Resource（客户端凭证模式）

```bash
# 终端 1：授权服务器
./gradlew -b samples/default-authorizationserver/default-authorizationserver.gradle bootRun

# 终端 2：用户资源服务器
./gradlew -b samples/users-resource/users-resource.gradle bootRun

# 测试 client_credentials 流程
curl -X POST "http://127.0.0.1:9000/oauth2/token" \
  -H "Authorization: Basic $(echo -n 'messaging-client:secret' | base64)" \
  -d "grant_type=client_credentials" \
  -d "scope=message.read"
```

---

## 自动化测试

项目使用 **HtmlUnit** 进行集成测试，模拟浏览器行为验证授权流程。

```bash
# 运行所有模块的测试
./gradlew test

# 运行指定模块测试
./gradlew -b samples/demo-authorizationserver/demo-authorizationserver.gradle test
./gradlew -b samples/default-authorizationserver/default-authorizationserver.gradle test
```

### 已有测试类

| 测试类 | 所属模块 | 测试内容 |
|---|---|---|
| `DefaultAuthorizationServerApplicationTests` | default-authorizationserver | 登录流程集成测试 |
| `DefaultAuthorizationServerConsentTests` | default-authorizationserver | 授权同意页测试 |
| `DemoAuthorizationServerApplicationTests` | demo-authorizationserver | 登录流程集成测试 |
| `DemoAuthorizationServerConsentTests` | demo-authorizationserver | 授权同意页测试 |

> 测试使用 `@SpringBootTest(webEnvironment = RANDOM_PORT)` 启动内嵌服务器，通过 HtmlUnit `WebClient` 发起真实 HTTP 请求。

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

## 证书说明

部分模块（`demo-authorizationserver`、`messages-resource`、`demo-client`）使用 HTTPS + mTLS，证书文件为各自 `src/main/resources/keystore.p12`。

如需生成新的 X.509 证书：
```bash
./gradlew -b samples/x509-certificate-generator/x509-certificate-generator.gradle bootRun
```

---

## 端口占用总览

```
:4200  spa-client (Angular 开发服务器)
:8080  demo-client / backend-for-spa-client
:8091  users-resource
:8443  messages-resource (HTTPS)
:9000  default-authorizationserver
:9443  demo-authorizationserver (HTTPS)
```

> ⚠️ `demo-client` 和 `backend-for-spa-client` 都使用 8080 端口，请勿同时启动。
