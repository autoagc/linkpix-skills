# 爆款视频拆解与视频拉片标准实操配方

## 配方一：输入爆款链接 → 云端拉片拆解（提取逐镜脚本与口播）

先将提取出的纯净 `http(s)` 视频链接写入 UTF-8 文件 `@inspire.json`：

```json
{
  "resourceUrl": "https://v.douyin.com/xxxxxxxx/"
}
```

```bash
# Step 1：提交链接入分析队列，拿到 inspireTaskId
qhkit video-inspire generate @inspire.json --out submit.json

# Step 2：间隔 10–20 秒轮询状态，直到返回 stage:"done" 与 videoScript
qhkit video-inspire status '{"inspireTaskId":276}' --out result.json
```

**成功返回关键字段说明**：
- `inspireTaskId`：本条灵感拉片记录 ID（可继续传递给 `qhkit video-to-text` 转图文）；
- `title`：原视频标题；
- `videoScript`：云端多模态拉片 + ASR 还原的完整逐镜脚本与口播内容；
- `playVideo` / `inspireVideoUrl`：解析后的视频播放地址（用于后续转图文或参考复刻）。

## 配方二：高转化结构化拉片交付模板

拿到 `videoScript` 后，按以下三段结构交付给用户，显著提升可读性与可直接复用度：

1. **爆款基因总览（3 句话看透为什么火）**
   - **黄金前 3 秒钩子类型**：视觉反差 / 痛点直击 / 结果前置 / 悬念提问；
   - **核心转化公式**：例如 `痛点场景（0-3s）→ 对比实测（3-9s）→ 卖点特写（9-15s）→ 利益收口（15-20s）`；
   - **节奏特征**：平均切镜秒数、口播密度、BGM/情绪转折点。
2. **逐镜拉片拆解表**

| 镜号 | 时间段 | 景别与运镜 | 画面主体与动作细节 | 精确口播 / 画面字幕 | 镜头作用 |
|---:|---|---|---|---|---|
| 1 | 0-3s | 特写推进 | … | … | 视觉停顿钩子 |
| 2 | 3-7s | 中景固定 | … | … | 痛点代入 |

3. **下一步可执行动作（让用户二选一直接落地）**
   - **选项 A（换品改写脚本）**：告诉产品名称、核心卖点与目标客群，直接套用同款爆点结构重写 1:1 复刻分镜；
   - **选项 B（直接 AI 复刻成片或转图文）**：调用 `qhkit video`（如 `MiniMax H3` / `Seedance2.5` / `HappyWan`）生成新视频，或直接调用 `qhkit video-to-text` 一键转种草/公众号图文。

## 配方三：拉片完成后无缝衔接视频复刻成片

```bash
# Step 1：查询实时在架视频模型与当前限时优惠（以实时返回为准）
qhkit video options '{"queryParams":["modelLabel","models"]}'
qhkit promo models '{"category":"video"}'

# Step 2：将换品后的分镜提示词写入 @remake.json 并先跑同参数估价
qhkit video estimate @remake.json

# Step 3：向用户展示预计扣分并征得明确同意后提交生成，再按 30–60 秒轮询 status
qhkit video generate @remake.json --out video_submit.json
qhkit video status '{"videoTaskId":"<提交返回的ID>"}' --out video_done.json
```

## 质量自检清单

- [ ] 若用户输入的是带汉字口令的分享文本，已先提取干净的 `http(s)://` URL 再传 `resourceUrl`；
- [ ] `video-inspire` 轮询期间未在 `processing` 状态重复新建任务；
- [ ] 未对未解析的视频编造画面镜头或逐字稿；
- [ ] 后续衔接 `video generate` 或 `image generate` 前均严格完成了 `estimate` 报价与用户确认，并透传 `balanceNotice`。
