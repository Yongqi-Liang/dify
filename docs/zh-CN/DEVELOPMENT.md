# 本地开发调试指南

本指南将帮助您在本地计算机上搭建 Dify 开发环境，以便进行代码开发和调试。

## 开发环境选择

Dify 提供三种本地开发方式，您可以根据自己的需求选择：

1. **源码方式**：直接在本地安装依赖并运行（推荐用于日常开发）
2. **DevContainer 方式**：使用 VS Code DevContainer 或 GitHub Codespaces（推荐用于快速开始）
3. **Docker Compose 方式**：适用于生产环境部署测试

本指南重点介绍前两种开发方式。如果您只想快速体验 Dify 而不进行开发，请参考[快速启动](README.md#快速启动)。

## 方式一：源码开发（推荐）

### 系统要求

在开始之前，请确保您的计算机满足以下要求：

**硬件要求**
- CPU >= 2 Core
- RAM >= 4 GiB（推荐 8 GiB 以上用于开发）

**软件要求**

后端开发：
- Python >= 3.11
- [uv](https://docs.astral.sh/uv/) 包管理器

前端开发：
- [Node.js](https://nodejs.org) >= v22.11.x
- [pnpm](https://pnpm.io) >= v10.x

中间件服务（通过 Docker 运行）：
- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### 第一步：启动中间件服务

Dify 依赖 PostgreSQL、Redis 和 Weaviate 等中间件服务，我们使用 Docker Compose 来管理这些服务。

```bash
cd docker
cp middleware.env.example middleware.env
# 如果您不使用 PostgreSQL，请将 profile 改为 mysql
# 如果您不使用 Weaviate，请将 profile 改为其他向量数据库
docker compose -f docker-compose.middleware.yaml --profile postgresql --profile weaviate -p dify up -d
```

### 第二步：配置后端服务

#### 1. 进入 API 目录

```bash
cd ../api
```

#### 2. 复制环境变量文件

```bash
cp .env.example .env
```

#### 3. 生成 SECRET_KEY

**Linux 系统：**
```bash
sed -i "/^SECRET_KEY=/c\SECRET_KEY=$(openssl rand -base64 42)" .env
```

**macOS 系统：**
```bash
secret_key=$(openssl rand -base64 42)
sed -i '' "/^SECRET_KEY=/c\\
SECRET_KEY=${secret_key}" .env
```

> **重要提示**：如果前端和后端运行在不同的子域名下，请将 `COOKIE_DOMAIN` 设置为站点的顶级域名（例如 `example.com`）。前端和后端必须在同一顶级域名下才能共享认证 cookie。

#### 4. 安装 uv 包管理器

```bash
pip install uv
# 或者在 macOS 上使用
brew install uv
```

#### 5. 安装 Python 依赖

```bash
uv sync --dev
```

#### 6. 执行数据库迁移

首次启动前，需要将数据库迁移到最新版本：

```bash
uv run flask db upgrade
```

#### 7. 启动后端服务

```bash
uv run flask run --host 0.0.0.0 --port=5001 --debug
```

后端服务现在应该运行在 `http://localhost:5001`。

#### 8. 启动 Celery Worker（可选）

如果您需要处理和调试异步任务（例如数据集导入和文档索引），请启动 worker 服务：

```bash
uv run celery -A app.celery worker -P threads -c 2 --loglevel INFO -Q dataset,priority_dataset,priority_pipeline,pipeline,mail,ops_trace,app_deletion,plugin,workflow_storage,conversation,workflow,schedule_poller,schedule_executor,triggered_workflow_dispatcher,trigger_refresh_executor,retention
```

如果您还想调试 Celery 定时任务，可以在另一个终端中运行以下命令启动 beat 服务：

```bash
uv run celery -A app.celery beat
```

### 第三步：配置前端服务

#### 1. 进入 web 目录

```bash
cd ../web
```

#### 2. 安装前端依赖

```bash
pnpm install
```

#### 3. 配置环境变量

创建并配置环境变量文件：

```bash
cp .env.example .env.local
```

编辑 `.env.local` 文件，根据您的需求修改以下值：

```bash
# 对于生产发布，将其改为 PRODUCTION
NEXT_PUBLIC_DEPLOY_ENV=DEVELOPMENT
# 部署版本，SELF_HOSTED
NEXT_PUBLIC_EDITION=SELF_HOSTED
# 控制台应用的基础 URL
NEXT_PUBLIC_API_PREFIX=http://localhost:5001/console/api
NEXT_PUBLIC_COOKIE_DOMAIN=
# Web App 的 URL
NEXT_PUBLIC_PUBLIC_API_PREFIX=http://localhost:5001/api

# SENTRY（可选）
NEXT_PUBLIC_SENTRY_DSN=
```

> **重要提示**：
> 1. 如果前端和后端运行在不同的子域名下，请设置 `NEXT_PUBLIC_COOKIE_DOMAIN=1`。前端和后端必须在同一顶级域名下才能共享认证 cookie。
> 2. 必须将 `NEXT_PUBLIC_API_PREFIX` 和 `NEXT_PUBLIC_PUBLIC_API_PREFIX` 设置为正确的后端 API URL。

#### 4. 启动开发服务器

```bash
pnpm run dev
```

前端服务现在应该运行在 `http://localhost:3000`。

#### 5. 访问应用

在浏览器中打开 [http://localhost:3000](http://localhost:3000) 即可访问 Dify 控制台并开始初始化设置。

### 第四步：开始开发

现在您已经成功搭建了 Dify 的本地开发环境！

- 前端代码修改会自动热重载
- 后端代码修改后需要重启 Flask 服务（使用 `--debug` 模式时会自动重载）
- 您可以在 `app` 目录下编辑前端页面
- 您可以在 `api` 目录下编辑后端代码

## 方式二：使用 DevContainer 开发

DevContainer 提供了一个完全配置好的开发环境，可以让您快速开始开发，无需手动配置各种依赖。

### 优点

- **统一的开发环境**：确保所有开发者在相同的环境中开发，减少"在我的机器上可以运行"类型的问题
- **快速启动**：新开发者只需几个简单步骤即可设置开发环境，无需花费大量时间进行环境配置
- **隔离性**：DevContainer 将项目与主机操作系统隔离，减少操作系统更新或其他应用程序安装影响开发环境的机会

### 缺点

- **学习曲线**：对于不熟悉 Docker 和 VS Code 的开发者，使用 DevContainer 可能有些复杂
- **性能影响**：虽然通常很小，但在 DevContainer 内运行的程序可能会比直接在主机上运行稍慢

### 使用 GitHub Codespaces

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/langgenius/dify)

点击上面的按钮即可在 GitHub Codespaces 中打开此项目。

更多信息请查看 [GitHub 文档](https://docs.github.com/zh/free-pro-team@latest/github/developing-online-with-codespaces/creating-a-codespace#creating-a-codespace)。

### 使用 VS Code DevContainer

[![Open in Dev Containers](https://img.shields.io/static/v1?label=Dev%20Containers&message=Open&color=blue&logo=visualstudiocode)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/langgenius/dify)

如果您已安装 VS Code，可以点击上面的按钮在 VS Code Dev Containers 中打开此项目。

您可以在 [Dev Containers 文档](https://code.visualstudio.com/docs/devcontainers/containers)中了解更多信息。

### 故障排除

如果您在 Codespaces 中打开此项目时看到如下错误消息：

![troubleshooting](../../.devcontainer/troubleshooting.png)

一个简单的解决方法是将 `/signin` 端点更改为另一个，然后使用 GitHub 帐户登录并关闭选项卡，然后将其更改回 `/signin` 端点。这样一切都会正常。原因是 `signin` 端点在 Codespaces 中不被允许，详细信息可以在[这里](https://github.com/orgs/community/discussions/5204)找到。

## 开发调试技巧

### 后端调试

#### 1. 使用 IDE 调试

**VS Code 调试配置示例（`.vscode/launch.json`）：**

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: Flask",
      "type": "python",
      "request": "launch",
      "module": "flask",
      "env": {
        "FLASK_APP": "app.py",
        "FLASK_DEBUG": "1"
      },
      "args": [
        "run",
        "--host=0.0.0.0",
        "--port=5001"
      ],
      "jinja": true,
      "justMyCode": false
    }
  ]
}
```

#### 2. 查看日志

后端日志会输出到终端。如果使用 Docker Compose 运行，可以使用：

```bash
docker compose logs -f api
```

#### 3. 数据库调试

您可以使用任何 PostgreSQL 客户端连接到本地数据库：

```
Host: localhost
Port: 5432
Database: dify
User: postgres
Password: difyai123456
```

### 前端调试

#### 1. 使用浏览器开发工具

所有现代浏览器都内置了开发者工具，可以用于调试 React 应用：

- Chrome DevTools
- Firefox Developer Tools
- Safari Web Inspector

#### 2. React Developer Tools

安装 [React Developer Tools](https://react.dev/learn/react-developer-tools) 浏览器扩展以获得更好的 React 调试体验。

#### 3. 查看网络请求

使用浏览器开发工具的 Network 选项卡查看前端与后端之间的 API 请求。

#### 4. VS Code 调试

如果您想在 VS Code 中调试前端代码，可以安装 [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) 扩展。

### Celery 任务调试

#### 1. 监控 Celery 任务

使用 Celery Flower 监控工具：

```bash
uv run celery -A app.celery flower
```

访问 `http://localhost:5555` 查看任务状态。

#### 2. 查看任务日志

Celery worker 的日志会输出到终端，包含任务执行的详细信息。

## 代码质量检查

### 后端

在提交代码之前，请运行以下命令确保代码质量：

```bash
# 代码格式化和 lint 检查
../dev/reformat               # 运行所有格式化工具和 linters
uv run ruff check --fix ./    # 修复 linting 问题
uv run ruff format ./         # 格式化代码
uv run basedpyright .         # 类型检查

# 运行测试
uv run pytest                           # 运行所有测试
uv run pytest tests/unit_tests/         # 仅运行单元测试
uv run pytest tests/integration_tests/  # 运行集成测试
```

或者使用 Makefile：

```bash
make lint           # 运行 lint 检查
make type-check     # 运行类型检查
```

### 前端

```bash
cd web

# 代码检查和格式化
pnpm lint:fix       # 修复 linting 问题
pnpm type-check:tsgo # TypeScript 类型检查

# 运行测试
pnpm test           # 运行所有测试
```

## 常见问题

### 1. 端口冲突

如果默认端口已被占用，您可以修改端口：

**后端（在 `api/.env` 中）：**
```bash
# 修改 Flask 启动命令中的端口
uv run flask run --host 0.0.0.0 --port=5002 --debug
```

**前端：**
```bash
# 使用自定义端口启动
pnpm run dev -- -p 3001
```

### 2. 数据库连接失败

确保 Docker 中的中间件服务正在运行：

```bash
cd docker
docker compose -f docker-compose.middleware.yaml ps
```

如果服务未运行，启动它们：

```bash
docker compose -f docker-compose.middleware.yaml --profile postgresql --profile weaviate -p dify up -d
```

### 3. 前端无法连接后端

检查 `web/.env.local` 中的 API 地址配置是否正确：

```bash
NEXT_PUBLIC_API_PREFIX=http://localhost:5001/console/api
NEXT_PUBLIC_PUBLIC_API_PREFIX=http://localhost:5001/api
```

### 4. Python 依赖安装失败

如果 `uv sync` 失败，尝试：

```bash
# 清除缓存并重新安装
uv cache clean
uv sync --dev
```

### 5. Node.js 依赖安装失败

如果 `pnpm install` 失败，尝试：

```bash
# 清除缓存并重新安装
pnpm store prune
pnpm install
```

### 6. Celery worker 无法启动

确保 Redis 服务正在运行：

```bash
docker ps | grep redis
```

检查 `.env` 文件中的 Redis 连接配置。

## 下一步

- 查看[贡献指南](./CONTRIBUTING.md)了解如何为 Dify 做出贡献
- 访问 [Dify 官方文档](https://docs.dify.ai) 了解更多功能和使用方法
- 加入 [Discord 社区](https://discord.gg/8Tpq4AcN9c)与其他开发者交流

## 获取帮助

如果您在开发过程中遇到问题：

1. 查看本文档的[常见问题](#常见问题)部分
2. 在 [GitHub Issues](https://github.com/langgenius/dify/issues) 中搜索类似问题
3. 在 [GitHub Discussions](https://github.com/langgenius/dify/discussions) 中提问
4. 加入 [Discord](https://discord.gg/8Tpq4AcN9c) 与社区成员交流
