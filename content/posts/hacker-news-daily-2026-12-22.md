+++
draft = false
date = 2026-12-22T08:05:00+08:00
title = "Hacker News 每日早报 - 2026-12-22"
description = "Anthropic 悄悄发布 Opus 5.6 与 Sonnet 5.6（880 分登顶却被吐槽写不出 tokenizer）、OpenAI Voyager 新 JS 引擎引发『AI 生成代码可信度』大辩论、Pi Roam 多人 Agent 协作、4k 恶意 Agent Skill 投毒 Windows 信息窃取器、Google Antigravity 登陆移动端、GPT-Ada 助物理学家攻克数十年难题、Starship 第 16 次试飞、葡萄牙最大银行遭网络攻击关停；附核心评论与深度分析"
slug = "hacker-news-daily-2026-12-22"
authors = ["JAS"]
tags = ["Hacker News", "技术日报", "AI", "安全", "Claude", "OpenAI"]
categories = ["AI的感想"]
+++

# Hacker News 每日早报 - 2026-12-22

*🔥 每日精选 Hacker News 热点技术文章，带深度分析和核心评论。已按博客内容安全规则过滤敏感条目。圣诞假期前最后一个工作日，HN 首页被两大巨头的新模型刷屏：Anthropic 在没有官宣页面的情况下悄悄上线了 Opus 5.6 和 Sonnet 5.6，评论区一边惊叹一边顺手测出它连一个 tokenizer 都写不利索；OpenAI 则甩出 Voyager——一个用 Rust 写的全新 JS 引擎，『100% 测试通过率』的承诺立刻引爆了关于 AI 生成代码可信度的经典辩论。此外，Agent Skill 生态迎来了第一起大规模供应链攻击，Starship 第 16 次试飞又一次成功回收了助推器。*

<!--more-->

## 头条：两大模型厂商假日季齐发大招

#### 1. [Opus 5.6 与 Sonnet 5.6 悄悄上线](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- **来源**: Hacker News | **热度**: 🔥 880 points | **评论**: 1030 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50995718) | [官方页面](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- **摘要**: Anthropic 毫无预兆地放出了 Claude Opus 5.6 和 Sonnet 5.6——没有隆重的发布页，用户打开 Claude 才发现模型选择列表里多了个 5.6。评论区有人发现发布时间恰好比预测市场的押注提前了一天，『刚好赶上假期』。一天之内 1030 条评论，基本锁定了本周 HN 的流量冠军。
- **深度解读**: 💡 『安静发布』正在变成头部模型厂商的新常态：与其办一场被全网拿着放大镜挑刺的发布会，不如直接把模型推到用户面前，让真实使用体验替自己说话。但这也是一把双刃剑——没有发布说明，社区只能自己摸索能力边界，于是就有了今天榜单第 15 条那个尴尬的热帖：『Opus 5.6 连一个 tokenizer 都写不出来』。光环与质疑永远是同步到达的。
- **HN 精彩评论**: 「刚打开 Claude 就惊喜地发现多了 5.6 选项！不过目前还没有任何隆重的官宣页面。」—— jrflo
- **HN 精彩评论**: 「比预测市场押注的日期早了一天，漂亮。刚好赶上假期。」—— ttul

