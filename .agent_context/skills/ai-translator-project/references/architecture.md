# AI Translator 架构设计

## 1. 文档状态

- 状态：目标架构基线
- 范围：浏览器插件、Web、Desktop、统一业务服务、AI 适配层与数据存储
- 输入依据：`需求说明.md`、`README.md` 与当前仓库状态
- 重要边界：当前仓库处于初始化阶段，本文中的模块、接口和目录是设计基线，不表示代码已经存在或接口已经发布
- 待确认决策：原始 PRD 第 9 节六项产品决策统一在第 11 节保留为“待确认”

## 2. 目标与原则

AI Translator 的目标是让浏览器插件、Web 工作台和 Electron 桌面端共享翻译、上下文理解、语言学习、语音与个人数据能力，避免三端重复实现核心逻辑。

架构遵循以下原则：

1. **共享核心能力**：三端通过统一 API 调用 Translation、Context、Language Learning、History 和 Speech 能力。
2. **结构化结果**：翻译输出不是单一文本块，而是可独立加载和扩展的结构化 `TranslationResult`。
3. **能力解耦**：翻译、发音标注、词源、例句与 TTS 分为独立能力，不要求每次翻译都生成全部内容。
4. **Provider 隔离**：LLM 与 TTS 通过各自 Provider 接口接入，并共享能力声明、错误映射和观测约定；翻译核心不依赖 LangChain。
5. **数据职责分离**：翻译内容、查询行为、词汇聚合、学习详情和语音缓存分别建模，避免重复存储。
6. **安全与最小权限**：API Key、用户文本和本地历史遵循最小采集、加密存储和可删除原则。
7. **渐进交付**：按 V1.0 → V1.3 演进，避免首期同时建设所有客户端和所有高级能力。

## 3. 系统总体架构

设计图：[系统总体架构图](../../../../.design/01-system-architecture.svg)（PNG 预览：[01-system-architecture.png](../../../../.design/01-system-architecture.png)）

```mermaid
flowchart TB
    subgraph Clients["客户端体验层"]
        EXT["Browser Extension"]
        WEB["Web Workbench"]
        DESK["Electron Desktop"]
    end

    subgraph Services["统一业务服务"]
        GW["API Gateway"]
        TR["Translation Service"]
        CTX["Context Service"]
        LRN["Learning Service"]
        HIS["History Service"]
        TTS["TTS Service"]
        CFG["Configuration"]
    end

    subgraph AI["AI 适配层"]
        LLM["LLM Provider"]
        PROMPT["Prompt Manager"]
        TTS_P["TTS Provider"]
    end

    subgraph Storage["数据存储"]
        PG["PostgreSQL"]
        SQLITE["SQLite（Desktop）"]
        REDIS["Redis"]
        OBJ["Object Storage"]
    end

    EXT --> GW
    WEB --> GW
    DESK --> GW
    GW --> TR
    GW --> CTX
    GW --> LRN
    GW --> HIS
    GW --> TTS
    GW --> CFG
    TR --> LLM
    CTX --> LLM
    LRN --> LLM
    TR --> PROMPT
    TTS --> TTS_P
    CFG -->|"连接测试"| LLM
    CFG -->|"连接测试"| TTS_P
    HIS --> PG
    TR --> REDIS
    TTS --> OBJ
    DESK -. "本地历史与缓存" .-> SQLITE
```

### 3.1 客户端层

| 客户端 | 定位 | 关键能力 | 数据策略 |
| --- | --- | --- | --- |
| Browser Extension | 即时翻译入口 | 划词翻译、网页全文翻译、网页总结、侧边面板 | 本地保存轻量配置；必要时调用统一 API |
| Web Workbench | 完整翻译工作台 | 文本翻译、发音、词源、例句、语音、模型与翻译设置 | V1 服务端保存用户配置；“账号/云端”仍待确认 |
| Electron Desktop | 个人翻译与学习助手 | 复用 Web 能力、系统托盘、查询历史、高频词汇、本地缓存 | SQLite 保存历史和缓存；跨设备同步仅预留 |

Desktop 壳能力基线：

- 复用 Web 全部业务能力，使用独立窗口运行。
- 支持系统托盘、快速唤起翻译窗口，以及本地配置和数据管理。
- 自动更新为基础能力；全局快捷键、开机启动为可选能力，不得阻断正常启动。
- 查询记录、高频词汇与缓存清理遵循 §5.4 的桌面默认值和 §7 的数据边界。

