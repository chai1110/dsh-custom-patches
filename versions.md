# 版本追踪表（Version Tracking）

记录每个官方版本下，本补丁集是否可用，以及官方是否已内置我们的功能。

> ⚠️ **2026-10-30 起只支持桌面版（Electron）**：CLI / 网页端 / VS Code 相关脚本（`install-dsh-custom.sh`、`apply-dsh-patches.sh`、`patch-all.sh`、`check-update.sh`、`tools/dsh-patch.mjs`）已全部退役。
> 下文提到的这些命令只在**旧 tag** 里仍然存在；最新的 `main` 与 `v0.2.1-rc.5` 及以后只有 `desktop/windows/` 与 `desktop/macos/` 两条链。

> **版本管理方式**：每个已适配的 DSH 版本对应**一个 git tag + 一个同名快照分支**（tag `vX` ↔ 分支 `version/X`，两者指向同一提交），tag 内补丁为该版本专用。桌面版用户直接跑 `node desktop/windows/apply-desktop-asar-patches.js`。
>
> 已发布的版本：`0.1.0-rc.7` / `0.1.0-rc.8` / `0.1.1-rc.2` / `0.1.2-rc.1` / `0.1.5-rc.1` / `0.1.7-rc.2` / `0.2.0-rc.1` / `0.2.0-rc.2` / `0.2.1-rc.2` / `0.2.1-rc.3` / `0.2.1-rc.5` / `0.2.2-rc.1`（共 12 个）。
> 一致性自查（在仓库目录执行）——**以命令输出为准，不要相信静态描述**：
>
> ```sh
> for t in $(git tag -l | sort -V); do
>   b="version/${t#v}"
>   printf '%-14s tag=%s  分支=%s  %s\n' "$t" "$(git rev-parse --short $t)" \
>     "$(git rev-parse --short $b 2>/dev/null || echo 缺失)" \
>     "$([ "$(git rev-parse $t^{tree})" = "$(git rev-parse $b^{tree} 2>/dev/null)" ] && echo ✅ 一致 || echo ⚠️ 不一致)"
> done
> ```
>
> ⭐ **当前基线是 `main` 分支（目标 `0.2.2-rc.1`）** —— 直接 `git clone` 用 `main` 即可，不必 checkout tag。
>
> 🚨 **2026-12-14：官方发布大版本 `0.3.0-rc.2`（stable feed，灰度 30%），本机已升级安装。
> 该版本浏览器侧 bundle 全部改为压缩单行包**（`client-ui-chat/lib/client.js` 21 行、
> `client-ui-conversation/lib/client.js` 31 行、`api-remotes/lib/client.js` 3 行），
> **9 个行级补丁中仅 1 个（`api-session-controller/lib/index.js`，未压缩）能套上，其余 8 个全部 hunk 失败**。
> 功能盘点：`recallHistory`（↑↓ 历史）**官方已原生内置**；`editLastPrompt`（编辑重发）
> 与 `wholeTurnShadowed`（编辑残留清理）**官方未内置**（全 asar 搜索 0 命中）。
> 当前本机保持**官方原版干净 asar**（MD5 `c2fc8b6d…`），未套残缺补丁；自动更新已禁
> （`app-update.yml` → `https://auto-update-disabled.invalid/`）。
> 编辑功能需按字符串锚点方式重写压缩 bundle 补丁（参考 `wip/0.2.2-rc.2` 的 `tools/rc2-adapt/subst_apply.mjs`），
> **属进行中的移植任务，未完成时不要发布 `v0.3.0-rc.2`**。
>
> 🍎 **macOS 侧（2026-12-14）走的是另一条路：官方原版 + 恢复自动更新**。
> 不打残缺补丁（仅 1/9 可套，且任何改 asar 都要重签、会让 Squirrel 拒绝官方包），
> `app-update.yml` 保持官方值（`feeds/mac-arm64/`、`channel: stable`），官方发版可直接装上。
> 代价：`editLastPrompt`（编辑重发）暂时缺失；`recallHistory`（↑↓ 历史）由官方内置，不受影响。
> 依据用户明确要求：**优先不错过大版本，不为补丁功能禁用更新**。
> 本机已验证：`0.3.0-rc.2` + 官方 Developer ID 签名 + `codesign --verify` exit=0。
> ⚠️ **2026-11-12 实测：官方已把 `0.2.2-rc.2` 从 nightly 回滚**（feed 退回 `0.2.2-rc.1`，
> `releaseDate` 仍是 2026-11-04）。`rc.2` 是灰度 30% 的 nightly，且把浏览器侧 bundle 改成了
> **压缩单行包**（`client-ui-chat` 15,589 行 → 20 行），行级 diff 补丁失效。
> 相关调研与工具留在 `wip/0.2.2-rc.2` 分支，**不要基于该分支的补丁集发布版本**。
>
> 🧭 **适配策略（2026-11-12 起）**：**不再逐个追 nightly**。只在满足下列任一条件时适配：
> ① 官方把它推到 `latest`/`next` 稳定通道；② 有本仓库补丁依赖的功能/接口发生实质变化；
> ③ 用户明确要求。小版本间的纯编号变动一律跳过。
> ✅ **`0.2.2-rc.1` 已于 2026-11-04 占据 nightly 通道**（灰度 30%）。较 `rc.5` 需重打 **2 个补丁**：
> `dsh-agent-loop`（错误对象 `code:` 行被改动，`__stack` 落点迁移）与 `dsh-client-ui-chat`
> （用户消息渲染重构成 `UserStyleBubble` + `renderSlotChain`，原 12 hunk 中 6 个失效，
> 编辑按钮改用「纯 Context」方案重写）；其余 7 个仅为消除偏移而重新生成。9/9 以 `-F0` 零模糊通过。
> ✅ **`0.2.1-rc.5` 已于 2026-10-29 同时占据官方 `latest` 与 `next`**（`alpha` 已跑到 `0.2.2-alpha.2`，不跟）。
> 桌面版走 **nightly** 自动更新，2026-10-29 21:47 实测已升到 `rc.5`；`rc.3`（10-23）/ `rc.4`（10-26）为过渡版。
> 仍在 `0.2.0-rc.2` / `0.2.0-rc.1` 的环境请 **checkout `v0.2.0-rc.2` / `v0.2.0-rc.1`**。
>
> ⚠️ **2026-11-05：macOS ad-hoc 重签必须带官方 designated requirement**，
> 否则 Squirrel 会拒绝安装更新（`code failed to satisfy specified code requirement(s)`，
> 见 `desktop/macos/README.md`）。另注意：`0.2.2-rc.1` 的适配在 `7ac0c1b`，
> **跑脚本前务必先 `git pull`** —— 用旧的 rc.5 补丁集打 0.2.2 会 hunk 失败。
> ⚠️ **0.2.1 是破坏性版本**（typert 描述符改成 keyed map + `strictCodec`、子路径插件不再读自身 `package.json`、
> 第三方兼容改看 `engines.dsh`、输入统计拆 `activity`/`usage`、工具展示 `both` 模式移除、Agent Team 消息直投目标 Inbox、
> `--from-default-profile` 改为替换配置、Azure 供应商统一为 `azure`、headless 不再读已存凭据），
> **补丁集必须重打**：7 个文件 / 16 处 hunk 失败，已在 `rc.2` 全部适配并 9/9 零模糊通过（2026-10-17 实测）；
> `rc.3` 因 typert / UI 二次重构**又重打了一遍**，`rc.4` / `rc.5` 才是零改动沿用。
>
> ✅ **判断补丁是否真的生效，只看「功能标记」**（`tools/patch-markers.tsv`）：一段在官方原版里 0 次出现、
> 打过补丁才出现的字符串。`patch` 的退出码**不可靠**（纯插入型补丁套用后正向 dry-run 仍会成功）。
> 当前 6 个唯一标记：`editLastPromptOnce` / `editLastPrompt` / `session/editLastPrompt` /
> `tailEvent?.type === "user/message"` / `compactionBackoffDelay` / `recallHistory`。
>
> ⚠️ **`TARGET_VERSION` 已随 CLI 链一起退役**（`1e8ba06`），现在脚本里没有版本常量，也就不再有
> 「tag 内常量与 tag 名不符」这类损坏模式。旧的 `install-dsh-custom.sh` 自查命令只对旧 tag 有效，
> 新 tag 上会直接报 `fatal: path ... does not exist` —— **属正常，不是损坏**。
>
> 🕘 **历史事故（2026-09-28 已修复）**：`v0.1.7-rc.2` 曾指向 `d389396`（落后 `main` 11 个提交），
> 其内置脚本仍钉在 `0.1.5-rc.1`，checkout 该 tag 会因版本不匹配直接失败。
> 现已重打为 `main` 的快照。tag 与 `main` 的差距随时可用 `git rev-list --count <tag>..main` 查，本文档不再硬编码该数字。

