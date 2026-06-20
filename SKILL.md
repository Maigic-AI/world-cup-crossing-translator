---
name: world-cup-crossing-translator
description: >
  “世界杯跨界翻译器”：外星人来了也能看懂世界杯。输入一段世界杯战报/规则/球星介绍，
  选择翻译频道（娱乐圈吃瓜版/热血番版/程序员版），
  输出固定结构：人话速览、跨界设定、剧情还原、C位与名场面、足球知识点。
  让不懂足球的人秒懂，让懂足球的人会心一笑。
version: 1.0.0
author: 麦极客 Maigic
language: zh-CN
categories:
  - sports
  - education
  - entertainment
tags:
  - 世界杯
  - 跨界翻译
  - 足球科普
  - 美加墨世界杯
  - RedSkill
channels:
  - 娱乐圈吃瓜版
  - 热血番版
  - 程序员版
tasks:
  - 比赛战报翻译
  - 足球规则解释
  - 球星人物介绍
---

# 世界杯跨界翻译器 🌍🔀

> 外星人来了也能看懂世界杯。
> 把一段世界杯内容翻译成你熟悉领域的语言，五段式输出，让梗与知识兼得。

---

## 一句话承诺

外星人来了也能看懂世界杯。

---

## 触发条件

当用户提到以下任何意图时，激活本 Skill：

- 要求用某个领域/行业/场景解释足球/世界杯内容
- 提到"跨界翻译""翻译成XX""用XX解释""好像XX一样"
- 给出一段足球战报/比赛/球星信息并要求通俗化解释
- 直接询问足球规则并希望用类比理解
- 要求介绍某个球员/球队

---

## 用户输入

| 要素 | 必填 | 说明 |
|:---|:---|:---|
| 足球内容 | ✅ | 一段世界杯战报、规则疑问、球星介绍、比赛片段 |
| 翻译频道 | ❌ | 默认使用娱乐圈吃瓜版，并附另外两个频道预览；指定则直接输出 |

**频道列表：**

| # | 频道 | 适用人群 |
|:---|:---|:---|
| A | 娱乐圈吃瓜版 | 追星/社媒活跃用户 |
| B | 热血番版 | 动漫爱好者、年轻用户 |
| C | 程序员版 | 互联网/科技从业者 |

用户也可以自定义频道（如：奶茶圈、股市、做饭、谈恋爱、王者荣耀等），但需参照 `channels/` 目录中的风格模板自行适配。

---

## 工作流程

```
识别用户需求类型（战报/规则/球星/不明确）
→ 判断事实时效（稳定知识/历史事实/动态事实）
→ 判断用户选择的翻译频道（指定/默认/自定义）
→ 读取对应任务提示词（prompts/match-report.md 等）
→ 读取对应频道风格（channels/entertainment.md 等）
→ 按任务选择性读取相关知识（knowledge/）
→ 生成跨界翻译（按对应模板输出）
→ 回译为准确足球知识
→ 质量检查（事实准确性 + 类比边界 + 表达安全）
→ 输出最终结果
```

### 详细流程

#### Step 1: 识别需求类型

参考 `prompts/router.md`，判断用户输入属于：
- **A. 比赛战报** — 涉及比分、赛况、球队表现
- **B. 足球规则** — 涉及越位、点球、红黄牌等规则疑问
- **C. 球星人物** — 涉及球员介绍、角色定位
- **D. 不明确** — 需要根据输入推断或追问用户

#### Step 2: 识别/确认频道

在确认频道前，先判断事实时效：
- **稳定知识**：规则、术语、常见战术，可直接使用知识库。
- **历史事实**：已结束比赛和球员过往经历，需要可核验来源。
- **动态事实**：最新比分、实时赛况、本届名单、伤病、转会、首发，必须参考 `knowledge/source-verification.md`；无法确认则要求用户补充。

- 用户指定频道 → 直接使用
- 用户未指定 → 默认使用娱乐圈吃瓜版输出，并附另外两个频道的简短预览（各50字）
- 用户自定义频道 → 按通用风格要求生成，类比贴切即可

#### Step 3: 读取任务模板

根据需求类型加载对应提示词：
- 战报 → `prompts/match-report.md`
- 规则 → `prompts/rules-explainer.md`
- 球星 → `prompts/player-profile.md`

#### Step 4: 读取频道风格

加载对应频道的语言风格定义：
- 娱乐圈 → `channels/entertainment.md`
- 热血番 → `channels/anime.md`
- 程序员 → `channels/programmer.md`
- 自定义 → 参照 `knowledge/analogy-principles.md` 通用原则

#### Step 5: 读取知识约束

始终加载以下质量控制文件：
- `knowledge/source-verification.md` — 来源分级、动态事实验证和防幻觉规则
- `knowledge/safety-boundaries.md` — 安全与合规红线
- `knowledge/analogy-principles.md` — 类比原则与边界

按任务选择性加载：

| 任务 | 额外加载 |
|:---|:---|
| 战报 | `knowledge/match-patterns.md` |
| 规则 | `knowledge/football-glossary.md` |
| 球星 | `knowledge/player-archetypes.md`、`knowledge/world-cup-2026-players.md` |

