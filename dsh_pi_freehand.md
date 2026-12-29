# Freehand Plus
## 多引擎 AI Agent 统一管理工作台
### 完整开发技术规格说明书

- 文档版本：V1.0
- 项目代号：Freehand Plus
- 产品类型：Windows 桌面端 AI Agent 管理与协作工作台
- 首发引擎：DSH + Pi
- 后续引擎：Freehand
- UI 参考：Dribbble - Agent OS AI Agent Management Dashboard
- 开发原则：独立可用、统一管理、按需协作、渐进扩展

---

# 一、项目概述

## 1.1 项目背景

当前 AI Agent 工具逐渐形成不同的技术生态。

不同 Agent Harness 在以下方面具有各自的特点：

- Agent 执行机制
- 模型接入方式
- Skills 和插件生态
- 工具调用能力
- 上下文管理
- 会话管理
- 权限控制
- 自动化执行能力

实际使用中，用户往往需要分别打开多个客户端，独立管理不同的 Agent，存在以下问题：

1. 多个 Agent 分散运行，缺少统一入口。
2. 不同引擎之间无法方便地进行任务协作。
3. 会话、执行记录和任务状态分散。
4. Skills、MCP 和工具配置可能重复。
5. 不同引擎的模型成本和执行效果缺乏统一比较。
6. 缺少统一的权限、安全和执行审计体系。

因此，本项目计划开发一个统一的桌面工作台，将不同 Agent Harness 接入同一个管理平台。

## 1.2 产品定位

Freehand Plus 不是重新开发一个 AI Agent，而是构建一个多引擎 Agent 管理与调度平台。

核心定位：

**一个工作台，管理多个 Agent 引擎，让不同 Agent 各司其职，也能协同完成复杂任务。**

产品提供：

- 多引擎统一管理
- 统一任务入口
- 统一会话管理
- 多 Agent 任务调度
- Skills 统一管理
- MCP 工具管理
- 统一权限与安全控制
- 执行过程监控
- Token 与成本统计
- 多引擎性能比较

## 1.3 核心设计原则

### 原则一：引擎独立运行

任何一个引擎单独使用时，都应该能够完成完整任务。

例如：

- 单独使用 DSH，可以独立完成任务规划、执行和交付。
- 单独使用 Pi，可以独立完成任务规划、执行和交付。
- 单独使用 Freehand，也应该能够独立完成任务规划、执行和交付。

组合只是增强能力，而不是让多个引擎互相依赖。

### 原则二：管理层统一，执行层独立

统一工作台负责：

- 任务管理
- 会话索引
- 任务调度
- 执行监控
- 权限管理
- 结果汇总

各引擎继续使用自己的：

- Agent 核心
- 上下文管理
- 工具调用机制
- 模型调用机制
- 原生执行能力

不强制修改底层引擎的核心代码。

### 原则三：统一管理，不强制统一内部实现

不同引擎存在不同的会话、上下文、工具和权限语义。

工作台提供统一的管理接口，但不要求底层实现完全一致。

### 原则四：渐进式接入

开发顺序：

1. DSH 接入。
2. Pi 接入。
3. 双引擎统一会话。
4. 双引擎任务调度。
5. Skills 和权限统一。
6. 多 Agent 协作。
7. Freehand 接入。
8. 多引擎性能对比。

不在首版同时接入所有引擎。

---

# 二、项目目标与版本规划

## 2.1 V1.0：双引擎基础版

首版只接入 DSH 和 Pi。

目标是验证统一管理架构，而不是追求复杂的自动化工作流。

必须实现：

| 模块 | 功能 | 优先级 |
|---|---|---|
| 引擎管理 | DSH、Pi 注册和管理 | P0 |
| 引擎连接 | 启动、停止、状态检测 | P0 |
| 任务中心 | 创建、执行、暂停、终止任务 | P0 |
| 会话管理 | 统一会话索引 | P0 |
| 执行调度 | 手动指定和规则路由 | P0 |
| Agent Adapter | 统一执行接口 | P0 |
| Skills 管理 | 技能发现、启用和分配 | P0 |
| MCP 管理 | 工具服务配置和分配 | P1 |
| 权限系统 | 工具权限、文件权限、命令审批 | P0 |
| 执行记录 | 日志、状态、异常记录 | P0 |
| 统计面板 | Token、耗时、成功率 | P1 |
| 工作流 | 基础多 Agent 串行协作 | P1 |
| 深度协作 | 动态任务拆分与并行执行 | P2 |

## 2.2 V1.5：协作增强版

重点：

- 多 Agent 并行执行。
- 复杂任务拆解。
- Agent 之间结果传递。
- 执行失败重试。
- 人工审批节点。
- 任务接管。
- 工作流可视化。
- 任务模板。
- 多模型路由。

## 2.3 V2.0：三引擎扩展版

接入 Freehand。

重点：

- Freehand Adapter。
- ACP 进程管理（以实际支持的协议版本为准）。
- 三引擎统一管理。
- 相同条件下的性能测试。
- 引擎智能路由。
- 多引擎故障接管。
- 更完善的工作流编排。

注意：Freehand 的接入方式必须先通过实际仓库和当前版本文档验证，不能假设其所有能力与 Pi、DSH 完全一致。

---

# 三、总体技术架构

## 3.1 技术选型

首选轻量化本地桌面架构。

| 层级 | 技术 | 用途 |
|---|---|---|
| 桌面框架 | Tauri 2 | Windows 桌面应用 |
| 前端 | React + TypeScript | UI 和交互 |
| 构建工具 | Vite | 前端构建 |
| UI | Tailwind CSS | 样式管理 |
| 组件库 | shadcn/ui | 基础组件 |
| 图标 | Lucide | 图标系统 |
| 图表 | ECharts | 数据可视化 |
| 后端 | Rust | 核心管理和调度 |
| 本地数据库 | SQLite | 任务、会话和配置元数据 |
| 数据访问 | SQLx 或等效方案 | SQLite 访问 |
| 异步运行 | Tokio | 异步任务执行 |
| 进程管理 | Rust Process | Agent 子进程管理 |
| 通信 | JSON-RPC / stdio / IPC | 与引擎通信 |
| 日志 | tracing | 运行日志 |
| 配置 | TOML / JSON | 本地配置 |

