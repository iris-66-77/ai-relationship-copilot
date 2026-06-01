# Zeabur 部署指南

## 前置准备
1. 注册 Zeabur 账号：https://zeabur.com
2. 准备一个 GitHub/GitLab 仓库（如果需要）

## 部署步骤

### 方法一：通过 Zeabur 仪表盘部署
1. 访问 https://zeabur.com 并登录
2. 点击 "New Project" 创建新项目
3. 选择 "Deploy from GitHub" 或 "Deploy from Local"
4. 如果选择 GitHub，需要先授权并导入仓库
5. 配置环境变量：
   - `PORT`: 8787
   - `OPENAI_API_KEY`: 你的 OpenAI API Key
   - `OPENAI_MODEL`: gpt-4.1-mini (或其他模型)
6. 点击部署，等待构建完成
7. 部署成功后，Zeabur 会提供一个访问链接

### 方法二：使用 Zeabur CLI 部署
1. 安装 Zeabur CLI：`npm i -g @zeabur/cli`
2. 登录：`zeabur login`
3. 在项目目录运行：`zeabur`
4. 按照提示完成部署

## 环境变量
确保在 Zeabur 控制台中正确配置以下环境变量：
- `OPENAI_API_KEY`: 必填，你的 OpenAI API Key
- `PORT`: 可选，默认 8787
- `OPENAI_MODEL`: 可选，默认 gpt-4.1-mini
