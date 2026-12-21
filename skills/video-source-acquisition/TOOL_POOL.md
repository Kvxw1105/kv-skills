# 在线跳板工具池（TOOL POOL）

2026-11-09 由 Kv 拍板建立：把免费在线工具站纳入 video-source-acquisition 的路线池，与本地管线（PeanutDL 下载 + faster-whisper large-v3-turbo 本地转写）互为备份。原则：能免费用就免费用；每家都标验证状态，失效一家切下一家；本文件只记实测结论，不记宣传话术。

实测基准视频：可柿ks《挑战一天背完22万字，超高校级的背书指南》BV1Ntxr6xEA7（7:59，无 UP 主上传的 CC 字幕，有 B 站平台 AI 字幕）。

## 按活分工（调度顺序）

- **B 站字幕/全文（快）**：Kedou 预览取全文 → 本地落盘；Kedou 失效时走本地下载+turbo，或 BibiGPT（待确认）。
- **B 站字幕（精，入库级）**：本地 turbo 转写仍是精度上限，跳板站的 AI 字幕只作快速稿。
- **B 站视频文件下载**：PeanutDL（技能主线，已验）→ BiliVideoDownloader（免登录 ≤720p 备线）。
- **多平台转写/总结（B 站/抖音/YouTube/小红书等）**：BibiGPT（待注册确认）→ 本地管线逐平台处理。
- **小红书视频文件下载**：KuKuTool（已验；2026-12-07 注记：偶发置灰拦截、重试可成）与家宽 Camoufox 登录态（kkvv）提取官方 CDN（2026-12-07 实测 8 条成功）两路并行 → LiteMV（待验，2026-12-01 首测解析返回空、未拿到文件）。

## 池内成员

### Kedou — B 站 AI 字幕提取
- 入口：https://www.kedou.life/caption/subtitle/bilibili
- 成本：免注册、免登录、免费，未见次数限制提示。
- 实测：粘贴 BV 链接数秒返回 8 条轨（中文 AI 字幕 + 7 条机翻轨）；中文轨 248 条至 7:58，与时长吻合；质量为 ASR 级（千问→千万、22万字→22万次），约等于本地 small 模型。
- 用法要点：靠「查看」预览读全文（248 条连续完整，可全选复制），由 Muse 自行落盘成.srt；其「下载」按钮是 JS/Blob 触发，在本浏览器环境两次均未落盘，**不要依赖它的下载按钮**。
- 已知瑕疵（源字幕自带）：第 37/38 条间约 12 秒空白；第 12 条时间戳起止倒置。

### BiliVideoDownloader — B 站下载备线
- 入口：https://bilivideodownloader.com/
- 成本：免费、免账号，文件直连 B 站 CDN；页面干净无广告弹窗。
- 实测：解析数秒成功；可下合并 MP4 最高 720p（另有 480p/360p）、弹幕 ASS/XML、原始封面 JPG。
- 边界：只认 UP 主上传的官方 CC 字幕（本基准视频无 CC，故无字幕可下；B 站 AI 字幕它掏不到，与 Kedou 分工不同）；无独立音频流时只能下混流 MP4；1080p 以上需 B 站登录（平台限制）。

### BibiGPT — 多平台转写+总结
- 入口：https://bibigpt.co（国际站）/ https://bibigpt.cn（国内站，Bibi 记笔记）。
- 宣传口径（未实测证实）：30+ 平台；有字幕提字幕、无字幕云端 ASR；导出 SRT/TXT/VTT/Markdown + AI 摘要/章节；国际站免费档免注册 3 次/天；官方提供 MCP（bibigpt.co/api/mcp）、OpenAPI 与 Agent Skill（JimmyLv/bibigpt-skill）。v1 开源（JimmyLv/BibiGPT-v1：提字幕→GPT 总结，Redis 缓存/限流），现行 SaaS 核心闭源。
- 实测（2026-11-09，国内站）：免登录粘贴链接直接报「获取视频信息失败」，提示登录后才能总结，未产出任何转写/摘要——**国际站宣传的免注册免费档在国内站不成立**。
- 注册状态：2026-11-09 已用专用 Google 账号 stenbacklanzo536@gmail.com 走完浏览器侧 Google 登录，但任务被 Kv 停止，**账号是否创建成功、120 分钟新注册额度是否到账均未确认**。下次要用先开站确认登录状态，不要假设已注册。
- 追加实测（2026-11-18，国际站 + 小红书链接）：免登录粘贴 xhslink 短链点「免费总结」，跳转后被登录拦截（「登录后开始总结 · 新注册送 120 分钟」），同时右下角报「获取视频信息失败」，未产出任何字幕/逐字稿/摘要。结论：国际站对小红书的免登录路也不成立，与国内站口径一致；要用 BibiGPT 必须先解决登录（待主人拍板），不作为小红书默认跳板。

