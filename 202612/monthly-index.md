# 2026-12 Monthly Index

- (2026-12-28) [Blood: a stupidly fast language for building anything](2026-12-28-blood-a-stupidly-fast-language-for-building-anything.md)
  - Blood官网导览展示其愿景：兼具系统级性能、内存安全、无GC、显式效果、编译期验证、跨平台UI和结构化并发等，减少样板代码；但当前为早期pre-alpha，不适合生产。
  - Tags: #tools

- (2026-12-28) [Endings and Beginnings](2026-12-28-endings-and-beginnings.md)
  - 作者从“模型到顶”转为“行业根本变化”：agent 让瓶颈从人转向系统效率，人类主导的开发方式正在结束。代价是看代码过时、社区治理冲突与存在性焦虑；机会是更雄心勃勃的开源软件。他主张承认现实、付诸行动、让社会参与决定，未来仍取决于我们。
  - Tags: #read

- (2026-12-28) ["Goodbye, World!" A funeral for coding](2026-12-28-goodbye%2C-world%21-a-funeral-for-coding.md)
  - 文章借虚构的“编程葬礼”，哀悼程序员职业身份与未来想象的消逝；并非宣告编程死亡，而是承认项目、社区与旧信念的终结，并以仪式让共同体告别和重新聚合。
  - Tags: #read

- (2026-12-24) [CERNET 国际学术资源访问专用通道 技术架构分析 - Sunset 的重构博客](2026-12-24-cernet-%E5%9B%BD%E9%99%85%E5%AD%A6%E6%9C%AF%E8%B5%84%E6%BA%90%E8%AE%BF%E9%97%AE%E4%B8%93%E7%94%A8%E9%80%9A%E9%81%93-%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84%E5%88%86%E6%9E%90---sunset-%E7%9A%84%E9%87%8D%E6%9E%84%E5%8D%9A%E5%AE%A2.md)
  - 文章通过DNS、TLS、路由与断流测试推断：CERNET“国际学术资源访问专用通道”是叠加主干网的白名单透明代理，利用路由劫持、自签证书TLS中间人、源IP回程牵引和内容过滤，实现集中管控的学术资源访问。
  - Tags: #read

- (2026-12-21) [Evolving a Coding Font for Astigmatism](2026-12-21-evolving-a-coding-font-for-astigmatism.md)
  - 作者因垂直散光定制编程字体Astigmo：把视觉模糊建模为评分，用神经网络代理读者、梯度下降生成笔划、外层进化搜索，人只在审美关键处介入。结果个人化，并非通用字体。
  - Tags: #read #agent

- (2026-12-21) [Running an LLM on the Apollo Guidance Computer](2026-12-21-running-an-llm-on-the-apollo-guidance-computer.md)
  - 作者训练81K参数的小型LLM，压缩后运行在阿波罗制导计算机上，通过浏览器模拟对话。生成慢至14秒/token，但确为真LLM，切题率33%优于ELIZA的8%，展现了现代AI与1969年硬件的奇妙碰撞。
  - Tags: #read

- (2026-12-21) [Nano Banana 3 can reliably generate images that are not “AI Slop”](2026-12-21-nano-banana-3-can-reliably-generate-images-that-are-not-%E2%80%9Cai-slop%E2%80%9D.md)
  - 博主实测Google Nano Banana 3，发现复杂提示词遵循、光照与文字渲染有进步；关键是用noslop“AI味清单”加High Thinking约束，把避免AI Slop变成可执行、可验证的规则。
  - Tags: #read

- (2026-12-21) [Introducing global rate limiting](2026-12-21-introducing-global-rate-limiting.md)
  - Cloudflare推出全局速率限制，跨数据中心汇总计数统一执行，避免多节点限速被绕过；采用本地计数、后台异步同步和全局计数器发现，并保留本地回退。现处早期访问，仍需解决高基数、传播延迟与大规模复制。
  - Tags: #read

- (2026-12-20) [Two Years of FIRE - what's worked, what hasn't](2026-12-20-two-years-of-fire---what%27s-worked%2C-what-hasn%27t.md)
  - 链接抓取超时，无法获取正文；建议粘贴正文、换可访问链接或提供标题作者，仅凭标题可作不确定推测。
  - Tags: #read

- (2026-12-17) [Variable Tab Widths in Pure CSS](2026-12-17-variable-tab-widths-in-pure-css.md)
  - 文章介绍如何纯CSS让访客自调代码Tab宽度：用:checked选择器配合CSS变量实现radio和select方案，range滑块则借用滚动驱动动画。前两者需穷举取值，后者依赖前沿特性，精度与兼容性欠佳。
  - Tags: #read #hack

- (2026-12-17) [The jalopy developer](2026-12-17-the-jalopy-developer.md)
  - 文章以修旧车类比软件开发：开发者与系统的亲密不止于懂底层，而在理解、负责、验证与协作，并借构建物学习说服；底层深度有价值但非唯一，工具会变，亲密形态也会变。
  - Tags: #read

- (2026-12-15) [Recalculating How We Use WebAssembly](2026-12-15-recalculating-how-we-use-webassembly.md)
  - 文章主张重新评估WebAssembly：真正价值是可移植性与隔离；AI降低采用摩擦并放大不可信代码沙箱需求。WASM补位轻量、可移植、不可信计算，而非取代容器，安全仍依赖运行时与纵深防御。
  - Tags: #read

