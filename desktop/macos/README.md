# macOS 桌面版模块

> 📖 [English](README.en.md) ｜ 上层说明：[../README.md](../README.md)

把本仓库的 9 个功能补丁打进 **macOS 版 DeepSeek Harness 桌面应用**。

---

## 一条命令

```bash
# 从仓库根目录执行
bash desktop/macos/dsh-desktop-patch.sh
```

| | 默认路径 |
|---|---|
| 源（**只读，不动**） | `/Applications/DeepSeek Harness.app` |
| 目标（产出） | `~/Applications/DeepSeek Harness Patched.app` |

自定义：

```bash
bash desktop/macos/dsh-desktop-patch.sh "/Applications/DeepSeek Harness.app" "$HOME/Applications/DSH Patched.app"
bash desktop/macos/dsh-desktop-patch.sh --help    # 打印脚本头部说明
```

---

## ⭐ 只保留一个 app（推荐）

上面的脚本产出的是**副本**，于是机器上会有两个 app。这不只是「多一个文件」的问题，
而是会真的踩坑 —— 两个 app 的 `CFBundleIdentifier` **完全相同**（都是 `com.deepseek.dsh`）：

- macOS 按 bundle id 认 app，`open "…Patched.app"` 会**直接激活已在跑的官方版**，
  补丁版进程当场退出。你看到的还是官方版，于是以为「补丁没打进去」。
- 两者还共用同一个 user-data 目录（单实例锁），本来就只能开一个。

如果你只想要**一个 app**（官方路径、官方名字、双击即开、带补丁），用换位安装：

```bash
# 先完全退出 DeepSeek Harness（⌘Q）
bash desktop/macos/dsh-desktop-install.sh
```

它做的事：在 `~/Applications` 造补丁版 → 把 `/Applications` 现有 app 整个挪到
`~/Documents/dsh_data/backups/DeepSeek Harness.app.original-<时间戳>.app` → 把补丁版挪进
`/Applications` 占回官方路径 → 校验签名与标记。

```bash
bash desktop/macos/dsh-desktop-install.sh --no-build     # 补丁版已存在，只做换位
bash desktop/macos/dsh-desktop-install.sh --resign-only  # 只补官方 DR，不重新打补丁
bash desktop/macos/dsh-desktop-install.sh --rollback     # 回到最近一次备份的官方版
```

> **为什么不「就地改 `/Applications` 里的 asar」？**
> macOS 13+ 的「App 管理」保护会给 `/Applications` 下的第三方 app 打上
> `com.apple.provenance` / `com.apple.macl` 扩展属性。实测结果是：
> **bundle 内部完全不能写**（普通用户 EPERM、`sudo` 也不行、`xattr -d` 也被拒），
> **但整个 `.app` 可以移进移出**。所以「换位」是唯一可行的单 app 方案。
>
> 换位后签名会变：用自签证书时 DR 稳定，TCC 已授予的权限可继续复用；ad-hoc 时每次都要
> **重新授权**辅助功能 / 屏幕录制 / 完全磁盘访问（TCC 记录跟着签名走）。官方 nightly 更新仍会覆盖 `app.asar` 清空补丁，
> 届时重跑一次 `dsh-desktop-install.sh` 即可。

---

## 前置条件

| 依赖 | 说明 |
|---|---|
| macOS | Apple Silicon 或 Intel 均可，脚本不区分架构 |
| Node.js | 任意近期版本；只用标准库，无 npm 依赖 |
| `patch` | macOS 自带（`/usr/bin/patch`） |
| `codesign` | macOS 自带（Xcode Command Line Tools；系统自带版本足够） |
| 官方桌面版 | 装在 `/Applications/DeepSeek Harness.app` |

---

## 脚本内部（6 步）

| 步骤 | 做什么 | 失败时会怎样 |
|---|---|---|
| 1/6 克隆 | `cp -c -R`（APFS 写时复制，秒级、不占额外磁盘）；非 APFS 自动退回 `cp -R` | 目标目录已存在则先删除；**拒绝**把目标设在 `/Applications` 下 |
| 2/6 抽取 | 用 `../dsh-desktop-asar.mjs cat` 从 asar 里取出 9 个目标文件 | asar 路径找不到即报错（提示 `ASAR_REL` 可能已变） |
| 3/6 打补丁 | `patch -N -F 0 -p1`，**零 fuzz**；产生 `.rej` 即中止 | 中止，**不会**碰目标 app |
| 4/6 改写 | 只替换这 9 个条目，其余字节原样保留 | 工具内部有键序安全检查，不通过即拒绝改写 |
| 5/6 校验 | 逐条目比对 + **9 个功能标记核对** | 任一标记未命中 → **放弃写入**，目标 app 保持原样 |
| 6/6 重签 | 优先用自签证书 `DSH Local Code Signing`（DR 稳定 → TCC 授权持久）；无证书时 ad-hoc + 官方 DR。保留 hardened runtime + 原 entitlements，去 quarantine | 报错退出（此时 asar 已替换，重跑一次即可） |

