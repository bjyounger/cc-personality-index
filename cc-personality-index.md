# CC 人格索引系统设计

> 状态：验证中，修订版 v2
> 日期：2026-03-21
> 修订记录：
> - v2: 修正激活命令格式，补充验证结果，修订性能声明

---

## 一、需求说明

### 1.1 背景

OpenClaw 主任务在派发子任务给 Claude Code (CC) 时，需要根据任务类型激活 CC 的不同人格（Personality）。当前 CC 已安装 **184 个专家人格**，覆盖工程、设计、营销、产品、测试等 12 大部门。

### 1.2 问题陈述

| 问题 | 现状 | 后果 |
|------|------|------|
| **无索引** | 每次都要搜索 184 个文件找人格 | 效率低，浪费时间 |
| **无映射** | 凭直觉或模糊记忆选人格 | 可能选错，影响任务质量 |
| **无记录** | 不知道历史用过哪些人格，效果如何 | 无法积累经验，重复犯错 |
| **无兜底** | 遇到不熟悉的任务类型就不知道选谁 | 任务卡住，需要人工干预 |
| **无协作** | 复杂任务需要多人格接力，但没有定义 | 多人格协作场景混乱 |

### 1.3 目标用户

| 用户 | 场景 |
|------|------|
| **主任务（龙虾）** | 派发子任务给 CC 时，需要快速准确选择人格 |
| **子任务（CC）** | 被激活后执行具体任务 |
| **人类用户** | 可能直接要求"用某某人格做某事" |

### 1.4 核心需求

| # | 需求 | 优先级 | 验收标准 |
|---|------|--------|---------|
| 1 | **快速匹配** | P0 | 90% 的任务在 1 秒内找到人格 |
| 2 | **准确匹配** | P0 | 匹配准确率 >= 85% |
| 3 | **可追溯** | P1 | 所有使用记录可查询，保留 30 天 |
| 4 | **易维护** | P1 | 新增人格后，5 分钟内完成索引更新 |
| 5 | **容错性** | P1 | 模糊输入时提供 Top 3 候选供确认 |
| 6 | **多人格协作** | P2 | 支持定义人格序列（串行/并行） |

### 1.5 非功能性需求

| 类型 | 要求 |
|------|------|
| **性能** | 查询响应 < 100ms |
| **可扩展性** | 支持人格数量增长到 500+ |
| **可靠性** | 索引文件损坏时可从人格文件重建 |
| **易用性** | 主任务无需额外操作，自动完成匹配 |

### 1.6 约束条件

| 约束 | 说明 |
|------|------|
| 人格文件位置 | `~/.claude/agents/*.md`，不可更改 |
| 人格数量 | 当前 184 个，可能持续增加 |
| 人格更新 | agency-agents 仓库会更新，人格定义可能变化 |
| 任务多样性 | 任务类型、用户表述方式千变万化 |
| 多人格协作 | 部分任务需要多人格接力执行 |

### 1.7 成功指标

| 指标 | 目标值 | 测量方式 |
|------|--------|---------|
| 匹配速度 | < 1 秒 | 日志统计 |
| 匹配准确率 | >= 85% | 使用效果记录统计 |
| 索引覆盖率 | >= 90% 常用任务 | 关键词映射覆盖统计 |
| 维护成本 | < 5 分钟/周 | 记录维护时间 |

### 1.8 范围界定

| 在范围内 | 不在范围内 |
|---------|-----------|
| 关键词 → 人格映射 | 自动学习优化（后续版本） |
| 动态搜索兜底 | 向量化语义搜索（后续版本） |
| 使用效果记录 | 自动效果评估（后续版本） |
| 多人格任务链定义 | 复杂工作流引擎 |

---

## 二、方案设计

### 2.1 架构概览：三层混合架构