### 技术选型原则

1. 优先使用 Tauri 2，避免 Electron 带来的额外资源占用。
2. Rust 负责底层进程、权限和任务调度。
3. React 负责页面与交互。
4. SQLite 负责本地持久化。
5. 尽量使用已有引擎能力，不重复实现 Agent 内核。
6. 所有外部引擎通过 Adapter 接入。
7. 优先使用国内镜像下载依赖和构建工具，但必须验证镜像完整性与校验值。

## 3.2 总体架构图

```mermaid
flowchart TB
    UI["React + TypeScript UI"]
    TAURI["Tauri 2 Desktop Shell"]

    subgraph CORE["Rust Core"]
        API["统一 API / IPC"]
        TASK["Task Manager"]
        SESSION["Session Manager"]
        ORCH["Orchestrator"]
        ROUTER["Engine Router"]
        SKILL["Skills Manager"]
        TOOL["MCP / Tool Manager"]
        POLICY["Permission & Security"]
        EVENT["Event Bus"]
        STORE["SQLite Repository"]
    end

    subgraph ADAPTER["Agent Adapter Layer"]
        DSH["DSH Adapter"]
        PI["Pi Adapter"]
        FH["Future Freehand Adapter"]
    end

    subgraph ENGINE["Independent Agent Engines"]
        DSHCORE["DSH Engine"]
        PICORE["Pi Engine"]
        FHCORE["Freehand Engine"]
    end

    UI --> TAURI
    TAURI --> API

    API --> TASK
    API --> SESSION
    API --> ORCH

    TASK --> ORCH
    ORCH --> ROUTER

    ROUTER --> DSH
    ROUTER --> PI
    ROUTER -. V2.0 .-> FH

    DSH --> DSHCORE
    PI --> PICORE
    FH --> FHCORE

    ORCH --> SKILL
    ORCH --> TOOL
    ORCH --> POLICY

    TASK --> EVENT
    SESSION --> STORE
    EVENT --> STORE
```

## 3.3 核心架构原则

采用：

**统一管理层 + 独立执行引擎 + 标准 Adapter + 外部安全控制层。**

工作台不应该成为一个必须依赖所有引擎才能工作的复杂系统。

即使某个引擎离线，其他引擎仍然能够独立使用。

---

# 四、核心模块设计

## 4.1 Engine Manager：引擎管理

负责所有 Agent Harness 的注册、配置和生命周期管理。

### V1.0 接入对象

| 引擎 | 首版状态 | 接入方式 |
|---|---|---|
| DSH | 必须 | 先验证原生接口，再实现 Adapter |
| Pi | 必须 | 优先使用官方 SDK 或稳定接口 |
| Freehand | 暂不接入 | V2.0 独立 Adapter |

### 基础功能

- 引擎注册。
- 引擎名称和版本识别。
- 安装路径配置。
- 启动参数配置。
- 模型配置检查。
- 环境依赖检测。
- 启动和停止。
- 运行状态检测。
- 错误状态检测。
- 引擎日志查看。
- 引擎能力识别。

### 引擎状态

```text
UNINSTALLED
INSTALLED
STOPPED
STARTING
RUNNING
BUSY
ERROR
DISABLED
```

### 引擎能力描述

每个引擎需要提供能力声明：

```json
{
  "engine_id": "pi",
  "name": "Pi",
  "version": "detected-version",
  "capabilities": {
    "session": true,
    "streaming": true,
    "abort": true,
    "tool_call": true,
    "skills": true,
    "mcp": "verified",
    "structured_output": "verified"
  }
}
```

注意：

- `verified` 表示经过实际检测。
- 不支持的能力必须明确标记。
- 不允许仅凭引擎名称推测功能。
- 不支持的功能必须提供降级方案。

## 4.2 Agent Adapter：引擎适配层

这是整个项目最重要的模块之一。

所有引擎通过统一接口接入，但 Adapter 内部保留各自的实现。

### 统一接口

```rust
trait AgentAdapter {
    async fn get_info(&self) -> Result<EngineInfo>;

    async fn check_health(&self) -> Result<HealthStatus>;

    async fn create_session(
        &self,
        config: SessionConfig
    ) -> Result<SessionInfo>;

    async fn execute(
        &self,
        request: ExecuteRequest
    ) -> Result<ExecutionHandle>;

    async fn abort(
        &self,
        execution_id: &str
    ) -> Result<()>;

    async fn get_status(
        &self,
        execution_id: &str
    ) -> Result<ExecutionStatus>;

    async fn subscribe_events(
        &self,
        execution_id: &str
    ) -> Result<EventStream>;
}
```

实际开发时根据 Rust 异步 Trait 和对象安全要求调整实现。

### 统一事件类型

```text
SessionCreated
ExecutionStarted
Thinking
Message
ToolCallStarted
ToolCallFinished
ApprovalRequired
ExecutionProgress
ExecutionCompleted
ExecutionFailed
ExecutionAborted
TokenUsageUpdated
```

### 适配层职责

- 参数转换。
- 会话映射。
- 事件转换。
- 错误转换。
- 状态转换。
- 能力差异处理。
- 原生功能保留。

### 重要要求

不能为了统一接口而削弱底层引擎。

例如：

Pi 的原生扩展能力应当继续由 Pi 自己处理。

DSH 的原生插件和 Skills 机制也应保留。

统一层只负责发现、分配、调度和监控。

## 4.3 Task Manager：任务管理

负责统一管理所有任务。

