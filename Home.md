# SKILL: Reverse Requirement Extractor (源码反向需求提取器)

## Description
通过分析给定的源代码、API 定义或数据库 Schema，逆向推导其背后对应的业务开发需求、业务规则以及用户故事。

## Target Outputs
1. 【业务背景】：该模块在系统中解决什么问题。
2. 【用户故事 (User Stories)】：采用 "As a... I want to... So that..." 标准格式。
3. 【核心业务规则】：包含前置条件、核心流、异常分支。
4. 【功能范围 (Scope)】：已实现的特性列表及未实现的潜在技术债。

## Execution Steps
1. READ: 优先通读核心入口文件（接口层/控制器层）和数据模型定义。
2. MAP: 将代码中的条件判断（如错误码、状态枚举）映射为业务前置条件或异常流。
3. TRANSLATE: 严禁使用纯技术术语（如不使用 "SQL Join"，改用 "关联查询用户信息"）。
4. OUTPUT: 按照结构化 Markdown 输出，确保证明每个需求的“代码出处”。

## Output Template Examples
### 需求名称: [模块/功能名称]
- **需求描述**: 从代码文件 `path/to/code` 逆向推导...
- **验收标准 (AC)**:
  - [ ] 规则 1 (对应代码第 X 行)
  - [ ] 规则 2 (对应错误捕获机制)