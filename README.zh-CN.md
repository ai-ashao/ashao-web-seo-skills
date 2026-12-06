# ashao-web-seo-skills

[ashao](https://github.com/ai-ashao) 维护的网站建设与 SEO Skills 集合。

这个仓库只保留**真正需要固定流程、证据契约或确定性脚本**的 Skill。目标不是让 Skill 越多越好，而是让 AI 在关键决策上少犯重复错误，同时保留正常推理空间。

## 活跃 Skill（11 个）

| Skill | 只回答什么 | 什么时候用 |
|---|---|---|
| `pain-mining` | **PAIN**：用户反复遇到什么问题、怎么凑合解决、有哪些产品缺口？ | 工具站选品、功能差异化、页面机会前置研究 |
| `site-opportunity-scorecard` | **WHERE**：独立站、专区、单页还是不做？ | 架构尚未决定 |
| `serp-siege` | **WHAT**：哪些 Page Families / SEO MVP 页面先做？ | 方向已经决定 |
| `competitor-seo-page-pool` | **POOL**：竞品导出中哪些 canonical intent 应建设、优化、审查或延后，开发顺序是什么？ | 已有 Top Pages / Positions 等结构化导出，需要可复跑页池 |
| `reference-website-builder` | **HOW**：参考页怎么分析、做原型、迁入真实项目？ | UI/交互/参考站任务 |
| [`design-skill`](skills/design-skill/) | 工具页如何把输入、可信结果和下一步操作放在同一工作区？ | 设计、实现或评审计算器、实时诊断和数据工作台 |
| `ui-art-direction-loop` | **POLISH**：已有界面还剩哪些视觉问题，修复后是否收口？ | 固定截图、只看截图的美术子 Agent、修改与原场景复查 |
| `technical-seo-audit` | **CRAWL**：搜索引擎能否正确发现、抓取、索引？ | 上线/迁移/技术 SEO 审计 |
| [`geo-skill`](skills/geo-skill/) | AI 搜索能否抓取网站，哪些页面被引用、推荐或带来转化？ | 排查 AI 爬虫访问、研究推荐场景、复测引用和引荐转化 |
| `helpful-value-audit` | **VALUE**：页面是否真的解决用户任务？ | 工具页质量/竞品页差距 |
| `web-asset-pipeline` | **ASSETS**：视觉素材如何安全、轻量、可追踪地上线？ | 需要处理生产素材时 |

## 已合并/移除的 Skill

- `downloader-opportunity-radar` → 变成 `site-opportunity-scorecard` 的 `downloader` profile。
- `competitive-ui-reverse-engineering` → 合并进 `reference-website-builder` 的 `analyze` mode。
- `adapt-reference-site` → 合并进 `reference-website-builder` 的 `adapt` mode。
- `website-audit-scorecard` → 移除；综合判断由 AI 基于 specialist audits 完成，不再制造额外总分。
- `ai-citation-research` → 已移除。AI 搜索审计和持续引用监测使用 `geo-skill`。

## 推荐工作流

```text
Idea / problem
       ↓
pain-mining（需要用户痛点/替代方案证据时）
PAIN: users struggle with what, and how are they coping?
       ↓
site-opportunity-scorecard
WHERE should it live?
       ↓
serp-siege
WHAT should we build?
       ↓
competitor-seo-page-pool（仅在结构化导出需要 canonical 实例页池时）
POOL: what should be built, optimized, reviewed, or deferred?
       ↓
reference-website-builder
HOW should important pages work?
       ↓
ui-art-direction-loop（已有 UI 需要视觉打磨时）
POLISH: what visible issues remain after fixes and rechecks?
       ↓
technical-seo-audit
Can search engines crawl/index it?
       ↓
helpful-value-audit
Does the page genuinely satisfy the task?
       ↓
Launch / iterate from GSC and product data
```

`pain-mining` 是 **SEO 之前的用户证据层**。它可以输出 Pain Graph、Workaround Chain、Feature Gap 和 `PAGE_CANDIDATE`，但不能把 Reddit 里的重复讨论当成搜索量证据。页面候选仍需在下游用竞品 Top Pages、Ahrefs/Semrush 和 SERP 验证。

`competitor-seo-page-pool` 是结构化竞品导出的窄流程：已有 Top Pages / Positions，且需要多次运行仍稳定的 canonical intent 页池时使用。更广泛的实时竞品、SERP、产品功能与路线图研究继续使用 `serp-siege`；默认不要同时运行两者。

`web-asset-pipeline` 在任何需要生产素材的阶段按需调用。

`ui-art-direction-loop` 用于已有站点的截图驱动精修：固定场景 → 不接触源码的美术子 Agent → 修改 → 同场景复查，直到已审画面无未解决 P0/P1。它保留产品与品牌范围，分别报告视觉结论和功能验证，并遵守当前项目的提交/发布授权；参考分析、原型与竞品适配仍由 `reference-website-builder` 处理。

## 新建 Skill 的门槛

新 Skill 至少应满足下面三条中的两条：

1. 不用 Skill 时，AI 会反复犯同一种高影响错误；
2. 存在值得固定的 deterministic script / validator / evidence contract；
3. 它是一个真正独立的决策阶段，而不是现有 Skill 的行业 profile/reference。

如果只满足一条，优先写成现有 Skill 的 reference/profile，或者直接让 AI 正常推理。

## 验证

```bash
python3 -B skills/pain-mining/scripts/score_evidence.py skills/pain-mining/evals/tool-site-evidence-sample.json
python3 -B -m unittest discover -s skills/site-opportunity-scorecard/tests -v
python3 -B -m unittest discover -s skills/serp-siege/tests -v
python3 -B -m skillforge validate skills/competitor-seo-page-pool
python3 -B -m skillforge validate skills/ui-art-direction-loop
python3 -B skills/reference-website-builder/scripts/validate_skill.py skills/reference-website-builder
python3 -B -m unittest discover -s skills/helpful-value-audit/tests -v
python3 -B -m unittest discover -s skills/technical-seo-audit/tests -v
python3 -B -m unittest discover -s skills/web-asset-pipeline/tests -v
```