### 任务信息

```json
{
  "task_id": "task_001",
  "title": "分析 Excel 售后数据",
  "description": "分析数据并生成报告",
  "status": "running",
  "engine_id": "pi",
  "session_id": "session_001",
  "execution_mode": "single",
  "priority": "normal",
  "created_at": 0,
  "updated_at": 0
}
```

### 任务状态机

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Queued
    Queued --> Running
    Running --> WaitingApproval
    WaitingApproval --> Running
    Running --> Completed
    Running --> Failed
    Running --> Cancelled
    Running --> Paused
    Paused --> Running
    Failed --> Retry
    Retry --> Queued
    Completed --> [*]
```

### 任务功能

- 新建任务。
- 指定执行引擎。
- 自动选择引擎。
- 查看执行状态。
- 暂停任务。
- 恢复任务。
- 终止任务。
- 重试任务。
- 查看任务日志。
- 查看输出文件。
- 查看执行成本。

### 任务与会话的关系

一个任务可以关联一个或多个引擎会话。

例如：

```text
Task: 开发一个 Excel 分析工具

├── Session A: DSH
│   └── 任务规划
│
├── Session B: Pi
│   └── 编写分析代码
│
└── Session C: DSH
    └── 结果审核
```

每个会话独立保存，不强行合并原生上下文。

## 4.4 Session Manager：统一会话管理

统一会话管理不等于把多个引擎的上下文合并成一个上下文。

需要区分：

1. 工作台会话。
2. 引擎原生会话。
3. 任务执行记录。

### 数据关系

```text
Workspace
  └── Task
       ├── Engine Session A
       ├── Engine Session B
       └── Engine Session C
```

### 统一会话功能

- 会话创建。
- 会话列表。
- 会话搜索。
- 会话归档。
- 会话删除。
- 会话恢复。
- 会话与任务关联。
- 引擎原生会话 ID 映射。
- 会话事件时间线。

### 上下文传递

跨引擎协作不应该简单复制完整聊天记录。

建议采用任务上下文包：

```json
{
  "task_id": "task_001",
  "objective": "完成 Excel 数据分析",
  "background": "分析 2026 年售后数据",
  "input_files": [
    "input/data.xlsx"
  ],
  "requirements": [
    "统计问题类型",
    "生成趋势图"
  ],
  "previous_results": [],
  "constraints": [
    "不得修改原始文件"
  ],
  "output_directory": "output/"
}
```

只传递完成当前任务所需的信息。

这样可以减少 Token 消耗，避免上下文污染。

## 4.5 Orchestrator：任务调度与协作

负责决定任务由哪个引擎执行，以及多个引擎如何协作。

### 三种执行模式

#### 模式 A：单引擎模式

用户指定 DSH 或 Pi。

任务完整交给指定引擎执行。

```text
用户
  ↓
任务
  ↓
指定引擎
  ↓
执行
  ↓
结果
```

这是最基础、必须稳定的模式。

#### 模式 B：智能调度模式

工作台根据规则选择执行引擎。

```text
用户提交任务
     ↓
任务分类
     ↓
引擎能力检查
     ↓
规则匹配
     ↓
选择 DSH / Pi
     ↓
执行
     ↓
结果返回
```

初期不依赖复杂 AI 路由。

优先使用规则：

| 任务类型 | 推荐引擎 | 原因 |
|---|---|---|
| DSH 原生插件任务 | DSH | 原生生态兼容 |
| Pi 扩展任务 | Pi | 原生扩展兼容 |
| 代码开发 | 根据能力和配置选择 | 以实测为准 |
| 文件分析 | 根据工具和权限选择 | 以实测为准 |
| 通用任务 | 用户默认引擎 | 保持可预测性 |

规则必须可配置。

#### 模式 C：多 Agent 协作模式

复杂任务由多个引擎协同执行。

示例：

```text
用户任务
   ↓
DSH：任务规划
   ↓
拆分子任务
   ├── Pi：代码开发
   ├── DSH：资料分析
   └── Pi：自动化测试
   ↓
DSH：结果汇总
   ↓
最终交付
```

### 调度规则

- 根据引擎能力选择。
- 根据用户指定选择。
- 根据引擎运行状态选择。
- 根据任务类型选择。
- 根据用户成本偏好选择。
- 根据历史成功率提供推荐。

### 防止任务循环

必须加入：

- 最大任务拆分深度。
- 最大协作 Agent 数量。
- 最大重试次数。
- 任务超时时间。
- 最大 Token 预算。
- 最大成本预算。
- 防止重复执行检测。

V1.0 先实现规则调度和基础串行协作，不实现无限制的 Agent 自主协作。

## 4.6 Skills Manager：统一技能管理

Skills 是重要的扩展能力。

需要区分：

1. 工作台共享 Skills。
2. 引擎原生 Skills。
3. 项目级 Skills。
4. 用户自定义 Skills。

### 技能管理功能

- 技能发现。
- 技能导入。
- 技能启用。
- 技能禁用。
- 技能删除。
- 技能分类。
- 技能版本管理。
- 技能权限声明。
- 技能适用引擎配置。

### 技能适配策略

不假设 DSH 与 Pi 的 Skills 格式、发现路径和加载规则完全一致。

建议采用统一技能元数据：

```json
{
  "skill_id": "excel-analysis",
  "name": "Excel 数据分析",
  "description": "分析 Excel 数据并生成报告",
  "version": "1.0.0",
  "scope": "shared",
  "supported_engines": [
    "dsh",
    "pi"
  ],
  "permissions": [
    "workspace_read",
    "workspace_write"
  ],
  "enabled": true
}
```

实际技能内容仍然按照对应引擎支持的格式加载。

### 技能目录建议

```text
skills/
├── shared/
│   ├── excel-analysis/
│   ├── document-summary/
│   └── data-visualization/
│
├── dsh/
│   └── native-skills/
│
└── pi/
    └── native-skills/
