# 拾页 · Codex Session Shelf

**在侧栏里找不到昨晚的对话？** 如果电脑里还留着 Codex 的 JSONL 记录，拾页可以在本机搜索、阅读、摘录并导出其中的文字。免安装，可断网。

[打开免费阅读器](https://nnnaughtydog.github.io/codex-session-shelf/)　·　[在线试用批量归档](https://nnnaughtydog.github.io/codex-session-shelf/#archive-demo)　·　[下载离线版 Shiye.html](https://github.com/NNNaughtyDog/codex-session-shelf/releases/latest/download/Shiye.html)　·　[版本与校验值](https://github.com/NNNaughtyDog/codex-session-shelf/releases)

**[换电脑前，核对 Codex 会话备份 ↗](https://nnnaughtydog.github.io/codex-session-shelf/check/)**　从原电脑和备份盘各选一份会话目录，免费检查漏拷、空文件和内容差异。文件大小相同也会逐字节比对。可下载单个 HTML 离线运行。

**[做一张 Codex 年度回顾海报 ↗](https://nnnaughtydog.github.io/codex-session-shelf/year/)**　免费在本机生成提问热力图，查看活跃天数、最长连续天数，导出 PNG。可切换成月度统计，隐藏具体日期。海报不含对话或项目名。

**[拾页专业版 1.0 · 个人版 49 元买断](https://afdian.com/item/74479708f85411f181b452540083324c)**　未登录时可先在[爱发电「拾页工具」主页](https://afdian.com/a/shiyeTools)查看商品和价格。详情页可能要求登录。只在对应商品页购买，请勿使用「自选金额」付款，普通赞助不会发放激活码。

![在虚构的书店项目里搜索和导出会话](assets/reader.png)

## 第一次使用

1. 用新版桌面 Edge 或 Chrome 打开阅读器，点 **先用示例体验**。可以搜索「读书会」，试试导出和接续摘录。
2. 点 **选择会话文件夹**。用下表找到记录，数据多时先选最近的月份。也可以直接选择单个 JSONL 文件。
3. 输入曾经说过的词或项目名，找到对话。用 **导出 MD** 保存文字，或编辑 **接续摘录** 后粘贴到新会话。

| 系统 | 常用记录 | 已归档 |
| --- | --- | --- |
| Windows | `%USERPROFILE%\.codex\sessions` | `%USERPROFILE%\.codex\archived_sessions` |
| macOS / Linux | `~/.codex/sessions` | `~/.codex/archived_sessions` |

Windows 上按 Win + E，在地址栏粘贴路径。使用自定义 `CODEX_HOME` 时请改为你自己的目录。只选对应子文件夹，**不要选择整个 .codex**。

## 能找到哪些内容

- 文件夹模式只读 `rollout-*.jsonl`。以 `event_msg` 中的用户和助手文字为主，兼容部分旧版 `response_item` 消息。进度可按需显示。
- 已删除、仅存在于云端、未写入日志的内容无法找回。不会把对话写回应用侧栏。日志版本、回退或截断可能导致结果不完整。请保留原文件。
- 导出是文字摘录，不含图片、附件、工具输出和推理内容。接续摘录由原文拼成，不调用模型。使用前请核对上下文。
- 每批最多读取 10,000 个候选文件和约 4,000 万个正文字符。单行超过约 1,600 万字符会跳过。建议按月分批。

## 重装或换机时，怎么核对备份

1. 先自行复制会话文件，等复制完成且记录停止写入。打开[备份核对](https://nnnaughtydog.github.io/codex-session-shelf/check/)，或先用示例看看哪里会报差异。
2. 选择原来的 `sessions` 和备份的 `sessions`，点「开始核对」。如果还有 `archived_sessions`，另核对一次。可选文件管理器能访问的 NAS 目录。
3. 需要定位差异时点「显示相对路径」。改名、移动、仍在记录的会话都可能导致差异。请保留两份副本，用阅读器抽查重要对话。

核对工具只读浏览器交给它的 `rollout-*.jsonl`，不改动文件。它无法判断你是否重复选择了同一个目录。两边一致也不能保证原件完整、索引可用或应用能恢复历史。请勿据此删除原件。

## 隐私

页面没有分析脚本、远程依赖或上传接口。浏览器选择目录时可能使用“上传”字样，表示授权当前页面访问所选文件。可以先下载 HTML，断网后再打开。页面访问、下载和主动打开外部链接会连接对应的网站。

默认尝试遮盖部分邮箱、手机号、令牌、密钥和用户目录。**自动脱敏可能遗漏，请在分享前检查全部内容。** 单条导出可关闭基础脱敏。明文 Markdown 和 ZIP 请自行妥善保管。

<a id="pro"></a>
## 离线版与专业版

**English** · Search and single-chat export are free. [Try the book club search](https://nnnaughtydog.github.io/codex-session-shelf/#english) with five fictional chats. Offline Pro 1.0 adds batch export, custom redaction and encrypted archives for your own files. [Buy a personal license for version 1.0 on Afdian](https://afdian.com/item/74479708f85411f181b452540083324c) for a one-time payment of CNY 49, limited to one per account. You may need to sign in to view the item. The paid order includes an offline activation code in an automatic message. Donations do not activate Pro. The app interface is in Simplified Chinese.

单个 HTML 文件，双击打开。搜索、逐段 Markdown 导出、基础脱敏和接续摘录免费使用，不限次数。

需要整理多段对话时，离线版还提供以下功能。先打开示例，再点 **批量归档** 即可完整试用。

- 将筛选出的多段会话一次导出为带有 `INDEX.md` 目录的 ZIP。
- 按指定文字遮盖客户名、内部代号等，导出前逐段检查。
- 创建一个可独立打开、解锁后可全文搜索的加密 HTML 会话册。密码由用户设置，没有找回功能。请先验证能解锁再妥善备份。

**购买与激活**　个人使用权 49 元一次买断 1.0 版，每个爱发电账号限购 1 份。建议先用自己的文件免费试读，再用下方示例试用批量归档。

1. 登录爱发电，打开[拾页专业版 1.0 商品页](https://afdian.com/item/74479708f85411f181b452540083324c)，核对创作者「拾页工具」、商品名称和 49 元价格。
2. 付款成功后，在爱发电的自动回复中查看并保存个人激活码。请勿公开或转发。
3. 用电脑下载[拾页 1.0 离线版](https://github.com/NNNaughtyDog/codex-session-shelf/releases/download/v1.0.0/Shiye.html)，用新版 Edge 或 Chrome 打开，点「专业版体验」，只粘贴激活码，再点「离线激活」。

激活码仅在本机验证。选择记住时，激活码只保存在当前浏览器。换浏览器或移动文件后可能需要重输。

**[用 5 段虚构对话试一次](https://nnnaughtydog.github.io/codex-session-shelf/#archive-demo)**　无需提供自己的记录。点「检查正文」看“海边书店”是否已隐去，然后导出 ZIP 查看目录，或创建加密会话册。给示例设置单独的测试密码，下载后双击 HTML，解锁并搜索「读书会」。示例可重复使用。

## 问题反馈

请在 [Issues](https://github.com/NNNaughtyDog/codex-session-shelf/issues) 写明系统、浏览器、版本及复现步骤。**请勿上传真实日志、私人对话、激活码、账号信息或未脱敏截图。** 如需示例，请使用虚构内容。

## English

[Check a Codex session backup](https://nnnaughtydog.github.io/codex-session-shelf/check/) compares two folders of `rollout-*.jsonl` files by relative path, size and bytes. It flags missing files, extra files, read errors and empty pairs. Keep the originals and verify important conversations separately. The tool does not copy files or restore the sidebar.

[Codex Year in Review](https://nnnaughtydog.github.io/codex-session-shelf/year/) turns your local session logs into an activity heatmap or monthly chart. Download a PNG with prompt counts, active days and longest streak. The sample uses fictional data. These are local counts, not billing metrics.

Open [Session Shelf](https://nnnaughtydog.github.io/codex-session-shelf/) to search and read locally retained Codex conversations. The interface is in Simplified Chinese. The [standalone HTML file](https://github.com/NNNaughtyDog/codex-session-shelf/releases/latest/download/Shiye.html) works offline. Select the sessions folder, search for a phrase and export one transcript to Markdown for free. Files stay on the device. Review all text before sharing. Missing or cloud-only files cannot be recovered.

独立开发的第三方工具，与 OpenAI 无隶属关系。免费阅读器源文件见 [docs/index.html](docs/index.html)。允许个人在自己的设备上下载使用。
