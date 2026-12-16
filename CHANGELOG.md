# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

---

## [Unreleased]

- bump `apps/qtgame-spider`：站点下线——spider.game.quanttide.com 停用，OSS 桶 `qtgame-spider-site`、CDN 域名与 DNS 记录全部删除；`deploy-site.yml`、`manifests/terraform/`、`docs/publish.md` 一并移除；TapTap 商店资料清掉失效的官网链接，新版本 `V-20261216` 已提审
- bump `apps/qtgame-2048`：README 去掉失效的站点链接

- bump `apps/qtgame-2048`：TapTap 上架准备——`scripts/pack-taptap.mjs` 打 H5 包（zip 根下唯一游戏文件夹），`scripts/intro.mjs` 出图标、横竖宣传图、四张实机截图与 16.8 秒录屏，素材入库 `docs/intro/`，`npm run intro:check` 核规格；截图与录屏由脚本内的 expectimax 自动玩家驱动，不注入局面
- bump `data/profile`：`qtgame-2048/taptap.md` 回写首版上架实况——App ID `1169533`、素材 assetId/videoId、资质审核单（AI 与适龄 8 审核中、隐私审核中）、包体 id 与幂等键；提审被平台发布额度挡住，版本停在「未发布」

- `apps/qtgame-2048`、`apps/qtgame-merge` 站点下线：2048.game.quanttide.com 与 merge.game.quanttide.com 从 CDN 删除、DNS 清掉、桶 qtgame-merge-site 删掉，`deploy-site.yml` 移除
- bump `apps/qtgame-spider`：发牌动画——开局与每轮发牌的新牌从牌堆位飞进牌列、按列错开落地；发牌后存档挪到收摞之后，刷新不再退回收摞前

- bump `apps/qtgame-spider`：首版 TapTap 提审 `V-20261215`（App `1167518`，H5 小游戏通道，分发置「正式上线」）；宣传图标题改金底描边排版，机审 preaudit 由 rejected 转 passed
- bump `data/profile`：`qtgame-spider/taptap.md` 回写首版提审实况——App ID、素材 assetId/videoId、资质审核单（AI 与适龄 8 已过、隐私审核中）、包体 id 与幂等键

- bump `apps/qtgame-spider`：TapTap 上架准备——`scripts/pack-taptap.mjs` 打 H5 包（zip 根下唯一游戏文件夹），`scripts/intro.mjs` 出图标、横竖宣传图、四张实机截图与 18.9 秒录屏，素材入库 `docs/intro/`，`npm run intro:check` 核规格
- bump `data/profile`：首收 `qtgame-spider/taptap.md`（文案草稿、素材要点、资质取值、包体与分发、更新发版；应用未创建、商店名待定）

- bump `apps/qtgame-spider`：新增 `docs/publish.md` 上线清单（OSS 桶、CDN 域名与功能配置、DNS、通配符证书与续期绑定、tag 发布、验收），命令照 onet 实配查证
- `apps/qtgame-2048`、`apps/qtgame-tycoon`、`apps/qtgame-war` 从 `categories/quanttide-platform` 卸下（不是平台，不双挂），README 相应去掉双挂说明
- 新增子模块 `apps/qtgame-spider` → qtgame-spider（量潮蜘蛛纸牌，单文件可玩版，spider.game.quanttide.com）；README 应用表加行
- 统一代码仓许可：qtgame、qtgame-tycoon、qtgame-war、qtgame-love、qtgame-merge、qtgame-2048、qtgame-onet 各仓补 Apache License 2.0（Copyright 2026 QuantTide），子模块指针更新
- `data/library` 新增 `ohmygame/` 开源项目调研：WhiteTowerAI/ohmygame（用 AI 做游戏的开源工作室，5854★ · Apache-2.0 · 查证 2026-12-08）——制作链路、`game_use` 试玩环节与 lab 的对照、选型用途；子模块指针更新
- 新增子模块：`apps/qtgame-2048` → qtgame-2048（量潮 2048，分离自 qtgame-merge），站点迁至 2048.game.quanttide.com；README 应用表加行，qtgame-merge 行改合集仓口径
- `apps/qtgame-onet` **v0.1.0**（tag `v0.1.0`，打 tag 出站）：首版上线 onet.game.quanttide.com；TapTap 提审 `V-20261208`（App `1140579`，H5 包 + 四图两宣传图 + 实机录屏），资质三件（AI 声明、适龄 12、不处理个人信息）已提；发布改由 tag 触发
- bump `data/profile`：首收 `qtgame-onet/taptap.md`（应用标识、商店文案、素材要点、资质与审核单、包体与分发、更新发版）
- 新增子模块：`apps/qtgame-onet` → qtgame-onet（量潮连连看，单文件 `src/index.html` 零依赖、无构建步骤），仓库初始化；README 应用表加行