| 官方版本 | 补丁可用？ | 官方内置「输入历史」？ | 官方内置「编辑重发」？ | 备注 |
|---|---|---|---|---|
| **0.3.0-rc.2** | ⚠️ **仅 1/9 可套（进行中）** | ✅ **官方内置** | ❌ 未内置 | 🚨 大版本 + 压缩单行 bundle，行级补丁失效；编辑功能移植进行中。本机保持官方原版 asar，勿发版 |
| 0.1.0-rc.6 | ✅ 全部可用 | ❌ | ❌ | 最初适配（历史基准） |
| 0.1.0-rc.7 | ✅ 全部可用（ui 需用 `.rc7` 版） | ❌ | ❌ |  |
| 0.1.0-rc.8 | ✅ 全部可用（ui 用 `.rc8` 版） | ❌ | ❌ |  |
| 0.1.1-rc.2 | ✅ 全部可用（ui 用 `.rc2` 版） | ❌ | ❌ | **旧基准**；含压缩重试补丁（`compaction-basic`，见下） |
| 0.1.2-alpha.2 | ❌ 需重打（架构重构） | ❌ | ❌ | **预发布**；host-apiproxy/client-runtime 包消失，见 `ADAPTING.md` 预研记录 |
| 0.1.2-rc.1 | ✅ 全部可用（`.rc1` 版） | ❌ | ❌ | 架构重构版：编辑重发改由 `dsh-api-session-controller` + `dsh-client-ui-chat` + `dsh-api-remotes`（浏览器端方法表冻结副本，必须同步）承载。补丁集在 `version/0.1.2-rc.1` 分支 / tag `v0.1.2-rc.1` |
| 0.1.5-rc.1 | ✅ 全部可套用（已重打，12/12） | ❌ | ❌ | **历史基准（`version/0.1.5-rc.1` 分支）**，已被 0.1.7-rc.2 取代；官方 0.1.5 收编了 `SURFACE_EVENT_TYPES`/`isSurfaceEvent`（`core/session/src/surface.ts`），本补丁已删重复声明。⚠️ 仅静态校验通过（可套用 + `node --check`） |
| **0.2.1-rc.5** | ✅ **补丁集零改动（9/9 直接可用）** | ❌ | ❌ | ⭐ **当前基准（2026-10-30）**。官方 rc.4 / rc.5 未触碰任何锚点区 —— 桌面版 asar（174.30 MB / 16651 个包内文件）上 `patch -F 0` **9/9 零模糊通过**，应用后功能标记 9/9 全绿，16642 个非目标文件逐字节一致。rc.3 的补丁集**无需重打**，只补了白名单（`SUPPORTED`）与三处版本常量。⚠️ 官方更新器会连备份一起清掉（`app.asar.orig` / `.bak-*` 全没了），升级后须重新打补丁并重建回滚点。 |
| **0.2.1-rc.3** | ✅ **9/9 可用（补丁已全部重打）** | ❌ | ❌ | **上一基准**（2026-10-28）。本轮**必须重打，不是零改动**：① 官方把 typert 方法表结构从「数组 + `id: '@…#session/x'`」改成「对象键 `'session/x': {}`」，并为每个方法新增 `description` / `strictCodec` / `jsonSchema` 三个字段 —— `typert.host.js`、`typert.remote-client.js`、`api-remotes/lib/client.js` 三处方法表都要按新形状重写，且必须补 `z.strictObject` 的 strict schema 变体；② `dsh-agent-loop` 的 `user/message` 去重锚点被官方改成 `message.source.kind === "runtime-context"` 的 else 分支，补丁改为挂在 else 分支内；③ UI 侧重构最彻底：新增 `ChatFlow` 一层，`ChatView` / `ChatNodeSeat` / `UserMessageNodeView` 三者 props 全变（`renderMessageImages`/`openFile`/`openSkill` → `renderFactorySlot`/`loadImage`），编辑 UI 需经 `ChatView → slot(conversation.chat.flow) → ChatFlow → ChatNodeSeat → slot(conversation.chat.node) → UserMessageNodeView` 两级 slot 传参；④ ui-conversation 的 composer 字段 `lastMirroredDraft` 被删，`sendHistory` 改挂到 `noticeSeq` 之后。静态校验全过：9/9 干净套用、`node --check` 9/9、功能标记 9/9、asar 重建后 16596 个非目标文件逐字节一致。 |
| **0.2.1-rc.2** | ✅ **补丁集已重打，9/9 零模糊可用** | ❌ | ❌ | **上一基准**（tag `v0.2.1-rc.2`）；2026-10-17 发布，只占官方 `next`（`latest` 仍为 0.2.0-rc.2）。⚠️ **0.2.1 是破坏性版本**，补丁集**不能零改动沿用**：初测 2/9 干净、**7 个文件 / 16 处 hunk 失败**。适配方式：`git merge-file` 三方合并（用「旧官方 = base」反推）把 16 处 hunk 失败压到 10 个冲突块，再逐文件手工解决 —— ① typert 描述符由「数组 + `id/service/namespace/method`」改为「**keyed map + `description` + `strictCodec`**」，`session/editLastPrompt` 条目需按新格式重写并补 `z.strictObject` 严格 schema 助手；② `_page_decorators = [Remote("page")]` 变为多行 `Remote({ name:"page", resources:{...} })`；③ `dsh-agent-loop` 官方新增 `runtime-context` 分支，去重补丁改挂到 `else` 臂（保留官方分支）；④ `client-ui-conversation` 的 `acceptMatch` 签名变成 `(definition, id, match)`；⑤ `client-ui-chat` 的 `UserMessageNodeView` 入参整体重构（`renderMessageImages/openFile/openSkill` → `renderFactorySlot/loadImage`），编辑气泡整块重写。校验：`patch --dry-run -N -F 0 -p1` **9/9 零模糊** + 实套后逐字节等于工作副本 + `node --check` 9/9 + `tools/dsh-patch.mjs --dry-run` 9/9 无 `hunks moved` + 二次运行幂等 + `--restore` 9/9 回到官方原版。**官方未内置我们的功能**（4 个标记在 `*/lib` 全为 0）。依赖侧：`llm-pi-ai` 升级后 `sensenova` 自定义供应商配置 `--dump-config` 仍组装通过（`compat.requiresReasoningContentOnAssistantMessages` + `retryPolicy` + 默认 `sensenova/deepseek-v4-flash` 均保留）。⚠️ 桌面版**尚未重打**：官方桌面端已自动更新到 `0.2.1-rc.1` 并覆盖了旧补丁，且 rc.1 的 asar 与 npm rc.2 存在构建产物级差异（`client-ui-chat` / `client-ui-conversation` 字节不同），需等桌面端自动升到 rc.2 后再按 asar 实抽文件重打 |
| **0.2.0-rc.2** | ✅ **补丁集零改动，9/9 直接可用** | ❌ | ❌ | **上一基准**（tag `v0.2.0-rc.2` / 分支 `version/0.2.0-rc.2`），已被 0.2.1-rc.2 取代；2026-09-29 起同时占据官方 `latest` 与 `next`（**至今仍是 `latest`**）。补丁内容与 rc.1 **完全相同**：npm 树（平铺临时安装）与桌面版 asar 双侧 `patch -F 0` **9/9 零模糊**通过，`node --check` 9/9 通过。官方本轮无锚点区改动；依赖变化：pi-ai 0.85.1 → **0.87.1**（官方注「部分旧模型 ID 被移除」—— 我们的自定义 sensenova 模型块是自备 ID，不受内置目录影响，`--dump-config` 组装校验通过）。
| 0.2.0-rc.1 | ✅ **补丁集零改动，9/9 直接可用** | ❌ | ❌ | **上一基准**（tag `v0.2.0-rc.1` / 分支 `version/0.2.0-rc.1`），已被 0.2.0-rc.2 取代；官方 `next` 频道首个 `0.2.0` 候选版。**官方这次没碰我们任何一个锚点区** —— 实测 `patch -F 0`（**零模糊**）9/9 干净套用，实套 + `node --check` 9/9 通过，端到端跑 `install-dsh-custom.sh -y` 9/9 成功且幂等（二次运行正确识别 9 个标记并跳过）。**无需重打任何补丁。** 依赖闭包只新增 `dsh-experimental-schedule-bundle`（对应「自动化任务改由可选插件包提供」），我们打补丁的 6 个包**全部仍在**。官方在 `dsh-agent-loop` 新增的 `ToolCallRecovery`（修「工具调度异常后对话无法继续」）与本补丁的 `__stack` 诊断 + `user/message` 去重**不是同一件事**，故保留。补丁依赖的运行时 API（`ctx.llm.providerRetryPolicy`、`session.surface.nodes`、`session.eventAt`、`isReplacementSurfaceEvent`）在新版**全部仍存在**。真机运行时验证原记为「尚未做」，2026-09-29 补齐 ✅ **真机运行时验证通过（2026-09-29）**：真机暴露 4 个静态校验查不出的 bug 并已全部修复 —— typert codec `schema:`→`create:`、`surfaceOp` `start/end`→`startSeq/endSeq`、ui-conversation `scanShadowed` 键名（导致重发后旧轮次残留）、安装脚本 Windows 版本检测转义；详见 ADAPTING.md 文末小节。 |
| 0.1.7-rc.2 | ✅ 全部可用（11→9 项） | ❌ | ❌ | **上一基准**，已被 0.2.0-rc.1 取代；官方 `latest` 仍是本版。归档相关补丁（`client-connection` / `workspace` / `client-ui-workspace`）已全部退役：`client-connection` 在 0.1.7-rc.2 适配早期退役（12→11），`workspace` + `client-ui-workspace` 于 2026-09-28 退役（11→9）—— 官方已提供完整链路（归档 + 取消归档 + 侧边栏三态筛选 + 行内恢复 + 搜索恢复 + 归档提示的 undo），我们不再重复实现。适配要点：0.1.7 schema 全面改 lazy `??=` 风格、api-remotes codec 的 `schema:` 改名 `create:`、chat 组件签名重构（ChatNodeSeat/ChatView 新 props、inbox projection）、composer keymap 经 `installDraftKeymap` 薄封装（history recall 需直调 `registerComposerKeymap` 覆盖 arbitrate）。三道校验通过（dry-run 9/9 零失败 + 全新副本套用 + node --check）；运行时验证已通过（2026-09-26：套用后 launchd 服务干净启动、契约探针全绿、session/editLastPrompt 方法存在且形状被接受），并已修复 2 处真机运行时 bug（2026-09-27） |

