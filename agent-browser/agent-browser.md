# agent-browser — AI 代理浏览器自动化完全指南

> **版本**: 基于 agent-browser v0.16.x（2026年3月）
> **官网**: https://agent-browser.dev
> **GitHub**: https://github.com/vercel-labs/agent-browser
> **适用平台**: Claude Code、Cursor、GitHub Copilot、OpenAI Codex、Google Gemini 及任何能运行 shell 命令的 AI 代理

---

## 产品概述

agent-browser 是专为 AI 代理设计的无头浏览器自动化 CLI 工具，由 Vercel Labs 开发。

**核心优势：**
- **极致 Token 效率**：文本输出约 200-400 tokens，相比完整 DOM 的 3000-5000 tokens 减少 93%
- **Ref 引用系统**：快照返回带唯一引用的无障碍树，实现确定性元素选择
- **高性能架构**：原生 Rust CLI 提供亚毫秒级命令解析
- **功能完整**：50+ 命令覆盖导航、表单、截图、网络、存储等全场景
- **会话隔离**：支持多个独立浏览器实例，各自维护独立认证状态

---

## 安装

```bash
# 方法1：全局安装（推荐，性能最佳）
npm install -g agent-browser
agent-browser install              # 下载 Chromium

# 方法2：无需安装试用
npx agent-browser install
npx agent-browser open example.com

# 方法3：macOS Homebrew
brew install agent-browser
agent-browser install

# 方法4：项目级安装（版本锁定）
npm install agent-browser
npx agent-browser open example.com

# Linux 系统依赖
agent-browser install --with-deps

# 为 AI 编码助手安装技能集成
npx skills add vercel-labs/agent-browser
```

**自定义浏览器路径：**
```bash
# 使用自定义 Chrome 路径
agent-browser --executable-path /path/to/chromium open example.com

# 环境变量方式
export AGENT_BROWSER_EXECUTABLE_PATH=/path/to/chromium
```

---

## 核心工作流：Navigate → Snapshot → Interact

```bash
# 第1步：导航到页面
agent-browser open https://example.com

# 第2步：获取交互元素快照（带 ref 引用）
agent-browser snapshot -i
# 输出示例：
# - heading "Example Domain" [ref=e1]
# - link "More information..." [ref=e2]
# - button "Submit" [ref=e3]
# - input "Email" [ref=e4]

# 第3步：使用 ref 引用进行交互
agent-browser click @e2
agent-browser fill @e4 "test@example.com"
agent-browser click @e3

# 第4步：每次页面变化后必须重新快照！
agent-browser snapshot -i
```

**⚠️ 关键原则：Ref 在页面导航或 DOM 变化后立即失效，必须重新快照。**

---

## 完整命令参考

### 导航命令

```bash
agent-browser open <url>        # 打开 URL（别名：goto、navigate）
agent-browser back              # 后退
agent-browser forward           # 前进
agent-browser reload            # 刷新页面
agent-browser close             # 关闭浏览器（别名：quit、exit）
```

### 交互命令

```bash
# 点击
agent-browser click <sel>              # 单击元素
agent-browser click @e1 --new-tab     # 点击并在新标签页打开
agent-browser dblclick <sel>          # 双击
agent-browser focus <sel>             # 聚焦元素
agent-browser hover <sel>             # 悬停

# 文本输入
agent-browser fill <sel> "text"       # 清空后填写
agent-browser type <sel> "text"       # 不清空直接输入
agent-browser keyboard type "text"    # 在当前焦点处输入
agent-browser keyboard inserttext "text" # 插入文本（不触发按键事件）

# 键盘操作
agent-browser press Enter             # 按下 Enter
agent-browser press Control+a         # 按下组合键
agent-browser press Tab               # 按下 Tab
agent-browser keydown Shift           # 按住 Shift
agent-browser keyup Shift             # 释放 Shift

# 选择与复选
agent-browser check <sel>             # 勾选复选框
agent-browser uncheck <sel>           # 取消勾选
agent-browser select <sel> "value"    # 选择下拉菜单选项

# 滚动
agent-browser scroll down 500         # 向下滚动 500px
agent-browser scroll up               # 向上滚动
agent-browser scroll left 300         # 向左滚动
agent-browser scroll right            # 向右滚动
agent-browser scrollintoview <sel>    # 滚动元素到视口

# 拖放与文件
agent-browser drag @e1 @e2            # 拖拽
agent-browser upload @e1 file.pdf     # 上传文件
```