```
┌─────────────────────────────────────────────────────────┐
│                      任务输入                            │
│            "帮我优化前端表格性能"                         │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 1: 关键词索引（快速匹配，O(1)）                    │
│                                                         │
│  关键词: "前端" "表格" "性能"                            │
│      ↓                                                  │
│  映射表命中 → Frontend Developer (置信度: 0.9)          │
└─────────────────────────────────────────────────────────┘
                           │
                命中? ─────┼───── 未命中?
                 │                │
                 ▼                ▼
┌──────────────────────┐  ┌──────────────────────────────┐
│  直接返回人格         │  │  Layer 2: 动态搜索（兜底）    │
│                      │  │                              │
│  Frontend Developer  │  │  搜索 ~/.claude/agents/*.md  │
│                      │  │  匹配 description 字段        │
│                      │  │  返回 Top 3 候选              │
└──────────────────────┘  └──────────────────────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────────┐
                          │  Layer 3: 反馈闭环            │
                          │                              │
                          │  记录使用效果 → 更新索引      │
                          │  下次更快更准                 │
                          └──────────────────────────────┘
```

---

## 三、详细设计

### 3.1 Layer 1: 关键词索引

### 1.2 当前痛点

| 痛点 | 现状 | 影响 |
|------|------|------|
| 无索引 | 每次都要搜索 184 个文件 | 效率低 |
| 无映射 | 凭直觉选人格 | 可能选错 |
| 无记录 | 不知道历史使用效果 | 无法优化 |
| 无兜底 | 索引没命中就不知道怎么办 | 卡住 |

### 1.3 约束条件

| 约束 | 说明 |
|------|------|
| 人格数量 | 当前 184 个，可能持续增加 |
| 人格更新 | agency-agents 仓库会更新，人格定义可能变化 |
| 任务多样性 | 任务类型、表述方式千变万化 |
| 多人格协作 | 部分任务需要多人格接力 |

---

## 二、最终方案：三层混合架构

```
┌─────────────────────────────────────────────────────────┐
│                      任务输入                            │
│            "帮我优化前端表格性能"                         │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 1: 关键词索引（快速匹配，O(1)）                    │
│                                                         │
│  关键词: "前端" "表格" "性能"                            │
│      ↓                                                  │
│  映射表命中 → Frontend Developer (置信度: 0.9)          │
└─────────────────────────────────────────────────────────┘
                           │
                命中? ─────┼───── 未命中?
                 │                │
                 ▼                ▼
┌──────────────────────┐  ┌──────────────────────────────┐
│  直接返回人格         │  │  Layer 2: 动态搜索（兜底）    │
│                      │  │                              │
│  Frontend Developer  │  │  搜索 ~/.claude/agents/*.md  │
│                      │  │  匹配 description 字段        │
│                      │  │  返回 Top 3 候选              │
└──────────────────────┘  └──────────────────────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────────┐
                          │  Layer 3: 反馈闭环            │
                          │                              │
                          │  记录使用效果 → 更新索引      │
                          │  下次更快更准                 │
                          └──────────────────────────────┘
```

---

## 三、详细设计

### 3.1 Layer 1: 关键词索引

#### 3.1.1 数据结构