```

共享技能需要经过适配和验证才能分配到不同引擎。

不能直接把某个引擎专用的技能目录复制给另一个引擎。

## 4.7 MCP / Tool Manager

统一管理外部工具。

### 功能

- MCP Server 注册。
- MCP Server 启动和停止。
- 工具发现。
- 工具描述。
- 工具启用和禁用。
- 工具分配到引擎。
- 工具权限控制。
- 工具调用记录。

### 工具分配方式

```text
MCP Server
    ↓
Tool Registry
    ↓
Permission Check
    ↓
Engine Adapter
    ↓
DSH / Pi
```

优先复用已有 MCP Server。

如果引擎原生支持 MCP，则通过原生配置接入。

如果不支持，则由工作台提供受控工具代理。

不能假设所有引擎支持相同的 MCP 功能。

## 4.8 Permission & Security：权限与安全体系

安全体系必须由工作台外层控制，不能只依靠 Agent Prompt。

### 权限范围

| 权限 | 说明 |
|---|---|
| workspace_read | 读取工作目录 |
| workspace_write | 修改工作目录 |
| file_delete | 删除文件 |
| shell_execute | 执行命令 |
| network_access | 网络访问 |
| external_tool | 调用外部工具 |
| system_access | 系统级操作 |

### 权限模式

#### 安全模式

- 默认只允许读取指定工作目录。
- 文件写入需要授权。
- 高风险命令必须审批。
- 禁止越权访问其他目录。

#### 标准模式

- 工作目录内可以读写。
- 常规命令允许执行。
- 高风险操作需要审批。

#### 自定义模式

用户自行设置各类权限。

### 审批机制

以下操作必须进入审批流程：

- 删除文件。
- 覆盖重要文件。
- 执行高风险命令。
- 访问工作区之外的文件。
- 外部网络访问。
- 修改系统配置。

### 安全实现要求

- Workspace Allowlist。
- 命令白名单和风险策略。
- 执行命令审计。
- 文件操作审计。
- 权限策略版本化。
- 审批记录持久化。
- 子进程生命周期管理。

重要：不要把简单的字符串命令过滤当成安全沙箱。

对于需要真正隔离的执行任务，后续应增加 Windows Sandbox、受限账户或其他适当的隔离执行方案。

---

# 五、Freehand 后续接入设计

## 5.1 接入原则

Freehand 在 V2.0 作为第三个独立引擎接入。

不修改 DSH 和 Pi 的核心代码。

新增：

```text
FreehandAdapter
```

## 5.2 接入前验证

需要确认：

- 当前版本和安装方式。
- Windows 环境支持情况。
- 是否提供稳定的进程通信接口。
- 是否支持 ACP。
- 是否支持会话创建和恢复。
- 是否支持流式输出。
- 是否支持取消执行。
- 是否支持工具调用。
- 是否支持权限控制。

如果使用 ACP，应验证具体版本及其支持的功能。

Freehand 不能因为接入了统一工作台就默认拥有完整沙箱、命令审批或统一权限能力。

## 5.3 三引擎接入结构

```text
                 Freehand Plus
                       |
                 Orchestrator
                       |
              Agent Adapter Layer
                /      |      \
               /       |       \
             DSH      Pi     Freehand
              |        |        |
           Native   Native   Native
           Engine   Engine   Engine
