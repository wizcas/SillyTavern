# 升级方案：1.16.0 → 1.19.1（上游）

> 调研分支：`sync20261204`（从 `release` 切出，未做任何改动）
> 调研时间基准：`upstream/release` = `82b64a45c` (1.19.1, 2026-11-19)

## 1. 版本差异概览

| 项 | 值 |
| --- | --- |
| 当前版本 | `1.16.0`（tag `e3b866b5d`） |
| 目标版本 | `1.19.1`（`upstream/release` `82b64a45c`） |
| 上游提交数 | 325 |
| 跨越版本 | 1.17.0 (2026-03-28) → 1.18.0 (2026-05-03) → 1.19.0 (2026-09-14) → 1.19.1 (2026-11-19) |
| 改动规模 | 346 文件，+26301 / -5960 |

按目录：

| 目录 | 改动 | 说明 |
| --- | --- | --- |
| `public/scripts/` | +12449 / -3100 (162 文件) | 主体，含新 provider、ActionLoader、MessageFormatter |
| `src/endpoints/` | +2267 / -596 (31 文件) | 新增 `nanogpt.js`、`backends/google-models.js` |
| `public/locales/` | +2081 / -510 | 由 i18n workflow 生成，勿手改 |
| `tests/` | +3700 | 大量新增单测（jest） |
| `public/script.js` / `index.html` | +996 / -550 | 结构变动较大 |
| `src/private-request-filter.js` | +263（新文件） | SSRF 防护 |
| `src/git/client.js` | +138（新文件） | isomorphic-git 后端 |
| `src/middleware/userCss.js` | 新增 | user.css 改为由 data 根提供 |
| `default/config.yaml` | +74 / -4 | **见 §4.1 数据迁移** |

## 2. Fork 自有改动盘点

用 `git merge-base --is-ancestor` 逐提交比对，**fork 独有提交只有 3 个**：

| 提交 | 内容 | 结论 |
| --- | --- | --- |
| `dfdbc312b` | `AGENTS.md` | **保留**（无冲突，也要更新内容，见 §7） |
| `140657091` | `job-close-stale.yml` 注释掉 `schedule` | **保留**，但会与上游冲突，见 §5 |
| `30383b50b` | `pm.sh`、`set-git-ssh-key.sh`、`setup-nginx-sillytavern.sh` | **保留**（纯新增文件，无冲突） |

### 已在上游落地的"伪冲突"提交（可直接吃上游）

这些提交虽然 `1.16.0..HEAD` 的 diff 里有，但其实是在 `staging` 上被 fork 后又随上游进来，**上游已有等价或更新版本**，merge 时会显出 diff 但可安全取上游：

- `467264729` NanoGPT Claude 前缀模型缓存判定 → 上游 NanoGPT 逻辑已整体重写（`chat-completions.js` 中已无该分支）
- `3efe809d2` `isValidImageUrl` nullish guard → 上游 `group-chats.js:858` 实现完全相同
- `d118eee01` npm trusted publishing（`permissions: id-token`）→ 上游 1.19 已自带
- 6 个 `Fix npm audit`（`package-lock.json` / `tests/package-lock.json`）→ **直接丢弃，用上游 lockfile 重新 `npm ci`**
- `7ffb28f75` 版本号 bump → 上游 1.19.1 已更新

**结论：fork 真正需要手工维护的只有 AGENTS.md + 3 个运维脚本 + 1 行 workflow 注释。**

### 历史遗留但已不在 HEAD 的自定义（无需处理）

- `d1716e4ce` "disable fsync for settings"（`sync20260104` / `sync20260305` 分支）→ 当前 `release` 早就不包含它，`src/endpoints/settings.js:205` 仍是标准 `writeFileAtomicSync`。如果这个优化还想保留，需要**重新打补丁**（见 §6 可选）。
- `8fb5377bc` "update node mem limit"（改 `start.sh` 拼 `--node-args`，这本就是错误用法，pm2 参数不能传给 node）→ 已不在 HEAD，建议**不要恢复**。