### 快照命令

```bash
agent-browser snapshot              # 完整无障碍树
agent-browser snapshot -i           # 仅交互元素（推荐）
agent-browser snapshot -C           # 包含光标可交互元素（cursor:pointer、onclick、tabindex）
agent-browser snapshot -c           # 紧凑格式（移除空结构元素）
agent-browser snapshot -d 3         # 限制树深度为 3
agent-browser snapshot -s "#main"   # 限定到 CSS 选择器范围
agent-browser snapshot --json       # JSON 格式输出（脚本用）
```

### 截图与输出

```bash
agent-browser screenshot page.png           # 截图保存
agent-browser screenshot                    # 截图到临时目录
agent-browser screenshot --full             # 全页面截图
agent-browser screenshot --annotate         # 带编号标签的注释截图（数字对应 @eN）
agent-browser pdf report.pdf               # 保存为 PDF
```

### 信息获取

```bash
agent-browser get text <sel>       # 提取文本内容
agent-browser get html <sel>       # 获取 innerHTML
agent-browser get value <sel>      # 获取输入框值
agent-browser get attr <sel> href  # 获取属性
agent-browser get title            # 获取页面标题
agent-browser get url              # 获取当前 URL
agent-browser get count <sel>      # 统计匹配元素数量
agent-browser get box <sel>        # 获取边界框坐标
agent-browser get styles <sel>     # 获取计算样式
```

### 状态检查

```bash
agent-browser is visible <sel>     # 检查元素可见性
agent-browser is enabled <sel>     # 检查元素是否可用
agent-browser is checked <sel>     # 检查复选框状态
```

### 语义定位器

```bash
# 语法：find <定位类型> <值> <动作> [值]
agent-browser find role button click --name "Submit"
agent-browser find label "Email" fill "test@example.com"
agent-browser find text "Learn more" click
agent-browser find placeholder "Search..." fill "query"
agent-browser find alt "Logo" click
agent-browser find title "Help" click
agent-browser find testid "submit-btn" click

# 精确匹配
agent-browser find text "Submit" click --exact

# 位置过滤
agent-browser find first ".button" click
agent-browser find last ".button" click
agent-browser find nth 2 ".button" click
```

### 等待命令

```bash
agent-browser wait "#element"              # 等待元素出现
agent-browser wait 2000                    # 等待 2000ms
agent-browser wait --text "Loading..."     # 等待文本出现
agent-browser wait --url "**/dashboard"    # 等待 URL 匹配
agent-browser wait --load networkidle      # 等待网络空闲
agent-browser wait --load load             # 等待 load 事件
agent-browser wait --load domcontentloaded # 等待 DOMContentLoaded
agent-browser wait --fn "document.readyState === 'complete'" # 等待 JS 条件
agent-browser wait --download /path/file   # 等待下载完成
```

### Cookie 与存储

```bash
# Cookies
agent-browser cookies                      # 获取所有 cookies
agent-browser cookies set name value       # 设置 cookie
agent-browser cookies clear                # 清除所有 cookies

# localStorage
agent-browser storage local                # 获取所有数据
agent-browser storage local <key>          # 获取特定键
agent-browser storage local set key value  # 设置值
agent-browser storage local clear          # 清除所有

# sessionStorage（同 local，替换关键字）
agent-browser storage session
agent-browser storage session set key value
agent-browser storage session clear
```

### 网络控制

```bash
agent-browser network route <url>             # 拦截请求
agent-browser network route <url> --abort     # 阻断请求
agent-browser network route <url> --body <json>  # 模拟响应
agent-browser network unroute [url]           # 移除路由
agent-browser network requests                # 查看网络请求
agent-browser network requests --clear        # 清除请求日志
agent-browser network requests --filter api   # 过滤请求
```

### 标签页与框架

```bash
# 标签页
agent-browser tab                  # 列出所有标签页
agent-browser tab new [url]        # 打开新标签页
agent-browser tab 2                # 切换到第 2 个标签页
agent-browser tab close [n]        # 关闭标签页
agent-browser window new           # 打开新浏览器窗口

# 框架
agent-browser frame <sel>          # 切换到 iframe
agent-browser frame main           # 返回主框架
```

### 对话框处理

```bash
agent-browser dialog accept "text"  # 接受对话框（输入文本可选）
agent-browser dialog dismiss         # 关闭对话框
```

