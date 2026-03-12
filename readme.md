# Boss 直聘 MCP 服务器

## 简介

这是一个基于 [模型上下文协议 (MCP)](https://modelcontextprotocol.io/introduction) 和 [FastMCP](https://github.com/jlowin/fastmcp) 构建的服务器，它为大型语言模型（LLM）提供与 Boss 直聘 API 交互的能力。通过本服务器，LLM 可以代替用户自动执行以下操作：

- 🔐 **自动登录**：二维码扫码登录，自动完成安全验证
- 💼 **搜索职位**：筛选和搜索工作岗位
- 👋 **发送问候**：向招聘者自动发送问候消息

## 本 Fork 的额外修正

相比上游版本，这个 fork 主要补了几处更适合本机开发和 Docker 常驻运行的改动：

- **CDP 优先连接宿主机 Chrome**：安全校验优先连接 `BOSS_CHROME_CDP_URL` 指向的真实 Chrome，减少纯容器浏览器带来的风控问题。
- **登录态持久化**：登录状态会自动落盘到 `BOSS_STATE_PATH`，进程重启后会尝试恢复。
- **持久化浏览器 Profile**：支持 `BOSS_USE_PERSISTENT_CONTEXT=true` 和 `BOSS_USER_DATA_DIR`，降低重复登录频率。
- **Cookie 提取更稳定**：`document.cookie` 读取失败时会自动回退到 `context.cookies()`，避免因为页面安全策略中断流程。
- **Docker 挂载更实用**：`docker-compose.yml` 已挂载源码、`data/` 和 `static/`，重启容器不会丢失登录态和运行时文件。

更细的运维说明见 [使用手册.md](使用手册.md)。

## 技术栈

- **[Python 3.12+](https://www.python.org/)**
- **[FastMCP](https://github.com/jlowin/fastmcp)**：现代化 MCP 服务器框架
- **[Playwright](https://playwright.dev/python/)**：有头/无头浏览器自动化，用于安全验证
- **[Requests](https://requests.readthedocs.io/)**：HTTP 请求库
- **[PyCryptodome](https://pycryptodome.readthedocs.io/)**：加密库，用于设备指纹生成

## 安装与部署

### 方式一：直接安装（推荐用于开发）

1. **克隆仓库**

   ```bash
   git clone https://github.com/Citrus086/mcp-bosszp.git
   cd mcp-bosszp
   ```

2. **安装依赖**

   ```bash
   pip install -r requirements.txt
   playwright install chromium
   ```

3. **运行服务器**

   ```bash
   python boss_zhipin_fastmcp_v2.py
   ```

### 方式二：Docker 部署（推荐用于常驻运行）

1. **先启动宿主机 Chrome 调试端口**

   ```bash
   open -na "Google Chrome" --args \
     --remote-debugging-port=9223 \
     --remote-debugging-address=0.0.0.0 \
     --user-data-dir=/absolute/path/to/mcp-bosszp/data/chrome-profile-host
   ```

2. **确认调试端口可访问**

   ```bash
   curl -sS http://127.0.0.1:9223/json/version
   ```

3. **使用 Docker Compose 启动**

   ```bash
   docker compose up -d
   ```

4. **检查运行状态**

   ```bash
   docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
   docker logs --tail 120 mcp-boss-zp
   ```

5. **或者使用 Docker 命令**

   ```bash
   docker build -t mcp-boss-zp .
   docker run \
     --name mcp-boss-zp \
     -p 8000:8000 \
     --add-host=host.docker.internal:host-gateway \
     -e BOSS_MCP_HOST=0.0.0.0 \
     -e BOSS_MCP_PORT=8000 \
     -e BOSS_STATE_PATH=/app/data/login_state.json \
     -e BOSS_HEADLESS=false \
     -e BOSS_USE_PERSISTENT_CONTEXT=true \
     -e BOSS_USER_DATA_DIR=/app/data/chrome-profile \
     -e BOSS_CHROME_CDP_URL=http://host.docker.internal:9223 \
     -v "$(pwd)/data:/app/data" \
     -v "$(pwd)/static:/app/static" \
     -v "$(pwd)/boss_zhipin_fastmcp_v2.py:/app/boss_zhipin_fastmcp_v2.py" \
     -v "$(pwd)/login_verifier.py:/app/login_verifier.py" \
     mcp-boss-zp
   ```

### 推荐环境变量

| 变量 | 默认/推荐值 | 说明 |
| --- | --- | --- |
| `BOSS_STATE_PATH` | `/app/data/login_state.json` | 登录态持久化文件 |
| `BOSS_HEADLESS` | `false` | 默认使用有头浏览器，更接近真实用户环境 |
| `BOSS_USE_PERSISTENT_CONTEXT` | `true` | 启用持久化浏览器上下文 |
| `BOSS_USER_DATA_DIR` | `/app/data/chrome-profile` | Playwright 持久化 Profile 目录 |
| `BOSS_CHROME_CDP_URL` | `http://host.docker.internal:9223` | 优先通过 CDP 连接宿主机 Chrome |
| `BOSS_CHROME_EXECUTABLE` | 留空或显式指定 | 可选，直接指定真实 Chrome 路径 |

### Docker Compose 当前挂载说明

默认 `docker-compose.yml` 已包含以下挂载：

- `./data:/app/data`：持久化登录态和容器内回退 Profile
- `./static:/app/static`：持久化二维码图片等静态文件
- `./boss_zhipin_fastmcp_v2.py:/app/boss_zhipin_fastmcp_v2.py`：本地改代码后重启容器即可生效
- `./login_verifier.py:/app/login_verifier.py`：辅助验证逻辑同步挂载

同时额外配置了：

- `extra_hosts: host.docker.internal:host-gateway`
- `restart: unless-stopped`

这样 Docker 容器可以连接宿主机 Chrome，并且重启后尽量保留运行状态。

## MCP 客户端配置

要在 MCP 客户端中使用此服务器，请添加类似配置：

```json
{
  "mcpServers": {
    "mcp-boss-zp": {
      "command": "python",
      "args": [
        "/path/to/boss_zhipin_fastmcp_v2.py"
      ],
      "disabled": false
    }
  }
}
```

**注意**

- 不需要预先配置 Cookie，服务器支持自动登录功能
- 首次使用需要通过二维码扫码登录
- Docker 场景下建议优先准备好宿主机 Chrome 的 CDP 端口

## 功能特性

### 1. 自动登录系统

服务器提供完全自动化的登录流程：

- **生成二维码**：自动生成登录二维码
- **后台监控**：非阻塞方式监控扫码状态
- **安全验证**：优先使用宿主机 Chrome CDP，失败时回退到持久化浏览器上下文
- **Cookie 管理**：自动获取并保存最终有效的 Cookie
- **状态持久化**：启动时恢复 `login_state.json`，状态变更后自动写回磁盘

#### 登录流程

```text
调用 login_full_auto
    ↓
生成二维码并返回图片 URL
    ↓
用户使用 Boss 直聘 APP 扫码
    ↓
后台自动监控扫码和确认状态
    ↓
自动完成安全验证（获取 __zp_stoken__）
    ↓
登录完成，Cookie 和状态自动保存
```

### 2. 可用资源

#### 登录信息查询

- **URI**：`boss-zp://login/info`
- **描述**：查看当前登录状态和 Cookie 信息

#### 推荐职位配置

- **URI**：`boss-zp://config`
- **描述**：获取工作经验、职位类型、薪资范围等配置参数

### 3. 可用工具

#### 自动登录

```python
login_full_auto()
```

完全自动化登录流程，生成二维码并后台监控登录状态。

#### 查看登录信息

```python
get_login_info_tool()
```

获取当前登录状态、Cookie 和 BST 参数。

#### 搜索推荐职位

```python
get_recommend_jobs_tool(
    page: int = 1,
    experience: str = "不限",  # 在校生、应届生、不限、一年以内、一到三年、三到五年、五到十年、十年以上
    job_type: str = "全职",    # 全职、兼职
    salary: str = "不限"       # 3k以下、3-5k、5-10k、10-20k、20-50k、50以上
)
```

获取推荐的工作岗位列表，支持中文参数，后端自动转换。

#### 向 HR 打招呼

```python
greet_boss_tool(
    security_id: str,
    job_id: str
)
```

向指定的招聘者和职位发送问候消息。

## 使用示例

### 1. 首次登录

```text
用户: 帮我登录 Boss 直聘
LLM: [调用 login_full_auto]
     已生成二维码: http://127.0.0.1:8000/static/qrcode_xxx.png
     请使用 Boss 直聘 APP 扫码登录

用户: [扫码并确认]
LLM: 登录成功！已获取有效 Cookie
```

### 2. 搜索职位

```text
用户: 帮我找一些 Python 后端的工作，要求 3-5 年经验，薪资 20-50k
LLM: [调用 get_recommend_jobs_tool]
     找到以下职位：
     1. 高级 Python 工程师 - 某科技公司 - 30-50k
     2. Python 后端开发 - 某互联网公司 - 25-40k
     ...
```

### 3. 向 HR 打招呼

```text
用户: 帮我给第一个职位的 HR 打个招呼
LLM: [调用 greet_boss_tool]
     已成功向 HR 发送问候消息！
```

## 技术亮点

### 非阻塞登录设计

- 使用 **threading** 实现后台监控，不阻塞主线程
- 登录过程中可以正常访问静态文件（二维码图片）
- 实时更新登录状态，支持状态查询
- 登录状态会自动持久化到磁盘，进程重启后会尝试恢复

### 自动安全验证

- 优先通过 `BOSS_CHROME_CDP_URL` 连接宿主机真实 Chrome，降低安全校验失败率
- `host.docker.internal` 连接失败时，会自动尝试回退到宿主机 IP
- 如果 CDP 不可用，会继续回退到 Playwright 持久化上下文或普通上下文
- `document.cookie` 读取失败时，会自动改用 `context.cookies()` 提取 `HttpOnly` Cookie
- 等待网络空闲后再提取 Cookie，确保 `__zp_stoken__` 尽可能完整

### 智能参数转换

- 支持中文参数输入（如 "三到五年"、"20-50k"）
- 后端自动转换为 API 所需的数字代码
- 提供配置资源供 LLM 参考

## 项目结构

```text
mcp-bosszp/
├── boss_zhipin_fastmcp_v2.py   # 主服务器文件
├── login_verifier.py           # 登录验证参考实现
├── data/                       # 本地登录态与浏览器 profile（运行时）
├── static/                     # 运行时生成的二维码图片
├── requirements.txt            # Python 依赖
├── Dockerfile                  # Docker 构建文件
├── docker-compose.yml          # Docker Compose 配置
├── 使用手册.md                  # 本 fork 的部署与运维说明
└── readme.md                   # 项目文档
```

## 开发与贡献

欢迎提交 Issue 和 Pull Request。

### 本地开发

```bash
pip install -r requirements.txt
playwright install chromium
python boss_zhipin_fastmcp_v2.py
```

### Docker + CDP 调试

```bash
# 1. 启动带远程调试端口的宿主机 Chrome
open -na "Google Chrome" --args \
  --remote-debugging-port=9223 \
  --remote-debugging-address=0.0.0.0 \
  --user-data-dir=/Users/yourname/path/to/mcp-bosszp/data/chrome-profile-host

# 2. 启动容器
docker compose up -d

# 3. 触发登录流程
mcporter call bosszhipin.login_full_auto --output json
mcporter call bosszhipin.get_login_info_tool --output json
```

如果看到 `cookies_detail` 中已经包含 `__zp_stoken__`，说明安全校验链路已经完成。

### 调试模式

这个 fork 默认已经偏向有头模式。如果你需要显式控制，建议使用环境变量：

```bash
export BOSS_HEADLESS=false
export BOSS_USE_PERSISTENT_CONTEXT=true
export BOSS_USER_DATA_DIR=./data/chrome-profile
```

如果你想强制指定真实 Chrome，可再加上：

```bash
export BOSS_CHROME_EXECUTABLE="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
```

## 待办事项

- [x] 提供访问 Boss 直聘推荐工作列表的资源
- [x] 提供打招呼的资源
- [x] 自动登录功能
- [x] 安全验证自动化
- [x] Docker 构建方式
- [ ] 提供获取消息信息的资源
- [ ] 更多筛选条件支持

## 许可证

[MIT License](LICENSE)

## 致谢

- [FastMCP](https://github.com/jlowin/fastmcp) - 现代化 MCP 框架
- [Model Context Protocol](https://modelcontextprotocol.io/) - MCP 标准
- [Playwright](https://playwright.dev/) - 浏览器自动化工具
