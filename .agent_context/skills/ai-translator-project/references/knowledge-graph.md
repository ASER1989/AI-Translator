# AI Translator 项目知识图谱

## 1. 使用方式

本图谱回答三个问题：

1. 一个产品需求由哪些客户端、服务和核心引擎承载。
2. 模块之间允许沿什么方向依赖，哪些职责必须隔离。
3. 某项能力属于哪个版本，受哪些待确认决策或非功能约束影响。

节点编号在本文内稳定使用；未确认的产品决策统一使用 `Q*` 节点并保持虚线边界。

## 2. 总览图

```mermaid
flowchart LR
    subgraph Product["产品目标"]
        P1["AI 翻译与语言学习平台"]
        P2["上下文理解"]
        P3["个人学习记录"]
        P4["模型可配置"]
    end

    subgraph Clients["客户端"]
        C1["Browser Extension"]
        C2["Web Workbench"]
        C3["Electron Desktop"]
    end

    subgraph Services["业务服务"]
        S0["API Gateway"]
        S1["Translation Service"]
        S2["Context Service"]
        S3["Learning Service"]
        S4["History Service"]
        S5["Speech Service"]
        S6["Configuration"]
    end

    subgraph Engines["核心引擎与适配"]
        E1["Translation Engine"]
        E2["Context Engine"]
        E3["Language Learning Engine"]
        E4["Speech Engine"]
        E5["LLM Provider"]
        E6["TTS Provider"]
        E7["Data Engine"]
        A1["Prompt Manager"]
    end

    subgraph Data["数据与外部能力"]
        D1["PostgreSQL"]
        D2["SQLite（Desktop）"]
        D3["Redis"]
        D4["Object Storage"]
        X1["词典 / 拼音 / IPA 数据源"]
        X2["CLOUD_SYNC_PLACEHOLDER"]
    end

    subgraph Decisions["待确认决策"]
        Q1["Q1 模型接入"]
        Q2["Q2 Desktop 存储"]
        Q3["Q3 账号体系"]
        Q4["Q4 浏览器范围"]
        Q5["Q5 首期语言"]
        Q6["Q6 TTS 策略"]
    end

    P1 --> C1
    P1 --> C2
    P1 --> C3
    P2 --> E2
    P3 --> E7
    P4 --> S6

    C1 --> S0
    C2 --> S0
    C3 --> S0
    C1 --> E2
    C2 --> E3
    C3 --> E7
    S0 --> S1
    S0 --> S2
    S0 --> S3
    S0 --> S4
    S0 --> S5
    S0 --> S6

    S1 --> E1
    S2 --> E2
    S3 --> E3
    S4 --> E7
    S5 --> E4
    E1 --> E5
    E1 --> A1
    E2 --> E5
    E3 --> E5
    E3 --> X1
    E4 --> E6
    S6 -->|"连接测试"| E5
    S6 -->|"连接测试"| E6
    S4 --> D1
    S1 --> D3
    S5 --> D4
    E7 --> D2
    D2 -.-> X2

    Q1 -.-> E5
    Q2 -.-> D2
    Q2 -.-> D1
    Q3 -.-> S0
    Q4 -.-> C1
    Q5 -.-> E3
    Q6 -.-> E6
```

> 图中 `CLOUD_SYNC_PLACEHOLDER` 只表示 V1.3 预留位，不是已存在的 API 或服务。

## 3. 核心节点目录

