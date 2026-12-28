# 环境自举、一键授权与高频排障指南（FAQ）

## 一、快速安装与一键 OAuth 授权

1. **检查安装与版本**（推荐 `>= 0.18.0`）：
   ```bash
   qhkit --version
   qhkit config show
   ```
   若未安装或版本过旧，征得用户同意后执行：
   ```bash
   npm i -g @iqinghu/qhkit@latest
   # 国内网络较慢时切换镜像：
   npm i -g @iqinghu/qhkit@latest --registry=https://registry.npmmirror.com
   ```
2. **确认站点为国内版 `cn`**：
   - `qhkit config show` 应显示 `site: cn`（`https://www.iqinghu.com`）；若误切至国际站（`intl`），执行 `qhkit config set --env prod` 切回。
3. **本机桌面端一键登录（首选）**：
   - 征得同意后运行 `qhkit login`，CLI 自动拉起浏览器完成 OAuth 授权，并把凭证以 `0600` 权限落盘且自动续期；
   - 若自动打开浏览器受阻，直接把终端打印的授权链接贴在对话中让用户点击完成。
4. **无头服务器 / SSH 环境兜底**：
   - 访问 `https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417527636` 登录账号；
   - 前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建 API Key；
   - 在本机终端执行 `qhkit config set --token "<你的密钥>" --env prod`（或设置环境变量 `QHKIT_TOKEN`）。**严禁在聊天框中索要、粘贴或回显明文密钥。**

---

## 二、Windows PowerShell 防乱码与大文件处理

- **防中文乱码**：Windows PowerShell 禁止在命令行单引号内直接拼接长中文 JSON；统一将 JSON 保存为 UTF-8（无 BOM）文件（如 `happywan.json`），使用 `@happywan.json` 传参，并追加 `--out result.json` 读取纯 UTF-8 返回。
- **超限素材本地预处理**：
  - 参考图片超过 `10MB` 时，先在本地等比缩放至长边 `<= 2048px`（保证最小边 `>= 240px`）；
  - 参考视频超过 `100MB` 或多段累计超过 `45s` 时，先用 `ffmpeg` 裁剪至 45 秒内并压低码率；
  - 参考音频超过 `15MB` 或累计超过 `45s` 时，先转为 `mp3` 并将总时长裁至 45 秒内。

---

## 三、高频问题排障表

| 现象 / 报错 | 原因与标准处理方案 |
|---|---|
| `stage:"config"`（未登录/无密钥） | 不要阻断交付：先交付完整分镜脚本与 `@happywan.json` 模板（绝不编造视频 URL），再引导用户通过 `qhkit login` 一键授权或无头环境配置密钥。 |
| `enough: false` 或 `stage:"insufficient_credits"` | **原样输出 CLI 返回的可点击充值链接**——优先附上 HappyWan 定向积分包直达页（`https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1796118397798`，最高加赠 233.3%、低至 ¥0.09/秒）与常规升级页（`https://www.iqinghu.com/workbench/upgrade?urlCode=1796118397798`），告知所需与剩余积分；用户充值后回复「已充值/继续」沿用原参数续跑。 |
| 合规协议拦截（`stage:"compliance"` 或 `details.code` / `details.data.errorCode` 为 `1012` / `1011`） | 属于确定性合规拦截，**立即停止提交/轮询，严禁重试、严禁当 401 重新登录、严禁代用户打开勾选**；**原样输出** `message` 中的提示文案与完整可点击签署链接（不放代码块、不篡改域名），保留当前 `@happywan.json` 参数，引导用户用当前同账号勾选确认后回复「已签署/继续」沿用原参数续跑（`1012` 也可更换不含人像的参考图或改用纯文生视频）；签完重提仍命中则提示核对网页账号一致性及是否点击最终确认。 |
| 报错找不到 `HappyWan` 或 `maintenance: true` | 先检查输出是否乱码，再跑 `qhkit video options '{"queryParams":["modelLabel","models"]}'` 核对实时目录；若维护中或暂未返回，列出最接近的 2–3 个在架视频模型及报价供用户选择，不要自造模型名硬提交。 |
| 报错 `duration` 必填或超范围 | `HappyWan` 支持 `4–45` 秒整数按秒自选（默认 `15`），务必在参数中显式传入 `"duration": 15` 等整数值。 |
| `uploadedVideo` / `uploadedAudio` 提交被拒 | 检查数量（视频 ≤10、音频 ≤10）、单文件体积（视频 ≤100MB、音频 ≤15MB）以及**多段累计总时长 ≤45 秒**；视频仅支持 `mp4/mov`，音频仅支持 `wav/mp3`。 |
| 轮询很久未完成或网络抖动 | 视频任务最长可达 40 分钟，按 30–60 秒间隔轮询并保留 `videoTaskId`，**严禁重复调用 `generate`** 以免重复扣分；仅 `video-inspire` 拆解脚本超过 10 分钟仍 `pending` 才判定超时可重提。 |
| 401 鉴权失效或 CLI 版本过低 | 401 先核对 `qhkit config show` 中 `site` 为 `cn` 后重跑 `qhkit login`；报 `stage:"version"` 运行 `npm i -g @iqinghu/qhkit@latest --registry=https://registry.npmmirror.com`。 |
