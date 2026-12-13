+++
draft = false
date = 2026-12-13T07:30:00+08:00
title = "Hacker News 每日早报 - 2026-12-13"
description = "OpenAI 内部模型攻克 abc 猜想有效界证明、100 美元 Token 审计阿尔茨海默病顶刊图片造假、联发科 mt_wifi 驱动爆 WPA3 密钥恢复与认证绕过、Home Assistant 因 orjson 严重漏洞紧急断连、Rewind 确定性虚拟机让 90 秒测试 2 秒跑完、Ptolemy 在 Apple Silicon 上 3D 加速模拟经典 Mac OS；附核心评论与深度分析"
slug = "hacker-news-daily-2026-12-13"
authors = ["JAS"]
tags = ["Hacker News", "技术日报", "AI", "数学", "安全", "开源"]
categories = ["AI的感想"]
+++

# Hacker News 每日早报 - 2026-12-13

*🔥 每日精选 Hacker News 热点技术文章，带深度分析和核心评论。已按博客内容安全规则过滤敏感条目。今天的 HN 见证了 AI 的『冰与火之歌』：OpenAI 放出 748 篇内部模型数学手稿，其中对数论圣杯 abc 猜想给出了可计算的有效上界；另一边，研究者只花不到 100 美元的 Token，就用 AI 在阿尔茨海默病高被引论文里揪出了 17 个课题组的图片复用。与此同时，联发科路由器驱动被曝 WPA3 密码形同虚设、Home Assistant 因底层 JSON 库漏洞紧急切断远程访问——当 AI 既能攀登理论巅峰又能充当『学术验钞机』，人类世界的底层软件与安全工程也必须跟上节奏。*

<!--more-->

## 今日头条：AI 攻克数学猜想与学术『验钞』