## 3. 上游关键变更（影响运行/兼容）

### 3.1 运行时要求

- **Node ≥ 20**（`a608b3451`），`package.json` `engines` 从 `>= 18` 改为 `>= 20`；CI 用 Node 24。
- `npm run init` 新增（`node src/server-init.js`），只做 `addMissingConfigValues`，Docker 构建期调用。
- 新增依赖：`agent-base`、`fflate`、`isomorphic-git`、`js-sha256`；`chevrotain` 11.1→11.2、`dompurify` 3.2.6→3.4.2、`handlebars` 4.7.8→4.7.9、`lodash` 4.17.21→4.18.1、`multer` 2.0.2→2.1.1、`simple-git` 3.28→3.33、`webpack` 5.98→5.105、`yaml` 2.8.1→2.8.3、`yauzl` 3.2.0→3.2.1；devDeps 新增 `typescript`，移除 `@types/*` 若干。

### 3.2 后端

| 变更 | 影响 |
| --- | --- |
| 新增 `src/private-request-filter.js`（`config.yaml` `privateAddressWhitelist.*`） | 默认 `enabled: false`，不改配置无行为变化 |
| 新增 `src/middleware/userCss.js` + `migratePublicOverrides()` | `public/css/user.css` 与 `public/error/*.html` 迁到 `data/_css`、`data/_errors`，**启动时自动迁移并删除旧文件** |
| `initializeAllUserMetadata()` 从启动流程移除 | 图片元数据改为懒加载，首次访问变慢 |
| `http/https.globalAgent` keepAlive（`enableKeepAlive: false`） | 默认行为与旧版一致 |
| 登录失败限流（basic auth / 账号登录/找回/重置，各 5 次） | 本地单用户无影响 |
| `forwardedHeaders.{xRealIp,xForwardedFor,cfConnectingIp}` | **替代**旧的 `enableForwardedWhitelist` 语义，`rateLimiting.preferRealIpHeader` 注释同步更新 |
| `sso.trustedProxies` 新配置 | 默认 `::1` / `127.0.0.1` |
| `performance.requestCompression.*` | 默认 `enabled: false` |
| `backups.allowFullDataBackup: true` | 新功能 |
| `src/git/client.js` + `extensions.gitBackend` 配置 | 扩展安装改用 isomorphic-git |

### 3.3 前端（需注意的破坏面）

- **内置扩展改为 manifest hook 机制**（`f3521e700`、`737cb95ad`）：manifest 增加 `"hooks": { "activate": "init", "clean": ... }`。`activateExtensions()` 仍会注入 `<script>`，但**不再自动执行 `activate` hook**，改为 `callExtensionHook(name,'activate')` 从模块里取同名导出并调用。侧效应式入口（`<script>` 执行即初始化）仍然工作，所以**第三方扩展不会被立即打断**，但 `disable`/`clean` 生命周期只对声明了 hooks 的扩展生效。
- **`showLoader()` / `hideLoader()` 弃用**（`45009cd0e`），改用 `action-loader.js` 的 `loader.show()`；旧函数是 thin wrapper，暂时可用。
- **实验性宏引擎默认开启**（`f5b1f913f`，`power_user.experimental_macro_engine` 默认值 `false` → `true`）。
- **移除废弃 STscript**（`276a0c212`）：`/lock` 变 `/persona-lock` 的别名、`/listinjects` `/listvars` 的 `format` 参数被删。本机 `data/default-user/QuickReplies/Default.json` 未使用这些命令，风险低。
- **新增事件类型**：`PERSONA_CREATED/UPDATED/RENAMED/DELETED`、`PERSONA_CHANGED`、`CHAT_RENAMED`、`TTS_JOB_STARTED/AUDIO_READY/JOB_COMPLETE`、`ITEMIZED_PROMPTS_LOADED/SAVED/DELETED`。无事件被移除。
- 新增 `MessageFormatter`（消息渲染前钩子）、NanoGPT provider、MiniMax 作为 chat completion provider、DeepSeek V4、Claude Opus 5/Sonnet 5/Fable、GPT-6 Astra 等模型。
- `.eslintrc.cjs` 增加约 20 条格式规则，`tests/.eslintrc.cjs` 也变了 → 升级后 `npm run lint` 会报一批历史格式错误。

