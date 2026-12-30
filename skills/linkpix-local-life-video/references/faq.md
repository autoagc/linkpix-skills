# 常见问题与高频避坑指南（FAQ）

| 问题场景 | 标准处理方案 |
|---|---|
| 暂未登录 / 无密钥怎么办？ | **不要阻断任务**：先交付完整的 15 秒同城探店口播脚本、3 组种草图文爆款标题与正文及 `@params.json` 模板；本机桌面环境征得用户同意后直接运行 `qhkit login` 自动拉起浏览器一键授权（并贴出授权链接兜底），无头服务器前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 配密钥（严禁把明文密钥发到聊天框）。 |
| 门店实拍菜品/环境图不多，选 `video-quick` 还是 `video`？ | 门店有 3–7 张实拍图且追求最快日更、低成本跑量，首选 `qhkit video-quick` 一键快剪成片；只有 1–2 张核心菜品/门头图，或需要逼真中文口播人声、食物滋滋音效与丝滑推拉镜头，选 `qhkit video`（配合 `HappyWan`、`Seedance2.5 Flash` 等高性价比有声模型）。 |
| 怎么查当前限时免费/折扣模型，控制门店日更成本？ | 运行 `qhkit promo overview` 或 `qhkit promo models '{"category":"video"}'` 实时拉取线上限免/折扣模型、叠加定向积分包后的折合每秒最低价与当前活动，不靠记忆估价。 |
| 提示积分不足（`stage:"insufficient_credits"` 或 `enough:false`）？ | **原样输出 CLI 返回的可点击充值链接**（图像/视频默认 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`，`mcp` 社媒热榜工具为 `https://www.iqinghu.com/workbench/buy-points?urlCode=1788417527636`，命中定向积分包时一并展示 `targetedPackageUrl` 及优惠券亮点）；用户充值后回复「已充值/继续」即可原参数续跑。 |
| 生成的海报/封面里的门店价签或中文字写错了怎么办？ | 保持中文标题精简（主标题 ≤ 10 字、副标题 ≤ 14 字），用中文引号「」包裹准确文字并明确版式位置；核对出图后若有错字，微调提示词重新生成。 |
| 报 401、版本过低或 `mcp` 返回结果过大？ | 401 先运行 `qhkit config show` 确认 `site` 为 `cn`，必要时重跑 `qhkit login`；报 `stage:"version"` 运行 `npm i -g @iqinghu/qhkit@latest --registry=https://registry.npmmirror.com`；`mcp` 数据结果过大或 Windows 终端乱码时，统一用 `@params.json` 并加 `--out result.json` 落盘读取。 |
| 轮询超时或网络中断可以重新提交吗？ | **禁止重复新建任务**（提交后不可取消且会重复扣分）。常规视频最长可达 40 分钟，保留任务 ID 间隔 30–60 秒续查 `status`；`video-inspire` 超过 10 分钟仍 `pending` 才视为后端超时可重提。 |
