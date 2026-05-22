## 一、引言：从微服务到 AI Agent

如果你是一名 Java 后端开发者，过去十年你可能一直在与 Spring Boot、微服务、分布式事务和消息队列打交道。你熟悉服务拆分的粒度控制、熟悉 RPC 调用的超时重试、熟悉如何通过链路追踪定位一个跨服务的故障。这些能力构成了你作为"微服务工程师"的核心素养。

但现在，一个新的范式正在浮现——**AI Agent**（智能体）。它不是简单的 API 调用封装，而是一个能够感知环境、自主推理、调用工具并执行多步任务的自主系统。它像微服务一样需要拆分与协作，但又引入了微服务从未面对过的挑战：**非确定性输出**、**上下文窗口限制**、**推理成本与延迟的平衡**。

本文的目标是为具备微服务背景的 Java 开发者提供一个完整的 AI Agent 开发知识体系。我们将从最基础的提示词工程和上下文工程出发，深入 Agent 的核心架构与设计难点，分析阿里云开源的 Java 框架 AgentScope，并在实战环节对比 ReAct、CoT、TradeOff 三种自主决策方案，最后探讨多 Agent 协同的工程化解决方案。

---

## 二、基础铺垫：两个关键工程概念

在深入 Agent 架构之前，需要先理解两个支撑性的工程概念。它们决定了 Agent 行为的质量和上限。

### 2.1 提示词工程（Prompt Engineering）

提示词工程是设计输入文本以引导 LLM 输出期望结果的实践。它是 Agent 行为的"第一行代码"——没有好的提示词，Agent 的推理和行动就无从谈起。

核心技术包括：

- **角色提示（Role Prompting）**：为 Agent 赋予一个明确的身份，例如"你是一个资深的 Java 架构师"，使其在特定知识范围内回答问题。
- **少样本提示（Few-Shot Prompting）**：在提示中提供若干输入-输出示例，引导 LLM 理解任务的格式和风格。
- **思维链提示（Chain-of-Thought Prompting）**：引导 LLM 展示中间推理步骤，而非直接给出答案。这是 CoT 策略的基础，将在后续章节详述。
- **指令层次（Instruction Hierarchy）**：将系统指令、用户指令和工具调用指令按优先级分层组织，防止提示注入和角色混淆。

在 Agent 开发中，提示词工程不仅关乎"回答质量"，更关乎**行为边界**——Agent 应该做什么、不应该做什么、遇到不确定时如何回应。

### 2.2 上下文工程（Context Engineering）

上下文工程关注的是如何在 LLM 有限的上下文窗口内高效地管理和呈现信息。与提示词工程不同——提示词工程解决"如何说"的问题，上下文工程解决"知道什么"的问题。

核心挑战与对策：

| 挑战 | 说明 | 常见解决方案 |
|------|------|------------|
| 上下文窗口限制 | 即使是最新的模型，上下文窗口也是有限的（如 128K tokens） | 滑动窗口、摘要压缩、分块检索 |
| 信息过载 | 将过多无关信息塞入上下文会稀释注意力 | RAG（检索增强生成）、相关性排序 |
| 多轮对话衰减 | 早期对话信息在长对话中被"稀释" | 记忆摘要、分层记忆（工作记忆 + 长期记忆） |
| 知识时效性 | 模型训练数据存在截止日期 | RAG + 外部知识库、工具调用获取实时数据 |

上下文工程的典型实践是 **RAG（Retrieval-Augmented Generation）** 架构：将用户的查询转化为向量检索请求，从外部知识库中检索最相关的文档片段，然后将其作为上下文注入提示词中。这使得 Agent 能够"知道"训练数据之外的信息。

### 2.3 从 Prompt 到 Context 再到 Agent

提示词和上下文是 Agent 的基础设施，但 Agent 本身是一个更高层次的抽象。它需要：

1. **持久的记忆结构**——不仅是单次请求的上下文，而是跨多轮交互的状态管理
2. **循环的执行流程**——反复进行"推理 → 行动 → 观察"的循环，而非一次性的问答
3. **工具调用能力**——不仅"说话"，还能"做事"（查数据库、调 API、写文件）
4. **自主决策机制**——在多个可能的行动路径中选择最优解

这引出了我们的核心话题：**Agent 工程化开发**。

---

## 三、Agent 工程化开发

### 3.1 什么是 Agent Engineering

Agent Engineering（智能体工程化）是将 AI Agent 从概念验证推向生产环境所需的一整套工程实践。它远远超出了"调 LLM API"的范畴，涉及架构设计、状态管理、容错处理、可观测性、成本控制等多个维度。

```mermaid
graph TB
    subgraph "Agent Engineering 全景"
        A[Prompt Engineering] --> B[Agent Core]
        C[Context Engineering] --> B
        B --> D[Tool Integration]
        B --> E[Memory Management]
        B --> F[Decision Strategy]
        D --> G[Production Harness]
        E --> G
        F --> G
        G --> H[Observability]
        G --> I[Fault Tolerance]
        G --> J[Cost Control]
    end
```

与传统的软件开发不同，Agent Engineering 面临的核心矛盾是：**LLM 的非确定性行为与生产系统确定性要求的冲突**。这意味着我们不能用"写一个函数然后单元测试"的思路来开发 Agent，而是需要设计一套"在不确定性中确保可靠产出"的工程体系。

### 3.2 Agent 的核心架构

一个通用的 AI Agent 架构可以抽象为四个核心层次：

```mermaid
graph LR
    subgraph "Perception Layer"
        P1[Message Input]
        P2[Context Assembly]
    end
    subgraph "Reasoning Layer"
        R1[LLM Inference]
        R2[Decision Strategy]
    end
    subgraph "Acting Layer"
        A1[Tool Execution]
        A2[Response Generation]
    end
    subgraph "Memory Layer"
        M1[Working Memory]
        M2[Long-term Memory]
    end

    P1 --> P2
    P2 --> R1
    R1 --> R2
    R2 --> A1
    A1 --> R1
    A1 --> A2
    P2 <--> M1
    A1 <--> M1
    M1 <--> M2
```

**感知层（Perception Layer）**：负责接收用户输入，组装上下文（包括系统提示、历史消息、检索到的相关知识），并将它们转化为 LLM 可理解的格式。

**推理层（Reasoning Layer）**：核心决策引擎。LLM 根据感知层提供的完整上下文进行推理，决定下一步行动。这一层实现了具体的决策策略（ReAct、CoT 等）。

**行动层（Acting Layer）**：执行 LLM 决策的具体行动。包括调用外部工具（函数调用）、生成回复、触发子任务等。执行结果会被反馈到推理层进行下一轮决策。