## 4. 数据迁移清单

### 4.1 `config.yaml`（自动）

`addMissingConfigValues()` 在**每次启动**都会把 `default/config.yaml` 的新键补进现有 `config.yaml`，所以新配置项无需手工加。但**有 3 个语义变化需要人工复核**：

| 键 | 旧语义 | 新语义 | 本机现值 | 建议 |
| --- | --- | --- | --- | --- |
| `enableForwardedWhitelist` | 是否校验 `X-Forwarded-For` / `X-Real-IP` | 改为 `forwardedHeaders.{xRealIp,xForwardedFor}` 开关 | `true` | 反代场景保 `xRealIp: true`，`cfConnectingIp` 视是否走 Cloudflare 打开 |
| `rateLimiting.preferRealIpHeader` | 只认 `X-Real-IP` | 认 `forwardedHeaders` 里所有已开启的头 | `false` | 反代时同步打开 |
| `whitelistMode` + `whitelist` | IP 白名单 | 不变，但白名单页迁到 `data/_errors/` | `true`，含 `192.168.2.3` | 保持不变 |

本机 `config.yaml` 与 `default/config.yaml` 的实际差异只有 3 处，需在升级后确认没被覆盖：

```yaml
listen: true
port: 8100
whitelist: ["::1", "127.0.0.1", "192.168.2.3"]
```

新增但不改也没事的键（保持默认）：`enableKeepAlive`、`privateAddressWhitelist.*`、`performance.requestCompression.*`、`backups.allowFullDataBackup`、扩展 git backend。

### 4.2 用户数据文件（自动迁移，不可回滚）

`migratePublicOverrides()` 在 bootstrap 末尾执行，**移动而非复制**：

| 从 | 到 |
| --- | --- |
| `public/error/{forbidden-by-whitelist,host-not-allowed,unauthorized,url-not-found}.html` | `data/_errors/` |
| `public/css/user.css` | `data/_css/user.css` |

> 本机 `public/css/user.css` 与 `default` 完全一致（未自定义），`public/error/*.html` 与 `default/content/errors/*` 内容不同（是上游更新后的版本）。迁移后这两个路径在 git 里会显示为"已删除"——**这是正常的，属于 gitignore 范围**（已有 `/data`、`public/error/`、`public/css/user.css` 在 `.gitignore`）。

### 4.3 需要人工确认的数据

| 数据 | 位置 | 说明 |
| --- | --- | --- |
| 第三方扩展 `ST-Prompt-Template` v1.15.16.3 | `data/default-user/extensions/ST-Prompt-Template/` | 自 `2026-01-01` 未更新。升级后应先在 UI 里更新到最新版再启用；它依赖 `substituteParams`、`SlashCommandParser` 等仍存在的 API，但新 `MessageFormatter` 可能与它的消息拦截逻辑冲突 |
| `data/default-user/settings.json`（516 KB, 24 个顶层键） | 同左 | 前端设置，结构向后兼容；`power_user.experimental_macro_engine` 本机已是 `true`，与上游新默认值一致，无迁移动作 |
| `data/default-user/{chats,characters,worlds,backgrounds}` | 同左 | 无需迁移 |
| `data/_webpack/` | 同左 | 升级后 webpack 版本从 5.98 → 5.105，目录按版本号分桶，会自动重建，**旧目录可手动删** |
| `data/default-user/user/`（40 MB） | 同左 | 含 `settings.json` 备份/`user.css` 等；`user.css` 读取路径变了，但 `backups` 兼容 |
| 现有备份 `data/default-user/backups/`（81 MB） | 同左 | 升级前建议额外打一个**整目录 tar**（见 §5 Step 0），因为自动迁移会 `unlink` 原文件 |

### 4.4 不需要迁移（但会丢掉的本地改动）