### KuKuTool — 小红书视频解析下载
- 入口：https://dy.kukutool.com/xiaohongshu
- 成本：免费、免登录（旧口径大体仍成立）。**状态不稳定注记（2026-12-07）**：同一天内出现过按钮置灰、疑似登录/积分墙的拦截状态，也出现过未登录一次解析成功并下到超高清母版（1080×1440、115.433 秒、16.9MB，ffprobe + 全解码校验通过）——属偶发拦截，遇拦截先停手、稍后重试可成，不要一见置灰就判它收费。
- **小红书取片并行正路（2026-12-07 Ringhere 研究实测）**：家宽 Camoufox 小红书登录态档案（kkvv）打开作品页、提取官方 CDN 直链下载，8 条本体全部成功并通过 ffprobe + 完整解码校验。脚本留档在 ~/workspace/research_notes/ringhere-vibe-20261207/xhs_camoufox*.py。
- 实测（2026-11-18，主人明确授权后单条测试）：一滴幽灵《10天1本提取背书法》（xhslink 短链）走网页可见表单粘贴、点一次解析即成功，无验证码/限频/报错；给出两个档：正常 59.1MB、超高清 347.9MB，另有封面图 1 张。超高清 MP4 已下载并本地校验：364,759,144 字节、1104×1920 HEVC、5:18.65、完整解码退出码 0、SHA-256 a323da0c…1d2e5。
- 边界：其条款写明禁止批量或自动化使用——本池口径（主人 2026-11-18 定）：只许单条、低频、走可见表单，不调其接口/API、不导 cookie、不批量轰；站点当场拦截/弹验证/限频即停。批量清单是否适用另行评估，不默认放行。

### LiteMV — 多平台视频解析（待验，首测未过）
- 入口：https://litemv.com/zh/
- 来源：2026-12-01 主人提供，点名与 KuKuTool 同属跳板池候选。
- 首测（2026-12-01）：平台列表声称支持小红书、解析前无登录墙；粘贴《抛砖引玉》xhslink 链接解析约 30 秒返回「解析失败/解析结果为空」，无可下载文件，按约定未重试。结论：暂不能升已验、不作 KuKuTool 备线；维持待验，日后若再测先换一条链接复证。

## 已淘汰

### GetSubs.cc — B 站字幕
- 自称支持 B 站、免费不限次；实测 bilibili.com 与 bilibili.tv 两种链接共 3 次提交均被判「无效链接/不支持」；中途还有 Cloudflare Turnstile 人机验证（旧环境 4 次失败）。结论：名不副实，不进池，不再重试。

## 未实测备选（仅查证存在，主力集体失效时再逐个验）
- DownSub（downsub.com）：多平台字幕下载，老牌；只认平台已有字幕。
- Raptor Downloader（raptordownloader.com）：33+ 站点，视频/音频/字幕/转写一体，自称免费无付费层。
- xMediaFetchBot（xmediafetchbot.win）：X/YouTube/TikTok/B 站下载，服务器合并音视频，自称 20 次/小时。
- SubEasy（subeasy.ai）：上传转写为主，每天 3 个免费。
- UniScribe（uniscribe.co）：链接转文字，偏 YouTube/TikTok 等海外平台。
- Bibz（bibz.me）：B 站字幕提取，但需扫码登录 B 站账号——涉及账号授权，默认不用，除非 Kv 另行批准。

### 快手移动端分享 SSR（2026-12-11 实测，谐音记单词 ksxyjdc111）
- 路线：分享短链 v.kuaishou.com 经住宅出口 10808 跟随到 c.kuaishou.com/fw/user/<kwaiId>（带 shareToken），SSR 的 window.INIT_STATE 含主页最新 15 条 feeds（photoId/时长/点赞/播放）与 ownerCount 总作品数；单条 c.kuaishou.com/fw/photo/<photoId> SSR 含 manifest/mainMvUrls 直链，720×720 可直下。
- 边界：游客上限 15 条，pcursor=no_more；feed/profile 接口（含签名、美/日/韩出口）一律 antispam 验证码；云端浏览器桌面端跳 live 页「没有作品」登录墙；无 shareToken 的主页 SSR 不给 feeds。翻页需登录态或 App 侧分享更多链接。
- 坑：个别文件会截断在整 2MiB，下载后必须完整解码校验，截断重下即好。

### 抖音长文无链接口令（2026-12-21 实测）
- 形态：`1- r@E.HI :1pm 09/28 【《人选天选论》第六章 天权的裂痕】长按复制打开抖音，即可阅读文章 ŠŠ8xQnnVzCFWoc9^^`——无 v.douyin.com 短链，只有 App 剪贴板识别的编码串，公开解析站/开源项目（DYParse、link-distill、galaxy-downloader 等宣称支持「分享口令」）实际都是提取口令内嵌的短链，对无链接口令无效。
- 可行路线按顺序：① 标题全网搜索找镜像/作者站（本例搜到 time.actor、selfandtao.com、insseek.com 三处全文镜像，作者姜蓝自建站）；② 手机本地 Agent（Mika）把口令写进剪贴板→打开抖音自动跳转文章→在 App 内分享复制出带链接口令或逐屏截图 OCR；③ 按作者名+标题在抖音内搜索定位作品再分享出链接。