### 3.2 统一业务服务

- **API Gateway**：承接入站协议、路由、限流、错误映射和流式响应。用户账号能力是否进入 V1 取决于第 11 节 Q3。
- **Translation Service**：接收翻译请求，组织上下文与 Prompt，调用 LLM，产出结构化翻译并支持流式传输与重试。
- **Context Service**：处理划词 Level 1–5 上下文、网页正文清理与分块；保证模型只翻译目标文本。
- **Learning Service**：编排 IPA、拼音、词源和例句等学习能力，优先后接专业词典或转写组件，再按需调用 LLM。
- **History Service**：管理 Desktop 查询记录、导出、删除和保留策略；查询行为与翻译内容分离。
- **TTS Service**：编排 AI TTS Provider 与浏览器原生 TTS 的降级路径，管理语音缓存和过期策略。
- **Configuration**：承载 §5.4 的模型、翻译与桌面配置默认值、多配置管理和连接测试；是否作为独立服务在实现阶段决定，不提前拆分微服务。

### 3.3 核心引擎与适配层

目标抽象：

- **Translation Engine**：翻译编排、分段、合并、失败恢复和结构化结果生成。
- **Context Engine**：选区和网页上下文提取、Token 预算裁剪、目标文本定位。
- **Language Learning Engine**：发音、词源、例句及其外部数据源适配。
- **Speech Engine**：朗读队列、语速/音色、缓存与降级。
- **LLM Provider**：承担 LLM 调用、流式响应、取消、超时、重试和结构化输出能力。
- **TTS Provider**：承担语音合成、音色/语速/格式能力声明、取消与语音错误分类。
- **Data Engine**：内容哈希、查询记录、词汇归一化、统计聚合、缓存和清理。
- **Prompt Manager**：Prompt 模板、版本、输出约束和结构化 JSON 校验。

AI 适配层采用独立的 LLM Provider 与 TTS Provider 接口，两者共享能力声明、鉴权、超时、错误映射和观测约定，但不合并运行接口。Provider 只描述能力边界，不绑定具体厂商；LangChain 可以作为后续复杂 Agent/工具调用能力，但不作为翻译业务核心依赖。

### 3.4 数据层

| 存储 | 目标用途 | 边界 |
| --- | --- | --- |
| PostgreSQL | 服务端用户配置、业务数据及后续账号/同步数据 | V1.0 是否引入服务端用户数据取决于账号决策 |
| SQLite | Desktop 查询历史、翻译内容、学习详情、统计与本地缓存 | 桌面端本地优先，需支持导出、删除和压缩 |
| Redis | 翻译缓存、短时任务和限流状态 | 只缓存可重建数据，不作为唯一事实源 |
| Object Storage | AI TTS 音频等二进制产物 | 文件名按缓存 Hash，按 TTL/容量清理 |

## 4. 建议代码组织

该目录是后续实现建议，初始化任务不创建业务代码：

```text
apps/
  web/                  # React + TypeScript 工作台
  extension/            # 浏览器插件
  desktop/              # Electron 壳与本地集成
  api/                  # NestJS 统一业务服务
packages/
  contracts/            # 请求、响应、流式事件与错误契约
  domain/               # 领域模型与纯业务规则
  engines/              # Translation/Context/Learning/Speech/Data
  providers/            # LLM/TTS Provider 适配
  prompts/              # Prompt 模板、版本与校验
  ui/                   # 共享组件与设计令牌
.agent_context/skills/   # 项目知识、规范与上下文
.design/                 # 架构图和设计图
```

共享契约与领域规则应放在 `packages/`，客户端只负责交互、设备能力和轻量本地状态；服务端负责需要统一变更、缓存或安全边界的业务编排。

## 5. 核心领域契约

### 5.1 翻译请求

`TranslationRequest` 至少包含：

```json
{
  "text": "选中的原文",
  "context": {
    "sentence": "所在完整句子",
    "paragraph": "所在段落",
    "surroundingText": "前后相邻内容",
    "pageTitle": "网页标题",
    "pageUrl": "网页地址"
  },
  "sourceLanguage": "auto",
  "targetLanguage": "zh-CN"
}
```

约束：

- `context` 只辅助理解，模型必须只翻译 `text`。
- 默认上下文层级为 Level 3（所在段落），必要时扩展至 Level 4。
- 请求需携带上下文裁剪结果或可复现的裁剪策略，避免无限制增加 Token。