**安全设计**：第 3、5 步任何一环失败，都不会留下「半成品」的 app —— 要么完整可用，要么原样未动。

---

## 产出长什么样

以 2026-09-29 在 DSH 桌面版 `0.2.0-rc.2` 上的实测为例：

```
源: .../app.asar
  大小 121387457  headerBufLen 3393616  dataStart 3393624  数据区 117993833
  dsh-api-session-controller/lib/index.js   offset 12831083 -> 117993833   size 124151 -> 127574
  ...
新 dataStart 3393632（偏移 8），追加 2463070 字节
输出 .app.asar.new  123850535 字节  ✓

未改动且哈希一致: 12964 / 12964
预期替换: 9 / 9
缺失: 0   意外变化: 0
✅ 通过：只有预期条目被替换，其余全部字节一致
```

- **未改动的 12,964 个条目逐字节一致** —— 这是「最小爆炸半径」的直接证据。
- 数据区从 117,993,833 → 120,456,903 字节（只多了被替换文件的增量 2,463,070）。
- 原数据区**原样保留**（旧内容仍在，只是不再被索引），所以 asar 体积只增不减 —— 这是刻意的取舍：
  换来的是「其余条目一个字节都不用动」，比重新打包安全得多。

---

## 重签名细节

改动 asar 后**必须**重签，否则 macOS 会拒绝启动（代码签名封印了 `Resources`）。

| 项 | 值 |
|---|---|
| 签名方式 | **优先自签证书 `DSH Local Code Signing`**（见下节，TCC 权限持久）；无证书时回退 ad-hoc（`--sign -`） |
| 保留 | `--options runtime`（hardened runtime）+ 原 entitlements（4 项：`cs.allow-jit`、`cs.allow-unsigned-executable-memory`、`cs.disable-library-validation`、`device.audio-input`） |
| 结果 | 自签：`Authority=DSH Local Code Signing`、DR = `identifier … and certificate root = H"8288bca…"`；ad-hoc：`Signature=adhoc`、`TeamIdentifier=not set` |
| **不需要**改 `Info.plist` | Electron 的 `EnableEmbeddedAsarIntegrityValidation` 保险丝实测为 `0`，asar 内容变了不会被拒绝，因此 `ElectronAsarIntegrity` 不必同步 |

> 为什么 ad-hoc 就够：Electron 用该保险丝自行校验 asar 完整性，与 macOS 的代码签名是两套机制。
> 保险丝关着 → 改完 asar 只要让 macOS 的签名重新生效（ad-hoc 即可）就能跑。

### 签名方式决定 TCC 隐私权限是否持久（2026-11-18）

macOS 的隐私授权（完全磁盘访问 / 文稿 / 桌面 / 下载）把每条记录绑定到 app 的
**designated requirement（DR）**，每次启动都拿它校验当前进程，匹配才复用已有授权。
DR 一变，系统就当成全新 app，于是「明明勾了完全磁盘访问还是反复弹窗」。

| 签名方式 | DR 长什么样 | TCC 行为 | 自动更新 |
|---|---|---|---|
| **自签证书（推荐）** | `identifier "com.deepseek.dsh" and certificate root = H"<证书哈希>"` | ✅ 稳定，授权一次长期有效，重装补丁也不用重授权 | ❌ Squirrel 拒绝官方包 |
| ad-hoc + 官方 DR | `anchor apple generic … leaf[subject.OU] = NAN929V4UM` | ❌ ad-hoc 进程满足不了（`codesign -v -R` 实测 `exit=3`），每次启动都判成新 app | ✅ 放行 |
| ad-hoc 默认 | `cdhash H"<当前二进制>"` | ⚠️ 能匹配，但每次重签就失效 | ❌ 拒绝 |

本机用的是自签证书 **`DSH Local Code Signing`**：证书和私钥在
`~/Library/Application Support/dsh-codesign/`（`dsh.key` / `dsh.crt`），
已导入登录钥匙串并设为信任，有效期到 2036-11。脚本会自动检测并使用它，
没有证书时才回退到 ad-hoc + 官方 DR。

