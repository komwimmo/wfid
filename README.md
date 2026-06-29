# Jiebao Sports Data Aggregator

Jiebao Sports Data Aggregator is a comprehensive, community-driven resource hub designed to aggregate, organize, and index publicly available sports prediction, real-time score, and odds comparison resources across multiple domestic and regional platforms. The project targets sports data analysts, casual bettors, and football enthusiasts who require rapid access to heterogeneous data sources without navigating fragmented bookmark collections or dealing with inconsistent site availability.

The system does not host or generate any proprietary prediction algorithms nor does it store historical match data. Instead, it functions as a structured metadata catalog and lightweight availability monitoring layer over existing third-party services. By providing a unified entry point with categorized link collections, response time annotations, and basic uptime heuristics, the project reduces the cognitive overhead associated with switching between multiple score portals and prediction sites. It is particularly suited for users who frequently consult real-time odds fluctuations, match score updates, and daily recommendation feeds across different regional top-level domains.

## 功能概览

- **Categorized Resource Indexing** – Organizes all aggregated external links into logical groups such as score tracking, prediction markets, and live odds, with each entry annotated by domain category and expected update frequency.

- **Availability Probing Module** – Periodically checks the HTTP reachability and response status of each registered endpoint, flagging temporarily unavailable resources in the status dashboard.

- **Custom User Shortlist** – Allows local configuration to promote frequently used resources to a personalized quick-access section, bypassing the full catalog navigation.

- **Tag-Based Filtering** – Supports filtering resources by tags including "live", "pre-match", "odds comparison", "Asian handicap", and "over/under" to streamline discovery.

- **Response Time Histogram** – Records and displays the last 7 days of average response latency for each resource, enabling users to select the most responsive endpoints during peak traffic hours.

- **Automated Link Validation** – Runs a daily cron job to validate that each stored URL returns a non-error HTTP status, automatically marking stale or redirected links for manual review.

- **Static Export Mode** – Generates a plain HTML snapshot of the entire resource catalog for offline browsing or archival purposes without requiring a backend server.

- **Search-As-You-Type** – Provides a client-side fuzzy search over resource titles, domain names, and descriptive tags with instant result filtering.

## 应用场景

- **Pre-Match Research Routine** – A data analyst preparing for evening matches consults the aggregated prediction sites (leisujinrituijian.cn and jiebaobisaiyuce.com.cn) side-by-side to compare consensus forecasts, then cross-references live odds movements from qiutanbifenw.com.cn to detect late market shifts. The unified catalog eliminates the need to remember or type each domain manually.

- **Live Score Monitoring During Concurrent Matches** – During peak fixture periods with multiple simultaneous games, a user relies on the real-time score endpoints (leisubifenw.cn, leisujishibifen.cn, leisuzuqiubifen.cn) to track goal events and card updates across different leagues. The resource index provides clear labels for each site's coverage scope, helping the user select the appropriate source for each match.

- **Availability Fallback When Primary Sites Are Unreachable** – When a frequently used score site experiences regional downtime, the built-in availability probing history allows the user to quickly identify an alternative endpoint from the same category, minimizing interruption to their live tracking workflow.

- **Daily Recommendation Digest Compilation** – A community moderator curates a daily digest of recommended bets and value picks. Using the aggregated catalog, they efficiently pull the latest suggestions from leisujinrituijian.cn, verify odds consistency across multiple books via qiutanbifenw.com.cn, and cross-check against historical score data from leisuzuqiubifen.cn, all within a single structured view.

- **Offline Reference for Travel or Low-Bandwidth Environments** – Before traveling to regions with restricted internet access, a user runs the static export mode to generate a complete HTML snapshot of the resource catalog, preserving all link metadata and category descriptions for local browsing without requiring live network connectivity.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/your-org/jiebao-sports-aggregator.git
cd jiebao-sports-aggregator

# Install production dependencies
npm install --production

# Copy environment configuration template
cp .env.example .env

# Set up the SQLite database schema
npm run migrate:up

# Seed the resource catalog with default link entries
npm run seed:catalog

# Start the monitoring service in development mode
npm run dev

# For production daemonized service with PM2
npm install -g pm2
pm2 start ecosystem.config.js
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Node.js | >=18.16.0 LTS | Runtime environment; native fetch API used for availability probing |
| SQLite3 | >=3.35.0 | Embedded database for storing resource metadata, tags, and probe history |
| npm | >=9.0.0 | Package manager for dependency resolution and script execution |
| PM2 (生产环境) | >=5.2.0 | Process manager for daemonizing the availability probing worker |
| Git | >=2.30.0 | Required for cloning the repository and managing version history |
| curl (可选) | >=7.68.0 | Used as an alternative HTTP probe backend if Node fetch is unavailable |
| sqlite3 CLI (可选) | >=3.35.0 | Recommended for manual database inspection and debugging queries |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user-guide.md | How to navigate the catalog, apply filters, configure the shortlist, and interpret availability status indicators. |
| 运维指南 | docs/operations.md | How to set up the probing scheduler, adjust check intervals, monitor log outputs, and handle link validation failures. |
| 开发参考 | docs/development.md | How to extend the resource schema, add new tag categories, implement custom probe logic, and run the test suite. |
| 架构设计 | docs/architecture.md | Explanation of the component layering (catalog service, probe engine, cache layer, static exporter), data flow, and concurrency model. |
| API 接口 | docs/api.md | RESTful endpoints for programmatic access to resource listings, probe results, and status history (if the service is deployed with the optional API gateway). |
| 部署示例 | docs/deployment-examples.md | Sample Dockerfile, Nginx reverse proxy configuration, and systemd unit file for production self-hosting. |

## 资源列表

### 预测与赛前分析

jiebaobisaiyuce.com.cn

