# Vercel 自动部署技能

## 概述

该技能用于帮助用户自动将代码提交到 GitHub 并部署到 Vercel。它提供了简化的工作流程，使开发部署过程更加高效。

## 功能

- 自动检测代码变更
- 提交到 GitHub 仓库
- 触发 Vercel 部署
- 检查部署状态
- 发送部署通知

## 使用场景

- 博客更新
- 网站内容发布
- 项目版本发布
- 持续集成部署

## 使用方法

### 1. 基本部署

```bash
# 进入项目目录
cd your-project-directory

# 使用技能
npm run deploy
```

### 2. 自定义消息

```bash
npm run deploy -- "你的自定义提交消息"
```

### 3. 检查部署状态

```bash
npm run check-deploy
```

## 配置

### 环境变量

确保配置了以下环境变量：

```bash
# GitHub Personal Access Token
export GITHUB_TOKEN=your_github_token

# Vercel Access Token
export VERCEL_TOKEN=your_vercel_token
```

### package.json 配置

在你的项目中添加以下脚本：

```json
{
  "scripts": {
    "deploy": "node deploy.js",
    "check-deploy": "node check-deploy.js"
  }
}
```

## 部署脚本示例

### deploy.js

```javascript
const { execSync } = require('child_process');

// 获取提交消息
const commitMessage = process.argv[2] || 'Auto deploy from OpenClaw';

try {
  // 检查状态
  console.log('检查代码状态...');
  execSync('git status', { stdio: 'inherit' });

  // 添加所有变更
  console.log('添加变更...');
  execSync('git add .', { stdio: 'inherit' });

  // 提交
  console.log(`提交: ${commitMessage}`);
  execSync(`git commit -m "${commitMessage}"`, { stdio: 'inherit' });

  // 推送到远程
  console.log('推送到远程仓库...');
  execSync('git push origin main', { stdio: 'inherit' });

  console.log('✅ 部署成功！');
} catch (error) {
  console.error('❌ 部署失败:', error.message);
  process.exit(1);
}
```

### check-deploy.js

```javascript
const { execSync } = require('child_process');

try {
  console.log('检查 Vercel 部署状态...');
  const deployments = execSync('vercel ls', { encoding: 'utf8' });
  console.log(deployments);
} catch (error) {
  console.error('❌ 检查部署失败:', error.message);
  process.exit(1);
}
```

## 注意事项

1. 确保已安装 Vercel CLI
2. 确保已配置 git
3. 确保远程仓库存在
4. 确保有足够的权限

## 故障排除

### 1. 权限问题

```bash
# 检查 git 配置
git config user.email "your-email@example.com"
git config user.name "Your Name"

# 检查远程仓库权限
git remote -v
```

### 2. Vercel 部署问题

```bash
# 手动触发部署
vercel --prod
```

### 3. 网络问题

```bash
# 检查网络连接
ping github.com
ping vercel.com
```

## 更新记录

### v1.0.0

- 初始化技能
- 支持基本部署功能
- 支持自定义提交消息
- 支持部署状态检查