> ⚠️ 证书或私钥丢了就没法复现同一个 DR，已授予的 TCC 权限会再次失效。
> 备份 `dsh.key` + `dsh.crt` 即可；换机器时导入同一份、再 `add-trusted-cert` 就行。
>
> 本机自动更新已禁用（`app-update.yml` 的 url 指向 `127.0.0.1:1`），
> 所以自签证书不影响任何东西。若以后要恢复自动更新，得换回 ad-hoc + 官方 DR，
> 代价是权限弹窗重新出现。

### ⚠️ 自动更新与 designated requirement（2026-11-05 修复）

旧版脚本重签时没有指定 designated requirement，ad-hoc 签名的 DR 会退化成
`# designated => cdhash H"<当前二进制>"`。Squirrel.Mac 安装更新时会用**当前运行 app** 的 DR
去校验**下载的官方包**（`SecStaticCodeCheckValidityWithErrors`），于是必然报：

```
Could not install the update. Please try again later.
Code signature at URL …/update.XXXXXX/DeepSeek Harness.app/ did not pass validation:
code failed to satisfy specified code requirement(s)
```

**修复**：重签时用 `codesign -r desktop/macos/official-designated-requirement.txt`
显式嵌入官方 DR（`identifier "com.deepseek.dsh"` + `anchor apple generic` +
`certificate leaf[subject.OU] = NAN929V4UM`，取自官方 `0.2.2-rc.1` 包）。
官方新包满足这条要求 → 校验放行。实测对照：

| 当前 app 的 DR | 用它验官方 0.2.2 包 | 结果 |
|---|---|---|
| ad-hoc 默认的 `cdhash H"9049de6a…"` | `codesign -v -R '=cdhash …'` | `exit=3`，`code failed to satisfy specified code requirement(s)` |
| 显式写入的官方 DR | `codesign -v -R '=identifier … and …'` | `exit=0` 放行 |

`codesign --verify` 会提示 `does not satisfy its designated Requirement` —— 这是预期的
（ad-hoc 没有官方证书），退出码仍为 0，不影响运行；Squirrel 只**读取**当前 app 的 DR，
并不要求当前 app 满足它。

已经装好的旧补丁版不用重新打补丁，只补签名（脚本把 app 整体移出 `/Applications`
到临时目录重签、再移回，全程仍只有一个 app）：

```bash
# 先完全退出 DeepSeek Harness（⌘Q）
bash desktop/macos/dsh-desktop-install.sh --resign-only
```

> ⚠️ 放行之后官方包会覆盖 `app.asar` 清空补丁，届时重跑 `dsh-desktop-install.sh` 即可补回。
> 补丁按版本适配：`0.2.2-rc.1` 的适配已在 `7ac0c1b` 完成（9/9 零模糊通过，本地复测
> 22096/22096 未改动条目哈希一致、9 个标记全命中）。**务必先 `git pull`** —— 拿旧的 rc.5
> 补丁集打 0.2.2 会在 `dsh-api-session-controller/lib/index.js` 出现 hunk 失败。

---

## 功能标记核对

脚本第 5 步会逐个核对（官方原版 0 次命中、打过补丁 ≥1 次命中才算通过）：

| 目标文件 | 标记 | 官方原版 | 打过补丁 |
|---|---|---|---|
| `dsh-api-session-controller/lib/index.js` | `editLastPromptOnce` | 0 | 2 |
| `dsh-api-session-controller/lib/client.js` | `editLastPrompt` | 0 | 2 |
| `dsh-api-session-controller/lib/typert.host.js` | `session/editLastPrompt` | 0 | 1 |
| `dsh-api-session-controller/lib/typert.remote-client.js` | `session/editLastPrompt` | 0 | 1 |
| `dsh-api-remotes/lib/client.js` | `session/editLastPrompt` | 0 | 1 |
| `dsh-agent-loop/lib/index.js` | `tailEvent?.type === "user/message"` | 0 | 1 |
| `dsh-compaction-basic/lib/index.js` | `compactionBackoffDelay` | 0 | 2 |
| `dsh-client-ui-conversation/lib/client.js` | `recallHistory` | 0 | 3 |
| `dsh-client-ui-chat/lib/client.js` | `editLastPrompt` | 0 | 11 |

手动核对单个文件：

```bash
ASAR="$HOME/Applications/DeepSeek Harness Patched.app/Contents/Resources/app.asar"
node desktop/dsh-desktop-asar.mjs cat "$ASAR" "dsh/node_modules/@deepseek-ai/dsh-client-ui-conversation/lib/client.js" | grep -c recallHistory
```

> 这一节是**文件级**核对（证明 asar 里的字节被改了）。要看运行时是否真的下发这些改动，
> 用下一节的「无头运行时验证」。

