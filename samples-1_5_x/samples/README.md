# Spring Authorization Server 1.5.x 示例：组合与测试指南

> 本文档是对根目录 `README.adoc` 的补充，聚焦于「各 demo 如何组合、如何测试使用」。
> 启动命令统一从仓库根目录 `samples-1_5_x/` 执行。

---

## 一、整体架构与端口

```
                      ┌─────────────────────────────────┐
                      │ default-authorizationserver     │  :9000 (HTTP)
                      │ 基础授权服务器 (1 个 client)      │
                      └───────────────┬─────────────────┘
                                      │ issuer / jwks
            ┌─────────────────────────┼──────────────────────────┐
            │                         │                          │
            ▼                         ▼                          ▼
   demo-client (:8080)       backend-for-spa-client (:8080)   messages-resource (:8443 HTTPS + :8090 HTTP)
   完整 OAuth2 客户端          BFF 网关 (二选一,抢 8080)        users-resource (:8091 HTTP)
            │                         ▲
            │                         │ session cookie + XSRF
            ▼                         │
   demo-authorizationserver (:9443)  spa-client (:4200 Angular)
   高级授权服务器 (device/mTLS/联邦)

   x509-certificate-generator (无端口,一次性工具,生成 keystore.p12)
```

### 组件清单

| 组件 | 端口 | 角色 |
|---|---|---|
| `default-authorizationserver` | 9000 (HTTP) | 基础授权服务器（配置式，单一 `messaging-client`） |
| `demo-authorizationserver` | 9443 (HTTPS, mTLS) | 高级授权服务器（device code / mTLS / token-exchange / 联邦登录） |
| `demo-client` | 8080 | 完整 OAuth2 客户端演示 |
| `backend-for-spa-client` | 8080 | BFF（网关 + OAuth2 客户端） |
| `spa-client` | 4200 | Angular SPA 前端 |
| `messages-resource` | 8443 (HTTPS) + 8090 (HTTP) | 受保护消息资源服务器 |
| `users-resource` | 8091 (HTTP) | 受保护用户消息资源（token-exchange 目标） |
| `x509-certificate-generator` | 无（非 web） | 一次性证书生成工具 |

### 两个授权服务器的区别

| 维度 | default-authorizationserver | demo-authorizationserver |
|---|---|---|
| 端口/协议 | 9000 HTTP | 9443 HTTPS（keystore.p12，`client-auth: want`） |
| 配置方式 | application.yml 声明式 | 编程式 `RegisteredClient` + H2/JDBC 持久化 |
| Client 数量 | 1（`messaging-client`） | 4（messaging / device / token / mtls） |
| Grant 类型 | authorization_code, refresh_token, client_credentials | + device_code、token-exchange、mTLS client_credentials |
| 客户端认证 | client_secret_basic | + NONE（public）、TLS_CLIENT_AUTH、SELF_SIGNED_TLS_CLIENT_AUTH |
| 持久化 | 内存 | H2 |
| 联邦身份登录 | 无 | Google + GitHub |
| 自定义 UI | 无 | Thymeleaf 登录/同意/设备/错误页 |
| 定位 | 最小化入门示例 | 功能齐全的进阶演示示例 |

### ⚠️ 关键约束

1. **资源服务器只认 9000**：`messages-resource`（`jwk-set-uri: http://localhost:9000/oauth2/jwks`）、`users-resource`（`issuer-uri: http://localhost:9000`）写死指向 `default-authorizationserver`。即使用 `demo-authorizationserver` 测 mTLS/device，**资源访问仍需 default-authorizationserver 在线**。
2. **端口冲突**：`demo-client` 与 `backend-for-spa-client` 都占 8080，**二选一**，不能同时启动。
3. **mTLS keystore 依赖**：`demo-authorizationserver`(9443)、`messages-resource`(8443)、`demo-client` 的 mTLS 都依赖 `keystore.p12`，首次必须先运行 `x509-certificate-generator`。
4. **登录账号**：两个授权服务器均用 `user1` / `password`。
5. **Client 凭据**：`messaging-client` / `secret`（授权码 + client_credentials + token-exchange）；`device-messaging-client` 无 secret（public）；`mtls-demo-client` 无 secret（证书认证）。

