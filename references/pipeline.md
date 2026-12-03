# 流水线操作细节（JAY-自动剪视频 1.0）

> 本文件是 SKILL.md 的执行层补充。只在真正动手时读，按需跳节。

## 目录约定
- 每轮迭代独立建 `_vN/`，脚本互相 import；`output/` 只放交付物。
- 中间产物全进 `build/`：`seg/`（每句画面）、`sub/`（字幕 PNG）、`an/`（配音拼接）、`concat.txt`、`timeline.json`。

---

## 1. 抖音素材（真人 IP 的原片）

**唯一可行路径**（其余全部失败过，见 pitfalls）：
1. 用豆包内置浏览器打开目标视频页（`https://www.douyin.com/video/<aweme_id>`）。
2. `tab.getNetworkRequests('douyinvod')` 抓带签名的 mp4 直链。
3. `curl` 带 UA + Referer 下载分片，`ffmpeg -f concat` 合并。
4. `ffprobe` 记录时长与分辨率，按句取 `-ss/-t` 切片段。

要点：直链过期快，抓到后立刻下载；下载走 curl 而不是 tab.download（大文件会断）。

---

## 2. 配音（f5-tts，音色锁定）

```bash
~/f5env/bin/python -m f5_tts.infer ...   # 必须用这个 venv，系统 python3 没有 f5_tts_mlx
```
- 一条片只用一份参考音色样本（建议 8–12s 干净人声）。
- 改词只重录改动的那句，文件名沿用 `sXXX.wav`，其余不动。
- 录完 `ffprobe` 记时长，塞回 SENT 的 `voice` 字段；slot 必须 ≥ voice 时长。

---

## 3. 讲解员视频（即梦 Seedance 2.5 m2v）

用 dreamina-canvas CLI，复用已有画布（新建画布会报 code 30001）：

1. `resource upload` 上传：绿幕首帧、绿幕尾帧、该句配音 wav。
2. `node create video`，模式 m2v（图 + 音频驱动）。
3. prompt 定式：
   ```
   同一个人物（保持脸型、发型、眼镜、西装领带完全一致），腰部以上构图，
   面对镜头讲解，自然手势，口型严格跟随音频，纯绿幕背景，
   画面中不要出现任何文字、字幕、水印、logo。
   ```
4. `node run` → 若被积分闸门拦，先 `node confirm` 取 credit-token，再带原 submit-id 续跑。
5. `operation wait` 到完成 → `resource download` 拉回 `p9/sXXX.mp4`。
6. 抽 2 帧核对：脸对不对、有没有烧字、有没有多余元素。

---

## 4. 抠像与合成（ffmpeg）

```bash
# 绿幕转 RGBA 序列（先抽帧，再逐帧 chromakey）
ffmpeg -i p9/sXXX.mp4 -vf "chromakey=0x00b140:0.18:0.06,format=rgba" alpha_seq/sXXX/%05d.png
```
- 参数按绿幕实际色值微调；出绿边就降 similarity、加 `despill`。
- 合成版式（presenter9.py）：`TARGET_H=900`、`MARGIN_R=96`、`BOTTOM=1016`，等比缩放不拉伸。
- 时间铺满：`k = min(n-1, int(t/slot*n))`（末帧停住），**禁止 `int(t*FPS)%n` 循环**。

---

## 5. 分镜渲染（render8.py）

- `W,H,FPS = 1920,1080,24`；`BW,BH = 2304,1296`（1.2 倍底图）。
- 每段：
  ```bash
  ffmpeg -i src -vf "fps=24,scale=2304:1296:force_original_aspect_ratio=increase,crop=2304:1296,<GRADE>,trim=duration=<slot+0.25>,setpts=PTS-STARTPTS,format=yuv420p" -an ...
  ```
- GRADE：
  ```
  eq=contrast=1.12:brightness=-0.008:saturation=0.96:gamma=0.985,
  colorbalance=rs=0.010:gs=-0.004:bs=-0.022,
  unsharp=5:5:0.55:5:5:0.0,
  vignette=PI/4.9
  ```
- 讲解员入场条件：`kind == "cardp" or i == 52`（图表页 + 结尾 CTA 都上人）。
- 字幕：PIL 47pt 粗体，居中，`wrap(...,1450)`，最多 3 行（超出取前两行 + 合并剩余），画布底部 250px。
- 首帧 `title_overlay` 直接 `return img`（不做大标题动效）。