```markdown
# cc-personality-index.md

## 关键词 → 人格映射表

| 关键词 | 主人格 | 协助人格 | 置信度 | 备注 |
|--------|--------|---------|--------|------|
| OpenClaw | OpenClaw Expert | - | 0.95 | 系统设计、插件开发、问题排查 |
| 插件 | OpenClaw Expert | - | 0.95 | OpenClaw 插件开发、Hook 系统 |
| embedded run | OpenClaw Expert | - | 0.95 | OpenClaw 运行时、超时监控 |
| sessions_spawn | OpenClaw Expert | - | 0.95 | 子任务派发、会话管理 |
| 子任务 | OpenClaw Expert | - | 0.95 | 子任务机制、会话隔离 |
| Agent Events | OpenClaw Expert | - | 0.95 | 事件系统、onAgentEvent |
| onAgentEvent | OpenClaw Expert | - | 0.95 | 事件监听、生命周期 |
| Plugin SDK | OpenClaw Expert | - | 0.95 | 插件 API、runtime.events |
| Gateway | OpenClaw Expert | - | 0.90 | Gateway 服务、消息路由 |
| Hook | OpenClaw Expert | - | 0.90 | Hook 系统、插件事件 |
| 龙虾系统 | OpenClaw Expert | - | 0.95 | OpenClaw 架构、会话、插件 |
| React | Frontend Developer | - | 0.95 | |
| Vue | Frontend Developer | - | 0.95 | |
| 组件 | Frontend Developer | UI Designer | 0.85 | |
| 前端 | Frontend Developer | - | 0.90 | |
| API | Backend Architect | - | 0.90 | |
| 后端 | Backend Architect | - | 0.90 | |
| 微服务 | Backend Architect | DevOps | 0.85 | |
| 数据库 | Database Optimizer | Backend Architect | 0.85 | |
| 小红书 | Xiaohongshu Specialist | - | 0.95 | |
| 种草 | Xiaohongshu Specialist | Content Writer | 0.85 | |
| 抖音 | Douyin Strategist | - | 0.90 | |
| 微信小程序 | WeChat Mini Program Developer | Frontend Developer | 0.90 | |
| 飞书 | Feishu Integration Developer | - | 0.90 | |
| 性能优化 | Frontend Developer | Database Optimizer | 0.80 | 多人格协作 |
| 架构设计 | Software Architect | - | 0.90 | |
| 测试 | QA Automation Engineer | - | 0.85 | |
| 部署 | DevOps Automator | - | 0.90 | |
| CI/CD | DevOps Automator | - | 0.95 | |
| 智能合约 | Solidity Smart Contract Engineer | - | 0.95 | |
| 游戏 | Unity Developer / Unreal Developer | - | 0.80 | 需进一步确认 |
| UI设计 | UI Designer | - | 0.95 | |
| UX优化 | UX Architect | UI Designer | 0.85 | |
| 品牌 | Brand Guardian | - | 0.90 | |
| SEO | SEO Specialist | - | 0.90 | |
| 公众号 | WeChat Official Account Operator | - | 0.90 | |
| 私域 | Private Domain Specialist | - | 0.90 | |
| 直播 | Livestream Commerce Specialist | - | 0.85 | |
| 内容 | Content Creator | - | 0.75 | 泛词，需结合其他关键词 |
| 文档 | Technical Writer | - | 0.90 | |
| 安全 | Security Engineer | - | 0.90 | |
| bug/BUG | Senior Developer | QA Engineer | 0.80 | |
| 重构 | Senior Developer | - | 0.85 | |
```

#### 3.1.2 匹配算法

```
输入: 任务描述文本
输出: { 主人格, 协助人格, 置信度 }

算法:
1. 分词: 将任务描述拆分为关键词
2. 查表: 每个关键词查映射表，收集匹配结果
3. 聚合:
   - 主人格 = 出现次数最多的人格
   - 协助人格 = 出现次数第2、3多的人格
   - 置信度 = 加权平均
4. 阈值判断:
   - 置信度 >= 0.7: 直接返回
   - 置信度 < 0.7: 进入 Layer 2 动态搜索
```

#### 3.1.3 多人格协作场景

```markdown
## 任务链 → 人格序列

| 任务链 | 人格序列 | 执行顺序 | 示例 |
|--------|---------|---------|------|
| MVP开发 | Software Architect → Frontend Developer → Backend Architect → QA Automation Engineer | 串行 | 先设计，再前端，再后端，最后测试 |
| 营销战役 | Marketing Strategist → Content Creator → UI Designer | 串行 | 先策略，再内容，再设计 |
| Bug修复 | Senior Developer → QA Automation Engineer | 串行 | 修复后测试 |
| 性能优化 | Frontend Developer + Database Optimizer | 并行 | 前端和数据库同时优化 |
| 重构 | Senior Developer → QA Automation Engineer → Technical Writer | 串行 | 重构后测试，再更新文档 |
| 新功能开发 | Software Architect → Frontend Developer + Backend Architect → QA | 混合 | 设计后前后端并行，最后测试 |
```

---

### 3.2 Layer 2: 动态搜索（兜底）

#### 3.2.1 触发条件

- 关键词索引未命中
- 关键词索引置信度 < 0.7
- 用户明确要求"推荐人格"

