# Agent 系统讲解指南 - Vercel 部署版本

这是一个关于 Agent、Prompt、Skills、MCP、Spec、Harness 六大概念的交互式讲解网站。

## 📦 项目结构

```
.
├── agent_complete_guide.html   # 主应用文件
├── vercel.json                 # Vercel 配置
├── .gitignore                  # Git 忽略规则
└── README.md                   # 本文件
```

## 🚀 快速部署

### 方式 1：使用 Vercel CLI（最快）

```bash
# 1. 安装 Vercel CLI
npm i -g vercel

# 2. 在项目目录运行
vercel

# 3. 按提示登录并部署
# ✅ 完成！获得一个 https://xxx.vercel.app 链接
```

### 方式 2：使用 Vercel Web UI（推荐持续部署）

1. 访问 [Vercel 官网](https://vercel.com)
2. 用 GitHub 账号登录
3. 点击 "Add New Project"
4. 导入此 GitHub 仓库
5. Vercel 自动检测配置
6. 点击 "Deploy"

### 方式 3：GitHub + Vercel（自动部署）

```bash
# 1. 初始化 Git
git init
git add .
git commit -m "Initial commit: Agent Guide"
git branch -M main

# 2. 推送到 GitHub
git remote add origin https://github.com/YOUR_USERNAME/agent-guide.git
git push -u origin main

# 3. 在 Vercel 中导入此仓库
# ✅ 之后每次 push 到 main，Vercel 会自动部署
```

## 🔧 配置说明

### vercel.json

- `buildCommand`: 构建命令（这里不需要构建，因为是纯 HTML）
- `outputDirectory`: 输出目录（`.` 表示根目录）
- `framework`: 框架类型（`null` 表示静态站点）
- `regions`: 部署区域（`sin1` 是新加坡，靠近亚洲）
- `headers`: HTTP 响应头，配置缓存和安全策略

### .gitignore

忽略不需要上传到 Git 的文件：
- `node_modules/` - 依赖包目录
- `.vercel/` - Vercel 本地配置
- `.env` - 环境变量
- 系统文件（`.DS_Store`、`Thumbs.db`）

## 📝 部署后的配置

### 自定义域名

1. 登录 Vercel Dashboard
2. 选择你的项目
3. 进入 "Settings" → "Domains"
4. 添加自定义域名
5. 按照 DNS 配置指示操作

### 环境变量

如果后续需要添加 API 密钥或其他敏感信息：

1. Project Settings → Environment Variables
2. 添加变量名和值
3. 选择作用域（Production/Preview/Development）
4. 保存并重新部署

## 🔄 更新和重新部署

### 如果使用 Vercel CLI

```bash
# 修改文件后，再次运行
vercel

# 或使用 --prod 部署到生产环境
vercel --prod
```

### 如果使用 GitHub 自动部署

```bash
# 修改文件
git add .
git commit -m "Update content"
git push origin main

# Vercel 自动检测更新并重新部署
```

## 📊 查看部署状态

1. 登录 [Vercel Dashboard](https://vercel.com/dashboard)
2. 选择你的项目
3. 查看"Deployments"标签页
4. 每个部署都有详细的日志和状态

## 🔍 故障排查

### 部署失败

- 检查 `vercel.json` 格式是否正确
- 查看 Vercel 日志中的错误信息
- 确保所有必要的文件都已上传

### 404 错误

- 确保 `agent_complete_guide.html` 存在
- 检查文件名拼写
- 访问根目录时应该自动加载 HTML 文件

### 页面加载缓慢

- Vercel 会自动使用 CDN 加速
- 等待 24 小时使缓存完全生效
- 检查 Network 标签中的资源加载时间

## 📱 跨设备访问

部署后你可以：
- 🖥️ 在电脑上访问 `https://xxx.vercel.app`
- 📱 在手机上访问同一个链接
- 🔗 分享链接给别人
- 📲 添加到主屏幕（PWA）

## 💡 提示

- Vercel 免费计划包括自动 HTTPS、CDN 加速、无限带宽
- 部署完全免费，无需信用卡
- 自动生成 URL，但可以连接自定义域名
- 支持预览链接和生产链接

## 🎯 下一步

部署完成后，你可以：

1. **共享链接** - 将 Vercel 链接分享给团队
2. **添加分析** - Vercel 内置 Web Analytics
3. **配置监控** - 设置性能告警
4. **扩展功能** - 如需要，可以添加 Serverless Functions

## ❓ 常见问题

**Q: 部署需要付费吗？**
A: 不需要。Vercel 免费计划完全足够。

**Q: 如何更新网站内容？**
A: 修改 HTML 文件，push 到 GitHub（或用 CLI 重新部署），Vercel 自动重新部署。

**Q: 可以用自己的域名吗？**
A: 可以。在 Vercel 项目设置中添加自定义域名。

**Q: 网站会一直在线吗？**
A: 是的。Vercel 提供 24/7 稳定运行。

---

祝你部署顺利！🚀

有问题？查看 [Vercel 文档](https://vercel.com/docs)