**记忆层（Memory Layer）**：管理 Agent 的状态和历史。工作记忆保存当前会话的上下文，长期记忆在会话间持久化重要信息。记忆层是 Agent 具备"持续学习"能力的基础。

### 3.3 Agent 设计需要考虑的方面

将一个 Agent 从概念变为生产级系统，至少需要考虑以下设计维度：

| 设计维度 | 关键问题 | 典型方案 |
|---------|---------|---------|
| **角色与人格** | Agent 以什么身份与用户交互？行为边界在哪？ | 系统提示 + 行为约束规则 |
| **工具系统** | Agent 能调用哪些工具？工具如何注册、发现、鉴权？ | @Tool 注解、MCP 协议、工具注册中心 |
| **记忆策略** | 短期记忆如何管理？长期记忆如何持久化？ | 滑动窗口 + 记忆摘要 + 向量数据库 |
| **决策策略** | Agent 如何决定下一步行动？ReAct、CoT 还是混合？ | 策略可配置 + 运行时动态选择 |
| **安全与对齐** | 如何防止提示注入、工具滥用、数据泄露？ | 输入清洗 + 权限校验 + 人工审核（HITL） |
| **成本控制** | Token 消耗如何预算？API 调用如何优化？ | Token 预算管理 + 缓存 + 模型分级 |
| **延迟优化** | 用户等待时间如何控制在可接受范围？ | 流式输出 + 并行工具调用 + 预测性执行 |
| **可观测性** | Agent 的推理过程如何追踪？失败如何诊断？ | 日志 Hook + 链路追踪 + 推理过程审计 |
| **容错与回退** | LLM 调用失败怎么办？工具异常怎么处理？ | 重试策略 + 降级方案 + 人工兜底 |
| **评估体系** | Agent 的效果如何衡量？回归如何防止？ | 基准测试 + 人工评估 + 自动化指标 |

### 3.4 Agent 设计的难点

Agent 开发中最棘手的几个问题：

**1. 非确定性输出**

同一个提示词、同一个模型、同一个输入，两次调用的结果可能不同。这在传统软件开发中是不可接受的——你写的 `if-else` 分支在相同输入下永远走同一条路径。Agent 的开发调试因此变成了"概率性验证"而非"确定性验证"。

**2. 错误传播与放大**

在 ReAct 循环中，一个微小的推理错误可能在后续步骤中被不断放大。例如，Agent 在第一步错误地选择了一个工具，然后用该工具的错误结果作为第二步推理的依据，导致最终结论完全偏离。这与微服务中"错误会传播"类似，但 Agent 中的错误更隐蔽、更难追踪。

**3. 上下文窗口的"软"限制**

即使模型支持 128K tokens 的上下文，Agent 在长对话中仍然会出现"中间丢失"问题——模型会"忘记"对话早期的重要信息，或者对位于上下文中间的信息关注不足。这在技术上被称为"Lost in the Middle"现象。

**4. 工具选择质量**

当 Agent 可用的工具数量超过一定阈值（通常 10-15 个），模型选择正确工具的准确率就会显著下降。如何在工具数量增长时保持选择精度，是一个开放问题。

**5. 评估困难**

传统的单元测试和集成测试只能覆盖确定性逻辑。对于 Agent，你需要评估的是"在 x% 的情况下行为符合预期"——这意味着需要大量的测试样本和统计验证，而非单个断言。

### 3.5 Agent 开发与微服务开发的异同点

对于 Java 开发者而言，将 Agent 开发与熟悉的微服务开发进行对比，是最快理解 Agent 工程的途径。

| 对比维度 | 微服务开发 | Agent 开发 |
|---------|-----------|-----------|
| **基本单元** | 服务（Service），无状态/有状态 | Agent（智能体），有状态 |
| **通信方式** | RPC / HTTP / 消息队列 | 消息（Message）对象 + LLM 推理 |
| **确定性** | 100% 确定性：相同输入 → 相同输出 | 概率性：相同输入 → 可能不同输出 |
| **调试方式** | IDE 断点 + 日志 + 单元测试 | 推理过程审计 + Token 级追踪 + 统计评估 |
| **错误处理** | try-catch + 超时重试 + 熔断降级 | 重试 + 回退策略 + 人工介入（HITL） |
| **状态管理** | 数据库 + 缓存 + 分布式事务 | 工作记忆 + 长期记忆 + 会话管理 |
| **版本管理** | API 版本 + 数据库迁移 | 提示词版本 + 模型版本 + 工具版本（!!!） |
| **编排方式** | 服务编排 / 工作流引擎 / 事件驱动 | ReAct 循环 / Pipeline / Supervisor 模式 |
| **可观测性** | 日志 + 指标 + 链路追踪 | 同上 + 推理步骤追踪 + Token 用量 + 决策原因 |
| **部署单元** | 容器 / 虚拟机 | Agent 定义（可代码化）+ LLM 模型 + 工具注册 |
| **测试策略** | 单元测试 + 集成测试 + 契约测试 | 场景测试 + 对抗测试 + 统计回归测试 |
| **性能瓶颈** | CPU / 内存 / IO / 网络 | Token 消耗速率 + LLM 推理延迟 + 上下文大小 |

核心差异总结：**微服务处理的是已知的异常模式，Agent 处理的是未知的推理不确定性**。微服务的失败模式是有限的（超时、空指针、网络分区），可以通过枚举覆盖；Agent 的失败模式是无限的——LLM 可能在任意步骤产生任意方向的错误。

---

## 四、AgentScope Java：阿里云开源的 Java Agent 框架

### 4.1 框架定位与背景

