# 画扇雅集活动网站

一个用于"清风入画"画扇雅集活动的报名和管理网站。

## 功能特点

- 活动详情展示
- 在线报名表单
- 管理员后台管理报名信息
- 报名数据统计图表

## 部署指南

### 前提条件

- Git
- Node.js (v18+)
- pnpm

### 部署步骤

1. 将代码克隆到本地

```bash
git clone <your-repository-url>
cd fan-painting-event
```

2. 安装依赖

```bash
pnpm install
```

3. 本地开发

```bash
pnpm dev
```

4. 部署到GitHub

```bash
# 初始化Git仓库（如果尚未初始化）
git init

# 添加远程仓库
git remote add origin <your-github-repository-url>

# 提交代码
git add .
git commit -m "Initial commit"

# 推送到GitHub
git push -u origin main
```

5. 启用GitHub Pages

- 登录GitHub，进入你的仓库
- 点击"Settings" > "Pages"
- 在"Source"下选择"Deploy from a branch"
- 选择分支: `gh-pages`，目录: `/ (root)`
- 点击"Save"

部署完成后，你的网站将在 https://<your-username>.github.io/<repository-name>/ 可用。

## 管理员访问

- 管理员页面: `/admin`
- 默认密码: `admin123`