---

## 二、已注册的 OAuth2 Client

### default-authorizationserver（1 个）

| 字段 | 值 |
|---|---|
| client-id | `messaging-client` |
| client-secret | `{noop}secret` |
| client-authentication-methods | `client_secret_basic` |
| authorization-grant-types | `authorization_code`, `refresh_token`, `client_credentials` |
| redirect-uris | `http://127.0.0.1:8080/login/oauth2/code/messaging-client-oidc`、`http://127.0.0.1:8080/authorized` |
| post-logout-redirect-uris | `http://127.0.0.1:8080/logged-out` |
| scopes | `openid`, `profile`, `message.read`, `message.write` |

### demo-authorizationserver（4 个）

| client-id | secret | client-auth | grant-types | scopes | 备注 |
|---|---|---|---|---|---|
| `messaging-client` | `{noop}secret` | CLIENT_SECRET_BASIC | authorization_code, refresh_token, client_credentials | openid, profile, message.read, message.write, user.read | 与 default 版一致，多 `user.read` |
| `device-messaging-client` | （无） | NONE | DEVICE_CODE, REFRESH_TOKEN | message.read, message.write | public client，设备码 |
| `token-client` | `{noop}token` | CLIENT_SECRET_BASIC | `urn:ietf:params:oauth:grant-type:token-exchange` | message.read, message.write | Token Exchange (RFC 8693) |
| `mtls-demo-client` | （无） | TLS_CLIENT_AUTH, SELF_SIGNED_TLS_CLIENT_AUTH | CLIENT_CREDENTIALS | message.read, message.write | 证书绑定令牌 |

---

## 三、四套可测试组合

### 组合 A：最小入门（推荐先跑）

**目的**：跑通最基础的 client_credentials + 资源访问。

| 组件 | 端口 |
|---|---|
| default-authorizationserver | 9000 |
| messages-resource | 8443 (HTTPS) |

```bash
# 启动（仓库根目录执行）
./gradlew -b samples/default-authorizationserver/samples-default-authorizationserver.gradle bootRun
./gradlew -b samples/messages-resource/samples-messages-resource.gradle bootRun

# 1. 拿 token (client_credentials)
curl -u "messaging-client:secret" \
  -d "grant_type=client_credentials&scope=message.read" \
  http://localhost:9000/oauth2/token

# 2. 用 token 调资源 (messages-resource HTTPS 8443, -k 忽略自签证书)
curl -k -H "Authorization: Bearer <上一步的 access_token>" \
  https://127.0.0.1:8443/messages
# 期望返回: ["Message 1","Message 2","Message 3"]
```

> `message.read` scope 是必需的（messages-resource 要求 `SCOPE_message.read`）。

---

### 组合 B：demo-client 完整流程（最能体现功能）

**目的**：体验授权码登录、设备码、客户端凭据、Token Exchange、mTLS 全流程。

需要 5 个服务：

| 组件 | 端口 |
|---|---|
| default-authorizationserver | 9000 |
| demo-authorizationserver | 9443 |
| messages-resource | 8443 + 8090 |
| users-resource | 8091 |
| demo-client | 8080 |

**启动顺序**：

```bash
# 0. 首次必跑：生成 keystore.p12（mTLS 依赖）
./gradlew -b samples/x509-certificate-generator/samples-x509-certificate-generator.gradle bootRun

# 1. 两个授权服务器
./gradlew -b samples/default-authorizationserver/samples-default-authorizationserver.gradle bootRun
./gradlew -b samples/demo-authorizationserver/samples-demo-authorizationserver.gradle bootRun

# 2. 两个资源服务器
./gradlew -b samples/messages-resource/samples-messages-resource.gradle bootRun
./gradlew -b samples/users-resource/samples-users-resource.gradle bootRun

# 3. 客户端
./gradlew -b samples/demo-client/samples-demo-client.gradle bootRun
```

