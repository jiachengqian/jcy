# jcy

> JCY 个人兴趣展示网站 — 首期承载英雄联盟·海克斯大乱斗(ARAM) 攻略板块。

## 技术栈

- [Astro 6.x](https://astro.build/) — 静态站点框架
- [Tailwind CSS](https://tailwindcss.com/) — 工具类样式系统
- TypeScript — 类型安全
- [Vercel](https://vercel.com/) — 部署托管

## 本地启动

```bash
pnpm install      # 安装依赖
pnpm dev          # 启动本地开发服务器（默认 http://localhost:4321）
pnpm build        # 构建生产版本
pnpm preview      # 本地预览构建产物
```

## 目录结构

```
src/
├── components/   # 可复用组件（Header / Footer ...）
├── layouts/      # 页面布局（BaseLayout ...）
├── pages/        # 路由页面（每个 .astro 文件即一个 URL）
├── styles/       # 全局样式（global.css）
└── data/         # 构建时拉取的 JSON 数据（M2 起填充）
```

## 数据来源

游戏数据来源于 Riot Games 公开接口（Data Dragon / Community Dragon），与拳头公司无关联。

## 部署

推送到 GitHub 后由 Vercel 自动构建并发布。

---

Plan 详见仓库内项目计划书。
