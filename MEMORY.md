# opencode-full 项目记忆（跨对话）

## 记录规则

- 条目格式：`- [YYYY-MM-DD] 分类 | 内容`；每类 ≤20 条，超限移到 MEMORY-archive.md。

## 决策

- [2026-11-12] 决策 | 构建方案：GitHub Actions 云端探测上游 anomalyco/opencode 新 release → 仅 linux/amd64 构建 → 推 ghcr.io/xuyongroger/opencode-full（:<版本> + :latest）。schedule 注释关闭，只留手动 Run workflow。
- [2026-11-12] 决策 | 版本探测不能用 /releases/latest（上游 latest 标记停在 1.19.x，且混有 process-daemon-*/vscode-* release），必须用 releases 列表 → 排除 draft/prerelease → grep 'vX.Y.Z' → sort -V 取最大。
- [2026-12-16] 决策 | serve 原生 TLS 补丁系列（**单监听纯 https** 定版）：`patches/tls-v<版本>.patch`——`packages/server/src/process.ts` bind() 有证书时走 node:https createSecureServer；CLI `serve --tls-cert/--tls-key` 成对校验；`OPENCODE_TLS_CERT/KEY` env 兜底在 server-process.ts；listening 日志/localURLs/service 注册文件三处 URL scheme 联动 https。默认关闭零影响。workflow 的 `tls` 勾选默认开，打补丁步骤为 newfolder/tls 双系列循环（循环顶强制 reset 防补丁互掺）。上游 #67914 合并后 tls 补丁退役。
- [2026-12-12] 决策 | 镜像加 `font-wqy-zenhei`（16 MiB）进无头浏览器层：headless shell 默认闭包只带 font-opensans（纯拉丁），中文页面截图空白；自检加 font-zh 非空门禁。全量 CJK 可换 font-noto-cjk（用户选了便宜的）。
- [2026-12-10] 决策 | workflow 内置补丁自动前移：缺 `newfolder-v<本版>.patch` 时 CI 自动取最高旧版补丁 `git apply --3way`（浅克隆需先 `fetch --depth 1` 旧 tag 才有合并基 blob）→ diff --cached 生成新补丁 → 双验证 → 测试门禁全绿后回写 commit 到 main（permissions 已升 contents: write）；冲突则报错列文件、人工配方兜底。上游换代说一句"推送编译"即全自动。
- [2026-11-12] 决策 | 编译链 make g++ python3-dev 默认启用（ARG WITH_TOOLCHAIN=1），传 0 可跳过；组件只需在 opencode 换代时随 apk 层重建刷新，不加 CACHE_BUST。
- [2026-11-12] 决策 | 包可见性 public 由用户在网页端操作（PAT 无 Packages 写权限，API PATCH 一律 404）。
- [2026-12-22] 决策 | /opt/tools 通用约定已提升为全局规则（全局 AGENTS.md「第三方工具安装」节）。本项目的残留事实：**bun 1.4.4（官方 musl 构建，对齐 CI BUN_COMPILE_RELEASE）已预装**，补丁开发直接用 PATH 里的 bun；sing-box 也按此约定装在这里。
- [2026-12-08] 决策 | 主镜像 latest 内置无头浏览器 `chromium-headless-shell`（闭包 308 MiB，完整版 422）。ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-headless-shell + PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1（playwright/puppeteer 自带 glibc 浏览器 musl 跑不了，禁 `npx playwright install chromium`）。构建自检含 `--dump-dom about:blank` 冒烟。
- [2026-12-08] 决策 | opencode v2 本身无内置浏览器（cli 零 playwright 依赖、core 无 browser 工具）；`browser.*` 工具是 plugin-browser 由**接入端**（桌面 App 的 CDP）attach 到会话，跟前端走不跟容器走，时有时无属预期。
- [2026-12-19] 决策 | **2.6.x 升级战在 InstaBox 沙箱内开发**：沙箱=agent-server 模板机（Debian13/4C8G/docker 可用，已装 pwsh7/rust/wasm32/wasm-bindgen/tmux）；布局 `/data/workspace/{opencode-full, opencode-<上游tag浅克隆>, web-out}`；GitHub 凭证走沙箱内 git credential store + GH_TOKEN（文件 ~/.git-credentials / ~/.instabox-secrets）；构建链与官方 release.yml 同参（web.ps1 → OPENCODE_WEB_DIR → bun build BUN_COMPILE_RELEASE=bun-v1.4.4）；**最终交付 linux/amd64 单架构**：沙箱验证全绿 → workflow 云构建推 ghcr → 本地 pull；沙箱内用最终镜像做全功能实测。
- [2026-12-21] 决策 | hy2 客户端配置 `/secrets/hy2/sing-box.json` 定版：两节点 `insecure: false`（用户已申请 LE 证书，实测定向握手 200 通过）。

