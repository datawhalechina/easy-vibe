# Ant Games / 蚂蚁游戏

> Free original browser games with no sign-up, no pay-to-win, and nothing to install — built with heavy AI assistance (Claude models).
> 无需注册、免安装、无氪金的原创网页游戏站点，借助 AI（Claude 模型）持续开发和维护。

- **Creator / 创作者**: Ant Games (`@newblockorg`)
- **Status / 当前进度**: In use & still improving — 已上线可玩，持续完善与新增游戏中（闭源项目，站点含广告）
- **Demo or repository / 演示或仓库（可选）**: [Ant Games (EN)](https://antgames.ai/) · [蚂蚁游戏 (中文)](https://antgames.ai/zh/) *(closed-source web games / 闭源网页游戏)*
- **AI tools / 使用的 AI 工具**: Claude models / Claude 系列模型

## The problem / 我想解决的问题

Many web game portals are filled with cloned re-skins, account walls, heavy installers, or pay-to-win monetization. I wanted to build an independent site of original, focused browser games that anyone can open and play immediately — in both English and Chinese — with zero sign-up and no pay-to-win mechanics (supported by site ads instead).

很多网页游戏站点充斥着换皮作品、强制登录、冗长下载或氪金数值陷阱。我希望做一个支持中英文的独立原创网页游戏站点：打开浏览器就能直接玩，无需注册、无需安装、没有 pay-to-win，仅依靠站点广告维持运转。

## What I built / 我做出了什么

[Ant Games](https://antgames.ai/) ([中文版](https://antgames.ai/zh/)) currently hosts four original browser games across different genres:

- **[WARSHIP WORKSHOP / 战舰工坊](https://antgames.ai/play/warship-workshop/)** ([中文](https://antgames.ai/zh/play/warship-workshop/)): Free 3D warship builder and space auto battler with 289 parts, 30 hulls, and a 1000-place ladder. / 免费 3D 战舰拼装与太空自动对战游戏，包含 289 种零件、30 种船体和 1000 名天梯排位。

  ![WARSHIP WORKSHOP — 3D warship builder and space auto battler](./images/warship-workshop.jpg)

- **[BRIDGE STRESS TEST / 桥梁压力测试](https://antgames.ai/play/bridge-stress-test/)** ([中文](https://antgames.ai/zh/play/bridge-stress-test/)): Free physics bridge-building simulation using timber, rope, iron, and steel, featuring stress colours, slow-motion break replays, 60 levels across 5 railway lines, plus a sandbox and level editor. / 免费物理造桥模拟游戏，支持木材、绳索、铁和钢四种材料，提供受力变色显示与慢动作断裂回放，含 5 条铁路线共 60 关以及沙盒和关卡编辑器。

  ![BRIDGE STRESS TEST — physics bridge-building simulation with stress colours](./images/bridge-stress-test.jpg)

- **[SCARECROW SMASHER / 流星锤打稻草人](https://antgames.ai/play/scarecrow-smasher/)** ([中文](https://antgames.ai/zh/play/scarecrow-smasher/)): Free arena brawler where you only move while your chained iron ball swings itself across 8 waves plus the Scarecrow King, with 26 cards and 10 nights. / 免费竞技场动作游戏，玩家只需控制移动，铁链流星锤自动挥舞迎战 8 波敌人与稻草人王，含 26 张卡牌和 10 个夜晚。

  ![SCARECROW SMASHER — arena brawler with swinging chained iron ball](./images/scarecrow-smasher.jpg)

- **[STAR AGAINST THE DARK / 孤星破暗](https://antgames.ai/play/star-against-the-dark/)** ([中文](https://antgames.ai/zh/play/star-against-the-dark/)): Free space survivor-like roguelite where orbiting worlds are your weapons, featuring alignment beams, 5 epochs & 5 bosses, daily run, and endless mode. / 免费太空幸存者类 Roguelite，以环绕星体作为武器并可触发连线光束，含 5 个纪元与 5 位 Boss、每日挑战与无尽模式。

  ![STAR AGAINST THE DARK — space survivor-like roguelite with orbiting worlds](./images/star-against-the-dark.jpg)

## How I built it / 我是怎么做的

All four games and the bilingual site were built with heavy AI assistance using Claude models — iterating across gameplay prototypes, physics/simulation tuning, UI polish, and bilingual (EN/ZH) localization.

A recurring challenge in AI-assisted browser game development is keeping simulation feel and visual clarity consistent as features grow (for example, making bridge joint stresses readable at a glance in *Bridge Stress Test*, or balancing 289 parts and 30 hulls in *Warship Workshop*). Breaking each game into focused gameplay loops, playtesting directly in the browser, and feeding concrete bug reports and balance notes back to Claude worked far better than trying to generate large systems in one prompt.

这 4 款游戏及中英文站点均借助 Claude 模型深度协作完成，覆盖玩法原型、物理与数值调优、界面打磨以及中英文双语本地化。在 AI 辅助做网页游戏的过程中，最大的挑战是随着内容变多保持手感与视觉可读性一致（例如让《桥梁压力测试》的受力颜色一目了然，或平衡《战舰工坊》289 个零件和 30 种船体）。拆解核心循环、在浏览器里逐项试玩，再把具体的复现步骤和数值问题反馈给 AI 迭代，比一次生成大段代码有效得多。

## What changed / 使用结果与收获

All four games are live and playable directly in the browser without sign-up or installation. Shipping four distinct genres reinforced that scoping tight, self-contained mechanics (like single-input movement in *Scarecrow Smasher* or orbiting planets in *Star Against the Dark*) makes AI-assisted iteration much faster and easier to verify.

目前 4 款游戏均已上线，打开浏览器即可免费试玩。连续完成 4 种不同品类的作品后，最大的收获是：把核心机制收敛得足够清晰（比如《流星锤打稻草人》的纯移动操作，或《孤星破暗》的轨道星体机制），能让与 AI 协作迭代和实机验收都高效很多。

## What's next / 接下来想做什么

- Continue tuning difficulty curves, balance, and browser compatibility across the four live games.
- Add more original browser games to the site while keeping the no-sign-up, no-pay-to-win rule.
- Feedback on gameplay balance, controls, and bilingual copy is very welcome!

- 继续优化现有 4 款游戏的难度曲线、数值平衡与不同浏览器兼容性。
- 在坚持“免注册、无氪金、即开即玩”的前提下，继续推出新的原创网页游戏。
- 欢迎各位提出玩法平衡、操控手感与中英文文案方面的建议！