### 5.2 结构化结果

`TranslationResult` 是客户端共享的稳定结构，建议由以下模块组成：

| 模块 | 内容 | 加载策略 |
| --- | --- | --- |
| Translation | 译文、源/目标语言、模型与生成元数据 | 翻译完成即返回 |
| Pronunciation | IPA、拼音、假名或罗马音 | 按语言与用户设置按需返回 |
| Etymology | 词源、词根词缀、历史演变、派生词 | 点击词源模块时加载 |
| Examples | 例句原文、译文、可配置数量 | 点击例句模块时加载 |
| Voice | 音频地址或可播放状态、Provider、缓存键 | 用户触发朗读时加载 |

核心字段应独立，即使用户只翻译整句，也不强制生成学习模块。流式协议需要区分文本增量和最终结构化元数据。

### 5.3 Provider 公共契约与独立接口

LLM Provider 与 TTS Provider 各自暴露独立能力接口，同时共享以下调用与治理契约：

- 能力声明：LLM 声明模型、流式、JSON 输出与 Token 限制；TTS 声明音色、语言、语速与格式。
- 调用：共享超时、取消和错误语义；LLM 接受上下文/目标文本与输出限制，TTS 接受文本、语言、音色与语速。
- 错误映射：鉴权、限流、超时、内容拒绝、网络和供应商异常。
- 观测：请求 ID、耗时、用量/音频元数据与错误分类；不得记录明文 API Key 或完整敏感文本。

### 5.4 配置项与默认基线

设置分为模型配置、翻译配置和桌面专属配置。以下默认值属于跨端契约，应在配置领域集中定义，不得分散硬编码。

#### 模型配置

- 支持多套命名配置，并允许不同功能选择不同模型；V1 可先共用同一个 LLM，但领域接口需保留按功能分配的扩展位。
- LLM 字段：配置名称、服务商、API Base URL、API Key、模型名称、温度、最大输出 Token、请求超时、测试连接。
- 温度 UI 可展示为“创造性/润色程度”，但必须说明它映射到底层 `temperature`，二者不是严格等价概念。
- TTS 字段：服务商、API 地址、API Key、模型名称、音色、语速、测试播放；Provider 不支持音色时需明确隐藏或禁用。

#### 翻译配置

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| 默认源语言 | 自动识别 | 可手动覆盖 |
| 默认目标语言 | 中文 | 可按用户配置修改 |
| 例句数量 | 3 | 可设置范围 1–10 |
| 上下文提取 | 开启 | 关闭时只发送目标文本 |
| 上下文长度 | 自动 | 受预算与隐私设置约束 |
| 默认翻译风格 | 自然流畅 | 作为 Prompt 变量，不改变结构契约 |
| 显示英语音标 | 开启 | 按用户开关与语言能力展示 |
| 显示中文拼音 | 开启 | 按用户开关与语言能力展示 |
| 自动朗读 | 关闭 | 翻译完成后不自动播放 |

#### 桌面专属配置

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| 保存查询记录 | 开启 | 关闭后不新增历史与高频统计 |
| 历史记录保留期限 | 永久 | 可选 30 / 90 / 180 天 |
| 高频词汇统计 | 开启 | 依赖查询记录；关闭历史时同步关闭或明确提示不可用 |
| 自动清理缓存 | 开启 | 周期清理过期缓存与孤儿数据 |
| 最大缓存空间 | 500 MB | 覆盖翻译缓存与 TTS 音频缓存上限 |
| 自动同步 | 关闭 | V1.3 预留能力，确认账号与同步方案前不启用 |

## 6. 关键运行链路

设计图：[核心翻译链路](../../../../.design/02-translation-flow.svg)（PNG 预览：[02-translation-flow.png](../../../../.design/02-translation-flow.png)）

### 6.1 文本/划词翻译

1. 客户端采集目标文本、语言方向与允许的上下文。
2. Context Engine 提取并裁剪上下文，保留目标文本边界。
3. Translation Service 组装版本化 Prompt，调用 LLM Provider 并支持流式返回。
4. 解析并校验 `TranslationResult`；异常时执行超时、重试或可回退路径。
5. 客户端先展示 Translation，再按用户操作加载 Pronunciation、Etymology、Examples 或 Voice。
6. 用户开启保存策略时，Desktop 写入 `QueryHistory`；统计基于行为增量更新。

