# Bookmark Summary 
读取 bookmark-collection 中的书签，使用 jina reader 获取文本内容，然后使用 LLM 总结文本。详细实现请参见 process_changes.py。需要和 bookmark-collection 中的 Github Action 一起使用。

## Latest 10 Summaries

- (2026-12-12) [为什么复杂场景最终还是会长出多个常驻 Agent](202612/2026-12-12-%E4%B8%BA%E4%BB%80%E4%B9%88%E5%A4%8D%E6%9D%82%E5%9C%BA%E6%99%AF%E6%9C%80%E7%BB%88%E8%BF%98%E6%98%AF%E4%BC%9A%E9%95%BF%E5%87%BA%E5%A4%9A%E4%B8%AA%E5%B8%B8%E9%A9%BB-agent.md)
  - 文章认为，真实复杂场景规模化后，单一入口+临时Session+共享Skills有结构瓶颈，会自底向上长出多个常驻Agent；应常驻关键位、Subagent承接波动任务，避免机械套组织图或硬造单一总控。
  - Tags: #read #agent

- (2026-12-11) [Software factories should have a low output volume](202612/2026-12-11-software-factories-should-have-a-low-output-volume.md)
  - 文章认为，软件工厂不应追求海量代码，而应产出少量、精准、高质量的代码变更；AI的价值是更谨慎地写出正确代码，真正瓶颈是品味、设计与工程判断，而非代码产量。
  - Tags: #read

- (2026-12-11) [我将靠这个小便池设计冲击诺贝尔奖](202612/2026-12-11-%E6%88%91%E5%B0%86%E9%9D%A0%E8%BF%99%E4%B8%AA%E5%B0%8F%E4%BE%BF%E6%B1%A0%E8%AE%BE%E8%AE%A1%E5%86%B2%E5%87%BB%E8%AF%BA%E8%B4%9D%E5%B0%94%E5%A5%96.md)
  - 文章指原“不飞溅小便池”受全局镜像对称限制，中央必现高入射角或尖点；作者用局部对称破坏和统一实解析曲面改进，将高入射区藏入射流阴影，仿真称飞溅大降且可制造，但效果仍需实验与同行评审验证。
  - Tags: #read

- (2026-12-10) [一支学生团队是如何进行技术选型与产品设计的？ —— 福 uu 重构历程回顾 - 宝硕博客](202612/2026-12-10-%E4%B8%80%E6%94%AF%E5%AD%A6%E7%94%9F%E5%9B%A2%E9%98%9F%E6%98%AF%E5%A6%82%E4%BD%95%E8%BF%9B%E8%A1%8C%E6%8A%80%E6%9C%AF%E9%80%89%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E8%AE%BE%E8%AE%A1%E7%9A%84%EF%BC%9F-%E2%80%94%E2%80%94-%E7%A6%8F-uu-%E9%87%8D%E6%9E%84%E5%8E%86%E7%A8%8B%E5%9B%9E%E9%A1%BE---%E5%AE%9D%E7%A1%95%E5%8D%9A%E5%AE%A2.md)
  - 文章讲述学生团队在人力有限、成员更替下重构福uu，强调技术选型和产品决策应服从可维护、可交接：选型看团队结构，迁移看数据性质，产品看真实场景，AI审慎，并记录决策过程让后来者接得住。
  - Tags: #read

- (2026-12-07) [LLM UI Smells](202612/2026-12-07-llm-ui-smells.md)
  - 文章借电影“有动机的镜头运动”批评AI生成UI的装饰性噪音，分析其成因，列举八类坏味道，主张每个视觉元素都应服务用户任务，删除纯炫技设计。
  - Tags: #guide

- (2026-12-01) [我尝试用FPGA重新造了一整台红白机](202612/2026-12-01-%E6%88%91%E5%B0%9D%E8%AF%95%E7%94%A8fpga%E9%87%8D%E6%96%B0%E9%80%A0%E4%BA%86%E4%B8%80%E6%95%B4%E5%8F%B0%E7%BA%A2%E7%99%BD%E6%9C%BA.md)
  - 作者用 Chisel 在 FPGA 上追求 1:1 实现 NES，AI 助力通过测试却综合爆资源；重构化解 Block RAM、APU、PPU 瓶颈，并尝试 Verilator 软件模拟。最终反思：AI 擅长纯逻辑，但硬件设计须迁就原语，软硬件路径终会分道扬镳。
  - Tags: #read

- (2026-11-27) [The Math Behind Counter-Strike Surfing](202611/2026-11-27-the-math-behind-counter-strike-surfing.md)
  - 文章解释 CS surf 的重力、空中横移加速与斜面物理，追溯 Quake 的 strafe jump bug，并介绍作者用束搜索训练 surf bot，以 19.47 秒接近世界纪录。
  - Tags: #read

- (2026-11-23) [When in doubt, flail about](202611/2026-11-23-when-in-doubt%2C-flail-about.md)
  - 信息不足、目标不清时，主动“乱试”比谨慎等待更有效：多尝试、细看反馈、无情放弃无效方案；产品、工程、组织问题皆适用，内心不适是正常信号。
  - Tags: #read

- (2026-11-18) [Java4Shell: Write once, RCE everywhere](202611/2026-11-18-java4shell-write-once%2C-rce-everywhere.md)
  - 文章披露 Java4Shell：HotSpot x86-64 Base64 intrinsic 因 padding 掩码错误造成固定字节堆越界写，可升级为堆泄漏、任意写和 RCE；影响多版本 JDK，但利用依赖堆布局、时序和定制链，建议升级或禁用该 intrinsic。
  - Tags: #read #security

- (2026-11-18) [Running the full server-side Datasette Python app in the browser with service workers and Pyodide](202611/2026-11-18-running-the-full-server-side-datasette-python-app-in-the-browser-with-service-workers-and-pyodide.md)
  - 文章讲 Datasette Lite 用 Service Worker 重写，可在浏览器运行完整 Datasette，支持指定版本、插件和 SQLite，便于演示和复现 bug，并展望 Python 应用的 WebAssembly 预览。
  - Tags: #read

## Monthly Archive

- [2026-12](202612/monthly-index.md) (6 entries)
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
