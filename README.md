# Bookmark Summary 
读取 bookmark-collection 中的书签，使用 jina reader 获取文本内容，然后使用 LLM 总结文本。详细实现请参见 process_changes.py。需要和 bookmark-collection 中的 Github Action 一起使用。

## Latest 10 Summaries

- (2027-01-01) [Moral mazes in big tech companies](202701/2027-01-01-moral-mazes-in-big-tech-companies.md)
  - 文章借《道德迷宫》指出，大公司实际靠激励、上级忠诚、风险分配与“可信圈”运作，科技公司亦然。核心规则是做经理想要的事，细节下推、功劳上收、风险下推，并以话术与舒适感维系。迷宫难消除，理解有益。
  - Tags: #read #people

- (2027-01-01) [String operations are evil](202701/2027-01-01-string-operations-are-evil.md)
  - 文章指出，把字符串当系统通用接口、靠拆分拼接匹配操作，会让数据被误解释为指令，引发注入和路径等漏洞。作者主张边界处编解码，内部用结构化类型，字符串仅用于人读和渲染。
  - Tags: #read

- (2026-12-28) [Blood: a stupidly fast language for building anything](202612/2026-12-28-blood-a-stupidly-fast-language-for-building-anything.md)
  - Blood官网导览展示其愿景：兼具系统级性能、内存安全、无GC、显式效果、编译期验证、跨平台UI和结构化并发等，减少样板代码；但当前为早期pre-alpha，不适合生产。
  - Tags: #tools

- (2026-12-28) [Endings and Beginnings](202612/2026-12-28-endings-and-beginnings.md)
  - 作者从“模型到顶”转为“行业根本变化”：agent 让瓶颈从人转向系统效率，人类主导的开发方式正在结束。代价是看代码过时、社区治理冲突与存在性焦虑；机会是更雄心勃勃的开源软件。他主张承认现实、付诸行动、让社会参与决定，未来仍取决于我们。
  - Tags: #read

- (2026-12-28) ["Goodbye, World!" A funeral for coding](202612/2026-12-28-goodbye%2C-world%21-a-funeral-for-coding.md)
  - 文章借虚构的“编程葬礼”，哀悼程序员职业身份与未来想象的消逝；并非宣告编程死亡，而是承认项目、社区与旧信念的终结，并以仪式让共同体告别和重新聚合。
  - Tags: #read

- (2026-12-24) [CERNET 国际学术资源访问专用通道 技术架构分析 - Sunset 的重构博客](202612/2026-12-24-cernet-%E5%9B%BD%E9%99%85%E5%AD%A6%E6%9C%AF%E8%B5%84%E6%BA%90%E8%AE%BF%E9%97%AE%E4%B8%93%E7%94%A8%E9%80%9A%E9%81%93-%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84%E5%88%86%E6%9E%90---sunset-%E7%9A%84%E9%87%8D%E6%9E%84%E5%8D%9A%E5%AE%A2.md)
  - 文章通过DNS、TLS、路由与断流测试推断：CERNET“国际学术资源访问专用通道”是叠加主干网的白名单透明代理，利用路由劫持、自签证书TLS中间人、源IP回程牵引和内容过滤，实现集中管控的学术资源访问。
  - Tags: #read

- (2026-12-21) [Evolving a Coding Font for Astigmatism](202612/2026-12-21-evolving-a-coding-font-for-astigmatism.md)
  - 作者因垂直散光定制编程字体Astigmo：把视觉模糊建模为评分，用神经网络代理读者、梯度下降生成笔划、外层进化搜索，人只在审美关键处介入。结果个人化，并非通用字体。
  - Tags: #read #agent

- (2026-12-21) [Running an LLM on the Apollo Guidance Computer](202612/2026-12-21-running-an-llm-on-the-apollo-guidance-computer.md)
  - 作者训练81K参数的小型LLM，压缩后运行在阿波罗制导计算机上，通过浏览器模拟对话。生成慢至14秒/token，但确为真LLM，切题率33%优于ELIZA的8%，展现了现代AI与1969年硬件的奇妙碰撞。
  - Tags: #read

- (2026-12-21) [Nano Banana 3 can reliably generate images that are not “AI Slop”](202612/2026-12-21-nano-banana-3-can-reliably-generate-images-that-are-not-%E2%80%9Cai-slop%E2%80%9D.md)
  - 博主实测Google Nano Banana 3，发现复杂提示词遵循、光照与文字渲染有进步；关键是用noslop“AI味清单”加High Thinking约束，把避免AI Slop变成可执行、可验证的规则。
  - Tags: #read

- (2026-12-21) [Introducing global rate limiting](202612/2026-12-21-introducing-global-rate-limiting.md)
  - Cloudflare推出全局速率限制，跨数据中心汇总计数统一执行，避免多节点限速被绕过；采用本地计数、后台异步同步和全局计数器发现，并保留本地回退。现处早期访问，仍需解决高基数、传播延迟与大规模复制。
  - Tags: #read

## Monthly Archive

- [2027-01](202701/monthly-index.md) (2 entries)
- [2026-12](202612/monthly-index.md) (21 entries)
- [2026-11](202611/monthly-index.md) (11 entries)
- [2026-10](202610/monthly-index.md) (11 entries)
- [2026-09](202609/monthly-index.md) (18 entries)
- [2026-08](202608/monthly-index.md) (39 entries)
- [2026-07](202607/monthly-index.md) (30 entries)
- [2026-06](202606/monthly-index.md) (33 entries)
- [2026-05](202605/monthly-index.md) (70 entries)
- [2026-04](202604/monthly-index.md) (57 entries)
- [2026-03](202603/monthly-index.md) (70 entries)
- [2026-02](202602/monthly-index.md) (58 entries)
- [2026-01](202601/monthly-index.md) (67 entries)
- [2025-12](202512/monthly-index.md) (68 entries)
- [2025-11](202511/monthly-index.md) (78 entries)
- [2025-10](202510/monthly-index.md) (67 entries)
- [2025-09](202509/monthly-index.md) (40 entries)
- [2025-08](202508/monthly-index.md) (46 entries)
- [2025-07](202507/monthly-index.md) (77 entries)
- [2025-06](202506/monthly-index.md) (75 entries)
- [2025-05](202505/monthly-index.md) (65 entries)
- [2025-04](202504/monthly-index.md) (61 entries)
- [2025-03](202503/monthly-index.md) (49 entries)
- [2025-02](202502/monthly-index.md) (32 entries)
- [2025-01](202501/monthly-index.md) (41 entries)
- [2024-12](202412/monthly-index.md) (45 entries)
- [2024-11](202411/monthly-index.md) (57 entries)
- [2024-10](202410/monthly-index.md) (34 entries)
- [2024-09](202409/monthly-index.md) (46 entries)
- [2024-08](202408/monthly-index.md) (31 entries)
- [2024-07](202407/monthly-index.md) (12 entries)
