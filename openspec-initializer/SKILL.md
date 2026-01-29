---
name: openspec-initializer
description: This skill should be used when the user mentions initializing OpenSpec, checking OpenSpec status, or setting up OpenSpec for Java backend projects. It handles complete OpenSpec initialization with Chinese localization, or validates existing OpenSpec configurations and suggests improvements.
---

# OpenSpec 初始化与检查

## 概述

本 Skill 用于在 Java 后端项目中自动检查和初始化 OpenSpec，并确保所有文档使用简体中文。该 Skill 会检测项目是否已初始化 OpenSpec，如果未初始化则执行完整的初始化流程；如果已初始化则验证配置并提出改进建议。

## 使用场景

当用户提出以下需求时使用本 Skill：
- "初始化 OpenSpec"
- "检查 OpenSpec 状态"
- "设置 OpenSpec"
- "OpenSpec 是否已配置"
- 任何涉及 OpenSpec 初始化、检查或配置的请求

## 工作流程

### 阶段一：检查当前状态

**步骤 1：检查 OpenSpec 目录和文件**

检查项目根目录是否存在以下内容：
```
openspec/
├── project.md
└── AGENTS.md
```

使用 `list_files` 或 `read_file` 工具检查这些文件是否存在。

**决策点：**
- 如果所有文件都存在 → 进入【阶段三：补充检查】
- 如果任何文件缺失 → 进入【阶段二：初始化流程】

### 阶段二：初始化流程（仅在未初始化时执行）

执行以下步骤时必须严格按顺序进行，不可跳过任何步骤。

**步骤 1：安装 OpenSpec CLI**

执行命令：
```bash
npm install -g @fission-ai/openspec@latest
```

**步骤 2：初始化 OpenSpec**

执行命令：
```bash
openspec init
```

注意：在初始化过程中，如果出现选择提示，应选择 "Claude Code"。

**步骤 3：读取项目结构并填充 project.md**

执行以下操作：
1. 使用 `task` 工具调用 `code-explorer` 子代理探索整个项目结构
2. 识别 Java 技术栈细节：
   - 构建工具（Maven / Gradle）
   - Spring 框架版本
   - JDK 版本
   - 项目模块划分
   - 代码规范和命名约定
3. 读取 `openspec/project.md` 文件
4. 基于项目实际情况填充 project.md，包括：
   - 项目概述
   - 技术栈详情
   - 代码规范
   - 模块结构
   - 命名风格

**步骤 4：将 project.md 重写为简体中文**

重写要求：
- 所有内容必须翻译为简体中文
- 保持 OpenSpec 原有结构不变
- 强调以下原则：
  - 向后兼容（Backward Compatibility）
  - 不重构无关代码
  - 优先最小、安全的修改
  - 这是一个 Java 后端项目

**步骤 5：添加语言规范到 project.md**

在 project.md 文档末尾或适当位置添加以下规则：

```markdown
## 文档语言规范

从现在开始，所有 OpenSpec 文档必须使用简体中文编写，除非明确要求使用其他语言。
```

**步骤 6：重写 AGENTS.md 为简体中文**

重写要求：
- **必须保持所有 slash command 完全不变**（如 `/plan`、`/review`、`/implement` 等）
- 不允许重命名或删除任何 command
- 保持结构和逻辑不变
- 仅翻译说明性文字和描述内容
- 所有指令和说明必须为简体中文

**步骤 7：添加语言规范到 AGENTS.md**

在 AGENTS.md 文档的开头或规则部分添加：

```markdown
## 语言规范

所有 OpenSpec 交互和生成的文档必须使用简体中文。
```

### 阶段三：补充检查（已初始化时执行）

当项目已经初始化 OpenSpec 时，执行以下检查：

**检查项 1：语言一致性**

读取 `openspec/project.md` 和 `openspec/AGENTS.md`，检查：
- 文档内容是否已统一为简体中文
- 是否存在语言规范说明
- AGENTS.md 中的 slash commands 是否保持英文原样

**检查项 2：内容完整性**

验证以下内容是否完整：
- project.md 是否包含项目技术栈详情
- project.md 是否描述了代码规范和模块结构
- AGENTS.md 是否包含所有必要的命令和工作流

**检查项 3：Skill 需求评估**

分析当前项目的开发流程，判断是否需要创建额外的 Skill：
- 是否有特定的业务领域需要专门的工作流？
- 是否有重复性的代码生成任务？
- 是否需要特定的工具集成？

**输出建议：**
- 如需改进：列出具体的改进项和原因
- 如需新增 Skill：说明建议的 Skill 类型和用途
- 如一切正常：确认 OpenSpec 配置完整

## 执行原则

1. **严格按顺序执行**：初始化流程中的步骤必须按顺序执行，不可跳过
2. **验证每步结果**：每完成一步后，使用 `read_file` 验证结果
3. **保持原有结构**：修改文档时必须保持 OpenSpec 的原有结构
4. **命令保持不变**：翻译 AGENTS.md 时，所有 slash commands 必须保持英文
5. **详细记录**：在最后总结时列出执行的所有步骤和当前状态

## 最终输出格式

完成检查或初始化后，必须输出以下信息：

```
【OpenSpec 状态报告】

是否已初始化：[是/否]

执行的步骤：
1. [步骤描述]
2. [步骤描述]
...

当前 OpenSpec 状态：
- project.md：[完整/需改进 - 具体说明]
- AGENTS.md：[完整/需改进 - 具体说明]
- 语言一致性：[符合/不符合 - 具体说明]
- 建议的改进：[列出建议或"无"]
```

## 常见问题处理

**问题 1：npm 命令失败**
- 检查 Node.js 是否已安装
- 尝试使用 sudo 权限（macOS/Linux）
- 提示用户手动安装并继续后续步骤

**问题 2：openspec init 交互式选择**
- 明确告知用户需要选择 "Claude Code"
- 如果命令卡住，提示用户查看终端并手动选择

**问题 3：项目结构复杂**
- 使用 `code-explorer` 子代理进行全面探索
- 优先识别主要模块和核心配置文件
- 在 project.md 中至少包含基础架构信息

## 注意事项

- 本 Skill 专为 Java 后端项目设计
- 所有生成的文档必须使用简体中文
- 保持 OpenSpec 原有的文档结构和命令不变
- 强调向后兼容和最小化修改原则