```

任何引擎都可以独立工作。

工作台只负责统一调度和管理。

---

# 六、性能对比与评测体系

三引擎接入后，需要进行公平测试。

不能仅凭主观体验判断哪个引擎更优秀。

## 6.1 测试原则

所有引擎尽量保持：

- 相同模型。
- 相同模型版本。
- 相同任务描述。
- 相同输入文件。
- 相同工具集合。
- 相同工具权限。
- 相同工作目录条件。
- 相同 Token 预算。
- 相同超时时间。
- 相同机器环境。

同时记录各引擎的原生配置和版本。

## 6.2 测试任务

建议建立标准测试集：

| 测试类别 | 测试内容 |
|---|---|
| 普通问答 | 基础任务完成 |
| 文件分析 | Excel 文件分析 |
| 代码开发 | 生成完整小型项目 |
| 文件操作 | 文件读取、写入、整理 |
| 工具调用 | MCP 工具调用 |
| Skills | 指定技能执行 |
| 多步骤任务 | 复杂任务拆解 |
| 异常恢复 | 中断、重试和恢复 |
| 长任务 | 长时间运行任务 |

## 6.3 评价指标

| 指标 | 说明 |
|---|---|
| 任务成功率 | 最终任务是否正确完成 |
| 平均耗时 | 完成任务所需时间 |
| Token 消耗 | 输入和输出 Token |
| 实际成本 | 模型调用费用 |
| 工具调用成功率 | 工具执行是否成功 |
| 重试次数 | 任务执行重试次数 |
| 人工介入次数 | 需要人工干预的次数 |
| 结果质量 | 根据测试标准评分 |
| 资源占用 | CPU、内存占用 |

建议每个任务进行多轮测试，统计平均值和波动情况。

## 6.4 测试报告

提供：

- 单次测试结果。
- 多轮平均结果。
- 成功率对比。
- Token 对比。
- 执行耗时对比。
- 成本对比。
- 结果质量对比。

需要特别注意：如果不同引擎的内部 Prompt、工具封装和上下文处理不同，结果应当分别标注原生模式和受控模式，避免把 Harness 本身与外围配置的差异混为一谈。

---

# 七、数据库设计

采用 SQLite。

首版不需要独立数据库服务器。

## 7.1 核心数据表

### engines

保存引擎信息。

```text
id
engine_id
name
version
install_path
config
status
capabilities
created_at
updated_at
```

### tasks

保存任务信息。

```text
id
task_id
title
description
status
execution_mode
priority
workspace_id
created_at
updated_at
completed_at
```

### sessions

保存统一会话索引。

```text
id
session_id
engine_id
native_session_id
task_id
title
status
created_at
updated_at
```

### executions

保存每次执行记录。

```text
id
execution_id
task_id
session_id
engine_id
status
started_at
completed_at
input_tokens
output_tokens
error_message
```

### task_events

保存任务事件。

```text
id
task_id
execution_id
event_type
event_data
created_at
```

### skills

保存技能信息。

```text
id
skill_id
name
version
scope
description
supported_engines
permissions
enabled
created_at
updated_at
```

### mcp_servers

保存 MCP 服务配置。

```text
id
server_id
name
command
args
environment
status
created_at
updated_at
```

### permissions

保存权限配置。

```text
id
permission_id
scope
resource
action
decision
created_at
updated_at
```

### approvals

保存审批记录。

```text
id
approval_id
task_id
execution_id
action
request_data
status
approved_by
created_at
resolved_at
```

### workspaces

保存工作区信息。

```text
id
workspace_id
name
root_path
created_at
updated_at
```

### benchmarks

保存性能测试。

```text
id
benchmark_id
engine_id
task_case_id
model_id
result
duration_ms
input_tokens
output_tokens
score
created_at
```

## 7.2 数据关系

```mermaid
erDiagram
    WORKSPACES ||--o{ TASKS : contains
    TASKS ||--o{ SESSIONS : owns
    TASKS ||--o{ EXECUTIONS : runs
    SESSIONS ||--o{ EXECUTIONS : contains
    EXECUTIONS ||--o{ TASK_EVENTS : produces
    TASKS ||--o{ APPROVALS : requires
    ENGINES ||--o{ SESSIONS : provides
    ENGINES ||--o{ EXECUTIONS : executes
    ENGINES ||--o{ BENCHMARKS : evaluated
```

---

# 八、前端 UI 设计规范

## 8.1 参考风格

参考 Dribbble：

Agent OS - AI Agent Management Dashboard

采用：

**Modern Minimalist SaaS Dashboard**

辅助设计语言：

- Swiss Design。
- Enterprise SaaS。
- Data-driven Dashboard。
- Natural Muted Color Palette。

不采用之前概念图中的大面积蓝紫渐变和强烈毛玻璃风格。

## 8.2 设计关键词

- 专业。
- 简洁。
- 高效。
- 轻量。
- 现代。
- 低饱和。
- 信息层级清晰。
- 长时间使用舒适。

## 8.3 色彩规范

建议使用自然、低饱和配色。

| 类型 | 色值 | 用途 |
|---|---|---|
| 页面背景 | #F6F7F5 | 主背景 |
| 卡片背景 | #FFFFFF | 内容卡片 |
| 次级背景 | #F0F1ED | 辅助区域 |
| 边框 | #E5E7E1 | 卡片边框 |
| 主文字 | #202820 | 标题和正文 |
| 次级文字 | #747B72 | 辅助信息 |
| 主色 | #344234 | 主要操作 |
| 辅助色 | #778852 | 次级强调 |
| 成功色 | #AEDBB2 | 成功状态 |
| 警告色 | #E9BD70 | 警告状态 |
| 错误色 | #D97770 | 错误状态 |

状态颜色不能只靠颜色区分，还应搭配图标和文字。

## 8.4 字体规范

中文优先：

- Microsoft YaHei。
- Noto Sans SC。

英文：

- Inter。
- 系统默认无衬线字体。

字号建议：

| 类型 | 字号 |
|---|---|
| 页面标题 | 24px |
| 模块标题 | 18px |
| 卡片标题 | 15px |
| 正文 | 14px |
| 辅助文字 | 12px |
| 数据指标 | 24-32px |

## 8.5 圆角与间距

| 项目 | 建议 |
|---|---|
| 大卡片 | 12px |
| 普通卡片 | 10px |
| 按钮 | 8px |
| 输入框 | 8px |
| 小标签 | 6px |
| 页面间距 | 24px |
| 模块间距 | 16px |
| 内部间距 | 12px |

避免过度圆润和大量悬浮卡片。

## 8.6 图标

使用 Lucide Icons。

要求：

- 统一线性风格。
- 统一图标尺寸。
- 不混用大量不同风格图标。
- 图标与文字搭配。
- 避免无意义装饰图标。

---

# 九、页面结构设计

首版采用左侧导航 + 中央内容区 + 必要的右侧信息面板。

不要求所有页面都固定三栏。

## 9.1 页面总览

```text
Freehand Plus
│
├── 首页 Dashboard
│
├── 任务中心
│   ├── 全部任务
│   ├── 正在执行
│   ├── 已完成
│   ├── 失败任务
│   └── 任务详情
│
├── Agent 管理
│   ├── 引擎列表
│   ├── DSH
│   ├── Pi
│   └── 引擎配置
│
├── 会话中心
│   ├── 全部会话
│   ├── 会话详情
│   └── 执行时间线
│
├── 工作流
│   ├── 工作流列表
│   ├── 工作流编辑器
│   └── 执行记录
│
├── Skills 中心
│   ├── 技能列表
│   ├── 技能详情
│   └── 技能分配
│
├── 工具中心
│   ├── MCP Server
│   └── 工具列表
│
├── 性能测试
│   ├── 测试任务
│   ├── 测试执行
│   └── 对比报告
│
└── 系统设置
    ├── 模型配置
    ├── 权限管理
    ├── 工作区
    ├── 数据管理
    └── 系统日志
```

## 9.2 首页 Dashboard

首页不是单纯的 AI 聊天页面。

主要展示：

### 顶部区域

- 产品名称。
- 全局搜索。
- 通知。
- 用户菜单。

### 核心数据卡片

- 今日任务。
- 正在运行。
- 成功率。
- Token 消耗。
- 可用引擎。

### 引擎状态

展示 DSH 和 Pi：

- 在线状态。
- 当前任务。
- 运行时间。
- 版本。
- 模型。
- 最近异常。

### 最近任务

展示：

- 任务名称。
- 执行引擎。
- 执行状态。
- 开始时间。
- 执行耗时。

### 快速启动

支持：

- 新建任务。
- 指定引擎。
- 智能调度。
- 启动协作任务。

## 9.3 任务中心

任务中心是核心页面。

布局：

```text
任务中心
│
├── 顶部统计
│   ├── 全部
│   ├── 运行中
│   ├── 已完成
│   └── 失败
│
├── 筛选区域
│   ├── 引擎
│   ├── 状态
│   ├── 时间
│   └── 任务类型
│
└── 任务列表
    ├── 任务名称
    ├── 执行引擎
    ├── 状态
    ├── 耗时
    ├── Token
    └── 操作
```

任务详情页展示：

- 任务目标。
- 任务输入。
- 执行引擎。
- 执行过程。
- 工具调用。
- 审批记录。
- 执行日志。
- 最终结果。
- 输出文件。

## 9.4 Agent 管理

分别展示 DSH 和 Pi。

每个引擎都有独立详情页。

包括：

- 基本信息。
- 版本信息。
- 安装路径。
- 模型配置。
- API 配置状态。
- 原生能力。
- Skills。
- MCP 工具。
- 权限配置。
- 运行日志。
- 当前会话。
- 当前任务。

支持：

- 启动。
- 停止。
- 重启。
- 健康检查。
- 配置修改。
- 重新检测。

## 9.5 会话中心

采用类似开发者工具的会话管理方式。

左侧：

- 会话列表。
- 引擎筛选。
- 搜索。

右侧：

- 对话记录。
- 工具调用。
- 执行事件。
- 输入输出 Token。
- 关联任务。

需要明确显示会话属于哪个引擎。

## 9.6 工作流编辑器

V1.0 只实现基础串行流程。

示例：

```text
开始
  ↓
DSH：分析任务
  ↓
Pi：执行代码开发
  ↓
DSH：审核结果
  ↓
结束
```

后续支持：

- 拖拽节点。
- 条件分支。
- 并行任务。
- 人工审批。
- 错误处理。
- 重试节点。

## 9.7 Skills 中心

采用列表 + 详情布局。

技能列表：

- 技能名称。
- 描述。
- 版本。
- 适用引擎。
- 权限要求。
- 启用状态。

详情页：

- 技能说明。
- 技能文件。
- 适用范围。
- 权限。
- 安装位置。
- 使用记录。

## 9.8 性能测试页面

支持：

- 选择测试任务。
- 选择引擎。
- 选择模型。
- 设置测试轮数。
- 统一测试参数。
- 开始测试。

结果通过图表和表格展示。

重点指标：

- 任务成功率。
- 平均执行时间。
- Token。
- 成本。
- 工具调用成功率。
- 结果质量。

---

# 十、项目目录结构

建议采用模块化 Rust 后端 + React 前端。

```text
freehand-plus/
│
├── src/
│   ├── app/
│   ├── components/
│   ├── pages/
│   │   ├── dashboard/
│   │   ├── tasks/
│   │   ├── engines/
│   │   ├── sessions/
│   │   ├── workflows/
│   │   ├── skills/
│   │   ├── tools/
│   │   ├── benchmarks/
│   │   └── settings/
│   │
│   ├── hooks/
│   ├── stores/
│   ├── services/
│   ├── types/
│   └── styles/
│
├── src-tauri/
│   ├── src/
│   │   ├── main.rs
│   │   ├── commands/
│   │   ├── core/
│   │   │   ├── task/
│   │   │   ├── session/
│   │   │   ├── orchestrator/
│   │   │   ├── router/
│   │   │   ├── event/
│   │   │   └── permission/
│   │   │
│   │   ├── adapters/
│   │   │   ├── mod.rs
│   │   │   ├── dsh/
│   │   │   ├── pi/
│   │   │   └── freehand/
│   │   │
│   │   ├── engines/
│   │   ├── skills/
│   │   ├── tools/
│   │   ├── database/
│   │   ├── process/
│   │   ├── security/
│   │   └── config/
│   │
│   ├── migrations/
│   └── tauri.conf.json
│
├── resources/
│   ├── icons/
│   ├── templates/
│   └── default-skills/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── adapter/
│   └── benchmark/
│
├── docs/
│   ├── architecture.md
│   ├── adapter-spec.md
│   ├── security.md
│   └── development.md
│
├── package.json
└── README.md
```

注意：

- V1.0 可以先建立 Freehand Adapter 接口和占位模块。
- 不需要提前实现 Freehand。
- 不应为了未来扩展而过度设计。
- 目录和模块应按实际代码规模调整。

---

# 十一、安装与运行环境

## 11.1 首发环境

- Windows 11。
- x64。
- Tauri 2。
- Rust。
- Node.js。
- SQLite。
- DSH。
- Pi。

## 11.2 环境检测

首次启动时检测：

- Windows 版本。
- CPU 架构。
- Rust 运行环境（仅开发或构建需要）。
- Node.js 环境（仅开发或构建需要）。
- DSH 安装状态。
- Pi 安装状态。
- 模型配置。
- 网络连接。
- 工作目录权限。

普通用户运行打包后的桌面程序时，不应要求必须安装 Rust 和 Node.js。

## 11.3 引擎安装

V1.0 不强制自动安装 DSH 和 Pi。

优先支持：

- 自动检测。
- 手动指定安装路径。
- 环境变量检测。
- 版本识别。
- 运行状态检测。
- 安装文档入口。

后续再考虑自动下载和部署。

---

# 十二、配置管理

建议使用统一配置文件。

```toml
[app]
name = "Freehand Plus"
version = "1.0.0"
theme = "light"

[database]
type = "sqlite"
path = "data/freehand-plus.db"

[workspace]
default_path = "workspace"

[engines.dsh]
enabled = true
adapter = "dsh"

[engines.pi]
enabled = true
adapter = "pi"

[engines.freehand]
enabled = false
adapter = "freehand"

[orchestrator]
default_mode = "manual"
max_parallel_tasks = 2
max_retry_count = 2
max_task_depth = 3

[security]
default_policy = "standard"
require_approval_for_high_risk = true
```

实际模型 API Key、Token 和敏感配置不得明文保存在普通配置文件中。

应使用 Windows Credential Manager 或其他安全凭据存储机制。

---

# 十三、日志与异常处理

## 13.1 日志分类

```text
logs/
├── app.log
├── engine.log
├── task.log
├── security.log
└── error.log
```

## 13.2 异常类型

- 引擎启动失败。
- 引擎连接失败。
- 会话创建失败。
- 任务执行失败。
- 工具调用失败。
- 权限拒绝。
- 审批超时。
- Token 超限。
- 执行超时。
- 数据库异常。
- 文件操作失败。

## 13.3 异常处理原则

- 错误必须记录。
- 错误必须可以定位到任务和引擎。
- 不允许静默失败。
- 任务失败不应导致其他引擎停止。
- 引擎崩溃不应导致工作台崩溃。
- 任务恢复必须考虑原生会话是否仍然有效。

对于无法恢复的任务，应明确提示用户重新执行或人工接管。

---

# 十四、开发阶段规划

## 阶段一：技术验证

目标：确认 DSH 和 Pi 能够被稳定调用。

工作内容：

1. 检查 DSH 当前版本和调用方式。
2. 检查 Pi 当前版本和官方接口。
3. 验证 Windows 进程启动。
4. 验证输入输出通信。
5. 验证流式输出。
6. 验证会话创建。
7. 验证取消执行。
8. 验证错误处理。
9. 记录两个引擎的能力差异。

交付：

- DSH 技术验证报告。
- Pi 技术验证报告。
- Adapter 接口定义。
- 能力差异表。

阶段验收：

两个引擎都可以独立完成一个完整任务。

## 阶段二：项目基础架构

工作内容：

1. 创建 Tauri 2 项目。
2. 创建 React 前端。
3. 建立 Rust 核心模块。
4. 建立 SQLite 数据库。
5. 建立事件总线。
6. 建立配置管理。
7. 建立日志系统。
8. 建立进程管理器。

交付：

- 可运行桌面应用。
- 基础页面。
- 数据库结构。
- 配置模块。

## 阶段三：双引擎 Adapter

工作内容：

1. 实现 DSH Adapter。
2. 实现 Pi Adapter。
3. 引擎状态检测。
4. 会话创建。
5. 执行调用。
6. 流式输出。
7. 任务取消。
8. 错误映射。
9. 事件转换。

交付：

- 双引擎管理页面。
- 统一执行接口。
- 引擎运行日志。

## 阶段四：任务与会话管理

工作内容：

1. 任务创建。
2. 任务状态机。
3. 会话索引。
4. 原生会话映射。
5. 执行记录。
6. 任务详情页。
7. 任务暂停和终止。
8. 执行历史。

交付：

- 任务中心。
- 会话中心。
- 执行详情。

## 阶段五：Skills 与权限

工作内容：

1. 技能发现。
2. 技能元数据。
3. 技能分配。
4. MCP Server 管理。
5. 工具权限。
6. 文件权限。
7. 命令审批。
8. 审计日志。

交付：

- Skills 中心。
- MCP 工具中心。
- 权限管理页面。

## 阶段六：任务调度与协作

工作内容：

1. 单引擎执行。
2. 手动指定引擎。
3. 规则调度。
4. 基础任务拆分。
5. 串行协作。
6. 结果传递。
7. 失败重试。
8. 人工审批。

交付：

- 调度器。
- 基础工作流。
- 多 Agent 协作页面。

## 阶段七：数据统计和测试

工作内容：

1. Token 统计。
2. 执行耗时。
3. 成功率统计。
4. 错误统计。
5. 基准测试任务。
6. 测试结果对比。

交付：

- Dashboard。
- 性能测试页面。
- 测试报告。

## 阶段八：Freehand 接入

V2.0 开始。

工作内容：

1. Freehand 能力调研。
2. 通信协议验证。
3. Adapter 开发。
4. 会话映射。
5. 执行事件适配。
6. 权限体系接入。
7. 三引擎统一调度。
8. 三引擎性能比较。

交付：

- 三引擎统一工作台。
- Freehand Adapter。
- 多引擎对比报告。

---

# 十五、测试与验收标准

## 15.1 引擎独立性

必须验证：

- DSH 可以单独执行任务。
- Pi 可以单独执行任务。
- 单个引擎不可用时，其他引擎仍能正常工作。
- 禁用一个引擎不会影响另一个引擎。
- 工作台不能要求必须同时启动多个引擎。

## 15.2 统一会话

必须验证：

- 可以创建会话。
- 可以关联任务。
- 可以识别所属引擎。
- 可以查看原生会话 ID。
- 可以恢复支持恢复的会话。
- 不同引擎的会话不会发生混淆。

## 15.3 任务调度

必须验证：

- 手动指定引擎。
- 智能规则调度。
- 任务状态更新。
- 任务取消。
- 失败重试。
- 基础串行协作。
- 最大并发限制。

## 15.4 Skills

必须验证：

- 技能发现。
- 技能启用和禁用。
- 技能适用引擎识别。
- 不兼容技能不能错误分配。
- 技能权限能够生效。

## 15.5 权限

必须验证：

- 未授权目录不能随意访问。
- 高风险命令进入审批。
- 未授权工具不能调用。
- 审批结果可以追溯。
- 权限拒绝有明确日志。

## 15.6 稳定性

必须验证：

- 引擎崩溃不导致工作台崩溃。
- 长任务运行不会阻塞 UI。
- 关闭程序时能合理处理运行中的任务。
- 数据库异常有错误提示。
- 任务执行事件能够持久化。
- 重启后可以查看历史任务。

---

# 十六、V1.0 不做的功能

为了控制开发周期，以下内容暂不纳入首版：

1. 同时接入大量 Agent Harness。
2. 复杂自主规划系统。
3. 无限层级 Agent 嵌套。
4. 多用户协同。
5. 云端任务调度。
6. 分布式执行集群。
7. 完整插件市场。
8. 在线技能交易市场。
9. 复杂 RAG 知识库。
10. 完整自动化沙箱平台。
11. 完整的 Agent 自我进化机制。
12. 自动安装所有第三方 Agent。

这些能力可以在后续版本逐步扩展。

---

# 十七、开发约束与注意事项

## 17.1 不允许重复开发 Agent 核心

DSH 和 Pi 继续承担自己的 Agent 核心职责。

Freehand 后续也保持独立。

Freehand Plus 只负责管理、调度和协作。

## 17.2 不允许把所有引擎强行统一

统一的是：

- 任务入口。
- 管理接口。
- 状态事件。
- 会话索引。
- 权限策略。
- 执行记录。

不强行统一：

- 内部上下文。
- 原生工具。
- 原生插件。
- 原生 Skills 格式。
- 模型调用实现。

## 17.3 不允许忽略安全边界

所有执行请求必须经过统一权限策略。

不能因为某个引擎原生支持自动执行，就绕过工作台的安全控制。

## 17.4 不允许过度消耗 Token

- 优先使用结构化事件。
- 不重复扫描整个项目。
- 只读取必要文件。
- 使用任务上下文包传递信息。
- 执行日志按需加载。
- 对大文件采用摘要或分块处理。
- 保留任务检查点。

## 17.5 代码质量

- 模块职责清晰。
- Adapter 独立。
- 核心模块有单元测试。
- 关键流程有集成测试。
- 不使用大量硬编码。
- 不允许假数据冒充真实引擎运行状态。
- 不允许用前端模拟结果代替后端执行。
- 所有核心操作提供日志。

---

# 十八、最终产品形态

Freehand Plus 最终应该具备以下能力：

```text
                  Freehand Plus
                        |
          ┌─────────────┴─────────────┐
          |                           |
       统一管理                    独立执行
          |                           |
    ┌─────┼─────┐              ┌──────┼──────┐
    |     |     |              |      |      |
   任务  会话  权限            DSH    Pi   Freehand
    |     |     |              |      |      |
    └─────┼─────┘              └──────┼──────┘
          |                           |
       调度协作                      原生能力
          |                           |
          └─────────────┬─────────────┘
                        |
                     最终交付
```

最终目标：

- 一个界面管理多个 Agent。
- 一个任务入口调用不同引擎。
- 一个任务可以由单个引擎独立完成。
- 复杂任务可以由多个引擎协作完成。
- 不同引擎之间能够传递必要的任务结果。
- 用户能够统一查看执行过程。
- 用户能够统一控制权限。
- 用户能够比较不同引擎的实际表现。

**核心产品理念：统一工作台，独立执行引擎，按需协作，能力互补。**

---

# 十九、首轮开发执行指令

正式进入编码阶段前，必须先完成技术验证，不要直接开始大规模开发。

建议将首轮工作限制为以下内容：

### 第一阶段：仓库和接口调研

1. 获取当前 DSH 源码和官方文档。
2. 获取当前 Pi 官方仓库和文档。
3. 分别检查 Windows 支持情况。
4. 检查启动和通信接口。
5. 检查会话管理方式。
6. 检查流式事件格式。
7. 检查工具调用和 Skills 机制。
8. 检查中断和错误处理能力。

### 第二阶段：验证程序

分别编写最小化验证程序：

- 启动 DSH。
- 发送任务。
- 获取执行结果。
- 获取流式事件。
- 中断任务。
- 保存会话 ID。

Pi 执行相同测试。

### 第三阶段：输出验证报告

报告必须包括：

- DSH 实际能力。
- Pi 实际能力。
- 两者的接口差异。
- Windows 环境兼容性。
- 推荐接入方式。
- Adapter 设计。
- 已知限制。
- 潜在风险。

### 第四阶段：确认后进入正式开发

只有当 DSH 和 Pi 的接入方式经过验证后，才进入正式的 Tauri 2 项目开发。

不得在未验证接口的情况下，假设某个 SDK、协议或插件能力一定存在。

---

# 二十、项目最终验收目标

V1.0 正式交付时，必须达到：

- [ ] Windows 11 桌面应用正常运行。
- [ ] DSH 可以独立使用。
- [ ] Pi 可以独立使用。
- [ ] DSH 和 Pi 能够统一管理。
- [ ] 可以统一创建和管理任务。
- [ ] 可以统一查看会话。
- [ ] 可以手动选择执行引擎。
- [ ] 可以使用规则进行任务调度。
- [ ] 可以完成基础多 Agent 串行协作。
- [ ] 可以统一管理 Skills。
- [ ] 可以管理 MCP 工具。
- [ ] 具备统一权限控制。
- [ ] 具备任务日志和执行记录。
- [ ] 具备基础 Token 和耗时统计。
- [ ] 单个引擎异常不影响另一个引擎。
- [ ] 界面符合 Agent OS 现代极简 SaaS 设计规范。

V2.0 验收：

- [ ] Freehand Adapter 正常工作。
- [ ] 三个引擎可以统一管理。
- [ ] 三个引擎可以独立运行。
- [ ] 三引擎能够按需协作。
- [ ] 三引擎支持统一性能测试。
- [ ] 可以输出客观的对比报告。

---

**项目开发总原则：先验证，再抽象；先双引擎，再扩展；先保证独立可用，再实现多 Agent 协作。**
