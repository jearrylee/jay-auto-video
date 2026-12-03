# 坑清单（JAY-自动剪视频 1.0）

> 每条都是真实踩过的。开工前扫一遍，按"症状 → 做法"直接跳到对应处理。

## 画面 / 人物
- **人物重复播放**：旧合成用 `k = int(t*FPS) % n` 循环短片，导致同一动作反复。→ 改按句长等比铺满，末帧停住 `k = min(n-1, int(t/slot*n))`。
- **口型对不上这句台词**：用别的句子的嘴型去凑。→ 一句一生成：该句真实 wav 作音频驱动，m2v 模式，别复用一个片段。
- **面部被破坏**：Wav2Lip 逐帧换嘴会糊脸、改五官。→ 彻底弃用，走"绿幕 + 音频驱动生成"。用户对半张脸变形零容忍。
- **抠不干净 / 出绿边**：chromakey 的 similarity 太低或缺 despill。→ 按实际绿幕色值调 `chromakey=0x00b140:0.18:0.06`，出边就降 similarity 并加 despill。
- **人像抠像 API 不产 alpha**：mediakit `matte-portrait-video` 返回 h264 yuv420p 带原背景，白折腾。→ 只用绿幕方案。
- **生成片段里自己烧中文字幕**：Seedance m2v 的 prompt 没写禁止文字。→ prompt 必须显式"画面中不要出现任何文字、字幕、水印、logo"。
- **封面把占位符当文字烧进去**：i2i prompt 里写了「严究 (REF1)」。→ prompt 里绝不写任何占位符，人物只用「左：某某」这种自然描述。
- **竖排标题拆字错乱**：竖排大字被模型按单字重排。→ 改横排两行大字，或加重"文字整体完整、不拆字"。

## 声音
- **BGM 盖住人声**：旧版 0.34 仍嫌弱/嫌强反复调。→ 定口径：旁白 200%、BGM 40%、音效 60%，`amix normalize=0`，交付前听 3 处高能段落。
- **版权风险**：榜单热歌不能上。→ 用即梦 SeedMusic 生成无人声纯音乐，或买好商用曲。
- **结尾莫名淡出**：`mix` 里 afade out 和 BGM 尾部 afade 都会让尾段掉响度。→ 两处都删；验收时看尾段响度不得比中段低 6dB。
- **f5-tts 报找不到模块**：系统 python3 没有 f5_tts_mlx。→ 固定 `~/f5env/bin/python`。
- **改词后音色变了**：只改了字幕没重录。→ 同音色重录该句（时长会变，SENT 的 slot 同步改）。

## 工程 / 脚本
- **sed 静默失配**：替换 `"volume=0.34[b]"` 带前导引号匹配不到，文件没改还以为改了。→ 匹配不带引号的片段，改完 grep 复查。
- **只重混画面重渲一次**：改音量却重跑渲染。→ 音量问题只重跑 `assemble8` 的 mix + 合片。
- **首帧大标题盖字幕**：title_overlay 压字。→ 首帧直接 `return img`。
- **剪映草稿打不开（首页草稿数 0 / `project_open_timeout`）**：`pyJianYingDraft` 写的老格式（`draft_content.json` + 明文 meta）在剪映 11.9.7 不被识别。→ 别修文件，改用 MCP `create_project` 原生建工程；封面用「封面设计」里的本地上传。
- **MCP 切换草稿超时后重试报 `source_changed`**：用旧 `switchFromProjectId` 重试。→ 重新发起 `open_project` 拿新回执，别复用旧 token。
- **`get_task` 传 `waitSeconds` 报 Invalid scene arguments**：editor 场景不支持该参数。→ 只传 `kind/taskId/cursor`，用 `Wait` 控节奏。

## 交付
- **封面在对话里不显示**：用裸 Markdown / 自造标签。→ 本地图先 `FileBatchUpload` 拿 CDN URL，再走 `<RichMediaCard>{"refs":[...]}`；PNG/JPG 各传一份。
- **交付物散在临时目录**：成品留在 `/tmp`。→ 一律落 `output/`，命名带 EP 号与版本。
- **分轨工程只有一条成片轨**：拿成片糊弄"分轨"。→ 五类轨必须齐全；做不到就明说缺口，不要当成已完成交付。