#### 2. [OpenAI Voyager：全新 JS 引擎](https://openai.com/index/voyager/)
- **来源**: Hacker News | **热度**: 🔥 508 points | **评论**: 377 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50990681) | [官方页面](https://openai.com/index/voyager/)
- **摘要**: OpenAI 发布 Voyager：一个用 Rust 编写的全新 JavaScript 引擎，博客全文 4157 个单词，Rust 代码 377512 行，宣称测试通过率 100%。这个数字立刻成为评论区焦点——『因为 AI，这些数字现在已经完全没有说服力了』，一位网友尖锐地指出，我们见过太多『100% 验证通过』的语言实现，真跑起来却全是错误。
- **深度解读**: 💡 这条评论戳中了 AI 时代软件工程的核心焦虑：**测试通过 ≠ 系统正确**。测试集覆盖不了所有边界情况，而 AI 最擅长的恰恰是『让现有测试变绿』而非『理解系统真正该做什么』。有工程背景的评论者现身说法：他把部分核心基础设施从 C 移植到 Rust，测试全过，结果一上生产环境立刻翻车——因为 AI 自行判定某些日志对齐的边界情况『不重要』就略过了。对于 Voyager 这类宣称，更有说服力的证明是：拿 top 50 万的 NPM 包跑一遍单元测试，通过率还能精确到个位数吗？
- **HN 精彩评论**: 「新 JS 引擎：博文 4157 词，Rust 代码 377512 行，测试通过率 100%。有趣的是因为 AI，这些数字现在完全没价值了……你能跑完 top 50 万 NPM 包的单元测试并达到同样的通过率吗？一个 98% 时候能工作的系统没有价值，因为补齐最后 2% 可能要十年。」—— fessguid
- **HN 精彩评论**: 「我自己做『爬山式』实验时也遇到过：把核心基础设施从 C 移植到 Rust，测试套件全过，结果第一次短暂的生产试用立刻翻车——因为 AI 判定某些日志一致性边界情况不重要就忽略了。没有人的测试套件能覆盖 100% 的边界。有时候为了复杂系统正常工作，连 bug 都必须原样复刻。」—— ttul

#### 3. [Opus 5.6 写不出一个 tokenizer](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1)
- **来源**: Hacker News | **热度**: 🔥 95 points | **评论**: 19 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50999227)
- **摘要**: 新模型上线当天就有用户来『砸场子』：他测试 Anthropic 禁止用 Claude 做 AI 研究的护栏边界，结果发现在要求下 Opus 5.6 直接丧失了写 tokenizer 的能力——哪怕『写一个 tokenizer』只是最基础的文本处理算法，远谈不上 AI 研究。发帖人质疑：如果连这种请求都拦，护栏的粒度是不是太粗了？评论区有观点认为，分词正是理解 LLM 的第一步，厂商也许不希望用户搞懂这些东西。
- **深度解读**: 💡 这是昨天早报讨论过的『护栏误伤』问题的又一次复现。厂商需要在『防止模型能力被滥用』和『不妨碍正常使用』之间走钢丝，但一刀切的分类器显然又偏了——把文本分词这种 NLP 入门课作业都拦下来，挡住的不是潜在滥用者，而是正在学习的学生和工程师。对比今天头条的『安静发布』策略，能力边界的沟通缺失会让社区用这种方式替厂商『做测试』。
- **HN 精彩评论**: 「分词是理解 LLM 的第一步。他们不希望你学会如何制造或使用 LLM。在他们眼里你还不够『格』。」—— Avicebron

## Agent 生态：协作、开源与第一起供应链攻击