**测试入口**（浏览器打开，登录 `user1` / `password`）：

| 入口 | 演示 |
|---|---|
| `http://127.0.0.1:8080` | OIDC 登录 → 自动跳 default-authorizationserver |
| `http://127.0.0.1:8080/authorize?grant_type=authorization_code` | 授权码流程，调 messages-resource |
| `http://127.0.0.1:8080/authorize?grant_type=client_credentials` | 客户端凭据 |
| `http://127.0.0.1:8080/authorize?grant_type=token_exchange` | Token Exchange → users-resource（delegation / impersonation） |
| `http://127.0.0.1:8080/device_authorize` | 设备码流程（device-messaging-client），到 `http://127.0.0.1:9443/activate` 输码授权 |

---

### 组合 C：SPA + BFF 模式

**目的**：体验 BFF 架构（令牌只在 BFF，前端只拿 session cookie）。

| 组件 | 端口 |
|---|---|
| default-authorizationserver | 9000 |
| messages-resource | 8443 (BFF 配置走 8090 HTTP) |
| backend-for-spa-client (BFF) | 8080 |
| spa-client (Angular) | 4200 |

> BFF 与 demo-client **都占 8080，不能同时跑**。

```bash
# 启动授权服务器 + 资源服务器 + BFF
./gradlew -b samples/default-authorizationserver/samples-default-authorizationserver.gradle bootRun
./gradlew -b samples/messages-resource/samples-messages-resource.gradle bootRun
./gradlew -b samples/backend-for-spa-client/samples-backend-for-spa-client.gradle bootRun

# 启动前端（需先安装 Angular CLI）
cd samples/spa-client
npm install
npm start          # 或 ng serve，默认 127.0.0.1:4200
```

**测试**：浏览器开 `http://127.0.0.1:4200` → 点 Login → 跳 BFF → 跳授权服务器登录（`user1`/`password`）→ 回 SPA → 点 "Get Messages" 经 BFF 网关转发到 messages-resource。

---

### 组合 D：mTLS 进阶（基于组合 B）

`demo-client` 用 `mtls-demo-client` 经 `https://localhost:9443` 拿 client_credentials token。token 与 X.509 证书绑定（`x509CertificateBoundAccessTokens=true`），且 demo-client 通过 `/jwks` 暴露公钥供授权服务器校验。

**前置**：必须先运行 `x509-certificate-generator` 生成证书（见组合 B 第 0 步）。

---

## 四、快速验证清单（组合 B 为例）

启动 5 个服务后，按序验证：

- [ ] `curl http://localhost:9000/.well-known/openid-configuration` → 返回 OIDC discovery
- [ ] 浏览器 `http://127.0.0.1:8080` → 跳转登录页，输 `user1/password` → 回 demo-client 首页
- [ ] 点授权码 → 返回 `["Message 1", ...]`
- [ ] 点设备码 → 显示验证码，浏览器开 `http://127.0.0.1:9443/activate` 输码授权 → demo-client 拿到 token
- [ ] 点 Token Exchange → users-resource 返回 delegation / impersonation 结果
- [ ] mTLS 客户端凭据 → 成功取 token

---

## 五、附录：调用关系图

```
demo-client 独立模式（组合 B）:
  demo-client (:8080)
    ├─→ default-authorizationserver (:9000)  OIDC 登录 / 授权码 / client_credentials
    ├─→ demo-authorizationserver  (:9443)   mTLS client_credentials / device code token
    ├─→ messages-resource         (:8443)   /messages  (WebClient + mTLS)
    └─→ users-resource            (:8091)   /user/messages?use_case=delegation|impersonation
  demo-client /jwks ←── demo-authorizationserver 反向拉取（校验 mTLS client 公钥）

SPA + BFF 模式（组合 C）:
  spa-client (:4200, 浏览器)
    └─→ backend-for-spa-client (:8080)  session cookie + XSRF
          ├─→ default-authorizationserver (:9000)  OIDC 登录 / 授权码 / /userinfo 透传
          └─→ messages-resource (:8090)            RelayTokenIfExists 转发 /messages
```
