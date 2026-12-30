# 短剧带货与 AI 漫剧实操配方与端到端范例

本手册提供可直接落地的短剧带货、AI 漫剧分镜与出海二创标准工作流，所有命令均基于 `@iqinghu/qhkit >= 0.18.0` 实测契约。

## 配方一：短剧带货 3 幕反转成片（先定妆 → 再分段生视频）

适合美妆护肤、家居日用、3C 数码、食品保健与服饰鞋包等高转化带货短剧。

### 1. 三幕强转化剧本骨架（总长 24–30 秒，建议拆 2–3 段 8–12 秒生成）
- **第 1 幕（0–5 秒 · 情绪冲突/反差钩子）**：先抛生活尴尬或人际冲突（如“闺蜜聚会脱妆被嘲笑 / 通勤赶时间衣服满是褶皱”），人物特写 + 微表情反转，前 2 秒给出第一句强抓耳中文台词。
- **第 2 幕（5–18 秒 · 丝滑植入与物理实证）**：亮出商品解决痛点，强调**真实物理因果与相对比例**（如手握瓶身自然按压出液、蒸汽熨烫抚平褶皱），禁止空喊“品质卓越”“第一”等违规词。
- **第 3 幕（18–30 秒 · 爽点反转 + 转化 CTA）**：对方态度 180° 逆转追问链接，镜头给到商品清晰定格 + 自然口播引导行动。

### 2. 端到端标准命令示例（有密钥生产态）
```bash
# Step 1：查询实时视频模型、时长范围与活动优惠（先省成本试跑推荐 Seedance2.5 Flash / 限时折扣模型）
qhkit video options '{"queryParams":["modelLabel","models"]}'
qhkit promo models '{"category":"video"}'

# Step 2：先生成主角 + 商品定妆关键帧（锁定人物外貌、服装与商品包装细节）
qhkit image options '{"queryParams":["sizePreset","imageCount"],"modelLabel":"智慧模型"}'
qhkit image estimate '{"modelLabel":"智慧模型","uploadedImages":["./商品图.jpg"],"prompt":"竖屏 9:16 电影感剧照，都市职场女主手持参考图中的便携挂烫机站在衣帽间，自然柔光，清晰保留商品外观与配色，电影级肤质","sizePreset":"9:16","imageCount":2}'
# 征得用户确认后执行 generate（自带轮询返回公网 images[]）
qhkit image generate '{"modelLabel":"智慧模型","uploadedImages":["./商品图.jpg"],"prompt":"竖屏 9:16 电影感剧照，都市职场女主手持参考图中的便携挂烫机站在衣帽间，自然柔光，清晰保留商品外观与配色，电影级肤质","sizePreset":"9:16","imageCount":2}'

# Step 3：用上一步返回的定妆图 + 商品图直接生视频（自带中文对白与环境音）
qhkit video estimate '{"modelLabel":"Seedance2.5 Flash","duration":10,"orientationLabel":"竖屏 9:16","uploadedImages":["https://...定妆图.png","./商品图.jpg"],"prompt":"写实都市短剧镜头，手持微晃跟拍。0-3秒：女主皱眉捏起皱巴巴的真丝衬衫，语气焦急说「还有十分钟开会，这衣服怎么穿出门！」；3-7秒：她顺手拿起桌上的挂烫机轻轻一滑，细密白雾升起，褶皱瞬间抚平；7-10秒：她自信微笑整理衣领，自然口播「30秒救急，出门体面全靠它」。真实室内暖光，清晰人声与轻微蒸汽声。"}'
# 征得用户确认后提交并轮询
qhkit video generate @drama_shot1.json
qhkit video status '{"videoTaskId":"<返回的任务ID>"}'
```

> **无密钥规划态兜底**：若 `qhkit config show` 未登录，跳过 Step 2–3 的云端提交，直接交付完整的 3 幕分镜表、每段中文/英文提示词及 `drama_shot1.json` 模板，并引导用户在本机桌面运行 `qhkit login` 一键授权后立即一键出片。

---

## 配方二：AI 漫剧角色一致性锁与逐镜生成

适合国风仙侠、都市爽文、悬疑推理、二次元脑洞等 AI 漫剧连载。

1. **先做「画风 + 角色三视图」资产板**：用 `qhkit image generate`（或 `qhkit image-batch`）产出主角正面/侧面/背面与固定服装配色设定图，统一锁死画风词（如“国风厚涂赛璐璐、电影级冷暖光影、细腻线条”）。
2. **逐镜首尾帧控戏**：关键转场镜头先生成首帧与尾帧两张图，调用支持 `first_last_frame` 或 `multi_reference` 的视频模型（先通过 `qhkit video options` 核对所选模型的 `referenceImageMode`），让人物动作、站位与情绪精准过渡。
3. **多集批量降本技巧**：先用 `qhkit promo models '{"category":"video"}'` 查看当前限时折扣/限免模型及定向积分包最低秒价；草稿试镜阶段优先选用低秒价模型（如 `Seedance2.5 Flash` 4–6 秒）验证节奏，定稿主镜头再切换旗舰画质模型。

---

## 配方三：爆款短剧拆解二创 + 多语出海译配

```bash
# 1. 拆解平台爆款短剧链接（仅接受公网分享链接，10 分钟专属超时）
qhkit video-inspire generate '{"resourceUrl":"https://v.douyin.com/xxxx/"}'
qhkit video-inspire status '{"inspireTaskId":276}'

# 2. 基于拆出的 videoScript 替换成自有商品，走 qhkit video 生成新版成片（或用 video-replace 替换演员）
qhkit video-replace generate '{"originalVideoUrl":"./原片.mp4","uploadedImages":["./新主角.jpg"],"duration":12}'

# 3. 短剧出海：一键英语/西语/日语翻译 + 原声克隆配音 + 对口型
qhkit video-translate estimate '{"videoUrl":"./中文成片.mp4","sourceLanguage":"zh","targetLanguage":"en","package":"全部"}'
qhkit video-translate generate '{"videoUrl":"./中文成片.mp4","sourceLanguage":"zh","targetLanguage":"en","package":"全部"}'
qhkit video-translate status '{"videoTaskId":"<返回的任务ID>"}'

# 4. 去除旧字幕并提升至 4K 60fps
qhkit video-edit generate '{"action":"remove_subtitle","urls":["./素材.mp4"]}'
qhkit video-edit generate '{"action":"video_super_resolve","urls":["./去字幕成片.mp4"],"resolution":"4k","fps":60}'
```

## 质量自检清单（交付前必核）
- [ ] 对白语速控制在约 **4.0–4.5 字/秒**，避免台词塞太满导致吐字含糊或被截断；
- [ ] 商品外观、握持比例与开盖/使用物理动作合理，无明显穿模；
- [ ] 多段串联时，前一段返回的公网 URL 可直接作为下一段 `uploadedImages` / `videoUrl` 入参；
- [ ] 同一轮交付真实产物链接、核心参数及 `credits` 实扣积分。
