# Bookmark Summary 
读取 bookmark-collection 中的书签，使用 jina reader 获取文本内容，然后使用 LLM 总结文本。详细实现请参见 process_changes.py。需要和 bookmark-collection 中的 Github Action 一起使用。

## Latest 10 Summaries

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

- (2026-11-18) [External sandboxes for coding agents](202611/2026-11-18-external-sandboxes-for-coding-agents.md)
  - 文章介绍“外部沙箱”：代理留在主机，命令和文件操作转入独立Linux沙箱，仅见挂载目录、默认断网，经白名单代理联网并可替换凭证；给出三种原型和Claude Code、Codex、Pi接入，强调尚属实验。
  - Tags: #read #agent

- (2026-11-17) [直播观察（二）：怎么把真人的注意力做成大生意](202611/2026-11-17-%E7%9B%B4%E6%92%AD%E8%A7%82%E5%AF%9F%EF%BC%88%E4%BA%8C%EF%BC%89%EF%BC%9A%E6%80%8E%E4%B9%88%E6%8A%8A%E7%9C%9F%E4%BA%BA%E7%9A%84%E6%B3%A8%E6%84%8F%E5%8A%9B%E5%81%9A%E6%88%90%E5%A4%A7%E7%94%9F%E6%84%8F.md)
  - 未获取到文章正文：解析  失败，返回数据为空，无法总结；请提供正文或可访问链接。
  - Tags: #read

- (2026-11-17) [直播观察（一）：平台怎么把打赏做成大生意](202611/2026-11-17-%E7%9B%B4%E6%92%AD%E8%A7%82%E5%AF%9F%EF%BC%88%E4%B8%80%EF%BC%89%EF%BC%9A%E5%B9%B3%E5%8F%B0%E6%80%8E%E4%B9%88%E6%8A%8A%E6%89%93%E8%B5%8F%E5%81%9A%E6%88%90%E5%A4%A7%E7%94%9F%E6%84%8F.md)
  - 该信息说明抓取失败：系统误将文件名当作域名解析，未获取文章正文；可能因链接不完整、失效、需登录或被反爬拦截。需提供完整URL或粘贴正文后再总结。
  - Tags: #read

## Monthly Archive

- [2026-12](202612/monthly-index.md) (3 entries)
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
