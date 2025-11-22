# Bluebell 后端服务说明

## 项目简介
本仓库提供一个基于 **Gin** 的 Go 后端服务，主要包含用户注册、登录与基于 JWT 的简单鉴权示例。项目采用分层结构（配置/日志、DAO、Logic、Controller、Router），使用 **MySQL** 作为持久化存储，**Redis** 作为缓存与连接示例，并通过 **Snowflake** 算法生成分布式唯一 ID。

## 代码结构速览
- `main.go`：入口文件，负责加载配置、初始化日志/MySQL/Redis/Snowflake、注册路由并启动 HTTP 服务。
- `setting/`：配置加载与热更新封装（基于 Viper）。
- `logger/`：Gin 中间件与全局日志初始化封装（基于 zap）。
- `dao/`
  - `mysql/`：数据库连接管理与用户表访问（注册、登录校验、密码 MD5 加盐）。
  - `redis/`：Redis 客户端初始化与关闭。
- `models/`：数据库实体与请求参数定义；`create_table.sql` 提供用户表结构。
- `logic/`：业务逻辑层，封装注册与登录核心流程。
- `controller/`：HTTP 处理层，负责参数绑定校验、错误码与统一响应格式、注册/登录接口实现、验证器翻译器初始化。
- `middlewares/`：`JWTAuthMiddleware` 基于 `Authorization: Bearer <token>` 的鉴权中间件。
- `pkg/`：
  - `jwt/`：JWT 生成与解析封装（默认 2 小时过期）。
  - `snowflake/`：Snowflake ID 生成器初始化与使用。
- `router/`：Gin 路由注册，包含 `/signup`、`/login`、`/ping`（鉴权示例）及默认 404 处理。
- `conf/config.yaml`：示例配置文件，含服务端口、日志、MySQL、Redis 与 Snowflake 设置。

## 运行前准备
1. **数据库**：按 `models/create_table.sql` 创建 `bluebell` 库及 `user` 表；并确保 `conf/config.yaml` 中的 MySQL 连接信息与实际环境匹配。
2. **Redis**：确保 `conf/config.yaml` 中的 Redis 地址、端口、密码与实例一致。
3. **配置**：可直接使用 `conf/config.yaml` 或传入自定义配置路径（启动时作为第一个参数）。

## 本地运行
```bash
# 安装依赖（如需）
go mod tidy

# 使用示例配置启动
go run main.go conf/config.yaml
```
启动后服务默认监听 `:8081`，可在配置中调整 `port`。

## API 简要说明
- `POST /signup`
  - 请求体：`{"username": "foo", "password": "bar", "re_password": "bar"}`
  - 行为：校验参数并创建用户；用户名重复时返回 `CodeUserExist`。
- `POST /login`
  - 请求体：`{"username": "foo", "password": "bar"}`
  - 行为：校验凭据，成功返回 JWT 字符串；用户名不存在或密码错误分别返回对应错误码。
- `GET /ping`
  - 需在 `Authorization: Bearer <token>` 中携带登录生成的 JWT。
  - 行为：鉴权通过后返回 `{ "msg": "ok" }`。

## 错误码与响应格式
所有接口返回结构形如：
```json
{
  "code": 1000, // 参见 controller/code.go 中的 ResCode 定义
  "msg": "success",
  "data": {}
}
```
常见错误码：
- `CodeInvalidParam`：请求参数错误
- `CodeUserExist` / `CodeUserNotExist`
- `CodeInvalidPassword`：用户名或密码错误
- `CodeNeedLogin` / `CodeInvalidToken`：鉴权失败

## 其他提示
- JWT 过期时间默认 2 小时，密钥位于 `pkg/jwt/jwt.go` 中的 `mySecret` 常量，可按需更改。
- Snowflake 生成器的起始时间与机器 ID 可在配置文件的 `start_time`、`machine_id` 调整。
- 日志文件路径与滚动策略由 `log` 配置项控制，默认输出到项目根目录的 `web_app.log`。
