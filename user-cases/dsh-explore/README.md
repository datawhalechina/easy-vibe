# DSH Explore ｜ 玩过一关，才知道该让 AI 做什么

> 给想做第一个互动网页、却不知道怎么提需求的人。先玩一个例子，挑出你想改变的一个动作，再写下怎样才算做对。

- **Creator / 创作者**: [jasonjin-ai](https://github.com/jasonjin-ai) · Beacon AI Labs
- **Status / 当前进度**: 已在使用，持续完善
- **Demo or repository / 演示或仓库**: [网页版](https://dshapp.ai/?lang=zh&utm_source=github&utm_medium=case&utm_campaign=easy_vibe_gallery) · [DeepSeek Harness 插件](https://github.com/beacon-ai-labs/dsh-explore)
- **AI tools / 使用的 AI 工具**: Codex（浏览器验证、检查交互流程）

## The problem / 我想解决的问题

“帮我做个好玩的解谜网页。”如果 AI 反问第一关怎么玩，你会怎么答？

把问题换一下。桌上散着一堆金色碎片，墙上是一只还没拼好的燕子。**如果碎片全都粘在桌上，你会伸手去动什么？**

我想动灯。到这里，我已经知道第一关要画哪些东西、玩家要拖哪里，也知道过关时想看见什么。

## What I built / 我做出了什么

我们做了 DSH Explore，让人能在写第一句提示词之前先试试别人的作品。网页版能直接打开互动作品。用 DeepSeek Harness 时，可以在对话里找例子，在侧栏里试。遇到支持改编的作品，可以把想法带进一份附有作者和原作链接的提示词草稿，自己改完再发。

![DSH Explore 主页的作品入口和编辑精选](./images/gallery.jpg)

上面的谜题来自 tingfeng347 的[《光影雕塑馆》](https://dshapp.ai/w/5eed1215-fd8d-5346-a8da-8ef6d35fab22?lang=zh&utm_source=github&utm_medium=case&utm_campaign=easy_vibe_shadow)。点「在线预览」，试着转动碎片。下面是我们打开原作时的画面。固定碎片、改为移动灯光，是我们给自己出的练习题。

![光影雕塑馆里，右边的立体碎片在左边投出一只燕子](./images/shadow.webp)

## How I built it / 我是怎么做的

验证作品库时，我们碰到过一个很容易漏掉的问题。作品页打开了，标题和封面都在，浏览器里却还没有运行作品的内嵌页面。如果让 AI 检查“页面有没有打开”，到这里就可以交差了。

我们把任务拆开，让 Codex 用浏览器打开作品页，找到预览按钮，点进去，再检查内嵌页面和截图。先用《光影雕塑馆》看碎片和投影能否出现，再换同一位作者的[《一日陶坊》](https://dshapp.ai/w/5eed1215-17f5-5f0c-a7c1-4f59a795741f?lang=zh&utm_source=github&utm_medium=case&utm_campaign=easy_vibe_pottery)，看瓶身和调节控件有没有加载。截图能确认画面出现了，拖起来顺不顺手还得实际操作。

## What changed / 使用结果与收获

这次检查也改变了我写提示词的方法。写完一句想法，再补上“我会怎么试”。比如，可以把刚才的灯光练习写成这样。

> 做一个单屏解谜网页。用简单几何图形画三块固定的积木，只允许水平拖动一盏灯。灯移动时，三段影子逐渐接成一座桥。先给出一个肯定能通关的灯的位置，再设计起点。鼠标和手指都能操作，提供重试按钮。请自己画图，灵感来自 tingfeng347 的《光影雕塑馆》。

先约定三个检查步骤，就能判断 AI 交出来的第一版哪里要改。

| 试一下 | 预期看到什么 |
| --- | --- |
| 拖动积木，再拖灯 | 积木留在原地，只有拖灯时影子才移动 |
| 让桥面只差一点，再把灯移到约定的位置 | 有缺口时小车等待，接通时小车过桥一次 |
| 按重试，改用手指拖灯 | 小车和灯回到起点，手指也能完成同一关 |

这个表是练习的验收条件。我们已经做出来的是作品库和插件，桥和小车留给读者动手试。

## What's next / 接下来想做什么

下一步想把同样的方法用到 3D 场景。看看 Marko Vineli 的[《穿越螺旋星系》](https://dshapp.ai/w/5eed1215-3deb-5200-abf9-8b7c1d5eda3f?lang=zh&utm_source=github&utm_medium=case&utm_campaign=easy_vibe_galaxy)。假如要给第一次进入星系的人加一个“回家”按钮，你觉得它应该把镜头带回哪里？缩放和朝向要一并恢复吗？

![在 DeepSeek Harness 里体验 Marko Vineli 的螺旋星系](./images/galaxy.jpg)
