---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Claude Code 作者称 Claude 已写出 Anthropic 近全部合并代码，长期路线图被放弃](#item-tech-news-1) ⭐️ 8.0/10
2. [Shellvetica：把响应式 Shell 做成字体](#item-tech-news-2) ⭐️ 7.0/10
3. [VectorWare 称普通 Rust 基准测试胜过优化 CUDA](#item-tech-news-3) ⭐️ 7.0/10
4. [Paged Out 第 10 期发布：免费技术杂志谈 Windows 命名空间与伪随机数](#item-tech-news-4) ⭐️ 7.0/10
5. [Datasette Edit：浏览器内创建和清理 SQLite 文件](#item-tech-news-5) ⭐️ 7.0/10
6. [美国国会通过 S. 6088，推动对华芯片管制入法](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 取消 Claude 5.6 结构化输出保证，失败仍计费](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [美国宣布中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](#item-finance-news-1) ⭐️ 8.0/10
2. [北京税务部门公告提醒潘张欣等 5 人申报离岸信托个税](#item-finance-news-2) ⭐️ 7.0/10
3. [发改委就虚拟货币“挖矿”定义征求意见](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Claude Code 作者称 Claude 已写出 Anthropic 近全部合并代码，长期路线图被放弃](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Claude Code 负责人 Boris Cherny 在博客文章中写道，2025 年 2 月 Claude Code 发布时，Claude 仅编写了 Anthropic 合并代码的低个位数百分比；15 个月后超过 80%，如今已接近 100%，而他本人已一年多没有手写代码。他还表示，团队最初制定六个月的路线图，完成第一个耗时 4–6 个月，之后分别为 2–3 个月、1 个月，现在已放弃长期路线图，转而专注于改进“迭代并确定下一个要做什么”的流程。这些是 Cherny 本人的说法，该条目仅摘录了其中一段，未提供独立验证或度量方法。

rss · Simon Willison · 12月23日 10:29

**「背景」** Claude Code 于 2025 年 2 月推出，是 Anthropic 的编码代理工具，可让 Claude 直接参与代码库中的修改并提交合并。衡量“AI 写了多少合并代码”已成为观察此类编码代理实际渗透程度的一个常用说法，而 Cherny 提供的是 Anthropic 内部这一比例的纵向对比。

**「影响」** 如果这一说法成立，受影响的不只是写作代码的环节：Cherny 描述的是计划周期的持续压缩，从六个月路线图到放弃长期路线图、改以迭代流程为核心，这意味着依赖固定路线图的规划和资源安排会与产品迭代速度脱节。由于来源只给出内部比例与流程描述，没有代码审查负担、缺陷率或交付质量的度量，读者应将其视为当事人的自述，而非已验证的效率结论。

**标签**: `#AI coding`, `#Claude Code`, `#Anthropic`, `#software engineering`, `#AI productivity`

---

<a id="item-tech-news-2"></a>
### [Shellvetica：把响应式 Shell 做成字体](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 是一个把 shell 交互行为装进字体的实验项目，面向字体与创意编程爱好者。它通过响应式模型让命令字符序列在字体中显示为命令及其输出，并强调可在没有 HarfBuzz 和 WebAssembly 的情况下实现。它目前是浏览器演示而非完整终端，输入格式也有限制。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** TrueType 字形整形通常依据输入字符序列选择或替换字形，用于排版；Shellvetica 把这一机制扩展到类似 shell 的交互显示。项目页称它是一个通过 TrueType 整形运行、完全以字体文件分发且页面不含 JavaScript 的类 Unix 环境，参与者则将其概括为：字体让对应的 shell 命令字符序列显示出命令本身及终端输出。

**「影响」** 实际使用时，浏览器演示对输入格式敏感：评论者报告，用普通换行执行 \`echo hi &gt; example.txt\` 后再 \`cat example.txt\` 会报文件不存在，而用分号连接重定向、切换目录和读取的单行写法可以工作。用户若要复现文件重定向等示例，需要遵循单行命令写法，并将其视为字体交互演示而非完整终端。

**「社区讨论」** 评论者 xg15 指出，把前面的 \`echo foo\` 改成 \`echo foooo\` 后，后续 \`ls\` 和 \`cat\` 的输出会立即更新，并将其形容为“伪装成 shell 的响应式数据模型”；pimlottc 则报告浏览器演示不支持普通换行，必须使用单行命令。ilaksh 还认为，在不使用 HarfBuzz 和 WebAssembly 的情况下完成该项目令人印象深刻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51025885">Shellvetica | Hacker News</a></li>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System</a></li>

</ul>
</details>

**标签**: `#fonts`, `#shell`, `#creative-coding`, `#experimental-software`, `#browser`

---

<a id="item-tech-news-3"></a>
### [VectorWare 称普通 Rust 基准测试胜过优化 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 7.0/10

VectorWare 的博客文章声称，按 CPU 方式编写的普通 Rust/SIMD 代码可以在其基准测试中超过经过优化的 CUDA 实现。该帖在 Hacker News 引发讨论，焦点集中在 CUDA 基线是否足够优化、结果能否复现以及 Rust 的 SIMD 可移植性。文章给出的优势目前仍是作者方的基准声明，尚不能视为独立验证的结论。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「背景」** 这项比较的背景是 CPU 侧 SIMD 与 GPU 侧 SIMT 两条优化路线：CUDA 通常需要针对 GPU 手写线程与内存访问，而普通 Rust 代码依赖可移植的向量化与多线程。VectorWare 报告，其面向 CPU 编写的开源 Rust 库 hyalite 在未使用 unsafe 或 GPU 专用 intrinsic 的情况下，于五块 NVIDIA GPU 上对比手工调优的 CUDASW++ 4.0，在 Smith-Waterman 测试中取得 4%–18% 的优势，最高差距出现在 DGX Spark 上\[tool-1-2\]\[tool-1-3\]。这些是厂商自行发布的基准结果\[tool-1-1\]。

**「影响」** 对需要在 NVIDIA GPU 上运行 Smith-Waterman 等规则数据并行负载的 Rust 开发者，这项结果若能在自己的硬件上复现，就可能用安全的普通 Rust 替代手写 CUDA，并避免维护 GPU 专用代码；VectorWare 还称在三款 GPU 型号上功耗更低\[tool-3-2\]\[tool-3-3\]。实际采用前仍应在目标 GPU 和同等优化级别的基线上复测，因为当前数据来自厂商且只覆盖特定基准\[tool-3-1\]。

**「社区讨论」** 评论区的独立尝试首先质疑了基线：shihab 用 Fable 5.2 对 CUDASW++ 优化 2–3 小时后称性能提高约 30%，追平并超过 Rust 版本宣称的优势，并举出减少共享内存 bank conflict 的改动带来 5%–6% 提升。npalli 则把实现移植到 C++26 std::simd，报告与 Rust 版相同校验和及接近耗时（C++ 5.0–5.2 秒，Rust 5.2–5.8 秒），并指出 Rust 的 portable\_simd 仍依赖 nightly，而 C++ 的 std::simd 已进入标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/">Beating optimized CUDA by 18% with ordinary Rust - VectorWare</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-24-rust-beating-cuda/">Ordinary Rust Beating Optimized CUDA? Inside VectorWare&#x27;s ...</a></li>
<li><a href="https://gazewire.com/technology-innovation/vectorware-benchmarks-plain-rust-on-nvidia-gpus-edging-tuned-cuda-by-up-to-18">Rust on Nvidia GPUs beats tuned CUDA by up to 18% — GazeWire</a></li>
<li><a href="https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/">Beating optimized CUDA by 18% with ordinary Rust</a></li>
<li><a href="https://daily.dev/posts/beating-optimized-cuda-with-ordinary-rust-dchiyi0wf">Beating optimized CUDA with ordinary Rust - daily.dev</a></li>
<li><a href="https://news.lavx.hu/article/vectorware-beats-hand-tuned-cuda-smith-waterman-by-18-with-ordinary-rust">VectorWare beats hand-tuned CUDA Smith-Waterman by 18% with ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#CUDA`, `#SIMD`, `#performance optimization`, `#GPU computing`

---

<a id="item-tech-news-4"></a>
### [Paged Out 第 10 期发布：免费技术杂志谈 Windows 命名空间与伪随机数](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out 第 10 期已发布，以免费 PDF 形式提供，收录多篇短小的软件与计算技术文章。文章涉及底层计算、Windows 命名空间与设备名、世嘉 Genesis 版《Monopoly》的伪随机数生成器缺陷，以及命令行解析等主题。该期面向希望用较短篇幅了解具体技术细节的读者。

hackernews · todsacerdoti · 12月23日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=51028780)

**「背景」** Paged Out 是一本免费技术杂志（zine），以短篇文章介绍软件和计算主题，而非长篇报道。第 10 期以 PDF 形式直接发布，汇集社区作者对具体技术问题的短文。

**「影响」** 对 Windows 开发者而言，评论提到的命名空间细节说明了具体兼容性风险：\`\\\\?\\\` 扩展长度前缀在多数 Windows 文件 API 中可用，但并非全部，移动 DLL 的 API 与随后加载该 DLL 的 API 可能表现不一致。

**「社区讨论」** 有评论者称，从这些短篇文章中学到的计算机知识比过去一个月的 HN 阅读还多；另一人把《命令行解析作为跨语言惯用法》称为“宝藏”。另有评论者根据 Monopoly 的 PRNG 文章指出，虽然无法掷出 \(2,2\) 和 \(3,3\)，但掷出对子的比例并未改变，因此进入或离开监狱的几率不受影响。

**标签**: `#programming`, `#technical-articles`, `#zine`, `#software-engineering`, `#low-level-computing`

---

<a id="item-tech-news-5"></a>
### [Datasette Edit：浏览器内创建和清理 SQLite 文件](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Datasette 项目推出 Datasette Edit（edit.datasette.io），面向需要创建、修改和清理 SQLite 数据库文件的用户。该工具从基于 WebAssembly 和 Pyodide 的 Datasette Lite 演变而来，编辑操作完全在浏览器中运行，以支持私有文件处理。它还提供可选的 AI 探索与清理功能，通过 Datasette Agent 后端连接用户现有的 OpenRouter 账户。

rss · Simon Willison · 12月23日 23:55

**「背景」** Datasette Lite 是把 Datasette 放进浏览器的版本，依靠 WebAssembly 和 Pyodide 在客户端运行。Datasette Edit 沿用这一浏览器内运行方式，但把目标转向 SQLite 文件的创建、修改和清理。

**「影响」** 对 SQLite 用户而言，核心编辑流程在浏览器内完成，无需为文件编辑配置后端；只有启用 AI 探索或清理时，才需要使用 Datasette Agent 并连接现有的 OpenRouter 账户。

**标签**: `#SQLite`, `#Datasette`, `#WebAssembly`, `#AI agents`, `#browser-based tools`

---

<a id="item-tech-news-6"></a>
### [美国国会通过 S. 6088，推动对华芯片管制入法](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

美国国会已通过 S. 6088，把多项对华半导体和 AI 芯片限制从行政措施升级为法律：参议院 12 月 20 日以一致同意通过，众议院 12 月 21 日以 331 比 0 通过，并送交特朗普总统签署。该法案在 NDAA 未达到 cloture 门槛（56-42）后被拆出，打包了强化版 Super RASA、MATCH、BLADE、AI OVERWATCH、Chip Security，并将 ECRA 处罚提高至四倍；其中 Super RASA 把远程访问管制写入成文法，要求 BIS 在 60 天内发布最终规则。此前 BIS 已于 11 月 19 日发布远程访问临时最终规则，合规截止日为 2 月 17 日，并对马来西亚、新加坡、泰国、印度尼西亚和巴西的芯片出货增加许可要求；12 月 18 日又新增 47 家实体。SemiAnalysis 将这一连串行动称为“梦游式”升级，认为国会推进过远，且 BIS 缺乏执行新授权的预算和技术人员。

rss · Semianalysis · 12月23日 14:03

**「背景」** 在此之前，美国对先进芯片的限制主要依靠《出口管制改革法》（ECRA）授权下的 BIS 行政法规、临时最终规则和实体清单，而非由国会逐项立法。12 月 8 日公布的 NDAA 妥协文本已纳入 OVERWATCH、Chip Security、MATCH 和强化版 Super RASA；当 NDAA 在参议院受阻后，参议院将这批措施转入独立的 S. 6088，该法案也被称为《2026 年出口管制现代化法案》，使远程访问等管制获得成文法依据。

**「影响」** 对于仍依赖美国芯片、设备和远程算力访问的中国云服务商与晶圆厂，最直接的反应来自行业层面：中国半导体行业协会已于 12 月 22 日呼吁北京采取有力反制，另有报道称北京誓言报复。与此同时，S. 6088 文本包含强化 ECRA 下执法、许可处理和影响评估的条款，相关出口商和用户需预期更高的合规与许可不确定性。

<details><summary>参考链接</summary>
<ul>
<li>Export Controls Modernization Act of 2026 (S. 6088): Summary and What It Means | chipsact.com</li>
<li>Congress passes S. 6088 export controls after NDAA stalls at 4 a.m. | LavX News</li>
<li>US Congress passes S.6088 to block China&#x27;s access to advanced AI chips — TechNewsReel</li>
<li><a href="https://insight.tmcnet.com/insight/chinas-chip-industry-urges-retaliation-over-us-export-bill-3aed45">China’ s Chip Industry Urges Retaliation Over US Export Bill</a></li>
<li><a href="https://asiatimes.com/2026/12/us-ai-chip-bill-tightens-squeeze-as-rare-earth-truce-nears-end/">US AI chip bill tightens squeeze as rare earth truce nears... - Asia Times</a></li>
<li><a href="https://www.govinfo.gov/content/pkg/BILLS-119s6088es/xhtml/BILLS-119s6088es.html">S . 6088 (Engrossed-in-Senate)</a></li>

</ul>
</details>

**标签**: `#semiconductor export controls`, `#AI chips`, `#US-China tech policy`, `#BIS Entity List`, `#geopolitics`

---

<a id="item-tech-news-7"></a>
### [Anthropic 取消 Claude 5.6 结构化输出保证，失败仍计费](https://www.notebookcheck.net/Anthropic-announced-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 7.0/10

据 Notebookcheck 报道，Anthropic 更新结构化输出文档，说明版本号高于 Claude 5.5 的模型可能无法按调用方指定的 JSON 模式输出，而 Claude 5.5 等模型不受影响。报道称，Claude 5.6 的模式匹配失败时，直连 API 仍返回 HTTP 200，并通过 schema\_enforcement\_failed 标记失败；官方 SDK 不会自动重试，失败响应照常计费，部分未返回给用户的输出 token 也会计费。Anthropic 还建议将 max\_tokens 设为预期输出 token 数（含思考 token）的约两倍，以降低输出被截断的风险。

telegram · zaihuapd · 12月23日 06:15

**「背景」** 结构化输出要求模型按调用方提供的 JSON Schema 返回内容，以便程序直接解析。Anthropic 的故障排查文档保留了面向 Claude 5.5 及更早版本的说明，并将 schema\_enforcement\_failed 列为停止原因，建议在 JSON 被截断时用更高的 max\_tokens 重试。

**「影响」** 对依赖 schema 校验的调用方，HTTP 200 不再足以判定输出可用，需要在应用侧检查 schema\_enforcement\_failed 并自行实现重试；同时应为失败请求和未返回的输出预留计费与 max\_tokens 余量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting">Troubleshooting structured outputs - Claude Platform Docs</a></li>

</ul>
</details>

**标签**: `#structured outputs`, `#LLM APIs`, `#billing`, `#API reliability`, `#Anthropic`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国宣布中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 8.0/10

美国财政部长贝森特 12 月 23 日宣布，美中同意将釜山贸易协议再延长六个月，至 2027 年 7 月 10 日，期间继续维持较低关税并放宽稀土等出口限制；中方暂未证实这一消息。

telegram · zaihuapd · 12月24日 01:32

**「背景」** 该协议由 2025 年 10 月的釜山会晤达成，当时双方同意下调关税、暂停稀土出口限制，以结束一场将双边关税推高至三位数的贸易战；协议此前已延期至 2027 年 1 月。

**「影响」** 若延期落实，依赖中国稀土磁材和零部件的美国进口商在未来半年面临的关税与出口许可安排将维持现状；但特朗普正权衡是否签署国会通过的对华芯片出口限制法案，中方称若签署将采取坚决措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/us-china-agree-6-month-extension-busan-trade-pact-2026-12-23/">US and China agree on 6-month extension of Busan trade pact</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#tariffs`, `#rare earths`, `#export controls`, `#trade policy`

---

<a id="item-finance-news-2"></a>
### [北京税务部门公告提醒潘张欣等 5 人申报离岸信托个税](https://mp.weixin.qq.com/s/vM6gPa6PLoHOs5XoX7Gl0w) ⭐️ 7.0/10

北京市税务部门 12 月 23 日在官网发布《税务事项通知书》，公开提醒潘张欣等 5 人及时办理离岸信托个人所得税申报，该文书属非处罚性通知。据新华社报道，潘张欣将本人持有和潘石屹赠予的 SOHO 中国股权装入离岸信托，两人共同取得收益，均应依法申报缴税。

telegram · zaihuapd · 12月23日 08:50

**「背景」** 据公开报道，财政部、税务总局 2026 年 7 月发布公告，首次明确对离岸信托设立、存续、终止环节征收个人所得税，统一适用 20%税率，并追溯至 2023 年 1 月 1 日。据凤凰网报道，此次公告只点名潘张欣，是因为税务机关已联系上潘石屹并正常送达通知。

**「影响」** 对于仍未按规定申报或申报不实的离岸信托纳税人，税务部门表示将陆续通过发送《税务事项通知书》等形式，提醒、督促其依法申报缴税。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z5kuCYxJCo">潘 张 欣 被点名 申 报 离 岸 信 托 个 税 ，公告为何没提 潘 石 屹 ？_ 凤凰网</a></li>
<li>全球货币 Global Money on X: &quot;离岸信托迷阵：一份税务公告，如何终结中国高净值人群十余年的跨境避税时代？7月24日，财政部、国家税务总局联合发布《关于离岸信托个人所得税有关事项的公告》，全文不足三千字，却在高净值人群中，引发剧烈震荡。这份文件首次以部门规章的形式，明确了离岸信托设立、存续、终止清算三大环节的个人所得税征管规则，统一适用20%税率，并将追溯期延伸至2023年1月1日。 换言之，过去十余年间，中国高净值人群依托离岸金融中心的低税率与信息壁垒搭建的跨境避税架构，在一纸公告面前宣告终结。据多家财富机构测算，中国居民实际控制的离岸信托整体资产规模在2.3万亿至2.7… / X</li>
<li><a href="https://www.cls.cn/detail/2570345">税 务 部门 公 告 提 醒 潘张欣等5 人 办理 离 岸 信 托 个 税 申 报</a></li>

</ul>
</details>

**标签**: `#tax enforcement`, `#China`, `#offshore trusts`, `#personal income tax`, `#SOHO China`

---

<a id="item-finance-news-3"></a>
### [发改委就虚拟货币“挖矿”定义征求意见](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

国家发展改革委会同有关部门就虚拟货币“挖矿”活动释义草案公开征求意见，意见反馈期为 2026 年 12 月 22 日至 2027 年 1 月 21 日。草案拟将矿机进口、生产、销售、使用、维修，矿池搭建、运营以及“挖矿”程序运行纳入“挖矿”活动范围。

telegram · zaihuapd · 12月23日 11:20

**「背景」** 该释义对应《产业结构调整指导目录（2024 年本）》相关条款。这份产业政策目录于 2023 年 12 月 27 日公布、2024 年 2 月 1 日起施行，并同时废止 2019 年本；它将产业、工艺技术和产品分为鼓励、限制、淘汰三类进行管理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xxgk/zcfb/fzggwl/202312/P020231229700886191069.pdf">产业结构调整指导目录(2024 年本)</a></li>
<li><a href="https://zfxxgk.ndrc.gov.cn/upload/images/202311/2023112916143127.pdf">产业结构调整指导目录（2024年本） - ndrc.gov.cn</a></li>
<li><a href="https://www.gov.cn/zhengce/202401/content_6924187.htm">产业结构调整指导目录（2024年本）_国家发展和改革委员会_中国政府网</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#China policy`, `#NDRC`, `#virtual currency mining`, `#industrial policy`

---
{% endraw %}