### 浏览器设置

```bash
agent-browser set viewport 1920 1080 2   # 设置视口和缩放
agent-browser set device "iPhone 14"     # 模拟设备
agent-browser set geo 37.7749 -122.4194  # 设置地理位置
agent-browser set offline on             # 切换离线模式
agent-browser set headers '{"X-Custom": "value"}' # 设置 HTTP 头
agent-browser set credentials user pass  # HTTP 基本认证
agent-browser set media dark             # 模拟颜色方案
```

### 鼠标精确控制

```bash
agent-browser mouse move 500 300    # 移动鼠标到坐标
agent-browser mouse down            # 按下鼠标
agent-browser mouse up              # 释放鼠标
agent-browser mouse wheel 100 0     # 滚轮（dy dx）
```

### JavaScript 执行

```bash
agent-browser eval "document.title"

# 复杂 JS 用 --stdin 避免 shell 转义问题（推荐）
agent-browser eval --stdin <<'EVALEOF'
JSON.stringify(Array.from(document.querySelectorAll("img")).map(i => i.src))
EVALEOF
```

### 下载管理

```bash
agent-browser download @e1 /path/file.pdf    # 触发下载
agent-browser wait --download /path/file     # 等待下载完成

# 设置默认下载目录
export AGENT_BROWSER_DOWNLOAD_PATH=/downloads
```

### 调试与跟踪

```bash
# 控制台与错误
agent-browser console              # 查看控制台消息
agent-browser console --clear      # 清除控制台
agent-browser errors               # 查看页面错误
agent-browser errors --clear       # 清除错误

# 录制与追踪
agent-browser trace start [path]   # 开始记录追踪
agent-browser trace stop trace.zip # 停止并保存追踪
agent-browser record start vid.webm # 开始录制视频（WebM）
agent-browser record stop          # 停止录制
agent-browser record restart new.webm # 重置录制

# 高亮
agent-browser highlight @e1        # 高亮元素
```

### 认证保险库

```bash
# 保存登录凭据（使用 --password-stdin 更安全）
echo "MyP@ssword" | agent-browser auth save myapp \
  --url https://app.example.com/login \
  --username user@example.com \
  --password-stdin

# 带自定义选择器
agent-browser auth save myapp \
  --url https://app.example.com/login \
  --username user@example.com \
  --password "MyP@ssword" \
  --username-selector "#email" \
  --password-selector "#password" \
  --submit-selector "button[type=submit]"

# 使用已保存凭据登录
agent-browser auth login myapp

# 管理认证配置
agent-browser auth list            # 列出所有配置
agent-browser auth show myapp      # 显示元数据（不含密码）
agent-browser auth delete myapp    # 删除配置
```

### 状态管理

```bash
agent-browser state save ./auth.json       # 保存认证状态
agent-browser state load ./auth.json       # 加载状态
agent-browser state list                   # 列出所有状态
agent-browser state show session.json      # 显示状态摘要
agent-browser state rename old new         # 重命名状态
agent-browser state clear my-session       # 清除指定会话状态
agent-browser state clear --all            # 清除所有状态
agent-browser state clean --older-than 7   # 删除 7 天以上的状态
```

### 会话管理

```bash
agent-browser session               # 显示当前会话名
agent-browser session list          # 列出所有活动会话
```

---

## 选择器类型

### 1. Ref 引用（推荐用于 AI 代理）

```bash
agent-browser click @e1
agent-browser fill @e3 "value"
agent-browser get text @e2
```

**优势**：确定性、快速（无需 DOM 重查询）、AI 友好

### 2. CSS 选择器

```bash
agent-browser click "#submit"
agent-browser click ".btn-primary"
agent-browser click "div > button"
agent-browser click "[data-testid='submit']"
```

### 3. 文本与 XPath

```bash
agent-browser click "text=Submit"
agent-browser click "xpath=//button[@type='submit']"
```

### 4. 语义定位器

```bash
agent-browser find role button click --name "Submit"
agent-browser find label "Email" fill "test@example.com"
agent-browser find placeholder "Search" fill "query"
agent-browser find testid "submit-btn" click
```

---

## 快照系统详解

```bash
# 推荐：仅获取交互元素
agent-browser snapshot -i

# 包含现代框架中的自定义点击元素
agent-browser snapshot -C

# 组合选项：交互+自定义可点击+紧凑格式
agent-browser snapshot -i -C -c

# 限制范围（大型 SPA 非常有用）
agent-browser snapshot -i -s "#app" -d 5
```

