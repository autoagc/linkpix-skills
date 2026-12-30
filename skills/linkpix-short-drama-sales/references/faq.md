# 常见问题与高频避坑指南（FAQ）

| 问题场景 | 标准处理方案 |
|---|---|
| 暂未登录 / 无密钥怎么办？ | **不要阻断任务**：先交付完整的 3 幕反转短剧/漫剧分镜表、台词脚本、角色定妆提示词与可执行 `@params.json`；本机桌面环境征得用户同意后直接运行 `qhkit login` 自动拉起浏览器一键授权（并贴出授权链接兜底），无头服务器前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 配密钥（严禁把明文密钥发到聊天框）。 |
| AI 漫剧多镜头如何防止人物崩脸、换衣服？ | 先用 `qhkit image` 生成角色定妆图/三视图锁定发型、五官与服饰细节，再将该公网图与商品图一同传入 `qhkit video` 的 `uploadedImages`（选用支持 `multi_reference` 或 `first_last_frame` 的模型），提示词中保持服饰与画风词一致。 |
| 短剧批量生成怎么把每秒成本压到最低？ | 运行 `qhkit promo overview` 或 `qhkit promo models '{"category":"video"}'` 实时查看当前限时免费/折扣模型及叠加定向积分包后的折合每秒最优价；试镜头优先选用低秒价短时长（4–6 秒）验证剧情，定稿再出长镜头。 |
| 提示积分不足（`stage:"insufficient_credits"` 或 `enough:false`）？ | **原样输出 CLI 返回的可点击充值链接**（默认 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`，命中 Seedance 2.5 等定向积分包时附带 `targetedPackageUrl` 及优惠券/加赠亮点），告知所需与剩余积分；用户充值后回复「已充值/继续」即可沿用原参数续跑。 |
| 轮询超时或 `video-inspire` 卡住怎么办？ | 常规视频最长可达 40 分钟，按 30–60 秒间隔轮询并保留任务 ID，**严禁重复新建任务**以防重复扣费；`video-inspire` 拆解脚本若超过 10 分钟仍为 `pending`，说明后端已判超时，告知用户后重新提交即可。 |
| 报 401、版本过低或模型名报错？ | 401 先跑 `qhkit config show` 确认 `site` 为 `cn`（国际版 `autoagc.com` 为 `intl`），必要时重跑 `qhkit login`；报 `stage:"version"` 运行 `npm i -g @iqinghu/qhkit@latest --registry=https://registry.npmmirror.com`；模型名与画幅一律以 `options` 实时返回为准。 |
| Windows PowerShell 中文乱码或 JSON 解析失败？ | 参数统一保存为 UTF-8 文件走 `@params.json`，并在命令追加 `--out result.json` 读取纯 UTF-8 输出文件。 |