| 节点 | 类型 | 职责 | 主要约束 | 来源 |
| --- | --- | --- | --- | --- |
| P1 | 产品目标 | 多端统一 AI 翻译与语言学习平台 | 三端共享核心能力 | PRD 1.1 |
| P2 | 产品目标 | 上下文理解 | 只翻译目标文本，不翻译辅助上下文 | PRD 2.1、10.1 |
| P3 | 产品目标 | 个人学习记录 | 历史、内容、统计、缓存分离 | PRD 4.2–4.4 |
| P4 | 产品目标 | 模型可配置 | Provider 抽象，Key 加密 | PRD 5.1、7 |
| C1 | 客户端 | 即时翻译入口 | 最小权限；处理 DOM/iframe/Shadow DOM 边界 | PRD 2 |
| C2 | 客户端 | 完整翻译工作台 | 原文译文对照；模块化结果与流式展示 | PRD 3 |
| C3 | 桌面客户端 | Electron 个人学习助手 | 复用 Web；独立窗口、托盘、快速唤起、自动更新、本地 SQLite/配置 | PRD 4 |
| S0 | 业务入口 | API Gateway | 路由、限流、流式协议、错误映射 | PRD 6.1 |
| S1 | 业务服务 | 翻译编排 | 流式、超时、重试、结构化结果 | PRD 2–3、7 |
| S2 | 业务服务 | 上下文提取与裁剪 | Level 1–5；预算限制；保留目标边界 | PRD 2.1、5.2 |
| S3 | 业务服务 | 发音、词源、例句编排 | 按需加载；专业数据源优先 | PRD 3.2–3.5 |
| S4 | 业务服务 | 查询历史管理 | 用户开关、保留期、删除与导出 | PRD 4.2、4.4 |
| S5 | 业务服务 | TTS 与朗读编排 | AI TTS/原生 TTS 降级、缓存 | PRD 3.3 |
| S6 | 配置能力 | 模型、翻译与桌面配置 | 多配置、测试连接、§5.4 默认值 | PRD 5 |
| E1 | 核心引擎 | Translation Engine | 分段合并、Prompt、结果校验 | PRD 10.4 |
| E2 | 核心引擎 | Context Engine | 选区、正文抽提、预算与定位 | PRD 2.1、2.2 |
| E3 | 核心引擎 | Language Learning Engine | IPA/拼音/词源/例句，不强制随翻译生成 | PRD 3.2–3.5、10.2 |
| E4 | 核心引擎 | Speech Engine | 播放控制、语速/音色、降级、缓存 | PRD 3.3 |
| E5 | 适配层 | LLM Provider | LLM 流式/JSON、取消、超时、错误映射与观测 | PRD 5.1、6.2、10.4 |
| E6 | 适配层 | TTS Provider | 语音合成、音色/语速、取消与语音错误映射 | PRD 3.3、5.1、6.1 |
| E7 | 核心引擎 | Data Engine | Hash、去重、归一化、统计、清理 | PRD 4.3–4.4、10.3 |
| A1 | 基础能力 | Prompt Manager | 版本化、输出约束、上下文优先级 | PRD 2.1、10.1 |
| D1 | 数据存储 | PostgreSQL | 服务端业务/配置数据 | PRD 6.1–6.3 |
| D2 | 数据存储 | SQLite | Desktop 历史、内容、统计、缓存 | PRD 4.1–4.4 |
| D3 | 数据存储 | Redis | 可重建翻译缓存/限流 | PRD 6.1–6.2 |
| D4 | 数据存储 | Object Storage | TTS 等二进制缓存 | PRD 6.1 |
| X1 | 外部能力 | 词典/拼音/IPA 数据源 | 发音准确性优先，按语言接入 | PRD 3.2、3.4 |

## 4. 关键关系与不变量

| 起点 | 关系 | 终点 | 约束/说明 |
| --- | --- | --- | --- |
| C1/C2/C3 | 调用 | S0 | 客户端不得绕过统一契约直接耦合具体 LLM |
| C1 | 采集选区与网页 | E2 | 上下文裁剪在发往模型前完成 |
| C2/C3 | 触发学习模块 | E3 | 学习模块按需调用，不作为翻译强依赖 |
| S1 | 编排 | E1 | 只翻译目标文本，并支持流式 |
| S2 | 将上下文传给 | E1/A1 | 上下文有预算、优先级和目标标记 |
| S1/S2/S3 | 通过 | E5 | 厂商差异只存在于 Provider 适配层 |
| S1 | 使用 | A1 | Prompt 必须可版本化、可复现 |
| S5 | 经 Speech Engine 调用 | E6 | TTS 与 LLM Provider 独立，共享错误/观测约定 |
| S6 | 验证 | E5/E6 | 运行模型连接测试或 TTS 测试播放 |
| S4 | 依赖 | E7 | 查询行为只记引用，不复制完整 AI 响应 |
| E7 | 读写 | D2 | 内容、行为、统计、学习详情分表/分域 |
| S5 | 缓存音频 | D4 | 缓存 Hash 覆盖文本、语言、声音、语速与格式 |
| E3 | 优先读取 | X1 | 发音、词源准确性不足时再使用 LLM 补充 |
| D2 | 预留 | 云同步 | V1.3；同步协议和账号边界确认前不实现 |

## 5. 数据流与所有权

```mermaid
flowchart LR
    INPUT["输入/选区"] --> CTX["Context Engine"]
    CTX --> REQ["TranslationRequest"]
    REQ --> TRANS["Translation Engine"]
    TRANS --> RESULT["TranslationResult"]
    RESULT --> UI["Translation UI"]
    UI -->|"按需"| LEARN["Pronunciation / Etymology / Examples"]
    UI -->|"按需"| VOICE["TTS / Voice"]
    UI -->|"用户开启"| HISTORY["QueryHistory"]
    HISTORY --> CONTENT["TranslationContent"]
    HISTORY --> VOCAB["Vocabulary / Stats"]
    VOICE --> CACHE["TTSCache"]
```

数据所有权：

- `Translation Engine` 拥有翻译编排与结果 Schema，不拥有历史开关。
- `Data Engine` 拥有 Hash、归一化、去重与清理，不负责解析模型文本。
- `History Service` 拥有保留策略和用户删除语义。
- `Learning Engine` 拥有学习内容，词级数据可跨翻译内容复用。
- `Speech Engine` 拥有播放状态与音频缓存，不将完整音频嵌入翻译内容。