**快照输出示例：**
```
- heading "Dashboard" [ref=e1]
- button "New Project" [ref=e2]
- link "Settings" [ref=e3]
- input "Search" [ref=e4] type=search
- checkbox "Remember me" [ref=e5] checked
```

**注释截图（视觉验证）：**
```bash
agent-browser screenshot --annotate
# 截图中每个交互元素上显示编号，[N] 对应 @eN
```

---

## 会话管理

### 基本会话

```bash
# 使用命名会话隔离不同任务
agent-browser --session agent1 open https://site-a.com
agent-browser --session agent2 open https://site-b.com

# 通过环境变量设置
export AGENT_BROWSER_SESSION=agent1
agent-browser click "#button"
```

### 持久化会话

```bash
# 方法1：持久配置文件（跨重启保持状态）
agent-browser --profile ~/.myapp-profile open https://myapp.com

# 方法2：命名会话（自动保存/加载）
agent-browser --session-name twitter open https://twitter.com
export AGENT_BROWSER_SESSION_NAME=twitter

# 状态文件存储位置：~/.agent-browser/sessions/
```

### 加密状态

```bash
# 生成 64 位十六进制密钥
openssl rand -hex 32

# 设置加密密钥（AES-256-GCM）
export AGENT_BROWSER_ENCRYPTION_KEY=<64-char-hex-key>
agent-browser --session-name secure-session open example.com
```

### 会话相关环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `AGENT_BROWSER_SESSION` | 会话 ID | "default" |
| `AGENT_BROWSER_SESSION_NAME` | 自动持久化名称 | - |
| `AGENT_BROWSER_ENCRYPTION_KEY` | AES-256-GCM 密钥 | - |
| `AGENT_BROWSER_STATE_EXPIRE_DAYS` | 自动删除阈值（天） | 30 |

---

## 配置系统

### 配置文件层次（优先级从低到高）

1. `~/.agent-browser/config.json`（用户全局）
2. `./agent-browser.json`（项目级）
3. 环境变量 `AGENT_BROWSER_*`
4. CLI 参数（最高优先级）

### 配置文件示例

```json
{
  "headed": true,
  "profile": "./browser-data",
  "proxy": "http://proxy:8080",
  "proxyBypass": "localhost,127.0.0.1",
  "ignoreHttpsErrors": true,
  "userAgent": "Mozilla/5.0 ...",
  "colorScheme": "dark",
  "session": "myapp",
  "downloadPath": "./downloads",
  "maxOutput": 50000,
  "allowedDomains": ["*.example.com", "api.service.com"],
  "contentBoundaries": true,
  "actionPolicy": "./policy.json",
  "engine": "chrome",
  "native": false
}
```

**注意**：`extensions` 字段在多个配置层之间是**追加合并**，而非覆盖。

### 常用环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `AGENT_BROWSER_DEFAULT_TIMEOUT` | 默认超时（毫秒） | 25000 |
| `AGENT_BROWSER_HEADED` | 显示浏览器窗口 | - |
| `AGENT_BROWSER_COLOR_SCHEME` | 颜色方案（dark/light） | - |
| `AGENT_BROWSER_AUTO_CONNECT` | 自动连接 Chrome | - |
| `AGENT_BROWSER_PROVIDER` | 云提供商 | - |
| `AGENT_BROWSER_STREAM_PORT` | WebSocket 流端口 | - |
| `AGENT_BROWSER_DOWNLOAD_PATH` | 默认下载目录 | - |

---

## 全局选项

