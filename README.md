# SSOSystem

基于 Spring Boot 3.3.2 和 Spring Security OAuth2 Authorization Server 的单点登录（SSO）授权服务器系统。

## 项目简介

SSOSystem 是一个完整的 OAuth2 授权服务器实现，支持标准的 OAuth2 授权码流程和 OpenID Connect (OIDC)。该项目使用 PostgreSQL 数据库存储用户信息、客户端配置和授权数据，为多个客户端应用提供统一的身份认证和授权服务。

### 主要特性

- ✅ OAuth2 授权码模式 (Authorization Code Flow)
- ✅ OAuth2 刷新令牌 (Refresh Token)
- ✅ OpenID Connect (OIDC) 支持
- ✅ 基于 JDBC 的数据持久化
- ✅ RSA 密钥对生成用于 JWT 签名
- ✅ 用户授权同意管理
- ✅ 客户端动态注册
- ✅ 表单登录认证

## 技术栈

- **Java**: 21
- **Spring Boot**: 3.3.2
- **Spring Security**: 提供安全认证和授权
- **Spring Security OAuth2 Authorization Server**: OAuth2/OIDC 授权服务器实现
- **PostgreSQL**: 数据库存储
- **Maven**: 项目构建工具

## 环境要求

- JDK 21 或更高版本
- Maven 3.6+
- PostgreSQL 12+
- 操作系统：Windows / macOS / Linux

## 项目结构

```
SSOSystem/
├── src/
│   ├── main/
│   │   ├── java/com/rongxii/sso/
│   │   │   ├── Main.java                    # 应用程序入口
│   │   │   └── config/
│   │   │       └── AuthorizationServerConfig.java  # OAuth2 授权服务器配置
│   │   └── resources/
│   │       ├── application.yml              # 应用配置文件
│   │       └── schema.sql                   # 数据库初始化脚本
│   └── test/
│       └── java/                            # 测试代码（待添加）
├── pom.xml                                  # Maven 项目配置
├── .gitignore                               # Git 忽略文件配置
└── AGENTS.md                                # 项目开发指南
```

## 快速开始

### 1. 数据库准备

#### 创建数据库

使用 PostgreSQL 创建数据库：

```sql
CREATE DATABASE chenergou;
```

#### 创建数据库用户（可选）

如果需要创建专门的用户：

```sql
CREATE USER chenergou WITH PASSWORD '00000000';
GRANT ALL PRIVILEGES ON DATABASE chenergou TO chenergou;
```

### 2. 配置数据库连接

编辑 `src/main/resources/application.yml` 文件，根据你的 PostgreSQL 配置修改数据库连接信息：

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/chenergou
    username: chenergou
    password: 00000000
    driver-class-name: org.postgresql.Driver
```

### 3. 安装依赖

在项目根目录执行：

```bash
mvn clean install
```

### 4. 运行应用

使用 Maven 运行应用：

```bash
mvn spring-boot:run
```

或者先打包再运行：

```bash
mvn clean package
java -jar target/SSOSystem-1.0-SNAPSHOT.jar
```

应用启动后，将在 `http://localhost:9000` 运行。

## 详细使用方法

### 默认配置

系统启动时会自动初始化以下默认数据：

#### 默认客户端

- **客户端 ID**: `demo-client`
- **客户端密钥**: `demo-secret`
- **授权类型**: Authorization Code, Refresh Token
- **回调地址**:
  - `http://localhost:8081/login/oauth2/code/demo-client`
  - `http://localhost:8081/authorized`
- **授权范围**: `openid`, `profile`
- **需要授权同意**: 是

#### 默认用户

- **用户名**: `user`
- **密码**: `password`
- **角色**: `USER`

### OAuth2 授权流程

#### 1. 获取授权码

访问授权端点：

```
http://localhost:9000/oauth2/authorize?response_type=code&client_id=demo-client&scope=openid profile&redirect_uri=http://localhost:8081/authorized
```