AgentScope Java 是阿里云开源的企业级 Java Agent 框架，项目地址为 [github.com/agentscope-ai/agentscope-java](https://github.com/agentscope-ai/agentscope-java)。它与 AgentScope Python 共享设计理念，但完全面向 Java 生态构建。

框架的核心定位是：**为 Java 开发者提供一个工程化的 Agent 开发底座**，让开发者能够以 Java 原生的方式构建、部署和运维 AI Agent。

关键特性：

- **纯 Java 实现**：JDK 17+，与 Spring Boot 生态深度集成
- **ReAct 引擎**：内置标准的推理-行动循环实现
- **响应式架构**：基于 Project Reactor 实现非阻塞 LLM 调用和工具执行
- **多模型支持**：DashScope（通义千问）、OpenAI 兼容 API、Anthropic
- **A2A 协议内置**：支持 Google 的 Agent-to-Agent 协议
- **全栈工程化**：从消息模型到 Hook 系统到状态管理

### 4.2 核心架构分析

AgentScope Java 的架构可以用一个四层模型来理解：

```mermaid
graph TB
    subgraph "Application Layer"
        A1[Spring Boot Starter]
        A2[A2A Server/Client]
        A3[Pipeline Orchestration]
    end
    subgraph "Agent Core Layer"
        B1[ReActAgent]
        B2[Agent Interface]
        B3[Message Router]
    end
    subgraph "Integration Layer"
        C1[Formatter / Model Adapter]
        C2[Toolkit / @Tool]
        C3[Memory / State Module]
        C4[Hook System]
    end
    subgraph "Infrastructure Layer"
        D1[Project Reactor]
        D2[Jackson Serialization]
        D3[MCP SDK]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B2
    B1 --> C1
    B1 --> C2
    B1 --> C3
    B1 --> C4
    C1 --> D1
    C2 --> D1
    C3 --> D2
    C4 --> D1
```

#### 4.2.1 消息模型（Msg）

Message 是 AgentScope 最核心的数据结构，统一了 Agent 之间、Agent 与 LLM 之间、Agent 与工具之间的信息交换。

```java
Msg userMsg = Msg.builder()
    .role(MsgRole.USER)
    .name("user")
    .content(List.of(
        TextBlock.builder()
            .text("查询北京的天气")
            .build()
    ))
    .build();
```

Msg 的核心字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | String | 唯一标识（自动 UUID） |
| `name` | String | 发送者名称，多 Agent 场景区分身份 |
| `role` | MsgRole | USER / ASSISTANT / SYSTEM / TOOL |
| `content` | List\<ContentBlock\> | 内容块，支持文本/图像/音频/视频/工具调用 |
| `timestamp` | long | 时间戳 |
| `metadata` | Map | 可选的结构化元数据 |

内容类型体系支持丰富的交互场景：

- `TextBlock` — 纯文本
- `ImageBlock` / `AudioBlock` / `VideoBlock` — 多模态内容
- `ThinkingBlock` — 模型推理过程（适用于推理模型）
- `ToolUseBlock` — LLM 发起的工具调用请求
- `ToolResultBlock` — 工具执行结果

#### 4.2.2 ReAct 引擎

ReActAgent 是框架提供的主要 Agent 实现。它实现了标准的 ReAct 循环（Reasoning + Acting）：

```java
ReActAgent agent = ReActAgent.builder()
    .name("Assistant")
    .model(DashScopeChatModel.builder()
        .apiKey(System.getenv("DASHSCOPE_API_KEY"))
        .modelName("qwen3-max")
        .build())
    .sysPrompt("你是一个有帮助的助手。")
    .toolkit(toolkit)
    .memory(new InMemoryMemory())
    .build();

// 调用智能体（响应式）
Msg response = agent.call(userMsg).block();
```

ReAct 循环的内部流程如下：

1. **Memory 读取**：从 Memory 中读取当前会话的历史消息
2. **Formatter 转换**：将内部消息格式转换为目标 LLM API 所需的格式
3. **LLM 推理**：调用模型，获得响应
4. **行动判断**：解析 LLM 响应中的 GenerationReason：
   - `STOP` → 返回最终响应
   - `TOOL` → 执行工具调用，结果写入 Memory，回到步骤 1
   - `CONTINUE` → 继续推理循环
5. **循环控制**：通过 `maxIters` 参数限制最大迭代次数，防止无限循环

#### 4.2.3 工具系统（@Tool）

AgentScope 的工具系统基于 Java 注解，将任意 Java 方法暴露为 Agent 可调用的工具：

```java
public class WeatherService {
    @Tool(name = "get_weather",
          description = "获取指定城市的天气")
    public String getWeather(
            @ToolParam(name = "city",
                       description = "城市名称")
            String city) {
        // 调用天气 API
        return "北京：晴，25°C";
    }
}

// 注册工具
Toolkit toolkit = new Toolkit();
toolkit.registerTool(new WeatherService());
```

工具系统的关键设计：

- **@ToolParam 必须显式指定 name**：Java 运行时不保留方法参数名，这是与 Python 框架的关键区别
- **支持同步/异步/流式**：工具方法可以是同步、CompletableFuture 或 Flux 返回类型
- **工具分组（ToolGroup）**：将相关工具组织在一起，便于管理和权限控制
- **预设参数（Preset Args）**：部分参数可由框架注入（如 MessageContext 获取当前会话上下文）
- **自动错误传播**：工具执行异常通过 ToolResultBlock 传回 LLM，由 LLM 决策下一步

#### 4.2.4 Hook 事件系统

Hook 系统提供了在 ReAct 循环关键节点的扩展点，是实现可观测性、安全审计和自定义行为的核心机制：

```java
public class LoggingHook implements Hook {
    @Override
    public void beforeModelCall(HookContext ctx) {
        System.out.println("Model input tokens: " +
            ctx.getInputTokenCount());
    }

    @Override
    public void afterToolExecution(HookContext ctx) {
        System.out.println("Tool executed: " +
            ctx.getToolName() + ", result: " + ctx.getToolResult());
    }
}

// 注册 Hook
ReActAgent agent = ReActAgent.builder()
    .name("ObservableAgent")
    .model(dashScopeChatModel)
    .hook(new LoggingHook())
    // ...其他配置
    .build();
```

Hook 包含的事件点：

| 事件点 | 触发时机 | 典型用途 |
|--------|---------|---------|
| `beforeModelCall` | LLM 调用前 | 记录输入 Token、修改消息 |
| `afterModelCall` | LLM 调用后 | 记录输出 Token、审计响应 |
| `beforeToolExecution` | 工具执行前 | 权限校验、参数验证 |
| `afterToolExecution` | 工具执行后 | 记录结果、异常监控 |
| `beforeAgentCall` | Agent 调用前 | 初始化上下文 |
| `afterAgentCall` | Agent 调用后 | 清理资源、统计汇总 |

#### 4.2.5 Harness 工程化层

AgentScope 提供了完善的工程化支持，这是它区别于"LLM SDK 封装"类框架的关键：

**状态管理（StateModule）**：将 Agent 的初始化与运行时状态分离，支持会话持久化。`InMemoryMemory` 适用于单会话场景，自定义 `StateModule` 实现可对接 Redis、数据库等外部存储。

**Agent 接口的并发约束**：AgentScope 中的 Agent 是**有状态**对象——每个 Agent 实例持有自己的 Memory、Toolkit 和配置。因此**同一个 Agent 实例不能被并发调用**，需要为每个请求创建独立的实例或使用对象池。

```java
// ❌ 错误：多线程共享同一实例
ReActAgent agent = ReActAgent.builder()...build();
executor.submit(() -> agent.call(msg1));  // 并发问题！
executor.submit(() -> agent.call(msg2));  // 并发问题！

// ✅ 正确：每个请求使用独立实例
executor.submit(() -> {
    ReActAgent agent = ReActAgent.builder()...build();
    agent.call(msg1);
});
```

### 4.3 多 Agent 协同模式一览

AgentScope 支持多种多 Agent 协作模式：

| 模式 | 工作方式 | 适用场景 |
|------|---------|---------|
| **Pipeline** | 顺序/并行/循环执行预定义的智能体流程 | 流程明确的场景（NL → SQL → 打分） |
| **Routing** | 路由器对输入分类后分发给专家智能体 | 输入类别清晰的一次性分类处理 |
| **Supervisor** | 中心监督者在对话中动态决定调用哪个专家 | 需要灵活、对话感知的编排 |
| **Subagents** | 编排者通过 Task 工具委托给子 Agent | 多领域、需要隔离执行上下文的场景 |
| **Skills** | 通过工具按需加载专项提示内容 | 单 Agent 多专长、上下文按需加载 |
| **Handoffs** | 通过工具切换"当前负责"的 Agent | 销售 → 支持的对话转交场景 |
| **Multi-Agent Debate** | 辩手 + 主持人 + 明确结束规则 | 需要多角度讨论达成一致结论的场景 |
| **Custom Workflow** | 自定义图结构，混合确定性与 Agent 步骤 | 复杂多阶段流程 |

### 4.4 快速上手

**Maven 依赖（All-in-One 推荐）**：

```xml
<dependency>
    <groupId>io.agentscope</groupId>
    <artifactId>agentscope-all-in-one</artifactId>
    <version>1.0.12</version>
</dependency>
```

**创建第一个 Agent**：

```java
import io.agentscope.core.ReActAgent;
import io.agentscope.core.model.DashScopeChatModel;
import io.agentscope.core.model.Msg;
import io.agentscope.core.tool.Toolkit;

public class FirstAgent {
    public static void main(String[] args) {
        ReActAgent agent = ReActAgent.builder()
            .name("MyFirstAgent")
            .model(DashScopeChatModel.builder()
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .modelName("qwen3-max")
                .build())
            .sysPrompt("你是一个友好的助手。请用中文回答。")
            .build();

        Msg response = agent.call(
            Msg.of("介绍一下 AI Agent 的核心架构")
        ).block();

        System.out.println(response.getTextContent());
    }
}
```

### 4.5 Spring Boot 集成

AgentScope 提供了 Spring Boot Starter，可以在 Spring Boot 应用中零配置使用：

```xml
<dependency>
    <groupId>io.agentscope</groupId>
    <artifactId>agentscope-spring-boot-starter</artifactId>
    <version>1.0.12</version>
</dependency>
```

```yaml
# application.yml
agentscope:
  dashscope:
    api-key: ${AI_DASHSCOPE_API_KEY}
  agent:
    name: spring-assistant
```

```java
@SpringBootApplication
public class AgentApplication {
    public static void main(String[] args) {
        SpringApplication.run(AgentApplication.class, args);
    }

    @Bean
    public ReActAgent myAgent(DashScopeChatModel model) {
        return ReActAgent.builder()
            .name("spring-assistant")
            .model(model)
            .sysPrompt("你是一个 Spring Boot 集成示例 Agent")
            .build();
    }
}
```

### 4.6 AgentScope vs Spring AI：框架对比

对于 Java 开发者来说，选择 Agent 开发框架时不可避免地会与 Spring AI 进行比较。Spring AI 是 Spring 生态的 AI 集成层（2025 年 5 月发布 1.0 GA），与 AgentScope 在定位上有本质区别。

| 对比维度 | AgentScope Java | Spring AI |
|---------|---------------|-----------|
| **框架定位** | Agent 开发底座：面向构建自主决策的 Agent 系统 | AI 集成层：面向将 AI 能力集成到 Spring 应用 |
| **核心抽象** | Agent（有状态）、Msg（消息）、ReAct 循环 | ChatClient（无状态）、ChatModel、ChatMemory |
| **模型提供商** | DashScope、OpenAI 兼容、Anthropic | 20+ 提供商（OpenAI、Anthropic、Google、Azure、Ollama 等） |
| **Agent 引擎** | ✅ 内置 ReAct 引擎（ReActAgent） | ❌ 无原生 Agent 循环，需自行实现 |
| **多 Agent 支持** | ✅ 8 种原生模式（Pipeline/Routing/Supervisor 等） | ❌ 无原生多 Agent 支持（社区模式） |
| **工具调用** | @Tool 注解 + Toolkit 注册 | @Tool 注解 + ToolCallback + @Bean |
| **MCP 协议** | ✅ MCP SDK 集成 | ✅ 原生 MCP 客户端 + 服务端 |
| **A2A 协议** | ✅ 原生支持（Server + Client + Nacos 发现） | ❌ 无支持 |
| **向量数据库** | ❌ 无内置集成 | ✅ 20+ 提供商（PGVector、Milvus、Redis 等） |
| **RAG 流水线** | ❌ 需自行构建 | ✅ 内置 ETL + Advisors API + RetrievalAugmentationAdvisor |
| **Chat 记忆** | 有状态 Agent 内置 Memory，可自定义 StateModule | ChatMemory 接口 + JDBC/Cassandra/Neo4j 实现 |
| **可观测性** | Hook 系统（可对接 Micrometer） | ✅ Micrometer 原生 + OTLP 链路追踪 |
| **状态管理** | 有状态设计（Memory + Toolkit + 配置实例级持有） | 无状态设计（ChatClient 线程安全） |
| **Spring Boot 集成** | 提供 Starter，但需手动构建 Agent Bean | ✅ 一等公民，start.spring.io + 自动配置 |
| **响应式支持** | ✅ Project Reactor 原生 | ✅ WebFlux + Reactor |
| **开源协议** | Apache 2.0 | Apache 2.0 |

**选型建议**：

- **选 AgentScope**：当你的核心需求是构建自主决策的 Agent 系统，需要多 Agent 编排（Pipeline/Routing/Supervisor）、A2A 协议通信、有状态 Agent 实例管理。AgentScope 解决的是 "Agent 怎么做决策、怎么协作、怎么保持状态" 的问题。

- **选 Spring AI**：当你的核心需求是将 AI 能力集成到现有的 Spring 应用中，需要 RAG 知识库问答、多模型切换、向量数据库查询。Spring AI 解决的是 "Java 应用怎么接入 LLM" 的问题。

- **组合使用**：两者并非互斥。可以在 Spring AI 项目中集成 AgentScope 作为 Agent 引擎，利用 Spring AI 的 RAG 能力和 AgentScope 的 Agent 编排能力构建完整的智能应用。AgentScope 本身就提供了 Spring Boot Starter，可以在 Spring 生态中作为 Agent 组件运行。

---

## 五、实战：自主决策的三种解决方案

自主决策是 Agent 区别于"LLM API 封装"的核心特征。Agent 需要在多个可能的行动路径中选择最优解，并在执行过程中根据观察结果动态调整。目前业界有三种主流的决策策略方案。

### 5.1 ReAct（Reasoning + Acting）

ReAct 由 Yao 等人于 2022 年提出（论文 *"ReAct: Synergizing Reasoning and Acting in Language Models"*），核心思想是让 LLM 在**推理**和**行动**之间交替进行，形成一个闭环。

**工作原理**：
```text
→ Thought: 用户想查询北京的天气，我需要调用天气工具
→ Action: get_weather(city="北京")
→ Observation: 北京：晴，25°C
→ Thought: 天气信息已经获取到了，可以回复用户
→ Final Answer: 北京今天天气晴朗，气温 25°C
```

> **生动比喻**：ReAct 就像侦探破案。侦探到达案发现场（Observation），根据线索形成假设（Thought），然后采取行动——采集指纹、询问目击者（Action），根据新证据修正假设（新的 Observation → Thought），如此循环直到真相大白。每一步行动都基于上一步的观察，每一步观察又修正下一步的方向。Agent 的 ReAct 循环本质上就是同一个模式：推理（Thought）决定做什么，行动（Action）带来新信息，观察（Observation）更新认知。

**更贴近后端开发的场景——生产故障排查**：

假设线上告警"下单接口 P99 延迟从 200ms 飙升到 5s"，一个配置了数据库查询、Redis 监控、链路追踪等工具的 ReAct Agent 可以这样工作：

```text
→ Thought: 下单接口延迟飙升。可能原因：数据库慢查询、Redis 抖动、上游服务超时。先查慢查询日志。
→ Action: query_slow_log(time_range="last_30min")
→ Observation: 发现一条 INSERT INTO `order` 语句耗时 4.8s
→ Thought: INSERT 慢通常因为索引维护或锁竞争。检查 order 表锁等待。
→ Action: query_lock_contention(table="order")
→ Observation: 大量间隙锁等待，事务隔离级别为 REPEATABLE READ
→ Thought: REPEATABLE READ 下并发 INSERT 可能被间隙锁互相阻塞。近期有表结构变更吗？
→ Action: check_recent_deployments(service="order-service")
→ Observation: 30 分钟前上线了新版本，新增了批量订单导入定时任务
→ Thought: 找到了！批量导入与用户下单竞争间隙锁。根因是 REPEATABLE READ + 批量 INSERT 导致的锁升级。
→ Final Answer: 延迟飙升原因为新上线的批量订单导入定时任务在 REPEATABLE READ 隔离级别下与正常下单产生间隙锁竞争。建议：1) 将批量导入降级为 READ COMMITTED；2) 限制批量导入并发度；3) 紧急回滚新功能。
```

这个排查过程展示了 ReAct 的核心价值：Agent 不会一次给出答案，而是像资深工程师一样**逐步缩小排查范围**——每次行动都排除一批可能性，最终锁定根因。每一步都可追溯、可审计，即使走错方向也能从中间步骤回退。

**ReAct 在 AgentScope 中的实现**（上述代码已完整展示—ReActAgent 的 ReAct 循环）：

```java
// ReAct 循环的核心逻辑（伪代码）
public Msg reactLoop(Msg userMsg) {
    memory.add(userMsg);
    for (int i = 0; i < maxIters; i++) {
        // 1. 读取记忆，组装上下文
        List<Msg> context = memory.getHistory();

        // 2. 调用 LLM 推理
        Msg response = model.call(context);

        // 3. 判断下一步
        if (response.getGenerateReason() == GenerateReason.STOP) {
            memory.add(response);
            return response; // 返回最终结果
        } else if (response.getGenerateReason() == GenerateReason.TOOL) {
            // 4. 执行工具
            Msg toolResult = toolkit.execute(response.getToolCall());
            memory.add(toolResult);
            // 5. 继续循环（回到步骤 1）
        }
    }
    throw new MaxIterationsException("ReAct 循环超过最大迭代次数");
}
```

**适用场景**：需要外部工具交互的任务（查询数据库、调用 API、操作文件系统），以及需要多步推理的复杂问题。

**优点**：推理过程可审计、每一步都可观测、天然支持工具调用。

**缺点**：多次 LLM 调用导致延迟和成本较高；可能陷入无效的推理-行动循环；对工具的依赖度高。

### 5.2 CoT（Chain of Thought）

CoT 由 Wei 等人于 2022 年提出（论文 *"Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"*），核心思想是引导 LLM 在给出最终答案前展示中间推理步骤。

> **生动比喻**：CoT 就像那个经典笑话——"如何把大象装进冰箱？" 答案是三步：1）打开冰箱门；2）把大象装进去；3）关上冰箱门。笑话之所以好笑，是因为它把"装大象"这种极其复杂的问题过度简化成了三个看似合理的步骤——而 CoT 做的恰恰相反：它要求模型把"装大象"背后真正需要的中间推理过程**展开给你看**，让每一步思考都可见、可验证。

**工作原理**（Zero-shot CoT，即"零样本思维链"）：
```text
用户：如何把大象装进冰箱？
Agent（CoT 推理）：
  1. 分析问题本质：这是一个"将大物体放入小空间"的极端情况
  2. 按常规思路分解操作序列：
     a) 打开冰箱门
     b) 将大象放入冰箱
     c) 关上冰箱门
  3. 识别关键矛盾：冰箱容积（约 0.5m³）远小于大象体积（约 5m³）
  4. 现实约束：物理上不可能在不伤害大象的前提下完成
  5. 结论：该问题在现实中无解，属于幽默表达

最终答案：这是一个幽默问题，在实际物理世界中无法实现。
如果将问题视为逻辑谜题，答案是"打开门→放进去→关上门"三步，
但它巧妙地掩盖了大象体积远超冰箱容积这一关键矛盾。
```

> CoT 的价值就在于此：不是直接给答案，而是**把思考路径亮出来**。当模型说"大象体积 > 冰箱容积"时，我们能看到它的推理依据；如果结论错了，也能从某一步骤中定位错误——这是"黑盒回答"做不到的。

**贴近后端开发的场景——分析 Full GC 根因**：

对于 Java 开发者来说，排查 Full GC 是一个典型的"需要多步推理"的任务：
```text
用户：线上应用每 10 分钟出现一次 Full GC，耗时 2-3 秒，如何排查？
Agent（CoT 推理）：
  1. 理解 Full GC 触发条件：
     - 老年代空间不足
     - Metaspace 达到阈值
     - System.gc() 被显式调用
     - G1 的 IHOP 触发回退 Full GC

  2. 收集当前配置：
     - JVM 参数：-Xms8g -Xmx8g，使用 G1 GC
     - 老年代在 Full GC 前占用率达 85%
     - Metaspace 使用稳定，排除 Metaspace 问题
     - 代码审计未发现 System.gc() 调用

  3. 分析 G1 触发链：
     - G1 默认 IHOP = 45%，老年代超过 45% 时触发并发标记
     - 如果并发标记期间对象分配过快，G1 会回退到 Full GC
     - 每 10 分钟的固定周期，暗示有定时任务在大量产生对象

  4. 综合推断：
     - 存在每 10 分钟执行一次的定时报表任务
     - 该任务创建大量临时对象，在并发标记期间晋升到老年代
     - 晋升速度超过 G1 并发回收速度，触发 Full GC

最终结论：Full GC 由定时报表任务在 G1 IHOP 触发后的并发标记阶段快速填满老年代导致。
推荐方案：1) IHOP 调低到 35%，为并发回收预留更多空间；
2) 优化报表任务，减少临时对象产生或分页处理；
3) 考虑将报表任务迁移到独立 JVM 实例。
```

这个例子展示了 CoT 的精髓：不是直接跳到"Full GC 是内存泄漏"这种常见误区，而是**系统性地展开推理**——从 Full GC 的触发条件出发，结合 JVM 配置推断 G1 的具体行为路径，再与业务特征（10 分钟周期）关联，最终定位到定时任务。每一条推理都建立在前一步的结论之上，中间任何一步出错都能被快速发现。

**CoT 与 ReAct 的融合**：CoT 本身不包含行动环节，但在实际 Agent 开发中常作为 ReAct 中 Thought 步骤的增强——让 LLM 在决定调用哪个工具前，先进行更充分的推理：
```text
→ Thought: 用户想查询北京的天气。
    第一步：确定查询的城市是北京
    第二步：需要调用天气查询工具
    第三步：工具需要城市名称作为参数
→ Action: get_weather(city="北京")
```

**适用场景**：数学问题、逻辑推理、复杂分析任务，特别是那些不需要外部工具但需要多步推理的场景。

**优点**：提升推理准确率（尤其是数学和逻辑任务）、推理过程可解释、无需额外的工具调用。

**缺点**：增加 Token 消耗（推理步骤需要输出）、对模型能力有要求（较小的模型可能无法进行有效推理）、本身不包含行动能力。

### 5.3 TradeOff：场景化的策略选择

"TradeOff"并非一个具体的学术论文，而是一种工程实践——**在不同的约束条件下为不同场景选择最优的决策策略**。一个生产级 Agent 系统通常不会只用一种策略，而是根据任务特征动态选择。

**策略选择决策矩阵**：

| 任务特征 | 推荐策略 | 理由 |
|---------|---------|------|
| 需要调用外部工具 | ReAct | CoT 不包含行动环节 |
| 纯数学/逻辑推理 | CoT | 不需要工具，推理质量优先 |
| 简单信息查询 | 直接 Prompt（无循环） | ReAct 的循环开销不值得 |
| 长流程多步骤 | ReAct + CoT 混合 | Thought 用 CoT 增强，Action 用 ReAct |
| 实时性要求高 | 直接 Prompt 或 ReAct（限制 maxIters） | 减少 LLM 调用次数 |
| 需要人工审核 | ReAct（每个步骤都记录推理过程） | 全链路可审计 |

**混合策略实现思路**：

```java
// 混合策略：ReAct + CoT
public class HybridAgent {
    private final ReActAgent reactAgent;
    private final int maxCoTDepth;

    public Msg execute(Msg userMsg) {
        // 阶段一：用 CoT 风格深入分析任务
        String analysis = deepAnalyze(userMsg);
        System.out.println("Task analysis: " + analysis);

        // 阶段二：用 ReAct 执行行动
        Msg enhancedMsg = Msg.builder()
            .role(MsgRole.USER)
            .content(TextBlock.of(
                "Task: " + userMsg.getTextContent() +
                "\n\nAnalysis: " + analysis
            ))
            .build();

        return reactAgent.call(enhancedMsg).block();
    }

    private String deepAnalyze(Msg msg) {
        // 使用 CoT 引导的 LLM 调用进行任务分析
        Msg cotPrompt = Msg.builder()
            .role(MsgRole.USER)
            .content(TextBlock.of(
                "请逐步分析以下任务，列出需要的步骤：" +
                msg.getTextContent()
            ))
            .build();
        // ...
        return analysisResponse.getTextContent();
    }
}
```

### 5.4 三种方案对比

| 对比维度 | ReAct | CoT | TradeOff（混合策略） |
|---------|-------|-----|-------------------|
| **核心思想** | 推理 ↔ 行动交替循环 | 展示中间推理步骤 | 场景驱动的策略选择 |
| **是否支持工具调用** | ✅ 原生支持 | ❌ 不支持（纯推理） | ✅ 取决于选择的子策略 |
| **推理质量** | 中等（工具结果辅助） | 高（专注推理链条） | 高（因场景而变） |
| **延迟** | 高（多次 LLM 调用） | 中（单次，但输出长） | 动态（按需调整） |
| **Token 消耗** | 高（循环 + 工具结果） | 中（推理步骤） | 高性价比（按场景匹配） |
| **可审计性** | 高（每步有记录） | 高（推理步骤可见） | 高（策略决策可解释） |
| **实现复杂度** | 中（框架通常内建） | 低（提示词层面实现） | 高（需要策略路由引擎） |
| **适用广度** | 广泛的工具交互场景 | 纯推理任务 | 全场（但实现最复杂） |
| **对模型要求** | 中 | 较高（需推理能力） | 高（需理解不同策略） |

**实践建议**：对于大多数生产级 Agent 应用，以 ReAct 为基础框架，在 Thought 环节引入 CoT 增强推理质量，同时根据任务类型动态调整策略参数（如 `maxIters`、温度系数等），是最实用的工程方案。

---

## 六、Agent 任务失败的场景及解决方案

Agent 的失败模式远比传统软件丰富且隐蔽。理解这些失败模式并建立系统的容错机制，是 Agent 工程化的重要环节。

### 6.1 失败模式分类

#### 6.1.1 LLM 层面的失败

- **幻觉（Hallucination）**：Agent 声称执行了某个工具或得出了某个结论，但实际上并未执行或结论没有依据
- **推理错误**：逻辑链条中的某一步出现错误，导致后续所有步骤建立在错误前提上
- **拒绝执行（Refusal）**：LLM 因安全策略或内容过滤拒绝执行合理请求
- **格式错误**：LLM 输出的工具调用格式不符合约定，导致解析失败

#### 6.1.2 工具调用失败

- **工具选择错误**：从多个工具中选择了错误的工具（尤其在工具数量超过 10 个时）
- **参数错误**：工具调用的参数类型错误、缺少必填参数或格式不正确
- **工具执行超时**：外部 API 响应过慢导致 ReAct 循环阻塞
- **工具副作用**：工具执行了预期之外的副作用（如重复插入数据）

#### 6.1.3 上下文管理失败

- **上下文溢出**：长对话中上下文超过窗口限制，导致早期信息丢失
- **信息稀释**：相关关键信息被大量无关上下文淹没（Lost in the Middle）
- **记忆污染**：工具执行结果中的异常数据被写入记忆，影响后续推理

#### 6.1.4 任务规划失败

- **无限循环**：Agent 在 ReAct 循环中反复决策但无法收敛
- **任务分解不当**：将简单任务过度分解，或复杂任务分解粒度过粗
- **过早收敛**：Agent 在条件未满足时过早给出"最终答案"

### 6.2 解决方案体系

| 失败类型 | 解决方案 | 实现方式 |
|---------|---------|---------|
| **幻觉** | 工具结果优先策略 | 强制 Agent 优先引用工具返回的数据，而非"猜测" |
| **推理错误** | CoT 增强 + 校验门 | 在关键决策点设置验证步骤，要求 Agent 给出推理依据 |
| **格式错误** | 结构化输出 + 重试 | 使用 JSON Schema 约束输出格式，解析失败时自动重试 |
| **工具选择错误** | 工具分组 + 意图路由 | 将工具按领域分组，先用 Router 确定领域，再在该领域内选择 |
| **工具超时** | 异步执行 + 超时控制 | 使用 Project Reactor 的 timeout 机制设置超时 |
| **上下文溢出** | 摘要压缩 + 滑动窗口 | 定期对历史对话生成摘要，替换原始上下文 |
| **无限循环** | maxIters 硬限制 | AgentScope 的 ReActAgent 已内建此机制 |
| **过早收敛** | 验证 Agent | 设置独立的验证 Agent 审查最终回答的完整性 |

**AgentScope 中的容错配置**：

```java
ReActAgent agent = ReActAgent.builder()
    .name("ResilientAgent")
    .model(dashScopeChatModel)
    .sysPrompt("...")
    .toolkit(toolkit)
    .memory(new InMemoryMemory())
    .maxIters(15)                     // 防止无限循环
    .hook(new RetryHook(3))           // 自动重试（最多 3 次）
    .hook(new TimeoutHook(30000))     // 30 秒超时
    .hook(new AuditHook())            // 操作审计
    .build();
```

---

## 七、Agent 的必备能力及解决的痛点

### 7.1 Agent 的必备能力清单

一个生产级 Agent 至少需要具备以下核心能力：

1. **工具使用与函数调用** — 调用外部 API、数据库、文件系统
2. **多步推理** — 将复杂任务分解为可执行的子步骤
3. **记忆管理** — 维护会话上下文和跨会话知识
4. **错误恢复** — 从 LLM 错误、工具异常、网络故障中恢复
5. **上下文处理** — 在有限的上下文窗口中高效组织信息
6. **安全对齐** — 防止提示注入、工具滥用和数据泄露
7. **可观测性** — 推理过程可追踪、可审计、可调试

### 7.2 能力痛点映射

| Agent 能力 | 解决的痛点 | 业务价值 |
|-----------|-----------|---------|
| **工具使用** | LLM 只能生成文本，无法执行业务操作 | 从"聊天机器人"升级为"可执行任务的数字员工" |
| **多步推理** | 单次 LLM 调用无法完成复杂任务 | 自主完成需要多步操作的工作流 |
| **记忆管理** | 无状态的 LLM 无法保持对话连续性 | 支持长期陪伴式服务和跨会话知识复用 |
| **错误恢复** | Agent 一次出错可能导致整个任务失败 | 提升任务完成率和系统稳定性 |
| **上下文处理** | 长对话中信息丢失导致回答质量下降 | 保持高质量输出，支持复杂长对话场景 |
| **安全对齐** | Agent 可能被诱导执行非授权操作 | 保障企业数据安全和操作合规 |
| **可观测性** | Agent 是一个"黑箱"，无法追踪决策过程 | 加速调试、满足审计合规要求 |

---

## 八、多 Agent 协同的解决方案

当单个 Agent 能力达到瓶颈时——工具选择困难、上下文不够用、需要不同领域的专业知识——多 Agent 协同就成为自然的选择。

### 8.1 协作模式

多 Agent 系统的协作模式可以类比微服务中的两种架构风格：

**集中式编排（Orchestration）**：类似于微服务中的 API Gateway + Orchestrator 模式。一个"主 Agent"负责接收用户请求、分解任务、分发子任务给专业 Agent，并汇总结果。AgentScope 中的 Supervisor 和 Subagents 模式属于此类。

**去中心化编排（Choreography）**：类似于微服务中的事件驱动架构。多个 Agent 通过消息总线或 Agent-to-Agent 协议直接通信，各自独立决策。AgentScope 中的 Multi-Agent Debate 和 Handoffs 模式属于此类。

**混合编排**：结合实际场景，将集中式和去中心化结合。例如，主流程用 Pipeline 固定，部分步骤内使用 Supervision 模式动态决策子 Agent。

### 8.2 通信协议

多 Agent 协同需要标准化的通信协议：

- **A2A（Agent-to-Agent）**：Google 发布的 Agent 通信协议，定义 Agent Card（能力声明）、任务协商、流式通信等标准。AgentScope Java 已内建 A2A 的 Server 和 Client 实现，支持 Spring Boot 集成和 Nacos 服务发现。
- **MCP（Model Context Protocol）**：Anthropic 推出的工具共享协议，让 Agent 能够动态发现和调用远程工具。AgentScope 通过 MCP SDK 提供支持。
- **消息队列集成**：对于异步、事件驱动的多 Agent 协作，可以使用 RocketMQ 或 Kafka 作为 Agent 间的消息通道（详见本站另一篇文章 [A2A 协议与多 Agent 协作](./a2a-protocol-multi-agent-collaboration.md)）。

### 8.3 AgentScope 的多 Agent 模式详解

AgentScope Java 提供了完整的 Pipeline 机制来实现多 Agent 编排：

```java
// Sequential Pipeline：顺序执行多 Agent
@Bean
public SequentialAgent sequentialSqlAgent(Model model) {
    ReActAgent.Builder sqlGenBuilder = ReActAgent.builder()
        .name("sql_generator")
        .model(model)
        .description("将自然语言转换为 MySQL SQL 查询")
        .sysPrompt("你是一个 SQL 生成专家...")
        .memory(new InMemoryMemory());

    return SequentialAgent.builder()
        .name("NL2SQL")
        .addAgent(AgentScopeAgent.fromBuilder(sqlGenBuilder)
            .name("sql_generator")
            .instruction("{input}")
            .build())
        .build();
}
```

```java
// Parallel Pipeline：多角度并行调研
@Bean
public ParallelAgent parallelResearchAgent(Model model) {
    ReActAgent.Builder techBuilder = ReActAgent.builder()
        .name("tech_researcher")
        .model(model)
        .description("从技术角度调研")
        .sysPrompt(TECH_RESEARCH_PROMPT);

    ReActAgent.Builder financeBuilder = ReActAgent.builder()
        .name("finance_researcher")
        .model(model)
        .description("从商业角度调研")
        .sysPrompt(FINANCE_RESEARCH_PROMPT);

    return ParallelAgent.builder()
        .name("MultiAngleResearch")
        .addAgent(AgentScopeAgent.fromBuilder(techBuilder)
            .name("tech_researcher")
            .instruction("从技术角度调研：{input}")
            .build())
        .addAgent(AgentScopeAgent.fromBuilder(financeBuilder)
            .name("finance_researcher")
            .instruction("从商业角度调研：{input}")
            .build())
        .build();
}
```

```java
// Loop Pipeline：迭代优化直到满足条件
// 示例：SQL 优化循环，直到质量评分 > 0.5
@Bean
public LoopAgent sqlOptimizationLoop(Model model) {
    ReActAgent.Builder optimizerBuilder = ReActAgent.builder()
        .name("sql_optimizer")
        .model(model)
        .description("根据反馈优化 SQL 查询")
        .sysPrompt("你是一个 SQL 优化专家。根据评分反馈持续优化 SQL，"
            + "直到评分达标。每次只输出优化后的 SQL，不要额外解释。")
        .memory(new InMemoryMemory());

    ReActAgent.Builder evaluatorBuilder = ReActAgent.builder()
        .name("sql_evaluator")
        .model(model)
        .description("评估 SQL 查询质量")
        .sysPrompt("你是一个 SQL 质量评估专家。分析 SQL 的执行效率、"
            + "索引利用率和可读性，返回 0-1 之间的质量评分。"
            + "输出格式：{\"score\": 0.8, \"feedback\": \"...\"}")
        .memory(new InMemoryMemory());

    return LoopAgent.builder()
        .name("SQLOptimizationLoop")
        .agent(AgentScopeAgent.fromBuilder(optimizerBuilder)
            .name("optimizer")
            .instruction("优化以下 SQL：{input}")
            .build())
        .evaluator(AgentScopeAgent.fromBuilder(evaluatorBuilder)
            .name("evaluator")
            .instruction("评估 SQL 质量：{output}")
            .build())
        .stopCondition(result -> {
            // 当质量评分 > 0.5 或达到 5 次迭代时停止
            double score = extractScore(result.getEvaluatorOutput());
            return score > 0.5 || result.getIteration() >= 5;
        })
        .build();
}

// 提取评分的辅助方法
private static double extractScore(String evaluatorOutput) {
    // 从 JSON 输出中解析 score 字段
    // 实际使用 Jackson 或正则表达式提取
    return Double.parseDouble(evaluatorOutput
        .replaceAll(".*\"score\":\\s*([\\d.]+).*", "$1"));
}
```

### 8.4 与微服务多服务编排的对比

| 对比维度 | 微服务编排（如 Spring Cloud） | Agent 多 Agent 编排 |
|---------|------------------------------|-------------------|
| **编排单元** | 无状态/有状态服务 | 有状态 Agent（每个实例独立 Memory） |
| **通信协议** | HTTP/gRPC/消息队列 | A2A / MCP / 消息（Msg 对象） |
| **路由方式** | 负载均衡 + 服务发现 | 意图路由 + 分类路由（Routing 模式） |
| **流程控制** | 工作流引擎（如 Camunda）+ 事件驱动 | Pipeline（顺序/并行/循环）+ Supervisor 动态决策 |
| **失败处理** | 熔断 + 重试 + 降级 | 重试 + 回退策略 + HITL + 验证 Agent |
| **状态一致性** | 分布式事务（TCC / Saga / AT） | Agent 间的消息一致性 + 最终状态同步 |
| **调试复杂度** | 链路追踪（如 SkyWalking） | 推理步骤追踪 + Token 级别审计 + 决策原因日志 |

---

## 九、总结与展望

本文从 Java 开发者的视角，系统梳理了 AI Agent 开发的完整知识体系：

**基础层**：提示词工程决定了 Agent "如何表达"，上下文工程决定了 Agent "知道什么"。两者构成了 Agent 智能的底座。

**架构层**：Agent 的核心架构围绕感知-推理-行动-记忆四层构建，与微服务有本质区别——前者处理推理的不确定性，后者处理异常的确定性。

**框架层**：AgentScope Java 为 Java 开发者提供了一个工程化的 Agent 开发底座，其 ReAct 引擎、消息模型、工具系统、Hook 体系和多 Agent 协同模式覆盖了从单 Agent 到多 Agent 编排的完整需求。

**策略层**：ReAct 适合工具交互场景，CoT 适合纯推理场景，TradeOff（混合策略）则是生产环境的务实选择。

**工程层**：Agent 的失败模式比传统软件更丰富——从幻觉到无限循环——需要建立系统性的容错和可观测性机制。

对于 Java 开发者而言，Agent 开发既是挑战也是机遇。微服务开发的经验——服务拆分、状态管理、容错设计、可观测性——在 Agent 工程中仍然适用，只是需要以不同的方式应用。而 Agent 特有的非确定性、上下文管理和推理策略设计，则是新的技能增长点。

随着多 Agent 系统、A2A 协议和 Agent 编排平台的成熟，AI Agent 正在从"单兵作战"走向"团队协作"。理解和掌握 Agent 工程的核心理念，将是 Java 开发者在下一次技术浪潮中的关键竞争力。