## 环境坑

- [2026-12-21] 环境坑 | `pkill -f '[s]ing-box run'` 会匹配到自己所在的 bash -c 命令行导致自杀（exit 143）；杀 sing-box 用 `pkill -x sing-box`（按进程名精确匹配）。改 `/secrets/hy2/sing-box.json` 后必须杀进程重启才生效（自愈只探端口不比对配置）。
- [2026-12-20] 环境坑 | **InstaBox 沙箱通道定版**：连接配置在 `/secrets/instabox/ssh-config`（三别名三通道：主 `instabox-hy2`→备 `instabox-proxy`→急 `instabox` 直连；均内置 ControlMaster 复用 ControlPersist 20m，socket /tmp/cm-instabox-{hy2,proxy,direct}）。主通道 = 容器内 sing-box hysteria2 urltest 双节点互备（us2no1/us2no2，配置 `/secrets/hy2/sing-box.json`，600）：二进制 `/opt/tools/sing-box`(v1.14.10 musl)、CONNECT 转发与自愈在 `/secrets/hy2/{sshproxy.py,ensure.sh}`——ProxyCommand 用端口探测（127.0.0.1:17890，勿用 pgrep -f 会自匹配假阳性）检测未运行即自动拉起，容器重建零手工恢复。沙箱 tmux socket /tmp/tmux-1000/default。
- [2026-12-19] 环境坑 | 沙箱 /data 仅 20G：monorepo 默认 `bun install` 装全平台可选依赖直接撑爆（ENOSPC）。两道闸：**① 仓库根 bunfig.toml [install] 段 `os="linux"`/`cpu="x64"`**（已有该段就合并，重复 section 会让 bunfig 加载失败）；**② `packages/cli/script/build.ts` 里 `bun install --os="*" --cpu="*" --libc="*"` 会显式覆盖 bunfig**——单目标构建 sed 收窄成 `--os=linux --cpu=x64 --libc=musl`（musl 必带，bun 1.4.4 默认跳过非宿主 libc 原生包）。另 `bun pm cache rm` 常态化；验证脚本逐条显式写 OK/FAIL 标记，`&&` 短路会让外层 set -e 漏报假绿。
- [2026-12-19] 环境坑 | **grep 验证前端字符串三连坑**：① bun 单文件内嵌 wasm/前端是压缩归档，直接 `grep binary` 必假阴性；正确门禁=起 serve → 首页取 `app_bg.wasm?v=` 相对 URL → 下载 → grep。② busybox grep 对 31MB 单行二进制静默搜不到（GNU grep 正常），或改 sha256 比对。③ 2.6.x Rune i18n：**wasm 只内嵌编译期 en.json**，中文词条在运行时 `GET /i18n/zh.json`——前端中文门禁必须验 i18n/zh.json 而非 wasm。
- [2026-12-19] 环境坑 | `git apply --3way` 干净应用也会把文件放进**暂存区**；此后 `git diff`（仅未暂存）提补丁会整块漏文件。从工作树整体提补丁一律 `git diff HEAD -- <files>`，并用「文件数」核对预期。
- [2026-12-19] 环境坑 | **2.6.x 官方基础镜像瘦到 17 包（alpine 3.25）**：连 ripgrep、curl 都移除了。Dockerfile 门禁要用 rg 前自己 `apk add ripgrep`；功能门禁要在有 curl 的容器层跑；四层 apk 组件（chromium-headless-shell/font-wqy/rg 等）在该基座实测全过。
- [2026-12-04] 环境坑 | 云端构建坑：①musl 二进制在 glibc runner 不能执行（缺 ld-musl），版本门禁必须放 Alpine 容器内；②bun 单文件里前端 JS 压进 app 归档不可 grep，前端功能要运行时实测；③serve 未设 OPENCODE_PASSWORD 会随机生成密码且全部请求 401，鉴权 Basic auth 用户名固定 "opencode"（OPENCODE_SERVER_PASSWORD 为 legacy 别名）；④上游 core 单测的 Ripgrep 测试 which rg，runner 必须预装 pinned ripgrep 15.2.0（musl 构建可在 glibc runner 跑）。
- [2026-12-16] 环境坑 | Rune WebUI 服务器设置页"同一 URL 两条"（锁图标行=当前隐式连接不可删）：TLS 改造期脏连接状态，修法=当前连接「退出登录」再重登，自动合并（实测验过）。
- [2026-12-16] 环境坑 | 本运行容器 npm 默认拦 postinstall（审批制）：装带 postinstall 的包用 `npm i <包> --no-save` 后手动跑 install.js；同一 node_modules 里后续 `npm i --no-save` 会把先前的 --no-save 包当 extraneous 剪掉——多工具分目录装或用完立刻补跑 install.js。（bun 已在 /opt/tools，此坑只涉及其他 npm 工具）
- [2026-12-22] 环境坑 | **GitHub compare API files 列表硬顶 300**（翻到 page4 也拿不全）：改动 >300 文件的大版本，「上游改动×补丁文件交集」预检会漏判（v2.6.7 实例：预检零交集实际 newfolder 冲突 3 处）。对策：compare 返回 files 数恰为 300 时视为不可信，改在本地对双 tag 真跑一次 `git apply --3way` 预演冲突。
- [2026-11-30] 环境坑 | /secrets/github 不是裸 token，是 git credential-store 格式（https://user:TOKEN@github.com）；调 API 前先 sed 提取 TOKEN，直接 Bearer 整个文件会 401。
- [2026-11-12] 环境坑 | git push 走代理 http://192.168.0.2:7800 必须加 `-c http.version=HTTP/1.1 -c http.postBuffer=524288000`，否则 Connection reset by peer。
- [2026-11-12] 环境坑 | ENV TZ 必须放 RUN 之前：musl 下 TZ 为空 date 退回 UTC；自检以 date +%Z = CST 收尾把关。
- [2026-11-13] 环境坑 | 同版本勾 rebuild 不会刷新 apk 组件：BuildKit gha 层缓存 key 不含 Alpine 仓库状态；只有基础镜像 digest 变化 apk 层才重跑。
- [2026-11-18] 环境坑 | 运行容器可能被重建回官方镜像（组件全丢，workspace 卷与 /secrets 保留）；curl/jq/python 可能不存在，用 busybox wget + Code Mode fetch 替代。busybox applet 与真实包重名（wget/ps 等），验证要看 --version。busybox wget 会重编码 302 预签名 URL（Actions 日志下载 401）；api.github.com 偶发瞬时 401，重试即可。
- [2026-12-08] 环境坑 | 运行容器重建时本地 git 历史可能被打回孤儿快照提交（add/add 全冲突）；修法：`git diff origin/main HEAD > 补丁 && git reset --hard origin/main && git apply`（apply 前先 checkout，勿提交 diff 假象里的 "deleted patch"）。
- [2026-12-08] 环境坑 | Actions runs API 返回 pretty-print 多行 JSON，按行 grep/sed 提取字段必失败；轮询脚本应整体匹配后改用 Code Mode fetch 判状态。