```bash
--session <name>           # 隔离浏览器会话
--session-name <name>      # 自动保存/加载状态
--profile <path>           # 持久配置目录
--state <path>             # 加载存储状态 JSON
--headers <json>           # 源域作用域 HTTP 头
--executable-path <path>   # 自定义浏览器可执行文件
--extension <path>         # 加载浏览器扩展
--args <args>              # 浏览器启动参数（逗号分隔）
--user-agent <ua>          # 自定义 User-Agent
--proxy <url>              # 代理服务器 URL
--proxy-bypass <hosts>     # 代理绕过主机
--ignore-https-errors      # 忽略 HTTPS 证书错误
--allow-file-access        # 允许 file:// URL（仅 Chromium）
-p, --provider <name>      # 浏览器提供商（ios/browserbase/kernel/browseruse）
--device <name>            # 设备模拟（"iPhone 14"）
--json                     # JSON 格式输出
--full, -f                 # 全页面截图
--annotate                 # 带编号标签注释截图
--headed                   # 显示浏览器窗口
--cdp <port|url>           # CDP 连接
--auto-connect             # 自动发现 Chrome
--color-scheme <scheme>    # dark/light/no-preference
--download-path <path>     # 下载目录
--content-boundaries       # LLM 安全标记
--max-output <chars>       # 输出截断长度
--allowed-domains <list>   # 允许的域名模式
--action-policy <path>     # 操作策略 JSON 文件
--confirm-actions <list>   # 需要确认的操作类别
--confirm-interactive      # 交互式确认提示
--config <path>            # 自定义配置文件
--debug                    # 调试输出
--native                   # 实验性原生 Rust 守护进程
```

---

## 命令链接

```bash
# 使用 && 链接命令（浏览器实例持续运行）
agent-browser open example.com && \
  agent-browser wait --load networkidle && \
  agent-browser snapshot -i

# 登录流程示例
agent-browser open https://app.com/login && \
  agent-browser fill "#email" "user@example.com" && \
  agent-browser fill "#password" "secret" && \
  agent-browser click "#submit" && \
  agent-browser wait --url "**/dashboard" && \
  agent-browser snapshot -i
```

---

## Diff 对比功能

### 快照对比

```bash
# 对比当前与上次快照
agent-browser diff snapshot

# 对比当前与保存的基线文件
agent-browser diff snapshot --baseline before.txt

# 限定范围的对比
agent-browser diff snapshot --selector "#main" --compact

# 深度限制
agent-browser diff snapshot -d 5
```

### 截图视觉对比

```bash
# 像素级对比
agent-browser diff screenshot --baseline before.png

# 保存差异图像
agent-browser diff screenshot --baseline before.png --output diff.png

# 调整颜色阈值（0-1，越高越宽容）
agent-browser diff screenshot --baseline before.png --threshold 0.2

# 限定元素范围
agent-browser diff screenshot --baseline before.png --selector "#hero"
```

### URL 对比

```bash
# 对比两个 URL 的快照
agent-browser diff url https://staging.example.com https://prod.example.com

# 包含视觉对比
agent-browser diff url https://v1.example.com https://v2.example.com --screenshot

# 全页面视觉对比
agent-browser diff url https://v1.com https://v2.com --screenshot --full

# 等待策略
agent-browser diff url https://v1.com https://v2.com --wait-until networkidle
```

**典型用途：**
```bash
# 验证操作效果
agent-browser snapshot -i
agent-browser fill @e3 "test@example.com"
agent-browser diff snapshot    # 确认页面已更新

# CI 回归测试
agent-browser open https://app.com && agent-browser snapshot > baseline.txt
# 部署后：
agent-browser open https://app.com && agent-browser diff snapshot --baseline baseline.txt
```

---

## CDP 模式

### 连接本地 Chrome

```bash
# 启动 Chrome 并开启调试端口
google-chrome --remote-debugging-port=9222

# 连接
agent-browser connect 9222
agent-browser --cdp 9222 snapshot
```

### 远程连接

```bash
# 通过 WebSocket URL 连接
agent-browser --cdp "wss://browser-service.com/cdp?token=..." snapshot
agent-browser --cdp "ws://localhost:9222/devtools/browser/abc" open example.com
```

### 自动发现 Chrome

```bash
agent-browser --auto-connect open example.com
export AGENT_BROWSER_AUTO_CONNECT=1
```

### 云服务提供商

```bash
# Browserbase
export BROWSERBASE_API_KEY="your-key"
export BROWSERBASE_PROJECT_ID="your-project"
agent-browser -p browserbase open https://example.com

# Browser Use
export BROWSER_USE_API_KEY="your-key"
agent-browser -p browseruse open https://example.com

# Kernel
export KERNEL_API_KEY="your-key"
agent-browser -p kernel open https://example.com
```

### Electron 应用自动化

```bash
# 连接 Electron 应用（VS Code、Slack、Discord 等）
agent-browser --cdp 9222 snapshot
agent-browser --cdp 9222 click @e1
```

---

## 流式传输