---

## 6. 混音与出片（assemble8.py）

```bash
# 1) 画面：按 slot 逐段 trim 后 concat
ffmpeg -f concat -safe 0 -i concat.txt -c copy build/vN_picture.mp4

# 2) 旁白：逐句 aresample 44100 → 拼 gap（anullsrc）→ concat
# 3) BGM：循环 acrossfade=d=1.2 → loudnorm=I=-26:TP=-6:LRA=11
# 4) 音效：段落起点 whoosh（本地合成，无版权）
# 5) 混音
ffmpeg -i voice.wav -i bgm.wav -i sfx.wav -filter_complex \
 "[0:a]volume=2.0,acompressor=threshold=0.20:ratio=2.2:attack=10:release=160:makeup=1.3,alimiter=limit=0.94[a];\
  [1:a]volume=0.40[b];[2:a]volume=0.60[c];\
  [a][b][c]amix=inputs=3:duration=first:dropout_transition=3:normalize=0[m]" \
 -map "[m]" -c:a aac -b:a 192k build/mix_vN.m4a

# 6) 合片
ffmpeg -i picture.mp4 -i mix.m4a -c:v copy -c:a copy -shortest output/xxx_成片_16x9.mp4
```
- **不要写 afade out**：视频尾、BGM 尾都不许淡出。
- 改音量只重混 `mix`，别重渲画面（省一小时）。

---

## 7. 封面（秋知 2046 风格）

流程：
1. 参考帧准备：主角绿幕/棚拍正面帧 + 另一个真人正面帧。
2. 即梦 i2i 生成，prompt 定式：
   ```
   竖版 3:4 知识类短视频封面，秋知2046 风格：背景紫红霓虹城市光带，
   主体两人（左：<人物A>，右：<人物B>），左人手指镜头。
   顶部两行超大字标题「<主标题>」「<副标题>」，红白割裂粗黑描边，夸张到溢出感。
   右侧 4 个话题标签。不要出现英文占位符、不要出现 (REF1) 之类字样、不要水印。
   ```
3. 6 款版式一次性出（放大镜 / 红斜切指尖 / 条漫分格 / 杂志取景框 / 霓虹故障风 / 满版压字），各 1728×2304，另拼一张六合一预览。
4. 选定款延展 16:9：i2i 局部延展 prompt = "保持人物比例、位置、表情、文字排版完全不变，只在左右用同样的霓虹光带与夜景光斑补全背景，不要新增文字"。出图后 `crop=2040:1147:0:0,scale=1920:1080` 落到 1920×1080。
5. 抽图核对：文字有没有被烧坏、竖排拆字有没有错、有没有出现占位符。

---

## 8. 剪映工程（剪映 11.9.7 实测口径）

**现状**：11.9.7 的草稿是加密的（`draft_info.json` / `draft_meta_info.json` 都是密文），`pyJianYingDraft 0.3.1` 写的是 6.x 老格式（`draft_content.json`），首页列表不显示、MCP 打不开（`project_open_timeout`）。别再试这条路。

**可用路径（二选一）**：

A. 原生工程（快，能改画面不能逐轨拆）
1. 剪映 MCP `create_project({kind:"editor", name})` 生成原生草稿。
2. `open_project` 确认 `ready=true`。
3. `open_and_submit_task` 附成片 MP4（`attachments:[{path}]`），prompt 明确"原样入轨、不裁剪不加字幕不改音量不导出"。
4. `get_task` 轮询到 `completed` → 调 `previewAction` 发预览卡。
5. 封面：剪映时间线左侧「封面」图标 → 封面设计 → 右下「+」本地上传 → 选 16:9 图 → 「设为封面」；重开弹窗复核已生效。

B. 真分轨（要能逐轨改时）
- 一次最多 10 个附件，按批串行：成片/主画面 → 旁白 52 段 → 字幕（用 SRT 交给 Agent 建字幕轨）→ BGM → 音效。
- 每批同一 project + 同一 `hostConversationId` 提交，逐批核对轨道数，别一次性塞满。
- 轨道命名固定：`画面·成片` / `字幕` / `旁白` / `BGM` / `音效`，方便用户二次改。

**封面旁证**：设完封面后 `draft_cover.jpg` 落在草稿目录，1920×1080，重开弹窗可见即视为生效。