#### 3.2.2 搜索流程

```
1. 读取所有人格文件的 frontmatter:
   - name: 人格名称
   - description: 人格描述
   - emoji: 图标

2. 语义匹配:
   方案A: 关键词匹配（简单）
     - 任务关键词与 description 匹配
     - 计算匹配度得分

   方案B: 向量搜索（高级，可选）
     - 使用 embedding 模型
     - 计算语义相似度

3. 返回 Top 3 候选:
   [
     { name: "Frontend Developer", score: 0.85, reason: "匹配关键词: 前端, 组件" },
     { name: "UI Designer", score: 0.70, reason: "匹配关键词: UI, 设计" },
     { name: "Senior Developer", score: 0.60, reason: "匹配关键词: 开发" }
   ]

4. 让用户或主任务确认选择
```

#### 3.2.3 自动补充索引

```
当动态搜索命中后:
1. 记录任务关键词 → 选中人格
2. 如果该关键词出现 3 次以上:
   - 自动添加到 Layer 1 索引
   - 置信度初始化为 0.7
3. 后续使用时，逐步调整置信度
```

---

### 3.3 Layer 3: 反馈闭环

#### 3.3.1 使用记录

```markdown
## 使用历史

| 日期 | 任务描述 | 人格 | 效果 | 备注 |
|------|---------|------|------|------|
| 2026-03-21 | 前端表格性能优化 | Frontend Developer | ✅ 好 | 虚拟滚动方案有效 |
| 2026-03-21 | 小红书内容日历 | Xiaohongshu Specialist | ✅ 好 | 30天日历完整 |
| 2026-03-21 | API设计 | Backend Architect | ⚠️ 一般 | 需要更多业务上下文 |
```

#### 3.3.2 效果评估标准

| 效果 | 标准 |
|------|------|
| ✅ 好 | 一次成功，无需重试 |
| ⚠️ 一般 | 需要调整或补充信息 |
| ❌ 差 | 选错人格，需要重新选择 |

#### 3.3.3 索引优化

```
定期（每周）回顾:
1. 统计每个人格的使用次数和效果
2. 效果好 → 提高置信度
3. 效果差 → 降低置信度，或调整映射
4. 未使用 → 检查是否遗漏关键词映射
```

---

## 四、文件结构

```
memory/
├── cc-personality-index.md      # 主索引文件（本文件）
├── cc-personality-history.md    # 使用历史记录
└── cc-personality-stats.md      # 统计与优化建议

~/.claude/agents/                # 人格定义文件（外部）
├── engineering-frontend-developer.md
├── marketing-xiaohongshu-specialist.md
└── ...
```

---

## 五、工作流程

### 5.1 派发任务给 CC 时

```
1. 主任务识别任务类型
2. 查 cc-personality-index.md
3. 匹配关键词 → 获取人格
4. 如果需要多人格:
   - 确定人格序列（串行/并行）
   - 按顺序激活
5. 在 CC 命令中指定人格:
   claude --agent "人格名" --print "任务描述"
6. 记录使用到 cc-personality-history.md
```

### 5.2 激活人格命令模板（已验证 ✅）

```bash
# ✅ 正确格式
claude --agent "Frontend Developer" --print "任务描述"

# ❌ 错误格式（不会激活人格，只是解释）
claude --print "activate Frontend Developer mode. 任务描述"
```

### 5.3 多人格协作

```bash
# 串行：按顺序激活
# Step 1: 架构设计
claude --agent "Software Architect" --print "设计系统架构，输出 design.md"

# Step 2: 前端实现
claude --agent "Frontend Developer" --print "根据 design.md 实现前端"

# Step 3: 测试
claude --agent "QA Automation Engineer" --print "编写测试用例"

# 并行：派发多个子任务（通过 OpenClaw sessions_spawn）
# 子任务1: Frontend Developer
# 子任务2: Backend Architect
```

### 5.4 人格名与文件名映射

| 文件名 | 人格名（激活时用） |
|--------|-------------------|
| engineering-frontend-developer.md | Frontend Developer |
| engineering-backend-architect.md | Backend Architect |
| marketing-xiaohongshu-specialist.md | Xiaohongshu Specialist |
| engineering-wechat-mini-program-developer.md | WeChat Mini Program Developer |