```bash
# 启用 WebSocket 视口流（对指定端口）
AGENT_BROWSER_STREAM_PORT=9223 agent-browser open example.com
```

连接到 `ws://localhost:9223` 接收帧和发送输入事件。

**帧消息字段**：`deviceWidth`、`deviceHeight`、`pageScaleFactor`、`scrollOffsetX`、`scrollOffsetY`

**输入注入**：
- 鼠标事件：`mousePressed`、`mouseReleased`、`mouseMoved`、`mouseWheel`
- 键盘事件：`keyDown`、`keyUp`、`char`（修饰键：Alt=1，Ctrl=2，Meta=4，Shift=8）
- 触摸事件：`touchStart`、`touchMove`、`touchEnd`（支持多点触控）

---

## 性能分析器

```bash
# 开始记录
agent-browser profiler start

# 执行要分析的操作
agent-browser open https://example.com
agent-browser click "#button"

# 停止并保存（JSON 格式，Chrome Trace Event 格式）
agent-browser profiler stop ./trace.json

# 指定追踪分类
agent-browser profiler start --categories "devtools.timeline,v8.execute,blink.user_timing"
```

**常用追踪分类：**
| 分类 | 说明 |
|------|------|
| `devtools.timeline` | 标准 DevTools 性能事件 |
| `v8.execute` | JavaScript 执行时间 |
| `blink` | 渲染器事件（布局、绘制、样式） |
| `blink.user_timing` | 用户定时标记/测量 |
| `latencyInfo` | 输入到显示延迟 |
| `disabled-by-default-v8.cpu_profiler` | 基于采样的 JS 分析 |

**查看工具**：Chrome DevTools（Performance 面板）、Perfetto（ui.perfetto.dev）、chrome://tracing

**限制**：仅 Chromium；最多 500 万事件；停止超时 30 秒

---

## 原生模式（实验性）

```bash
# CLI 标志
agent-browser --native open example.com
agent-browser --native snapshot

# 环境变量
export AGENT_BROWSER_NATIVE=1

# 配置文件
# { "native": true }
```

**对比：**
| 方面 | 默认（Node.js） | 原生模式 |
|------|----------------|---------|
| 运行时 | Node.js + Playwright | 纯 Rust 二进制 |
| 协议 | Playwright 协议 | 直接 CDP/WebDriver |
| 浏览器支持 | Chromium、Firefox、WebKit | Chromium、Safari |
| 稳定性 | 稳定 | 实验性 |

**切换模式前必须先关闭守护进程**，以避免 socket 冲突。

---

## 安全功能

```bash
# 内容边界标记（防止提示注入）
agent-browser --content-boundaries open example.com

# 限制访问域名
agent-browser --allowed-domains "*.example.com,api.service.com" open example.com

# 输出截断（防止上下文窗口泛滥）
agent-browser --max-output 50000 snapshot

# 操作确认（敏感操作需人工审批）
agent-browser --confirm-actions "navigate,eval,download" open example.com
agent-browser confirm <id>    # 批准待定操作
agent-browser deny <id>       # 拒绝待定操作
```

### 操作策略（action-policy.json）

```json
{
  "eval": "deny",
  "download": "confirm",
  "upload": "confirm",
  "navigate": "allow",
  "snapshot": "allow"
}
```

```bash
agent-browser --action-policy ./policy.json open example.com
```

### 生产环境推荐配置（config.json）

```json
{
  "contentBoundaries": true,
  "maxOutput": 50000,
  "allowedDomains": ["*.yourdomain.com"],
  "actionPolicy": "./production-policy.json"
}
```

---

## iOS 模拟器（需要 Appium）

```bash
# 列出可用设备
agent-browser device list

# 在 iOS 模拟器上运行
agent-browser -p ios --device "iPhone 16 Pro" open https://example.com
agent-browser -p ios snapshot -i
agent-browser -p ios tap @e1
agent-browser -p ios swipe up
agent-browser -p ios swipe down 500
agent-browser -p ios close
```

---

## 本地文件访问

```bash
# 打开本地文件（仅 Chromium）
agent-browser --allow-file-access open file:///path/to/document.pdf
agent-browser --allow-file-access open file:///C:/Users/user/document.html
```

---

## 常用模式与最佳实践

### 登录并保存认证状态