> **桌面版（DeepSeek Harness Desktop）**：桌面版是 Electron 应用，**不走 npm 安装**，9 个补丁目标全部打包在
> `resources/app.asar` 里。本机实测桌面版 `0.2.0-rc.2` 与 npm `0.2.0-rc.1` / `0.2.0-rc.2` 的补丁集**零改动兼容**（对 asar 内容
> 9/9 dry-run 通过，2026-09-29 已打上并真机验证；npm 树已随后升级到 rc.2 并重套补丁）。安装方式不同：`node desktop/windows/apply-desktop-asar-patches.js`
> （详见 README「🖥️ 桌面版支持」与 `ADAPTING.md` 末节）。两个要点：① asar 内容与 npm tarball 存在**构建产物级
> 差异**（CSS 模块类名哈希、构建机绝对路径），试套必须对 asar 抽出的文件做，不能拿 npm 包推断；
> ② 桌面版**自带自动更新**，更新会覆盖 `app.asar`，届时需重跑脚本（先 `--dry-run`）。
>
> ⚠️ **桌面版 0.2.1 状态（2026-10-17）**：官方桌面端已**自动更新到 `0.2.1-rc.1`**（`app.asar` 121,387,457 → 182,759,178 字节），
> 旧补丁被整体覆盖 —— 实测 5 个功能标记 `recallHistory` / `editLastPrompt` / `session/editLastPrompt` /
> `editLastPromptOnce` / `compactionBackoffDelay` 在运行中的包里全部为 **0 次**（打补丁时为 3 / 11 / 1 / 2 / 2）。
> 这是自动更新的**必然结果**，不是异常。**本轮未重打桌面版**，原因两条：
> ① 桌面 rc.1 的 asar 与 npm rc.2 **不是同一份产物**（`dsh-client-ui-chat/lib/client.js` 594,135 vs 594,185 字节，
> `dsh-client-ui-conversation` 774,060 vs 774,080；而 `dsh-api-remotes` / `dsh-agent-loop` /
> `dsh-api-session-controller/lib/index.js` 逐字节相同），在 npm 树上量出来的适配结果**不能直接套到 asar**；
> ② 等桌面端自动升到 **rc.2** 再按 asar 实抽文件重打，可一次到位、避免按 rc.1 白做一遍。
>
> 📌 **桌面版宿主端口不再是硬编码 19387**：`0.2.1` 起 `dsh-desktop-host/lib/index.js` 的启动参数由
> `["--no-open","--port","19387"]` 改为 `["--no-open","--host","127.0.0.1","--port","0"]`（**动态分配**），
> 实测运行中的宿主监听 `127.0.0.1:55218`，`19387` 已静默且在新宿主文件里出现 **0 次**。
> 脚本里若按 19387 探活/取 token，需改为从进程或日志读取实际端口。
>
> 🍎 **macOS 只保留一个 app（2026-10-30 起）**：`desktop/macos/dsh-desktop-patch.sh` 产出的是**副本**，
> 两个 app 的 `CFBundleIdentifier` 完全相同（`com.deepseek.dsh`），`open "…Patched.app"` 会**直接激活已在跑的
> 官方版**，补丁版进程当场退出 —— 用户看到的一直是官方版，于是误判「补丁没打进去」。改用换位安装：
>
> ```bash
> bash desktop/macos/dsh-desktop-install.sh              # 构建 + 换位
> bash desktop/macos/dsh-desktop-install.sh --no-build   # 只换位
> bash desktop/macos/dsh-desktop-install.sh --rollback   # 回官方版
> ```
>
> 就地改 `/Applications` 里的 asar **不可行**（App 管理保护 → bundle 内部 EPERM，`sudo` 与 `xattr -d` 都被拒），
> 但整个 `.app` 可以移进移出，所以「换位」是唯一单 app 方案。详见 `desktop/macos/README.md`。