### 6.2 插件上下文与网页处理

设计图：[上下文与网页处理链路](../../../../.design/03-context-and-web-pipeline.svg)（PNG 预览：[03-context-and-web-pipeline.png](../../../../.design/03-context-and-web-pipeline.png)）

- 划词上下文按 Level 1–5 提取：目标文本、完整句子、所在段落、相邻段落、标题/URL。
- 网页全文翻译与智能总结是两个独立操作。
- 网页正文先清理广告、导航和无关内容，再识别标题/正文并分块；长文分批处理后合并，不简单截断。
- 动态加载、iframe、Shadow DOM、付费墙与 CORS 都必须有用户可见的边界或降级策略。

### 6.3 桌面历史、词汇与缓存

- 保存查询记录关闭时，不新增历史、不参与统计，并释放仅服务历史的临时数据。
- 相同翻译不重复存储；相同查询行为可关联同一个 `TranslationContent`。
- 词汇统计保留原始词形并记录归一化后的基础词形。
- TTS 与翻译内容分别缓存，支持 TTL、LRU、最大缓存空间和一键清理。

## 7. 数据模型与去重

设计图：[数据模型](../../../../.design/04-data-model.svg)（PNG 预览：[04-data-model.png](../../../../.design/04-data-model.png)）

### 7.1 实体职责

| 实体 | 职责 | 关键约束 |
| --- | --- | --- |
| `TranslationContent` | 保存可复用的原文/译文内容 | Hash 必须包含文本、语言方向、模型配置和 Prompt 版本 |
| `QueryHistory` | 保存一次查询行为 | 通过 `content_id` 引用内容，不复制完整 AI 响应 |
| `Vocabulary` | 保存标准词形与语言 | 同时保留原始词形用于学习 |
| `VocabularyStats` | 聚合查询次数与最近查询时间 | 增量更新，不做每次全量计算 |
| `LearningDetails` | 保存音标、词源和例句等词级内容 | 与翻译内容分离，按词复用 |
| `TTSCache` | 保存语音缓存元数据与地址 | 独立 Hash、TTL、容量与过期清理 |

### 7.2 Hash 与复用

- `content_hash = hash(normalized_text, language_pair, model_config_hash, prompt_version)`。
- V1 基线不包含 `context_fingerprint`。若后续需要上下文敏感缓存，必须将其作为独立字段引入，并同步升级 Hash 规则/版本与回归样例，禁止静默改变旧键语义。
- `cache_hash` 需覆盖文本、语言、TTS Provider/模型、音色、语速和输出格式。
- 去重只复用可复用内容，不合并查询行为；统计仍按实际查询次数累加。

### 7.3 需要澄清的关系

PRD 的概念关系将 `TranslationContent` 到 `Vocabulary` 表示为 `||--o{`，但同一词汇通常会出现在多个翻译内容中，一个内容也会抽取多个词汇。物理建模前需要确认使用关联表还是 `VocabularyOccurrence` 表；在该决策确认前，设计图保留概念关系并标注为待落地。

## 8. 安全、隐私与非功能要求

| 类别 | 基线要求 |
| --- | --- |
| API Key | 加密存储；不写入日志、前端遥测或 URL；测试连接与正式请求分离 |
| 用户文本 | 明确展示是否上传到模型服务商；支持关闭历史记录与清理本地数据 |
| 浏览器权限 | 遵循最小权限；正文提取、剪贴板、快捷键按能力申请 |
| 稳定性 | 支持超时、取消、有限重试、结构化错误与流式中断恢复提示 |
| 性能 | 短文本翻译支持流式；长文分块并行度受 Provider 限流约束 |
| 可扩展性 | 新增 LLM/TTS Provider 不应修改客户端或核心翻译编排 |
| 国际化 | UI 文案可本地化；语言检测与朗读语言解耦 |
| 可维护性 | 业务、Provider、存储与 Prompt 分层；契约版本显式化 |

## 9. 版本演进

