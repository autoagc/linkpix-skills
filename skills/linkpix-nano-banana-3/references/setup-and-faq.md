# 环境自举、一键授权与高频排障指南（`@iqinghu/qhkit >= 0.18.3`）

## 一、环境检查与一键 OAuth 授权

1. **检查安装与站点**：执行 `qhkit config show`，确认 `site` 为 `cn`（国内版 `https://www.iqinghu.com`）；缺失或版本低于 `0.18.3` 时，征得用户同意后运行：
   ```bash
   npm i -g @iqinghu/qhkit@latest
   # 国内网络慢时追加：--registry=https://registry.npmmirror.com
   ```
2. **所有桌面端与免费体验用户首选（一键 OAuth 授权）**：
   - 征得同意后执行 `qhkit login` 自动拉起浏览器完成登录授权（凭证以 `0600` 权限落盘并支持 401 自动续期），同步将终端输出的授权短链贴在回复中兜底；
   - **重要提示**：免费体验账号**无需创建 API Key**，直接跑 `qhkit login` 即可立刻消耗注册赠送积分出图。
3. **无头服务器 / 付费会员兜底（API Key）**：
   - 仅限已开通付费会员、需要在无浏览器服务器/容器中部署时，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥，并在本机终端运行 `qhkit config set --token "<你的密钥>" --env prod`（或配置环境变量 `QHKIT_TOKEN`）。**严禁在聊天框索要或回显明文密钥。**

## 二、Windows PowerShell 防乱码与素材压缩

- Windows PowerShell 统一将参数写入 UTF-8 文件走 `@params.json`，并加 `--out result.json` 读取纯 UTF-8 结果：
  ```powershell
  [Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json --out result.json
  ```
- 本地图片大于 `10MB` 被拦下时，先本地等比缩图至 `2048px` 内再重试。

## 三、高频问题排障表

| 现象 / 报错 | 标准处理方案 |
|---|---|
| `stage:"config"`（未登录/未配置） | 绝不阻断交付：先输出完整提示词/脚本与可执行 `@params.json`（严禁虚构成图 URL），再引导直接执行 `qhkit login` 一键授权。 |
| `code: "MEMBER_IMAGE_COUNT_LIMIT"`（普通会员单次限 1 张） | 这不是积分不足！直接将 `imageCount` 改为 `1`（批量任务改为逐条单张调用）即可立刻出图；如需多张并发再附升级链接 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`。 |
| 任务成功返回 `balanceNotice` | 说明用户余额偏低（≤ 2 分）或尚未扫码领取工作台 20 赠送积分，**原样附在成图结果下方**，提醒用户按需续领免费积分或充值。 |
| `enough: false` / `stage:"insufficient_credits"` | **原样输出 CLI 返回的可点击充值与领分引导**：常规升级 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`、定向模型积分包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`；未扫码免费用户同时提示前往工作台扫码加顾问再领 20 积分，充值或领分后回复「继续」即可原参数续跑。 |
| 怎么查当前限时折扣/免费与最低秒价？ | 运行 `qhkit promo overview`、`qhkit promo models '{"category":"image"}'` 或 `'video'` 实时查询，严禁凭记忆静态报价。 |
| 报 401、模型不存在或维护中？ | 401 先查 `qhkit config show` 确认 `site: cn` 后重跑 `qhkit login`；模型名与画幅必须逐字取自 `options` 实时返回，遇 `maintenance: true` 列出 2–3 个在架替代模型供用户选。 |
| 如何彻底撤销授权与卸载？ | 在本机终端运行 `qhkit logout` 撤销凭证（或在青虎工作台禁用密钥），随后执行 `npm uninstall -g @iqinghu/qhkit`。 |