> **0.1.5-rc.1 适配要点（详见 `ADAPTING.md` 末节）**：
> - 6 个补丁的锚点需重打（agent-loop / api-remotes / api-session-controller typert.remote-client /
>   client-ui-chat / client-ui-conversation / client-ui-workspace），本质是官方行号漂移与
>   组件参数新增（`usePanelInfo`、`loadImage`、`skillNames`、`uploads`、`attachmentIds` 改名等）。
> - `client-ui-conversation` 的 `SURFACE_EVENT_TYPES` / `isSurfaceEvent` **官方已内置**，
>   已从补丁中删除重复声明，仅保留 `isReplacementSurfaceEvent` + `shadowed` 折叠逻辑。
> - **不存在**「官方已内置」的功能：`editLastPrompt` / `recallHistory` / `sendHistory` /
>   `unarchiveSession` / `message.editPrompt` / `archived-sessions` 在 0.1.5 全部缺失。

---

## 老版本安装

⚠️ **2026-09-28 修正**：本节旧写法（`install-dsh-custom.sh -y <版本号>`）**已失效** —— 当前脚本只接受 `-y`，
传版本号会直接报 `Unknown argument: <版本号>` 并退出。老版本请走 **tag** 路径：

| 官方版本 | 安装方式 |
|---|---|
| **0.1.7-rc.2（最新基线）** | 直接用 `main`：`git clone` 后 `bash install-dsh-custom.sh -y` |
| 0.1.5-rc.1 | `git checkout v0.1.5-rc.1` 后 `bash install-dsh-custom.sh -y` |
| 0.1.2-rc.1 | `git checkout v0.1.2-rc.1` 后 `bash install-dsh-custom.sh -y` |
| 0.1.1-rc.2 | `git checkout v0.1.1-rc.2` 后 `bash install-dsh-custom.sh -y` |
| 0.1.0-rc.8 | `git checkout v0.1.0-rc.8` 后 `bash install-dsh-custom.sh -y` |
| 0.1.0-rc.7 | `git checkout v0.1.0-rc.7` 后 `bash install-dsh-custom.sh -y` |
| 0.1.0-rc.6 及更早 | 无独立补丁文件（仓库自 rc.7 起发布），需先升级官方 |

