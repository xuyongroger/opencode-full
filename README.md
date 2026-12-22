# opencode-full

对官方 `ghcr.io/anomalyco/opencode` 镜像的补全封装：**同一个 opencode 二进制**（当前 v2.6.7），
但补齐了它运行所需的工具链，让 snapshot(undo/redo)、git 集成、`npm`/`npx` 类 MCP、Python、
编译 C/C++ 等能力在容器里真正可用。

由 GitHub Actions 云端构建，仅 **linux/amd64**。

| 项 | 值 |
| --- | --- |
| 镜像地址 | `ghcr.io/xuyongroger/opencode-full:2.6.7` / `:latest`（同一镜像，含「新建文件夹」+ 原生 HTTPS 功能补丁 + 无头浏览器 + 中文字体） |
| digest | `sha256:39f3a907…`（run 51053664974：上游 2.6.7 重构 remote_picker 为 `RemotePickerOps` trait，newfolder 补丁人工解冲突 + 沙箱 wasm32 编译验证；tls 系列 CI 自动前移第三次实战成功），`:latest` 已随迁） |
| 基础镜像 | `ghcr.io/anomalyco/opencode:<上游版本>`，继承其 `ENTRYPOINT ["opencode"]` |
| 包可见性 | public，无需 `docker login` 即可拉取 |
| 构建 | 手动触发 workflow（版本留空=跟随上游最新正式版；schedule 已注释，未开每日自动） |
| 功能补丁 | 默认合入两项：「新建文件夹」功能（改编自上游 draft PR #66991）+ **serve 原生 HTTPS**（上游 #67914 的本地实现），见[新建文件夹](#功能补丁新建文件夹)与[原生 HTTPS](#功能补丁原生-httpstls) |

## 为什么需要它

官方镜像是极简 Alpine（3.25 + `musl`，仅 17 个 apk 包；2.6.x 起连 `ripgrep` 也不再内置），
opencode 的很多功能依赖外部命令，官方镜像里**根本没有**，导致功能静默失效：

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

## 新增组件清单（39 个 apk 包 + 配置）

**层 1 · 基础能力与 GNU 兼容层**（顶替 busybox applet，直接影响 agent 生成的命令能否跑通）

| 组 | 包（Alpine 3.25 版本） |
| --- | --- |
| git 生态 | `git` 2.54.1、`git-lfs` 3.7.1、`openssh-client` 10.3p1 |
| shell / 网络 | `bash` 5.3.9、`curl` 8.23、`wget` 1.25、`tzdata` 2026f |
| GNU 工具链 | `coreutils` 9.11、`grep` 3.12、`sed` 4.9、`findutils` 4.10、`diffutils` 3.12、`gawk` 5.3.2、`util-linux` 2.42 |
| 检索 | `ripgrep` 16（2.6.x 起官方镜像不再内置 rg，opencode 检索与自检都依赖它） |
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
| 官方镜像（2.6.4，Alpine 3.25） | 约 288 MiB（二进制 269 MiB） | — |
| opencode-full 功能版（含编译链，无浏览器） | — | 615 MiB（2.4.5 实测） |
| **opencode-full 功能版 + 无头浏览器 + 中文字体（当前）** | 3.16 GiB（2.6.4 沙箱实测；二进制覆盖层与官方层各占 269 MiB 属 overlay 固有开销） | **约 905 MiB**（2.6.4 manifest 层合计，12 层；反比 2.5.1 时代小 14 MiB——官方基座瘦了） |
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
- **补丁文件**：`patches/newfolder-v<X.Y.Z>.patch`，按上游版本命名。**2.6.x 起补丁分两半**：
  - **后端 TS**（6 文件）：`core/filesystem` + `protocol`（openapi + fs 组）+ `schema` + `server`（handler + 测试），
    与 2.4/2.5 时代同源，换代时用 `git apply --3way` 三方合并前移（v2.6.4 实测零冲突）；
  - **前端**（7 文件）：2.6.x WebUI 已被上游重写为 Rust/Rune（wasm），老 TSX picker 不复存在，前端在
    `packages/desktop/features/projects/src/remote_picker/`（状态机 + 视图）+ `jobs.rs`（Mkdir 请求通道）+
    `opencode-kit` 的 `servers/fs.rs`（HTTP 调用）+ `opencode-i18n` 三份 locale JSON 上**重新实现**，
    端点/鉴权/location 语义与旧 TSX 版完全同构；换代时需人工移植（自动前移只适用于后端 TS 部分）。
  - `packages/client` 生成文件（2.6.x 还连带 `packages/cli-rs` 的 Rust 绑定）**不进补丁**，由 CI 在
    `bun install` 后 `bun run generate` 现算并经 `check:generated` 校验。
  - 中文词条：2.6.x 前端词条在 `locales/official/{en,zh,zht}.json`（编译期只嵌 en，运行时按 locale
    拉 `/i18n/<lang>.json`），补丁自补 `dialog.directory.newFolder*` 6 条 × 3 文件。
