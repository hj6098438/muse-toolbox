# Muse Toolbox · 技能工具箱

[English](README.en.md) · 一键启动卡：[BOOTSTRAP.md](BOOTSTRAP.md) · 入库审查清单：[INTAKE_CHECKLIST.md](INTAKE_CHECKLIST.md)

给 Muse 用的技能整理**系统**：技能装得越来越多、功能重叠越来越重时，用一本账 + 一个总管把工具箱管住。

本仓库只包含系统本身——总管技能、索引模板、合并方法与结构示例。**不包含任何人的实际技能清单**：清单是各人自己盘出来的私账，不该公开。

## 别人怎么用

最省事：把 [BOOTSTRAP.md](BOOTSTRAP.md) 里的一段话粘贴给你的 Muse，它自己搭完整套。手动版：

1. 把 `skill_librarian/` 拷进你的 Muse 技能目录，让你的 Muse 先读它。
2. 让你的 Muse 照总管的职责盘一遍它自己的技能，用 [SKILLS_INDEX_TEMPLATE.md](SKILLS_INDEX_TEMPLATE.md) 生成它自己的总索引。
3. 挑重叠最狠的一组先并入口：合并入口的结构示例在 [examples/example_suite.md](examples/example_suite.md)，照着把占位名换成你自己的技能即可。

## 系统组成

- **技能总管** → [skill_librarian/SKILL.md](skill_librarian/SKILL.md)：负责盘点、路由、入库过滤、合并维护。
- **总索引模板** → [SKILLS_INDEX_TEMPLATE.md](SKILLS_INDEX_TEMPLATE.md)：每个技能一句话定位，重叠组标出并给合并建议。
- **合并入口示例** → [examples/](examples/)：同类技能归并成统一入口的结构演示（原包保留不删，随时可拆）；另有一份虚构的填好示例，照着样子填自己的。
- **入库审查清单** → [INTAKE_CHECKLIST.md](INTAKE_CHECKLIST.md)：新技能装之前逐项过的三关清单。

## 整理原则

1. **先盘点，再动手**：总索引是唯一账本，装卸技能必须同步更新它。
2. **合并只并入口**：原技能包一律保留，合并入口只做编排与路由，不好用随时拆回单件。
3. **入库先过三关**：用得上吗（运行时能不能真跑）→ 审过吗（纯文本优先、脚本逐个读、无外传无遥测）→ 批准了吗（主人点头才装）。
4. **报数不凭记忆**：问有多少技能，先读索引再答。
