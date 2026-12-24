---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

{% raw %}
> From 32 items, 10 important content pieces were selected

---

**Technology News**
1. [Boris Cherny: Claude writes nearly 100% of Anthropic&\#x27;s merged code](#item-tech-news-1) ⭐️ 8.0/10
2. [Shellvetica Runs a Reactive Shell Inside a Font](#item-tech-news-2) ⭐️ 7.0/10
3. [VectorWare&\#x27;s ordinary-Rust CUDA benchmark and replication debate](#item-tech-news-3) ⭐️ 7.0/10
4. [Paged Out Issue \#10 Is a Free PDF Technical Zine](#item-tech-news-4) ⭐️ 7.0/10
5. [Datasette Edit brings SQLite creation and editing to the browser](#item-tech-news-5) ⭐️ 7.0/10
6. [SemiAnalysis Warns Congress&\#x27;s Chip Export-Control Push Risks Conflict With China](#item-tech-news-6) ⭐️ 7.0/10
7. [Claude 5.6 Drops Guaranteed JSON Outputs, Still Bills Failures](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [US Announces Six-Month Extension of China Trade Truce to July 10, 2027](#item-finance-news-1) ⭐️ 8.0/10
2. [Beijing Tax Authorities Tell Zhang Xin and Four Others to Declare Offshore Trust Income Tax](#item-finance-news-2) ⭐️ 7.0/10
3. [China&\#x27;s NDRC Opens Public Comment on Draft Definition of Virtual-Currency &\#x27;Mining&\#x27;](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Boris Cherny: Claude writes nearly 100% of Anthropic&\#x27;s merged code](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Boris Cherny, who started the Claude Code team, says Claude now writes nearly 100% of the code merged at Anthropic, up from a low single-digit percentage when Claude Code launched in February 2025 and more than 80% fifteen months later. He also says he has not written a line by hand in over a year. The product team has given up long-term roadmapping, he writes: its first six-month roadmap took four to six months to complete, the next two to three months, then one month, and the team now concentrates on improving its process for iterating and deciding what to build next. These are Cherny&\#x27;s first-person claims from a blog post quoted by Simon Willison, and the excerpt offers no independent verification or underlying data.

rss · Simon Willison · Dec 23, 10:29

**「Background」** Claude Code is Anthropic&\#x27;s agentic coding tool, released in February 2025, which lets Claude read a codebase and write or modify code on a developer&\#x27;s behalf. Cherny&\#x27;s post recounts how far that workflow has moved inside Anthropic since launch, from assistant to primary author of merged code.

**「Impact」** Anything depending on Anthropic&\#x27;s long-term direction should account for Cherny&\#x27;s statement that the team no longer publishes or builds to a long-term roadmap, planning instead on much shorter cycles; the code-share figures themselves are internal to Anthropic and unverified, so they are not a general measure of developer productivity.

**Tags**: `#AI coding`, `#Claude Code`, `#Anthropic`, `#software engineering`, `#AI productivity`

---

<a id="item-tech-news-2"></a>
### [Shellvetica Runs a Reactive Shell Inside a Font](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica is an experimental font-based shell that renders command sequences as the commands themselves plus their output. In the browser demo, editing an earlier command or redirection target immediately updates later output.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**「Background」** Shellvetica is distributed as a single font file and, according to its project page, uses TrueType shaping to render shell commands and their output, with no JavaScript on the page \(tool-2-2\). A Hacker News commenter described the effect as a font that makes character sequences corresponding to shell commands appear like those commands plus their terminal output \(tool-2-1\).

**「Impact」** For users testing the browser demo, commands need to stay on one line or be separated with semicolons: one commenter reported that normal multiline input made \`cat\` fail to find a file that an earlier command appeared to create, and later noticed the author&\#x27;s warning against normal newlines.

**「Community discussion」** xg15 described the core behavior as a functional, reactive data model that only pretends to be a shell, noting that changing an earlier command or redirect target updates the last line immediately. ilaksh called it impressive that the project avoided HarfBuzz and WebAssembly, and pointed to llama.ttf as an example of running WebAssembly inside a font.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51025885">Shellvetica | Hacker News</a></li>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System</a></li>

</ul>
</details>

**Tags**: `#fonts`, `#shell`, `#creative-coding`, `#experimental-software`, `#browser`

---

<a id="item-tech-news-3"></a>
### [VectorWare&\#x27;s ordinary-Rust CUDA benchmark and replication debate](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 7.0/10

A VectorWare blog post claims that ordinary Rust can outperform optimized CUDA, presenting the result as evidence that CPU-style Rust code can run competitively on GPUs. The item is a benchmark report, not a product release, and it prompted immediate scrutiny of how optimized the CUDA baseline was. Developers evaluating GPU ports should treat the headline as a claim under test rather than an established result.

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**「Background」** VectorWare&\#x27;s benchmark compared its open-source, CPU-oriented Rust library hyalite with CUDASW++ 4.0, a hand-tuned CUDA library, across five NVIDIA GPUs after two modifications. Reports describe gains of up to 18%; the comparison matters because CUDASW++ is a heavily optimized CUDA implementation, making it a demanding baseline for portable code.

**「Impact」** Developers considering GPU acceleration now have a specific result to reproduce: reports say safe Rust with no GPU-specific code beat CUDASW++ 4.0 by 4%–18% on five NVIDIA GPUs for a Smith-Waterman benchmark, with lower power use on three models. The practical takeaway is that portable Rust merits testing on such workloads, but the vendor-published result does not establish a drop-in CUDA replacement.

**「Community discussion」** One commenter reported that a 2–3 hour optimization pass on CUDASW++ improved the CUDA baseline by 30%, matching and then surpassing the claimed Rust advantage, which questions how optimized the original comparison was. Another reported that a port to C++26 std::simd produced the same checksum and comparable runtimes, while noting that Rust&\#x27;s portable SIMD still requires nightly-only features.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-24-rust-beating-cuda/">Ordinary Rust Beating Optimized CUDA? Inside VectorWare&#x27;s ...</a></li>
<li><a href="https://gazewire.com/technology-innovation/vectorware-benchmarks-plain-rust-on-nvidia-gpus-edging-tuned-cuda-by-up-to-18">Rust on Nvidia GPUs beats tuned CUDA by up to 18% — GazeWire</a></li>
<li><a href="https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/">Beating optimized CUDA by 18% with ordinary Rust</a></li>
<li><a href="https://daily.dev/posts/beating-optimized-cuda-with-ordinary-rust-dchiyi0wf">Beating optimized CUDA with ordinary Rust - daily.dev</a></li>
<li><a href="https://news.lavx.hu/article/vectorware-beats-hand-tuned-cuda-smith-waterman-by-18-with-ordinary-rust">VectorWare beats hand-tuned CUDA Smith-Waterman by 18% with ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#CUDA`, `#SIMD`, `#performance optimization`, `#GPU computing`

---

<a id="item-tech-news-4"></a>
### [Paged Out Issue \#10 Is a Free PDF Technical Zine](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out has published Issue \#10 as a free PDF zine of short, practical articles for programmers. The issue covers topics including low-level computing, Windows internals, pseudorandom number generators, and command-line parsing.

hackernews · todsacerdoti · Dec 23, 20:57 · [Discussion](https://news.ycombinator.com/item?id=51028780)

**「Background」** Paged Out is a free technical zine that collects short, practical articles on software and computing; Issue \#10 is the latest edition.

**「Community Discussion」** Commenters praised the issue&\#x27;s learning value, with one saying a few one-page articles taught more than a month of HN and another calling the command-line parsing piece a “gem.” A commenter highlighted the Windows namespaces article&\#x27;s discussion of long-path \`\\\\?\\\` handling, while another noted that a broken PRNG in Monopoly for Sega Genesis makes rolling \(2, 2\) and \(3, 3\) impossible without changing the overall proportion of doubles.

**Tags**: `#programming`, `#technical-articles`, `#zine`, `#software-engineering`, `#low-level-computing`

---

<a id="item-tech-news-5"></a>
### [Datasette Edit brings SQLite creation and editing to the browser](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Datasette Edit has launched at edit.datasette.io as a browser-based tool for creating, modifying, and cleaning SQLite database files. It evolved from Datasette Lite, which runs Datasette in the browser using WebAssembly and Pyodide, but now focuses on private file manipulation with editing tools that run entirely in the browser. Optional AI-powered exploration and cleaning are available through a Datasette Agent backend connected to an existing OpenRouter account.

rss · Simon Willison · Dec 23, 23:55

**「Background」** Datasette Lite provided a way to run Datasette in the browser using WebAssembly and Pyodide. Datasette Edit builds on that approach while shifting its goal toward private SQLite file editing.

**「Impact」** Users can create and edit SQLite files locally in the browser without uploading them, while anyone using the optional AI-assisted workflows needs a Datasette Agent backend and an existing OpenRouter account.

**Tags**: `#SQLite`, `#Datasette`, `#WebAssembly`, `#AI agents`, `#browser-based tools`

---

<a id="item-tech-news-6"></a>
### [SemiAnalysis Warns Congress&\#x27;s Chip Export-Control Push Risks Conflict With China](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

After the compromise National Defense Authorization Act failed a Senate cloture vote 56-42 on December 20, Congress folded its semiconductor provisions — MATCH, BLADE, AI OVERWATCH, the Chip Security Act, a strengthened &quot;Super RASA&quot; codifying remote-access controls with a 60-day deadline for BIS final rules, and 4x ECRA penalties — into standalone bill S. 6088, passing it by unanimous consent in the Senate and 331-0 in the House on December 21, sending it to President Trump. The legislation follows a run of agency actions: BIS&\#x27;s November 19 interim final rule closing the remote-access loophole with a February 17 compliance deadline and new license requirements for shipments to Malaysia, Singapore, Thailand, Indonesia and Brazil, Entity List additions of 7 entities on November 23 and 47 more across 12 countries on December 18, and Chip EQUIP clearing Congress on December 16 to bar CHIPS Act recipients from buying fab equipment from foreign entities of concern. SemiAnalysis argues these moves overshoot a status quo in which the US already leads on chips, fabs, models and data, and questions whether BIS has the budget and technical staff to enforce the powers Congress handed it. It further contends that export controls, unlike tariffs, can escalate into hot war, citing historical blockades and embargoes.

rss · Semianalysis · Dec 23, 14:03

**「Background」** Remote-access controls target a gap in US export rules, which historically governed physical chip shipments while leaving foreign data centers able to sell compute access to Chinese customers. The standalone vehicle that carried the package, S. 6088, is the Export Controls Modernization Act of 2026, a sweeping measure intended to cut off Chinese access to advanced AI chips.

**「Impact」** The bill&\#x27;s enactment puts suppliers and overseas data-center operators on a compliance clock — the remote-access rule&\#x27;s February 17 deadline among them — and adds enforcement, license-processing and impact-assessment duties at BIS under the Export Control Reform Act of 2018. Beijing has signaled countermeasures: the China Semiconductor Industry Association publicly urged retaliation on December 22, and Beijing has vowed to retaliate as the deadlines approach.

<details><summary>References</summary>
<ul>
<li>Export Controls Modernization Act of 2026 (S. 6088): Summary and What It Means | chipsact.com</li>
<li>US Congress passes S.6088 to block China&#x27;s access to advanced AI chips — TechNewsReel</li>
<li><a href="https://insight.tmcnet.com/insight/chinas-chip-industry-urges-retaliation-over-us-export-bill-3aed45">China’ s Chip Industry Urges Retaliation Over US Export Bill</a></li>
<li><a href="https://asiatimes.com/2026/12/us-ai-chip-bill-tightens-squeeze-as-rare-earth-truce-nears-end/">US AI chip bill tightens squeeze as rare earth truce nears... - Asia Times</a></li>
<li><a href="https://www.govinfo.gov/content/pkg/BILLS-119s6088es/xhtml/BILLS-119s6088es.html">S . 6088 (Engrossed-in-Senate)</a></li>

</ul>
</details>

**Tags**: `#semiconductor export controls`, `#AI chips`, `#US-China tech policy`, `#BIS Entity List`, `#geopolitics`

---

<a id="item-tech-news-7"></a>
### [Claude 5.6 Drops Guaranteed JSON Outputs, Still Bills Failures](https://www.notebookcheck.net/Anthropic-announced-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 7.0/10

Notebookcheck reports that Anthropic has updated its structured-output documentation to say models above Claude 5.5, including Claude 5.6, may fail to return JSON matching the requested schema, while Claude 5.5 and earlier remain unaffected. On a schema-enforcement failure, the direct API still returns HTTP 200 and marks the response with schema\_enforcement\_failed; the official SDK does not retry automatically, and the failed response is still billed. Some output tokens that are not returned to the user are also billed, and Anthropic recommends setting max\_tokens to roughly twice the expected output-token count, including thinking tokens, to reduce truncation risk.

telegram · zaihuapd · Dec 23, 06:15

**「Why it matters」** Structured outputs generally let an application treat a successful API response as schema-conformant JSON rather than parsing free-form text. Anthropic&\#x27;s troubleshooting documentation separately references structured outputs on Claude 5.5 and earlier, advises retrying truncated JSON with a higher max\_tokens value, and identifies schema\_enforcement\_failed as a stop reason when enforcement fails.

**「What developers must change」** Applications that parse JSON after any HTTP 200 response will need to check schema\_enforcement\_failed and implement their own validation or retry logic for models above Claude 5.5, since the official SDK does not retry automatically and failed calls still incur billing. Teams should also budget for output tokens that are billed but never delivered to the client.

<details><summary>References</summary>
<ul>
<li><a href="https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting">Troubleshooting structured outputs - Claude Platform Docs</a></li>

</ul>
</details>

**Tags**: `#structured outputs`, `#LLM APIs`, `#billing`, `#API reliability`, `#Anthropic`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US Announces Six-Month Extension of China Trade Truce to July 10, 2027](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 8.0/10

US Treasury Secretary Scott Bessent said on December 23 that the US and China have agreed to extend the Busan trade agreement by six months, to July 10, 2027, keeping in place the pact&\#x27;s lower tariffs and eased rare-earth export restrictions; China has not yet confirmed the extension.

telegram · zaihuapd · Dec 24, 01:32

**「Background」** The Busan agreement, reached in October 2025, had China suspend its expanded rare-earth export restrictions in exchange for US tariff reductions and a pause on certain semiconductor export controls \(tool-1-1\), and it was previously extended in September to January 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.csis.org/analysis/one-year-after-busan-has-china-kept-its-rare-earth-promises">One Year After Busan: Has China Kept Its Rare Earth Promises?</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#tariffs`, `#rare earths`, `#export controls`, `#trade policy`

---

<a id="item-finance-news-2"></a>
### [Beijing Tax Authorities Tell Zhang Xin and Four Others to Declare Offshore Trust Income Tax](https://mp.weixin.qq.com/s/vM6gPa6PLoHOs5XoX7Gl0w) ⭐️ 7.0/10

Beijing tax authorities issued a public notice on Dec. 23 reminding Zhang Xin \(Pan Zhangxin\) and four others to file individual income tax on offshore trusts holding SOHO China equity, warning that refusing to file after the notice can lead to investigation and penalties. The notice is non-punitive and did not disclose any tax amounts.

telegram · zaihuapd · Dec 23, 08:50

**「Background」** The notice follows a July 2026 joint finance ministry and tax administration announcement that brought undistributed offshore trust income into the individual income tax base, and tax authorities said they had already contacted Pan Shiyi, so the public notice named only Zhang Xin.

**「Impact」** The notice points to broader enforcement on Chinese residents with offshore trusts; the tax authority said it will keep sending such notices to taxpayers who fail to declare or file inaccurately.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z5kuCYxJCo">潘 张 欣 被点名 申 报 离 岸 信 托 个 税 ，公告为何没提 潘 石 屹 ？_ 凤凰网</a></li>
<li>财政部税政司 税务总局所得税司有关负责人就离岸信托个人所得税有关事项答记者问</li>
<li><a href="https://www.cls.cn/detail/2570345">税 务 部门 公 告 提 醒 潘张欣等5 人 办理 离 岸 信 托 个 税 申 报</a></li>

</ul>
</details>

**Tags**: `#tax enforcement`, `#China`, `#offshore trusts`, `#personal income tax`, `#SOHO China`

---

<a id="item-finance-news-3"></a>
### [China&\#x27;s NDRC Opens Public Comment on Draft Definition of Virtual-Currency &\#x27;Mining&\#x27;](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

China&\#x27;s National Development and Reform Commission \(NDRC\), together with other departments, has drafted a notice defining virtual-currency &quot;mining&quot; and opened it to public comment from December 22, 2026 to January 21, 2027. The draft would bring mining-machine imports, production, sales, use and repair, the building and operation of mining pools, and the running of mining programs within the definition, which corresponds to provisions in the 2024 Industrial Structure Adjustment Guidance Catalog and is intended to prevent and address virtual-currency risks.

telegram · zaihuapd · Dec 23, 11:20

**「Background」** That catalog, which took effect on February 1, 2024, sorts industries into encouraged, restricted and eliminated categories, with the latter two covering activities authorities want to curb or shut down.

**「Impact」** Provincial governments are already responsible for screening and shutting down existing virtual-currency mining projects under a 2021 notice and the 2024 catalog, so an explicit definition could extend enforcement to mining-hardware makers and mining-pool operators rather than just mining sites.

<details><summary>References</summary>
<ul>
<li><a href="https://zfxxgk.ndrc.gov.cn/upload/images/202311/2023112916143127.pdf">产业结构调整指导目录（2024年本） - ndrc.gov.cn</a></li>
<li><a href="https://www.gov.cn/zhengce/202401/content_6924187.htm">产业结构调整指导目录（2024年本）_国家发展和改革委员会_中国政府网</a></li>
<li><a href="https://www.shilianm.com/archives/233.html">壹现场｜北京首例比特 币 “ 挖 矿 ”案宣判 投资者955...</a></li>
<li><a href="https://www.52d.net/help/552.htm">52d.net/help/552.htm</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#China policy`, `#NDRC`, `#virtual currency mining`, `#industrial policy`

---
{% endraw %}
