---
title: 见微知著：从和外甥用 AI 做游戏看未来的教育
description: AI 时代孩子真正需要学什么？
pubDate: 2026-11-27
status: 起
locale: zh
tags:
  - AI
  - 教育
seriesId: future-education
series: 教育
seriesOrder: 1
translationKey: studio/ai-games-future-education
cover: ../_assets/ai-games-future-education/cover.jpg
coverAlt: "深炭黑纸纹底色上，一个象牙白色的孩童剪影沿着石板路稳步向前，前方一道青绿色的无面剪影单膝俯身，正把下一块暖金色边缘的石板轻轻铺入黑暗之中"
draft: true
---

今年花了两个下午，我带着两个外甥（一个 9 岁，一个 7 岁），分别用 ChatGPT 和 Gemini 做了两款可以联机玩的游戏（在线合集：[Ethvan's Game](https://zenxhunger.github.io/ethvans-game/)）。整个过程像一扇小窗户，让我从一个很具体的切面，亲身感受到时代的巨变，以及随之而来的每个家庭的新课题。

事情要从今年年初说起。工作之余，我开始用 AI 做各种 side project——从 zenxhunger 个人网站起步，一路做到个人财务管理面板、德州扑克复盘工具，再到半自动化的内容创作工作流。从最初体验 Claude Code CLI，到各家陆续推出桌面端 Agent 工具，再到意识到不同模型各有长处，索性把 Grok、ChatGPT、Gemini 和 Claude 的订阅买了个全；临近年底赶上 Google 模型发布的小高潮，现在主力用的是 Antigravity 加 Neon。这个过程让我实实在在地尝到了创造的乐趣（把乐趣转化为生产力与收入的路还在走），也不知不觉把过去每周三次的德州扑克，换成了和 AI 一起学习、造东西——真心觉得，这是更好的消遣。

![2026 年 GitHub 年度贡献记录：2,403 次提交](../_assets/ai-games-future-education/github-contributions-2026.png "过去一年的 GitHub 提交记录：把每周三次德州扑克换成了和 AI 一起学习和创造|full|natural")

## 第一次：九月，把 *Among Us* 搬进客厅

九月去我姐家串门，我自然也把主机带了过去。两个外甥凑过来围观，我顺口问要不要一起做个游戏。他们开心地答应，马上问能不能做一个 *Among Us*。当然可以。当时正好赶上 GPT-6 刚发布，我刚买了 ChatGPT 订阅，正好拿来试试手。

大外甥已经会打字了。我建好项目目录，引导他自己把想法敲进输入框。这是我们的第一条 prompt：

> "Build a game: There is an imposter and everyone else needs to do their task and find out who the imposter is before the imposter kills everyone. Everyone else beside the imposter are called crewmates. There is a button and when someone presses the button, everyone gathers around the button to discuss who they think is the imposter. Also, when someone is killed, and someone finds their body, they report it and everyone gathers around the button to discuss. There are tasks everyone beside the imposter does. Their are two ways the imposter loses, one of them is if they find out who the imposter is. Another way is everyone finishes their tasks before the imposter kills everyone. Can you support multiplayer mode where players sharing the same monitor and keyboard?"

除了最后一句是因为当时只带了一套键鼠、由我提醒他补上之外，整段规则全是他自己定义的。那一刻我其实挺惊讶：一个 9 岁的孩子，对角色概念（crewmates / imposter）的把握、对游戏流程和胜负条件的逻辑梳理，已经非常清晰。我不太确定自己 9 岁时能不能做到这种程度的表达——这背后或许也有所谓「英文思维」或表达训练的影响，值得以后再深究。

当时 Codex 跑得还比较慢。等待的间隙，我顺势启发他们细化玩法，比如加上视野迷雾、击杀冷却时间。几分钟后，一个能直接上手玩的网页游戏真的跑了起来。一个念头，几分钟就变成能交互的作品——你能清楚感受到那种满满的正反馈。玩起来之后，问题也跟着冒出来了：多人同键盘按键冲突、移动有延迟，于是我们一轮一轮接着改。

游戏越做越像样，我们干脆想把他们爸妈也拉进来一起玩。为了让正反馈不断掉，后面联机部分我接手做了代笔，把单机版推进成了多人联机版，陆陆续续加了 11 个房间的迷宫地图、三种特殊身份和 30 秒投票倒计时。那天晚上，我们一家人散在房子的不同角落加入同一个房间，一边做任务一边提防杀手靠近，有人跑、有人追，屋子里笑声此起彼伏。

![第一次合作做的类 Among Us 游戏《Orbit》实机画面](../_assets/ai-games-future-education/orbit-gameplay.png "九月做的太空狼人杀《Orbit》：一个下午从单屏同键盘一路改成了支持多设备联机的迷宫版|full|natural")

## 第二次：感恩节，从手绘漫画长出来的 *Foodland*

感恩节再去我姐家，两个外甥提前就问：舅舅能不能把上次做游戏的「装备」带上？很妙的是，在他们的直觉里，帮忙做游戏的智能好像住在我带来的那个金属盒子里。

这一次大外甥递给我几页纸，上面是他手绘的漫画分镜，设定了一个健康食物与垃圾食品对战的星球，天然适合做成游戏。我顺势给哥俩分了工：大外甥当 PM，负责世界观故事线和玩法设计；小外甥当 QA，负责试玩找 bug。他们反问：「那你干什么？」我一时语塞。旁边爸爸接了一句：「舅舅是 Tech Lead。」我一乐：没错。

这次的编码工具从 Codex 换成了 Antigravity 加 Neon。大外甥已经轻车熟路，我帮他拍好手绘草图、导入文件夹，他自己敲下开场白：

> "Mr.Gemini. we are going to make a game called: Junk Food VS Healthy Stuff. Our game takes place in a planet called Foodland. The player gets to decide to be on the Junk Food side or the Healthy side. There is going to be a cutscene and is like this: If they pick the Healthy side, we will provide details later in what the characters and scenery looks like. We have provided character illustrations in the photos."

把大背景交代完，我建议先把细节留到后面几轮——看到第一版画面再提想法，灵感会多得多。Neon 确实又快又稳，没几个回合，一个支持单人剧情、双人合作和双人对抗的游戏就成型了。我当场给哥俩「升职」：PM Lead 和 QA Lead。后面每次叫弟弟 QA Lead，他咯咯笑个不停。

第二天他们继续迭代，没灵感时，不用我教，也知道直接问 Gemini 的建议，一口气加上了角色衣橱、金币系统、商店升级、跨设备账号——甚至发现金币太好赚时，主动要求调低赢局奖励，也明确否决了 AI 惯用的机甲套路（`"no carrot mech or soda mech"`）。更有意思的是大外甥对 AI 态度的微妙变化：从第一天客客气气的 `"Mr. Gemini"`，变成了第二天毫不客气的 `"please fix that right now"`。我哭笑不得地提醒他：「我们工程团队只有一个人。」

临走前，我告诉他们，以后想继续开发这个游戏，得申请自己的 GitHub 账号。两个孩子非常自然地接受了这个概念——于是就有了文章开头那个开源仓库，他们现在已经是正式的 collaborators。

![第二次合作做的原创漫画游戏《Foodland》实机画面](../_assets/ai-games-future-education/foodland-gameplay.png "感恩节从手绘漫画起步的《Junk Food VS Healthy Stuff》（Foodland）：两天迭代出三天剧情、联机、商店与跨设备账号|full|natural")

## 从这两次经历看未来的教育

### 1. 「想要」本身，正在变成最宝贵的品质

这两次经历里，我感受最强烈的一点是：**「想要」过去指的可能是某种欲望，但在未来可能是个人成长的一个基石。**

想要了解一个东西的工作原理，想要创造一个游戏世界，想要获得某种成就。在过去，一个孩子哪怕有做游戏的念头，从「想做」到「真能和家人一起玩上」之间，隔着几年枯燥的语法、工具和工程门槛，绝大多数人的热情在第一次正反馈到来之前就熄灭了。这让我想到过去很多孩子，其实不是不想学，只是运气不好没遇到能点燃热情的好老师；现在这道墙塌了一大半——只要你真的想，AI 就能帮你找到一条走得通的路。怕的是什么都不想要，没有任何东西能够将他点燃。

### 2. 精准定义问题：从「把题答对」到「把想法讲清楚」

把模糊念头拆解成清晰规则、边界条件与验收标准的能力，正在变成新时代的基础读写能力。随着 AI 对世界理解得越来越深入，它对模糊输入的理解力会越来越强，但它帮你自动补全的永远是人类世界里最常见、最符合套路的平均解。纵使你心中有万水千山，如果定义不出它们，就只能靠不断加否定限制（这里不应该这么做、那里不要这个效果）一点点试错，效率远远不如直接把脑中的世界清晰地描述出来。

关于这种能力如何培养，我有一个具体的观察：像《宝可梦》这种拥有完整世界观的作品其实非常宝贵。外甥对概念和机制的理解，跟他们喜欢宝可梦不无关系——宝可梦世界的运行规则里包含大量新概念（小火龙、妙蛙草、水箭龟）和新规则（在什么情况下会进化、属性之间如何互相克制）。当孩子能准确地向小伙伴解释宝可梦，向 AI 解释自己的游戏规则也就自然而然了。

### 3. 被完全打乱的学习路径，甚至包括认知的建立

传统的学习过程是顺序的，学完前置的计算机原理、编程语言、网络技术，才能开发自己的第一个应用；现在，与其说是不需要学习这些技术，不如说是学习顺序被彻底打乱了：先做出产品，等产品撞了墙，再回头补齐底层原理，去和 AI 一起把产品改好。我们在中年才掌握单人 + AI 杠杆，下一代直接提前 20 年，这个时间差的影响到底是什么？成年人和孩子在使用 AI 的时间点上有一个本质的状态差异：成年人已经完成了基础知识框架和世界观的建立，用 AI 更多的是创造；而孩子是在用 AI 搭建知识框架和世界观本身。

### 4. 长反馈肌肉与作品品质

AI 把创造反馈压缩到几分钟，和短视频缩短反馈有没有同构风险？会不会让孩子练不出忍受枯燥、跨过平台期的「长反馈肌肉」？不断创造、发布新功能确实爽，但这个快感是浅层的；如果把作品推给真实用户，长反馈会重新出现，而决定作品能否从「好玩的小玩具」走向「高质感好作品」的，恰恰是后面这段可能有些枯燥的长反馈过程。这其实也指明了家长在 AI 时代的一个具体角色：与其只做旁观者、不停夸「你好棒」，不如当孩子认真的第一位用户，鼓励的同时，提供真实的小用户反馈，帮助他们培养持续打磨同一个作品而不是天天开新坑的能力，陪着一起把 60 分的雏形磨到 85 分的作品。

### 5. 零手写代码背后的不安：留下的到底是什么？

孩子零手写代码做出一万行联机游戏，这个过程是有意义的，但是这个过程中孩子们除了一些成就感和乐趣，到底内化了什么？也许答案在于第一点，他们的「想要」被保护住了，会想要做的更多，做的过程中会碰壁，会学习如何解决问题，而这个过程一定会内化在他们体内，成为能力的一部分。

我很开心看到两个外甥脑子里有自己的世界，也能把想法毫无阻力、丝滑地交给 AI 去实现。这大概就是真正的 AI Native 吧。这篇算是这个教育系列的「起」——记下我第一次近距离看到下一代与 AI 共处时的兴奋与疑问。接下来关于 AI 时代什么才是好学校、孩子该怎么在真实反馈里成长，我会带着这些问题继续观察，慢慢写下去。

---

## 游戏源码与试玩

- 在线试玩合集：[Ethvan's Game（Orbit + Foodland）](https://zenxhunger.github.io/ethvans-game/)
- 开源仓库：[zenxhunger/ethvans-game](https://github.com/zenxhunger/ethvans-game)（两位外甥已是正式 Collaborator）
