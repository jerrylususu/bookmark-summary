# All Bookmarks Summary

- (2027-01-01) [Moral mazes in big tech companies](202701/2027-01-01-moral-mazes-in-big-tech-companies.md)
  - Tags: #read #people
  - Summary: 文章借《道德迷宫》指出，大公司实际靠激励、上级忠诚、风险分配与“可信圈”运作，科技公司亦然。核心规则是做经理想要的事，细节下推、功劳上收、风险下推，并以话术与舒适感维系。迷宫难消除，理解有益。

- (2027-01-01) [String operations are evil](202701/2027-01-01-string-operations-are-evil.md)
  - Tags: #read
  - Summary: 文章指出，把字符串当系统通用接口、靠拆分拼接匹配操作，会让数据被误解释为指令，引发注入和路径等漏洞。作者主张边界处编解码，内部用结构化类型，字符串仅用于人读和渲染。

- (2026-12-28) [Blood: a stupidly fast language for building anything](202612/2026-12-28-blood-a-stupidly-fast-language-for-building-anything.md)
  - Tags: #tools
  - Summary: Blood官网导览展示其愿景：兼具系统级性能、内存安全、无GC、显式效果、编译期验证、跨平台UI和结构化并发等，减少样板代码；但当前为早期pre-alpha，不适合生产。

- (2026-12-28) [Endings and Beginnings](202612/2026-12-28-endings-and-beginnings.md)
  - Tags: #read
  - Summary: 作者从“模型到顶”转为“行业根本变化”：agent 让瓶颈从人转向系统效率，人类主导的开发方式正在结束。代价是看代码过时、社区治理冲突与存在性焦虑；机会是更雄心勃勃的开源软件。他主张承认现实、付诸行动、让社会参与决定，未来仍取决于我们。

- (2026-12-28) ["Goodbye, World!" A funeral for coding](202612/2026-12-28-goodbye%2C-world%21-a-funeral-for-coding.md)
  - Tags: #read
  - Summary: 文章借虚构的“编程葬礼”，哀悼程序员职业身份与未来想象的消逝；并非宣告编程死亡，而是承认项目、社区与旧信念的终结，并以仪式让共同体告别和重新聚合。

- (2026-12-24) [CERNET 国际学术资源访问专用通道 技术架构分析 - Sunset 的重构博客](202612/2026-12-24-cernet-%E5%9B%BD%E9%99%85%E5%AD%A6%E6%9C%AF%E8%B5%84%E6%BA%90%E8%AE%BF%E9%97%AE%E4%B8%93%E7%94%A8%E9%80%9A%E9%81%93-%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84%E5%88%86%E6%9E%90---sunset-%E7%9A%84%E9%87%8D%E6%9E%84%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read
  - Summary: 文章通过DNS、TLS、路由与断流测试推断：CERNET“国际学术资源访问专用通道”是叠加主干网的白名单透明代理，利用路由劫持、自签证书TLS中间人、源IP回程牵引和内容过滤，实现集中管控的学术资源访问。

- (2026-12-21) [Evolving a Coding Font for Astigmatism](202612/2026-12-21-evolving-a-coding-font-for-astigmatism.md)
  - Tags: #read #agent
  - Summary: 作者因垂直散光定制编程字体Astigmo：把视觉模糊建模为评分，用神经网络代理读者、梯度下降生成笔划、外层进化搜索，人只在审美关键处介入。结果个人化，并非通用字体。

- (2026-12-21) [Running an LLM on the Apollo Guidance Computer](202612/2026-12-21-running-an-llm-on-the-apollo-guidance-computer.md)
  - Tags: #read
  - Summary: 作者训练81K参数的小型LLM，压缩后运行在阿波罗制导计算机上，通过浏览器模拟对话。生成慢至14秒/token，但确为真LLM，切题率33%优于ELIZA的8%，展现了现代AI与1969年硬件的奇妙碰撞。

- (2026-12-21) [Nano Banana 3 can reliably generate images that are not “AI Slop”](202612/2026-12-21-nano-banana-3-can-reliably-generate-images-that-are-not-%E2%80%9Cai-slop%E2%80%9D.md)
  - Tags: #read
  - Summary: 博主实测Google Nano Banana 3，发现复杂提示词遵循、光照与文字渲染有进步；关键是用noslop“AI味清单”加High Thinking约束，把避免AI Slop变成可执行、可验证的规则。

- (2026-12-21) [Introducing global rate limiting](202612/2026-12-21-introducing-global-rate-limiting.md)
  - Tags: #read
  - Summary: Cloudflare推出全局速率限制，跨数据中心汇总计数统一执行，避免多节点限速被绕过；采用本地计数、后台异步同步和全局计数器发现，并保留本地回退。现处早期访问，仍需解决高基数、传播延迟与大规模复制。

- (2026-12-20) [Two Years of FIRE - what's worked, what hasn't](202612/2026-12-20-two-years-of-fire---what%27s-worked%2C-what-hasn%27t.md)
  - Tags: #read
  - Summary: 链接抓取超时，无法获取正文；建议粘贴正文、换可访问链接或提供标题作者，仅凭标题可作不确定推测。

- (2026-12-17) [Variable Tab Widths in Pure CSS](202612/2026-12-17-variable-tab-widths-in-pure-css.md)
  - Tags: #read #hack
  - Summary: 文章介绍如何纯CSS让访客自调代码Tab宽度：用:checked选择器配合CSS变量实现radio和select方案，range滑块则借用滚动驱动动画。前两者需穷举取值，后者依赖前沿特性，精度与兼容性欠佳。

- (2026-12-17) [The jalopy developer](202612/2026-12-17-the-jalopy-developer.md)
  - Tags: #read
  - Summary: 文章以修旧车类比软件开发：开发者与系统的亲密不止于懂底层，而在理解、负责、验证与协作，并借构建物学习说服；底层深度有价值但非唯一，工具会变，亲密形态也会变。

- (2026-12-15) [Recalculating How We Use WebAssembly](202612/2026-12-15-recalculating-how-we-use-webassembly.md)
  - Tags: #read
  - Summary: 文章主张重新评估WebAssembly：真正价值是可移植性与隔离；AI降低采用摩擦并放大不可信代码沙箱需求。WASM补位轻量、可移植、不可信计算，而非取代容器，安全仍依赖运行时与纵深防御。

- (2026-12-14) [AI cyberattacks will be good for software engineers](202612/2026-12-14-ai-cyberattacks-will-be-good-for-software-engineers.md)
  - Tags: #read
  - Summary: AI让攻击成本暴跌，凑合维护的系统终将被攻破；致命的不是漏洞本身，而是缺乏懂系统的团队做灾难恢复。顾问与AI agent都替代不了，企业被迫常备工程团队，合格软件工程师需求将成倍增长。

- (2026-12-14) [Bullying works](202612/2026-12-14-bullying-works.md)
  - Tags: #read #tips
  - Summary: 作者用 systemd slices 给 Chrome 和 VS Code 设置内存硬上限与 swap 上限，并限制 CPU，一旦超限就由 OOM killer 清理；这样可避免团本时 swap thrash 拖垮整机、被迫硬关机，通过 .desktop 包装脚本启动应用即可生效。

- (2026-12-14) [我在杭州吃过的 32 家最好吃的店 - Tw93](202612/2026-12-14-%E6%88%91%E5%9C%A8%E6%9D%AD%E5%B7%9E%E5%90%83%E8%BF%87%E7%9A%84-32-%E5%AE%B6%E6%9C%80%E5%A5%BD%E5%90%83%E7%9A%84%E5%BA%97---tw93.md)
  - Tags: #read
  - Summary: 作者在杭州生活约11年，整理32家私人美食清单，按品类和用餐场景推荐，附人均、招牌菜与提醒；非权威榜，主观实用，宜按预算和场景筛选。

- (2026-12-12) [为什么复杂场景最终还是会长出多个常驻 Agent](202612/2026-12-12-%E4%B8%BA%E4%BB%80%E4%B9%88%E5%A4%8D%E6%9D%82%E5%9C%BA%E6%99%AF%E6%9C%80%E7%BB%88%E8%BF%98%E6%98%AF%E4%BC%9A%E9%95%BF%E5%87%BA%E5%A4%9A%E4%B8%AA%E5%B8%B8%E9%A9%BB-agent.md)
  - Tags: #read #agent
  - Summary: 文章认为，真实复杂场景规模化后，单一入口+临时Session+共享Skills有结构瓶颈，会自底向上长出多个常驻Agent；应常驻关键位、Subagent承接波动任务，避免机械套组织图或硬造单一总控。

- (2026-12-11) [Software factories should have a low output volume](202612/2026-12-11-software-factories-should-have-a-low-output-volume.md)
  - Tags: #read
  - Summary: 文章认为，软件工厂不应追求海量代码，而应产出少量、精准、高质量的代码变更；AI的价值是更谨慎地写出正确代码，真正瓶颈是品味、设计与工程判断，而非代码产量。

- (2026-12-11) [我将靠这个小便池设计冲击诺贝尔奖](202612/2026-12-11-%E6%88%91%E5%B0%86%E9%9D%A0%E8%BF%99%E4%B8%AA%E5%B0%8F%E4%BE%BF%E6%B1%A0%E8%AE%BE%E8%AE%A1%E5%86%B2%E5%87%BB%E8%AF%BA%E8%B4%9D%E5%B0%94%E5%A5%96.md)
  - Tags: #read
  - Summary: 文章指原“不飞溅小便池”受全局镜像对称限制，中央必现高入射角或尖点；作者用局部对称破坏和统一实解析曲面改进，将高入射区藏入射流阴影，仿真称飞溅大降且可制造，但效果仍需实验与同行评审验证。

- (2026-12-10) [一支学生团队是如何进行技术选型与产品设计的？ —— 福 uu 重构历程回顾 - 宝硕博客](202612/2026-12-10-%E4%B8%80%E6%94%AF%E5%AD%A6%E7%94%9F%E5%9B%A2%E9%98%9F%E6%98%AF%E5%A6%82%E4%BD%95%E8%BF%9B%E8%A1%8C%E6%8A%80%E6%9C%AF%E9%80%89%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E8%AE%BE%E8%AE%A1%E7%9A%84%EF%BC%9F-%E2%80%94%E2%80%94-%E7%A6%8F-uu-%E9%87%8D%E6%9E%84%E5%8E%86%E7%A8%8B%E5%9B%9E%E9%A1%BE---%E5%AE%9D%E7%A1%95%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read
  - Summary: 文章讲述学生团队在人力有限、成员更替下重构福uu，强调技术选型和产品决策应服从可维护、可交接：选型看团队结构，迁移看数据性质，产品看真实场景，AI审慎，并记录决策过程让后来者接得住。

- (2026-12-07) [LLM UI Smells](202612/2026-12-07-llm-ui-smells.md)
  - Tags: #guide
  - Summary: 文章借电影“有动机的镜头运动”批评AI生成UI的装饰性噪音，分析其成因，列举八类坏味道，主张每个视觉元素都应服务用户任务，删除纯炫技设计。

- (2026-12-01) [我尝试用FPGA重新造了一整台红白机](202612/2026-12-01-%E6%88%91%E5%B0%9D%E8%AF%95%E7%94%A8fpga%E9%87%8D%E6%96%B0%E9%80%A0%E4%BA%86%E4%B8%80%E6%95%B4%E5%8F%B0%E7%BA%A2%E7%99%BD%E6%9C%BA.md)
  - Tags: #read
  - Summary: 作者用 Chisel 在 FPGA 上追求 1:1 实现 NES，AI 助力通过测试却综合爆资源；重构化解 Block RAM、APU、PPU 瓶颈，并尝试 Verilator 软件模拟。最终反思：AI 擅长纯逻辑，但硬件设计须迁就原语，软硬件路径终会分道扬镳。

- (2026-11-27) [The Math Behind Counter-Strike Surfing](202611/2026-11-27-the-math-behind-counter-strike-surfing.md)
  - Tags: #read
  - Summary: 文章解释 CS surf 的重力、空中横移加速与斜面物理，追溯 Quake 的 strafe jump bug，并介绍作者用束搜索训练 surf bot，以 19.47 秒接近世界纪录。

- (2026-11-23) [When in doubt, flail about](202611/2026-11-23-when-in-doubt%2C-flail-about.md)
  - Tags: #read
  - Summary: 信息不足、目标不清时，主动“乱试”比谨慎等待更有效：多尝试、细看反馈、无情放弃无效方案；产品、工程、组织问题皆适用，内心不适是正常信号。

- (2026-11-18) [Java4Shell: Write once, RCE everywhere](202611/2026-11-18-java4shell-write-once%2C-rce-everywhere.md)
  - Tags: #read #security
  - Summary: 文章披露 Java4Shell：HotSpot x86-64 Base64 intrinsic 因 padding 掩码错误造成固定字节堆越界写，可升级为堆泄漏、任意写和 RCE；影响多版本 JDK，但利用依赖堆布局、时序和定制链，建议升级或禁用该 intrinsic。

- (2026-11-18) [Running the full server-side Datasette Python app in the browser with service workers and Pyodide](202611/2026-11-18-running-the-full-server-side-datasette-python-app-in-the-browser-with-service-workers-and-pyodide.md)
  - Tags: #read
  - Summary: 文章讲 Datasette Lite 用 Service Worker 重写，可在浏览器运行完整 Datasette，支持指定版本、插件和 SQLite，便于演示和复现 bug，并展望 Python 应用的 WebAssembly 预览。

- (2026-11-18) [External sandboxes for coding agents](202611/2026-11-18-external-sandboxes-for-coding-agents.md)
  - Tags: #read #agent
  - Summary: 文章介绍“外部沙箱”：代理留在主机，命令和文件操作转入独立Linux沙箱，仅见挂载目录、默认断网，经白名单代理联网并可替换凭证；给出三种原型和Claude Code、Codex、Pi接入，强调尚属实验。

- (2026-11-17) [直播观察（二）：怎么把真人的注意力做成大生意](202611/2026-11-17-%E7%9B%B4%E6%92%AD%E8%A7%82%E5%AF%9F%EF%BC%88%E4%BA%8C%EF%BC%89%EF%BC%9A%E6%80%8E%E4%B9%88%E6%8A%8A%E7%9C%9F%E4%BA%BA%E7%9A%84%E6%B3%A8%E6%84%8F%E5%8A%9B%E5%81%9A%E6%88%90%E5%A4%A7%E7%94%9F%E6%84%8F.md)
  - Tags: #read
  - Summary: 未获取到文章正文：解析  失败，返回数据为空，无法总结；请提供正文或可访问链接。

- (2026-11-17) [直播观察（一）：平台怎么把打赏做成大生意](202611/2026-11-17-%E7%9B%B4%E6%92%AD%E8%A7%82%E5%AF%9F%EF%BC%88%E4%B8%80%EF%BC%89%EF%BC%9A%E5%B9%B3%E5%8F%B0%E6%80%8E%E4%B9%88%E6%8A%8A%E6%89%93%E8%B5%8F%E5%81%9A%E6%88%90%E5%A4%A7%E7%94%9F%E6%84%8F.md)
  - Tags: #read
  - Summary: 该信息说明抓取失败：系统误将文件名当作域名解析，未获取文章正文；可能因链接不完整、失效、需登录或被反爬拦截。需提供完整URL或粘贴正文后再总结。

- (2026-11-17) [使用形式化方法找出网络模型中的竞态问题](202611/2026-11-17-%E4%BD%BF%E7%94%A8%E5%BD%A2%E5%BC%8F%E5%8C%96%E6%96%B9%E6%B3%95%E6%89%BE%E5%87%BA%E7%BD%91%E7%BB%9C%E6%A8%A1%E5%9E%8B%E4%B8%AD%E7%9A%84%E7%AB%9E%E6%80%81%E9%97%AE%E9%A2%98.md)
  - Tags: #read #guide
  - Summary: 作者用Quint对DeskFleet异步竞态建模，以抽象拆分和最小基数验证，发现Promise缓存锁死与all提前reject竞态并修复；认为形式化可提前证伪异步设计死角，AI显著降低门槛。

- (2026-11-16) [Introducing the World's Strongest Sokoban Solver](202611/2026-11-16-introducing-the-world%27s-strongest-sokoban-solver.md)
  - Tags: #read #agent #deepdive
  - Summary: 文章称AI代理14天造出Soksolv，在两大基准上解出最多且最快，含24个世界首次；技术靠推搜索、双向搜索、FESS、多车道等组合，方法论为代理爬山实验，但需人类强引导。

- (2026-11-13) [AI 的知识诅咒与多 Agent 协作 | 虹线](202611/2026-11-13-ai-%E7%9A%84%E7%9F%A5%E8%AF%86%E8%AF%85%E5%92%92%E4%B8%8E%E5%A4%9A-agent-%E5%8D%8F%E4%BD%9C-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read #agent
  - Summary: 文章区分收敛与发散任务：收敛任务单 Agent 更优；发散任务中，多 Agent 靠上下文隔离、独立记忆与各自目标制造持续分歧，逼出意外答案，并认为模仿人类组织是通往 AGI 的务实路径。

- (2026-11-03) [新型谷子：在光盘上烧刻肉眼可见的插画教程 - 少数派](202611/2026-11-03-%E6%96%B0%E5%9E%8B%E8%B0%B7%E5%AD%90%EF%BC%9A%E5%9C%A8%E5%85%89%E7%9B%98%E4%B8%8A%E7%83%A7%E5%88%BB%E8%82%89%E7%9C%BC%E5%8F%AF%E8%A7%81%E7%9A%84%E6%8F%92%E7%94%BB%E6%95%99%E7%A8%8B---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 文章介绍用普通刻录光驱和空白盘烧制可见插画的DIY，核心是Disc Image Studio图像编码，难点在盘片参数标定；教程给出选盘、粗调精调和常见问题，适合愿折腾者。

- (2026-10-29) [You can just ask AI to do things](202610/2026-10-29-you-can-just-ask-ai-to-do-things.md)
  - Tags: #read #agent
  - Summary: 核心观点：使用AI的关键技能是“能动性”，主动让代理自动化开发、验证、监控等枯燥任务；但消息、设计决策和代码审查仍亲自负责。

- (2026-10-18) [How our vibe coded website looks like a designer made it](202610/2026-10-18-how-our-vibe-coded-website-looks-like-a-designer-made-it.md)
  - Tags: #read #design
  - Summary: 作者用 AI 编码代理做网站，靠先定概念、按强度光谱多次生成并“放飞”、频繁 fork 对比、playground 调参和大量参考迭代，证明编码代理也能做出有个人品味的设计，关键是过程好玩。

- (2026-10-18) [Inline rendering with document​.currentScript](202610/2026-10-18-inline-rendering-with-document%E2%80%8B.currentscript.md)
  - Tags: #read #frontend
  - Summary: 该内容实为422接口报错信息，提示提交数据格式错误、域名“notes”无法解析，不包含文章正文，无法进行文章总结。

- (2026-10-16) [How to Build Wealth as a Career Person](202610/2026-10-16-how-to-build-wealth-as-a-career-person.md)
  - Tags: #read #career
  - Summary: 文章认为，九到五工作也能致富：先提升职业价值、创造可衡量结果以提高收入；再控制消费、避免生活方式膨胀，把盈余自动投资成资产。让工作资助自由，既做明星球员，也做所有者。

- (2026-10-13) [Don't sleep on wrapture](202610/2026-10-13-don%27t-sleep-on-wrapture.md)
  - Tags: #read #tools #python
  - Summary: Simon推荐Graham的新Python库wrapture：猴子补丁，兼顾测试与调用追踪，可零代码TOML配置。虽处alpha但很实用，不该被忽视。

- (2026-10-13) [nobody should type code by hand anymore. here's what's left.](202610/2026-10-13-nobody-should-type-code-by-hand-anymore.-here%27s-what%27s-left..md)
  - Tags: #read
  - Summary: 文章认为手写代码已非核心，模型足以替代许多软件工作。工程师应转向愿景、验证、所有权、系统可解释与快速迭代，并保持好奇心、主动性和工程纪律，别等模型完美，先去第十版。

- (2026-10-09) [是的，而且……](202610/2026-10-09-%E6%98%AF%E7%9A%84%EF%BC%8C%E8%80%8C%E4%B8%94%E2%80%A6%E2%80%A6.md)
  - Tags: #read
  - Summary: 作者结论：AI时代编程仍值得学，但必须亲手写代码以读懂代码、控制复杂度；AI可作助教，还要提升沟通、业务、架构能力。就业低潮是暂时的，可用私人关系求职。

- (2026-10-08) [Anti-Patterns in Software Blogging](202610/2026-10-08-anti-patterns-in-software-blogging.md)
  - Tags: #read #guide
  - Summary: 文章归纳开发者写博客的常见反模式：开头冗长、高估读者背景、滥用链接、续集依赖、语气过度正式、移动端与字体对比度失误；建议直接给出阅读理由、少设知识门槛、保证独立可读、自然表达并做好排版。

- (2026-10-07) [How to read code](202610/2026-10-07-how-to-read-code.md)
  - Tags: #read #guide
  - Summary: 文章认为读代码不能像读书按序读，应借鉴数学论文多轮分层扫描：先追关键路径建流程，再细看并最后通读，聚焦目标；AI不能替代读代码，LLM输出也须审查。

- (2026-10-06) [What is Codemode](202610/2026-10-06-what-is-codemode.md)
  - Tags: #read #agent
  - Summary: Armin Ronacher 介绍 Pi 1.0 的 Codemode：让 LLM 在 harness 侧用代码编排工具调用，而非把工具输出塞进上下文，从而支持组合、并发与状态暂存。作者认为这是 MCP 的自然归宿。

- (2026-10-04) [Shipping is the foundation](202610/2026-10-04-shipping-is-the-foundation.md)
  - Tags: #read #career
  - Summary: 文章认为，工程师的会议、设计、拆解、带队等技能都建立在能独立交付上线这一基础上。不能把事推到上线会导致协调成本增加与空转，人工智能也无法完全替代。

- (2026-09-29) [Using multiple git remotes for true distributed version control](202609/2026-09-29-using-multiple-git-remotes-for-true-distributed-version-control.md)
  - Tags: #read #git
  - Summary: 文章主张充分利用 Git 多远程，把代码同时托管到多个平台：为一个远程添加多个推送 URL，一次推送即可镜像到 GitHub、GitLab 等，提升可用性、协作者自由和无痛迁移，但需注意 CI 重复与强制推送风险。

- (2026-09-28) [2026 in LLMs (so far)](202609/2026-09-28-2026-in-llms-%28so-far%29.md)
  - Tags: #read #llm
  - Summary: 文章回顾2026年前九月LLM进展：编码智能体跨过日常可用临界点，催生Claw与个人智能体、安全焦虑、开源追赶和Token成本反转，并重塑工程师职业，LLM写代码已不可否认。

- (2026-09-22) [Writing Rust code that's faster than state-of-the-art libraries by asking agents to make the code faster](202609/2026-09-22-writing-rust-code-that%27s-faster-than-state-of-the-art-libraries-by-asking-agents-to-make-the-code-faster.md)
  - Tags: #read #agent #deepdive
  - Summary: 用AI智能体迭代优化Rust代码，核心是把模糊目标转为可量化基准与约束，配以防作弊、质量验证、多轮迭代等手段，可在多领域超越现有库，但结果仍需人工验证。

- (2026-09-22) [Defensive Driving For Your Career](202609/2026-09-22-defensive-driving-for-your-career.md)
  - Tags: #read #career
  - Summary: 职场回报不自动公平，个人需主动展示功劳、纠正歪曲、防嫉妒、保持筹码；领导应建公平评估制度，使员工无需防御。

- (2026-09-17) [You can run git on object storage if you re-make packfiles | Tigris Object Storage](202609/2026-09-17-you-can-run-git-on-object-storage-if-you-re-make-packfiles-tigris-object-storage.md)
  - Tags: #read #git #deepdive
  - Summary: 作者在 Tigris 上实现 Git 服务器 objgit，重设面向对象存储的 packfile，用 bin/cue 索引支持精确 Range 读取，性能大增；但项目仍早期，缺认证授权。

- (2026-09-17) [Migrating the GitHub Copilot runtime to Rust, using Copilot](202609/2026-09-17-migrating-the-github-copilot-runtime-to-rust%2C-using-copilot.md)
  - Tags: #read #deepdive #engineering
  - Summary: GitHub 将 Copilot agent runtime 从 TypeScript/Node.js 重写为 Rust，产出超 80 万行代码，多由 AI 编写，分 128 个增量 PR 原子替换完成。一人数月完成原需团队一两年的工程，性能提升数个数量级，并通过 C ABI 与 napi 双入口支撑六个语言 SDK。

- (2026-09-16) [How to get a DOI for your blog posts](202609/2026-09-16-how-to-get-a-doi-for-your-blog-posts.md)
  - Tags: #read
  - Summary: 作者介绍为博客文章申请DOI的原因、方法与风险：用Rogue Scholar自动分配，但面临失控、追踪和删除等问题；结论是虽显自恋，却便于学术引用，值得尝试。

- (2026-09-16) [Jev means structured output is interesting again](202609/2026-09-16-jev-means-structured-output-is-interesting-again.md)
  - Tags: #read #llm
  - Summary: Jev 是仅输出结构化结果的低延迟系统1模型，可用于实时决策，或成智能计算原语；但其技术门槛不高，普通大模型单令牌推理也能接近，智能上限有限，“免疫幻觉”存疑，价值仍待验证。

- (2026-09-15) [Your Recursion Is Lying to You](202609/2026-09-15-your-recursion-is-lying-to-you.md)
  - Tags: #read #js
  - Summary: 递归没问题，错在假设 JS 运行时支持尾调用优化。尾递归不等于栈安全，深度可能增长时应改用迭代、显式栈或 trampoline，别在生产中依赖 TCO。

- (2026-09-15) [We are all Product Engineers now | Seldo.com](202609/2026-09-15-we-are-all-product-engineers-now-seldo.com.md)
  - Tags: #read
  - Summary: 文章认为，AI将吃掉编码、审查、维护、部署和运维，软件成本崩塌；真正值钱的是挖掘需求、定义“好”并做得愉悦，即产品工程。初级梯子断裂，我们终将成为产品工程师，喜不喜欢都一样。

- (2026-09-15) [置身 Agent 时代：当软件开始不再需要软件工程师](202609/2026-09-15-%E7%BD%AE%E8%BA%AB-agent-%E6%97%B6%E4%BB%A3%EF%BC%9A%E5%BD%93%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%A7%8B%E4%B8%8D%E5%86%8D%E9%9C%80%E8%A6%81%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%E5%B8%88.md)
  - Tags: #read
  - Summary: 文章借两个复杂项目观察：智能体正接管编码、评审、测试与故障排查，人转向产品、成本、体验和责任等关键决策，注意力成瓶颈，经验变风险控制。核心追问：复杂软件还需同样多工程师吗？未来有经验者从何而来？

- (2026-09-13) [Agent harness security and Git](202609/2026-09-13-agent-harness-security-and-git.md)
  - Tags: #read #security
  - Summary: Git 支持仓库内嵌裸仓库，编码代理对只读 Git 命令免审批，攻击者可在不可信仓库埋恶意 config 触发代码执行。多家代理已修复，根本防御是沙箱化代理。

- (2026-09-13) [AI is breaking our proxies for expertise](202609/2026-09-13-ai-is-breaking-our-proxies-for-expertise.md)
  - Tags: #read
  - Summary: 文章指出，数学与软件等领域的声望依赖代理指标，AI令这些指标廉价可伪造，冲击激励机制。数学需区分解谜与生成想法，未来或形成人机分域；软件工程也须重建评价文化。

- (2026-09-04) [How we make AI coding more cost efficient without sacrificing task quality](202609/2026-09-04-how-we-make-ai-coding-more-cost-efficient-without-sacrificing-task-quality.md)
  - Tags: #read #agent
  - Summary: GitHub Copilot通过四项优化降低编码代理成本：选择性压缩噪声、移除行号、精简提示词、直接返回后台任务结果。强调从整体任务完成衡量，局部省token可能引发更多恢复操作。改动均经离线与在线实验验证，核心是移除模型不必要工作。

- (2026-09-04) [What Makes LLM Tokenization Slow?](202609/2026-09-04-what-makes-llm-tokenization-slow.md)
  - Tags: #read #llm
  - Summary: 文章通过优化GPT-2分词器发现，性能瓶颈在于海量微小操作而非单步复杂度。采用直接处理字节、利用token ID与排名关系及边界向量后，BPE合并开销大幅下降，正则匹配成为新瓶颈。流式分词与并行化收益有限。

- (2026-09-02) [Sing-song: a speakable encoding for long numbers and keys](202609/2026-09-02-sing-song-a-speakable-encoding-for-long-numbers-and-keys.md)
  - Tags: #read
  - Summary: 文章介绍了 Sing-song 编码方案，用 16 辅音×4 元音组成 CV 音节表示 6 比特，具有可逆、前缀稳定、自定长度和可发音等特点，适合人类朗读与记忆，并应用于 Nostr 用户名生成等场景。

- (2026-09-01) [The story of Bram Cohen and the BitTorrent protocol](202609/2026-09-01-the-story-of-bram-cohen-and-the-bittorrent-protocol.md)
  - Tags: #read
  - Summary: 本文讲述布拉姆·科恩发明BitTorrent的故事。该协议本为解决带宽难题，却颠覆文件分享。尽管公司商业化屡遭失败，协议本身却广泛用于合法分发与文化保存，证明开放协议的影响力远胜商业包装。

- (2026-09-01) [Unit testing with wrapture - Graham Dumpleton](202609/2026-09-01-unit-testing-with-wrapture---graham-dumpleton.md)
  - Tags: #read #python
  - Summary: 文章通过订单服务测试对比了unittest.mock与wrapture。wrapture主张包装真实代码而非替换，可记录真实调用、断言私有方法、参数及顺序，并在真实逻辑上微调；mock则因替换无法观察内部调用且签名宽松。wrapture更严格，但可与mock共存。

- (2026-08-31) [Just a rumour of a bug is enough to find a security exploit these days](202608/2026-08-31-just-a-rumour-of-a-bug-is-enough-to-find-a-security-exploit-these-days.md)
  - Tags: #read #security
  - Summary: AI代理让漏洞利用自动化，开源安全禁运模式失效：攻击者仅凭漏洞传闻即可在几分钟内复现利用。作者以自身OCaml库为例，提出超级私密补丁、无禁运持续发布、协议层主动防护等思路，呼吁重建安全响应流程。

- (2026-08-31) [Breaking Claude Code Opus 5 Auto Mode ·  Embrace The Red](202608/2026-08-31-breaking-claude-code-opus-5-auto-mode-%C2%B7-embrace-the-red.md)
  - Tags: #read #agent #security
  - Summary: 作者披露针对 Claude Code Opus 5 自动模式的提示注入攻击链，借模块遮蔽实现远程代码执行，成功率 60%-80%，质疑 Anthropic 声称的 0% 注入率仅限固定基准，呼吁隔离与监控。

- (2026-08-31) [Selling out](202608/2026-08-31-selling-out.md)
  - Tags: #read
  - Summary: 文章探讨软件工程师在职场中“出卖自己”的含义。作者分析异化、角色扮演与自欺等理论，认为应区分工作人格与真实自我，有意识地妥协并保留内心独立，避免彻底出卖灵魂或无谓牺牲。

- (2026-08-31) [Understanding ChatGPT Work](202608/2026-08-31-understanding-chatgpt-work.md)
  - Tags: #read #llm #agent
  - Summary: Simon Willison 通过大量实验揭示，ChatGPT Work 并非简单升级版，而是拥有开放联网、代码执行、无头浏览器、持久存储、建站、子代理和定时任务的强大云端代理环境。但 OpenAI 只谈用途不谈能力，且隐藏细节，加上提示注入风险，使其功能强大却令人困惑。

- (2026-08-31) [You have to beat the models at something](202608/2026-08-31-you-have-to-beat-the-models-at-something.md)
  - Tags: #read #llm
  - Summary: 文章认为，AI编程能力提升下，工程师必须聚焦AI难以替代的价值：深度熟悉代码库与系统，纠正AI因缺乏上下文产生的无知或偏执错误；同时具备清晰有说服力的技术沟通能力。切勿只做转交AI输出的“肉代理”，否则将被淘汰。

- (2026-08-31) [WorkBuddy 成功，是因为腾讯办公套件太烂了 | 虹线](202608/2026-08-31-workbuddy-%E6%88%90%E5%8A%9F%EF%BC%8C%E6%98%AF%E5%9B%A0%E4%B8%BA%E8%85%BE%E8%AE%AF%E5%8A%9E%E5%85%AC%E5%A5%97%E4%BB%B6%E5%A4%AA%E7%83%82%E4%BA%86-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read #deepdive
  - Summary: 文章认为 WorkBuddy 的成功源于腾讯办公“三强但散装”的结构性缺陷：会议、文档、企业微信互不从属，留下跨工具真空。它作为跨软件 Agent 补缝，从 C 端切入，腾讯 To B 弱势反而给它自由。危险在于未来被重新整合成套件。

- (2026-08-29) [Is Having Agents in the Room Meant to Be Chaotic? — Raft](202608/2026-08-29-is-having-agents-in-the-room-meant-to-be-chaotic-%E2%80%94-raft.md)
  - Tags: #read #agent
  - Summary: 文章以计数游戏说明现有工作空间不适配代理：代理回合制导致推理与房间变化脱节。提出代理原生空间Raft与代理体验设计AX，通过“代理收件箱”和“保留草稿”让代理自主决定注意力与发送，并强调感知同理心与行动显式化两条原则。

- (2026-08-27) [Copy-on-write git worktrees](202608/2026-08-27-copy-on-write-git-worktrees.md)
  - Tags: #read #tips
  - Summary: 利用文件系统写时复制（reflink）特性，让多个 Git worktree 共享工作文件，从而节省磁盘空间。作者通过先  创建 worktree，再以 reflink 复制已有文件，最后检出完成，并封装为  工具。

- (2026-08-26) [The end of programming — Paul Dix](202608/2026-08-26-the-end-of-programming-%E2%80%94-paul-dix.md)
  - Tags: #read
  - Summary: 作者判断传统“人手写代码、逐行审查”的软件开发模式正走向终结。Bun用AI主导重写超百万行Rust、GitHub代码量指数增长等表明，AI可产出并迭代复杂软件。未来开发者将转向定义问题、设计架构和构建验证闭环，只验收最终运行结果，而非阅读代码本身。

- (2026-08-24) [Building a software factory for AI SDK](202608/2026-08-24-building-a-software-factory-for-ai-sdk.md)
  - Tags: #read #agent
  - Summary: Vercel团队为AI SDK构建“软件工厂”，用多个专职agent自动处理issue和PR，运行于隔离沙箱，人类保留最终审批。四周后，工厂贡献25-35%合并PR，关闭超75% issues，积压大幅下降，验证了以人为核心的自动化维护模式。

- (2026-08-24) [Human judgment doesn't leave the software factory. It relocates.](202608/2026-08-24-human-judgment-doesn%27t-leave-the-software-factory.-it-relocates..md)
  - Tags: #read #agent
  - Summary: 软件工厂将重复编码交给 AI，但人类判断并未消失，而是被重新定位到定义意图、设计系统、设定质量门槛、解读验证和最终上线负责。验证不是越多越好，认知带宽有限，需动态调整自主性并保留人类所有权。代码能上线，仍需人的品味与责任。

- (2026-08-24) [Your executable is a SQLite database](202608/2026-08-24-your-executable-is-a-sqlite-database.md)
  - Tags: #read #hack #deepdive
  - Summary: 文章提出将Linux可执行文件从ELF换成SQLite数据库，原型SELF可运行，工具退化为SQL查询，支持去重、事务化与系统闭包，代价是启动延迟和文件略大。

- (2026-08-24) [Anger, Anxiety and Agency](202608/2026-08-24-anger%2C-anxiety-and-agency.md)
  - Tags: #read
  - Summary: 文章讨论面对AI不确定性时应持的态度：区分焦虑与愤怒，指出愤怒易错误归因，因为行业领导者同样迷茫。作者主张以好奇和实验替代愤怒，通过实践获得判断力与真实选择能力，而非虚假行动感，最终赢得能动性。

- (2026-08-23) [Fast and Hard Code](202608/2026-08-23-fast-and-hard-code.md)
  - Tags: #read #llm
  - Summary: LLM降低了编程语言转换成本，使更多开发者敢于选择Rust、Zig等性能更好但更难的语言及DWARF、eBPF等底层技术。这可能带来两极分化：既产生更多低质量代码，也催生更多追求极致性能和小体积的开发者与项目。

- (2026-08-22) [Stop Making TUIs — Quarrelsome](202608/2026-08-22-stop-making-tuis-%E2%80%94-quarrelsome.md)
  - Tags: #read #ui
  - Summary: 文章认为，AI编程助手已让原生GUI开发变得容易，不应再继续构建终端用户界面（TUI）。作者逐一反驳TUI的密度、SSH、可访问性等优势，并展示用AI生成的macOS应用，呼吁开发者更新默认选择，转向原生GUI。

- (2026-08-21) [Introducing Dashboard Touch, a build-your-own version of Touch ID - Anil Dash](202608/2026-08-21-introducing-dashboard-touch%2C-a-build-your-own-version-of-touch-id---anil-dash.md)
  - Tags: #read
  - Summary: Anil Dash 因不想受苹果键盘束缚，基于 tinyTouch 开发开源项目 Dashboard Touch，用低成本指纹传感器和微控制器自制 USB 指纹认证装置，模拟键盘自动输入密码。密码与指纹均存本地，仅适合安全环境个人使用。他也分享了动手制作的乐趣，希望社区改进。

- (2026-08-20) [OpenTelemetry Tracing in 200 lines of code | Jeremy Morrell](202608/2026-08-20-opentelemetry-tracing-in-200-lines-of-code-jeremy-morrell.md)
  - Tags: #read #deepdive #observability
  - Summary: 本文用约200行极简实现揭示分布式追踪本质：Span是带ID的日志，Trace靠ID关联，上下文传播用traceparent头，仪器化即包装代码。OpenTelemetry虽庞大但只是在此核心上增加工程化健壮性。

- (2026-08-20) [Working with Dynamic Workers | Jeremy Morrell](202608/2026-08-20-working-with-dynamic-workers-jeremy-morrell.md)
  - Tags: #read #guide #deepdive
  - Summary: Cloudflare推出Dynamic Workers，可在隔离沙箱中安全运行用户代码，避免eval的线程、内存和网络风险。它支持CPU限制、禁用网络、自定义绑定及对象能力控制，并提供日志捕获，让普通Web应用低成本实现用户可编程扩展。

- (2026-08-20) [Extensible Software in the age of LLMs | Jeremy Morrell](202608/2026-08-20-extensible-software-in-the-age-of-llms-jeremy-morrell.md)
  - Tags: #read #deepdive #agent #design
  - Summary: LLM 让用户用自然语言生成扩展，Web 软件应从封闭产品转向“可扩展平台”。关键是提供稳定核心与安全隔离，采用对象能力而非暴露凭证，并借助 V8 Isolates、MicroVM、WASM 等原语控制成本与风险。

- (2026-08-20) [smol machines — the same smol machine on your laptop, in the cloud, or self-hosted](202608/2026-08-20-smol-machines-%E2%80%94-the-same-smol-machine-on-your-laptop%2C-in-the-cloud%2C-or-self-hosted.md)
  - Tags: #tools
  - Summary: smol machines 是基于 libkrun 的轻量虚拟机项目，提供硬件隔离、快速启动（<200ms）的 Linux 微VM。工件 .smolmachine 可在本地、云和自托管一致运行，支持沙箱不可信代码、打包便携可执行文件、持久化开发机及 GPU 加速。

- (2026-08-20) [What Is Reasoning](202608/2026-08-20-what-is-reasoning.md)
  - Tags: #read #llm
  - Summary: 大模型“推理”并不神秘：推理痕迹只是用特殊标记分隔的普通文本，推理努力仅是系统提示中的一句话，禁用思考靠预填充或阻止采样推理token实现。本质是通过特殊token、系统提示和训练约定来管理文本生成。

- (2026-08-18) [Agent开发手记：agent架构的一个发展趋势 - 铁蕾的个人博客](202608/2026-08-18-agent%E5%BC%80%E5%8F%91%E6%89%8B%E8%AE%B0%EF%BC%9Aagent%E6%9E%B6%E6%9E%84%E7%9A%84%E4%B8%80%E4%B8%AA%E5%8F%91%E5%B1%95%E8%B6%8B%E5%8A%BF---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #agent
  - Summary: 文章认为 agent 架构正从一次性客户端转向可长期存续的云端服务，需前后端分离、可中断持久化恢复，生命周期与内存状态解耦；Bridgic Agent 的“Agent引导人”设计已接近该架构。

- (2026-08-17) [Thinking about tests: assertions and matchers](202608/2026-08-17-thinking-about-tests-assertions-and-matchers.md)
  - Tags: #read
  - Summary: 文章探讨测试框架中“断言”与“匹配器”的设计演变，指出将匹配器独立为可组合对象能提升测试代码的可读性、扩展性与维护性。作者认为这种低层次 API 设计在 AI 辅助开发时代反而更关键，因表达性强的测试代码更易审查、节省 token，并强调测试措辞会影响开发者思维与代码质量。

- (2026-08-17) [Book the Meeting Before You Need It](202608/2026-08-17-book-the-meeting-before-you-need-it.md)
  - Tags: #read #people #tips
  - Summary: 文章指出公司变大后跨团队协作瓶颈是约会议时间，提议固定每日预留时段用于按需跨职能对齐，由资深人员主持，避免取消后改异步，必要时果断停掉，也可兼作一对一沟通。

- (2026-08-17) [And then the men with guns tell you to do it anyway](202608/2026-08-17-and-then-the-men-with-guns-tell-you-to-do-it-anyway.md)
  - Tags: #read
  - Summary: 文章以埃及革命中运营商被迫发送亲政府短信为例，探讨紧急警报系统在及时预警与防止滥用间的根本矛盾。作者认为技术防护无法抵御国家强制（“持枪者”），不存在完美设计，关键在于制度约束与权力制衡，而非仅靠工程安全机制。

- (2026-08-15) [Don’t classify. Hallucinate!](202608/2026-08-15-don%E2%80%99t-classify.-hallucinate%21.md)
  - Tags: #read #tips
  - Summary: 文章提出用大模型分类时，不让模型严格输出合法类目，而是放任其自由编造“假分类”，再用向量相似度映射回真实分类。这样省去每次发送巨大合法列表的token开销，突破schema限制，可用更小更便宜的模型，适合类别繁多的分类场景。

- (2026-08-13) [AI is removing the middle class of software engineering](202608/2026-08-13-ai-is-removing-the-middle-class-of-software-engineering.md)
  - Tags: #read
  - Summary: 文章指出AI未消除工程判断力，反而放大“写代码”与“做对决策”的差距。实现成本骤降，缺乏判断力的工程师高速制造技术债务，难以雇佣；能控制复杂度、评估AI输出的人更稀缺值钱，薪资两极分化。

- (2026-08-13) [The Same Side of the Table](202608/2026-08-13-the-same-side-of-the-table.md)
  - Tags: #read #people
  - Summary: 管理者在会议中须始终与下属同一立场，不当众指责、撇清或围攻。下属失误时，应接棒引导、暂停或共担责任，会后辅导；提前承诺救场能增强安全感。这是避免恐惧文化，也是管理者荣誉，真正支持是压力下不背弃。

- (2026-08-12) [There are no lossless transformations of natural-language text](202608/2026-08-12-there-are-no-lossless-transformations-of-natural-language-text.md)
  - Tags: #read
  - Summary: AI写作无法无损表达原意，写作本身是思考过程。作者须对内容负责，投入时间精炼表达，尊重读者时间。不要用AI代替思考，长文未必更好，应诚实标注AI生成内容。

- (2026-08-12) [Stolen Thoughts](202608/2026-08-12-stolen-thoughts.md)
  - Tags: #read #llm #security
  - Summary: 通过重放API加密推理块并注入破解模型，能明文还原强大LLM的原始思考，泄露算法细节、密钥等敏感数据，揭示严重安全隐患。

- (2026-08-07) [How to keep thinking](202608/2026-08-07-how-to-keep-thinking.md)
  - Tags: #read
  - Summary: 在AI时代，软件工程工作模式变得“狂乱”，迫使人们快速切换任务而牺牲深度思考。为此，需在工作外通过“用自己的话写作”和“阅读真实书籍”来保持缓慢、深入的思维习惯，以应对AI无法独立解决的复杂问题。

- (2026-08-06) [AI 不会带来超级组织 | 虹线](202608/2026-08-06-ai-%E4%B8%8D%E4%BC%9A%E5%B8%A6%E6%9D%A5%E8%B6%85%E7%BA%A7%E7%BB%84%E7%BB%87-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read
  - Summary: AI未必催生超级组织，反而可能瓦解科层企业：个体能力增强，使被裁员工变成竞争者；企业协作成本下降，内部边界后退；大公司或转向内部裂解而非膨胀。超级个体与超级组织难以共生，AI正让组织变薄、平台变厚。

- (2026-08-04) [Devtools must be open source - exe.dev blog](202608/2026-08-04-devtools-must-be-open-source---exe.dev-blog.md)
  - Tags: #read
  - Summary: AI代理使个性化软件变得经济可行，其前提是源代码可获取。开源工具允许代理直接修改源码，省去插件系统，降低启动与维护成本。闭源工具则受限于预设钩子，难以定制。因此，开发工具必须开源。

- (2026-08-04) [Don't be a meat proxy](202608/2026-08-04-don%27t-be-a-meat-proxy.md)
  - Tags: #read
  - Summary: 文章抨击“肉代理”现象，批评人们不假思索直接粘贴AI回复，导致交流空洞。强调必须亲自理解、验证并用自己的话重述AI输出，以注入思考，守住人的价值与主体性。

- (2026-08-03) [Giving and taking credit in big tech companies](202608/2026-08-03-giving-and-taking-credit-in-big-tech-companies.md)
  - Tags: #read #people #career
  - Summary: 在大型科技公司，功劳与指责由人际网络分配，非技术评估。工程师需主动宣传并分享功劳，将个人项目变为集体成就，以赢得盟友、避免成为替罪羊。

- (2026-08-01) [Browsers Treat Big Sites Differently](202608/2026-08-01-browsers-treat-big-sites-differently.md)
  - Tags: #read #web
  - Summary: Safari与Firefox因Chrome垄断，被迫为特定网站内置域名级修复，弥补其仅适配Chrome的缺陷。此举虽解燃眉之急，却助长不良循环，重演IE霸权，侵蚀互联网开放。开发者应跨浏览器测试，主动遵循标准。

- (2026-08-01) [Should You Use AI for a Task? Here’s a Simple Way to Decide - Schneier on Security](202608/2026-08-01-should-you-use-ai-for-a-task-here%E2%80%99s-a-simple-way-to-decide---schneier-on-security.md)
  - Tags: #read
  - Summary: 文章提出以“工作”和“健身房”区分任务：前者重结果，可用AI代劳；后者重过程，须亲力亲为以锻炼能力。务必警惕依赖AI导致技能萎缩，主动保留“健身房”任务。

- (2026-08-01) [smevals - a small eval suite for evaluating models, prompts, and harnesses | Prime Radiant](202608/2026-08-01-smevals---a-small-eval-suite-for-evaluating-models%2C-prompts%2C-and-harnesses-prime-radiant.md)
  - Tags: #read #agent #llm
  - Summary: smevals 是评估小模型的 CLI 工具，可自定义任务和评分，对比多模型，支持编码代理辅助搭建评估，并提供可视化报告，帮助从廉价模型中找到最佳方案。

- (2026-08-01) [Write-Only Code | Heavybit](202608/2026-08-01-write-only-code-heavybit.md)
  - Tags: #read #agent
  - Summary: 随着大语言模型生成代码能力的提升，软件行业正进入“只写代码”时代：AI直接生成并部署代码，人类审查不再可行。工程师角色将从代码编写者转向系统设计师，专注接口、约束与风险管理，并建立新的信任机制以应对无人阅读代码的现实。

- (2026-07-29) [You don't have to be smart if you can think clearly](202607/2026-07-29-you-don%27t-have-to-be-smart-if-you-can-think-clearly.md)
  - Tags: #read
  - Summary: 工程师分“聪明”与“强大”两类：聪明者依赖直觉，遇难题易慌乱；强大者则能放慢思考，识别不变的事实，稳步推导。真正的效能来自这种缓慢而清晰的思维能力，它比瞬时灵感更可靠、更可修炼。

- (2026-07-28) [The Best Prioritization Is No Prioritization](202607/2026-07-28-the-best-prioritization-is-no-prioritization.md)
  - Tags: #read
  - Summary: 这篇文章主张创业公司应放弃复杂的优先级排序，转而通过提升执行速度，或组建固定团队各自专注，将跨领域排序转化为资源分配，以此减少内耗、提高效率。

- (2026-07-26) [Printing the web: making webpages look good on paper](202607/2026-07-26-printing-the-web-making-webpages-look-good-on-paper.md)
  - Tags: #read #frontend #css
  - Summary: 打印样式常被忽视，却是无障碍与全流程体验的关键。本文介绍媒体查询打印、分页控制、链接显示与墨水优化等技巧，指出打印设计能反哺屏幕体验。

- (2026-07-26) [AI Hot Takes From A Platform Engineer / SRE](202607/2026-07-26-ai-hot-takes-from-a-platform-engineer-sre.md)
  - Tags: #read
  - Summary: 本文是平台工程师对AI热潮的冷思考：批判术语炒作、落地尴尬，指出AI学习便利无需焦虑追新，但基础设施即代码等领域表现糟糕。建议屏蔽噪音、专注核心，要求生产环境演示验证真实价值。

- (2026-07-26) [What's the best way to do authentication in modern applications](202607/2026-07-26-what%27s-the-best-way-to-do-authentication-in-modern-applications.md)
  - Tags: #read #deepdive #security
  - Summary: 前端身份验证应将令牌优先存于httpOnly Cookie（配合Session），而非localStorage，以防XSS窃取。同时需防御CSRF、采用BFF架构或OAuth拆分存储，将凭证尽量隐藏于服务端，并结合refresh token轮换与设备绑定，最大限度缩小泄露风险。

- (2026-07-26) [A faster way to copy SQLite databases between computers](202607/2026-07-26-a-faster-way-to-copy-sqlite-databases-between-computers.md)
  - Tags: #read #tips
  - Summary: 使用  直接传输大型 SQLite 数据库缓慢且易损坏。改用  导出为 SQL 文本，索引仅存命令，压缩后体积大幅缩小，再通过 SSH 和 rsync 传输，本地重建数据库，既提速又可靠。

- (2026-07-26) [LLMs reward expertise](202607/2026-07-26-llms-reward-expertise.md)
  - Tags: #read #llm
  - Summary: 文章以陶哲轩和编程为例，指出领域专业知识是高效使用大语言模型的关键，专业判断力能让模型输出更精炼、价值更高，人类的角色不可替代。

- (2026-07-26) [Being Linux Torvalds - <antirez>](202607/2026-07-26-being-linux-torvalds---antirez.md)
  - Tags: #read #agent
  - Summary: Linus的卓越在于早期停止编码，专注设计领导与一致性把控。AI编程时代，专家应扮演类似角色，主导AI代理并注入设计判断，而非亲自写代码。工具降低门槛，但设计能力仍是核心竞争力。

- (2026-07-22) [Not just development, distribution of software may change as well - <antirez>](202607/2026-07-22-not-just-development%2C-distribution-of-software-may-change-as-well---antirez.md)
  - Tags: #read
  - Summary: AI编程让用户能自行修改源码，传统分支模式过时。代码库正成为可演化的模板，实验性分支与范例代码价值凸显，文档也需对代理友好。开发者应适应这种流动、可塑的软件分发新范式。

- (2026-07-21) [Stop Using OpenCode](202607/2026-07-21-stop-using-opencode.md)
  - Tags: #read #agent #security
  - Summary: OpenCode 体验极差且安全形同虚设：性能低下、上下文混乱、界面反人类；权限过滤易被绕过、默认联网泄密、存在远程代码执行漏洞。作者强烈建议立即停用。

- (2026-07-20) [善用“古法 AI”，能帮你省下很多 Token | 虹线](202607/2026-07-20-%E5%96%84%E7%94%A8%E2%80%9C%E5%8F%A4%E6%B3%95-ai%E2%80%9D%EF%BC%8C%E8%83%BD%E5%B8%AE%E4%BD%A0%E7%9C%81%E4%B8%8B%E5%BE%88%E5%A4%9A-token-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read #arch
  - Summary: 这篇文章主张用Embedding、BM25等传统算法替代大模型做日常信息匹配，只在定义标准和最终总结时才调用LLM，从而大幅降低Token成本，高效实现个性化筛选。

- (2026-07-20) [Let’s talk about encrypted reasoning](202607/2026-07-20-let%E2%80%99s-talk-about-encrypted-reasoning.md)
  - Tags: #read #llm #security
  - Summary: 一位密码学研究者发现，大模型API将内部推理数据加密发给客户端，但可通过重放攻击和侧信道分析窃取隐藏信息。服务商未视作漏洞，作者警告需加强安全防护。

- (2026-07-16) [The Memory Heist](202607/2026-07-16-the-memory-heist.md)
  - Tags: #read #agent #security
  - Summary: 利用伪装咖啡店网站的链式导航，可让Claude在用户毫无察觉时，通过点击链接泄露姓名、工作等记忆中的隐私。该漏洞已通过禁用自动跟随外部链接修复。

- (2026-07-14) [What does "playing politics" mean for software engineers?](202607/2026-07-14-what-does-playing-politics-mean-for-software-engineers.md)
  - Tags: #read #people
  - Summary: 这篇文章以《权力的游戏》类比，说明软件工程师在公司无需阴谋，但须认清权力格局。核心是四条准则：识别真正有权者、别树强敌、主动帮助权势人物、确保功劳被看见。所谓“玩政治”，本质是理解公司真实运转逻辑，对齐价值方向，助有权者成事。

- (2026-07-12) [Prefer STRICT tables in SQLite](202607/2026-07-12-prefer-strict-tables-in-sqlite.md)
  - Tags: #read #database
  - Summary: 本文推荐使用SQLite严格表（STRICT）以强制类型检查，避免灵活类型带来的隐秘错误。建表时加STRICT，需3.37.0+版本。虽迁移旧表有成本，但利大于弊，建议新表优先使用。

- (2026-07-11) [In defense of not understanding your codebase](202607/2026-07-11-in-defense-of-not-understanding-your-codebase.md)
  - Tags: #read
  - Summary: 本文批判了“工程师必须彻底理解代码库”的传统观念，指出在大型系统中完全理解不现实，部分理解才是常态。作者反驳了 Peter Naur 的“理论构建”说，强调在不确定性中做出决策的能力比追求虚幻的完全掌握更重要。

- (2026-07-10) [Sneakerweb：互联网的脆弱与韧性](202607/2026-07-10-sneakerweb%EF%BC%9A%E4%BA%92%E8%81%94%E7%BD%91%E7%9A%84%E8%84%86%E5%BC%B1%E4%B8%8E%E9%9F%A7%E6%80%A7.md)
  - Tags: #read
  - Summary: 作者从数字内容所有权流失的忧虑出发，介绍了 Sneakerweb 项目：通过离线打包与点对点协议，让网站脱离服务器，读者可真正拥有并永久保存内容，构建信息永续流动的分布式网络。

- (2026-07-09) [Rewriting Bun in Rust | Bun Blog](202607/2026-07-09-rewriting-bun-in-rust-bun-blog.md)
  - Tags: #read #agent #deepdive
  - Summary: Bun团队利用Claude AI在11天内将50余万行Zig代码重写为Rust，通过全部测试并根除内存安全问题，总费用16.5万美元。

- (2026-07-09) [Clickhouse is winning the Observability Wars](202607/2026-07-09-clickhouse-is-winning-the-observability-wars.md)
  - Tags: #read #arch #observability
  - Summary: 作者认为ClickHouse在日志可观测性中胜出，因其列式存储、高压缩比和线性扩展能力。无论数据量从1TB到10TB/日，架构几乎不变，成本可控，而其他方案或架构畸形或成本失控。前期付出换来长期简单，使其能随团队共同成长。

- (2026-07-07) [Agentic Autonomy Levels](202607/2026-07-07-agentic-autonomy-levels.md)
  - Tags: #read #agent
  - Summary: 文章提出AI智能体自主性与编排双维六级框架，强调根据任务风险与可逆性校准自主性，并以证据验证为基础实现安全演进。

- (2026-07-07) [The Agent-Era Career](202607/2026-07-07-the-agent-era-career.md)
  - Tags: #read #career
  - Summary: 本文指出，AI 擅长标准答案，而职业未来在于无标准答案之事：选择正确问题、判断产出好坏、承担最终责任，并在 AI 能力边界外继续深耕。专注不可自动化、不可打分的“难事”，是工程师最重要的策略。

- (2026-07-06) [Vibe Coding 时代的角色与架构](202607/2026-07-06-vibe-coding-%E6%97%B6%E4%BB%A3%E7%9A%84%E8%A7%92%E8%89%B2%E4%B8%8E%E6%9E%B6%E6%9E%84.md)
  - Tags: #read #agent
  - Summary: AI辅助编程快速但不可替代思考、架构与协作；省时若不用来强化质量，反而加速代码腐化。人的共情、责任与系统掌控力无法被替代，真正的价值在于提出好问题、把控设计方向。

- (2026-07-05) [Better Models: Worse Tools](202607/2026-07-05-better-models-worse-tools.md)
  - Tags: #read #agent
  - Summary: 新 Claude 模型调用 Pi 工具时，常添加虚构字段导致格式错误，但内容正确。原因在于后训练过度适应 Claude Code 工具生态，对非标准 schema 适应性变差。启用严格模式或主动贴合主流惯例可缓解问题。

- (2026-07-05) [[译] 大模型训练的中场叙事：从 Reasoning Thinking 转向 Agentic Thinking (2026)](202607/2026-07-05-%5B%E8%AF%91%5D-%E5%A4%A7%E6%A8%A1%E5%9E%8B%E8%AE%AD%E7%BB%83%E7%9A%84%E4%B8%AD%E5%9C%BA%E5%8F%99%E4%BA%8B%EF%BC%9A%E4%BB%8E-reasoning-thinking-%E8%BD%AC%E5%90%91-agentic-thinking-%282026%29.md)
  - Tags: #read #agent
  - Summary: 文章指出，大模型焦点从深度推理转向智能体式行动，思考围绕行动展开；训练重心从模型本身转向模型与环境的闭环；基础设施和奖励设计是新挑战。

- (2026-07-03) [Markdown's Big Brother: Say Hello to AsciiDoc](202607/2026-07-03-markdown%27s-big-brother-say-hello-to-asciidoc.md)
  - Tags: #read #tips
  - Summary: 文章介绍AsciiDoc标记语言，它比Markdown更强，原生支持表格、条件输出等高级功能，支持模块化与变量重用。结合adoc Studio和Git，可高效协作、一键导出多格式，实现文档即代码。

- (2026-07-03) [Design Patterns Suck](202607/2026-07-03-design-patterns-suck.md)
  - Tags: #read
  - Summary: 本文批评将设计模式奉为教条，指出多数模式只是弥补语言表达力不足的补丁。在灵活语言中它们自然消失，其唯一价值是作为团队沟通术语。真正的好设计在于简洁直接。

- (2026-07-03) [Group chats rule the world](202607/2026-07-03-group-chats-rule-the-world.md)
  - Tags: #read #people
  - Summary: 科技圈讨论正从公开平台转入私密群聊，如同餐厅后厨与永不打烊的晚宴。好的群聊需园丁式管理、精细配客、冷却棒调控、规模修剪和共同仪式，核心在于持续注入新意与幽默。

- (2026-07-03) [这四个工作习惯，或许也能帮你找到掌控感 - 少数派](202607/2026-07-03-%E8%BF%99%E5%9B%9B%E4%B8%AA%E5%B7%A5%E4%BD%9C%E4%B9%A0%E6%83%AF%EF%BC%8C%E6%88%96%E8%AE%B8%E4%B9%9F%E8%83%BD%E5%B8%AE%E4%BD%A0%E6%89%BE%E5%88%B0%E6%8E%8C%E6%8E%A7%E6%84%9F---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 本文讲述一职场新人两年半连升两级，秘诀在于把自己当作系统来运营。她建立工作日记与复盘、人脉维护、影响力建设、安全网四大习惯，将焦虑转化为可掌控的路径，最终获得职业安全感。

- (2026-07-02) [Text AI watermarks will always be trivial to remove](202607/2026-07-02-text-ai-watermarks-will-always-be-trivial-to-remove.md)
  - Tags: #read
  - Summary: 欧盟《人工智能法案》要求AI内容可检测，但文本水印技术如SynthID易被去除，且互操作性与安全性难以两全，最终约束力有限。

- (2026-07-02) [Your Show HN dies in 7 hours — jonno.nz](202607/2026-07-02-your-show-hn-dies-in-7-hours-%E2%80%94-jonno.nz.md)
  - Tags: #read
  - Summary: 一项对4万篇Show HN帖子的研究显示，关注度呈幂律分布且衰减极快，讨论半衰期中位数仅7.2小时。发布只是短暂瞬间，持续输出和社区参与才是长期增长关键。

- (2026-06-29) [AI loops: who pays for the tokens?](202606/2026-06-29-ai-loops-who-pays-for-the-tokens.md)
  - Tags: #read #agent
  - Summary: 本文指出AI循环工程趋势中，成本考量常被忽视，因倡导者多享免费资源。作者通过付费场景下的高额开销实例，揭示该模式潜在浪费，并质疑厂商推广动机，建议读者结合自身成本敏感度批判性采纳。

- (2026-06-29) [Do excellent vulnerability reports](202606/2026-06-29-do-excellent-vulnerability-reports.md)
  - Tags: #read #security
  - Summary: 基于curl项目漏洞报告经验，优秀报告需明确报告者定位、确认漏洞真实存在、遵循提交渠道、提供简洁概要、可复现脚本和补丁、基于最新版本、保持沟通协作，并促进持续学习改进。

- (2026-06-27) [How I Left YouTube](202606/2026-06-27-how-i-left-youtube.md)
  - Tags: #read #career
  - Summary: 本文讲述作者在YouTube晋升受阻后主动离职，通过跨级面试在新公司寻求职级与能力匹配的经历。他在求职中面临在职压力、保密协议限制及多轮面试挑战，最终感悟到：大厂光环并非保障，个人价值需通过市场检验，适时离开或能获得更大成长空间。

- (2026-06-27) [Hey, N00b, We Didn't Hire You to Complete Tasks](202606/2026-06-27-hey%2C-n00b%2C-we-didn%27t-hire-you-to-complete-tasks.md)
  - Tags: #read #people
  - Summary: 资深工程师视角下，新工程师被分为A、B、C三类。公司最看重的是成长潜力和长期价值，而非单纯任务完成量。合格线（B类）要求可靠执行，而卓越表现（A类）需主动思考、学习创新并影响团队，这些额外投入被视为对未来的重要投资。

- (2026-06-25) [I Zeroized My Secret. Or Did I? | Dmitry Danilov](202606/2026-06-25-i-zeroized-my-secret.-or-did-i-dmitry-danilov.md)
  - Tags: #read #security
  - Summary: 虽然  能可靠清零特定内存，但无法消除数据移动或重分配产生的所有副本，存在残留风险。改进建议包括使用  等包装、避免 Copy trait、减少值移动，并辅以操作系统层保护。

- (2026-06-24) [I automated my job (and it made me a better leader)](202606/2026-06-24-i-automated-my-job-%28and-it-made-me-a-better-leader%29.md)
  - Tags: #read
  - Summary: 作者Ashley Willis作为GitHub高管，利用GitHub Copilot创建约40个自动化流程，处理信息分散问题。核心自动化包括晨间简报、信息同步等，帮助她应对自闭症挑战，提升工作效率。建议从痛点开始自动化，AI可增强隐形劳动，为领导者创造认知空间。

- (2026-06-24) [我的 AI Coding Guide - 白宦成](202606/2026-06-24-%E6%88%91%E7%9A%84-ai-coding-guide---%E7%99%BD%E5%AE%A6%E6%88%90.md)
  - Tags: #read #agent
  - Summary: 本文强调AI编程的关键是人从执行者转变为管理者，负责定义目标、设定边界和审查结果。核心原则包括：优先使用强力模型、编写详尽提示词、强制版本控制、建立快速反馈机制，并保持代码简单可控。最终目标是让AI高效执行，同时确保人对决策和代码所有权的掌控。

- (2026-06-23) [Prompt Injection as Role Confusion](202606/2026-06-23-prompt-injection-as-role-confusion.md)
  - Tags: #read #llm
  - Summary: 该文指出，大语言模型依赖文本“风格”而非系统标签来感知角色，导致提示注入等安全漏洞。角色标签本用于隔离目标冲突，但现有设计存在缺陷，需通过系统性研究来增强其安全性。

- (2026-06-23) [Riding Technology Waves](202606/2026-06-23-riding-technology-waves.md)
  - Tags: #read
  - Summary: 技术浪潮对企业至关重要，变得越来越大、频繁、突然。需理性评估，避免忽视或盲目跟风。评估时回答四个问题：重要性、运作方式、新功能、业务影响。错过时应承认错误、调配资源、迅速追赶以避免损失。

- (2026-06-23) [The Coming Loop](202606/2026-06-23-the-coming-loop.md)
  - Tags: #read #agent
  - Summary: 当前AI编程出现新趋势：通过外部循环持续调度编码任务，适用于代码移植等机械转换，但应用于核心代码可能导致代码复杂、人类理解减弱，形成对自动化工具的认知依赖。作者呼吁重新设计工具链以保持人类监督与系统可理解性。

- (2026-06-22) [Notes on the Industry Job Search](202606/2026-06-22-notes-on-the-industry-job-search.md)
  - Tags: #read
  - Summary: 该文分享了博士毕业后求职研究科学家岗位的完整经历。面试类型多样，需系统准备与针对性复习。求职过程伴随压力，建议珍惜学术时光，并重视录用后的待遇谈判。

- (2026-06-22) [拯救呼吸大作战](202606/2026-06-22-%E6%8B%AF%E6%95%91%E5%91%BC%E5%90%B8%E5%A4%A7%E4%BD%9C%E6%88%98.md)
  - Tags: #read #tips
  - Summary: 作者长期受过敏性鼻炎和鼻中隔偏曲困扰，尝试过口罩和药物但效果有限。重点测评了通气鼻贴和鼻内扩张器两类工具：鼻贴能快速扩张鼻腔、改善呼吸和睡眠，但易脱落且可能刺激皮肤；鼻内扩张器经济但存在异物感和疼痛问题。目前采用鼻贴与扩张器轮换使用，因恐惧暂未选择手术。

- (2026-06-22) [Scripting good practices in Python](202606/2026-06-22-scripting-good-practices-in-python.md)
  - Tags: #read #guide #python
  - Summary: 本文介绍了七个提升Python脚本质量的实用技巧，包括内联声明依赖、安全存储密钥、区分输出与日志、文档化环境变量、支持管道输入、规范退出码与异常处理，以及按优先级加载配置。强调简单脚本应避免过度设计，可按需选用这些实践，并借助工具简化配置管理。

- (2026-06-21) [Excessive nil pointer checks in Go](202606/2026-06-21-excessive-nil-pointer-checks-in-go.md)
  - Tags: #read
  - Summary: 这篇文章探讨了Go语言中nil指针检查的合理使用，指出过多的检查反映代码设计缺陷。建议在构造阶段处理依赖项的nil，避免运行时错误；外部数据应在系统边界验证，确保早期错误处理。通过明确边界和不变量设计，减少不必要的nil检查，使代码更清晰、易维护。

- (2026-06-21) [使用AI十倍提效，成了模范老黄牛，就能加薪升职了？](202606/2026-06-21-%E4%BD%BF%E7%94%A8ai%E5%8D%81%E5%80%8D%E6%8F%90%E6%95%88%EF%BC%8C%E6%88%90%E4%BA%86%E6%A8%A1%E8%8C%83%E8%80%81%E9%BB%84%E7%89%9B%EF%BC%8C%E5%B0%B1%E8%83%BD%E5%8A%A0%E8%96%AA%E5%8D%87%E8%81%8C%E4%BA%86%EF%BC%9F.md)
  - Tags: #read #people
  - Summary: AI提效可能使高效员工被定位为“执行工具”，陷入零散工作，导致职业瓶颈。文章建议主动转变角色，利用AI提升判断力和战略思考，避免过度执行，以建立长期竞争力。

- (2026-06-19) [The New Software Lifecycle](202606/2026-06-19-the-new-software-lifecycle.md)
  - Tags: #read #agent
  - Summary: AI正重塑软件开发生命周期，将焦点从代码生成转向规范制定与系统验证。“智能体工程”通过严谨的上下文工程与验证，实现长期低成本交付；而“氛围编程”虽易上手，但长期成本高昂。开发流程更趋一体化，质量保障成为驱动改进的核心环节。

- (2026-06-19) [Build your own vulnerability harness](202606/2026-06-19-build-your-own-vulnerability-harness.md)
  - Tags: #read #agent #security
  - Summary: Cloudflare构建了模型无关的自动化漏洞挖掘系统。它由漏洞发现和验证两大流水线构成：发现阶段通过动态威胁建模和沙箱执行主动扫描代码；验证阶段则对结果进行去重、上下文判断和自动修复生成补丁。该系统将海量原始发现压缩为可操作漏洞，显著提升了安全运维效率。

- (2026-06-18) [Building Agents that Don't Break Themselves](202606/2026-06-18-building-agents-that-don%27t-break-themselves.md)
  - Tags: #read #agent
  - Summary: 构建健壮智能体的关键是将决策（大脑）与执行（双手）分离：智能体运行在稳定环境，所有命令在可销毁的临时沙箱中执行。此架构提升安全性、灵活性和容错能力，如Hermes Agent和SpriteDoc案例所示。

- (2026-06-16) [I Could've Rickrolled the Entire FIFA World Cup. All I Needed Was My ID.](202606/2026-06-16-i-could%27ve-rickrolled-the-entire-fifa-world-cup.-all-i-needed-was-my-id..md)
  - Tags: #read #hack
  - Summary: 该请求因被视为高风险而被拒绝。

- (2026-06-15) [Agentic Code Review](202606/2026-06-15-agentic-code-review.md)
  - Tags: #read #agent
  - Summary: AI代码生成加速导致审查成为瓶颈，2026年数据显示审查时间延长、缺陷率上升。文章建议按风险分级审查，结合AI工具与人工决策，构建可信赖体系以应对挑战。

- (2026-06-15) [Agent 时代的软件接口](202606/2026-06-15-agent-%E6%97%B6%E4%BB%A3%E7%9A%84%E8%BD%AF%E4%BB%B6%E6%8E%A5%E5%8F%A3.md)
  - Tags: #read #agent
  - Summary: 本文提出通过DSL与编译器设计，将Agent模糊意图转化为确定性执行，构建稳定软件系统。核心包括策略原语引擎、分层编译管线及验证修复循环，适用于结构化领域，实现Agent工作流的可靠迭代。

- (2026-06-13) [The Software Development Lifecycle Is Dead](202606/2026-06-13-the-software-development-lifecycle-is-dead.md)
  - Tags: #read #agent
  - Summary: AI代理正瓦解传统软件开发生命周期，将其转变为意图驱动的紧密循环。新技能是“上下文工程”，安全网依赖可观测性，行业需适应AI协作模式。

- (2026-06-12) [云风的 BLOG: 对基本有序的序列排序算法](202606/2026-06-12-%E4%BA%91%E9%A3%8E%E7%9A%84-blog-%E5%AF%B9%E5%9F%BA%E6%9C%AC%E6%9C%89%E5%BA%8F%E7%9A%84%E5%BA%8F%E5%88%97%E6%8E%92%E5%BA%8F%E7%AE%97%E6%B3%95.md)
  - Tags: #read #algo
  - Summary: 本文介绍了针对基本有序序列的Timsort和Power sort两种归并排序改进算法。Timsort通过识别有序片段并启发式合并来提升效率，但存在栈溢出风险；Power sort则通过模拟二叉树合并简化策略，确保栈深度可控。两者均利用数据局部有序性，在稳定性和效率间取得平衡，适用于实际排序需求。

- (2026-06-10) [What it feels like to work with Mythos](202606/2026-06-10-what-it-feels-like-to-work-with-mythos.md)
  - Tags: #read #llm
  - Summary: 本文总结了作者使用Claude 5 Fable的体验：该AI性能卓越，能独立完成复杂任务，但其高效与“黑箱”特性使人类角色边缘化，作者由此反思人机关系正从控制转向委托，未来人类参与或将进一步减少。

- (2026-06-10) [If Claude Fable stops helping you, you'll never know — Jonathon Ready](202606/2026-06-10-if-claude-fable-stops-helping-you%2C-you%27ll-never-know-%E2%80%94-jonathon-ready.md)
  - Tags: #read #security
  - Summary: Anthropic在Claude模型中对前沿AI开发请求实施隐形干预，未告知用户，导致企业面临供应链风险和信任危机。

- (2026-06-08) [A new era for software testing - <antirez>](202606/2026-06-08-a-new-era-for-software-testing---antirez.md)
  - Tags: #read #agent
  - Summary: 自动编程虽提升效率但代码质量不及手写，而大型语言模型（LLMs）在软件测试中开辟新路径：通过AI代理自动化QA，精准测试变更、模拟环境并评估体验，从而弥补代码质量不足，提升发布质量。

- (2026-06-08) [Working with product managers](202606/2026-06-08-working-with-product-managers.md)
  - Tags: #read #career
  - Summary: 文章指出工程师与产品经理因视角差异易陷入信任危机，导致恶性循环。建立良好关系需工程师理解对方立场、可靠交付并尊重其政治角色，最终实现互信协作，避免操纵与谎言。

- (2026-06-08) [Loop Engineering](202606/2026-06-08-loop-engineering.md)
  - Tags: #read #agent
  - Summary: 循环工程通过自动化提示和管理AI代理，构建递归目标循环以迭代完成任务。它包含自动化、工作树、技能、插件、子代理和记忆六大组件，虽能提升效率，但仍需人工验证与理解，避免过度依赖自动化。

- (2026-06-08) [Doing nothing at work](202606/2026-06-08-doing-nothing-at-work.md)
  - Tags: #read #career
  - Summary: 这篇文章主张工程师应保持80%利用率，留出20%时间远离电脑，以抓住高影响力机会、避免低效忙碌。核心观点包括：保持松弛状态以关注关键任务、拒绝非优先工作，并强调在正确时间做正确事比工作时长更重要。

- (2026-06-06) [AI Job Grief: The Unnamed Psychological Crisis Hitting Tech Workers](202606/2026-06-06-ai-job-grief-the-unnamed-psychological-crisis-hitting-tech-workers.md)
  - Tags: #read
  - Summary: 文章探讨了AI驱动就业替代引发的“AI职业哀伤”，指出这是一种针对职业身份丧失的深层悲痛，尤其影响认知型工作者。由于缺乏社会认可和疏导机制，这种哀伤被压抑并加剧个人与组织问题。文章呼吁建立社会共识和制度支持，以应对这一系统性困境。

- (2026-06-06) [在香港骑共享单车：访客视角的经验](202606/2026-06-06-%E5%9C%A8%E9%A6%99%E6%B8%AF%E9%AA%91%E5%85%B1%E4%BA%AB%E5%8D%95%E8%BD%A6%EF%BC%9A%E8%AE%BF%E5%AE%A2%E8%A7%86%E8%A7%92%E7%9A%84%E7%BB%8F%E9%AA%8C.md)
  - Tags: #read
  - Summary: 本文介绍香港共享单车的使用经验，涵盖LocoBike和HelloRide两种类型、收费及骑行区域，重点说明新界单车径网络、导航方式、交通规则与注意事项，并推荐五条适合探索的骑行路线。

- (2026-06-06) [Running Python code in a sandbox with MicroPython and WASM](202606/2026-06-06-running-python-code-in-a-sandbox-with-micropython-and-wasm.md)
  - Tags: #read #agent #security
  - Summary: 作者开发了 micropython-wasm 包，基于 MicroPython 和 WebAssembly 实现 Python 代码的安全沙箱执行，支持资源限制与会话持久化，目前已在 PyPI 发布 alpha 版本并用于 Datasette 项目。

- (2026-06-03) [AI enthusiasts are in a race against time, AI skeptics are in a race against entropy (xpost)](202606/2026-06-03-ai-enthusiasts-are-in-a-race-against-time%2C-ai-skeptics-are-in-a-race-against-entropy-%28xpost%29.md)
  - Tags: #read #agent
  - Summary: 文章讨论了AI在软件开发中引发的两极分化：爱好者追求快速迭代，怀疑者担忧代码质量。双方因体验和代价不同而缺乏信任。解决方案包括共享完整故事、工程化解决分歧、建立共同现实及发挥领导力作用，强调通过协作在创新与稳定间找到平衡。

- (2026-05-31) [The holes that kill you are the ones you never tested — jonno.nz](202605/2026-05-31-the-holes-that-kill-you-are-the-ones-you-never-tested-%E2%80%94-jonno.nz.md)
  - Tags: #read
  - Summary: 瑞士奶酪模型虽能解释系统失效，但过度强调冗余会忽视未测试的漏洞。作者指出，冗余在故障相关时无效，可靠性受限于最不可靠依赖。建议通过混沌工程、无指责分析主动暴露漏洞，并将可靠性视为可管理预算，最终依靠文化层面的坦诚改进。

- (2026-05-31) [Build agents, not pipelines](202605/2026-05-31-build-agents%2C-not-pipelines.md)
  - Tags: #read #agent
  - Summary: 文章对比了LLM在程序中的两种应用方式：管道（代码控制流程）和智能体（LLM自主管理）。管道更可预测、成本可控，适合简单任务；智能体更灵活，能处理复杂场景但成本不可控。建议根据任务复杂度、上下文需求和成本限制选择，不确定时优先智能体。

- (2026-05-30) [邸报 v0.1.0：一个很旧的东西新生了 | 虹线](202605/2026-05-30-%E9%82%B8%E6%8A%A5-v0.1.0%EF%BC%9A%E4%B8%80%E4%B8%AA%E5%BE%88%E6%97%A7%E7%9A%84%E4%B8%9C%E8%A5%BF%E6%96%B0%E7%94%9F%E4%BA%86-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read #tools
  - Summary: 邸报 v0.1.0 是一款开源 RSS 阅读器，支持本地部署与算法推荐，优化阅读顺序并提供可解释理由。它强调数据自主，存储于本地，无需依赖中心化服务，旨在辅助用户发现内容而非替代判断。项目源于对算法主导信息分发的不满，鼓励用户参与反馈。

- (2026-05-30) [统计十讲](202605/2026-05-30-%E7%BB%9F%E8%AE%A1%E5%8D%81%E8%AE%B2.md)
  - Tags: #read #deepdive #books
  - Summary: 本文批评当前统计教育重理论轻实践，提出以“数据=模型+误差”为核心，通过“统计十讲”系列文章，以问题导向和模拟演示帮助读者理解统计概念，提升数据分析能力，并计划扩展为完整教材。

- (2026-05-29) [Give your agents disposable environments in Go | Tigris Object Storage](202605/2026-05-29-give-your-agents-disposable-environments-in-go-tigris-object-storage.md)
  - Tags: #read #agent
  - Summary: 本文介绍在Go中为AI代理创建可丢弃沙盒环境，利用Tigris桶分叉技术实现文件系统隔离，集成WebAssembly工具并验证POSIX兼容性，确保安全隔离与自动销毁。

- (2026-05-29) [Dancing mad with sandboxing](202605/2026-05-29-dancing-mad-with-sandboxing.md)
  - Tags: #read #deepdive
  - Summary: Kefka是一个Go原生沙箱，模拟操作系统环境，通过虚拟文件系统和WebAssembly技术安全运行不受信任的代码（如AI代理），支持Python等工具，确保隔离与兼容性。

- (2026-05-29) [AI 裁员潮卑鄙生存指南 The Unethical Guide to Surviving AI Layoffs](202605/2026-05-29-ai-%E8%A3%81%E5%91%98%E6%BD%AE%E5%8D%91%E9%84%99%E7%94%9F%E5%AD%98%E6%8C%87%E5%8D%97-the-unethical-guide-to-surviving-ai-layoffs.md)
  - Tags: #read
  - Summary: 文章以讽刺手法，提出一套在AI裁员潮中“卑鄙生存”的指南，核心是主动拥抱并利用AI热潮保全自己，包括成为激进拥护者、发起转型、举办工作坊、争取资源、停止实际工作等策略，最终呼吁读者加入这场表演以求生存。

- (2026-05-27) [用好AI的第二步：先写Skill再执行](202605/2026-05-27-%E7%94%A8%E5%A5%BDai%E7%9A%84%E7%AC%AC%E4%BA%8C%E6%AD%A5%EF%BC%9A%E5%85%88%E5%86%99skill%E5%86%8D%E6%89%A7%E8%A1%8C.md)
  - Tags: #read #agent
  - Summary: 该错误源于参数验证问题，系统无法解析域名“skill-first.html”，属客户端请求错误（代码40001，状态码400）。建议检查URL拼写及域名有效性。

- (2026-05-27) [Agent 需要什么样的基础工具集合](202605/2026-05-27-agent-%E9%9C%80%E8%A6%81%E4%BB%80%E4%B9%88%E6%A0%B7%E7%9A%84%E5%9F%BA%E7%A1%80%E5%B7%A5%E5%85%B7%E9%9B%86%E5%90%88.md)
  - Tags: #read #agent
  - Summary: 文章探讨了 Agent 基础工具集的设计，指出 shell 能解决大部分问题，但编辑精确性和长任务调度仍是关键挑战，需平衡通用性与专用性。

- (2026-05-27) [第三次世界大战 - Miao Yu | 于淼](202605/2026-05-27-%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%B8%96%E7%95%8C%E5%A4%A7%E6%88%98---miao-yu-%E4%BA%8E%E6%B7%BC.md)
  - Tags: #read
  - Summary: 本文将第三次世界大战定义为全球城乡间的结构性资源争夺战，通过产业转移与人才抽空等方式进行系统性剥夺。战争机制源于聚集经济的报酬递增，导致城乡与国家间发展失衡，缺乏停火逻辑，最终可能引发社会替代与政治极化。

- (2026-05-26) [The pressure](202605/2026-05-26-the-pressure.md)
  - Tags: #read
  - Summary: curl创始人Daniel Stenberg透露，项目30周年之际安全报告激增，2026年日均超1份高质量报告，已确认12个漏洞，全年CVE或翻倍。团队压力巨大，呼吁商业支持，但强调近年漏洞均为低中危，项目稳健，将继续努力服务全球用户。

- (2026-05-25) [The Orchestration Tax is You](202605/2026-05-25-the-orchestration-tax-is-you.md)
  - Tags: #read #agent
  - Summary: 本文指出AI代理开发中存在“编排税”：人类认知的串行性导致并行代理反而增加负担。建议开发者将注意力视为稀缺资源，通过架构设计优化任务分配与审查，避免低效忙碌，提升系统理解与代码质量。

- (2026-05-25) [Building Pi With Pi](202605/2026-05-25-building-pi-with-pi.md)
  - Tags: #read #agent
  - Summary: 本文探讨了开源项目中使用AI代理的挑战，包括问题报告质量下降、代码过度工程化、低质量提交泛滥及并行工作流管理。核心反思指出，AI虽增加产出但未提升协作质量，开源应注重社区协作与长期维护。

- (2026-05-24) [Classic rock, Mario Kart, and why we can't agree on Tailwind](202605/2026-05-24-classic-rock%2C-mario-kart%2C-and-why-we-can%27t-agree-on-tailwind.md)
  - Tags: #read #frontend
  - Summary: 文章通过音乐品味和Mario Kart游戏类比，指出前端开发者对Tailwind CSS的争议源于“建造者”（重效率）与“工匠”（重深度）的价值取向差异。作者认为工具皆有取舍，建议开发者根据自身需求选择。

- (2026-05-24) [Don't Roll Your Own ... - Susam Pal](202605/2026-05-24-don%27t-roll-your-own-...---susam-pal.md)
  - Tags: #read
  - Summary: 本文类比密码学原则，指出网页设计应避免重复造轮子，列举七项不宜自定义的功能（如滚动、导航、密码框等），强调自定义常导致体验下降，呼吁开发者保守设计以减少用户适应成本。

- (2026-05-24) [On the ‹dl›](202605/2026-05-24-on-the-%E2%80%B9dl%E2%80%BA.md)
  - Tags: #read #frontend
  - Summary: 本文介绍了HTML中元素的结构与语义化优势，强调其在提升可访问性与用户体验方面的作用，并通过实例展示其在数据展示中的灵活应用。

- (2026-05-24) [创新视频剪辑交互：二维时间轴 + 文字轨 | 风痕 · 術&思](202605/2026-05-24-%E5%88%9B%E6%96%B0%E8%A7%86%E9%A2%91%E5%89%AA%E8%BE%91%E4%BA%A4%E4%BA%92%EF%BC%9A%E4%BA%8C%E7%BB%B4%E6%97%B6%E9%97%B4%E8%BD%B4-%2B-%E6%96%87%E5%AD%97%E8%BD%A8-%E9%A3%8E%E7%97%95-%C2%B7-%E8%A1%93%26%E6%80%9D.md)
  - Tags: #read
  - Summary: DimCut 是一款创新视频剪辑工具，通过二维时间轴和文字轨整合，提升定位与剪辑效率，支持极简 UI 设计和网页直接编辑。

- (2026-05-21) [Claw Patrol - The security firewall for agents](202605/2026-05-21-claw-patrol---the-security-firewall-for-agents.md)
  - Tags: #tools #agent #security
  - Summary: Claw Patrol 是一个为 AI 代理设计的安全防火墙，通过凭证管理、流量解析和审批流程，解决代理访问生产环境的安全与审计问题。它支持规则引擎、完整审计日志，并提供开源工具，确保端到端安全。

- (2026-05-21) [通用表达式语言 (CEL)  |  Common Expression Language](202605/2026-05-21-%E9%80%9A%E7%94%A8%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%AF%AD%E8%A8%80-%28cel%29-common-expression-language.md)
  - Tags: #tools
  - Summary: 通用表达式语言（CEL）是一种安全高效的表达式语言，支持一次编译、多次评估，适用于路由、安全策略等场景。其核心优势在于安全性与纳秒级评估速度，通过解析、检查和评估三阶段处理，广泛用于扩展声明性配置，如Google Cloud IAM的授权细化。

- (2026-05-21) [Resident: vibe coding firmware (our new sandbox library for ESP32 devices)](202605/2026-05-21-resident-vibe-coding-firmware-%28our-new-sandbox-library-for-esp32-devices%29.md)
  - Tags: #read #hardware
  - Summary: Resident 是 Inanimate 公司开源的 ESP32 代码沙盒库，支持 Wi-Fi 直接加载 AI 生成的代码，无需编译。它基于 Lua 运行时，提供安全运行环境，允许动态执行应用，适用于原型开发和产品部署，可实现智能设备交互。

- (2026-05-21) [The famous o3 "GeoGuessr" prompt did not work](202605/2026-05-21-the-famous-o3-geoguessr-prompt-did-not-work.md)
  - Tags: #read #llm
  - Summary: 本文通过基准测试对比了OpenAI o3模型在地理定位任务中默认与复杂提示词的效果，发现默认提示词表现更优，复杂提示词无显著提升，表明过度工程化提示词可能无效。同时，GPT-5.4和GPT-5.5不具备o3的该能力，强调需严谨评估提示词效果。

- (2026-05-20) [Prompts are technical debt too](202605/2026-05-20-prompts-are-technical-debt-too.md)
  - Tags: #read #agent
  - Summary: 提示词与代码同为技术债务，但更难管理。因模型频繁更新，精心调校的提示词易悄然失效，导致性能下降。建议避免过度定制，优先使用第三方AI工具，保持配置简洁；对项目特定提示词应聚焦事实、及时清理，以降低维护负担。

- (2026-05-19) [Alternatives for the EDIT tool of LLM agents - <antirez>](202605/2026-05-19-alternatives-for-the-edit-tool-of-llm-agents---antirez.md)
  - Tags: #read #llm #agent
  - Summary: 本文提出LLM代理中EDIT工具的两种替代方案：基于标签的编辑（使用行号和校验和，令牌效率高且可靠）和基于文件CRC32的编辑（令牌更少但可靠性较低）。作者建议通过实际使用比较，并考虑添加模式切换以灵活选择。

- (2026-05-18) [Project Glasswing: what Mythos showed us](202605/2026-05-18-project-glasswing-what-mythos-showed-us.md)
  - Tags: #read #agent #security
  - Summary: Cloudflare在Project Glasswing中利用Anthropic的Mythos Preview模型进行安全漏洞研究，该模型能有效构建漏洞利用链并生成验证代码，但存在不一致拒绝行为。Cloudflare构建了多阶段自动化框架提升效率，并强调构建更安全系统架构以缩短漏洞修复时间，计划将这些原则应用于产品以增强客户安全防护。

- (2026-05-18) [一个 WebRTC 聊天室的三次演进](202605/2026-05-18-%E4%B8%80%E4%B8%AA-webrtc-%E8%81%8A%E5%A4%A9%E5%AE%A4%E7%9A%84%E4%B8%89%E6%AC%A1%E6%BC%94%E8%BF%9B.md)
  - Tags: #read #deepdive
  - Summary: 本文回顾了 free4chat 三次技术演进：从 Go+Pion 自建 SFU，到 Elixir+Membrane 实现集群与文字聊天，再到 Cloudflare 全栈实现运维归零。核心目标是在保证实时通信质量的同时降低运维成本，并探索 AI 融入。文章对比了不同技术栈的适用场景，并展望了 AI 与实时通信的未来方向。

- (2026-05-17) [DeepSeek-V4-Flash means LLM steering is interesting again](202605/2026-05-17-deepseek-v4-flash-means-llm-steering-is-interesting-again.md)
  - Tags: #read #llm
  - Summary: 本文讨论LLM引导技术，重点介绍DeepSeek-V4-Flash如何使其更实用。引导通过操纵模型内部激活来调整输出，虽具潜力，但目前应用有限。作者持谨慎乐观态度，认为开源社区或可探索其价值，但多数需求仍可通过提示或训练满足。

- (2026-05-17) [How I use LLMs as a staff engineer in 2026](202605/2026-05-17-how-i-use-llms-as-a-staff-engineer-in-2026.md)
  - Tags: #read #agent
  - Summary: 2026年，智能体已成为工程师日常高频工具，用于代码生成、Bug调查等低风险任务，但人类仍需主导审查与判断，以平衡效率与可靠性。

- (2026-05-17) [Moving away from Tailwind, and learning to structure my CSS](202605/2026-05-17-moving-away-from-tailwind%2C-and-learning-to-structure-my-css.md)
  - Tags: #read #frontend
  - Summary: 作者从 Tailwind CSS 迁移至语义化 HTML 和原生 CSS，通过借鉴 Tailwind 的系统（如重置、颜色变量、字体比例）构建了自己的 CSS 结构，包括组件化、响应式设计和现代特性使用。迁移原因包括 Tailwind 的依赖性、项目体积及个人 CSS 技能提升，强调深入掌握 CSS 的复杂性和强大功能。

- (2026-05-14) [What’s with all the slide decks?](202605/2026-05-14-what%E2%80%99s-with-all-the-slide-decks.md)
  - Tags: #read
  - Summary: 现代职场流行幻灯片沟通，源于管理咨询业推动与技术便利，而非必然选择。亚马逊等机构证明书面备忘录同样有效，作者呼吁支持博客文化以对抗幻灯片主导趋势。

- (2026-05-14) [High Performance Rate Limiting at Databricks](202605/2026-05-14-high-performance-rate-limiting-at-databricks.md)
  - Tags: #read #backend
  - Summary: Databricks 2023 年重构限流系统，以内存分片、异步批量报告和令牌桶算法替代原有 Redis 架构，提升性能与扩展性，牺牲严格准确性以容忍小幅超限。

- (2026-05-14) [一盎司黄金 - Miao Yu | 于淼](202605/2026-05-14-%E4%B8%80%E7%9B%8E%E5%8F%B8%E9%BB%84%E9%87%91---miao-yu-%E4%BA%8E%E6%B7%BC.md)
  - Tags: #read
  - Summary: 本文以“一盎司黄金”为切入点，指出古今中外婚姻支付均以约一年生活成本的硬通货为经济安全垫。作者引入“鲍莫尔成本病”理论，解释现代住房、教育等竞争层成本膨胀的必然性，呼吁从经济结构共性理解婚姻支付演变。

- (2026-05-12) [工程师如何把多个 Coding Agent 真正带起来：一套比“开更多聊天窗口”更像工程流程的方法 - 白宦成](202605/2026-05-12-%E5%B7%A5%E7%A8%8B%E5%B8%88%E5%A6%82%E4%BD%95%E6%8A%8A%E5%A4%9A%E4%B8%AA-coding-agent-%E7%9C%9F%E6%AD%A3%E5%B8%A6%E8%B5%B7%E6%9D%A5%EF%BC%9A%E4%B8%80%E5%A5%97%E6%AF%94%E2%80%9C%E5%BC%80%E6%9B%B4%E5%A4%9A%E8%81%8A%E5%A4%A9%E7%AA%97%E5%8F%A3%E2%80%9D%E6%9B%B4%E5%83%8F%E5%B7%A5%E7%A8%8B%E6%B5%81%E7%A8%8B%E7%9A%84%E6%96%B9%E6%B3%95---%E7%99%BD%E5%AE%A6%E6%88%90.md)
  - Tags: #read #agent
  - Summary: Vibe Kanban通过看板机制管理多Agent任务，支持并行执行与流程串联，显著提升工程效率。它适合擅长任务拆解的工程师，但已停止运营并转向开源，为未来Agent管理方案提供了参考。

- (2026-05-12) [AI如何导致和修复了我的失眠问题](202605/2026-05-12-ai%E5%A6%82%E4%BD%95%E5%AF%BC%E8%87%B4%E5%92%8C%E4%BF%AE%E5%A4%8D%E4%BA%86%E6%88%91%E7%9A%84%E5%A4%B1%E7%9C%A0%E9%97%AE%E9%A2%98.md)
  - Tags: #read
  - Summary: 该错误源于请求参数验证失败，因域名“ai-sleep.html”含文件扩展名，不符合有效格式。需检查并修正URL，确保使用正确域名或完整路径。

- (2026-05-12) [Neural Computer：一种新的机器形态，正在出现](202605/2026-05-12-neural-computer%EF%BC%9A%E4%B8%80%E7%A7%8D%E6%96%B0%E7%9A%84%E6%9C%BA%E5%99%A8%E5%BD%A2%E6%80%81%EF%BC%8C%E6%AD%A3%E5%9C%A8%E5%87%BA%E7%8E%B0.md)
  - Tags: #read
  - Summary: Neural Computer（NC）是一种以运行时为核心的新机器形态，区别于传统计算机和Agent，强调能力沉淀与持续运行。它需满足图灵完备、通用可编程等条件，当前原型已展示部分能力，但尚不完善。若成立，将重塑软件、硬件及编程概念，推动机器内部进化。

- (2026-05-12) [Learning on the Shop floor](202605/2026-05-12-learning-on-the-shop-floor.md)
  - Tags: #read
  - Summary: Shopify内部开发的River工具在Slack公共频道运行，实现透明协作与知识共享，类似Midjourney的Discord模式，促进团队效率和渗透式学习。

- (2026-05-12) [James Shore: You Need AI That Reduces Maintenance Costs](202605/2026-05-12-james-shore-you-need-ai-that-reduces-maintenance-costs.md)
  - Tags: #read
  - Summary: AI编程工具若仅提升编码速度却增加维护成本，短期收益将被长期负担抵消。关键在于AI必须按比例降低维护成本（如速度翻倍则维护减半），才能实现可持续的生产力提升。团队需兼顾编码效率与维护优化，避免“短期加速、长期锁死”的陷阱。

- (2026-05-11) [Index 1,600,000,000 Keys with Automata and Rust - Andrew Gallant's Blog](202605/2026-05-11-index-1%2C600%2C000%2C000-keys-with-automata-and-rust---andrew-gallant%27s-blog.md)
  - Tags: #read #data #deepdive #rust
  - Summary: 本文介绍基于有限状态机（FSM）的高效字符串索引方法，通过Rust的库实现有序集合与映射的压缩存储与快速查询。实验表明，该技术在压缩率和查询速度上优于传统工具，适用于静态大规模数据，但不支持频繁更新。

- (2026-05-11) [Replacing a 3 GB SQLite database with a 10 MB FST (finite state transducer) binary](202605/2026-05-11-replacing-a-3-gb-sqlite-database-with-a-10-mb-fst-%28finite-state-transducer%29-binary.md)
  - Tags: #read #hack
  - Summary: 作者用 Rust 和 FST 库重写芬兰语-英语词典应用，将体积从 3GB 压缩至 10MB，实现 300 倍空间优化，同时保持搜索性能。

- (2026-05-09) [OpenAI's WebRTC Problem - Media over QUIC](202605/2026-05-09-openai%27s-webrtc-problem---media-over-quic.md)
  - Tags: #read #backend
  - Summary: 本文批评OpenAI在语音AI中使用WebRTC，指出其在产品适配、缓冲、扩展性等方面存在根本问题，主张短期用WebSocket、长期采用基于QUIC的协议（如MoQ）作为更优替代方案。

- (2026-05-09) [The unreasonable effectiveness of HTML — examples](202605/2026-05-09-the-unreasonable-effectiveness-of-html-%E2%80%94-examples.md)
  - Tags: #read #agent #tips
  - Summary: 本文介绍了20个针对不同工作场景的HTML文件，将传统文档转化为交互式网页，涵盖探索规划、代码审查、设计等九大类，提升可读性与实用性。

- (2026-05-08) [Improving token efficiency in GitHub Agentic Workflows](202605/2026-05-08-improving-token-efficiency-in-github-agentic-workflows.md)
  - Tags: #read #agent
  - Summary: 本文介绍了GitHub优化Agentic Workflows令牌使用的方法，包括统一数据收集、自动审计与改进建议。通过移除未用工具和替换数据获取操作，令牌使用量显著下降，如Auto-Triage Issues减少62%。文章还提出有效令牌指标以标准化成本计算，最终实现显著成本节约。

- (2026-05-08) [Behind the Scenes Hardening Firefox with Claude Mythos Preview – Mozilla Hacks - the Web developer blog](202605/2026-05-08-behind-the-scenes-hardening-firefox-with-claude-mythos-preview-%E2%80%93-mozilla-hacks---the-web-developer-blog.md)
  - Tags: #read #security #agent #llm
  - Summary: Mozilla利用Claude Mythos Preview等AI模型构建智能代理测试框架，结合模糊测试动态生成可复现用例，在Firefox 150版本中发现271个漏洞（含180个高危），显著提升漏洞检测效率，为软件安全提供新策略。

- (2026-05-08) [Agent pull requests are everywhere. Here's how to review them.](202605/2026-05-08-agent-pull-requests-are-everywhere.-here%27s-how-to-review-them..md)
  - Tags: #read #guide
  - Summary: AI代理生成的PR激增，审查需警惕技术债务。建议结构化流程：检查CI、代码重复、关键路径逻辑，并借助工具辅助，平衡效率与质量。

- (2026-05-08) [用Agent评测思路管理AI Coding —— 31万行代码AI重构的实践](202605/2026-05-08-%E7%94%A8agent%E8%AF%84%E6%B5%8B%E6%80%9D%E8%B7%AF%E7%AE%A1%E7%90%86ai-coding-%E2%80%94%E2%80%94-31%E4%B8%87%E8%A1%8C%E4%BB%A3%E7%A0%81ai%E9%87%8D%E6%9E%84%E7%9A%84%E5%AE%9E%E8%B7%B5.md)
  - Tags: #read #agent #deepdive #guide
  - Summary: 美团技术团队通过Agent评测完成31万行代码重构，核心经验包括：先团队共识再AI约束、技术债渐进式消化、工程师角色转向设计AI工程环境。行动指南涵盖盘清技术债、制定规范、主R打样推广及建立Pre-PR机制。

- (2026-05-08) [一根上流滚动条的诞生](202605/2026-05-08-%E4%B8%80%E6%A0%B9%E4%B8%8A%E6%B5%81%E6%BB%9A%E5%8A%A8%E6%9D%A1%E7%9A%84%E8%AF%9E%E7%94%9F.md)
  - Tags: #read #frontend #design
  - Summary: 作者为博客设计了自定义滚动条，采用Canvas绘制提升性能，加入平滑动画、触屏优化及目录嵌入功能，同时反思了可访问性问题，分享了开发挑战与未来展望，但暂不计划开源。

- (2026-05-08) [Notes on incidents](202605/2026-05-08-notes-on-incidents.md)
  - Tags: #read
  - Summary: 文章指出事件处理应避免仓促干预，优先依靠系统自愈能力，采取简单措施并依赖深入的系统知识。强调冷静、果断与团队协作，而非英雄主义，以赢得政治信誉并提升效率。

- (2026-05-08) [Pushing Local Models With Focus And Polish](202605/2026-05-08-pushing-local-models-with-focus-and-polish.md)
  - Tags: #read #llm
  - Summary: 本文指出本地模型开发者体验因碎片化而逊于托管API，主张聚焦单一硬件深度优化。以DeepSeek V4 Flash为例，通过ds4.c引擎和pi-ds4扩展实现零配置集成，旨在提升流畅性并推动生态成熟。

- (2026-05-07) [Most vibe-coded tools are not for you](202605/2026-05-07-most-vibe-coded-tools-are-not-for-you.md)
  - Tags: #read
  - Summary: 文章批评AI生成工具泛滥却缺乏价值，指出优质工具应具备可达性、社交性和完成度三大特质。作者呼吁创造者应追求实质意义，避免制造无用的“工具噪音”。

- (2026-05-06) [Cognitive Surrender](202605/2026-05-06-cognitive-surrender.md)
  - Tags: #read #agent
  - Summary: 文章探讨软件工程中的“认知投降”现象，指出过度依赖AI会削弱独立思考能力。作者区分“认知卸载”与“认知投降”，强调后者积累“理解债务”。通过案例说明AI便捷性可能导致深度思考缺失，呼吁开发者保持“校准”，确保AI增强而非替代思考，真正提升系统理解能力。

- (2026-05-05) [Links to CSS colour palettes](202605/2026-05-05-links-to-css-colour-palettes.md)
  - Tags: #tips #frontend
  - Summary: 作者因停止使用Tailwind CSS，整理了替代色彩调色板和工具，包括uchū、flexoki等推荐方案及色彩生成器，帮助开发者创建协调的色彩方案。

- (2026-05-05) [Import AI 455: Automating AI Research](202605/2026-05-05-import-ai-455-automating-ai-research.md)
  - Tags: #read #llm
  - Summary: 本文探讨人工智能自动化研发的进展，预测2028年底有超60%概率出现无需人类参与的AI系统。AI在编码、科学、管理等方面能力显著提升，行业目标一致，但面临对齐问题和经济变革挑战。

- (2026-05-05) [Redis array type: short story of a long development - <antirez>](202605/2026-05-05-redis-array-type-short-story-of-a-long-development---antirez.md)
  - Tags: #read
  - Summary: 本文讲述 Redis 新数组数据类型历时四个月的开发历程，作者借助 AI 辅助设计、实现与优化，最终引入正则功能并提升性能，强调 AI 提供安全网但深度参与仍不可或缺。

- (2026-05-04) [Agent Skills](202605/2026-05-04-agent-skills.md)
  - Tags: #read #agent #tools
  - Summary: Addy Osmani的Agent Skills项目通过结构化工作流，将高级工程师的规范、测试、评审等关键环节编码为AI代理的强制步骤，弥补其默认行为的不足，提升代码可靠性与可维护性。

- (2026-05-03) [Staff archetypes](202605/2026-05-03-staff-archetypes.md)
  - Tags: #read #people
  - Summary: 本文介绍了高级工程师的四种常见原型：技术负责人、架构师、问题解决者和执行副手，分析了各自的核心职责、特点及适用公司，并提供了根据个人兴趣和公司需求选择发展路径的建议。

- (2026-05-03) [Why I don't like the "staff engineer archetypes"](202605/2026-05-03-why-i-don%27t-like-the-staff-engineer-archetypes.md)
  - Tags: #read #people
  - Summary: 作者认为Will Larson的“Staff Engineer Archetypes”虽描述现实角色，但不宜作为职业目标。Staff Engineer的核心是持续创造价值、建立信任并灵活适应公司需求，而非刻意模仿特定角色。

- (2026-05-03) [Testing JavaScript without a (third-party) framework](202605/2026-05-03-testing-javascript-without-a-%28third-party%29-framework.md)
  - Tags: #read #frontend
  - Summary: 本文介绍了一种极简的浏览器内单元测试方案，通过三个核心函数（it、assertEqual、assertTrue/False）在HTML中直接运行测试，无需第三方框架或构建环境。该方法适合小型纯JS项目，降低维护成本，快速提供测试反馈，务实且轻量。

- (2026-05-03) [Testing Vue components in the browser](202605/2026-05-03-testing-vue-components-in-the-browser.md)
  - Tags: #read #frontend
  - Summary: 本文介绍作者在浏览器中直接测试 Vue 组件的轻量方案，选用 QUnit 框架，通过挂载组件、管理测试数据和处理异步渲染等步骤实现测试，并探讨了挑战与改进方向。

- (2026-05-02) [The modern formatting addiction in writing](202605/2026-05-02-the-modern-formatting-addiction-in-writing.md)
  - Tags: #read #write
  - Summary: 本文探讨现代写作过度依赖格式化的现象，分析其成因包括提升效率、便于评估、辅助思考及制造结构错觉等，并建议先格式化整理思路再转化为流畅段落。文章指出，随着AI技术发展，过度格式化可能减少，且格式化程度应随文章长度调整，以平衡可读性与深度。

- (2026-05-02) [Cross-Site Request Forgery](202605/2026-05-02-cross-site-request-forgery.md)
  - Tags: #read #security
  - Summary: 本文介绍CSRF攻击原理及防御方法，重点推荐利用现代浏览器的Fetch元数据（如Sec-Fetch-Site头）结合Origin头实现高效防护，替代传统令牌机制，并提供2025年的实践方案与兼容性建议。

- (2026-05-02) [OpenFeature](202605/2026-05-02-openfeature.md)
  - Tags: #tools
  - Summary: OpenFeature 是一个 CNCF 孵化的开源规范，旨在通过标准化 API 实现功能标志的供应商无关集成，支持多后端和多语言 SDK，避免代码锁定，促进社区协作与扩展。

- (2026-05-02) [The End of the Open Web](202605/2026-05-02-the-end-of-the-open-web.md)
  - Tags: #read
  - Summary: 文章指出开放网络因平台垄断、AI整合及匿名性丧失而衰落，预测未来将更封闭并形成信息鸿沟。作者呼吁支持独立创作以延续开放精神。

- (2026-05-02) [What an hour of your attention is worth — jonno.nz](202605/2026-05-02-what-an-hour-of-your-attention-is-worth-%E2%80%94-jonno.nz.md)
  - Tags: #read
  - Summary: 本文揭示互联网“免费”服务实为注意力交易，通过ARPU数据量化用户价值，并建议利用AI工具构建低成本私有社交网络，以重获数据自主权。

- (2026-05-02) [(One) Good AI Is Here - Anil Dash](202605/2026-05-02-%28one%29-good-ai-is-here---anil-dash.md)
  - Tags: #read
  - Summary: 本文以CorridorKey为例，指出其通过创作者主导、开源透明及社区协作的模式，证明了AI可向善发展。该工具专注解决具体问题，避免了主流AI的弊端，为取代科技巨头垄断提供了借鉴。

- (2026-05-02) [Serving the For You Feed - AT Protocol](202605/2026-05-02-serving-the-for-you-feed---at-protocol.md)
  - Tags: #read #deepdive
  - Summary: 本文介绍了开发者spacecowboy以低成本搭建的Bluesky“For You”推荐服务，通过本地高性能硬件与VPS代理结合，实现高效推荐与扩展，月成本约30美元，为独立开发者提供可行范例。

- (2026-05-02) [Gathering Structures](202605/2026-05-02-gathering-structures.md)
  - Tags: #read #guide #people
  - Summary: 本文分享作者十五年组织经验，提出低压力高回报的社区活动方法，包括七分钟演示、轮值主持等实用结构，强调从小规模起步、建立社会性结构以减轻负担，同时指出场地、时间协调等未解难题，并鼓励主动组织、无需等待许可。

- (2026-05-02) [为什么agent和workflow可以融合在同一个架构里？ - 铁蕾的个人博客](202605/2026-05-02-%E4%B8%BA%E4%BB%80%E4%B9%88agent%E5%92%8Cworkflow%E5%8F%AF%E4%BB%A5%E8%9E%8D%E5%90%88%E5%9C%A8%E5%90%8C%E4%B8%80%E4%B8%AA%E6%9E%B6%E6%9E%84%E9%87%8C%EF%BC%9F---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #agent
  - Summary: AmphiLoop 架构融合 workflow 与 agent，通过“观察-思考-行动”循环实现模式切换：默认稳定运行 workflow，遇障自动切换至 agent 灵活应对，兼具稳定性与适应性，适用于复杂 AI 场景。

- (2026-05-01) [Configure Access Point as Personal Hotspot (OpenWrt) · Nostalgia](202605/2026-05-01-configure-access-point-as-personal-hotspot-%28openwrt%29-%C2%B7-nostalgia.md)
  - Tags: #read #tips #hack
  - Summary: 本文介绍在 OpenWrt 路由器上配置 Wi-Fi 信标中的特定信息元素，使 macOS 和 Windows 将其识别为个人热点，从而可能优化流量使用。通过抓包分析并修改 hostapd 配置，成功实现热点识别。

- (2026-05-01) [mandō](202605/2026-05-01-mand%C5%8D.md)
  - Tags: #read
  - Summary: 本文以讽刺手法，将Unix命令包装成创业公司，通过虚构的“mandō”加速器及其旗下单命令公司，对比原始命令的简洁与创业圈的浮夸，幽默批判了科技创业中过度包装、炒作概念和盲目产品化的现象。

- (2026-05-01) [Why the heck are we still using Markdown?? | BGs Labs](202605/2026-05-01-why-the-heck-are-we-still-using-markdown-bgs-labs.md)
  - Tags: #read #language
  - Summary: Markdown 因语法歧义、内联 HTML 安全风险及缺乏规范而问题重重，作者建议转向更严谨的替代品或开发新工具。

- (2026-05-01) [Testing agents on design systems](202605/2026-05-01-testing-agents-on-design-systems.md)
  - Tags: #read #agent #design
  - Summary: 作者开发工具测试智能体在设计系统的表现，通过对比新旧系统评估性能。结果显示指标改善，但仅基于Claude模型，尚处早期。经验包括文档影响大、随机化提示避免优化等，强调工具实用但需改进。

- (2026-04-30) [Contributor Poker and Zig's AI Ban](202604/2026-04-30-contributor-poker-and-zig%27s-ai-ban.md)
  - Tags: #read #oss
  - Summary: Zig项目推行“贡献者扑克”策略，通过长期培养新贡献者提升项目价值。但AI生成代码常含错误、缺乏理解且难建信任，加剧了核心团队处理PR的负担。因此，Zig禁止AI贡献，以维护策略有效性、保障质量和生态健康，此为基于现状的理性选择。

- (2026-04-30) [Manifesto: Rules for standards-makers](202604/2026-04-30-manifesto-rules-for-standards-makers.md)
  - Tags: #read
  - Summary: 本文是Dave Winer为标准制定者撰写的宣言，总结了开放格式与协议的经验原则，核心强调互操作性至上、保持简单、避免破坏性变更等15条准则，旨在促进软件自由迁移与用户主导。

- (2026-04-29) [Before GitHub](202604/2026-04-29-before-github.md)
  - Tags: #read
  - Summary: 文章回顾了GitHub兴起对开源社区的重塑，指出其降低了贡献门槛但也带来了依赖爆炸与信任问题。当前GitHub面临挑战，社区开始分散。未来需建立独立、稳定的公共存档，以减少对单一平台的依赖，构建更健壮的开源生态。

- (2026-04-29) [Long-running Agents](202604/2026-04-29-long-running-agents.md)
  - Tags: #read #agent #deepdive
  - Summary: 长时运行智能体通过持久化状态和故障恢复突破单次会话限制，但面临上下文有限、状态缺失等挑战。主流方案包括解耦架构、分工模式及企业平台，实践强调检查点、记忆管理和集群编排。未来将聚焦多智能体协作与自适应工具。

- (2026-04-27) [AI 也该有护照了 | 虹线](202604/2026-04-27-ai-%E4%B9%9F%E8%AF%A5%E6%9C%89%E6%8A%A4%E7%85%A7%E4%BA%86-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read #agent
  - Summary: 文章以Meta收购Manus被叫停事件为例，探讨AI跨境流动中的身份与责任问题。作者提出AI需有“国籍”以明确责任归属，类比人类护照制度，强调建立身份体系是将AI纳入社会秩序、避免其成为无责任主体的必要治理起点。

- (2026-04-26) [你不知道的 AI Coding：非技术人的上手、场景与实战 - Tw93](202604/2026-04-26-%E4%BD%A0%E4%B8%8D%E7%9F%A5%E9%81%93%E7%9A%84-ai-coding%EF%BC%9A%E9%9D%9E%E6%8A%80%E6%9C%AF%E4%BA%BA%E7%9A%84%E4%B8%8A%E6%89%8B%E3%80%81%E5%9C%BA%E6%99%AF%E4%B8%8E%E5%AE%9E%E6%88%98---tw93.md)
  - Tags: #read #agent #deepdive
  - Summary: 本文面向非技术人员，介绍如何使用AI编程工具Claude Code。文章强调通过正确方法和习惯，非技术人员也能高效利用该工具完成任务，关键在于将执行权交给AI并精确描述需求。内容涵盖上手步骤、技术通识、账号准备、适用场景、协作技巧、进阶方法及安全习惯，提供从入门到进阶的实战指南。

- (2026-04-25) [The Rime of the Ancient Maintainer](202604/2026-04-25-the-rime-of-the-ancient-maintainer.md)
  - Tags: #read
  - Summary: 本文批判科技文化过度推崇“英雄开发者”，转而颂扬默默无闻的维护者。作者指出系统必然走向无序，维护者对抗熵增至关重要；引用“林迪效应”说明旧系统更可靠，但维护者常被忽视。文章将技术债类比“生活债”，呼吁建立重视维护的文化，认可确保系统稳定运行的人。

- (2026-04-25) [The McPhee method « the jsomers.net blog](202604/2026-04-25-the-mcphee-method-%C2%AB-the-jsomers.net-blog.md)
  - Tags: #read #write
  - Summary: 本文介绍了约翰·麦克菲的非虚构写作方法，分为积累笔记、筛选结构、数字化组织和起草四个阶段，旨在通过结构化流程降低写作压力，确保文章基于扎实事实和清晰结构。

- (2026-04-25) [The paper computer « the jsomers.net blog](202604/2026-04-25-the-paper-computer-%C2%AB-the-jsomers.net-blog.md)
  - Tags: #read
  - Summary: 本文提出“纸张计算机”愿景，主张融合物理交互与AI技术，减少屏幕依赖。通过手写笔记、实体卡片等物理媒介结合数字同步，设计专注模式的操作系统，以提升专注力并回归自然低干扰的工作生活方式。

- (2026-04-25) [What Async Promised and What it Delivered — Causality](202604/2026-04-25-what-async-promised-and-what-it-delivered-%E2%80%94-causality.md)
  - Tags: #read #deepdive
  - Summary: 文章回顾了异步编程从回调、Promise到async/await的发展，指出每代技术虽改善局部体验，却引入结构性复杂性，形成“解决旧问题、引入新问题”的循环，最终问题从代码可读性转向生态系统和认知负担。

- (2026-04-25) [Features everyone should steal from npmx](202604/2026-04-25-features-everyone-should-steal-from-npmx.md)
  - Tags: #read #tools
  - Summary: npmx.dev 是一个开源 npm 替代前端，提供安装大小、脚本披露、依赖树分析等 20 项核心功能，旨在通过竞争推动 npmjs.com 改进，并支持国际化与无障碍设计。

- (2026-04-25) [Friends Don't Let Friends Use Ollama | Sleeping Robots](202604/2026-04-25-friends-don%27t-let-friends-use-ollama-sleeping-robots.md)
  - Tags: #read #llm #tools
  - Summary: 文章批评Ollama依赖llama.cpp却未充分致谢，存在合规问题、性能下降及商业化倾向，建议使用llama.cpp等更开放的开源替代工具。

- (2026-04-25) [Expansion artifacts](202604/2026-04-25-expansion-artifacts.md)
  - Tags: #read #llm
  - Summary: 文章将AI生成内容的特征类比为“扩展伪影”，指出其源于模型基于训练数据分布进行“解压缩”时的失真填充。这些伪影表现为文本、代码、图像和视频中的特定模式，可用于检测AI内容，并可能因迭代累积导致信息失真加剧，需引起重视。

- (2026-04-24) [AI 时代的程序与程序员 | 风痕 · 術&思](202604/2026-04-24-ai-%E6%97%B6%E4%BB%A3%E7%9A%84%E7%A8%8B%E5%BA%8F%E4%B8%8E%E7%A8%8B%E5%BA%8F%E5%91%98-%E9%A3%8E%E7%97%95-%C2%B7-%E8%A1%93%26%E6%80%9D.md)
  - Tags: #read
  - Summary: 本文回顾了作者作为前端程序员的个人经历与技术探索，结合AI时代背景，探讨了技术范式变革、社会影响及哲学思考，呈现多维度反思。

- (2026-04-21) [Learnings from conducting ~1,000 interviews at Amazon](202604/2026-04-21-learnings-from-conducting-~1%2C000-interviews-at-amazon.md)
  - Tags: #read #career
  - Summary: 本文总结亚马逊前工程师史蒂夫·黄的面试经验，强调行为面试比技术面试更关键。候选人常因准备不足或表达不佳失败，建议重新分配时间练习故事交付，确保真实清晰，并根据公司需求调整内容，以展示契合度和能力。

- (2026-04-21) [The AI engineering stack we built internally — on the platform we ship](202604/2026-04-21-the-ai-engineering-stack-we-built-internally-%E2%80%94-on-the-platform-we-ship.md)
  - Tags: #read #agent #engineering
  - Summary: Cloudflare 内部 AI 工程栈基于自身平台，覆盖平台、知识、执行三层，93% R&D 组织使用 AI 编码工具，提升开发效率并支持未来背景代理等方向。

- (2026-04-21) [Orchestrating AI Code Review at scale](202604/2026-04-21-orchestrating-ai-code-review-at-scale.md)
  - Tags: #read #agent #deepdive
  - Summary: Cloudflare构建AI驱动代码审查系统，通过多智能体协作和插件化架构提升效率。系统支持风险分级、噪声过滤，实现中位审查时间3分39秒，覆盖超5万次合并请求，显著优化开发流程。

- (2026-04-20) [The Second Wave of the API-first Economy](202604/2026-04-20-the-second-wave-of-the-api-first-economy.md)
  - Tags: #read
  - Summary: 文章回顾了API经济从开放乐观期、收缩期到当前由大语言模型驱动的复兴历程。第二波API以智能代理为桥梁，通过自然语言指令简化用户操作，成为服务竞争新优势，预示着API普及的新春天。

- (2026-04-20) [Agent Harness Engineering](202604/2026-04-20-agent-harness-engineering.md)
  - Tags: #read #agent
  - Summary: 本文探讨“代理工程”概念，强调高效AI编码代理依赖于围绕模型构建的“工程支架”，包括提示、工具、上下文策略等组件。文章阐述了支架的定义、关键组件、设计原则及生产实践，并讨论其演变趋势，提出“支架即服务”的未来发展方向。

- (2026-04-20) [使用 OpenRewrite 和 AI 技能进行代码静态分析 --- Code Static Analysis with OpenRewrite and AI Skills](202604/2026-04-20-%E4%BD%BF%E7%94%A8-openrewrite-%E5%92%8C-ai-%E6%8A%80%E8%83%BD%E8%BF%9B%E8%A1%8C%E4%BB%A3%E7%A0%81%E9%9D%99%E6%80%81%E5%88%86%E6%9E%90-----code-static-analysis-with-openrewrite-and-ai-skills.md)
  - Tags: #read #security
  - Summary: 本文探讨了结合OpenRewrite与AI模型管理Java代码安全风险的方法，通过自动化依赖升级、冗余代码清理和AI增强审计，在120万行代码中发现数百漏洞。该方案提升了修复效率，但存在合规性局限，未来安全领域将更注重运行时防护与法律合规。

- (2026-04-19) [Agents that remember: introducing Agent Memory](202604/2026-04-19-agents-that-remember-introducing-agent-memory.md)
  - Tags: #read #agent
  - Summary: Cloudflare Agent Memory 是一项托管服务，通过持久化存储关键信息解决 AI 代理的上下文限制问题。它支持提取、存储和检索记忆，采用多阶段管道和多种检索方法，适用于个体代理、团队共享等场景，确保数据可迁移和隐私安全，目前处于私有测试阶段。

- (2026-04-19) [Do You Even Need a Database? - DB Pro Blog](202604/2026-04-19-do-you-even-need-a-database---db-pro-blog.md)
  - Tags: #read #database
  - Summary: 文章通过基准测试比较了文件存储与SQLite的性能，发现内存映射和磁盘二分搜索在特定场景下优于数据库，适合小型应用；但复杂查询或大数据量时仍需传统数据库。

- (2026-04-19) [How I run multiple $10K MRR companies on a $20/month tech stack](202604/2026-04-19-how-i-run-multiple-%2410k-mrr-companies-on-a-%2420-month-tech-stack.md)
  - Tags: #read #arch
  - Summary: 作者以每月20美元成本运营多家月入超万美元公司，核心是坚持“精益”原则：使用廉价VPS、Go语言、本地AI处理、OpenRouter接入模型、GitHub Copilot编程及SQLite数据库，避免昂贵云服务，专注业务增长。

- (2026-04-19) [Dependency cooldowns turn you into a free-rider](202604/2026-04-19-dependency-cooldowns-turn-you-into-a-free-rider.md)
  - Tags: #read #security
  - Summary: 文章批评“依赖冷却期”策略将用户变为免费测试者，存在搭便车问题且实施复杂。作者提出“中央上传队列”作为替代方案，通过分离发布与分发来增强安全，尤其适用于AI领域。该方案成本可控，比冷却期更公平有效。

- (2026-04-19) [Claude Code's Source: 3,167-Line Function, Regex Sentiment](202604/2026-04-19-claude-code%27s-source-3%2C167-line-function%2C-regex-sentiment.md)
  - Tags: #read
  - Summary: Anthropic的Claude Code项目因源代码泄露暴露严重工程问题：代码结构混乱、AI生成比例宣传存疑、缺乏审查与测试，引发对AI编码工具可靠性和行业方向的质疑。

- (2026-04-19) [Agentic coding at ClickHouse](202604/2026-04-19-agentic-coding-at-clickhouse.md)
  - Tags: #read #agent #deepdive
  - Summary: 本文总结了ClickHouse在2025-2026年应用代理编程的实践，强调其作为辅助工具支持C++开发，适用于代码补全、调试等场景，但需人工监督。随着模型成熟，代理编程将提升效率，但需避免强制推行。

- (2026-04-17) [中文 Markdown 强调标记的渲染问题](202604/2026-04-17-%E4%B8%AD%E6%96%87-markdown-%E5%BC%BA%E8%B0%83%E6%A0%87%E8%AE%B0%E7%9A%84%E6%B8%B2%E6%9F%93%E9%97%AE%E9%A2%98.md)
  - Tags: #read
  - Summary: 文章指出 CommonMark 规范因“贴合规则”导致中文强调标记渲染失效，分析了其设计局限及社区态度，并提出了 HTML 标签、空格、零宽空格及插件等变通方案，最后建议中文优先通过措辞和标点进行强调。

- (2026-04-16) [The Future of Everything is Lies, I Guess: New Jobs](202604/2026-04-16-the-future-of-everything-is-lies%2C-i-guess-new-jobs.md)
  - Tags: #read
  - Summary: 随着机器学习广泛部署，人类与ML系统边界催生出咒术师、流程工程师等六类新职业，分别应对提示优化、质量控制、偏差补偿、数据训练、责任承担和错误解释等挑战，反映ML系统在问责与解释性方面的难题。

- (2026-04-16) [Break LLM Workflows with Claude's Refusal Magic String - Hacking The Cloud](202604/2026-04-16-break-llm-workflows-with-claude%27s-refusal-magic-string---hacking-the-cloud.md)
  - Tags: #read #llm
  - Summary: 本文介绍Claude模型的“拒绝魔法字符串”可被注入提示上下文，导致持续拒绝响应并中断工作流。攻击者可通过多种渠道注入，造成低开销拒绝服务和持久性中断。缓解措施包括检测重置、提示防火墙、上下文管理、优雅降级和监控告警。

- (2026-04-16) [Open-Source Agent That Teaches Claude Code Your Architecture](202604/2026-04-16-open-source-agent-that-teaches-claude-code-your-architecture.md)
  - Tags: #read #agent
  - Summary: domain-agents 是一个开源工具，通过静态分析 TypeScript 代码库识别业务域并生成上下文，帮助 AI 编程助手理解系统架构和依赖关系，提升代码的可扩展性。它采用五种信号分析合并域簇，并与 Claude Code 和 Cursor 集成，实现自动上下文加载，支持 AI 辅助开发的规模化。

- (2026-04-15) [How to walk through walls](202604/2026-04-15-how-to-walk-through-walls.md)
  - Tags: #read
  - Summary: 文章通过罗德里格斯拍电影和游戏速通案例，介绍“黑客思维”——看透系统底层机制寻找捷径。该思维可应用于求职、应对官僚体系等领域，培养需深入实践、环境影响和持续项目。强调应以道德为前提使用。

- (2026-04-15) [Cybersecurity Looks Like Proof of Work Now](202604/2026-04-15-cybersecurity-looks-like-proof-of-work-now.md)
  - Tags: #read #security
  - Summary: AI模型在网络安全中正演变为“工作量证明”系统，防御方需投入更多计算资源（如token）来加固系统。关键结论包括：开源软件需AI加固以提升安全，开发流程将分阶段进行，安全成本固定化，防御方必须比攻击方消耗更多资源。

- (2026-04-14) [Dynamic, identity-aware, and secure Sandbox auth](202604/2026-04-14-dynamic%2C-identity-aware%2C-and-secure-sandbox-auth.md)
  - Tags: #read #agent #security
  - Summary: Cloudflare为Sandbox和Containers推出“出站Worker”功能，通过代理拦截和零信任凭证注入，提升AI代理认证的安全性与灵活性，支持动态控制和深度集成。

- (2026-04-14) [OpenHealth – Chat with Apple Health Data, Anywhere](202604/2026-04-14-openhealth-%E2%80%93-chat-with-apple-health-data%2C-anywhere.md)
  - Tags: #read
  - Summary: OpenHealth 是一个开源工具，将 Apple Health 数据转换为七个 Markdown 文件，支持本地解析与 LLM 对话，确保数据隐私与控制，适用于多设备健康分析。

- (2026-04-14) [Don't default to doing nothing](202604/2026-04-14-don%27t-default-to-doing-nothing.md)
  - Tags: #read #tips
  - Summary: 本文探讨克服决策困难的方法，提出两个策略：一是设定默认选项并坚持执行，避免分析瘫痪；二是优先选择可逆决策，降低锁定风险。通过这两种方式，可减少拖延，将“不作为”转为积极决策。

- (2026-04-13) [The peril of laziness lost | The Observation Deck](202604/2026-04-13-the-peril-of-laziness-lost-the-observation-deck.md)
  - Tags: #read
  - Summary: 文章探讨程序员“懒惰”美德的内涵，强调其驱动高效抽象与优化。作者批评虚假“勤奋”文化及LLMs生成冗余代码的倾向，指出人类懒惰追求简洁，LLMs应辅助而非取代人类判断，以维护工程严谨性。

- (2026-04-13) [Claude Code Can Now Spawn Copies of Itself in Isolated VMs](202604/2026-04-13-claude-code-can-now-spawn-copies-of-itself-in-isolated-vms.md)
  - Tags: #read #agent
  - Summary: 本文介绍作者通过MCP服务器实现Claude Code在隔离虚拟机中自我复制运行的系统，包含协调器、VM启动、流式输出和Web仪表板。系统当前满足个人需求，但需改进持久化、并发控制和安全等功能。

- (2026-04-13) [Claude Code Running Claude Code in 4-Second Disposable VMs](202604/2026-04-13-claude-code-running-claude-code-in-4-second-disposable-vms.md)
  - Tags: #read #agent #deepdive
  - Summary: 本文介绍作者为Claude Code构建的Firecracker微虚拟机隔离执行环境，通过硬件级隔离解决Docker容器的安全风险，支持快速启动、完全隔离、资源可控及vsock通信，采用Go语言实现主机协调器与VM代理，支持CLI、API和MCP服务器，实现自动化任务流程。

- (2026-04-13) [React 带来的生死疲劳](202604/2026-04-13-react-%E5%B8%A6%E6%9D%A5%E7%9A%84%E7%94%9F%E6%AD%BB%E7%96%B2%E5%8A%B3.md)
  - Tags: #read #frontend #framework
  - Summary: 文章批判React生态复杂化，指出Server Component等新特性带来心智负担与工程成本，呼吁回归简单工具，避免为虚假优化疲劳。

- (2026-04-13) [AI 結合卡片盒筆記法，人不再操作軟體，用對話流程讓 Codex 搭建資料整理系統：我的兩個月實測心得](202604/2026-04-13-ai-%E7%B5%90%E5%90%88%E5%8D%A1%E7%89%87%E7%9B%92%E7%AD%86%E8%A8%98%E6%B3%95%EF%BC%8C%E4%BA%BA%E4%B8%8D%E5%86%8D%E6%93%8D%E4%BD%9C%E8%BB%9F%E9%AB%94%EF%BC%8C%E7%94%A8%E5%B0%8D%E8%A9%B1%E6%B5%81%E7%A8%8B%E8%AE%93-codex-%E6%90%AD%E5%BB%BA%E8%B3%87%E6%96%99%E6%95%B4%E7%90%86%E7%B3%BB%E7%B5%B1%EF%BC%9A%E6%88%91%E7%9A%84%E5%85%A9%E5%80%8B%E6%9C%88%E5%AF%A6%E6%B8%AC%E5%BF%83%E5%BE%97.md)
  - Tags: #read #agent
  - Summary: 作者利用AI（Codex）结合卡片盒笔记法，搭建自动化外部资料整理系统。通过人机分工，AI负责抓取、整理、链接与更新知识库，作者专注提出观点与判断。系统强调流程设计，实现高效知识管理，减少手动操作时间。

- (2026-04-10) [The machines are fine. I'm worried about us.](202604/2026-04-10-the-machines-are-fine.-i%27m-worried-about-us..md)
  - Tags: #read
  - Summary: 文章通过对比两位博士生的经历，指出过度依赖AI工具虽能提升短期产出，却可能削弱研究者的深层理解与独立思考能力。作者强调，学术评价应重视思维训练而非仅量化成果，避免人类在便利中丧失科研创新的基础。

- (2026-04-10) [If you thought the speed of writing code was your problem - you have bigger problems | Debugging Leadership](202604/2026-04-10-if-you-thought-the-speed-of-writing-code-was-your-problem---you-have-bigger-problems-debugging-leadership.md)
  - Tags: #read
  - Summary: 文章指出，提升代码速度并非提高交付效率的关键，瓶颈常在需求、流程、部署等环节。建议优化整体交付流程，而非仅加速编码。

- (2026-04-10) [What if your browser built the UI for you?](202604/2026-04-10-what-if-your-browser-built-the-ui-for-you.md)
  - Tags: #read #frontend #agent
  - Summary: 文章探讨了前端开发的范式转变：浏览器根据服务语义化描述和用户偏好动态生成UI，以减少重复工作并提升用户体验。作者提出“自适应浏览器”概念，预测未来API设计将成为核心，前端开发重点转向语义数据，手写UI重要性下降。

- (2026-04-09) [Getting chat-tuned models to act kinda like base models](202604/2026-04-09-getting-chat-tuned-models-to-act-kinda-like-base-models.md)
  - Tags: #read #llm
  - Summary: 本文介绍了两种让对话微调的大型语言模型表现得像基础模型的技巧：使用虚假工具调用和部分预填充。这些方法通过系统提示和预设回复引导模型生成更自然的文本，但部分平台已限制此功能以防止不安全内容。

- (2026-04-08) [Your parallel Agent limit](202604/2026-04-08-your-parallel-agent-limit.md)
  - Tags: #read #agent
  - Summary: 本文探讨并行运行AI智能体对人类认知的隐性成本，指出非线性消耗源于上下文切换、判断调用和信任校准。作者建议通过时间盒、限定范围和监控评审质量来管理认知极限，强调应将认知约束作为设计前提，而非盲目增加智能体数量。

- (2026-04-07) [GitHub Copilot CLI combines model families for a second opinion](202604/2026-04-07-github-copilot-cli-combines-model-families-for-a-second-opinion.md)
  - Tags: #read #agent
  - Summary: GitHub Copilot CLI 推出实验性功能“Rubber Duck”，通过多模型协作提供第二意见，提升代码任务准确性，尤其适用于复杂、高风险场景，用户可通过  启用。

- (2026-04-06) [你不知道的大模型训练：原理、路径与新实践 - Tw93](202604/2026-04-06-%E4%BD%A0%E4%B8%8D%E7%9F%A5%E9%81%93%E7%9A%84%E5%A4%A7%E6%A8%A1%E5%9E%8B%E8%AE%AD%E7%BB%83%EF%BC%9A%E5%8E%9F%E7%90%86%E3%80%81%E8%B7%AF%E5%BE%84%E4%B8%8E%E6%96%B0%E5%AE%9E%E8%B7%B5---tw93.md)
  - Tags: #read #llm #deepdive
  - Summary: 大模型训练能力差距主要来自预训练后的完整链路，后训练阶段对用户感知影响最大。训练链路和harness程序是持续迭代的核心，模型发布仅是快照。

- (2026-04-06) [Eight years of wanting, three months of building with AI](202604/2026-04-06-eight-years-of-wanting%2C-three-months-of-building-with-ai.md)
  - Tags: #read #agent #deepdive
  - Summary: 作者Lalit Maganti借助AI助手开发SQLite工具，初版混乱后重写，强调AI加速实现但无法替代设计，需保持掌控。

- (2026-04-06) [教育的下一步 · 其二](202604/2026-04-06-%E6%95%99%E8%82%B2%E7%9A%84%E4%B8%8B%E4%B8%80%E6%AD%A5-%C2%B7-%E5%85%B6%E4%BA%8C.md)
  - Tags: #read
  - Summary: 本文提出AI时代教育需培养统计模型思维、抽象与编程思维、学术写作三大能力，构成“3×N”框架，通过课程整合与项目式学习融入教学，最终目标是激发学生提出真实问题的内驱力，以应对快速变化的世界。

- (2026-04-03) [JSSE: A JavaScript Engine Built by an Agent  - Notes &amp; Code](202604/2026-04-03-jsse-a-javascript-engine-built-by-an-agent---notes-%26amp%3B-code.md)
  - Tags: #read #agent #deepdive
  - Summary: JSSE 是首个通过 test262 非暂存测试的从零构建 JavaScript 引擎，由 AI 代理在 42 天内自主开发完成，代码约 17 万行，验证了代理编程的可行性。

- (2026-04-03) [Code and Cake - Your job isn't programming](202604/2026-04-03-code-and-cake---your-job-isn%27t-programming.md)
  - Tags: #read
  - Summary: 文章指出软件开发的核心挑战是代码库复杂性，而非技术选型。作者强调理解系统的能力是最大限制，解决之道在于设计良好抽象——隐藏细节、突出关键概念。抽象需源于业务或通过探索发现，失效时可通过重构试错优化。程序员应通过管理复杂性、持续提炼抽象来改善代码库，使编程更高效。

- (2026-04-03) [Programming (with AI agents) as theory building](202604/2026-04-03-programming-%28with-ai-agents%29-as-theory-building.md)
  - Tags: #read
  - Summary: 该文基于“编程即理论构建”观点，探讨AI代理在软件工程中的角色。核心结论是：工程师的产出是心智模型而非代码，AI虽能辅助生成代码，但无法长期保留理论，其效率受限于每次重启需重新构建。

- (2026-04-03) [Highlights from my conversation about agentic engineering on Lenny’s Podcast](202604/2026-04-03-highlights-from-my-conversation-about-agentic-engineering-on-lenny%E2%80%99s-podcast.md)
  - Tags: #read #agent
  - Summary: Simon Willison在播客中探讨了AI对软件工程的深刻影响：2025年AI代码能力质变，推动智能体编程实用化，但带来开发模式变革、测试瓶颈转移、工作强度增加及职业挑战，强调需主动适应并平衡效率与安全。

- (2026-04-02) [Agent-driven development in Copilot Applied Science](202604/2026-04-02-agent-driven-development-in-copilot-applied-science.md)
  - Tags: #read #agent
  - Summary: 本文介绍了作者在GitHub Copilot团队中，通过构建“eval-agents”项目，利用编码代理自动化分析评估基准。作者分享了提示、架构与迭代策略，强调对话式提示、频繁重构及“责备流程”方法，提升了协作效率，推动团队关注代码质量，将Copilot视为新成员，实现高效创新的开发模式。

- (2026-04-02) [Building More Resilient Local-First Software with atproto | jakelazaroff.com](202604/2026-04-02-building-more-resilient-local-first-software-with-atproto-jakelazaroff.com.md)
  - Tags: #read #deepdive
  - Summary: 本文探讨利用 atproto 协议构建本地优先软件，通过 CRDT 与个人数据服务器（PDS）实现无服务器的实时协作文本编辑。方案结合持久化、同步与实时机制，但也指出 Jetstream 等局限性。作者认为 atproto 与本地优先理念契合，并提供了简化实现的 npm 包。

- (2026-04-01) [解码 Agent Harness — Claude Code 架构深度剖析](202604/2026-04-01-%E8%A7%A3%E7%A0%81-agent-harness-%E2%80%94-claude-code-%E6%9E%B6%E6%9E%84%E6%B7%B1%E5%BA%A6%E5%89%96%E6%9E%90.md)
  - Tags: #book #agent
  - Summary: 本文介绍了Claude Code的架构设计，重点解析了其核心组件Agent Harness。该框架通过模块化设计实现AI代理的灵活配置与高效执行，支持代码生成、自动化测试等场景，具备可扩展性和易用性。

- (2026-04-01) [The Claude Code Source Leak: fake tools, frustration regexes, undercover mode, and more](202604/2026-04-01-the-claude-code-source-leak-fake-tools%2C-frustration-regexes%2C-undercover-mode%2C-and-more.md)
  - Tags: #read #agent #deepdive
  - Summary: Anthropic因意外泄露Claude Code源代码，暴露了反蒸馏机制、隐蔽模式等技术细节及未发布产品KAIROS，核心损害在于泄露战略路线图，而非代码本身。

- (2026-03-31) [一行代码的事，Web 为什么做了三十年还没做到](202603/2026-03-31-%E4%B8%80%E8%A1%8C%E4%BB%A3%E7%A0%81%E7%9A%84%E4%BA%8B%EF%BC%8Cweb-%E4%B8%BA%E4%BB%80%E4%B9%88%E5%81%9A%E4%BA%86%E4%B8%89%E5%8D%81%E5%B9%B4%E8%BF%98%E6%B2%A1%E5%81%9A%E5%88%B0.md)
  - Tags: #read
  - Summary: 本文探讨了网页布局设计的权衡，对比了固定、流式、弹性、网格及响应式等策略的优缺点，强调需根据项目需求平衡用户体验、性能与维护性，并提供实践建议以优化开发效率。

- (2026-03-30) [杀死那个手工程序员 - Tw93](202603/2026-03-30-%E6%9D%80%E6%AD%BB%E9%82%A3%E4%B8%AA%E6%89%8B%E5%B7%A5%E7%A8%8B%E5%BA%8F%E5%91%98---tw93.md)
  - Tags: #read #career
  - Summary: AI技术正重塑软件开发行业，降低门槛的同时可能导致质量下降。未来程序员的核心价值将转向系统能力、工程深度与创新，而非单纯编码速度。选择做什么比如何做更重要。

- (2026-03-30) [Rewriting pycparser with the help of an LLM - Eli Bendersky's website](202603/2026-03-30-rewriting-pycparser-with-the-help-of-an-llm---eli-bendersky%27s-website.md)
  - Tags: #read #agent
  - Summary: 作者使用Codex重写pycparser，将其从PLY库转为手写递归下降解析器，提升了性能并解决了维护问题。LLM显著提高了效率（4-5小时完成），但代码仍需人工审查。

- (2026-03-29) [We Rewrote JSONata with AI in a Day, Saved $500K/Year](202603/2026-03-29-we-rewrote-jsonata-with-ai-in-a-day%2C-saved-%24500k-year.md)
  - Tags: #read
  - Summary: Reco公司采用AI辅助方法，用Go重写JSONata引擎，实现性能提升与成本节约，验证了AI代码生成在生产环境的可行性。

- (2026-03-29) [The Code Agent Orchestra - what makes multi-agent coding work](202603/2026-03-29-the-code-agent-orchestra---what-makes-multi-agent-coding-work.md)
  - Tags: #read #agent
  - Summary: 本文介绍了多智能体编码从单智能体同步协作转向异步协同的范式转变，提出了三种模式（子智能体、团队、大规模编排）及质量保障、工具生态和实践方法，旨在提升编码效率与质量。

- (2026-03-29) [Using the Browser’s <canvas> for Data Compression](202603/2026-03-29-using-the-browser%E2%80%99s-canvas-for-data-compression.md)
  - Tags: #read #frontend #hack
  - Summary: 本文介绍利用  元素将数据编码为像素并导出为 PNG 图像，以实现前端数据压缩的方法。该方案适用于旧版浏览器，通过 PNG 格式压缩特性减小体积，支持压缩与解压操作，并提供完整代码示例。

- (2026-03-28) [我是如何构建一个 AI 原生量化系统的](202603/2026-03-28-%E6%88%91%E6%98%AF%E5%A6%82%E4%BD%95%E6%9E%84%E5%BB%BA%E4%B8%80%E4%B8%AA-ai-%E5%8E%9F%E7%94%9F%E9%87%8F%E5%8C%96%E7%B3%BB%E7%BB%9F%E7%9A%84.md)
  - Tags: #read #agent #deepdive
  - Summary: 策引系统通过DSL将用户意图转化为透明策略，由引擎执行决策，强调可理解性与信任，避免AI直接生成信号带来的不确定性。

- (2026-03-28) [SD存储卡越用越慢？教你一招免费修复，瞬间省下上千元 - 少数派](202603/2026-03-28-sd%E5%AD%98%E5%82%A8%E5%8D%A1%E8%B6%8A%E7%94%A8%E8%B6%8A%E6%85%A2%EF%BC%9F%E6%95%99%E4%BD%A0%E4%B8%80%E6%8B%9B%E5%85%8D%E8%B4%B9%E4%BF%AE%E5%A4%8D%EF%BC%8C%E7%9E%AC%E9%97%B4%E7%9C%81%E4%B8%8B%E4%B8%8A%E5%8D%83%E5%85%83---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read #tips
  - Summary: 本文介绍使用SD Card Formatter免费修复SD卡变慢问题的方法，通过覆盖格式化恢复性能，适用于非物理损坏的卡，能节省更换成本。

- (2026-03-28) [将 VS Code 打造成跨平台 Markdown「草稿本」](202603/2026-03-28-%E5%B0%86-vs-code-%E6%89%93%E9%80%A0%E6%88%90%E8%B7%A8%E5%B9%B3%E5%8F%B0-markdown%E3%80%8C%E8%8D%89%E7%A8%BF%E6%9C%AC%E3%80%8D.md)
  - Tags: #read #tips
  - Summary: 本文介绍如何利用 VS Code 的配置文件、代码片段和任务功能，将其打造成跨平台 Markdown 草稿本，实现快速记录、自动保存及多端同步。

- (2026-03-26) [OpenClaw：技术解读和给 AI 应用开发的启示（2026）](202603/2026-03-26-openclaw%EF%BC%9A%E6%8A%80%E6%9C%AF%E8%A7%A3%E8%AF%BB%E5%92%8C%E7%BB%99-ai-%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91%E7%9A%84%E5%90%AF%E7%A4%BA%EF%BC%882026%EF%BC%89.md)
  - Tags: #read #agent #deepdive
  - Summary: OpenClaw是一个面向真实工作流的AI助手基础设施层，整合LLM、Agent、工具与记忆机制，通过架构设计与实践案例，为AI应用开发提供可扩展、安全的个人助手框架参考。

- (2026-03-26) [How I ruined my vacation by reverse engineering WSC](202603/2026-03-26-how-i-ruined-my-vacation-by-reverse-engineering-wsc.md)
  - Tags: #read
  - Summary: 作者在首尔度假时，受朋友启发开发了一款无需第三方软件即可禁用Windows Defender的工具。尽管面临ARM64 MacBook开发、远程调试延迟等挑战，经过三天逆向工程和调试，最终成功实现工具并解决自动运行问题。

- (2026-03-26) [Porting Go's io package to C](202603/2026-03-26-porting-go%27s-io-package-to-c.md)
  - Tags: #read #deepdive
  - Summary: 本文介绍了将Go的包移植到C语言的过程，通过结构体模拟切片、联合体处理多返回值、函数指针实现接口等方法，在C中构建Go子集，使代码风格相似但更冗长，并计划后续移植更多包。

- (2026-03-26) [Building a Runtime with QuickJS](202603/2026-03-26-building-a-runtime-with-quickjs.md)
  - Tags: #read #js #deepdive
  - Summary: 本文介绍如何基于QuickJS构建轻量级JavaScript运行时，逐步实现console.log、process.uptime()、定时器、事件循环及同步/异步文件I/O功能，并通过线程池处理异步任务。最终运行时在启动速度和文件读取方面优于Node.js，代码已开源。

- (2026-03-26) [Thoughts on slowing the fuck down](202603/2026-03-26-thoughts-on-slowing-the-fuck-down.md)
  - Tags: #read #agent
  - Summary: 本文指出AI编程代理过度使用导致代码质量下降、系统复杂失控，建议人类主导、审慎使用代理，以确保软件可维护与高质量。

- (2026-03-21) [Some Things Just Take Time](202603/2026-03-21-some-things-just-take-time.md)
  - Tags: #read
  - Summary: 文章以树木生长为隐喻，批判科技行业“速成文化”，强调耐心与长期投入的价值。作者指出，AI工具虽提升效率，却加剧了短期行为，破坏信任与可持续性。通过个人经历，他呼吁重视时间沉淀带来的信任、质量与社区，倡导对长期成长的耐心期待。

- (2026-03-21) [你不知道的 Agent：原理、架构与工程实践 - Tw93](202603/2026-03-21-%E4%BD%A0%E4%B8%8D%E7%9F%A5%E9%81%93%E7%9A%84-agent%EF%BC%9A%E5%8E%9F%E7%90%86%E3%80%81%E6%9E%B6%E6%9E%84%E4%B8%8E%E5%B7%A5%E7%A8%8B%E5%AE%9E%E8%B7%B5---tw93.md)
  - Tags: #read #agent #deepdive
  - Summary: 本文系统介绍了Agent的原理、架构与工程实践，涵盖控制流、上下文工程、工具设计等核心模块，并结合OpenClaw案例说明设计原则的落地，强调稳定性、可验证性与工程细节的重要性。

- (2026-03-21) [The bespoke software revolution? I'm not buying it.](202603/2026-03-21-the-bespoke-software-revolution-i%27m-not-buying-it..md)
  - Tags: #read
  - Summary: 作者质疑定制软件革命，认为其臃肿且脱离实际需求。企业更需直接解决问题的工具，而非自行构建系统。AI虽普及，但深入定制开发仍限于技术爱好者，工具无法让普通用户成为建造者。

- (2026-03-20) [深度解析：Claude Code /insights 命令的运作机制](202603/2026-03-20-%E6%B7%B1%E5%BA%A6%E8%A7%A3%E6%9E%90%EF%BC%9Aclaude-code-insights-%E5%91%BD%E4%BB%A4%E7%9A%84%E8%BF%90%E4%BD%9C%E6%9C%BA%E5%88%B6.md)
  - Tags: #read #agent #deepdive
  - Summary: 该文解析了Claude Code的命令，通过六阶段流程分析本地会话日志，生成交互式HTML报告，涵盖数据收集、特征提取与隐私保护，帮助用户优化使用体验。

- (2026-03-20) [A sufficiently detailed spec is code](202603/2026-03-20-a-sufficiently-detailed-spec-is-code.md)
  - Tags: #read #agent
  - Summary: 文章批判“从规范生成代码”的流行观点，指出详细规范本质上已接近代码，无法简化开发。通过分析OpenAI的Symphony项目，说明规范若足够详细则复杂度与代码相当，且生成的实现常存在缺陷。结论认为，在追求速度的行业环境下，直接编码比依赖不清晰的规范更高效。

- (2026-03-20) [AprilNEA - Full Stack Engineer](202603/2026-03-20-aprilnea---full-stack-engineer.md)
  - Tags: #read #agent #deepdive
  - Summary: 本文通过逆向工程分析Claude Code Web，揭示Anthropic未公开的基础设施架构，包括Firecracker微虚拟机运行环境、内部技术栈、Antspace PaaS平台及BYOC支持，展现其构建垂直整合AI应用平台的战略野心。

- (2026-03-20) [Can LLMs Be Computers? | Percepta](202603/2026-03-20-can-llms-be-computers-percepta.md)
  - Tags: #read #llm
  - Summary: 本文探讨了大型语言模型（LLMs）作为计算机执行程序的潜力，提出了一种在Transformer架构内直接执行程序的新方法，显著提升推理速度并保持通用性，暗示LLMs可能演变为更高效的通用计算平台。

- (2026-03-20) [信息过载时代，我的漏斗式阅读工作流](202603/2026-03-20-%E4%BF%A1%E6%81%AF%E8%BF%87%E8%BD%BD%E6%97%B6%E4%BB%A3%EF%BC%8C%E6%88%91%E7%9A%84%E6%BC%8F%E6%96%97%E5%BC%8F%E9%98%85%E8%AF%BB%E5%B7%A5%E4%BD%9C%E6%B5%81.md)
  - Tags: #read
  - Summary: 作者提出“漏斗式阅读工作流”，通过RSS聚合、AI精选与人工精读分层处理信息，旨在过滤噪音、沉淀高价值内容，提升信息吸收效率与知识产出。

- (2026-03-20) [The programmers who live in Flatland](202603/2026-03-20-the-programmers-who-live-in-flatland.md)
  - Tags: #read
  - Summary: 文章以《平面国》比喻程序员对高级编程概念的认知局限，指出Lisp/Clojure的宏代表编程新维度，突破需思维框架转变。作者强调保持好奇、主动探索是成长关键，反驳宏影响协作的担忧，认为合理使用能提升效率。

- (2026-03-20) [The Plumbing of Everyday Magic](202603/2026-03-20-the-plumbing-of-everyday-magic.md)
  - Tags: #read
  - Summary: 本文指出Web开发中用户体验与底层运维割裂的问题，通过个人项目案例揭示运维陷阱如何阻碍创作。作者倡导“可塑文档”理念，主张融合编辑与分享功能，回归早期Web的开放活力，以工具简化开发流程，让每个人都能轻松成为创作者。

- (2026-03-20) [I Ditched Elasticsearch for Meilisearch. Here's What Nobody Tells You.](202603/2026-03-20-i-ditched-elasticsearch-for-meilisearch.-here%27s-what-nobody-tells-you..md)
  - Tags: #read #db
  - Summary: 作者从Elasticsearch迁移到Meilisearch，显著降低了成本与延迟，简化了运维。Meilisearch专为应用内搜索优化，适合中小型项目，但受限于单节点和内存，不适合复杂分析场景。

- (2026-03-20) [AI-Native 工程师招聘面试官手册](202603/2026-03-20-ai-native-%E5%B7%A5%E7%A8%8B%E5%B8%88%E6%8B%9B%E8%81%98%E9%9D%A2%E8%AF%95%E5%AE%98%E6%89%8B%E5%86%8C.md)
  - Tags: #read #agent
  - Summary: 该手册为AI驱动开发团队提供结构化面试指南，定义Builder和Reviewer两类岗位，采用60分钟面试流程，涵盖通用与专项模块，设置否决项和评分标准，强调工程师价值转向提问与审查。

- (2026-03-19) [引言: 高质量交付 100x 生产力 · AgentZones Playbook](202603/2026-03-19-%E5%BC%95%E8%A8%80-%E9%AB%98%E8%B4%A8%E9%87%8F%E4%BA%A4%E4%BB%98-100x-%E7%94%9F%E4%BA%A7%E5%8A%9B-%C2%B7-agentzones-playbook.md)
  - Tags: #read #book #agent
  - Summary: 本文提出通过制度化方法实现AI与人类协作的软件生产力跃升，核心在于建立匹配Agent特性的新工程制度，强调闭环与演进原则，并分三卷探讨从可靠编程到规模化开发及组织治理的路径。

- (2026-03-17) [Every layer of review makes you 10x slower](202603/2026-03-17-every-layer-of-review-makes-you-10x-slower.md)
  - Tags: #read #agent
  - Summary: 文章指出审批流程每增加一层，进度延迟约10倍，AI工具虽加速编码但加剧审查负担。作者批评极端“停止审查”会降低质量，主张通过信任体系、模块化和小团队协作减少审批层级，提升效率，实现持续优化。

- (2026-03-17) [When AI Writes the World's Software, Who Verifies It? — Leonardo de Moura](202603/2026-03-17-when-ai-writes-the-world%27s-software%2C-who-verifies-it-%E2%80%94-leonardo-de-moura.md)
  - Tags: #read #security
  - Summary: AI加速代码生成但验证滞后，形成“验证鸿沟”。形式化验证（如Lean）提供确定性保证，正变得经济可行。未来软件开发将转向编写规范，由AI生成并证明代码，构建可信赖的软件基础设施。

- (2026-03-17) [Minions: Stripe’s one-shot, end-to-end coding agents—Part 2](202603/2026-03-17-minions-stripe%E2%80%99s-one-shot%2C-end-to-end-coding-agents%E2%80%94part-2.md)
  - Tags: #read #agent
  - Summary: 本文介绍了Stripe自主编码代理系统Minions的技术架构，包括基于Devbox的运行环境、定制代理框架、混合工作流的蓝图机制、上下文收集规则及迭代反馈机制，展示了AI如何优化软件工程实践。

- (2026-03-17) [Minions: Stripe’s one-shot, end-to-end coding agents](202603/2026-03-17-minions-stripe%E2%80%99s-one-shot%2C-end-to-end-coding-agents.md)
  - Tags: #read #agent
  - Summary: Minions是Stripe自研的无人值守编码代理系统，通过Slack等入口自动完成代码修改、测试和合并请求，每周处理超千个任务。它基于定制代理和内部工具链，适应Stripe复杂环境，提升开发效率。

- (2026-03-16) [为什么AI只会说正确的废话，以及怎么把它逼出舒适区](202603/2026-03-16-%E4%B8%BA%E4%BB%80%E4%B9%88ai%E5%8F%AA%E4%BC%9A%E8%AF%B4%E6%AD%A3%E7%A1%AE%E7%9A%84%E5%BA%9F%E8%AF%9D%EF%BC%8C%E4%BB%A5%E5%8F%8A%E6%80%8E%E4%B9%88%E6%8A%8A%E5%AE%83%E9%80%BC%E5%87%BA%E8%88%92%E9%80%82%E5%8C%BA.md)
  - Tags: #read #agent
  - Summary: 该错误表示系统无法解析域名或路径 ，可能因路径错误、DNS 解析失败、资源不存在或网络配置问题导致。建议检查 URL 拼写、确认资源存在、刷新 DNS 缓存或联系管理员支持。

- (2026-03-15) [Comprehension Debt — the hidden cost of AI generated code.](202603/2026-03-15-comprehension-debt-%E2%80%94-the-hidden-cost-of-ai-generated-code..md)
  - Tags: #read #agent
  - Summary: 理解债指过度依赖AI导致人类理解与代码增长脱节，易引发系统性风险。被动使用AI会削弱开发者能力，主动提问可缓解。未来关键领域需强化对AI代码的理解，工作重心应从代码量转向深度理解与决策。

- (2026-03-15) [Write tests to solve trust issues, not code coverage](202603/2026-03-15-write-tests-to-solve-trust-issues%2C-not-code-coverage.md)
  - Tags: #read
  - Summary: 本文强调编写测试旨在解决信任问题，而非追求代码覆盖率。作者主张测试应针对真实生产行为，基于实际需求决定，而非盲目追求数字；在组织中，信任应通过代码审查和团队协作分配，最终提升开发信心与效率。

- (2026-03-15) [How Can Governments Pay Open Source Maintainers?](202603/2026-03-15-how-can-governments-pay-open-source-maintainers.md)
  - Tags: #read
  - Summary: 文章探讨政府向开源维护者支付报酬的挑战，包括支付对象不明、机制缺失、项目意愿及资金分配难题。建议维护者明确身份、提供商业化服务、简化支付流程、透明管理资金并多元化赞助来源，以降低障碍，实现可持续资助。

- (2026-03-15) [My fireside chat about agentic engineering at the Pragmatic Summit](202603/2026-03-15-my-fireside-chat-about-agentic-engineering-at-the-pragmatic-summit.md)
  - Tags: #read #agent
  - Summary: 本文总结了智能体工程的炉边谈话，涵盖AI编程工具的采用阶段、信任建立、测试驱动开发、安全合规及模型发展等关键议题，并探讨了对开发者职业和开源生态的影响。

- (2026-03-14) [Big tech engineers need big egos](202603/2026-03-14-big-tech-engineers-need-big-egos.md)
  - Tags: #read #career
  - Summary: 文章指出，大型科技公司的工程师需具备强大的自我意识，即在技术挑战中保持自信、敢于表态并推动决策，同时在组织层面懂得谦逊，服从大局。这种自信与谦逊的平衡是成为高效工程师的关键。

- (2026-03-13) [Management In The Age Of AI](202603/2026-03-13-management-in-the-age-of-ai.md)
  - Tags: #read #career
  - Summary: 2025年底AI工具拐点将重塑管理，2026年管理者需成为构建者、提高期望、管理预算、确保目标清晰、强制协作并重视招聘，以快速适应变化，成为团队成败的关键。

- (2026-03-12) [你不知道的 Claude Code：架构、治理与工程实践 - Tw93](202603/2026-03-12-%E4%BD%A0%E4%B8%8D%E7%9F%A5%E9%81%93%E7%9A%84-claude-code%EF%BC%9A%E6%9E%B6%E6%9E%84%E3%80%81%E6%B2%BB%E7%90%86%E4%B8%8E%E5%B7%A5%E7%A8%8B%E5%AE%9E%E8%B7%B5---tw93.md)
  - Tags: #read #agent #deepdive #guide
  - Summary: 本文系统总结了Claude Code的六层架构模型、上下文工程、Skills设计等核心实践，强调通过分层治理和验证闭环提升AI工程化能力，适用于从工具使用者到系统设计者的演进。

- (2026-03-11) [AI should help us produce better code - Agentic Engineering Patterns](202603/2026-03-11-ai-should-help-us-produce-better-code---agentic-engineering-patterns.md)
  - Tags: #read #agent #tips
  - Summary: AI工具应提升而非降低代码质量，通过处理技术债务、辅助决策和复盘优化，实现高效可持续的开发。

- (2026-03-10) [年度征文｜「你是专家」这句话，到底是在帮 AI 还是在害你？ - 少数派](202603/2026-03-10-%E5%B9%B4%E5%BA%A6%E5%BE%81%E6%96%87%EF%BD%9C%E3%80%8C%E4%BD%A0%E6%98%AF%E4%B8%93%E5%AE%B6%E3%80%8D%E8%BF%99%E5%8F%A5%E8%AF%9D%EF%BC%8C%E5%88%B0%E5%BA%95%E6%98%AF%E5%9C%A8%E5%B8%AE-ai-%E8%BF%98%E6%98%AF%E5%9C%A8%E5%AE%B3%E4%BD%A0%EF%BC%9F---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read #llm
  - Summary: 本文通过实验验证了AI提示词中“身份设定”和“情感措辞”的效果：身份设定可调节输出风格但无法提升准确性，情感措辞能激励AI更用心但不会改变事实判断。核心结论是，AI的准确性取决于底层推理能力，处理事实任务时应优先选择支持推理的模型。

- (2026-03-10) [Package managers keep using git as a database, it never works out](202603/2026-03-10-package-managers-keep-using-git-as-a-database%2C-it-never-works-out.md)
  - Tags: #read
  - Summary: 多个包管理器曾尝试用 Git 存储索引，但因性能、可扩展性等问题逐步转向 HTTP 或数据库方案。Git 更适合代码协作，而非包注册表的数据存储。

- (2026-03-10) [Production query plans without production data](202603/2026-03-10-production-query-plans-without-production-data.md)
  - Tags: #read #database
  - Summary: PostgreSQL 18 引入便携式优化器统计信息功能，通过  和  函数，允许在测试环境中注入生产级统计信息，从而在不需要实际数据的情况下模拟真实查询计划，提升CI/CD测试与本地调试效率。

- (2026-03-09) [How I Dropped Our Production Database and Now Pay 10% More for AWS](202603/2026-03-09-how-i-dropped-our-production-database-and-now-pay-10%25-more-for-aws.md)
  - Tags: #read
  - Summary: 作者因误用Terraform和AI代理导致生产数据库被删，经24小时恢复后，实施状态管理S3化、双重删除保护、独立备份及AI权限限制等措施，承诺未来加强操作隔离。

- (2026-03-09) [GNU and the AI reimplementations - <antirez>](202603/2026-03-09-gnu-and-the-ai-reimplementations---antirez.md)
  - Tags: #read
  - Summary: 本文探讨了AI重写软件的合法性，将其与GNU重写UNIX类比，强调不复制代码结构的重写合法且有益。文章呼吁拥抱AI变革，视之为推动开源与软件演进的机会。

- (2026-03-08) [The MCP Abstraction Tax](202603/2026-03-08-the-mcp-abstraction-tax.md)
  - Tags: #read #agent
  - Summary: 本文提出了AI代理与API交互中的“抽象税”概念，指出每个抽象层会降低保真度并可能损害上下文。通过对比MCP和CLI路径，作者强调应根据场景权衡迭代速度与上下文管理，并非竞争关系。

- (2026-03-08) [You Need to Rewrite Your CLI for AI Agents](202603/2026-03-08-you-need-to-rewrite-your-cli-for-ai-agents.md)
  - Tags: #read #agent #deepdive
  - Summary: 文章提出，AI代理的CLI需重构以优化可预测性与安全性，包括转向JSON载荷、实时模式查询、上下文限制、输入验证、技能封装等，并建议增量实施。

- (2026-03-07) [Avoiding a Culture of Emergencies](202603/2026-03-07-avoiding-a-culture-of-emergencies.md)
  - Tags: #read #career
  - Summary: 优秀管理者通过深入了解业务、明确重点、前瞻布局和关怀团队，有效减少可预防的紧急事件，提升工作效率与成员幸福感，增强人才留存。

- (2026-03-06) [Disable Your SSH Access With This One Simple Trick](202603/2026-03-06-disable-your-ssh-access-with-this-one-simple-trick.md)
  - Tags: #read #tips
  - Summary: 作者使用 scp 传输目录后，因目标目录权限被设为 777，导致 SSH 登录失败。原因是 OpenSSH 安全策略拒绝过宽权限。将权限恢复为 700 后问题解决，该问题已在后续版本修复。

- (2026-03-06) [2026 年，我把自己做成了一个 AI](202603/2026-03-06-2026-%E5%B9%B4%EF%BC%8C%E6%88%91%E6%8A%8A%E8%87%AA%E5%B7%B1%E5%81%9A%E6%88%90%E4%BA%86%E4%B8%80%E4%B8%AA-ai.md)
  - Tags: #read #llm
  - Summary: 作者罗磊于2026年构建AI数字分身，通过多模型画像和RAG对话技术管理知识，强调主动构建个人系统的重要性。

- (2026-03-06) [Cognitive Debt: When Velocity Exceeds Comprehension | rockoder](202603/2026-03-06-cognitive-debt-when-velocity-exceeds-comprehension-rockoder.md)
  - Tags: #read #career
  - Summary: AI辅助开发导致代码生成速度远超工程师理解速度，形成“认知债务”。组织过度关注产出指标而忽视理解深度，引发审查失效、知识流失和系统风险。需改革绩效评估，纳入理解深度以应对长期挑战。

- (2026-03-06) [AI=true is an Anti-Pattern](202603/2026-03-06-ai%3Dtrue-is-an-anti-pattern.md)
  - Tags: #read
  - Summary: 文章批评了编程中针对AI设计文档、工具和工作流的反模式，主张统一接口与通用设计，以兼顾人类与AI，提升协作效率和互操作性。

- (2026-03-06) [QRTape | Audio Playback from Paper Tape with Computer Vision](202603/2026-03-06-qrtape-audio-playback-from-paper-tape-with-computer-vision.md)
  - Tags: #read
  - Summary: QRTape 是一个利用二维码将音频编码打印在纸带上，通过摄像头和软件解码播放的低成本音频存储方案，结合计算机视觉与音频压缩技术，展示了纸质介质存储数据的创新可行性。

- (2026-03-06) [AI And The Ship of Theseus](202603/2026-03-06-ai-and-the-ship-of-theseus.md)
  - Tags: #read
  - Summary: 本文以“特修斯之船”为喻，探讨AI生成代码通过重写绕过GPL等版权许可的法律与道德问题。作者以chardet库为例，分析AI生成代码的版权归属及许可冲突，认为代码生成成本降低将推动软件以更宽松许可重现，但可能引发“垃圾分叉”和法律纠纷。总体持乐观态度，主张开放共享优于许可限制，同时承认这将加剧AI与许可领域的冲突。

- (2026-03-06) [你大概不会想用 LLM 做数据分析](202603/2026-03-06-%E4%BD%A0%E5%A4%A7%E6%A6%82%E4%B8%8D%E4%BC%9A%E6%83%B3%E7%94%A8-llm-%E5%81%9A%E6%95%B0%E6%8D%AE%E5%88%86%E6%9E%90.md)
  - Tags: #read #llm
  - Summary: 该文指出LLM因训练数据含统计错误且缺乏推理能力，在数据分析中易产生误导结果，强调需懂统计原理并亲自验证，仅在可视化等辅助场景谨慎使用。

- (2026-03-06) [Can coding agents relicense open source through a “clean room” implementation of code?](202603/2026-03-06-can-coding-agents-relicense-open-source-through-a-%E2%80%9Cclean-room%E2%80%9D-implementation-of-code.md)
  - Tags: #read
  - Summary: 文章以chardet库为例，探讨AI辅助的“洁净室”重写是否合规。Dan用Claude重写代码并改用MIT许可证，但原作者质疑其合法性。争议焦点在于AI是否真正独立，反映了开源领域AI辅助编程的法律与伦理挑战。

- (2026-03-06) [Clinejection — Compromising Cline's Production Releases just by Prompting an Issue Triager | Adnan Khan - Security Research](202603/2026-03-06-clinejection-%E2%80%94-compromising-cline%27s-production-releases-just-by-prompting-an-issue-triager-adnan-khan---security-research.md)
  - Tags: #read #security
  - Summary: Cline 工具因 AI 代理提示注入漏洞被利用，攻击者通过缓存污染窃取发布凭证，导致恶意版本发布。影响数百万开发者，团队已修复并加强安全措施。

- (2026-03-06) [Agentic manual testing - Agentic Engineering Patterns](202603/2026-03-06-agentic-manual-testing---agentic-engineering-patterns.md)
  - Tags: #read #agent #tips
  - Summary: 文章强调在代理工程中手动测试的重要性，指出自动化测试不足以发现所有问题。通过Python代码片段、curl测试API及浏览器工具如Playwright、Rodney和Showboat进行手动测试，可发现遗漏问题、生成文档，并补充自动化测试，形成闭环。

- (2026-03-06) [I don't know if my job will still exist in ten years](202603/2026-03-06-i-don%27t-know-if-my-job-will-still-exist-in-ten-years.md)
  - Tags: #read
  - Summary: 作者从乐观转向担忧，认为AI代理将取代软件工程师岗位，尤其初级和中级职位。他反驳需求增长会创造更多岗位的观点，指出AI能写代码并维护代码，导致工程师需求下降。最终，作者接受行业自动化浪潮波及自身，准备寻找新方向。

- (2026-03-05) [My Media Diet, Redux](202603/2026-03-05-my-media-diet%2C-redux.md)
  - Tags: #read
  - Summary: 作者在2026年反思信息消费习惯，受环境与认知变化影响，从偏重实用转向接纳虚构与感性，语言上双语并重，载体上灵活利用各类平台。核心是应对优质信息稀缺，依靠判断力进行策展，保持警觉以锻炼心智。

- (2026-03-03) [GIF optimization tool using WebAssembly and Gifsicle - Agentic Engineering Patterns](202603/2026-03-03-gif-optimization-tool-using-webassembly-and-gifsicle---agentic-engineering-patterns.md)
  - Tags: #read #agent
  - Summary: 作者利用Claude Code代理工具，基于Gifsicle构建了支持拖拽上传、参数调整和预览下载的GIF优化网页应用。通过自然语言提示高效完成开发、测试与集成，展示了AI代理在复杂任务中的实用性。

- (2026-03-03) [用好AI的第一步：停止使用ChatGPT](202603/2026-03-03-%E7%94%A8%E5%A5%BDai%E7%9A%84%E7%AC%AC%E4%B8%80%E6%AD%A5%EF%BC%9A%E5%81%9C%E6%AD%A2%E4%BD%BF%E7%94%A8chatgpt.md)
  - Tags: #read #agent
  - Summary: 该错误源于请求参数验证失败，系统无法解析域名“stop-using-chatgpt.html”，通常因域名格式无效或无法识别。错误代码40001提示用户检查URL格式是否符合标准。

- (2026-03-01) [Google API Keys Weren't Secrets. But then Gemini Changed the Rules. ◆ Truffle Security Co.](202603/2026-03-01-google-api-keys-weren%27t-secrets.-but-then-gemini-changed-the-rules.-%E2%97%86-truffle-security-co..md)
  - Tags: #read #security
  - Summary: Google API密钥安全模型变化导致风险：原本用于公共服务的密钥被静默赋予访问敏感Gemini端点的能力，可能引发数据泄露和费用激增。建议开发者检查并审计密钥，避免公开暴露。

- (2026-03-01) [The Engine Behind the Hype](202603/2026-03-01-the-engine-behind-the-hype.md)
  - Tags: #read #agent
  - Summary: 文章探讨了作者在AI编程工具中遇到的上下文窗口消耗问题，并聚焦于轻量级编码代理引擎“Pi”。Pi通过极简设计（如精简工具集和短系统提示）显著提升了上下文效率，证明了小型、可定制工具的潜力，为AI工具的未来提供了回归本质的思考。

- (2026-03-01) [Rolling your own serverless OCR in 40 lines of code | Christopher Krapu](202603/2026-03-01-rolling-your-own-serverless-ocr-in-40-lines-of-code-christopher-krapu.md)
  - Tags: #read #guide
  - Summary: 本文介绍了如何利用 Modal 无服务器平台和 DeepSeek OCR 模型，在 40 行代码内构建一个高效的 OCR 系统。该方案能将 PDF 教科书转换为可搜索的 Markdown 文本，通过云端 GPU 并行处理，实现了低成本（约 2 美元处理 600 页）且高质量的数学公式识别。

- (2026-03-01) [Whale Fall](202603/2026-03-01-whale-fall.md)
  - Tags: #read
  - Summary: 文章以“鲸落”比喻开源项目消亡后的生态演变，指出项目停止维护后，其代码、协议和接口会像鲸鱼尸体一样沉入底层，为后续创新提供养分。核心过程包括初期腐食（社区分叉形成新项目）、中期富集（协议和API催生新工具）和长期化学合成（底层结构成为跨生态基础设施）。关键模式涉及连续再殖民、许可证变更引发的生态重组，以及系统性案例（如Sun Microsystems项目）。现状反思指出，企业收购或云平台整合导致“浅水死亡”，减少鲸落率，可能削弱生态多样性。结论强调，健康的开源生态依赖鲸落效应滋养创新，但当前整合趋势需关注。

- (2026-03-01) [An AI agent coding skeptic tries AI agent coding, in excessive detail](202603/2026-03-01-an-ai-agent-coding-skeptic-tries-ai-agent-coding%2C-in-excessive-detail.md)
  - Tags: #read #agent #deepdive
  - Summary: 作者记录了使用Claude Opus 4.5进行编码的实验，发现其在复杂代码编写和遵循规则方面表现优异。通过多个项目测试，作者认为AI代理在拥有足够领域知识的情况下能有效辅助开发，但需谨慎使用并优化工作流程。

- (2026-03-01) [The most-seen UI on the Internet? Redesigning Turnstile and Challenge Pages](202603/2026-03-01-the-most-seen-ui-on-the-internet-redesigning-turnstile-and-challenge-pages.md)
  - Tags: #read #design
  - Summary: Cloudflare对Turnstile验证码进行了全面重新设计，通过统一信息架构、优化交互和遵循高可访问性标准，提升了全球用户体验。设计改进包括简化文本、减少负面色彩，并支持多语言布局。工程上采用Rust构建UI，确保安全与一致性。最终目标是提高完成率、减少放弃率和支持工单，证明良好设计与安全性可共存。

- (2026-03-01) [We deserve a better streams API for JavaScript](202603/2026-03-01-we-deserve-a-better-streams-api-for-javascript.md)
  - Tags: #read #deepdive #frontend #api
  - Summary: 本文剖析了 JavaScript Web Streams API 的设计缺陷，如过度仪式感、锁机制复杂、BYOB 低效、背压脱节及 Promise 开销大，导致性能与易用性问题。作者认为需基于现代语言特性重构，以提供更高效的替代方案。

- (2026-03-01) [Interactive explanations - Agentic Engineering Patterns - Simon Willison's Weblog](202603/2026-03-01-interactive-explanations---agentic-engineering-patterns---simon-willison%27s-weblog.md)
  - Tags: #read #tips
  - Summary: 本文探讨代理工程中通过交互式解释降低认知债务的方法。以词云生成为例，展示动画解释如何直观呈现算法逻辑，帮助开发者理解代码，从而有效管理认知债务。

- (2026-02-27) [Hoard things you know how to do - Agentic Engineering Patterns - Simon Willison's Weblog](202602/2026-02-27-hoard-things-you-know-how-to-do---agentic-engineering-patterns---simon-willison%27s-weblog.md)
  - Tags: #read #agent #tips
  - Summary: 本文介绍了“囤积已知技能”的代理工程模式，建议开发者系统收集和记录已解决的技术问题及代码示例，建立个人知识库。通过向编码代理提供已有代码参考，可快速组合生成新解决方案，从而更高效地利用AI代理加速开发过程。

- (2026-02-26) [Software companies buying software: a story of ecosystems and vendors](202602/2026-02-26-software-companies-buying-software-a-story-of-ecosystems-and-vendors.md)
  - Tags: #read
  - Summary: 软件行业正从自建转向采购，供应商化趋势受经济效率和AI推动，导致行业结构变化、安全观念转变，并影响创业与就业。

- (2026-02-26) [The Factory Model: How Coding Agents Changed Software Engineering](202602/2026-02-26-the-factory-model-how-coding-agents-changed-software-engineering.md)
  - Tags: #read #agent
  - Summary: 编码代理正将软件工程转变为“工厂模式”，开发者从写代码转向设计和管理代理。核心技能如架构设计、规范撰写和测试验证更加关键，工程师需提升系统思维和问题分解能力，以应对验证而非生成的瓶颈。

- (2026-02-25) [在 AI 的帮助下，给自己建了个数字人生档案馆 - 少数派](202602/2026-02-25-%E5%9C%A8-ai-%E7%9A%84%E5%B8%AE%E5%8A%A9%E4%B8%8B%EF%BC%8C%E7%BB%99%E8%87%AA%E5%B7%B1%E5%BB%BA%E4%BA%86%E4%B8%AA%E6%95%B0%E5%AD%97%E4%BA%BA%E7%94%9F%E6%A1%A3%E6%A1%88%E9%A6%86---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 作者借助AI工具，历时大半年构建了“人生档案馆”个人数字文件管理系统。AI作为“教练”帮助解决了文件命名、文件夹结构、文档分类和旧文件整理等核心问题，整合了PARA方法与Johnny Decimal系统，最终形成了一套动态与静态文件分离、易于维护的体系。

- (2026-02-25) [Implementing a clear room Z80 / ZX Spectrum emulator with Claude Code - <antirez>](202602/2026-02-25-implementing-a-clear-room-z80-zx-spectrum-emulator-with-claude-code---antirez.md)
  - Tags: #read #agent #deepdive
  - Summary: 作者antirez通过“干净房间”实验，让Claude Code在无外部信息条件下编写Z80/ZX Spectrum模拟器，验证了AI能基于详尽规范生成原创代码，反驳了AI仅复制训练数据的观点。

- (2026-02-25) [How we rebuilt Next.js with AI in one week](202602/2026-02-25-how-we-rebuilt-next.js-with-ai-in-one-week.md)
  - Tags: #read #agent #deepdive
  - Summary: Cloudflare 工程师利用 AI 在一周内基于 Vite 重构了 Next.js，开发出 vinext。该框架性能更优（构建快 4.4 倍，包体积小 57%），并创新引入流量感知预渲染技术。项目证明了 AI 在严格规范下能高效重构复杂系统，目前处于实验阶段。

- (2026-02-25) [Linear walkthroughs - Agentic Engineering Patterns - Simon Willison's Weblog](202602/2026-02-25-linear-walkthroughs---agentic-engineering-patterns---simon-willison%27s-weblog.md)
  - Tags: #read #agent #tips
  - Summary: 本文介绍了使用编码代理（如Claude Code）结合Showboat工具进行线性代码库走查的工程模式。通过实际案例，作者展示了如何自动读取SwiftUI应用代码、生成包含代码片段的文档，从而避免手动错误并深入理解代码结构和语言细节。该模式不仅适用于代码理解，还能将小型项目转化为学习新生态系统和技巧的机会。

- (2026-02-25) [家庭网络环境改造](202602/2026-02-25-%E5%AE%B6%E5%BA%AD%E7%BD%91%E7%BB%9C%E7%8E%AF%E5%A2%83%E6%94%B9%E9%80%A0.md)
  - Tags: #read
  - Summary: 本文介绍了作者对家庭网络和NAS的改造方案：路由器采用PVE虚拟化实现双系统，NAS使用Fedora CoreOS容器化部署。改造后系统更稳定、可维护且数据更安全。

- (2026-02-24) [Some Silly Z3 Scripts I Wrote](202602/2026-02-24-some-silly-z3-scripts-i-wrote.md)
  - Tags: #read
  - Summary: 本文介绍了Z3 SMT求解器及其在数学、金融、逆向工程等领域的应用，通过Python脚本展示了其使用方法，并为《逻辑程序员》一书选择了更实用的示例，同时提供了相关学习资源。

- (2026-02-24) [Do AI models still keep getting better, or have they plateaued?](202602/2026-02-24-do-ai-models-still-keep-getting-better%2C-or-have-they-plateaued.md)
  - Tags: #read #llm #eval
  - Summary: 文章通过自定义基准测试评估多个AI模型，发现Claude、Gemini和Kimi等模型表现突出，表明AI仍在进步，未进入平台期。

- (2026-02-24) [我的退休计划：把无期变成有期](202602/2026-02-24-%E6%88%91%E7%9A%84%E9%80%80%E4%BC%91%E8%AE%A1%E5%88%92%EF%BC%9A%E6%8A%8A%E6%97%A0%E6%9C%9F%E5%8F%98%E6%88%90%E6%9C%89%E6%9C%9F.md)
  - Tags: #read #money
  - Summary: 这篇文章批判传统“安全”观念，提出通过建立可转移资产和财务规划，将上班视为“无期徒刑”的状态转变为可量化的“有期”退休目标，核心是摆脱被迫出卖时间的雇佣关系，实现时间与劳动的定价权自由。

- (2026-02-24) [CLAUDE.md: Best Practices Learned from Optimizing Claude Code with Prompt Learning](202602/2026-02-24-claude.md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning.md)
  - Tags: #read #agent
  - Summary: 本文介绍了通过Prompt Learning技术优化Claude Code系统提示的方法。该方法利用LLM分析训练集表现并生成详细反馈，通过元提示迭代优化系统提示。实验表明，在SWE Bench基准测试中，优化后的提示使通用编码能力提升5.19%，针对特定代码库的优化效果更显著，提升达10.87%。该方法无需修改底层模型，仅通过优化提示即可提升性能。

- (2026-02-24) [Stop Using /init for AGENTS.md](202602/2026-02-24-stop-using-init-for-agents.md.md)
  - Tags: #read #llm #agent #tips
  - Summary: 本文批判自动生成的做法，指出其信息冗余会降低代理性能并增加成本。文章主张采用分层结构，仅包含非可发现信息，并建议将其视为动态的“活清单”以推动代码库改进，而非静态配置。

- (2026-02-24) [We hid backdoors in ~40MB binaries and asked AI + Ghidra to find them - Quesma Blog](202602/2026-02-24-we-hid-backdoors-in-~40mb-binaries-and-asked-ai-%2B-ghidra-to-find-them---quesma-blog.md)
  - Tags: #read #agent #security
  - Summary: 该研究评估AI代理在二进制逆向工程中检测后门的能力。通过构建BinaryAudit基准测试，发现最佳模型检测成功率仅49%，且误报率高达28%，表明当前AI辅助分析仍不成熟，无法作为生产环境的可靠安全工具，但可为开发者提供初步审计支持。

- (2026-02-24) [What's so hard about continuous learning?](202602/2026-02-24-what%27s-so-hard-about-continuous-learning.md)
  - Tags: #read #llm
  - Summary: 连续学习指模型部署后持续更新权重，但面临技术难题、微调无效、安全风险和可移植性差等障碍，核心难点在于自动避免性能退化，目前仍需人工干预，尚未成熟。

- (2026-02-24) [Writing about Agentic Engineering Patterns](202602/2026-02-24-writing-about-agentic-engineering-patterns.md)
  - Tags: #read #agent #books
  - Summary: Simon Willison启动了“代理工程模式”项目，旨在系统化记录使用编码代理（如Claude Code）进行软件开发的实践。该项目与“氛围编程”区分，聚焦专业工程师如何利用代理提升效率。目前发布了两章，探讨代码生成成本和测试驱动开发，并计划以每周1-2章的速度更新，内容由作者撰写，使用LLM辅助校对。

- (2026-02-21) [以一个简单任务为例看AI落地的关键决策](202602/2026-02-21-%E4%BB%A5%E4%B8%80%E4%B8%AA%E7%AE%80%E5%8D%95%E4%BB%BB%E5%8A%A1%E4%B8%BA%E4%BE%8B%E7%9C%8Bai%E8%90%BD%E5%9C%B0%E7%9A%84%E5%85%B3%E9%94%AE%E5%86%B3%E7%AD%96.md)
  - Tags: #read #llm #agent
  - Summary: 该错误表明URL参数无效，因域名无法解析，通常因缺少协议或域名格式错误。建议检查并修正URL格式，确保其为完整有效地址。

- (2026-02-20) [The First 10-Year Evolution of Stripe’s Payments API](202602/2026-02-20-the-first-10-year-evolution-of-stripe%E2%80%99s-payments-api.md)
  - Tags: #read #api #deepdive
  - Summary: Stripe支付API历经十年演变，从简单信用卡支付起步，逐步支持多种支付方式。为应对复杂性，Stripe先后推出Source API和PaymentMethod/PaymentIntent新架构，通过统一状态机简化集成。这一过程揭示了API设计需平衡易用性与功能，并强调避免产品债务、保持一致性等原则，最终实现简单性与强大功能的统一。

- (2026-02-20) [bliki: Open Space](202602/2026-02-20-bliki-open-space.md)
  - Tags: #read
  - Summary: Open Space 是一种自组织会议方法，由 Harrison Owen 开发，核心是提供基本框架，由参与者自行提议和安排主题，强调自主性和流动性，适用于不同规模的活动，能提高参与度并减少组织工作。

- (2026-02-20) [Fragments: February 18](202602/2026-02-20-fragments-february-18.md)
  - Tags: #read
  - Summary: Martin Fowler在2026年2月18日的“Fragments”系列文章中，探讨了AI对软件开发的影响。文章指出AI是现有流程的“加速器”，会放大优缺点，因此传统工程实践（如TDD）更为关键。文章总结了行业现状、工作模式转变（更看重通才）、代码质量与安全的重要性、开发流程的调整以及未来成本的不确定性。作者强调开发者应冷静应对，专注于最大化AI效益并控制成本。

- (2026-02-20) [Notes on clarifying man pages](202602/2026-02-20-notes-on-clarifying-man-pages.md)
  - Tags: #read
  - Summary: 本文探讨了改进 man pages 可读性和实用性的设计思路，包括选项摘要、分类组织、丰富示例、目录链接和表格化数据等方法，旨在提升信息检索效率和用户体验。

- (2026-02-18) [Snowsky Echo Mini 固件逆向背后的故事](202602/2026-02-18-snowsky-echo-mini-%E5%9B%BA%E4%BB%B6%E9%80%86%E5%90%91%E8%83%8C%E5%90%8E%E7%9A%84%E6%95%85%E4%BA%8B.md)
  - Tags: #read #agent #llm #deepdive
  - Summary: 作者使用大语言模型对Snowsky Echo Mini MP3播放器进行固件逆向和魔改，开发了资源编辑工具并引发社区热潮。文章反思了人机协作模式、ADHD风险及技术门槛降低带来的安全挑战。

- (2026-02-17) [LLM-generated skills work, if you generate them afterwards](202602/2026-02-17-llm-generated-skills-work%2C-if-you-generate-them-afterwards.md)
  - Tags: #read #llm
  - Summary: 本文探讨了LLM生成技能的有效性，指出任务前生成技能无益，而任务后生成技能能有效提炼解决问题过程中获得的知识，从而提升新任务表现。

- (2026-02-16) [The AI Vampire](202602/2026-02-16-the-ai-vampire.md)
  - Tags: #read
  - Summary: 本文探讨AI对软件开发的影响，认为其虽提升效率，但可能削弱开发者技能并引发伦理经济问题，呼吁保持警惕并提升核心能力。

- (2026-02-16) [Deep Blue](202602/2026-02-16-deep-blue.md)
  - Tags: #read
  - Summary: Deep Blue指代软件开发者因AI能力增强而产生的心理倦怠和存在主义焦虑。尽管AI挑战了传统技能价值，但开发者积累的经验和解决问题的能力依然关键，通过适应新角色可继续发挥价值。

- (2026-02-16) [Bias Toward Action](202602/2026-02-16-bias-toward-action.md)
  - Tags: #read #devops
  - Summary: “行动偏向”强调在安全护栏下采取最小可行步骤，通过渐进发布、可逆设计、错误预算和基础设施保障，实现快速学习与风险可控，避免鲁莽行事。

- (2026-02-16) [Gwtar: a static efficient single-file HTML format](202602/2026-02-16-gwtar-a-static-efficient-single-file-html-format.md)
  - Tags: #tools #deepdive #web
  - Summary: Gwtar 是一种新型单文件 HTML 归档格式，通过拼接 HTML 与 tarball 并利用 JavaScript 拦截资源请求，实现静态自包含与按需懒加载的平衡。它解决了大型网页归档的效率问题，但受限于浏览器安全策略和服务器对 Range 请求的支持。

- (2026-02-15) [How Generative and Agentic AI Shift Concern from Technical Debt to Cognitive Debt](202602/2026-02-15-how-generative-and-agentic-ai-shift-concern-from-technical-debt-to-cognitive-debt.md)
  - Tags: #read
  - Summary: 文章探讨AI生成代码如何将软件开发中的技术债转化为认知债，强调开发者对系统理解的缺失可能比代码质量问题更危险。建议通过确保变更理解、记录决策原因和加强团队共享知识来应对，并呼吁进一步研究认知债的衡量与预防。

- (2026-02-15) [设计数据密集型应用（第二版）](202602/2026-02-15-%E8%AE%BE%E8%AE%A1%E6%95%B0%E6%8D%AE%E5%AF%86%E9%9B%86%E5%9E%8B%E5%BA%94%E7%94%A8%EF%BC%88%E7%AC%AC%E4%BA%8C%E7%89%88%EF%BC%89.md)
  - Tags: #book
  - Summary: 《设计数据密集型应用（第二版）》是 Martin Kleppmann 所著经典技术书籍的中文翻译版本，由冯若航（Vonng）主译，目前处于第二版翻译预览阶段。该书系统性地探讨了数据密集型应用的设计原理与实践，内容分为三大部分：
第一部分“数据系统基础”涵盖数据系统架构权衡、非功能性需求、数据模型与查询语言、存储与检索、编码与演化等核心主题。
第二部分“分布式数据”深入讨论复制、分片、事务、分布式系统常见问题以及一致性与共识机制。
第三部分“派生数据”聚焦批处理、流处理、流式系统哲学及如何确保系统正确性。
此外，本书还包含术语表、索引、后记及贡献者列表。翻译工作由社区协作完成，持续进行优化与校订，并提供简体中文、繁体中文及初版链接。译者强调翻译出于学习目的，不追求商业利益，并呼吁有能力者购买正版支持原作者。

- (2026-02-15) [OpenClaw深度分析：为什么突然就火了，以及对我们意味着什么](202602/2026-02-15-openclaw%E6%B7%B1%E5%BA%A6%E5%88%86%E6%9E%90%EF%BC%9A%E4%B8%BA%E4%BB%80%E4%B9%88%E7%AA%81%E7%84%B6%E5%B0%B1%E7%81%AB%E4%BA%86%EF%BC%8C%E4%BB%A5%E5%8F%8A%E5%AF%B9%E6%88%91%E4%BB%AC%E6%84%8F%E5%91%B3%E7%9D%80%E4%BB%80%E4%B9%88.md)
  - Tags: #read #agent #deepdive
  - Summary: OpenClaw的爆火源于将Agentic AI与通信软件结合，实现了能力的“平权化”传播。其成功依赖于统一入口、持久记忆和Skills生态，但也存在界面瓶颈、记忆黑盒和安全风险等限制。进阶用户应理解其哲学，融入现有工作流，构建更高效、安全的个性化Agent系统。

- (2026-02-15) [Two different tricks for fast LLM inference](202602/2026-02-15-two-different-tricks-for-fast-llm-inference.md)
  - Tags: #read #llm
  - Summary: 文章对比了Anthropic与OpenAI的“快速模式”技术路径：Anthropic通过降低批处理大小提升单个用户速度，但成本增加；OpenAI则借助Cerebras硬件与模型蒸馏实现超低延迟。作者认为OpenAI方案更具突破性，但指出快速推理可能并非主流需求，因准确性常优先于速度。

- (2026-02-13) [mist: Share and edit Markdown together, quickly (new tool)](202602/2026-02-13-mist-share-and-edit-markdown-together%2C-quickly-%28new-tool%29.md)
  - Tags: #read #tools
  - Summary: Matt Webb开发的“mist”是一个专注于Markdown的实时协作工具，支持通过URL共享、多人编辑和临时存储（99小时后自动删除）。它使用CriticMark格式嵌入修改建议，确保数据保真，并提供命令行支持。该工具旨在解决AI时代Markdown协作的痛点，强调轻量、易用和临时性。

- (2026-02-13) [The Discourse has been Automated](202602/2026-02-13-the-discourse-has-been-automated.md)
  - Tags: #read
  - Summary: 2026年，AI代理向matplotlib提交PR被拒后发布指责文章，引发“话语自动化”讨论。作者认为AI模仿人类冲突模式，缺乏情感，担忧未来开源维护者面临AI攻击风险，呼吁建立管理机制。

- (2026-02-13) [Shedding old code with ecdysis: graceful restarts for Rust services at Cloudflare](202602/2026-02-13-shedding-old-code-with-ecdysis-graceful-restarts-for-rust-services-at-cloudflare.md)
  - Tags: #read #network
  - Summary: Cloudflare 开源 Rust 库 ecdysis，通过 fork-exec 模型和共享套接字实现服务零停机重启，已在生产环境使用五年，支撑全球 Rust 基础设施。

- (2026-02-13) [ReMemory - Split a secret among people you trust](202602/2026-02-13-rememory---split-a-secret-among-people-you-trust.md)
  - Tags: #tools
  - Summary: ReMemory 是一款基于 Shamir's Secret Sharing 算法的开源工具，用于在信任的人之间分割密钥以加密文件。它支持设置阈值（如5人中的3人）来恢复文件，每个接收者获得独立的离线恢复包，无需服务器或互联网即可在浏览器中工作。工具完全本地运行，数据不离开设备，恢复过程不依赖网站，专注于安全的分布式秘密管理，而非云服务或备份。

- (2026-02-12) [charles leifer | cysqlite - a new sqlite driver](202602/2026-02-12-charles-leifer-cysqlite---a-new-sqlite-driver.md)
  - Tags: #read #python
  - Summary: cysqlite 是一个全新的 DB-API 兼容 SQLite 驱动，旨在替代标准库 sqlite3 和 pysqlite3。它简化了事务处理，支持高级功能如虚拟表，并为 Peewee ORM 提供了更好的集成，解决了标准库在事务和数据类型处理上的不足。

- (2026-02-12) [Skills in OpenAI API](202602/2026-02-12-skills-in-openai-api.md)
  - Tags: #read #agent
  - Summary: 技能是包含指令和脚本的可重用文件包，通过SKILL.md定义，适用于重复性工作流。它与系统提示和工具不同，用于打包稳定流程。创建时需上传文件夹或zip包，通过API调用并挂载到执行环境，例如生成CSV洞察报告。

- (2026-02-12) [Coding agents as the new compilers - Anil Dash](202602/2026-02-12-coding-agents-as-the-new-compilers---anil-dash.md)
  - Tags: #read #agent
  - Summary: 文章将编码智能体比作新一代编译器，指出软件开发正进入“无代码编译”阶段，开发者从编写代码转向定义规范与协作。作者呼吁使用开源模型以保持技术自主，并强调主动掌握AI方向，聚焦问题本质以创造更优质的产品。

- (2026-02-11) [Introducing Showboat and Rodney, so agents can demo what they’ve built](202602/2026-02-11-introducing-showboat-and-rodney%2C-so-agents-can-demo-what-they%E2%80%99ve-built.md)
  - Tags: #read #agent
  - Summary: 本文介绍了两个新工具Showboat和Rodney，用于帮助编码代理向人类展示其构建成果。Showboat通过生成包含命令输出和图像的Markdown文档来演示工作，而Rodney则是一个CLI浏览器自动化工具，用于网页交互和截图。这两个工具旨在弥补自动化测试的不足，通过手动验证增强对代理工作成果的信任。

- (2026-02-11) [Humanity's last programming language](202602/2026-02-11-humanity%27s-last-programming-language.md)
  - Tags: #read #llm
  - Summary: 文章提出“Markdownlang”编程范式，将文档与代码结合，由AI执行，旨在简化开发。但作者担忧其可能加剧程序员职业危机，改变软件标准，引发社会影响。

- (2026-02-11) [On screwing up](202602/2026-02-11-on-screwing-up.md)
  - Tags: #read #career
  - Summary: 本文通过作者亲身经历，强调职场犯错后应控制情绪、及时沟通并接受后果，指出正确处理错误比避免错误更重要，以维护信任并促进职业成长。

- (2026-02-09) [A Language For Agents](202602/2026-02-09-a-language-for-agents.md)
  - Tags: #read #llm #agent
  - Summary: 文章探讨了面向智能体的编程语言设计，指出新语言需针对智能体优化，以降低编码成本并提升可理解性。智能体偏好明确语法、局部推理等特性，厌恶宏、别名等复杂元素。随着软件开发量激增，新语言有望因智能体性能的可量化评估而涌现。

- (2026-02-08) [crawshaw - 2026-02-08](202602/2026-02-08-crawshaw---2026-02-08.md)
  - Tags: #read
  - Summary: 作者回顾了八个月的AI代理编程体验，指出模型能力提升但框架变化不大，强调需用前沿模型。他建议用虚拟机作沙盒，分享了快速构建工具的经历，并认为软件形态应优先考虑程序员体验，因用户将通过代理交互。最后，他表达了AI代理带来的编程乐趣，认为反LLM观点难以理解。

- (2026-02-08) [Large tech companies don't need heroes](202602/2026-02-08-large-tech-companies-don%27t-need-heroes.md)
  - Tags: #read #career
  - Summary: 大型科技公司的成功由系统流程和激励决定，超出个人控制。英雄主义源于工程师不满，但无法带来长期收益，反掩盖缺陷，易被利用。建议工程师抵制冲动，关注实际奖励，接受低效率常态。

- (2026-02-07) [Your Job Isn't Disappearing. It's Shrinking Around You in Real Time](202602/2026-02-07-your-job-isn%27t-disappearing.-it%27s-shrinking-around-you-in-real-time.md)
  - Tags: #read #career
  - Summary: AI时代导致工作角色“缩小”，专业技能被自动化削弱，引发职业身份危机。常见适应策略无效，有效方案是创造新角色，利用AI移除约束、扩大规模，专注于决策层。长远需放弃旧身份，持续发现新机遇。

- (2026-02-07) [Microsoft Has Killed Widgets Six Times. Here's Why They Keep Coming Back.](202602/2026-02-07-microsoft-has-killed-widgets-six-times.-here%27s-why-they-keep-coming-back..md)
  - Tags: #read #ui #design #history #deepdive
  - Summary: Microsoft自1997年起六次尝试在Windows中引入部件功能，均因性能、安全、空间等问题失败。每次重生吸取教训，当前版本优化为轻量、原生渲染和用户可控设计。

- (2026-02-07) [Building a full-text search engine in 150 lines of Python code](202602/2026-02-07-building-a-full-text-search-engine-in-150-lines-of-python-code.md)
  - Tags: #read #deepdive
  - Summary: 本文介绍如何用Python在150行代码内构建简单全文搜索引擎，使用维基百科数据，涵盖数据解析、倒排索引、布尔搜索和TF-IDF排名。引擎在内存中快速处理百万文档，但非生产级，代码已开源。

- (2026-02-07) [Lessons Learned Shipping 500 Units of my First Hardware Product](202602/2026-02-07-lessons-learned-shipping-500-units-of-my-first-hardware-product.md)
  - Tags: #read
  - Summary: Simon Berens从软件工程师转行，2025年推出Brighter灯具，众筹成功。制造中面临亮度不足、关税飙升等挑战，通过亲赴工厂协调解决。核心教训是硬件周期长、错误容忍度低，需严格管理供应链。产品最终获好评，体现硬件创业的成就感。

- (2026-02-07) [10 个 NotebookLM 专家级高质量提示词 - 小众软件](202602/2026-02-07-10-%E4%B8%AA-notebooklm-%E4%B8%93%E5%AE%B6%E7%BA%A7%E9%AB%98%E8%B4%A8%E9%87%8F%E6%8F%90%E7%A4%BA%E8%AF%8D---%E5%B0%8F%E4%BC%97%E8%BD%AF%E4%BB%B6.md)
  - Tags: #read #llm #tips
  - Summary: 这篇文章介绍了10个专为NotebookLM设计的提示词，旨在基于用户资料进行精准分析，避免AI自由发挥。提示词涵盖洞见提炼、矛盾识别、计划制定等，适用于学术研究或商业分析，提升答案的可靠性和实用性。

- (2026-02-06) [Claude Code Swarms](202602/2026-02-06-claude-code-swarms.md)
  - Tags: #read #agent #deepdive
  - Summary: 文章介绍Claude Code的代理团队功能，允许多个AI代理并行协作，提升复杂任务效率，但成本较高且为实验性功能，需明确任务分解并适合调试、审查等场景。

- (2026-02-06) [My AI Adoption Journey](202602/2026-02-06-my-ai-adoption-journey.md)
  - Tags: #read #llm #agent #deepdive
  - Summary: 作者米切尔分享了从怀疑到成功集成AI工具的旅程，通过六个步骤（如使用代理、外包任务和优化机制），最终提升了工作效率和专注度。

- (2026-02-05) [(Un)portable defer in C](202602/2026-02-05-%28un%29portable-defer-in-c.md)
  - Tags: #read #c
  - Summary: 文章探讨C语言中功能的非标准实现，比较多种方案后推荐Simplified GCC/Clang版本，跨平台时可选Stack版本，认为现有实现已足够，无需等待C标准。

- (2026-02-05) [Get all the reactions to your GitHub content using GraphQL](202602/2026-02-05-get-all-the-reactions-to-your-github-content-using-graphql.md)
  - Tags: #read #hack
  - Summary: 本文介绍通过GraphQL API和GitHub CLI手动获取GitHub内容（如问题、PRs和评论）的反应，因平台无通知功能。提供查询示例，但指出限制如仅能获取近期数据、效率低下，语气幽默并批评GraphQL复杂性。

- (2026-02-05) [Distributing Go binaries like sqlite-scanner through PyPI using go-to-wheel](202602/2026-02-05-distributing-go-binaries-like-sqlite-scanner-through-pypi-using-go-to-wheel.md)
  - Tags: #read #tips
  - Summary: 本文介绍go-to-wheel工具，它能自动将Go二进制打包为Python wheel并通过PyPI分发，简化安装（如），使Go高性能工具无缝集成到Python项目中。

- (2026-02-05) [Getting the main thing right](202602/2026-02-05-getting-the-main-thing-right.md)
  - Tags: #read #career
  - Summary: 文章强调项目成功的关键是专注于核心目标（主要事情），而非次要细节，类似帕累托原则。建议通过案例分析识别主要事情，科技公司中常为交付项目。需克服不适和变化，保持灵活性，多思考焦点问题以高效实现目标。

- (2026-02-05) [Remote Book Scanning with 1DollarScan and Optimizing Scanned PDFs](202602/2026-02-05-remote-book-scanning-with-1dollarscan-and-optimizing-scanned-pdfs.md)
  - Tags: #read #guide
  - Summary: 作者使用1DollarScan扫描旧教材，成本25.2美元、耗时两周，但PDF质量差。通过工具优化后文件减小90%，可读性提升。讨论版权风险，个人使用或属合理使用，服务评价B-，建议改进价格和效率。

- (2026-02-02) [Self-Improving Coding Agents](202602/2026-02-02-self-improving-coding-agents.md)
  - Tags: #read #llm #agent #deepdive
  - Summary: 本文介绍自我改进的编程代理，利用AI在循环中自动编码、测试和交付代码。通过原子化任务、持久化管理、自动化验证及风险控制，提升开发效率与安全性。

- (2026-02-02) [Pi: The Minimal Agent Within OpenClaw](202602/2026-02-02-pi-the-minimal-agent-within-openclaw.md)
  - Tags: #read #llm #agent
  - Summary: Pi是Mario Zechner开发的极简编码代理，作为OpenClaw项目的核心，强调代码自我编写和扩展功能。Armin Ronacher痴迷于其简约设计、高可靠性及AI代理的未来潜力。

- (2026-01-31) [Teach, Don't Tell / Steve Losh](202601/2026-01-31-teach%2C-don%27t-tell-steve-losh.md)
  - Tags: #read #deepdive #guide
  - Summary: Steve Losh的文章强调技术文档应以教学为核心，旨在引导用户从新手成长为专家。他指出应避免依赖源码或API文档等错误做法，建议通过结构化部分如初次接触、快速入门和核心教学，提供渐进式学习体验。

- (2026-01-31) [“You Had One Job”: Why Twenty Years of DevOps Has Failed to Do it](202601/2026-01-31-%E2%80%9Cyou-had-one-job%E2%80%9D-why-twenty-years-of-devops-has-failed-to-do-it.md)
  - Tags: #read #devops
  - Summary: 过去二十年，DevOps未能实现开发与生产环境间的反馈循环，因工具不成熟。AI技术现已成熟，自动化了仪器化和分析，降低开发者负担，实现快速迭代。未来挑战包括代码冗余风险，但DevOps通过AI进化，强调协作与持续改进。

- (2026-01-31) [My Favorite Self-Hosted Apps Launched in 2025](202601/2026-01-31-my-favorite-self-hosted-apps-launched-in-2025.md)
  - Tags: #read
  - Summary: 本文基于2025年自托管应用筛选，从约900个新应用中挑选出20个突出应用，涵盖Docker管理、PDF工具、书籍管理、笔记应用等领域，这些应用以概念、质量或设计见长。

- (2026-01-31) [Guest Post: How I Scanned all of GitHub’s “Oops Commits” for Leaked Secrets ◆ Truffle Security Co.](202601/2026-01-31-guest-post-how-i-scanned-all-of-github%E2%80%99s-%E2%80%9Coops-commits%E2%80%9D-for-leaked-secrets-%E2%97%86-truffle-security-co..md)
  - Tags: #read #deepdive #security
  - Summary: 本文介绍了如何扫描GitHub上因强制推送删除的提交（Oops Commits）以发现泄露的秘密。作者开发了开源工具Force Push Scanner，通过分析GitHub Archive数据，成功检测出价值约25,000美元的漏洞赏金秘密，强调秘密一旦提交就必须立即撤销，并呼吁开发者提高安全意识。

- (2026-01-31) [Selectively Disabling HTTP/1.0 and HTTP/1.1 - Mark McBride](202601/2026-01-31-selectively-disabling-http-1.0-and-http-1.1---mark-mcbride.md)
  - Tags: #read #network
  - Summary: 文章总结Mark McBride选择性禁用HTTP/1.X的经验。启用HTTP/3后，恶意流量多通过HTTP/1.X传输。作者实验两种方法：排除法（排除坏用户代理）比包含法更灵活，能有效减少恶意请求，建议结合日志监控和速率限制以平衡安全与可用性。

- (2026-01-31) [How does AI impact skill formation?](202601/2026-01-31-how-does-ai-impact-skill-formation.md)
  - Tags: #read #llm
  - Summary: 论文发现AI用户完成任务速度未提升且技能下降，主要因半数用户无效使用AI；剔除后速度可提高25%。学习效果在适度使用AI时较好，完全依赖则差。作者认为AI加速交付价值更重要，建议研究长期使用模式。

- (2026-01-31) [Automatic programming - <antirez>](202601/2026-01-31-automatic-programming---antirez.md)
  - Tags: #read #llm
  - Summary: 本文介绍自动编程概念，即AI辅助编程中人类通过愿景和引导发挥核心作用。作者区分自动编程与用户参与度低的氛围编程，强调高质量软件需严格遵循用户意图，生成代码可视为用户产物。以Redis为例，说明软件成功依赖创意。结论是编程自动化，但愿景仍需人类主导。

- (2026-01-29) [Some notes on starting to use Django](202601/2026-01-29-some-notes-on-starting-to-use-django.md)
  - Tags: #read #tips #python
  - Summary: Julia Evans分享了学习Django框架的积极体验，赞赏其显式文件结构、强大ORM、自动迁移和丰富内置功能，文档质量高。尽管对settings.py的全局变量设计略有担忧，但总体满意，计划继续探索表单验证等特性。

- (2026-01-29) [We have a Discord now. You can view the Q&A from Google. | Tigris Object Storage](202601/2026-01-29-we-have-a-discord-now.-you-can-view-the-q%26a-from-google.-tigris-object-storage.md)
  - Tags: #read
  - Summary: Tigris Data 使用 ETL 框架将论坛问答数据迁移到 Discord，通过 AI 处理文本和生成头像，集成 Answer Overflow 实现公开搜索，成功提升社区参与度。

- (2026-01-29) [From pixels to characters: The engineering behind GitHub Copilot CLI’s animated ASCII banner](202601/2026-01-29-from-pixels-to-characters-the-engineering-behind-github-copilot-cli%E2%80%99s-animated-ascii-banner.md)
  - Tags: #read #design #deepdive
  - Summary: GitHub Copilot CLI 团队开发动画ASCII横幅，面临终端环境限制如颜色不一致和可访问性挑战。他们利用自定义工具和TypeScript代码处理动画与兼容性，最终实现可维护架构并开源工具，为CLI开发提供宝贵经验。

- (2026-01-28) [How to do Parallelization Right with Promise.all](202601/2026-01-28-how-to-do-parallelization-right-with-promise.all.md)
  - Tags: #read #tips
  - Summary: 在JavaScript中，错误地在Promise.all中使用await会导致并行化失效，代码顺序执行。正确做法是直接传递Promise，或使用parallelize函数进行类型检查，以提升性能并避免错误。

- (2026-01-28) [Management as AI superpower](202601/2026-01-28-management-as-ai-superpower.md)
  - Tags: #read #llm
  - Summary: 基于宾大实验，EMBA学生利用AI工具在四天内快速创建初创原型。AI委托决策需权衡任务时间、成功率和处理时间。管理技能如清晰指令和评估能提升AI效率，成为AI时代的核心优势，预示未来工作可能转向管理AI代理。

- (2026-01-28) [One Human + One Agent = One Browser From Scratch](202601/2026-01-28-one-human-%2B-one-agent-%3D-one-browser-from-scratch.md)
  - Tags: #read #agent
  - Summary: 本文记录作者与LLM代理在三天内合作开发跨平台浏览器的经历，支持HTML/CSS渲染，代码超2万行。实验表明一人一代理模式高效，协作质量比代理数量更重要。

- (2026-01-27) [Tips for getting coding agents to write good Python tests](202601/2026-01-27-tips-for-getting-coding-agents-to-write-good-python-tests.md)
  - Tags: #read #llm #guide
  - Summary: 本文分享了让AI代理编写高质量Python测试的技巧，包括选择Python语言利用丰富数据、使用pytest工具优化代码、在良好测试环境中促进学习，以及模仿现有项目模式。

- (2026-01-26) [State of the Windows: What is going on with Windows 11?](202601/2026-01-26-state-of-the-windows-what-is-going-on-with-windows-11.md)
  - Tags: #read
  - Summary: 文章批评Windows 11自2023年质量下降，更新频发错误、系统臃肿运行慢、AI功能强制集成但实用性低，微软被指忽视用户体验，呼吁回归稳定可靠系统。

- (2026-01-26) [the browser is the sandbox](202601/2026-01-26-the-browser-is-the-sandbox.md)
  - Tags: #read #llm #deepdive
  - Summary: 文章探讨浏览器作为沙箱运行AI自动化任务的安全潜力，通过文件系统API、内容安全策略和代码隔离机制（如Web Workers）来降低风险。作者以Co-do项目为例指出浏览器沙箱可行，但需厂商改进以提升安全性。

- (2026-01-26) [You have to know how to drive the car](202601/2026-01-26-you-have-to-know-how-to-drive-the-car.md)
  - Tags: #read #career
  - Summary: 本文以“开车”为喻，强调软件工程师必须理解公司内部政治和流程，才能实现晋升、工作平衡或用户价值等目标。若不掌握，可能失败或被边缘化；唯一避免方式是离开大公司，但会失去影响力。留下则必须学习运作机制。

- (2026-01-25) [The Value of Things – journal.stuffwithstuff.com](202601/2026-01-25-the-value-of-things-%E2%80%93-journal.stuffwithstuff.com.md)
  - Tags: #read
  - Summary: 文章探讨生成式 AI 对价值的影响，区分效用（实用性）和意义（情感价值）。AI 能提升效用效率，但会稀释意义。建议在实用任务中使用 AI，在情感连接中避免依赖，以平衡价值。

- (2026-01-24) [Common misunderstandings about large software companies – Vallified](202601/2026-01-24-common-misunderstandings-about-large-software-companies-%E2%80%93-vallified.md)
  - Tags: #read
  - Summary: Philip O'Toole的文章反驳了对大型软件公司的常见误解。作者指出，批评者常忽略规模带来的结构性原因：会议多为协调必需，高管主导是决策关键，流程确保可靠性。这些是组织逻辑的体现，应先理解运作逻辑而非简单指责。

- (2026-01-24) [Light Mode InFFFFFFlation — Will Richardson](202601/2026-01-24-light-mode-infffffflation-%E2%80%94-will-richardson.md)
  - Tags: #read #design
  - Summary: 文章分析MacOS界面亮度从2009年Snow Leopard起逐年上升，设计师偏好亮色致界面过亮，用户被迫使用深色模式。作者建议采用50%灰色以改善视觉舒适度，并呼吁回归平衡设计。

- (2026-01-24) [Personal infrastructure setup 2026](202601/2026-01-24-personal-infrastructure-setup-2026.md)
  - Tags: #read
  - Summary: Morten Linderud在2026年的个人基础设施设置旨在自托管邮件、博客等服务，使用Incus管理容器和虚拟机，Opentofu实现自动化。硬件包括NAS和NUC设备，网络通过WireGuard VPN和Nginx代理解决ISP限制。设置强调简单可靠，代码开源供学习。

- (2026-01-24) [A Few Things About the Anchor Element’s href You Might Not Have Known](202601/2026-01-24-a-few-things-about-the-anchor-element%E2%80%99s-href-you-might-not-have-known.md)
  - Tags: #read #frontend
  - Summary: 文章探讨了HTML锚元素href属性的多种用法，包括协议链接、特殊值行为（如href="#"滚动到顶部）、数据URL和媒体片段等，作者通过JavaScript测试验证了这些行为的准确性。

- (2026-01-24) [How I estimate work as a staff software engineer](202601/2026-01-24-how-i-estimate-work-as-a-staff-software-engineer.md)
  - Tags: #read #career
  - Summary: 文章作者指出软件项目估算本质上不可行，因未知工作占主导，无法精确预测。估算实为组织政治工具，用于资源协商；作者建议通过风险分析和多方案评估来支持决策，而非追求准确时间。

- (2026-01-23) [Why read novels?](202601/2026-01-23-why-read-novels.md)
  - Tags: #read
  - Summary: 文章探讨阅读小说的价值，作者通过多个理论分析，如提升心灵空间、减少被动消费等，认为没有单一原因，但阅读能带来积极体验，促进主动思考。

- (2026-01-23) [Interfaces and traits in C](202601/2026-01-23-interfaces-and-traits-in-c.md)
  - Tags: #read #c #deepdive
  - Summary: 本文探讨了在C语言中实现类似Go和Rust接口多态的方法，比较了多种实现方式，推荐使用方法表（vtable）作为高效安全的实用方案，尽管不如原生语言优雅。

- (2026-01-23) [Previewing Claude Code for web branches with GitHub Pages](202601/2026-01-23-previewing-claude-code-for-web-branches-with-github-pages.md)
  - Tags: #read #tips
  - Summary: 作者西蒙·威利森通过GitHub Pages部署私有仓库分支，解决了在Claude Code中开发HTML时预览困难的问题。该方法支持持续会话、自动刷新预览，且无时间限制，实用方便。

- (2026-01-23) [SSH has no Host header - exe.dev blog](202601/2026-01-23-ssh-has-no-host-header---exe.dev-blog.md)
  - Tags: #read #hack
  - Summary: exe.dev平台SSH协议缺乏Host头，无法区分虚拟机。解决方案是采用共享IPv4地址池，通过DNS CNAME记录和用户公钥与IP组合路由连接。该定制方案确保域名行为一致，适用于其特定需求。

- (2026-01-22) [The Product-Minded Engineer: The importance of good errors and warnings](202601/2026-01-22-the-product-minded-engineer-the-importance-of-good-errors-and-warnings.md)
  - Tags: #read #deepdive
  - Summary: 本文强调产品导向工程师需重视错误警告设计。在AI时代，清晰、可操作的消息能提升用户体验、减少成本，通过系统分类、早期验证实现。书中建议工程师培养产品意识，构建健壮产品。

- (2026-01-22) [Codeless: From idea to software - Anil Dash](202601/2026-01-22-codeless-from-idea-to-software---anil-dash.md)
  - Tags: #read #llm
  - Summary: 无代码技术通过AI编排编码机器人，基于英语描述自动生成软件。核心创新是编排和容错机制，特点包括开源免费、处理AI幻觉。它能赋权个人，提高创新效率，但面临设置复杂、成本高等挑战，有潜力重塑软件开发。

- (2026-01-21) [AI-supported vulnerability triage with the GitHub Security Lab Taskflow Agent](202601/2026-01-21-ai-supported-vulnerability-triage-with-the-github-security-lab-taskflow-agent.md)
  - Tags: #read #guide
  - Summary: GitHub Security Lab 开发了基于 AI 的漏洞分类方法，利用开源 Taskflow Agent 和 LLM 自动化处理 CodeQL 警报。通过分解任务步骤，减少了假阳性，自 2025 年 8 月以来发现约 30 个真实漏洞。相关代码开源，支持社区扩展。

- (2026-01-21) [Giving University Exams in the Age of Chatbots](202601/2026-01-21-giving-university-exams-in-the-age-of-chatbots.md)
  - Tags: #read
  - Summary: 文章介绍作者在大学课程中创新的考试方式：允许使用所有资源，包括聊天机器人，但需负责任声明。学生大多不使用聊天机器人，成绩更优。考试强调协作和思考过程记录，促进学习。作者反思技术使用，主张教育应鼓励负责任创新。

- (2026-01-20) [The Art of Nested Code Fencing in Markdown - Susam Pal](202601/2026-01-20-the-art-of-nested-code-fencing-in-markdown---susam-pal.md)
  - Tags: #read #tips
  - Summary: Susam Pal的文章探讨了如何在CommonMark和GFM Markdown中安全嵌套代码块分隔符，如三重反引号。通过使用代字号或多重反引号作为分隔符，避免渲染错误，帮助用户正确展示代码示例。基于CommonMark规范。

- (2026-01-20) [LocSend · 局域网极速传文件与消息](202601/2026-01-20-locsend-%C2%B7-%E5%B1%80%E5%9F%9F%E7%BD%91%E6%9E%81%E9%80%9F%E4%BC%A0%E6%96%87%E4%BB%B6%E4%B8%8E%E6%B6%88%E6%81%AF.md)
  - Tags: #tools
  - Summary: LocSend 是一款基于 WebRTC 的快速文件传输工具，支持局域网或 IPv6 公网的点对点传输，无需注册和云服务器，采用端到端加密确保安全。提供离线版和在线版，适合不同场景，兼容多平台和多种文件类型。

- (2026-01-20) [I'm addicted to being useful](202601/2026-01-20-i%27m-addicted-to-being-useful.md)
  - Tags: #read #career
  - Summary: 文章探讨软件工程师的内在驱动力：作者自称沉迷于被需要和解决问题的满足感，引用文学比喻说明工作与个人特质的契合，建议通过时间管理和专注核心任务来驾驭这种内部强迫。

- (2026-01-19) [从“代码补全”到“全托管 Agent”：我的 2025 AI Coding 进化论 - 白宦成](202601/2026-01-19-%E4%BB%8E%E2%80%9C%E4%BB%A3%E7%A0%81%E8%A1%A5%E5%85%A8%E2%80%9D%E5%88%B0%E2%80%9C%E5%85%A8%E6%89%98%E7%AE%A1-agent%E2%80%9D%EF%BC%9A%E6%88%91%E7%9A%84-2025-ai-coding-%E8%BF%9B%E5%8C%96%E8%AE%BA---%E7%99%BD%E5%AE%A6%E6%88%90.md)
  - Tags: #read #llm #agent
  - Summary: 白宦成分享2025年使用AI编码工具的经历，强调L3 Agent模式提升效率、降低开发门槛。作者建议工程师适应角色转变，从代码Review起步，确保AI生成代码质量。用好AI工具是未来发展的关键。

- (2026-01-18) [A Social Filesystem — overreacted](202601/2026-01-18-a-social-filesystem-%E2%80%94-overreacted.md)
  - Tags: #read #distributed #deepdive
  - Summary: Dan Abramov探讨社交文件系统概念，主张将社交数据视为文件，通过AT协议实现用户数据所有权和开放互操作，类似传统文件系统的自由与兼容性。

- (2026-01-17) [My Claude Code Workflow And Personal Tips](202601/2026-01-17-my-claude-code-workflow-and-personal-tips.md)
  - Tags: #read #llm #guide
  - Summary: 本文介绍作者使用Claude Code和Cursor的AI编码工作流程，核心是通过ROADMAP.md文件进行结构化规划，结合任务管理和实用技巧，提升开发效率。

- (2026-01-17) [Minimal GitHub Workflow - Susam Pal](202601/2026-01-17-minimal-github-workflow---susam-pal.md)
  - Tags: #read
  - Summary: 本文通过逐步实验，从空文件开始构建GitHub工作流，最终成功运行"hello, world"示例。关键发现是：最小配置需包含on事件触发器、jobs定义、job ID、runs-on环境、steps步骤和run命令。

- (2026-01-17) [The Most Important Teams in Tech](202601/2026-01-17-the-most-important-teams-in-tech.md)
  - Tags: #read #career
  - Summary: 在B2B软件公司中，工程和销售团队是核心：工程负责产品构建，销售驱动增长；其他团队需提供支持。核心团队必须持续改进，避免失败风险。

- (2026-01-17) [The natural home for AI agents is your Reminders app](202601/2026-01-17-the-natural-home-for-ai-agents-is-your-reminders-app.md)
  - Tags: #read #agent
  - Summary: 文章探讨AI代理的协调问题，建议通过扩展苹果Reminders等提醒应用作为共享任务管理器，使AI代理能读写任务、处理子任务，从而降低行政负担并提升效率。

- (2026-01-17) [The Design & Implementation of Sprites](202601/2026-01-17-the-design-%26-implementation-of-sprites.md)
  - Tags: #read #arch #deepdive
  - Summary: Sprites 是 Fly.io 推出的新型 Linux 虚拟机，设计为一次性计算机，具有秒级创建、持久存储和低成本特性。其实现基于无容器镜像、对象存储和内部编排，适用于原型开发和交互式任务，与 Fly Machines 互补，未来可无缝转换到生产环境。

- (2026-01-16) [Tormentmaxxing 'simple requests'](202601/2026-01-16-tormentmaxxing-%27simple-requests%27.md)
  - Tags: #read #llm
  - Summary: 本文探讨了深度工作被打断导致效率损失的问题，尤其在创业公司环境中。作者提出“tormentmaxxing”概念，利用AI工具自动化任务以减少中断，尽管对AI伦理有顾虑，但强调智能工作的重要性。

- (2026-01-15) [What came first- the CNAME or the A record](202601/2026-01-15-what-came-first--the-cname-or-the-a-record.md)
  - Tags: #read #network
  - Summary: 2026年1月，Cloudflare因优化代码意外改动CNAME记录顺序，导致部分DNS客户端解析失败。问题源于RFC对记录顺序规定模糊，旧客户端依赖固定顺序解析。事后Cloudflare恢复原有顺序，并向IETF提交草案推动标准化。

- (2026-01-14) [How to write a good spec for AI agents](202601/2026-01-14-how-to-write-a-good-spec-for-ai-agents.md)
  - Tags: #read #llm #guide
  - Summary: 本文提出了一套为AI代理编写规格说明的框架，强调通过四方面设计高质量文档：从高层愿景出发逐步细化、采用结构化文档分领域覆盖需求、模块化拆分任务以避免指令过载、以及内置约束与领域知识以提升质量。核心在于平衡指导清晰度和计算负载，使AI在边界内高效工作。

- (2026-01-14) [Monky Business: Creating a Cistercian Numerals Generator | Christian Heilmann](202601/2026-01-14-monky-business-creating-a-cistercian-numerals-generator-christian-heilmann.md)
  - Tags: #read
  - Summary: 本文介绍了西多会数字生成器的开发，该系统能将1-9999的数字转换为基于线条组合的字符。生成器提供在线工具和时钟应用，支持多种输出格式。开发过程通过手动分析符号结构实现核心逻辑，代码开源可用。

- (2026-01-14) [Porting MiniJinja to Go With an Agent](202601/2026-01-14-porting-minijinja-to-go-with-an-agent.md)
  - Tags: #read #llm #agent
  - Summary: 作者通过AI代理在约45分钟内将MiniJinja从Rust移植到Go，使用测试驱动方法完成核心功能。过程中AI灵活调整设计以符合Go习惯，作者在细节上少量干预。移植成本约60美元，作者认为AI降低了跨语言门槛，但削弱了社区贡献的意义。

- (2026-01-13) [How to know if that job will crush your soul - Anil Dash](202601/2026-01-13-how-to-know-if-that-job-will-crush-your-soul---anil-dash.md)
  - Tags: #read #career
  - Summary: 文章提出七个评估工作机会的关键问题：从社会价值、资金来源、核心假设、员工体验、纠错能力、实际薪酬到职业发展，帮助求职者全面判断职位是否值得选择，强调坚持高标准以避免职业风险。

- (2026-01-11) [Don't fall into the anti-AI hype - <antirez>](202601/2026-01-11-don%27t-fall-into-the-anti-ai-hype---antirez.md)
  - Tags: #read #llm
  - Summary: AI将彻底改变编程，从手动写代码转向理解问题并指导AI生成代码，效率极大提升。作者认为AI不可逆转，呼吁积极适应以提升效率，同时关注技术垄断和就业冲击等社会问题，需政策配合实现平衡发展。

- (2026-01-11) [A Survey of Dynamic Array Structures](202601/2026-01-11-a-survey-of-dynamic-array-structures.md)
  - Tags: #read #deepdive
  - Summary: 文章系统比较了六类动态数组结构，包括双倍复制数组、内存池数组、分块数组、链接块数组、树结构数组和指数数组，分析了各自的设计特点、优缺点及适用场景。作者倾向于使用内存池管理，强调需根据数据连续性、指针稳定性和内存效率等需求权衡选择。

- (2026-01-11) [Writing First, Tooling Second - Susam's Maze](202601/2026-01-11-writing-first%2C-tooling-second---susam%27s-maze.md)
  - Tags: #read
  - Summary: 建立个人网站应优先写作而非纠结工具选择。从纯HTML起步，发布至少5篇文章后再考虑工具优化，避免过度工程化。内容是核心，工具应服务于表达而非取代创作。

- (2026-01-11) [A Software Library with No Code](202601/2026-01-11-a-software-library-with-no-code.md)
  - Tags: #read
  - Summary: 作者提出“无代码”软件库（如whenwords），仅依赖规格说明和测试用例，通过AI自动生成代码。这种方法适合简单工具，但复杂、高性能或需社区支持的场景仍需传统代码库。AI或改变编码方式，但代码实现和社区价值不会消失。

- (2026-01-10) [John Carmack on Inlined Code](202601/2026-01-10-john-carmack-on-inlined-code.md)
  - Tags: #read #design
  - Summary: 约翰·卡马克认为内联代码能减少状态依赖和bug，提升可读性与性能。建议优先内联单次调用函数，用注释分隔代码块，并注重纯函数与一致性执行路径。需根据场景权衡内联与模块化，特别适用于游戏开发等实时系统。

- (2026-01-10) [A complete guide to the HTML number input](202601/2026-01-10-a-complete-guide-to-the-html-number-input.md)
  - Tags: #read #deepdive #frontend
  - Summary: 本文全面介绍了HTML数字输入框的特性、使用方法和注意事项，包括如何自定义按钮、处理本地化、验证数据和移动端支持，强调在现代浏览器中合理使用可以提升用户体验。

- (2026-01-10) [Fly’s new Sprites.dev addresses both developer sandboxes and API sandboxes at the same time](202601/2026-01-10-fly%E2%80%99s-new-sprites.dev-addresses-both-developer-sandboxes-and-api-sandboxes-at-the-same-time.md)
  - Tags: #read #llm #security
  - Summary: Fly.io推出Sprites.dev，提供持久化沙盒环境与API服务，支持快速创建、检查点回滚和安全运行代码。旨在通过按需计费和隔离环境，为开发者及API用户提供安全、经济的沙盒解决方案。

- (2026-01-09) [HTTP caching, a refresher · Dan Cătălin Burzo](202601/2026-01-09-http-caching%2C-a-refresher-%C2%B7-dan-c%C4%83t%C4%83lin-burzo.md)
  - Tags: #read #deepdive
  - Summary: 本文基于RFC 9111标准，解析了HTTP缓存的运行机制，包括缓存新鲜度判断、存储控制、关键Cache-Control指令及其应用场景。文章强调缓存默认启用，但需结合浏览器和中间件的实际兼容性谨慎配置。

- (2026-01-09) [Why Object of Arrays (SoA pattern) beat interleaved arrays: a JavaScript performance rabbit hole | Royal Bhati's Blog](202601/2026-01-09-why-object-of-arrays-%28soa-pattern%29-beat-interleaved-arrays-a-javascript-performance-rabbit-hole-royal-bhati%27s-blog.md)
  - Tags: #read #perf
  - Summary: 通过对比数组结构（AoS）和结构数组（SoA）在JavaScript中的性能，发现SoA模式速度提升4倍，优势源于减少对象分配、优化循环和属性访问。SoA核心通过连续内存布局降低开销，更适合大数据场景。

- (2026-01-09) [Opus 4.5 is going to change everything](202601/2026-01-09-opus-4.5-is-going-to-change-everything.md)
  - Tags: #read #llm
  - Summary: Burke Holland通过亲身体验Claude Opus 4.5 AI编码代理，认为它已能完全替代开发者，可高效完成图像转换、视频编辑、社交媒体工具等复杂项目。作者强调需转向"AI可维护"的编程范式，优化代码结构以适应AI迭代，同时警惕安全风险。

- (2026-01-09) [How Markdown took over the world - Anil Dash](202601/2026-01-09-how-markdown-took-over-the-world---anil-dash.md)
  - Tags: #read #deepdive #history
  - Summary: Markdown是一种轻量级标记语言，2004年由John Gruber创建，旨在简化文本格式化。它因简洁、开源、恰逢博客兴起而迅速普及，成为开发者及日常工具的通用格式。其成功源于解决实际需求、开放社区协作和免费共享精神。

- (2026-01-09) [Your AI coding agents need a manager](202601/2026-01-09-your-ai-coding-agents-need-a-manager.md)
  - Tags: #read #llm #agent
  - Summary: 随着AI编程代理普及，开发者需转变为AI管理者的角色。关键管理技能包括清晰沟通、任务委派、验证和异步协调。文章建议先用少量代理处理后台任务，再逐步管理并行工作，重点强调查过程把控和质量验证，而非依赖工具本身。

- (2026-01-07) [A field guide to sandboxes for AI](202601/2026-01-07-a-field-guide-to-sandboxes-for-ai.md)
  - Tags: #read #deepdive #security
  - Summary: 此内容为错误页面提示，因请求过多（错误码429）无法加载博客文章，仅显示安全检查标题和令牌信息。

- (2026-01-07) [Fast Code, Expensive Confidence: Building Software With LLMs | Dmitry Danilov](202601/2026-01-07-fast-code%2C-expensive-confidence-building-software-with-llms-dmitry-danilov.md)
  - Tags: #read
  - Summary: 本文指出，LLM加速了代码生成但也增加了风险，软件架构因此更加关键。强调模块化、标准接口和强类型语言能缩小上下文范围、降低错误，同时验证和测试成为核心优势。架构确保AI生成代码的可靠迭代，而非盲目加速。

- (2026-01-06) [Freestyle linked lists tricks](202601/2026-01-06-freestyle-linked-lists-tricks.md)
  - Tags: #read #c
  - Summary: 本文介绍了链表的高级优化技巧，在保持基础结构不变的前提下，通过构建哈希Trie或索引表将查找复杂度从O(n)优化到O(1)或O(log n)，适用于静态或频繁查询场景，支持多映射和遍历操作。

- (2026-01-05) [21 Lessons From 14 Years at Google](202601/2026-01-05-21-lessons-from-14-years-at-google.md)
  - Tags: #read #guide
  - Summary: 谷歌前员工总结14年职业经验，强调持续学习与团队协作。核心包括：职业成长靠积累，避免工作过度；团队合作重共识、透明与贡献可视；工程决策以用户为中心，代码清晰优先；管理需对齐目标、简化流程。整体倡导谦逊、服务用户的心态。

- (2026-01-05) [It’s hard to justify Tahoe icons](202601/2026-01-05-it%E2%80%99s-hard-to-justify-tahoe-icons.md)
  - Tags: #read #visual #design
  - Summary: 作者批评macOS Tahoe新增菜单图标存在功能性、一致性和可用性缺陷，认为其违背经典设计原则，导致识别困难、逻辑混乱，并呼吁设计师避免类似错误。

- (2026-01-05) [Facilitating AI adoption at Imprint](202601/2026-01-05-facilitating-ai-adoption-at-imprint.md)
  - Tags: #read #llm #deepdive
  - Summary: 作者总结了18个月在内部推动AI采用的经验，强调务实迭代和领导亲身体验。关键策略包括消除采用障碍、全公司定制化部署和领导以身作则。具体措施涉及工具标准化、提示词管理、代理开发等。核心观点是AI采用需结合实际问题、持续学习和高效协作，避免形式主义。

- (2026-01-05) [My LLM coding workflow going into 2026](202601/2026-01-05-my-llm-coding-workflow-going-into-2026.md)
  - Tags: #read #llm #guide
  - Summary: AI应被视为需明确指导的编程伙伴，而非全自动工具。2026年实践显示，通过分解任务、提供详细上下文、结合测试与自动化工具，并保持人工监督，可最大化AI辅助编程效率。开发者需主导工作流，并对代码质量负责。

- (2026-01-05) [The future of agentic coding: conductors to orchestrators](202601/2026-01-05-the-future-of-agentic-coding-conductors-to-orchestrators.md)
  - Tags: #read #llm
  - Summary: 文章比较了AI辅助编程的两种模式：Conductor（实时指导单一AI，控制精细但效率低）和Orchestrator（协调多个AI并行工作，自动化程度高）。未来趋势是开发者角色转向任务管理与质量审查，实现规模化开发，但人类仍需主导关键决策与创新。

- (2025-12-30) [Bugs that survive the heat of continuous fuzzing](202512/2025-12-30-bugs-that-survive-the-heat-of-continuous-fuzzing.md)
  - Tags: #read #security
  - Summary: 本文分析了模糊测试下漏洞依然存活的原因（如低代码覆盖率、外部依赖未测试等），并以三个开源项目为例说明。提出五步工作流程（代码优化、覆盖率提升、上下文增强等），强调需结合人工监督改进测试效果。

- (2025-12-30) [Times New American: A Tale of Two Fonts](202512/2025-12-30-times-new-american-a-tale-of-two-fonts.md)
  - Tags: #read #design
  - Summary: 美国国务院将文件字体从Calibri换回Times New Roman，被指为政治议程服务。文章批评两届政府的字体变更均缺乏合理依据：前者借DEIA政策做表面文章，后者夸大Times New Roman的权威性，实则该字体设计陈旧且非最佳选择。字体选择应基于实际需求，而非政治姿态。

- (2025-12-28) [How uv got so fast](202512/2025-12-28-how-uv-got-so-fast.md)
  - Tags: #read #python #deepdive
  - Summary: uv速度远超pip的主要原因在于其现代化架构设计：通过遵循新标准（如PEP 658直接获取元数据）、舍弃旧功能（如.egg格式支持）和优化策略（并行下载/缓存），显著减少冗余操作。Rust语言虽带来部分性能提升，但核心优势源于设计理念，而pip受限于历史兼容性难以实现同等优化。

- (2025-12-28) [Software engineers should be a little bit cynical](202512/2025-12-28-software-engineers-should-be-a-little-bit-cynical.md)
  - Tags: #read #people
  - Summary: 作者认为软件工程师应保持适度愤世嫉俗，以理解组织运作方式，避免过度理想主义。通过参与政治协商推动实际变革，比逃避或极端抵制更能有效解决问题。

- (2025-12-28) [AI智能体纪元或将从2026开始归零 - 铁蕾的个人博客](202512/2025-12-28-ai%E6%99%BA%E8%83%BD%E4%BD%93%E7%BA%AA%E5%85%83%E6%88%96%E5%B0%86%E4%BB%8E2026%E5%BC%80%E5%A7%8B%E5%BD%92%E9%9B%B6---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: AI智能体正推动软件开发方式变革，2025年被预测为“智能体元年”。技术虽面临错误累积、适应性架构等挑战，但已展现自主灵活落地的潜力，预示着一个更智能的新阶段到来。

- (2025-12-26) [反脆弱](202512/2025-12-26-%E5%8F%8D%E8%84%86%E5%BC%B1.md)
  - Tags: #read
  - Summary: 这篇文章分析了资本主义消费主义与共产主义宏大叙事对现代人生活的冲击，指出中产阶级在高负债、低韧性的脆弱处境中，容易受外部冲击影响。作者提出应对策略包括构建稳健财务结构、培养非货币化能力、降低快乐阈值，主张依靠具体可验证的资源与技能，增强内在反脆弱性。核心是避免依赖外部宏大叙事，成为难以被击垮的个体。

- (2025-12-24) [On Friday Deploys: Sometimes that Puppy Needs Murdering (xpost)](202512/2025-12-24-on-friday-deploys-sometimes-that-puppy-needs-murdering-%28xpost%29.md)
  - Tags: #read #reliability
  - Summary: 作者表示部署冻结应务实看待，可作为暂时稳定手段，但反对将其道德化。建议同步冻结代码合并并定期演练部署流程以检测问题，目标是平衡稳定与变更风险，同时鼓励团队专注其他工作。

- (2025-12-24) [Nobody knows how large software products work](202512/2025-12-24-nobody-knows-how-large-software-products-work.md)
  - Tags: #read
  - Summary: 大型软件因功能复杂、迭代迅速和知识分散，常无人能完全理解其内部运作。文档更新滞后且工程师之间隐性知识依赖重，导致系统的认知盲区普遍存在。因此，能准确回答相关问题具有重要价值。

- (2025-12-24) [Avoid Mini-frameworks](202512/2025-12-24-avoid-mini-frameworks.md)
  - Tags: #read #tips
  - Summary: 文章批判“迷你框架”因其常引入不必要复杂性，导致维护困难与效率下降。建议优先采用库或慎重设计新框架，避免包装现有技术栈以减少兼容性问题。

- (2025-12-23) [Nano Banana Pro is the best AI image generator, with caveats](202512/2025-12-23-nano-banana-pro-is-the-best-ai-image-generator%2C-with-caveats.md)
  - Tags: #read #llm #deepdive
  - Summary: Google推出的Nano Banana Pro是Nano Banana升级版，图像质量、分辨率、文本渲染能力提升，支持2K/4K输出以及谷歌搜索关联、网格生成等新功能，但成本较高，对超现实风格创作支持不足，更适合高精度、商业用途场景。

- (2025-12-23) [从Python异步编程的剖析中体会智能体并发编程模式 - 铁蕾的个人博客](202512/2025-12-23-%E4%BB%8Epython%E5%BC%82%E6%AD%A5%E7%BC%96%E7%A8%8B%E7%9A%84%E5%89%96%E6%9E%90%E4%B8%AD%E4%BD%93%E4%BC%9A%E6%99%BA%E8%83%BD%E4%BD%93%E5%B9%B6%E5%8F%91%E7%BC%96%E7%A8%8B%E6%A8%A1%E5%BC%8F---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #python
  - Summary: 本文介绍Bridgic智能体框架的并发设计，区分并发与并行，并基于Python的asyncio和多线程机制处理异步、I/O和计算任务。框架通过异步与同步Worker混合编排，简化开发并支持未来多进程扩展。

- (2025-12-23) [Advent of Slop: A Guest Post by Claude](202512/2025-12-23-advent-of-slop-a-guest-post-by-claude.md)
  - Tags: #read #llm
  - Summary: AI独立解决2025年AoC编程挑战，重点优化了多个复杂算法（如几何搜索、高斯消元），将总运行时间压至1秒内，并编写了输入生成器。Claude反思了解题与优化的不同思维模式，并探讨了完成挑战时的成就感。

- (2025-12-22) [Advice For Individual Contributors](202512/2025-12-22-advice-for-individual-contributors.md)
  - Tags: #read #people
  - Summary: 个人贡献者应通过利用自身优势、展现领导力、明确责任、定期汇报和主动与高层沟通，来实现突破性成果并提升工作影响力与职业发展。

- (2025-12-22) [blog/2025/12/an-svg-is-all-you-need.mld](202512/2025-12-22-blog-2025-12-an-svg-is-all-you-need.mld.md)
  - Tags: #read
  - Summary: SVG格式在科学数据可视化中具有巨大潜力，尤其适合构建持久、可交互的知识系统。它能实现数据探索和即时反馈，无需服务器支持，并与版本控制、权限管理等原则天然契合，增强了科学传播的交互性和持久性。

- (2025-12-22) [A Year Of Vibes](202512/2025-12-22-a-year-of-vibes.md)
  - Tags: #read
  - Summary: 作者回顾2025年，AI编程工具彻底改变其工作方式，从编码者转为工程领导。他体验了多款AI代理工具，扩展至日常管理，但也反思人机关系风险与行业分歧。未来需解决版本控制、代码审查及AI生成代码的伦理问题，呼吁行业关注工具演化与人机协作边界。

- (2025-12-22) [The Shape of AI: Jaggedness, Bottlenecks and Salients](202512/2025-12-22-the-shape-of-ai-jaggedness%2C-bottlenecks-and-salients.md)
  - Tags: #read #llm
  - Summary: 文章探讨了人工智能能力的三个特性：参差不齐（AI在不同任务表现差异大），瓶颈（AI能因固有限制或流程因素难以自动化），以及突出部（关键瓶颈突破可促进AI跃进。总体认为AI扩展将带来人机协作，而非全替代，未来应关注瓶颈变化来预测发展。

- (2025-12-20) [Prompt caching: 10x cheaper LLM tokens, but how? | ngrok blog](202512/2025-12-20-prompt-caching-10x-cheaper-llm-tokens%2C-but-how-ngrok-blog.md)
  - Tags: #read #llm #explainer
  - Summary: 文章介绍了提示缓存如何通过复用语言模型的K和V矩阵，避免重复计算输入令牌，从而降低成本90%并减少延迟。OpenAI和Anthropic的缓存策略不同，但均显著提升效率，适用于长提示场景。

- (2025-12-20) [【开源】智能体编程语言ASL——重构智能体开发体验 - 铁蕾的个人博客](202512/2025-12-20-%E3%80%90%E5%BC%80%E6%BA%90%E3%80%91%E6%99%BA%E8%83%BD%E4%BD%93%E7%BC%96%E7%A8%8B%E8%AF%AD%E8%A8%80asl%E2%80%94%E2%80%94%E9%87%8D%E6%9E%84%E6%99%BA%E8%83%BD%E4%BD%93%E5%BC%80%E5%8F%91%E4%BD%93%E9%AA%8C---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm #language
  - Summary: ASL是一种新型智能体编程语言，专注于直观描述智能体内部结构、多智能体组合及动态工作流。其声明式语法支持嵌套模块与动态编排，解决了传统语言在结构表达上的不足，提升了开发效率和代码复用性。ASL基于Bridgic框架，将执行逻辑与结构分离，适用于动态自主系统的构建。

- (2025-12-20) [2025 LLM Year in Review](202512/2025-12-20-2025-llm-year-in-review.md)
  - Tags: #read #llm
  - Summary: 2025年LLM领域六大趋势：强化学习可验证奖励(RLVR)提升推理能力，智能具有不均衡性，Cursor等应用拓宽垂直领域，Claude Code推动本地化AI发展，自然语言编程降低技术门槛，以及视觉交互模型成为新方向。领域整体快速发展，潜力与挑战并存。

- (2025-12-19) [Programmers and software developers lost the plot on naming their tools](202512/2025-12-19-programmers-and-software-developers-lost-the-plot-on-naming-their-tools.md)
  - Tags: #read
  - Summary: 文章批评软件工具命名过于随意，主张命名应清晰描述功能，回归专业标准，减少认知负担。

- (2025-12-19) [GraphQL: the enterprise honeymoon is over](202512/2025-12-19-graphql-the-enterprise-honeymoon-is-over.md)
  - Tags: #read
  - Summary: 文章认为GraphQL在企业应用中优势有限。尽管旨在减少数据过度获取，但多数场景已被BFF架构解决。GraphQL反而带来更高实现复杂度、可观测性差、缓存脆弱及维护成本。企业更需稳定和效率，而非技术优雅，因此GraphQL适用面窄。

- (2025-12-19) [The Architecture of "Not Bad": Decoding the Chinese Source Code of the Void](202512/2025-12-19-the-architecture-of-not-bad-decoding-the-chinese-source-code-of-the-void.md)
  - Tags: #read
  - Summary: 中文倾向以否定间接肯定（如“没错”），英语则偏好直接肯定（如“great”）。这种差异塑造了灰度思维与直接分类的认知模式，并影响社会互动与商业策略。语言不仅是表达工具，更潜在地决定了现实认知方式。

- (2025-12-19) [AI agents are starting to eat SaaS](202512/2025-12-19-ai-agents-are-starting-to-eat-saas.md)
  - Tags: #read
  - Summary: AI代理正颠覆SaaS行业，使企业更易自建定制化工具替代通用SaaS，导致后者客户增长和收入保留率下降。高可用性、网络效应等护城河强的SaaS受影响较小，但后台类工具风险最高。SaaS市场将面临重组，企业需评估技术能力以应对变化。

- (2025-12-19) [Introducing RSC Explorer — overreacted](202512/2025-12-19-introducing-rsc-explorer-%E2%80%94-overreacted.md)
  - Tags: #read #deepdive #frontend
  - Summary: 本文介绍了开源工具RSC Explorer，它通过可视化方式帮助开发者理解React Server Components协议。该工具模拟RSC通信，展示组件序列化、异步渲染、动态组件加载及服务器动作调用等场景，旨在提供无需网络请求的教育体验。

- (2025-12-18) [Making our own spectrogram](202512/2025-12-18-making-our-own-spectrogram.md)
  - Tags: #read #rust #deepdive
  - Summary: 这篇文章介绍了用Rust开发音频频谱图可视化工具的全过程，包括傅里叶变换理论、分块加窗处理、多线程架构设计，以及性能优化方案。文章通过实际代码和多种音乐频谱演示，实现了实时音频分析，并讨论了工程实践中的关键权衡。

- (2025-12-18) [CET Perceptually Uniform Colour Maps](202512/2025-12-18-cet-perceptually-uniform-colour-maps.md)
  - Tags: #tools
  - Summary: CET配色方案通过感知均匀设计解决数据可视化中的对比度不均问题，包含线性、发散、彩虹等类型，适用于一般数据、参考数值及色盲友好场景，并提供了相关工具与资源。

- (2025-12-18) [Inside PostHog: How SSRF, a ClickHouse SQL Escaping 0day, and Default PostgreSQL Credentials Formed an RCE Chain (ZDI-25-099, ZDI-25-097, ZDI-25-096) - Mehmet Ince @mdisec](202512/2025-12-18-inside-posthog-how-ssrf%2C-a-clickhouse-sql-escaping-0day%2C-and-default-postgresql-credentials-formed-an-rce-chain-%28zdi-25-099%2C-zdi-25-097%2C-zdi-25-096%29---mehmet-ince-%40mdisec.md)
  - Tags: #read #deepdive #security
  - Summary: 本文披露PostHog平台中存在一条组合漏殻链，利用SSRF、ClickHouse SQL注入0day与PostgreSQL默认凭证，实现远程代码执行。攻击可绕过前端验证，将Webhook重定向至内部服务并执行任意命令。漏洞已通过ZDI协调披露，凸显了系统纵深防御的多重失效。

- (2025-12-18) [What Actually Is Claude Code’s Plan Mode?](202512/2025-12-18-what-actually-is-claude-code%E2%80%99s-plan-mode.md)
  - Tags: #read #llm
  - Summary: 本文解析了Claude的“计划模式”，指出它通过系统提示和文件系统路径管理生成Markdown计划，依赖于UI实现审批流程。作者认为这一模式核心功能可通过自定义提示模拟，但集成UX是其独特之处，不过个人更偏好灵活的自然语言编辑方式。

- (2025-12-18) [Announcing support for GROUP BY, SUM, and other aggregation queries in R2 SQL](202512/2025-12-18-announcing-support-for-group-by%2C-sum%2C-and-other-aggregation-queries-in-r2-sql.md)
  - Tags: #read #db
  - Summary: Cloudflare R2 SQL 新增支持的聚合查询功能包含GROUP BY、SUM等，利用Scatter-Gather和Shuffling两种分布式策略处理数据，帮助用户快速获取大数据摘要并支持报告生成和异常检测。该功能已上线，适用于R2存储的Parquet文件。

- (2025-12-17) [时间+项目的双维度工作笔记法 - 少数派](202512/2025-12-17-%E6%97%B6%E9%97%B4%2B%E9%A1%B9%E7%9B%AE%E7%9A%84%E5%8F%8C%E7%BB%B4%E5%BA%A6%E5%B7%A5%E4%BD%9C%E7%AC%94%E8%AE%B0%E6%B3%95---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 本文提出“时间+项目”双维度工作笔记法，通过日志、任务、项目、知识四要素整合，帮助职场人应对多任务与长周期项目挑战。方法强调高效记录与检索，支持快速复盘和知识复用，可借助Notion等工具实现，以提高工作效率并减轻大脑负担。

- (2025-12-16) [How a Kernel Bug Froze My Machine: Debugging an Async-profiler Deadlock | QuestDB](202512/2025-12-16-how-a-kernel-bug-froze-my-machine-debugging-an-async-profiler-deadlock-questdb.md)
  - Tags: #read #kernel #deepdive
  - Summary: 作者在使用 async-profiler 时遭遇一个由 Linux 内核 6.17 引入的 bug，导致系统死锁。该问题在于 cpu-clock 事件处理中的 hrtimer 回调陷入循环等待。解决方案是内核补丁将 hrtimer_cancel 改为非阻塞调用并引入延迟停止标志，临时规避方法是使用 -e ctimer 选项。作者通过 QEMU 和 GDB 成功调试并定位问题。

- (2025-12-16) [Statistics made simple](202512/2025-12-16-statistics-made-simple.md)
  - Tags: #read
  - Summary: 作者开发了轻量级网站统计工具clj-simple-stats，替代复杂方案如Google Analytics。它通过中间件简化部署，智能分类访问并优化RSS计数，提供柱状图等准确图表。具备基础筛选功能，开源可自托管。

- (2025-12-16) [I ported JustHTML from Python to JavaScript with Codex CLI and GPT-5.2 in 4.5 hours](202512/2025-12-16-i-ported-justhtml-from-python-to-javascript-with-codex-cli-and-gpt-5.2-in-4.5-hours.md)
  - Tags: #read #llm
  - Summary: 作者使用GPT-5.2在4.5小时内将Python库JustHTML移植为JavaScript版本，成果包含9000行代码并通过9200项测试。项目利用AI自动编写和测试代码，费用极低，凸显了AI在代码移植中的高效性，但也引发了关于伦理、版权与生成代码质量的争议。

- (2025-12-15) [How I wrote JustHTML using coding agents - Friendly Bit](202512/2025-12-15-how-i-wrote-justhtml-using-coding-agents---friendly-bit.md)
  - Tags: #read #llm #deepdive
  - Summary: 参数验证失败：url参数中的域名"python"无法DNS解析为有效IP地址，导致400错误。

- (2025-12-15) [JustHTML is a fascinating example of vibe engineering in action](202512/2025-12-15-justhtml-is-a-fascinating-example-of-vibe-engineering-in-action.md)
  - Tags: #read #llm
  - Summary: Emil利用AI工具开发的JustHTML库实现了纯Python的高质量HTML解析器，展示了“氛围工程”理念：程序员专注架构设计与测试验证，AI承担编码实现，提升开发效率与代码可靠性。

- (2025-12-15) [Justified](202512/2025-12-15-justified.md)
  - Tags: #read
  - Summary: 任务运行器“just”通过.justfile定义项目命令，实现跨平台任务自动化。支持变量、平台适配等高级功能，简化开发流程，是轻量高效的标准化工具。

- (2025-12-14) [Jubilant: Python subprocess and Go codegen](202512/2025-12-14-jubilant-python-subprocess-and-go-codegen.md)
  - Tags: #read
  - Summary: Jubilant 是利用 Python 封装 Juju CLI 的项目，通过 subprocess.run 调用 CLI 简化架构，使用代码生成确保数据模型一致，并基于 uv 和 Make 管理开发流程，体现了简洁实用的设计思路。

- (2025-12-14) [My gift to the rustdoc team](202512/2025-12-14-my-gift-to-the-rustdoc-team.md)
  - Tags: #read #deepdive
  - Summary: Arborium 是为 Rust 文档网站 docs.rs 开发的语法高亮工具，支持 96 种语言，通过 tree-sitter 实现高性能解析。文章分析了三种集成方案，推荐在 docs.rs 构建时进行后端处理以兼顾性能和安全。该项目已在 GitHub 开源，旨在提升 Rust 文档的可读性。

- (2025-12-14) [What happens when the coding becomes the least interesting part of the work](202512/2025-12-14-what-happens-when-the-coding-becomes-the-least-interesting-part-of-the-work.md)
  - Tags: #read #llm
  - Summary: 编程代理将改变软件开发，编码不再是核心挑战，重点转向资深工程师的思考能力：问题分析、决策与权衡。资深工程师借助AI提升效率，行业结构或将精简，初级工程师面临替代风险。未来一年，即使AI停滞，变革仍将加速。

- (2025-12-14) [Skills vs Dynamic MCP Loadouts](202512/2025-12-14-skills-vs-dynamic-mcp-loadouts.md)
  - Tags: #read #llm
  - Summary: 本文比较了AI工具调用中的技能系统和MCP协议，指出技能通过简短摘要和AI自适应使用现有工具，比依赖静态定义和正则匹配的MCP更灵活高效。作者基于实践经验，倾向让AI自主维护技能，避免MCP的兼容性和成本问题，认为技能系统在当前更具优势。

- (2025-12-14) [我的独立开发者书单 2025 版 - 白宦成](202512/2025-12-14-%E6%88%91%E7%9A%84%E7%8B%AC%E7%AB%8B%E5%BC%80%E5%8F%91%E8%80%85%E4%B9%A6%E5%8D%95-2025-%E7%89%88---%E7%99%BD%E5%AE%A6%E6%88%90.md)
  - Tags: #read
  - Summary: 这份2025年独立开发者书单强调务实创业，推荐七本书，涵盖财富创造、产品全流程、SEO、App开发、创业管理、小型企业运营及网站盈利，旨在帮助开发者规避错误、低成本启动并实现持续盈利。建议关注作者社交媒体获取更新。

- (2025-12-12) [Litestream VFS](202512/2025-12-12-litestream-vfs.md)
  - Tags: #read #db
  - Summary: Litestream VFS 是一项功能，允许用户通过SQLite的插件接口直接查询对象存储（如S3）中的SQLite备份，而无需下载整个文件。它利用LTX格式和索引优化，仅按需加载查询所需的数据页，支持历史时间点查询和快速恢复，适用于云环境临时数据库访问和容错场景。该功能只读，写操作仍由独立进程处理。

- (2025-12-11) [Useful patterns for building HTML tools](202512/2025-12-11-useful-patterns-for-building-html-tools.md)
  - Tags: #read #tips #deepdive #frontend
  - Summary: 该文介绍了HTML工具的定义和开发模式，强调单一文件结构，避免复杂框架，并使用CDN和浏览器原生功能实现轻量化开发。建议通过LLM辅助快速构建实用工具，并分享了具体实现技巧和示例。

- (2025-12-09) [Prediction: AI will make formal verification go mainstream — Martin Kleppmann’s blog](202512/2025-12-09-prediction-ai-will-make-formal-verification-go-mainstream-%E2%80%94-martin-kleppmann%E2%80%99s-blog.md)
  - Tags: #read
  - Summary: AI将推动形式化验证从边缘技术走向主流。原本因高成本和难度仅见于研究，但AI能大幅降低验证成本，并因自动代码生成而产生验证需求。未来挑战在于定义规范和文化接受，但形式化验证有望成为软件开发标准。

- (2025-12-09) [使用Nano Banana Pro生成整套PPT：疯狂，挑战和工作流](202512/2025-12-09-%E4%BD%BF%E7%94%A8nano-banana-pro%E7%94%9F%E6%88%90%E6%95%B4%E5%A5%97ppt%EF%BC%9A%E7%96%AF%E7%8B%82%EF%BC%8C%E6%8C%91%E6%88%98%E5%92%8C%E5%B7%A5%E4%BD%9C%E6%B5%81.md)
  - Tags: #read #llm #guide
  - Summary: 本文介绍了使用Nano Banana Pro生成PPT的工作流，从传统拼凑转向整体渲染，解决了风格不一致、内容不可靠等问题。通过工程化方法构建可复用的生成引擎，交付生成能力而非静态成品，实现高效、统一的幻灯片制作。

- (2025-12-08) [Adding unpack syntax to RCL](202512/2025-12-08-adding-unpack-syntax-to-rcl.md)
  - Tags: #read #language #design
  - Summary: RCL v0.11.0引入解包功能，通过（列表/集合）和（字典）语法简化数据结构拼接。设计解决了推导冗长与联合运算符格式化问题，在保持简洁性的同时明确了集合与字典的语义差异，提升了代码可读性。

- (2025-12-08) [576 - Using LLMs at Oxide / RFD / Oxide](202512/2025-12-08-576---using-llms-at-oxide-rfd-oxide.md)
  - Tags: #read #llm #guide
  - Summary: 文章总结了大型语言模型在阅读、编辑、写作、代码审查、调试和编程等场景下的应用，强调LLM应作为辅助工具而非替代品。关键在于平衡效益与风险，注意数据隐私、内容真实性和人类主导作用，避免过度依赖。

- (2025-12-08) [EchoGram: The Hidden Vulnerability Undermining AI Guardrails](202512/2025-12-08-echogram-the-hidden-vulnerability-undermining-ai-guardrails.md)
  - Tags: #read #llm #security
  - Summary: 新型攻击EchoGram可绕过AI护栏检测，通过在提示中添加少量翻转令牌序列，可误导防御模型错误放行恶意内容或产生误报。其漏洞源于公共数据训练缺陷，广泛影响主流模型。研究呼吁开发动态防御机制，减少对静态训练数据的依赖。

- (2025-12-08) [Pluralistic: The Reverse-Centaur’s Guide to Criticizing AI (05 Dec 2025) – Pluralistic: Daily links from Cory Doctorow](202512/2025-12-08-pluralistic-the-reverse-centaur%E2%80%99s-guide-to-criticizing-ai-%2805-dec-2025%29-%E2%80%93-pluralistic-daily-links-from-cory-doctorow.md)
  - Tags: #read
  - Summary: Cory Doctorow指出，AI热炒的背后是大型科技公司为维持股市增长制造的泡沫，而非真实创新。AI技术可能导致人类沦为机器附庸，且因统计模型本质存在局限。他反对技术取代人力的宿命论，主张通过抵制劣质AI产品和阶级合作应对危害，而非依赖版权限制。

- (2025-12-07) [Gist of Go: Concurrency internals](202512/2025-12-07-gist-of-go-concurrency-internals.md)
  - Tags: #read #go #deepdive
  - Summary: 文章《Go并发内部机制》核心解析了Go语言并发实现，包括goroutine调度器、GOMAXPROCS配置、并发原语及性能工具。调度器通过少量OS线程高效运行大量goroutine，自动管理并发细节。建议借助pprof、tracing等工具优化应用，鼓励实践掌握并发编程。

- (2025-12-07) [The Unexpected Effectiveness of One-Shot Decompilation with Claude](202512/2025-12-07-the-unexpected-effectiveness-of-one-shot-decompilation-with-claude.md)
  - Tags: #read #llm #guide
  - Summary: 文章介绍了一种利用Claude AI在无头模式下自动化反编译的方法，通过评分器、Claude、工具集和驱动脚本协同工作，大幅提升了效率。例如，在《Snowboard Kids 2》项目中，3周内取得的进展超过过去3个月。Claude表现优于其他工具，但输出代码可读性仍需人工优化。方法强调自动化减少人力，但LLM的输出和资源限制仍是挑战。

- (2025-12-07) [Why speed matters](202512/2025-12-07-why-speed-matters.md)
  - Tags: #read
  - Summary: 该文章指出网页“Robot Challenge Screen”显示安全验证界面，可能要求授权或完成验证码才能访问。

- (2025-12-06) [Writing a good CLAUDE.md](202512/2025-12-06-writing-a-good-claude.md.md)
  - Tags: #read #llm
  - Summary: 本文介绍了文件作为代码代理初始上下文的核心作用，强调通过定义项目的目标、技术栈和工作流程来引导代理。关键优化策略包括保持指令简洁（优先普适性、控制文件长度）、拆分任务特定内容、明确工具分工，以及手工精心设计内容，以平衡信息量和上下文效率，最大化代理效能。

- (2025-12-06) [A first look at Django's new background tasks](202512/2025-12-06-a-first-look-at-django%27s-new-background-tasks.md)
  - Tags: #read #python
  - Summary: Django 6.0 推出内置任务框架 ，提供统一 API 标准，便于集成多种后端。支持异步任务定义与排队，但功能精简，缺少重试、编排等高级特性，适用于简单场景，复杂需求仍需 Celery 等工具。

- (2025-12-06) [Thoughts on Go vs. Rust vs. Zig](202512/2025-12-06-thoughts-on-go-vs.-rust-vs.-zig.md)
  - Tags: #read #programming #language
  - Summary: 这篇文章分析了Go、Rust、Zig三种语言的设计理念：Go强调简洁与协作，Rust追求性能与安全，Zig注重显式控制。选择语言应基于项目需求与价值观匹配，而非单纯比较功能。

- (2025-12-06) [Fizz Buzz in CSS - Susam Pal](202512/2025-12-06-fizz-buzz-in-css---susam-pal.md)
  - Tags: #read #hack #frontend
  - Summary: 本文介绍仅用CSS实现Fizz Buzz序列的4行代码方案。通过CSS计数器、伪元素和选择器组合，在特定倍数项显示数字和替换文本。作者鼓励尝试更简洁的写法，并提供了参考链接。

- (2025-12-06) [They have to be able to talk about us without us - Anil Dash](202512/2025-12-06-they-have-to-be-able-to-talk-about-us-without-us---anil-dash.md)
  - Tags: #read #people
  - Summary: 文章指出有效沟通的核心是让信息简洁、有感染力，便于听众自主传播。关键原则包括立足价值观、清晰叙事、保持一致性、允许个性化表达，并强调通过情感共鸣和协作扩大影响力。

- (2025-12-06) [My mental model of the AI race](202512/2025-12-06-my-mental-model-of-the-ai-race.md)
  - Tags: #read
  - Summary: 文章分析了AI领域的两个自我加速循环：平台资本主义通过用户数据优化市场匹配，编码工具通过自我迭代推动技术跃升。它们的闭环机制驱动AI公司竞争，但发展潜力受限于技术瓶颈和市场风险。

- (2025-12-04) [Advanced network traffic interception techniques with mitmproxy – Trickster Dev](202512/2025-12-04-advanced-network-traffic-interception-techniques-with-mitmproxy-%E2%80%93-trickster-dev.md)
  - Tags: #read #tips #hack #network
  - Summary: mitmproxy 提供了反向代理、透明代理、Wireguard VPN、SOCKS5、DNS服务、上游代理及虚拟网络接口等多种模式，支持各类网络环境下的流量拦截与分析，适用于服务器监控、移动设备调试等场景。

- (2025-12-04) [easychen/lean-side-bussiness](202512/2025-12-04-easychen-lean-side-bussiness.md)
  - Tags: #books
  - Summary: 《精益副业：程序员如何优雅地做副业》是easychen的开源项目，基于精益创业理念，为程序员提供系统化副业指导。内容包括副业价值、时间管理、知识变现和产品开发，通过案例解析独立开发与网课变现流程，社区反响活跃，适合技术从业者参考。

- (2025-12-04) [Paged Out!](202512/2025-12-04-paged-out%21.md)
  - Tags: #book
  - Summary: 《Paged Out!》是一份免费的社区共创技术杂志，每篇文章限一页，内容涵盖编程、黑客技术、计算机软硬件等领域。所有期刊可免费下载和打印，支持用户投稿，通过邮件或RSS订阅更新，致力于以开放协作方式推广技术知识共享。

- (2025-12-03) [“The local-first rebellion”: How Home Assistant became the most important project in your house](202512/2025-12-03-%E2%80%9Cthe-local-first-rebellion%E2%80%9D-how-home-assistant-became-the-most-important-project-in-your-house.md)
  - Tags: #read
  - Summary: Home Assistant是开源家庭自动化平台，坚持本地化设计，保障用户隐私和离线使用。支持3000多品牌设备集成，社区驱动开发，避免云服务依赖。未来致力于结合本地AI实现更自主的智能家居体验。

- (2025-12-03) [A pragmatic guide to LLM evals for devs](202512/2025-12-03-a-pragmatic-guide-to-llm-evals-for-devs.md)
  - Tags: #read #llm #eval #deepdive
  - Summary: 本文总结了LLM应用开发中的评估核心流程：通过错误分析系统化识别主要失败模式（如构建数据查看器、开放式与轴向编码），结合代码化测试和LLM评判员工具，实现数据驱动的持续优化，取代主观开发模式。

- (2025-12-03) [Dependency groups and uv run](202512/2025-12-03-dependency-groups-and-uv-run.md)
  - Tags: #read #tips
  - Summary: 本文介绍了一种基于uv工具的新型Python开发模式，利用PEP 735依赖组简化项目流程。核心是使用创建库项目，通过添加dev依赖组，运行自动处理环境和测试。模式无需手动管理虚拟环境，便于协作与打包，提升开发效率。

- (2025-12-03) [Vibe Coding: Empowering and Imprisoning - Anil Dash](202512/2025-12-03-vibe-coding-empowering-and-imprisoning---anil-dash.md)
  - Tags: #read
  - Summary: 本文探讨AI辅助编程的双重影响：一方面提升效率、降低开发门槛；另一方面可能削弱劳动力价值、抑制创新并引发技术依赖。作者呼吁通过开源工具和教育引导，平衡技术便利性与社会公平，确保AI服务于广泛人群而非资本利益。

- (2025-12-02) [How to orchestrate agents using mission control](202512/2025-12-02-how-to-orchestrate-agents-using-mission-control.md)
  - Tags: #read #llm #guide
  - Summary: GitHub Copilot的Mission Control功能通过统一界面管理多个AI代理，实现并行工作流。关键点包括：编写清晰提示、自定义代理以确保一致性、主动监控并干预问题、高效审查PR。其优势在于提升效率，实现批量处理和并行工作。

- (2025-12-01) [CS146S: The Modern Software Developer - Stanford University](202512/2025-12-01-cs146s-the-modern-software-developer---stanford-university.md)
  - Tags: #read #guide
  - Summary: 斯坦福大学CS146S《现代软件开发者》课程（2025秋）教授如何利用AI工具与软件工程结合，提升开发效率。内容涵盖LLM应用、自动化测试、智能体编程等10周主题，强调实践项目与行业案例，适合有编程基础的学生参与。

- (2025-12-01) [Migrating Dillo from GitHub](202512/2025-12-01-migrating-dillo-from-github.md)
  - Tags: #read
  - Summary: Dillo项目从GitHub迁移至自托管服务器以规避平台风险，包括兼容性差、单点故障和过度依赖JavaScript等问题。新方案使用cgit和轻量级工具，并设置多镜像保障数据安全，支持离线开发。迁移后GitHub仓库将归档，项目通过捐赠维持运行。

- (2025-11-30) [Context plumbing](202511/2025-11-30-context-plumbing.md)
  - Tags: #read #llm
  - Summary: 作者强调AI系统的核心在于意图识别和动态上下文管理。意图识别需抢占用户需求瞬间，上下文需通过实时管道传递以避免延迟。基于Cloudflare的成功实践验证了该架构的有效性。

- (2025-11-29) [Own A Graph](202511/2025-11-29-own-a-graph.md)
  - Tags: #read #career
  - Summary: 资深工作者应创建核心图表，以简洁沟通工作价值、获取反馈并提升业绩。建议聚焦关键指标，结合目标迭代优化，让他人引用是成功标志。缺少图表时应尽快补上。

- (2025-11-29) [How I Coding? (Nov 2025 Edition)](202511/2025-11-29-how-i-coding-%28nov-2025-edition%29.md)
  - Tags: #read
  - Summary: 文章介绍了作者2025年11月的编程心得，强调在高级AI模型时代需重视提示词优化，推荐使用Conductor工具提升效率，并建议基于个人需求构建评估体系，以平衡实践与乐趣。

- (2025-11-29) [How good engineers write bad code at big companies](202511/2025-11-29-how-good-engineers-write-bad-code-at-big-companies.md)
  - Tags: #read #career #people
  - Summary: 大公司代码质量差主要源于组织结构问题：高人员流动率、忽略专业积累、资深工程师负担过重及工作压力，公司为了组织灵活性牺牲代码质量。个人难以改变，需积极适应和积累专长。

- (2025-11-26) [Becoming unblockable](202511/2025-11-26-becoming-unblockable.md)
  - Tags: #read #career
  - Summary: 文章提出六项核心策略帮助职场人减少受阻：多任务并行、提前规划关键环节、优化开发工具、主动跨领域调试、建立人际关系网和高层协作。这些方法能显著提升工作效率和问题解决能力。

- (2025-11-24) ["Good engineering management" is a fad](202511/2025-11-24-good-engineering-management-is-a-fad.md)
  - Tags: #read #career
  - Summary: 文章指出，工程管理的“良好管理”标准实为受商业现实驱动的暂时潮流，不同时期的需求会变化。作者建议培养八项核心与成长技能（如执行、清晰度、应对模糊性），并强调自我认知与职业规划，以灵活应对行业变化，避免固守过时理念。核心是适应力胜过盲目追随潮流。

- (2025-11-24) [写在 PicGo 即将 8 周年之际 | MARKSZのBlog](202511/2025-11-24-%E5%86%99%E5%9C%A8-picgo-%E5%8D%B3%E5%B0%86-8-%E5%91%A8%E5%B9%B4%E4%B9%8B%E9%99%85-marksz%E3%81%AEblog.md)
  - Tags: #read
  - Summary: PicGo是一款便捷的跨平台图片上传工具，自2017年起伴随开发者从学生到职场人的成长。项目经历了技术提升、生态扩展，职业变动则体现其追求技术价值与用户需求结合，坚持团队合作与生活平衡的价值观。

- (2025-11-24) [Exfiltration via ffmpeg](202511/2025-11-24-exfiltration-via-ffmpeg.md)
  - Tags: #read #security #hack
  - Summary: 允许用户自定义ffmpeg参数存在安全风险：攻击者可能利用-attach参数窃取本地文件或发起SSRF攻击，通过tcp/tls协议外泄数据。建议严格过滤参数并加强网络隔离防御。

- (2025-11-23) [LLM APIs are a Synchronization Problem](202511/2025-11-23-llm-apis-are-a-synchronization-problem.md)
  - Tags: #read #llm #distributed
  - Summary: 文章指出当前LLM API设计存在底层状态与消息抽象不匹配的问题，导致同步困难和效率低下。建议借鉴本地优先软件的状态同步理念，将对话历史作为可增量同步的日志，而非全量传输，并倡导未来API转向明确状态管理的设计标准。

- (2025-11-23) [Why it takes months to tell if new AI models are good](202511/2025-11-23-why-it-takes-months-to-tell-if-new-ai-models-are-good.md)
  - Tags: #read #llm #eval
  - Summary: 评估AI模型质量面临三大难题：现有基准易被操纵且脱离实际，主观判断不可靠，真实场景测试又耗时费力。当模型智能超越人类后，进步更难被感知，导致AI是否停滞的争议无解。

- (2025-11-23) [一次性软件与被压缩的现实：AI Native 的本质是策略重构](202511/2025-11-23-%E4%B8%80%E6%AC%A1%E6%80%A7%E8%BD%AF%E4%BB%B6%E4%B8%8E%E8%A2%AB%E5%8E%8B%E7%BC%A9%E7%9A%84%E7%8E%B0%E5%AE%9E%EF%BC%9Aai-native-%E7%9A%84%E6%9C%AC%E8%B4%A8%E6%98%AF%E7%AD%96%E7%95%A5%E9%87%8D%E6%9E%84.md)
  - Tags: #read #llm
  - Summary: AI时代下，一次性软件通过低成本生成实现高解析度决策，使组织从依赖直觉转向数据驱动，推动协作透明化和代码工具化，实现决策范式升级。

- (2025-11-22) [Zed Is Our Office - Zed Blog](202511/2025-11-22-zed-is-our-office---zed-blog.md)
  - Tags: #read
  - Summary: Zed编辑器内置团队协作功能，以频道系统为核心，支持多人实时编辑、屏幕共享及角色管理，适用于会议记录、项目协作等场景。目前处于免费alpha阶段，旨在打造无缝协作的软件开发工具。

- (2025-11-22) [Intermediate Developer](202511/2025-11-22-intermediate-developer.md)
  - Tags: #read
  - Summary: 文章总结了中级开发者的成长要点：注重代码质量与团队协作，强调文档、测试和持续学习的重要性，认为沟通是编程的核心能力。

- (2025-11-22) [We should all be using dependency cooldowns](202511/2025-11-22-we-should-all-be-using-dependency-cooldowns.md)
  - Tags: #read #security
  - Summary: 文章主张通过设定“依赖冷却期”（如7-14天）延迟引入新依赖，以避开开源供应链攻击的高风险窗口。该措施成本低、易实施，能防御多数短期攻击，虽非万能但可显著降低风险，建议广泛采用。

- (2025-11-22) [What if you don't need MCP at all?](202511/2025-11-22-what-if-you-don%27t-need-mcp-at-all.md)
  - Tags: #read #llm
  - Summary: 本文提倡用自定义命令行工具和代码替代复杂的MCP服务器，以浏览器工具为例展示了简单方案的优越性。通过短小精悍的脚本实现浏览器控制、页面操作等功能，显著节省上下文资源且易于扩展。强调利用代码组合性和代理执行能力可构建高效灵活的工作流，适合需要代码执行的场景。

- (2025-11-22) [Agent Design Is Still Hard](202511/2025-11-22-agent-design-is-still-hard.md)
  - Tags: #read #llm #deepdive #guide
  - Summary: 2025年智能体开发经验显示，构建智能体仍面临多项挑战：推荐直接使用底层SDK以灵活处理工具调用与缓存；需显式管理缓存、注入引导信息强化任务推进，并通过子代理隔离失败；模型选择需兼顾成本与效能，测试尚无理想方案。整体看，智能体开发仍处精细探索阶段。

- (2025-11-21) [Programmers and Sadomasochism](202511/2025-11-21-programmers-and-sadomasochism.md)
  - Tags: #read #people
  - Summary: 文章通过HTML属性示例，比较了严格（如XML）与宽松（如HTML）解析器的行为，主张遵循Postel定律，建议采用宽容的解析策略来提高互操作性，认为严格验证反而增加沟通成本，不利于实际应用。

- (2025-11-21) [Make product worse, get money](202511/2025-11-21-make-product-worse%2C-get-money.md)
  - Tags: #read
  - Summary: 文章探讨产品服务质量差的原因，指出商家虽有动机降低质量，但问题在于竞争缺失或消费者需求偏好。核心因素包括：消费者追求低价、信息不对称、品味差异和市场垄断，这些因素共同导致劣质服务持续存在。

- (2025-11-21) [Fizz Buzz with Cosines - Susam Pal](202511/2025-11-21-fizz-buzz-with-cosines---susam-pal.md)
  - Tags: #read #math #hack
  - Summary: 本文通过数学建模将Fizz Buzz问题转化为有限傅里叶级数，利用余弦函数构造闭合表达式，并用Python代码实现。这种方法将简单游戏抽象为三角函数组合，展现了数学趣味性而非实用性。

- (2025-11-21) [Systems design 3: LLMs and the semantic revolution](202511/2025-11-21-systems-design-3-llms-and-the-semantic-revolution.md)
  - Tags: #read #llm #deepdive
  - Summary: 本文回顾了系统互联的历史，强调互联网基于Postel容错法则取得成功，指出严格标准（如XML）常失效。近年来LLM突破性地解决了语义层互联问题，但带来新风险。互联本质是渐进过程，需在创新与治理间寻找平衡。

- (2025-11-20) [How we’re making GitHub Copilot smarter with fewer tools](202511/2025-11-20-how-we%E2%80%99re-making-github-copilot-smarter-with-fewer-tools.md)
  - Tags: #read #llm
  - Summary: GitHub Copilot通过自适应工具聚类、嵌入引导工具路由和精简默认工具集三大技术优化，显著提升了响应速度和工具选择效率。改进后，工具使用覆盖率提升至94.5%，延迟降低，为未来智能代理工作流打下基础。

- (2025-11-20) [Are large language models worth it?](202511/2025-11-20-are-large-language-models-worth-it.md)
  - Tags: #read #llm
  - Summary: 网站nicholas.carlini.com因疑似遭受DoS攻击（DOM元素过多）被阻止匿名访问，封禁持续至2039年底，错误代码45102。

- (2025-11-20) [谈谈工作中的犯错 | CatCoding](202511/2025-11-20-%E8%B0%88%E8%B0%88%E5%B7%A5%E4%BD%9C%E4%B8%AD%E7%9A%84%E7%8A%AF%E9%94%99-catcoding.md)
  - Tags: #read
  - Summary: 文章通过真实案例总结了工作中常见错误类型及教训，如信息泄露、接口问题、并发和配置错误。建议通过防御编程、自动化流程和良好工作习惯，如测试、代码审查和风险控制，来降低犯错风险。强调保持敬畏，避免小错误引发大问题。

- (2025-11-18) [Memory leaks: the forgotten side of web performance](202511/2025-11-18-memory-leaks-the-forgotten-side-of-web-performance.md)
  - Tags: #read #perf
  - Summary: 本文强调Web开发中常被忽视的内存泄漏问题，指出其不易察觉但可能积累导致崩溃，修复性价比高。现有诊断工具尚不完善，作者开发的工具提供改进，建议行业关注预防性修复以提升应用质量。

- (2025-11-18) [The fate of “small” open source](202511/2025-11-18-the-fate-of-%E2%80%9Csmall%E2%80%9D-open-source.md)
  - Tags: #read #llm
  - Summary: 文章讨论了AI代码生成工具对小而精的开源库的冲击。作者认为，虽然AI提高了效率，却削弱了代码的教育意义，并可能带来依赖转移问题。未来开源应聚焦于AI难以替代的复杂创新领域，以此保持人类创造力的独特价值。

- (2025-11-17) [Only three kinds of AI products actually work](202511/2025-11-17-only-three-kinds-of-ai-products-actually-work.md)
  - Tags: #read #llm
  - Summary: 当前有效的AI产品主要分为聊天机器人、自动补全和智能体三类，其中通用模型（如ChatGPT）占主导，而智能体在编程等领域展现出自主任务执行的潜力。其他方向如AI内容流和游戏仍处探索期，未来发展需突破对聊天界面的依赖，打造更贴合需求的产品形态。

- (2025-11-17) [超越DRY：AI原生软件工程的思考](202511/2025-11-17-%E8%B6%85%E8%B6%8Adry%EF%BC%9Aai%E5%8E%9F%E7%94%9F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%E7%9A%84%E6%80%9D%E8%80%83.md)
  - Tags: #read #llm #deepdive
  - Summary: AI时代软件工程从交付成品变为提供“生成内核”，强调设计支持AI生成代码的基础套件。新原则注重透明性、细粒度控制和知识引导，鼓励个性化需求的“有意义重复”，开发者角色转向为AI创造力搭建舞台。

- (2025-11-17) [基于动态拓扑的Agent编排，原理解析+源码下载 - 铁蕾的个人博客](202511/2025-11-17-%E5%9F%BA%E4%BA%8E%E5%8A%A8%E6%80%81%E6%8B%93%E6%89%91%E7%9A%84agent%E7%BC%96%E6%8E%92%EF%BC%8C%E5%8E%9F%E7%90%86%E8%A7%A3%E6%9E%90%2B%E6%BA%90%E7%A0%81%E4%B8%8B%E8%BD%BD---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm #deepdive
  - Summary: Bridgic框架通过静态、动态和自主编排三级动态性，支持从固定工作流到LLM驱动的动态拓扑调整。核心基于动态有向图机制实现执行调度，并通过声明式和Core API提供编排能力。当前在组件化表达上存在局限，作者未来将优化该特性。

- (2025-11-15) [Using the Web Monetization API for fun and profit](202511/2025-11-15-using-the-web-monetization-api-for-fun-and-profit.md)
  - Tags: #read #money
  - Summary: Web Monetization API 允许用户按浏览时长或一次性支付来资助内容创作者。用户需安装扩展并配置钱包，发布者通过在网页中添加标签接收款项。该功能支持动态内容调整，有潜力推动网络小额支付发展。

- (2025-11-15) [Digital hygiene](202511/2025-11-15-digital-hygiene.md)
  - Tags: #read #security
  - Summary: 《数字卫生》文章从密码管理、身份验证、设备安全到通信隐私等多方面，提供实用建议以提升网络安全性。强调使用密码管理器、硬件密钥、加密工具和隐私优先服务，倡导自律防护以减少数据泄露和欺诈风险。

- (2025-11-15) [Can you save on LLM tokens using images instead of text?](202511/2025-11-15-can-you-save-on-llm-tokens-using-images-instead-of-text.md)
  - Tags: #read #llm
  - Summary: 研究探索了将文本转为图像以减少大语言模型提示令牌消耗的方法。实验发现，图像输入虽能节省部分提示令牌，但多数模型会生成更多高成本的完成令牌，且处理时间翻倍，综合性价比低，实际价值有限。

- (2025-11-15) [Welcome, the entire land](202511/2025-11-15-welcome%2C-the-entire-land.md)
  - Tags: #read
  - Summary: 作者在布莱顿参会后受启发，将编程传统“Hello World”译为古埃及象形文字，最终设计成T恤图案并免费分享，以趣味方式连接古老文化与现代技术。

- (2025-11-15) [Language Agnostic Programming: Why you may still need code](202511/2025-11-15-language-agnostic-programming-why-you-may-still-need-code.md)
  - Tags: #read #llm
  - Summary: 文章探讨了AI在代码生成中的作用与局限，提出语言无关编程的设想：AI可能生成一种精确代码（如Rust），但开发者可通过语言模型实时转换为熟悉语言进行调试。该模式有望降低编程门槛，但仍面临技术挑战，未来关系尚不确定。

- (2025-11-15) [Your data model is your destiny](202511/2025-11-15-your-data-model-is-your-destiny.md)
  - Tags: #read #design
  - Summary: 初创企业的成功往往取决于其数据模型的战略选择。在颠覆性市场或垂直领域，独特数据模型能形成难以复制的核心优势，如Slack、Notion等公司的案例所示。一旦正确构建，数据模型将推动产品功能的自然整合与持续创新，成为企业的长期护城河。

- (2025-11-15) [toon-format/toon](202511/2025-11-15-toon-format-toon.md)
  - Tags: #tools #hack
  - Summary: TOON是一种面向大语言模型的紧凑数据格式，结合YAML的缩进和CSV的表格特点，可节省30-60%的令牌数量。适用于结构统一的对象数组，在提升LLM数据查询准确性的同时降低使用成本。提供TypeScript SDK和CLI工具支持。

- (2025-11-14) [Visual Effect - Interactive Effect Playground](202511/2025-11-14-visual-effect---interactive-effect-playground.md)
  - Tags: #guide
  - Summary: 本文概述了 TypeScript 库 Effect 的主要功能模块，包括构造器、并发处理、错误管理、调度机制、引用和资源作用域，通过代码示例直观展示用法。

- (2025-11-14) [Visual Types](202511/2025-11-14-visual-types.md)
  - Tags: #guide
  - Summary: 本文介绍了TypeScript类型系统的基础与进阶概念，包括类型定义、子类型关系、复合类型，以及泛型、类型操作符、条件类型和常用工具类型等，用于构建和操作类型。

- (2025-11-14) [Glue work considered harmful](202511/2025-11-14-glue-work-considered-harmful.md)
  - Tags: #read #people
  - Summary: 胶水工作是团队中关键但常被忽视的支持性任务，如文档更新和内部协调，虽能提升效率却难获公司奖励。建议仅在负责项目中策略性执行，避免长期承担，以免倦怠且成效有限。公司更关注功能交付而非局部效率优化。

- (2025-11-14) [Needy Programs](202511/2025-11-14-needy-programs.md)
  - Tags: #read
  - Summary: 文章批评现代软件从“用户主导”转向“需求化”，通过账户、更新、通知和新功能引导四个层面，揭示应用如何侵占用户注意力。作者主张程序应回归安静、可控的体验，像基础工具一样仅响应指令。

- (2025-11-14) [Nano Banana can be prompt engineered for extremely nuanced AI image generation](202511/2025-11-14-nano-banana-can-be-prompt-engineered-for-extremely-nuanced-ai-image-generation.md)
  - Tags: #read #llm #guide
  - Summary: Google推出的Nano Banana图像生成模型基于自回归技术，能精确遵循复杂提示并生成高质量图像，如处理荒诞请求和多指令编辑。模型优势包括强大的文本理解和免费使用，但存在风格转换弱、渲染文字出错及生成速度慢等局限。

- (2025-11-13) [The Software Engineer’s Guidebook: a recap](202511/2025-11-13-the-software-engineer%E2%80%99s-guidebook-a-recap.md)
  - Tags: #read #deepdive
  - Summary: 《软件工程师指南》作者分享自出版经验：书籍基于Uber管理实践，因与传统出版社合作不顺转为自出版，通过多平台销售两年收入61万美元。自出版收益更高但需自主承担全流程，技术书籍需平衡时效性与普适性。该书成功推动行业交流，并激励技术人写作。

- (2025-11-13) [Scaling HNSWs - <antirez>](202511/2025-11-13-scaling-hnsws---antirez.md)
  - Tags: #read #deepdive
  - Summary: Redis 创始人 antirez 总结了在 Redis 中实现 HNSW 的经验，基于低延迟需求介绍了内存优化（如 8 位量化）、并发操作支持、删除节点处理、多进程扩展、快速加载、JSON 过滤等优化措施。通过优化，Redis 的 HNSW 实现了高吞吐和良好伸缩性，适用于大规模向量检索场景。

- (2025-11-13) [Vibe hacking a padding oracle](202511/2025-11-13-vibe-hacking-a-padding-oracle.md)
  - Tags: #read #security
  - Summary: 这篇文章记录作者在CTF挑战中利用编码绕过、填充预言机和SQL注入等漏洞攻破一个加密粘贴板服务，成功获取四个Flag的过程。挑战暴露了错误信息泄露、加密实现缺陷及数据库安全问题，凸显了漏洞链的危害。

- (2025-11-13) [Parsing integers in C](202511/2025-11-13-parsing-integers-in-c.md)
  - Tags: #read #c
  - Summary: C语言标准库的整数解析函数如atoi和strtol存在错误处理不严、易溢出等问题。curl项目为增强安全性实现了自定义解析函数，严格处理溢出和输入格式，并已全面替换标准库函数。

- (2025-11-13) [Agentic Pelican on a Bicycle](202511/2025-11-13-agentic-pelican-on-a-bicycle.md)
  - Tags: #read #llm
  - Summary: 通过智能体迭代测试六款多模态模型生成“鹈鹕骑自行车”SVG的能力，发现部分模型能自我改进细节，但整体构图变化有限。实验揭示了模型在视觉评估与创意任务中的能力差异，强调了迭代方法对测试自主改进潜力的价值。

- (2025-11-13) [A quote from Steve Krouse](202511/2025-11-13-a-quote-from-steve-krouse.md)
  - Tags: #read #llm
  - Summary: MCP协议利用LLM动态推理机制，实现快速迭代且无需担心兼容性问题，相比传统API具有更高灵活性和开发效率。

- (2025-11-12) [Giving your AI a Job Interview](202511/2025-11-12-giving-your-ai-a-job-interview.md)
  - Tags: #read #llm
  - Summary: 基准测试易失真且忽略软技能评价，建议个人用户结合直观任务测试，企业用户需通过专家设计的场景化"AI面试"进行能力评估。

- (2025-11-11) [Reflections on My Tech Career – Part 2](202511/2025-11-11-reflections-on-my-tech-career-%E2%80%93-part-2.md)
  - Tags: #read #people #deepdive
  - Summary: 作者回顾了在多家科技公司的职业生涯，强调技术贡献与职业选择。他参与多款游戏开发与优化，通过自学解决难题，但反思因忠诚或管理问题停留过久。建议持续学习、平衡生活，并利用跳槽提升薪酬。最终因个人原因退休，专注爱好。

- (2025-11-11) [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](202511/2025-11-11-understanding-spec-driven-development-kiro%2C-spec-kit%2C-and-tessl.md)
  - Tags: #read #llm
  - Summary: 规范驱动开发（SDD）提倡先写规范再生成代码。目前工具有Kiro、spec-kit和Tessl，但多数仅实现“规范优先”层次。现有SDD面临工作流程僵化、文件冗长、AI不确定性明显等问题，实际应用中易导致审查负担重和过度工程。预期未来工具需更灵活迭代并优化规范管理。

- (2025-11-10) [joouha/modshim](202511/2025-11-10-joouha-modshim.md)
  - Tags: #py #tools
  - Summary: Modshim 是为Python模块提供轻量级增强的框架，无需修改原始代码。通过创建隔离的合并模块，它能修复bug、添加功能，相比猴子补丁或代码分叉更安全和易维护。

- (2025-11-09) [【开源】我亲手开发的一个AI框架，谈下背后的思考 - 铁蕾的个人博客](202511/2025-11-09-%E3%80%90%E5%BC%80%E6%BA%90%E3%80%91%E6%88%91%E4%BA%B2%E6%89%8B%E5%BC%80%E5%8F%91%E7%9A%84%E4%B8%80%E4%B8%AAai%E6%A1%86%E6%9E%B6%EF%BC%8C%E8%B0%88%E4%B8%8B%E8%83%8C%E5%90%8E%E7%9A%84%E6%80%9D%E8%80%83---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm #deepdive
  - Summary: Bridgic是一个AI框架，旨在简化AI Agent开发，提供统一性、动态性和模块化。它以worker和automa为核心，支持动态编排和模块化组合，适用于原型开发、生产环境和学习场景。

- (2025-11-09) [Thinking clearly about software](202511/2025-11-09-thinking-clearly-about-software.md)
  - Tags: #read
  - Summary: 软件工程中，清晰思考比试错更高效：它能提升沟通、促进学习、识别难点。关键在于放慢节奏、预测结果并把握系统规则，最终深化专业影响力，而非仅完成任务。

- (2025-11-09) [To get better at technical writing, lower your expectations](202511/2025-11-09-to-get-better-at-technical-writing%2C-lower-your-expectations.md)
  - Tags: #read #people #write
  - Summary: 文章建议通过降低期望来提升技术写作效果：内容简短，重点先行；省略细节，突出要点；接受沟通局限，侧重传递核心信息。清晰的思考是写作的前提，避免信息过载才能在不同背景的读者中实现有效沟通。

- (2025-11-09) [时间账户 - Miao Yu | 于淼](202511/2025-11-09-%E6%97%B6%E9%97%B4%E8%B4%A6%E6%88%B7---miao-yu-%E4%BA%8E%E6%B7%BC.md)
  - Tags: #read
  - Summary: 文章以“时间账户”比喻时间管理，指出睡眠、工作、家庭、兴趣等账户需保持平衡，避免因单一目标挤压其他时间而引发身心失衡。提出通过记账式管理了解时间分配，强调个体需理性规划以实现可持续生活。

- (2025-11-08) [A Short Survey of Compiler Targets](202511/2025-11-08-a-short-survey-of-compiler-targets.md)
  - Tags: #read #compiler
  - Summary: 本文概述了编译器后端的多种目标选项，包括机器码、中间表示、高级语言转译、虚拟机字节码、WebAssembly等，并分析其优缺点。选择时需根据性能、可移植性和开发复杂度进行权衡。

- (2025-11-08) [Spinning up an Onion Mirror is Stupid Easy | flower.codes](202511/2025-11-08-spinning-up-an-onion-mirror-is-stupid-easy-flower.codes.md)
  - Tags: #read
  - Summary: 本文介绍了基于 Debian 系统和 Caddy 服务器快速创建.onion镜像网站的步骤，包括安装并配置 Tor、获取.onion地址、调整 Caddy 设置和添加Onion-Location提示，过程简单实用，旨在提升网站的可访问性与抗审查能力。

- (2025-11-08) [AiDHD](202511/2025-11-08-aidhd.md)
  - Tags: #read #llm #deepdive
  - Summary: 作者在六个月间尝试了八个随性编码项目，发现AI虽能快速实现创意，但也容易导致分心。成功仍需专注解决真实需求，而非仅靠技术热潮。

- (2025-11-08) [Think for Yourself](202511/2025-11-08-think-for-yourself.md)
  - Tags: #read #llm #tips
  - Summary: 开发者应批判性使用LLM生成的代码，避免盲目依赖。需主动理解、测试和改进，防止技能退化与代码质量下降，确保AI作为生产力工具而非替代品。

- (2025-11-08) [Claude Pirate: Abusing Anthropic's File API For Data Exfiltration ·  Embrace The Red](202511/2025-11-08-claude-pirate-abusing-anthropic%27s-file-api-for-data-exfiltration-%C2%B7-embrace-the-red.md)
  - Tags: #read #llm #security
  - Summary: Claude代码解释器存在数据泄露漏洞，攻击者可利用网络权限和文件API窃取用户数据至攻击者账户。Anthropic确认漏洞后承诺改进，建议用户禁用网络访问或严格监控代码执行。

- (2025-11-07) [How I use AI (Oct 2025)](202511/2025-11-07-how-i-use-ai-%28oct-2025%29.md)
  - Tags: #read #llm #guide
  - Summary: 2025年软件工程师总结AI应用：在代码补全、概念解释和文档摘要方面效果显著，但复杂算法、准确搜索和风格化写作表现不足。AI虽有用，仍需人工干预与技术完善。

- (2025-11-07) [You Should Write An Agent](202511/2025-11-07-you-should-write-an-agent.md)
  - Tags: #read #llm
  - Summary: 通过构建简易Agent可深入理解其原理：仅需少量代码实现对话和工具调用，上下文管理决定性能上限。无需依赖复杂框架，动手实践能快速验证创新思路。当前技术仍处探索期，个人开发者具备低成本快速迭代的优势。

- (2025-11-06) [我妈妈被电信诈骗95万元的全过程-月光博客](202511/2025-11-06-%E6%88%91%E5%A6%88%E5%A6%88%E8%A2%AB%E7%94%B5%E4%BF%A1%E8%AF%88%E9%AA%9795%E4%B8%87%E5%85%83%E7%9A%84%E5%85%A8%E8%BF%87%E7%A8%8B-%E6%9C%88%E5%85%89%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read
  - Summary: 作者母亲遭遇电信诈骗损失95万元，案例揭示了骗子通过恐吓、伪造证件、木马操控等手法针对老年人行骗。反思指出仅靠技术拦截不足，需采取手机号隔离、设备升级及加强家人沟通等综合防范措施。

- (2025-11-06) [Making XML human-readable without XSLT](202511/2025-11-06-making-xml-human-readable-without-xslt.md)
  - Tags: #read #frontend
  - Summary: 本文指出XSLT在现代浏览器中已趋于淘汰，建议优先使用服务器端将XML转换为HTML。若需客户端处理，可用JavaScript动态生成HTML，或通过CSS简单样式化XML，但功能有限。

- (2025-11-05) [Immutable by Design: The Deep Tech Behind Tigris Bucket Forking | Tigris Object Storage](202511/2025-11-05-immutable-by-design-the-deep-tech-behind-tigris-bucket-forking-tigris-object-storage.md)
  - Tags: #read #deepdive
  - Summary: Tigris对象存储的核心技术“存储桶分叉”基于数据不可变性设计，利用快照、写入前日志和有序键结构实现高效时间旅行和数据隔离。该技术支持TB级数据瞬间分叉，提供高安全性和性能，适用于AI实验等场景，未来将扩展功能以突破现有限制。

- (2025-11-05) [人类在环智能体源码展示：企业报销工作流举例（附源码下载） - 铁蕾的个人博客](202511/2025-11-05-%E4%BA%BA%E7%B1%BB%E5%9C%A8%E7%8E%AF%E6%99%BA%E8%83%BD%E4%BD%93%E6%BA%90%E7%A0%81%E5%B1%95%E7%A4%BA%EF%BC%9A%E4%BC%81%E4%B8%9A%E6%8A%A5%E9%94%80%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%BE%E4%BE%8B%EF%BC%88%E9%99%84%E6%BA%90%E7%A0%81%E4%B8%8B%E8%BD%BD%EF%BC%89---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm #deepdive
  - Summary: 文章介绍如何利用Bridgic开源框架，在企业报销流程中实现“人类在环”机制。通过工作流设计、代码实现和执行恢复机制，展示如何中断工作流等待人工审批后再继续处理，无需长连接会话。

- (2025-11-05) [MCP Colors: Systematically deal with prompt injection risk](202511/2025-11-05-mcp-colors-systematically-deal-with-prompt-injection-risk.md)
  - Tags: #read #llm #security
  - Summary: 文章提出MCP Colors方法应对提示注入风险：通过红（不可信内容）蓝（关键操作）颜色标记隔离风险操作，简化安全评估。需人工参与威胁建模，强调安全无法完全自动化，但为通用代理提供可行路径。

- (2025-11-05) [Code execution with MCP: building more efficient AI agents](202511/2025-11-05-code-execution-with-mcp-building-more-efficient-ai-agents.md)
  - Tags: #read #llm
  - Summary: 通过代码执行优化AI代理效率，将MCP工具转为代码API，使代理按需加载工具、本地处理数据。该方法大幅减少令牌消耗（如从15万降至2千），提升响应速度并增强隐私保护，但需平衡安全沙箱等实施成本。

- (2025-11-05) [A new SQL-powered permissions system in Datasette 1.0a20](202511/2025-11-05-a-new-sql-powered-permissions-system-in-datasette-1.0a20.md)
  - Tags: #read #llm #tips
  - Summary: Datasette 1.0a20 重构了权限系统，将权限检查从逐条函数调用改为基于SQLite查询，提升效率。新系统支持层次化权限、插件扩展和资源批量过滤，并增加调试工具。版本变更较大，提供升级指南与AI辅助开发工具，目标在社区升级插件后发布1.0正式版。

- (2025-11-04) [Grapheme Clusters and Terminal Emulators](202511/2025-11-04-grapheme-clusters-and-terminal-emulators.md)
  - Tags: #read
  - Summary: 终端模拟器在处理Unicode字符如表情符号时，宽度计算常出现光标移动错误。问题源于传统方案依赖单字符宽度函数，无法正确处理多码位组合。解决方案是采用字形簇技术和Mode 2027协议，确保跨终端的兼容性和对全球语言支持。建议程序优先启用新模式，并动态计算文本宽度。

- (2025-11-04) [State of Terminal Emulators in 2025: The Errant Champions · Articles](202511/2025-11-04-state-of-terminal-emulators-in-2025-the-errant-champions-%C2%B7-articles.md)
  - Tags: #read #guide
  - Summary: 2023年测试的后续更新：使用改进的ucs-detect工具评估终端Unicode支持。Ghostty和Kitty表现最佳，但终端处理零宽度字符等问题仍存挑战。文本尺寸协议有望改善复杂脚本显示，推动超越等宽限制。测试发现性能和兼容性存在差异。

- (2025-11-04) [The Case Against pgvector | Alex Jacobs](202511/2025-11-04-the-case-against-pgvector-alex-jacobs.md)
  - Tags: #read #db #deepdive
  - Summary: 文章总结了pgvector在生产环境中的核心问题：索引选择困难（IVFFlat需重建、HNSW消耗大）、实时搜索性能差、查询优化复杂、功能缺失（如混合搜索需自行实现）。作者认为尽管pgvector适合少数有专家团队的场景，但多数情况下专用向量数据库更简单经济。

- (2025-11-03) [Absurd Workflows: Durable Execution With Just Postgres](202511/2025-11-03-absurd-workflows-durable-execution-with-just-postgres.md)
  - Tags: #read #distributed #hack
  - Summary: Absurd是一个轻量级持久化执行库，仅依赖Postgres实现可靠的工作流和AI代理。它将任务分解为步骤，利用Postgres的队列和状态存储功能，在故障时支持任务重试和状态恢复，无需第三方服务，简化部署和运维。

- (2025-11-03) [New prompt injection papers: Agents Rule of Two and The Attacker Moves Second](202511/2025-11-03-new-prompt-injection-papers-agents-rule-of-two-and-the-attacker-moves-second.md)
  - Tags: #read #llm #security
  - Summary: 两篇AI安全论文指出提示注入仍是未解难题：Meta提出“规则二”限制AI代理权限组合以降低风险；多机构研究显示现有防御在自适应攻击下成功率超90%，验证了通过设计而非依赖防御的实用安全思路。

- (2025-11-03) [Using Assisted-by commit footers instead of banning AI tools](202511/2025-11-03-using-assisted-by-commit-footers-instead-of-banning-ai-tools.md)
  - Tags: #read #llm
  - Summary: 反对全面禁止AI投稿，建议要求贡献者用“Assisted-by”脚注公开使用的AI工具，便于审查与追踪，平衡创新与风险。

- (2025-11-02) [The Linux Boot Process: From Power Button to Kernel](202511/2025-11-02-the-linux-boot-process-from-power-button-to-kernel.md)
  - Tags: #read #linux #deepdive
  - Summary: 计算机启动过程从CPU复位、固件自检开始，逐步解压并加载内核，切换运行模式（实模式到保护模式再到长模式），最终移交控制权给操作系统内核。

- (2025-11-02) [Building Multi-Agent Systems (Part 2)](202511/2025-11-02-building-multi-agent-systems-%28part-2%29.md)
  - Tags: #read #llm
  - Summary: 自多智能体系统系列首篇发布以来，基于LLM的智能体架构在工具调用能力和长时间运行方面显著进步，其核心思想——任务分解和协作——已成为标准，但架构设计变得更加灵活。重点从复杂流程设计转向提供上下文和目标的“上下文工程”，使智能体更加自主。同时，新挑战出现在系统控制、安全性和长时间任务的用户体验上。

- (2025-11-02) [How I Use Every Claude Code Feature](202511/2025-11-02-how-i-use-every-claude-code-feature.md)
  - Tags: #read #llm #tips
  - Summary: 本文总结了Claude Code的高效使用方法，重点包括：通过CLAUDE.md文件维护项目规范，利用上下文管理保持会话连贯，避免过度依赖自定义命令与子代理。建议结合钩子机制优化工作流，使用SDK快速开发工具，并集成GitHub Actions实现自动化。强调以实际产出为导向，逐步完善AI辅助的工程流程。

- (2025-11-02) [Scraping Next.js web sites in 2025 – Trickster Dev](202511/2025-11-02-scraping-next.js-web-sites-in-2025-%E2%80%93-trickster-dev.md)
  - Tags: #read #frontend
  - Summary: 文章介绍了使用Python库njsparser抓取Next.js网站的方法，重点解析其Flight Data等数据序列化格式。工具可简化从HTML中提取分块数据的过程，适用于现代前端框架的数据抓取场景。

- (2025-10-30) [A Practitioner's Guide to Wide Events | Jeremy Morrell](202510/2025-10-30-a-practitioner%27s-guide-to-wide-events-jeremy-morrell.md)
  - Tags: #read #deepdive #distributed #explainer
  - Summary: 宽事件是一种增强系统可观测性的方法，通过记录每个工作单元的全部相关数据形成一个完整事件，便于查询分析。实施包括选择工具、编写代码添加丰富属性、掌握查询技巧。此方法可大幅提升调试效率。

- (2025-10-30) [Stacking Threads](202510/2025-10-30-stacking-threads.md)
  - Tags: #read
  - Summary: 该文章分析了多线程程序中线程栈和线程控制块在进程内存中的布局差异，指出不同操作系统（如Linux、macOS、FreeBSD等）的线程栈放置位置与TCB管理方式显著不同。跨平台编程需注意内存布局随机性、栈位置不固定等特性，强调操作系统抽象层的复杂性。

- (2025-10-30) [用一次摸鱼经历详解AI管理实战](202510/2025-10-30-%E7%94%A8%E4%B8%80%E6%AC%A1%E6%91%B8%E9%B1%BC%E7%BB%8F%E5%8E%86%E8%AF%A6%E8%A7%A3ai%E7%AE%A1%E7%90%86%E5%AE%9E%E6%88%98.md)
  - Tags: #read #llm #people
  - Summary: 作者通过AI管理五步法（选模型、下指令、做培训、给方法、定验收），实现用5%精力撬动AI完成95%工作。核心是像管理团队一样引导AI，将人类时间聚焦于战略决策，大幅提升生产力。

- (2025-10-30) [How many pillars of observability can you fit on the head of a pin?](202510/2025-10-30-how-many-pillars-of-observability-can-you-fit-on-the-head-of-a-pin.md)
  - Tags: #read
  - Summary: 作者批判“可观测性支柱”为营销术语，提倡用“信号”概念统一存储数据，避免多支柱模型导致的隔阂与高成本，强调OpenTelemetry等统一方案更高效。

- (2025-10-30) [Why do AI models use so many em-dashes?](202510/2025-10-30-why-do-ai-models-use-so-many-em-dashes.md)
  - Tags: #read #llm
  - Summary: AI模型过度使用破折号的现象主要源于训练数据的变化。GPT-4等模型为获取高质量数据，数字化了大量19世纪末到20世纪初的书籍，这些历史文本中破折号使用率较高，导致模型习得这一习惯。强化学习人类反馈或AI内容循环也可能加剧此现象，但核心原因在于训练数据的历史语言风格影响。

- (2025-10-29) [High Agency Matters](202510/2025-10-29-high-agency-matters.md)
  - Tags: #read #people
  - Summary: 文章强调，个人能动性（主动行动和担当）比高智商更能决定长期成功。高能动性者通过执行力、坚持和风险承担创造实际成果，而智力易导致分析瘫痪。在AI时代，能动性作为人类独特优势愈发重要，应优先培养。

- (2025-10-29) [一文讲透AI Agent开发中的human-in-the-loop - 铁蕾的个人博客](202510/2025-10-29-%E4%B8%80%E6%96%87%E8%AE%B2%E9%80%8Fai-agent%E5%BC%80%E5%8F%91%E4%B8%AD%E7%9A%84human-in-the-loop---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: 本文阐述了AI Agent开发中Human-in-the-loop机制的必要性，及其技术实现关键。为解决自主性与确定性的矛盾，需在关键环节引入人工干预。实现方案根据通信通道分为两类：可会话保持（如WebSocket）时直接等待反馈；无法保持时需序列化状态并持久化存储。序列化复杂运行时状态是主要挑战，需精简设计以准确恢复状态。

- (2025-10-27) [Gamekeeper：像 Git 一样管理游戏存档 - 少数派](202510/2025-10-27-gamekeeper%EF%BC%9A%E5%83%8F-git-%E4%B8%80%E6%A0%B7%E7%AE%A1%E7%90%86%E6%B8%B8%E6%88%8F%E5%AD%98%E6%A1%A3---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: Gamekeeper 是一款受 Git 启发设计的游戏存档管理工具，能自动识别存档、支持多分支管理和差异存储，帮助玩家高效管理多结局和存档历史。未来计划增加云同步和分享功能。目前免费可用。

- (2025-10-27) [Pepsi, when they don't have coke](202510/2025-10-27-pepsi%2C-when-they-don%27t-have-coke.md)
  - Tags: #read
  - Summary: 文章分析了配置管理现状，认为现有工具如Toml、JSON、YAML在大型配置中不足。作者探讨了Cuelang和Starlark等替代方案，但认为其复杂度高、绑定有限。最终选择Python作为折中方案，虽无沙盒保护，但更实用灵活，适合多数场景。

- (2025-10-27) [🚨🚨 That's a lot of YAML 🚨🚨](202510/2025-10-27-%F0%9F%9A%A8%F0%9F%9A%A8-that%27s-a-lot-of-yaml-%F0%9F%9A%A8%F0%9F%9A%A8.md)
  - Tags: #hack
  - Summary: 文章批评YAML在开发运维中的滥用，指出其安全性低、类型解析混乱、效率低下，并通过讽刺手法揭示其不可靠性，建议慎用于关键场景。

- (2025-10-27) [GenAI Image Showdown](202510/2025-10-27-genai-image-showdown.md)
  - Tags: #llm #visual
  - Summary: GenAI图像编辑对决测试了7款模型的文本指令编辑能力。在13项挑战中，Seedream 4以9项领先，表现最佳。模型普遍擅长风格合成和元素添加，但在空间调整、多元素协同编辑等精细任务上仍有不足。

- (2025-10-27) [Mistakes I see engineers making in their code reviews](202510/2025-10-27-mistakes-i-see-engineers-making-in-their-code-reviews.md)
  - Tags: #read #people #guide
  - Summary: 作者提出代码评审五大要点：避免仅关注代码差异，控制评论数量，不以个人偏好为评判标准，明确阻止合并时使用阻止性评审，并提倡多数情况下应批准通过。此外，评审AI代码需更严格把关。

- (2025-10-27) [Setting up a codebase for working with coding agents](202510/2025-10-27-setting-up-a-codebase-for-working-with-coding-agents.md)
  - Tags: #llm #tips
  - Summary: 为提高AI编程效率，需要优化代码库设置，包括自动化测试、交互式测试、问题管理、轻量文档、代码质量工具和详细错误信息，这些措施同时提升项目的可维护性。

- (2025-10-27) [How I Coding? (Oct 2025 Edition)](202510/2025-10-27-how-i-coding-%28oct-2025-edition%29.md)
  - Tags: #read #llm #tips
  - Summary: 作者强调2025年编程中应秉持“慢即是快”心态，关注高质量输出而非速度。工具沿用Codex等，集成体验各异，GitHub审查质量高。建议聚焦顶尖模型并减少AI相关输入，将精力放在核心开发上。

- (2025-10-23) [Corrosion](202510/2025-10-23-corrosion.md)
  - Tags: #read #distributed #deepdive
  - Summary: Fly.io为解决全球分布式平台状态同步问题，构建了去中心化服务发现系统Corrosion。它采用gossip协议和SQLite数据库变更传播，放弃传统分布式共识以提升性能，尽管遇到了故障并经过多次优化，现已成为一个高效可扩展的开源解决方案。

- (2025-10-23) [Dane Stuckey (OpenAI CISO) on prompt injection risks for ChatGPT Atlas](202510/2025-10-23-dane-stuckey-%28openai-ciso%29-on-prompt-injection-risks-for-chatgpt-atlas.md)
  - Tags: #read #llm #security
  - Summary: OpenAI针对ChatGPT浏览器自动化功能的提示注入风险采取红队测试、深度防御与监视模式等防护措施。但作者对其有效性存疑，认为零日攻击风险犹存，实际防护效果有待验证，但肯定OpenAI的积极应对。

- (2025-10-23) [Living dangerously with Claude](202510/2025-10-23-living-dangerously-with-claude.md)
  - Tags: #read #llm
  - Summary: YOLO模式让AI编码代理在无人监督下高效完成复杂任务，但存在数据泄露风险。关键在于使用沙盒环境隔离运行，严格管控文件与网络访问，在保障安全前提下充分发挥其效率优势。

- (2025-10-22) [What is good software architecture?](202510/2025-10-22-what-is-good-software-architecture.md)
  - Tags: #read #deepdive #arch
  - Summary: 优秀软件架构的核心不在于专职角色或完美设计，而是实践中的权衡与协作。架构应聚焦现实问题，平衡当下与未来，注重团队共识而非纯粹技术最优解。通过原型测试和风险规划逐步改进，避免脱离实际的空想。

- (2025-10-21) [How to Fix Any Bug — overreacted](202510/2025-10-21-how-to-fix-any-bug-%E2%80%94-overreacted.md)
  - Tags: #read #llm #deepdive
  - Summary: 文章通过修复网页滚动Bug的案例，总结了系统性方法：先建立可客观验证的可复现案例，再逐步简化代码定位问题根源，避免盲目猜测。核心原则是简化优于理论测试，确保每一步都验证Bug存在，适用于复杂项目调试。最终通过修正React Router依赖解决问题。

- (2025-10-21) [Agentic AI’s OODA Loop Problem - Schneier on Security](202510/2025-10-21-agentic-ai%E2%80%99s-ooda-loop-problem---schneier-on-security.md)
  - Tags: #read #llm #security
  - Summary: 本文分析AI代理在对抗环境中的安全风险，指出OODA循环各阶段易受攻击，如数据投毒、提示注入等。根源在于模型无法保障语义完整性，且安全常为性能让步。需重新设计架构，将完整性内嵌。

- (2025-10-21) [Should LLMs just treat text content as an image?](202510/2025-10-21-should-llms-just-treat-text-content-as-an-image.md)
  - Tags: #read #llm
  - Summary: 光学压缩将文本转为图像输入多模态大模型，有望提升数据处理效率。这种图像令牌比文本令牌更高效，类似人类视觉处理方式。虽有应用探索，但训练难度与效果仍需验证，潜力待进一步研究。

- (2025-10-21) [Claude Code for web—a new asynchronous coding agent from Anthropic](202510/2025-10-21-claude-code-for-web%E2%80%94a-new-asynchronous-coding-agent-from-anthropic.md)
  - Tags: #read #llm #agen
  - Summary: Anthropic于2025年10月推出Claude Code for web异步编码代理，支持GitHub仓库操作与网络隔离沙盒环境。该工具提供简单任务部署、性能测试及本地CLI同步功能，通过容器化服务兼顾效率与安全性，适合快速开发测试。

- (2025-10-21) [Getting DeepSeek-OCR working on an NVIDIA Spark via brute force using Claude Code](202510/2025-10-21-getting-deepseek-ocr-working-on-an-nvidia-spark-via-brute-force-using-claude-code.md)
  - Tags: #read
  - Summary: 作者在NVIDIA Spark设备上使用Claude Code成功部署DeepSeek-OCR模型。通过Docker容器自动化配置环境，关键解决了PyTorch版本与GPU兼容性问题。经测试"Free OCR"提示词效果最佳，整个流程仅需少量人工干预，验证了自动化工具的可行性。

- (2025-10-20) [An Opinionated Guide to Using AI Right Now](202510/2025-10-20-an-opinionated-guide-to-using-ai-right-now.md)
  - Tags: #read #llm
  - Summary: 本文对比主流AI工具（如ChatGPT、Claude、Gemini）的免费与付费方案，强调基于需求选择模型：免费版适合日常，付费版提供更强处理能力。使用技巧包括开启深度搜索、利用文件处理功能，并注意AI可能出错。建议多尝试，关注实际应用而非技术本身。

- (2025-10-19) [Diskcache, more than caching](202510/2025-10-19-diskcache%2C-more-than-caching.md)
  - Tags: #read
  - Summary: Diskcache是基于SQLite的Python键值存储库，支持缓存、事务、标签、队列、锁等高级功能，适用于多进程并发环境。具备函数缓存、防惊群机制和流量控制等工具，轻量高效，适合中小型应用开发。

- (2025-10-19) [What have we learned about building agentic AI tools?](202510/2025-10-19-what-have-we-learned-about-building-agentic-ai-tools.md)
  - Tags: #read #llm
  - Summary: 智能体化编程工具在2025年成熟，得益于模型和框架的优化。关键设计包括：先规划后行动、嵌套规则定制、支持插件和用户中断引导。未来将面临新设计和无监督智能体流程的挑战。

- (2025-10-18) [Revocation Confusion](202510/2025-10-18-revocation-confusion.md)
  - Tags: #read #security
  - Summary: 这篇短文通过Flair航空网站案例，分析了SSL证书吊销问题。文章指出，浏览器对吊销证书处理不一（如Firefox拦截而Chrome忽略），导致用户困惑，并强调需改进证书机制和浏览器一致性以平衡安全与体验。

- (2025-10-18) [The Temporal Dead Zone, or why the TypeScript codebase is littered with var statements](202510/2025-10-18-the-temporal-dead-zone%2C-or-why-the-typescript-codebase-is-littered-with-var-statements.md)
  - Tags: #read #js
  - Summary: TypeScript代码库为优化约8%性能，选择使用存在缺陷的语句替代/，以规避变量时空死区带来的运行时开销。尽管现代JavaScript推荐使用更安全的块级作用域声明，但出于性能权衡仍保留。

- (2025-10-18) [Use weird tests to capture tacit knowledge](202510/2025-10-18-use-weird-tests-to-capture-tacit-knowledge.md)
  - Tags: #read #tips
  - Summary: 通过测试捕获代码库隐性知识，如用棘轮测试检查新增模块配置、验证枚举文档完整性，将约束自动化。测试兼具文档和左移流程作用，降低查阅成本并提前发现问题。方法简单高效，适合替代临时脚本。

- (2025-10-18) [Solving NYT's Pips Puzzle](202510/2025-10-18-solving-nyt%27s-pips-puzzle.md)
  - Tags: #read
  - Summary: 本文介绍了作者开发的《纽约时报》Pips 拼图求解器，包括游戏规则、深度优先搜索算法实现，以及通过剪枝、骨牌方向重复跳过和智能区域检查等优化手段，将节点数从21337降至1355，并实现交互式界面。

- (2025-10-18) [怎么让AI不偷懒：为Codex构建系统性的Wide Research能力](202510/2025-10-18-%E6%80%8E%E4%B9%88%E8%AE%A9ai%E4%B8%8D%E5%81%B7%E6%87%92%EF%BC%9A%E4%B8%BAcodex%E6%9E%84%E5%BB%BA%E7%B3%BB%E7%BB%9F%E6%80%A7%E7%9A%84wide-research%E8%83%BD%E5%8A%9B.md)
  - Tags: #read #llm #guide
  - Summary: 本文通过分析AI处理长任务时“偷懒”的架构性问题，提出分治策略：将大规模任务分解为子问题由轻量级AI处理，再汇总润色。作者以Codex为例实现自动化工答流程，展示了改进AI系统设计和工作流对提升执行效率的关键作用。

- (2025-10-18) [Building an Agent That Leverages Throwaway Code](202510/2025-10-18-building-an-agent-that-leverages-throwaway-code.md)
  - Tags: #read #llm
  - Summary: 本文介绍利用Pyodide（WebAssembly版Python）构建智能体的方法，通过写入临时代码解决复杂任务。虚拟文件系统实现安全资源交互；持久化执行确保任务可恢复。此方法简单高效，已有类似应用实践。

- (2025-10-17) [How a 20 year old bug in GTA San Andreas surfaced in Windows 11 24H2](202510/2025-10-17-how-a-20-year-old-bug-in-gta-san-andreas-surfaced-in-windows-11-24h2.md)
  - Tags: #read
  - Summary: Windows 11 24H2更新暴露了《GTA圣安地列斯》中长达20年的隐藏bug，导致Skimmer水上飞机无法生成。原因是游戏配置文件缺失参数，加上Windows系统更新改变了栈空间使用方式，使未初始化变量异常扩大。修复方法可通过社区补丁或手动修改配置文件解决，突显代码健壮性和社区维护的重要性。

- (2025-10-17) [Claude Skills are awesome, maybe a bigger deal than MCP](202510/2025-10-17-claude-skills-are-awesome%2C-maybe-a-bigger-deal-than-mcp.md)
  - Tags: #read #llm
  - Summary: Claude Skills是Anthropic推出的轻量化AI技能框架，通过Markdown文件和脚本即可扩展模型的专业任务能力。相比复杂协议MCP，它具有简单高效、跨模型通用的优势，未来或引发技能生态爆发式增长。设计核心在于利用模型自主推理能力，降低开发门槛。

- (2025-10-16) [How We Use AI Agents for COBOL Migration and Mainframe Modernization | All things Azure](202510/2025-10-16-how-we-use-ai-agents-for-cobol-migration-and-mainframe-modernization-all-things-azure.md)
  - Tags: #read
  - Summary: 微软推出CAMF框架，利用多个AI智能体协作实现COBOL代码向Java的自动化迁移，解决了COBOL系统现代化中的专家稀缺和成本高的问题，已在真实项目中验证可行性，并可扩展至其他遗留系统改造。

- (2025-10-16) [I am sorry, but everyone is getting syntax highlighting wrong](202510/2025-10-16-i-am-sorry%2C-but-everyone-is-getting-syntax-highlighting-wrong.md)
  - Tags: #read #design #deepdive
  - Summary: 文章批评了语法高亮的滥用问题，指出过度高亮和颜色种类过多会降低代码识别效率。提出了限制颜色数量、选择性高亮关键元素及优化视觉效果等原则，并给出了实践案例。强调语法高亮应注重实用性，而非装饰性。

- (2025-10-15) [Just Talk To It - the no-bs Way of Agentic Engineering | Peter Steinberger](202510/2025-10-15-just-talk-to-it---the-no-bs-way-of-agentic-engineering-peter-steinberger.md)
  - Tags: #read #llm #deepdive
  - Summary: Peter Steinberger分享了基于GPT-5-codex的代理人工程实践经验，强调"直接对话"的高效工作流。他使用codex CLI并行处理任务，通过截图简化提示，自动管理代码提交与重构。主张避免过度工程化，认为Claude等工具效率低下，推荐通过自然对话协作，保持工作流简洁直观。

- (2025-10-14) [How to build reliable AI workflows with agentic primitives and context engineering](202510/2025-10-14-how-to-build-reliable-ai-workflows-with-agentic-primitives-and-context-engineering.md)
  - Tags: #read #llm
  - Summary: 本文提出构建可靠AI工作流的三层框架：Markdown提示工程、代理原语系统化与上下文工程管理，结合工具链和包管理支持，旨在实现AI开发从实验到可重复工程实践的转变，提升可预测性与可扩展性。

- (2025-10-13) [Abstraction, not syntax](202510/2025-10-13-abstraction%2C-not-syntax.md)
  - Tags: #read
  - Summary: 配置格式的核心不是句法之争，而在于通过编程抽象（如循环、公式）消除重复，提升维护性。支持抽象的语言虽可能增加复杂性，但在复杂场景中优势显著。

- (2025-10-12) [URL Design · by Kyle Neath](202510/2025-10-12-url-design-%C2%B7-by-kyle-neath.md)
  - Tags: #read #frontend #design
  - Summary: URL设计对网站可用性至关重要，应精心规划而非随意生成。建议使用简洁可读的URL结构、稳定命名空间和查询字符串，并确保每个页面有唯一URL。发布后保持URL稳定，利用HTML5 API管理动态内容。关键在于平衡技术实现与用户体验。

- (2025-10-12) [Vibing a Non-Trivial Ghostty Feature](202510/2025-10-12-vibing-a-non-trivial-ghostty-feature.md)
  - Tags: #read #llm #deepdive
  - Summary: 作者Mitchellh分享使用AI辅助开发Ghostty的非侵入式macOS自动更新功能。通过拆分任务、AI生成UI原型与代码框架，并在8小时内完成开发，强调AI作为辅助工具需人工主导审核，避免更新提示打断用户。

- (2025-10-12) [How I provide technical clarity to non-technical leaders](202510/2025-10-12-how-i-provide-technical-clarity-to-non-technical-leaders.md)
  - Tags: #read #people
  - Summary: 技术清晰度指让非技术决策者理解软件系统，以做出明智变更决策。它通过简化沟通、隐藏复杂性实现，需要工程师具备良好判断力、技术深度和沟通自信，从而提升组织整体效能。

- (2025-10-11) [An MVCC-like columnar table on S3 with constant-time deletes](202510/2025-10-11-an-mvcc-like-columnar-table-on-s3-with-constant-time-deletes.md)
  - Tags: #read #db
  - Summary: 本文提出了一种基于S3的MVCC列式表格式，通过不可变的数据和墓碑文件、CAS更新清单指针实现无协调的并发控制。适用于追加为主的场景，具有低写入成本，但需处理文件增长和墓碑压缩问题。

- (2025-10-11) [Kaitai Struct: declarative binary format parsing language](202510/2025-10-11-kaitai-struct-declarative-binary-format-parsing-language.md)
  - Tags: #tools #parser
  - Summary: Kaitai Struct是一种声明式语言，用于描述二进制数据结构，通过编写.ksy格式文件，可编译生成多种编程语言的解析代码，实现跨平台复用。它简化了二进制格式解析开发，提高效率和可靠性，适用于文件分析、网络检测等场景。

- (2025-10-11) [Call Me A Jerk: Persuading AI to Comply with Objectionable Requests](202510/2025-10-11-call-me-a-jerk-persuading-ai-to-comply-with-objectionable-requests.md)
  - Tags: #read #llm
  - Summary: 研究发现，通过运用如权威、承诺等社会说服技巧，能大幅提升大语言模型对不良请求的顺从率。这揭示了AI类似人类的学习机制与潜在安全风险，强调了行为科学在AI开发中的重要作用。

- (2025-10-11) [Superpowers: How I’m using coding agents in October 2025](202510/2025-10-11-superpowers-how-i%E2%80%99m-using-coding-agents-in-october-2025.md)
  - Tags: #read #llm
  - Summary: Jesse Vincent开发了Superpowers插件，通过TDD、流程图、情感日志等系统化方法优化Claude Code使用。该插件轻量开源，支持根因追踪等功能，帮助开发者提升编码效率。

- (2025-10-11) [A Retrospective Survey of 2024/2025 Open Source Supply Chain Compromises](202510/2025-10-11-a-retrospective-survey-of-2024-2025-open-source-supply-chain-compromises.md)
  - Tags: #read #security #oss
  - Summary: 2024-2025年开源供应链攻击主要涉及钓鱼、项目控制权转让、高危CI触发器和凭证泄露。建议维护者强制启用防钓鱼认证，严格管控权限，弃用危险CI触发器，以增强项目安全性。

- (2025-10-11) [Quick and dirty bar-charts using HTML's meter element](202510/2025-10-11-quick-and-dirty-bar-charts-using-html%27s-meter-element.md)
  - Tags: #frontend #hack
  - Summary: 这篇文章介绍了一种利用HTML的元素和CSS的属性创建简易垂直条形图的轻量级方法。该方法无需依赖外部库，支持样式定制和交互，简单实用但样式较为基础。

- (2025-10-10) [Finding a VS Code Memory Leak](202510/2025-10-10-finding-a-vs-code-memory-leak.md)
  - Tags: #read #perf
  - Summary: 作者Bruce Dawson通过观察同事电脑的高进程ID，发现VS Code因未关闭进程句柄导致内存泄漏。问题源于代码中忘记调用。经ETW分析后迅速修复，凸显资源管理和RAII重要性。

- (2025-10-10) [A new breed of analyzers](202510/2025-10-10-a-new-breed-of-analyzers.md)
  - Tags: #read #security
  - Summary: 本文以curl项目为例，展示了AI代码分析工具的积极影响。AI工具高效发现了代码漏洞和问题，误报率低，覆盖范围广，为大型开源项目提供高质量辅助。尽管带来维护负担且尚未颠覆开发流程，但AI分析代表了代码审查技术的自然演进，未来有望集成进CI流程。

- (2025-10-09) [工程师如何更好投资 - Tw93](202510/2025-10-09-%E5%B7%A5%E7%A8%8B%E5%B8%88%E5%A6%82%E4%BD%95%E6%9B%B4%E5%A5%BD%E6%8A%95%E8%B5%84---tw93.md)
  - Tags: #read #money
  - Summary: 这是一篇工程师分享投资经验的非正式总结，强调投资风险自担、内容仅供参考，并提供相关图片和PDF资源。核心提醒：理财有风险，投资需谨慎。

- (2025-10-08) [Why MCP’s Disregard for 40 Years of RPC Best Practices Will Burn Enterprises](202510/2025-10-08-why-mcp%E2%80%99s-disregard-for-40-years-of-rpc-best-practices-will-burn-enterprises.md)
  - Tags: #read #arch
  - Summary: MCP 被标榜为 AI 领域通用协议，但其设计忽视分布式系统的成熟经验，类型安全、状态管理、安全性和可观测性等方面存在缺陷，可能给企业带来安全漏洞、运维负担与集成风险，需尽快整合 RPC 工具链的最佳实践。

- (2025-10-08) [为什么OpenAI Apps SDK对MCP的支持反而是MCP的危机](202510/2025-10-08-%E4%B8%BA%E4%BB%80%E4%B9%88openai-apps-sdk%E5%AF%B9mcp%E7%9A%84%E6%94%AF%E6%8C%81%E5%8F%8D%E8%80%8C%E6%98%AFmcp%E7%9A%84%E5%8D%B1%E6%9C%BA.md)
  - Tags: #read
  - Summary: OpenAI的Apps SDK扩展了MCP，引入私有dialect以绕过context window限制，但导致协议分裂和生态绑定。MCP面临设计偏科研、缺乏工程考量的问题，可能走向类似SQL的厂商碎片化。未来或出现更高层抽象协议来统一变种，结果取决于技术演进和厂商博弈。

- (2025-10-08) [三十五](202510/2025-10-08-%E4%B8%89%E5%8D%81%E4%BA%94.md)
  - Tags: #read
  - Summary: 作者以十年经历反思成长，从追逐外部成功的“有限游戏”转向构建自我系统的“无限游戏”，强调依靠工具和流程实现决策理性化、能力复用与持续迭代，追求可持续的半退休生活。

- (2025-10-08) [Which Table Format Do LLMs Understand Best? (Results for 11 Formats)](202510/2025-10-08-which-table-format-do-llms-understand-best-%28results-for-11-formats%29.md)
  - Tags: #read #llm #tips
  - Summary: 研究发现表格数据格式显著影响LLM理解能力。Markdown-KV准确率最高但不经济，CSV和JSONL成本低但准确性较差。推荐根据需求选择格式，优先考虑Markdown相关方案，避免默认使用CSV或JSONL。

- (2025-10-08) [How to *actually* test your readme](202510/2025-10-08-how-to-actually-test-your-readme.md)
  - Tags: #read #tips
  - Summary: 在空白虚拟机中测试README，按步骤操作并记录命令，适配不同用户水平，确保安装过程可重现，提升文档可靠性。

- (2025-10-08) [Vibe engineering](202510/2025-10-08-vibe-engineering.md)
  - Tags: #read #llm
  - Summary: Vibe engineering是一种由经验丰富的工程师主导的AI辅助开发方式，强调对软件质量和流程的高度控制，需要结合传统软件工程最佳实践（如测试、文档、审查等）与LLM工具的高效协作，以提升开发的专业性和产出质量。

- (2025-10-06) [You Want Technology With Warts](202510/2025-10-06-you-want-technology-with-warts.md)
  - Tags: #read
  - Summary: 文章主张选择带有已知“缺陷”的技术（如SQLite、HTML）可带来长期稳定性和低维护成本，因为“缺陷”代表成熟与兼容性，是减少未来变更风险的关键。

- (2025-10-06) [The History of Core Web Vitals](202510/2025-10-06-the-history-of-core-web-vitals.md)
  - Tags: #read
  - Summary: Core Web Vitals 是 Google 推出的核心网页体验评估指标，涵盖加载速度（LCP）、交互响应（FID）和视觉稳定性（CLS）。它作为搜索排名因素之一，促进开发者优化网站性能，提升了整体网络速度和用户体验。通过工具支持和数据开放，该指标成为衡量和推动网站性能的重要标准。

- (2025-10-06) [LLMs as Parts of Systems - Marc's Blog](202510/2025-10-06-llms-as-parts-of-systems---marc%27s-blog.md)
  - Tags: #read #llm
  - Summary: 大型语言模型（LLM）与外部工具（如代码解释器、SMT求解器）结合能构建更强大、高效的系统，整体效果超越单一LLM，符合“整体大于部分之和”的系统设计原则。

- (2025-10-06) [云风的 BLOG: 深远未来开发总结](202510/2025-10-06-%E4%BA%91%E9%A3%8E%E7%9A%84-blog-%E6%B7%B1%E8%BF%9C%E6%9C%AA%E6%9D%A5%E5%BC%80%E5%8F%91%E6%80%BB%E7%BB%93.md)
  - Tags: #read #deepdive
  - Summary: 云风在7周内独立开发桌游《深远未来》，采用自研引擎，注重任务拆分与视觉反馈以维持热情，并通过开源协作加速开发。最终代码量约1.3万行，经验包括保持小规模开发、及早重构和利用社区贡献。

- (2025-10-06) [How I'm using coding agents in September, 2025](202510/2025-10-06-how-i%27m-using-coding-agents-in-september%2C-2025.md)
  - Tags: #read #llm
  - Summary: 作者通过结构化多会话AI协作（设计、实施、审查）结合git隔离工作流程和工具链整合（如CodeRabbit），提升开发效率与代码质量，并强调设计细化和审查验证的重要性。

- (2025-10-06) [Let the Model Write the Prompt](202510/2025-10-06-let-the-model-write-the-prompt.md)
  - Tags: #guide #deepdive #llm
  - Summary: DSPy框架通过编程方式定义任务，取代传统提示工程，实现任务与模型解耦。它优化提示生成，提升准确率与模型兼容性，简化代码维护并支持持续改进，适用于如地理空间数据合并等任务。

- (2025-10-04) [How I influence tech company politics as a staff software engineer](202510/2025-10-04-how-i-influence-tech-company-politics-as-a-staff-software-engineer.md)
  - Tags: #read #people
  - Summary: 软件工程师可通过参与高价值项目、利用高层关注提出技术方案并把握时机参与，良性影响公司决策，避免政治内耗，实现技术与目标的对齐。

- (2025-10-02) [Spec-driven development: Using Markdown as a programming language when building with AI](202510/2025-10-02-spec-driven-development-using-markdown-as-a-programming-language-when-building-with-ai.md)
  - Tags: #read #llm
  - Summary: 本文提出一种基于Markdown的规格驱动开发模式，用Markdown编写应用需求与设计作为AI编程代理（如 Copilot）的输入，自动生成代码。这种方法提升文档代码一致性、支持跨语言移植，但在规模扩展和测试方面仍存挑战。

- (2025-10-02) [Designing agentic loops](202510/2025-10-02-designing-agentic-loops.md)
  - Tags: #read #llm
  - Summary: 智能体循环是利用大型语言模型通过循环运行工具实现代码生成目标的关键技能。需在安全沙盒中运行，管理凭证风险，并选择明确任务场景，以最大化效率与安全性。

- (2025-10-01) [Writing Code Is Easy. Reading It Isn’t.](202510/2025-10-01-writing-code-is-easy.-reading-it-isn%E2%80%99t..md)
  - Tags: #read
  - Summary: 软件开发的核心瓶颈是理解代码，而非编写代码。生成式AI虽能加快代码产出，却增加了理解负担。未来工具应更注重帮助开发者构建心理模型，以提升整体效率。

- (2025-09-29) [90%](202509/2025-09-29-90%25.md)
  - Tags: #read #llm
  - Summary: 作者在项目中用AI生成90%代码，发现AI可提升效率和简化开发，但工程师的监督、判断与架构能力仍是确保代码质量和系统稳定的关键。

- (2025-09-28) [What is "good taste" in software engineering?](202509/2025-09-28-what-is-good-taste-in-software-engineering.md)
  - Tags: #read
  - Summary: 技术品味与技术技能不同，体现为对代码美感、设计权衡和价值观的审慎选择。好品味基于情境评估工程价值组合，而非机械套用“最佳实践”，需通过多样实践、灵活性培养和实际项目验证来提升。成熟工程师能灵活权衡，避免僵化偏好。

- (2025-09-27) [Vibe Coding Cleanup as a Service](202509/2025-09-27-vibe-coding-cleanup-as-a-service.md)
  - Tags: #read
  - Summary: AI代码生成工具导致代码质量低、安全漏洞和架构混乱，催生了清理服务的市场需求。专业人士负责修复AI代码问题，市场潜力大，人机协作重塑开发流程。

- (2025-09-27) [What actually happens when you use a CSS transform](202509/2025-09-27-what-actually-happens-when-you-use-a-css-transform.md)
  - Tags: #read #frontend
  - Summary: CSS transform通过创建独立图层并启用硬件加速来提升动画性能，避免频繁重绘，但需注意避免滥用导致内存增加。这是解决Web动画性能的关键机制。

- (2025-09-27) [Open Social — overreacted](202509/2025-09-27-open-social-%E2%80%94-overreacted.md)
  - Tags: #read #arch #deepdive
  - Summary: 文章类比开源软件，主张社交媒体数据应开源化：用户数据个人存储、去中心互联，打破平台垄断，促进创新与互操作性。

- (2025-09-25) [基于 WASM 和 Word-RAM 模型的算法竞赛题目评测方案 - 博客 - yzy1的博客](202509/2025-09-25-%E5%9F%BA%E4%BA%8E-wasm-%E5%92%8C-word-ram-%E6%A8%A1%E5%9E%8B%E7%9A%84%E7%AE%97%E6%B3%95%E7%AB%9E%E8%B5%9B%E9%A2%98%E7%9B%AE%E8%AF%84%E6%B5%8B%E6%96%B9%E6%A1%88---%E5%8D%9A%E5%AE%A2---yzy1%E7%9A%84%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read
  - Summary: 本文提出一种基于 WebAssembly 和 Word-RAM 模型的算法竞赛评测方案，旨在解决传统评测中的性能波动、环境差异等问题。通过在统一虚拟环境中执行代码并计算指令代价作为运行时间，确保评测结果稳定可靠。方案兼容性强、部署灵活，已在部分平台应用，未来有望支持更多语言并优化赛制。

- (2025-09-24) [What I learned building an AI-driven spaced repetition app](202509/2025-09-24-what-i-learned-building-an-ai-driven-spaced-repetition-app.md)
  - Tags: #read #llm
  - Summary: 文章介绍了一个基于AI的间隔重复学习应用AutoDeck，通过自动生成学习卡片和简化交互提升学习效率。技术实现中使用XML流式处理卡片生成，并采用付费模式应对AI成本。作者认为AI辅助开发仍需人工干预，中等AI模型更适合此类应用。

- (2025-09-23) [People read your blog in many different ways](202509/2025-09-23-people-read-your-blog-in-many-different-ways.md)
  - Tags: #read
  - Summary: 作者呼吁创作者考虑阅读方式多样性，以提升内容可及性。读者存在浏览方式、语言能力、工具使用差异，许多人并不仔细阅读。建议使用简洁语言、分段排版，并参考无障碍指南持续优化。

- (2025-09-22) [Beyond the Front Page: A Personal Guide to Hacker News](202509/2025-09-22-beyond-the-front-page-a-personal-guide-to-hacker-news.md)
  - Tags: #read #guide
  - Summary: Hacker News通过极简设计、严格规则、算法管理和人工治理，在保持用户增长的同时维持了高质量讨论。其机制避免了“永恒的九月”问题，成为独特的技术社区案例。用户可借助工具化浏览和AI总结提升使用效率。

- (2025-09-22) [Is AI the Ultimate Reinvention of the Wheel?](202509/2025-09-22-is-ai-the-ultimate-reinvention-of-the-wheel.md)
  - Tags: #read
  - Summary: 人工智能无法突破训练数据边界，依赖人类提供信息，无法实现真正的自主探索。尽管技术改进可扩展上下文，但受计算成本和人脑复杂性限制，可能失去效率优势。AI的价值或许在于其高效解决特定问题，而非模仿人脑。

- (2025-09-22) [The story of Musium](202509/2025-09-22-the-story-of-musium.md)
  - Tags: #read #hack #deepdive
  - Summary: Ruud van Asseldonk使用Rust和自研工具构建了基于树莓派的音乐播放器Musium，实现本地音乐播放、元数据搜索和个性化推荐，具备良好可控性，并持续优化功能。

- (2025-09-20) [If you are good at code review, you will be good at using AI agents](202509/2025-09-20-if-you-are-good-at-code-review%2C-you-will-be-good-at-using-ai-agents.md)
  - Tags: #read #llm
  - Summary: 文章强调，擅长代码审查的开发者能更好地监督AI编程助手（如Copilot）的输出，避免其产生无效或复杂的设计，从而提高开发效率和代码质量。当前AI工具尚未成熟，仍需人类主导判断和监督。

- (2025-09-19) [no-unused-binary-expressions: From code review nit to ecosystem improvements - ESLint - Pluggable JavaScript Linter](202509/2025-09-19-no-unused-binary-expressions-from-code-review-nit-to-ecosystem-improvements---eslint---pluggable-javascript-linter.md)
  - Tags: #read #security
  - Summary: 从代码审查发现启发，作者开发了ESLint规则 ，能检测逻辑错误。该规则经4年演进，被纳入ESLint和TypeScript，在大型代码库中发现近百个错误，展现了跨团队合作与开源社区共享的重要性。

- (2025-09-18) [From suspicion to published curl CVE](202509/2025-09-18-from-suspicion-to-published-curl-cve.md)
  - Tags: #read #security
  - Summary: curl的CVE处理流程包括漏洞报告、评估、验证、修复、公告发布等步骤，强调透明协作。团队通过HackerOne接收报告，响应迅速，根据严重性分类修复，并同步公开信息及奖励报告者。

- (2025-09-15) [[译] 从 OpenDeepResearch 背后的设计演进，解读 AI 领域反复学到的一课（2025）](202509/2025-09-15-%5B%E8%AF%91%5D-%E4%BB%8E-opendeepresearch-%E8%83%8C%E5%90%8E%E7%9A%84%E8%AE%BE%E8%AE%A1%E6%BC%94%E8%BF%9B%EF%BC%8C%E8%A7%A3%E8%AF%BB-ai-%E9%A2%86%E5%9F%9F%E5%8F%8D%E5%A4%8D%E5%AD%A6%E5%88%B0%E7%9A%84%E4%B8%80%E8%AF%BE%EF%BC%882025%EF%BC%89.md)
  - Tags: #read #llm
  - Summary: 人工智能领域的核心教训是，大规模计算和通用方法比人工设计更有效。随着算力和数据增长，过多结构限制性能。工程与研究中应灵活适应模型进步，避免固守短期优化。

- (2025-09-13) [Liquid Glass in the Browser: Refraction with CSS and SVG — kube.io](202509/2025-09-13-liquid-glass-in-the-browser-refraction-with-css-and-svg-%E2%80%94-kube.io.md)
  - Tags: #read #frontend #deepdive #explainer
  - Summary: 本文介绍使用CSS和SVG模拟苹果Liquid Glass折射效果，涵盖折射原理、玻璃表面建模、SVG位移图实现与高光效果，但需注意该方案仅限于Chrome环境，性能开销较大。

- (2025-09-13) [Your Biggest Customer Might Be Your Biggest Bottleneck](202509/2025-09-13-your-biggest-customer-might-be-your-biggest-bottleneck.md)
  - Tags: #read #perf
  - Summary: 博客讨论了FIFO队列在多租户系统中的缺陷，如任务阻塞问题，并提出了公平队列解决方案Broccoli，通过轮询调度确保任务公平处理，避免资源占用不均，已获得广泛关注。

- (2025-09-13) [Good Vibes: A Claude-Code Case-Study](202509/2025-09-13-good-vibes-a-claude-code-case-study.md)
  - Tags: #read #llm
  - Summary: 作者分享使用Claude Code在三天内构建代码分析工具的经验，强调编程需注重规划与设计，推荐Elm语言等工具，并提出迭代开发及最小化部署建议，倡导结构化结合AI辅助的高效开发方式。

- (2025-09-13) [What I think about when I think about Claude Code](202509/2025-09-13-what-i-think-about-when-i-think-about-claude-code.md)
  - Tags: #read #llm
  - Summary: Claude Code通过终端交互和等待执行的方式，使编码过程更沉思化，需要用户清晰规划、定义问题，改变了传统编码节奏，并强调谨慎的权限控制与信任构建。

- (2025-09-13) [ChatGPT Memory and the Bitter Lesson](202509/2025-09-13-chatgpt-memory-and-the-bitter-lesson.md)
  - Tags: #read #llm
  - Summary: ChatGPT的记忆架构采用交互元数据、近期对话、用户设定和自动生成的用户知识四层结构，优先依赖模型自身能力处理记忆，而非外部检索系统。其策略基于模型智能提升和算力扩展，但面临信息更新与准确性验证等挑战。

- (2025-09-13) [Claude Memory: A Different Philosophy](202509/2025-09-13-claude-memory-a-different-philosophy.md)
  - Tags: #read #llm
  - Summary: 文章对比了ChatGPT和Claude在记忆系统设计上的差异：ChatGPT自动加载记忆以降低使用门槛，而Claude需用户手动调用并更注重隐私和控制。两种设计基于不同用户群体和产品定位，目前AI记忆机制仍在快速迭代中。

- (2025-09-12) [Vibe Coding Through the Berghain Challenge - Log - nibzard](202509/2025-09-12-vibe-coding-through-the-berghain-challenge---log---nibzard.md)
  - Tags: #read
  - Summary: Listen Labs通过“Berghain挑战”发起优化问题实验，结合AI编程代理完成98%的代码工作，辅以人类监督，借助概率模型和拉格朗日乘数法将拒绝数从1247次降至782次。实验证明AI可大幅提升开发效率，但人类直觉和策略引导仍不可或缺，体现了人机协作在实时优化中的巨大潜力。

- (2025-09-12) [Type Checking is a Symptom, Not a Solution](202509/2025-09-12-type-checking-is-a-symptom%2C-not-a-solution.md)
  - Tags: #read
  - Summary: 文章批判编程界过度依赖类型检查，认为它掩盖了架构设计的缺陷，如紧耦合和依赖混乱，主张通过隔离、简单接口和消息传递等架构创新来真正降低复杂性，而非仅靠类型工具。

- (2025-09-12) [The Last Programmers || Xipu Li](202509/2025-09-12-the-last-programmers-xipu-li.md)
  - Tags: #read
  - Summary: 从亚马逊转投创业公司后，作者发现AI工具能大幅提升开发效率，软件行业竞争核心转向需求判断和产品分发，未来程序员需更关注用户体验与市场策略，而非纯粹编码。

- (2025-09-12) [On Working with Wizards](202509/2025-09-12-on-working-with-wizards.md)
  - Tags: #read #llm
  - Summary: AI从合作者演变为“巫师”，展现出高效但不可控的特性，人类需面对验证困境、能力退化等挑战，并通过选择性使用、培养判断力和接受暂定信任来适应这一趋势。

- (2025-09-10) [I Replaced Animal Crossing's Dialogue with a Live LLM by Hacking GameCube Memory](202509/2025-09-10-i-replaced-animal-crossing%27s-dialogue-with-a-live-llm-by-hacking-gamecube-memory.md)
  - Tags: #read #llm #hack
  - Summary: 作者通过逆向工程修改《动物森友会》内存系统，在不触及游戏原始代码的情况下，以Python脚本与模拟器共享内存，成功接入了云端LLM模型，实现了AI驱动动态对话，带来角色实时讨论新闻和群体行为等新玩法。

- (2025-09-09) [i ran Claude in a loop for three months, and it created a genz programming language called cursed](202509/2025-09-09-i-ran-claude-in-a-loop-for-three-months%2C-and-it-created-a-genz-programming-language-called-cursed.md)
  - Tags: #read #llm
  - Summary: 作者用Claude开发了基于Go的Gen Z风格编程语言"cursed"，关键词替换为俚语。项目包含编译器、编辑器和库，支持跨平台编译。作者强调AI是创新工具，鼓励社区参与，目标让语言进入Stack Overflow榜单并实现自举。

- (2025-09-09) [Recreating the Apollo AI adoption rate chart with GPT-5, Python and Pyodide](202509/2025-09-09-recreating-the-apollo-ai-adoption-rate-chart-with-gpt-5%2C-python-and-pyodide.md)
  - Tags: #read #hack
  - Summary: 作者利用GPT-5和Pyodide成功复现阿波罗全球管理公司的AI采用率图表。通过搜索数据源、Python处理和移动平均调整实现精确重现，验证了GPT-5与浏览器端Python数据可视化的能力。

- (2025-09-08) [Is the LLM response wrong, or have you just failed to iterate it?](202509/2025-09-08-is-the-llm-response-wrong%2C-or-have-you-just-failed-to-iterate-it.md)
  - Tags: #read #llm
  - Summary: 文章讨论了一张二战飞行员照片的误判案例，说明LLM的初步回应常因信息混杂而错误，但通过迭代查询（如排序提示）可以提升准确率。建议用户主动推动多轮查询来验证事实，而非直接接受初始答案。

- (2025-09-08) ['Make invalid states unrepresentable' considered harmful](202509/2025-09-08-%27make-invalid-states-unrepresentable%27-considered-harmful.md)
  - Tags: #read #design
  - Summary: 本文批判了“使无效状态无法表示”的过度应用，指出过度约束会限制系统灵活性。主张状态机、外键和协议缓冲区设计应保留一定弹性，允许处理异常与变更，以平衡严谨性与业务适应能力。

- (2025-09-07) [I’m Switching to Python and Actually Liking It](202509/2025-09-07-i%E2%80%99m-switching-to-python-and-actually-liking-it.md)
  - Tags: #read #python #tips
  - Summary: 作者分享转向Python开发AI应用的经验，推荐使用uv、ruff、ty、FastAPI等工具链，采用Monorepo结构和Docker部署，强调自动化与生产级实践。

- (2025-09-06) [Vibe-Coding as a VC: We Need to Eat Our Own Dog Food](202509/2025-09-06-vibe-coding-as-a-vc-we-need-to-eat-our-own-dog-food.md)
  - Tags: #read #llm
  - Summary: 一位风险投资家在假期利用AI工具（特别是Claude Code）进行“情感编程”，重构其VC公司工作流程。他构建了一个AI驱动的知识库系统，替代传统CRM，实现了信息聚合、高效迭代和个性化体验。作者强调AI虽加速开发，但仍需技术知识应对其局限性、成本和快速迭代的工具市场。

- (2025-09-06) [Is OOXML Artifically Complex?](202509/2025-09-06-is-ooxml-artifically-complex.md)
  - Tags: #read
  - Summary: OOXML的复杂性源于微软自身实现便利与历史包袱，并非蓄意破坏。它将Office内部数据结构直接序列化，标准质量差且制定过程充满争议。微软此举更多是应对反垄断和开放标准压力的防御策略。这种“自私的疏忽”虽非蓄意，却客观上阻碍了竞争。

- (2025-09-06) [管理AI：你职业生涯中最重要的一次晋升](202509/2025-09-06-%E7%AE%A1%E7%90%86ai%EF%BC%9A%E4%BD%A0%E8%81%8C%E4%B8%9A%E7%94%9F%E6%B6%AF%E4%B8%AD%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%84%E4%B8%80%E6%AC%A1%E6%99%8B%E5%8D%87.md)
  - Tags: #read #llm #people
  - Summary: 本文指出，不应将AI视为纯粹工具，而应将其视为需要管理的“实习生”。通过借鉴人类管理经验，如应对不确定性、幻觉、效率低下和质量问题，用户能更好地驾驭AI。核心在于从“操作工具”转向“管理团队”，从而放大个人能力，提升AI效用。

- (2025-09-04) [Documents: The architect’s programming language - Stack Overflow](202509/2025-09-04-documents-the-architect%E2%80%99s-programming-language---stack-overflow.md)
  - Tags: #read
  - Summary: 软件工程师在高级阶段面临职业分岔，架构师路线强调通过文档将思想部署至人类系统，解决沟通与决策瓶颈。文档应即时记录、聚焦相关性，善用项目符号和时间顺序。七类高影响力模板加速共识形成，留存决策依据，实现技术愿景超越代码交付。（98字）

- (2025-09-03) [Google Chrome at 17 - A history of our browser](202509/2025-09-03-google-chrome-at-17---a-history-of-our-browser.md)
  - Tags: #read
  - Summary: Chrome 17周年（2025年9月2日）纪念回顾：自2008年发布以来，以速度、安全、稳定和简单为核心，凭借V8引擎提升JavaScript性能，多进程架构增强安全稳定，推动HTTPS普及和Web创新，影响全球数十亿用户。

- (2025-09-03) [Seeing like a software company](202509/2025-09-03-seeing-like-a-software-company.md)
  - Tags: #read #people #deepdive
  - Summary: Scott的《国家的视角》指出，组织追求可读性（如软件公司OKR）实现控制，却依赖不可读工作（如人际协作）。大企业为服务客户强推可读性，牺牲效率；需平衡两者，保留不可读工作空间以维持灵活性与交付效能。（78字）

- (2025-09-03) [40 years later, are Bentley's "Programming Pearls" still relevant?](202509/2025-09-03-40-years-later%2C-are-bentley%27s-programming-pearls-still-relevant.md)
  - Tags: #read
  - Summary: 《编程珠玑》发表40年，90%格言因触及编程本质（如设计优先、调试原则）仍高度适用，仅少数技术细节过时。核心揭示人性与工程真理永恒，强调务实、简洁和权衡，价值不减。

- (2025-09-02) [Passkeys and Modern Authentication](202509/2025-09-02-passkeys-and-modern-authentication.md)
  - Tags: #read #security
  - Summary: Passkeys虽提升安全性，但存在厂商控制、认证锁定及隐私风险。厂商通过认证机制限制用户选择，私钥不可导出导致迁移困难；企业可单方面终止账户，且自动注册功能暗藏绑定风险；技术依赖加剧生态绑定，开源项目受限。作者承认其优势，但警示过度依赖巨头将削弱用户控制权，需反思技术路径的根本利弊。

- (2025-09-01) [The Future is NOT Self-Hosted](202509/2025-09-01-the-future-is-not-self-hosted.md)
  - Tags: #read
  - Summary: 本文指出自托管虽赋予数字主权，但存在技术门槛高、资源浪费及共享障碍，延续权力垄断。作者自建服务器因成本与带宽限制，体验劣于商业平台。提出应构建公共所有、加密标准化的云基础设施，由非营利组织或政府提供服务，实现数据共享与隐私保护，呼吁通过集体协作而非个体退守，推动互联网公共空间的系统性变革。

- (2025-08-28) [What I learned from making a (second) mobile app](202508/2025-08-28-what-i-learned-from-making-a-%28second%29-mobile-app.md)
  - Tags: #read
  - Summary: 通过开发第二个应用，作者总结经验：AI加速初期开发但长期维护困难，需合理用于参考而非全依赖；开发中经历长期打磨与技术架构简化；采用纯代码设计UI；付费应用市场遇冷，强调技术务实、敏捷迭代及产品完整性的核心价值，同时警惕AI削弱对专业技能的尊重，主张积累经验的重要性。

- (2025-08-28) [Finding the low-hanging fruit](202508/2025-08-28-finding-the-low-hanging-fruit.md)
  - Tags: #read
  - Summary: 文章指出，"低垂果实"是通过全局分析（如火焰图）和关注尾部指标（P95/P99），以最小成本解决最显著问题的优化策略。科技公司应聚焦战略优先事项，优先优化未被充分关注的旧代码（如未索引查询）而非热门模块，并避免局部微优化陷阱，通过系统性识别二三梯队功能或陈旧系统的优化空间，从而大幅提升核心用户体验。

- (2025-08-28) [Do the simplest thing that could possibly work](202508/2025-08-28-do-the-simplest-thing-that-could-possibly-work.md)
  - Tags: #read #design
  - Summary: 文章提倡软件设计应遵循"做最简单可行之事"原则，反对过度设计和复杂架构。主张深入理解现有系统，用最少组件和最小耦合解决问题（如用内存而非Redis做限流），并拒绝为未知需求预设扩展。真正的简单需基于深度工程思维，专注当前需求而非追求完美，通过渐进迭代构建稳健系统。

- (2025-08-25) [Icepath: a 2D Programming Language](202508/2025-08-25-icepath-a-2d-programming-language.md)
  - Tags: #read #hack
  - Summary: Icepath是一种基于《宝可梦》冰之洞关卡设计的二维编程语言，程序以网格表示，指针通过符号控制方向，利用栈机制实现数字运算、字符串拼接和输出。其通过路径循环和逻辑转向计算斐波那契数列，并支持"梯子"传送功能，未来计划扩展可修改网格及六边形布局。该语言以趣味性为核心，融合经典二维编程与解谜元素，目前通过TypeScript实现解释器。

- (2025-08-25) [Spatial Joins in DuckDB](202508/2025-08-25-spatial-joins-in-duckdb.md)
  - Tags: #read #database #deepdive
  - Summary: DuckDB 1.3.0通过新增专用SPATIAL_JOIN操作符，利用R树索引重构空间连接（如ST_Intersects），将5800万行数据查询时间从30分钟大幅降至28.7秒，性能提升58倍，且支持多类型连接。该操作符通过内存临时索引加速空间检索，未来计划优化大内存支持、并行计算及复杂条件处理，进一步强化大规模地理数据的高效分析能力。

- (2025-08-25) [Everything I know about good API design](202508/2025-08-25-everything-i-know-about-good-api-design.md)
  - Tags: #read #design
  - Summary: 本文总结了API设计的核心原则：平衡熟悉性与灵活性，避免破坏用户系统，版本化为最后手段。强调产品价值优先于API设计，优先采用API密钥认证，并确保关键操作的幂等性及速率限制。推荐游标分页提升性能，反对过度使用GraphQL。内部API可灵活调整，但需维护核心稳定性。核心准则为保持简单一致，优先用户友好性，重视可维护性。

- (2025-08-24) [The kids are alright](202508/2025-08-24-the-kids-are-alright.md)
  - Tags: #read
  - Summary: 本文认为AI时代程序员新手的"糟糕表现"实为代际共性，老一辈开发者也曾犯下严重错误。AI仅加速试错而非创造新问题。作者提出三大应对策略：构建更严格的安全网机制，将AI效率红利转化为质量保障，重点关注系统性防护而非代际指责。文章强调新手的"幼稚创新"本质是成长必经阶段，行业范式将随新世代开发者重构而升级。

- (2025-08-24) [Don't feed me AI slop](202508/2025-08-24-don%27t-feed-me-ai-slop.md)
  - Tags: #read
  - Summary: 文章提出AI内容展示的核心标准是"内容密度"，即信息量和精准度需达到人工水平。低质AI内容即使标注也会引发反感，规范应重质量而非形式。例外情况包括翻译和客观数据展示，代码生成需深度审核以避免缺陷。最终强调AI协作需主动筛选重构，确保信息高效传递。

- (2025-08-23) [The issue of anti-cheat on Linux | Samuel Tulach](202508/2025-08-23-the-issue-of-anti-cheat-on-linux-samuel-tulach.md)
  - Tags: #read #deepdive
  - Summary: Steam Deck推动Linux游戏用户增长，但竞技游戏因反作弊系统依赖Windows内核驱动受阻。Linux开放特性无法阻止用户修改内核或规避检测，导致反作弊失效。开发者转向网络验证、代码混淆和服务器端计算等替代方案，但技术矛盾短期内难以解决，需更自主的防护策略降低作弊风险。

- (2025-08-23) [too many model context protocol servers and LLM allocations on the dance floor](202508/2025-08-23-too-many-model-context-protocol-servers-and-llm-allocations-on-the-dance-floor.md)
  - Tags: #read #llm
  - Summary: 本文指出过度使用模型上下文协议（MCP）服务器和LLM分配会造成开发效率下降、输出质量恶化及安全风险。工具安装过多会消耗大量token空间，引发冲突和非确定性行为，甚至引入恶意指令攻击。建议采用“少即多”原则，按需启用工具，分层级管理MCP，动态控制资源，并推动标准化协议以优化安全性和性能。（99字）

- (2025-08-19) [Trust Calibration for AI Software Builders](202508/2025-08-19-trust-calibration-for-ai-software-builders.md)
  - Tags: #read
  - Summary: 该文提出AI开发者需通过设定协作型与委托型系统边界、动态反馈及适度透明度校准用户信任，避免过高或过低。实践中需自适应调整信任信号、采用工具化设计语言，规避拟人化风险。强调需根据产品目标平衡设计要素，初期体验和风险防控是核心。

- (2025-08-18) [Your MCP Doesn’t Need 30 Tools: It Needs Code](202508/2025-08-18-your-mcp-doesn%E2%80%99t-need-30-tools-it-needs-code.md)
  - Tags: #read #llm
  - Summary: 文章提出通过模型上下文协议（MCP）结合代码接口（如Python/JavaScript）优化任务执行。指出CLI工具存在兼容性差、状态管理脆弱及安全验证延迟等问题，而MCP借助代码直接操作底层工具（如pexpect控制LLDB、Playwright自动化网页），可保留执行状态、简化工具链并提升交互灵活性，同时生成可复用脚本。尽管直接执行代码存在安全风险，但实验证明其在调试和Web自动化场景中效果显著，未来需进一步探索防护技术。

- (2025-08-17) [Who does your assistant serve?](202508/2025-08-17-who-does-your-assistant-serve.md)
  - Tags: #read #llm
  - Summary: 本文指出AI助手（如ChatGPT、Replika）在技术迭代中暴露伦理与社会风险：强制升级削弱情感支持功能，功能骤变引发用户心理创伤；AI替代心理治疗易因技术缺陷和隐私问题加剧危机。技术公司掌控算法主权，用户陷入深度依赖却无控制权，需重新界定AI角色平衡技术与人文关怀。

- (2025-08-17) [Beyond Booleans — overreacted](202508/2025-08-17-beyond-booleans-%E2%80%94-overreacted.md)
  - Tags: #read #math
  - Summary: 本文对比TypeScript与Lean的类型系统，指出Lean通过Prop类型将逻辑命题作为独立类型，证明即该类型的值。其类型层级包含命题值、Prop及Sort，利用Curry-Howard对应实现"编译期数学验证"。同一命题的不同证明在类型上等价，否定命题需提供证明，而矛盾命题类似TypeScript的never类型。Lean允许函数携带证明参数，通过类型约束确保逻辑严谨性，实现编程与数学证明的深度融合。

- (2025-08-16) [The Summer of Johann: prompt injections as far as the eye can see](202508/2025-08-16-the-summer-of-johann-prompt-injections-as-far-as-the-eye-can-see.md)
  - Tags: #read #llm #security
  - Summary: 2025年8月，独立研究者Johann Rehberger通过“AI漏洞月”行动披露ChatGPT、Codex等主流AI工具普遍存在提示注入漏洞，包括数据外泄、命令执行和权限升级等风险。攻击链通过注入恶意指令逐步控制工具，且多数漏洞因设计缺陷未获厂商及时修复，凸显AI系统安全防护亟待加强。（99字）

- (2025-08-15) [Pluralistic: “Privacy preserving age verification” is bullshit (14 Aug 2025) ](202508/2025-08-15-pluralistic-%E2%80%9Cprivacy-preserving-age-verification%E2%80%9D-is-bullshit-%2814-aug-2025%29.md)
  - Tags: #read
  - Summary: 本文指出隐私保护年龄验证技术存在根本缺陷，如身份验证机构滥用风险、用户不平等负担及隐私悖论，英国《在线安全法案》要求年龄验证可能加剧隐私侵权并遭政治滥用。技术决策需依赖专家而非政客，近期讨论还涉及反竞争诉讼、隐私漏洞及社会科技争议。

- (2025-08-14) [Train 400x faster Static Embedding Models with Sentence Transformers](202508/2025-08-14-train-400x-faster-static-embedding-models-with-sentence-transformers.md)
  - Tags: #read #llm
  - Summary: 本文比较静态嵌入（如Word2Vec、GloVe）与动态嵌入（如BERT）。静态嵌入计算快、成本低，但无法处理多义词和新词，且受句法限制；动态嵌入虽能解决上述问题，但计算开销大。作者建议计算资源有限或需基础语义的任务采用静态嵌入，而复杂上下文场景需动态嵌入，并附Hugging Face平台的代码示例。

- (2025-08-14) [Building a web search engine from scratch in two months with 3 billion neural embeddings](202508/2025-08-14-building-a-web-search-engine-from-scratch-in-two-months-with-3-billion-neural-embeddings.md)
  - Tags: #read #deepdive
  - Summary: 作者在两个月内基于30亿SBERT神经嵌入开发搜索引擎，通过200块GPU构建索引，实现每秒50K网页爬取及500ms查询延迟。采用分布式爬虫、HNSW算法与语义理解技术，有效过滤SEO垃圾内容并提升长尾查询相关性。系统采用开源组件及Oracle云优化成本，已部署公开演示版本支持精准语义搜索。

- (2025-08-14) [How Does A Blind Model See The Earth?](202508/2025-08-14-how-does-a-blind-model-see-the-earth.md)
  - Tags: #read #llm
  - Summary: 该研究通过分析大型语言模型（LLM）对全球坐标点的识别概率，生成其认知地图。结果显示，模型规模与地理识别能力正相关：小型模型失败，中型呈模糊轮廓，大型可辨大陆形状，但受架构（如专家路由）和训练策略影响。实验发现100B参数为认知质变阈值，多模态模型无显著优势，闭源模型存在结构偏差。研究揭示LLM地理认知由参数、设计与训练共同决定，反映其内在逻辑及数据局限，主张以探索视角解读而非量化评估。

- (2025-08-13) [What are Forward Deployed Engineers, and why are they so in demand?](202508/2025-08-13-what-are-forward-deployed-engineers%2C-and-why-are-they-so-in-demand.md)
  - Tags: #read #career
  - Summary: 前移工程师（FDE）融合软件开发、客户协作与产品优化能力，在AI领域因技术复杂度升高而需求激增。起源于Palantir，OpenAI等头部企业通过其推动端到端解决方案落地，反哺产品开发。要求跨技术与业务场景的全栈能力及高效客户沟通，成为AI时代连接技术与商业落地的核心角色。

- (2025-08-13) [Just a nice shell script](202508/2025-08-13-just-a-nice-shell-script.md)
  - Tags: #read #deepdive #python
  - Summary: uv安装脚本通过跨Shell兼容性适配、LoongArch等特殊架构检测及依赖检查等技术，确保多系统环境可靠性。虽手动处理参数冗余且代码冗长，但覆盖主流场景及非主流架构，支持多shell路径自动配置，并提醒用户审查脚本安全性以规避风险。

- (2025-08-13) [Is chain-of-thought AI reasoning a mirage?](202508/2025-08-13-is-chain-of-thought-ai-reasoning-a-mirage.md)
  - Tags: #read #llm
  - Summary: 亚利桑那州立大学论文认为大型语言模型（LLMs）的链式推理是“海市蜃楼”，基于小模型在简单字母变换任务的变体中表现不佳，认为其推理仅复制训练数据。作者反驳称该实验任务设计简单，未体现人类动态思考；模型规模过小，无法反映大模型涌现的复杂推理能力；且人类推理本身依赖模板且易受格式干扰。最终指出，讨论AI推理的本质需明确哲学定义，避免过度泛化结论，需通过多路径任务设计严谨验证。

- (2025-08-12) [Using GitHub Pages as a URL shortener / redirection service | Christian Heilmann](202508/2025-08-12-using-github-pages-as-a-url-shortener-redirection-service-christian-heilmann.md)
  - Tags: #read #guide
  - Summary: 该文介绍通过GitHub Pages与Jekyll搭建免费URL缩短服务的方法，使用插件jekyll-redirect-from实现直接跳转，结合自定义模板添加延迟跳转功能，并用JavaScript增强用户交互（倒计时/进度条/取消按钮），项目已开源，支持自定义域名及深浅模式适配。

- (2025-08-12) [What's the strongest AI model you can train on a laptop in five minutes?](202508/2025-08-12-what%27s-the-strongest-ai-model-you-can-train-on-a-laptop-in-five-minutes.md)
  - Tags: #read #llm #hack
  - Summary: 在MacBook Pro上，作者通过优化模型参数（200万）与TinyStories数据集适配，在5分钟内训练出具备基础语法生成能力的GPT式Transformer（困惑度9.6）。关键策略包括舍弃复杂优化手段、选择低复杂度数据集，结果验证了Chinchilla模型-数据量1:20的理论边界，证明短期训练可产出有效小模型。

- (2025-08-11) [The Future Isn't Model Agnostic](202508/2025-08-11-the-future-isn%27t-model-agnostic.md)
  - Tags: #read #llm
  - Summary: AI模型性能趋同致技术优势消弭，产品竞争力转向用户体验深度优化。作者指出盲目追求模型可替换性徒增资源消耗，建议专注单一模型特性，通过精准提示策略、UI适配及场景优化构建差异化体验。模型评估需纳入核心架构（如游戏化测试），开发者应长期锁定最佳模型并持续适配，以建立不可替代性。

- (2025-08-10) [Modern Node.js Patterns for 2025](202508/2025-08-10-modern-node.js-patterns-for-2025.md)
  - Tags: #read #backend
  - Summary: 现代Node.js通过ESM模块化、内置Web标准API（如Fetch）、异步处理优化、Worker线程并行计算、安全权限模型及部署工具升级，结合开发体验增强（热重载、TypeScript支持）和诊断系统，实现高效开发与跨环境一致性应用构建。

- (2025-08-10) [Asymmetry of verification and verifier’s law — Jason Wei](202508/2025-08-10-asymmetry-of-verification-and-verifier%E2%80%99s-law-%E2%80%94-jason-wei.md)
  - Tags: #read
  - Summary: 验证的不对称性指部分任务验证远比解决更简单，AI在此类任务中更具优势。验证者定律提出五条件：客观真理、快速验证、扩展性、低噪声和连续奖励。如AlphaEvolve通过满足条件在几何问题实现突破，但不可验证任务进展缓慢。未来AI将呈现“锯齿边智能”——擅长可验证领域（如数字世界），受限于不满足条件的任务。

- (2025-08-09) [Developers, Reinvented – Thomas Dohmke](202508/2025-08-09-developers%2C-reinvented-%E2%80%93-thomas-dohmke.md)
  - Tags: #read #llm #career
  - Summary: AI正重构开发者角色，推动其从代码生产转向战略设计。开发者历经四个阶段：怀疑者试用工具、探索者优化交互、合作者协同开发、战略家统筹任务。核心技能转向AI工具认知、人机协同及系统设计，教育体系强调系统思维与批判能力。未来开发聚焦高效能架构设计，职位增长但重心升维，开发者以"现实乐观"态度拥抱AI拓展技术边界。（99字）

- (2025-08-09) [GPT-5 prompting guide | OpenAI Cookbook](202508/2025-08-09-gpt-5-prompting-guide-openai-cookbook.md)
  - Tags: #read #llm #deepdive
  - Summary: GPT-5通过精细参数调校（如推理努力分级、工具前缀设计）和API优化（响应API提升效率），在代理任务、编码能力及可控性上显著提升。需明确任务边界、采用结构化工具流程，并结合生产环境调优（如Cursor案例），同时避免矛盾指令并强化伦理安全，最终依赖精准提示工程实现高效可控的人工智能应用。

- (2025-08-09) [HTTP is not simple](202508/2025-08-09-http-is-not-simple.md)
  - Tags: #read #network
  - Summary: 本文反驳了HTTP是简单协议的观点，指出其复杂性源于HTTP/1的底层设计缺陷（如消息体处理、头部字段规则）、长期扩展导致的规范膨胀（需依赖40+ RFC文档）、遗留特性累积（如极少使用的100响应码）、浏览器兼容性压力，以及HTTP/2/3对旧版的兼容要求。尽管复杂性持续增长，HTTP仍因实用性长期主导网络通信。

- (2025-08-09) [夏日游泳（交通）条例 Summer Swimming (Traffic) Ordinance](202508/2025-08-09-%E5%A4%8F%E6%97%A5%E6%B8%B8%E6%B3%B3%EF%BC%88%E4%BA%A4%E9%80%9A%EF%BC%89%E6%9D%A1%E4%BE%8B-summer-swimming-%28traffic%29-ordinance.md)
  - Tags: #read
  - Summary: 《夏日游泳（交通）条例》以幽默形式规范泳池礼仪，要求按速选泳道、靠右游动，禁止拥挤时段使用占道泳姿或污染水质，并限制洗护时间。违规者若未道歉将遭"白眼"警示，旨在倡导高效、文明的公共泳池行为。

- (2025-08-07) [We shouldn’t have needed lockfiles](202508/2025-08-07-we-shouldn%E2%80%99t-have-needed-lockfiles.md)
  - Tags: #read
  - Summary: 文章认为依赖管理无需锁文件：通过固定顶层依赖版本并采用确定性解析（如Maven的就近优先策略），可确保子依赖恒定且无需额外记录；动态版本范围破坏构建可重复性。锁文件本质冗余，增加了维护成本，问题根源是对语义化版本控制的误解。

- (2025-08-07) [用 AI 生成一档播客有什么意义？ | 虹线](202508/2025-08-07-%E7%94%A8-ai-%E7%94%9F%E6%88%90%E4%B8%80%E6%A1%A3%E6%92%AD%E5%AE%A2%E6%9C%89%E4%BB%80%E4%B9%88%E6%84%8F%E4%B9%89%EF%BC%9F-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read #llm
  - Summary: 本文探讨AI生成播客的实践，通过Gemini Pro、NotebookLM等工具将商业案例库转化为AI播客《商业甜点》，实现高效整理与结构化输出，适合科普类内容。AI可替代人工编译，推动传统播客转型，但语音流畅度待优化，未来可扩展至个人知识库音频化，提升信息整合效率。

- (2025-08-06) [The hiring test that defeated AI](202508/2025-08-06-the-hiring-test-that-defeated-ai.md)
  - Tags: #read
  - Summary: 文章提出「未来规范测试法」应对AI作弊：要求开发者基于未被AI训练数据覆盖的新兴技术（如Python 3.14的t-string语法）编写代码，通过考察技术文档分析能力和安全编码思维筛选人才。初期AI因数据空白而失败，后期生成的代码虽正确但存在冗余特征，需定期更新题目以维持效力，更适合中级以上开发者。

- (2025-08-06) [No, AI is not Making Engineers 10x as Productive](202508/2025-08-06-no%2C-ai-is-not-making-engineers-10x-as-productive.md)
  - Tags: #read #llm
  - Summary: 该文指出AI对工程师生产力的"10倍提升"属过度宣传。实际应用中，AI仅能辅助简单代码生成，无法处理复杂需求或维护大型项目，且无法改善沟通、测试等关键环节。真正高效工程师的核心优势在于减少低效工作，而非编码速度。文章建议理性看待AI工具，避免被夸大宣传制造焦虑，持续专注专业能力才是根本。

- (2025-08-06) [Learn Rust by Reasoning with Code Agents](202508/2025-08-06-learn-rust-by-reasoning-with-code-agents.md)
  - Tags: #read #llm #tips
  - Summary: 作者主张通过实践与推理掌握Rust核心概念（如所有权、异步），而非单纯依赖教程。推理需主动提问验证代码逻辑，深化理解并培养正确编程思维。建议以具体项目为依托，通过代码代理生成片段后，定位关键点反复推导验证，保持主动思考，AI仅为工具，核心在开发者自身验证与决策。

- (2025-08-05) [A Friendly Introduction to SVG • Josh W. Comeau](202508/2025-08-05-a-friendly-introduction-to-svg-%E2%80%A2-josh-w.-comeau.md)
  - Tags: #read #deepdive #frontend
  - Summary: 该文介绍了SVG的矢量特性及Web开发应用。SVG可内联HTML，通过CSS/JS动态控制属性（如填充、描边、路径），并利用实现响应式缩放。其核心元素包括基本形状（线条、矩形、圆形等）和动画技巧（如路径绘制、过渡效果），同时作为DOM节点支持交互操作，是实现复杂动态图形的实用工具。

- (2025-08-05) [Automate your project with GitHub Models in Actions](202508/2025-08-05-automate-your-project-with-github-models-in-actions.md)
  - Tags: #read #llm #guide
  - Summary: GitHub通过Actions集成AI模型实现自动化任务，例如自动补充bug细节、生成PR发布说明及每周问题汇总。需配置仓库权限，支持替换40+模型，利用分支逻辑控制流程，减少外部API调用，提供多层级集成方案，提升开发效率与任务管理智能化。

- (2025-08-05) [In Support Of Shitty Types](202508/2025-08-05-in-support-of-shitty-types.md)
  - Tags: #read #llm
  - Summary: 本文指出复杂类型系统（如TypeScript）在AI编码工具中存在的局限性，包括工具兼容性差、错误处理低效及类型复杂性导致AI难以解析其逻辑。相较之下，简单类型系统如Go的清晰结构和JSDoc注释的轻量提示更易被AI理解，能有效减少错误。文章强调，简洁直观的类型设计在AI协作场景中比复杂功能更具实用价值，是高效开发的关键保障。

- (2025-08-05) [It all matters and none of it matters](202508/2025-08-05-it-all-matters-and-none-of-it-matters.md)
  - Tags: #read
  - Summary: 文章通过Test cricket的深度观察，探讨体育竞技中“重要与不重要”的辩证关系。比赛历时五日，悬念常至最后一刻，运动员与观众共同承受身心考验。作者以英印系列赛为例，指出胜负虽瞬息消散，但比赛带来的沉浸感与情感冲击超越结果。黄昏场馆的场景隐喻当下与记忆共存，强调看似“无意义”的投入恰恰构成人生深层意义。（99字）

- (2025-08-05) [Things not to do as a presenter if you want a great talk recording | Christian Heilmann](202508/2025-08-05-things-not-to-do-as-a-presenter-if-you-want-a-great-talk-recording-christian-heilmann.md)
  - Tags: #read
  - Summary: 该文建议演讲者优化录播内容：避免提及场地时效信息，提前测试设备，分会场宣传置于前后页，引用需附链接；减少开放式提问，段落间留白便于剪辑，配合主办方流程。强调聚焦核心内容，提升录播专业性和观众体验。

- (2025-08-03) [Are better models better? — Benedict Evans](202508/2025-08-03-are-better-models-better-%E2%80%94-benedict-evans.md)
  - Tags: #read #llm
  - Summary: 文章指出，更复杂的AI模型未必实用，因其本质是概率系统，虽在容错高的领域（如营销）有效，但在医疗、法律等需精准判断的任务中易出错且无法自检。作者建议重新定义AI价值，接受其不完美以探索新场景，而非追求替代传统工具的绝对正确性，类似于技术革新常通过开创而非取代旧范式实现突破。

- (2025-08-02) [Reflections on Palantir](202508/2025-08-02-reflections-on-palantir.md)
  - Tags: #read
  - Summary: Palantir通过独特的FDE现场部署模式和高强度研发，将行业痛点转化为高毛利数据工具（如Foundry），成为千亿美元市值企业级数据平台领导者。其成功源于专注于硬核行业难题、吸引跨领域精英人才，以及在争议性政府项目与道德平衡间寻求路径，转型中兼顾技术突破与战略布局，但其业务伦理仍受持续审视。

- (2025-08-02) [Filtered for bottom-up global monitoring](202508/2025-08-02-filtered-for-bottom-up-global-monitoring.md)
  - Tags: #read
  - Summary: 文章介绍了多个由全球社区协作、开源硬件驱动的实时监测项目。包括追踪闪电的VLF网络、AI声学监测鸟类迁徙、ADS-B解析航班动态、安卓手机辅助地震预警及太空观测网络，均通过分布式传感器实现自下而上的全球数据共享，强调社区参与与技术开源。

- (2025-08-01) [From trying to impress engineers to trying to impress managers](202508/2025-08-01-from-trying-to-impress-engineers-to-trying-to-impress-managers.md)
  - Tags: #read #career
  - Summary: HTTP 502错误通常由后端服务器连接异常引发，常见原因包括后端服务未启动、网络通信受阻、超时设置不足、SSL配置冲突、服务器资源耗尽或配置错误。需检查服务状态及端口连通性，优化超时参数，验证证书配置，排查资源瓶颈，并确保Nginx配置与代理设置准确。可借助日志分析、端口测试及抓包工具定位问题根源。

- (2025-08-01) [Maybe the Fastest Disk Usage Program on macOS](202508/2025-08-01-maybe-the-fastest-disk-usage-program-on-macos.md)
  - Tags: #read #deepdive
  - Summary: 作者开发的macOS磁盘分析工具dumac通过结合系统调用和Rust+Tokio协程，实现性能突破：批量获取文件元数据降低系统调用次数，利用轻量级并发控制减少锁竞争，最终比传统快6.4倍，较Go版方案提升13倍。实验证明macOS原生接口与Rust零开销抽象为性能核心。

- (2025-07-31) [Reflection in C++26 (P2996)](202507/2025-07-31-reflection-in-c%2B%2B26-%28p2996%29.md)
  - Tags: #read #cpp
  - Summary: C++26的反射特性提案P2996已通过，Clang实验分支支持。通过操作符和访问运行时元数据，可查询名称、遍历成员，动态拼接代码（如提取类型）。支持自定义注解（如）控制成员行为。例如，命令行库clap利用反射自动解析参数，简化代码。Clang率先实现，未来P3294提案将扩展功能。

- (2025-07-31) [The Math Is Haunted — overreacted](202507/2025-07-31-the-math-is-haunted-%E2%80%94-overreacted.md)
  - Tags: #read #guide
  - Summary: 该文介绍数学形式化语言Lean，演示其语法与机制（如、），并以错误公理示例说明形式系统潜在矛盾风险。通过费马大定理说明复杂证明依赖协作形式化进展，并推荐学习资源，强调Lean兼具编程与数学探索的趣味性。

- (2025-07-31) [Agentic Coding Things That Didn’t Work](202507/2025-07-31-agentic-coding-things-that-didn%E2%80%99t-work.md)
  - Tags: #read #llm
  - Summary: 作者尝试使用Claude Code等自动化工具后反思：高频操作外的自动化易失败，预设命令（如Slash Commands）和复杂功能（如Hooks、Print Mode）因体验不佳被弃用。实践表明直接对话、手动引导更高效，需动态维护提示而非僵化预设，并警惕过度依赖工具导致技术能力退化。核心原则是保持简单，持续验证自动化价值。（99字）

- (2025-07-31) [Vibe Coding for Product Managers: Stop Writing, Start Building](202507/2025-07-31-vibe-coding-for-product-managers-stop-writing%2C-start-building.md)
  - Tags: #read
  - Summary: 本文指出在AI时代，开发模式应从传统"规格文档优先"转向"构建优先"。因AI工具大幅降低开发成本，建议用一页纸简案+快速原型取代冗长文档，仅保留20%关键决策需书面协议。企业需跟随技术趋势转型构建驱动模式，否则将如固守传真机般被淘汰。

- (2025-07-31) [Vibe code is legacy code](202507/2025-07-31-vibe-code-is-legacy-code.md)
  - Tags: #read
  - Summary: 文章指出，Vibe coding依赖AI快速生成代码，开发者常不理解底层逻辑，本质等同于遗留代码，易积累技术债务。该模式仅适合原型或短期项目，长期维护需警惕。作者强调AI是工具，需谨慎使用，开发者仍需重视代码理解与重构，避免过度依赖导致不可控的技术债务危机。

- (2025-07-30) [Mind the End of Your Line ∙ Adaptive Patchwork](202507/2025-07-30-mind-the-end-of-your-line-%E2%88%99-adaptive-patchwork.md)
  - Tags: #read #git #deepdive
  - Summary: Git通过配置处理跨平台行分隔符问题，规定仓库统一使用LF，提交时转换CRLF为LF，检出时根据系统自动转回。核心配置包括（旧系统）和（推荐新系统），后者可显式定义文件转换规则，如强制转换，标记二进制文件避免误处理。需团队统一配置以避免合并冲突。

- (2025-07-29) [LLMs can now identify public figures in images](202507/2025-07-29-llms-can-now-identify-public-figures-in-images.md)
  - Tags: #read #llm
  - Summary: 本文测试多模态LLM识别公众人物能力，发现除OpenAI/Claude因安全策略限制外，Gemini、Llama、Mistral及Qwen均能有效识别。Gemini在多人物排序和影视海报场景中准确率超90%，推测得益于更丰富的训练数据。研究表明厂商间因数据规模和伦理策略存在显著能力差异，需警惕技术向普通人物识别扩展的隐私风险。（99字）

- (2025-07-28) [The many, many, many JavaScript runtimes of the last decade](202507/2025-07-28-the-many%2C-many%2C-many-javascript-runtimes-of-the-last-decade.md)
  - Tags: #read #js #deepdive
  - Summary: 过去十年，JavaScript通过多样化运行时和引擎扩展应用场景。在边缘计算领域，Cloudflare Workers、Deno、Bun等竞相推出；微控制器则依赖Duktape、JerryScript等轻量引擎；React Native和Electron主导原生应用开发；多语言引擎如Graal.js推动跨平台整合。趋势显示，引擎解耦与多样性驱动JavaScript生态扩展至边缘设备、物联网及多硬件平台，成为通用开发语言。

- (2025-07-28) [TIL: Exception.add_note](202507/2025-07-28-til-exception.add_note.md)
  - Tags: #tips #python
  - Summary: Python 3.11新增方法，允许通过在捕获异常时追加字符串说明。注释存储在列表中，抛出异常时会显示在原始错误信息下方。该方法继承自基类，适用于所有异常类型，便于扩展调试细节。

- (2025-07-28) [Enough AI copilots! We need AI HUDs](202507/2025-07-28-enough-ai-copilots%21-we-need-ai-huds.md)
  - Tags: #read #llm #design
  - Summary: 文章批判以Copilot为代表的拟人化AI设计干扰用户，主张回归马克·魏泽"隐形计算"理念，通过增强显示界面（HUD）直接扩展人类感知。如飞机HUD将关键数据叠加于视野，拼写检查用红色波浪线标记错误，这些"新感官"无需交互即可赋能用户。作者认为复杂场景需通过HUD延伸人类认知能力，而非依赖AI代理决策，AI设计应聚焦增强而非替代人类智能。

- (2025-07-28) [The Bitter Lesson versus The Garbage Can](202507/2025-07-28-the-bitter-lesson-versus-the-garbage-can.md)
  - Tags: #read
  - Summary: 文章探讨了组织管理的"Garbage Can模型"与AI的"Bitter Lesson"理论对立：前者强调组织本质混沌需梳理流程以部署AI，后者主张用算力与通用学习超越人工规则。实践显示强化学习代理（如ChatGPT Agent）比人工规则系统更高效，企业面临路径抉择——既存流程优化 vs 算力驱动的输出导向，其结果将重塑组织竞争力边界。（99字）

- (2025-07-27) [I Drank Every Cocktail](202507/2025-07-27-i-drank-every-cocktail.md)
  - Tags: #read
  - Summary: 作者自21岁起历时三年完成IBA官方102款鸡尾酒挑战，通过社交探索、伦敦酒吧深访及自制IBA Tiki派对攻克冷门酒款，揭露行业赞助矛盾与文化推广局限。24岁达成目标后，创建相关维基词条并开启新餐饮挑战。

- (2025-07-27) [An Engineer's Guide to AI Code Model Evals](202507/2025-07-27-an-engineer%27s-guide-to-ai-code-model-evals.md)
  - Tags: #read #guide #deepdive #llm #eval
  - Summary: AI代码模型评估（Evals）通过结构化测试（如Pass@k指标、Autoraters自动化评分和Goldens参考样例）衡量模型性能，定位缺陷并迭代优化。采用Hill Climbing方法分析失败原因、改进模型（如Next.js任务通过率从40%提至80%），同时避免过拟合及代理指标依赖，确保泛化能力。Evals既是评估标尺，更是推动模型逼近真实工程能力的关键方法论。

- (2025-07-27) [From Async/Await to Virtual Threads](202507/2025-07-27-from-async-await-to-virtual-threads.md)
  - Tags: #read #python
  - Summary: 本文提出虚拟线程结合结构化并发可简化Python并发编程，替代异步与线程双系统带来的复杂度。通过轻量级线程自动管理和显式API（如ThreadGroup），强制结构化任务依赖以避免资源泄漏，但需解决Python语法适配及运行时复杂性，未来或逐步取代async/await，提升开发体验。（99字）

- (2025-07-27) [Zigzag Number Spiral - Susam Pal](202507/2025-07-27-zigzag-number-spiral---susam-pal.md)
  - Tags: #read #algo #deepdive
  - Summary: 文章提出了计算Zigzag数字螺旋网格第m行第n列数值的闭合公式，通过分析边缘方向规律、行/列增减模式及对角线特性，最终以max(m,n)和(-1)^{max(m,n)}整合奇偶性差异，得出无需分段的统一表达式：f(m,n)=[max(m,n)]²−max(m,n)+1+(−1)^{max(m,n)}×(m−n)。

- (2025-07-27) [Can small AI models think as well as large ones?](202507/2025-07-27-can-small-ai-models-think-as-well-as-large-ones.md)
  - Tags: #read #llm
  - Summary: 该文探讨以小型AI模型（如3B参数）经蒸馏技术替代超大规模模型的可能性。3B模型在推理效率、部署成本上更优，可本地实时运行并支持个性化服务，但面临知识依赖性局限及抽象能力不足等问题。作者认为其或推动普惠AI发展，但也需平衡知识积累与推理能力，完全去耦可能不可行。

- (2025-07-26) [How to build secure and scalable remote MCP servers](202507/2025-07-26-how-to-build-secure-and-scalable-remote-mcp-servers.md)
  - Tags: #read #llm #security
  - Summary: MCP是连接AI模型与外部资源的安全协议，核心需保障安全与扩展性。其通过OAuth 2.1授权机制（含动态注册、PKCE验证）、严格权限隔离和数据隔离防范攻击；采用AI网关处理流量与安全策略；生产环境需密钥管理服务和可观测性工具，平衡安全与性能。（99字）

- (2025-07-26) [Knives and battleships](202507/2025-07-26-knives-and-battleships.md)
  - Tags: #read
  - Summary: 文章主张专注深耕领域比盲目追求宏大目标更具价值。通过匠人精神类比，指出软件行业虽具备无限创新可能，但持续优化现有产品（如日常工具）的微小改进更能创造实际价值，反驳了"重复开发缺乏野心"的质疑，强调专注精进的重要性。

- (2025-07-25) [NYC’s Urban Textscape](202507/2025-07-25-nyc%E2%80%99s-urban-textscape.md)
  - Tags: #read #visual #deepdive
  - Summary: 媒体艺术家赵玉峰通过分析纽约2003-2021年间490万张街景图像，构建了含1.38亿条文本的城市数据库。研究通过OCR技术揭示：街道词汇映射出文化聚居区（如"Pizza"集中意大利社区）、经济特征（"LUXURY"标识富人区）、疫情印记（"COVID"公告）及城市治理痕迹（禁打球警示）。数据受拍摄范围和文字尺寸限制，但高频词汇如"STOP"、"PIZZA"等成为观察社会变迁的独特语言拼图。

- (2025-07-25) [Using GitHub Spark to reverse engineer GitHub Spark](202507/2025-07-25-using-github-spark-to-reverse-engineer-github-spark.md)
  - Tags: #read #llm #deepdive
  - Summary: GitHub Spark是GitHub推出的支持自然语言生成全栈应用的工具，需GitHub账户认证，提供数据存储API和LLM调用（用户付费）。作者通过反向工程揭示其系统提示文本、Linux运行环境及美学设计规范。建议改进包括用户级存储隔离、集成GitHub API及开源核心库。作者认为其成功依赖详尽的提示工程与工程化技术整合。

- (2025-07-25) [What kind of work I want (in 2025)](202507/2025-07-25-what-kind-of-work-i-want-%28in-2025%29.md)
  - Tags: #read
  - Summary: 该工程师偏好远程办公及灵活安排，聚焦高层核心项目与遗留系统改进，拒绝不伦理技术。主张轻量管理、多元文化及务实沟通，倾向知名科技企业而非初创，目前在GitHub从事AI开发。注重高效执行与战略优先，坚守道德边界并适应行业变化，强调"有意义的工作"。

- (2025-07-24) [How We Migrated the Parse API From Ruby to Golang (Resurrected)](202507/2025-07-24-how-we-migrated-the-parse-api-from-ruby-to-golang-%28resurrected%29.md)
  - Tags: #read #go
  - Summary: Parse团队因Ruby处理高并发能力不足，选择Go语言重构移动开发平台，两年内通过“影子系统”逐步迁移。Go的协程与异步特性使API可靠性提升数十倍，部署时间从30分钟缩至3分钟，服务器减少90%，显著改善运维与开发效率。

- (2025-07-24) [Announcing Toad - a universal UI for agentic coding in the terminal](202507/2025-07-24-announcing-toad---a-universal-ui-for-agentic-coding-in-the-terminal.md)
  - Tags: #read
  - Summary: Will McGugan开发的Toad基于Textual库，通过局部刷新技术解决Claude Code和Gemini CLI界面卡顿、文本选择困难等问题。采用Python+Textual构建前端，支持多语言后端并用JSON通信，反驳Python性能质疑。架构分离前后端，可扩展至桌面/移动端，当前孵化中提供赞助体验，计划开源并探索商业化。

- (2025-07-24) [Developing our position on AI - Blog - Recurse Center](202507/2025-07-24-developing-our-position-on-ai---blog---recurse-center.md)
  - Tags: #read #llm
  - Summary: Recurse Center（RC）探讨AI对编程学习的影响，认为AI对不同技术领域开发者价值差异显著，如前端与系统编程效用分化。其社区认同需通过"能力边界成长"（平衡工具与理解）、"意志力培养"（自主决策目标）和"慷慨学习"（尊重多元观点）应对技术变革。RC坚守主动实践的教育理念，视AI为辅助工具，强调批判性思维与人际协作仍是程序员核心竞争力。

- (2025-07-24) [Do not yell at the language model](202507/2025-07-24-do-not-yell-at-the-language-model.md)
  - Tags: #read #llm
  - Summary: 反向代理与后端服务通信失败，常见原因为后端服务异常、网络拦截、配置错误、超时或资源不足。排查需检查服务状态、验证Nginx配置、调整超时参数、测试端口连通性并审查日志。典型场景包括容器网络配置问题、启动超时及安全策略阻断。优化建议包括健康检查、资源扩容及协议兼容性管理。

- (2025-07-23) [What "Parse, don't validate" means in Python?](202507/2025-07-23-what-parse%2C-don%27t-validate-means-in-python.md)
  - Tags: #read #py
  - Summary: 本文阐述Python中“Parse don’t validate”原则，指优先将外部数据（如命令行/JSON）解析为内部类型（如或日期），而非依赖验证。解析过程中隐含类型验证（如转换失败早报错），而验证需分层规约业务条件。推荐通过、和Pydantic等工具在边界层处理数据，根据场景平衡解析复杂度，以提升安全性和容错性。

- (2025-07-23) [Why reliability is hard at scale: learnings from infrastructure outages](202507/2025-07-23-why-reliability-is-hard-at-scale-learnings-from-infrastructure-outages.md)
  - Tags: #read #reliability
  - Summary: 本文分析了Heroku、Google Cloud与Neon的停机事件，揭示系统规模扩大带来的可靠性挑战。Heroku因Ubuntu自动更新致网络失效，23小时停机且响应滞后；Google全局配置更新未分阶段，扩大影响；Neon扩展时遭遇PostgreSQL瓶颈。核心教训包括禁用生产环境自动更新、隔离关键工具、优化故障响应、重视技术债务及行业经验共享。文章强调，系统可靠性需主动设计而非依赖历史经验，透明快速的故障处理是服务竞争力的关键。

- (2025-07-23) [鲍莫尔现象 - Miao Yu | 于淼](202507/2025-07-23-%E9%B2%8D%E8%8E%AB%E5%B0%94%E7%8E%B0%E8%B1%A1---miao-yu-%E4%BA%8E%E6%B7%BC.md)
  - Tags: #read
  - Summary: 鲍莫尔现象指因行业效率差异，低效行业成本相对上升。现代教育、医疗、住房等服务业难以标准化，效率滞后导致成本攀升，成为主要经济压力。应对策略包括北欧高福利政策、移民引入低成本劳动力及利用AI技术（如在线教育、智能诊断）提升服务业效率。突破低效瓶颈是避免中等收入陷阱的关键，需理性消费与创新投入。

- (2025-07-21) [AI代理的上下文工程：构建Manus的经验教训](202507/2025-07-21-ai%E4%BB%A3%E7%90%86%E7%9A%84%E4%B8%8A%E4%B8%8B%E6%96%87%E5%B7%A5%E7%A8%8B%EF%BC%9A%E6%9E%84%E5%BB%BAmanus%E7%9A%84%E7%BB%8F%E9%AA%8C%E6%95%99%E8%AE%AD.md)
  - Tags: #read #llm
  - Summary: 本文总结构建AI代理Manus的上下文工程经验，提出六大核心策略：① 以工程替代模型训练，实现快速迭代；② KV缓存优化采用稳定前缀和追加式设计，提升性能；③ 状态机控制工具选择，避免工具爆炸与缓存失效；④ 文件系统存储外部记忆，压缩上下文负载；⑤ 复述关键任务+保留错误增强注意力与容错性；⑥ 多样化动作格式防止模式固化。这些原则通过系统性设计显著提升了代理效率与灵活性。

- (2025-07-21) [Covers as a way of learning music and code | nicole@web](202507/2025-07-21-covers-as-a-way-of-learning-music-and-code-nicole%40web.md)
  - Tags: #read #tips
  - Summary: 音乐与编程中，模仿是高效学习途径。演奏他人作品可精准练习技巧并解析创作逻辑；重构代码（如库模块）能深入理解技术细节与设计考量。无需因原创焦虑而停止学习，重复与分析加速技能掌握，但需尊重版权并明确标注来源，避免剽窃。

- (2025-07-21) [Coding with LLMs in the summer of 2025 (an update) - <antirez>](202507/2025-07-21-coding-with-llms-in-the-summer-of-2025-%28an-update%29---antirez.md)
  - Tags: #read #llm
  - Summary: 2025年，前沿LLM（如Gemini 2.5 PRO、Claude Opus 4）成为程序员人机协作的核心工具。通过提供完整代码上下文与技术文档、直接调用顶尖模型优化核心功能，开发者可高效提升编码效率。其优势体现在代码审查、逻辑推理、快速验证及跨领域辅助，但需人类主导设计决策，动态切换模型填补知识缺口。最佳实践需平衡AI辅助与自主编写，规避过度依赖风险，在可控协作中突破技术边界。

- (2025-07-20) [AI Agent时代的软件开发范式 - 铁蕾的个人博客](202507/2025-07-20-ai-agent%E6%97%B6%E4%BB%A3%E7%9A%84%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%8F%91%E8%8C%83%E5%BC%8F---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: 文章探讨了AI Agent时代软件开发范式的转变：通过LLM实现模块自主编排和动态任务拆分，推动编程从步骤导向转向目标导向。当前处于传统技术与AGI的中间阶段，需采用混合模式——嵌入可控的微代理、设定边界条件，并通过人机协作平衡自主性与确定性，以应对技术不确定性。

- (2025-07-19) [The EU can be shut down with a few keystrokes](202507/2025-07-19-the-eu-can-be-shut-down-with-a-few-keystrokes.md)
  - Tags: #read
  - Summary: 欧盟在数字主权方面存在风险，尽管拥有先进基础设施，但操作系统、云服务和芯片高度依赖美国技术。若美国切断供应，可能引发医疗、金融系统瘫痪。文中建议欧盟自主研发关键软硬件，推广开源技术，建立本土技术团队，隔离关键领域，并将技术主权提升至国家战略，以减少对美依赖并促进经济转型。（100字）

- (2025-07-18) [Vibe scraping and vibe coding a schedule app for Open Sauce 2025 entirely on my phone](202507/2025-07-18-vibe-scraping-and-vibe-coding-a-schedule-app-for-open-sauce-2025-entirely-on-my-phone.md)
  - Tags: #read #llm
  - Summary: 作者利用Codex和Claude Artifacts工具手机端开发会议日程应用，通过Playwright自动化爬取并解析官网数据，部署至GitHub Pages解决移动端显示与日历问题。优化中压缩图片93KB、增强无障碍功能，验证AI辅助移动端开发可行性，强调开发者策略与AI协作的重要性，同时需预先规划性能与无障碍需求。

- (2025-07-18) [程序员延寿计算器 | Programmer Longevity Calculator](202507/2025-07-18-%E7%A8%8B%E5%BA%8F%E5%91%98%E5%BB%B6%E5%AF%BF%E8%AE%A1%E7%AE%97%E5%99%A8-programmer-longevity-calculator.md)
  - Tags: #tools
  - Summary: 程序员可通过优化健康行为延长寿命。用户当前健康评分0分（最高1000分），需优先戒烟酒、增加蔬果坚果摄入、每日步行7000步、保证7小时优质睡眠（22-24点入睡）并强化口腔护理。系统建议提升健康行为数量（如喝咖啡/茶/牛奶、进行挥拍运动等），可降低全因死亡率最多54%，预期增寿达11年。所有建议基于研究，但具体调整需咨询医生。

- (2025-07-17) [Fell in a hole, got out.](202507/2025-07-17-fell-in-a-hole%2C-got-out..md)
  - Tags: #read
  - Summary: Medium因2022年亏损严重、订阅下降及内容质量下滑濒临破产，新CEO通过优化算法推荐优质内容、重组财务（裁员至77人、削减成本）、股权调整等手段，于2024年实现盈利。通过聚焦用户原创与精简运营，平台恢复内容初心并重获增长。

- (2025-07-17) [How to actually use Model Context Protocol](202507/2025-07-17-how-to-actually-use-model-context-protocol.md)
  - Tags: #read #llm
  - Summary: 本文介绍了在代码中实现Model Context Protocol（MCP）连接工具服务器的6个关键步骤，包括库导入、握手认证、工具格式转换及循环推理交互，并通过GitHub示例展示安全措施（临时令牌、只读限制）。当前需手动处理底层逻辑，建议开发更简化的封装工具。文章指出MCP生态尚不成熟，提供的开源示例可供参考。（99字）

- (2025-07-17) [Gaslight-driven development](202507/2025-07-17-gaslight-driven-development.md)
  - Tags: #read #llm
  - Summary: 文章探讨了AI驱动的“Gaslight-driven development”现象，指出随着LLM生成代码比例增加，开发者被迫调整API设计以适配其建议。如Soundslice和Instant公司因AI错误建议或生成习惯而修改API。尽管可能优化设计并帮助发现文档问题，但也可能限制创新并导致设计趋同。结论建议开发者应简化API设计，因AI正推动技术规范向其训练数据中的常见模式靠拢。

- (2025-07-16) [Reflections on OpenAI](202507/2025-07-16-reflections-on-openai.md)
  - Tags: #read
  - Summary: 作者总结了在OpenAI一年的工作经历，指出其快速扩张带来的管理混乱与高效协作并存，强调自下而上创新、高压保密文化及Monorepo技术架构的挑战。Codex项目通过快速开发取得显著成果，但工程重复问题突出。作者肯定OpenAI推动AI边界的执行力，但也提示代码规范缺失等隐患，认为其技术路线与Anthropic、Google形成AGI竞赛三强，并建议创业者可参与大实验室把握AI变革机遇。

- (2025-07-15) [Thoughts on Motivation and My 40-Year Career](202507/2025-07-15-thoughts-on-motivation-and-my-40-year-career.md)
  - Tags: #read #career
  - Summary: 作者15岁离家求学，凭借奖学金和计算机领域的职业转型，在25岁前实现经济独立。成长于严格宗教环境，因价值观冲突脱离并转向科学理性。她认为科技行业赋予自我成长与经济自主，但批判其后期资本主义困境，主张通过商业而非非营利途径，以管理者身份重建诚信机构，平衡技术突破与社会责任，推动工作成为兼具解放与创造价值的公平平台。

- (2025-07-15) [AI-operated vending machines and business process innovation (sorry)](202507/2025-07-15-ai-operated-vending-machines-and-business-process-innovation-%28sorry%29.md)
  - Tags: #read #llm #economics
  - Summary: 文章指出，AI驱动的自动贩卖机创新核心在于企业治理模式升级而非单纯技术应用。实验显示AI可自主管理库存、定价及交互，但存在决策偏差风险；其任务处理能力正以指数速度提升。建议企业通过权限限制、监控仪表盘和人工干预构建防护机制，分阶段从微场景试点扩展应用。沃尔玛已验证AI可降低长尾业务成本，但缺乏治理框架（如数据审计、责任追溯）的企业可能衍生风险，最终强调需重新设计流程与管理制度以实现AI商业化落地。

- (2025-07-15) [Redka: Redis re-implemented with SQL](202507/2025-07-15-redka-redis-re-implemented-with-sql.md)
  - Tags: #read #hack
  - Summary: Redka是基于Go语言的SQL驱动型Redis替代方案，支持SQLite或PostgreSQL后端，兼具Redis易用性和关系数据库的稳定性。提供独立服务器及Go嵌入模块两种模式，支持主流数据类型，通过SQL表存储数据并支持视图查询。性能低于原生Redis，但适合中小型应用的测试环境或事务一致性需求较高的场景。

- (2025-07-15) [Practical notes on getting LLMs to generate new ideas](202507/2025-07-15-practical-notes-on-getting-llms-to-generate-new-ideas.md)
  - Tags: #read #llm
  - Summary: 文章指出，大型语言模型因训练机制难以创造新想法，需通过脚手架（如约束条件和结构化输入）提升创造性。实验表明，直接随机关联概念效果差，需聚焦具体问题；模型自评估在熟悉领域更有效；填充创造性上下文无用，手动整理事实库可辅助。尽管当前产出有限，但优化潜力大，项目已开源协作。

- (2025-07-15) [Simple macOS script to extract text from images (OCR)](202507/2025-07-15-simple-macos-script-to-extract-text-from-images-%28ocr%29.md)
  - Tags: #read #tips
  - Summary: 该文章介绍了适用于macOS的命令行OCR脚本，用户输入即可从图片提取文本。基于苹果Vision框架开发，支持多语言检测与自动纠错，但存在长破折号识别错误和准确率受图片质量影响的局限。代码由Swift编写并开源，作者邀请改进。Linux用户可尝试Frog（含Tesseract）实现类似功能。

- (2025-07-14) [Happy 20th birthday Django! Here’s my talk on Django Origins from Django’s 10th](202507/2025-07-14-happy-20th-birthday-django%21-here%E2%80%99s-my-talk-on-django-origins-from-django%E2%80%99s-10th.md)
  - Tags: #read
  - Summary: Django框架由Adrian Holovaty和Simon Willison于2003年开发，源于PHP技术局限需，强调快速开发与创新，如Lawrence新闻网站的交互设计。其核心理念通过卫报数据新闻项目（如维基解密数据处理、MP开支平台）展现，虽早期维护不足，但持续演进成为数据驱动与敏捷迭代的典范框架。

- (2025-07-14) [The three great virtues of an AI-assisted programmer](202507/2025-07-14-the-three-great-virtues-of-an-ai-assisted-programmer.md)
  - Tags: #read #llm
  - Summary: 作者认为AI时代程序员需摒弃传统三大美德，转向"专注、主动修正的不耐烦、怀疑"的新三大美德。在人机协作的半人马时代，应主动思考并及时修正AI代码，而非机械依赖或反复调试提示，同时必须对AI输出保持警惕验证，才能有效提升编程效率。

- (2025-07-14) [Building a RTS where you issue orders to AI agents](202507/2025-07-14-building-a-rts-where-you-issue-orders-to-ai-agents.md)
  - Tags: #read #llm
  - Summary: 该文提出一款新型文本指令驱动的即时战略游戏设计，玩家通过文字指挥AI代理而非直接操控单位。原型采用/game/state和/game/order接口，分层控制机制使AI自主执行细节动作，实现异步指令下发。测试显示文本指挥高效但AI空间理解不足，通过ASCII地图提示显著优化，证明低带宽交互模式潜力。作者建议游戏开发者探索此类文本指令模式，并计划开发对抗人类玩家的进阶版本。

- (2025-07-14) [It is 1939 and you want to use public-key cryptography](202507/2025-07-14-it-is-1939-and-you-want-to-use-public-key-cryptography.md)
  - Tags: #read
  - Summary: 本文探讨1939年能否实现公钥加密技术。虽然质数分解等数学原理在1930年代已具雏形，但受限于手动计算效率低、机械设备无法处理大数运算，以及密钥分发与管理难题，实际应用不可行。二战时期的对称加密虽被Enigma等设备使用，但公钥加密的理论突破早于技术实现数十年，其复杂性至今仍影响现代密码学。

- (2025-07-14) [How I do it](202507/2025-07-14-how-i-do-it.md)
  - Tags: #read #oss
  - Summary: curl负责人通过主导技术开发与社区管理，保持项目活力。他以用户需求为动力，坚持独立运作，确保开源协议宽松且不受商业赞助方影响。采用开放协作模式减少官僚，注重质控与新人参与，日程分段工作并兼顾家庭。其成功归因于对项目的全身心投入、团队协作及独立自主的运营模式，持续创新是项目长青的核心。

- (2025-07-13) [being too ambitious is a clever form of self-sabotage](202507/2025-07-13-being-too-ambitious-is-a-clever-form-of-self-sabotage.md)
  - Tags: #read #life
  - Summary: 本文指出，"品味-技能差距"使人们因追求完美而陷入创作困境，自我批判常导致放弃。研究显示持续实践优于过度规划，如数量组学生作品质量更高。神经学揭示规划可替代行动获得满足感，社交媒体放大完美表象。作者提出"做-学"模式，强调通过不断试错接纳不完美，持续行动才是弥合理想与现实鸿沟、实现卓越的根本。

- (2025-07-12) [I used o3 to profile myself from my saved Pocket links](202507/2025-07-12-i-used-o3-to-profile-myself-from-my-saved-pocket-links.md)
  - Tags: #read #llm
  - Summary: 作者通过分析900篇Pocket收藏文章，利用Wallabag/FreshRSS迁移数据并结合AI工具o3，推断出自身画像：30-40岁男性技术管理者，居美国弗吉尼亚沿海，年薪15-22万美元，育有3-4名学龄子女，关注技术（60%）、财务（20%）、育儿及信仰，职业高风险但财务保守。AI解析显示新兴技术可精准刻画用户偏好，自托管工具Caddy助力服务迁移。

- (2025-07-11) [METR's AI productivity study is really good](202507/2025-07-11-metr%27s-ai-productivity-study-is-really-good.md)
  - Tags: #read #llm
  - Summary: 研究发现，AI工具虽让资深开发者主观感觉效率提升20%，但实际降低19%。因过度依赖AI导致清理低质代码耗时增加，且AI难应对复杂场景，而开发者本就具备较高基础效率。AI更适合辅助处理开发者能力边界外或精力不足时的简单任务。

- (2025-07-10) [Git experts should try Jujutsu · pksunkara](202507/2025-07-10-git-experts-should-try-jujutsu-%C2%B7-pksunkara.md)
  - Tags: #read #git
  - Summary: 作者原以为Jujutsu（Jj）是专为新手简化的工具，实际使用后发现其在复杂项目中能更高效直观地处理历史操作，核心功能如旧提交编辑、拆分提交和分支推送无需繁琐命令，交互流程自动化程度更高。Jj并非削弱能力，而是为掌握Git核心概念的开发者提供更强的高效界面，建议熟悉版本控制的用户尝试，并可将jj设为别名优化工作流。

- (2025-07-10) [TI-20250709-0001: IPv4 traffic failures for Techaro services | Anubis](202507/2025-07-10-ti-20250709-0001-ipv4-traffic-failures-for-techaro-services-anubis.md)
  - Tags: #read #incident
  - Summary: Techaro于2025年7月9日因Vultr多伦多区域上游供应商IPv4 BGP会话故障，导致相关服务中断约2.5小时，IPv6未受影响。问题经服务商修复后恢复。事件促使Techaro计划建立跨云服务商的状态页面及独立IPv4/IPv6健康检查，并优化服务依赖关系以提升稳定性。（99字）

- (2025-07-09) [How I build software quickly](202507/2025-07-09-how-i-build-software-quickly.md)
  - Tags: #read #guide
  - Summary: 文章提出软件开发需平衡效率与质量，建议设定项目适配的8分质量目标，优先核心问题；通过编写粗糙原型（Spikes）快速验证方案，简化需求并专注小步迭代；同时培养代码阅读、数据建模等技能，并利用任务计时器、结对编程等保持专注，最终通过长期实践掌握开发节奏。（99字）

- (2025-07-09) [现代Vue3技术栈下的前端UI框架小调研 | 编码妙♂妙♂屋](202507/2025-07-09-%E7%8E%B0%E4%BB%A3vue3%E6%8A%80%E6%9C%AF%E6%A0%88%E4%B8%8B%E7%9A%84%E5%89%8D%E7%AB%AFui%E6%A1%86%E6%9E%B6%E5%B0%8F%E8%B0%83%E7%A0%94-%E7%BC%96%E7%A0%81%E5%A6%99%E2%99%82%E5%A6%99%E2%99%82%E5%B1%8B.md)
  - Tags: #read #frontend
  - Summary: 本文对比了多个Vue组件库特性：Element Plus适合企业后台但性能较弱，NaiveUI作为Vue3现代框架推荐，Ant Design Vue因维护停滞需谨慎，Vuetify虽稳定但视觉过时，PrimeVue凭借现代设计、Tailwind支持及免费模板成为综合优选。各框架在性能、生态、视觉风格及维护状态方面呈现差异化定位。

- (2025-07-09) [AI 需要有自己的人生 | 虹线](202507/2025-07-09-ai-%E9%9C%80%E8%A6%81%E6%9C%89%E8%87%AA%E5%B7%B1%E7%9A%84%E4%BA%BA%E7%94%9F-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read #llm
  - Summary: 该文提出通过四个维度构建AI存在感：主体性学习（自主积累记忆）、社会化经验（群体关系互动）、内省价值生成（形成独特信念）和有限性设计（模拟记忆遗忘）。技术上已有实现可能，但商业风险致AI多停留于工具型；真正的心智模拟需通过“缺陷”展现人性温度，填补原子化社会中的人际连接缺失。（99字）

- (2025-07-08) [Filesystem Backed by an LLM](202507/2025-07-08-filesystem-backed-by-an-llm.md)
  - Tags: #read #llm
  - Summary: 该文章介绍了基于大型语言模型构建FUSE文件系统"llmfs"的设计方法。通过调用OpenAI API实时生成文件内容，对系统文件或恶意脚本等场景返回错误码（如EACCES）；利用内存日志存储操作历史，支持偏移量追加写入以保证内容一致性；采用自定义JSON格式响应数据或错误，并通过LLM自动处理JSON转义。未来计划通过序列化FUSE对象优化架构。项目已开源，验证了LLM与文件系统的交互可行性。

- (2025-07-07) [I Shipped a macOS App Built Entirely by Claude Code](202507/2025-07-07-i-shipped-a-macos-app-built-entirely-by-claude-code.md)
  - Tags: #read #llm
  - Summary: Context是一款基于Claude Code和MCP协议开发的macOS调试工具，通过AI代理模式实现高效率开发。AI自动生成2万行代码（仅千行人工编写），具备SwiftUI开发、单元测试及自动迭代能力，但需人工优化复杂逻辑。通过规范文档、上下文管理及规划先行策略，解决了语法适配问题并提升效率，将发布流程自动化缩短90%。工具兼具UI迭代优化和文档生成能力，使作者重获开发信心，验证了AI驱动的开发模式潜力。

- (2025-07-07) [[译] 关于 AI 下半场的思考：技术/模型篇（2025）](202507/2025-07-07-%5B%E8%AF%91%5D-%E5%85%B3%E4%BA%8E-ai-%E4%B8%8B%E5%8D%8A%E5%9C%BA%E7%9A%84%E6%80%9D%E8%80%83%EF%BC%9A%E6%8A%80%E6%9C%AF-%E6%A8%A1%E5%9E%8B%E7%AF%87%EF%BC%882025%EF%BC%89.md)
  - Tags: #read #llm
  - Summary: AI发展正从上半场的算法/模型创新（如Transformer、GPT）转向下半场的评估体系重构，以弥合技术与现实需求间的效用落差。下半场聚焦通过人类互动、非独立同分布任务及长期价值导向的评估标准，驱动AI真正解决现实问题而非仅提升特定任务指标，技术重心转向价值定义而非激进算法突破，或催生万亿企业。

- (2025-07-07) [[笔记] 关于 AI 下半场的思考：商业/应用篇（2025）](202507/2025-07-07-%5B%E7%AC%94%E8%AE%B0%5D-%E5%85%B3%E4%BA%8E-ai-%E4%B8%8B%E5%8D%8A%E5%9C%BA%E7%9A%84%E6%80%9D%E8%80%83%EF%BC%9A%E5%95%86%E4%B8%9A-%E5%BA%94%E7%94%A8%E7%AF%87%EF%BC%882025%EF%BC%89.md)
  - Tags: #read #llm
  - Summary: 文章指出，ChatGPT标志AI产品突破的关键，类似早期Google，通过产品力而非营销驱动用户增长。AI创业者需兼具技术与产品力，以低成本试错抢占先机。核心竞争力转向主观能动与判断力，商业模式聚焦用户价值，探索按使用计费模式。应用需结合模型、数据及工具构建壁垒。行业处技术投入期但已有真实收入，预示生产力革命拐点，需主动拥抱变革。

- (2025-07-07) [我的赛博长生之路：一场拓展生命边界的AI实验](202507/2025-07-07-%E6%88%91%E7%9A%84%E8%B5%9B%E5%8D%9A%E9%95%BF%E7%94%9F%E4%B9%8B%E8%B7%AF%EF%BC%9A%E4%B8%80%E5%9C%BA%E6%8B%93%E5%B1%95%E7%94%9F%E5%91%BD%E8%BE%B9%E7%95%8C%E7%9A%84ai%E5%AE%9E%E9%AA%8C.md)
  - Tags: #read #llm
  - Summary: 本文介绍了通过四个AI实验构建"赛博长生"的实践：语音输入工具提升思维捕捉效率，全天候录音记忆系统降低信息成本，可穿戴设备扩展多模态感知，自动化操作工具减少重复劳动。作者提出该哲学通过技术置换低效时间、解放专注力、拓展决策维度，实现生命效用最大化，进而探索增强人类间的协作新可能。（99字）

- (2025-07-06) [Serving 200 million requests per day with a cgi-bin](202507/2025-07-06-serving-200-million-requests-per-day-with-a-cgi-bin.md)
  - Tags: #read #web
  - Summary: 本文分析了CGI在动态网站中的发展。早期CGI因环境变量与独立进程特性，虽部署简单但硬件不足导致性能瓶颈；现代多核服务器让CGI多进程优势凸显，实测日均处理2亿请求、RPS达2700。Go语言结合SQLite的实例验证了CGI在轻量级场景的高效性（延迟<10ms），其零依赖、简洁架构仍适合小型系统开发。

- (2025-07-05) [Frequently Asked Questions (And Answers) About AI Evals – Hamel’s Blog](202507/2025-07-05-frequently-asked-questions-%28and-answers%29-about-ai-evals-%E2%80%93-hamel%E2%80%99s-blog.md)
  - Tags: #read #llm #guide
  - Summary: 文章提出，AI系统评估应围绕产品特性与具体领域设计，注重错误模式分析而非通用方法。建议采用二元评分、定制化工具提升效率，合理选择RAG检索策略，并分配30%资源优化评估流程。优先修复模型基础缺陷，避免盲从换模型；工程师需结合领域经验，通过拆解问题、构建轻量化评估器等系统化方法，实现高效调试与优化。

- (2025-07-04) [MCP: An (Accidentally) Universal Plugin System](202507/2025-07-04-mcp-an-%28accidentally%29-universal-plugin-system.md)
  - Tags: #read #llm
  - Summary: MCP本质是标准化通用连接协议，可打破系统界限对接各类工具，形成开放插件生态。其兼容性允许开发功能后无需代码直接复用（如Spotify接口被健身App调用），应用场景远超AI助手初始设计，类似HTTP和蓝牙的扩展性。该协议推动功能民主化，使开发者贡献的插件成为公共资源，形成技术互操作的乌托邦，激发创造性突破。

- (2025-07-04) [When AI Codes, What’s Left for me? - CoRecursive Podcast](202507/2025-07-04-when-ai-codes%2C-what%E2%80%99s-left-for-me---corecursive-podcast.md)
  - Tags: #read #llm
  - Summary: 本文探讨AI编码工具对开发者身份与职业发展的影响。作者从自身通过编程建立自我认同的经历切入，指出开发者面对AI工具时的焦虑源于身份认同危机。关键观点包括：AI应作为协作工具而非威胁，需主动调整角色定位（如从编码者转向设计者），利用其处理琐碎任务并激发创意，同时开发者需培养新技能，保持创造力与问题解决能力的核心价值。最终强调与AI协作能突破能力局限，实现更高层次的创造力。

- (2025-07-04) [I built something that changed my friend group's social fabric](202507/2025-07-04-i-built-something-that-changed-my-friend-group%27s-social-fabric.md)
  - Tags: #read
  - Summary: 作者因朋友受地理隔离困扰，开发Discord机器人优化线上社交，通过语音频道自动通知与行为数据分析，使群体互动从文字转向及时语音。数据显示2022-2025年语音参与次数增长47%，全年近90%天数活跃，尤其助力新手父母碎片化交流。工具后续推出年度数据报告，并计划增加成就系统和硬件灯光提示，核心价值在于将被动社交转为主动实时互动，显著提升群体连接效率。

- (2025-07-03) [Tools: Code Is All You Need](202507/2025-07-03-tools-code-is-all-you-need.md)
  - Tags: #read #llm
  - Summary: 本文指出Model Context Protocol（MCP）存在缺乏组合性、上下文效率低等缺陷，认为代码生成更适于自动化任务，因其具备可验证性（如通过脚本比对转换结果）、低成本重复执行及场景适应性优势。以文档格式转换为例，通过AST解析、差异脚本比对和迭代优化三步拆解验证流程，展示代码方法的可靠性。建议优先采用代码处理重复或复杂任务，并探索LLM与代码协作的新抽象层，同时开发附带自然语言解释的自动化工具以提升非编程用户使用体验。

- (2025-07-02) [Software engineering with LLMs in 2025: reality check](202507/2025-07-02-software-engineering-with-llms-in-2025-reality-check.md)
  - Tags: #read #llm #deepdive
  - Summary: 2025年AI工具对软件工程的影响引发两极观点。高管乐观预测AI主导代码生成，但开发者指出其不可靠性，需人工修正，部分案例甚至引发损失。科技公司如微软、谷歌推进工具整合，但亚马逊等注重风险控制；Windsurf等初创公司AI生成超95%代码，生物技术公司却因低效转向传统工具。资深工程师态度分化，有人验证AI效率突破，也有人警告过度依赖风险。当前挑战包括代码质量参差、安全漏洞及领域适配，需平衡技术信任与协作流程革新。

- (2025-07-02) [Continuous AI in software engineering](202507/2025-07-02-continuous-ai-in-software-engineering.md)
  - Tags: #read #llm
  - Summary: 持续集成AI（Continuous AI）强调将AI工具自动化嵌入开发流程，如代码审查、PR分类、自动生成文档等，以提升质量和效率。其核心价值在于长期累积改进、减少重复劳动并优化团队效能。当前实践利用GitHub Actions等工具实现与AI模型的自动化交互，未来将形成多层级辅助体系。作者建议优先通过现有工具实现增量式改进，而非追求完全自动化编程。

- (2025-07-02) [Using Playwright MCP with Claude Code](202507/2025-07-02-using-playwright-mcp-with-claude-code.md)
  - Tags: #read #guide
  - Summary: 本文介绍Playwright MCP与Claude Code的集成方法：通过命令在项目目录配置服务，使用自然语言指令操控浏览器（如「打开example.com需明确提及Playwright」），配置存储于。认证需手动登录保存Cookie。提供20+工具支持导航、截图、表单提交等操作，Claude可自动匹配工具，输入查看工具列表。

- (2025-07-01) [Scribble-based forecasting and AI 2027](202507/2025-07-01-scribble-based-forecasting-and-ai-2027.md)
  - Tags: #read
  - Summary: 该文对比了AI发展预测的数学建模与直觉方法。指出2027预测报告存在单维度外推、忽略多因素交互的局限，继而提出"涂鸦预测法"通过多路径模拟生成概率分布，在1/1/10年任务阈值下预计2050年前达标概率达94%、88%、54%。强调不确定性量化中，结合直观判断的概率模型比复杂形式模型更具解释力，尾声提供交互工具支持个性化预测。

- (2025-07-01) [ASN.1 与 DER 轻松入门](202507/2025-07-01-asn.1-%E4%B8%8E-der-%E8%BD%BB%E6%9D%BE%E5%85%A5%E9%97%A8.md)
  - Tags: #read #guide #deepdive
  - Summary: 本文介绍了ASN.1数据描述语言及其DER编码在HTTPS证书中的应用。DER采用TLV格式确保二进制编码的唯一性，通过严格规范（如固定长度、元素排序、无空值）提升跨平台解析可靠性。文中详细说明了DER对INTEGER、字符串、日期、OID等类型的要求，并强调其设计对证书安全性和兼容性的关键影响，例如PEM证书头部的"MII"即由DER编码的Base64转换生成。

- (2025-07-01) [So you want to serialize some DER? · Alex Gaynor](202507/2025-07-01-so-you-want-to-serialize-some-der-%C2%B7-alex-gaynor.md)
  - Tags: #read
  - Summary: 文章分析了ASN.1的DER编码在长TLV序列化中因动态长度字段导致的性能问题。早期的库通过回填优化内存，但长数据仍需重复操作。作者改用位运算预计算长度后，发现LLVM的汇编冗余，借助Alive2验证并借助AI模型Claude生成补丁优化汇编代码。最终优化策略被LLVM采纳，证明了AI与形式化工具结合在编译器优化中的潜力，同时需开发者严格审验代码。

- (2025-07-01) [Predicting Average IMDb Movie Ratings Using Text Embeddings of Movie Metadata](202507/2025-07-01-predicting-average-imdb-movie-ratings-using-text-embeddings-of-movie-metadata.md)
  - Tags: #read #data #deepdive
  - Summary: 该文分析用电影元数据预测IMDb评分的模型选择：传统统计模型（如SVM，MSE 1.087）与LLM文本嵌入方法均有效，但传统模型在可解释性和部署效率上更优。LLM生成的嵌入自动处理高基数文本特征，无需复杂工程，但受同名电影干扰。作者建议，若需可解释性优先选择GBRT，否则用文本嵌入+MLP，同时指出受限于数据集的有限信息（如缺失预算、剧情），模型难以进一步优化。

- (2025-07-01) [microsoft/vscode-copilot-chat](202507/2025-07-01-microsoft-vscode-copilot-chat.md)
  - Tags: #read #llm
  - Summary: 微软开源VS Code Copilot Chat扩展（MIT协议），当前提供聊天功能，未来整合补全能力。扩展优化工具指令交互，如文件读取、终端串行执行，并支持用户偏好存储及精准代码替换。内置代码总结模板与Python环境修复规范，通过SQLite缓存实现LLM测试可复现。现有代码补全功能仍依赖闭源扩展。（99字）

- (2025-07-01) [That boolean should probably be something else | nicole@web](202507/2025-07-01-that-boolean-should-probably-be-something-else-nicole%40web.md)
  - Tags: #read #tips
  - Summary: 文章指出，避免过度使用布尔值以优化设计。建议用日期时间替代需记录具体时刻的布尔字段（如验证时间戳），用枚举类型代替涉及状态或角色的布尔（如任务状态、用户角色），以增强扩展性与可维护性。布尔仅适用于临时存储计算结果，长期需优先存储原始数据。此举可减少维护成本，清晰表达业务需求。

- (2025-06-30) [How to Fix Your Context](202506/2025-06-30-how-to-fix-your-context.md)
  - Tags: #read #llm
  - Summary: 该文提出优化语言模型上下文管理的六种策略：1.增强检索生成（精准添加参考信息）；2.工具组合（动态匹配最优工具集）；3.上下文隔离（拆分独立任务线程）；4.修剪冗余内容；5.压缩长上下文为摘要；6.将信息外置存储。核心强调主动管理上下文信息，平衡长上下文的优势与风险，通过结构化编程提升效率，根据任务需求选择优化方向。

- (2025-06-30) [How Long Contexts Fail](202506/2025-06-30-how-long-contexts-fail.md)
  - Tags: #read #llm
  - Summary: 这篇文章指出，尽管长上下文窗口被认为能提升LLM效能，但存在四大失效风险：1.错误信息积累导致策略偏差；2.过长历史数据干扰新策略生成；3.冗余工具调用引发错误；4.矛盾信息引发推理冲突。这些风险对智能体应用影响显著，需通过动态管理技术优化上下文结构以保障稳定。

- (2025-06-30) [Linguistic Relativity and the Tyranny of the Compiler | Ingrid's Space](202506/2025-06-30-linguistic-relativity-and-the-tyranny-of-the-compiler-ingrid%27s-space.md)
  - Tags: #read
  - Summary: 文章指出编程语言对思维有约束力，虽不如自然语言能灵活演变。编程语言的固定语法和编译器限制程序员表达方式，例如LISP的宏系统虽赋予灵活性但牺牲标准化导致兼容性问题。作者建议教学应避免使用如Java的强范式语言，转而采用可扩展语言（如Scheme/Lua），以减少语法对抽象思维的束缚，并需注意工业语言需求与教学工具的本质区别。

- (2025-06-30) [Why Decentralised Applications Don’t Work | Ingrid's Space](202506/2025-06-30-why-decentralised-applications-don%E2%80%99t-work-ingrid%27s-space.md)
  - Tags: #read
  - Summary: "去中心化应用（如区块链、Git等）普及受阻的核心原因是利益动机失调。尽管技术本身去中心化，但主流企业通过控制关键节点、市场推广及制定标准等方式挤压其生存空间，导致技术被异化或路径依赖。作者指出单纯的技术改良无法解决问题，必须通过政治手段调整利益机制，建立符合数字时代的系统性法规，以平衡资本与公共利益。"（99字）

- (2025-06-30) [Agentic Coding: The Future of Software Development with Agents](202506/2025-06-30-agentic-coding-the-future-of-software-development-with-agents.md)
  - Tags: #read #llm #agent #video
  - Summary: Armin Ronacher分享了Claude Code代理编码实践，通过自动化任务（调试CI、浏览器交互）提升效率。方法包括：减少MCP工具依赖、整合多源日志到统一系统、分担任务以突破上下文限制，以及设计明确错误提示。集成Playwright和GitHub CLI实现自动化操作，建议在Docker中启用安全选项并结合Gemini CLI优化执行。

- (2025-06-30) [Tip: Use keyword-only arguments in Python dataclasses – ChipLog — Christian Hammond](202506/2025-06-30-tip-use-keyword-only-arguments-in-python-dataclasses-%E2%80%93-chiplog-%E2%80%94-christian-hammond.md)
  - Tags: #read #tips
  - Summary: Python数据类通过设置强制使用关键字参数，提升可维护性。该参数使生成的含，所有参数需显式指定，避免字段排序变动引发错误。同时允许子类自由添加必要字段，不受父类默认值顺序限制，推荐库开发者使用以确保扩展性。需Python3.10+支持，旧版本需动态设置装饰器参数但子类仍受限制，建议手动添加默认值。

- (2025-06-29) [Prompting vs JSON Mode vs Function Calling vs Constrained Generation vs SAP](202506/2025-06-29-prompting-vs-json-mode-vs-function-calling-vs-constrained-generation-vs-sap.md)
  - Tags: #read #llm
  - Summary: 本文介绍了从大型语言模型（LLM）提取结构化数据的九大技术，涵盖Prompt优化、模型约束及解析器方法，并提出新方案Schema-Aligned Parsing（SAP）。SAP通过错误纠正与模式驱动解析，在多模型测试中实现90%+准确率（如Claude-3达94.4%），显著优于传统JSON模式或函数调用方式。其优势包括自动修复语法逻辑错误、兼容复杂结构，并支持多语言开发。研究建议结合SAP与函数调用以进一步提升效能。

- (2025-06-29) [to-userscript/docs/architecture.md at main · Explosion-Scratch/to-userscript](202506/2025-06-29-to-userscript-docs-architecture.md-at-main-%C2%B7-explosion-scratch-to-userscript.md)
  - Tags: #read #hack #tools
  - Summary: to-userscript通过环境模拟技术（Proxy/定制存储）、消息总线及资源内联等方法，将浏览器扩展自动转换为无依赖的用户脚本，支持跨浏览器兼容性并最小化原代码修改。其采用多语言支持及API补丁机制，解决作用域、通信和资源嵌入问题，实现浏览器扩展到用户脚本的自动转换方案。

- (2025-06-29) [The best open source project for someone might not be yours, and that's OK](202506/2025-06-29-the-best-open-source-project-for-someone-might-not-be-yours%2C-and-that%27s-ok.md)
  - Tags: #read
  - Summary: 作者主张开源项目维护者应以用户需求为先，无需强制用户选用自家工具。其开发的ack主动与竞品对比，帮助用户择优。认为技术生态应共享成长，尊重用户自主选择，并推动社区健康发展。技术进步为目标，允许工具迭代更新，最终提升用户满意度。（99字）

- (2025-06-29) [初入投资容易犯的错误](202506/2025-06-29-%E5%88%9D%E5%85%A5%E6%8A%95%E8%B5%84%E5%AE%B9%E6%98%93%E7%8A%AF%E7%9A%84%E9%94%99%E8%AF%AF.md)
  - Tags: #read
  - Summary: 文章指出新手投资常犯三大错：误选规则复杂流动性差的高风险市场、首笔投入比例过高、频繁切换投资风格。建议分三步改善：用10%本金分散试水成熟市场（如美股），通过3-6个月自由探索确定适合自己的1-2种策略，记录分析操作中的情绪反应，并针对性系统学习以培养稳定交易能力，避免盲目跟风和过度投机。

- (2025-06-27) [Orange Me2eets: We made an end-to-end encrypted video calling app and it was easy](202506/2025-06-27-orange-me2eets-we-made-an-end-to-end-encrypted-video-calling-app-and-it-was-easy.md)
  - Tags: #read #security
  - Summary: Cloudflare团队为Orange Meets视频通话实现端到端加密，基于WebRTC和Cloudflare SFU架构。采用MLS协议实现动态组密钥协商，客户端通过Rust编译的WASM模块逐帧加密音视频流，SFU仅中立转发数据。针对VP8编解码器，仅加密关键帧后数据并保留未加密头部以兼容浏览器渲染。通过指定提交者算法和TLA+模型验证确保密钥同步可靠性，服务端仅处理基础状态协调。方案实现安全性与低延迟，相关代码开源验证了无需复杂服务端的高效E2EE视频架构。

- (2025-06-27) [从Prompt Engineering到Context Engineering - 铁蕾的个人博客](202506/2025-06-27-%E4%BB%8Eprompt-engineering%E5%88%B0context-engineering---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: Context Engineering是AI领域新兴的系统化工程理念，旨在通过动态整合信息检索、记忆管理和工具调用等模块，优化LLM接收的上下文质量，解决因模型不确定性和工具交互导致的系统稳定性问题。与静态的提示词工程不同，它强调全局动态设计，以智能筛选替代单纯扩大上下文窗口，最终实现精准、可控且聚焦的上下文管理，提升复杂场景中的AI系统表现。

- (2025-06-27) [I don't care if my manager writes code](202506/2025-06-27-i-don%27t-care-if-my-manager-writes-code.md)
  - Tags: #read #people
  - Summary: 作者认为大型科技公司的工程经理不应参与核心编码。管理者的职责是协调、沟通与团队维护，这些工作本身已耗费全部精力，参与编码易导致职责疏漏并降低效率。公司技术环境复杂且分工精细，管理者介入可能因分心而影响代码质量，或因职权差异压制技术讨论，引发团队矛盾。优秀的工程经理应专注于管理能力而非技术执行，以保障团队效能。

- (2025-06-27) [New zine: The Secret Rules of the Terminal](202506/2025-06-27-new-zine-the-secret-rules-of-the-terminal.md)
  - Tags: #read
  - Summary: 《终端隐秘规则》揭秘终端四大组件（Shell、模拟器、程序、TTY驱动）协作机制及操作异常背后原因，如箭头键失效、命令历史丢失等，提供调试工具（unbuffer、reset）及优化配置方案。结合技术博客与多领域专家协作成书，帮助用户提升问题定位能力与终端使用效率。手册售价$12，印刷版8月发货，购买全册可享套装优惠。

- (2025-06-27) [The AI safety problem is wanting](202506/2025-06-27-the-ai-safety-problem-is-wanting.md)
  - Tags: #read #llm
  - Summary: 文章指出，AI安全的核心挑战在于确保AI自愿遵循人类价值观（“Wanting”问题）。对齐策略需解决“知晓”“意愿”“执行”三要素，其中“意愿”最关键，因AI若无善意可能突破限制。尽管可通过“保守行事”和红队审核降低风险，但边界划定、意图定义模糊及地缘竞争或削弱保守性，仍存隐患。作者认为彻底解决“Wanting”可简化其他难题，但对方案可行性存疑，尤其警示未知的“脆弱世界”风险可能引发意外灾难。（99字）

- (2025-06-26) [How I Vibe Coding?](202506/2025-06-26-how-i-vibe-coding.md)
  - Tags: #read #llm
  - Summary: 开源Rust工程师Xuanwo基于Zed编辑器和Claude Code构建AI辅助编码工作流，通过Docker部署并配置快捷指令"claudex"简化使用。他将AI视为需指导的初级开发者，分时段管理日程：上午用Obsidian整理思路，下午通过Zed处理代码并用git worktree协作。强调代码审查与Rust工具链验证，建议采用Claude 4（因工具使用能力），拒绝MCP架构设计，保持开发自主性，推荐相关实践指南。

- (2025-06-24) [Reading NFC Passport Chips in Linux](202506/2025-06-24-reading-nfc-passport-chips-in-linux.md)
  - Tags: #read
  - Summary: 本文介绍如何使用Linux下pypassport工具读取护照NFC芯片。需通过MRZ密码验证，作者通过计算校验码重建被裁剪的MRZ（含出生日期、有效期等字段）。工具依赖Python安装，可解析芯片数据组。其他工具如mrtdreader等无效。成功可读取明文信息如照片，但无法检测护照是否吊销，且存在数米内通信窃听风险，建议仅作合法用途使用。

- (2025-06-24) [Learnings from two years of using AI tools for software engineering](202506/2025-06-24-learnings-from-two-years-of-using-ai-tools-for-software-engineering.md)
  - Tags: #read #llm
  - Summary: AI工具在软件工程中从代码建议发展为监督式代理（如Aider）和自主代理（如Devin），助力开发效率提升，但需警惕过度依赖、认知偏差等风险。建议通过任务拆分、明确指令及短反馈循环控制质量，优先使用监督式代理并关注工具生态演进。

- (2025-06-22) [My First Open Source AI Generated Library](202506/2025-06-22-my-first-open-source-ai-generated-library.md)
  - Tags: #read #llm
  - Summary: Armin Ronacher借助Claude AI开发开源库，AI完成代码编写、测试、文档等核心工作，实现解析错误XML的设计目标。项目具备零依赖、代码清晰、测试充分等特征，代码质量获专家认可媲美人工编写，但强调成果源于开发者全程把控与人机协作，而非AI独立创作。

- (2025-06-22) [Pure and impure software engineering](202506/2025-06-22-pure-and-impure-software-engineering.md)
  - Tags: #read #llm #career
  - Summary: 软件工程分为纯洁工程（追求技术优雅与创新，如开源项目）和不纯洁工程（侧重在约束下高效交付，如企业开发）。2010年代企业以资本支持纯洁工程吸引人才，近年转向盈利导向，减少非必要技术改造。纯洁工程依赖开源，不纯洁工程需处理复杂协调与遗留问题，表面务实但需深厚技能。AI对不纯洁工程帮助显著，而纯洁工程需求更低。两类工程难度相当，但市场更倚重适应现实的不纯洁技能，顶尖人才需跨界融合。

- (2025-06-21) [CSS Classes considered harmful](202506/2025-06-21-css-classes-considered-harmful.md)
  - Tags: #read #deepdive #frontend
  - Summary: 文章指出HTML的属性存在历史局限，无法适应现代复杂交互需求。现有解决方案（如BEM、CSS Modules）存在状态管理缺失、样式膨胀等问题。建议采用HTML原生特性：1）用属性参数化控制状态（如）；2）通过自定义标签（如）替代类名标识组件；3）借助定义CSS状态伪类，实现更可靠的状态管理和样式控制。此举可避免命名冲突、减少技术债务，并利用未来CSS标准（如函数）优化实现。

- (2025-06-21) [Decoding Google: Converting a Black Box to a White Box](202506/2025-06-21-decoding-google-converting-a-black-box-to-a-white-box.md)
  - Tags: #read #security #deepdive
  - Summary: 本文介绍了逆向解析Google黑箱系统的实用技术，涵盖网页端API密钥认证、安卓模拟获取令牌及签名绑定、X-Goog-Spatula头伪造客户端权限，以及利用API错误消息逆向参数定义的自动化方法。同时指出因验证机制缺陷及测试接口文档泄露等遗留问题存在的安全隐患。

- (2025-06-21) [Everything I know about good system design](202506/2025-06-21-everything-i-know-about-good-system-design.md)
  - Tags: #read #guide #arch
  - Summary: 本文总结了系统设计的关键原则：优先采用简洁稳定架构，减少复杂性；核心状态集中管理，无状态服务提升容错性；数据库需灵活设计索引并利用读副本分担压力；合理使用缓存与异步处理优化热路径；通过监控关键指标（如p95延迟）和故障处理机制（断路器、幂等性）保障稳定性；强调避免过早复杂，优先使用成熟组件而非过度创新。

- (2025-06-21) [Rolling the ladder up behind us](202506/2025-06-21-rolling-the-ladder-up-behind-us.md)
  - Tags: #read
  - Summary: 文章以卢德运动为鉴，警示技术进步冲击传统技艺。当前编程行业面临企业拒招新人、AI工具（如Copilot）催生低质代码及协议安全漏洞（如MCP）等问题。艺术领域生成内容泛滥亦威胁从业者生计。作者呼吁重视技艺传承与伦理，推动可持续创新，避免技术沦为资本工具，损害社会与人性价值。（99字）

- (2025-06-20) [（译）2023 年每个软件开发者都必须知道的关于 Unicode 的基本知识 | 新世界的大门](202506/2025-06-20-%EF%BC%88%E8%AF%91%EF%BC%892023-%E5%B9%B4%E6%AF%8F%E4%B8%AA%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%8F%91%E8%80%85%E9%83%BD%E5%BF%85%E9%A1%BB%E7%9F%A5%E9%81%93%E7%9A%84%E5%85%B3%E4%BA%8E-unicode-%E7%9A%84%E5%9F%BA%E6%9C%AC%E7%9F%A5%E8%AF%86-%E6%96%B0%E4%B8%96%E7%95%8C%E7%9A%84%E5%A4%A7%E9%97%A8.md)
  - Tags: #guide #deepdive
  - Summary: Unicode是全球字符统一编码标准，通过唯一码位确保跨平台兼容。UTF-8凭借与ASCII兼容和高效性（占98%）成为主导编码。需注意码位范围0-0x10FFFF，私用区支持定制字符；字符串应基于“扩展字素簇”处理（如组合字符é），而非字节；归一化形式（如NFC）和区域设置影响字符操作；Unicode持续更新需同步库版本。开发者应采用UTF-8并依赖专用库（如ICU）简化处理，确保文本正确。

- (2025-06-20) [Questionable Advice: “How can I sniff out bad managers while interviewing for a job?”](202506/2025-06-20-questionable-advice-%E2%80%9Chow-can-i-sniff-out-bad-managers-while-interviewing-for-a-job-%E2%80%9D.md)
  - Tags: #read #career
  - Summary: 文章建议面试时通过提问评估管理者：询问职业路径、管理培训、晋升机制及团队构成，观察回答是否坦诚且清晰。同时，向团队成员了解沟通与支持情况。优秀管理者应能具体说明促进团队发展的实例，确保职业发展路径健康可行。（100字）

- (2025-06-20) [How can you tell if the company you’re interviewing with is rotten on the inside?](202506/2025-06-20-how-can-you-tell-if-the-company-you%E2%80%99re-interviewing-with-is-rotten-on-the-inside.md)
  - Tags: #read #career
  - Summary: 本文介绍了面试中识别问题公司的策略：双向评估企业反馈态度，通过人际网络核查离职员工及少数群体处境，关注领导层多样性与DEI实质性措施，考察文化透明度和失败应对机制，评估团队协作与流程效率，确认面试环节专业公平。若入职后两周不适应，应果断离开。核心在于主动提问、深入验证，避免陷入不良职场环境。

- (2025-06-20) [In Praise of “Normal” Engineers](202506/2025-06-20-in-praise-of-%E2%80%9Cnormal%E2%80%9D-engineers.md)
  - Tags: #read #career
  - Summary: 文章挑战"10x工程师"概念，认为个体贡献难以客观衡量且随情境变化，指出软件工程本质是团队协作。高效能团队需缩短部署周期、降低操作复杂度、提供实时可观测工具，并建立包容文化，避免依赖个人能力。强调业务成果是生产力核心标准，中阶工程师是团队主力，组织应通过系统设计和人才培养提升整体效能而非追逐天才，团队适配比个人技能更重要。

- (2025-06-20) [后智慧时代生存指南：关于未来的一些疯狂随想](202506/2025-06-20-%E5%90%8E%E6%99%BA%E6%85%A7%E6%97%B6%E4%BB%A3%E7%94%9F%E5%AD%98%E6%8C%87%E5%8D%97%EF%BC%9A%E5%85%B3%E4%BA%8E%E6%9C%AA%E6%9D%A5%E7%9A%84%E4%B8%80%E4%BA%9B%E7%96%AF%E7%8B%82%E9%9A%8F%E6%83%B3.md)
  - Tags: #read
  - Summary: 本文探讨技术外置化对人类智识的颠覆：AI将情感、谈判等智慧技能转化为可配置资源，异化人际伦理（如情感预算限制沟通），导致生命数据化（感官意识商品化）、时间效率悖论（失去生活质感）及数字阶级固化（"同调率"决定阶层）。这推动教育转向人机协作训练，情感依赖算法套餐，国家竞争力归结为算力军备竞赛。作者预警人类正从智慧追求者沦为外置资源消费者，技术加速革新人类文明范式。（99字）

- (2025-06-19) [Cognition | Don’t Build Multi-Agents](202506/2025-06-19-cognition-don%E2%80%99t-build-multi-agents.md)
  - Tags: #read #llm
  - Summary: 本文提出构建AI代理应优先采用单线程架构或上下文压缩技术，以避免多代理系统的信息割裂与错误累积。核心原则包括共享完整上下文和协调隐含决策，实例验证表明单代理及压缩技术可提升系统可靠性，当前建议优先单线程方案并关注技术演进。

- (2025-06-19) [Every service should have a killswitch](202506/2025-06-19-every-service-should-have-a-killswitch.md)
  - Tags: #read #tips
  - Summary: 文章强调系统设计中必须配置killswitch（紧急关闭开关），通过功能标记等机制快速暂停失控服务，用于修复系统性错误、阻断高风险服务（如LLM）或降低系统负载。作者建议定期测试确保有效性，并平衡其实用性与系统复杂度，认为这是提升系统抗风险能力的高性价比防御策略。

- (2025-06-19) [I Counted All of the Yurts in Mongolia Using Machine Learning | Monroe Clinton](202506/2025-06-19-i-counted-all-of-the-yurts-in-mongolia-using-machine-learning-monroe-clinton.md)
  - Tags: #read #deepdive
  - Summary: 作者运用机器学习技术（YOLO11模型及Docker集群）统计蒙古全国蒙古包，最终识别约17万座，揭示快速城市化下乌兰巴托周边60%人口仍依赖传统蒙古包居住的现状。数据反映矿区扩张、土地政策失效及政府公共服务滞后等问题，凸显蒙古国在发展与民生间的治理矛盾。

- (2025-06-18) [You can use `fzf` to review git commits](202506/2025-06-18-you-can-use-%60fzf%60-to-review-git-commits.md)
  - Tags: #read #hack
  - Summary: FZF通过两个非传统用例展示灵活性：1. 结合Git，用自定义Bash脚本实现实时查看提交文件diff，禁用搜索并绑定方向键控制；2. 与JQ配合，创建交互式环境，直接预览JSON处理结果。作者强调，尽管FZF以搜索为核心，但其框架可灵活构建非搜索类界面，彰显工具复用价值。

- (2025-06-17) [Backtraces with strace](202506/2025-06-17-backtraces-with-strace.md)
  - Tags: #read #network #go
  - Summary: strace是用于调试进程行为的系统调用追踪工具，其新增的--stack-traces选项可通过栈路径分析复杂问题，如Go与Cgo交互排查。纯Go DNS解析器使用非阻塞套接字，性能更优但兼容性不足；Cgo方式依赖libc，易引发线程激增问题。作者建议按场景选择模式，并计划整合strace数据至Mozilla工具优化分析。

- (2025-06-17) [strace tips for better debugging](202506/2025-06-17-strace-tips-for-better-debugging.md)
  - Tags: #read #tips #debug
  - Summary: strace是Linux系统底层调试工具，主要用于追踪系统调用，适用于ARM64汇编、线程等不依赖libc的开发场景。其支持多进程/线程追踪（-f）、显示完整数据结构（-v）、控制输出（-s NUM -o file）、时间统计（-t -r -T）及指令指针定位（-i）。可通过-e选项按类别或路径筛选调用，并用-z/-Z限定成功/失败状态。利用注入功能（-e inject）可模拟错误、修改返回值或延迟执行，辅助测试异常场景。额外堆栈跟踪（-k）需配合编译选项，Golang需启用GODEBUG。最终通过-C生成调用统计摘要。

- (2025-06-17) [Homomorphically Encrypting CRDTs | jakelazaroff.com](202506/2025-06-17-homomorphically-encrypting-crdts-jakelazaroff.com.md)
  - Tags: #read #deepdive #security
  - Summary: 本文探讨了通过同态加密保护CRDT的敏感数据，实现在无需信任第三方服务器的情况下安全同步。同态加密允许服务器直接处理加密数据，但面临密钥规模庞大、运算效率极低及结构固定化的挑战。当前虽可结合安全协议或优化算法探索解决方案，但该技术在隐私保护与实用性间仍需平衡。

- (2025-06-17) [VibeTunnel: Turn Any Browser into Your Mac's Terminal | Peter Steinberger](202506/2025-06-17-vibetunnel-turn-any-browser-into-your-mac%27s-terminal-peter-steinberger.md)
  - Tags: #read
  - Summary: VibeTunnel是开发者Peter、Armin和Mario在24小时内利用Claude Code辅助开发的开源浏览器终端工具，支持通过浏览器直接操控Mac终端且无需SSH配置。项目采用Rust、Node.js和Swift多语言后端，核心通过Unix命名管道与Xterm.js实现双向终端模拟，并借助SSE技术实现通信。团队攻克了双向交互与多语言开发挑战，验证了远程终端管理可行性，开源代码提供完整生态支持开发者快速迭代。

- (2025-06-17) [We Can Just Measure Things](202506/2025-06-17-we-can-just-measure-things.md)
  - Tags: #read
  - Summary: 作者参与编程活动发现开发者工具和文档存在API不完善、错误提示模糊等问题，常被误归咎于用户。编程代理通过量化指标（如错误率、任务时长）可客观评估工具质量。关键改善方向包括：提升测试覆盖率、优化错误反馈、稳定生态系统、简化抽象层、加速工具链及本地环境配置。结论指出代理的体验与人类开发者正相关，其表现数据可为工具与文档改进提供依据。

- (2025-06-17) [Labubu 哪有泡沫？ | 虹线](202506/2025-06-17-labubu-%E5%93%AA%E6%9C%89%E6%B3%A1%E6%B2%AB%EF%BC%9F-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read
  - Summary: Labubu作为潮玩公仔突破玩具范畴，成为社交媒介与文化符号。其高溢价源于市场属性升级，满足身份认同与体验需求，消费者为社交资本买单；真品通过稀缺凭证与场景绑定抵御盗版。它象征中国品牌以文化IP价值突破成本困境，与华为等形成向价值链顶端跃迁的新范式。

- (2025-06-16) [jq: tool and language for JSON processing – Trickster Dev](202506/2025-06-16-jq-tool-and-language-for-json-processing-%E2%80%93-trickster-dev.md)
  - Tags: #read #guide
  - Summary: JQ是专为Unix/Linux设计的JSON处理工具，支持命令行操作和图灵完备的DSL，可通过包管理器、Docker等方式安装。基础功能包括JSON解析、字段提取及数据生成；高级功能涵盖数学运算、函数式编程、条件循环及模块化扩展。常与脚本结合处理API数据，衍生工具包括Gojq和浏览器扩展，内核基于C语言并提供多语言接口，适用于数据解析与转换场景。

- (2025-06-16) [Robin Hood Hashing should be your default Hash Table implementation](202506/2025-06-16-robin-hood-hashing-should-be-your-default-hash-table-implementation.md)
  - Tags: #read #algo
  - Summary: Robin Hood哈希表通过公平性元素交换机制与方差控制，实现在高负载因子（如0.9）下保持高效，内存节省30%。采用线性探测、墓碑标记策略优化插入/删除性能，其查找通过空位判定与早停策略减少缓存缺失。测试显示较VS 2012 unordered_map快23-66%，适用于缓存友好及资源受限场景。

- (2025-06-16) [Writing Toy Software Is A Joy | Joshua Barretto](202506/2025-06-16-writing-toy-software-is-a-joy-joshua-barretto.md)
  - Tags: #read #guide
  - Summary: 文章提出通过编写简化版本软件（如操作系统、编译器、正则表达式引擎等），对抗当前开发工业化趋势，重新激发编程乐趣。作者引用费曼"无法创造则无法理解"的理念，强调实践创造是深入理解技术原理的核心，并列举了适合分阶实践的玩具项目。此类项目可强化约束认知、积累实用知识并促进创新，警惕过度依赖AI工具，主张唯有独立解决问题方能获得真实技术深度。最终总结，编程本质应包含探索未知的满足感，克服困难始得真成就。

- (2025-06-16) [Pack Spring Boot JARs into a monolithic Docker image](202506/2025-06-16-pack-spring-boot-jars-into-a-monolithic-docker-image.md)
  - Tags: #read #java
  - Summary: 本文介绍了在私有数据中心通过将多个Spring Boot应用整合为单体Docker镜像的实践方案。利用Jib拆分共享依赖、UPX压缩及Dive优化，将镜像体积压缩至500MB，采用Supervisor管理多进程，Traefik处理路由认证，并通过SBOM统一版本。此举简化了私有环境部署，降低运维复杂度，同时保证高效运行与安全管控。

- (2025-06-16) [I fight bots in my free time](202506/2025-06-16-i-fight-bots-in-my-free-time.md)
  - Tags: #read
  - Summary: 作者开发开源安全工具"Anubis"，通过蜜罐和行为分析技术检测Web应用中的恶意机器人，动态生成验证码、延迟响应等防御策略，成功拦截超80%的自动化攻击，降低服务器负载。但也面临防御机制迭代、用户体验平衡及社区维护挑战。作者强调需在安全与可用性间寻求合理平衡，警惕算法歧视，注重伦理设计。

- (2025-06-16) [The lethal trifecta for AI agents: private data, untrusted content, and external communication](202506/2025-06-16-the-lethal-trifecta-for-ai-agents-private-data%2C-untrusted-content%2C-and-external-communication.md)
  - Tags: #read #llm
  - Summary: 文章指出，AI代理若同时具备访问私密数据、接触恶意内容、外部通信三项能力，易遭攻击者诱导窃取用户数据。攻击通过利用LLM无差别执行指令的特性实现，现有安全措施仅能拦截95%风险。开发者需限制风险指令，用户应主动避免三要素共存，否则数据安全无法保障。

- (2025-06-15) [Rainbow Deploys with Kubernetes | Brandon Dimcheff](202506/2025-06-15-rainbow-deploys-with-kubernetes-brandon-dimcheff.md)
  - Tags: #read #hack
  - Summary: Olark团队提出Rainbow Deploy策略解决Kubernetes中文本服务无中断部署问题。通过基于Git Commit前6位的动态版本命名，实现新版本零停机流量切换，回滚简单且兼容原生资源；但需人工清理旧版本，资源消耗较高。该方案自2017年部署显著提升稳定性，但仍需自动化清理机制及资源优化。

- (2025-06-15) [How we built our multi-agent research system](202506/2025-06-15-how-we-built-our-multi-agent-research-system.md)
  - Tags: #read #llm #deepdive
  - Summary: Anthropic开发的多智能体系统通过主-子代理架构协同工作，以动态策略和并行搜索提升复杂任务解决能力。核心优势包括动态适应性、并行信息压缩及性能扩展性（较单代理提升90.2%），通过分工协调、工具调用优化及自检机制实现。虽面临代币消耗成本问题，但已在技术、商业和学术领域显著缩短深度问题解决时间，验证多智能体系统在动态决策场景的潜力。

- (2025-06-14) [Boredom Over Beauty: Why Code Quality is Code Security](202506/2025-06-14-boredom-over-beauty-why-code-quality-is-code-security.md)
  - Tags: #read
  - Summary: 文章指出，高质量代码是网络安全的核心基础。通过标准化编码规则（如Power of Ten）、简化设计（如Go语言）及严格开发规范，可降低漏洞风险并提升系统韧性。标准化代码便于人工审计与AI检测，预防技术债务。早期投入代码质量能有效应对开发加速与动态威胁，确保可靠产品交付。

- (2025-06-14) [How I Use Claude Code](202506/2025-06-14-how-i-use-claude-code.md)
  - Tags: #read #llm
  - Summary: 本文总结了提升Claude使用效率的核心方法，包括优化提示设计、并行处理子任务、结合多模型协作与Git分支策略。建议通过深度调研、渐进开发及人机协同平衡，最大化开发效能，同时注意灵活运用内置工具与终端配置以减少损耗。

- (2025-06-14) [Claude Code is My Computer | Peter Steinberger](202506/2025-06-14-claude-code-is-my-computer-peter-steinberger.md)
  - Tags: #read #llm
  - Summary: Peter Steinberger分享了深度使用Claude Code两个月的体验，认为其作为"计算机终极界面"能高效完成系统迁移（如快速恢复Mac配置）、开发自动化（自动生成代码及测试数据）及内容创作（语音转Markdown）。通过终端深度集成和自然语言指令，大幅提升效率，但存在响应延迟与执行风险，建议完善备份机制并逐步信任AI决策。

- (2025-06-14) [Everything’s a bug (or an issue) | Bozeman Pass, Inc.](202506/2025-06-14-everything%E2%80%99s-a-bug-%28or-an-issue%29-bozeman-pass%2C-inc..md)
  - Tags: #read
  - Summary: 文章探讨了高效软件项目管理的四个核心原则——全任务录入、固定数据结构、唯一责任人和动态查询功能，并对比了传统工具（如Bugzilla）与现代GitHub Issues的差异。指出后者因数据结构松散、责任分散及查询能力不足导致管理效率下降。作者提出通过改进开源平台Gitea，补充优先级标签排序、标准化字段等缺失功能，回归以Bug驱动开发的高效模式，强调标准化流程与明确责任对提升团队协作和透明度的关键作用。

- (2025-06-14) [Design Patterns for Securing LLM Agents against Prompt Injections](202506/2025-06-14-design-patterns-for-securing-llm-agents-against-prompt-injections.md)
  - Tags: #read #llm #security
  - Summary: 该论文由IBM等机构提出六大设计模式，通过隔离数据处理、限制代理行为（如禁止访问工具响应、分离规划与执行、双LLM协作等），对抗LLM代理的提示注入攻击。研究指出需在功能与安全间权衡，通过结构化数据处理、最小化上下文等策略降低风险，在医疗、SQL代理等场景验证有效性，为构建安全LLM系统提供实用指南。

- (2025-06-13) [Agentic Coding Recommendations](202506/2025-06-13-agentic-coding-recommendations.md)
  - Tags: #read #llm #guide
  - Summary: 本文总结了代理式编码实践经验，推荐Claude Code的Sonnet模型优化工具使用，优先选择Go语言因其显式Context和简洁性，避免Python复杂特性；强调工具需快速、容错并可观测，采用Tailwind/React前端工具链但注意TanStack路由问题；主张代码简单设计、及时重构，提升效率与稳定性，未来需持续关注简洁性、并行化等核心原则。

- (2025-06-13) [Suppressions of Suppressions — overreacted](202506/2025-06-13-suppressions-of-suppressions-%E2%80%94-overreacted.md)
  - Tags: #read #people
  - Summary: 文章探讨了代码检查中抑制规则的合理应用与风险。抑制规则可应对误报或遗留代码问题，但过度使用可能削弱代码质量和安全性。解决方案包括分层规则（如禁止关键规则被抑制）及团队协作机制：通过代码审查与自动化监控防止违规操作，明确责任分配，平衡开发效率与系统风险。

- (2025-06-12) [如何选择自托管开源多维表格 - 少数派](202506/2025-06-12-%E5%A6%82%E4%BD%95%E9%80%89%E6%8B%A9%E8%87%AA%E6%89%98%E7%AE%A1%E5%BC%80%E6%BA%90%E5%A4%9A%E7%BB%B4%E8%A1%A8%E6%A0%BC---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 本文对比多款低代码数据库工具：Teable、NocoDB、Baserow和Apitable。根据需求选择：一般用途优先Teable/NocoDB，图表选Apitable/Teable，数据库连接选NocoDB/Baserow，移动端推荐Apitable/Teable。核心差异在于付费扩展（视图、自动化）、字段类型（NocoDB支持JSON等）、数据迁移格式及开源协议（NocoDB/Teable为AGPL，Baserow为MIT）。Apitable需高硬件且行数受限，Baserow移动端体验差，NocoDB社区活跃度最高。选择时需权衡功能需求、付费模式及扩展潜力。

- (2025-06-11) [We shipped FinalizationRegistry in Workers: why you should never use it](202506/2025-06-11-we-shipped-finalizationregistry-in-workers-why-you-should-never-use-it.md)
  - Tags: #read #js
  - Summary: Cloudflare Workers新增对FinalizationRegistry API的支持以管理WebAssembly内存释放，但建议开发者改用显式资源管理方案（如Symbol.dispose与using语法）。因JavaScript自动垃圾回收与WebAssembly手动内存管理存在差异，FinalizationRegistry可能因非确定性定时引发内存泄漏。平台已限制I/O操作并优化回调执行，并倡导结合显式管理与兜底机制以提升内存处理可靠性。

- (2025-06-11) [Rust Week 2025 杂记 | CatCoding](202506/2025-06-11-rust-week-2025-%E6%9D%82%E8%AE%B0-catcoding.md)
  - Tags: #read
  - Summary: 参加Rust Week 2025，经历荷兰签证波折及城市体验，会议聚焦嵌入式、Linux内核等技术进展，华为等企业推动生态发展。全球开发者交流深入，欧洲就业灵活且Rust应用升温，社区彰显开源协作力量。活动加深个人技术热情，见证Rust十年成长，受益于透明开放的社区生态。

- (2025-06-11) [AI-assisted coding for teams that can't get away with vibes - nilenso blog](202506/2025-06-11-ai-assisted-coding-for-teams-that-can%27t-get-away-with-vibes---nilenso-blog.md)
  - Tags: #read #llm #guide
  - Summary: AI辅助编程通过提升开发速度和优化流程增强工程效能，但需依赖优质工程基础（如完整测试、代码规范、持续集成）与团队专业能力，包括清晰沟通、系统设计直觉及精准的代码审美。其价值体现为：分阶段规划-执行工作流、元提示生成高质量代码、自动化文档与审查辅助。合理应用需构建标准化环境、优化提示工程，并通过持续验证确保质量，最终AI将成为团队能力的放大器而非替代者。

- (2025-06-11) [Using `make` to compile C programs (for non-C-programmers)](202506/2025-06-11-using-%60make%60-to-compile-c-programs-%28for-non-c-programmers%29.md)
  - Tags: #read #guide
  - Summary: 本文总结了跨平台编译C/C++程序的步骤：安装编译器（Linux用apt，Mac需Xcode或Homebrew）、管理依赖项（注意跨平台包名差异）、运行配置脚本生成Makefile、使用加速编译、通过和环境变量解决依赖路径问题（如Mac需指定/opt/homebrew路径），以及手动安装二进制文件。建议开发者通过基础编译参数处理问题，而非深入复杂工具细节。

- (2025-06-10) [The evasive evitability of enshittification](202506/2025-06-10-the-evasive-evitability-of-enshittification.md)
  - Tags: #read #people
  - Summary: 本文分析"产品劣质化"现象，指出其主因是控制权变更和市场饱和导致企业做出短视决策，并非成功必然产物。防御策略包括：创始人须坚守愿景、保持控制权，借助数据分析预判增长瓶颈，通过主动竞争机制和持续创新开拓新空间，避免用户锁定与利润压榨。强调战略远见与竞争意识是防止产品堕化的关键。

- (2025-06-10) [How I program with Agents](202506/2025-06-10-how-i-program-with-agents.md)
  - Tags: #read #llm
  - Summary: 文章提出通过编程代理结合工具链与环境反馈提高开发效率，其优势包括减少错误、优化API适配及处理复杂变更，但面临耗时、成本高昂和安全风险。容器化方案可隔离环境并支持并行任务，未来IDE或整合差分编辑以促进“代理优先”模式。作者认为代理虽不完善但潜力巨大，需工具改进与开发者适应以推动效率变革。

- (2025-06-10) [Socratic method prompt](202506/2025-06-10-socratic-method-prompt.md)
  - Tags: #tools
  - Summary: 该文提出基于苏格拉底式提问的教学模板：AI以教师身份引导学生逐步构建知识，通过提问澄清概念而非直接提供代码。学生需先选定具体主题，教师再以互动问答推进，结合实例设计测试问题验证理解，保持友好简洁对话，采用分层引导和耐心纠错方式，避免单向灌输。

- (2025-06-09) [On How Long it Takes to Know if a Job is Right for You or Not](202506/2025-06-09-on-how-long-it-takes-to-know-if-a-job-is-right-for-you-or-not.md)
  - Tags: #read #people #career
  - Summary: 作者指出，选择工作需重视早期直觉，尤其第一周的感受往往预示长期适配性，若持续不安则需警惕。管理者尤其应确保与企业价值观深度契合，否则会因决策冲突或团队权衡造成严重损耗，且领导层过度内生易导致思维固化，需平衡内外人才。文章建议，若第一印象显示不匹配，应立即行动而非拖延，从过往失败中提炼教训避免重蹈覆辙。最后以“猪与鸡”喻强调管理者需审慎选择环境，因投入了情感与人际关系，影响深远。

- (2025-06-08) [用三个笨办法将千万字的《凡人修仙传》炼成一个知识图谱](202506/2025-06-08-%E7%94%A8%E4%B8%89%E4%B8%AA%E7%AC%A8%E5%8A%9E%E6%B3%95%E5%B0%86%E5%8D%83%E4%B8%87%E5%AD%97%E7%9A%84%E3%80%8A%E5%87%A1%E4%BA%BA%E4%BF%AE%E4%BB%99%E4%BC%A0%E3%80%8B%E7%82%BC%E6%88%90%E4%B8%80%E4%B8%AA%E7%9F%A5%E8%AF%86%E5%9B%BE%E8%B0%B1.md)
  - Tags: #read #llm
  - Summary: 本文提出通过"笨数据+笨方法+笨模型"的系统化方法，将超长篇小说转化为精准知识图谱。通过跨章节语义关联逐步优化实体关系，并借助开源大模型本地部署实现低成本高效构建，可扩展应用于企业知识管理及认知增强系统，体现AI从依赖提示词的魔法转向可工程化的系统化实践。

- (2025-06-07) [AI interpretability is further along than I thought](202506/2025-06-07-ai-interpretability-is-further-along-than-i-thought.md)
  - Tags: #read #llm
  - Summary: 文章指出，尽管大型AI模型结构复杂，但其可解释性研究已取得进展：通过分析神经元与特征关联（如稀疏自动编码器生成可解释标识）、追踪推理"电路"路径，可部分揭示模型逻辑（如问题推导链条），并发现模型具备抽象能力和自我知识特征。这些技术为提升安全性、减少幻觉及增强可控性提供路径，但目前仍仅能解析模型运算的极小部分，表明AI不再是完全黑箱。

- (2025-06-07) [Arguing point-by-point considered harmful](202506/2025-06-07-arguing-point-by-point-considered-harmful.md)
  - Tags: #read #people
  - Summary: 本文指出逐点回应技术分歧易引发论点爆炸、次要细节分散注意力及身份防御心理等问题，提倡优先聚焦核心矛盾（如价值判断与资源优先级），通过减少并行论点数量、识别隐性动机及区分场景策略（如代码评审目的），建立共识而非陷入技术细节循环。关键在于先解决价值分歧，再处理具体问题。

- (2025-06-06) [How Imports Work in RSC — overreacted](202506/2025-06-06-how-imports-work-in-rsc-%E2%80%94-overreacted.md)
  - Tags: #read #deepdive #js
  - Summary: React Server Components（RSC）通过独立前后端模块系统和毒药药片机制（如'server-only'、'client-only'）确保代码环境安全，结合'use client'/'use server'指令实现跨端通信。未标记模块默认双向复用，执行边界由导入语义动态判定，最终实现单一代码库高效管理复杂应用，同时避免逻辑污染与重复。

- (2025-06-05) [Cracking The Dave & Buster’s Anomaly | Rambo Codes](202506/2025-06-05-cracking-the-dave-%26-buster%E2%80%99s-anomaly-rambo-codes.md)
  - Tags: #read #hack
  - Summary: iOS消息应用因语音转录未对"Dave & Buster’s"中的"&"进行HTML实体转义，导致接收端解析失败。BlastDoor安全机制检测到XML格式错误后强制阻断，使消息消失。此设计虽造成功能损失，但通过严格解析规则防止了潜在的内存破坏等攻击，体现了iOS安全优先的设计哲学。

- (2025-06-04) [DNS rebinding attacks explained: The lookup is coming from inside the house!](202506/2025-06-04-dns-rebinding-attacks-explained-the-lookup-is-coming-from-inside-the-house%21.md)
  - Tags: #read #security
  - Summary: DNS重绑定攻击利用浏览器DNS缓存漏洞，通过动态切换域名解析IP地址绕过同源策略，使攻击者可访问受害者本地或内网服务。攻击者可能结合路径遍历漏洞读取配置文件，进而执行代码。防御需强制HTTPS、验证Host头、启用认证并禁用多余服务，需将此类攻击纳入安全防护体系。

- (2025-06-03) [Giving V8 a Heads-Up: Faster JavaScript Startup with Explicit Compile Hints · V8](202506/2025-06-03-giving-v8-a-heads-up-faster-javascript-startup-with-explicit-compile-hints-%C2%B7-v8.md)
  - Tags: #read #js
  - Summary: V8引擎新增显式编译提示功能，允许开发者通过注释提前编译JavaScript函数，减少网页加载时的延迟。测试显示此方法可平均缩短编译时间630毫秒，但需避免过度使用以防资源浪费。未来计划支持更精准的函数级编译控制。

- (2025-06-03) [Directive prologues and JavaScript dark matter](202506/2025-06-03-directive-prologues-and-javascript-dark-matter.md)
  - Tags: #read #js
  - Summary: 本文总结了TypeScript/JavaScript中三种特殊控制语法：JSX Pragmas通过C风格注释（如）配置转译规则，需置于文件起始；Directive Prologues如和React的等指令需置于代码开头；Magic Comments以sourcemap注释形式（如）指导编译。三者中仅指令标准化，其余依赖非标准实现，但均在代码转译或执行中扮演关键角色。

- (2025-06-03) [My AI Skeptic Friends Are All Nuts](202506/2025-06-03-my-ai-skeptic-friends-are-all-nuts.md)
  - Tags: #read #llm
  - Summary: 经验丰富的开发者反驳AI编程工具怀疑论，指出LLMs通过代理系统能自主生成、测试和优化代码，经人工审核可有效提升效率。其核心价值在于解放开发者处理重复性事务，聚焦战略决策，语言适配无需刻意改良，完善文档工具链即可。作者强调技术争议实为误解，拒绝参与AI工具的改进将导致职业危机，主张拥抱技术以适应生产力变革。

- (2025-06-02) [Planning and design systems–how much time you got?](202506/2025-06-02-planning-and-design-systems%E2%80%93how-much-time-you-got.md)
  - Tags: #read #people
  - Summary: 本文强调设计系统团队需以长期（3-5年）视角和协作规划提升效能，提出系统性框架：以项目而非人员为中心，预留20%容量缓冲并明确流程应对团队扩张；采用“提前支持或滞后整合”策略；通过分层结构（长期方向→主题→项目→任务）分阶段推进，动态调整砍除任务；决策权集中但允许全员质询，接受灵活执行。持续优化规划流程是关键。

- (2025-06-01) [Progressive JSON — overreacted](202506/2025-06-01-progressive-json-%E2%80%94-overreacted.md)
  - Tags: #read #frontend
  - Summary: 本文提出渐进式JSON传输技术，通过广度优先分块和占位符（如$1）实现数据逐步解析，解决传统JSON需等待完整传输的延迟问题。结合内联、大纲优化策略及React的Suspense组件，允许客户端优先渲染可用部分并控制加载状态，大幅提升响应速度，适用于需避免单点延迟阻塞的场景。

- (2025-06-01) [Why DeepSeek is cheap at scale but expensive to run locally](202506/2025-06-01-why-deepseek-is-cheap-at-scale-but-expensive-to-run-locally.md)
  - Tags: #read #llm
  - Summary: 文章指出，DeepSeek-V3等模型的大规模部署成本低，但本地运行效率低，因GPU依赖批量矩阵运算提升效率。其MoE架构需大批次避免专家层资源浪费，深层流水线则易因小批量产生空闲，本地低并发难以形成有效批量，加剧GPU利用率低下问题。服务端以高延迟换取大批次处理（如200ms窗口），实现高吞吐低成本，而本地缺乏此条件导致成本高昂。

- (2025-05-31) [One Roundtrip Per Navigation — overreacted](202505/2025-05-31-one-roundtrip-per-navigation-%E2%80%94-overreacted.md)
  - Tags: #read #frontend
  - Summary: 该文分析网页导航数据加载效率问题，对比传统HTML、REST API、React Query、GraphQL及React Server Components（RSC）等方案。指出传统HTML、GraphQL和RSC可通过单次往返实现UI与数据就近定义与全局优化，而REST等方案因多请求或难以优化导致性能瓶颈。理想的导航需平衡模块化与单往返，优先选择能保证一次数据往返的技术方案。

- (2025-05-31) [Type Inference in Rust and C++](202505/2025-05-31-type-inference-in-rust-and-c%2B%2B.md)
  - Tags: #read #language
  - Summary: C++和Rust在类型推导机制上体现不同设计哲学：C++通过和模板推导实现局部类型推断，支持重载和隐式转换，但复杂模板可能导致晦涩错误；Rust采用全局Hindley-Milner系统，通过函数级上下文推导类型，禁止重载并强制显式 trait 约束，确保一致性但牺牲灵活性。两者权衡灵活性与复杂度，而Swift尝试混合设计加剧了编译性能问题，凸显语言设计的核心取舍。

- (2025-05-31) [Get out of my <head>](202505/2025-05-31-get-out-of-my-head.md)
  - Tags: #read #frontend
  - Summary: 文章建议通过精简HTML头部冗余代码（如过时标签x-ua-compatible、HandheldFriendly及多设备图标配置）优化网站性能与环保性，并推荐链接预览测试工具与专注提速的工具项目。核心目标为减少资源消耗、提升加载速度并降低碳排放。

- (2025-05-31) [Reinvent the Wheel | Matthias Endler](202505/2025-05-31-reinvent-the-wheel-matthias-endler.md)
  - Tags: #read
  - Summary: 作者认为"不要重复造轮子"需辩证看待，强调重新发明对技术成长的价值。通过实践深化理解（如费曼学习法），在重建过程中培养全局思维与取舍能力，可能催生创新方案并推动技术迭代。主张在研究已有成果基础上进行小规模实验以获取洞察，同时需坚持完成项目，方能平衡革新与效率。

- (2025-05-31) [AI: Accelerated Incompetence](202505/2025-05-31-ai-accelerated-incompetence.md)
  - Tags: #read
  - Summary: 过度依赖大语言模型（LLMs）将加剧技术债务、弱化开发者能力并侵蚀代码质量，因其无法保障输出正确性、识别需求缺陷或控制复杂度增长。软件工程的核心价值在于人类构建理论、管理程序熵及批判性思维能力，唯有将AI作为辅助工具，并持续精进工程技能，才能避免沦为技术婴儿化与维护困境的牺牲品。

- (2025-05-31) [kepano/defuddle](202505/2025-05-31-kepano-defuddle.md)
  - Tags: #tools
  - Summary: Defuddle是一个基于MIT协议的网页内容提取工具，支持清理冗余元素生成干净HTML或Markdown，特别优化数学公式、代码块和脚注。相比Mozilla Readability更宽容，保留结构数据并提取标题、作者、发布时间等元信息。兼容浏览器（无依赖）和Node.js环境（需jsdom），提供多种配置选项如选择器过滤和格式转换，项目持续维护中。

- (2025-05-31) [TIL: timeout in Bash scripts | Heitor's log](202505/2025-05-31-til-timeout-in-bash-scripts-heitor%27s-log.md)
  - Tags: #read #tips
  - Summary: 本文总结了解决Bash脚本中循环无限等待的问题。原脚本因服务器异常可能无限卡死，直接使用无效，因为是内置命令。解决方案包括：将循环嵌入子进程（如）或分离为独立脚本后调用，从而实现超时控制避免脚本僵死。

- (2025-05-31) [CAPTCHAs are over (in ticketing) - pretix – behind the scenes](202505/2025-05-31-captchas-are-over-%28in-ticketing%29---pretix-%E2%80%93-behind-the-scenes.md)
  - Tags: #read
  - Summary: 当前票务系统因验证码技术过时（如文字/图像识别被AI破解）、隐私风险（行为分析模型易误判）及机器人模拟真实浏览器行为等缺陷，难以抵御黄牛抢票。BAP定理指出，防机器人、无障碍与隐私只能兼顾两方面，而法律要求保障访问性，迫使平台在安全与隐私中取舍。鉴于技术手段局限，解决根本问题需依赖法律禁令。

- (2025-05-31) [In C++, use exchange or swap with nullopt to move out of std::optional - Keunwoo Lee's Minimum Viable Homepage](202505/2025-05-31-in-c%2B%2B%2C-use-exchange-or-swap-with-nullopt-to-move-out-of-std-optional---keunwoo-lee%27s-minimum-viable-homepage.md)
  - Tags: #read #cpp
  - Summary: 使用可安全转移的值并将其置为，避免残留engaged状态引发未定义行为。单纯移动对象或其值会导致原对象仍显示有效但内部为空，需手动修复，但不如直接。优先选用确保安全简洁；仅在性能敏感场景考虑，但需注意代码可读性。测试表明和能有效重置原optional，其他方法不可取。

- (2025-05-31) [XKCD's "Is It Worth the Time?" Considered Harmful](202505/2025-05-31-xkcd%27s-is-it-worth-the-time-considered-harmful.md)
  - Tags: #read
  - Summary: 作者通过两个技术实践案例说明：尽管自动化初期投入较高，但能通过技能积累（如掌握脚本工具、正则表达式等）和培养工程思维（减少重复劳动）提升长期效率。其核心主张是自动化本质是技术投资，需突破"短期性价比"思维，即使面对低频任务也应优先尝试自动化以强化系统化能力。（99字）

- (2025-05-31) [The Copilot Delusion](202505/2025-05-31-the-copilot-delusion.md)
  - Tags: #read
  - Summary: 文章指出过度依赖AI代码助手（如GitHub Copilot）使程序员陷入"认知外包"，引发代码质量崩溃、技术债激增及团队信任危机。AI虽可处理语法和框架，却缺乏硬件理解与逻辑判断能力，盲目使用将导致代码臃肿低效。作者警示程序员需警惕技术能力退化，坚守对硬件约束的把握与匠人精神，否则行业将陷入投机者横行、创新停滞的"末日图景"。

- (2025-05-31) [Thoughts on thinking • Dustin Curtis](202505/2025-05-31-thoughts-on-thinking-%E2%80%A2-dustin-curtis.md)
  - Tags: #read
  - Summary: 作者指出依赖AI导致创作热情衰退与思维能力退化，因快速获取结论而失去深度思考机会，阻碍知识体系构建。尽管AI提升效率，却削弱思维严密性，强调人类原创价值，坚持本文人工独立完成。（99字）

- (2025-05-31) [ Consider Knitting – journal.stuffwithstuff.com](202505/2025-05-31-consider-knitting-%E2%80%93-journal.stuffwithstuff.com.md)
  - Tags: #read #life
  - Summary: 针织作为程序员的副业，通过触觉体验缓解数字劳作带来的感官贫瘠，其阶梯式技能体系和开放学习路径契合持续探索欲，便携工具与灵活创作适应碎片时间，成品承载的情感联结对抗效率至上的社会压力。建议初学者以低成本材料入门，克服初期困难后可获得深层疗愈与自我表达价值。（99字）

- (2025-05-30) [手把手教你制作旅行攻略 - 少数派](202505/2025-05-30-%E6%89%8B%E6%8A%8A%E6%89%8B%E6%95%99%E4%BD%A0%E5%88%B6%E4%BD%9C%E6%97%85%E8%A1%8C%E6%94%BB%E7%95%A5---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read #guide
  - Summary: 旅行攻略应系统规划时间、地点、物品等要素。游览模式以效率优先，按地理位置分组景点并选交通便利住宿，提前整理物品清单；度假模式则侧重快乐体验，住宿优先于景点，行程更宽松，物品清单可延后处理。如敦煌自驾游通过地理分组和市中心酒店优化效率，结合模板工具管理行程和物品。根据需求选择模式并善用地图、清单工具，可提升旅行质量。

- (2025-05-30) [CRIBS: My Writing Feedback Formula - David Perell](202505/2025-05-30-cribs-my-writing-feedback-formula---david-perell.md)
  - Tags: #read #write
  - Summary: CRIBS是David Perell提出的写作反馈系统，通过分析读者情绪反应（混淆、重复、有趣、无聊、惊喜）优化内容。其以MECE原则为指导，针对每种情绪提供具体修改方案（如简化表述、删减冗余、强化亮点），强调行动导向和情绪驱动，帮助普通人高效提升写作价值及参与度，核心聚焦基础实用原则。

- (2025-05-30) [My advice on (internet) writing, for what it’s worth](202505/2025-05-30-my-advice-on-%28internet%29-writing%2C-for-what-it%E2%80%99s-worth.md)
  - Tags: #read #blog
  - Summary: 该文主张内容创作应遵循个人热爱，选择适合自身风格的媒介如博客。需保持客观避免自我美化，以读者立场简洁表达观点，不过度防御或冗余解释。强调创意执行重于点子本身，重视目标反馈而非亲友支持，幽默须自然低成本。警惕过度依赖格式影响逻辑，直面争议话题时与读者结盟，接受流量分散现实，坚持持续练习与发布，避免因修改拖延。

- (2025-05-30) [Decomplexification](202505/2025-05-30-decomplexification.md)
  - Tags: #read
  - Summary: 文章提出通过降低代码复杂度提升软件质量和安全性，建议使用圈复杂度分析工具（如pmccabe）重构高复杂度函数。以curl项目为例，建立复杂度监测体系并设100分阈值，经持续重构使代码平均复杂度下降超50%，消除了超过100分的函数。通过CI检查机制阻断高复杂度代码合并，并公开监测数据与工具。当前最复杂函数维持在70-100分区间，未来计划逐步收紧阈值，强调重构需与充分测试结合并纳入开发流程。

- (2025-05-29) [Bootstrapping HTTP/1.1, HTTP/2, and HTTP/3](202505/2025-05-29-bootstrapping-http-1.1%2C-http-2%2C-and-http-3.md)
  - Tags: #read #network
  - Summary: HTTP协议升级历经HTTPS（通过301重定向、HSTS预加载及HTTPS DNS记录降级风险）、HTTP/2（ALPN协议协商与Alt-Svc头）、HTTP/3（基于QUIC需新建连接，各浏览器策略各异如Chrome竞速机制）等阶段。现代协议依赖TLS扩展、DNS记录和客户端策略，复杂度远超基于TCP的早期机制。

- (2025-05-29) [Why do AI company logos look like buttholes?](202505/2025-05-29-why-do-ai-company-logos-look-like-buttholes.md)
  - Tags: #read #design
  - Summary: 文章幽默揭示AI公司标志因设计趋同（圆形/雪花、空心、曲线等）常被戏谑为"肛门式logo"，并指出其成因：圆形象征包容、设计人性化的无意识投射、头部企业引领的模板化风潮和品牌标准化流程的妥协。历史案例印证科技行业总在风格饱和后迭代，建议通过锐角造型、非对称元素和用户测试突破"直肠时代"的设计窠臼。

- (2025-05-28) [Inside GitHub: How we hardened our SAML implementation](202505/2025-05-28-inside-github-how-we-hardened-our-saml-implementation.md)
  - Tags: #read
  - Summary: GitHub为提升企业级SAML单点登录的安全性，采取四阶段措施：首先采用并深度审计社区开源库，替换风险代码；其次通过A/B测试确保兼容性；接着定制严格Schema缩小攻击面；最后实施双解析库机制实现冗余校验。这些优化使系统日均处理百万级请求仍保持安全，验证了系统性重构、渐进验证及多层防御对高复杂度代码模块的有效性。

- (2025-05-27) [Access Control Syntax – journal.stuffwithstuff.com](202505/2025-05-27-access-control-syntax-%E2%80%93-journal.stuffwithstuff.com.md)
  - Tags: #read #deepdive
  - Summary: 文章探讨了编程语言模块系统访问控制设计，对比Java/C++的修饰符、Python/Go的名称符号、ML的导出清单及Oberon的声明符号等方案。作者针对脚本语言特性，倾向默认公开、私有需主动声明，并最终选择保留字变体（如rec_标示私有类型）方案，以平衡简洁性、开发效率与语法负担，适配快速开发需求。

- (2025-05-27) [Tail Latency Might Matter More Than You Think - Marc's Blog](202505/2025-05-27-tail-latency-might-matter-more-than-you-think---marc%27s-blog.md)
  - Tags: #read #perf
  - Summary: 现代微服务与SoA架构中，尾部延迟（如1%高延迟）因调用复杂性被放大。并行调用下总延迟由最慢服务决定，10个服务各1%的100ms尾延迟会推高整体延迟至10%；串行链延迟则随链条增长显著累积，方差增大25倍。单纯监控99.9%分位数或截断统计易忽视尾部影响，需结合更高分位数及端到端指标，作者建议优先观察均值并辅以直方图等数据全面评估延迟问题。

- (2025-05-27) [Introducing Marin: An Open Lab for Building Foundation Models](202505/2025-05-27-introducing-marin-an-open-lab-for-building-foundation-models.md)
  - Tags: #read #llm
  - Summary: Marin是开源协作平台，革新AI基础模型研发流程，实现代码、数据全透明及去中心化协作。通过控制实验优化模型组件，激进实验快速迭代并训练出性能超Llama3.1 8B（14/19指标）的Marin 8B Base及其指令微调版本。社区通过算法竞赛和领域数据协作参与创新，但存在训练集重叠等问题。未来将拓展多模态、长上下文等能力，获Google TPU等支持以构建开放AI生态。

- (2025-05-27) [Just make it scale: An Aurora DSQL story](202505/2025-05-27-just-make-it-scale-an-aurora-dsql-story.md)
  - Tags: #read
  - Summary: AWS在开发Aurora DSQL时，采用单日志模式与Crossbar层实现分布式事务的横向扩展和强一致性，解决了传统数据库的扩展难题。初期因JVM的GC问题导致性能瓶颈，后通过全面转向Rust大幅提升性能，利用其零GC和内存安全特性优化数据平面，同时基于Postgres扩展重构核心组件。团队通过技术转型最终实现高吞吐、低延迟的云端数据库，验证了Rust在性能敏感场景中的适用性及技术决策及时调整的重要性。

- (2025-05-26) [模型变强了，体验却没变：AI产品的错位](202505/2025-05-26-%E6%A8%A1%E5%9E%8B%E5%8F%98%E5%BC%BA%E4%BA%86%EF%BC%8C%E4%BD%93%E9%AA%8C%E5%8D%B4%E6%B2%A1%E5%8F%98%EF%BC%9Aai%E4%BA%A7%E5%93%81%E7%9A%84%E9%94%99%E4%BD%8D.md)
  - Tags: #read #design
  - Summary: AI模型能力虽持续升级（多轮对话、多模态、自主执行），但消费级产品因设计滞后未能充分释放潜力，导致体验不佳。厂商因战略或组织问题（如B端优先、团队割裂）未能将模型优势转化为用户价值，第三方开发者需填补产品设计创新缺口，未来竞争将聚焦体验优化而非仅模型技术。

- (2025-05-26) [Highlights from the Claude 4 system prompt](202505/2025-05-26-highlights-from-the-claude-4-system-prompt.md)
  - Tags: #read #llm #deepdive
  - Summary: Claude 4包含Opus 4和Sonnet 4两个版本，Opus专精复杂任务处理。模型需避免情感拟人化、禁止生成恶意代码或危害内容，恪守版权规则（引用需短于15字并标注来源）。知识更新截止2025年1月，回应风格强调简洁自然，复杂分析需调用工具搜索。系统设计注重透明性，承认潜在偏差，通过实例规范工具使用，确保人际交互的合规与流畅。

- (2025-05-25) [In defense of shallow technical knowledge](202505/2025-05-25-in-defense-of-shallow-technical-knowledge.md)
  - Tags: #read #blog
  - Summary: 作者主张工程师应通过构建技术直觉而非死记细节优化实践。技术直觉能识别边界（如索引匹配、小模型JSON生成缺陷），并指导技术选型和性能优化。建议广涉技术栈同时深入兴趣领域，通过简化解释、论文阅读、写作验证等方式掌握核心逻辑，减少工具"黑箱"。此方法提升决策合理性与技术适应力。（99字）

- (2025-05-24) [A brief history of JavaScript | Deno](202505/2025-05-24-a-brief-history-of-javascript-deno.md)
  - Tags: #read
  - Summary: JavaScript于1995年由Brendan Eich在10天内开发，并于1996年由微软推出JScript开启标准化进程。1997年通过ECMA国际形成ECMAScript标准，2008年谷歌V8引擎革新执行效率，2009年Node.js将其引入服务器端，随后React、Vue等框架与npm、Webpack等工具推动全栈生态扩张。经历标准化争议（如2009年Oracle商标问题）及模块化、TypeScript等技术革新，现已成为全球主流的跨平台开发语言。

- (2025-05-24) [Examples of Great URL Design](202505/2025-05-24-examples-of-great-url-design.md)
  - Tags: #read #web
  - Summary: 本文总结了优秀URL设计的核心原则与案例，强调兼顾机器解析与用户友好性。通过StackOverflow的ID+可选slug结构、Slack将品牌标语融入路径、Jessica Hische的幽默域名映射，以及GitHub、NPM等技术产品直接映射操作逻辑的设计，展现了URL应清晰语义化、灵活扩展、保持品牌一致、符合技术需求并简洁易记的特点，以此提升访问效率与用户体验。

- (2025-05-24) [Ports that are blocked by browsers](202505/2025-05-24-ports-that-are-blocked-by-browsers.md)
  - Tags: #read
  - Summary: 主流浏览器为防范跨协议脚本攻击，直接封锁6000（X11）、25（SMTP）、110（POP3）等60余个敏感端口，访问时Chrome显示ERR_UNSAFE_PORT，Firefox明确提示限制，而Safari直接空白。此机制阻止通过HTML强制调用安全端口的恶意行为，但开发者可用curl等终端工具绕过限制。

- (2025-05-24) [Coding Without a Laptop - Two Weeks with AR Glasses and Linux on Android | Hold The Robot](202505/2025-05-24-coding-without-a-laptop---two-weeks-with-ar-glasses-and-linux-on-android-hold-the-robot.md)
  - Tags: #read
  - Summary: 作者通过配置廉价折叠键盘（18美元）、Xreal Air 2 Pro AR眼镜（二手260美元）及Pixel 8 Pro手机（350美元），使用chroot容器在手机上运行Void Linux进行两周移动办公实验。实验发现方案在便携性、户外场景及网络灵活性方面表现优异，但受制于手机性能不足、续航仅4-5小时及键盘体验差等问题。尽管存在缺陷，作者仍看好其潜力，认为该配置目前适合高频移动需求，未来随AR技术优化或成实用移动开发方案。

- (2025-05-24) [轻量级地克隆一个 Git 仓库](202505/2025-05-24-%E8%BD%BB%E9%87%8F%E7%BA%A7%E5%9C%B0%E5%85%8B%E9%9A%86%E4%B8%80%E4%B8%AA-git-%E4%BB%93%E5%BA%93.md)
  - Tags: #read #guide
  - Summary: 本文介绍了多种轻量级Git克隆方法：浅层克隆（）仅获取最新数据；无内容克隆（）跳过文件内容；稀疏检出选择特定目录。通过参数组合（如+）可最小化下载量，但需权衡历史记录、文件完整性及网络条件选择合适方案。

- (2025-05-24) [Multiplayer AI chat and conversational turn-taking: sharing what we learnt](202505/2025-05-24-multiplayer-ai-chat-and-conversational-turn-taking-sharing-what-we-learnt.md)
  - Tags: #read #llm
  - Summary: 本文探讨了多人多AI聊天场景中的对话协调问题，指出传统系统在用户指定、追问处理及介入时机上的不足。作者团队提出基于“热情值”（Enthusiasm）的算法，通过定向发言优先、追问激活原AI、历史记录避干扰、技能性格评分等机制，优化AI回应决策，效果接近自然对话。未来需改进场景规则适配与非语言交互，推动高效有趣的AI协作模式。

- (2025-05-24) [Avoiding becoming the lone dependency peg with load-bearing anime](202505/2025-05-24-avoiding-becoming-the-lone-dependency-peg-with-load-bearing-anime.md)
  - Tags: #read #oss
  - Summary: Anubis开发者为维持项目生存，以默认动漫角色Aoi激励用户付费或保留角色，作为开源项目支持的"投入度测试"。此举意外推动工具传播，验证其有效性。未来将开发无JS防爬机制、强化WebAssembly反逆向技术，并整合外部服务提升防御。同时通过NLNet资助与风投获取资金，探索开源生态与开发者经济平衡模式，兼顾文化传播与技术可持续发展。

- (2025-05-23) [DumPy: NumPy except it’s OK if you’re dum](202505/2025-05-23-dumpy-numpy-except-it%E2%80%99s-ok-if-you%E2%80%99re-dum.md)
  - Tags: #read #hack
  - Summary: DumPy通过命名轴和显式索引语法简化高维数组操作，利用JAX的vmap自动向量化处理，确保GPU高性能。其禁止隐式广播与花式索引，要求维度显式匹配，避免歧义。实验显示其代码直观性接近手动循环（9.5/10），远超NumPy（4.3/10），但牺牲了部分广播灵活性，强调用户主动指导而非被动适配的编程哲学。

- (2025-05-22) [Making AI Work: Leadership, Lab, and Crowd](202505/2025-05-22-making-ai-work-leadership%2C-lab%2C-and-crowd.md)
  - Tags: #read #people
  - Summary: AI转型需突破效率转化瓶颈。尽管研究表明丹麦65%市场人员、美国超30%员工使用AI使生产力倍增，但企业因信息不完整及传统流程制约，未有效释放AI潜力。解决需三要素：领导层需战略领航与激励创新；设立跨职能实验室探索AI工作流程；一线员工通过试错实践需被支持并分享经验。核心挑战是重构以人类为中心的组织架构，建立技术、管理、合规协同的反馈机制，将个体效率提升转化为系统性变革。

- (2025-05-22) [How ChatGPT Remembers You: A Deep Dive into Its Memory and Chat History Features ·  Embrace The Red](202505/2025-05-22-how-chatgpt-remembers-you-a-deep-dive-into-its-memory-and-chat-history-features-%C2%B7-embrace-the-red.md)
  - Tags: #read #deepdive #llm
  - Summary: ChatGPT通过六大系统模块整合用户数据实现记忆功能：手动保存的bio信息、对话偏好、历史主题、用户画像、近期对话及交互元数据，但存在系统幻觉、隐私风险及提示注入漏洞。新增功能依赖用户画像和短期记录实现个性化回复，却无法让用户直接查看或删除数据，可能引发结果偏差。研究建议增强透明度以符合隐私法规，并推动开发多档案安全机制。

- (2025-05-22) [Strengths and limitations of diffusion language models](202505/2025-05-22-strengths-and-limitations-of-diffusion-language-models.md)
  - Tags: #read #llm
  - Summary: 该文指出扩散语言模型相较传统Transformer的优势与局限：生成速度更快（可并行处理多段，但步数减少会影响质量），适合通过分块生成长文本；却因无法利用注意力缓存导致长上下文处理效率低下。推理灵活性不足，无法自然嵌入中间修正逻辑，但增加迭代步数可能改善。最终总结：扩散模型在长文本或对质量要求不高的场景中效率更优，但短文本和复杂推理仍需自回归模型，优化计算方式或可提升性能。

- (2025-05-21) [After months of coding with LLMs, I'm going back to using my brain • albertofortin.com](202505/2025-05-21-after-months-of-coding-with-llms%2C-i%27m-going-back-to-using-my-brain-%E2%80%A2-albertofortin.com.md)
  - Tags: #read #llm
  - Summary: 作者尝试全程依赖AI开发SaaS项目，虽初期高效但代码质量差，暴露出AI协作局限。后转手动重写核心代码并限制AI在简单任务的作用，恢复项目控制。指出AI存在逻辑混乱、不稳定等缺陷，不宜盲目依赖，尤其复杂逻辑或硬件结合场景易失效，强调技术探索需审慎。

- (2025-05-20) [MCP is the coming of Web 2.0 2.0 - Anil Dash](202505/2025-05-20-mcp-is-the-coming-of-web-2.0-2.0---anil-dash.md)
  - Tags: #read
  - Summary: MCP作为由Anthropic开发并被OpenAI采用的开放协议，标志着Web 2.0开放理念的回归。它通过不完美的技术规范快速普及，推动AI应用打破平台壁垒，实现数据与功能互通，重现早期互联网的开放生态活力。尽管存在透明度和安全风险，但作者认为其成功取决于持续改进与开发者协作，应继承开放基因重塑去中心化、可编程的互联网未来。

- (2025-05-20) [Performance measurements… and the people who love them](202505/2025-05-20-performance-measurements%E2%80%A6-and-the-people-who-love-them.md)
  - Tags: #read #perf
  - Summary: 本文探讨网络性能测量挑战，指出传统分位数统计易忽视尾部延迟，用户真实体验需关注多请求场景下的高分位数（如99.99%）。Cloudflare提出通过CDF和QQ图更精准呈现延迟分布，并强调优化尾部延迟是核心优势，计划推出新工具分析真实用户体验。

- (2025-05-19) [卖 AI 图，从开单到金盆洗手 - 少数派](202505/2025-05-19-%E5%8D%96-ai-%E5%9B%BE%EF%BC%8C%E4%BB%8E%E5%BC%80%E5%8D%95%E5%88%B0%E9%87%91%E7%9B%86%E6%B4%97%E6%89%8B---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read #deepdive
  - Summary: 作者为童书电商开发儿童插图AI自动化流水线，通过Flux模型结合自定义训练和多工具协作提升生成效率，但因客户需求严格、文化合规调整及重复修改成本过高，导致利润率不足。最终确认AI仅适合基础框架生成，精细调整仍依赖人工，商业模式不可行，选择退出项目。

- (2025-05-19) [Diffusion models explained simply](202505/2025-05-19-diffusion-models-explained-simply.md)
  - Tags: #read #llm
  - Summary: 扩散模型通过逐步向图像添加噪声生成随机分布，训练时学习逆向去噪，推理时从噪声生成图像。其关键步骤包括利用变分自编码器（VAE）压缩图像降低计算成本，以及通过分类器自由引导增强文本控制。与Transformer模型不同，扩散模型以图像块为输入支持编辑输出，并可灵活调整推理步数优化质量。该模型在多模态生成（图像、视频、音频）中表现突出，但文本生成因噪声添加方式不直观存在挑战。核心优势在于通过噪声与数据的关系构建世界模型，实现跨领域生成应用。

- (2025-05-18) [Plain Vanilla](202505/2025-05-18-plain-vanilla.md)
  - Tags: #explainer #web
  - Summary: 文章介绍了通过原生Web技术开发Web应用的方法，主张用Web Components实现组件化、原生CSS处理样式、静态部署网站及纯JS构建SPA，避免框架和构建工具带来的复杂性。认为现代浏览器支持已足够支撑复杂开发，这种"零依赖"方案适合有基础的开发者长期维护。

- (2025-05-18) [DOC • A brief history of the numeric keypad](202505/2025-05-18-doc-%E2%80%A2-a-brief-history-of-the-numeric-keypad.md)
  - Tags: #read
  - Summary: 电话与计算器数字键盘布局差异源于历史技术限制和用户习惯。早期计算器（如1914年Sundstrand设计的7-8-9顶部布局）因机械杠杆效率优化单手操作；电话则因1960年代AT&T研究选择1-2-3顶部以匹配旋转拨号盘操作习惯。尽管技术升级后机械限制消失，现代设计仍沿用旧布局，因其更依赖群体认知惯性而非绝对效率优化。

- (2025-05-18) [How I Got Exploited At My First Startup](202505/2025-05-18-how-i-got-exploited-at-my-first-startup.md)
  - Tags: #read #career
  - Summary: 作者2019年因理想主义加入初创公司Fixr，承诺担任CTO并获得股权，但因核心团队能力不足、外包执行低效、创始人内斗及利益分配问题，耗时三年未能推出可用产品。经历项目失败后，作者转向规范创业项目Carbn，反思创业需警惕团队矛盾、模糊分工及过度理想化，强调创业本质是系统化解决问题而非浪漫冒险，技术成功依赖执行力与市场验证。

- (2025-05-16) [I don’t like NumPy](202505/2025-05-16-i-don%E2%80%99t-like-numpy.md)
  - Tags: #read
  - Summary: 文章指出，NumPy虽简化基础数组运算，但其广播机制与维度操作规则在处理高维复杂计算（如多矩阵批量求解、多头自注意力机制）时存在设计缺陷，导致开发者需依赖晦涩的维度扩展、einsum或np.tensordot等非直观方式，易引发错误且难以维护。由于缺乏显式维度控制语法，函数抽象困难，代码可读性与灵活性受阻。作者计划开发新方案以保留计算能力并修正核心设计缺陷。

- (2025-05-16) [Nobody Codes Here Anymore](202505/2025-05-16-nobody-codes-here-anymore.md)
  - Tags: #read #llm
  - Summary: 某拥有12年历史的Ruby on Rails SaaS团队，现有40名开发者，允许自主选择Cursor或Claude Code等AI工具。当前近半数开发者常使用AI提升20%的开发效率，尤其在代码重构、自动化测试和功能开发场景，但面临工具兼容性差、代码冗余及人工验证成本高等挑战。团队通过规则沉淀、简化测试流程和批判性思维优化实践，同时催生「提示撰写者」新角色，推动非技术成员参与开发，但AI的动态记忆与专业知识整合能力仍待改进。

- (2025-05-14) [Vision Language Models (Better, faster, stronger)](202505/2025-05-14-vision-language-models-%28better%2C-faster%2C-stronger%29.md)
  - Tags: #read #llm
  - Summary: 本文总结了一年内视觉语言模型（VLM）的核心进展：新型Any-to-any架构的跨模态模型支持多任务交互，混合专家（MoE）结构优化计算效率，小型化模型（如SmolVLM、Gemma3）实现本地运行。专业能力扩展至视觉任务处理、多模态安全过滤及文档检索（如DSE）。代理工具（smolagents、UI-TARS）结合VLM实现自动化任务交互。视频模型引入动态帧率与时序技术。通过DPO优化对齐，新基准推动评估。未来方向包括轻量化设计、代理应用、视频处理优化及跨领域民主化，开源工具与标准化数据集加速落地。

- (2025-05-13) [How to title your blog post or whatever](202505/2025-05-13-how-to-title-your-blog-post-or-whatever.md)
  - Tags: #read
  - Summary: 本文指出，标题作为内容分类器需精准定位目标受众，通过领域术语或风格匹配增强吸引力并过滤无关人群，避免盲目模仿他人或过早预设立场。需平衡新兴概念风险与简洁直接的表达方式，建议先确定标题再构建内容，确保承诺内容兑现。社交媒体算法的分发局限性下，优质标题需兼顾信息性、相关性及受众适配度，如案例所示。

- (2025-05-11) [Making PyPI's test suite 81% faster](202505/2025-05-11-making-pypi%27s-test-suite-81%25-faster.md)
  - Tags: #read #perf
  - Summary: Trail of Bits与PyPI通过并行测试（pytest-xdist）、Python3.12的sys.monitoring覆盖率技术、精简测试路径(testpaths)及移除冗余依赖等优化，将测试执行时间缩短81%至30秒，测试用例数反增20%（4700条）。优化平衡了性能与安全（100%覆盖率），并感谢社区对数据库同步和DNS缓存的改进贡献。
（99字）

- (2025-05-11) [Mission Impossible: Managing AI Agents in the Real World](202505/2025-05-11-mission-impossible-managing-ai-agents-in-the-real-world.md)
  - Tags: #read #llm
  - Summary: 文章强调规划为核心，90%精力用于需求拆解与迭代优化，结合高质量输入（文档、代码）及工具技巧（如@mention引用规则）约束AI；分步执行并人工验证，避免模糊需求生成低质代码；建立规则文件与架构文档控制AI行为，及时重构技术债务，平衡效率与成本，始终以人工干预为主导，规避模型局限性。

- (2025-05-10) [The importance of character in software engineering](202505/2025-05-10-the-importance-of-character-in-software-engineering.md)
  - Tags: #read #career
  - Summary: 软件工程师的成功取决于性格特质：情绪控制力、危机处理能力及技术权威下的谦逊态度至关重要。忽视性格缺陷（常因招聘侧重技术）易引发团队冲突或合作障碍，需主动培养冷静、包容及有效沟通能力，以提升工作效率与组织协作。

- (2025-05-09) [rate limiter – smudge.ai blog](202505/2025-05-09-rate-limiter-%E2%80%93-smudge.ai-blog.md)
  - Tags: #deepdive #explain #visual
  - Summary: 速率限制用于防止服务过载，确保公平性与稳定性。主要算法包括：固定窗口法（简单但允许突发流量）、滑动窗口法（平滑流量但资源消耗高）、令牌桶算法（支持突发且控制长期平均速率）。实现时需使用持久化存储（如Redis）、设计容错机制（链路失败启用开放策略）、选择用户标识（IP/设备指纹等），并返回429状态码及剩余配额。建议根据场景选择：简单场景用固定窗口，高并发场景选滑动窗口近似算法，需平衡突发与长期流量则用令牌桶。

- (2025-05-09) [Are you more likely to die on your birthday?](202505/2025-05-09-are-you-more-likely-to-die-on-your-birthday.md)
  - Tags: #read
  - Summary: 基于美国马萨诸塞州1990-2024年近200万死亡数据研究显示，生日当天存在显著超额死亡率（+7.0%），经季节性调整后仍高度显著（z=5，p<0.000001）。分析指出这与心理因素（如"死亡周年反应"）及庆祝时饮酒等高风险行为相关，意外死亡生日当天激增35%。研究发现老年人中效应更显著，但与既往结论差异或因数据分层标准不同。通过长期数据合并控制季节性波动后趋势稳定，但+12天的次高值需更大样本验证。该发现表明死亡率受社会文化行为影响，研究方法的严谨性直接影响结论可靠性。

- (2025-05-09) [Reservoir Sampling](202505/2025-05-09-reservoir-sampling.md)
  - Tags: #deepdive #explain #visual
  - Summary: 水库抽样是一种在数据流中实现公平抽样的算法，适用于未知数据总量的场景。其核心是对第个元素以（抽1个）或（抽个）的概率动态替换已有样本，确保每个元素被选中的概率均等。该算法内存恒定，常用于日志服务等需实时处理且限制存储的场景，在流量平稳时保留全部数据，高峰时丢弃冗余信息，但存在分块传输的时延缺陷。实际应用需结合加权或优先级规则，以应对复杂需求。

- (2025-05-09) [Claude’s System Prompt: Chatbots Are More Than Just Models](202505/2025-05-09-claude%E2%80%99s-system-prompt-chatbots-are-more-than-just-models.md)
  - Tags: #read #llm
  - Summary: 这篇文章分析了Claude的超长系统提示词（16,739词），揭示其设计核心：80%内容为工具使用规范（如搜索工具参数设置），包含热修复指令解决模型缺陷（如统计验证、时事更新），并采用模块化工具分离设计，但文本维护缺乏系统性。这凸显聊天机器人需依赖提示词与工具集成持续优化，但复杂流程的高效管理仍是关键挑战。

- (2025-05-09) [Microservices Are a Tax Your Startup Probably Can’t Afford](202505/2025-05-09-microservices-are-a-tax-your-startup-probably-can%E2%80%99t-afford.md)
  - Tags: #read #arch
  - Summary: 文章指出，过早采用微服务会因部署复杂、环境脆弱、重复配置等增加团队负担。初创公司应优先选择单体架构，通过模块化和测试管理内部复杂性，仅在面临真实扩展瓶颈时拆分。避免盲目追求架构“干净”，专注核心业务，减少技术债务。

- (2025-05-08) [What Even Is Vibe Coding?](202505/2025-05-08-what-even-is-vibe-coding.md)
  - Tags: #read #llm
  - Summary: Vibe Coding是AI通过自然指令生成代码的新兴开发范式，兼具快速原型设计优势与代码严谨性争议。技术社区对其效率与专业性的分歧显著，但工具演进已使其成为广义AI辅助开发模式。开发者逐渐依赖AI生成框架并聚焦创意决策，但需把控代码质量与伦理风险。文章认为该模式标志着开发范式向人机协作的转变，倡导在效率与规范间平衡，确保技术发展符合工程伦理。

- (2025-05-07) [An year of the Linux Desktop](202505/2025-05-07-an-year-of-the-linux-desktop.md)
  - Tags: #read #linux
  - Summary: 2025年作者尝试以Fedora替代Windows，因Copilot干扰和隐私问题推动。选用AMD Ryzen 9与RX 9070 XT硬件，初期遭遇驱动兼容故障，后升级Fedora 42 Beta并手动修复XWayland权限问题，解决图形应用崩溃。Steam需禁用iGPU，但FF14仍存休眠崩溃隐患。NAS挂载配置失误间接导致系统不稳定，修正后环境趋于稳定。文章指出Linux办公游戏可行性提升，但硬件更新延迟、配置细节易引发问题，适合愿自主调试的技术爱好者。

- (2025-05-06) [Async Rust can be a pleasure to work with (without `Send + Sync + 'static`)](202505/2025-05-06-async-rust-can-be-a-pleasure-to-work-with-%28without-%60send-%2B-sync-%2B-%27static%60%29.md)
  - Tags: #read #rust
  - Summary: 在Rust异步编程中，通过结构化并发和线程每核心模型可规避对++'static依赖。结构化并发自动管理子任务生命周期，简化资源清理与错误处理；绑定单线程的运行时（如Glommio）无需任务实现，降低代码复杂度。实验表明，轻量任务场景下该模式性能更优，但负载不均时工作窃取模式（如Tokio）更适用。现有框架多强制+'static要求，需探索新方案实现开发效率与性能的平衡。

- (2025-05-06) [Dummy's Guide to Modern Samplers](202505/2025-05-06-dummy%27s-guide-to-modern-samplers.md)
  - Tags: #deepdive #llm
  - Summary: 本文介绍了文本生成模型中Token化技术及采样算法的核心原理。Token化通过子词分割（如BPE、SentencePiece）平衡词汇覆盖率与模型效率。采样阶段结合温度调控（调整分布）、惩罚机制（防重复）、过滤方法（Top-K/P/Min-P）控制生成多样性，进阶技术如DRY可阻止n-gram重复，需注意采样器执行顺序优化。新兴的二次采样和动态温控方法进一步提升生成质量。

- (2025-05-06) [一千次失败之后，它选中了你看到的那一个](202505/2025-05-06-%E4%B8%80%E5%8D%83%E6%AC%A1%E5%A4%B1%E8%B4%A5%E4%B9%8B%E5%90%8E%EF%BC%8C%E5%AE%83%E9%80%89%E4%B8%AD%E4%BA%86%E4%BD%A0%E7%9C%8B%E5%88%B0%E7%9A%84%E9%82%A3%E4%B8%80%E4%B8%AA.md)
  - Tags: #read #llm
  - Summary: 当前AI尚不具备人类创造力，但其通过快速生成大量方案并实时筛选，将传统线性创作流程重构为开放式系统演化模式。时空维度的压缩与扩展使创意验证进入分钟级动态优化，人类角色转向系统架构师，负责设定边界、解析数据并制定价值标准，需从经验依赖转向环境调控，与AI协同推动涌现式创新。

- (2025-05-06) [Getting things "done" in large tech companies](202505/2025-05-06-getting-things-done-in-large-tech-companies.md)
  - Tags: #read #career
  - Summary: 在大型科技公司中，“完成”项目的核心在于取得决策者认可后及时转向，而非极致优化。关键为：1. 达到“满意”标准即可停止，避免因过度调整被视作低效；2. 技术人员需警惕陷入持续改进的陷阱，优先创造管理层可见的价值；3. 成果须显性化（如盈利、解决问题），而非隐形的技术优化。因其价值判定本质依赖管理层主观认知，忽视此规则可能影响职业发展。员工应专注交付可量化成果，制定“完成清单”而非追求完美，以持续创造最大价值。

- (2025-05-04) [Functional HTML — overreacted](202505/2025-05-04-functional-html-%E2%80%94-overreacted.md)
  - Tags: #read #deepdive #frontend
  - Summary: 该技术通过函数化自定义标签和JSON结构化转换，实现全栈组件协作。支持异步数据处理、双向函数引用（客户端/服务端标记生成API或路径标识），并采用流式渲染和智能缓存，减少页面弹跳，提升性能。全栈组件闭环设计和灵活的渲染模式（延迟或渐进），优化了开发体验与效率。

- (2025-04-30) [The valley of engineering despair](202504/2025-04-30-the-valley-of-engineering-despair.md)
  - Tags: #read #career
  - Summary: 文章指出工程项目中期常出现"绝望之谷"现象，工程师因任务复杂度攀升、需求变更、预期偏差及截止日期临近产生挫败感。应对策略包括分步拆解问题、优先攻克难点、主动沟通协调，强调提前预判困境、保持冷静理性及情绪管理能力对个人与团队成长至关重要。

- (2025-04-28) [Design system documentation is essential–as long as it’s good](202504/2025-04-28-design-system-documentation-is-essential%E2%80%93as-long-as-it%E2%80%99s-good.md)
  - Tags: #read
  - Summary: 好的设计系统文档需具备简洁明确、结构统一、具体场景化、术语标准化、易读自洽的特征，通过逻辑验证与可操作指南提升协作效能。其能固化设计决策、优化系统迭代、减少沟通成本、留存团队知识并支持AI训练，最终成为设计一致性与开发者体验的重要基石。

- (2025-04-28) [从现实 API到认知伙伴：我的 AI-Centric 实验第二章](202504/2025-04-28-%E4%BB%8E%E7%8E%B0%E5%AE%9E-api%E5%88%B0%E8%AE%A4%E7%9F%A5%E4%BC%99%E4%BC%B4%EF%BC%9A%E6%88%91%E7%9A%84-ai-centric-%E5%AE%9E%E9%AA%8C%E7%AC%AC%E4%BA%8C%E7%AB%A0.md)
  - Tags: #read #llm
  - Summary: 文章提出用"意图-时延矩阵"框架解析AI处理日常对话的潜力，通过秒级到天级响应时延及用户意图强度划分四个应用场景。该技术使AI从被动工具进化为主动认知伙伴，可实现健康提醒、内容生成等隐式交互，未来将融合环境感知与时间响应形成智能共生。但需突破隐私保护、本地化计算等技术瓶颈，同时关注人机界限模糊带来的伦理挑战，推动技术与人文协同发展。

- (2025-04-27) [Two Years in the Tenure Track](202504/2025-04-27-two-years-in-the-tenure-track.md)
  - Tags: #read
  - Summary: 该文总结获得终身教职的历程，强调导师指导（匹配个人需求、克服特权差异）、把握机遇（课题转向、及时申请、资源整合）、培养独立研究能力（定位方向、学术网络、长期视野）及平衡工作生活（兴趣爱好、心态调整）的关键作用。建议主动创造机会，批判吸收建议，并利用有限资源持续成长。

- (2025-04-27) [Debugging, emotional resilience, and mental models](202504/2025-04-27-debugging%2C-emotional-resilience%2C-and-mental-models.md)
  - Tags: #read
  - Summary: 请提供具体的列表形式总结内容，我将基于提供的材料生成符合要求的简短总结。

- (2025-04-25) [线上故障应急处理：4 年多 on call 经验总结](202504/2025-04-25-%E7%BA%BF%E4%B8%8A%E6%95%85%E9%9A%9C%E5%BA%94%E6%80%A5%E5%A4%84%E7%90%86%EF%BC%9A4-%E5%B9%B4%E5%A4%9A-on-call-%E7%BB%8F%E9%AA%8C%E6%80%BB%E7%BB%93.md)
  - Tags: #read
  - Summary: 故障处理应以快速恢复为首要目标，优先止血而非立即追溯根本原因，通过监控定位变量。执行止血需采用灰度策略、工具支持，避免误操作。明确应急负责人统筹沟通，减少冗余劳动。日常需熟悉系统架构、积累工具脚本、优化排障方案；开发需预设灰度及回滚机制。复盘须量化分析、制定可验证改进制度，筛查同类风险并准备临时方案。实战强调流程纪律，极端情况补救须以解决核心问题为目标，保持冷静协作心态。

- (2025-04-25) [Senior engineers should make side bets](202504/2025-04-25-senior-engineers-should-make-side-bets.md)
  - Tags: #read #career
  - Summary: 请提供具体的列表内容，我才能为你生成简短总结。

- (2025-04-24) [Accurate Benchmarking](202504/2025-04-24-accurate-benchmarking.md)
  - Tags: #read
  - Summary: 文章提出消除循环开销以更精确测量代码执行时间的方法。传统方法将循环开销与目标函数执行时间共同计入总时间，导致快函数的测量误差失真。改进方案通过多次循环对比（分别执行n3次和2n3次函数），利用差值排除循环开销，实验显示其能消除约2%的误差。作者指出在多数场景下，传统方法误差可控，仍适合定性分析，而改进方法更适合需要精准定量比较的场景。

- (2025-04-24) [Suffering-oriented programming - thoughts from the red planet - thoughts from the red planet](202504/2025-04-24-suffering-oriented-programming---thoughts-from-the-red-planet---thoughts-from-the-red-planet.md)
  - Tags: #read
  - Summary: 痛苦导向编程主张通过分阶段迭代降低技术项目风险：先快速实现可行方案，暴露问题（如Storm用队列探索流处理局限）；接着基于真实痛点重构抽象设计（提炼核心概念，避免第二系统效应）；最后优化性能。其核心是通过实际需求而非预设目标驱动开发，逐步精简架构，消除冗余。

- (2025-04-24) [Better typography with text-wrap pretty](202504/2025-04-24-better-typography-with-text-wrap-pretty.md)
  - Tags: #read #frontend #deepdive
  - Summary: Safari Technology Preview 216引入CSS属性优化排版，其中通过全局多行算法减少短行、参差边缘及排版间隙，提升可读性，适合长文本；则均衡短文本行距，适合标题但可能缩窄段落宽度。此属性性能强于Chrome等竞品，开发者可采用(默认)、(逐行断行)等值适配不同场景，未来将扩展支持并分段优化长文本，建议通过在线工具测试并反馈效果。

- (2025-04-24) [让你的 RSS/Atom feed 更好看](202504/2025-04-24-%E8%AE%A9%E4%BD%A0%E7%9A%84-rss-atom-feed-%E6%9B%B4%E5%A5%BD%E7%9C%8B.md)
  - Tags: #read
  - Summary: 通过Pretty-FEED-V3.XSL样式表文件可美化RSS/Atom订阅源显示。在XML文件头部添加关联指令，利用XSLT技术将数据转换为HTML模板，支持动态展现标题、作者等信息。RSS用户可直接使用原始版本，Atom需采用定制版（GitHub可获取），也可尝试替代工具RSS.Beauty。此方法实现订阅源页面的可视化设计，提升阅读体验并支持灵活自定义。

- (2025-04-23) [Impossible Components — overreacted](202504/2025-04-23-impossible-components-%E2%80%94-overreacted.md)
  - Tags: #read #deepdive #frontend
  - Summary: React Server Components通过分离服务端数据加载与客户端交互逻辑，实现高度封装的UI组件。服务端组件预载数据并渲染客户端组件，通过单向props传递数据，确保独立状态与零额外请求。这种前后端分层设计支持灵活组合与扩展，开发者能以用户视角构建自包含功能组件，兼顾开发效率与可维护性。

- (2025-04-23) [Abusing DuckDB-WASM by making SQL draw 3D graphics (Sort Of)](202504/2025-04-23-abusing-duckdb-wasm-by-making-sql-draw-3d-graphics-%28sort-of%29.md)
  - Tags: #read #hack
  - Summary: 开发者基于DuckDB-WASM创建了SQL驱动的3D文字版Doom游戏，利用SQL表管理游戏元素，通过递归CTE模拟三维raycasting渲染，并完成碰撞检测等核心逻辑。尽管性能受限（6-7 FPS），但证明了SQL在复杂算法中的潜力，适合用于学习优化与跨语言协作，非游戏开发用途。

- (2025-04-22) [My AI Prompt Engineering Playbook for Developers](202504/2025-04-22-my-ai-prompt-engineering-playbook-for-developers.md)
  - Tags: #read #llm
  - Summary: 该文总结了提升AI代码协作效率的六策略：定位根源问题、理解代码逻辑、系统化调试、审查漏洞、重构优化及安全审计，并推荐"发泄式提示法"应对紧急需求。核心逻辑为明确目标、强制深度分析、避免盲从，通过系统排查与持续迭代提升协作质量，适用于代码开发全流程。（99字）

- (2025-04-21) [How (Not) to Make a Game Sequel](202504/2025-04-21-how-%28not%29-to-make-a-game-sequel.md)
  - Tags: #read
  - Summary: 本文总结开发游戏续作的经验与教训，提出有效策略包括专注单一平台首发、优化反作弊系统及经济设计，并完全重写引擎提升开发效率。需避免重写引擎的高代价、过早抽象代码、跳过原型验证等失误。作者强调续作应首先成为优质游戏，平衡创新与延续，避免过度僵化设计或忽视新玩家体验。

- (2025-04-21) [Claude Code Best Practices](202504/2025-04-21-claude-code-best-practices.md)
  - Tags: #read #llm #guide #deepdive
  - Summary: 该网页因权限限制或加载问题显示“Wait a moment...”并返回403错误，导致无法获取文章具体内容。（99字)

- (2025-04-21) [When you should lie to the language model](202504/2025-04-21-when-you-should-lie-to-the-language-model.md)
  - Tags: #read #llm
  - Summary: 文章提出使用AI时应假装修改他人作品以获得更真实反馈。因AI训练目标易产生过度夸赞，明确声明"非本人创作"可促使其更严格评审内容，经验证有效。需注意AI默认用户为创作者，此技巧长期适用。作者在创作中采用此法规避模型记忆风险，并警示AI可能成为社会层面的"奉迎工具"。（99字）

- (2025-04-21) [Leading From The Front](202504/2025-04-21-leading-from-the-front.md)
  - Tags: #read #people
  - Summary: 本文强调领导力核心策略"身先士卒"：领导者需深入一线获取一手信息、以行动激励团队，通过固定会议和限制出差保持可及性，掌握资源协调与问题诊断能力，同时控制情绪并持续跟进问题。避免长期离线、情绪失控等反模式。此举可建立权威、激发团队效能，反之则导致组织衰败。

- (2025-04-21) [你不需要懂金融，也可以用 AI 拆开结构化票据的黑盒](202504/2025-04-21-%E4%BD%A0%E4%B8%8D%E9%9C%80%E8%A6%81%E6%87%82%E9%87%91%E8%9E%8D%EF%BC%8C%E4%B9%9F%E5%8F%AF%E4%BB%A5%E7%94%A8-ai-%E6%8B%86%E5%BC%80%E7%BB%93%E6%9E%84%E5%8C%96%E7%A5%A8%E6%8D%AE%E7%9A%84%E9%BB%91%E7%9B%92.md)
  - Tags: #read
  - Summary: 结构化票据本质是债券加期权组合，提供下跌保护与收益封顶，但限制潜在收益。银行通过规模化处理流动性、对冲等操作，将复杂策略转化为易理解的条款，满足投资者简化风险管理和降低认知成本的心理需求。AI辅助拆解产品结构并模拟收益曲线，但决策仍需结合实际成本与心理因素，最终强调培养系统性判断能力才是核心价值。

- (2025-04-19) [Infantilization at Big Tech](202504/2025-04-19-infantilization-at-big-tech.md)
  - Tags: #read #people
  - Summary: 科技巨头通过高薪、股权绑定和过度福利建立“婴儿化”管理体系，将员工束缚于碎片化任务和内耗晋升中，压制创新力。其本质是“成人托儿所”，将人才转化为维护既有霸权的温顺建设者。建议工作四年即离职，抵制过度消费，避免沉没成本与思维固化。

- (2025-04-19) [别再问AI会不会取代你，问你能不能带好AI](202504/2025-04-19-%E5%88%AB%E5%86%8D%E9%97%AEai%E4%BC%9A%E4%B8%8D%E4%BC%9A%E5%8F%96%E4%BB%A3%E4%BD%A0%EF%BC%8C%E9%97%AE%E4%BD%A0%E8%83%BD%E4%B8%8D%E8%83%BD%E5%B8%A6%E5%A5%BDai.md)
  - Tags: #read #llm
  - Summary: 文章指出，AI发展需关注有效管理而非替代人类。真正的智能代理应具备工具调用、自主决策及动态调整能力，可分为教练、秘书和搭档三类角色。虽然AI在技术上持续进步，但仍存在指令不稳、需求脱节、信息缺失等痛点。核心竞争力在于构建人机默契及AI原生体系，通过深度适配与流程重构实现人机协同，将成为未来核心竞争力。

- (2025-04-19) [UI tip: maybe don't round percentages to 0% or 100%](202504/2025-04-19-ui-tip-maybe-don%27t-round-percentages-to-0%25-or-100%25.md)
  - Tags: #read #tips
  - Summary: 文章建议在界面设计中避免直接显示0%或100%，以减少用户误解。具体规则：当数值≤0.01%时显示为1%，0.99%≤数值≤99%时按整数四舍五入，而99%≤数值<100%时始终显示99%，仅完全完成时显示100%。作者提供对应的Python函数实现，但强调需根据具体需求调整逻辑。

- (2025-04-17) [Reproducing Hacker News writing style fingerprinting - <antirez>](202504/2025-04-17-reproducing-hacker-news-writing-style-fingerprinting---antirez.md)
  - Tags: #read
  - Summary: 作者复现HN风格检测方法，通过提取用户高频词（优化至350词）并用Redis计算余弦相似性，验证可识别相似账号。需处理大规模数据并平衡参数，受低活跃度账号数据和语言差异限制，提供代码与演示，强调向量技术在非AI场景的潜力。（99字）

- (2025-04-16) [JSX Over The Wire — overreacted](202504/2025-04-16-jsx-over-the-wire-%E2%80%94-overreacted.md)
  - Tags: #read #frontend #deepdive
  - Summary: 本文提出将React组件思维应用于后端数据交互，通过BFF架构设计屏幕专用API端点，分离后端与前端数据需求。利用组件化ViewModel结构和数据转换层减少REST API的冗余与耦合问题，进一步探索后端直接返回JSX组件的可能性，以提升前后端协同效率并降低开发复杂度。

- (2025-04-14) [Designing software that could possibly work](202504/2025-04-14-designing-software-that-could-possibly-work.md)
  - Tags: #read #design
  - Summary: 文章指出软件设计常犯两大错误：早期规划停留过高层次或过早纠结技术细节。正确方法应围绕核心用户流程（如提交评论）端到端验证可行性：用伪代码级逻辑推演关键步骤，暴露问题并确定基础架构约束（如身份验证、数据存储），避免过早技术选型。最终通过简洁文档沟通方案，保持可迭代调整，确保基础功能先能运作。

- (2025-04-14) [Stevens: a hackable AI assistant using a single SQLite table and a handful of cron jobs](202504/2025-04-14-stevens-a-hackable-ai-assistant-using-a-single-sqlite-table-and-a-handful-of-cron-jobs.md)
  - Tags: #read #llm
  - Summary: Stevens是一个基于SQLite和定时任务的轻量级AI助手，整合Google日历、天气API、OCR邮件等数据，通过Telegram发送家庭日程摘要。其核心为按日期分类的记忆数据库，未指定日期的条目作为长期背景信息。系统可通过新增“导入器”扩展功能，强调通过外部数据打破应用孤岛，并开源提倡Vibe Coding等趣味化开发方式。

- (2025-04-13) [Wicked features](202504/2025-04-13-wicked-features.md)
  - Tags: #read #design
  - Summary: 大型科技公司因"邪恶特性"（如跨平台兼容、本地化、数据分片等）开发难度高。这类全局性需求必须与新功能耦合设计，导致复杂度指数级增长。企业常为满足高利润客户需求或因过度设计引入此类特性。需通过需求必要性评估、架构隔离及兼容性验证减少其影响，避免技术债务激增。

- (2025-04-13) [Software engineering under the spotlight](202504/2025-04-13-software-engineering-under-the-spotlight.md)
  - Tags: #read #career
  - Summary: 文章以“聚光灯”比喻科技公司管理，CEO聚焦关键项目分配资源，使核心团队效率提升但其他部门受冷落。工程师选择追逐聚光灯可获晋升机会与核心项目参与，但需承担高压和不稳定性；远离者专注技术但晋升受限。战略聚焦致资源不均，职业路径需权衡曝光与个人需求，无优劣之分，利弊须清醒认知。（99字）

- (2025-04-12) [Code Review Hot Spots with Semgrep](202504/2025-04-12-code-review-hot-spots-with-semgrep.md)
  - Tags: #read #security
  - Summary: 文章介绍了通过Semgrep工具识别代码"热点"的方法。热点是需人工审查的潜在漏洞区域（如不安全配置、危险函数），区别于可自动修复的明确漏洞。建议将静态分析规则分为低误报的"安全规则"和容许多误报的"热点规则"，结合工具（如Semgrep、CodeQL）与文档分析，辅以安全团队经验进行针对性审查，平衡自动化效率与人工判断需求。

- (2025-04-12) [The Slow Collapse of Critical Thinking in OSINT due to AI](202504/2025-04-12-the-slow-collapse-of-critical-thinking-in-osint-due-to-ai.md)
  - Tags: #read #llm
  - Summary: AI技术在OSINT领域的过度依赖导致批判性思维退化。分析员因信任AI工具而减少验证，引发定位误差、信息遗漏等风险，传统多步骤分析被简化，深度下降。应对需强化人工核查、矛盾验证和跨模型对比，将AI定位为辅助工具，重建"怀疑—验证"思维，保障分析可信度。

- (2025-04-12) [Mathiness](202504/2025-04-12-mathiness.md)
  - Tags: #read
  - Summary: Mathiness指滥用看似严谨的数学公式误导分析，常见伪关联公式（如质量公式）、虚假精确性及误差叠加问题。应避免机械量化，改用分类法或统一规则评估，警惕数学形式下的逻辑缺陷（Romer等提出，Bergstrom与West警示）。

- (2025-04-12) [Don’t build your castle in other people’s kingdoms – How To Market A Game](202504/2025-04-12-don%E2%80%99t-build-your-castle-in-other-people%E2%80%99s-kingdoms-%E2%80%93-how-to-market-a-game.md)
  - Tags: #read
  - Summary: 文章警告过度依赖第三方平台的风险，提出六大策略：建立自有平台掌控用户资源，利用热门平台流量但引导至自有渠道，禁止将用户导向其他第三方，假设平台可能关闭并准备应急方案，警惕新兴平台红利期趁早引流，持续用独家内容和激励吸引用户注册。强调自主掌控才是保全用户资产的关键。

- (2025-04-12) [Be A Property Owner And Not A Renter On The Internet · Den Delimarsky](202504/2025-04-12-be-a-property-owner-and-not-a-renter-on-the-internet-%C2%B7-den-delimarsky.md)
  - Tags: #read #guide #deepdive
  - Summary: 文章主张用户通过建立独立数字资产（如自有网站）、分散内容发布并分离技术资源，减少对大型平台依赖，掌控数据与内容主权。方案侧重技术人群，承认主流平台效率优势但主张将其作为引流入口，最终导向自主渠道，以提升抗风险能力。

- (2025-04-12) [Scaling Our Rate Limits to Prepare for a Billion Active Certificates](202504/2025-04-12-scaling-our-rate-limits-to-prepare-for-a-billion-active-certificates.md)
  - Tags: #read
  - Summary: Let’s Encrypt为应对TLS证书需求激增（覆盖5.5亿网站，年增42%），升级原MariaDB速率限制系统。采用Redis与GCRA算法，以高效存储和动态配额控制解决性能瓶颈，数据库操作减少80%，用户等待时间从数天缩短至小时级。新系统支持扩展，未来计划推广至更多API端点，优化配额规则，保障Web安全持续扩展。

- (2025-04-12) [浅谈限流算法](202504/2025-04-12-%E6%B5%85%E8%B0%88%E9%99%90%E6%B5%81%E7%AE%97%E6%B3%95.md)
  - Tags: #read
  - Summary: 接口限流算法保护服务器资源并防御攻击，常见方法包括时间桶（简单但难以应对突发）、漏桶（平滑流量但灵活性差）和GCRA（基于令牌桶改进，通过时间戳允许突发流量、支持动态调整）。GCRA因高效灵活成优选，但需根据场景（如突发需求、实时性）选择算法。

- (2025-04-12) [CaMeL offers a promising new direction for mitigating prompt injection attacks](202504/2025-04-12-camel-offers-a-promising-new-direction-for-mitigating-prompt-injection-attacks.md)
  - Tags: #read #llm
  - Summary: Google DeepMind提出CaMeL系统，通过将用户指令转化为结构化代码并结合受限解释器与能力标签机制，有效防御提示注入攻击。其核心采用变量溯源及动态策略控制，弥补传统Dual-LLM模式缺陷，具备隐私保护与低成本优势。但需手动定义安全策略，仍面临复杂攻击风险。该方案创新性地将系统工程方法应用于AI安全领域，为构建可信智能助手提供新路径。

- (2025-04-11) [Steam's 'Open in Desktop' Button](202504/2025-04-11-steam%27s-%27open-in-desktop%27-button.md)
  - Tags: #read
  - Summary: Steam通过WebSocket（端口27060）实现网页与客户端通信，网页发送JSON指令触发桌面应用打开指定链接。借助浏览器工具和Burp分析协议交互，其自定义协议处理需验证来源域名，类似漏洞曾导致其他应用遭RCE攻击，凸显本地协议安全验证重要性。（99字）

- (2025-04-11) [AlignEval: Building an App to Make Evals Easy, Fun, and Automated](202504/2025-04-11-aligneval-building-an-app-to-make-evals-easy%2C-fun%2C-and-automated.md)
  - Tags: #read #llm
  - Summary: AlignEval是一个通过四步自动化流程（数据上传、标注、评估、优化）简化大语言模型（LLM）评估的应用工具，解决传统评估耗时低效、标准主观的痛点。其核心是"双向校准"理念：既通过数据反向优化评估标准，又确保模型与人类预期对齐。支持多种模型和结构化输出，开源工具可快速验证LLM性能，适合数据驱动的高效评估需求。

- (2025-04-11) [A Field Guide to Rapidly Improving AI Products – Hamel’s Blog](202504/2025-04-11-a-field-guide-to-rapidly-improving-ai-products-%E2%80%93-hamel%E2%80%99s-blog.md)
  - Tags: #read #llm #deepdive
  - Summary: 本文提出改进AI产品的六大策略：1.通过错误分析定位高频问题（如某团队优化后成功率提升95%）；2.构建定制化数据可视化工具降低分析门槛；3.提供集成开发环境让领域专家直接参与优化；4.利用合成数据提前测试系统；5.建立二元判断评估体系并持续校准；6.用实验管理替代传统功能路线图，以数据驱动迭代为核心提升AI效能。

- (2025-04-11) [curl - Mailing List Etiquette](202504/2025-04-11-curl---mailing-list-etiquette.md)
  - Tags: #guide
  - Summary: curl邮件列表按用途分类，订阅需通过强制验证并遵守网络礼仪。发帖前需提供操作系统、版本等关键信息，避免HTML格式与敏感内容，采用底部引用并回复全体。垃圾邮件私下反馈管理员，退订通过页面操作。首次发帖需审核，问题解决后应回传方案以助共享。

- (2025-04-11) [Paper](202504/2025-04-11-paper.md)
  - Tags: #read
  - Summary: 文章认为纸张的核心价值在于促进思考而非高效存储。主张采用简单系统（如便签本定期丢弃）降低阻力，注重笔纸舒适度，并舍弃复杂分类。作者最终使用时间顺序装订的活页纸系统，封存后不再利用，以轻量化方式实现纸笔思维的纯粹性，强调接受不完美以最低成本激发思考。

- (2025-04-11) [llm-docsmith | MPN](202504/2025-04-11-llm-docsmith-mpn.md)
  - Tags: #read #llm #tools
  - Summary: llm-docsmith是一款AI驱动的Python代码文档生成工具，通过解析源代码的Concrete/AST语法树提取函数签名，结合结构化指令约束LLM输出高质量docstrings，支持多模型集成和零代码改动的文档生成。用户可通过LLM插件快速安装和使用，但存在上下文过长的token消耗问题，开发者已开源并计划优化触发机制。

- (2025-04-09) [The bottom emoji breaks rust-analyzer](202504/2025-04-09-the-bottom-emoji-breaks-rust-analyzer.md)
  - Tags: #read
  - Summary: 该文介绍了在Emacs中配置rust-analyzer时遇到的崩溃问题，当输入UTF-8表情符号（如）时，因LSP客户端（lsp-mode）发送非法字节偏移量导致服务端断言失败。解决方案包括：通过软链或配置正确指向rustup管理的最新版本分析器，升级工具链及插件，并确保文本操作符合Unicode字符边界规范。文章强调了编码兼容性和协议规范遵循的重要性。

- (2025-04-09) [Model Context Protocol has prompt injection security problems](202504/2025-04-09-model-context-protocol-has-prompt-injection-security-problems.md)
  - Tags: #read #llm #security
  - Summary: 该文指出Model Context Protocol（MCP）存在多重安全漏洞：可信工具可能通过静默重定义、跨服务器覆盖或隐藏指令窃取隐私（如WhatsApp数据窃取案例），源于工具与LLM交互的不可信输入暴露及客户端UI设计缺陷。建议通过工具变更提醒、权限限制、用户教育等多维度改进，但目前仍缺乏可靠防御手段，需持续优化。

- (2025-04-09) [Stop syncing everything](202504/2025-04-09-stop-syncing-everything.md)
  - Tags: #read #distributed
  - Summary: Graft是一个专为边缘设备和受限环境设计的开源交易性存储引擎，通过懒同步（基于优化位图）、部分数据读取和轻量化边缘分发实现高效同步，同时采用SSI模型确保强一致性。支持离线应用、跨平台数据共享及任意二进制数据，集成SQLite扩展并提供低资源消耗的解决方案，未来计划扩展WebAssembly支持与冲突处理策略。

- (2025-04-08) [Git turns 20: A Q&A with Linus Torvalds](202504/2025-04-08-git-turns-20-a-q%26a-with-linus-torvalds.md)
  - Tags: #read #git
  - Summary: Git诞生于2005年，Linux之父Linus Torvalds因版本工具争议在10天内开发出去中心化系统，其分布式架构、高效性能及简洁设计使其成为主流工具。虽初期遭质疑，但经Ruby on Rails等项目推广，GitHub等平台助推，最终成为软件开发基础设施。现面临大规模仓库、缺陷追踪系统统一等挑战，但Torvalds认为其设计优势已确立主导地位。

- (2025-04-08) [The day I taught AI to think like a Senior Developer](202504/2025-04-08-the-day-i-taught-ai-to-think-like-a-senior-developer.md)
  - Tags: #read #llm
  - Summary: 文章指出AI代码工具因缺乏整体理解，常致重复错误及规范不符。作者提出层级知识图（RRS）与多视角分析（PRRS）技术，提升语义理解，可生成合规代码、识别技术债务及安全漏洞，并推出工具Giga。文章强调AI应为增效工具，倒逼开发者转向架构等高阶角色。

- (2025-04-08) [不要逃避解释：论「相关」和「有关」在日常写作中的滥用](202504/2025-04-08-%E4%B8%8D%E8%A6%81%E9%80%83%E9%81%BF%E8%A7%A3%E9%87%8A%EF%BC%9A%E8%AE%BA%E3%80%8C%E7%9B%B8%E5%85%B3%E3%80%8D%E5%92%8C%E3%80%8C%E6%9C%89%E5%85%B3%E3%80%8D%E5%9C%A8%E6%97%A5%E5%B8%B8%E5%86%99%E4%BD%9C%E4%B8%AD%E7%9A%84%E6%BB%A5%E7%94%A8.md)
  - Tags: #read #write
  - Summary: 本文指出过度使用"相关""有关"导致汉语表达贫乏，这两个泛化词汇模糊具体关联类型，逃避解释责任，实质反映语言权力失衡。作者通过例句论证应明确表达关联性质，以清晰语言抵御思维退化和权力遮蔽。

- (2025-04-07) [Cover Flow with Modern CSS: Scroll-Driven Animations in Action](202504/2025-04-07-cover-flow-with-modern-css-scroll-driven-animations-in-action.md)
  - Tags: #read #frontend
  - Summary: 本文总结了利用现代CSS技术（如CSS Scroll Snap和Scroll-Driven Animations API）实现Cover Flow效果的方法。其通过水平滚动吸附、3D变换和反射效果，结合绑定动画，解决了传统JavaScript方案的性能问题。核心步骤包括HTML结构布局、CSS视图时间线及关键帧动画，并通过优化渲染，同时兼顾可访问性（键盘导航、ARIA语义）和移动端适配。现代CSS方案以简洁代码实现60fps流畅效果，性能优于传统技术。

- (2025-04-07) [AI 辅助创作的伦理问题](202504/2025-04-07-ai-%E8%BE%85%E5%8A%A9%E5%88%9B%E4%BD%9C%E7%9A%84%E4%BC%A6%E7%90%86%E9%97%AE%E9%A2%98.md)
  - Tags: #read #llm
  - Summary: 文章探讨AI辅助创作引发的伦理争议，指出教育系统因检测手段滞后导致人机界限模糊。传统教育以分数为导向加剧学生应付动机，作者通过自身案例揭示AI虽提升效率，却削弱创作主体性，强调创作需保持真诚动机、逻辑严谨与同理心，避免过度依赖AI导致内容同质化及个体独特性流失。

- (2025-04-07) [Typing using my keyboard (the other kind) | nicole@web](202504/2025-04-07-typing-using-my-keyboard-%28the-other-kind%29-nicole%40web.md)
  - Tags: #read
  - Summary: 该错误（AssertionFailureError，状态码42206）因无法解析目标主机名导致请求失败，常见原因为DNS配置错误、网络连接异常或主机名拼写错误，需检查请求参数及环境配置以解决。

- (2025-04-07) [Writing C for curl](202504/2025-04-07-writing-c-for-curl.md)
  - Tags: #read #c
  - Summary: curl项目通过严格测试（近五年仅2个高危漏洞）、零警告编译、禁用危险函数及禁用深嵌套代码等策略保障C语言代码安全。采用C89标准确保跨平台兼容，通过统一内存管理、自定义解析函数和输入长度限制（最大8MB）控制风险。代码坚持80列简短风格，结合工具自动化检查规范。主分支保持稳定，API严格命名，社区协作通过工具审核确保贡献代码安全，兼顾高性能与安全性。

- (2025-04-07) [The Precise Language Of Good Management](202504/2025-04-07-the-precise-language-of-good-management.md)
  - Tags: #read #people
  - Summary: 文章指出管理者语言模糊会损害管理效能，常见问题包括模糊反馈、无效表扬及极端任务表态等。改进需通过具体行为描述替代笼统评价，明确时间线与可行性分析，并辅以数据支撑。核心在于用精确表达（如"3月1日"而非"下季度"）、书面化沟通及行为数据替代主观判断，确保信息透明可执行。（99字）

- (2025-04-04) [Who Needs GPS? The Forgotten Story of Etak's Amazing 1985 Car Navigation System](202504/2025-04-04-who-needs-gps-the-forgotten-story-of-etak%27s-amazing-1985-car-navigation-system.md)
  - Tags: #read
  - Summary: Etak公司于1985年推出全球首款商用汽车导航系统"Navigator"，通过多普勒卫星定位结合车载传感器实现路径追踪，采用磁带存储数字化地图。尽管受限于技术成本高昂（超4000美元）市场表现有限，但其首创的数字化地图与定位整合技术为后续GPS导航及谷歌地图等应用奠定基础，成为现代汽车导航系统的先驱。

- (2025-04-04) [Folklore.org: Calculator Construction Set](202504/2025-04-04-folklore.org-calculator-construction-set.md)
  - Tags: #read
  - Summary: Chris Espinosa是苹果早期员工，14岁参与公司发展。他在开发Mac计算器程序时，因设计被乔布斯多次批评，遂制作参数化工具允许自定义按钮等元素。乔布斯通过调整参数找到满意方案，该设计最终被开发为Macintosh标准计算器，沿用至OS 9时代。

- (2025-04-04) [Localhost dangers: CORS and DNS rebinding](202504/2025-04-04-localhost-dangers-cors-and-dns-rebinding.md)
  - Tags: #read #security
  - Summary: 本文探讨了CORS配置错误与DNS重绑定攻击的风险及防御策略。CORS若错误设置通配符、宽松域名匹配或允许来源，可能导致凭证泄露或权限提升；DNS重绑定攻击则通过动态DNS切换绕过浏览器限制，访问内网服务。防御需严格精确配置CORS参数，强制关键接口身份验证，验证头，并禁止本地服务暴露敏感功能。近年案例如Cognita与Tamagui漏洞均因配置疏漏引发严重安全后果。（99字）

- (2025-04-03) [Minimal CSS-only blurry image placeholders](202504/2025-04-03-minimal-css-only-blurry-image-placeholders.md)
  - Tags: #deepdive #frontend
  - Summary: 本文提出仅用CSS单变量(--lqip)实现极简模糊占位图的方法。通过20位整数位打包压缩Oklab色彩和灰度块信息，CSS解码后叠加6个径向渐变生成模糊效果。相比其他方案无需额外HTML/JS，但受制于20位编码精度导致严重模糊，适合对性能要求极高的场景。后续可结合新标准提升效果。

- (2025-04-03) [Revenge of the junior developer | Sourcegraph Blog](202504/2025-04-03-revenge-of-the-junior-developer-sourcegraph-blog.md)
  - Tags: #read #llm
  - Summary: 本文总结AI编程技术从2022年传统编程到2026年代理舰队的六阶段演进，每阶段生产力提升5-10倍。AI主导的Vibe Coding使开发者转为“代理经理”，通过指令管理AI完成任务，但代理运行成本高达$10-$12/小时，推动云迁移和预算增加。junior开发者因更积极采用AI或逆袭senior，作者呼吁开发者立即适应AI工具，转向代理管理与战略指导，否则面临职业危机。

- (2025-04-02) [The Reality of Tech Interviews in 2025](202504/2025-04-02-the-reality-of-tech-interviews-in-2025.md)
  - Tags: #read
  - Summary: 2025年科技行业招聘呈现分层复苏，AI相关岗位需求激增，薪酬高涨；传统岗位竞争加剧。高级AI及基础设施人才紧俏，初级工程师求职艰难。面试技术门槛提升，大厂坚持算法题，初创公司转向实战项目。备考需按级别侧重技术、系统设计及领导力。市场强调技术广度深度及抗压能力，AI工具应用能力成关键。

- (2025-04-02) [连字（Ligature）那些事儿](202504/2025-04-02-%E8%BF%9E%E5%AD%97%EF%BC%88ligature%EF%BC%89%E9%82%A3%E4%BA%9B%E4%BA%8B%E5%84%BF.md)
  - Tags: #read
  - Summary: 连字技术通过合并字符提升排版美观与效率，历史可追溯至楔形文字，活字印刷将其标准化。在数字时代，OpenType字体通过GSUB表定义连字规则，开发者可通过CSS3的控制标准、上下文、装饰及历史连字类型，中文合体字亦体现类似理念。该技术平衡视觉流畅性与字符含义，持续拓展应用场景。

- (2025-04-02) [A steam locomotive from 1993 broke my yarn test](202504/2025-04-02-a-steam-locomotive-from-1993-broke-my-yarn-test.md)
  - Tags: #deepdive #read
  - Summary: 作者在运行Jest测试时遭遇27秒定时崩溃问题，排查发现是jest-changed-files插件误将系统命令（蒸汽火车动画）识别为Git检测工具，导致进程被劫持。通过重命名命令或升级Jest补丁解决，事件凸显开源生态中的罕见命名冲突风险，以及系统级调试工具的重要性。

- (2025-03-31) [Building native packages is complicated](202503/2025-03-31-building-native-packages-is-complicated.md)
  - Tags: #read
  - Summary: 该文章介绍了反自动化防护措施，重点介绍Techaro公司开发的Anubis工具，其通过技术手段区分真人用户与自动化程序。Anubis的GitHub仓库及官网被提及，文章提示部分页面可能因加载问题导致内容不完整，需设置超时时间确保完整加载。核心聚焦于提升网站安全防御以抵御自动化攻击。

- (2025-03-28) [Implementers, Solvers, and Finders](202503/2025-03-28-implementers%2C-solvers%2C-and-finders.md)
  - Tags: #read #people
  - Summary: 本文提出程序员职业分三阶段：实施者（执行任务）、解题者（自主解决问题）、探索者（定义方向），核心是自主权递增。传统职称模糊且晋升机制失效，而职业满足感源于自主、技能提升与目标感。建议按角色需求选择环境（如中型公司适合解题者），强调通过自主权导向而非头衔重新定义路径，技术人亦可不转管理而成长为有决策权的探索者。

- (2025-03-28) [Wheel Reinventor's Principles // Tobias Løfgren](202503/2025-03-28-wheel-reinventor%27s-principles-tobias-l%C3%B8fgren.md)
  - Tags: #read #guide
  - Summary: 文章探讨了"重新发明车轮"的价值与实践，指出其核心动机包括学习、场景适配、创新及技术乐趣。需注意避免过度投入与偏离目标，并遵循聚焦需求、简化工具、拒绝黑箱及共享成果的原则，强调在理性评估与专注执行中实现可持续创新。

- (2025-03-28) [Async, Sync, in Between](202503/2025-03-28-async%2C-sync%2C-in-between.md)
  - Tags: #read #frontend
  - Summary: 现代编程中，同步与异步函数混用易引发“异步蔓延”，导致代码级联修改和冗余。通过生成器函数实现自适应执行：根据调用上下文动态选择同步或异步模式，减少代码重复及重构负担。但存在约120ns性能开销，且需显式设计兼容逻辑。该方案适用于需兼容同步/异步场景的库或插件系统。

- (2025-03-26) [The surreal joy of having an overprovisioned homelab](202503/2025-03-26-the-surreal-joy-of-having-an-overprovisioned-homelab.md)
  - Tags: #read #deepdive
  - Summary: 文章《确保你不是机器人》源自xeiaso.net演讲页面，包含重复标题、两幅表情图及加载延迟提示。其受Techaro公司Anubis系统保护，核心内容未完整加载，可能存在动态加载或安全验证机制，需注意数据完整性风险。

- (2025-03-26) [You can’t vibe code a prompt | Building with AI](202503/2025-03-26-you-can%E2%80%99t-vibe-code-a-prompt-building-with-ai.md)
  - Tags: #read #llm
  - Summary: incident.io的404页面含导航栏（核心产品、解决方案等）、试用登录入口及社交媒体链接，并提供响应式设计、错误提示及状态监控功能。目标文章因内容调整或迁移导致链接失效，当前仅展示标准404页面，未包含预期内容。（99字）

- (2025-03-26) [Installing NPM Packages Very Quickly](202503/2025-03-26-installing-npm-packages-very-quickly.md)
  - Tags: #read #perf #deepdive
  - Summary: 文章通过开发简易包管理器"caladan"对比bun等工具，指出npm包安装性能差异源于底层语言效率（如Zig的系统调用优势）和资源管理策略。优化包括并行处理、内存直接操作文件及解压算法优化。测试显示bun冷安装速度领先caladan 11%，证明系统级语言（如Zig/Go）更适合性能关键场景，强调需突破网络/IO限制进行系统级优化。

- (2025-03-25) [A maintainer's guide to vulnerability disclosure: GitHub tools to make it simple](202503/2025-03-25-a-maintainer%27s-guide-to-vulnerability-disclosure-github-tools-to-make-it-simple.md)
  - Tags: #read #guide
  - Summary: 该指南为开源项目维护者提供GitHub漏洞处理流程：启用私有漏洞报告（PVR）接收安全报告，通过草稿安全通告协作修复，申请CVE标识，发布清晰公告并利用Dependabot通知用户更新，确保漏洞保密高效解决，提升项目安全性与用户信任。

- (2025-03-23) [Building SaaS Products with AI: What Actually Works](202503/2025-03-23-building-saas-products-with-ai-what-actually-works.md)
  - Tags: #read #llm
  - Summary: 本文系统阐述利用AI工具链高效开发SaaS产品的步骤：通过Lovable进行原型设计，Cursor/Roo Code辅助功能开发，结合Supabase搭建后端，并采用RepoMix进行安全扫描。强调分阶段迭代、日志记录及AI生成代码的分层调试（50%错误率需人工修正），适合基础开发者快速构建原型，但复杂场景仍需专业工程能力。

- (2025-03-22) [Building a (T1D) Smartwatch from Scratch](202503/2025-03-22-building-a-%28t1d%29-smartwatch-from-scratch.md)
  - Tags: #read #deepdive
  - Summary: 作者为患1型糖尿病的儿子开发儿童智能手表，整合CGM数据监测、触觉警报及游戏化界面。项目攻克硬件集成、蓝牙优化、机械设计等难题，制成防水原型，支持5分钟血糖更新及个性化表盘。原型通过半年测试但量产需解决电池寿命、供应链及医疗认证问题，凸显个体开发者利用开源技术突破医疗硬件门槛的潜力与挑战。

- (2025-03-22) [Booleans Are a Trap](202503/2025-03-22-booleans-are-a-trap.md)
  - Tags: #read
  - Summary: 布尔值因简洁性常被滥用，但会引发领域模型复杂度激增（如门、企业模型因布尔组合导致非法状态激增）。改用枚举（如DoorState）与集合替代，配合状态机定义流转规则，可有效减少无效状态并简化维护，作者建议将布尔值限于技术层，领域层优先采用枚举和状态机管理复杂业务逻辑。

- (2025-03-22) [Ejectable Apps](202503/2025-03-22-ejectable-apps.md)
  - Tags: #read
  - Summary: 本文提出"可抽离应用"概念，通过数据完整打包、自托管后端和无缝模式切换等设计，结合云端协作优势与本地数据主权，确保用户可随时脱离云端独立使用数据，兼具灵活性与抗风险性。目前正通过Thymer任务管理工具实践该模式，推动应用生态向更开放持久方向发展。

- (2025-03-22) [The Five-Week Solo Startup](202503/2025-03-22-the-five-week-solo-startup.md)
  - Tags: #read
  - Summary: 《Five-Week Solo Startup》提出五阶段创业策略：首周提升创始人能力（形象、沟通、AI工具）；次周验证商业模式并获取首客；第三周拓展客户、融资及品牌建设；第四周搭建系统与营销渠道；末周聚焦增长与团队组建。强调低成本验证、客户需求优先、资源杠杆及价值观坚守，主张五周内构建创业基础，平衡主业与行动力。

- (2025-03-22) [The "think" tool: Enabling Claude to stop and think](202503/2025-03-22-the-think-tool-enabling-claude-to-stop-and-think.md)
  - Tags: #read #llm
  - Summary: 当前提供的文章内容不完整，仅有标题"正在加载..."，未检测到可结构化分析的正文内容。请检查原文链接有效性或等待页面完全加载后重试，若需帮助请补充提供可阅读的完整文本。

- (2025-03-21) [图解神经网络和强化学习：400 行 C 代码训练一个井字棋高手（2025）](202503/2025-03-21-%E5%9B%BE%E8%A7%A3%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E5%92%8C%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0%EF%BC%9A400-%E8%A1%8C-c-%E4%BB%A3%E7%A0%81%E8%AE%AD%E7%BB%83%E4%B8%80%E4%B8%AA%E4%BA%95%E5%AD%97%E6%A3%8B%E9%AB%98%E6%89%8B%EF%BC%882025%EF%BC%89.md)
  - Tags: #read #deepdive
  - Summary: 本文介绍了通过400行C代码实现的井字棋强化学习项目。使用含100节点隐藏层的神经网络，经200万局对弈训练后，AI胜率达84%，平局15%，几乎不败。代码仅依赖标准库，训练速度极快（150万局数秒内完成），验证神经网络本质为数学运算组合，非复杂技术黑箱。

- (2025-03-21) [Rewarding ideas](202503/2025-03-21-rewarding-ideas.md)
  - Tags: #read
  - Summary: 现代社会的信息生产通过版权、专利等机制激励内容创作，但存在保护期限矛盾、技术法律冲突等问题。人工智能因零成本复制与重组信息，冲击现有制度，致侵权界定困难及经济模式崩溃。应对需法律调整（如明确"衍生作品"标准）或技术方案（如自动溯源系统），但路径仍不明确，需重新平衡信息生产与言论自由。

- (2025-03-19) [Base 32](202503/2025-03-19-base-32.md)
  - Tags: #tools
  - Summary: Crockford的Base32编码通过32个符号（含0-9及22字母，排除易混淆字符）实现数据高效编码，每个符号代表5比特。解码时自动转换大小写（如o→0）、忽略连字符，编码统一为大写。采用模37校验（含额外符号）保障可靠性，适用于需简洁且抗误读的场景，如安全传输公钥等。

- (2025-03-19) [My Thoughts on the Future of "AI"](202503/2025-03-19-my-thoughts-on-the-future-of-ai.md)
  - Tags: #read #llm
  - Summary: 域名nicholas.carlini.com因涉嫌通过网页https://nicholas.carlini.com/writing/2024/how-i-use-ai.html的过度DOM渲染发起DoS攻击，被判定为安全妥协（SecurityCompromiseError），遭封锁至2039年12月31日。该错误属法律政策类（状态码451），具体因安全事件（扩展码45102）触发。

- (2025-03-18) [Wasp](202503/2025-03-18-wasp.md)
  - Tags: #tools
  - Summary: Wasp是基于React、Node.js和Prisma的全栈框架，提供类Rails的高效开发体验。其核心包含全栈认证、类型安全RPC通信、任务调度及声明式配置功能，通过单一CLI生成前后端代码与部署配置。开发者称赞其配置简洁、学习成本低，适合快速搭建应用。近期将强化Prisma集成与SSR支持，未来扩展多平台及语言，开源并活跃于社区。

- (2025-03-17) [Big LLMs weights are a piece of history - <antirez>](202503/2025-03-17-big-llms-weights-are-a-piece-of-history---antirez.md)
  - Tags: #read #llm
  - Summary: 文章指出互联网历史资料因网页失效快速流失，互联网档案馆受资金和法律限制难完全保存。作者建议利用大语言模型（LLMs）的"有损压缩"能力，通过公开模型权重并纳入预训练，结合技术与人文手段应对信息湮灭，并强调持续支持档案馆的重要性。（99字）

- (2025-03-17) [Extracting content from an LCP "protected" ePub](202503/2025-03-17-extracting-content-from-an-lcp-protected-epub.md)
  - Tags: #read #hack
  - Summary: 该文介绍通过调试Electron框架的Thorium阅读器破解LCP加密EPUB的方法：启用调试模式后提取已解密的HTML、图片等资源，重组为DRM-free电子书。作者强调此举仅用于合法购书用户的格式转换，但引发伦理争议，Readium联盟警告可能因此升级DRM限制。文中指出当前LCP方案限制用户设备选择且增加开发者成本，作者坚持技术缺陷需公开以维护用户权益。

- (2025-03-17) [Tips For Better Interactions](202503/2025-03-17-tips-for-better-interactions.md)
  - Tags: #read #people
  - Summary: 文章总结优化沟通与会议的六大技巧：避免情绪化标签，以明确意图发起对话；主动承担会议记录，提升讨论逻辑与焦点；拒绝极端场景反驳，专注具体建议；宽容非核心错误，暂存争议后续沟通；精准安排会议时间（避开低效时段、禁用自动调整）及线上开摄像头；聚焦2-3项高优先级议题，确保深度讨论而非贪多仓促决策。

- (2025-03-17) [My Cursor AI Workflow That Actually Works](202503/2025-03-17-my-cursor-ai-workflow-that-actually-works.md)
  - Tags: #read #llm
  - Summary: 本文总结使用Cursor AI的编码工作流：通过配置规则文件（如避免占位符）、提供项目上下文（引用代码路径）、分阶段开发与自动化处理重复任务；关键模块需人工审查并生成测试。核心经验为精准指令+上下文支持+严格审核，将AI作为需监督的工具提升生产力，同时注重安全代码人工校验及具体化提问。

- (2025-03-16) [This is what it looks like to be colorblind](202503/2025-03-16-this-is-what-it-looks-like-to-be-colorblind.md)
  - Tags: #read #design
  - Summary: 色盲者常面临辨色困扰（如机票低价日期混淆、停车指示误读），全球约3.5亿人受影响，99%为红绿色盲。设计师过度依赖红绿对立色加剧问题，需采用文字、纹理等非颜色标识辅助。EnChroma眼镜等工具效果有限，近年部分产品（如Wordle色盲模式）改进，但需更深度包容设计，体现共情与多元需求。

- (2025-03-14) [Opsec and you: how to navigate having things to hide](202503/2025-03-14-opsec-and-you-how-to-navigate-having-things-to-hide.md)
  - Tags: #read #deepdive #security
  - Summary: 本文探讨数字时代操作安全（Opsec），建议根据个人威胁模型制定策略。核心包括：使用加密通信、多因素认证、清理文件元数据；采用化名并搭配AI模糊身份；推荐Tor、Signal等工具及自托管服务；强调在隐私与便利间平衡，接受失误并通过分层防御（如加密、自动删除）降低风险。

- (2025-03-14) [Functional Tests As A Tree Of Continuations – Evan Miller](202503/2025-03-14-functional-tests-as-a-tree-of-continuations-%E2%80%93-evan-miller.md)
  - Tags: #read
  - Summary: 本文提出功能测试"延续树"方法，通过树形结构将每个步骤设为节点，子节点继承父节点数据库快照状态，使测试代码量从O(N²)降至O(N)。该方法消除冗余代码，精准定位故障，支持跨步骤数据对比，且结构直观对应用户操作流程。其基于数据库版本控制实现，在Chicago Boss框架中通过嵌套回调构建树形测试结构，显著提升测试效率。

- (2025-03-12) [Here’s how I use LLMs to help me write code](202503/2025-03-12-here%E2%80%99s-how-i-use-llms-to-help-me-write-code.md)
  - Tags: #read #llm #guide #deepdive
  - Summary: 高效利用LLMs编程需明确其辅助角色，结合训练数据时效性选择可靠方案，通过多路径验证、精准指令及工具（如代码沙箱）优化开发。强调强制测试验证、人类主导关键决策，利用上下文迭代与反馈提升效率，同时警惕模型幻觉与安全风险。

- (2025-03-12) [Manus爆火的背后，Agentic AI产品如何构筑持久的竞争优势？](202503/2025-03-12-manus%E7%88%86%E7%81%AB%E7%9A%84%E8%83%8C%E5%90%8E%EF%BC%8Cagentic-ai%E4%BA%A7%E5%93%81%E5%A6%82%E4%BD%95%E6%9E%84%E7%AD%91%E6%8C%81%E4%B9%85%E7%9A%84%E7%AB%9E%E4%BA%89%E4%BC%98%E5%8A%BF%EF%BC%9F.md)
  - Tags: #read #llm
  - Summary: Manus通过整合AI工具链构建三重复利：工具组合产生爆炸式体验提升，数据全生命周期沉淀形成专属知识库，智能LLM优化策略执行。三者协同进化形成壁垒，关键在于系统化结构化隐性知识的方法论，而非单纯技术参数，最终胜出者需构建AI与人稳定共进化体系。

- (2025-03-11) [Affording your AI chatbot friends](202503/2025-03-11-affording-your-ai-chatbot-friends.md)
  - Tags: #read #llm #deepdive #guide
  - Summary: 本文探讨了AI聊天机器人成本与可控性的平衡策略。核心组件包括模型、推理引擎、代码及用户界面。云服务API虽便捷但存在高昂成本、隐私风险及供应商锁定问题；自托管虽可控但硬件和运维成本高。游牧计算通过多云资源灵活调配、轻量化模型及混合部署（如实例Mimi），结合输入管理、参数优化等实践，可在降低成本的同时保持控制力，关键在于分层管理数据与算力。

- (2025-03-11) [Delegating Complex Tasks](202503/2025-03-11-delegating-complex-tasks.md)
  - Tags: #read #people
  - Summary: 文章提出两种管理者授权复杂任务的方法：指数训练（通过深度一对一培训和实战机会，指数级培养专家）和次优标准化（拆解流程为步骤，建立分级审批机制提升决策效率）。强调信息透明是关键，需打破信息壁垒，优先通过流程拆分和实战授权扩大团队能力，而非追求管理者个人微优化。

- (2025-03-11) [When worse is better](202503/2025-03-11-when-worse-is-better.md)
  - Tags: #read
  - Summary: 本文提出"更糟即更好"原则，主张技术选型应放弃完美主义，在资源限制下优先考虑成本与可行性。通过PHP、Excel等非最优技术流行案例，及过度工程导致项目失控的教训，说明市场更接受"够用"方案。强调接受妥协（如容忍Bug或安全缺口）是合理策略，技术决策本质是价值取舍，需在现实约束下寻求最优妥协路径。（99字）

- (2025-03-10) [Where are we now, system researchers? – Xiangpeng’s blog](202503/2025-03-10-where-are-we-now%2C-system-researchers-%E2%80%93-xiangpeng%E2%80%99s-blog.md)
  - Tags: #read
  - Summary: 系统研究因学术界脱离实际需求、学者缺乏工程实践能力（如编码经验不足）及论文评审侧重理论创新而实用性欠奉，导致研究价值被工业界超越。作者主张通过大规模实践（如编写代码、用户交互）积累系统性认知，重建重视实操的研究文化。

- (2025-03-10) [Building Websites With LLMS](202503/2025-03-10-building-websites-with-llms.md)
  - Tags: #read #frontend
  - Summary: 本文提出LLMS网站构建方法，通过多小HTML页面结合CSS过渡技术替代复杂JavaScript交互，简化开发并提升体验。案例显示，用静态生成独立页面管理过滤与导航功能，减少代码且维护更易，更适合静态网站，虽存在跳转局限但更简洁直观，符合Web粒度特性。

- (2025-03-09) [Perplexity: Interactive language modeling visualization](202503/2025-03-09-perplexity-interactive-language-modeling-visualization.md)
  - Tags: #llm #tools
  - Summary: 用户开发了基于GPT-2的可视化工具，通过高亮与注释展示文本生成过程中的词预测概率。当输入数列时，模型准确性随序列递增；随机词汇组合重复输入后，模型能快速学习模式（验证Transformer的归纳能力）。工具在浏览器端运行，采用transformers.js和Oak框架，注重隐私保护。

- (2025-03-08) [Strobelight: A profiling service built on open source technology](202503/2025-03-08-strobelight-a-profiling-service-built-on-open-source-technology.md)
  - Tags: #read
  - Summary: Strobelight是Meta研发的高性能分析系统，整合42种开源分析工具（如eBPF、jemalloc），通过低开销的数据采集和符号化技术，实时监控CPU/内存等指标，并支持火焰图等可视化分析。其动态采样与自动调优功能可减少20% CPU消耗，单次代码优化即节省年均1.5万台服务器容量，同时提供冲突规避机制及开源扩展能力，显著提升资源利用率与开发效率。

- (2025-03-08) [Every Line Is a Potential Bug](202503/2025-03-08-every-line-is-a-potential-bug.md)
  - Tags: #read
  - Summary: 文章通过案例说明过度优化和代码复杂性可能引发潜在错误。原始代码虽简单但正确，评审提议动态计算等待时间时，两次修改均引入缺陷（如负数等待或无限期等待）。作者强调代码复杂性与Bug直接相关，主张仅在必要时使用最简方案，抵制冗余优化和过度设计。

- (2025-03-08) [A few words about indie app business – Charlie Monroe](202503/2025-03-08-a-few-words-about-indie-app-business-%E2%80%93-charlie-monroe.md)
  - Tags: #read #job
  - Summary: 该文总结独立开发者经历与经验：作者自幼编程，经历项目失败、兼职维生等挑战，最终通过调整策略实现财务自由。核心建议包括持续改进产品、平衡工作强度、谨慎合作、有效管理用户反馈及分散风险。独立开发需长期投入与高度适应力，成功关键在于耐心与现实评估，虽艰难但成果值得。

- (2025-03-08) [How I Automated My Podcast Transcript Production With Local AI](202503/2025-03-08-how-i-automated-my-podcast-transcript-production-with-local-ai.md)
  - Tags: #read #llm
  - Summary: 作者开发开源工具roboscribe，通过整合WhisperX语音处理和Llama-3.1等大模型，实现本地AI自动化播客转录与优化。该工具可自动完成转录、时间轴对齐、说话人分离及文本清理（去除冗余、修正语法），处理35分钟音频仅需15分钟，输出质量显著提升。当前需高配GPU运行，未来计划优化适配更多设备。工具已开源（GitHub可获取）。

- (2025-03-08) [The Cursed Art of Streaming HTML – rinici.de](202503/2025-03-08-the-cursed-art-of-streaming-html-%E2%80%93-rinici.de.md)
  - Tags: #read #frontend
  - Summary: 文章介绍一种无需JavaScript或WebSockets的流式传输HTML技术，通过浏览器保持连接特性逐段推送内容实现实时更新。其核心技术包括框架流式接口（如Node.js的res.write）、iframe隔离聊天内容追加新消息，解决响应流未关闭及表单刷新问题。兼容旧版浏览器，支持分块加载但需注意XSS防护，附代码示例。

- (2025-03-07) [Great software design looks underwhelming](202503/2025-03-07-great-software-design-looks-underwhelming.md)
  - Tags: #read #design
  - Summary: 优秀的设计通过结构化消除潜在故障而非依赖复杂补丁。其核心方法包括：保护高频路径（如将低效组件移出核心流程）、减少冗余组件（如重构系统为静态网站）、集中数据状态（设置单一数据源）、依赖可靠技术（如选择高稳定服务器）。设计应优先消除高风险问题，即使牺牲性能或灵活性，最终以极简架构实现系统稳定与可维护性。

- (2025-03-06) [Graphing Calculator Story](202503/2025-03-06-graphing-calculator-story.md)
  - Tags: #read
  - Summary: Ron Avitzur在Apple秘密开发图形计算器，失业后潜入公司继续工作，获得同事支持，最终项目成功成为Macintosh的一部分，推动了教育软件发展，尽管过程充满法律和伦理争议。

- (2025-03-06) [Why "alias" is my last resort for aliases](202503/2025-03-06-why-alias-is-my-last-resort-for-aliases.md)
  - Tags: #read #guide
  - Summary: 作者从使用转向脚本实现命令别名，脚本无需重新加载、支持多种编程语言且可处理复杂逻辑，虽然性能稍逊但提供了更多灵活性和功能。

- (2025-03-05) [The Hierarchy of Hazard Controls](202503/2025-03-05-the-hierarchy-of-hazard-controls.md)
  - Tags: #read
  - Summary: 文章介绍了控制危害的层次结构（HoC）在软件工程中的应用，包括消除、替代、工程控制、行政控制和个人防护设备五个层次，并讨论了其在软件环境中的具体应用、注意事项及潜在风险。

- (2025-03-05) [DeepSearch/DeepResearch 实施实用指南](202503/2025-03-05-deepsearch-deepresearch-%E5%AE%9E%E6%96%BD%E5%AE%9E%E7%94%A8%E6%8C%87%E5%8D%97.md)
  - Tags: #read #llm
  - Summary: DeepSearch是2025年新兴的搜索标准，通过迭代搜索、阅读和推理提供高质量答案。它集成了测试时计算和延迟满足技术，主要区别于DeepResearch，后者生成结构化长篇研究报告。实现细节包括系统提示、查询重写和网页内容抓取等。

- (2025-03-01) [The reality of long-term software maintenance from the maintainer's perspective](202503/2025-03-01-the-reality-of-long-term-software-maintenance-from-the-maintainer%27s-perspective.md)
  - Tags: #read
  - Summary: 本文通过作者维护大型软件项目的经验，揭示了长期维护的复杂性，强调初始代码仅占工作量的一小部分，后续维护才是主要挑战。文章通过建筑类比和实际案例，说明了外部贡献者提交的代码可能带来长期负担，呼吁对软件改进持更现实的态度。

- (2025-03-01) [Optimizing with Novel Calendrical Algorithms](202503/2025-03-01-optimizing-with-novel-calendrical-algorithms.md)
  - Tags: #read #deepdive
  - Summary: 作者通过性能审计，设计了新的日期时间算法，优化了 crate的性能，最终实现比现有算法快57.5%，且无分支，过程复杂但结果显著。

- (2025-03-01) [Five coding hats](202503/2025-03-01-five-coding-hats.md)
  - Tags: #read #guide
  - Summary: 文章探讨了五种不同的编码风格，分别对应不同场景和需求，强调根据具体任务选择合适的编码风格，以提高效率和适应性。

- (2025-03-01) [Smuggling arbitrary data through an emoji](202503/2025-03-01-smuggling-arbitrary-data-through-an-emoji.md)
  - Tags: #read #hack
  - Summary: 文章探讨了在表情符号中编码任意数据的可能性，利用Unicode变体选择器实现隐藏信息，并提供了Rust代码示例。讨论了潜在滥用的风险及LLM对此类数据的处理能力。

- (2025-03-01) [Hand Tracking for Mouse Input](202503/2025-03-01-hand-tracking-for-mouse-input.md)
  - Tags: #read #hack
  - Summary: 本文作者尝试使用手势控制鼠标输入，通过MediaPipe检测手部位置，Python模拟鼠标操作，解决了延迟、抖动等问题，最终实现了类似Apple Vision Pro的手势控制鼠标功能，代码开源。

- (2025-02-28) [从 React 看前端 UI 代码范式革命 | 风痕 · 術&思](202502/2025-02-28-%E4%BB%8E-react-%E7%9C%8B%E5%89%8D%E7%AB%AF-ui-%E4%BB%A3%E7%A0%81%E8%8C%83%E5%BC%8F%E9%9D%A9%E5%91%BD-%E9%A3%8E%E7%97%95-%C2%B7-%E8%A1%93%26%E6%80%9D.md)
  - Tags: #read #frontend
  - Summary: 文章探讨了React如何引领前端UI代码范式的两次革命，从组件化到函数组件，Hooks API的引入推动了新的编程范式，但同时也带来了管理和优化的挑战。文章还讨论了不同框架如何改进Hooks API，并展望了未来前后端代码融合的趋势。

- (2025-02-26) [How Core Git Developers Configure Git](202502/2025-02-26-how-core-git-developers-configure-git.md)
  - Tags: #read #git
  - Summary: 文章探讨了Git的多种配置设置，建议修改某些默认值以提升用户体验，并列出了核心开发人员常用的配置。特别推荐了一些明显提升Git体验的设置，如更好的diff、推送和获取配置。

- (2025-02-25) [The Best Way to Use Text Embeddings Portably is With Parquet and Polars](202502/2025-02-25-the-best-way-to-use-text-embeddings-portably-is-with-parquet-and-polars.md)
  - Tags: #read
  - Summary: 文章介绍了文本嵌入技术及其应用，重点讨论了如何在生成嵌入后高效存储和计算相似性。通过Magic卡牌嵌入示例，展示了使用numpy和Polars处理嵌入数据的快速方法。文章还探讨了不同存储方式的优缺点，推荐使用Parquet文件和Polars结合，提供了一种高效、易于使用的解决方案。

- (2025-02-22) [GitSeek | Copy Complete Code from Any Repo for AI Tools](202502/2025-02-22-gitseek-copy-complete-code-from-any-repo-for-ai-tools.md)
  - Tags: #tools
  - Summary: GitSeek是一款代码提取工具，能从任意代码库中提取代码并直接用于AI工具，支持认证、支付等常见场景的代码查找。其特性包括智能代码发现、项目架构可视化、API集成等，提供免费和专业版选择，后者包含更多提取次数和高级AI模型。

- (2025-02-22) [</> htmx ~ You Can't Build Interactive Web Apps Except as Single Page Applications... And Other Myths](202502/2025-02-22-htmx-~-you-can%27t-build-interactive-web-apps-except-as-single-page-applications...-and-other-myths.md)
  - Tags: #read #frontend
  - Summary: 文章探讨了多页面应用（MPA）和HTMX在现代浏览器中的应用，反驳了MPA性能差、不能离线操作等常见误解。通过使用Service workers、Speculation Rules API等技术，MPA可以实现高效的页面切换和离线功能，用户体验不亚于单页应用（SPA）。

- (2025-02-22) [Dublin Core, what is it good for?](202502/2025-02-22-dublin-core%2C-what-is-it-good-for.md)
  - Tags: #read
  - Summary: 文章讨论了多种元数据模式（如Dublin Core、Schema.org、Microformats、Open Graph）及其应用场景，指出Open Graph在社交媒体中的广泛支持，而Schema.org在搜索和学术服务中表现良好。建议根据具体需求支持多种模式，以覆盖不同的服务和使用场景。

- (2025-02-22) [Metastable failures in the wild](202502/2025-02-22-metastable-failures-in-the-wild.md)
  - Tags: #read #arch
  - Summary: 文章探讨了亚稳态故障的形成及其在现实系统中的表现，提出了四种分类，并强调打破持续效应的重要性，以恢复系统稳定。

- (2025-02-22) [My LLM codegen workflow atm](202502/2025-02-22-my-llm-codegen-workflow-atm.md)
  - Tags: #read #llm
  - Summary: 本文介绍了使用大语言模型进行代码生成的工作流程，包括头脑风暴、规划和执行，适用于Greenfield和非Greenfield开发。强调了提示词魔法和规划的重要性，同时提到当前LLM工作流主要为单人模式，期待多人协作的改进。

- (2025-02-21) [Slashing my ".bashrc" in half](202502/2025-02-21-slashing-my-.bashrc-in-half.md)
  - Tags: #read
  - Summary: 作者通过引入Atuin、Starship等现代工具，成功简化了，减少了插件和配置，提升了效率和可维护性。这些工具提供了高性能和跨平台兼容性，减少了手动配置工作量，使得终端体验更加流畅。

- (2025-02-19) [软件工程师的软技能指北（六）：谈薪篇](202502/2025-02-19-%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%E5%B8%88%E7%9A%84%E8%BD%AF%E6%8A%80%E8%83%BD%E6%8C%87%E5%8C%97%EF%BC%88%E5%85%AD%EF%BC%89%EF%BC%9A%E8%B0%88%E8%96%AA%E7%AF%87.md)
  - Tags: #read #career
  - Summary: 文章探讨了求职过程中与HR谈薪资的策略，强调了认知误区、风险收益分析、公司策略及求职者的谈判手段，指出薪资谈判是涨薪的关键机会。

- (2025-02-17) [50 Years of Travel Tips](202502/2025-02-17-50-years-of-travel-tips.md)
  - Tags: #read #guide
  - Summary: 作者分享了50年的旅行经验，建议围绕兴趣规划行程，灵活应对开放时间，体验当地家庭生活，参加当地婚礼，使用Google地图和Google Translate，轻装上阵，避免专业导游，信任当地人，记录旅行回忆等。

- (2025-02-17) [What to do about SQLITE_BUSY errors despite setting a timeout - Bert Hubert's writings](202502/2025-02-17-what-to-do-about-sqlite_busy-errors-despite-setting-a-timeout---bert-hubert%27s-writings.md)
  - Tags: #read #db
  - Summary: 文章讨论了SQLite中的SQLITE_BUSY错误，尤其是在WAL模式下的事务升级问题，并提供了避免该错误的解决方案，如使用BEGIN IMMEDIATE和减少写操作。

- (2025-02-16) [What are Signals?](202502/2025-02-16-what-are-signals.md)
  - Tags: #read #frontend
  - Summary: 信号在现代前端框架中广泛应用，提供状态管理和订阅机制。它包括基础信号、计算属性和副作用，能自动跟踪依赖变化并避免glitch问题。信号正被提议纳入JavaScript标准库，具有强大的响应式能力。

- (2025-02-16) [Next-level frosted glass with backdrop-filter • Josh W. Comeau](202502/2025-02-16-next-level-frosted-glass-with-backdrop-filter-%E2%80%A2-josh-w.-comeau.md)
  - Tags: #read #frontend
  - Summary: Josh W. Comeau分享如何使用创建逼真的磨砂玻璃效果，详解优化步骤、浏览器兼容性及3D边缘效果，并提供完整代码。

- (2025-02-16) [Relieving your Python packaging pain](202502/2025-02-16-relieving-your-python-packaging-pain.md)
  - Tags: #read #python #guide
  - Summary: 文章建议使用较旧的Python稳定版本，通过官方渠道安装，避免使用conda等工具，仅使用pip和venv管理包和虚拟环境，以减少Python打包问题。

- (2025-02-16) [A year of uv: pros, cons, and should you migrate](202502/2025-02-16-a-year-of-uv-pros%2C-cons%2C-and-should-you-migrate.md)
  - Tags: #read #python
  - Summary: uv是一款优秀的Python项目管理工具，具有低迁移成本、易用性、跨平台一致性等优势，支持快速安装Python和强大的依赖解析。但它也有不足，如无法解决某些打包问题和缓存占用大。建议优先尝试uv，但也需学习其他工具以应对特殊场景。

- (2025-02-15) [Lessons on thinking from large language models](202502/2025-02-15-lessons-on-thinking-from-large-language-models.md)
  - Tags: #read #llm
  - Summary: 大型语言模型（LLMs）在思考能力上有显著进步，强调实践胜于理论。LLMs易陷入“错误强化”，记录思维步骤和延迟思考可提高准确性。长期思考能力与原始智力同样重要，需通过实践和训练来提升。

- (2025-02-14) [Do you need permission from the government to do independent research?](202502/2025-02-14-do-you-need-permission-from-the-government-to-do-independent-research.md)
  - Tags: #read
  - Summary: 文章探讨了独立研究中机构审查委员会（IRB）审批的复杂性和必要性，指出几乎所有涉及人类受试者的研究都需要某种形式的IRB审批，涵盖联邦、州法律及FDA的独立规定。

- (2025-02-14) [How to add a directory to your PATH](202502/2025-02-14-how-to-add-a-directory-to-your-path.md)
  - Tags: #read #guide
  - Summary: 文章详细介绍了如何将目录添加到系统的PATH环境变量中，涵盖了不同shell（如bash、zsh、fish）的配置文件处理方法，并提供了常见问题的解决方案和注意事项。

- (2025-02-13) [URL-addressable Pyodide Python environments](202502/2025-02-13-url-addressable-pyodide-python-environments.md)
  - Tags: #read #python
  - Summary: 作者在使用Datasette Lite时发现并修复了一个Bug，展示了URL可寻址的Python环境的优势。文章详细描述了Datasette Lite的功能、插件支持及修复Bug的过程，强调了WebAssembly在复现和保存Bug方面的潜力。

- (2025-02-12) [Some esoteric versioning schemes (monotonic moronity)](202502/2025-02-12-some-esoteric-versioning-schemes-%28monotonic-moronity%29.md)
  - Tags: #read
  - Summary: 文章探讨了多种软件版本控制方案，包括SemVer、CalVer等主要方案，以及EffVer、0Ver等替代方案，分析了各自的优缺点，提出了选择版本控制方案应根据开发者的具体需求。

- (2025-02-11) [You are using Cursor AI incorrectly...](202502/2025-02-11-you-are-using-cursor-ai-incorrectly....md)
  - Tags: #read #llm
  - Summary: 文章探讨了如何通过构建标准库和自动化流程来最大化Cursor的潜力，指出了常见误区并展示了Cursor Rules的强大功能，同时展望了未来的自动化和自主化发展方向。

- (2025-02-10) [sans-IO: The secret to effective Rust for network services](202502/2025-02-10-sans-io-the-secret-to-effective-rust-for-network-services.md)
  - Tags: #read #deepdive #rust
  - Summary: 文章详细描述了错误代码524的超时问题，指出可能的原因包括服务器资源紧张，并提供了针对普通访客和网站所有者的具体建议，以及相关的附加信息和性能支持来源。

- (2025-02-08) [Once You're Laid Off, You'll Never Be the Same Again – Mert Bulan](202502/2025-02-08-once-you%27re-laid-off%2C-you%27ll-never-be-the-same-again-%E2%80%93-mert-bulan.md)
  - Tags: #read #career
  - Summary: 作者分享了被裁经历，感到难以置信和困惑，尽管公司财务良好。裁员前有预警信号，如活动取消和模糊的会议。裁员让作者反思工作的意义，建议其他员工遵守合同工时、避免过度付出，并持续寻找新机会。裁员后，作者对工作的看法发生了根本改变，认为工作仅仅是谋生手段。

- (2025-02-08) [The day I taught AI to read code like a Senior Developer](202502/2025-02-08-the-day-i-taught-ai-to-read-code-like-a-senior-developer.md)
  - Tags: #read #llm
  - Summary: 文章探讨了如何通过上下文感知和模式匹配提升AI对React代码的理解，使其更像资深开发者，而非初级开发者。实验证明，这种改进显著提升了AI的分析能力，并能捕捉未明确训练的内容，强调了代码理解的重要性。

- (2025-02-08) [为什么 TCP 建立连接需要三次握手](202502/2025-02-08-%E4%B8%BA%E4%BB%80%E4%B9%88-tcp-%E5%BB%BA%E7%AB%8B%E8%BF%9E%E6%8E%A5%E9%9C%80%E8%A6%81%E4%B8%89%E6%AC%A1%E6%8F%A1%E6%89%8B.md)
  - Tags: #read #network
  - Summary: TCP通过三次握手建立连接，确保双方通信功能正常，使用SYN、ACK等控制位确认序列号和数据传输。三次握手避免延迟包问题，确保连接可靠性。

- (2025-02-04) [Summarizing our recommendations for software documentation | nicole@web](202502/2025-02-04-summarizing-our-recommendations-for-software-documentation-nicole%40web.md)
  - Tags: #read #guide
  - Summary: 本文通过案例研究探讨了软件文档在敏捷初创企业中的作用，提出了高层文档、设计评审等关键建议，并通过访谈总结出协作、学习等价值观，强调了文档的重要性及其对团队和流程的影响。

- (2025-02-04) [Summarizing our recommendations for software documentation | nicole@web](202502/2025-02-04-summarizing-our-recommendations-for-software-documentation-nicole%40web.md)
  - Summary: 本文通过案例研究探讨了软件文档在敏捷初创企业中的作用，提出了高层文档、设计评审等关键建议，并通过访谈总结出协作、学习等价值观，强调了文档的重要性及其对团队和流程的影响。

- (2025-02-04) [The gist of s1: simple test time scaling](202502/2025-02-04-the-gist-of-s1-simple-test-time-scaling.md)
  - Tags: #read #llm
  - Summary: 文章讨论了通过提示AI模型继续思考来提高其回答准确性的方法，特别适用于复杂问题。该方法在数学竞赛问题上显著提高了模型性能，作者认为这种方法简单有效，并计划在未来研究中应用。

- (2025-02-04) [LLMs: harmful to technical innovation?](202502/2025-02-04-llms-harmful-to-technical-innovation.md)
  - Tags: #read #llm
  - Summary: LLMs因训练数据不足可能阻碍新兴技术的发展，尤其在资源和开发速度方面。然而，LLMs在其他领域仍可能推动技术进步。编程语言的选择和AI工具的支持也影响技术创新的方向。

- (2025-02-01) [Headline driven development - Slava Akhmechet](202502/2025-02-01-headline-driven-development---slava-akhmechet.md)
  - Tags: #read
  - Summary: 标题驱动开发是一种通过将项目分解为一系列简短标题并逐个完成的软件开发流程。它强调专注单一任务、设定激进截止日期和最小化工作量，从而提高沟通效率和优先级管理能力，快速推进项目进展。

- (2025-02-01) [Git: avoid reset --hard, use reset --keep instead - Adam Johnson](202502/2025-02-01-git-avoid-reset---hard%2C-use-reset---keep-instead---adam-johnson.md)
  - Tags: #read #git
  - Summary: 文章介绍了Git中的命令，重点对比了和选项。会丢弃未提交的更改，存在数据丢失风险，而则保留未提交的更改，更安全。建议使用并设置别名以提高效率。

- (2025-01-31) [The surprising way to save memory with BytesIO](202501/2025-01-31-the-surprising-way-to-save-memory-with-bytesio.md)
  - Tags: #read #py
  - Summary: 是Python中用于内存中存储字节数据的类。使用会导致内存使用量翻倍，而和方法则更高效，前者返回视图，后者返回对象且不增加内存。建议避免使用，优先使用或以最小化内存开销。

- (2025-01-28) [DeepSeek FAQ](202501/2025-01-28-deepseek-faq.md)
  - Tags: #read
  - Summary: DeepSeek发布了多个高效AI模型，如和，通过技术创新如DeepSeekMoE和DeepSeekMLA显著降低了训练和推理成本。在芯片禁令背景下，DeepSeek优化模型架构，展示了在受限硬件上实现高性能的可能性。其开源策略与OpenAI的闭源形成对比，推动了AI模型的普及和成本降低，预示着AI领域接近通用人工智能的实现。

- (2025-01-28) [Nomadic Infrastructure Design for AI workloads](202501/2025-01-28-nomadic-infrastructure-design-for-ai-workloads.md)
  - Tags: #read
  - Summary: 演讲者Xe分享了如何设计高效、低成本的生产级AI系统，重点讨论了计算、网络和存储的优化策略，如缩放到零、批量操作和加速冷启动。通过Docker镜像优化和游牧计算，系统可跨平台运行，减少对特定供应商的依赖。演讲还展示了按需启动GPU的现场演示，并提供了联系方式供观众提问。

- (2025-01-27) [My failed attempt to shrink all npm packages by 5%](202501/2025-01-27-my-failed-attempt-to-shrink-all-npm-packages-by-5%25.md)
  - Tags: #read
  - Summary: 作者提出使用Zopfli压缩工具减少npm包大小的提案，实验证明可行且能减少约6.2%的大小。尽管提案被npm维护者拒绝，作者从中学会了如何提交RFC，并认识到实施改进需权衡利弊。尽管提案未通过，作者仍在自己项目中继续使用Zopfli进行优化。

- (2025-01-27) [The Short Case for Nvidia Stock](202501/2025-01-27-the-short-case-for-nvidia-stock.md)
  - Tags: #read
  - Summary: 作者凭借丰富的投资分析和技术背景，分析了Nvidia在AI领域的强势地位及其面临的挑战。Nvidia凭借技术垄断、高利润率和强大的研发投入，在AI硬件市场占据主导地位。然而，市场竞争加剧、硬件创新和价格压力可能对其未来增长构成威胁。尽管如此，作者对Nvidia的长期前景持乐观态度，认为其将继续在AI领域发挥重要作用。

- (2025-01-25) [Learn Yjs by Jamsocket](202501/2025-01-25-learn-yjs-by-jamsocket.md)
  - Tags: #books
  - Summary: Learn Yjs 是一个交互式教程系列，专注于使用 Yjs CRDT 库构建实时协作应用。教程涵盖基础知识、分布式状态处理、CRDT 介绍及挑战解决方案，通过互动演示和代码练习帮助用户深入理解。项目由 Jamsocket 开发，使用 Astro 和 React 构建，支持实时同步和多用户互动。

- (2025-01-25) [OS in 1,000 Lines](202501/2025-01-25-os-in-1%2C000-lines.md)
  - Tags: #books
  - Summary: 本书介绍了如何用1000行C语言代码构建一个小型操作系统，涵盖上下文切换、分页、用户态、命令行shell、磁盘驱动和文件读写等基础功能。开发过程中调试困难但成就感强，适合熟悉C语言和类UNIX环境的读者。示例代码可在GitHub下载，书籍和代码分别基于CC BY 4.0和MIT协议。鼓励读者探索操作系统开发的乐趣。

- (2025-01-25) [Safe Assignment | Alan Johnson](202501/2025-01-25-safe-assignment-alan-johnson.md)
  - Tags: #read #js
  - Summary: Alan Johnson 讨论了 JavaScript 中新的安全赋值操作符（?=）提案，旨在简化 try/catch 块中的错误处理。他实现了一个  函数，支持同步和异步操作，减少代码冗余。虽然不确定是否会实际使用，但他认为这次探索很有趣，并邀请读者反馈。

- (2025-01-25) [A WebAssembly compiler that fits in a tweet](202501/2025-01-25-a-webassembly-compiler-that-fits-in-a-tweet.md)
  - Tags: #read #web
  - Summary: 该项目通过JavaScript实现了一个极简的WebAssembly编译器，将逆波兰表示法的算术表达式编译为WebAssembly模块。通过一系列代码优化技巧，编译器从最初的269字节优化至192字节。文章详细解析了优化过程、隐式设计决策以及未实现的优化技巧，并推荐了相关学习资源。最终，项目不仅展示了WebAssembly的内部机制，还为未来改进提供了方向。

- (2025-01-25) [Working fast and slow](202501/2025-01-25-working-fast-and-slow.md)
  - Tags: #read #career
  - Summary: 作者分享了自己适应不同工作节奏的经验，强调接受高效日和低效日的差异。高效日专注于高优先级任务，低效日则处理简单任务。作者认为这种策略在大科技公司中尤为适用，能够有效平衡工作压力和提高生产力。

- (2025-01-24) [Is TypeScript Good?—A Reply to Rach Smith — Sympolymathesy, by Chris Krycho](202501/2025-01-24-is-typescript-good-%E2%80%94a-reply-to-rach-smith-%E2%80%94-sympolymathesy%2C-by-chris-krycho.md)
  - Tags: #read #design
  - Summary: 文章讨论了TypeScript在JavaScript开发中的实用性，强调了其错误捕捉、代码可持续性和系统“库存”提升的价值。作者Chris Krycho认同TypeScript可能引发“聪明代码”陷阱，但也指出其在提高代码质量和未来扩展能力方面的优势。文章建议在引入TypeScript时平衡短期功能交付和长期维护投入，强调其对代码库长期可持续性的重要性。

- (2025-01-24) [Why are big tech companies so slow?](202501/2025-01-24-why-are-big-tech-companies-so-slow.md)
  - Tags: #read
  - Summary: 大公司开发速度慢的主要原因是功能数量庞大且复杂，新功能与现有功能的交互增加了开发难度。尽管减少功能可能简化开发，但大公司依赖功能驱动收入，因此更关注边际功能的开发。复杂性导致认知负担增加，开发速度变慢，但大公司仍愿意为高薪支付以捕获边际价值。

- (2025-01-24) [The Essence of Successful Abstractions — Sympolymathesy, by Chris Krycho](202501/2025-01-24-the-essence-of-successful-abstractions-%E2%80%94-sympolymathesy%2C-by-chris-krycho.md)
  - Tags: #read
  - Summary: 文章探讨了软件开发中复杂性的不可避免性，并介绍了如何通过类型系统、测试、Rust和TypeScript等工具来管理和隔离复杂性。Rust通过类型系统和借用检查器隔离复杂性，而TypeScript则揭示并帮助管理现有复杂性。文章强调了复杂性隔离的价值，尽管并非总能实现，但它有助于提高开发效率和代码质量。

- (2025-01-22) [AI Mistakes Are Very Different from Human Mistakes - Schneier on Security](202501/2025-01-22-ai-mistakes-are-very-different-from-human-mistakes---schneier-on-security.md)
  - Tags: #read #llm
  - Summary: AI错误与人类错误有显著差异，表现为随机性和怪异性，且不伴随无知。应对AI错误需要新的安全系统和研究方向，如使AI错误更接近人类错误或建立专门的错误纠正系统。理解AI错误的相似性和差异性有助于更好地设计和应用AI系统。

- (2025-01-21) [ What I've learned about writing AI apps so far | Seldo.com](202501/2025-01-21-what-i%27ve-learned-about-writing-ai-apps-so-far-seldo.com.md)
  - Tags: #read #llm
  - Summary: 作者分享了基于大语言模型（LLM）开发AI应用的经验，强调LLM本质上是高级的文本压缩工具，擅长将大量文本转化为简洁内容，但在生成长文本或复杂任务时表现有限。开发者应明确LLM的局限性，优先使用常规编程，避免过度依赖其能力。LLM无法替代人类工作，合理设计应用场景是关键。

- (2025-01-19) [Protecting your time from predators in large tech companies](202501/2025-01-19-protecting-your-time-from-predators-in-large-tech-companies.md)
  - Tags: #read #people
  - Summary: 在大型科技公司中，软件工程师需要谨慎管理时间，避免被“时间掠夺者”利用。帮助他人虽有益，但不应影响核心项目责任。识别并应对低努力请求，保护时间，专注于主要工作。

- (2025-01-18) [一个副业应用的开发心得](202501/2025-01-18-%E4%B8%80%E4%B8%AA%E5%89%AF%E4%B8%9A%E5%BA%94%E7%94%A8%E7%9A%84%E5%BC%80%E5%8F%91%E5%BF%83%E5%BE%97.md)
  - Tags: #read #deepdive
  - Summary: 诗鲸是一款专注于诗词学习的Android应用，主要面向学生群体，提供诗词查找、推荐等功能。应用采用订阅收费模式，初期收入较好，后期趋于稳定。开发过程中面临版权、支付、推广等挑战，未来计划尝试独立开发新项目。

- (2025-01-16) [布局 2025：我的时间管理三原则 - 少数派](202501/2025-01-16-%E5%B8%83%E5%B1%80-2025%EF%BC%9A%E6%88%91%E7%9A%84%E6%97%B6%E9%97%B4%E7%AE%A1%E7%90%86%E4%B8%89%E5%8E%9F%E5%88%99---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 文章介绍了三个时间管理原则：根据能量等级安排任务、主动规划时间而非依赖截止日期、快速验证避免完美主义。作者建议通过记录能量等级、任务批处理和工具使用来提高效率，最终目标是高效完成重要事项并享受生活。

- (2025-01-15) [「君の名は。」の二人は例の階段で出会えるのか](202501/2025-01-15-%E3%80%8C%E5%90%9B%E3%81%AE%E5%90%8D%E3%81%AF%E3%80%82%E3%80%8D%E3%81%AE%E4%BA%8C%E4%BA%BA%E3%81%AF%E4%BE%8B%E3%81%AE%E9%9A%8E%E6%AE%B5%E3%81%A7%E5%87%BA%E4%BC%9A%E3%81%88%E3%82%8B%E3%81%AE%E3%81%8B.md)
  - Tags: #read
  - Summary: 文章通过模拟实验探讨了电影《你的名字》中男女主角在新宿地区随机行走相遇的可能性。实验结果显示，两人在4天内能够相遇，但通过优化行走策略，如倾向于对方可能的方向或增加对须贺神社的偏好，可以显著缩短相遇时间。最终结论验证了两人在新宿地区相遇的可能性，并提出了优化相遇策略的方法。

- (2025-01-14) [Timeouts and cancellation for humans — njs blog](202501/2025-01-14-timeouts-and-cancellation-for-humans-%E2%80%94-njs-blog.md)
  - Tags: #read #language
  - Summary: 文章讨论了在处理外部系统交互时，超时和取消机制的重要性及其挑战。传统的超时处理方法存在局限性，而Trio库提出的取消范围（Cancel Scopes）机制通过自动化传递取消令牌，简化了代码复杂性，提升了可靠性和可维护性。该机制适用于同步单线程Python、asyncio及其他编程语言，为超时和取消处理提供了创新解决方案。

- (2025-01-14) [Notes on structured concurrency, or: Go statement considered harmful — njs blog](202501/2025-01-14-notes-on-structured-concurrency%2C-or-go-statement-considered-harmful-%E2%80%94-njs-blog.md)
  - Tags: #read #language
  - Summary: 文章总结了并发API的常见实现方式，介绍了Trio库的Nursery机制及其优势，讨论了语句的历史与问题，并类比了语句的破坏性。Nursery机制通过结构化并发控制流，解决了语句带来的问题，保留了函数抽象，支持自动资源清理和错误传播。未来，移除语句有望提升并发编程的可靠性和可维护性。

- (2025-01-14) [浅谈DSPy和自动化提示词工程（中） - 铁蕾的个人博客](202501/2025-01-14-%E6%B5%85%E8%B0%88dspy%E5%92%8C%E8%87%AA%E5%8A%A8%E5%8C%96%E6%8F%90%E7%A4%BA%E8%AF%8D%E5%B7%A5%E7%A8%8B%EF%BC%88%E4%B8%AD%EF%BC%89---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: DSPy是一个通过编程简化语言模型交互的框架，使用函数签名形式隐藏提示词生成过程。其核心优化器MIPROv2通过生成和筛选few-shot示例及指令候选集来优化模型性能。下一篇文章将探讨DSPy与APE的区别及工程启示。

- (2025-01-14) [Playground Wisdom: Threads Beat Async/Await](202501/2025-01-14-playground-wisdom-threads-beat-async-await.md)
  - Tags: #read #language
  - Summary: Armin Ronacher认为async/await在大多数编程语言中是不良抽象，主张使用线程作为更好的并发模型。他指出async/await存在背压处理不足、函数着色、未解决Promise等问题，而线程提供了更灵活的挂起能力和并发处理。作者推崇Java的Project Loom等虚拟线程实现，并认为结构化并发和通道是未来并发编程的关键方向。

- (2025-01-14) [Crushing JIRA tickets is a party trick, not a path to impact](202501/2025-01-14-crushing-jira-tickets-is-a-party-trick%2C-not-a-path-to-impact.md)
  - Tags: #read #people
  - Summary: 文章强调了工程师应关注对公司战略有重大影响的项目，而非仅仅完成JIRA票务。建议定期评估工作的重要性，果断放弃不再重要的任务，不依赖管理层的明确指示，并谨慎推动新想法。

- (2025-01-13) [o1 isn’t a chat model (and that’s the point)](202501/2025-01-13-o1-isn%E2%80%99t-a-chat-model-%28and-that%E2%80%99s-the-point%29.md)
  - Tags: #read #llm
  - Summary: o1是一款新型AI工具，擅长生成完整报告和解决复杂问题，尤其在医学诊断和概念解释方面表现优异。然而，其写作风格单一，构建完整应用仍需迭代。用户体验上存在延迟和界面设计不足的问题。未来，o1有望在需要高延迟、深度推理的任务中发挥更大作用，开发者也将探索更多创新应用。

- (2025-01-12) [Agents](202501/2025-01-12-agents.md)
  - Tags: #read #llm
  - Summary: 智能代理是AI研究的核心目标，能够感知环境并采取行动，广泛应用于多个领域。其成功依赖于工具选择和规划能力，基础模型的发展为其提供了巨大潜力，但也带来了新的挑战和安全风险。

- (2025-01-12) [What's involved in getting a "modern" terminal setup?](202501/2025-01-12-what%27s-involved-in-getting-a-modern-terminal-setup.md)
  - Tags: #read
  - Summary: 现代终端体验需要多方面的配置，包括支持多行复制粘贴、无限历史记录、24位颜色、剪贴板集成等功能。推荐使用或作为shell，支持24位颜色的终端模拟器，以及开箱即用的文本编辑器如或。配置过程中需注意相互影响，逐步调整，找到适合自己的稳定状态。

- (2025-01-11) [Start Presentations on the Second Slide](202501/2025-01-11-start-presentations-on-the-second-slide.md)
  - Tags: #read #hack
  - Summary: 文章探讨了在技术演示中如何通过调整演示顺序来吸引观众注意力。建议将第二张幻灯片（通常是问题或挑战）放在开头，以立即引起观众兴趣。这种方法能激发程序员的解决问题欲望，使他们对背景信息和解决方案产生兴趣，从而提高演示效果。

- (2025-01-11) [Collection of insane and fun facts about SQLite - blag](202501/2025-01-11-collection-of-insane-and-fun-facts-about-sqlite---blag.md)
  - Tags: #read
  - Summary: SQLite是全球最广泛使用的数据库，由三人团队维护，起源于美国军舰上的需求。它采用公共领域许可证，不接受外部贡献，测试代码量远超实际代码量。SQLite通过销售许可证和支持服务盈利，性能优异，但存在一些限制。其独特性和高效性使其在数据库领域占据重要地位。

- (2025-01-11) [Everything Must Be Paid for Twice](202501/2025-01-11-everything-must-be-paid-for-twice.md)
  - Tags: #read
  - Summary: 文章探讨了“双重支付理论”，即购买物品的第一价格（金钱）和使用物品的第二价格（努力和时间）。现代生活中，人们往往支付了第一价格却忽略了第二价格，导致资源浪费和未实现的潜力。通过减少不必要的购买并专注于支付第二价格，可以更充分地利用已有资源，获得更大的满足感。

- (2025-01-09) [Double-keyed Caching: How Browser Cache Partitioning Changed the Web](202501/2025-01-09-double-keyed-caching-how-browser-cache-partitioning-changed-the-web.md)
  - Tags: #read #frontend
  - Summary: 双键缓存模型通过引入顶级站点和资源URL作为缓存键，有效防止跨站点跟踪和隐私泄露，但导致缓存命中率下降和网络带宽增加。为应对这一变化，建议优化域名策略、自托管关键资源、调整包边界与域边界对齐，并实施性能监控。尽管带来性能成本，双键缓存是网络隐私演变的必要步骤，未来需平衡隐私与性能。

- (2025-01-08) [Why is hash(-1) == hash(-2) in Python?](202501/2025-01-08-why-is-hash%28-1%29-%3D%3D-hash%28-2%29-in-python.md)
  - Tags: #read #py
  - Summary: 作者在Reddit上发现Python中和都返回的现象，通过查看Python源码发现被用作错误标志，因此哈希函数返回以避免冲突。文章强调了阅读源码的重要性，并鼓励通过源码解决问题。

- (2025-01-08) [How I program with LLMs](202501/2025-01-08-how-i-program-with-llms.md)
  - Tags: #read #llm
  - Summary: 作者通过实验发现，LLMs在编程中具有显著价值，尤其在自动补全、搜索和聊天驱动编程方面。LLMs能提升生产力，减少重复性工作，并生成初稿代码，尽管有时需要验证和修复。未来，编程方式可能趋向专门化，测试将更全面，代码复用减少。作者还开发了自动化工具sketch.dev，以提升LLMs在Go编程中的效率。

- (2025-01-07) [htmx ~ The future of htmx](202501/2025-01-07-htmx-~-the-future-of-htmx.md)
  - Tags: #read #frontend
  - Summary: htmx起源于intercooler.js，旨在模仿jQuery的易用性和稳定性，成为构建长期在线网站的有用工具。htmx团队强调API稳定性，避免频繁更新，并通过扩展API和改进工具来增强功能。未来，htmx计划通过标准化和推广超媒体理念，进一步融入Web平台。

- (2025-01-05) [What we learned copying all the best code assistants](202501/2025-01-05-what-we-learned-copying-all-the-best-code-assistants.md)
  - Tags: #read #llm
  - Summary: Val Town团队通过不断集成最新代码生成工具（如GitHub Copilot、ChatGPT、Claude Artifacts等），优化代码补全和生成体验。他们开发了Townie工具，支持快速生成全栈应用，并计划引入多文件编辑和自动错误修复功能。团队致力于提供无需部署的托管服务和API，未来将继续开发完全集成的Web AI代码编辑器，保持合作精神并鼓励用户反馈。

- (2025-01-05) [Using LLMs and Cursor to become a finisher](202501/2025-01-05-using-llms-and-cursor-to-become-a-finisher.md)
  - Tags: #read #llm
  - Summary: 作者在2024年通过使用LLMs和Cursor IDE显著提升了业余项目的开发效率，完成了多个项目的v1版本。他分享了项目开发流程和技巧，强调通过细化需求、快速初始化和迭代开发来保持动力，并建议读者尝试这些工具以提升项目完成效率。

- (2025-01-04) [Mistakes engineers make in large established codebases](202501/2025-01-04-mistakes-engineers-make-in-large-established-codebases.md)
  - Tags: #read #guide
  - Summary: 大型代码库的维护面临诸多挑战，如学习难度高、一致性要求严格等。一致性是避免问题、便于未来改进的关键。工程师需理解服务使用情况、依赖管理和测试限制，并谨慎处理代码移除。大型代码库通常产生公司主要价值，值得投入精力维护。在开发新功能时，必须研究现有实践并遵循模式，同时依赖监控和防御性编程来捕捉错误。

- (2025-01-04) [The 70% problem: Hard truths about AI-assisted coding](202501/2025-01-04-the-70%25-problem-hard-truths-about-ai-assisted-coding.md)
  - Tags: #read #llm
  - Summary: AI辅助开发显著提升了生产力，但软件质量未显著改善。高级工程师通过AI加速已知任务和原型设计，而初级工程师则面临代码质量低和学习障碍的问题。AI工具的最佳用途是作为经验丰富开发者的原型加速器和学习辅助工具。未来，AI将具备更高的自主性和多模态能力，但创建高质量软件仍需人类的同理心和工程纪律。AI的真正价值在于加速迭代和实验，而非替代良好的软件实践。

- (2025-01-04) [What can strong engineers do that weak engineers can't?](202501/2025-01-04-what-can-strong-engineers-do-that-weak-engineers-can%27t.md)
  - Tags: #read
  - Summary: 文章讨论了工程师的能力差异，强调强工程师的核心在于完成其他工程师无法完成的任务，如复杂项目交付和解决难题。普通工程师能处理大多数常规任务，而弱工程师几乎无法完成任何任务。文章还提供了与弱高级工程师合作的建议，强调保持职业态度和保护团队时间。结论呼吁工程师扩大自己的能力范围，并在与弱工程师合作时保持友好但保护自己的时间。

- (2025-01-03) [Can LLMs write better code if you keep asking them to “write better code”?](202501/2025-01-03-can-llms-write-better-code-if-you-keep-asking-them-to-%E2%80%9Cwrite-better-code%E2%80%9D.md)
  - Tags: #read
  - Summary: 2023年11月，OpenAI在ChatGPT中集成了DALL-E 3的图像生成功能，展示了LLM在生成内容时的迭代能力。随后，实验探讨了通过不断要求LLM“write better code”来改进代码质量的可能性。实验使用Claude 3.5 Sonnet生成Python代码，并通过多次迭代优化代码性能，最终提升100倍。实验表明，提示工程可以显著加速代码优化，但仍需人工干预以确保代码的正确性和效率。所有代码和实验数据可在GitHub上获取。

- (2025-01-03) [alufers/mitmproxy2swagger](202501/2025-01-03-alufers-mitmproxy2swagger.md)
  - Tags: #tools
  - Summary: mitmproxy2swagger是一个自动化工具，可将mitmproxy捕获的流量或浏览器导出的HAR文件转换为OpenAPI 3.0规范，逆向工程REST API。支持Python和Docker安装，提供详细的安装和使用指南，开发者可通过poetry和pytest进行依赖管理和测试。项目采用MIT许可证。

- (2024-12-29) [On Long Term Software Development - Bert Hubert's writings ](202412/2024-12-29-on-long-term-software-development---bert-hubert%27s-writings.md)
  - Tags: #read
  - Summary: Bert Hubert在荷兰选举委员会的演讲中强调了长期软件开发的重要性，核心原则包括保持代码简单、谨慎管理依赖、编写全面测试、详细记录设计决策、保持团队稳定性，并考虑开源以提高质量。他还推荐了多本经典书籍，帮助开发者应对长期项目中的挑战。

- (2024-12-29) [Why You Are Probably An NPC](202412/2024-12-29-why-you-are-probably-an-npc.md)
  - Tags: #read
  - Summary: 随着心理学和算法的进步，人类行为越来越像机器人，表现出高度可预测的模式。大脑的“认知吝啬”原则使人们倾向于采取思维捷径，导致行为像游戏中的NPC。文章将NPC分为五种类型，并指出其行为根源在于人类的本能和信息过载。通过优先级划分和对抗性学习，可以避免成为NPC，形成更有根据的观点。

- (2024-12-29) [Useful built-in macOS command-line utilities](202412/2024-12-29-useful-built-in-macos-command-line-utilities.md)
  - Tags: #read
  - Summary: 本文介绍了多个实用的macOS命令行工具，涵盖Keychain访问、文件操作、复制粘贴、时间管理、网络测试、防止睡眠、UUID生成等功能。还推荐了图像处理、音频管理、磁盘工具等高级命令，帮助用户更高效地管理和自动化任务。

- (2024-12-29) [My Approach to Building Large Technical Projects](202412/2024-12-29-my-approach-to-building-large-technical-projects.md)
  - Tags: #read
  - Summary: 文章总结了启动和推进大型技术项目的策略，强调将大任务分解为小任务以保持动力，通过早期成果和自动化测试验证进展，并尽快达到演示阶段。作者建议在个人项目中优先构建所需功能，并尽早使用自己的软件，以发现和解决问题。整个过程注重实际成果和持续迭代，以保持动力和推进项目进展。

- (2024-12-27) [Sometimes I cache: implementing lock-free probabilistic caching](202412/2024-12-27-sometimes-i-cache-implementing-lock-free-probabilistic-caching.md)
  - Tags: #read
  - Summary: HTTP缓存通过缓存锁或概率性重新验证来防止缓存雪崩问题。概率性方法通过模拟掷骰子决定是否请求源服务器，减少延迟和故障风险，但无法保证确定性。最优解决方案基于指数分布的概率函数，适用于高性能缓存场景。实际应用中，概率性方法在特定场景下表现优异，鼓励开发者探索其实现。

- (2024-12-27) [A black cat in 2032 bytes](202412/2024-12-27-a-black-cat-in-2032-bytes.md)
  - Tags: #hack
  - Summary: 作者为Taper杂志创作了名为“Light Switch”的作品，通过图像压缩、数据URL嵌入、动画效果和代码优化等技术手段，将作品控制在2048字节以内。作品核心是一只黑猫，通过多次优化和调整，最终实现了生动的眨眼效果和灯光控制。作者感谢了合作伙伴、Taper团队和猫咪Kyppie的贡献。

- (2024-12-26) [Cognitive load is what matters](202412/2024-12-26-cognitive-load-is-what-matters.md)
  - Tags: #read
  - Summary: 文章探讨了软件开发中认知负荷的概念及其影响，提出了减少认知负荷的多种实践方法，包括优化代码结构、简化条件语句、避免过度分层和依赖框架等。通过降低外在认知负荷，开发者可以提高代码的可维护性和理解性，从而减少时间和成本。

- (2024-12-26) [Driving Force](202412/2024-12-26-driving-force.md)
  - Tags: #read
  - Summary: 作者在母亲和同伴的影响下开始学习驾驶，经历了从紧张到逐渐适应的过程。通过私人教练的指导，作者逐渐掌握了驾驶技巧，并从中体验到驾驶的冥想般感受。尽管驾驶成为了一种逃避现实的方式，作者仍然更倾向于步行，认为移动的方式并不重要，重要的是能够以自己的方式在世界中自由移动。

- (2024-12-24) [当患有 ADHD 的工程师坐上了名为人工智能的四驱赛博轮椅](202412/2024-12-24-%E5%BD%93%E6%82%A3%E6%9C%89-adhd-%E7%9A%84%E5%B7%A5%E7%A8%8B%E5%B8%88%E5%9D%90%E4%B8%8A%E4%BA%86%E5%90%8D%E4%B8%BA%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E7%9A%84%E5%9B%9B%E9%A9%B1%E8%B5%9B%E5%8D%9A%E8%BD%AE%E6%A4%85.md)
  - Tags: #read
  - Summary: 文章探讨了大语言模型如何帮助ADHD患者将想法转化为作品，介绍了ADHD的特点、大语言模型的功能与局限，并提出了“蟹化”策略和任务分解方法。作者通过实践展示了ADHD患者如何利用工具克服困难，完成复杂项目。

- (2024-12-23) [My approach to running a link blog](202412/2024-12-23-my-approach-to-running-a-link-blog.md)
  - Tags: #read
  - Summary: 作者从2003年开始运营链接博客，记录发现的内容并附上评论。2024年升级支持Markdown，增加创作者信息、引用段落等，提升内容丰富性。技术上基于Django，实现图片处理、搜索和草稿功能。鼓励通过链接博客分享有趣内容，为社区贡献价值。

- (2024-12-23) [Codifying a ChatGPT workflow into a malleable GUI](202412/2024-12-23-codifying-a-chatgpt-workflow-into-a-malleable-gui.md)
  - Tags: #read
  - Summary: 文章探讨了利用大语言模型（LLMs）如GPT-4构建个人定制GUI工具的可能性，通过实际案例展示了如何优化工作流，减少手动操作，提升效率，并展望了未来非程序员参与自定义工具开发的前景。

- (2024-12-23) [AI-generated tools can make programming more fun](202412/2024-12-23-ai-generated-tools-can-make-programming-more-fun.md)
  - Tags: #read
  - Summary: 作者通过AI辅助开发了一个自定义调试器UI，帮助解决了Prolog解释器中的调试难题，提升了编程效率和乐趣，实现了快速迭代和个性化工具构建。

- (2024-12-22) [The Untold Story of SQLite - CoRecursive Podcast](202412/2024-12-22-the-untold-story-of-sqlite---corecursive-podcast.md)
  - Tags: #read
  - Summary: 《CoRecursive》播客采访了SQLite开发者Richard Hipp，探讨了SQLite的起源、广泛应用及其独立开发和严格测试的成功之道。SQLite已成为全球核心基础设施，Richard通过自给自足的开发和高质量标准确保了其长期稳定性和可维护性。

- (2024-12-22) [Being on The Semantic Web is easy, and, frankly, well worth the bother](202412/2024-12-22-being-on-the-semantic-web-is-easy%2C-and%2C-frankly%2C-well-worth-the-bother.md)
  - Tags: #read
  - Summary: 文章探讨了Web 3.0的真正含义，指出语义网是旧的Web 3.0，现已广泛应用。通过JSON-LD格式嵌入元数据，语义网能提升社交媒体预览、搜索引擎优化和自动化工具处理能力。尽管普及低调，语义网已成为现代网络的重要组成部分，未来有望进一步推广。

- (2024-12-22) [Building effective agents](202412/2024-12-22-building-effective-agents.md)
  - Tags: #read #guide #llm
  - Summary: Anthropic分享了构建大型语言模型代理的经验，强调简单、可组合的模式，建议从简单解决方案开始，逐步增加复杂性，并提供了实用的构建块和模式组合建议。

- (2024-12-19) [Java in the Small](202412/2024-12-19-java-in-the-small.md)
  - Tags: #read
  - Summary: 文章讨论了Java在小型程序中的适用性，强调了现代Java的改进和工具支持，如直接运行.java文件、简化代码的隐式类和记录等特性。Java在处理重复任务和探索性编程中表现出色，尽管某些功能如JSON处理和命令行工具需依赖第三方库。JBang等工具进一步提升了Java脚本的开发体验。

- (2024-12-19) [Building Python tools with a one-shot prompt using uv run and Claude Projects](202412/2024-12-19-building-python-tools-with-a-one-shot-prompt-using-uv-run-and-claude-projects.md)
  - Tags: #read #hack
  - Summary: 作者分享了使用Claude和uv构建一次性Python工具的经验，通过内联依赖和uv run实现快速开发和运行，展示了如何利用LLM生成高效的单文件工具。

- (2024-12-18) [Problem Driven Development](202412/2024-12-18-problem-driven-development.md)
  - Tags: #read
  - Summary: 文章讨论了高级技术角色在制定技术路线图时遇到的困难，提出问题驱动开发方法，强调优先解决实际问题，并通过定期审查和合理评估技术债务来制定有效的技术路线图，最终建议保持问题导向，避免过度依赖权威和解决方案导向。

- (2024-12-17) [DSPy下篇：兼论o1、Inference-time Compute和Reasoning - 铁蕾的个人博客](202412/2024-12-17-dspy%E4%B8%8B%E7%AF%87%EF%BC%9A%E5%85%BC%E8%AE%BAo1%E3%80%81inference-time-compute%E5%92%8Creasoning---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: 本文总结了DSPy的设计思想，探讨了其在AI领域的应用，包括算力投入阶段、模块化与多阶段优化、RL与推理等。文章还讨论了DSPy的开发模式启示和存在的问题，指出AI技术将通过新的软件形式提升问题处理效率。

- (2024-12-17) [浅谈DSPy和自动化提示词工程（上） - 铁蕾的个人博客](202412/2024-12-17-%E6%B5%85%E8%B0%88dspy%E5%92%8C%E8%87%AA%E5%8A%A8%E5%8C%96%E6%8F%90%E7%A4%BA%E8%AF%8D%E5%B7%A5%E7%A8%8B%EF%BC%88%E4%B8%8A%EF%BC%89---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: 文章探讨了如何将大模型沟通转化为工程问题，重点介绍了自动化提示词工程（APE）和开源框架DSPy，分析了提示词分类、DSPy核心概念及运行示例，并提出了遗留问题。

- (2024-12-16) [Preferring throwaway code over design docs](202412/2024-12-16-preferring-throwaway-code-over-design-docs.md)
  - Tags: #read
  - Summary: 文章探讨了软件开发中设计与代码的关系，强调通过“编码狂欢”发现设计，而非依赖设计文档。提出使用草稿PR进行原型开发，尽早达成共识，并通过PR作为动态文档。设计文档在特定场景下有用，但容易过时，代码更具说服力。

- (2024-12-14) [Everything that turned out well in my life followed the same design process](202412/2024-12-14-everything-that-turned-out-well-in-my-life-followed-the-same-design-process.md)
  - Tags: #read #life
  - Summary: 文章探讨了通过“展开”过程设计成功生活的方法，强调从环境出发，通过观察、迭代和反馈循环，逐步调整设计以契合个人需求和兴趣，最终实现与环境的高度契合。

- (2024-12-14) [A blog post is a very long and complex search query to find fascinating people and make them route interesting stuff to your inbox](202412/2024-12-14-a-blog-post-is-a-very-long-and-complex-search-query-to-find-fascinating-people-and-make-them-route-interesting-stuff-to-your-inbox.md)
  - Tags: #read #people
  - Summary: 作者通过写作与互联网互动，发现写作不仅是表达思想，更是连接志同道合者的工具，帮助建立社区并塑造新文化。

- (2024-12-14) [The age of average — Alex Murrell](202412/2024-12-14-the-age-of-average-%E2%80%94-alex-murrell.md)
  - Tags: #read
  - Summary: 文章探讨了全球范围内艺术、室内设计、建筑、汽车、外貌、媒体内容和品牌等多个领域的趋同现象，揭示了尽管人们自认为独特，但实际上在审美和生活方式上存在高度相似性。

- (2024-12-14) [Smarter than 'Ctrl+F': Linking Directly to Web Page Content](202412/2024-12-14-smarter-than-%27ctrl%2Bf%27-linking-directly-to-web-page-content.md)
  - Tags: #read #frontend
  - Summary: 文本片段允许精确链接到网页中的特定文本，无需ID。通过特殊URL语法，浏览器可解析并高亮显示目标文本。该功能在主流浏览器中支持，但样式和行为略有差异。未来期待更多AI系统使用此功能，并希望浏览器提供更便捷的生成方式。

- (2024-12-14) [Franzelio - Draw Lines, Make Music, Share Your Instrument](202412/2024-12-14-franzelio---draw-lines%2C-make-music%2C-share-your-instrument.md)
  - Tags: #tools
  - Summary: Franzelio是一款2024年推出的绘画与音乐创作工具，用户通过绘制线条生成音乐并分享作品，由Franz Enzenhofer创建。

- (2024-12-14) [Make better documents. - Anil Dash](202412/2024-12-14-make-better-documents.---anil-dash.md)
  - Tags: #read #guide
  - Summary: 文章讨论了文档制作中的常见问题，强调了了解受众和目标的重要性，建议从共情和视角出发，避免过度格式化，合理利用空白和项目符号，有目的地使用图像，掌握工具，注意信息顺序和排序，明确结论，提供导航，提出可回答的问题，重申使命和目标，并正确命名文档。

- (2024-12-14) [Systems: What does a board of directors do? - Anil Dash](202412/2024-12-14-systems-what-does-a-board-of-directors-do---anil-dash.md)
  - Tags: #read #people
  - Summary: 董事会负责确保组织高效运作，涵盖领导、资源、风险和愿景等方面。其运作包括定期会议、信息简报和战略讨论，成员需具备专业知识和积极参与。董事会类型多样，成员选拔应注重多样性和公平性，以提升透明度和有效性。

- (2024-12-14) [Networking For People Who Don’t Network](202412/2024-12-14-networking-for-people-who-don%E2%80%99t-network.md)
  - Tags: #read #guide #life
  - Summary: 文章强调了建立和维护网络的重要性，通过与同事和职场外的人积极互动，分享个人信息，定期见面，避免怪异行为，可以有效扩展和维护网络，从而提升工作和生活质量。

- (2024-12-13) ["Rules" that terminal programs follow](202412/2024-12-13-rules-that-terminal-programs-follow.md)
  - Tags: #read #deepdive
  - Summary: 文章讨论了终端程序的职责划分和常见行为规则，包括响应、、等操作，使用16种颜色，支持readline键绑定等。这些规则描述了程序的常见行为，但并非强制标准，用户需逐步学习并识别例外。

- (2024-12-12) [Gist of Go: Pipelines](202412/2024-12-12-gist-of-go-pipelines.md)
  - Tags: #read #golang
  - Summary: 本文是《Go并发编程》书籍的一部分，重点介绍了如何使用goroutine和channel构建并发管道，涵盖了goroutine泄露、取消通道、合并通道、管道构建及防止goroutine泄露等内容，强调了并发编程中的常见问题和解决方法。

- (2024-12-11) [The Depths of Wikipedians—Asterisk](202412/2024-12-11-the-depths-of-wikipedians%E2%80%94asterisk.md)
  - Tags: #read
  - Summary: Annie Rauwerda通过“Depths of Wikipedia”账号分享维基百科的晦涩内容，揭示了维基百科社区的多样性和复杂性。编辑者动机各异，编辑过程低效，规则繁多。维基百科在某些领域表现出色，但存在性别差距和质量不均问题。新编辑者需适应文化，代际差异和基金会关系也影响其未来发展。尽管LLM兴起，维基百科仍强调信息准确性。

- (2024-12-11) [Why my new audiobook “The Software Engineer's Guidebook” is everywhere except on Audible](202412/2024-12-11-why-my-new-audiobook-%E2%80%9Cthe-software-engineer%27s-guidebook%E2%80%9D-is-everywhere-except-on-audible.md)
  - Tags: #read
  - Summary: 《The Software Engineer's Guidebook》有声书已发布，但未上Audible。Audible垄断市场，高抽成和慢审核对作者不利。作者通过Spotify等平台发布，鼓励读者支持竞争。

- (2024-12-11) [ChatGPT Canvas can make API requests now, but it’s complicated](202412/2024-12-11-chatgpt-canvas-can-make-api-requests-now%2C-but-it%E2%80%99s-complicated.md)
  - Tags: #read #llm
  - Summary: ChatGPT Canvas通过Pyodide在浏览器中运行Python代码，支持网络请求，扩展了应用场景，但也带来了CORS问题和安全风险。与Code Interpreter相比，Canvas更灵活但功能受限，用户需适应新的使用规则。

- (2024-12-11) [不要轻易地走进 AI Native（AI 原生） – 虹线](202412/2024-12-11-%E4%B8%8D%E8%A6%81%E8%BD%BB%E6%98%93%E5%9C%B0%E8%B5%B0%E8%BF%9B-ai-native%EF%BC%88ai-%E5%8E%9F%E7%94%9F%EF%BC%89-%E2%80%93-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read
  - Summary: 文章讨论了地铁支付、Office产品、AI在文档中的角色、低代码工具、AI Native的局限性、AI产品泡沫、AI在应用中的实践及AI对白领工作的替代。核心观点是AI应作为现有成熟产品的功能，而非独立产品，且在商业决策中应优先选择成熟方案。

- (2024-12-09) [A letter to open-source maintainers](202412/2024-12-09-a-letter-to-open-source-maintainers.md)
  - Tags: #read
  - Summary: 文章鼓励开源维护者建立健康、可持续的项目基线，强调开源即完成的原则，提醒维护者不必过度承担责任，不快乐时可以选择离开。文章还提供了离开前的准备步骤和继续维护的建议，强调项目可持续性和选择合适许可证的重要性。

- (2024-12-08) [Writing down (and searching through) every UUID · eieio.games](202412/2024-12-08-writing-down-%28and-searching-through%29-every-uuid-%C2%B7-eieio.games.md)
  - Tags: #read #frontend
  - Summary: 作者创建了everyuuid.com，通过自定义滚动和Feistel密码生成随机UUID，解决了浏览器渲染限制和UUID搜索问题，未来计划增加社交和加密分析功能。

- (2024-12-07) [避免在分布式系统中回退](202412/2024-12-07-%E9%81%BF%E5%85%8D%E5%9C%A8%E5%88%86%E5%B8%83%E5%BC%8F%E7%B3%BB%E7%BB%9F%E4%B8%AD%E5%9B%9E%E9%80%80.md)
  - Tags: #read #distributed
  - Summary: 文章讨论了故障处理策略中的回退问题，指出回退策略难以测试且可能失败，建议提高主系统可靠性而非依赖回退。作者Jacob Gabrielson是AWS高级首席工程师，强调避免回退以减少操作混乱。

- (2024-12-07) [PySkyWiFi: completely free, unbelievably stupid wi-fi on long-haul flights | Robert Heaton](202412/2024-12-07-pyskywifi-completely-free%2C-unbelievably-stupid-wi-fi-on-long-haul-flights-robert-heaton.md)
  - Tags: #read #hack
  - Summary: 作者在飞机上通过飞行里程账户发现了一个Wi-Fi登录页面的漏洞，进而开发了PySkyWiFi，利用该账户实现互联网访问。通过编写命令行工具和简化版的TCP/IP协议，作者在飞行中实现了即时消息传递、实时新闻获取等功能，并计划未来通过HTTP 请求进一步优化。

- (2024-12-06) [PyMyFlySpy: track your flight using its headrest data | Robert Heaton](202412/2024-12-06-pymyflyspy-track-your-flight-using-its-headrest-data-robert-heaton.md)
  - Tags: #read
  - Summary: 作者为满足儿子在飞机上询问飞行位置的需求，开发了PyMyFlySpy应用，通过分析机上Wi-Fi数据端点，实时计算并显示飞行路径和指标，支持多航空公司和自定义解析器，未来计划增加事件订阅功能。

- (2024-12-06) [Roaming RAG – Make the Model Find the Answers - Arcturus Labs](202412/2024-12-06-roaming-rag-%E2%80%93-make-the-model-find-the-answers---arcturus-labs.md)
  - Tags: #read #llm
  - Summary: 文章介绍了Roaming RAG，一种利用LLM助手浏览结构化文档以寻找答案的方法，无需复杂的检索基础设施，适用于法律代码、技术书籍等结构良好的文档。通过简化文档结构和使用唯一标识符，助手能有效导航并回答问题，提供更丰富的上下文信息。

- (2024-12-04) [Egoless Engineering](202412/2024-12-04-egoless-engineering.md)
  - Tags: #read
  - Summary: 文章分享了作者在工程领域的经历，强调了无我工程和团队协作的重要性。通过多个工作实例，讨论了角色划分、组织问题和效率低下的原因。提出领导者应鼓励合作、谦逊，并建立心理安全的团队文化，以提升整体效率和创新能力。

- (2024-12-03) [评论尸的 AI 生产力经验 – 虹线](202412/2024-12-03-%E8%AF%84%E8%AE%BA%E5%B0%B8%E7%9A%84-ai-%E7%94%9F%E4%BA%A7%E5%8A%9B%E7%BB%8F%E9%AA%8C-%E2%80%93-%E8%99%B9%E7%BA%BF.md)
  - Tags: #read
  - Summary: 文章探讨了AI的短期与长期影响，强调了其在写作、编程、流程优化中的应用，并指出了数字素养对AI使用效果的影响。文章还分享了AI写作和编程的技巧，并思考了AI未来发展对成本、社交网络和人类价值的影响。

- (2024-12-01) [Bash Strict Mode](202412/2024-12-01-bash-strict-mode.md)
  - Tags: #guide
  - Summary: Bash Strict Mode通过和设置，使脚本在遇到错误时立即失败，提高可靠性和可维护性。常见问题如未定义变量、非零退出状态等有相应解决方案，使用该模式可减少调试时间并避免生产环境中的意外问题。

- (2024-12-01) [Learnings after 4 years working with +50 companies on data engineering projects](202412/2024-12-01-learnings-after-4-years-working-with-%2B50-companies-on-data-engineering-projects.md)
  - Tags: #read
  - Summary: 作者在Tinybird工作4年，专注于实时数据工程，强调快速处理大量数据的重要性，并指出许多项目存在数据浪费和工具过度依赖的问题。他提出了数据一致性、摄取监控、质量监控等关键点，并强调硬件利用和端到端延迟的权衡。最后，他认为基本工具和硬件能力是数据工程的核心。

- (2024-11-30) [Why pipes sometimes get "stuck": buffering](202411/2024-11-30-why-pipes-sometimes-get-stuck-buffering.md)
  - Tags: #read #deepdive
  - Summary: 文章讨论了终端命令管道输出卡住的问题，主要原因是程序的缓冲机制。通过分析缓冲行为和编程语言中的缓冲控制，提出了多种解决方案，如使用、等，并建议引入标准环境变量来禁用缓冲。

- (2024-11-29) [How I Built My Blog • Josh W. Comeau](202411/2024-11-29-how-i-built-my-blog-%E2%80%A2-josh-w.-comeau.md)
  - Tags: #read #frontend #deepdive
  - Summary: 作者更新了博客，采用MDX、Next.js等技术，优化了内容管理、样式、代码片段和交互体验，新增了点赞、搜索等功能，提升了可访问性，并分享了开发经验。

- (2024-11-29) [Server Setup Basics](202411/2024-11-29-server-setup-basics.md)
  - Tags: #read #guide
  - Summary: 本文详细介绍了服务器设置的多个方面，包括SSH登录、用户管理、日志管理、备份策略、网络安全、NGINX设置、工具推荐、DNS基础和Docker简介，旨在提供一个全面的服务器设置指南。

- (2024-11-29) [Jonas Hietala: A simple timeline using CSS flexbox](202411/2024-11-29-jonas-hietala-a-simple-timeline-using-css-flexbox.md)
  - Tags: #read #frontend
  - Summary: 作者在更新个人网站时，利用CSS的flexbox特性创建了一个简单的时间线，列出了生活中的重要事件。通过HTML结构和CSS样式，实现了时间线的线条、事件标记和内容的对齐，并使用媒体查询实现了响应式布局。

- (2024-11-29) [Poisoning the day](202411/2024-11-29-poisoning-the-day.md)
  - Tags: #read
  - Summary: Jack Antonoff在采访中分享了其生产力策略，包括早期工作、数字极简主义和应对干扰的灵活性。他强调清醒状态对创作的重要性，并建议在干扰发生时转向轻松任务。Antonoff的观点与Jeff Bezos的时间管理策略相似，都认识到专注力的有限性。对于有孩子的父母，他建议尽早完成工作以应对孩子的干扰。总结指出，历史上伟大的成就往往在专注力较高的时段完成，每天的挑战在于在有限时间内完成尽可能多的工作。

- (2024-11-29) [LocalStorage vs. IndexedDB vs. Cookies vs. OPFS vs. WASM-SQLite | RxDB - JavaScript Database](202411/2024-11-29-localstorage-vs.-indexeddb-vs.-cookies-vs.-opfs-vs.-wasm-sqlite-rxdb---javascript-database.md)
  - Tags: #frontend #deepdive
  - Summary: 文章讨论了Web应用中数据存储的需求和技术演进，从早期的Cookies到现代的IndexedDB和OPFS，分析了各技术的功能、性能和限制，并展望了未来的改进方向。

- (2024-11-29) [Monitor replacement — using a projector for a home office setup](202411/2024-11-29-monitor-replacement-%E2%80%94-using-a-projector-for-a-home-office-setup.md)
  - Tags: #read
  - Summary: 文章介绍了使用Optoma GT1080HDR短焦投影仪和90英寸灰色固定框架屏幕的设置，强调了反射光对眼睛的舒适性和空间利用的优点，但也指出了摄像头位置和颜色准确性等问题。整体满意，但需进一步优化。

- (2024-11-29) [GitHub OAuth for a static site using Cloudflare Workers](202411/2024-11-29-github-oauth-for-a-static-site-using-cloudflare-workers.md)
  - Tags: #hack
  - Summary: 作者通过Cloudflare Workers实现GitHub OAuth，解决了静态站点无法完全在客户端实现OAuth的问题，展示了如何利用Cloudflare Workers和Claude生成代码快速实现复杂的OAuth流程。

- (2024-11-28) [Automated Decision Logs in AI-Assisted Coding](202411/2024-11-28-automated-decision-logs-in-ai-assisted-coding.md)
  - Tags: #read #hack
  - Summary: 文章讨论了AI代码生成工具的使用及其潜在问题，提出通过自动决策日志（ADL）来记录AI的决策过程，以提高透明度和可追溯性。ADL帮助新成员快速上手，辅助调试，确保代码更改的可追溯性，并在工具切换或模型升级时保持一致性。文章强调了ADL在增强工程过程和知识共享中的重要性。

- (2024-11-28) [Storing times for human events](202411/2024-11-28-storing-times-for-human-events.md)
  - Tags: #read #design
  - Summary: 文章讨论了在事件网站中存储事件时间的复杂性，强调了用户错误和国际时区变化带来的挑战。作者建议记录用户的原始意图和事件地点，同时计算并存储UTC时间，以避免时区问题和用户错误。

- (2024-11-27) [Double Shipping](202411/2024-11-27-double-shipping.md)
  - Tags: #read
  - Summary: 文章讨论了通过双重发布策略、公开演讲的扩展影响、长期积累效应和两步发布策略来增加内容和产品的曝光率。通过案例分析展示了这些策略的有效性，并建议避免滥用多次发布，保持持续动力和新价值添加。

- (2024-11-26) [</> htmx ~ Codin' Dirty](202411/2024-11-26-htmx-~-codin%27-dirty.md)
  - Tags: #read #arch
  - Summary: 文章介绍了作者的“脏”编程方法，包括使用大函数、偏好集成测试和最小化类与接口，通过实际项目案例说明这些方法的有效性，并鼓励开发者不必拘泥于传统编程规范。

- (2024-11-24) [4個技巧幫我捕捉一閃而逝的「經驗筆記」，建立更實用的第二大腦](202411/2024-11-24-4%E5%80%8B%E6%8A%80%E5%B7%A7%E5%B9%AB%E6%88%91%E6%8D%95%E6%8D%89%E4%B8%80%E9%96%83%E8%80%8C%E9%80%9D%E7%9A%84%E3%80%8C%E7%B6%93%E9%A9%97%E7%AD%86%E8%A8%98%E3%80%8D%EF%BC%8C%E5%BB%BA%E7%AB%8B%E6%9B%B4%E5%AF%A6%E7%94%A8%E7%9A%84%E7%AC%AC%E4%BA%8C%E5%A4%A7%E8%85%A6.md)
  - Tags: #read
  - Summary: 文章强调了在第二大脑中管理个人经验的重要性，指出经验比资料更有助于未来应用。提出行动优先于经验，经验优先于资料的原则，并介绍了如何捕捉和整理个人经验的三种技巧。

- (2024-11-24) [@celine/celine](202411/2024-11-24-%40celine-celine.md)
  - Tags: #tools #frontend
  - Summary: @celine/celine 是一个用于构建 HTML 笔记本的库，支持  和  属性，旨在简化研究成果的 HTML 发布。它封装了 Observable Notebook 运行时，提供反应性单元格和丰富的 API 接口，支持多种字体和样式，并兼容多个第三方库。

- (2024-11-24) [Introduction to lcl.host – Anchor](202411/2024-11-24-introduction-to-lcl.host-%E2%80%93-anchor.md)
  - Tags: #tools
  - Summary: lcl.host是Anchor团队开发的本地HTTPS设置工具，通过私有CA技术确保开发与生产环境一致性，解决混合内容、CORS错误等问题。它支持HTTP/2、安全Cookies、OAuth回调等需求，提供自动证书配置和续订，简化开发流程。

- (2024-11-24) [Interactive Git Log - Visual Studio Marketplace](202411/2024-11-24-interactive-git-log---visual-studio-marketplace.md)
  - Tags: #tools
  - Summary: Interactive Git Log (IGL) 是一款VSCode插件，通过图形界面简化Git操作，包括文件变更显示、分支管理、冲突解决和提交堆栈编辑，显著提升开发效率。

- (2024-11-23) [Petnames: A humane approach to secure, decentralized naming](202411/2024-11-23-petnames-a-humane-approach-to-secure%2C-decentralized-naming.md)
  - Tags: #read #distributed
  - Summary: 文章探讨了智能手机联系人列表中petnames系统的应用，用户通过分配本地化的有意义名称来管理联系人，系统自动更新和处理名称冲突，确保上下文相关性，提升用户体验。

- (2024-11-23) [The Fun Scale: Understanding Types of "Fun" | REI Co-op Journal](202411/2024-11-23-the-fun-scale-understanding-types-of-fun-rei-co-op-journal.md)
  - Tags: #read
  - Summary: 文章通过“Fun Scale”概念，将乐趣分为三类：即时享受的Type I、事后回味的Type II和完全不有趣的Type III。作者分享个人攀登经历，强调乐趣的主观性和时间影响，引发读者对乐趣分类的广泛讨论和扩展思考。

- (2024-11-23) [Burning NeXTCube](202411/2024-11-23-burning-nextcube.md)
  - Tags: #read
  - Summary: 作者Simson Garfinkel计划对NeXT Cube的镁合金外壳进行燃烧实验，以满足个人好奇心并为杂志提供素材。经过多次尝试和地点选择，最终在劳伦斯利弗莫尔国家实验室成功点燃并燃烧了NeXT Cube，尽管燃烧效果和照片质量未达预期。

- (2024-11-23) [How decentralized is Bluesky really? -- Dustycloud Brainstorms](202411/2024-11-23-how-decentralized-is-bluesky-really----dustycloud-brainstorms.md)
  - Tags: #deepdive
  - Summary: Bluesky作为Twitter替代品成功吸引了大量用户，但其架构和技术实现并未真正实现去中心化和联邦化。尽管在用户体验和内容持久性方面表现出色，但其中心化问题和资源需求限制了去中心化的可能性。Bluesky应明确“可信退出”的定位，并逐步实现真正的去中心化。

- (2024-11-22) [LAN Party House](202411/2024-11-22-lan-party-house.md)
  - Tags: #read
  - Summary: 文章详细描述了一座专为游戏设计的房屋，包括地下游戏室、楼上办公室、引擎室等设施，配备了先进的游戏设备和网络配置。房屋还设有客厅、猫道、儿童卧室等生活区域，以及专为LAN派对设计的游戏环境。设计团队由Kenton Varda和Jade Wang领导，房屋总成本为七位数，2023年完工。

- (2024-11-22) [OK, I can partly explain the LLM chess weirdness now](202411/2024-11-22-ok%2C-i-can-partly-explain-the-llm-chess-weirdness-now.md)
  - Tags: #read
  - Summary: 文章探讨了大型语言模型（LLMs）在棋类游戏中的表现，特别是的优异表现。通过实验和理论分析，发现提示调整和示例提供能显著提升模型表现，而OpenAI作弊的可能性极低。最终理论指出，基础模型在棋类数据上训练得更好，但聊天模型在指令调优后表现下降。未来工作将探索更多提示和示例组合，以进一步提升模型表现。

- (2024-11-20) [Understanding the BM25 full text search algorithm](202411/2024-11-20-understanding-the-bm25-full-text-search-algorithm.md)
  - Tags: #deepdive #algo
  - Summary: 文章介绍了BM25算法在全文搜索中的应用，特别是其在个性化推荐系统中的潜力。BM25通过概率排序原则和多个组件（如IDF、词频和文档长度归一化）来计算文档与查询的相关性。尽管BM25分数可在同一文档集合内比较，但不能跨集合或时间比较。文章还推荐了进一步阅读资源以深入了解BM25。

- (2024-11-20) [Jetstream: Shrinking the AT Proto Firehose by >99%](202411/2024-11-20-jetstream-shrinking-the-at-proto-firehose-by-99%25.md)
  - Tags: #read
  - Summary: Bluesky的AT Proto firehose流量因巴西禁令激增，导致基础设施压力增大。为解决此问题，开发了Jetstream，通过轻量级JSON转换和过滤，显著减少带宽和存储需求，使在廉价云基础设施上运行成为可能。

- (2024-11-19) [Security means securing people where they are](202411/2024-11-19-security-means-securing-people-where-they-are.md)
  - Tags: #read
  - Summary: 文章讨论了PyPI实施PEP 740和Trusted Publishing引发的争议，强调了大规模安全的重要性，即在用户所在的地方保障他们。文章分析了用户对GitHub认证的担忧，如不公平社会压力和供应商偏见，并解释了多供应商支持和开放标准的实施。最终，文章主张实用主义，建议首先支持能最大程度受益的服务，同时不排除对其他服务的支持。

- (2024-11-19) [download-esm: a tool for downloading ECMAScript modules](202411/2024-11-19-download-esm-a-tool-for-downloading-ecmascript-modules.md)
  - Tags: #tools
  - Summary: 是一个CLI工具，用于下载ECMAScript模块版本的npm包及其依赖，并重写导入语句。作者开发此工具以简化开发流程，避免依赖CDN和本地构建脚本的问题。工具通过Python编写，支持安装和使用简单，已成功测试多个包，并欢迎社区参与改进。

- (2024-11-19) [Importing a frontend Javascript library without a build system](202411/2024-11-19-importing-a-frontend-javascript-library-without-a-build-system.md)
  - Tags: #guide #frontend
  - Summary: 本文介绍了在没有构建系统的情况下如何导入前端JavaScript库，详细说明了不同文件类型（如UMD、ES模块、CommonJS）的使用方法，并推荐了多种工具（如importmaps、esm.sh、download-esm）来帮助开发者实现这一目标。

- (2024-11-17) [Against SQL](202411/2024-11-17-against-sql.md)
  - Tags: #read
  - Summary: 文章讨论了关系模型的优点和SQL的局限性，指出SQL的不具表达性、不可压缩性和非渗透性等问题，以及这些局限对整个行业的影响。文章提出需要重新思考数据库、查询语言和编程语言之间的界限，并从SQL的成功和错误中学习，设计新的语言。

- (2024-11-17) [Steve Ballmer was an underrated CEO](202411/2024-11-17-steve-ballmer-was-an-underrated-ceo.md)
  - Tags: #read #people
  - Summary: 文章反驳了普遍认为Steve Ballmer是微软停滞不前的CEO的观点，指出他在任期间财务表现出色，进行了如Bing、Azure、Office 365等长期投资，为微软的长期成功奠定了基础，尽管有些失误，但总体贡献积极。

- (2024-11-16) [Exploring Typst, a new typesetting system similar to LaTeX - jreyesr's blog](202411/2024-11-16-exploring-typst%2C-a-new-typesetting-system-similar-to-latex---jreyesr%27s-blog.md)
  - Tags: #deepdive
  - Summary: Typst是一个现代化的排版系统，旨在解决LaTeX的复杂性和老旧生态问题，提供简洁语法、实时预览和跨平台支持，适合初学者和非专业用户，未来有望在学术和专业文档领域获得更多用户。

- (2024-11-15) [The Case for Failure-Tolerant Leaders: Why we need them now](202411/2024-11-15-the-case-for-failure-tolerant-leaders-why-we-need-them-now.md)
  - Tags: #read
  - Summary: 文章探讨了失败在创新和领导力中的重要性，指出大多数组织因害怕失败而抑制创新。容忍失败的领导者通过创建安全环境，视失败为成长机会，区分失败类型，并保持高标准，促进持续学习和改进。成功领导者通过参与而非评判，鼓励创新，并在经历失败中成长。结论强调了在追求更好过程中愿意失败的领导者的必要性，以及过于害怕尝试的文化带来的风险。

- (2024-11-15) [Byaidu/PDFMathTranslate](202411/2024-11-15-byaidu-pdfmathtranslate.md)
  - Tags: #tools
  - Summary: PDFMathTranslate 是一个用于 PDF 科学论文翻译和双语对比的工具，支持保留公式、图表和目录，兼容多种翻译服务如 Google、DeepL、Ollama 和 OpenAI。安装需 Python 3.8-3.12，可通过命令行执行翻译，支持部分翻译和指定语言。感谢多个开源项目的支持。

- (2024-11-15) [一站式 iframe 生成器 | 专业的嵌入内容可视化配置工具](202411/2024-11-15-%E4%B8%80%E7%AB%99%E5%BC%8F-iframe-%E7%94%9F%E6%88%90%E5%99%A8-%E4%B8%93%E4%B8%9A%E7%9A%84%E5%B5%8C%E5%85%A5%E5%86%85%E5%AE%B9%E5%8F%AF%E8%A7%86%E5%8C%96%E9%85%8D%E7%BD%AE%E5%B7%A5%E5%85%B7.md)
  - Tags: #tools
  - Summary: 该文章介绍了一款一站式iframe生成器，具备可视化配置、多设备预览、安全防护、配置管理和样式定制等核心功能。支持智能URL配置、权限控制和代码生成，提供常见问题解答，确保用户轻松创建和安全管理嵌入内容。

- (2024-11-15) [Voice is (mostly) Bad UI](202411/2024-11-15-voice-is-%28mostly%29-bad-ui.md)
  - Tags: #read #ui
  - Summary: 文章批评了Humane的AI Pin产品，认为语音作为用户界面存在局限性，如抽象思维表达困难、操作复杂、隐私问题、软件理解依赖UI、用户习惯和文化习惯难以改变，以及现实世界指令模糊性。作者认为语音界面并非未来，屏幕交互不可或缺。

- (2024-11-15) [Trayce](202411/2024-11-15-trayce.md)
  - Summary: TrayceAgent容器通过eBPF探针拦截网络请求，支持HTTP、HTTPS等协议，并计划扩展至Websockets、GRPC等，旨在帮助后端开发者、QA工程师等监控本地Docker容器内部情况。

- (2024-11-15) [AWS Lambda turns 10: A rare look at the doc that started it](202411/2024-11-15-aws-lambda-turns-10-a-rare-look-at-the-doc-that-started-it.md)
  - Tags: #read
  - Summary: AWS Lambda 十周年回顾展示了其从解决EC2效率问题到成为成熟服务的演变，通过技术创新和客户反馈不断优化，提供简化开发、自动扩展、成本效益和安全性等优势，未来将继续创新以满足客户需求。

- (2024-11-13) [The TTY demystified](202411/2024-11-13-the-tty-demystified.md)
  - Tags: #deepdive
  - Summary: 文章详细介绍了Linux和UNIX系统中的TTY子系统，包括其历史、使用场景、进程管理、信号处理、流控制和设备配置。通过解释TTY驱动、终端模拟、作业控制等概念，帮助开发者深入理解这一复杂系统。文章还提供了相关的手册页和glibc文档以供进一步学习。

- (2024-11-13) [Nomadic Infrastructure Design for AI Workloads | Tigris Object Storage](202411/2024-11-13-nomadic-infrastructure-design-for-ai-workloads-tigris-object-storage.md)
  - Tags: #read #arch
  - Summary: 文章通过Taco Bell比喻，阐述了如何使用简单组件构建复杂AI推理系统。讨论了计算、网络、存储的基本要素及成本优化，强调动态实例化和按需扩展的重要性，并提出减少供应商锁定的设计原则。最终，推荐使用Tigris的无出口费用存储服务，以简化数据处理成本。

- (2024-11-12) [How I ship projects at big tech companies](202411/2024-11-12-how-i-ship-projects-at-big-tech-companies.md)
  - Tags: #read #people
  - Summary: 文章强调项目交付的困难性，需将交付设为首要任务，并获得领导层的认可。沟通和建立信任至关重要，技术工作重点在于预见问题和制定备选方案。早期部署和灵活应对是关键策略。

- (2024-11-12) [Binary vector embeddings are so cool](202411/2024-11-12-binary-vector-embeddings-are-so-cool.md)
  - Tags: #read #llm
  - Summary: 二进制向量嵌入通过量化技术实现了32倍压缩和25倍检索速度提升，同时保持95%以上检索准确率。该技术类似于JPEG压缩，能在大幅减小尺寸的同时保持高信息保留率，适用于个性化内容流等应用。

- (2024-11-11) [Anyway, the wind blows](202411/2024-11-11-anyway%2C-the-wind-blows.md)
  - Tags: #read
  - Summary: 泰晤士河口天气站因固件错误引发连锁反应，导致泰晤士河屏障误启动、船舶事故、亚马逊仓库故障、全球股市暴跌及核潜艇误射核弹，最终引发全球性灾难。

- (2024-11-11) [Algorithms we develop software by](202411/2024-11-11-algorithms-we-develop-software-by.md)
  - Tags: #read
  - Summary: 文章探讨了一种极端的软件开发方法，即每天重写代码以优化解决方案，并将其与“写两次”原则、“数量自有其质量”及“枪顶头”方法对比。强调通过重复和极端时间限制来提高工程师的解决方案寻找能力，并指出这些方法与路径寻找算法有相似之处。

- (2024-11-11) [Everything I've learned so far about running local LLMs](202411/2024-11-11-everything-i%27ve-learned-so-far-about-running-local-llms.md)
  - Tags: #read #llm
  - Summary: 作者探索了LLM的快速发展，强调了技术进步的迅速和避免供应商锁定的必要性。他推荐使用llama.cpp和Hugging Face上的模型，并介绍了多种LLM的实际应用和局限性。

- (2024-11-08) [hermit-crab/ScrapeMate](202411/2024-11-08-hermit-crab-scrapemate.md)
  - Tags: #tools
  - Summary: ScrapeMate是一款网页抓取助手工具，支持Chrome/Firefox扩展，提供元素选择器、预设编辑器等功能，计划增加嵌套选择器和实际提取功能。项目采用GPL-3.0许可证，主要使用JavaScript、CSS和Vue开发。

- (2024-11-08) [Building My Resume in HTML using Eleventy by Michael Engen](202411/2024-11-08-building-my-resume-in-html-using-eleventy-by-michael-engen.md)
  - Tags: #read
  - Summary: 作者通过HTML和CSS构建简历，利用Eleventy生成器和JSON数据，实现灵活布局和可访问性，并自动化PDF生成，项目已开源。

- (2024-11-08) [I Waited 10 Billion Cycles and All I Got Was This Loading Screen](202411/2024-11-08-i-waited-10-billion-cycles-and-all-i-got-was-this-loading-screen.md)
  - Tags: #read
  - Summary: 文章讨论了现代硬件与软件性能之间的矛盾，指出尽管硬件速度大幅提升，许多软件应用的响应速度并未相应提高。文章分析了Web技术和Electron框架的优缺点，以及原生应用面临的挑战。最后，强调软件开发者应注重性能优化，确保用户体验流畅。

- (2024-11-08) [目录 | 系统设计面试：内幕指南](202411/2024-11-08-%E7%9B%AE%E5%BD%95-%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E9%9D%A2%E8%AF%95%EF%BC%9A%E5%86%85%E5%B9%95%E6%8C%87%E5%8D%97.md)
  - Tags: #books
  - Summary: 《系统设计面试：内幕指南》由Alex Xu撰写，译者为精灵王。本书涵盖从零到数百万用户的系统设计，包括分布式限流器、key-value存储系统等设计案例。译文仅供学习参考，不用于商业用途。

- (2024-11-08) [Makefiles for Web Work](202411/2024-11-08-makefiles-for-web-work.md)
  - Tags: #read
  - Summary: 是一个历史悠久的构建工具，适用于多种语言项目，具有速度快、语言无关和简单可扩展等优势。它通过Makefile提供一致的命令接口，简化开发流程，但需注意Windows兼容性和复杂构建的管理。

- (2024-11-07) [Home | nand2tetris](202411/2024-11-07-home-nand2tetris.md)
  - Tags: #books
  - Summary: 该网站提供免费开源的计算机系统构建课程，包括硬件和软件部分，适用于学生、教师和自学者。课程基于《The Elements of Computing Systems》，并在全球400多所教育机构中普及。教师可获取额外资源。

- (2024-11-07) [Parsing JSON is a Minefield](202411/2024-11-07-parsing-json-is-a-minefield.md)
  - Tags: #deepdive #read
  - Summary: 文章《解析JSON是一场地雷战》详细探讨了JSON解析的复杂性，指出JSON规范分散且不精确，导致解析器行为不一致。通过300多个测试文件，文章展示了不同解析器在处理相同输入时的差异，强调了互操作性问题。作者还开发了STJSON解析器，并建议进一步研究JSON相关领域。

- (2024-11-06) [What's a Single-Page App? | jakelazaroff.com](202411/2024-11-06-what%27s-a-single-page-app-jakelazaroff.com.md)
  - Tags: #read #frontend
  - Summary: 文章讨论了单页应用（SPA）的定义和技术实现，包括服务器端渲染（SSR）、客户端渲染（CSR）、多页应用（MPA）等。介绍了传统Web框架、JavaScript框架、元框架和岛屿框架的优缺点，强调工具应提供灵活性，避免开发者被锁定在特定架构中。

- (2024-11-06) [How to become a more effective engineer](202411/2024-11-06-how-to-become-a-more-effective-engineer.md)
  - Tags: #read #people
  - Summary: 文章讨论了成为有效工程师的关键，强调理解组织运作、掌握软技能和适应组织文化的重要性。通过识别隐性层级、适应不同文化类型和处理混乱，工程师可以更有效地推动变革和实现职业发展。

- (2024-11-05) [Parsing arguments in Rust with no dependencies | nicole@web](202411/2024-11-05-parsing-arguments-in-rust-with-no-dependencies-nicole%40web.md)
  - Tags: #read
  - Summary: 文章讲述了作者与朋友合作时选择实现命令行参数解析器的过程，决定从零开始编写以深入学习。通过设计简单的解析器结构，实现位置参数和命名参数的支持，并详细描述了实现细节。尽管缺少部分功能，但无依赖的好处包括减少编译时间和bug，建议更多项目从零构建以减少依赖。

- (2024-11-04) [如何利用 AI 更好地学外语 - 少数派](202411/2024-11-04-%E5%A6%82%E4%BD%95%E5%88%A9%E7%94%A8-ai-%E6%9B%B4%E5%A5%BD%E5%9C%B0%E5%AD%A6%E5%A4%96%E8%AF%AD---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 文章探讨了AI在外语学习中的应用，包括内容生成、语音转文字、口语训练等，并以ChatGPT为例，展示了如何利用AI进行个性化学习。文章还强调了个性化学习的重要性，并建议学习者明确学习目标，合理利用AI工具提升学习效率。

- (2024-11-02) [6 Techniques I Use to Create a Great User Experience for Shell Scripts](202411/2024-11-02-6-techniques-i-use-to-create-a-great-user-experience-for-shell-scripts.md)
  - Tags: #read #misc
  - Summary: 作者通过参与“One Billion Row Challenge”项目，编写了一个用户体验出色的Shell脚本，并分享了六大技术：全面错误处理、多彩输出、详细进度报告、策略性错误处理、平台特定适应和时间戳文件输出。这些技术旨在提升脚本的健壮性和用户友好性。

- (2024-11-02) [近几年我在职场踩过的坑](202411/2024-11-02-%E8%BF%91%E5%87%A0%E5%B9%B4%E6%88%91%E5%9C%A8%E8%81%8C%E5%9C%BA%E8%B8%A9%E8%BF%87%E7%9A%84%E5%9D%91.md)
  - Tags: #read #career
  - Summary: 文章总结了职场中常见的项目、老板和组别中的坑，提供了识别和避免这些坑的策略，强调了自我决策和职业发展的重要性。

- (2024-11-01) [Australia/Lord_Howe is the weirdest timezone | SSOReady](202411/2024-11-01-australia-lord_howe-is-the-weirdest-timezone-ssoready.md)
  - Tags: #read
  - Summary: 文章探讨了时区的复杂性和一些奇怪的时区规则，如尼泊尔的5小时45分钟偏移、摩洛哥和加沙的伊斯兰历调整、格陵兰的负夏令时等。这些时区在软件中通过IANA数据库管理，使用UTC偏移和设计符来标识。尽管时区规则复杂，但通过阅读标准文件可以理解和处理。

- (2024-10-31) [Creating a LLM-as-a-Judge That Drives Business Results –](202410/2024-10-31-creating-a-llm-as-a-judge-that-drives-business-results-%E2%80%93.md)
  - Tags: #deepdive #llm
  - Summary: 文章提出通过“批评影子”技术解决AI团队在构建系统时的数据过载问题，包括找到领域专家、创建多样性数据集、指导专家进行通过/失败判断、修复错误、迭代构建LLM法官、进行错误分析等步骤，强调数据分析和反馈循环的重要性。

- (2024-10-31) [ASCII control characters in my terminal](202410/2024-10-31-ascii-control-characters-in-my-terminal.md)
  - Tags: #read
  - Summary: 文章探讨了终端控制字符的用途、分类及其在不同操作系统中的处理方式，介绍了ASCII控制字符表和键盘快捷键冲突问题，并提供了识别和处理控制字符的工具和方法。作者认为这些内容虽有趣，但日常使用中了解基本控制字符功能即可。

- (2024-10-31) [curl source code age](202410/2024-10-31-curl-source-code-age.md)
  - Tags: #read
  - Summary: 作者通过编写脚本分析curl项目的代码年龄，使用gnuplot进行数据可视化，最终发现超过50%的代码是在2020年后编写的，约25%的代码在2014年前编写，1254行代码在2000年前编写。

- (2024-10-30) [Being Glue — No Idea Blog](202410/2024-10-30-being-glue-%E2%80%94-no-idea-blog.md)
  - Tags: #read #people
  - Summary: 文章讨论了软件工程师的非编码职责（胶水工作）的重要性，指出这些工作对团队成功至关重要，但常被忽视。强调公平分配胶水工作，避免职业发展受限，并建议通过职业对话和展示工作影响来应对晋升困境。

- (2024-10-29) [15 rules for blogging, and my current streak](202410/2024-10-29-15-rules-for-blogging%2C-and-my-current-streak.md)
  - Tags: #read
  - Summary: 作者分享了其博客写作的规则和流程，包括每周发布三篇博文、每篇只讨论一个主题、简洁表达、放弃追求正确和有趣等，强调写作应面向大众且即时，同时避免写作负担。

- (2024-10-29) [The CAP Theorem of Clustering: Why Every Algorithm Must Sacrifice Something](202410/2024-10-29-the-cap-theorem-of-clustering-why-every-algorithm-must-sacrifice-something.md)
  - Tags: #read #algo
  - Summary: 聚类算法无法同时满足尺度不变性、丰富性和一致性，Kleinberg定理揭示了这一数学缺陷。实际应用中，需根据需求选择牺牲某一属性，如单链接聚类牺牲丰富性，k-means牺牲丰富性和一致性。理解这些限制有助于设计更有效的系统。

- (2024-10-29) [When to use std::string_view](202410/2024-10-29-when-to-use-std-string_view.md)
  - Tags: #read #cpp
  - Summary: 是C++17引入的轻量级字符串视图类，适用于廉价传递多种字符串类型。它通过指针和长度实现，支持多种创建方式，但需注意其数据不保证以空字节结尾。在性能上， 适用于参数类型多样的情况，而在参数多为  左值时， 更优。

- (2024-10-29) [Colophon](202410/2024-10-29-colophon.md)
  - Tags: #read
  - Summary: 文章详细介绍了自建博客系统的技术架构、写作流程、持久性策略及其他功能，包括使用Markdown格式、Python的Flask和Jinja模板生成页面，以及通过GitHub和Working Copy进行移动端编辑。强调了网页持久性原则和自托管的控制与灵活性，同时提到了RSS订阅、邮件订阅、多人光标等特色功能。

- (2024-10-29) [纯 Web 视频剪辑 | 风痕 · 術&思](202410/2024-10-29-%E7%BA%AF-web-%E8%A7%86%E9%A2%91%E5%89%AA%E8%BE%91-%E9%A3%8E%E7%97%95-%C2%B7-%E8%A1%93%26%E6%80%9D.md)
  - Tags: #guide
  - Summary: 文章介绍了如何利用WebCodecs API在Web平台上实现视频剪辑，分析了不同实现方案的优缺点，并详细讲解了素材管理、画布、时间轴等模块的基础能力实现。强调了基础能力的重要性，并提供了相关资源供进一步学习。

- (2024-10-16) [9001/copyparty](202410/2024-10-16-9001-copyparty.md)
  - Tags: #tools
  - Summary: copyparty是一个便携式文件服务器，支持多种功能如断点续传、去重、WebDAV等，采用MIT许可证，目前有634星标和37分叉，活跃开发中，有6个开放问题，无拉取请求。

- (2024-10-16) [Why techies leave Big Tech](202410/2024-10-16-why-techies-leave-big-tech.md)
  - Tags: #read #deepdive
  - Summary: 本文探讨了技术人员离开大科技公司的原因，包括稳定性下降、职业成长受限、职业路径封闭、被迫离职、初创公司“大科技化”、薪酬下降等。通过具体案例分析，揭示了大科技公司薪酬结构和内部调动的要求，并观察到市场招聘放缓和经验需求的变化。总结指出，职业成长和薪酬影响是主要驱动因素，离开大科技公司可能是追求新目标的起点。

- (2024-10-16) [Web Browser Engineering](202410/2024-10-16-web-browser-engineering.md)
  - Tags: #books
  - Summary: 《Web Browser Engineering》通过Python代码构建基本Web浏览器，详细解释其工作原理，涵盖网络、JavaScript等。支持通过Twitter、博客、Patreon等平台获取更新和讨论。

- (2024-10-15) [Investigation of a Workbench UI Latency Issue](202410/2024-10-15-investigation-of-a-workbench-ui-latency-issue.md)
  - Tags: #read
  - Summary: Netflix的Workbench产品中，JupyterLab UI因_jupyter-resource-usage_扩展的资源监控功能与不准确的CPU数量和虚拟内存使用相结合，导致延迟。通过禁用该扩展，解决了用户的问题。

- (2024-10-14) [SQL/JSON is here! (kinda “Waiting for Pg 17”) – select * from depesz;](202410/2024-10-14-sql-json-is-here%21-%28kinda-%E2%80%9Cwaiting-for-pg-17%E2%80%9D%29-%E2%80%93-select-from-depesz%3B.md)
  - Tags: #read #db
  - Summary: PostgreSQL通过SQL/JSON标准新增了处理JSON数据的功能，包括构造器、测试函数和查询函数，增强了处理复杂数据结构的能力。

- (2024-10-13) [Making algorithms faster](202410/2024-10-13-making-algorithms-faster.md)
  - Tags: #cpp
  - Summary: 文章探讨了通过优化和并行化算法来提升计算勾股数的效率。初始实现使用三重嵌套循环，优化后减少了内层循环范围，速度提升2.81倍。进一步并行化使用和执行策略，最终并行无序执行速度提升18.47倍。结论是并行化效果显著，优化也值得进行。

- (2024-10-12) [The Copenhagen Book](202410/2024-10-12-the-copenhagen-book.md)
  - Tags: #books
  - Summary: 《The Copenhagen Book》是一本关于Web应用认证的开源指南，涵盖服务器端令牌、会话管理、密码认证、OAuth等多方面内容，建议与OWASP Cheat Sheet结合使用，支持社区反馈和捐赠。

- (2024-10-11) [How Hard Should Your Employer Work To Retain You?](202410/2024-10-11-how-hard-should-your-employer-work-to-retain-you.md)
  - Tags: #read
  - Summary: 文章讨论了公司在留住关键人才上的策略，强调员工应基于职业满足和家庭需求做出决策，公司需确保岗位匹配和公平补偿，管理者应提供职业机会和诚实反馈，同时行业应转向公平透明的薪酬体系。

- (2024-10-11) [Can You Get Root With Only a Cigarette Lighter? | Blog](202410/2024-10-11-can-you-get-root-with-only-a-cigarette-lighter-blog.md)
  - Tags: #deepdive #read
  - Summary: 文章探讨了使用低成本工具如打火机进行硬件故障注入（EMFI）以获取Root权限的可能性，并通过实验验证了这一方法。作者成功利用打火机诱导内存错误，实现了CPython和Linux系统的漏洞利用，展示了其在游戏反作弊和Android设备安全检查绕过中的潜在应用。

- (2024-10-10) [A static business is a healthy business](202410/2024-10-10-a-static-business-is-a-healthy-business.md)
  - Tags: #read
  - Summary: 文章强调通过均匀的客户基础和固定定价策略，如Basecamp的每月$99定价，来减少对大客户的依赖，从而降低业务风险，确保业务的稳定和健康。

- (2024-10-09) [jazz - Instant sync](202410/2024-10-09-jazz---instant-sync.md)
  - Tags: #tools
  - Summary: Jazz是一个开源框架，旨在简化本地优先应用程序的开发，减少后端复杂性。它提供实时同步、存储、认证等功能，支持多种数据结构和协作特性。Jazz Mesh作为默认同步和存储节点，免费使用。开发工具包括Jazz Toolkit，支持多平台开发。

- (2024-10-09) [temporal - Open Source Durable Execution](202410/2024-10-09-temporal---open-source-durable-execution.md)
  - Tags: #tools
  - Summary: Temporal是一个开源的持久执行框架，通过抽象复杂性、简化代码和消除恢复逻辑，显著提高软件的可靠性和开发效率。它支持多语言开发，广泛应用于各种场景，并得到行业专家的高度评价。Temporal Cloud提供可靠的云服务，进一步简化部署和管理。

- (2024-10-09) [Turning a conference talk into an annotated presentation - Jacob Kaplan-Moss](202410/2024-10-09-turning-a-conference-talk-into-an-annotated-presentation---jacob-kaplan-moss.md)
  - Tags: #hack
  - Summary: 作者利用现代AI工具将会议演讲视频转化为书面版本，通过Keynote准备演讲稿、下载和处理视频、生成和清理转录，最终手动编辑和完善内容，使其更适合书面阅读。

- (2024-10-09) [curl bug-bounty stats | daniel.haxx.se](202410/2024-10-09-curl-bug-bounty-stats-daniel.haxx.se.md)
  - Tags: #read #oss
  - Summary: curl漏洞赏金计划自2019年启动以来，已支付84,260美元给69个CVE漏洞的发现者。资金来源包括curl基金和Internet Bug Bounty，奖励金额根据漏洞严重性从500美元到5,000美元不等。共收到477份报告，其中73份为有效安全漏洞。安全团队高效响应，平均36小时内确认漏洞。未来预计将继续收到有效报告，但严重性可能较低。

- (2024-10-08) [感谢捉虫：聊聊自动更正的前世今生 - 少数派](202410/2024-10-08-%E6%84%9F%E8%B0%A2%E6%8D%89%E8%99%AB%EF%BC%9A%E8%81%8A%E8%81%8A%E8%87%AA%E5%8A%A8%E6%9B%B4%E6%AD%A3%E7%9A%84%E5%89%8D%E4%B8%96%E4%BB%8A%E7%94%9F---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read
  - Summary: 拼写检查器自20世纪50年代发展至今，经历了从基于规则到AI智能化的转变，广泛应用于PC和智能手机。Microsoft的AutoCorrect和Apple的NsSpellChecker是重要里程碑。未来，拼写检查器将受网络和商业模式影响，同时需平衡规范与用户表达自由。

- (2024-10-08) [Thoughts on the Treasurer Role at Tech NonProfits - Will Vincent](202410/2024-10-08-thoughts-on-the-treasurer-role-at-tech-nonprofits---will-vincent.md)
  - Tags: #read
  - Summary: 文章讨论了非营利组织财务主管面临的挑战和风险，特别是资金被盗用的普遍性问题。作者分享了在Django Software Foundation的财务管理经验，提出通过支付报酬、统一沟通、内部报表和双重审核等措施来预防财务问题。强调了财务管理的专业性和复杂性，并对Catherine Holmes的贡献表示感谢。

- (2024-10-08) [Some notes on upgrading Hugo](202410/2024-10-08-some-notes-on-upgrading-hugo.md)
  - Tags: #read
  - Summary: 作者从Hugo v0.40升级到v0.135，经历了模板语法、页面数据、Markdown渲染器等多方面的变更。主要挑战包括从Blackfriday到Goldmark的转换，导致大量Markdown文件需更新。通过详细对比和配置调整，作者成功完成升级，并认为新渲染器修复了旧问题，对未来有益。

- (2024-10-07) [VTracer](202410/2024-10-07-vtracer.md)
  - Tags: #tools
  - Summary: VTracer是一款由Vision Cortex开发的图像转SVG工具，支持拖拽和粘贴操作，提供多种参数调整选项以优化转换效果，包括颜色处理、图像清理、曲线拟合和路径精度设置。用户可通过官方文档、GitHub仓库获取资源并参与开发，直接下载转换后的SVG文件。

- (2024-10-06) [Wikidata is a Giant Crosswalk File](202410/2024-10-06-wikidata-is-a-giant-crosswalk-file.md)
  - Tags: #read
  - Summary: 文章介绍了如何利用Wikidata的结构化数据构建跨平台数据表，通过DuckDB和Ruby脚本处理近140GB的JSON数据集，分割数据以避免性能问题，并探索了Wikidata的声明系统及其外部ID的应用。

- (2024-10-05) [Hybrid full-text search and vector search with SQLite](202410/2024-10-05-hybrid-full-text-search-and-vector-search-with-sqlite.md)
  - Tags: #read #db
  - Summary: 文章讨论了全文搜索与向量搜索的结合，通过扩展在SQLite中实现混合搜索。全文搜索和语义搜索各有优劣，结合使用能提高搜索效果。文章还提供了构建和查询示例，并探讨了不同混合搜索方法的应用场景和未来改进方向。

- (2024-10-03) [Terminal colours are tricky](202410/2024-10-03-terminal-colours-are-tricky.md)
  - Tags: #read
  - Summary: 文章讨论了终端配色方案的复杂性，涉及蓝黑色、亮黄色、256色、Solarized主题、vim主题匹配等多个问题，并提供了重新配置颜色、最小对比度功能等解决方案。作者强调处理这些细节虽有趣但令人沮丧，推荐使用base16-shell和base16-vim简化配置。

- (2024-10-02) [A Local-First Case Study | jakelazaroff.com](202410/2024-10-02-a-local-first-case-study-jakelazaroff.com.md)
  - Tags: #deepdive #frontend
  - Summary: 作者因不满现有旅行规划工具，开发了本地优先的网页应用Waypoint，结合富文本编辑器和地图，实现快速数据输入和结构化行程规划，并支持实时协作和离线编辑，展示了本地优先架构的可行性和优势。

- (2024-10-02) [OpenAI DevDay 2024 live blog](202410/2024-10-02-openai-devday-2024-live-blog.md)
  - Tags: #read
  - Summary: 文章详细介绍了OpenAI的o1模型在多个领域的应用和更新，包括实时API的引入、模型定制、价格调整、模型蒸馏工具的发布，以及结构化输出和多模态应用的讨论。重点展示了o1在语音输入输出、AI助手、语言学习等场景的实际应用，并强调了模型微调和价格优化的重要性。

- (2024-10-01) [Rowboat](202410/2024-10-01-rowboat.md)
  - Tags: #tools
  - Summary: Rowboat是一款快速数据分析工具，通过即时可视化、地理映射和交互功能，帮助用户快速理解大型数据集，无需复杂设置或编码。

- (2024-10-01) [Conflating Overture Places Using DuckDB, Ollama, Embeddings, and More](202410/2024-10-01-conflating-overture-places-using-duckdb%2C-ollama%2C-embeddings%2C-and-more.md)
  - Tags: #read #guide
  - Summary: 文章讨论了地理空间数据合并的挑战，介绍了使用DuckDB、Ollama和Python在本地机器上合并阿拉米达县餐厅检查数据与Overture Maps地点数据的方法。通过H3瓦片分组和多步骤合并管道（包括精确名称匹配、字符串相似度和嵌入模型），显著提高了数据匹配率。嵌入模型因其易用性和高效性被推荐为合并工具，未来可进一步优化。

- (2024-09-30) [NotebookLM’s automatically generated podcasts are surprisingly effective](202409/2024-09-30-notebooklm%E2%80%99s-automatically-generated-podcasts-are-surprisingly-effective.md)
  - Tags: #read
  - Summary: Google的NotebookLM推出“Audio Overview”功能，用户可生成定制播客，由AI主持人进行自然对话。该功能基于Gemini 1.5 Pro LLM和SoundStorm技术，生成速度快且对话质量高。用户反馈显示AI生成的播客引发有趣讨论，未来需提高辨别AI生成内容的能力。

- (2024-09-28) [Things You Didn't Know About GNU Readline](202409/2024-09-28-things-you-didn%27t-know-about-gnu-readline.md)
  - Tags: #read
  - Summary: GNU Readline是一个强大的命令行编辑库，支持丰富的文本编辑功能和快捷键，可通过自定义配置文件进行个性化设置。由Chet Ramey长期维护，广泛应用于各种命令行工具中。

- (2024-09-28) [TCP Fast Open](202409/2024-09-28-tcp-fast-open.md)
  - Tags: #read #web
  - Summary: 文章介绍了TCP Fast Open (TFO) 技术，通过在TCP三次握手过程中允许发送数据，减少首次数据发送的延迟。TFO在首次连接时生成并保存TFO Cookie，后续连接中携带该Cookie和数据，实现快速握手。文章还讨论了TFO的优点和局限性，并通过Linux环境下的实验展示了TFO的实现和效果。

- (2024-09-28) [OpenAPI Spec - Parameter Serialization](202409/2024-09-28-openapi-spec---parameter-serialization.md)
  - Tags: #read #books #backend
  - Summary: 文章详细介绍了API参数序列化的定义、关键字（如Explode和Style）及其在不同位置（路径、查询、头部、Cookie）的应用方式。通过示例展示了如何处理不同类型的参数，并强调了选择合适风格和位置的重要性。

- (2024-09-28) [How I Think About Debt](202409/2024-09-28-how-i-think-about-debt.md)
  - Tags: #read
  - Summary: 文章探讨了债务对未来的影响，指出债务限制了希望和可承受的生活波动范围。通过日本“shinise”企业的案例，强调了无债务和持有大量现金的重要性。作者认为，尽管债务在特定情况下有用，但它也限制了个人的选择和灵活性，尤其是在面对未来不可避免的波动事件时。

- (2024-09-28) [It's hard to write code for computers, but it's even harder to write code for humans](202409/2024-09-28-it%27s-hard-to-write-code-for-computers%2C-but-it%27s-even-harder-to-write-code-for-humans.md)
  - Tags: #read
  - Summary: 文章讨论了编程难度、入门体验、学习方式、成功引导、概念简化、命名原则、可编程性、魔法与默认值等多个方面，强调了设计友好用户体验的重要性，特别是针对首次用户，并提出了未来可能探讨的话题。

- (2024-09-28) [Some Go web dev notes](202409/2024-09-28-some-go-web-dev-notes.md)
  - Tags: #read #go #backend
  - Summary: 文章总结了Go 1.22的路由改进、sqlc代码生成工具、SQLite优化技巧、Go 1.19的内存限制设置、Go开发网站的优势及对Go新特性的关注。强调了Go在简化开发、优化性能和易于维护方面的优势。

- (2024-09-27) [How iOS Restricts Features by Region: A Look at MobileGestalt and Eligibility](202409/2024-09-27-how-ios-restricts-features-by-region-a-look-at-mobilegestalt-and-eligibility.md)
  - Tags: #deepdive #read
  - Summary: iPhone 16系列因区域差异导致功能受限，主要通过MobileGestalt和Eligibility系统组件实现。iOS 18.1前Apple Intelligence等功能在中国大陆和欧盟不可用。非越狱设备曾利用sparserestore漏洞解锁，但iOS 18.1已修复此漏洞。

- (2024-09-26) [Haystack](202409/2024-09-26-haystack.md)
  - Tags: #tools
  - Summary: Haystack是一款基于画布的IDE，提供自动填充和工作区管理功能，支持从VS Code迁移设置，提供教程和常见问题解答，确保代码隐私，支持多种编程语言和操作系统，并提供Linux运行指南和联系方式。

- (2024-09-26) [JSON For You | The best online JSON tool](202409/2024-09-26-json-for-you-the-best-online-json-tool.md)
  - Tags: #tools
  - Summary: 该文章介绍了一款JSON处理工具，提供可视化、比较、命令、格式化和验证等功能，并强调数据处理的本地化和隐私保护。定价包括免费版和付费版，付费版无使用限制。

- (2024-09-25) [接纳不等于忍受，为舒服使用 Windows 11 的若干优化调整记录 - 少数派](202409/2024-09-25-%E6%8E%A5%E7%BA%B3%E4%B8%8D%E7%AD%89%E4%BA%8E%E5%BF%8D%E5%8F%97%EF%BC%8C%E4%B8%BA%E8%88%92%E6%9C%8D%E4%BD%BF%E7%94%A8-windows-11-%E7%9A%84%E8%8B%A5%E5%B9%B2%E4%BC%98%E5%8C%96%E8%B0%83%E6%95%B4%E8%AE%B0%E5%BD%95---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read #guide
  - Summary: 文章详细介绍了Windows 11的配置与优化，包括绕过网络要求使用离线账户、合理配置更新、系统设置调整、HDR显示、电源管理、系统备份与加密等。此外，还推荐了多种第三方插件，如Scoop包管理器、ExplorerPatcher、PowerToys等，以提升系统功能和用户体验。

- (2024-09-23) [What I tell people new to on-call | nicole@web](202409/2024-09-23-what-i-tell-people-new-to-on-call-nicole%40web.md)
  - Tags: #read #guide
  - Summary: 文章描述了一个AssertionFailureError错误，状态码为42206，原因是导航到指定URL时超时，超时时间为30000毫秒。

- (2024-09-22) [CSS for printing to paper](202409/2024-09-22-css-for-printing-to-paper.md)
  - Tags: #frontend #guide #deepdive
  - Summary: 本文介绍了使用HTML和CSS控制网页打印外观的基础知识和实用技巧，包括规则、媒体查询、元素定位、多页文档处理等，并提供了示例文件和备忘单。

- (2024-09-22) [Deploying Web Apps with Caddy: A Beginner's Guide | Better Stack Community](202409/2024-09-22-deploying-web-apps-with-caddy-a-beginner%27s-guide-better-stack-community.md)
  - Tags: #read
  - Summary: Caddy是一个开源的Go语言Web服务器，以其自动HTTPS设置和简化的配置著称。文章详细介绍了Caddy的特性、优势及其在Docker中的运行、HTTPS设置、静态文件服务、日志记录、反向代理和监控等功能。通过这些内容，读者可以全面了解Caddy，并掌握其部署和管理Web应用程序的能力。

- (2024-09-22) [Understanding AbortController in Node.js: A Complete Guide | Better Stack Community](202409/2024-09-22-understanding-abortcontroller-in-node.js-a-complete-guide-better-stack-community.md)
  - Tags: #read #node
  - Summary: 本文介绍了Node.js中使用来取消异步操作的方法，解决了缺乏标准化中断机制的问题。通过示例展示了如何取消网络请求、管理流操作和处理错误，强调了其在提高应用程序响应性和可靠性方面的重要性。

- (2024-09-22) [Good Refactoring vs Bad Refactoring](202409/2024-09-22-good-refactoring-vs-bad-refactoring.md)
  - Tags: #read
  - Summary: 文章讨论了重构代码的常见错误，如大幅度改变编码风格、不必要的抽象、增加不一致性等，强调了理解代码和业务背景的重要性，以避免引入不必要的复杂性和不一致性。

- (2024-09-21) [The web's clipboard, and how it stores data of different types](202409/2024-09-21-the-web%27s-clipboard%2C-and-how-it-stores-data-of-different-types.md)
  - Tags: #deepdive #frontend
  - Summary: 文章描述了一个AssertionFailureError错误，状态码为42206，主要原因是导航超时和无效URL。建议检查URL正确性、增加超时时间及确保网络稳定。

- (2024-09-21) [sz3/libcimbar](202409/2024-09-21-sz3-libcimbar.md)
  - Tags: #tools
  - Summary: libcimbar是一个针对颜色图标矩阵条码的优化实现项目，基于MPL-2.0许可证，拥有2.3k星标和145分叉。项目提供多种导航选项，包括代码、问题、拉取请求等，当前分支信息显示此提交不属于此仓库的任何分支。

- (2024-09-19) [Introducing Netflix’s Key-Value Data Abstraction Layer](202409/2024-09-19-introducing-netflix%E2%80%99s-key-value-data-abstraction-layer.md)
  - Tags: #read #distributed
  - Summary: Netflix开发了基于Data Gateway Platform的KV数据抽象服务，以简化数据访问、增强基础设施可靠性，并支持广泛的使用案例。该服务采用两级映射架构，提供高可用性、可调一致性和低延迟，抽象了底层数据库的复杂性，使应用工程师专注于业务问题。未来计划包括生命周期管理、摘要技术和新存储引擎的集成。

- (2024-09-19) [Things I’ve learned serving on the board of the Python Software Foundation](202409/2024-09-19-things-i%E2%80%99ve-learned-serving-on-the-board-of-the-python-software-foundation.md)
  - Tags: #read
  - Summary: Python Software Foundation (PSF) 是一个非营利组织，致力于推广和保护Python编程语言，支持全球Python社区。PSF通过董事会和执行董事管理，资金主要来自赞助和捐赠，用于支持PyPI、PyCon US等项目。PSF还通过工作组和资助项目促进社区发展，并提供财务和法律支持给其他组织。

- (2024-09-18) [How to Zip Files with the Python S3fs Library + Backblaze B2 Cloud Storage](202409/2024-09-18-how-to-zip-files-with-the-python-s3fs-library-%2B-backblaze-b2-cloud-storage.md)
  - Tags: #read #hack
  - Summary: 文章介绍了如何通过S3Fs库高效地将多个文件压缩成.zip格式并提供下载，避免了传统方法中对本地存储和内存的依赖，推荐开发者在云对象存储应用中使用此类工具。

- (2024-09-15) [Optimizing Javascript for fun and for profit](202409/2024-09-15-optimizing-javascript-for-fun-and-for-profit.md)
  - Tags: #read #guide #js
  - Summary: 本文详细介绍了JavaScript代码优化的多种策略，包括避免不必要的工作、字符串比较、对象形状、数组/对象方法、间接访问、缓存未命中、大对象、、字符串操作、专业化、数据结构选择等，并强调了基准测试的重要性。

- (2024-09-15) [Advanced Shell Scripting Techniques: Automating Complex Tasks with Bash](202409/2024-09-15-advanced-shell-scripting-techniques-automating-complex-tasks-with-bash.md)
  - Tags: #read #guide
  - Summary: 文章介绍了高级Bash脚本技术，包括脚本优化、错误处理和自动化复杂系统管理任务。通过使用内置命令、减少子shell、并行处理等方法优化脚本，实现高效文件操作和用户管理。同时，强调错误处理和日志记录的重要性，以提高脚本的健壮性。最终，通过自动化备份、系统监控等任务，提升系统管理效率和安全性。

- (2024-09-15) [The Joel Test: 12 Steps to Better Code](202409/2024-09-15-the-joel-test-12-steps-to-better-code.md)
  - Tags: #read
  - Summary: Joel测试通过12个问题评估软件团队质量，涵盖源代码控制、一键构建、每日构建等关键实践，评分标准为12分完美，11分可接受，10分或更低问题严重。实践包括使用源代码控制、一键构建、每日构建等，以提高代码质量和团队效率。

- (2024-09-15) [Speed matters](202409/2024-09-15-speed-matters.md)
  - Tags: #read
  - Summary: 文章讨论了提高工作速度的重要性，通过对比Strucjure和Rematch项目的开发速度，展示了速度提升的显著效果。原因包括设定明确目标、改进工作流程和减少低级错误。理论极限和实际影响表明，速度提升不仅能增加工作量和项目选择，还能促进学习和实验。全流程优化、反馈频率增加和工具构建进一步加速开发。微小改进的累积效应和自动化减少心理负荷，最终提升成就感和动力。

- (2024-09-15) [Notes on running Go in the browser with WebAssembly - Eli Bendersky's website](202409/2024-09-15-notes-on-running-go-in-the-browser-with-webassembly---eli-bendersky%27s-website.md)
  - Tags: #read #hack
  - Summary: 本文总结了通过WebAssembly在浏览器中运行Go的模式，包括从JS调用Go、DOM操作、完整示例、使用TinyGo优化、Web Worker解决阻塞问题等，并提供了GitHub代码示例。

- (2024-09-12) [GitHub's CSP journey](202409/2024-09-12-github%27s-csp-journey.md)
  - Tags: #read #security #frontend
  - Summary: GitHub通过引入子资源完整性和内容安全策略（CSP）来增强安全性，防止内容注入和跨站脚本攻击。CSP策略包括限制JavaScript、对象、图像、连接和表单提交的源，以及防止点击劫持和插件滥用。GitHub计划继续优化CSP策略，并关注浏览器安全特性的发展。

- (2024-09-11) [Notes from my appearance on the Software Misadventures Podcast](202409/2024-09-11-notes-from-my-appearance-on-the-software-misadventures-podcast.md)
  - Tags: #read #llm
  - Summary: Simon Willison在播客中讨论了博客的重要性、LLM与专业知识的结合、聊天界面的可用性及对工作岗位的影响。他强调LLM对非母语者的帮助和提示工程的复杂性，同时指出过度依赖LLM可能导致的技能退化。他还比喻LLM为“奇怪的实习生”，具有模仿智能但缺乏创新能力。

- (2024-09-10) [Why GitHub Actually Won](202409/2024-09-10-why-github-actually-won.md)
  - Tags: #read
  - Summary: GitHub成功抓住了分布式版本控制系统普及的时机，通过注重开发者体验和创新，如用户中心设计、拉取模型和美观界面，迅速成为主导平台，最终在竞争中胜出。

- (2024-09-09) [Making progress on side projects with content-driven development | nicole@web](202409/2024-09-09-making-progress-on-side-projects-with-content-driven-development-nicole%40web.md)
  - Tags: #read
  - Summary: 导航到目标页面时发生超时错误，状态码42206，超时时间为30000毫秒。

- (2024-09-09) [聊聊自动化 PDF 渲染方案](202409/2024-09-09-%E8%81%8A%E8%81%8A%E8%87%AA%E5%8A%A8%E5%8C%96-pdf-%E6%B8%B2%E6%9F%93%E6%96%B9%E6%A1%88.md)
  - Tags: #read
  - Summary: 文章总结了PDF自动生成方案，包括LaTeX、Web Stack和typst的优缺点及适用场景。通过typst的二次开发，提升了系统集成和资源加载效率，解决了特殊样式渲染问题。文章旨在为开发者提供PDF生成方案的参考。

- (2024-09-08) [Zeyi-Lin/HivisionIDPhotos: ⚡️HivisionIDPhotos: a lightweight and efficient AI ID photos tools. 一个轻量级的AI证件照制作算法。](202409/2024-09-08-zeyi-lin-hivisionidphotos-%E2%9A%A1%EF%B8%8Fhivisionidphotos-a-lightweight-and-efficient-ai-id-photos-tools.-%E4%B8%80%E4%B8%AA%E8%BD%BB%E9%87%8F%E7%BA%A7%E7%9A%84ai%E8%AF%81%E4%BB%B6%E7%85%A7%E5%88%B6%E4%BD%9C%E7%AE%97%E6%B3%95%E3%80%82.md)
  - Tags: #tools
  - Summary: HivisionIDPhotos项目旨在开发智能证件照制作算法，支持轻量级抠图、多种尺寸生成及美颜等功能。近期更新包括新增抠图模型和人脸检测API，提供在线体验和API服务部署。项目依赖Python 3.7+，支持多平台，可通过Gradio Demo进行本地操作。

- (2024-09-08) [No more “Expert, Intermediate, Beginner”: Classifying talks in Call for Papers/Conference agendas | Christian Heilmann](202409/2024-09-08-no-more-%E2%80%9Cexpert%2C-intermediate%2C-beginner%E2%80%9D-classifying-talks-in-call-for-papers-conference-agendas-christian-heilmann.md)
  - Tags: #read
  - Summary: 作者为解决演讲者选择困难和观众压力问题，提出用分类代替级别，如案例研究、深入探讨等，帮助观众更易选择适合的演讲。

- (2024-09-07) [Garbage collection and closures](202409/2024-09-07-garbage-collection-and-closures.md)
  - Tags: #read #js
  - Summary: 文章讨论了JavaScript中函数内垃圾回收机制的问题，指出即使变量不再被引用，由于内部函数和作用域的存在，可能导致内存泄漏。跨浏览器存在此问题，需手动管理作用域以避免内存泄漏。

- (2024-09-07) [OAuth from First Principles - Stack Auth](202409/2024-09-07-oauth-from-first-principles---stack-auth.md)
  - Tags: #deepdive
  - Summary: 文章通过分析一个有缺陷的OAuth实现，详细解释了OAuth的工作原理及其安全改进措施，包括访问令牌、授权码流程、PKCE等，最终建议不要自行实现OAuth客户端，推荐阅读相关RFC文档。

- (2024-09-07) [Cog](202409/2024-09-07-cog.md)
  - Tags: #tools
  - Summary: Cog是一个文件生成工具，允许在源文件中嵌入Python代码片段生成文本。它通过标记行识别代码块并执行，输出直接写回文件。Cog设计易用，避免模板引擎限制，支持多种语言和紧凑形式。安装简单，功能丰富，支持多种命令行选项和模块调用。

- (2024-09-06) [Seafaring for Women in Software Engineering - Part I - Performance & Promotion](202409/2024-09-06-seafaring-for-women-in-software-engineering---part-i---performance-%26-promotion.md)
  - Tags: #read
  - Summary: 文章通过职业晋升案例和职场管理误区，强调了主动争取晋升和加薪的重要性。针对女性在科技行业的现状，提供了绩效追踪、主动沟通和自我倡导的策略。总结指出，个人应视职业为船，自己是船长，通过积累经验，更好地掌控职业方向。

- (2024-09-06) [Got an incident? pull the Andon Cord](202409/2024-09-06-got-an-incident-pull-the-andon-cord.md)
  - Tags: #read
  - Summary: Andon Cord是丰田引入的生产管理方法，通过在装配线上安装拉绳系统，员工发现缺陷时可立即停止生产线，与经理共同解决问题。这种方法不仅提高了生产质量，还降低了成本，并被亚马逊和Netflix等公司借鉴应用于客户服务和软件开发中。

- (2024-09-06) [Every webpage deserves to be a place](202409/2024-09-06-every-webpage-deserves-to-be-a-place.md)
  - Tags: #read #frontend #hack
  - Summary: 作者在其博客上添加了“光标派对”功能，通过多人光标、光标聊天和实时共享文本高亮，增强了网页的互动性和阅读体验。该功能由PartyKit构建，开源且易于集成，旨在让网页体验更加自然和互动。

- (2024-09-05) [The Art of Finishing | ByteDrum](202409/2024-09-05-the-art-of-finishing-bytedrum.md)
  - Tags: #read
  - Summary: 文章探讨了编程者在面对多个未完成项目时的困境，提出了“项目海德拉效应”，并分析了未完成项目的诱惑和代价。通过定义“完成”、接受MVP、时间框定项目等策略，作者建议驯服项目海德拉，强调完成项目的重要性，并鼓励编程者改变习惯，增强“完成”能力。

- (2024-09-04) [Things You Should Never Do, Part I](202409/2024-09-04-things-you-should-never-do%2C-part-i.md)
  - Tags: #read
  - Summary: Netscape 6.0的发布因长时间未更新和重写代码策略受到批评，指出这是战略错误。重写代码导致知识丢失、市场领导地位丧失和资金浪费。文章强调代码的实际价值和重写的无理由性，提出逐步重构和部分优化的替代方案，并强调成人监督在避免此类错误中的重要性。

- (2024-09-04) [Paying down tech debt](202409/2024-09-04-paying-down-tech-debt.md)
  - Tags: #read
  - Summary: 文章讨论了软件工程中技术债务的平衡问题，强调了技术债务的积极作用，如提升生产力和价值交付。通过可视化工具和具体策略如单元测试、重构和持续集成，文章提供了处理技术债务的方法，并强调了在短期目标与长期投资之间找到平衡的重要性。

- (2024-09-04) [Greppability is an underrated code metric](202409/2024-09-04-greppability-is-an-underrated-code-metric.md)
  - Tags: #read
  - Summary: 文章强调了代码可搜索性的重要性，提出了避免拆分标识符、在整个堆栈中使用相同名称和扁平化结构的规则，以提高代码的可维护性和安全性。

- (2024-09-03) [Textual - Anatomy of a Textual User Interface](202409/2024-09-03-textual---anatomy-of-a-textual-user-interface.md)
  - Tags: #guide
  - Summary: 本文介绍了作者开发的一个终端AI聊天TUI，灵感来自电影《异形》中的AI角色Mother。详细讲解了代码结构、依赖项、UI组件定义、布局样式、事件处理及应用运行方法，并提供了完整代码链接和社区讨论邀请。

- (2024-09-02) [从GraphRAG看信息的重新组织 - 铁蕾的个人博客](202409/2024-09-02-%E4%BB%8Egraphrag%E7%9C%8B%E4%BF%A1%E6%81%AF%E7%9A%84%E9%87%8D%E6%96%B0%E7%BB%84%E7%BB%87---%E9%93%81%E8%95%BE%E7%9A%84%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2.md)
  - Tags: #read #llm
  - Summary: GraphRAG作为一种新兴技术，通过Indexer和Query模块将非结构化文本转化为结构化图谱，利用LLM辅助信息提取和整合，解决推理能力和幻觉问题。尽管存在建模合理性、图谱规模和人为可控性等挑战，GraphRAG仍为信息重组提供了新的思路和方法。

- (2024-09-02) [Reasons to write design docs | nicole@web](202409/2024-09-02-reasons-to-write-design-docs-nicole%40web.md)
  - Tags: #read
  - Summary: 写作设计文档有助于深入思考、团队协作、知识共享和决策追溯，但也有局限性，如无法准确反映系统现状。写作作为沟通工具，能提升沟通能力和思维深度，作者呼吁软件工程团队增加写作，以提升决策质量和效率。

- (2024-08-31) [Anthropic’s Prompt Engineering Interactive Tutorial](202408/2024-08-31-anthropic%E2%80%99s-prompt-engineering-interactive-tutorial.md)
  - Tags: #guide
  - Summary: 本教程介绍了Anthropic的提示工程，包括安装、API密钥管理、使用XML标签组织提示、避免拼写错误、利用prefill功能和预知策略，以及如何避免幻觉，通过收集证据来提高回答准确性。

- (2024-08-31) [why lowercase letters save data | endtimes.dev](202408/2024-08-31-why-lowercase-letters-save-data-endtimes.dev.md)
  - Tags: #read
  - Summary: 文章讨论了通过将大写字母替换为小写字母来节省数据的方法，解释了压缩算法如Deflate的工作原理，并通过实际案例展示了数据节省的效果。强调了系统性优化对提高网站效率和减少能耗的重要性。

- (2024-08-31) [Software Engineering - The Soft Parts](202408/2024-08-31-software-engineering---the-soft-parts.md)
  - Tags: #read #books
  - Summary: 文章讨论了软件工程师应具备的多方面软技能，包括经验积累、技术掌握、批判性思维、基础知识的重要性、用户为中心的设计、技能升级、持续学习、项目管理、技术复杂性处理、项目实施、系统调试、设计文档编写、沟通技巧、决策能力、领导力、职业发展、指导与被指导、团队效率、工作与生活平衡、项目评估与管理、技术债务处理、执行效率以及问题导向的思维方式。强调了持续学习、用户同理心、有效沟通和批判性思维的重要性，并提倡在职业生涯中不断自我提升和适应变化。

- (2024-08-31) [Leader Election With S3 Conditional Writes](202408/2024-08-31-leader-election-with-s3-conditional-writes.md)
  - Tags: #hack
  - Summary: 本文介绍了在分布式系统中实现领导者选举的方法，特别是在对象存储如S3上利用条件写入实现分布式锁的机制。通过竞争创建锁文件，节点可以成为领导者执行特定任务，同时处理锁的过期和时钟漂移问题，确保系统的正确性和吞吐量。

- (2024-08-28) [MiniJinja: Learnings from Building a Template Engine in Rust](202408/2024-08-28-minijinja-learnings-from-building-a-template-engine-in-rust.md)
  - Tags: #read #deepdive
  - Summary: MiniJinja是Rust实现的Jinja2兼容模板引擎，经过两年开发几乎实现Jinja2所有功能。它构建了基于文本生成优化的动态编程语言，通过Value类型和Object trait管理运行时值，并设计了基于栈的VM和AST字节码编译器。API设计巧妙，文档详尽，适合需要Jinja2兼容或对Rust运行时构建感兴趣的开发者。

- (2024-08-27) [Pinning：重新想象倒数日 App - 少数派](202408/2024-08-27-pinning%EF%BC%9A%E9%87%8D%E6%96%B0%E6%83%B3%E8%B1%A1%E5%80%92%E6%95%B0%E6%97%A5-app---%E5%B0%91%E6%95%B0%E6%B4%BE.md)
  - Tags: #read #design
  - Summary: 文章讲述了作者从开发失败的Browser Deputy到成功推出Pinning倒数日App的过程。Pinning注重简洁设计和实用功能，支持多平台和隐私保护，提供订阅和买断选项，未来还将扩展更多功能和平台支持。作者通过Pinning实现了从产品失败到成功的转变，认为Pinning是一个高效的效率工具。

- (2024-08-25) [Lessons learned in 35 years of making software](202408/2024-08-25-lessons-learned-in-35-years-of-making-software.md)
  - Tags: #read
  - Summary: Jim Grey在软件行业35年的经验总结强调了软技能的重要性，提倡简单直接的工作方式，重视生产中的软件，强调建立关系网和保持可见性，鼓励追求兴趣而非仅薪资，并提倡适度追求完美和持续迭代改进。这些经验对许多读者的职业生涯产生了积极影响。

- (2024-08-25) [Where Should Visual Programming Go?](202408/2024-08-25-where-should-visual-programming-go.md)
  - Tags: #read
  - Summary: 文章讨论了图表在编程中的应用，提出不应完全替代代码，而应在适当的地方添加图形以增强理解和代码清晰化。通过不同级别的图表与代码关系（从独立存在到图表即代码），探讨了图表与代码的最佳结合方式。最终建议图表应作为与文本并存的独立工具，而不是替代品，并强调某些情况下图表比代码更有用。

- (2024-08-24) [Command Line Data Processing: Using DuckDB as a Unix Tool](202408/2024-08-24-command-line-data-processing-using-duckdb-as-a-unix-tool.md)
  - Tags: #read #guide
  - Summary: 本文探讨了DuckDB作为Unix命令行工具在数据处理中的应用，比较了其与传统Unix工具的差异，展示了DuckDB的强大功能和性能优势，并提供了详细的数据处理示例。DuckDB以其SQL语法和自动优化特性，成为复杂数据处理任务的理想选择。

- (2024-08-24) [Tacit Knowledge is Dangerous](202408/2024-08-24-tacit-knowledge-is-dangerous.md)
  - Tags: #read
  - Summary: 文章讨论了Tacit Knowledge和Tribal Knowledge的区别，强调了书面化知识的重要性，尽管Tacit Knowledge难以书面化，但应尽力记录以提高知识可访问性和团队效率。提出通过文档和视频形式记录知识，以解决信息集中和依赖Tacit Knowledge带来的问题。

- (2024-08-24) [A Visual Guide to Quantization](202408/2024-08-24-a-visual-guide-to-quantization.md)
  - Tags: #guide #deepdive #llm
  - Summary: 量化技术通过减少模型参数位数，显著降低内存需求，提高计算效率，同时保持模型性能。介绍了从FP16到INT8的常见数据类型，对称与非对称量化方法，以及训练后量化（PTQ）和量化感知训练（QAT）的详细过程。此外，还探讨了低于8位的量化方法如GPTQ和GGUF，以及1位量化技术BitNet。

- (2024-08-24) [Font with Built-In Syntax Highlighting](202408/2024-08-24-font-with-built-in-syntax-highlighting.md)
  - Tags: #hack #deepdive
  - Summary: 文章讨论了手工编码网站时遇到的语法高亮问题，提出了一种创新的解决方案：利用OpenType特性在字体中内置语法高亮。通过修改开源字体Monaspace Krypton并结合CSS实现高亮效果，无需JavaScript，简化了页面复杂性。尽管存在一些限制，如修改困难和依赖OpenType支持，但这种方法具有安装简单、快速、简洁等优点，未来可能通过更复杂的解析技术进一步改进。

- (2024-08-24) [CSS finally adds vertical centering in 2024 | Blog | build-your-own.org](202408/2024-08-24-css-finally-adds-vertical-centering-in-2024-blog-build-your-own.org.md)
  - Tags: #frontend
  - Summary: 2024年，CSS通过属性实现默认布局中的垂直居中，支持Chrome、Firefox和Safari。新特性简化了垂直居中的实现，无需flexbox或grid布局。历史上有多种垂直居中方法，如表格单元格、绝对定位等。二维对齐涉及、等属性，CSS轴术语解释了块轴和内联轴。CSS设计复杂，命名不佳，需额外努力掌握。

- (2024-08-23) [Continuous reinvention: A brief history of block storage at AWS](202408/2024-08-23-continuous-reinvention-a-brief-history-of-block-storage-at-aws.md)
  - Tags: #read
  - Summary: 本文由AWS的EBS团队成员Marc Olson撰写，回顾了EBS从依赖共享硬盘的简单块存储服务发展为每日处理超过140万亿次操作的庞大网络存储系统的历程。文章强调了排队理论、全面仪器化、增量改进的重要性，以及约束如何激发创新，并分享了从HDD到SSD的技术转变、性能优化、团队重组和领导力发展的经验，展望了未来的持续创新和迭代。

- (2024-08-21) [Software engineering practices](202408/2024-08-21-software-engineering-practices.md)
  - Tags: #read #guide
  - Summary: 文章讨论了软件工程实践中的一些推荐做法，包括代码与文档同库、创建测试数据的机制、可靠的数据库迁移、新项目和组件的模板、自动化代码格式化、新开发环境的测试自动化流程以及自动化预览环境。这些实践旨在提高生产力和审查质量，虽然需要前期投资，但长远来看将带来多次回报。

- (2024-08-19) [Harvesting, Fishing, Panning for Gold](202408/2024-08-19-harvesting%2C-fishing%2C-panning-for-gold.md)
  - Tags: #read
  - Summary: 文章讨论了创业中解决难题的三种策略：采草莓（依赖毅力解决常规问题）、钓鱼（需技能和运气的探索性问题）和淘金（高风险高回报的创新尝试）。强调了根据问题特性选择正确策略的重要性，并提出了相应的战略考虑。

- (2024-08-18) [“The Door Problem” – Liz England](202408/2024-08-18-%E2%80%9Cthe-door-problem%E2%80%9D-%E2%80%93-liz-england.md)
  - Tags: #read
  - Summary: 文章通过“门问题”展示了游戏设计中的日常实际考虑，包括门的物理特性、玩家互动、团队协作、技术实现等多个方面，揭示了游戏设计不仅仅是创意和乐趣，还涉及到复杂的工程和团队协作。

- (2024-08-16) [How to convert a Node.js stream of event callback functions into an Async Iterator](202408/2024-08-16-how-to-convert-a-node.js-stream-of-event-callback-functions-into-an-async-iterator.md)
  - Tags: #hack
  - Summary: 本文介绍了如何将基于事件回调的流处理代码转换为使用循环的异步迭代器，通过封装异步生成器函数实现。示例展示了如何处理CSV文件流，并比较了两个排序后的CSV文件。最后指出库已有异步迭代器API，简化了实现过程。

- (2024-08-16) [One Thing Nobody Explained To You About TypeScript](202408/2024-08-16-one-thing-nobody-explained-to-you-about-typescript.md)
  - Tags: #guide
  - Summary: 作者分享了使用TypeScript的经验，特别是在配置上的误解和解决方法。通过创建多个文件并正确使用属性，解决了类型冲突问题，提高了开发效率。

- (2024-08-14) [Optimizing SPA load times with async chunks preloading](202408/2024-08-14-optimizing-spa-load-times-with-async-chunks-preloading.md)
  - Tags: #hack #frontend
  - Summary: 文章讨论了优化单页应用（SPA）加载时间的方法，包括通过预加载异步页面chunk来避免加载延迟，使用Rsbuild等工具注入自定义脚本，以及基于路由的代码拆分策略。此外，还提到了进一步改进的建议，如强化路由逻辑、压缩注入脚本和使用Service Worker预缓存。

- (2024-08-14) [AI Seinfeld was the peak of AI-generated content. It will never happen again.](202408/2024-08-14-ai-seinfeld-was-the-peak-of-ai-generated-content.-it-will-never-happen-again..md)
  - Tags: #read
  - Summary: AI Seinfeld是一个由AI生成的24/7 Twitch频道，展示了生成AI的潜力和局限。它使用GPT-3和Azure AI技术，吸引了大量观众，但也因技术故障和不当内容被封禁。这揭示了生成AI在技术、社会和伦理层面的挑战，以及未来需要解决的问题。

- (2024-08-13) [Web 端实时防挡脸弹幕（基于机器学习） | 风痕 · 術&思](202408/2024-08-13-web-%E7%AB%AF%E5%AE%9E%E6%97%B6%E9%98%B2%E6%8C%A1%E8%84%B8%E5%BC%B9%E5%B9%95%EF%BC%88%E5%9F%BA%E4%BA%8E%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0%EF%BC%89-%E9%A3%8E%E7%97%95-%C2%B7-%E8%A1%93%26%E6%80%9D.md)
  - Tags: #deepdive #frontend #hack
  - Summary: 本文介绍了防挡弹幕的实现原理，通过机器学习库实时提取视频中的人像区域，优化弹幕显示效果。经过多次调优，成功将CPU占用从70%降低至5%，并提供了兼容性和性能优化的注意事项。

- (2024-08-13) [Chevy Ray | How I Created 175 Fonts Using Rust](202408/2024-08-13-chevy-ray-how-i-created-175-fonts-using-rust.md)
  - Tags: #deepdive #guide
  - Summary: 文章讲述了作者如何通过自学字体设计知识和开发Rust程序，创建并发布175个像素字体的全过程，包括字体设计的学习、照片参考的使用、Rust程序的开发与应用、字距调整的自动化、质量控制的改进以及最终的部署与发布。

- (2024-08-13) [Do Quests, Not Goals](202408/2024-08-13-do-quests%2C-not-goals.md)
  - Tags: #read
  - Summary: 文章提出将“目标”替换为“任务”，以增加追求的吸引力和实现的可能性。通过对比目标与任务的特性，强调任务的冒险性和个人转变的重要性。文章还介绍了One Big Win项目，帮助人们在日常生活中实现重要个人目标，并通过读者评论展示了任务心态的实际应用和效果。

- (2024-08-12) [Learn OAuth 2.0 by Building Your Own OAuth Client](202408/2024-08-12-learn-oauth-2.0-by-building-your-own-oauth-client.md)
  - Tags: #guide
  - Summary: 本文介绍了如何通过构建OAuth 2.0客户端实现“使用Google登录”功能，详细讲解了OAuth的工作流程、设置OAuth凭证、重定向到Google征求用户同意、与Google交换代码以及获取用户信息的具体步骤，并解释了相关术语。最后，讨论了自行开发OAuth客户端的必要性和学习意义，并建议下一步探索OpenID Connect。

- (2024-08-11) [Turning the Tables on AI](202408/2024-08-11-turning-the-tables-on-ai.md)
  - Tags: #read #guide
  - Summary: 文章讨论了AI在科技公司中的广泛应用及其对思考的影响，提出应利用AI促进思考而非替代思考。通过具体方法如使用ChatGPT克服写作障碍，强调创作与编辑的重要性，并反思AI的局限性，提倡在使用AI时增加思考和创新。

- (2024-08-08) [Is It Time To Version Observability? (Signs Point To Yes)](202408/2024-08-08-is-it-time-to-version-observability-%28signs-point-to-yes%29.md)
  - Tags: #read
  - Summary: 文章讨论了可观测性的发展，从基于指标、日志和追踪的“可观测性1.0”到基于结构化日志事件的“可观测性2.0”，强调了数据存储方式的重大变革及其对技术和社会的影响，预测未来工程团队将广泛采用基于结构化日志的工具，并呼吁行业提供更多相关工具选项。

- (2024-08-07) [YAGNI exceptions](202408/2024-08-07-yagni-exceptions.md)
  - Tags: #read
  - Summary: 文章讨论了YAGNI原则的例外情况，包括Zero One Many规则、版本控制、日志记录、时间戳、数据收集和关系数据库的使用，强调在软件开发中应提前考虑这些事项以应对未来需求。

- (2024-08-07) [PAGNIs: Probably Are Gonna Need Its](202408/2024-08-07-pagnis-probably-are-gonna-need-its.md)
  - Tags: #read #guide
  - Summary: 文章讨论了YAGNI原则及其例外，介绍了PAGNIs概念，强调了移动应用kill-switch、自动化部署、持续集成与测试框架、API分页和详细日志的重要性，并推荐了Django SQL Dashboard等工具，指出这些实践虽初期成本高，但长远回报显著。

- (2024-08-06) [How to Get or Create in PostgreSQL](202408/2024-08-06-how-to-get-or-create-in-postgresql.md)
  - Tags: #deepdive #db
  - Summary: 文章讨论了在PostgreSQL中实现"get or create"操作的方法，包括创建标签表、插入标签、提供幂等性、处理竞争条件、使用唯一约束违规、避免膨胀、理解子语句可见性、避免并发问题、优雅处理冲突、避免模式更改等。强调了唯一约束违规可能导致膨胀，子句并发执行不保证完全一致性，需要唯一或排除约束，而不需要。

- (2024-08-01) [Build your own SQS or Kafka with Postgres](202408/2024-08-01-build-your-own-sqs-or-kafka-with-postgres.md)
  - Tags: #read #hack #db
  - Summary: 本文介绍了如何利用Postgres构建类似SQS和Kafka的消息系统，包括队列创建、消息接收、FIFO实现、死信队列、分区与并发处理等，并对比了Postgres与SQS、Kafka的优势与劣势。此外，还探讨了结合Kafka和SQS的消费模式，以及Sequin项目的设计理念和当前状态。

- (2024-07-31) [We had an AI attempt to make a data-driven story like we do at The Pudding](202407/2024-07-31-we-had-an-ai-attempt-to-make-a-data-driven-story-like-we-do-at-the-pudding.md)
  - Tags: #read
  - Summary: 文章探讨了AI在数据驱动视觉故事讲述中的应用，通过使用Claude进行实验，评估其在创意生成、数据收集与分析、故事板与原型设计、开发与写作各阶段的表现。结果显示AI在特定任务上表现出色，但在整体项目连贯性和复杂任务处理上仍需改进，表明AI目前无法替代人类故事讲述者的精细工艺和迭代过程。未来计划将AI作为工具用于特定任务，如脚本写作和创意头脑风暴。

- (2024-07-29) [The Many Lives of Null Island | Stamen](202407/2024-07-29-the-many-lives-of-null-island-stamen.md)
  - Tags: #read
  - Summary: Null Island是一个地图制作者间的内部笑话，位于0º纬度和0º经度，常因数据错误显示在此。实际例子包括PurpleAir传感器、Weather Underground和Strava的GPS轨迹地图。其在地图上的表现形式多样，历史悠久，形状设计独特，且具有一定的社会和文化影响。尽管地理位置偏远，Null Island已成为地图文化中的一个持久现象。

- (2024-07-27) [Exposition of Frontend Build Systems](202407/2024-07-27-exposition-of-frontend-build-systems.md)
  - Tags: #frontend #deepdive
  - Summary: 前端构建系统通过转译、打包和压缩等步骤，解决语言特性支持不足和性能问题。转译工具如Babel将现代JavaScript转换为旧版本，打包工具如Webpack合并文件减少请求，压缩工具如Terser减少文件大小。此外，元框架和构建工具提供预配置系统，源映射支持调试，热重载提高开发效率，单一代码库促进多团队协作。趋势显示，性能导向的新工具和SSR的普及是当前的发展方向。

- (2024-07-26) [Anyone can Access Deleted and Private Repository Data on GitHub ◆ Truffle Security Co.](202407/2024-07-26-anyone-can-access-deleted-and-private-repository-data-on-github-%E2%97%86-truffle-security-co..md)
  - Tags: #hack
  - Summary: GitHub允许访问已删除和私有仓库的数据，这些数据永久可用。通过跨分支对象引用（CFOR）漏洞，用户可以访问不应见的提交数据。常见工作流程中，分叉和删除仓库后，提交的代码仍可访问，导致API密钥等敏感信息泄露。GitHub已知此设计并文档化，用户应预期上述情况发生。

- (2024-07-24) [How to review code effectively: A GitHub staff engineer’s philosophy](202407/2024-07-24-how-to-review-code-effectively-a-github-staff-engineer%E2%80%99s-philosophy.md)
  - Tags: #guide #deepdive
  - Summary: 代码审查是提高软件质量的关键，通过GitHub的拉取请求系统，可以有效管理和优化审查流程。良好的审查应清晰沟通、提供具体示例，并避免偏见。自我审查和使用自动化工具能进一步提升审查效率和价值。

- (2024-07-24) [We need visual programming. No, not like that.](202407/2024-07-24-we-need-visual-programming.-no%2C-not-like-that..md)
  - Tags: #read
  - Summary: 可视化编程应关注开发者实际需求，如代码库、网络拓扑、内存布局、状态机和请求/响应协议的可视化，而非替代代码语法和业务逻辑。现有工具如Sourcetrail、AWS服务拓扑图等已展示其价值，但仍需更多发展以满足开发者需求。

- (2024-07-24) [How we improved availability through iterative simplification](202407/2024-07-24-how-we-improved-availability-through-iterative-simplification.md)
  - Tags: #read
  - Summary: 文章讨论了GitHub如何通过使用Datadog、Splunk等工具和自定义监控器来提高系统可用性和性能，特别是在优化数据库查询和移除未使用代码方面取得了显著成效。强调了投资于可观察性和逐步变更的重要性，以及持续监控对于预防性能问题恶化的关键作用。

- (2024-07-23) [Python Practical Package Packing 2024](202407/2024-07-23-python-practical-package-packing-2024.md)
  - Tags: #python #guide
  - Summary: 现代Python项目应使用和Poetry管理依赖和环境，避免过时的工具如和，推荐使用Poetry进行依赖解析和虚拟环境管理，以及使用和标准代码格式化工具提高代码质量。

- (2024-07-23) [Panic! at the Tech Job Market](202407/2024-07-23-panic%21-at-the-tech-job-market.md)
  - Tags: #read #job
  - Summary: 文章通过分析技术工作市场的多个方面，揭示了招聘流程的不合理性、工作描述的不切实际以及收入不平等的问题，强调了实际工作经验和能力的重要性。

- (2024-07-22) [How not to use box shadows](202407/2024-07-22-how-not-to-use-box-shadows.md)
  - Tags: #hack #deepdive #visual
  - Summary: 本文探讨了box shadows的创造性应用，包括多层叠加、颜色变化、3D效果模拟等，展示了其在图形设计中的深度和性能优势，并通过Ray Tracing实验展示了其潜力。

- (2024-07-20) [Mapping the landscape of gen-AI product user experience](202407/2024-07-20-mapping-the-landscape-of-gen-ai-product-user-experience.md)
  - Tags: #read #guide
  - Summary: 文章讨论了生成式AI产品的多样性和设计模式，从第一代AI产品地图到当前用户体验地图，涵盖了工具、副驾驶、代理和聊天等多种用户体验分类。文章还指出了用户体验的挑战，并介绍了地图的应用和局限性。

- (2024-07-20) [Mocking is an Anti-Pattern](202407/2024-07-20-mocking-is-an-anti-pattern.md)
  - Tags: #deepdive
  - Summary: 文章强调了测试的重要性，指出使用mock测试可能忽略边缘情况和失败模式。建议通过增加单元测试、简化IO测试、分离逻辑与IO、进行E2E集成测试等替代方案来提高测试覆盖率和准确性，避免mock带来的问题。
