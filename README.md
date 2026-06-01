# AI Relationship Copilot

一个中文 MVP，用于在给教授发送高压沟通消息前进行社交风险预检。产品重点是风险分析、专业回复建议和本地关系记忆，不替用户做决定。

## Run

```bash
npm install
copy .env.example .env
npm run dev
```

开发地址：`http://localhost:5173`

## Environment

```bash
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4.1-mini
PORT=8787
```

## Build

```bash
npm run build
npm run start
```

生产启动后，Express 会托管 `dist` 中的前端静态文件，并继续提供 `/api/analyze`。