> 每个 tag 内的 `install-dsh-custom.sh` 已把 `TARGET_VERSION` 钉在该版本上，checkout 后直接 `-y` 即可，
> **不需要也不接受版本参数**。（自查方式见本文档开头那条 `for t in $(git tag -l)` 命令。）

辅助脚本（随 tag 走，同样不接受版本参数）：`bash apply-dsh-patches.sh`（备选安装器）、`bash check-update.sh`（版本检测）。

---

## 检测方法

### 1. 官方是否内置了我们的功能
在官方源码/新版 npm 包里搜索功能标记：
```bash
# 编辑重发
grep -rl "editLastPrompt" node_modules/@deepseek-ai/*/lib/ 2>/dev/null
# 输入历史
grep -rl "recallHistory\|sendHistory\|historyIndexRef" node_modules/@deepseek-ai/*/lib/ 2>/dev/null
```
若无输出 ⇒ 官方未内置，需要保留/继续适配我们的补丁。

> ⚠️ **0.1.2 起的重要提醒**：`editLastPrompt` 这类 @Remote 方法在宿主侧
> （`api-session-controller/lib/index.js` / `typert.host.js`）命中**不代表浏览器端可用**。
> 浏览器端 `remote.session` 方法表来自 `dsh-api-remotes/lib/client.js`（构建期内嵌的
> 各包 typert 模型**冻结副本**，ModuleLoader bundle）。若宿主/协议补丁都命中、但浏览器
> 仍报 `xxx is not a function`，请检查该包是否同步补了（grep `dsh-api-remotes/lib/client.js`）。
> 各包自己的 `typert.remote-client.js` 是纯 ESM 工具产物，**浏览器不加载**，改它不影响运行。

