# <img src="assets/planners-desk.svg" width="32" height="32" alt="" /> Slide Copy

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-2563eb)](LICENSE)

**专治 AI 写 PPT 像写长文章、满屏大词却看不出结论——用咨询顾问 + 资深广告策略师的双重文案纪律，让每页 3 秒抓重点、所有标题连成一条逻辑链。**

> [Planner’s Desk](https://demyth.info/skills/) · 作者：阿祖不看 TVC（小红书同名）· [demyth.info](https://demyth.info) · [Lawyif@163.com](mailto:Lawyif@163.com)

---

<p align="center">
  <a href="https://demyth.info/skills/#slide-copy" title="在 Planner's Desk 展厅查看完整说明与安装">
    <img src="https://demyth.info/skills/media/slide-copy-preview-v4.webp" alt="Slide Copy 产品交互演示：拒绝散文 PPT，标题即判断" width="100%" />
  </a>
</p>

<p align="center">
  <em>拒绝散文 PPT，标题即判断：高密度可扫读上屏文案规范 · <a href="https://demyth.info/skills/#slide-copy">在 Planner's Desk 展厅查看完整说明与安装 ↗</a></em>
</p>

## 一句话看懂：它帮你做什么

让普通对话直接写 PPT 文案，十次有九次会出现：标题全是“现状分析 / 优化建议”这种无效标签、页面塞满提词器一样的完整段落、图片跟标题同义反复、以及满屏“赋能 / 闭环 / 抓手”的空洞大词。

**Slide Copy** 是一套轻量但极苛刻的**商业幻灯片原生文案规范**：

```text
散乱的汇报要点或长段 AI 草稿
  → 1. 空间替代语篇：把连续段落改造成层级、对照、表格与架构层，剔除连词胶水与自检元评论
  → 2. 抽离标题链（Ghost Deck）验证脊骨：每页只完成一次心智跃迁，连读标题即成立完整论证
  → 3. 三秒入口、按场景定纵深：有人讲时视听解耦，没人讲时用结构化层级自包含完整论据
  → 4. 多模态分工与动词因果：图文互补或对撞，用实体主语和动词直接咬合因果，远离生活口语与空洞大词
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

### 核心机制（五条高维原则）

- **空间替代语篇（Spatial Syntax）**：用层级、位置对照、表格与架构层替代连续段落与连词胶水，过程自检语不上屏。
- **一页一跃迁与标题链（Ghost Deck）**：每页只完成一次判断、反转或情绪定调，抽离正文连读主标题必须构成完整脊骨。
- **三秒入口，按场景定纵深**：所有页面都保留三秒认知入口；现场讲述走视听解耦（上屏文案 vs 口播备注），异步阅读走结构化自包含。
- **多模态分工**：画面、图表与文字互补或对撞，禁用同义反复，图表必带读图结论（Takeaway Callout），图注即微型广告。
- **动词裁决因果，语域精准落地**：实体主语 + 转化动词直指业务结果，同时守住「不掉生活口语、不悬空洞大词」双重底线。

### 目录结构

```text
slide-copy/
├── SKILL.md                   # 幻灯片文案五条核心原则与跨行业语域校准规范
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
- [Planners Proposal](https://github.com/thePlannerIvan/planners-proposal) —— 商业提案主线（Storyline）共创与审阅协议
- [Planners Bypage](https://github.com/thePlannerIvan/planners-bypage) —— PPT 逐页正文展开、示意图与事实核查协议
- [Planners Board](https://github.com/thePlannerIvan/planners-board) —— SVG / PPTX 制作与看图返修工作台

## English Summary

Slide Copy distills consulting and senior brand-strategy discipline into five first principles for presentation writing: spatial syntax over prose, a standalone Ghost Deck title spine, three-second glance entry with context-calibrated depth (live speaking vs. async reading), visual-verbal division of labor, and causal-verb register free of vernacular drift or hollow jargon.
