# 环境自举、一键授权与高频排障指南（`@iqinghu/qhkit >= 0.18.3`）

## 一、环境检查与一键 OAuth 授权

1. **检查安装与站点**：执行 `qhkit config show`，确认 `site` 为 `cn`（国内版 `https://www.iqinghu.com`）；缺失或版本低于 `0.18.3` 时，征得用户同意后运行：
   ```bash
   npm i -g @iqinghu/qhkit@latest
   # 国内网络慢时追加：--registry=https://registry.npmmirror.com
   ```
2. **所有桌面端与免费体验用户首选（一键 OAuth 授权）**：
   - 征得同意后执行 `qhkit login` 自动拉起浏览器完成登录授权（凭证以 `0600` 权限落盘并支持 401 自动续期），同步将终端输出的授权短链贴在回复中兜底；
   - **重要提示**：免费体验账号**无需创建 API Key**，直接跑 `qhkit login` 即可立刻体验赠送积分。
3. **无头服务器 / 付费会员兜底（API Key）**：
   - 仅限已开通付费会员、需要在无浏览器服务器/容器中部署时，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥，并在本机终端运行 `qhkit config set --token "<你的密钥>" --env prod`（或配置环境变量 `QHKIT_TOKEN`）。**严禁在聊天框索要或回显明文密钥。**

## 二、Windows PowerShell 防乱码规范

- Windows PowerShell 统一将参数写入 UTF-8 文件走 `@params.json`，并加 `--out result.json` 读取纯 UTF-8 结果：
  ```powershell
  [Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit video-inspire generate @inspire.json --out submit.json
  ```

## 三、高频问题排障表

| 现象 / 报错 | 标准处理方案 |
|---|---|
| `stage:"config"`（未登录/未配置） | 绝不阻断交付：先交付拉片分析模板/换品脚本框架与 `@inspire.json`（严禁虚构未解析的视频逐字稿），再引导直接执行 `qhkit login` 一键授权。 |
| `resourceUrl 必须是 http(s) 链接` | 用户粘贴的分享文案通常夹杂中文前缀与表情，先提取其中纯 `http(s)://...` 短链再重新写入 JSON 提交。 |
| `video-inspire status` 一直在 `processing` | 正常云端抽帧与高精度 ASR 解析需 20–90 秒（长视频略慢），按 10–20 秒间隔继续轮询；超过 10 分钟无终态才判超时并提示重提。 |
| `enough: false` / `stage:"insufficient_credits"` | **原样输出 CLI 返回的可点击充值与领分引导**：常规升级 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`、定向模型积分包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`；未扫码免费用户同时提示前往工作台扫码加顾问再领 20 积分，充值或领分后回复「继续」即可续跑。 |
| 任务成功返回 `balanceNotice` | 原样附在交付结果下方，提醒用户及时领取免费积分或续费。 |
| 报 401 或鉴权失败？ | 先查 `qhkit config show` 确认 `site: cn`，然后重跑 `qhkit login` 刷新凭证。 |
| 如何彻底撤销授权与卸载？ | 在本机终端运行 `qhkit logout` 撤销凭证（或在青虎工作台禁用密钥），随后执行 `npm uninstall -g @iqinghu/qhkit`。 |
