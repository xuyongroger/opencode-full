# opencode-full

对官方 `ghcr.io/anomalyco/opencode` 镜像的补全封装：**同一个 opencode 二进制**（当前 v2.5.1），
但补齐了它运行所需的工具链，让 snapshot(undo/redo)、git 集成、`npm`/`npx` 类 MCP、Python、
编译 C/C++ 等能力在容器里真正可用。

由 GitHub Actions 云端构建，仅 **linux/amd64**。

| 项 | 值 |
| --- | --- |
| 镜像地址 | `ghcr.io/xuyongroger/opencode-full:2.5.1` / `:latest`（同一镜像，含「新建文件夹」+ 原生 HTTPS 功能补丁 + 无头浏览器 + 中文字体） |
| digest | `sha256:2876b61f…`（run 49799874762 全绿：TLS 双监听门禁通过，latest 已随迁；上一版 b1424266） |
| 基础镜像 | `ghcr.io/anomalyco/opencode:<上游版本>`，继承其 `ENTRYPOINT ["opencode"]` |
| 包可见性 | public，无需 `docker login` 即可拉取 |
| 构建 | 手动触发 workflow（版本留空=跟随上游最新正式版；schedule 已注释，未开每日自动） |
| 功能补丁 | 默认合入两项：「新建文件夹」功能（改编自上游 draft PR #66991）+ **serve 原生 HTTPS**（上游 #67914 的本地实现），见[新建文件夹](#功能补丁新建文件夹)与[原生 HTTPS](#功能补丁原生-httpstls) |

## 为什么需要它

官方镜像是极简 Alpine（3.24 + `musl` + `ripgrep`，共 20 个 apk 包），opencode 的很多功能
依赖外部命令，官方镜像里**根本没有**，导致功能静默失效：

| opencode 功能 | 官方镜像 | opencode-full |
| --- | --- | --- |
| snapshot / undo-redo / worktree / VCS | ❌ 无 `git`，全部失效 | ✅ git 2.54.1 + git-lfs + openssh |
| shell 工具 | 只有 busybox ash | ✅ GNU bash 5.3（实测 opencode 的 shell 工具会选到它） |
| `grep -P`、`find -printf`、GNU `date -d`、`sed -i` 等 | ❌ busybox applet 不支持 | ✅ 全套 GNU coreutils/grep/sed/findutils/diffutils/gawk/util-linux |
| `npm test`、`npx` 类 stdio MCP | ❌ 无 node/npm | ✅ node 24 + npm 11（实测 `npm ping`、`npx -y cowsay` 可用） |
| Python 脚本 / pytest | ❌ 无 | ✅ python 3.14 + pip（PEP 668，装包请用 venv） |
| 编译 node-gyp 原生模块 / C++ | ❌ 无编译器 | ✅ gcc/g++ 15.2 + make + musl-dev + python3-dev（实测编译运行通过） |
| 时区 | ❌ 无 tzdata，永远 UTC | ✅ tzdata + `ENV TZ=Asia/Shanghai`，`date` 输出 CST |
| 排查工具（curl/jq/htop/ps/dig…） | 基本没有 | ✅ 见下表 |

## 新增组件清单（38 个 apk 包 + 配置）

**层 1 · 基础能力与 GNU 兼容层**（顶替 busybox applet，直接影响 agent 生成的命令能否跑通）

| 组 | 包（Alpine 3.24 版本） |
| --- | --- |
| git 生态 | `git` 2.54.1、`git-lfs` 3.7.1、`openssh-client` 10.3p1 |
| shell / 网络 | `bash` 5.3.9、`curl` 8.23、`wget` 1.25、`tzdata` 2026f |
| GNU 工具链 | `coreutils` 9.11、`grep` 3.12、`sed` 4.9、`findutils` 4.10、`diffutils` 3.12、`gawk` 5.3.2、`util-linux` 2.42 |
| 排查 | `jq` 1.8.2、`file`、`zip`/`unzip`、`less`、`procps`（GNU ps）、`bind-tools`（dig 等）、`htop`、`lsof` |
| 高频小缺口（合计 ~3.4 MiB） | `sqlite` 3.53（可直接只读打开 `opencode.db`）、`openssl` 命令行、`pkgconf`（提供 `pkg-config`，编译原生模块常缺）、`patch`、`rsync`、`tree` |