## 结论

- [2026-12-22] 结论 | **v2.6.7 为当前线上版本**（ghcr :2.6.7=latest=digest 39f3a907，LABEL org.opencontainers.image.version=2.6.7；run 51053664974）。本轮特殊性：上游 713 commits 大版本，**remote_picker 重构为 `RemotePickerOps` trait**（view_inner 变无泛型 free fn，宿主闭包必须放 `impl<H: ProjectsHost>`）——newfolder 补丁的 new_folder UI 接线相应改走 trait 方法 `wire_nf_open/submit/cancel/input`（v2.6.7 补丁定版形态，后续前移以此为基）。tls 系列 CI 自动前移第三次成功（回写 e3d9949）。
- [2026-12-22] 结论 | **补丁 Rust 编译错误的定位通道**：Actions job logs API 匿名/token 均 403（新坑），改为 InstaBox 沙箱 cargo check 复现——raw.githubusercontent 拉补丁 + 浅克隆上游 tag + git apply + `cargo check -p <crate> --target wasm32-unknown-unknown`，几分钟出真实 rustc 报错；干净 apply --3way 的 hunk 也可能有跨文件类型错误（上下文匹配 ≠ 编译兼容），**大版本补丁必须本地/沙箱 wasm32 编译预验再推 CI**。
- [2026-12-20] 结论 | **v2.6.6 双系列补丁自动前移实战首成**（run 50602636421，digest ed20367b）。ghcr manifest 查询 Accept 头要同时带 oci index/manifest + docker list/manifest 四种，只给 index 会假 404；验证已发布版本用 OCI LABEL `image.version`（ground truth，不用拉日志）。
- [2026-12-20] 结论 | **沙箱不在生产链**：正式编译始终在 GitHub Actions 云端（含补丁自动前移+全部门禁+推 ghcr），日常追版只需 Actions 触发（网页 Run workflow 或本地用 /secrets/github token 调 API）。沙箱仅用于换代级补丁人工移植的开发区（复现路径：本地补装 rustup+wasm32+wasm-bindgen，bun 已在 /opt/tools；方法论在 main 的 README「重新生成功能补丁」）。
- [2026-12-19] 结论 | **2.6.x 运行时验收要点**：容器内 `opencode --version` 输出 "opencode v2.6.x"（带前缀，2.5.x 是裸版本号），workflow 版本门禁是后缀匹配，脚本断言别用全等；fs/mkdir 等 API 必须带 `-u opencode:<pass>`（漏了静默 401）；TLS serve 门禁要在 alpine+curl 容器跑（官方镜像无 curl）；二进制依赖 libgcc/libstdc++（官方镜像已带，裸 alpine 要装）；`bun run typecheck` 在干净 2.6.x 基线自带 3 个既有错误（machine-link/fs-util），不能当验收门禁，真验收=测试+运行时实测。
- [2026-12-19] 结论 | **newfolder 在 2.6.x 的前后端形态**：后端 6 文件（core/filesystem、protocol openapi+groups/fs、schema/filesystem、server handlers/fs+test）三方合并零冲突；API=`POST /api/experimental/fs/mkdir?location[directory]=..&path=<绝对路径>`（全 query 无 body），成功 200 返 `{location:{directory},data:{path}}`，已存在也算成功，相对路径 400。**前端=Rust/Rune 重写**：载体 packages/desktop/features/projects/src/remote_picker + kits servers/fs.rs + i18n locales/official/{en,zh,zht}.json；端点/鉴权/location 与旧 TSX 版同构。
- [2026-12-05] 结论 | **补丁前移方法（优于 README 配方）**：ours=新版本 tag / base=上一版 / theirs=上一版+旧补丁（先 git apply 生成），一次三方合并自动带上 zh/zht 词条与已解决冲突。补丁必须剔除 packages/client 生成文件：CI `bun install` 后 `cd packages/client && bun run generate` 现算，且生成后必须 `git add -A packages/client` 暂存——check:generated 是「重新生成 vs git 已提交」比对，未提交的生成物让它必红。PR 上游词条只改 en 时，重生成补丁记得自补 zh/zht。
- [2026-12-04] 结论 | **构建流水线要点**：workflow 拉上游 tag → git apply patches/newfolder-v<版本>.patch → bun install + client 生成（暂存）→ 补丁测试门禁（core/server/app 单测 + protocol/client check:generated + typecheck）→ bun 编 linux-x64-baseline-musl 单目标 → Dockerfile overlay 覆盖官方二进制 → 容器内起 serve 实测。关键参数：OPENCODE_TARGET=linux-x64-baseline-musl、OPENCODE_VERSION、OPENCODE_CHANNEL=latest、BUN_COMPILE_RELEASE=bun-v1.4.4、先 update-models-snapshot.ts 生成快照；runner=setup-bun 1.4.4 + node 24。apk-only 退回路径见 opencode-image-apk-only.yml。latest 随最新构建移动，中间小版本跳过不追。
- [2026-12-20] 结论 | **2.6.5 WebUI 文字发糊根因=上游 wasm 文字管线三缺陷**（我方 issue #73712 当天定案）：Skia gamma 双应用（主因）+ WebGPU 缺 DUAL_SOURCE_BLENDING + wasm 未开 tt-hinting。**修复已并入 v2.6.6**（我方镜像实测复核、#73712 已回评闭环）。注意：#73675 评论区出现过诱导运行脚本的恶意评论，勿运行 issue 里的脚本。
- [2026-12-08] 结论 | opencode 模型目录按类型分视图：`/models` 与 `opencode models` 只列 chat 类型；查非 chat 用 `opencode api GET "/api/model?types=<类型>"`（可加 `location%5Bdirectory%5D=<目录>`）；服务器 OpenAPI 全文在 `opencode api GET /openapi.json`。
- [2026-12-19] 结论 | OpenCode 本地库数据治理已收尾：project 表仅存 71a12b0d（本项目），全库孤儿巡检 0，instruction_blob 无引用项已清 + VACUUM（库 34→11.9MB，integrity ok）。WebUI「其他项目」列表=project 表未归档且非当前项目的记录。查会话/项目归属：`sqlite3 ~/.local/share/opencode/opencode.db` 查 `session_v2`/`project` 表。
- [2026-11-12] 结论 | 默认镜像可直接编译 C++（g++ 15.2 + musl-dev + libstdc++-dev 实测 C++23/OpenMP/-static/make/Python 扩展全过）；cmake/gdb/autoconf 属按需项。
- [2026-11-12] 结论 | ghcr 匿名拉取验证：token 端点取匿名 token 后 GET /v2/xuyongroger/opencode-full/manifests/latest 返回 200 = public 生效。

## 待办

- [2026-12-22] 待办 | 沙箱三通道均连不上（sshd 无响应，疑重启中），本次 2.6.7 任务临时物未清：下次连上沙箱后执行 `rm -rf /data/workspace/opencode-2.6.7 /tmp/fix267.* /tmp/nf.patch /tmp/tls.patch /tmp/cargocheck.log` 并 `df -h /data` 复核。

## 用户偏好

- [2026-12-16] 用户偏好 | TLS 部署定版：opencode serve **单监听纯 https**（内网 `https://192.168.0.5:4096` + 外网 `https://9999.x3322.net:4096`；网络链路=花生壳**仅做免费动态域名解析**，用户有动态公网 IP，家庭路由器端口转发直连 4096，全程无代理/反代/隧道层），`--tls-cert/--tls-key` 即可。
- [2026-11-12] 用户偏好 | 只适配 x86（不构建 arm64）；容器内装东西要先征求同意；结论必须实测，不接受凭印象；镜像只需在 opencode 换代时更新组件。
