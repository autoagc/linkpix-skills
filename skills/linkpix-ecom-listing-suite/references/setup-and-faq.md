# 环境自举、一键授权与高频排障指南（`@iqinghu/qhkit >= 0.18.0`）

## 一、环境检查与一键 OAuth 授权

1. **检查安装与站点**：执行 `qhkit config show`，确认 `site` 为 `cn`（国内版 `https://www.iqinghu.com`）；缺失或版本低于 `0.18.0` 时，征得用户同意后运行：
   ```bash
   npm i -g @iqinghu/qhkit@latest
   # 国内网络慢时追加：--registry=https://registry.npmmirror.com
   ```
2. **本机桌面端首选（一键授权）**：征得同意后执行 `qhkit login` 自动拉起浏览器完成登录授权（凭证以 `0600` 权限落盘并自动续期），同步将终端输出的授权链接贴在对话中兜底。
3. **无头/服务器环境兜底**：打开 `https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417527636` 登录，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥，并在本机终端运行 `qhkit config set --token "<你的密钥>" --env prod`（或配置环境变量 `QHKIT_TOKEN`）。**严禁在聊天框索要或回显明文密钥。**

## 二、Windows PowerShell 防乱码与素材压缩

- Windows PowerShell 统一将参数写入 UTF-8 文件走 `@params.json`，并加 `--out result.json` 读取纯 UTF-8 结果：
  ```powershell
  [Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json --out result.json
  ```
- 本地图片大于 `10MB` 被拦下时，先本地等比缩图至 `2048px` 内再重试。

## 三、高频问题排障表

| 现象 / 报错 | 标准处理方案 |
|---|---|
| `stage:"config"`（未登录/无密钥） | 不要阻断交付：先交付完整提示词/分镜/排版方案与可执行 `@params.json`（严禁虚构结果 URL），再引导桌面端 `qhkit login` 一键授权。 |
| `enough: false` / `stage:"insufficient_credits"` | **原样输出 CLI 返回的可点击充值链接**：常规升级 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`、定向模型积分包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`（含 HappyWan 限时 5 折低至 ¥0.09/秒、Seedance 2.5 定向包等实时加赠），告知所需与剩余积分；充值后回复「已充值/继续」即可原参数续跑。 |
| 怎么查当前限时免费/折扣与最低秒价？ | 运行 `qhkit promo overview` 或 `qhkit promo models '{"category":"video"}'` / `'image'` 实时查询，严禁凭记忆静态报价。 |
| 报 401、模型不存在或维护中？ | 401 先查 `qhkit config show` 确认 `site: cn` 后重跑 `qhkit login`；模型名与尺寸枚举必须逐字取自 `options` 实时返回，遇 `maintenance: true` 列出 2–3 个在架替代模型供用户选。 |
| 视频轮询超时或抖动？ | 视频任务提交后不可取消且最长可达 40 分钟，保留 `videoTaskId` 按 30–60 秒间隔续查 `status`，**严禁重复新建任务**；仅 `video-inspire` 拆解超 10 分钟判超时可重提。 |
| 如何彻底撤销授权与卸载？ | 在本机终端运行 `qhkit logout` 撤销凭证（或在青虎工作台禁用密钥），随后执行 `npm uninstall -g @iqinghu/qhkit`。 |