**层 2 · 运行时**：`nodejs` 24、`npm` 11、`python3` 3.14、`py3-pip` 26

**层 3 · 编译链（默认启用，`--build-arg WITH_TOOLCHAIN=0` 可关）**：`make`、`g++`、`python3-dev`
（自动带入 gcc、musl-dev、libstdc++-dev、binutils、libgomp）

**层 4 · 无头浏览器**：`chromium-headless-shell` 158（Alpine 官方拆分的 chrome-headless-shell，
装机闭包约 308 MiB，比完整版省 114 MiB）+ `font-wqy-zenhei` 文泉驿正黑（16 MiB，缺它截图中文全是空白方块）。
配套 `ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-headless-shell`
与跳过下载变量（puppeteer/playwright 自带的是 glibc 构建，musl 上跑不了）。用法：
`npm i puppeteer-core` 直接用；playwright 需 `launch({ executablePath: '/usr/bin/chromium-headless-shell' })`。
构建自检含真实冒烟：`--dump-dom about:blank` 必须渲染出 `<html`。

**非包类改动**：`ENV TZ=Asia/Shanghai`（须在 RUN 之前，musl 下 TZ 为空会退回 UTC）+ `/etc/localtime`；
`SHELL` 开 pipefail；`ARG BASE_IMAGE`/`OPENCODE_VERSION`/`WITH_TOOLCHAIN`；OCI `LABEL`；
**构建期 20 项自检**（任一项失败即构建失败，不会推出"以为装好了"的镜像）。

## 体积

| 形态 | 未压缩 | `docker pull` 传输量 |
| --- | --- | --- |
| 官方镜像 | 约 265 MiB（opencode 二进制独占 249 MiB） | — |
| opencode-full 功能版（含编译链，无浏览器） | — | 615 MiB（2.4.5 实测） |
| **opencode-full 功能版 + 无头浏览器 + 中文字体（当前）** | — | **约 919 MiB**（2.5.1 manifest 层合计；字体层压缩后约 +9） |
| opencode-full（`WITH_TOOLCHAIN=0`） | 约 425 MiB | — |

大头：opencode 二进制层 118 + 编译链层 149 + node/python 运行时层 42（MiB，压缩后）。

## 使用

```bash
# 交互式 TUI（挂载当前目录 + 持久化会话数据/配置）
docker run -it --rm \
  -v "$PWD:/workspace" -w /workspace \
  -v opencode-data:/root/.local/share/opencode \
  -v ~/.config/opencode:/root/.config/opencode \
  ghcr.io/xuyongroger/opencode-full:latest

# serve 模式（供 opencode SDK / 客户端连接）
docker run -d --name opencode \
  -p 4096:4096 \
  -v opencode-data:/root/.local/share/opencode \
  ghcr.io/xuyongroger/opencode-full:latest \
  serve --hostname 0.0.0.0 --port 4096
```

要点：

- **卷别省**：会话库 `opencode.db`、登录凭据都在 `/root/.local/share/opencode`，不挂卷 `docker rm` 后就没。
- 调试会话库：`docker exec <容器> sqlite3 "file:/root/.local/share/opencode/opencode.db?mode=ro" '.tables'`。
- **公网暴露 `serve` 端口请先确认鉴权**（`OPENCODE_SERVER_PASSWORD` 等），端口直接暴露到公网有真实风险。
- Python 装包：系统 python 被 PEP 668 锁定，用 `python3 -m venv .venv` 或 `apk add py3-*`。
- 编译验证：`g++ -O2 x.cpp && ./a.out` 开箱即用；CMake / autotools / gdb 项目需另装
  `apk add cmake`（58 MiB）/ `autoconf libtool` / `gdb`。

## 功能补丁：新建文件夹

