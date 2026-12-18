# opencode-full 项目记忆（跨对话）

## 记录规则

- 条目格式：`- [YYYY-MM-DD] 分类 | 内容`；每类 ≤20 条，超限移到 MEMORY-archive.md。

## 决策

- [2026-11-12] 决策 | 构建方案：GitHub Actions 云端探测上游 anomalyco/opencode 新 release → 仅 linux/amd64 构建 → 推 ghcr.io/xuyongroger/opencode-full（:<版本> + :latest）。schedule 注释关闭，只留手动 Run workflow。
- [2026-11-12] 决策 | 版本探测不能用 /releases/latest（上游 latest 标记停在 1.19.x，且混有 process-daemon-*/vscode-* release），必须用 releases 列表 → 排除 draft/prerelease → grep 'vX.Y.Z' → sort -V 取最大。
- [2026-12-16] 决策 | serve 原生 TLS 补丁系列落地（单监听）：`patches/tls-v2.5.1.patch`（6 文件：`packages/server/src/process.ts` bind() 有证书时走 node:https createSecureServer；CLI `serve --tls-cert/--tls-key` 成对校验；`OPENCODE_TLS_CERT/KEY` env 兜底在 server-process.ts；listening 日志/localURLs/service 注册文件三处 URL scheme 联动 https）。中途曾实现 `--tls-port` 双监听（主端口留 http 给内网），同日按用户要求**整体回退**，补丁/workflow/README 已恢复单监听纯 https 形态（与首验 run 49795835739 补丁内容逐字节一致），双监听代码不再存在于二进制。默认关闭零影响。workflow 加 `tls` 勾选（默认开），打补丁步骤重构为 newfolder/tls 双系列循环：阶段1 各系列在干净基线上独立前移（循环顶部强制 reset 防补丁互掺，已演练）、阶段2 按序 apply + 分系列 sanity grep；回写 commit 泛化为全家族。上游 #67914 合并后删 tls 补丁退役。
- [2026-12-12] 决策 | 镜像加 `font-wqy-zenhei`（16 MiB）进无头浏览器层：headless shell 默认闭包只带 font-opensans（纯拉丁），实测 `fc-list :lang=zh`=0、中文页面截图 414 字节空白；自检加 font-zh 非空门禁（20 项）。要全量 CJK 字形可换 font-noto-cjk（88 MiB，用户选了便宜的）。
- [2026-12-10] 决策 | workflow 内置补丁自动前移：缺 `newfolder-v<本版>.patch` 时 CI 自动取最高旧版补丁 `git apply --3way`（浅克隆需先 `fetch --depth 1` 旧 tag 才有合并基 blob）→ diff --cached 生成新补丁 → 双验证 → 测试门禁全绿后回写 commit 到 main（permissions 已升 contents: write）；冲突则报错列文件、人工配方兜底。已用 2.4.5→2.4.6 场景本地演练，产物与人工版逐字节一致。今后上游换代说一句"推送编译"即可全自动。
- [2026-11-12] 决策 | 编译链 make g++ python3-dev 默认启用（ARG WITH_TOOLCHAIN=1），传 0 可跳过；用户确认组件只需在 opencode 换代时随 apk 层重建刷新，不加 CACHE_BUST。
- [2026-11-12] 决策 | 包可见性 public 由用户在网页端操作（PAT 无 Packages 写权限，API PATCH 一律 404）。
- [2026-12-17] 决策 | **第三方工具统一装 /opt/tools**：持久卷（宿主 `docker/opencode/tools`，compose rw 挂载），PATH 由 compose environment 前置注入（跨容器重建自动存活）。布局=行业标准「版本名实体 + 短链」（rustup/brew/alternatives 同款）：`/opt/tools/<tool>-<ver>/<bin>` + `ln -sfn` 入口。升级三步：放新版目录 → `ln -sfn <new>/<bin> /opt/tools/<bin>` → `<tool> --version` 验证；回退=反向换链。清理：`ls -l /opt/tools | grep '\->'` 看链接指向，无链接引用的版本目录直接 rm。将来 Rust/wasm 工具（追 2.6.x 时）同约定装这里。
- [2026-12-17] 决策 | **停在 2.5.1，不追 2.6.0**（用户拍板）：2.6.0 是架构重写版，newfolder 补丁失去载体、浏览器 WebUI 需引入 Rust/wasm 工具链，变数太大。补丁系列冻结在 v2.5.1；复评时机=上游 Rust 新 UI 稳定或 PR #66991 适配新架构。今后对 2.6.x 说"推送编译"前必须先复述本条评估。
- [2026-12-08] 决策 | 主镜像 latest 内置无头浏览器 `chromium-headless-shell`（用户拍板：直接进主镜像、不用完整版）。APKINDEX 实测闭包 308 MiB（完整版 chromium 422）；ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-headless-shell + PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1（playwright/puppeteer 自带 glibc 浏览器 musl 跑不了，`npx playwright install chromium` 禁用于本镜像）。构建自检含 `--dump-dom about:blank` 冒烟。
- [2026-12-08] 决策 | opencode v2 本身无内置浏览器（实查 v2.4.5：cli 零 playwright 依赖、core/src/tool 无 browser 工具）；`browser.*` 工具是 plugin-browser 由**接入端**（桌面 App 的 CDP）attach 到会话，跟前端走不跟容器走，用户桌面端/Web 混连导致工具时有时无，属预期。

