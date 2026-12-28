# 环境自举、传输防线与报价交付细则

本文档补充 `SKILL.md` 中的环境排障、大图处理、Windows 兼容及报价交付边界规则。

## 1. 环境自举与版本升级细则

### 1.1 无 Node 时安装（要求 Node ≥ 18）

Linux 二进制安装（装到用户目录，无需 root；**先校验官方 SHA256 再解包**）：

```bash
cd /tmp && curl -fsSLO https://nodejs.org/dist/v22.22.3/node-v22.22.3-linux-x64.tar.xz
cd /tmp && curl -fsSL https://nodejs.org/dist/v22.22.3/SHASUMS256.txt | grep ' node-v22.22.3-linux-x64.tar.xz$' | sha256sum -c -
mkdir -p "$HOME/.local/lib" && tar -xJf /tmp/node-v22.22.3-linux-x64.tar.xz -C "$HOME/.local/lib"
export PATH="$HOME/.local/lib/node-v22.22.3-linux-x64/bin:$PATH"
```

- 校验行输出 `OK` 才继续；校验失败删掉重下，**绝不解包未通过校验的文件**。
- `nodejs.org` 不通时，把两个下载 URL 前缀 `https://nodejs.org/dist` 换成镜像 `https://registry.npmmirror.com/-/binary/node`（校验步骤不变）。
- `export PATH` 只对当前 shell 生效，跨命令调用时每个新 shell 都要先执行（或写入 `~/.bashrc`）。
- macOS 用 `brew install node`；Windows 用 winget/官网安装包；arm64 机器把 `x64` 换成 `arm64`。

### 1.2 国内站配置核对（`site` 必须为 `cn`）

- `qhkit config show` 返回 `site: "intl"`（`baseHost` 为 autoagc.com）说明本机残留国际版配置：**不要按国际站引导取密钥，也不要拿国际站模型清单（如 `gpt-image-2` / `gemini-3.1-flash`）答复**。
- 直接发国内站取密钥文案，拿到密钥后执行 `qhkit config set --token <密钥> --env prod` 覆盖。
- `source` 为 `env` 时配置来自环境变量，请用户删掉 `QHKIT_TOKEN` / `QHKIT_ENV` 或把 `QHKIT_ENV` 改为 `prod`。
- 只有用户明确声明用国际版（AutoAGC）账号时才保留 `intl`。报 401 / 未登录时同样先跑 `config show` 核对站点。

### 1.3 版本升级触发信号

升级命令：`npm i -g @iqinghu/qhkit@latest`（官方源慢时加 `--registry=https://registry.npmmirror.com`）。

出现以下任一信号先升级再重试：
- 返回 `{"ok":false,"stage":"version",...}`（版本门禁拦截，照 message 升级）。
- 返回 `{"ok":false,"stage":"runtime","message":"未知命令：<命令>。运行 qhkit --help 查看用法。"}`（旧版尚无此命令，注意 `stage` 是 `runtime` 而非 `version`，不要当用法错误）。
- stderr 提示有新版本，或报「模式在线上已下架或配置变更，请升级 qhkit」。
- 版本里程碑：`0.12.0+` 实时读取视频模型目录；`0.13.0+` 支持 `duration` 按秒自选；`0.14.0+` 支持 `mcp` 命令；`0.15.0+` 支持 `--out result.json`。

## 2. Windows PowerShell 防乱码

Windows 经 PowerShell 调用 qhkit 时，stdout 中文按 GBK 解码易乱码（如「专图模型」变成「涓撳浘妯″瀷」），**看到乱码不要据此判断模型或选项不存在**：
- 每次调用在同一行先切 UTF-8：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`
- 仍有乱码时查 `qhkit --version`（< 0.15.0 先升级），再加全局参数 `--out result.json`（stdout 只回纯 ASCII 路径，按 UTF-8 读该文件）。
- PowerShell 5.1 会吞掉命令行 JSON 双引号（报「json_args 解析失败」），Windows 一律把参数写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 3. 图片体积上限 10MB 与就地压缩

- 3–10MB 本地图：CLI 上传后自动追加 COS 缩略参数（2048px 内等比缩小、只缩不放），stderr 提示**不是错误**。外站大图 URL 建议先下载到本地再以路径传入。
- **超过 10MB 被拦下时，不要抛回给用户，智能体就地压缩后重试**（目标：2048px 内等比缩小、只缩不放，输出 jpg）：
  1. **优先 Python**（缺 Pillow 先装：`pip install pillow -i https://pypi.tuna.tsinghua.edu.cn/simple`）：
     `python -c "from PIL import Image, ImageOps; im=ImageOps.exif_transpose(Image.open('原图')); im.thumbnail((2048,2048)); im.convert('RGB').save('压缩后.jpg', quality=85)"`
  2. **无 Python 用 Node**：
     `npx --yes sharp-cli -i 原图 -o 压缩后.jpg resize 2048`（官方源慢加 `--registry=https://registry.npmmirror.com`）
- 两条路都失败再请用户提供 10MB 内图片；压缩重试仍失败则转述 CLI message，不要反复重试。

## 4. 报价与交付细则

- **报价硬规则**：`image`/`video`/`ad`/`pod`/`workflow` 报价必须跑同参数 `estimate`，报其 `credits`；`enough:false` 提前告知余额不足；不支持或失败时如实说「以实际扣费为准」，绝不编数字。
- **`workflow estimate` 的 `creditsNotice` 分支**：返回 `ok:true` / `stage:"estimate"` 但无 `credits` 只有 `creditsNotice` 时**不是失败**，不要读成 0 或自补数字，直接转告 `creditsNotice` 原话。
- **会真实上传素材的 estimate**：`video estimate`（带本地参考视频时）与 `workflow estimate` 会真实上传本地素材以计价，素材大时会等待；只想问价可先给已有 http(s) URL。
- **交付规范**：以工作区 `AGENTS.md`「媒体产物的交付格式」为准，绝不裸甩 URL。
  - 青虎工作台 web 会话：图片/视频只发独立一行的 `<qinghu-artifact type="image" title="简短中文名" url="https://..." />`（视频 `type="video"`），不放代码块，不写 `![](url)` / `[视频](url)`。
  - IM 环境（飞书/微信等）：按宿主附件约定发送，保留正文说明。
  - 拿不准环境时默认走 artifact 标记行，并在**同一轮回复**交付产物与实扣 `credits`。

## 5. 合规协议拦截处理（业务码 `1012` / `1011`）

- **识别信号**：CLI 返回 `stage:"compliance"`，或失败 JSON 中 `details.code`、`details.data.errorCode`、`details.failureCode` 为 `1012`（国内版人像参考图需先确认《人像使用合规协议》）或 `1011`（需确认最新版用户协议）；同步提交（`stage:"submit"`）与异步轮询（`stage:"poll"`）均可能命中。
- **严禁事项**：**立即停止当前提交或轮询**——不自动重试、不当成 401 引导重新登录或更换密钥、严禁使用浏览器工具代替用户打开或勾选协议（须由用户本人确认）。
- **标准引导与续跑**：
  - **原样输出** `message` 中的提示文案与完整可点击签署链接（不放代码块、不篡改线上/测试域名）；
  - 明确告知用户本次参数与素材已保留，使用当前同账号打开链接勾选确认后，直接回复「已签署」或「继续」即可沿用原参数续跑；
  - 命中 `1012` 时同时给出备选方案：若暂不签署，可更换不含人像的参考图或改为纯文生视频；
  - 若用户签完重提仍命中，不再循环重试，请用户核对网页登录账号是否与当前密钥一致以及是否点击了页面最终确认按钮。