## 6. 需求到架构的追踪矩阵

| 需求域 | 关键能力 | 承载节点 | 版本 | 图/文档 |
| --- | --- | --- | --- | --- |
| 多端协同 | 统一 API 与共享引擎 | C1–C3, S0, E1–E4 | V1.0 起 | 图 01 |
| 划词翻译 | 选区与 Level 1–5 上下文 | C1, S2, E2 | V1.1 | 图 02/03 |
| 网页翻译/总结 | 正文提取、清理、分块、合并 | C1, S2, E2, S1 | V1.1 | 图 03 |
| 文本翻译 | 多行输入、语言方向、流式、重译 | C2, S1, E1, A1 | V1.0 | 图 02 |
| 发音标注 | IPA/拼音/假名/罗马音 | S3, E3, X1 | V1.0（按范围确认） | 架构 3.2/5.2 |
| 词源/例句 | 按需加载、结构化展示 | S3, E3, E5 | V1.0 | 图 02 |
| TTS | 原生/AI 双模式与降级 | S5, E4, E6, D4 | V1.0 原生；V1.3 AI | 图 01/02 |
| Desktop 壳能力 | 独立窗口、托盘、快速唤起、自动更新、可选快捷键/开机启动 | C3 | V1.2 | 架构 3.1 |
| Desktop 历史 | SQLite、搜索、删除、导出 | C3, S4, E7, D2 | V1.2 | 图 04 |
| 高频词汇 | 归一化、聚合、时间范围 | E7, D2 | V1.2 | 图 04 |
| 数据冗余控制 | Hash、内容/行为/统计分离 | E7, D2/D4 | V1.2 | 图 04 |
| 设置 | 多配置、测试连接、PRD 默认值 | S6, E5, E6, A1 | V1.0 | 架构 5.4 |
| 安全隐私 | Key 加密、最小权限、可删除 | C1, S0, E5, E6, E7 | 全版本 | 架构 8 |

## 7. 允许与禁止的依赖方向

### 允许

1. 客户端 → 共享契约 → 统一 API。
2. 业务服务 → 核心引擎 → Provider 接口。
3. 核心引擎 → 存储接口；具体数据库适配位于基础设施层。
4. 客户端 UI → 结果模块；学习/TTS 模块可按用户操作触发。
5. Prompt Manager → Prompt 模板与 Schema；翻译编排读取版本化模板。

### 禁止

1. 客户端直接依赖某个 LLM/TTS 厂商 SDK 作为核心翻译路径。
2. Provider 层反向依赖 Web/Desktop UI。
3. 查询记录、翻译内容、统计与音频缓存互相复制整份数据。
4. 语言学习与 TTS 成为每次翻译的强制步骤。
5. 未确认决策被硬编码为不可迁移的产品约束。
6. 把 LangChain 作为翻译核心的硬依赖。

## 8. 非功能约束节点

| 节点 | 约束 | 主要影响模块 |
| --- | --- | --- |
| N1 | 短文本翻译支持流式响应 | S1, A1, C2, E5 |
| N2 | 超时、错误提示、有限重试 | S1, S3, S5, E5, E6 |
| N3 | API Key 加密且日志脱敏 | S6, E5, E6, S0 |
| N4 | 用户文本上传透明、历史可关闭/删除 | C1–C3, S4, E7 |
| N5 | 新增 Provider 不改客户端和核心编排 | E5, E6, S1–S5 |
| N6 | 插件最小权限与 DOM 兼容边界 | C1, E2 |
| N7 | 缓存容量、TTL、LRU 与孤儿清理 | E7, D3, D4 |

## 9. 待确认决策节点

| 节点 | 主题 | 当前状态 | 影响边 |
| --- | --- | --- | --- |
| Q1 | 模型接入策略 | 待确认 | E5，S6，LLM 连接测试 |
| Q2 | Desktop 数据存储 | 待确认 | C3，D1，D2，未来同步 |
| Q3 | 用户账号体系 | 待确认 | S0，S6，D1，隐私流程 |
| Q4 | 浏览器范围 | 待确认 | C1，扩展框架与发布 |
| Q5 | 首期翻译语言 | 待确认 | E3，X1，Prompt，测试矩阵 |
| Q6 | TTS 策略 | 待确认 | S5，E4，E6，D4，成本与降级 |
| Q7 | 内容—词汇物理关系 | 待确认 | TranslationContent，Vocabulary |

## 10. 图谱维护规则

- 新增能力时，先补充节点与关系，再修改架构文档和设计图。
- 任一关系若跨越当前阶段边界，必须标注“预留”或“待确认”。
- 删除或重命名节点前，同步检查 `architecture.md`、`development-conventions.md` 和 `.design/` 引用。
- 图谱中的需求追踪矩阵是 PRD 到架构的最小闭环；实现代码时应再对接到具体源码位置。