**注意**：激活时用 `name` 字段的值，不是文件名。

---

## 六、维护指南

### 6.1 新增人格

```
1. 复制新人格文件到 ~/.claude/agents/
2. 读取人格 name 和 description
3. 提取关键词，添加到 cc-personality-index.md
4. 设置初始置信度 0.7
```

### 6.2 更新映射

```
触发条件:
- 新人格加入
- 使用效果反馈
- 发现遗漏场景

操作:
1. 编辑 cc-personality-index.md
2. 添加/调整关键词映射
3. 更新置信度
```

### 6.3 定期回顾

```
频率: 每周一次

检查项:
- [ ] 使用历史中是否有"效果差"记录
- [ ] 是否有人格从未被使用
- [ ] 是否有新的人格加入但未索引
- [ ] 置信度是否需要调整
```

---

## 七、实施计划

| 阶段 | 任务 | 状态 |
|------|------|------|
| Phase 1 | 创建 cc-personality-index.md 初始版本 | ⏳ 待实施 |
| Phase 2 | 提取高频人格关键词，建立核心映射 | ⏳ 待实施 |
| Phase 3 | 实现 Layer 2 动态搜索脚本 | ⏳ 待实施 |
| Phase 4 | 建立 Layer 3 反馈记录机制 | ⏳ 待实施 |
| Phase 5 | 整合到 AGENTS.md 任务派发流程 | ⏳ 待实施 |

---

## 八、风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|---------|
| 关键词索引不完整 | 高 | 中 | Layer 2 兜底 + 持续补充 |
| 人格定义更新导致映射失效 | 中 | 低 | 定期同步 + 版本检查 |
| 多人格协作逻辑复杂 | 中 | 中 | 先覆盖单人格场景，逐步扩展 |
| 用户表述过于模糊 | 高 | 中 | 提供候选列表让用户确认 |

---

## 九、后续优化方向

1. **向量化搜索**：使用 embedding 提高语义匹配准确度
2. **自动关键词提取**：从人格描述中自动提取关键词
3. **使用效果自动化记录**：任务完成后自动询问效果
4. **人格推荐引擎**：基于历史数据，主动推荐人格组合

---

## 十、验证结果（2026-03-21）

### 10.1 CC 激活命令验证

| 验证项 | 结果 |
|--------|------|
| 正确格式 | ✅ `claude --agent "人格名" --print "任务"` |
| 错误格式 | ❌ `claude --print "activate X mode"`（只解释不激活） |
| 已识别人格数 | 161 个 active agents |
| 激活测试 | ✅ Frontend Developer 成功激活 |

### 10.2 人格文件格式验证

| 验证项 | 结果 |
|--------|------|
| frontmatter 格式 | ✅ 统一 YAML 格式 |
| 必要字段 | ✅ name, description, color, emoji, vibe |
| 文件数量 | 184 个 .md 文件 |

### 10.3 性能基准测试

| 操作 | 耗时 |
|------|------|
| 搜索 184 个文件（grep） | ~300ms |
| 加载单个文件 | <1ms |
| 解析 frontmatter | <1ms |

### 10.4 人格名与文件名映射

| 文件名 | 人格名 |
|--------|--------|
| engineering-frontend-developer.md | Frontend Developer |
| engineering-backend-architect.md | Backend Architect |
| marketing-xiaohongshu-specialist.md | Xiaohongshu Specialist |
| marketing-weibo-strategist.md | Weibo Strategist |
| engineering-wechat-mini-program-developer.md | WeChat Mini Program Developer |

**注意**：激活时使用 `name` 字段的值，不是文件名。

---

## 十一、修订记录

| 版本 | 日期 | 修改内容 |
|------|------|---------|
| v1 | 2026-03-21 | 初始版本 |
| v2 | 2026-03-21 | 修正激活命令格式，补充验证结果 |

---

*Created: 2026-03-21*
*Last Updated: 2026-03-21*
