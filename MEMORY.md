# MEMORY.md - 长期记忆

## 用户信息

### OpenClaw 配置
- 默认模型：zai/glm-4.7
- 工作区：C:\Users\jia.xu\.openclaw\workspace
- 支持的消息平台：Telegram、WhatsApp、Feishu
- 配置文件：C:\Users\jia.xu\.openclaw\openclaw.json

### Tools 配置（2026-02-26 更新）

**已启用（21个）：**
- 文件操作：read, write, edit, apply_patch
- 执行管理：exec（⚠️ 开启审批）, process
- 网络访问：web_search, web_fetch
- 浏览器：browser, image
- 记忆：memory_search, memory_get
- 会话管理：sessions_list, sessions_history, sessions_send, sessions_spawn, session_status
- 自动化：message, cron, gateway
- 其他：agents_list

**已禁用（4个）：**
- nodes（硬体控制，不需要）
- canvas（可视化工作区，用不到）
- llm_task（工作流 LLM，未用工作流引擎）
- lobster（工作流引擎，未用）

### Skills 配置（2026-02-26 更新）

使用 `skills.allowBundled` 白名单模式，仅载入 13 个技能：

**生产力与开发：**
- gog（Google Workspace：Gmail、Calendar、Tasks、Drive）
- github（GitHub 操作）
- tmux（终端会话管理）
- session-logs（对话记录搜索）

**基础工具：**
- weather（天气）
- summarize（摘要）
- clawhub（技能管理）
- healthcheck（安全检查）
- skill-creator（创建技能）

**Feishu 集成：**
- feishu-doc（文档操作）
- feishu-drive（云存储）
- feishu-wiki（知识库）
- feishu-perm（权限管理）

### 配置原则
1. 想不到场景的就不开
2. 能力越大，管控越严（exec 开审批，message 只传给自己）
3. 最后一哩自己来（结账、发讯息、发文等不可撤回的操作不交给 AI）
4. 用白名单模式限制 Skills（避免默认全开的安全风险）

### 知识管理
- Obsidian 笔记路径：D:\Logseq\02_Area领域\X6_AI\
- 已创建 OpenClaw 使用文档：`OpenClaw 使用技巧和用例.md`
- 用户习惯将 AI 相关知识整理在 Obsidian 中

### 偏好与习惯
- 喜欢结构化的文档（目录、分类清晰）
- 关注实用技巧和用例
- 需要故障排查指南

## OpenClaw 使用案例资源

### Awesome OpenClaw Use Cases
- 仓库地址：https://github.com/hesamsheikh/awesome-openclaw-usecases
- 描述：29个经过验证的OpenClaw真实使用案例
- 本地路径：C:\Users\jia.xu\.openclaw\workspace\awesome-openclaw-usecases
- 学习笔记：memory/2026-02-26-awesome-openclaw-usecases.md

### 重点推荐用例（已深入学习）

1. **定制早间简报** (custom-morning-brief.md) - 每天8:00自动发送结构化报告（新闻、任务、内容草稿、AI推荐）
   - 痛点：早晨最productive时间花在整理信息上
   - 关键：AI主动推荐任务，提供完整草稿而非想法
   - 配置：Telegram/Discord/iMessage + 任务管理器集成
   - 核心价值：将闲置的夜晚时间转化为生产力

2. **第二大脑** (second-brain.md) - 通过短信捕获记忆，Next.js仪表板搜索
   - 痛点：笔记应用最终变成苦差事
   - 关键：零摩擦捕获（像发短信），检索像搜索一样简单
   - 配置：Telegram/iMessage/Discord + Next.js仪表板（AI自动构建）
   - 核心价值：交互界面就是对话

3. **自主项目管理** (autonomous-project-management.md) - STATE.yaml去中心化协调模式
   - 痛点：传统编排造成瓶颈，主智能体成为交通警察
   - 关键：基于文件的协调优于消息传递，主智能体只协调不执行
   - 模式：STATE.yaml 作为单一事实来源，子智能体自主读写
   - 核心价值：Git 作为审计日志，并行执行无瓶颈