- `package-lock.json` / `tests/package-lock.json` 里的 6 次 `Fix npm audit` 收缩 → 直接用上游 lockfile，再 `npm audit` 确认没有回归。
- `tests/.eslintrc.cjs` 本地版本与上游不同 → 取上游。

## 5. 执行步骤

### Step 0：备份（在 `release` 分支、停机状态下）

```bash
cd /path/to/SillyTavern
# 1. 保留可回滚的 git 锚点
git tag pre-sync-1.19.1 release
git push origin pre-sync-1.19.1

# 2. 打包运行时数据（自动迁移会 unlink 源文件，务必先备份）
tar -czf ../st-data-backup-$(date +%Y%m%d).tar.gz data config.yaml

# 3. 停服务
pm2 stop tavern   # 或按实际进程管理方式
```

### Step 1：在 `sync20261204` 上合并上游

```bash
git checkout sync20261204
git merge --no-ff upstream/release
```

预期冲突（只有 2 个文件）：

| 文件 | 冲突原因 | 解决方案 |
| --- | --- | --- |
| `.github/workflows/job-close-stale.yml` | fork 注释了 `schedule`；上游改了 action 版本 pin | 保留上游全部内容，然后在 `on:` 下重新注释 `schedule` 两行 |
| `.github/workflows/npm-publish.yml` | fork 改 Node 22→24 + OIDC 权限；上游也改了 | **直接取上游版本**（上游 1.19 已含 trusted publishing） |

其余如 `package-lock.json` 等出现冲突时一律 `git checkout --theirs`，随后重新生成。

### Step 2：依赖与构建

```bash
node -v                 # 必须是 v20+，建议 v22/v24
npm ci                  # 用上游 lockfile 重装
cd tests && npm ci      # tests 是独立包
npm run lint            # 预期有格式错误（§3.3 新 lint 规则），先记录再决定是否全量格式化的范围
```

`public/lib.js` 不需要单独构建——`npm start` 时 webpack 5.105 自动重编译。

### Step 3：启动验证（先不升级数据）

```bash
node -v && npm start
```

首次启动会：重写 `config.yaml`（补新键）→ `migratePublicOverrides()` 迁移 user.css / 错误页 → 重编译 `lib.js`。检查日志无 `Error migrating`。

逐项验证：

1. `config.yaml` 的 `listen/port/whitelist` 仍是本机值（未被 default 覆盖）
2. 页面加载，`#preloader` 消失
3. 扩展面板：除 `ST-Prompt-Template` 外全部正常；先**不启用** ST-Prompt-Template
4. 发一条消息，确认生成链路、宏（`experimental_macro_engine: true`）、World Info 均正常
5. 反代/白名单：从 `192.168.2.3` 和外部 IP 各访问一次，确认 `whitelist` 与 `forwardedHeaders` 行为符合预期
6. 打开设置并保存，确认 `settings.json` 正常落盘

### Step 4：更新 ST-Prompt-Template

在 UI 扩展面板里更新到最新版，或：

```bash
node plugins.js  # 不适用（那是 server plugin）
# 扩展更新走 UI，或手动：
cd data/default-user/extensions/ST-Prompt-Template && git pull && npm ci && npm run build
```

更新后回归：模板渲染、`/` 命令、消息发送。

### Step 5：收尾

```bash
# 把 job-close-stale 的 schedule 重新注释
git commit -am "chore: sync upstream 1.19.1"

# AGENTS.md 需按 §7 更新后一并提交
```

验证通过后合回 `release`：

```bash
git checkout release && git merge --no-ff sync20261204
git tag 1.19.1-fork
```

## 6. 可选：恢复"settings 不做 fsync"的本地优化

历史提交 `d1716e4ce` 曾把 `src/endpoints/settings.js` 的写盘改成：

```js
writeFileAtomicSync(pathToSettings, JSON.stringify(request.body, null, 4), { encoding: 'utf8', fsync: false });
```

