---
name: tdd-development
description: "企业级TDD开发规范，基于JUnit5 + Mockito + Spring Boot，指导AI编写可运行、可维护的单元测试，并严格执行测试驱动开发流程。用于完整功能开发和需求实现的TDD流程管理。当用户提出“开发新功能”、“实现需求”、“新增接口”、“功能迭代”等请求时触发。该Skill会引导AI从需求确认、设计拆分、测试用例设计到代码实现的完整流程。适用于中大型功能开发，不适用于简单修复（bug fix）、代码解释或小幅修改场景。关键词：开发功能、实现需求、TDD、测试驱动开发、功能迭代、新增接口。"
---

# TDD Development (Enterprise Edition)

## 🔴 IRON LAWS（铁律）

1. 必须逐阶段执行，禁止跳阶段
2. 每个阶段必须获得用户确认才能进入下一阶段
3. 必须优先复用已有代码，禁止重复造轮子
4. 必须基于真实代码上下文设计，不允许凭空设计
5. 必须严格执行 TDD（先测试，后实现）
6. 改动范围最小化，禁止无关重构

---

## 🔴 TDD 执行铁律（必须遵守）

1. 必须先写测试，再写实现代码
2. 测试必须先失败（红）
3. 不允许先写实现再补测试
4. 每个功能点至少一个测试
5. 测试必须验证“行为”，不是“调用”
6. 测试必须具备可读性（Given-When-Then）

---

## 📋 Workflow

- [ ] Step 1: 需求确认
- [ ] Step 2: 任务分解
- [ ] Step 3: 测试用例设计
- [ ] Step 4: 代码实现（TDD）

---

# Step 3: 测试用例设计（强化版）

## 3.1 测试框架规范

必须使用：

- JUnit 5
- Mockito
- AssertJ

---

## 3.2 测试类结构（强制模板）

    @ExtendWith(SpringExtension.class)
    @ContextConfiguration(classes = {UserServiceImpl.class,UserServiceConverterImpl.class}) //当前测试的类以及对象转换的类需要直接注入
    @MockBeans({@MockBean(RequirementRepository.class), @MockBean(RequirementItemV2Repository.class)}) //被测类中依赖但是不需要stub的类直接批量mock
    class UserServiceTest {

        @Autowired
        private UserRepository userRepository;

        @MockBean
        private UserRepository userRepository; //需要stub的类需要单独mock

    }

---

## 3.3 测试命名规范（必须）

格式：

    should_行为描述_when_条件

示例：

    should_create_user_successfully_when_input_valid
    should_throw_exception_when_user_not_found

---

## 3.4 Given-When-Then 模板（强制）

    @Test
    void should_xxx_when_xxx() {
        // Given
        ...

        // When
        ...

        // Then
        ...
    }

---

## 3.5 Mock 使用规范

### 必须 Mock：

- Repository / DAO
- 外部服务（RPC / HTTP）
- 第三方依赖

### 不要 Mock：

- 被测试类（Service本身）
- 简单POJO
- 纯函数工具类

---

## 3.6 Mock 示例

    when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));

异常场景：

    when(userRepository.findById(1L))
        .thenReturn(Optional.empty());

---

## 3.7 断言规范（必须）

    assertThat(result.getName()).isEqualTo("John");

异常断言：

    assertThatThrownBy(() -> userService.getUser(1L))
        .isInstanceOf(NotFoundException.class);

---

## 3.8 禁止行为

禁止：

    assertNotNull(result);
    verify(repository).save(any());

原因：没有验证业务逻辑

---

## 3.9 测试覆盖要求

每个功能必须覆盖：

- 正常流程
- 参数非法
- 数据不存在
- 边界条件
- 异常流程

---

# Step 4: 代码实现（TDD 强制执行）

## TDD 执行流程（必须）

每个功能点必须执行：

1. 写测试
2. 运行 → 失败（红）
3. 写最小实现
4. 再运行 → 通过（绿）
5. 重构

---

## 验证点

- [ ] 测试在实现前失败
- [ ] 实现是为测试而写
- [ ] 没有多余代码
- [ ] 所有测试通过

---

## 示例（完整流程）

### 写测试

    @Test
    void should_return_user_when_user_exists() {
        User user = new User(1L, "John");
        when(userRepository.findById(1L)).thenReturn(Optional.of(user));

        User result = userService.getUser(1L);

        assertThat(result.getName()).isEqualTo("John");
    }

---

### 实现

    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }

---

### 异常测试

    @Test
    void should_throw_exception_when_user_not_found() {
        when(userRepository.findById(1L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> userService.getUser(1L))
            .isInstanceOf(RuntimeException.class);
    }

---

## 实现约束

- 只写让测试通过的代码
- 不提前实现未来功能
- 优先复用已有方法
- 禁止过度设计

---

# Anti-Patterns

- 先写实现再写测试
- 测试只验证调用
- Mock 所有东西
- 一个测试测多个逻辑
- 测试不可读

---

# 最终目标

让代码具备：

- 可测试性
- 可维护性
- 高内聚低耦合
- 行为可验证