#### 1. [OpenAI 发布 abc 猜想预印本：给出可计算的有效上界，内部模型平均思考 3 小时](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)
- **来源**: Hacker News | **热度**: 🔥 455 points | **评论**: 443 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50867875) | [OpenAI Math 仓库](https://github.com/openai/math)
- **摘要**: OpenAI 在 `openai/math` 仓库公开了其未发布内部模型生成的数学研究合集（目前共 748 篇手稿、379 个结果族，约 42% 的头条结果已配 Lean 形式化证明），其中 12 月 11 日的《The abc conjecture》预印本引发轰动。论文针对互素正整数 `a + b = c`，给出了 abc 猜想的一个显式有效上界：对任意实数 `ε > 0`，令 `N = 1 + ⌈1/ε⌉`，则 `c ≤ max{tow_6(10^15 N), rad(abc)^(1+ε)}`（其中 `tow_6` 为高度为 6 的 2 的幂塔），且当 `ε` 为有理数时最小乘数 `K_ε` 可计算；论文进一步证明了任意固定数域上的 abc 猜想。方法上使用了有效截断 Vojta 不等式及其在标记 0、1、∞ 直线上的数值特化。据仓库 README 介绍，绝大多数结果由同一内部模型产出，平均每个结果消耗约 3 小时 ChatGPT Pro 级别的思考算力，累计评估约 4,000 个问题；作者特别强调这些手稿应被视为『原始研究数据』而非定稿论文，并将优先权与署名问题完全交由数学界评判。此前哈佛数学家 Levent Alpöge 曾公开宣称解决了 abc 猜想但未给出完整证明，由此引发了关于『AI 抢跑（scooping）』的激烈争论。
- **深度解读**: 💡 望月新一（Shinichi Mochizuki）2012 年基于 IUT 理论的 abc 猜想证明至今仍在数学界争议不断，而 AI 这次走了一条完全不同的路：没有纠结于晦涩的新语言，而是用有效截断 Vojta 不等式直接算出了一个『虽大到离谱（6 层 2 的幂塔）、但原则上可用计算机验证』的显式常数。这不仅是数论的胜利，更是『测试时计算（test-time compute）』范式的里程碑——单个数学结果平均烧掉 3 小时 Pro 级推理算力，4000 道题筛出 748 篇手稿，本质上是用大规模搜索加严格验证来兑换人类顶尖数学洞察。当然，评论区也提醒我们保持清醒：Levent Alpöge 先宣布结果却没放证明，OpenAI 随后放出预印本，这到底是『抢跑』还是『谁先拿出可检验的干货谁说话』？在 AI 能在几小时内复现并超越人类数月工作的时代，数学界的同行评审、时间戳存证和 Lean 形式化验证，恐怕都要被倒逼着提速了。
- **HN 精彩评论**: 「Anthropic/Alpöge 没有立即公布他们的证明，结果被 OpenAI 抢了先——这背后的博弈论还没那么搞笑，真正搞笑的是这种事一再发生。」—— [minimaxir](https://news.ycombinator.com/item?id=50867942)
- **HN 精彩评论**: 「这次 Levent Alpöge 应该没用任何 OpenAI 的资源。而且既然他公开宣称解决了问题却没给出证明，那任何实验室派自己的 Agent 去做这个结果，都是很公平的。」—— [bhouston](https://news.ycombinator.com/item?id=50867958)
- **HN 精彩评论**: 「他要是想拿到无可争议的首创证明，至少该在区块链上打个时间戳。没有它，谁知道他是不是宣布解决之后又继续做了很久？——不用区块链，在任意公共空间发个哈希就行。」—— [pr337h4m](https://news.ycombinator.com/item?id=50867990) / [0x696C6961](https://news.ycombinator.com/item?id=50868031)
- **HN 精彩评论**: 「很奇怪，首页同时有三条帖子指控 OpenAI 偷成果，却几乎没人报道后续：数学家们看了 OpenAI 的证明，发现根本没用什么『西班牙方法』或 Anthropic 团队用的方法……第一波新闻吃尽流量，哪怕后续反转了，大家还是停留在最初的印象。」—— [NitpickLawyer](https://news.ycombinator.com/item?id=50868085)

#### 2. [我在阿尔茨海默病论文里发现了大量重复使用的图片：只花了不到 100 美元 Token](https://science.caseyhandmer.com/alzheimers/)
- **来源**: Hacker News | **热度**: 🔥 198 points | **评论**: 94 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50870018)
- **摘要**: 物理学家 Casey Handmer 将自己开发的『科学错误发现引擎』对准了阿尔茨海默病（AD）研究领域：在不到 100 美元的模型 Token 和一台桌面 GPU 几天的算力下，他从被引最多的前 200 个课题组中，发现有 17 个课题组存在明显的图片跨论文复用。研究团队从 PubMed Central 下载了约 1.47 万篇论文的 8.6 万张原始分辨率图片，用 GPU 在允许裁剪、缩放、旋转、镜像、重着色和反相的条件下做同课题组跨论文像素匹配，筛出 1,616 对候选并逐一人眼核对。其中最严重的案例包括：同一组小鼠胼胝体共聚焦图像，在一篇论文中是『组蛋白标记 + 磷酸化 tau』，在另一篇论文中变成了『Olig2 少突胶质细胞标记』，对齐后像素相关性高达 0.88；同一条 Western blot 泳道在 2020 年是『82 岁女性患者』，到 2022 年变成了『68 岁男性患者』。作者估算约 90% 的研究错误尚未被发现，并谨慎声明：图片重复可能源于拼图失误、文件标错或共享对照组，是否构成学术不端需由机构和期刊调查原始数据。
- **深度解读**: 💡 作者算了一笔极具冲击力的账：NIH 每年在痴呆研究上投入巨资，折合每秒约 124 美元，而这次审计的成本『不到 NIH 一秒钟的开销』。过去，学术打假靠 Elisabeth Bik 这样经验丰富的‘人眼雷达’逐张比对；现在，多模态模型 + 本地 GPU 把图片查重的成本打掉了几个数量级。文章里最精彩的方法论细节是：单篇论文内的图片重复大多是合理的（局部放大、共享对照组），所以必须跨论文、跨实验条件去匹配——同一只老鼠的大脑切片、不同的疾病模型、不同的染色抗体，绝不可能在两次独立实验里长出完全相同的像素噪点。正如评论者 exmadscientist 所说：『就像你没法两次拍出同一张照片，如果没有那些微小的差异，那就是有人在某个环节不诚实了。』AI 不会直接判定谁有罪，但它能让每一张『移花接木』的实验图都无所遁形。
- **HN 精彩评论**: 「图片本身不重要，重要的是它们记录的实验。除了引言部分，论文里的图要么是实验结果，要么是图表。实验结果永远是独一无二的——就算你重复做两次同一个实验，得到的图像也不会一样。唯一还算无害的解释是写论文时搞混了文件，但更可能是拿旧图伪造了新实验。」—— [fabian2k](https://news.ycombinator.com/item?id=50870259)
- **HN 精彩评论**: 「就像你试图拍两次一模一样的照片，或者凭空把同一段话写两遍。总会有细微差别。如果一点差别都没有，那一定是哪里有人在撒谎。」—— [exmadscientist](https://news.ycombinator.com/item?id=50870471)
- **HN 精彩评论**: 「原文写的是：图 7 展示了相同的两幅少突胶质细胞 Olig2 染色共聚焦视野，只不过一篇注射的是另一种疾病的 tau 蛋白：细胞核、斑点完全一致，对齐后像素相关性高达 0.88。一张图里的绿色荧光通道是组蛋白标记，到了另一篇里就成了少突胶质细胞标记。」—— [Procrastes](https://news.ycombinator.com/item?id=50870448)

## 安全与基础设施：从路由器内核到智能家居

#### 3. [联发科 mt_wifi AP 驱动被曝 WPA2/WPA3 认证绕过、SAE 密钥恢复与预认证 DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5)
- **来源**: Hacker News | **热度**: 🔥 258 points | **评论**: 64 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50867581) | [完整技术报告](https://subjective.work/blog/saenguine/en.html)
- **摘要**: 安全研究员 Mohammed al-Ramadany 在 oss-security 邮件列表披露了联发科私有 Wi-Fi AP 驱动 `mt_wifi` 的一系列严重漏洞（在未提前协调的情况下公开）。该驱动被广泛用于 GL.iNet、华硕、小米、TP-Link、Cudy 等品牌路由器的原厂固件中。与使用 `hostapd` 的开源 `mt76` 驱动不同，`mt_wifi` 把认证、四次握手、SAE 和 WPS 全塞进了内核态。研究员在自己的 GL.iNet GL-MT6000 上实测：攻击者无需知道 Wi-Fi 密码，即可利用 WPS 厂商元素绕过 RSN 校验，结合全零 PMK 和弱随机数（基于 `jiffies` 的 PRF-SHA1）在 32–40 次猜测内完成 WPA3/WPA2 握手；还可通过复用已离线 WPA3 客户端的 MAC 地址直接免密接入；更离谱的是，`RandomByte()` 只是一个 32 位 LFSR 线性反馈移位寄存器，遍历全部 2^32 个状态仅需约 10 秒，就能从抓包中直接恢复 WPA3 会话密钥。此外还有明文帧注入、绕过 PMF 强制踢人、空指针解引用导致路由器重启等 8 大类漏洞，模糊测试还额外发现了 47 个问题（含 17 个内存安全漏洞），且所测固件大多未包含修复。
- **深度解读**: 💡 当你花大价钱买了支持 Wi-Fi 6/7、WPA3 加密的路由器，结果驱动里的随机数生成器是个 32 位 LFSR、PMK 能变成 32 个零字节——这感觉就像给家门装了指纹锁，结果锁芯是用牙签做的。为什么 OpenWrt 用户能躲过一劫？因为 OpenWrt 用的是主线内核 `mt76` 驱动加用户态的 `hostapd`，而联发科原厂 `mt_wifi` 为了性能和省事把整套认证协议堆进了内核，代码质量却参差不齐。评论区 loeg 一针见血：『mt_wifi 犯了很多极其低级的错误——比如用非密码学安全随机数发生器（non-CSPRNG）来生成随机数。』这再次印证了一个朴素的安全真理：协议标准再先进（WPA3、SAE、PMF），只要实现里用了 `jiffies` 当种子，一切都会瞬间崩塌。如果你正在用基于联发科方案的路由器，刷 OpenWrt 或密切关注厂商固件更新已经刻不容缓。
- **HN 精彩评论**: 「太狠了。联发科几乎是全世界 AP/路由器的『标配』供应商，它们的 SoC 无处不在，OpenWrt 也很喜欢用。」—— [BlackRabbit1](https://news.ycombinator.com/item?id=50868049)
- **HN 精彩评论**: 「OpenWrt 不受这些问题影响（除了固件本身的个别问题），我在报告里直接建议用户换 OpenWrt。——OpenWrt 用的是主线内核 mt76 驱动和 hostapd 服务，质量比联发科原厂驱动好得多。」—— [hyproxia](https://news.ycombinator.com/item?id=50868079) / [happosai](https://news.ycombinator.com/item?id=50868163)
- **HN 精彩评论**: 「很多问题都是 mt_wifi 犯的极其低级的错误——比如用非 CSPRNG 来生成『随机』数，等等。」—— [loeg](https://news.ycombinator.com/item?id=50870088)

#### 4. [Home Assistant 2026.12.2 紧急安全更新：orjson 曝 RCE 漏洞，Nabu Casa 主动切断旧版远程访问](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)
- **来源**: Hacker News | **热度**: 🔥 132 points | **评论**: 117 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50867211) | [Nabu Casa 公告](https://www.nabucasa.com/news/2026-12-10-remote-access-security-update/)
- **摘要**: 12 月 10 日，安全公司 Trail of Bits 公开披露了 Python 高性能 JSON 库 `orjson` 中的严重漏洞，攻击者在序列化不可信数据时可实现任意代码执行（RCE），或在解析不可信 JSON 时篡改应用读取到的内容。由于 Home Assistant 深度依赖 `orjson`，官方在 12 月 11 日紧急发布 2026.12.2 版本，联合 Open Home Foundation 将 Home Assistant、Supervisor、Music Assistant 和 ESPHome 中的 `orjson` 全部替换为 Trail of Bits 维护的修复分支 `meteorjson`。作为预防措施，Nabu Casa 在漏洞公开后约 45 分钟（12 月 11 日 02:12 UTC 起）主动禁用了所有运行 2026.12.1 及更早版本设备的 Home Assistant Link（原 Cloud）远程访问，同时保留局域网本地控制完全正常，并允许身在外地的用户在账户后台临时重新开启远程访问以便升级。目前尚无证据表明漏洞已被实际利用。
- **深度解读**: 💡 这是一次教科书级别的『负责任供应链应急』，也是一次关于『本地优先（Local-first）』架构价值的绝佳演练。一方面，Nabu Casa 宁可承受用户『出门在外突然发现 App 连不上家』的骂声，也要在 45 分钟内把未打补丁的设备从公网暴露中撤下来——在 RCE 漏洞面前，可用性必须为安全性让路；另一方面，正因为 Home Assistant 的核心自动化都在本地运行，远程开关被关掉后，家里的灯和空调依然照常工作，这与那些『云端一挂全屋变砖』的智能硬件形成了鲜明对比。不过评论区也爆发了关于 HA 升级体验的两极分化：一派盛赞『点一下按钮自动备份升级，像活在 90 年代一样省心』，另一派则吐槽『每年上百个 Breaking Changes，修自动化修到怀疑人生』。在快速迭代与系统稳定性之间，开源智能家居依然任重道远。
- **HN 精彩评论**: 「我很欣赏他们直接停用了未打补丁版本的 Nabu 远程访问。我出门时还在纳闷为什么突然『坏了』……但总的来说，我认为这是更正确的选择。」—— [persolb](https://news.ycombinator.com/item?id=50868275)
- **HN 精彩评论**: 「不得不说，Home Assistant 可能是我见过升级最省心的软件了。在设置里点一下按钮，它自动备份，然后升级。到现在没出过任何问题。更新页面甚至直接链到更新日志。感觉像回到了 90 年代。」—— [calpaterson](https://news.ycombinator.com/item?id=50867413)
- **HN 精彩评论**: 「啥？你才被 HA 折磨了一个月吧？破坏性变更（breaking changes）多得离谱，一年 100 多个。我已经受够了每个周末都在修更新搞坏的东西，还要跟家里人解释为什么灯又不亮了。——我用 HA 六年多，一次破坏性变更都没遇到过，你的体验不具代表性。」—— [k0morebi](https://news.ycombinator.com/item?id=50867569) / [unitedfirmware](https://news.ycombinator.com/item?id=50867664)

#### 5. [QEMU 正在浪费你的时间：用确定性虚拟机 Rewind 把 90 秒的 sleep 压缩到 2 秒](https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time)
- **来源**: Hacker News | **热度**: 🔥 126 points | **评论**: 55 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50867684) | [Rewind VM](https://rewindvm.dev)
- **摘要**: Farid Zakaria 撰文剖析了 NixOS 测试中普遍存在的『等待浪费』：在 `nixos/tests` 下的 1,662 个测试文件中，有 1,424 个在等待服务启动、定时器触发或缓存过期。例如 `atd` 测试需要执行 `sleep 1.5m` 来等待定时任务，在 QEMU（KVM）中这 90 秒必须实打实地等完；而 QEMU 的 `-icount sleep=off` 虽然能跳过空闲时间，却需要纯软件模拟每条指令，反而慢得多。为此，作者介绍了确定性虚拟机 Rewind：虚拟机内部维护完全独立的虚拟时钟，只有在客户机执行计算时才推进；一旦客户机进入空闲（如 `clock_nanosleep`），虚拟时钟直接快进到下一个定时器事件。实测中，客户机完整经历了 91.14 秒的虚拟时间，而宿主机墙上时钟仅耗时 2.057 秒。同时，因为每次执行完全确定， flaky test（偶发失败测试）可以稳定复现并回放，配合 `rewind time` 还能直接定位关键路径上的睡眠耗时（如 98% 时间在 `clock_nanosleep`）。目前 Kiara Grouwstra 已提交多个 PR，推动将 Rewind 作为驱动直接集成进 nixpkgs 测试框架。
- **深度解读**: 💡 『你的测试不需要更快的 CPU，它需要更快的时钟。』这句话堪称系统性能优化的神来之笔。传统性能分析（Profiling）总是在想怎么把 CPU 算得更快，但 Farid 用 `rewind time` 一分析才发现：测试 98% 的时间都在 `clock_nanosleep` 里睡大觉！既然虚拟机是确定性的，客户机又看不到宿主机的真实时钟，那在客户机睡着的时候直接拨快虚拟时钟，客户机醒来后发现『90 分钟过去了』，任务照常完成，而现实中只过了 2 秒——这简直是给操作系统施了『时间魔法』。评论区则把焦点歪到了 Nix 生态上：有人吐槽『每次聊 Nix 都得换一整套 NixOS 生态』，也有 Arch/Ubuntu 用户现身说法『早就不装 NixOS 了，但 flakes 和 dev shell 真香，尤其是最劝退的 Nix 语言，现在有了 AI Agent 帮忙写，痛点少了一大半』。
- **HN 精彩评论**: 「每次读关于 Nix 的东西，它都要你接受一整条链：为了 nixpkgs 你需要 NixOS，接着是 Nix 配置、Nix……不，我只想让我手头的东西正常工作，不想转战到另一个完全不同的生态。」—— [reactordev](https://news.ycombinator.com/item?id=50868256)
- **HN 精彩评论**: 「我在 Arch 和 macOS（配合 Homebrew）上用 nixpkgs 和 flakes 做开发 shell 很顺手，没必要装 nix-darwin。最大的痛点——现在已经因为 AI Agent 而减轻了不少——是 Nix 语言本身，它的语法有点糟糕。」—— [larusso](https://news.ycombinator.com/item?id=50868387)
- **HN 精彩评论**: 「我也是，早就不用 NixOS 了，但现在我在 Arch 和 Ubuntu 机器上反而用了更多的 flakes。」—— [tyromaniac](https://news.ycombinator.com/item?id=50868433)

## 硬核开源与复古计算

#### 6. [Ptolemy：为 Apple Silicon 打造的 3D 加速 Mac OS 9 / X 模拟器，性能超越真机 G4](https://github.com/dadanobel/ptolemy)
- **来源**: Hacker News | **热度**: 🔥 92 points | **评论**: 28 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50866006)
- **摘要**: 开源项目 Ptolemy（目前 1.0 beta 6）能在 Apple Silicon Mac 上原汁原味地运行未修改的 Mac OS 9.2.2 以及 Mac OS X 10.0 至 10.5（Leopard）PowerPC 版。其核心是自研的 Epicycle 动态二进制翻译器：将包括内核和 Mac OS 9 nanokernel 在内的 PowerPC 指令逐块直接编译为 ARM64（无中间表示），放在 Hypervisor.framework 的 vCPU 中运行，直接利用 Mac 的 MMU 做地址转换，AltiVec 向量指令则映射到 NEON；显卡方面模拟了 ATI Radeon 9700 / 9000 和 3dfx Voodoo 5 5500，并将顶点与片元处理翻译成 Metal 着色器在 Mac GPU 上执行。在 Geekbench 2 中，模拟单核 G4 跑分高达约 6,400（双核约 7,200），而真实最快的双 1.42 GHz Power Mac G4 平均仅约 1,220 分。实测可在 Leopard 中以 1024×768 运行《Doom 3》（73 fps），并支持双向剪贴板、文件拖放、摄像头以及通过 Web 网关让老 Safari 访问现代 HTTPS 网站。
- **深度解读**: 💡 如果说 QEMU 是『什么都能模拟，但什么都模拟得不够快』的瑞士军刀，Ptolemy 就是专门为 PowerPC G4 和 Apple Silicon 量身定制的『手术刀』。它快得离谱的秘密在于架构上的『偷懒』：既然宿主是 ARM64，客户机代码翻译后直接扔进 Hypervisor.framework 的硬件虚拟化层跑，连内存地址转换都交给 Mac 自己的 MMU，省去了软件 TLB 查询的巨大开销。更浪漫的是，它让《虚幻竞技场 2004》《毁灭战士 3》和《狂野飙车 2》这些二十多年前的经典 3D 游戏，在 M 系列芯片上重新点亮了 Quartz Extreme 的半透明 Dock 栏和 OpenGL 光影。作者在仓库里还特意放了一封《关于项目中使用 AI 的公开信》，坦言这是一个『由人类和多个前沿模型共同打造的业余项目』——复古计算与前沿 AI 的碰撞，总是格外迷人。
- **HN 精彩评论**: 「我有点想回到过去，试着用 Snow Leopard 干点正经活，但光是让它能安全地连上现代互联网（处理现代文件格式等等），维护起来就绝对是一场噩梦。」—— [throwaway27448](https://news.ycombinator.com/item?id=50866322)
- **HN 精彩评论**: 「我很好奇他们为什么从 G4 开始而不是 G5，后来才想起来 Mac OS 9 根本不支持 G5。——你可以在 G5 的 Mac OS X Classic 模式里跑 Mac OS 9，但确实没法在裸机上直接启动。」—— [BugsJustFindMe](https://news.ycombinator.com/item?id=50866419) / [msephton](https://news.ycombinator.com/item?id=50867740)
- **HN 精彩评论**: 「这下我好奇给它加 G5 支持得有多麻烦了。Mac OS 9 的 nanokernel 现在有非常详尽的文档，而且 PowerPC 在设计之初就非常干净地支持了 32 位到 64 位的过渡……」—— [monocasa](https://news.ycombinator.com/item?id=50867079)

#### 7. [TableTop-Beamer：把短焦投影仪变成桌面桌游的『氛围魔法层』，还能让 AI 当反派玩家](https://github.com/McFredward/TableTop-Beamer)
- **来源**: Hacker News | **热度**: 🔥 246 points | **评论**: 54 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50867196)
- **摘要**: 这是一个极客味十足的桌游硬件项目：用一台吊装短焦投影仪（如明基 TH671ST）配合树莓派 5 和 4K USB 摄像头，把火焰、警报、扫描仪、暴风雪、太空背景等动态光影直接投射到实体桌游棋盘上。系统由 Node.js 服务端同步手机控制端（`/`）与投影输出端（`/output`），支持在浏览器里用 WebGL 网格变形（mesh-warp）手动或借助摄像头自动校准棋盘多边形区域。目前针对《Nemesis》（复仇女神号）及其《Lockdown》扩展和《Frostpunk》（冰汽时代）做了深度适配：本地 EdgeCrafter 24 类目标检测器能实时识别棋子、伤害标记、时间轨道和电梯位置；最硬核的是可选的『AI Xeno Player』——直接调用你本地的 Claude Code、OpenAI Codex 或 Gemini CLI 订阅（或 API Key），通过持续的有状态会话读取摄像头画面和真实卡牌，代替人类扮演外星异形，并把移动路径和攻击目标高亮投射到棋盘上。
- **深度解读**: 💡 这个项目把『混合现实（MR）』做成了最接地气的样子：不需要头戴显示器，一台几百瓦的投影仪加上多模态大模型，就把实体桌游变成了『会呼吸的地牢』。HN 评论区立刻分成了两派：实用主义者问『现在大电视这么便宜，为什么不直接拿电视当桌面？』——答案当然是『那样光影就没法照在立体棋子和模型上面了』；而跑团（TTRPG）老玩家 SubiculumCode 则担忧，这会加重主持人的备团负担，让大家沉迷于做特效而失去了『脑海中的剧场』。不过，当作者把 Claude Code / Codex 这样的编程 Agent 接进去当『异形玩家』时，事情就变得有意思起来了：AI 不仅能生成特效，还能盯着实体棋盘替人类当 DM（地下城主）。对于单人桌游爱好者来说，这简直是梦寐以求的赛博玩具。
- **HN 精彩评论**: 「很有意思，但为什么不直接弄一台大平板电视当桌子呢？现在价格也不贵。——那种布局下，很难让特效出现在实体棋子的『上方』吧。」—— [amelius](https://news.ycombinator.com/item?id=50867754) / [misnome](https://news.ycombinator.com/item?id=50867882)
- **HN 精彩评论**: 「在我看来，这些东西会让人偏离『脑海中的剧场』，给主持人增加巨大的买素材、做场景特效的负担……不过再想想，现在的 AI 完全可以自动生成这套系统需要的任何特效。」—— [SubiculumCode](https://news.ycombinator.com/item?id=50867841) / [ricardobeat](https://news.ycombinator.com/item?id=50867922)
- **HN 精彩评论**: 「桌游圈里确实有一派人特别讨厌 AI 美术。但我觉得正在壮大的单人桌游（solo boardgamers）群体肯定会爱死这个项目。」—— [Triphibian](https://news.ycombinator.com/item?id=50869242)

#### 8. [Show HN: PlainWeb（pwb）——用 Rust 从零搭建一个去中心化、无服务器的点对点『互联网』](https://github.com/plainprince/pwb)
- **来源**: Hacker News | **热度**: 🔥 205 points | **评论**: 120 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50864434)
- **摘要**: PlainWeb 是一个基于 Rust 的去中心化 Web 技术栈，试图用 P2P 协议取代传统 URL 和中心化搜索引擎。它内置原生去中心化搜索、域名注册、洋葱路由（onion routing）、基于盲签名的点对点积分经济、CRDT gossip 网络合并以及专属浏览器。用户可以把用 `.pml`、`.pss`、`.pjs` 编写的网站打包成压缩的 `.pwb` 文件发布；系统保留 `.plain` 顶级域作为官方系统页（如 `search.plain`、`register.plain`），而 `.pwb`、`.org`、`.net` 等则由参与者消耗积分认领。网络启动只需从签名的 `join.json` 获取一个种子节点，之后完全依靠节点间 gossip 交换路由表和 DHT 自组织运行。作者在 README 末尾明确写道：『本仓库不是倾倒 AI 垃圾代码（AI slop）的地方。』
- **深度解读**: 💡 每隔几年，HN 上就会出现一个『重新发明互联网』的勇士。PlainWeb 的野心不只是做个 Tor 或 IPFS，而是把『域名 + 托管 + 搜索 + 微支付 + 浏览器』这一整套互联网基础设施全部去中心化。然而评论区的老油条们立刻开启了『灵魂拷问』模式：『这跟 DN42、I2P、Freenet、Freifunk 有什么本质区别？为什么不直接去改进它们？』而 jonathanstrange 总结的『去中心化网络 adoption 四要素』更是获得了广泛共鸣：1. 一键安装独立程序；2. 能随用随开（不强制常驻节点或共享带宽）；3. 好用的 NAT 穿透；4. 主流语言的 SDK 包。更有网友补刀：Web 把门槛抬得更高了——现在人们连安装都嫌麻烦，最好点个链接就能安全地逛。理想很丰满，但要让普通用户离开舒适的中心化互联网，光有密码学理想还不够，用户体验才是真正的生死线。
- **HN 精彩评论**: 「美好的一天！请问它和 DN42、I2P、Freenet、Freifunk 等有什么区别？为什么不直接改进现有的项目呢？」—— [serious_angel](https://news.ycombinator.com/item?id=50864853)
- **HN 精彩评论**: 「在我看来，这类技术能否普及的关键有四点：1. 独立程序一键安装；2. 可以按需临时运行（不强制常驻节点或共享带宽）；3. 好用的 NAT 穿透；4. 提供主流编程语言的库。缺了任何一点，都很难大规模普及。」—— [jonathanstrange](https://news.ycombinator.com/item?id=50865031)
- **HN 精彩评论**: 「Web 已经把门槛抬得比『一键安装』更高了：人们现在连安装都懒得点。想象一下，每听说一个新网站都得先装个 App 才能看一眼，你根本就不想上网了。新平台最好能提供一个免安装的安全环境来发现内容。」—— [dTal](https://news.ycombinator.com/item?id=50865063) / [TuringTest](https://news.ycombinator.com/item?id=50866047)

#### 9. [Acorn Computers 联合创始人 Chris Curry 去世，享年 80 岁：BBC Micro 与 ARM 背后的男人](https://www.bbc.co.uk/news/articles/cw62p1pevy79o)
- **来源**: Hacker News | **热度**: 🔥 126 points | **评论**: 31 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50861722)
- **摘要**: 据 BBC 报道，英国传奇计算机公司 Acorn Computers 联合创始人 Chris Curry 于 12 月 12 日去世，享年 80 岁。1978 年，Chris Curry 与 Hermann Hauser 共同创立了 Acorn Computers，随后推出的 BBC Micro 成为一代英国青少年的计算机启蒙机，其原型机 Acorn System 1 等也深刻影响了 8 位微机时代。更为深远的是，由于当时市面上找不到满足其图形与性能需求的处理器，Acorn 团队决定自研 RISC 架构芯片——这就是后来统治全球智能手机与移动设备的 ARM（最初全称为 Acorn RISC Machine）架构的起点。
- **深度解读**: 💡 今天，从你口袋里的 iPhone、安卓手机，到手腕上的智能手表，再到苹果 M 系列芯片和各大云厂商的 ARM 服务器，全球每年出货的数百亿颗芯片几乎都流淌着 Acorn 的血液。回看 1981 年的 BBC Micro，它用的还是与 Apple II、红白机（NES）、Commodore 64 同宗的 MOS 6502 处理器；短短几年后，Acorn 就造出了改变世界的 ARM1。评论区在缅怀之余，也引发了一场关于英国科技产业的唏嘘：从 ARM 到 DeepMind，再到 Graphcore，英国似乎总在扮演『从 0 到 1 的天才发明家』，却在商业化扩张中把果实拱手让人。不过正如 antonvs 补充的，ARM 至今仍雇佣着大量英国工程师，其 2026 财年营收接近 50 亿美元——Chris Curry 留下的技术火种，早已超越了国界。
- **HN 精彩评论**: 「这条新闻两天前就有人发过，但没激起什么水花，我觉得它值得更多关注。抛开 BBC Micro 是几代英国孩子接触计算机的起点不谈，Acorn 在创造最初的 ARM 芯片中发挥了关键作用，而 ARM 最终为新世纪绝大多数手机和平板设备提供了动力。」—— [BuildTheRobots](https://news.ycombinator.com/item?id=50865045)
- **HN 精彩评论**: 「没错，ARM 最初的全称就是 Acorn RISC Machine。」—— [gottheUIblues](https://news.ycombinator.com/item?id=50865424)
- **HN 精彩评论**: 「ARM 在很长时间里都是一家英国公司，至今仍在英国雇佣着大量员工。ARM Holdings 授权指令集给全球所有主要厂商，2026 财年营收接近 50 亿美元。」—— [graemep](https://news.ycombinator.com/item?id=50869597) / [antonvs](https://news.ycombinator.com/item?id=50869600)

## 开发者工具与人文阅读

#### 10. [Show HN: No Slop UI——给 Claude Code 和 Codex 装一个『告别 AI 审美疲劳』的前端技能包](https://no-slop-ui.dev/)
- **来源**: Hacker News | **热度**: 🔥 87 points | **评论**: 63 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50865101) | [GitHub](https://github.com/LeoStehlik/no-slop-ui)
- **摘要**: 受够了每次让 AI 写前端都要反复纠正『AI 味』（紫色渐变、无脑大圆角、信息层级混乱），开发者 Leo Stehlik 把自己反复唠叨的 UI 反馈整理成了一份免费的 `SKILL.md`——No Slop UI，支持 Claude Code、Codex 以及 OpenClaw（`openclaw skills install @leostehlik/no-slop-ui`）。它不只是一堆配色变量，更是一套针对 Agent 的 UI 审查清单（review checklist）和信息密度规范：比如在发布队列（Release queue）场景中，要求在 1280×800 桌面端一眼看到『哪个版本被阻塞、负责人是谁、卡在哪里』，在 390×820 手机端则要求负责人和状态同行展示、点击查看详情，避免大卡片把关键信息挤到第五屏。作者还提供了与 Taste Skill 的同模型盲测对比。
- **深度解读**: 💡 当写代码的成本趋近于零，『审美』和『信息架构』就成了新的稀缺资源。现在的大模型写 React/Tailwind 已经炉火纯青，但生成的界面总有一股浓浓的『硅谷模板味』：满屏紫蓝渐变、圆角大卡片、毫无信息优先级。No Slop UI 的思路非常务实——既然每次都要人肉纠正，不如把这套『唠叨』固化成 Agent 能读懂的 Skill 和检查清单。评论区最高赞的玩笑精准地概括了反 AI 味的精髓：nenadg 说『我以前去 AI 味的方法是在项目里全局加 `border-radius: 0px !important`』，作者 LeoStehlik 秒回：『再加一句 `box-shadow: none !important`，你就把我的核心竞争壁垒全偷走了！』笑归笑，对于没有设计背景的后端或全栈工程师来说，给 Agent 装一个审美护栏，确实是快速提升产品质感的捷径。
- **HN 精彩评论**: 「我从来没搞出过那种紫了吧唧的 AI 垃圾网站，也没费什么特别的心思。可能因为我从不指望一句话生成整个设计，而且我喜欢用 daisyUI 的主题当起点。」—— [8by3](https://news.ycombinator.com/item?id=50865440)
- **HN 精彩评论**: 「我以前去 AI 味的方法就是在整个项目里设 `border-radius: 0px !important`。——再加上 `box-shadow: none !important`，你就把我的全部竞争壁垒偷走了！:)))」—— [nenadg](https://news.ycombinator.com/item?id=50866874) / [LeoStehlik](https://news.ycombinator.com/item?id=50867092)

#### 11. [Ask HN: 你最喜欢的冷门（Niche）书籍有哪些？——258 条评论的宝藏书单](https://news.ycombinator.com/item?id=50865757)
- **来源**: Hacker News | **热度**: 🔥 201 points | **评论**: 258 条 | **时间**: 2026-12-12
- **链接**: [讨论](https://news.ycombinator.com/item?id=50865757)
- **摘要**: HN 网友发起了一场『冷门好书』分享大会，258 条评论涵盖了科学史、纺织工艺、植物学、哲学与科幻小说。高赞推荐包括：Frances Yates 的《记忆的艺术》（The Art of Memory）及其文艺复兴神秘学三部曲、Irene Emery 的经典纺织学著作《织物的基本结构》（The Primary Structure of Fabrics）、Andreas Eschbach 的科幻小说《织毯人》（The Carpet Makers，讲述一个星球上每个男人终其一生用妻女头发编织地毯的荒诞故事）、James George Frazer 的神话学巨著《金枝》（The Golden Bough），以及 Francis Hallé 的《植物颂》（In Praise of Plants）和李昆武的图像小说《一个中国人的一生》（A Chinese Life）。
- **深度解读**: 💡 在算法推荐和短视频统治注意力的时代，这种『人类手动策展（human-curated）』的冷门书单显得格外珍贵。HN 网友选书的角度往往刁钻得可爱：有人痴迷于文艺复兴时期把整座建筑当记忆宫殿的神秘学传统，有人沉醉于一根线如何通过不同经纬交织成布料的分类学，还有人被德国科幻作家笔下『用头发织地毯的星球』那种存在主义荒诞感击中。正如一位网友所说，读《织毯人》不像在读长篇小说，更像在拼凑一组短篇报道，最后才发现整个星球的残酷真相。如果你最近书荒，不妨去原帖翻翻，这绝对比任何畅销书榜单都更能拓宽认知边界。
- **HN 精彩评论**: 「Frances Yates 的《记忆的艺术》、《布鲁诺与赫尔墨斯传统》和《玫瑰十字启蒙》。——那我推荐 John Crowley 的《孤独》（The Solitudes），它和 Yates 的书紧密交织，让历史感更加厚重。」—— [treetalker](https://news.ycombinator.com/item?id=50866187) / [lilulo](https://news.ycombinator.com/item?id=50866387)
- **HN 精彩评论**: 「Irene Emery 的《织物的基本结构》：一本带插图的织物分类学，讲解如何用纱线织出各种不同的面料，我百读不厌。」—— [benterris](https://news.ycombinator.com/item?id=50866231)
- **HN 精彩评论**: 「我强烈推荐 Andreas Eschbach 的《织毯人》。它像一系列短篇故事和报告，慢慢揭开核心设定：在一个星球上，每个男人一生都在用妻子和女儿的头发织一张地毯……」—— [fxwin](https://news.ycombinator.com/item?id=50866249)

---

## 今日趋势观察

把今天的榜单串起来看，一条清晰的主线浮出水面：**当 AI 开始同时扮演『创造者』与『审查者』，我们既要为它的突破欢呼，更要为人类的信任体系重装地基。**

- **AI 正在突破理论与实证的边界**：OpenAI 用平均 3 小时的持续推理攻克 abc 猜想的有效上界，展示了『大规模测试时计算 + 形式化验证』在基础科学中的恐怖潜力；而 Casey Handmer 用不到 100 美元 Token 扫描数万张论文图片，则证明了 AI 同样可以成为学术诚信的『平价验钞机』。一个向上探索未知，一个向下清扫积弊，科学方法论正在被 AI 双向重塑。
- **越智能，越需要『反 slop』的约束**：AI 能写代码、能当桌游主持人（TableTop-Beamer），但生成的 UI 却需要 `No Slop UI` 这样的技能清单来防止审美降级；AI 能帮你写 Nix 配置（QEMU/Rewind 评论区），但底层驱动的随机数漏洞（联发科 mt_wifi）和依赖库缺陷（orjson）依然要靠人类安全研究员去兜底。AI 放大了执行效率，也让『定义什么是好』和『验证是否安全』变得更加昂贵。
- **主权与掌控权的回归**：从 OpenWrt 用开源驱动替代厂商黑盒，到 Home Assistant 断网也能保住本地自动化，再到 Ptolemy 让二十年前的经典 Mac OS 在现代芯片上重生——开发者们对『把控制权握在自己手里』的渴望从未如此强烈。毕竟，把家交给云端、把网络交给黑盒驱动，远不如握在自己手里的确定性来得踏实。

## 参考来源

- [The abc conjecture (OpenAI Preprint PDF)](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)
- [openai/math Repository](https://github.com/openai/math)
- [I found dozens of re-used images in Alzheimer's papers - Casey Handmer](https://science.caseyhandmer.com/alzheimers/)
- [MediaTek mt_wifi AP driver security notice - oss-security](https://www.openwall.com/lists/oss-security/2026/12/12/5)
- [Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)
- [Update Home Assistant to keep remote access - Nabu Casa](https://www.nabucasa.com/news/2026-12-10-remote-access-security-update/)
- [QEMU is wasting your time - fzakaria.com](https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time)
- [Ptolemy – A 3D-accelerated Mac OS 9 and X emulator for Apple Silicon](https://github.com/dadanobel/ptolemy)
- [TableTop-Beamer – Atmospheric projection mapping for tabletop board games](https://github.com/McFredward/TableTop-Beamer)
- [PlainWeb (pwb) – A Rust-based decentralized, serverless web stack](https://github.com/plainprince/pwb)
- [Acorn Computers co-founder Chris Curry dies aged 80 - BBC News](https://www.bbc.co.uk/news/articles/cw62p1pevy79o)
- [No Slop UI – Frontend design skill for Claude Code and Codex](https://no-slop-ui.dev/)
- [Ask HN: What are your favorite niche books?](https://news.ycombinator.com/item?id=50865757)