**流程说明**：
1. 系统会跳转到登录页面 (`/login`)
2. 使用默认用户登录（用户名: `user`, 密码: `password`）
3. 系统会显示授权同意页面
4. 用户同意授权后，会重定向到回调地址并附带授权码

#### 2. 使用授权码获取访问令牌

使用 POST 请求令牌端点：

```bash
curl -X POST http://localhost:9000/oauth2/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "demo-client:demo-secret" \
  -d "grant_type=authorization_code" \
  -d "code=YOUR_AUTHORIZATION_CODE" \
  -d "redirect_uri=http://localhost:8081/authorized"
```

**响应示例**：

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "scope": "openid profile",
  "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 299
}
```

#### 3. 使用刷新令牌获取新的访问令牌

```bash
curl -X POST http://localhost:9000/oauth2/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "demo-client:demo-secret" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=YOUR_REFRESH_TOKEN"
```

### OIDC 端点

系统支持以下 OIDC 端点：

- **授权端点**: `http://localhost:9000/oauth2/authorize`
- **令牌端点**: `http://localhost:9000/oauth2/token`
- **JWKS 端点**: `http://localhost:9000/.well-known/jwks.json`
- **注销端点**: `http://localhost:9000/oauth2/logout`
- **OIDC 配置**: `http://localhost:9000/.well-known/oauth-authorization-server`

### 添加新客户端

可以通过修改 `AuthorizationServerConfig.java` 中的 `seedDefaults` 方法来添加新的客户端：

```java
RegisteredClient newClient = RegisteredClient.withId(UUID.randomUUID().toString())
    .clientId("your-client-id")
    .clientSecret(passwordEncoder.encode("your-client-secret"))
    .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
    .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
    .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
    .redirectUri("http://your-redirect-uri")
    .scope(OidcScopes.OPENID)
    .scope("profile")
    .clientSettings(ClientSettings.builder().requireAuthorizationConsent(true).build())
    .build();
registeredClientRepository.save(newClient);
```

### 添加新用户

可以通过修改 `AuthorizationServerConfig.java` 中的 `seedDefaults` 方法来添加新用户：

```java
if (!userDetailsManager.userExists("newuser")) {
    userDetailsManager.createUser(User.withUsername("newuser")
            .password(passwordEncoder.encode("newpassword"))
            .roles("USER")
            .build());
}
```

## 数据库表结构

系统使用以下数据库表：

1. **users**: 用户信息表
2. **authorities**: 用户权限表
3. **oauth2_registered_client**: OAuth2 客户端注册表
4. **oauth2_authorization**: OAuth2 授权记录表
5. **oauth2_authorization_consent**: OAuth2 授权同意表

详细的表结构定义请参考 `src/main/resources/schema.sql` 文件。

## 开发指南

### 构建命令

```bash
# 完整构建（包括测试）
mvn clean package

# 跳过测试快速构建
mvn -DskipTests package

# 运行测试
mvn test

# 清理构建产物
mvn clean
```

### 代码规范

- 使用 4 空格缩进
- 类名使用 UpperCamelCase
- 方法和变量名使用 lowerCamelCase
- 常量使用 UPPER_SNAKE_CASE
- 包名使用小写字母

### 安全建议

- 不要将数据库密码等敏感信息提交到版本控制系统
- 生产环境建议使用环境变量或配置中心管理敏感配置
- 定期更新依赖包以修复安全漏洞
- 使用 HTTPS 保护授权服务器

## 常见问题

### 1. 数据库连接失败

检查 PostgreSQL 服务是否启动，以及 `application.yml` 中的数据库配置是否正确。

### 2. 端口被占用

如果 9000 端口被占用，可以在 `application.yml` 中修改 `server.port` 配置。

### 3. 授权码过期

授权码的有效期较短（默认 5 分钟），需要在获取后立即使用。

### 4. JWT 验证失败

确保使用正确的 JWKS 端点 (`http://localhost:9000/.well-known/jwks.json`) 来验证 JWT 签名。

## 许可证

本项目仅供学习和研究使用。

## 联系方式

如有问题或建议，请通过项目 Issues 联系。