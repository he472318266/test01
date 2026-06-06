# 项目名称
这是 xxx 项目，技术栈：React + TypeScript + Next.js (App Router)

## 项目结构
- `src/app/` — 页面路由
- `src/components/` — 公共组件
- `src/lib/` — 工具函数和 API 调用
- `prisma/` — 数据库 schema

## 常用命令
- 开发：npm run dev
- 构建：npm run build
- 测试：npm run test
- 类型检查：npm run typecheck

## 编码规范
- 组件用函数式 + TypeScript，Props 用 interface 定义
- API 路由放在 src/app/api/ 下
- 数据库用 Prisma，所有查询写在这里面
- 不用 any，必须写类型