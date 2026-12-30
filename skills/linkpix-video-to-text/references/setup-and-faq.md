# 环境自举、一键授权与高频排障指南（`@iqinghu/qhkit >= 0.18.3`）

## 一、环境检查与一键 OAuth 授权

1. **检查安装与站点**：执行 `qhkit config show`，确认 `site` 为 `cn`（国内版 `https://www.iqinghu.com`）；缺失或版本低于 `0.18.3` 时，征得用户同意后运行：
   ```bash
   npm i -g @iqinghu/qhkit@latest
   # 国内网络慢时追加：--registry=https://registry.npmmirror.com
   ```
2. **所有桌面端与免费体验用户首选（一键 OAuth 授权）**：
   - 征得同意后执行 `qhkit login` 自动拉起浏览器完成登录授权（凭证以 `0600` 权限落盘并支持 401 自动续期），同步将终端输出的授权短链贴在回复中兜底；
   - **重要提示**：免费体验账号**无需创建 API Key**，直接跑 `qhkit login` 即可立刻使用赠送积分跑通视频转图文。
3. **无头服务器 / 付费会员兜底（API Key）**：
   - 仅限已开通付费会员、需要在无浏览器服务器/容器中部署时，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥，并在本机终端运行 `qhkit config set --token "<你的密钥>" --env prod`（或配置环境变量 `QHKIT_TOKEN`）。**严禁在聊天框索要或回显明文密钥。**

## 二、Windows PowerShell 防乱码规范

- Windows PowerShell 统一将参数写入 UTF-8 文件走 `@params.json`，并加 `--out result.json` 读取纯 UTF-8 结果：
  ```powershell
  [Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit video-to-text generate @v2t.json --out v2t_submit.json
  ```

## 三、高频问题排障表

| 现象 / 报错 | 标准处理方案 |
|---|---|
| `stage:"config"`（未登录/未配置） | 绝不阻断交付：若用户已提供文字/提纲，先交付成品图文；若仅给链接，先交付图文排版蓝图与可执行 `@inspire.json` / `@v2t.json`（严禁虚构未解析内容），再引导直接执行 `qhkit login` 一键授权。 |
| `需要灵感记录 id（来自 video-inspire）` 或 `缺少 fileUrl` | 必须先走完 `qhkit video-inspire generate` + `status` 拿到 `inspireTaskId` 与 `playVideo`/`inspireVideoUrl`，再传给 `qhkit video-to-text generate`。 |
| `video-to-text status` 持续 `processing` | 图文提炼与排版通常耗时 15–60 秒，按 10–20 秒间隔继续轮询至返回非空 `imageText`，勿重复提交。 |
| `code: "MEMBER_IMAGE_COUNT_LIMIT"`（可选配图触发限 1 张） | 这不是积分不足，将 `imageCount` 改为 `1` 即可立刻生成单张配图。 |
| `enough: false` / `stage:"insufficient_credits"` | **原样输出 CLI 返回的可点击充值与领分引导**：常规升级 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`、定向模型积分包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`；未扫码免费用户同时提示前往工作台扫码加顾问再领 20 积分。 |
| 任务成功返回 `balanceNotice` | 原样附在图文或配图结果下方，提醒用户按需领分或充值。 |
| 怎么查当前限时折扣/免费与剩余积分？ | 运行 `qhkit promo overview`、`qhkit promo models '{"category":"image"}'` 或 `qhkit promo balance` 实时查询，严禁凭记忆静态报价。 |
| 如何彻底撤销授权与卸载？ | 在本机终端运行 `qhkit logout` 撤销凭证（或在青虎工作台禁用密钥），随后执行 `npm uninstall -g @iqinghu/qhkit`。 |