- (2026-12-14) [AI cyberattacks will be good for software engineers](2026-12-14-ai-cyberattacks-will-be-good-for-software-engineers.md)
  - AI让攻击成本暴跌，凑合维护的系统终将被攻破；致命的不是漏洞本身，而是缺乏懂系统的团队做灾难恢复。顾问与AI agent都替代不了，企业被迫常备工程团队，合格软件工程师需求将成倍增长。
  - Tags: #read

- (2026-12-14) [Bullying works](2026-12-14-bullying-works.md)
  - 作者用 systemd slices 给 Chrome 和 VS Code 设置内存硬上限与 swap 上限，并限制 CPU，一旦超限就由 OOM killer 清理；这样可避免团本时 swap thrash 拖垮整机、被迫硬关机，通过 .desktop 包装脚本启动应用即可生效。
  - Tags: #read #tips

- (2026-12-14) [我在杭州吃过的 32 家最好吃的店 - Tw93](2026-12-14-%E6%88%91%E5%9C%A8%E6%9D%AD%E5%B7%9E%E5%90%83%E8%BF%87%E7%9A%84-32-%E5%AE%B6%E6%9C%80%E5%A5%BD%E5%90%83%E7%9A%84%E5%BA%97---tw93.md)
  - 作者在杭州生活约11年，整理32家私人美食清单，按品类和用餐场景推荐，附人均、招牌菜与提醒；非权威榜，主观实用，宜按预算和场景筛选。
  - Tags: #read

- (2026-12-12) [为什么复杂场景最终还是会长出多个常驻 Agent](2026-12-12-%E4%B8%BA%E4%BB%80%E4%B9%88%E5%A4%8D%E6%9D%82%E5%9C%BA%E6%99%AF%E6%9C%80%E7%BB%88%E8%BF%98%E6%98%AF%E4%BC%9A%E9%95%BF%E5%87%BA%E5%A4%9A%E4%B8%AA%E5%B8%B8%E9%A9%BB-agent.md)
  - 文章认为，真实复杂场景规模化后，单一入口+临时Session+共享Skills有结构瓶颈，会自底向上长出多个常驻Agent；应常驻关键位、Subagent承接波动任务，避免机械套组织图或硬造单一总控。
  - Tags: #read #agent

- (2026-12-11) [Software factories should have a low output volume](2026-12-11-software-factories-should-have-a-low-output-volume.md)
  - 文章认为，软件工厂不应追求海量代码，而应产出少量、精准、高质量的代码变更；AI的价值是更谨慎地写出正确代码，真正瓶颈是品味、设计与工程判断，而非代码产量。
  - Tags: #read

- (2026-12-11) [我将靠这个小便池设计冲击诺贝尔奖](2026-12-11-%E6%88%91%E5%B0%86%E9%9D%A0%E8%BF%99%E4%B8%AA%E5%B0%8F%E4%BE%BF%E6%B1%A0%E8%AE%BE%E8%AE%A1%E5%86%B2%E5%87%BB%E8%AF%BA%E8%B4%9D%E5%B0%94%E5%A5%96.md)
  - 文章指原“不飞溅小便池”受全局镜像对称限制，中央必现高入射角或尖点；作者用局部对称破坏和统一实解析曲面改进，将高入射区藏入射流阴影，仿真称飞溅大降且可制造，但效果仍需实验与同行评审验证。
  - Tags: #read

- (2026-12-10) [一支学生团队是如何进行技术选型与产品设计的？ —— 福 uu 重构历程回顾 - 宝硕博客](2026-12-10-%E4%B8%80%E6%94%AF%E5%AD%A6%E7%94%9F%E5%9B%A2%E9%98%9F%E6%98%AF%E5%A6%82%E4%BD%95%E8%BF%9B%E8%A1%8C%E6%8A%80%E6%9C%AF%E9%80%89%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E8%AE%BE%E8%AE%A1%E7%9A%84%EF%BC%9F-%E2%80%94%E2%80%94-%E7%A6%8F-uu-%E9%87%8D%E6%9E%84%E5%8E%86%E7%A8%8B%E5%9B%9E%E9%A1%BE---%E5%AE%9D%E7%A1%95%E5%8D%9A%E5%AE%A2.md)
  - 文章讲述学生团队在人力有限、成员更替下重构福uu，强调技术选型和产品决策应服从可维护、可交接：选型看团队结构，迁移看数据性质，产品看真实场景，AI审慎，并记录决策过程让后来者接得住。
  - Tags: #read

- (2026-12-07) [LLM UI Smells](2026-12-07-llm-ui-smells.md)
  - 文章借电影“有动机的镜头运动”批评AI生成UI的装饰性噪音，分析其成因，列举八类坏味道，主张每个视觉元素都应服务用户任务，删除纯炫技设计。
  - Tags: #guide

- (2026-12-01) [我尝试用FPGA重新造了一整台红白机](2026-12-01-%E6%88%91%E5%B0%9D%E8%AF%95%E7%94%A8fpga%E9%87%8D%E6%96%B0%E9%80%A0%E4%BA%86%E4%B8%80%E6%95%B4%E5%8F%B0%E7%BA%A2%E7%99%BD%E6%9C%BA.md)
  - 作者用 Chisel 在 FPGA 上追求 1:1 实现 NES，AI 助力通过测试却综合爆资源；重构化解 Block RAM、APU、PPU 瓶颈，并尝试 Verilator 软件模拟。最终反思：AI 擅长纯逻辑，但硬件设计须迁就原语，软硬件路径终会分道扬镳。
  - Tags: #read
