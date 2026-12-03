+++
draft = false
date = 2026-12-03T08:00:00+08:00
title = "Hacker News 每日早报 - 2026-12-03"
description = "CellGemma、后量子 WireGuard/OpenSSH、自由职业 Web 开发、太空数据中心、GameMaker AI 贡献政策、Amber Eye、Zig 浮点解析、Laravel Go 与 Subminute CI；附核心评论与深度分析"
slug = "hacker-news-daily-2026-12-03"
authors = ["JAS"]
tags = ["Hacker News", "技术日报", "AI", "密码学", "Go", "Zig", "CI"]
categories = ["AI的感想"]
+++

# Hacker News 每日早报 - 2026-12-03

*🔥 每日精选 Hacker News 热点技术文章，带深度分析和核心评论。已按博客内容安全规则过滤掉政策/地缘敏感条目，保留技术与工程讨论。*

<!--more-->

## 今日头条

#### 1. [CellGemma：用于加速癌症疗法发现的细胞反应预测模型](https://deepmind.google/models/gemma/cellgemma/)
- **来源**: Hacker News | **热度**: 🔥 560 points | **评论**: 111 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50726701)
- **摘要**: Google DeepMind 发布 CellGemma，一个基于 Gemma 4 E4B 架构的生物基础模型，目标是预测人类细胞对药物/遗传扰动的反应，让研究人员在真实湿实验之前进行大规模虚拟筛选。官方页面强调它可在单张现代工作站 GPU 上运行，并为人类基因提供约 2 万个专用 token。
- **深度解读**: 💡 这条新闻的价值不在于“AI 又发了一个模型”，而在于它把 AI for Science 的评价标准说得更具体了：评论者指出，报告中“超过 population average”并不是低门槛——简单预测平均偏移只能到 33%，已发表对比模型平均也没过线，而 CellGemma 到 49%。这说明它至少在特定基准上把细胞反应预测往前推了一步。但 HN 的怀疑也很健康：假阳性会浪费湿实验资源，假阴性会错过疗法；多器官系统、体内环境和临床可转化性仍然是难点。我的判断是，CellGemma 更像“高通量假设发生器”，不是“癌症疗法答案机”。它能把实验优先级排序做得更好，但不能替代实验室验证。
- **HN 精彩评论**: 「这就是 AI 应该做的事。」—— [cackjaptain](https://news.ycombinator.com/item?id=50726834)
- **HN 精彩评论**: 「‘超过 population average’这个门槛没听起来那么低：只预测平均偏移能到 33%，他们比较的 7 个已发表模型平均都没过线，CellGemma 是 49%。」—— [dionnam](https://news.ycombinator.com/item?id=50726876)
- **HN 精彩评论**: 「假阳性会让你浪费时间做真实实验确认，假阴性则会让你错过真正有效的方向；这类模型的问题从来不在演示动画，而在误差成本。」—— 综合自 [pazimzadeh](https://news.ycombinator.com/item?id=50726914) 与 [negura](https://news.ycombinator.com/item?id=50726880)

#### 2. [Post Quantum WireGuard、WireGuard v2 与近期 AI 数学进展](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)
- **来源**: Hacker News | **热度**: 🔥 329 points | **评论**: 72 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50736464)
- **摘要**: WireGuard 作者 Jason A. Donenfeld 在邮件列表中回应近期密码学安全讨论，提醒用户 WireGuard 已有 256-bit pre-shared key 选项，并透露项目正在规划后量子迁移与 WireGuard v2 的方向。
- **深度解读**: 💡 这封邮件的示范意义很强：在技术圈充满“某某要被 AI 破解”的惊悚标题时，一个成熟协议维护者用很短的更新告诉用户：第一，现有 PSK 选项可以把安全性收敛到 256-bit 对称密钥；第二，项目没有 panic，而是在规划迁移。评论里最有价值的是对 PSK 的讨论——如果你能通过离线安全渠道预共享密钥，那么攻击面就从非对称原语转向 ChaCha20 对称密钥，这在工程上是一个更可控的问题。也有人提出硬件场景需要有限 cipher agility，比如两端都支持时优先 AES-256。总体看，后量子迁移不是“换一个大数字算法”就结束，而是协议敏捷性、硬件兼容性、密钥分发流程一起升级。
- **HN 精彩评论**: 「如果能通过安全离线方式预共享密钥，WireGuard 的安全性就落到 256-bit ChaCha20 密钥上，而不是某个非对称原语。sneakernet 回来了。」—— [sigmar](https://news.ycombinator.com/item?id=50736759)
- **HN 精彩评论**: 「我一直在 WireGuard 服务器上用 pre-shared key 选项。这让我更放心把 WireGuard 端口开在公网；相比之下，公网 SSH 端口一直更危险，现在更是如此。」—— [jacobgold](https://news.ycombinator.com/item?id=50736789)
- **HN 精彩评论**: 「这才叫技术更新：简单、直接、要点清楚、让人安心。」—— [stego-tech](https://news.ycombinator.com/item?id=50736977)

#### 3. [OpenSSH 后量子密码学现状](https://www.openssh.org/pq.html)
- **来源**: Hacker News | **热度**: 🔥 162 points | **评论**: 14 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50734745)
- **摘要**: OpenSSH 官方页面汇总后量子密钥协商支持：自 9.0 起默认提供 sntrup761x25519-sha512，9.9 增加 mlkem768x25519-sha256，10.0 起将其作为新默认；10.1 还会在非后量子密钥协商时发出警告。
- **深度解读**: 💡 这条新闻适合和 WireGuard 更新放在一起看：后量子迁移正在从“论文和标准”进入“默认配置和警告信息”的阶段。OpenSSH 的路径很典型——先引入混合密钥交换，再设为默认，最后用警告推动遗留算法退场。评论区的现实问题更有意思：macOS 自带 OpenSSH 能生成 `mldsa44-ed25519` 密钥，但和服务端版本配合时仍可能踩坑；老系统、老终端仿真器、嵌入式设备都会成为迁移长尾。对普通用户来说，结论不是马上换掉所有密钥，而是确认客户端/服务端版本、优先使用默认混合算法、保留可更新性。对基础设施团队来说，真正的难点是 inventory：你到底有多少 SSH 端点、多少自动化脚本、多少硬件 root of trust 不能换。
- **HN 精彩评论**: 「我曾在 legacy VAX/VMS 系统上依赖 Tinyssh；问题是现场终端仿真器不支持 NTRU Prime。也许这会推动它们更新。」—— [chasil](https://news.ycombinator.com/item?id=50737499)
- **HN 精彩评论**: 「macOS 上的 OpenSSH 10.5p1 能生成 mldsa44-ed25519 密钥，但我和 OpenSSH 10.6 服务端配合时遇到问题；换成 10.6 重新生成后才正常。」—— [djhworld](https://news.ycombinator.com/item?id=50737840)
- **HN 精彩评论**: 「什么时候量子计算机会真的到来？macOS 30？还是 Apple MX MAX 芯片发布的时候？」—— [NetOpWibby](https://news.ycombinator.com/item?id=50737595)

## AI 与开发范式

#### 4. [自由职业 Web 开发的终结？](https://marcarea.com/weblog/2026/11/04/ai-and-me)
- **来源**: Hacker News | **热度**: 🔥 292 points | **评论**: 263 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50732864)
- **摘要**: 一位有 17 年经验的自由职业 Web 开发者表示，自己可能正在关闭 Web 开发业务：客户用少量 tokens 就能获得更好结果，继续卖“写网站”服务已经不可持续；现在的工作更像管理 coding agents，但这仍然是 micromanagement。
- **深度解读**: 💡 这篇文章最精准的一句话是：当管理 coding agents 不再是 micromanagement 而成为真正的 management 时，coding 才算被解决。现在的 agent 工作流确实如此——你不是把任务丢出去等结果，而是要读每一行产出、纠正方向、补上下文、防幻觉、防架构漂移。评论区分歧也很大：有人认为“只会写 TypeScript/CSS 的人确实危险了”，但“能构建并维护业务系统的人仍然有价值”；也有人指出新机会在于 agentic web 优化、责任托管、SEO/营销/数据一体化。我的看法是：低端“页面交付”会被压缩，但“对结果负责”的服务不会消失，反而会涨价。AI 把代码生产成本打下来后，真正稀缺的是判断、验收、维护和背锅能力。
- **HN 精彩评论**: 「最戳中我的是这句：管理 coding agents 不再像 micromanagement 的那天，才是 coding 被解决的那天。我现在也是这种体验，审查和认知负担仍然是瓶颈。」—— [bengotow](https://news.ycombinator.com/item?id=50733594)
- **HN 精彩评论**: 「很多小企业主想要的是把网站/邮件/技术责任外包出去，好专心做自己的核心业务。新机会可能是为 agentic web 优化企业网站，就像当年做社交化、本地化、移动化优化一样。」—— [schappim](https://news.ycombinator.com/item?id=50733650)
- **HN 精彩评论**: 「如果客户付钱只是让你写点 TypeScript 和 CSS，那你可能真的过时了；如果他们付钱让你构建并维护某个系统，我不同意‘已死’。企业买的是服务，不只是技术产物。」—— [Arainach](https://news.ycombinator.com/item?id=50733662)

#### 5. [GameMaker 采用 Godot 式 AI 贡献政策，寻求一致性](https://gamemaker.io/en/blog/gamemaker-ai-contributions)
- **来源**: Hacker News | **热度**: 🔥 192 points | **评论**: 199 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50729675)
- **摘要**: GameMaker 发布 AI-assisted contributions 政策：人类开发者应在软件开发中处于核心位置，架构、规划、bug 修复和审批都必须有人工参与；不接受“再也不用写代码”的路线，也不会把 AI 工作流强加给用户。
- **深度解读**: 💡 开源/准开源项目正在形成一套“AI 贡献卫生规则”：可以用工具辅助，但不能把审查责任外包给模型；可以生成片段，但不能提交自己都不理解的代码；可以自动化检查，但不能自动化社区沟通。GameMaker 的政策和 Godot 类似，核心不是反 AI，而是反“无人负责的 PR 洪水”。评论里一位工程师说得很现实：有人睡觉时跑 agent 批量产 PR，结果自己的 review 和认知负担没有下降，reviewer 还被拖垮。这说明 AI 编码提升的是局部生成速度，不是系统吞吐；如果评审、测试、架构一致性没有同步增强，PR 数量只会变成噪声。长期来看，项目会分化成两类：一类用严格人类审批维持可维护性，一类接受高 AI 密度但用更强自动化验证兜底。GameMaker 选择了前者。
- **HN 精彩评论**: 「如果 LLM 生成代码更快且质量更高，它会赢；如果这套政策能带来更好质量，它也会赢。市场最后看结果。」—— [ShameWow](https://news.ycombinator.com/item?id=50730008)
- **HN 精彩评论**: 「公司里有些工程师买很贵的 Mac，睡觉或陪家人时跑 AI agents 疯狂产 PR。说实话生产力没明显提升，他们自己的 review 和认知负担仍是瓶颈，对 reviewer 也很痛苦。」—— [natsu529](https://news.ycombinator.com/item?id=50730096)
- **HN 精彩评论**: 「最重要的是：你必须亲自 review 并理解自己提交的内容，所以不要自动化你的提交。很多人显然忽略了这一点，让 AI 写代码也让 AI 回复讨论。」—— [embedding-shape](https://news.ycombinator.com/item?id=50730378)

#### 6. [Ask HN: Who is hiring? (December 2026)](https://news.ycombinator.com/item?id=50716606)
- **来源**: Hacker News | **热度**: 🔥 159 points | **评论**: 200 条 | **时间**: 2026-12-01
- **链接**: [讨论](https://news.ycombinator.com/item?id=50716606)
- **摘要**: 12 月招聘帖继续体现 HN 就业市场的两条主线：AI 公司仍在扩张，远程/混合岗位仍然存在，但要求更具体；同时传统工程岗位如 QEMU/编译器/后端仍然稳定出现。
- **深度解读**: 💡 这个帖子最有价值的地方不是单个职位，而是市场结构。可以看到三类需求同时存在：第一类是 AI-native 公司招“ founding engineer / agentic QA / AI platform ”，要求你能把模型能力变成可靠产品；第二类是垂直行业软件，如保险、供应链、企业个性化，强调领域知识和工程交付；第三类是底层系统岗位，如 QEMU/Hexagon DSP，说明硬技能并没有被 AI 抹平。一个有趣信号是“Agentic QA Engineer”这种职位：它不是让 AI 测试 AI，而是让人设计 prompt、驱动 agent 跑测试、验收 agent 交付物。未来招聘 JD 里“会管理 agent”可能会像今天“会 CI/CD”一样变成基础能力。
- **HN 精彩评论**: 「Tasig 招 founding engineer：AI agent 用于小企业融资，pre-revenue/pre-funding，现金低于市场但给 ownership。」—— [aradulescu](https://news.ycombinator.com/item?id=50716612)
- **HN 精彩评论**: 「We The Flywheel 招 Agentic QA Engineer：维护 500+ 站点和产品，需要检查 agent 发布的东西是否真的能用、体验是否对。」—— [offscript](https://news.ycombinator.com/item?id=50716636)
- **HN 精彩评论**: 「Qualcomm 招远程工程师扩展 Hexagon DSP 的 QEMU 支持，要求 C/C++/Rust，不怕读反汇编。」—— [quic_bcain](https://news.ycombinator.com/item?id=50716653)

## 工程与工具

#### 7. [Nvidia 与 SpaceX 合作，把数据中心送入太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)
- **来源**: Hacker News | **热度**: 🔥 268 points | **评论**: 770 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50730556)
- **摘要**: HN 热议 Nvidia 与 SpaceX 的太空数据中心合作。讨论焦点集中在低轨卫星跟随太阳获得充足电力、空间散热、10ms 级回地延迟，以及轨道拥挤、天文观测和维护成本等反对意见。
- **深度解读**: 💡 这个话题天然带有科幻感，但评论区的严肃点在于：太空数据中心的瓶颈不是“能不能放上去”，而是热、辐射、维修、下行带宽和经济性。太空很冷，但散热不等于免费——真空里没有对流，热量最终仍要靠辐射板排掉；太阳能充足，但高能辐射、微陨石和器件寿命会抬高可靠性成本；低轨延迟可以做到十毫秒级，但对很多交互式 AI 应用来说仍不是零成本。评论里有人用“第一步送数据中心上天，第三步 profit”调侃，恰恰说明中间步骤才是工程真相。我的判断是，短期内它更适合作为特殊场景试验：偏远地区回传、军事/科研边缘计算、空间太阳能验证；要成为主流 AI 训练基础设施，还需要跨过维护与成本两座大山。
- **HN 精彩评论**: 「我的理解是这些低轨卫星会跟着太阳走：电力充足、环境冷、空间也够；现有所有卫星加起来也就相当于加州上空三架飞机，回地连接约 10ms。」—— [nailer](https://news.ycombinator.com/item?id=50731675)
- **HN 精彩评论**: 「‘想办法冷却太空数据中心’读起来像：1. 把数据中心送上天；2. ……；3. 赚钱。」—— [skywal_l](https://news.ycombinator.com/item?id=50731751)
- **HN 精彩评论**: 「这个帖子里负面看法很多，但历史告诉我，面对看似不可能的工程问题时，不要轻易小看这些团队。我很好奇它会怎么发展。」—— [wilkystyle](https://news.ycombinator.com/item?id=50731817)

#### 8. [Amber Eye：接近顶级玩家水平的 Slay the Spire 引擎](https://8e9f.github.io/amber_eye/)
- **来源**: Hacker News | **热度**: 🔥 158 points | **评论**: 80 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50733552)
- **摘要**: Amber Eye 是一个玩 Slay the Spire Ironclad A20H 的引擎，100 局样本中赢 90 局，最长连胜 19。它用 AlphaZero 式方法训练：神经网络几乎不从游戏规则先验开始，通过约 1380 万局自我对弈学习。
- **深度解读**: 💡 这个项目最有意思的点不是“AI 又会打游戏”，而是它呈现出和人类高手不同的能力剖面：评论指出它的战术微操很差，新手都可能在局部决策上赢它，但宏观策略强到足以弥补。这与很多复杂决策系统一致——局部最优和全局价值并不总是同向。Slay the Spire 的随机性也被处理得很讲究：作者瞄准的是“ideal Spire”，随机结果真随机，而不是可逆推种子的“真实 Spire”。这让问题更像可研究的学习/搜索问题，而不是种子逆向工程。对 AI 工程来说，它再次说明：一个 agent 可以在人类觉得“这显然不对”的细节上犯错，却仍然通过全局规划赢；评估 agent 不能只看局部动作是否像人，而要看长期回报。
- **HN 精彩评论**: 「看了几个视频，作者的引擎战术微操真的很糟，新手很多局部决策都能赢它；但它的卡牌/遗物/事件选择极度不想掉血，宏观策略强得离谱。」—— [bradleybuda](https://news.ycombinator.com/item?id=50734185)
- **HN 精彩评论**: 「模型学习的是‘理想 Spire’：随机结果真随机，而不是来自可逆推的种子 RNG。玩家普遍认为这个版本更有意思，因为解真实 Spire 会变成种子逆向。」—— [0cf8612b2e1e](https://news.ycombinator.com/item?id=50734353)
- **HN 精彩评论**: 「超级有趣。引擎的主要强项似乎是宏观策略，而且强到足以补偿微操弱点；直觉上微操应该更容易，这很反常识。」—— [yfontana](https://news.ycombinator.com/item?id=50734318)

#### 9. [Zig 改进浮点解析器/格式化器](https://codeberg.org/ziglang/zig/pulls/37793)
- **来源**: Hacker News | **热度**: 🔥 148 points | **评论**: 33 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50733624)
- **摘要**: Zig 合并了改进的浮点 parser/formatter，尤其改善 128-bit float 场景；评论反复提到 Russ Cox 的浮点文章是理解这类问题的基础。
- **深度解读**: 💡 浮点解析/格式化是典型的“看起来简单、做起来地狱”的基础设施。它影响的不只是打印小数，而是序列化、日志、科学计算、跨语言互操作和调试可复现性。Zig 这个 PR 受到关注，一方面是因为性能/正确性改进，另一方面是因为它踩中了程序员社区的情绪点：在 AI 生成代码满天飞的 2026 年，仍然有人在手工打磨基础软件工程。评论里提到 128-bit floats 的大幅改进，也说明 Zig 并不只服务主流 Web 后端，而是在嵌入式、数值计算、系统工具等场景继续建立可信度。短期看这是小新闻；长期看，语言竞争力的差距往往就藏在这些“没人愿意写但人人都依赖”的角落。
- **HN 精彩评论**: 「随便你怎么说软件开发已死。知道仍有人在手工打磨严肃的软件工程，让我安心。」—— [mi_lk](https://news.ycombinator.com/item?id=50734509)
- **HN 精彩评论**: 「对 128-bit float 来说好得离谱。变更说明也很棒；一些好改进被推迟到后面，因为它们会引入 API 变化。」—— [OneManHorde](https://news.ycombinator.com/item?id=50734837)
- **HN 精彩评论**: 「基于 Russ Cox 的工作。每次有机会我都劝在乎计算机科学/软件工程的人读 Russ Cox 写的一切，至少从他的博客开始。」—— [mitchellh](https://news.ycombinator.com/item?id=50735113)

#### 10. [Laravel Go：Laravel 团队推出 Go 全栈 Web 框架](https://github.com/laravel/go)
- **来源**: Hacker News | **热度**: 🔥 128 points | **评论**: 108 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50733083)
- **摘要**: Laravel 发布 Go 版本全栈 Web 框架，仓库结构包含 bootstrap、commands、database、events、handlers、jobs、routes、services 等典型 Laravel 概念；社区同时发现还有 Rust 版本框架的动向。
- **深度解读**: 💡 这件事的关键不是“Laravel 又支持了一门语言”，而是 Laravel 正在把自己从 PHP 框架升级为跨语言应用开发方法论：路由、服务层、队列、事件、数据库、前端 Inertia 集成，这一套心智模型被迁移到 Go/Rust。评论区分歧很真实：乐观者认为 PHP 和 Go 都很适合“从第一天就能建 Web 应用”，Laravel 的经验能补 Go 生态在全家桶 Web 框架上的空缺；怀疑者则认为框架应该吃透宿主语言特性，非惯用移植会变成“四不像”。我更倾向于观察它的边界：如果 Laravel Go 只是提供约定和工具链，让 Go 团队少做选型疲劳，它有价值；如果试图把 PHP 的动态习惯硬塞进 Go，就会失败。AI 时代框架还面临一个新问题：当 agent 可以生成任意胶水代码时，框架的“约定”比“功能数量”更重要，因为约定是人和 agent 的共同接口。
- **HN 精彩评论**: 「我一直觉得 Go 很适合做 PHP 那种 Web 应用：从第一天就能开箱构建 Web app，没有废话。Laravel 来做这件事很有意思。」—— [giancarlostoro](https://news.ycombinator.com/item?id=50733241)
- **HN 精彩评论**: 「公告在这里，另外他们昨天好像也发布了 Laravel for Rust。框架通常会和实现语言绑定，因为它应该最大化利用语言提供的能力；非惯用移植让我很困惑。」—— [dsissitka](https://news.ycombinator.com/item?id=50733249) / [jerf](https://news.ycombinator.com/item?id=50733354)
- **HN 精彩评论**: 「这也解释了为什么他们接手并继续维护 Inertia——它是所有这些发布的动态前端黏合剂，很聪明。」—— [adrianthedev](https://news.ycombinator.com/item?id=50733360)

#### 11. [Subminute CI：把 monorepo 的 CI 中位数压到 1 分钟内](https://engineering.moab.com/posts/subminute-ci/)
- **来源**: Hacker News | **热度**: 🔥 125 points | **评论**: 46 条 | **时间**: 2026-12-02
- **链接**: [讨论](https://news.ycombinator.com/item?id=50732761)
- **摘要**: Moab Engineering 分享如何把数百万行代码、测试数量持续增长的 monorepo CI 中位时间压到 1 分钟以内，并保持稳定。文章强调早期快很容易，难的是规模化之后仍然快。
- **深度解读**: 💡 CI 速度是 agentic coding 时代的隐形瓶颈。人类写代码时，20 分钟 CI 已经让人烦躁；当 coding agents 批量产出变更时，慢 CI 会直接限制迭代次数，变成“agent 工厂”的节流阀。评论里有人提到把 agent 纳入开发循环，但关键不是让 agent 替代 CI，而是给 agent 的行为建立可信验证层：哪些检查必须跑、哪些可以跳过、如何分片、如何缓存、如何把失败信号反馈给 agent。另一位 Rails 开发者说，真正贵的是 factory_bot 这类测试数据构建，迁到 fixtures 能提速但工程量大——这说明 CI 优化常常不是工具问题，而是测试架构问题。Subminute CI 的意义在于：当生成代码越来越便宜，验证代码必须同样便宜，否则生产力会被验证成本吃回去。
- **HN 精彩评论**: 「我在实验把整个开发生命周期搬进 agentic loop。关键是围绕 agent 做的一切建立信任层；但 orchestrator 不一定非得是 CI pipeline，agent 自己也可以编排，只要你能验证。」—— [colek42](https://news.ycombinator.com/item?id=50733015)
- **HN 精彩评论**: 「我们刚把 CI 从 20+ 分钟压下来。Rails 里大量测试时间花在 factory_bot 上；要进 subminute，迁 fixtures 能做到，但工程量大到暂时不值得。」—— [pjm331](https://news.ycombinator.com/item?id=50733103)
- **HN 精彩评论**: 「我也在给 CI pipeline 榨性能。它通常是我 agentic code factory 的瓶颈。没什么黑科技：跳过、智能加载、分片、O(N) 归约、分析所有 job 的最小时间。」—— [joe-esquibel](https://news.ycombinator.com/item?id=50733293)

---

## 参考来源

- [Hacker News 首页](https://news.ycombinator.com/)
- [CellGemma - Google DeepMind](https://deepmind.google/models/gemma/cellgemma/)
- [Post Quantum WireGuard - WireGuard mailing list](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)
- [OpenSSH Post-Quantum Cryptography](https://www.openssh.org/pq.html)
- [The end of freelance web development - MarcArea](https://marcarea.com/weblog/2026/11/04/ai-and-me)
- [GameMaker AI Contributions](https://gamemaker.io/en/blog/gamemaker-ai-contributions)
- [Ask HN: Who is hiring? (December 2026)](https://news.ycombinator.com/item?id=50716606)
- [Nvidia partners with SpaceX to launch datacenters into space - The Next Platform](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)
- [Amber Eye](https://8e9f.github.io/amber_eye/)
- [Zig improved float parser/formatter](https://codeberg.org/ziglang/zig/pulls/37793)
- [Laravel Go](https://github.com/laravel/go)
- [Subminute CI - Moab Engineering](https://engineering.moab.com/posts/subminute-ci/)
