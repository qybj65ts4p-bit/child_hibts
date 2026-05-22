# child_habits 项目速览（供代理/协作者快速上手）

## 1. 项目定位
- 项目名称：`child_habits`
- 目标：一个面向中文场景的“孩子习惯养成积分系统”Web 应用。
- 主要能力：习惯打卡、积分累计、等级成长、奖励兑换、多孩子管理、完成记录、专注统计。
- 当前形态：Next.js App Router 的单页应用（核心逻辑集中在 `app/page.tsx`）。

## 2. 技术栈与版本
- 框架：`next@16.2.6`
- UI：`react@19.2.4`、`react-dom@19.2.4`
- 语言：`TypeScript`（`strict: true`）
- 代码规范：`eslint@9` + `eslint-config-next`（含 `core-web-vitals` 与 TypeScript 配置）

## 3. 常用命令
- 安装依赖：`npm install`
- 本地开发：`npm run dev`（实际执行 `next dev --webpack`）
- 生产构建：`npm run build`（实际执行 `next build --webpack`）
- 启动生产：`npm run start`
- 代码检查：`npm run lint`

## 4. 目录结构（当前仓库）
- `app/layout.tsx`：根布局与页面 metadata（`lang="zh-CN"`）。
- `app/page.tsx`：主页面与几乎全部业务逻辑（客户端组件，`"use client"`）。
- `app/globals.css`：全局样式与响应式布局。
- `lib/habits-data.ts`：数据类型、默认数据、模板库、标准化函数。
- `public/references/*`：参考图片素材。
- `next.config.ts`：设置 `outputFileTracingRoot`。
- `tsconfig.json`：严格 TS 配置，包含 `@/* -> ./*` 路径别名。

## 5. 数据模型与持久化
- 本地存储键：`child_habit_points_v1`
- 关键类型（位于 `lib/habits-data.ts`）：
- `Habit`：习惯项（`id/emoji/name/points/completedDate`）
- `Reward`：奖励项（`id/name/cost`）
- `HistoryItem`：历史记录（当前主要使用 `kind: "complete"`）
- `ChildProfile`：单个孩子档案（积分、连续天数、习惯、历史等）
- `AppData`：全局数据（`activeChildId`、`children`、`rewards`）
- `TEMPLATE_LIBRARY`：按分类的习惯模板库（热门、生活、学习、健康、坏习惯、运动、兴趣、自我成长、社交、护理）。
- 兼容策略：`loadData()` 支持从旧结构迁移到 `children` 多孩子结构，并通过 normalize 函数修正脏数据。

## 6. 业务规则（从代码提炼）
- 每次完成习惯：
- 给当前孩子加该习惯积分。
- 写入一条 `history`（最多保留 50 条）。
- 连续打卡（`streak`）按“今天/昨天”更新。
- 等级算法：`level = floor(points / 20) + 1`（每 20 分一级）。
- 当日完成依据：`completedDate === 今天(YYYY-MM-DD)`。
- 奖励兑换：积分足够才可兑换，兑换后扣分。
- 多孩子机制：
- 可新增/删除/切换当前孩子。
- 每个孩子有独立的积分、习惯和历史记录。
- 专注统计：
- 以“每完成一次习惯 = 10 分钟专注”估算。
- 支持按天/周/月/年查看趋势图与分布。

## 7. 页面模块划分（`app/page.tsx`）
- Hero 顶部：孩子切换、改名、添加孩子、总体统计、等级进度。
- 模板库：按分类一键导入习惯，支持选择积分。
- 习惯任务：手动新增、完成/撤销打卡。
- 奖励兑换：新增奖励、兑换、删除。
- 完成任务：展示今日完成记录。
- 专注统计：概览（时长/天数/次数）、趋势 SVG、Top 分布。

## 8. UI 与样式特征
- 整体风格：深色卡片 + 霓虹绿色强调。
- 主要样式变量在 `:root`（`app/globals.css`）。
- 响应式断点：`940px` 与 `620px`。
- 字体倾向中文系统字体（`PingFang SC`、`Microsoft YaHei` 等）。

## 9. 当前测试与工程状态
- 当前仓库未发现单元测试或集成测试目录（如 `__tests__`、`tests`）。
- 质量门主要依赖 TypeScript 严格模式与 ESLint。
- 构建产物目录 `.next` 已存在，依赖目录 `node_modules` 已存在。

## 10. 协作建议（给后续代理）
- 优先改动入口：
- 业务逻辑优先看 `app/page.tsx` 对应函数（如 `toggleHabit`、`redeemReward`、`loadData`）。
- 数据结构调整优先在 `lib/habits-data.ts` 落地，再回填页面逻辑。
- 风险点：
- `app/page.tsx` 文件较大，修改时建议小步提交，避免一次改多个区域。
- 涉及持久化字段变更时需考虑旧数据兼容（`loadData` 迁移逻辑）。
- 改动后建议最小验证：
- `npm run lint`
- `npm run dev` 后手测：新增孩子、打卡、兑换、刷新后数据是否保留。