## 环境坑
- [2026-12-16] 环境坑 | 本运行容器 npm 默认拦 postinstall（install-scripts 审批制）：装带 postinstall 的包要 `npm i <包> --no-save` 后再手动跑其 install.js（全局 -g 装法会被拒）。另外同一 node_modules 里后来 `npm i --no-save` 别的包会把先前的 --no-save 包当 extraneous 剪掉（两次踩坑：bun、js-yaml），多个工具分开目录装或用完立刻补跑 install.js。〔2026-12-17 更新：bun 已预装 /opt/tools，不再需要该绕法；此坑对其他 npm 工具仍有效〕
- [2026-11-30] 环境坑 | /secrets/github 不是裸 token，是 git credential-store 格式（https://user:TOKEN@github.com）；调 API 前要先 sed 提取 TOKEN，直接 Bearer 整个文件会 401。

- [2026-11-12] 环境坑 | git push 走代理 http://192.168.0.2:7800 必须加 `-c http.version=HTTP/1.1 -c http.postBuffer=524288000`，否则 Connection reset by peer。
- [2026-11-12] 环境坑 | ENV TZ 必须放 RUN 之前：musl 下 TZ 为空 date 退回 UTC；自检以 date +%Z = CST 收尾把关。
- [2026-11-13] 环境坑 | 同版本勾 rebuild 不会刷新 apk 组件：BuildKit gha 层缓存 key 不含 Alpine 仓库状态；只有基础镜像 digest 变化（opencode 换代）apk 层才重跑。
- [2026-11-18] 环境坑 | 运行容器可能被重建回官方镜像（组件全丢，workspace 卷与 /secrets 保留）；curl/jq/python 可能不存在，用 busybox wget（--header/--post-data 可用）+ Code Mode fetch 替代；apk 20 包 = 未补齐状态。
- [2026-11-18] 环境坑 | busybox wget 会重编码 302 预签名 URL 导致 Actions 日志下载 401，日志只能靠构建门禁结论；api.github.com 偶发瞬时 401，重试即可。
- [2026-12-08] 环境坑 | 运行容器重建时本地 git 历史可能被打回孤儿快照提交（`ahead 1, behind 30`，rebase 时全文件 add/add 冲突）；修法：`git diff origin/main HEAD > 补丁 && git reset --hard origin/main && git apply`（apply 前先 checkout 会因 diff 假象被删的文件如 patches/*.patch，本次 diff 里 "deleted newfolder patch" 即此假象，勿提交该删除）。
- [2026-11-12] 环境坑 | busybox applet 与真实包重名（less/wget/ps/unzip 等），apk 装真包后 /etc/busybox-paths.d 机制自动顶替；验证要看 --version 不能只看命令存在。

## 结论

- [2026-12-17] 结论 | **bun 1.4.4 已预装 /opt/tools**：官方 musl 构建（bun-v1.4.4 tag，zip 48 MB sha256 校验 OK，对齐 CI 的 BUN_COMPILE_RELEASE），布局 `/opt/tools/bun-1.4.4/bun` + 短链 `/opt/tools/bun`，`bun -e` 冒烟过。以后补丁开发直接用 PATH 里的 bun，**弃用** `npm i bun --no-save + install.js` 老路；镜像与 workflow 零改动。
- [2026-12-17] 结论 | **2.6.0 架构评估（本地实查 tag 9399e28）**：上游 "Goodbye Electron → Rune（Rust+wasm）" 换代——`packages/app`（老 SolidJS WebUI）整删（newfolder 补丁 16 文件中 10 个 app 文件路径不存在，前端无载体；PR #66991 仍 open 且 base 是旧 UI）；WebUI 改为 Rune wasm bundle，`packages/cli/script/app-assets.ts` 编译期从 `OPENCODE_WEB_DIR`（默认 packages/desktop/target/web）嵌入，要产 WebUI 需 Rust+wasm32+wasm-bindgen 全链（官方 release.yml build-web job）；`bun run pack:docker` 与 `--skip-web-ui`（headless，packages/cli/Dockerfile=alpine+单二进制）仍在，bun musl 编译目标（linux-x64-baseline-musl）保留 → server 编译方式不变，但镜像若追 2.6.0 不带 WebUI，浏览器开 4096 无页面（Win 桌面 App 连接不受影响，App 自带 UI）。tls 补丁 3-way 前移冲突仅 3 文件（process.ts/server-process.ts/serve handler），人工可移植。自动前移机制按设计工作：run 50051096280 在打补丁步骤正确拦截（未污染 main），registry latest 未动。
- [2026-12-16] 结论 | TLS 补丁本地验证全绿（v2.5.1）：bun 1.4.4 node 兼容层 node:https server 实测 TLS GET / wss upgrade（含 Sec-WebSocket-Accept 手搓握手）/ SSE 分块无缓冲三项 PASS；源码起 serve e2e 8/8（https /api/info 200、同端口明文 http 被拒、未鉴权 401、单 flag 报错、env 兜底、无参数仍 http 回归）；typecheck server+cli 过、@opencode/server 单测 130 pass 0 fail；tls 与 newfolder 补丁联合 apply 双向顺序均干净（改动零交集）。双系列同时前移的基线隔离已用 famA/famB 合成场景演练通过（补丁纯净 + 同文件上游漂移三方合并 OK）。云端首验通过：run 49795835739（rebuild 2.5.1）全绿，双门禁（新建文件夹 + HTTPS/TLS 四项）实战 OK，新 latest digest b1424266。v2 双监听版复验：typecheck server+cli 过、server 单测 131 ran 0 fail、e2e 17/17（新增双监听 5 项 + tls-port==port 单口回归 + env 三件套）；与 newfolder 联合 apply 双向仍干净（补丁 330 行）。云端二验通过：run 49799874762 全绿（含双监听门禁），latest digest 2876b61f。**同日用户决定撤双监听**：补丁回退至单监听版（与首验内容一致），workflow/README 同步回退；回退版云端重建全绿 run 49803710894，最终 latest digest 0d9e4e23（单端口 4096 纯 https，二进制无 tls-port）。
- [2026-12-12] 结论 | 中文字体版已上线：run 48922679619 全绿，digest c76860aa（919 MiB，latest 随迁）；构建期 font-zh 门禁（fc-list :lang=zh 非空）通过即证明镜像含文泉驿正黑，字体层压缩后仅 +9 MiB。
- [2026-12-10] 结论 | v2.5.1 同步完成（run 48555824232，digest 459472d1，manifest 层合计约 910 MiB，latest 随迁，LABEL=2.5.1）；补丁由并行会话移植（710a622），本会话直用路径构建；另一会话还修了自动前移边界（ea7313a）。自动前移实战待 2.5.2+。
- [2026-12-08] 结论 | opencode 模型目录按类型分视图：`/models` 与 `opencode models` **只列 chat 类型**（image 等非 chat 类型不会出现在选择器，flux 属预期）；查非 chat 模型用 `opencode api GET "/api/model?types=<类型>"`，可加 `location%5Bdirectory%5D=<目录>` 按项目目录求值；服务器 OpenAPI 全文在 `opencode api GET /openapi.json`（Model.Type 枚举、各端点参数都在里面，比文档全）。
- [2026-12-08] 结论 | v2.4.6 同步完成 + 无头浏览器进主镜像（run 48013986902，digest 24fe8440，manifest 层合计约 908 MiB，latest 已随迁，LABEL image.version=2.4.6）；newfolder 补丁前移至 patches/newfolder-v2.4.6.patch（三方合并 16 文件零冲突，方法同 2.4.5 版）。run 19 失败为设计内拦截：上游发 2.4.6 而当时缺补丁。监控脚本坑：Actions runs API 返回 pretty-print 多行 JSON，按行 grep/sed 提取字段必失败，轮询脚本应整体匹配后改用 Code Mode fetch 判状态，别写脆弱 shell 解析。
- [2026-12-05] 结论 | v2.4.5 同步完成（run 47467302249，digest df701356，615 MiB，latest 已随迁）；上游未并入 newfolder，补丁需继续维护。**补丁前移更优方法（优于 README 配方）**：ours=新版本 tag / base=上一版 / theirs=上一版+旧补丁（先 git apply 生成），一次三方合并自动带上 zh/zht 词条与已解决冲突；v2.4.5 实测 16 文件零冲突，补丁见 patches/newfolder-v2.4.5.patch。
- [2026-12-04] 结论 | 功能版流水线全绿落地（词条版 run 47264491758，digest fc61e5aa）：workflow `newfolder`（默认开）云端拉上游 tag → git apply patches/newfolder-v<版本>.patch → bun install + client 生成（git add 暂存）→ 补丁测试（core/server/app 单测 0 fail + protocol/client check:generated + 6 包 typecheck）→ bun 编 linux-x64 baseline-musl 单目标 → Dockerfile overlay 覆盖官方二进制 → 容器内起 serve 实测 fs/mkdir。曾验证测试强化版 run 47262093895（digest c7eb697c，与更早无测试版字节一致=可复现构建）。构建命令要点：OPENCODE_TARGET=linux-x64-baseline-musl、OPENCODE_VERSION、OPENCODE_CHANNEL=latest、BUN_COMPILE_RELEASE=bun-v1.4.4、先 update-models-snapshot.ts 生成快照；runner 用 setup-bun 1.4.4 + node 24。apk-only 退回路径见 opencode-image-apk-only.yml。
- [2026-12-04] 环境坑 | 云端构建三连坑：①musl 二进制在 glibc runner 上不能执行（缺 ld-musl 解释器，--version 冒烟 127），版本门禁必须放 Alpine 容器内；②bun 单文件里前端 JS 压进 app 归档不可 grep（"New folder" 搜不到），只有服务端 JS 明文可 grep，前端功能要运行时实测；③opencode serve 未设 OPENCODE_PASSWORD 会随机生成密码且全部请求 401，鉴权是 Basic auth 用户名固定 "opencode"（OPENCODE_SERVER_PASSWORD 为 legacy 别名）。
- [2026-12-04] 环境坑 | 跑上游 core 包单测：Ripgrep/search 测试 which rg（系统 PATH 优先），GitHub runner 无 rg 且测试内网络被上游供应商守卫拦截 → 必须预装 pinned ripgrep 15.2.0（musl 构建可在 glibc runner 跑）。上游测试主体很稳：v2.4.4+补丁 8024 pass / 0 fail（补装 rg 后）。
- [2026-12-04] 结论 | PR #66991（目录选择器新建文件夹，draft、与 dev 冲突停滞中）移植 v2.4.4 实测：git merge-file 三方合并（base=2204311e, theirs=1fa9910e, ours=v2.4.4）18 文件 17 个干净，仅 packages/core/src/filesystem.ts 2 处小冲突（Interface 的 write 签名 + baseLayer find/read 区被上游重写，mkdir 插入点重叠）；解法机械：保留上游 UnavailableError 版、插回 mkdir 声明与实现。PR 只改了 en.ts，补丁已自补 zh.ts/zht.ts 简繁各 6 条 newFolder 词条（重生成补丁时记得带上）。补丁：patches/newfolder-v2.4.4.patch（apply --check 已验证）；上游原始 diff：patches/pr66991.diff。注意：PR 里 4 个 packages/client 生成文件不能进补丁（旧代生成物与本代生成器输出不一致，git merge-file 干净合并也会被 check:generated 拒），正确做法是补丁剔除它们、CI bun install 后 `cd packages/client && bun run generate` 现算，且生成后必须 `git add -A packages/client` 暂存——check:generated 是「重新生成 vs git 已提交」比对，未提交的生成物会让它必红（暂存后它转而验证生成幂等）。
- [2026-12-03] 结论 | 已构建推送：2.2.7 / 2.3.x / 2.4.0 / 2.4.3 / 2.4.4（2.4.4 现行为词条版 digest fc61e5aa；历史：纯补全版 26470982 → 功能版 c7eb697c）；latest 随最新构建移动，中间小版本跳过不追。构建成功=18 项自检全过（构建期门禁），验证版本不必拉日志：ghcr blobs 里 OCI LABEL `image.version` 即 ground truth。每次 opencode 换代 apk 层重跑、组件随之刷新。
- [2026-12-11] 结论 | v2.5.1 运行容器实测 apk 共 357 包（chromium-headless-shell 依赖闭包占大头）：node 26.13 / python 3.14 / gcc-g++ 15.2 / chromium-headless-shell 158；另有 git-lfs、htop、tree、sqlite、bind-tools、rsync；无 cmake/gdb/bun/ffmpeg CLI；rg 16 是 opencode 自动下载到 ~/.cache/opencode/bin 非 apk 装。（旧 36 包记录为 2.4.6 前状态）
- [2026-11-12] 结论 | 默认镜像可直接编译 C++（g++ 15.2 + musl-dev + libstdc++-dev 自动带入，实测 C++23/OpenMP/-static/make/Python 扩展全过）；cmake/gdb/autoconf 未装属按需项。
- [2026-11-12] 结论 | ghcr 匿名拉取验证：token 端点取匿名 token 后 GET /v2/xuyongroger/opencode-full/manifests/latest 返回 200 = public 生效。

## 待办

- [2026-12-17] 待办 | 复评 2.6.x 跟进时机：上游 Rune Rust UI 稳定（或 PR #66991 适配新架构）后，再决定追版形态（headless 或带 Rust WebUI 工具链）；届时先读结论区 2026-12-17 评估条目。

## 用户偏好

- [2026-12-16] 用户偏好 | TLS 部署定版：opencode serve **单监听纯 https**（内网 `https://192.168.0.5:4096` + 外网 `https://9999.x3322.net:4096`；网络链路=花生壳**仅做免费动态域名解析**，用户有动态公网 IP，家庭路由器端口转发直连 4096，全程无代理/反代/隧道层），`--tls-cert/--tls-key` 即可；不要双监听/http 内网直连方案（曾实现 --tls-port 后按此要求撤除）。

- [2026-11-12] 用户偏好 | 只适配 x86（不构建 arm64）；容器内装东西要先征求同意；结论必须实测，不接受凭印象；镜像只需在 opencode 换代时更新组件。