- **构建路径**：workflow 勾选 `newfolder`（默认开）时：检出上游 tag → `git apply` 补丁（必须干净应用，
  冲突即失败）→ `bun install` + models 快照 + client 生成 → 补丁测试（`core/server` 上游单测 +
  `protocol`/`client` 生成一致性校验）→ **WebUI wasm 构建**（Rust wasm32 工具链，前端补丁在此全量编译
  验证）→ 编译 `linux-x64 baseline-musl` 单目标（编译期内嵌 WebUI bundle）→ 二进制放入
  `docker/opencode.binary` → Dockerfile overlay 层覆盖官方二进制。构建完成后对镜像做功能自检
  （容器内起 `opencode serve`：实际调用 `POST /api/experimental/fs/mkdir` 建带缺失父级的目录、
  WebUI wasm 含 newFolder 词条、`/i18n/zh.json` 含中文词条 + 版本比对），不会静默产出"以为打了补丁"的镜像。
- **纯补全镜像**：取消勾选 `newfolder`（或本地直接 `docker build docker/`，占位空文件不触发覆盖）。

### 重新生成功能补丁（上游换代时）

补丁按版本命名。**上游换代后缺本版补丁时 CI 会自动前移**：取现存最高版本补丁，在云端
对新版 tag 做 `git apply --3way`（补丁 index 行自带旧版 blob 作合并基），生成新补丁并
双验证（干净树 `apply --check` + 重放逐字节比对），测试门禁全绿后自动 commit 回 `patches/`。
v2.4.6 实装前做过演练：自动产物与人工版逐字节一致。**只有三方合并仍冲突时**（上游改到
补丁覆盖的代码）CI 才报错叫停并列出冲突文件，此时按下面人工配方处理。`tls` 系列同理：
缺 `tls-v<新版本>.patch` 时把旧版 tls 补丁三方合并到新 tag 再 `git diff HEAD` 导出即可
（它改动小、无生成物牵连，冲突概率远低于 newfolder；v2.6.4 移植时冲突仅 `process.ts` 一处）。

**2.6.x 起的换代要点**（v2.6.4 移植实战总结，与 2.4/2.5 时代配方不同）：
- 后端 TS 6 文件可走自动前移/三方合并；`git apply --3way` 会把文件放进**暂存区**，
  提取补丁必须用 `git diff HEAD -- <files>`（用 `git diff` 会整块漏文件）；
- **前端无法自动前移**：WebUI 是 Rust/Rune（wasm），按上文"补丁文件"一节在
  `remote_picker/`、`jobs.rs`、`opencode-kit/servers/fs.rs`、i18n JSON 上人工重实现；
  验证 = `cargo check -p opencode-feature-projects` 双 target（native + wasm32-unknown-unknown）全过；
- 下面的编号配方是 2.4/2.5 TSX 时代的历史步骤，现仅作后端部分合并操作与双验证流程的参考骨架：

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

  # 方式二：环境变量兜底（flag 优先，仅前台 serve 生效）
  OPENCODE_TLS_CERT=/certs/cert.pem OPENCODE_TLS_KEY=/certs/key.pem opencode serve
  ```

  > 注：env 兜底**只对普通前台 `serve` 生效**；`opencode serve --service`/`--stdio` 这类内部辅助进程
  > （CLI `debug config`/`run` 走的托管服务通道）恒为明文 HTTP——CLI 客户端不信任自签证书，
  > 若托管服务也走 TLS 会导致 CLI 连不上、反复重拉撞端口（`Managed service port ... already in use`）。
  > 显式 `--tls-cert/--tls-key` 不受此限，传给谁就谁生效。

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
- **实现**（`patches/tls-v<X.Y.Z>.patch`，6 个文件）：`packages/server/src/process.ts` 的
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
- **2.6.x 架构换代已跟进**（v2.6.4 起）：上游 2.6.0 是「Goodbye Electron → Rune（Rust+wasm）」架构
  重写版，本仓库已完成适配——TLS 补丁三方合并前移（冲突仅 `server/src/process.ts` 一处，保留上游
  keepAlive 行 + TLS 条件创建）；newfolder 后端 TS 三方合并（零冲突）+ 前端在 Rust/Rune 目录选择器
  上重实现。workflow 新增 **WebUI wasm 构建**步骤（rustup + wasm32 target + wasm-bindgen-cli
  按 `Cargo.lock` 锁版 + `web.ps1` → `OPENCODE_WEB_DIR` 内嵌进二进制）；单目标构建需磁盘瘦身
  （bunfig 锁 linux/x64 + `cli/script/build.ts` 的全平台 `bun install` 通配收窄 linux/x64/musl）。
  原 `typecheck` 门禁已移除（2.6.4 干净基线自带无关类型错误），真实验收=单测+生成校验+wasm 全量
  编译+容器运行时实测四层。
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