### 2. 补丁是否仍适配新版
用 dry-run 测试是否仍能套上：
```bash
# 对每个补丁，切换到新版目标文件所在目录后：
patch --dry-run -N -p1 < 补丁文件.patch
```
- 全部通过 ⇒ 补丁沿用。
- 有 hunk 失败 ⇒ 需要重新适配（见 `ADAPTING.md`）。

---

## 功能标记对照

| 功能 | 核心标记（grep 用） | rc.1（0.1.2-rc.1）涉及插件 | 旧版（≤0.1.1-rc.2）涉及插件 |
|---|---|---|---|
| 编辑重发 | `editLastPrompt` | api-session-controller（host/client/typert 两端）+ **api-remotes（浏览器端冻结方法表，必须同步）** + ui-chat | host-apiproxy / agent-loop / client-connection / client-runtime / ui-conversation |
| 输入历史 | `recallHistory` `sendHistory` `historyIndexRef` | ui-conversation | ui-conversation |
| agent-loop 去重 | `tailEvent?.type === "user/message"` | agent-loop | agent-loop |
| 压缩自动重试 | `compactionBackoffDelay` `providerRetryPolicy` | compaction-basic（`.rc1`） | compaction-basic（`.retry`） |

> ⚠️ **归档相关标记已不再是「我们的补丁」**：`unarchiveSession` / `archived-sessions` 曾用于补丁校验，
> 但归档相关补丁已于 2026-09-28 **全部退役**（官方已原生提供完整链路）。
> 现在 grep 到 `archiveSession` / `unarchiveSession` 只能说明**官方已内置**，不能再用来判断补丁是否生效。