- bump `data/profile`：幂等键改由 tag 派生、发版时序补 tag 与零广告核对、`V-20261206` 记已上线
- bump `data/library/taptap`：幂等键不得按日期写死（同日第二版会被当成重试）
- bump `apps/qtgame-tycoon`：`scripts/zero-ad.mjs`（`npm run check:zero-ad`）把「不逼人看」的动态验法做成可复跑；段一零广告累计 ¥1682 / 目标 ¥600，过关
- bump `data/intention`：硬约束的动态验法指向该脚本
- bump `data/intention`：收录 `qtgame-tycoon/` 意图——教学命题、信息有代价、广告与「用时间换信息」同源，附 `V-20261206` 定下的五条结论与三档判断
- `apps/qtgame-tycoon` `v0.1.2`：TapTap 提审 `V-20261206`（激励独占腿、一次 +2 趟、按钮当场算账、预加载），防沉迷资质提交审核；官网打 tag 走新流水线上线
- bump `data/profile`：档案记 `V-20261206` 状态与防沉迷取值
- bump `apps/qtgame-tycoon`：上架素材入库 `docs/intro/`，`scripts/intro.mjs` 负责截图、录屏与规格核对，CI 的 TapTap job 一并核对并留存素材
- `data/profile/qtgame-tycoon/taptap.md` 删掉「素材」整节：素材文件与重做方法归应用仓，平台规格红线归图书馆，档案只保留发版时序（先定稿再录）
- bump `apps/qtgame-tycoon`：CI 触发从 `push main` 改为打 tag `v*`，官网与 TapTap 同流水线两个 job
- bump `apps/qtgame-tycoon`：广告入口改造——腿只从激励来（转发只补 ¥60），一次激励 +2 趟，按钮副标当场算账，进打听步预加载
- bump `apps/qtcloud-game`：site / lite `0.1.0-alpha.3` —— 划清宣传站（八步、替你做三件事、已上线作品）与信息站（只有游戏结果），组件版本与内部进度不上对外站
- bump `apps/qtcloud-game`：site / lite `0.1.0-alpha.2` —— 以游戏为主角、文字让位给图；官网与 Lite 已上线 `game.cloud.quanttide.com`、`lite.game.cloud.quanttide.com`
- bump `apps/qtcloud-game`：`src/site` 落成官网三节图与 `scripts/gen-versions.mjs`（版本从各组件仓内文件读），`src/lite` 落成只读看板（两个项目、清点 17 项 5 组、八步状态），两站按 qtcloud-product 惯例重做
- 新增子模块：`apps/qtgame-merge` → qtgame-merge（量潮 2048，单文件 `src/index.html` 零依赖、无构建步骤），仓库初始化并发布到 merge.game.quanttide.com；README 应用表加行
- bump `apps/qtgame-war`：拆除常驻教学层，只留首回合一条提示（与 quanttide-war 域同步）；bump `data/context`：qtgame-war 草稿 index.html 已合入正本后删除，仅留日志
- bump `examples/quanttide-game-lab`：移除 tycoon/war 的实现、fixtures 与数据，`fixtures/` 迁 `tests/fixtures/`，报告跑批与文档收敛到 love 单游戏
- `data/library` 新增 `playtester/` 虚拟玩家智能体参考：与实验室主线同思路的 GitHub 开源项目查证——档案驱动试玩智能体 8、数字玩家 3、同题不同路 1、反方向对照 3，均核对星数/许可/推送与 README 原文；另附四个入选项目（playtest-lab、synthetic-playtest、ai-game-playtester、game-test-agent）的精读拆解；子模块指针更新
- bump `apps/qtcloud-game`：功能规划分拆——lite 只留结果侧（项目档案、看板显示、落地 1），过程侧迁 `src/studio/doc/index.md`
- bump `apps/qtcloud-game`：初始化 `src/provider`（Go 服务端骨架，`/health` + Dockerfile）与 `src/cli`（Rust 客户端，`--server`/`--json` + `health` 探活）
- bump `apps/qtcloud-game`：初始化 `src/studio`（Flutter 工作台全平台骨架）与 `src/site`（Vite + React 对外展示站），附 `deploy-studio.yml` / `deploy-site.yml`（`studio/*`、`site/*` tag → OSS + CDN）
- bump `apps/qtcloud-game`：初始化 `src/lite` 只读展示站（qtclass 惯例，Vite + React + TS），附 `deploy-lite.yml`（`lite/*` tag → OSS + CDN）
- 新增子模块：`apps/qtcloud-game` → qtcloud-game（量潮游戏云，游戏研发与运营的管理平台），仓库初始化；双挂 categories/quanttide-platform 的 `apps/`
- 新增子模块：`examples/quanttide-game-lab` → quanttide-game-lab（量潮游戏研发实验室，虚拟玩家智能体等游戏实验入口），README 补实验室表
- `data/archive` 首收 32 份归档（自创始人归档站 `quanttide-archive-of-founder` 迁入）：按资产类型重排为 journal/profile/insight/intention/roadmap/report/brochure/bylaw/specification/handbook/essay/platform 十二类，二级按 qtgame-war/qtgame-tycoon/game 分；正文不变，子模块指针更新
- `data/journal` 首收四篇日志（自创始人主体仓 `quanttide-journal-of-founder` 的 `game/` 迁入）：豫东战棋两篇入 `qtgame-war/`、研发反馈与奇迹暖暖构想两篇按未分类入 `default/`；子模块指针更新
- 补全资产仓：新增 `data/archive`、`data/history`、`data/brochure`、`data/roadmap`、`data/insight` 与 `docs/bylaw`、`docs/specification`、`docs/handbook`、`docs/tutorial`、`docs/essay`，均对应 quanttide-{资产}-of-game-development，仓库初始化、内容待补充；data/ 十一类与 docs/ 六类资产齐备，README 改为数据/文档/应用三表
- 新增子模块：`data/context` → quanttide-context-of-game-development（游戏研发记忆）、`data/journal` → quanttide-journal-of-game-development（游戏研发日志），仓库初始化，内容待补充
- 新增子模块：`data/report` → quanttide-report-of-game-development（游戏研发报告），仓库初始化，内容待补充
- `data/intention` 首收两组意图：`qtgame-love/`（恋爱游戏，自创始人主体仓 `quanttide-intention-of-founder` 迁入）与 `qtgame-war/`（豫东战役战棋作战指令，自 `quanttide-roadmap-of-founder` 迁入）；子模块指针更新
- 新增子模块：`data/intention` → quanttide-intention-of-game-development（游戏研发意图），仓库初始化，内容待补充
- 新增子模块：`docs/gallery` → quanttide-gallery-of-game-development（游戏研发案例集），首收发布站 `publish/taptap.md`——TapTap H5 小游戏上线完整工作流
- 新增子模块：`data/profile` → quanttide-profile-of-game-development（游戏研发档案），首收 qtgame-tycoon 的 TapTap 上架资料（商店文案、素材规格、资质事实、包体与分发）
- bump `apps/qtgame-tycoon` → **v0.1.1**：一套源码多平台发布（`npm run build` 官网 / `build:xhs` 小红书 zip / `build:taptap`），移除 4399 渠道文案，小红书容器适配合入；GitHub Release [v0.1.1](https://github.com/quanttide/qtgame-tycoon/releases/tag/v0.1.1)
- 新增子模块：`data/library` → quanttide-library-of-game-development（量潮游戏研发图书馆），首收 `taptap/` 上架参考（H5 小游戏通道、流程、资质、物料、包体与 MCP 工具）与《TapTap 认证申请公函》模板
- 挂载既有仓：`apps/qtgame-love` → qtgame-love（量潮恋爱游戏，以 fiction 为原型、创始人已授权公司）
- 挂载既有仓：`apps/qtgame-tycoon` → qtgame-tycoon（量潮模拟经营游戏）、`apps/qtgame-war` → qtgame-war（量潮战旗游戏，与兵旗推演域双挂）
- 注册业务入口：`apps/qtgame` → qtgame（量潮游戏业务入口，React 网站）
- 初始化领域仓库；data/ 与 docs/ 资产暂未创建。