```bash
# 方法1：使用认证保险库
agent-browser auth save myapp \
  --url https://app.example.com/login \
  --username user@example.com \
  --password-stdin <<< "MyPassword"

agent-browser auth login myapp

# 方法2：手动登录并保存状态
agent-browser open https://app.example.com/login
agent-browser fill "#email" "user@example.com"
agent-browser fill "#password" "password"
agent-browser click "#submit"
agent-browser wait --url "**/dashboard"
agent-browser state save ./auth-state.json

# 后续使用
agent-browser --state ./auth-state.json open https://app.example.com
```

### 表单填写模式

```bash
agent-browser open https://form.example.com
agent-browser snapshot -i

# 使用 ref 填写表单
agent-browser fill @e2 "John Doe"
agent-browser fill @e3 "john@example.com"
agent-browser select @e4 "United States"
agent-browser check @e5

# 提交前验证
agent-browser diff snapshot
agent-browser click @e6
agent-browser wait --url "**/success"
```

### 数据提取模式

```bash
agent-browser open https://example.com/data
agent-browser wait --load networkidle

# 提取结构化数据
agent-browser get text ".price"
agent-browser get attr "a.product-link" href
agent-browser eval --stdin <<'EOF'
JSON.stringify(Array.from(document.querySelectorAll(".product")).map(p => ({
  name: p.querySelector(".name").textContent,
  price: p.querySelector(".price").textContent
})))
EOF
```

### 多会话并行

```bash
# 在多个会话中并行运行任务
agent-browser --session task1 open https://site-a.com &
agent-browser --session task2 open https://site-b.com &
wait

# 每个会话独立操作
agent-browser --session task1 fill "#email" "user1@example.com"
agent-browser --session task2 fill "#email" "user2@example.com"
```

### API 测试与 Mock

```bash
# 拦截并 Mock API 响应
agent-browser network route "*/api/users" \
  --body '{"users": [{"id": 1, "name": "Test User"}]}'

agent-browser open https://app.example.com
agent-browser snapshot -i
```

### 视觉回归测试

```bash
#!/bin/bash
# 建立基线
agent-browser open https://staging.example.com
agent-browser screenshot --full baseline.png

# 部署后对比
agent-browser open https://staging.example.com
agent-browser diff screenshot --baseline baseline.png --threshold 0.05 --output diff.png
```

### 等待动态内容

```bash
agent-browser open https://spa.example.com
agent-browser wait --load networkidle
agent-browser wait "#main-content"
agent-browser wait --fn "document.querySelectorAll('.item').length > 0"
agent-browser snapshot -i
```

---

## 调试技巧

```bash
# 开启有头模式观察浏览器
agent-browser --headed open https://example.com

# 查看页面控制台输出
agent-browser console

# 检查页面错误
agent-browser errors

# 网络请求监控
agent-browser network requests --filter api

# 截图注释定位问题元素
agent-browser screenshot --annotate debug.png

# CDP 连接到现有 Chrome 实例
google-chrome --remote-debugging-port=9222
agent-browser --auto-connect snapshot
```

---

## 可用 Skills 扩展

```bash
# 通用浏览器自动化 skill
npx skills add vercel-labs/agent-browser

# 探索性测试（识别 Bug 和 UX 问题）
npx skills add vercel-labs/agent-browser --skill dogfood

# Electron 应用自动化
npx skills add vercel-labs/agent-browser --skill electron

# Slack 浏览器自动化
npx skills add vercel-labs/agent-browser --skill slack

# Vercel Sandbox 中运行（支持 Next.js、SvelteKit、Nuxt、Remix、Astro）
npx skills add vercel-labs/agent-browser --skill vercel-sandbox
```

---

## 快速参考卡

```bash
# === 核心工作流 ===
agent-browser open <url>                     # 打开
agent-browser snapshot -i                    # 获取交互元素
agent-browser click @e1                      # 点击（用 ref）
agent-browser fill @e2 "text"               # 填写
agent-browser wait --load networkidle        # 等待加载
agent-browser screenshot page.png           # 截图

# === 常用选项 ===
--headed                                     # 显示浏览器
--session <name>                             # 隔离会话
--json                                       # JSON 输出
-i                                           # 快照仅交互元素
--annotate                                   # 注释截图

# === 安全选项 ===
--content-boundaries                         # 防注入边界
--max-output 50000                           # 限制输出
--allowed-domains "*.example.com"            # 域名白名单
```

---

*文档来源: https://agent-browser.dev | 版本: v0.16.x | 最后更新: 2026-03-11*