4. **目标驱动自主任务** (overnight-mini-app-builder.md) - Brain dump目标，AI自主生成和完成任务
   - 痛点：有目标但难以拆解成可执行步骤
   - 关键：一次brain dump所有目标，AI每日生成4-5个自主完成的任务
   - 配置：Telegram/Discord + sessions_spawn + 可选Next.js看板
   - 核心价值：累积学习，Agent越来越了解你需要什么

5. **每日YouTube摘要** (daily-youtube-digest.md) - 自动总结关注频道或关键词的新视频
   - 痛点：YouTube通知不可靠，错失关注的内容
   - 需要：安装 youtube-full 技能（TranscriptAPI.com API）
   - 模式：
     * 频道模式：订阅特定频道
     * 关键词模式：搜索特定主题
   - 技巧：channel/latest 和 channel/resolve 免费，只有转录需要1 credit

6. **多智能体团队** (multi-agent-team.md) - 专职化AI团队（Milo策略+Josh商业+Marketing+Dev）
   - 痛点：单智能体无法精通所有领域，上下文切换破坏深度工作
   - 配置：单Telegram群组，每个智能体有专属SOUL.md和模型
   - 模式：共享记忆（GOALS.md/DECISIONS.md）+ 私有上下文
   - 核心：性格比想象中重要，让人"与团队对话"而非" wrestle with generic AI"

7. **语义记忆搜索** (semantic-memory-search.md) - 向量检索增强OpenClaw的Markdown记忆
   - 痛点：记忆文件增长后，关键词搜索失效，加载整个文件浪费tokens
   - 解决：memsearch（Milvus向量数据库）+ 混合检索（向量+BM25）
   - 优势：SHA-256去重避免重复嵌入，文件监控自动更新索引
   - 核心价值：按含义搜索而非关键词

8. **多智能体内容工厂** (content-factory.md) - 研究+写作+视觉流水线自动生产内容
   - 痛点：内容创作的三个阶段（研究、写作、设计）都需手动完成
   - 配置：Discord多频道（#research/#scripts/#thumbnails）
   - 流水线：Research Agent → Writing Agent → Thumbnail Agent
   - 核心价值：链式智能体，无需逐个提示

### 用例分类

- 社交媒体 (4个)：Reddit摘要、YouTube摘要、X账号分析、多源科技新闻
- 创意与构建 (4个)：目标驱动任务、YouTube内容流水线、多智能体内容工厂、游戏开发流水线
- 基础设施与DevOps (2个)：n8n工作流编排、自愈家庭服务器
- 生产力 (15个)：项目管理、客户服务、个人助理、CRM、健康追踪、早间简报、第二大脑等
- 研究与学习 (4个)：财报追踪、知识库RAG、市场研究、语义记忆搜索
- 金融与交易 (1个)：Polymarket自动模拟交易

### 核心洞察

**设计原则：**
- **零摩擦捕获**：捕获应该像发短信一样简单，检索像搜索一样简单
- **去中心化协调**：STATE.yaml文件比消息传递扩展性更好，Git作为审计日志
- **完整输出**：提供完整草稿（脚本、代码、邮件），不只是想法
- **主动思考**：让AI主动思考如何帮助你，而非等待指令
- **累积记忆**：使用越久，系统越强大，AI越来越了解你需要什么
- **子智能体模式**：主智能体只协调（CEO模式），执行交给子智能体

**技术洞察：**
- **性格很重要**：为智能体赋予性格、名字、沟通风格，让团队对话自然化
- **混合检索优于纯向量**：向量检索（语义）+ BM25（关键词）+ RRF重排序
- **SHA-256去重**：避免重复嵌入，可任意次数运行index而不浪费API调用
- **共享记忆+私有上下文**：智能体需要共同认知（目标、决策）和领域专业知识空间
- **任务匹配模型**：不要用昂贵推理模型做关键词监控，根据复杂度匹配模型

**实施策略：**
- **从2个开始**：先设一个lead+一个专家，随着瓶颈增加再添加
- **定时任务是飞轮**：当智能体主动展示洞察时，真正价值才会显现
- **完整草稿是关键**：醒来的是脚本而非建议，这能真正节省时间
- **频道作为组织**：Discord频道让智能体工作分开可审查，易于反馈

### 安全警告

⚠️ 社区技能可能存在安全漏洞，使用前务必：
- 审查技能源代码
- 检查请求的权限
- 避免硬编码API密钥