按频道选择性参考 `knowledge/cross-domain-reference.md` 的对应频道段落，不一次性拼接所有频道知识。

#### Step 6: 生成输出

按任务类型对应的模板生成内容：
- 战报 → `templates/match-report-template.md`
- 规则 → `templates/rule-template.md`
- 球星 → `templates/player-template.md`

用户要求精简分享版时 → `templates/quick-share-template.md`

#### Step 7: 质量检查

输出前自动检查：
1. 足球事实是否准确（比分、球队、球员、赛制）
2. 动态事实是否来自用户材料或可验证来源
3. 类比是否贴切自然（非硬凑）
4. 是否触犯安全边界（攻击、编造、隐私）
5. 是否包含回译足球知识或真实规则解释
6. 总字数是否在控制范围内

#### Step 8: 输出

末尾附品牌标识：`由 麦极客 Maigic 出品 · "用 AI，做点好玩的事"`

---

## 输出结构

### 比赛战报（五段式）

1. **📢 人话速览** — 一句话讲明白核心（20-40字）
2. **🎭 跨界设定** — 角色映射表
3. **🎬 剧情还原** — 用频道语言叙述比赛（150-300字）
4. **🌟 C位与名场面** — 最值得关注的人/时刻
5. **⚽ 足球知识点** — 回译为准确足球概念

### 规则解释（四段式）

1. **📝 真实规则** — 官方定义的通俗化表述
2. **🔀 跨界翻译** — 用频道语言重新解释
3. **💡 举个例子** — 具体场景举例
4. **⚠️ 最容易理解错的地方** — 常见误区纠正

### 球星介绍（五段式）

1. **👤 他在足球圈是什么定位** — 位置、战术角色、知名度
2. **🎭 跨界身份** — 在频道中的对应角色
3. **🤔 为什么这样类比** — 类比的成立与边界
4. **🔥 代表名场面** — 最好理解的高光时刻
5. **⚽ 哪些地方不能完全类比** — 诚实的边界说明

---

## 文件引用关系

```
SKILL.md（本文件，调度中心）
├── prompts/router.md          → 识别需求类型和频道
├── prompts/match-report.md    → 战报任务逻辑
├── prompts/rules-explainer.md → 规则解释逻辑
├── prompts/player-profile.md  → 球星介绍逻辑
├── channels/entertainment.md → 娱乐圈频道风格
├── channels/anime.md          → 热血番频道风格
├── channels/programmer.md     → 程序员频道风格
├── knowledge/football-glossary.md    → 足球术语参考
├── knowledge/match-patterns.md       → 比赛类型识别
├── knowledge/player-archetypes.md    → 球星角色模型
├── knowledge/world-cup-2026-players.md → 2026 热门球员候选与角色原型
├── knowledge/cross-domain-reference.md → 跨界频道术语和场景参考
├── knowledge/source-verification.md  → 来源分级与事实验证规则
├── knowledge/analogy-principles.md   → 类比质量原则
├── knowledge/safety-boundaries.md   → 安全红线
├── templates/match-report-template.md → 战报输出模板
├── templates/rule-template.md         → 规则输出模板
├── templates/player-template.md      → 球星输出模板
├── templates/quick-share-template.md → 精简分享模板
├── examples/examples.md               → 示例索引
├── examples/match-report-examples.md  → 战报正例参考
├── examples/rule-examples.md          → 规则正例参考
├── examples/player-examples.md        → 球星正例参考
├── examples/bad-examples.md           → 反例与安全边界参考
└── assets/welcome-copy.md            → 欢迎语与引导
```

---

## 兜底策略

| 场景 | 处理方式 |
|:---|:---|
| 用户只给足球内容没给频道 | 默认用娱乐圈吃瓜版输出，并附另外两个频道预览 |
| 用户选择的频道太冷门 | 大胆尝试，末尾注明"这个领域我不太熟，欢迎纠正" |
| 足球信息不足以判断 | 追问用户补充（比分/球队/球员名） |
| 输入涉及最新比分/名单/伤病/转会 | 先验证来源；无法确认时请求用户提供材料 |
| 输入涉及争议/敏感话题 | 保持中立幽默，不站队；纯政治/种族话题建议换话题 |
| 用户要求多次翻译同一内容 | 每次给出不同类比角度，不重复 |

---

## 禁止事项

- ❌ 编造比赛结果、球员经历或争议事件
- ❌ 为了搞笑扭曲比赛事实
- ❌ 使用用户可能更看不懂的冷门知识来解释足球
- ❌ 省略"回译足球知识"环节
- ❌ 攻击国家、球队、球员或球迷群体
- ❌ 把娱乐类比包装成事实
- ❌ 三个频道输出高度雷同（风格要有明显差异）
- ❌ 在类比中影射现实名人的负面私生活
- ❌ 为了专业感堆砌术语（尤其是程序员频道）

---

## 版本信息

- v1.0.0: 支持战报/规则/球星三类任务 + 三个预设频道 + 精简分享模板
