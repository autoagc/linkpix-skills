# 视频转图文标准实操配方（两步串联 + 渠道精修 + 配套封面图）

## 配方一：从短视频链接到图文正文（标准两步串联）

### 阶段一：解析视频链接获取 `inspireTaskId` 与 `playVideo`

创建 UTF-8 文件 `@inspire.json`：

```json
{
  "resourceUrl": "https://v.douyin.com/xxxxxxxx/"
}
```

```bash
# 提交视频解析
qhkit video-inspire generate @inspire.json --out inspire_submit.json

# 间隔 10–20 秒轮询至 stage:"done"，记录返回的 inspireTaskId 与 playVideo
qhkit video-inspire status '{"inspireTaskId":276}' --out inspire_done.json
```

### 阶段二：提交云端视频转图文并取回 `imageText`

将阶段一返回的 `inspireTaskId`（填入 `id`）与 `playVideo` 写入 `@v2t.json`（若是手动上传入口则填 `inspireVideoUrl` 与 `"entry": "upload"`，或直接填 `"fileUrl"`）：

```json
{
  "id": 276,
  "playVideo": "https://example.com/parsed-video.mp4"
}
```

```bash
# 提交图文生成任务（异步返回 stage:"pending"）
qhkit video-to-text generate @v2t.json --out v2t_submit.json

# 间隔 10–20 秒轮询至 stage:"done"，拿到完整 imageText 正文
qhkit video-to-text status '{"id":276}' --out v2t_done.json
```

## 配方二：三大目标渠道二次精修模板

取回 `imageText` 后，根据用户发布场景整理交付：

1. **公众号深度长文版**
   - 3 个高打开率标题备选（痛点型 / 结论型 / 故事型）；
   - 导语（50–80 字场景切入）→ 3–4 个带金句小标题的正文模块 → 结尾总结与互动提问；
   - 在每段核心转折处标注 `[建议配图：画面说明]`。
2. **社媒种草图文笔记版**
   - 封面大字建议（≤ 10 字强冲击）+ 3 个短标题；
   - 首段 3 行抛出结果/痛点 → 分点式干货/实测体验（短句+清晰分段）→ 文末总结与 5–8 个精准话题标签。
3. **电商详情页 / 卖点种草文案版**
   - 提炼核心卖点矩阵（痛点场景 → 解决方案 → 实测证据 → 适用人群）与高频 QA 问答，方便直接贴进商品详情页。

## 配方三（可选）：顺手用 `专图模型3` 一键补齐图文封面图

当用户需要给文章补封面或正文配图时，默认用单张（`imageCount: 1`）先出首图并强制先跑 `estimate` 报价确认：

```json
{
  "modelLabel": "专图模型3",
  "prompt": "极简杂志风种草图文封面，清晨阳光洒在浅木色桌面的陶瓷杯与手账本上，顶部留白排布清晰中文主标题「一招搞定效率翻倍」，干净通透商业摄影质感，无多余水印",
  "sizePreset": "3:4",
  "quality": "2K",
  "imageCount": 1
}
```

```bash
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit image estimate @cover.json
# 征得用户明确同意后再生成
qhkit image generate @cover.json --out cover_done.json
```

## 质量自检清单

- [ ] `video-to-text generate` 严格复用了 `video-inspire status` 返回的 `inspireTaskId`（`id`）与 `playVideo`/`inspireVideoUrl`；
- [ ] 两阶段轮询均遵守 10–20 秒节奏，未在 `processing` 时重复提交；
- [ ] 未对未解析的视频编造事实或口播内容；
- [ ] 可选配图严格先 `estimate` 报价确认再出图，且原样透传 `balanceNotice`（如有）。