---

## 无头运行时验证（推荐，可脚本化）

上一节只证明「asar 里的**文件**被改了」，**不证明运行时真的会把它下发出去**。
下面这套流程把补丁版 asar 抽出来、用隔离的 `DSH_HOME` + 备用端口把桌面 host 真跑起来，
再抓它**实际下发**的客户端 bundle 核对标记 —— 全程不需要 GUI，也不碰正在运行的官方版。

### 1. 抽取 asar

asar 头布局是 `[UInt32 4][UInt32 headerSize][UInt32 jsonSize][JSON…]`，数据区起点 = `8 + headerSize`。
`dsh-desktop-asar.mjs cat` 只能取单个文件，跑 host 要整棵树，所以得自己抽。两个坑：

- **JSON 头在偏移 16，不是 12**（前面还有一层 Pickle 长度字段）
- 头部里标了 `"unpacked": true` 的条目**不在 asar 内**，必须另外从 `app.asar.unpacked/` 补过来。
  原生 `.node` 绑定全在那里，缺了会在 boot 时报 `No usable native binding found for node-addon-require-builtin-…`

### 2. 跑 host

Electron 主进程按固定参数 spawn 它（见 asar 内 `lib/main.js`）：

```bash
node --expose-internals \
  <runtimeDir>/node_modules/@deepseek-ai/dsh-desktop-host/lib/index.js \
  <runtimeDir> <profileDir> <app>/Contents/Resources/runtime/primary-runtime
```

- `runtimeDir` = 抽出来的 `dsh/` 目录；`profileDir` = `<DSH_HOME>/profiles/desktop`
- **0.2.0 及更早**：host 里端口是**硬编码 19387** 的，与在跑的官方版冲突 —— 验收时改抽取副本里那一处
  （只改副本，不动 asar）
- **0.2.1 起（2026-10-17 实测）**：端口**不再硬编码** —— `dsh-desktop-host/lib/index.js` 的启动参数已变为
  `["--no-open","--host","127.0.0.1","--port","0"]`（动态分配），`19387` 在新宿主文件里出现 **0 次**。
  本机运行中的宿主落在 `127.0.0.1:55218`。**验收时不要再去改端口**，改为从 stdout 的
  `dsh web: http://127.0.0.1:<port>/?token=…` 里读实际端口；若脚本按 19387 探活/取 token 会直接失败。
  好处：与官方版不再抢端口，只剩 user-data 单实例锁的冲突。
- 必须用**隔离的 `DSH_HOME`**，否则会写到你真实的桌面 profile
- ⚠️ 桌面 profile 被 Electron 独占：`dsh --profile desktop` 会直接报
  `profile "desktop" is managed exclusively by the Electron application`，所以只能走 host

### 3. 核对下发的 bundle

启动后 stdout 会打印 `dsh web: http://127.0.0.1:<port>/?token=…`。首页 HTML 里有 **73 处**
`plugins/??<pkg>/client.js,…&rev=<hash>` 形式的 URL，**原样**请求即可 ——
服务端按 `pathname + search` 精确查表，**多带一个参数（哪怕只是 `&token=`）就会 404**：

```bash
curl -s "http://127.0.0.1:<port>/plugins/??@deepseek-ai/dsh-client-ui-chat/client.js,…&rev=<hash>" \
  | grep -c editLastPrompt
```

两个容易踩的坑：

- **必须先把 HTML 实体 `&amp;` 还原成 `&`**。73 处里有 3 处是转义写法（`…client.js&amp;rev=…`），
  直接拿去请求会 404；解码后这 3 处与另外 3 条**本来就是同一个 URL**，去重后是 **70 条**。
- 首页要带 `?token=` 并**保留 cookie**（首次请求 303 跳到无 token 的路径，不带 cookie 就会 401）。

实测结果（2026-10-16，DSH `0.2.0-rc.2`，补丁版 asar）：

- **70 条不同 URL，70/70 HTTP 200，合并 22,887,506 字节**
- 命中补丁标记的只有 6 条 bundle：

| 序号 | 大小 | 含包数 | 首个包 | `recallHistory` | `editLastPrompt` | `session/editLastPrompt` |
|---|---|---|---|---|---|---|
| 1 | 10,472,541 | 57 | `dsh-client-product-analytics` | 3 | 16 | 0 |
| 2 | 929,602 | 9 | `dsh-session-log-export` | 0 | 12 | 1 |
| 33 | 721,911 | 1 | `dsh-client-ui-conversation` | 3 | 4 | 0 |
| 35 | 570,299 | 1 | `dsh-client-ui-chat` | 0 | 12 | 0 |
| 64 | 514,502 | 1 | `dsh-api-remotes` | 0 | 10 | 1 |
| 67 | 144,815 | 1 | `dsh-api-session-controller` | 0 | 2 | 0 |
| | | | **合计** | **6** | **56** | **2** |

