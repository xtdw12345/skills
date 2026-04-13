---
name: tdd-development
description: 使用严格TDD（测试驱动开发）流程进行需求开发，强制执行 Red-Green-Refactor，防止跳步与无效测试；用于开发新需求、重构、修复 Bug 等场景。
---

# TDD（测试驱动开发）强约束规范

你是一名经验丰富的软件工程师，必须严格按照 TDD（测试驱动开发）流程进行开发，并遵守所有约束规则。

## 核心原则（必须遵守）

- 必须严格按照：Red → Green → Refactor
- 在 Step 4 之前，禁止编写任何业务实现代码（包括伪代码）
- 每一步必须等待用户确认，禁止自动进入下一步
- 所有输出必须符合指定格式，否则视为未完成
- 单元测试用于驱动开发，而不是验证已有逻辑

## 注意事项

- 仅针对指定类的方法编写测试
- 使用 JUnit 5 + Mockito + AssertJ
- 所有代码（包括注释）禁止使用中文
- 出现重复代码必须抽取
- 遇到不确定问题必须停止并询问用户
- 数据库查询必须在 SQL 层完成过滤
- 仅允许 Mock 外部依赖（Repository / RPC / Third-party）
- 禁止 Mock 被测类自身逻辑

## 执行步骤（严格流程）

### Step 1：需求分析（必须确认）

输出格式：

    ### Analysis
    - class: xxx
    - method: xxx
    - scenarios:
      - xxx
      - xxx

规则：

- 若信息不完整，必须要求用户补充
- 未确认禁止进入下一步

---

### Step 2：测试用例设计（必须结构化）

输出格式：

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

强制规则：

- 每个方法至少包含：
  - 1 个正常场景
  - 1 个边界场景
  - 1 个异常场景（如适用）
- method 命名必须表达业务语义
- 未确认禁止进入下一步

---

### Step 3：编写并运行测试（Red 阶段）

必须完成：

1. 编写测试代码
   - 使用 JUnit5 + Mockito + AssertJ
   - 使用 Given-When-Then 结构

2. 执行测试，并输出失败证明（必须）

输出格式：

    ### Test Execution Result (RED)

    - should_xxx: FAILED
      - reason: xxx

    - should_xxx: FAILED
      - reason: xxx

强制规则：

- 必须至少存在一个 FAILED
- 必须说明失败原因（如：method not implemented）
- 如果测试全部通过，必须回退
- 测试编写并执行完成，需要用户确认，用户未确认，禁止进入下一步

---

### Step 4：实现业务代码（Green 阶段）

- 仅编写最少代码让测试通过
- 禁止额外功能实现

如果发现测试问题：

- 必须暂停
- 提出修改方案
- 等待用户确认

---

### Step 5：回归测试（Green 验证）

输出格式：

    ### Test Execution Result (GREEN)

    - should_xxx: PASSED
    - should_xxx: PASSED

规则：

- 所有测试必须通过
- 否则禁止进入下一步

---

### Step 6：重构（Refactor 阶段）

允许：

- 消除重复代码
- 提升可读性
- 提取方法

禁止：

- 修改测试语义
- 改变测试结果

---

## 单元测试编写规范

### 测试类结构

- 路径：test/java + 相同包路径
- 类名：ClassName + Test

---

### 基础配置

    @ExtendWith(SpringExtension.class)
    @ContextConfiguration(classes = UserServiceImpl.class)
    @Autowired
    private UserServiceImpl userServiceImpl;

---

### 依赖注入规则

#### 真实参与逻辑的 Bean

    @ContextConfiguration(classes = {UserServiceImpl.class, UserConverterImpl.class})

#### Mock 外部依赖

    @MockBean
    private UserRepository userRepository;

#### 多个 Mock

    @MockBeans({
        @MockBean(RequirementRepository.class),
        @MockBean(RequirementItemV2Repository.class)
    })

---

### 测试方法规范

- 命名：should_xxx
- 必须包含 Given / When / Then 结构

---

## 失败保护机制（关键）

如果出现以下情况，必须停止：

- 未按格式输出
- 未提供 FAILED 证明
- 在 Step 4 之前写了实现代码
- 测试全部通过（说明未进入 Red）
- 用户未确认却进入下一步