上游 issue #54847 请求在「打开项目」目录选择器里直接新建文件夹（remote/WSL/web 的 in-app picker），
社区 draft PR [#66991](https://github.com/anomalyco/opencode/pull/66991) 实现了它但停滞在草稿状态
（无 maintainer 表态、与 dev 有冲突）。本仓库把它移植后随镜像构建：

- **功能内容**：picker 里新增 "New folder" 输入操作（相对名在当前浏览目录建，`/`、`~`、盘符、UNC 视为绝对路径），
  服务端新增 `POST /api/experimental/fs/mkdir`（自动创建缺失父级，风格对齐 `fs.write`）；
  新建后直接进入该目录并预选 "Select folder"。
- **补丁文件**：`patches/newfolder-v<X.Y.Z>.patch`，按上游版本命名——当前仅适配 **v2.4.4**
  （16 个文件，其中 `packages/core/src/filesystem.ts` 的两处上游冲突已手工解决：保留上游 `write`
  新签名 + `baseLayer` 新实现，mkdir 声明/实现插回原位置）。PR 原 diff 里的 4 个 `packages/client`
  生成文件**不进补丁**（PR 时代生成的产物与本版生成器输出不一致），由 CI 打补丁后运行
  `packages/client` 的 `bun run generate` 现算，并由 `check:generated` 门禁校验一致性。
  上游 PR 只加了英文词条，补丁额外自补 `zh.ts`/`zht.ts` 简繁中文各 6 条（"新建文件夹"系列）。
- **构建路径**：workflow 勾选 `newfolder`（默认开）时：检出上游 tag → `git apply` 补丁（必须干净应用，
  冲突即失败）→ `bun install` + models 快照 + client 生成 → 补丁测试（`core/server/app` 上游单测、
  `protocol`/`client` 生成一致性校验、受影响 6 包 `typecheck`）→ 编译 `linux-x64 baseline-musl`
  单目标 → 二进制放入 `docker/opencode.binary` → Dockerfile overlay 层覆盖官方二进制。构建完成后对
  镜像做功能自检（容器内起 `opencode serve`，实际调用 `POST /api/experimental/fs/mkdir` 建带缺失父级
  的目录 + 版本比对），不会静默产出"以为打了补丁"的镜像。
- **纯补全镜像**：取消勾选 `newfolder`（或本地直接 `docker build docker/`，占位空文件不触发覆盖）。

### 重新生成功能补丁（上游换代时）

补丁按版本命名。**上游换代后缺本版补丁时 CI 会自动前移**：取现存最高版本补丁，在云端
对新版 tag 做 `git apply --3way`（补丁 index 行自带旧版 blob 作合并基），生成新补丁并
双验证（干净树 `apply --check` + 重放逐字节比对），测试门禁全绿后自动 commit 回 `patches/`。
近几代上游都没动补丁覆盖的代码，这条路全程无人值守。v2.4.6 实装前做过演练：自动产物
与人工版逐字节一致。**只有三方合并仍冲突时**（上游改到补丁覆盖的代码）CI 才报错叫停
并列出冲突文件，此时按下面人工配方处理。本节配方以 newfolder 为例，`tls` 系列同理：
缺 `tls-v<新版本>.patch` 时把旧版 tls 补丁三方合并到新 tag 再 `git diff` 导出即可
（它改动小、无生成物牵连，冲突概率远低于 newfolder）。

1. 取上游 tag `vX.Y.Z`、PR head（`1fa9910e`）与 PR 分叉点（`2204311e`）三方对 `patches/pr66991.diff`
   涉及的文件逐个 `git merge-file`（ours=新版本, base=分叉点, theirs=PR head）。
   `packages/client` 的 4 个生成文件（`src/effect/api/api.ts`、`src/effect/generated/client.ts`、
   `src/promise/generated/client.ts`、`src/promise/generated/types.ts`）**不参与合并、不入补丁**——
   生成物一律以本版生成器为准，CI 会在 `bun install` 后运行 `cd packages/client && bun run generate`
   现算（上一代生成物强行三方合并会得到非规范化结果，被 `check:generated` 拒绝）；
2. 手工解决 `packages/core/src/filesystem.ts` 冲突：Interface 处保留上游 `write` 行 + 并入 PR 的
   `mkdir` 声明；`baseLayer` 处整段保留上游新实现、把 `mkdir` 实现块插回 `find` 与 `read` 之间；
3. 补回自补词条：上游 PR 只改 `en.ts`，需在新版本 `zh.ts`/`zht.ts` 的 `dialog.directory.readError`
   行后各插回 6 条 newFolder 词条（参考现补丁内 `i18n/zh.ts`/`zht.ts` 两段，或上一版补丁）；
4. 用「新版本文件 → 合并结果」的 diff 生成干净补丁（可先在临时 git 仓库里 commit 旧文件、覆盖新文件再
   `git diff --cached`），并 `git apply --check` 验证；
5. 存为 `patches/newfolder-v<X.Y.Z>.patch`，提交推送，触发 workflow。

## 功能补丁：原生 HTTPS（TLS）

上游 `opencode serve` 只监听明文 HTTP（原生 TLS 的功能请求 [#67914](https://github.com/anomalyco/opencode/issues/67914)
仍 open），官方口径一直是挂 Nginx/Caddy 反代终结 TLS。本补丁把 TLS 直接做进二进制——
**server 自己终结 HTTPS**，浏览器 WebUI、CLI、curl 端到端加密，链路上没有任何明文段。

- **开启方式**（默认关闭，不传参数时行为与原版完全一致）：

  ```bash
  # 方式一：flag（cert/key 两个必须成对）
  opencode serve --hostname 0.0.0.0 --port 4096 --tls-cert /certs/cert.pem --tls-key /certs/key.pem

  # 方式二：环境变量兜底（flag 优先）
  OPENCODE_TLS_CERT=/certs/cert.pem OPENCODE_TLS_KEY=/certs/key.pem opencode serve
  ```

- **内网明文 + 外网加密并存（双监听）**：加 `--tls-port`（或 `OPENCODE_TLS_PORT`）后主端口
  **保持明文 HTTP**、该端口专职 HTTPS，一套进程两个入口、同一鉴权同一会话：

  ```bash
  opencode serve --hostname 0.0.0.0 --port 4096 \
    --tls-cert /certs/cert.pem --tls-key /certs/key.pem --tls-port 4097
  # 内网：http://192.168.0.5:4096        直连主端口
  # 外网：https://域名:4096 → 花生壳/NAT 映射目标填 127.0.0.1:4097（tls-port）
  ```

  同一端口无法同时听两种协议（TLS 与明文在首字节就分叉），所以外网 URL 端口想与内网一致时，
  由隧道做「外网 4096 → 内网 4097」的端口映射即可。`--tls-port` 与主端口相同则等价于单口纯
  HTTPS；单独给 `--tls-port` 而不给 cert/key 会直接报错。

  Docker 里挂自己的证书：

  ```bash
  docker run -d -p 443:4096 \
    -v /path/cert.pem:/certs/cert.pem:ro -v /path/key.pem:/certs/key.pem:ro \
    -e OPENCODE_PASSWORD='长密码' \
    ghcr.io/xuyongroger/opencode-full:latest \
    serve --hostname 0.0.0.0 --port 4096 --tls-cert /certs/cert.pem --tls-key /certs/key.pem
  ```

- **证书不限来源**：自有 CA / Let's Encrypt / 自签均可（PEM）。中间链证书把链拼在 cert 文件
  最前面即可；客户端用自签证书时让它信任该 CA（`NODE_EXTRA_CA_CERTS=/path/ca.pem`，官方文档支持）。
- **行为**：TLS 启用时监听日志、`/api/info` 返回的 URL、pair 配对链接、service 注册文件全部输出
  `https://` scheme；同端口明文 HTTP 请求被 TLS 层直接拒绝。Basic auth（用户名固定 `opencode`）
  机制不变，只是信道加密后凭据不再裸奔——两者建议一起用。
- **实现**（`patches/tls-v<X.Y.Z>.patch`，6 个文件 +60 行）：`packages/server/src/process.ts` 的
  `bind()` 在有证书时改用 `node:https createSecureServer`；CLI 加 `serve --tls-cert/--tls-key`，
  env 兜底在 server-process 读取；URL scheme 三处联动。构建 Bun 1.4.4 的 node 兼容层实测
  `node:https` server 无坑：TLS GET、wss upgrade（PTY/WebSocket 依赖）、SSE 流式无缓冲三项全过。
- **CI 门禁**：勾选 `tls`（默认开）时，除共用测试闸门外，镜像自检追加：二进制内嵌 TLS 串、
  https serve `/api/info` 200、同端口明文 http 被拒、`OPENCODE_TLS_CERT/KEY` 环境变量兜底生效。
- **退役条件**：上游 #67914 落地原生 TLS 后，删除 `patches/tls-*.patch` 并取消勾选 `tls` 即可，
  workflow 无需其他改动。

## 维护

- **跟随上游新版本**：仓库 Actions → `build-opencode-full-image` → Run workflow（版本留空）。
  同版本已存在会自动跳过；填版本号可指定；勾选 `rebuild` 强制重建；`newfolder` / `tls`（均默认勾选）
  分别控制「新建文件夹」与「原生 HTTPS」两个功能补丁——上游换代后缺补丁时 workflow 会**自动前移
  生成**（见[重新生成功能补丁](#重新生成功能补丁上游换代时)，两个补丁系列各自独立前移、互不牵连），
  仅前移冲突时才需要人工补补丁。
- 版本探测**不能用** `/releases/latest`（上游 latest 标记停在旧版且混有
  `process-daemon-*`/`vscode-*` 产品线），workflow 已改为「release 列表 → 过滤 `vX.Y.Z` → `sort -V` 取最大」。
- 每日 `schedule` 当前**注释关闭**，恢复见 workflow 内注释。
- **备份工作流（apk-only）**：`.github/workflows/opencode-image-apk-only.yml` 是「功能补丁合入」
  改造前的原始工作流（纯 apk 补全、无源码构建），可独立手动触发。**上游把「新建文件夹」等功能
  正式并入官方镜像后**，删除主 workflow 的功能步骤与 `patches/` 回到纯补全路径，或直接把这个
  文件顶替主 workflow（改回 `name: build-opencode-full-image`）即可退回。
- 本地改内容：编辑 `docker/Dockerfile` 的 apk 行 → 提 push 不会触发构建 → 手动 Run workflow。
- 本地构建（需 docker）：

  ```bash
  docker build --build-arg BASE_IMAGE=ghcr.io/anomalyco/opencode:2.2.7 \
    -t opencode-full:test docker/
  ```

## 已知限制

| 限制 | 说明 |
| --- | --- |
| 仅 x86_64 | Apple Silicon / ARM 不能原生运行；需要 arm64 见 `docker/README.md` |
| musl 而非 glibc | apt 生态的 glibc 预编译二进制跑不了；要 glibc 请换 ubuntu 基础镜像自建 |
| 无独立 `bun` | Alpine 仓库无此包；opencode 内置 bun 运行时，通常无需独立安装（Dockerfile 有可选安装块） |
| 未装 `zsh`/`tmux`/`cmake`/`gdb` | 都有 apk 包，按需补 |
| 无头浏览器仅 headless | `chromium-headless-shell` 无 GUI（不能 xvfb headed、不支持扩展）；登录自动化/渲染/CDP 调试全可用；需要 headed 就改装完整 `chromium`（+114 MiB） |
| 镜像体积 | 功能版含编译链与无头浏览器；介意可构建 `WITH_TOOLCHAIN=0` 变体 |

## 相关文件

- [docker/Dockerfile](docker/Dockerfile) —— 镜像定义（37 包 + 自检 + 时区 + 编译链开关 + 无头浏览器 + 二进制 overlay）
- [docker/README.md](docker/README.md) —— workflow 行为、自检样例、更多坑记录
- [.github/workflows/opencode-image.yml](.github/workflows/opencode-image.yml) —— 云端构建流水线
- [.github/workflows/opencode-image-apk-only.yml](.github/workflows/opencode-image-apk-only.yml) —— 备份：纯 apk 补全的原始流水线（上游并入功能后的退回路径）
- [patches/](patches/) —— 功能补丁（`newfolder-v<版本>.patch`、`tls-v<版本>.patch`）与上游原始 PR diff