> ⭐ **机器可读的标记表在 [`tools/patch-markers.tsv`](tools/patch-markers.tsv)** ——
> 上表是给人看的说明，TSV 是给脚本用的单一数据源。`patch-all.sh` / `desktop/macos/dsh-desktop-patch.sh` /
> `check-update.sh` 都读它。**新增或修改补丁时，两处都要更新。**
> 一条命令核对「两面是否都生效」：
>
> ```sh
> bash patch-all.sh --check      # 退出码 0 = CLI 侧与桌面版 9 个标记全绿
> ```

> **压缩自动重试**：官方 `dsh-llm-retry` 的重试只挂在 `agent/request-error`（正常对话请求），压缩（`dsh-compaction-basic` 直接调 `ctx.llm.stream()`）不走该扩展点，429/限流直接失败。本补丁在 `summarizeWithLlm` 内加重试循环，复用 provider 的 `retryPolicy`（maxRetries/retryableCodes/backoff，settings.yaml 已配），并记录 `llm/retry` 会话事件。详见 `ADAPTING.md`。

---

## 桌面版（Electron）

**桌面版是独立的第四个面**，用的是**同一套 `patches/**`**，但要打到签名过的 `app.asar` 里。
完整说明见 [`desktop/README.md`](desktop/README.md)。

| 桌面版版本 | 补丁可用？ | 备注 |
|---|---|---|
| **0.2.0-rc.2** | ✅ **9/9 零 fuzz 套用 + 9 个功能标记全绿** | ⭐ 当前实测版本。`Info.plist` 的 `CFBundleShortVersionString` 与 asar 内 `@deepseek-ai/dsh` 版本**都是 `0.2.0-rc.2`**。 |

