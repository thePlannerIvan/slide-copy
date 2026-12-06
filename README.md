# Slide Copy

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-2563eb)](LICENSE)

**专治 AI 写 PPT 像写长文章、满屏大词却看不出结论——用咨询顾问 + 资深广告策略师的双重文案纪律，让每页 3 秒抓重点、所有标题连成一条逻辑链。**

> 作者：阿祖不看 TVC（小红书同名）· [demyth.info](https://demyth.info) · [Lawyif@163.com](mailto:Lawyif@163.com)

---

## 一句话看懂：它帮你做什么

让普通对话直接写 PPT 文案，十次有九次会出现：标题全是“现状分析 / 优化建议”这种无效标签、页面塞满提词器一样的完整段落、图片跟标题同义反复、以及满屏“赋能 / 闭环 / 抓手”的空洞大词。

**Slide Copy** 是一套轻量但极苛刻的**商业幻灯片原生文案规范**：

```text
散乱的汇报要点或长段 AI 草稿
  → 1. 抽出全套每页主标题过一遍「影子甲板测试」：单看标题链必须是一条完整论证骨牌
  → 2. 屏幕字与演讲稿解耦：屏幕上只留核心断言、数字证据与对比锚点，展开论述放进备注
  → 3. 按场景分范式写句：观念比稿用图文碰撞与意群断句；经营汇报用「事实 → 洞察 → 推论」
  → 4. 用真实主语与动词直接咬合因果，彻底删掉“由此 / 从而 / 赋能 / 闭环”
```

| 常见 AI 病句写法 | 经 Slide Copy 校准后的策略师成句 | 改在哪里 |
| --- | --- | --- |
| “因为盲目跨到了不熟悉的领域，由此导致了研发能力跟不上，进而影响了现金流” | **“脱离原生场景的盲目跨品类扩张导致专业研发断层，高库存与资金链承压拖垮了主业。”** | 删掉连接装置，由实词和动词直接咬合因果 |
| “店里自己备货、能当场响应需求，产品也都是滑手自己动手改出来的” | **“交付前置到零售终端，核心鞋型全部诞生于滑手的真实自发改装。”** | 从车间生活语域升级到策略师专业语域 |

---

## 什么时候选我 vs 选别的 Skill

| 你的当下需求 | 用哪个 Skill | 分工 |
| --- | --- | --- |
| 打磨整套 PPT 标题链、精炼单页卡片文字、清理废话与空洞大词 | **本 Skill (`slide-copy`)** | 只负责幻灯片原生架构与句子标准 |
| 把枯燥平铺的背景介绍或案例故事改得有悬念、有推进拉扯感 | [`storytelling`](https://github.com/thePlannerIvan/storytelling) | `storytelling` 管宏观认知张力；单页怎么下标题、怎么删废话以我为准 |
| 连带读懂整份项目资料、配图、核查数字、产出可交接的内容包 | [`planners-bypage`](https://github.com/thePlannerIvan/planners-bypage) | `bypage` 会自动调用我来写文案并跑完事实核查流水线 |
| 把写好的逐页文案画成商业信息图、SVG 页面或导出可编辑 PPTX | [`planners-board`](https://github.com/thePlannerIvan/planners-board) | 我不动视觉框线与导出，只管文字和页面角色分工 |

---

## 30 秒上手与安装

### 方式一：通用 Agent 平台（Claude Code / Codex / Antigravity / Cursor，零插件即用）

**安装提示词（直接发给你的 Agent）**：

```text
请帮我安装 slide-copy Skill：使用 npx skills add 安装 https://github.com/thePlannerIvan/slide-copy。
```

或自己手动在终端运行（纯规范 Skill，**零脚本与第三方依赖**，装上即用）：

```bash
npx skills add https://github.com/thePlannerIvan/slide-copy --skill slide-copy -y
```

### 方式二：DSH（DeepSeek Harness 桌面端）用户

如果你使用 DeepSeek Harness（DSH），通过一键安装器 [Planners Form](https://github.com/thePlannerIvan/planners-form) 安装 `planners-proposal`、`planners-bypage` 或单独勾选 `slide-copy` 即可使用；本 Skill 为纯文本协议，不依赖任何侧栏插件。

### 装完怎么对 AI 开口？（直接复制）

```text
用 $slide-copy 帮我重构这份 15 页比稿 Deck 的文案：
先抽取所有页面主标题过一遍逻辑链条，再把正文里的“从而 / 因此 / 赋能”和提词器长句重写成 3 秒扫读版，展开解释放到演讲备注里。
```

---

<details>
<summary>开发者说明：设计纪律、目录结构与适配边界（普通用户可忽略）</summary>

### 核心机制

- **媒介物理与影子甲板（Shadow Deck）**：抽离全套页面主标题连读验证逻辑链完整性，区分屏幕字（Canvas）与演讲稿（Speaker Notes）。
- **双范式分流**：
  - **观念范式**（比稿 / 品牌策略 / 创意战役）：允许图文错位制造策略顿悟，高潮页采用朗诵意群断句，禁用图文同义复述；
  - **决策范式**（咨询汇报 / 经营复盘）：主标题作支配全页的 Action Title，严格过 `Fact → Insight → Implication`。

### 目录结构

```text
slide-copy/
├── SKILL.md                   # 媒介物理、影子甲板、双范式与句子引擎完整规范
└── agents/openai.yaml         # 界面与调度元数据
```

*(纯认知规范型 Skill，无本地运行脚本与外部测试依赖。)*

</details>

---

## 品牌边界、开源协议与商业合作

- **许可协议**：以 [AGPL-3.0-only](LICENSE) 发布，可商业使用；修改版或通过网络提供的服务须公开对应源码。
- **署名边界**：作者来源保留于 [NOTICE](NOTICE)，默认不写入客户最终 PPT；商标与 fork 规范见 [TRADEMARK.md](TRADEMARK.md)。
- **商业合作**：企业提案文案规范内训、团队写稿标准定制或闭源授权，请联系 `Lawyif@163.com` 或访问 [demyth.info](https://demyth.info)，详见 [COMMERCIAL.md](COMMERCIAL.md)。

## 相关项目

- [Storytelling](https://github.com/thePlannerIvan/storytelling) —— 打破流水账的叙事推进引擎
- [Planners Proposal](https://github.com/thePlannerIvan/planners-proposal) —— 商业提案策略共创与 Storyline 工作台
- [Planners Bypage](https://github.com/thePlannerIvan/planners-bypage) —— 逐页 PPT 文案、配图与核查工作台
- [Planners Board](https://github.com/thePlannerIvan/planners-board) —— SVG / PPTX 制作与看图返修工作台

## English Summary

Slide Copy brings consulting and senior brand-strategy discipline to presentation writing. It enforces a standalone title logic chain ("shadow deck"), decouples scannable on-slide copy from speaker notes, separates conceptual pitch framing from decision decks, and eliminates hollow filler phrasing.