上游 1.19.1 的 `src/endpoints/settings.js:209` 仍是 `writeFileAtomicSync(pathToSettings, JSON.stringify(request.body, null, 4), 'utf8')`。如果当初为了减少磁盘 IO / SD 卡磨损而加的，需要**在新分支上重新打一次补丁并单独提交**（建议连 `chats.js`、`presets.js` 等其它 `writeFileAtomicSync` 调用点一起评估，否则只有 settings 快、其它慢）。注意：这会牺牲断电时的持久性保证。

## 7. AGENTS.md 需要同步更新的点

升级后 `AGENTS.md` 里以下内容会过时，需一并修改：

| 位置 | 现状（1.16.0） | 升级后（1.19.1） |
| --- | --- | --- |
| 扩展激活契约 | "没有 `activate`/`onEnable` 导出契约，`index.js` 顶层副作用就是激活" | manifest `hooks.activate` + 导出同名函数；顶层副作用仍可用 |
| 版本号 | 未写，可补 `1.19.1` | — |
| Node 要求 | 未写 | `>= 20` |
| `npm run init` | 未列 | 新增命令 |
| loader | 未提 | `showLoader/hideLoader` 已弃用，改用 `action-loader.js` |
| 宏引擎默认 | "旧 regex 路径在 `experimental_macro_engine` 为 false 时生效" | 默认 `true`，旧路径变可选 |
| 用户 CSS / 错误页位置 | `public/css/user.css`、`public/error/` | `data/_css/`、`data/_errors/`（启动自动迁移） |
| 新后端文件 | — | `src/private-request-filter.js`、`src/git/client.js`、`src/middleware/userCss.js`、`src/server-init.js`、`src/endpoints/nanogpt.js`、`src/endpoints/backends/google-models.js` |
| config 章节 | — | `privateAddressWhitelist`、`forwardedHeaders`、`performance.requestCompression`、`backups.allowFullDataBackup` |
| 测试 | "Jest 只覆盖 server 模块" | 上游新增大量 jest 单测（`tests/*.test.js` 30+ 个）、`tests/frontend/*.e2e.js` 12 个 |
| lint | 4 空格/单引号/分号/尾逗号 | 另加约 20 条格式规则，`public/scripts/extensions/third-party/**` 已 ignore |

## 8. 风险与回滚

| 风险 | 概率 | 缓解 |
| --- | --- | --- |
| ST-Prompt-Template 与新 MessageFormatter / 宏引擎冲突 | 中 | Step 3 先禁用，Step 4 更新后单独回归 |
| `migratePublicOverrides()` 把自定义 `user.css` / 错误页搬走后忘记 | 低（本机 user.css 未自定义） | Step 0 已 tar 备份；迁移目标是 `data/_css`，git 里表现为删除属正常 |
| `forwardedHeaders` 语义变更导致反代后白名单/限流误判 | 中 | Step 3 第 5 项专门验证；必要时显式配 `forwardedHeaders` 与 `rateLimiting.preferRealIpHeader` |
| 新 lint 规则导致 `npm run lint` 大面积失败 | 高（预期内） | 不阻塞合并；只对本 fork 自有文件（AGENTS.md 无 JS）与新增脚本做格式化 |
| Node 版本不足 | 低 | Step 2 前置检查 |
| 整包回滚 | — | `git reset --hard pre-sync-1.19.1` + 解包 `st-data-backup-*.tar.gz` + 删除 `data/_css`、`data/_errors` |

## 9. 提交拆分建议

按 CONTRIBUTING 的 200 行软上限，这个 sync 无法拆小，按 fork 惯例走单个 merge commit，但**内部按主题分 3 个 commit**（方便日后二分）：

1. `chore: sync upstream 1.19.1`（merge 结果 + lockfile）
2. `chore: re-apply fork-specific workflow and ops scripts`（`job-close-stale.yml` 的 schedule 注释、确认 `pm.sh` / `set-git-ssh-key.sh` / `setup-nginx-sillytavern.sh` 仍在）
3. `docs: update AGENTS.md for 1.19.1`（按 §7）