**2026-09-29 实测数据（桌面版 `0.2.0-rc.2`）**：

| 项 | 值 |
|---|---|
| 官方 asar | `18d5036b…` · 121,387,457 字节 |
| 补丁版 asar（macOS 模块） | `4286629a…` · 123,850,535 字节（保留原数据区 + 把 9 个新文件追加到末尾） |
| 补丁版 asar（Windows 模块，macOS 分支） | `5360c9e5…` · 121,441,457 字节（就地紧凑重排数据区） |
| 两套实现的等价性 | 从两份产出各抽 9 个目标文件比对，**9/9 逐字节相同** ⇒ 等价（整包 sha256 不同，属打包策略差异，非缺陷） |
| 未改动条目 | **12,964 / 12,964 逐字节一致** |
| 替换条目 | 9 / 9，缺失 0，意外变化 0 |
| 功能标记 | 9 / 9 命中 |
| 可复现性 | 同一脚本两次运行产出的 asar **逐字节相同**（跨脚本不适用，见上） |
| 来源指纹 | 两套实现**都会**写 `.dsh-desktop-patch.json`（`sourceAsarSha256` / `patchedAsarSha256` / `targets`），供 `check-update.sh` 判覆盖 |
| 重签名 | ad-hoc，`valid on disk` + `satisfies its Designated Requirement` |
| 两面一致性 | CLI 侧与桌面版标记计数**逐项相等**（2/2、2/2、1/1、1/1、1/1、1/1、2/2、3/3、11/11） |

**桌面版特有的两个坑**：

1. **走 nightly 自动更新** —— 官方包一更新，补丁就被覆盖。`bash check-update.sh` 会比对
   打补丁时记录的「来源指纹」（官方 asar 的 sha256）并重查功能标记，提示是否要重跑。
2. **与官方版共用 user-data** —— 单实例锁；0.2.0 及更早还叠加固定端口 `19387`，两者不能同时运行。
   补丁版是**独立的一份 app**（默认 `~/Applications/DeepSeek Harness Patched.app`），回滚就是删掉它。

> **Windows 桌面版是独立模块** —— 源码 `desktop/windows/apply-desktop-asar-patches.js`（跨平台，纯 Node），
> 已在 Windows `0.2.0-rc.1` / `0.2.0-rc.2` 实测；**其 macOS 分支 2026-09-29 也已在本机跑通**。
> 交付清单与「合并判据」见 [`desktop/windows/README.md`](desktop/windows/README.md)。

---

## rc.1（0.1.2-rc.1）架构变化与适配说明

0.1.2-rc.1 是**架构级重构**，官方变化概要（详见 `ADAPTING.md`）：

- **被移除的包**：`dsh-host-apiproxy`、`dsh-client-runtime`（我们旧补丁的两个目标包）
- **新架构**：远程网关统一为 `@Remote` 体系（`dsh-api-session-controller` 等），Session 数据 API 从 `events[]` 改为 `seq`/`eventAt()`/`snapshotEvents()`
- **编辑重发迁移**：旧实现走 host-apiproxy/client-runtime，新版走 `dsh-api-session-controller`（host 命令 + client binding + typert 协议两端）+ `dsh-client-ui-chat`（UI 编辑按钮）+ **`dsh-api-remotes`（浏览器端方法表：其 lib/client.js 内嵌各包 typert 模型冻结副本，只补各包的 typert.remote-client.js 无效，必须同步补它）**
- **agent-loop 去重**：改用 `session.eventAt()` 新 API（官方已迁移到该 API，但**去重功能本身官方未内置**）
- **官方已原生实现** `providerRetryPolicy`（dsh-llm 核心），可作对照但我们的压缩重试补丁仍需要（覆盖压缩路径）

rc.1 的 `.rc1.patch` 补丁文件已全部生成并验证可反向卸载（精确匹配当前全局安装）。
2026-09-04 复盘补丁：编辑重发此前"重装后仍失效"，根因是漏补 `dsh-api-remotes`
（浏览器端唯一加载的方法表来源）；已新增 `patches/api-remotes/` 补丁并把
`requestId` 同步进 api-session-controller 的 4 个 `.rc1` 补丁（与已装文件逐字节一致）。