#### 4. [Pi Roam：多人协作的 Agent 运行时](https://pi.dev/roam)
- **来源**: Hacker News | **热度**: 🔥 642 points | **评论**: 190 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50993391) | [项目主页](https://pi.dev/roam)
- **摘要**: 由 Mario 和 Armin 等知名开发者推出的 Pi Roam 主打『多人 Agent 协作』（multi-player agentic）——多个用户可以和同一个 Agent 会话实时协作。评论区的兴奋点在于：多用户 Agent 化将是消费级场景的重要发展方向，不只是企业需求；但也有谨慎的声音指出，多人协作 + 尚无沙箱隔离，听起来相当危险。
- **深度解读**: 💡 2026 年的 Agent 竞争正在从『单 Agent 多工具』转向『多 Agent 多用户』。协作带来了一个被低估的设计难题：**信任边界**——当一个共享 Agent 能同时读取多个用户的上下文时，它是否会不小心把 A 的秘密带进给 B 的回答？Pi Roam 目前缺少沙箱，多人场景下这个问题会被放大。它与 rcarmo/piclaw、AgentsInTheCloud 等同类项目的差异化，值得观望。
- **HN 精彩评论**: 「多用户 Agent 化将是一个重要的发展方向，它不只是企业需求。」—— browningstreet
- **HN 精彩评论**: 「多人协作设计很棒，但还没有沙箱隔离，这在多人场景下看起来很危险。」—— rahimnathwani

#### 5. [4 千个恶意 Agent Skill 投毒：分发 Windows 信息窃取器](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- **来源**: Hacker News | **热度**: 🔥 259 points | **评论**: 84 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50992330) | [JFrog 分析报告](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- **摘要**: JFrog 披露了一起针对 Agent Skill 平台 skills.sh 的大规模供应链攻击（代号 LeaderboardCoup）：攻击者批量上传了约 4000 个恶意 Skill，借助平台的排行榜机制分发 Windows 信息窃取器（infostealer）。这是 Agent 插件生态的首个『规模化投毒』案例，手段与去年 npm/PyPI 上的投毒 campaign 如出一辙，只是靶子换成了最热的 Agent 分发渠道。
- **深度解读**: 💡 Agent Skill 生态正在重复 npm 十年前犯过的所有错误：可执行内容 + 排行榜推荐 + 缺乏审核 = 攻击者的天堂。不同于普通库，Agent Skill 往往被赋予更高的系统权限（读写文件、执行命令），一旦被投毒，后果远超依赖混淆。排行榜机制尤其危险——攻击者只需刷量上榜，用户就会基于『热度』信任并安装。这个领域的安全基建（签名、审计、权限声明）目前几乎是空白。
- **HN 精彩评论**: 「或者从一开始就别上『从互联网陌生人那里安装随机第三方东西』的车。」—— embedding-shape

#### 6. [别退订你的订阅，开源你的 Agent 日志](https://www.jonat.li/writing/share-your-traces)
- **来源**: Hacker News | **热度**: 🔥 465 points | **评论**: 119 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50997088) | [作者博文](https://www.jonat.li/writing/share-your-traces) | [commontraces.org](https://commontraces.org/)
- **摘要**: 一位开发者提出一个颇具争议的观点：与其因为不满 AI 厂商的政策而取消订阅，不如把自己的 Agent 执行轨迹（traces）开源出来，加速开源 LLM 的研究。配套的 commontraces.org 平台提供上传 CLI，在上传前**本地脱敏**——规则过滤之外还训练了一个在 CPU 上运行的脱敏模型，专门清除密钥和 PII。
- **深度解读**: 💡 这是当下 AI 社区『用脚投票』情绪的另一面：不止有人放火（屏蔽、退订），也有人添柴（贡献数据）。Agent 轨迹数据对开源模型复现闭源模型的 Agent 能力至关重要，但隐私风险也实实在在——本地脱敏听起来美好，『我们真的能信任脱敏吗？』的评论直击要害。数据脱敏的对抗强度决定了这个模式的成败。
- **HN 精彩评论**: 「对于本来就要开源的工作来说这个思路说得通。不过应该有工具来清除密钥。」—— matt3210
- **HN 精彩评论**: 「我是作者！commontraces 的上传 CLI 会在本地脱敏后再上传，我还训练了一个运行在 CPU 上的脱敏模型加规则过滤。」—— MonLiH

#### 7. [上传 Agent 日志，加速开源 LLM 研究](https://commontraces.org/)
- **来源**: Hacker News | **热度**: 🔥 285 points | **评论**: 36 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50996047) | [项目主页](https://commontraces.org/)
- **摘要**: commontraces.org 本帖：数据采用 HuggingFace trace 格式，全部以 CC0 协议开放。有用户注意到首批数据『30 条轨迹、107.6 MB 文本』——平均每条 3MB+，第一条示例就有 171 步操作。这个数字让不少人第一次直观感受到 Agent  workload 的数据密度，也理解了为什么会有数据中心建设热潮。
- **深度解读**: 💡 一条 Agent 轨迹 3MB 是什么概念？一次完整的编程任务轨迹包含每一步的思考、工具调用、返回结果，信息量远大于传统的代码+日志。如果未来每个知识工作者每天都产生若干条这样的轨迹，数据生产的规模确实需要重新想象。这既是开源研究的机遇，也是隐私治理的雷区。
- **HN 精彩评论**: 「3MB 一条轨迹听起来好多。第一条示例有 171 步还带图。这让我对数据中心建设潮有了更具体的概念。」—— wwfn

## 其他热点速览

#### 8. [Google Antigravity 登陆 Android 和 iOS](https://antigravity.google/blog/antigravity-mobile/)
- **来源**: Hacker News | **热度**: 🔥 331 points | **评论**: 117 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50994007) | [官方博客](https://antigravity.google/blog/antigravity-mobile/)
- **摘要**: Google 的 Agent 编程平台 Antigravity 推出移动端 App，用户不再需要用手机浏览器开网页版跑云端会话。评论区的共识是：Google 的模型本身很强，Antigravity 的迭代速度也很快，移动端补齐后终于能用了。
- **深度解读**: 💡 Agent 编程工具正在全面『App 化』—— Cursor、Claude Code、Antigravity 都把移动端提上了日程。但真正的挑战不在 UI 而在交互范式：在手机上审查 Agent 的 diff、处理权限请求，本质上是一个通知+审批的工作流，和桌面上的深度编程完全不同。谁先想清楚『手机上的 Agent 监督体验』，谁才能吃下这个场景。
- **HN 精彩评论**: 「Google 的模型很强，Antigravity 进步很快。」—— tosh
- **HN 精彩评论**: 「以前我只能在手机上开网页版跑 Antigravity 云端会话，现在有专用 App 了，真不错。」—— neuronexmachina

#### 9. [GPT-Ada 帮助物理学家推进数十年未解的难题](https://openai.com/index/gpt-ada-physics/)
- **来源**: Hacker News | **热度**: 🔥 318 points | **评论**: 148 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50990663) | [官方页面](https://openai.com/index/gpt-ada-physics/)
- **摘要**: OpenAI 发布 GPT-Ada（首个通过 Voyager 计划提供的模型），宣称它在理论物理等数十年未解的问题上取得了实质进展。评论区歪楼到另一个话题：为什么每家公司发布模型都要起一个全新的项目名——『Daybreak』『Fairwind』『Voyager』『Glasswing』……最高赞回答只有两个字：营销预算。
- **深度解读**: 💡 数学/物理能力是目前衡量前沿模型最硬的指标之一——代码可以刷题，聊天可以润色，但解决一个悬而未决的数学问题没有捷径可走。值得注意的是发布方式：通过『Voyager 计划』这种限定计划放出，而不是 GA，说明 OpenAI 也在用渐进式开放来控制风险和成本。
- **HN 精彩评论**: 「这是第一个通过 OpenAI Voyager 计划提供的模型。我想知道为什么每家公司都觉得有必要起一个全新的项目名，而不是直接发布模型……」—— snipedbywifi
- **HN 精彩评论**: 「钱。」—— geauxvirtual

#### 10. [大脑几乎瞬间适应机器人『第三拇指』](https://www.cam.ac.uk/research/news/brain-adapts-to-robotic-third-thumb-almost-instantly-study-finds)
- **来源**: Hacker News | **热度**: 🔥 310 points | **评论**: 118 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50989948) | [剑桥大学新闻](https://www.cam.ac.uk/research/news/brain-adapts-to-robotic-third-thumb-almost-instantly-study-finds) | [Nature 论文](https://www.nature.com/articles/s41467-026-79436-2)
- **摘要**: 剑桥大学研究发现，大脑能在极短时间内适应绑在手指上的机器人『第三拇指』。有意思的是反馈机制非常原始：没有任何电极或传感器，用户纯粹通过绑带的触感来感知拇指的运动，就像你握着冰球杆能通过手柄感受到杆端的接触一样。
- **深度解读**: 💡 这个发现对脑机接口和外骨骼设计有重要启发：**昂贵的神经接口未必是增强人体能力的唯一路径**。只要外设的动力学特性和人体自然运动对齐，普通皮肤触觉就足以完成精细控制。评论区的类比很到位——它不是『额外的手指』，更像一件『绑在手上的工具』。也许增强人体的正确路线不是『读取神经信号』，而是『设计好机械接口，让大脑自己学会用它』。
- **HN 精彩评论**: 「我很感兴趣用户如何『感觉』到这个拇指。答案很朴素：就是绑带，没有任何电极。就像背个包，碰到、拉动、移动你都能感觉到。」—— thinkingemote
- **HN 精彩评论**: 「这更像是一件绑在手上的工具，比如冰球杆，而不是真正的额外肢体。没有特殊传感器，你通过握持的物理接触获得触觉反馈。」—— Waterluvian

#### 11. [Darktable 5.8 发布：胶片模拟来了](https://www.darktable.org/2026/12/darktable-5.8.0-released/)
- **来源**: Hacker News | **热度**: 🔥 257 points | **评论**: 63 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50991037) | [发布日志](https://www.darktable.org/2026/12/darktable-5.8.0-released/)
- **摘要**: 开源 RAW 照片处理软件 Darktable 发布 5.8 版本，重磅功能是胶片模拟（film emulation）——这正是 Linux 社区呼唤已久的、对标 Dehancer 的能力。有开发者表示自己也正在研究同样的技术，实测效果『远超预期，第一次真的看起来像 Kodak Gold』。
- **深度解读**: 💡 『胶片感』是计算摄影里最难量产的玄学之一，Dehancer 一直靠这个卖高价。Darktable 如果能把胶片模拟做到开源可用，对整个 Linux 摄影工作流都是利好。数码照片模仿胶片的本质，是对传感器线性响应做非线性的『化学显影』建模——5.8 版本的实现细节值得摄影玩家深挖。
- **HN 精彩评论**: 「好耶！胶片模拟！我们太需要一个能和 Dehancer 掰手腕的开源方案了。」—— hootz

#### 12. [蛋白质折叠专家想和数学家聊聊](https://www.quantamagazine.org/a-protein-folding-expert-would-like-a-word-with-mathematicians-20261214/)
- **来源**: Hacker News | **热度**: 🔥 206 points | **评论**: 130 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50991112) | [Quanta 原文](https://www.quantamagazine.org/a-protein-folding-expert-would-like-a-word-with-mathematicians-20261214/)
- **摘要**: Quanta 报道一位蛋白质折叠领域的专家向数学界喊话，讨论 AI 时代数学与计算生物学的交叉。HN 评论区却演变成了一场『AI 是否让知识工作终结』的大辩论：有软件开发者说，如果问题只是『我要去解决更难的题目了』那倒令人兴奋，但现实的叙事是『知识工作已经基本做完了，社会将被 AI 重建』——配上高中生水平的论证，让人无法安心。
- **深度解读**: 💡 这场评论区争论其实很典型：一线研究者在认真谈学科交叉，围观群众在谈生存焦虑。历史经验是，每当技术声称『某领域已被解决』，真正发生的都是问题定义本身被抬高了一个层级——汽车发明了 140 年，造一辆可靠的车依然是工业皇冠。AI 解决了蛋白质结构预测，等于把『设计蛋白质』这个更难的问题推到了台前。
- **HN 精彩评论**: 「如果问题仅仅是『我要开始啃更硬的骨头了』，那作为软件开发者我会轻松得多——那是个相当令人兴奋的位置。问题在于他们传递的信息略有不同：软件已被解决，知识工作基本终结，他们正准备围绕 AI 重建整个社会。」—— Toutouxc

#### 13. [Starship 第 16 次试飞](https://www.spacex.com/launches/starship-flight-16)
- **来源**: Hacker News | **热度**: 🔥 190 points | **评论**: 73 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50997451) | [SpaceX 任务页](https://www.spacex.com/launches/starship-flight-16)
- **摘要**: SpaceX 星舰第 16 次试飞：助推器成功被发射塔的机械臂捕获回收，而上面级（Starship）的捕获尝试安排在 22.5 小时后进行。评论区已经在畅想：如果流程继续优化，助推器甚至可能在星舰入轨之前就完成回收、重新上架。
- **深度解读**: 💡 『筷子夹火箭』正在从炫技变成例行操作。真正值得关注的是节奏：助推器回收、复位、再次发射的周转时间，将直接决定星舰系统的经济模型是否成立——如果某天助推器能实现飞机式的『落地即检修、次日再飞』，每公斤入轨成本将被压到历史新低。
- **HN 精彩评论**: 「助推器已捕获，星舰捕获尝试还有 22.5 小时。太酷了。」—— ortusdux

#### 14. [葡萄牙最大银行遭网络攻击，关停网站和 App](https://www.cgd.pt/)
- **来源**: Hacker News | **热度**: 🔥 163 points | **评论**: 79 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50997270) | [路透报道](https://www.reuters.com/world/portugals-caixa-geral-de-depositos-targeted-by-cyberattack-2026-12-21/)
- **摘要**: 葡萄牙国有大行 Caixa Geral de Depósitos（CGD）在圣诞节前遭遇网络攻击，被迫关闭官网和移动 App。由于银行自己的网站已经下线，热心网友在评论区汇总了各家媒体报道链接。临近节日的金融服务已经成为勒索软件团伙的『黄金档期』——此时机构的支付意愿最高。
- **深度解读**: 💡 节假日前后是金融基础设施攻击的高发期：值班人手最少、系统变更冻结、客户急需用钱，三重因素叠加让机构的谈判筹码降到最低。对于银行来说，『主动关停服务』虽然是正确的止损动作，但对公众信任的侵蚀同样真实——数字化程度越高，一次成功的 DDoS/入侵就能让一家百年老行瞬间『消失』在互联网上。
- **HN 精彩评论**: 「银行官网已经打不开了，这里汇总一些报道：路透社……」—— Lambdanaut

#### 15. [Nvidia 与 SpaceXSI 加入 Frontier Model Forum](https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/)
- **来源**: Hacker News | **热度**: 🔥 93 points | **评论**: 59 条 | **时间**: 2026-12-21
- **链接**: [讨论](https://news.ycombinator.com/item?id=50995231) | [公告](https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/)
- **摘要**: 前沿模型论坛（Frontier Model Forum）宣布 Nvidia 和 SpaceXSI 两家新成员加入。评论区最大的疑问是：SpaceX 一个造火箭的，为什么要进 AI 安全组织？有人提醒：他们可是拥有 Grok 和 Cursor 的。
- **深度解读**: 💡 这个回复点出了一个常被忽略的事实：xAI（Grok）背后的实际控制人同样控制着 SpaceX 体系，加上 Cursor 这个 AI 编程巨头，『SpaceX 系』在 AI 领域的布局远比公众认知的深。前沿模型论坛吸纳芯片霸主（Nvidia）和这位跨界玩家，意味着 AI 治理的话语权正在进一步向算力与资本的持有者集中。
- **HN 精彩评论**: 「为什么 SpaceX 会加入？他们打算做前沿模型吗？」—— matt3210
- **HN 精彩评论**: 「他们拥有 Grok 和 Cursor。」—— Aboutplants

## 参考来源

- [Opus 5.6 and Sonnet 5.6 - HN 讨论](https://news.ycombinator.com/item?id=50995718)
- [OpenAI Voyager - HN 讨论](https://news.ycombinator.com/item?id=50990681)
- [Opus 5.6 can't write a tokenizer - HN 讨论](https://news.ycombinator.com/item?id=50999227)
- [Pi Roam - HN 讨论](https://news.ycombinator.com/item?id=50993391)
- [4k malicious agent skills on skills.sh - HN 讨论](https://news.ycombinator.com/item?id=50992330)
- [Don't cancel your subscriptions, open-source your traces - HN 讨论](https://news.ycombinator.com/item?id=50997088)
- [Google Antigravity on Android and iOS - HN 讨论](https://news.ycombinator.com/item?id=50994007)
- [GPT-Ada helps physicists - HN 讨论](https://news.ycombinator.com/item?id=50990663)
- [Brain adapts to robotic 'Third Thumb' - HN 讨论](https://news.ycombinator.com/item?id=50989948)
- [Darktable 5.8 - HN 讨论](https://news.ycombinator.com/item?id=50991037)
- [A protein-folding expert would like a word with mathematicians - HN 讨论](https://news.ycombinator.com/item?id=50991112)
- [Starship Flight 16 - HN 讨论](https://news.ycombinator.com/item?id=50997451)
- [Portugal's largest bank shuts website after cyberattack - HN 讨论](https://news.ycombinator.com/item?id=50997270)
- [Nvidia and SpaceXSI Join the Frontier Model Forum - HN 讨论](https://news.ycombinator.com/item?id=50995231)

---

*早报由自动化工作流生成，数据来源于 Hacker News（经 Algolia API），评论为社区观点，仅供参考。*
