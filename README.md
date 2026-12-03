# Muse Toolbox · 技能工具箱

给 Muse 用的技能整理系统：技能装得越来越多、功能重叠越来越重，这个仓库就是那张**随时点开能查的账本**——有哪些技能、每个干什么、重叠的怎么合并，一页看清。

## 别人怎么用

1. 把 `skill_librarian/` 拷进你的 Muse 技能目录，让你的 Muse 先读它。
2. 让你自己的 Muse 照总管的职责盘一遍它的技能，生成它自己的总索引（空白模板在 [SKILLS_INDEX_TEMPLATE.md](SKILLS_INDEX_TEMPLATE.md)，填好的真实示例在 [SKILLS_INDEX.md](SKILLS_INDEX.md)）。
3. 挑重叠最狠的一组先并入口——`suites/` 里是四个真实合并案例，照着改成你自己的分组就能用。

## 怎么看

- **全部技能清单** → [SKILLS_INDEX.md](SKILLS_INDEX.md)：44 个技能包、70+ 个在岗技能，按用途分组，每个一句话说明。
- **技能总管** → [skill_librarian/SKILL.md](skill_librarian/SKILL.md)：负责盘点、路由、入库过滤、合并维护的管家技能。
- **合并入口** → [suites/](suites/)：同类技能归并后的统一入口（原包保留不删，随时可拆）。

## 四个合并入口

| 入口 | 合并了什么 | 内部顺序 |
|---|---|---|
| xiaohongshu_precheck_suite | 小红书预检 4 件套 | 硬规则 → 语义风险 → 去 AI 味 → 计划一致性 |
| x_toolkit | X 五件套（读帖/抓帖/搜索/简报/洗稿） | 按输入类型路由 |
| media_writing_suite | 自媒体写作 6 件套 | 写法 / 配图 / 流程 三分 |
| video_pipeline | 视频 6 件套 | 策划 → 生产 → 修复 → 预检 |

## 整理原则

1. **先盘点，再动手**：总索引是唯一账本，装卸技能必须同步更新它。
2. **合并只并入口**：原技能包一律保留，合并入口只做编排与路由，不好用随时拆回单件。
3. **入库先过三关**：用得上吗（运行时能不能真跑）→ 审过吗（纯文本优先、脚本逐个读、无外传无遥测）→ 批准了吗（主人点头才装）。
4. **报数不凭记忆**：问有多少技能，先读索引再答。

## 技能分组速览

- **内容生产与洗稿**：x_wash_post、x_post_reader、x_post_fetch、x_brief、grok_x_search、copy_humanizer、baoyu_xhs_images、baoyu_content_tools、media_skills、self_media_workflow、xiaohongshu_ops、luobo_design、lieflat-less-ai-tone 等
- **发布前检查**：dbs_content_risk_check、workbuddy_xhs_precheck、yuwen_publish_precheck、douyin_rule_check、xiaohongshu_publish_final_check、guoshen_video_precheck
- **视频制作**：muse_video_skill、muse_video_prompt_skill、muse_animated_short_film、openmontage、smooth_stuttering_video
- **开发与代码**：superpowers（15 子技能）、defect_discovery、find_skills、scrapling、cobalt、agent_reach
- **搜索与信息**：horizon、last30days、media_crawler
- **羊毛与交易**：daily_deals_digest、freetoken_bots、binance-agentic-wallet
- **记忆与整理**：memory_curator、skill_librarian

完整版（含每个技能的用途和调用时机）见 [SKILLS_INDEX.md](SKILLS_INDEX.md)。