| 版本 | 交付范围 | 主要架构增量 |
| --- | --- | --- |
| V1.0 | Web 翻译工作台、LLM 配置、上下文翻译、IPA/拼音、词源、例句、浏览器原生 TTS | 统一 API、核心引擎、Provider 抽象、结构化结果、基础配置 |
| V1.1 | 浏览器插件；划词翻译、上下文提取、网页全文翻译与总结、侧边面板 | 选区/网页上下文提取、分块合并、扩展最小权限 |
| V1.2 | Electron Desktop、SQLite、查询记录、高频词汇、去重与缓存清理 | 本地数据引擎、历史/统计分离、缓存治理与导出 |
| V1.3 | AI TTS、账号、多端同步、生词本/复习、导出、多模型切换 | 账号与同步契约、TTS Provider、对象存储与云同步 |

## 10. 验收映射

| 需求 | 架构承载 | 证据 |
| --- | --- | --- |
| 三端统一能力 | 客户端层 + 统一业务 API + 共享引擎 | 图 01；第 3 节 |
| 上下文翻译 | Context Engine + `TranslationRequest` | 图 02/03；第 5–6 节 |
| 结构化学习结果 | `TranslationResult` + Learning Service | 图 02；第 5.2 节 |
| TTS 双模式与降级 | Speech Engine + TTS Provider | 图 01/02；第 3.3、6.1 节 |
| Desktop 历史与高频词 | Data Engine + SQLite + 六个实体 | 图 04；第 6.3、7 节 |
| Desktop 壳能力 | Electron 独立窗口、托盘、快速唤起、自动更新与本地管理 | 第 3.1 节 |
| 配置与默认值 | Configuration + 模型/翻译/桌面配置契约 | 第 5.4 节 |
| 数据冗余控制 | Hash + 内容/行为/统计分离 + TTL/LRU | 图 04；第 7 节 |
| 安全与隐私 | Provider 隔离、最小权限、加密与删除策略 | 第 8 节 |

## 11. 待确认产品决策

以下决策来自 PRD，当前均未定案：

| 编号 | 决策项 | 可选方案 | 架构影响 |
| --- | --- | --- | --- |
| Q1 | 模型接入策略 | A：OpenAI API 兼容格式；B：多厂商独立 API；C：两者兼容 | Provider 接口、配置字段、测试连接与错误映射 |
| Q2 | Desktop 数据存储 | A：完全本地；B：云端；C：本地优先并预留同步 | SQLite/PostgreSQL 边界、同步协议与冲突处理 |
| Q3 | 用户账号体系 | A：无账号；B：可选登录；C：必须登录 | API Gateway、用户配置、数据归属与隐私流程 |
| Q4 | 浏览器支持范围 | A：Chrome + Edge；B：增加 Firefox；C：后续支持 Safari | 扩展框架、Manifest、API 兼容与发布流程 |
| Q5 | 首期翻译语言 | A：中英互译；B：多语言 | 语言检测、发音数据源、Prompt 与测试矩阵 |
| Q6 | TTS 策略 | A：浏览器原生；B：AI TTS；C：双模式兼容 | Speech Engine、缓存、降级与成本 |

附加技术待确认项：

- `TranslationContent` 与 `Vocabulary` 的多对多物理建模方式。
- V1.0 是否同时引入 Redis 与 Object Storage，或先以单服务存储保持最小部署面。
- 专业发音/词源数据源的首期接入顺序与授权方式。

## 12. 主要风险与控制

1. **上下文与去重冲突**：V1 基线 Hash 不包含上下文指纹；若出现上下文敏感缓存需求，必须引入独立字段和 Hash 版本升级，并用回归样本验证复用边界。
2. **长文本成本与延迟**：必须分块、限流、合并并优先流式展示；不得通过截断掩盖问题。
3. **学习模块过度调用模型**：发音优先用专业数据源；词源/例句按需加载并缓存。
4. **插件 DOM 兼容性**：动态页面、iframe、Shadow DOM 需要分层提取与清晰降级。
5. **数据增长失控**：内容、行为、统计、音频分别治理；提供保留期、容量上限、TTL 与孤立数据清理。
6. **供应商耦合**：所有厂商差异留在 Provider 层；共享契约不暴露厂商专有字段。
7. **过早微服务化**：V1.0 优先模块化单体，业务边界先稳定，再根据部署和容量需求拆分。

## 13. 设计图索引

- [01 系统总体架构](../../../../.design/01-system-architecture.png)
- [02 核心翻译链路](../../../../.design/02-translation-flow.png)
- [03 上下文与网页处理链路](../../../../.design/03-context-and-web-pipeline.png)
- [04 数据模型](../../../../.design/04-data-model.png)
