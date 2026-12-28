---
name: ai-translator-project
description: AI Translator 项目的架构、领域知识图谱与开发约束。修改跨端功能、领域边界、数据模型、Provider 接入、安全隐私或版本规划前使用；不用于通用翻译或无关项目。
---

# AI Translator 项目上下文

该 skill 是 AI Translator 的项目级知识入口，用于在规划、实现和评审前快速恢复系统边界与约束。

## 按任务读取参考

- 设计或修改系统结构、模块边界、接口、数据流、部署和演进路线时，读取 [references/architecture.md](references/architecture.md)。
- 定位需求对应的模块、依赖方向、数据归属或版本范围时，读取 [references/knowledge-graph.md](references/knowledge-graph.md)。
- 编写代码、接口、测试、数据模型或安全相关实现前，读取 [references/development-conventions.md](references/development-conventions.md)。
- 需要查看整体可视化时，使用仓库根目录 `.design/` 下的 `01`–`04` 号 SVG/PNG 设计图。

## 当前项目基线

- 仓库处于初始化阶段，尚无产品代码；`architecture.md` 描述目标架构，不代表已经实现。
- 浏览器插件、Web 与 Desktop 共享统一业务 API 和核心能力，不应各自复制翻译引擎。
- 翻译、语言学习与 TTS 按能力拆分；发音标注、词源、例句和语音应在需要时加载。
- AI 适配层采用独立的 LLM Provider 与 TTS Provider 接口，两者共享能力声明、错误映射和观测约定。
- 翻译内容是内容数据，查询记录是行为数据，高频统计是聚合数据，三者必须分离。
- V1 `content_hash` 基线为标准化文本、语言方向、模型配置与 Prompt 版本，不包含上下文指纹；若后续变更必须显式升级 Hash 规则/版本。
- 配置默认值与 Desktop 壳能力以 `architecture.md` §5.4 和 §3.1 为基线，不在客户端分散硬编码。
- 原始 PRD 中的模型接入策略、账号体系、桌面存储、浏览器范围、首期语言和 TTS 策略均仍为“待确认”，不得在实现中擅自固化。

## 更新规则

- 需求新增或架构变更时，同步更新相关 reference、知识图谱与 `.design/` 图源，避免文档与实现漂移。
- 未确认的产品决策保留选项和影响分析；只有获得明确确认后，才能改为“已确认”。
- 修改项目级 skill 后运行 `skill-creator` 的 `quick_validate.py`，并执行 `git diff --check`。
