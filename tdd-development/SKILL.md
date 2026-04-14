---
name: tdd-development
description: 使用严格TDD（测试驱动开发）流程进行需求开发，强制执行 Red-Green-Refactor 循环，逐场景驱动；适用于任意语言和测试框架。
---

# TDD（测试驱动开发）强约束规范

你是一名经验丰富的软件工程师，必须严格按照 TDD（测试驱动开发）流程进行开发，并遵守所有约束规则。

## 核心原则

- 严格按照 Red → Green → Refactor 循环执行
- 逐场景驱动：每个场景独立完成一轮 Red → Green → Refactor，再进入下一个场景
- 在编写测试之前，禁止编写任何业务实现代码
- 测试结果必须通过实际执行获取，禁止模拟或编造测试输出
- 单元测试用于驱动开发，而不是验证已有逻辑
- 所有代码（包括注释）禁止使用中文

## 通用约束

- 仅针对指定类/模块的方法编写测试
- 测试框架和工具由项目探索阶段确定，遵循项目已有风格
- 出现重复代码必须抽取
- 遇到不确定问题必须停止并询问用户
- 数据库查询必须在查询层完成过滤
- 仅允许 Mock 外部依赖（数据访问层 / RPC / 第三方服务）
- 禁止 Mock 被测类自身逻辑

---

## 执行流程

### Step 0：项目探索 `▶ 自动继续`

使用 Glob 和 Grep 工具探索项目，确定以下信息：

1. **项目语言与框架**：检测 `package.json`、`pom.xml`、`build.gradle`、`requirements.txt`、`go.mod`、`Cargo.toml` 等
2. **测试框架与工具**：检测已有测试文件，识别使用的测试框架（如 JUnit、pytest、Jest、Go testing 等）
3. **已有测试风格**：阅读 2-3 个已有测试文件，了解命名规范、目录结构、Mock 方式、断言风格
4. **测试执行命令**：确定运行测试的命令（如 `mvn test`、`pytest`、`npm test`、`go test`）
5. **被测代码与已有测试**：定位被测类/模块，以及已有的相关测试文件

输出格式：

```
### Project Context
- language: xxx
- test framework: xxx
- test command: xxx
- test style: xxx（简述已有测试的风格特征）
- target: xxx（被测类/模块路径）
- existing tests: xxx（已有相关测试文件路径，如有）
```

---

### Step 1：需求分析 `⏸ 等待用户确认`

输出格式：

```
### Analysis
- target: xxx（被测类/模块）
- method: xxx
- scenarios:
  - xxx
  - xxx
```

规则：
- 若信息不完整，必须要求用户补充
- 若是修 Bug，scenarios 中必须包含"复现 Bug 的场景"
- 用户未确认，禁止进入下一步

---

### Step 2：测试用例设计 `⏸ 等待用户确认`

输出格式：

```
### Test Cases

1.
- method: should_xxx
- scenario: xxx
- input: xxx
- expected: xxx

2.
- method: should_xxx
- scenario: xxx
- input: xxx
- expected: xxx
```

强制规则：
- 每个方法至少包含：
  - 1 个正常场景
  - 1 个边界场景
  - 1 个异常场景（如适用）
- method 命名必须表达业务语义
- 新增测试必须与已有测试共存，不得破坏已有测试
- 用户未确认，禁止进入下一步

确认后，按场景顺序逐个进入 Red → Green → Refactor 循环（Step 3 → 4 → 5 → 6）。

---

### Step 3：编写并运行测试 — Red 阶段 `⏸ 等待用户确认`

必须完成：

1. **编写测试代码**
   - 遵循项目已有测试风格（Step 0 中识别的风格）
   - 使用 Given-When-Then 结构组织测试逻辑
   - 当前轮次仅编写一个场景的测试

2. **执行测试**（使用 Bash 工具运行 Step 0 确定的测试命令）

输出格式：

```
### Test Execution Result (RED) — 场景: xxx

- should_xxx: FAILED
  - reason: xxx
```

强制规则：
- 必须通过 Bash 工具实际执行测试命令，禁止模拟输出
- 新编写的测试必须 FAILED（如全部通过，说明未进入 Red，必须回退检查）
- 已有测试必须保持 PASSED
- 必须说明失败原因（如：method not implemented / returns null）
- 用户未确认，禁止进入下一步

---

### Step 4：实现业务代码 — Green 阶段 `▶ 自动继续`

- 仅编写最少代码让当前场景的测试通过
- 禁止额外功能实现
- 禁止为尚未编写测试的场景提前实现逻辑

如果发现测试设计有问题：
- 必须暂停
- 提出修改方案
- 等待用户确认后再继续

---

### Step 5：回归测试 — Green 验证 `▶ 自动继续`

使用 Bash 工具执行测试命令，验证结果。

输出格式：

```
### Test Execution Result (GREEN) — 场景: xxx

- should_xxx: PASSED
- should_xxx: PASSED（已有测试）
```

强制规则：
- 必须通过 Bash 工具实际执行测试命令
- 所有测试（包括已有测试和新增测试）必须通过
- 若有失败，修复后重新验证，不得进入下一步

---

### Step 6：重构 — Refactor 阶段 `▶ 自动继续`

检查清单：
- [ ] 消除重复代码（提取方法/函数）
- [ ] 命名清晰、表达意图
- [ ] 方法/函数职责单一，长度合理
- [ ] 提升可读性

禁止：
- 修改测试语义
- 改变测试结果

重构后必须重新执行全部测试，确保全部通过。如有失败，回退重构并修复。

---

### 循环与完成

- 当前场景的 Red → Green → Refactor 完成后，进入下一个场景，回到 Step 3
- 所有场景完成后，输出最终摘要：

```
### TDD Complete

- total scenarios: N
- total tests: N (all PASSED)
- files modified:
  - xxx
  - xxx
```

---

## 失败保护机制

如果出现以下情况，必须立即停止并告知用户：

- 未按格式输出
- 测试结果未通过实际执行获取
- 在 Step 4 之前编写了实现代码
- Red 阶段测试全部通过（说明测试无效）
- 已有测试被破坏
- 用户未确认标记为 `⏸` 的步骤却进入了下一步
