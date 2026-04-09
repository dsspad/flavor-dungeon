---
name: agent-browser
description: Browser automation using agent-browser CLI. Use when user needs to automate web browser operations like navigating pages, clicking elements, filling forms, taking screenshots, extracting data, or any web scraping/automation tasks. Supports Playwright-based automation with accessibility tree snapshots, semantic locators, and batch command execution.
---

# Agent Browser Skill

浏览器自动化 Skill，基于 agent-browser CLI (Playwright)。

## 功能

- 网页导航和元素操作（点击、填写、滚动等）
- 截图和 PDF 生成
- 数据提取（文本、HTML、属性等）
- 批量命令执行
- 语义化元素定位（role、text、label 等）

## 前置要求

1. **已安装 agent-browser CLI** (v0.25.3+)
   ```bash
   npm install -g agent-browser
   ```

2. **已安装 Chrome**
   ```bash
   agent-browser install
   # 或带依赖安装（Linux）
   agent-browser install --with-deps
   ```

## 核心命令

### 基础导航
```bash
# 打开网页
agent-browser open <url>

# 返回/前进/刷新
agent-browser back
agent-browser forward
agent-browser reload

# 关闭浏览器
agent-browser close
```

### 元素操作
```bash
# 点击
agent-browser click <selector>
agent-browser click @e2           # 使用 snapshot 中的引用

# 填写/输入
agent-browser fill <selector> <text>    # 清空并填写
agent-browser type <selector> <text>    # 输入文本

# 按键
agent-browser press Enter
agent-browser press "Control+a"

# 其他操作
agent-browser hover <selector>
agent-browser check <selector>
agent-browser uncheck <selector>
agent-browser select <selector> <value>
agent-browser scroll down 500
```

### 数据获取
```bash
# 获取页面信息
agent-browser get title
agent-browser get url
agent-browser snapshot              # 获取可访问性树（带 @引用）

# 获取元素内容
agent-browser get text <selector>
agent-browser get html <selector>
agent-browser get value <selector>
agent-browser get attr <selector> <attr-name>

# 检查状态
agent-browser is visible <selector>
agent-browser is enabled <selector>
```

### 语义化查找
```bash
# 通过 ARIA role 查找
agent-browser find role button click --name "Submit"

# 通过文本查找
agent-browser find text "登录" click

# 通过 label 查找
agent-browser find label "邮箱" fill "test@example.com"

# 其他查找方式
agent-browser find placeholder "搜索..." fill "关键词"
agent-browser find testid "submit-btn" click
```

### 截图和 PDF
```bash
# 截图
agent-browser screenshot [path]
agent-browser screenshot --full     # 整页截图
agent-browser screenshot --annotate # 带元素标注

# PDF
agent-browser pdf <path>
```

### 批量执行
```bash
# 批量执行多个命令
agent-browser batch \
  "open example.com" \
  "click #login" \
  "fill #email user@test.com" \
  "fill #password secret" \
  "click #submit" \
  "wait 2000" \
  "screenshot result.png"
```

## 使用模式

### 模式 1: 简单任务（直接执行）
对于简单的单步操作，直接执行命令：
```bash
agent-browser open example.com
agent-browser screenshot
agent-browser close
```

### 模式 2: 复杂任务（批量执行）
对于多步骤任务，使用 batch 模式：
```bash
agent-browser batch \
  "open https://example.com" \
  "wait #content" \
  "snapshot" \
  "click @e5" \
  "wait 1000" \
  "screenshot result.png"
```

### 模式 3: 数据提取流程
```bash
# 1. 打开页面
agent-browser open <url>

# 2. 等待内容加载
agent-browser wait <selector>

# 3. 获取 snapshot（查看结构）
agent-browser snapshot

# 4. 提取数据
agent-browser get text @e3
agent-browser get attr @e4 href

# 5. 关闭
agent-browser close
```

## 选择器语法

### CSS 选择器
```bash
# ID
agent-browser click "#submit"

# Class
agent-browser click ".button-primary"

# 属性
agent-browser click "[data-testid='login']"

# 复杂选择器
agent-browser click "div.container > button:first-child"
```

### Snapshot 引用
使用 `snapshot` 命令后，元素会显示 `@eN` 引用：
```bash
agent-browser snapshot
# 输出: [2] button "Submit" @e5

agent-browser click @e5    # 直接点击引用
```

## 最佳实践

1. **使用 snapshot 查看页面结构**
   - 在复杂操作前先执行 `snapshot`
   - 使用 `@引用` 比 CSS 选择器更稳定

2. **添加适当的等待**
   - `wait <selector>` - 等待元素出现
   - `wait <ms>` - 等待固定时间
   - `wait --load networkidle` - 等待网络空闲

3. **使用语义化查找**
   - 优先使用 `find role`、`find text` 等
   - 比 CSS 选择器更易读、更稳定

4. **批量执行时添加错误处理**
   ```bash
   agent-browser batch --bail \
     "open example.com" \
     "click #might-not-exist" \
     "screenshot.png"
   ```

## 常见问题

### Chrome 未安装
```bash
agent-browser install
```

### 元素找不到
- 先执行 `snapshot` 查看实际结构
- 使用 `wait <selector>` 等待元素加载
- 检查是否在 iframe 中

### 权限问题（Linux）
```bash
agent-browser install --with-deps
```

## 参考

- 完整文档: `agent-browser --help`
- 项目地址: https://github.com/vercel-labs/agent-browser