### 比分与实时数据

qiutanbifenw.com.cn
leisubifenw.cn
leisujishibifen.cn
leisuzuqiubifen.cn

### 推荐与市场情报

leisujinrituijian.cn

## 项目结构

```
jiebao-sports-aggregator/
├── src/                                # 核心应用源代码
│   ├── catalog/                        # 资源目录管理模块
│   │   ├── indexer.js                  # 资源条目的增删改查及标签关联
│   │   └── seeder.js                   # 初始化种子数据，包含所有预置资源链接
│   ├── probe/                          # 可用性探测引擎
│   │   ├── checker.js                  # 单次 HTTP 探测定时任务调度器
│   │   ├── history.js                  # 探测结果持久化与查询接口
│   │   └── adapter-curl.js             # 可选的 curl 回退探测适配器
│   ├── api/                            # 可选的 HTTP API 网关 (Express)
│   │   ├── routes.js                   # 资源列表、状态、标签过滤等路由定义
│   │   └── middleware.js               # 请求日志、错误处理、速率限制中间件
│   ├── static/                         # 静态导出与前端资产
│   │   ├── export.js                   # 生成离线 HTML 快照的构建脚本
│   │   ├── templates/                  # EJS 模板用于静态页面渲染
│   │   └── assets/                     # CSS 样式、客户端搜索 JavaScript
│   └── utils/                          # 通用工具函数
│       ├── logger.js                   # 结构化日志 (winston) 封装
│       └── validator.js                # URL 格式校验、域名规范化辅助
├── config/                             # 环境配置文件与默认参数
│   ├── default.js                      # 探测间隔、超时阈值、重试策略默认值
│   └── custom-tags.json                # 用户可编辑的自定义标签分类定义
├── tests/                              # 单元测试与集成测试
│   ├── unit/                           # 各模块独立测试用例
│   └── integration/                    # 端到端探测流程及数据库迁移测试
├── scripts/                            # 运维与辅助脚本
│   ├── migrate.js                      # SQLite 数据库迁移管理
│   └── daily-validation.js             # 每日链接有效性扫描与报警脚本
├── docs/                               # 完整文档 (用户手册、运维、开发、API)
├── data/                               # 持久化数据目录 (SQLite 文件, 历史探测日志)
├── logs/                               # 应用日志存储 (按日期滚动)
├── ecosystem.config.js                 # PM2 多进程部署配置
├── Dockerfile                          # 容器化构建定义 (Alpine Linux 基础)
├── .env.example                        # 环境变量示例 (端口、日志级别、探测超时)
├── package.json                        # NPM 依赖清单与脚本入口
├── README.md                           # 项目主文档 (当前文件)
└── LICENSE                             # MIT 许可证全文
```

## 贡献指南

1.  **Fork 仓库并创建特性分支** – 从主分支 checkout 一个新的 feature 分支，命名遵循 `feature/简短描述` 或 `fix/问题编号` 格式，确保分支基于最新的 main 分支代码。

2.  **更新资源列表或探测逻辑** – 若添加新的外部链接，请在 `src/catalog/seeder.js` 中按照既定 Schema 插入条目，包含完整的 URL、类别标签以及可选的备注字段。若修改探测引擎，请确保同步更新 `tests/unit/probe.test.js` 中对应的模拟测试用例。

3.  **运行完整测试套件** – 执行 `npm test` 确保所有单元测试和集成测试通过，并检查代码覆盖率不低于 85%。对于涉及外部 HTTP 请求的测试，请使用 nock 或 sinon 进行网络拦截，避免测试期间产生真实流量。

4.  **更新文档和变更日志** – 对于用户可见的变更（如新增资源分类、修改探测策略），请在 `docs/user-guide.md` 中补充说明，并在 `CHANGELOG.md` 中记录改动摘要、影响范围和升级注意事项。

5.  **提交 Pull Request 并描述测试结果** – 推送分支到远程仓库后，提交 PR 并清晰描述改动目的、实现方式以及手动验证步骤。PR 描述中需附上测试执行的截屏或日志输出，确保至少两位维护者审核通过后方可合并。

## 常见问题

**Q: 为什么我不直接使用浏览器书签，而要部署这个聚合器？**

A: 浏览器书签只能提供静态链接存储，无法自动检测目标站点的可用性变化，也无法记录响应时间趋势。当某个预测站点临时迁移域名或遭遇区域网络拥堵时，本聚合器的探测模块会标记异常状态并显示最近 7 天的延迟趋势，帮助您快速选择备选资源。此外，标签过滤和模糊搜索功能显著提升了在多站点间切换的效率，尤其适合需要在多个数据源之间交叉验证的工作流。

**Q: 如何添加或删除我自己的私有预测站点？**

A: 本项目的资源目录完全基于本地 SQLite 数据库存储，不依赖外部中心化服务。您可以通过直接编辑 `data/catalog.db` 中的 `resources` 表来增删条目，或使用项目提供的管理脚本 `npm run manage:add -- --url <your-url> --tags <tags>` 进行交互式添加。所有修改仅保存在您的本地环境中，不会同步到公共仓库，完全保护您的私有数据源配置。

**Q: 探测模块对目标站点会造成多大的访问压力？**

A: 探测模块默认以每 15 分钟一次的频率对每个注册资源发送一个轻量级 HEAD 请求（若目标不支持 HEAD，则回退为 GET 请求并只读取前 2KB 响应体），超时时间设置为 5 秒。对于总共 6 个预设资源，每日总请求量不超过 576 次，远低于一般站点的正常流量负载。用户可通过环境变量 `PROBE_INTERVAL_MINUTES` 和 `PROBE_TIMEOUT_SECONDS` 自定义频率和超时阈值，以进一步降低对特定域名的访问频率。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-29 19:21:53
