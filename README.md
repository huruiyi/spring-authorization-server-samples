# Spring Authorization Server Samples

[Spring Authorization Server](https://github.com/spring-projects/spring-authorization-server) 官方示例集合，涵盖了从 OAuth 2.0/2.1 授权服务器、资源服务器、OAuth2 客户端到 BFF（Backend For Frontend）等典型场景。

## 版本说明

示例按 Spring Authorization Server 版本号分目录存放，当前包含：

| 目录 | 授权服务器版本 | JDK |
|---|---|---|
| [spring-authorization-server-samples-0.4.x](spring-authorization-server-samples-0.4.x/) | 0.4.x | 1.8 |
| [spring-authorization-server-samples-1.0.x](spring-authorization-server-samples-1.0.x/) | 1.0.x | 17 |
| [spring-authorization-server-samples-1.1.x](spring-authorization-server-samples-1.1.x/) | 1.1.x | 17 |
| [spring-authorization-server-samples-1.2.x](spring-authorization-server-samples-1.2.x/) | 1.2.x | 17 |
| [spring-authorization-server-samples-1.3.x](spring-authorization-server-samples-1.3.x/) | 1.3.x | 17 |
| [spring-authorization-server-samples-1.4.x](spring-authorization-server-samples-1.4.x/) | 1.4.x | 17 |
| [spring-authorization-server-samples-1.5.x](spring-authorization-server-samples-1.5.x/) | 1.5.x | 17 |

> 每个版本目录都是独立的 Gradle 多项目构建，根 `build.gradle` 通过 `subprojects` 块统一设置 JDK 版本。

## 1.5.x 示例一览

以最新 1.5.x 版本为例，共 7 个示例：

### 1. default-authorizationserver

最小化的授权服务器，展示 Spring Authorization Server 的核心用法。

- **端口：** `9000`
- **关键依赖：** `spring-boot-starter-web`、`spring-boot-starter-security`、`spring-security-oauth2-authorization-server`
- **要点：** 预注册了 `messaging-client` OAuth2 客户端，支持 authorization_code、refresh_token、client_credentials 授权类型。

### 2. demo-authorizationserver

功能更完善的授权服务器，展示了更多实际场景。

- **端口：** `9443`（HTTPS + mTLS）
- **关键依赖：** 额外引入 `spring-boot-starter-thymeleaf`、`spring-boot-starter-oauth2-client`、`spring-boot-starter-jdbc`、H2
- **要点：** 集成 Google/GitHub 第三方登录、JDBC 持久化客户端注册、自定义同意页面（Thymeleaf）、mTLS 双向认证。

### 3. demo-client

OAuth2 客户端示例，演示多种授权流程。

- **端口：** `8080`
- **关键依赖：** `spring-boot-starter-oauth2-client`、`spring-webflux`、Thymeleaf
- **要点：** 同时演示 authorization_code、client_credentials、device_code、mTLS 等多种 OAuth2 授权流程。

### 4. messages-resource

受保护的资源服务器。

- **端口：** `8443`（HTTPS + mTLS）
- **关键依赖：** `spring-boot-starter-oauth2-resource-server`
- **要点：** 通过授权服务器的 JWKS 端点验证 JWT 令牌、支持 mTLS 客户端证书认证。

### 5. users-resource

支持令牌交换（Token Exchange）的资源服务器。

- **端口：** `8091`
- **关键依赖：** `spring-boot-starter-oauth2-resource-server`、`spring-boot-starter-oauth2-client`
- **要点：** 演示 `urn:ietf:params:oauth:grant-type:token-exchange`（委托 Delegation 和模拟 Impersonation）令牌交换模式。

### 6. backend-for-spa-client

基于 Spring Cloud Gateway MVC 的 BFF（Backend For Frontend）模式。

- **端口：** `8080`
- **关键依赖：** `spring-cloud-starter-gateway-mvc`、`spring-boot-starter-oauth2-client`
- **要点：** 作为 SPA 的反向代理，使用 `TokenRelay` 过滤器向资源服务器透明中继令牌。

### 7. x509-certificate-generator

证书和密钥库生成工具。

- **端口：** 无（CLI 工具）
- **关键依赖：** Bouncy Castle（`bcpkix-jdk18on`、`bcprov-jdk18on`）
- **要点：** 生成完整的 PKI 证书链（Root CA → Intermediate CA → 终端实体证书），输出 PKCS12 密钥库和 PEM 证书，供其他示例的 mTLS 功能使用。

## 结构概览

```
v-samples/
├── spring-authorization-server-samples-0.4.x/
├── spring-authorization-server-samples-1.0.x/
├── spring-authorization-server-samples-1.1.x/
├── spring-authorization-server-samples-1.2.x/
├── spring-authorization-server-samples-1.3.x/
├── spring-authorization-server-samples-1.4.x/
└── spring-authorization-server-samples-1.5.x/
    ├── build.gradle              # 根构建文件，统一设置 subprojects JDK/版本
    ├── settings.gradle           # 多项目包含定义
    └── samples/
        ├── backend-for-spa-client/
        ├── default-authorizationserver/
        ├── demo-authorizationserver/
        ├── demo-client/
        ├── messages-resource/
        ├── users-resource/
        └── x509-certificate-generator/
```

## 运行环境

- JDK 17+（0.4.x 需要 JDK 1.8）
- Gradle 8.6+（wrapper 已包含）

## 学习路径建议

1. **入门：** 从 `default-authorizationserver` 开始，了解授权服务器的最小配置
2. **授权流程：** 运行 `demo-client` 配合 `default-authorizationserver`，体验不同 OAuth2 授权流程
3. **资源保护：** 运行 `messages-resource`，理解资源服务器如何验证令牌
4. **高级特性：** 探索 `demo-authorizationserver` 的第三方登录、JDBC 持久化、mTLS
5. **令牌交换：** 通过 `users-resource` 学习 Token Exchange 的委托和模拟模式
6. **现代架构：** 参考 `backend-for-spa-client` 了解 BFF 模式与 SPA 的配合
7. **安全通信：** 使用 `x509-certificate-generator` 生成证书，理解 mTLS 配置

## 相关资源

- [Spring Authorization Server 官方文档](https://docs.spring.io/spring-authorization-server/reference/)
- [Spring Security OAuth2 参考](https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html)
- [OAuth 2.1 规范草案](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