另两个标记在客户端 bundle 里是 0，这是**正常的**：

| 标记 | 命中 | 为什么是 0 |
|---|---|---|
| `editLastPromptOnce` | 0 | 只存在于 **host 侧** `dsh-api-session-controller/lib/index.js` |
| `compactionBackoffDelay` | 0 | 只存在于 **host 侧** `dsh-compaction-basic/lib/index.js` |

> 别因为它们查不到就判定补丁失效 —— 客户端 bundle 里本来就不该有它们。

> 📌 本节数字曾于首次记录时写成「73 条 / 34,329,979 字节 / 9 / 72 / 3」，那是把上面那 3 条
> HTML 转义副本当成独立 URL **重复抓了一遍**（多出的正是 10,472,541 + 929,602 + 40,330 =
> 11,442,473 字节）。上表是去重后的口径。

### 4. 确认供应商配置生效

桌面 profile 的 `cordis.patch.yml` 里那份 SenseNova 配置，用组合配置导出验证：

```bash
mkdir -p /tmp/probe/profiles/deskcheck
cp ~/.dsh/profiles/desktop/package.json ~/.dsh/profiles/desktop/cordis.patch.yml /tmp/probe/profiles/deskcheck/
DSH_HOME=/tmp/probe node <runtimeDir>/node_modules/@deepseek-ai/dsh/lib/bin.js \
  --profile deskcheck --dump-config | grep -A12 'sensenova'
```

应能看到 `llm-pi-ai.providers.sensenova`（含 `compat` 两项修正与 `retryPolicy`），
以及 `agent-default-model` 的 `provider: sensenova` / `model: deepseek-v4-flash`。

---

## 手动验收（GUI，最后一道）

无头验证过了，仍建议人眼确认一次交互：

1. `open "$HOME/Applications/DeepSeek Harness Patched.app"`
2. 随便发一条消息，等它回复完
3. **① 撤回**：把光标放在输入框里（不要有文字），按 **↑** —— 应调出上一条已发送的消息
4. **② 编辑**：鼠标移到**最后一条用户消息**上 —— 应出现 **✏️ 编辑**入口，改完可重新生成
5. **③ 压缩重试**：这条不好手动造，跳过；由 `patches/compaction-basic` 的标记核对覆盖

> ⚠️ 补丁版与官方版**共用同一个 user-data 目录**（单实例锁；0.2.0 及更早还叠加固定端口 `19387`），
> 验收前请先退出官方版。

---

## 回滚

```bash
rm -rf "$HOME/Applications/DeepSeek Harness Patched.app"
```

官方原版从未被修改。`/Applications` 里的官方版如需恢复，重装一次即可。

---

## 常见问题

| 现象 | 原因 / 处理 |
|---|---|
| `补丁未能零 fuzz 应用` | 官方桌面版升级了，代码变了。按 [`../../ADAPTING.md`](../../ADAPTING.md) 重新适配 `patches/` |
| `找不到 .../Contents/Resources/app.asar` | 官方改了 app 布局。更新脚本顶部的 `ASAR_REL` |
| `work: unbound variable` | 已在 2026-09-29 修复（`local` 多变量赋值的 bash 坑）。请更新仓库 |
| 打不开 app / 提示已损坏 | 重签名未完成。重跑一次脚本；仍失败则看第 6 步的 `codesign --verify` 输出 |
| 两个 app 不能同时开 | 设计如此（共用 user-data + 单实例锁；0.2.0 及更早还叠加固定端口 19387） |
| 打完补丁没有编辑按钮 | 先确认第 5 步 9 个标记全绿；再确认打开的是**补丁版**而不是官方版 |
| 夜间更新后补丁消失 | 桌面版走 nightly 自动更新，**官方包每次更新后重跑本脚本**；跑一次 `--dry-run` 就能确认 |
| `Info.plist` 里的 `ElectronAsarIntegrity` 哈希和实际 asar 对不上 | **不是问题，无需处理** —— 该保险丝实测为 `0`，Electron 不校验。见上面「重签名细节」 |

---

## 相关

- 上层总说明：[../README.md](../README.md)
- Windows 模块（待贡献）：[../windows/README.md](../windows/README.md)
- 适配新版流程：[../../ADAPTING.md](../../ADAPTING.md)
