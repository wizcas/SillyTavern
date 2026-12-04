# AGENTS.md

SillyTavern 是一个本地运行的 Node.js + Express 后端加纯浏览器前端（jQuery/Handlebars，无前端框架）的应用：后端做用户数据落盘、代理各大 LLM API，前端负责全部 UI 与生成流程编排。上游仓库是 `https://github.com/SillyTavern/SillyTavern`，当前基于 **1.19.1**，fork 维护在 `release` 分支，同步分支命名 `syncYYYYMMDD`。

要求 **Node >= 20**（上游 1.19.1 起，`package.json` `engines`）。

## Commands

Root `package.json`（后端）：

```bash
npm start                 # = node server.js，唯一必需的"构建+运行"命令
npm run init              # node src/server-init.js，只补 config.yaml 缺失键（Docker 构建期用）
npm run debug             # node --inspect server.js
npm run lint              # eslint src/**/*.js public/**/*.js ./*.js
npm run lint:fix
npm run start:no-csrf     # 本地调试 / 脚本化请求时绕过 CSRF 校验
npm run plugins:install -- <git-url>   # 装 server plugin
```

Tests 是独立的 npm 包（有自己的 `package.json`，需要先在 `tests/` 下 `npm ci`）：

```bash
cd tests && npm run test:unit    # jest，node --experimental-vm-modules
cd tests && npm run test:e2e     # playwright，必须已有 server 监听 127.0.0.1:8000
cd tests && npm run test
cd tests && npm run lint
```

E2E 依赖一个已经在跑、且用默认用户（default-user，未启用账号）的 server；`tests/playwright.config.js` 里 `baseURL` 固定为 `http://127.0.0.1:8000`，不会自动起服务。

`npm run lint` 需要 devDependencies：`npm ci --omit=dev` 之后 eslint 不存在，要 `npm ci --include=dev`。新增的格式规则（`brace-style`、`key-spacing`、`space-before-function-paren` 等约 20 条）比 1.16 严格很多。

## 启动流程（后端）

`server.js` → `new CommandLineParser().parse(process.argv)` 先跑完，设置 `globalThis.DATA_ROOT` 与 `globalThis.COMMAND_LINE_ARGS`，`process.chdir(serverDirectory)`，最后动态 `import('./src/server-main.js')`。

- 配置在 `CommandLineParser` 解析阶段就通过 `src/config-init.js` 的 `initConfig()` 载入；`addMissingConfigValues()` 会**在每次启动时重写 `config.yaml`**，把 `default/config.yaml` 里缺失的键补进去。
- `src/util.js` 的 `getConfigValue(key, default, 'number'|'boolean')` 优先读环境变量 `SILLYTAVERN_<KEY_UPPER_SNAKE>`，其次读缓存过的 YAML。`setConfigValue` 已废弃（空实现）。
- `src/server-main.js` 的 bootstrap 链（`.then()` 串，非 async/await）：`initUserStorage` → `setDnsResolutionOrder` → `ensurePublicDirectoriesExist` → `migrateUserData` → `migrateSystemPrompts` → **`migratePublicOverrides`** → `verifySecuritySettings` → `preSetupTasks`（migration、`loadPlugins`、`initRequestProxy`、`initPrivateRequestFilter`、`await webpackMiddleware.runWebpackCompiler()`）→ `apply404Middleware` → `new ServerStartup(app, cliArgs).start()` → `postSetupTasks`。
- `migratePublicOverrides()`（`src/users.js`）在启动时把 `public/css/user.css` 移到 `data/_css/`、`public/error/*.html` 移到 `data/_errors/`，**是移动+删除源文件**。这些旧路径已在 `.gitignore` 里，迁移后 git 不会显示变化。
- **`public/lib.js` 的 webpack 编译没有独立命令**，是 `server.js` 启动时由 `src/middleware/webpack-serve.js` 完成并直接由中间件提供服务的。产物/缓存写在 `${DATA_ROOT}/_webpack/<webpack version>/`，Docker 下改为 `./dist/`。

### 中间件顺序（`src/server-main.js:95-269`）

helmet → compression → responseTime → body-parser（500mb）→ cors → basicAuth → IP whitelist → **hostWhitelist（永远启用）** → accessLogger → cookieSession → `setUserDataMiddleware` → CSRF（`GET /csrf-token` 发 token，浏览器通过 `X-CSRF-Token` 头回传；corsProxy 开启时跳过 `/proxy/*`）→ `GET /`（index.html）→ `/callback/:source?` → `/login` → webpack-serve → **userCss（从 `data/_css` 服务 user.css）** → `express.static('public')` → `/api/users` 公共路由 → **`requireLoginMiddleware`（认证边界，`server-main.js:248`）** → `/api/ping` → `/proxy/:url(*)` → multer → `/version` → `redirectDeprecatedEndpoints` → `setupPrivateEndpoints` → 404 catch-all（在 `preSetupTasks` 之后注册）。

前端拿 token 统一走 `public/script.js` 的 `getRequestHeaders()`，其中已带 `Content-Type` 与 `X-CSRF-Token`；同文件还有 `$.ajaxPrefilter` 自动补 header。

## 目录结构

```
server.js                 唯一入口（设置全局变量后动态 import）
plugins.js                命令行 plugin 管理器（update / install）
src/server-main.js        express app 装配 + bootstrap
src/server-startup.js     setupPrivateEndpoints()：所有 router 的挂载点；HTTP/HTTPS 监听
src/endpoints/*.js        每个文件 export const router = express.Router()
src/endpoints/backends/   chat-completions / text-completions / kobold
src/middleware/           认证、白名单、CORS proxy、multer patch、webpack-serve、userCss
src/private-request-filter.js  SSRF 防护（config `privateAddressWhitelist`，默认关闭）
src/git/client.js         扩展/插件仓库操作的 git 后端封装（isomorphic-git / git CLI）
src/server-init.js        `npm run init` 入口，仅补 config.yaml 缺失键
src/users.js              用户、会话、requireLoginMiddleware / requireAdminMiddleware
src/constants.js          USER_DIRECTORY_TEMPLATE 等常量
src/request-proxy.js      全局代理（写 process.env.all_proxy + globalAgent）
src/fetch-patch.js        server-main.js 首行 side-effect import，覆盖 globalThis.fetch
public/script.js          前端入口（最后加载的 module script），导出大量全局状态
public/scripts/           前端模块
public/scripts/extensions/<name>/   内置扩展（manifest.json + index.js）
public/lib/               仓库内 vendored 浏览器库（勿改）
public/lib.js             webpack 入口：npm 依赖 bundle 成 /lib.js
public/css/               手写 CSS（committed）；user.css 例外，在 data/_css/
default/                  上游 master 副本（勿改，见下）
data/                     运行时用户数据（gitignore）；_css/ _errors/ _storage/ _webpack/ _uploads/
plugins/                  server plugins（gitignore，仅保留 package.json）
tests/                    独立 npm 包：Jest 单测 + Playwright e2e
```

## 后端约定与规则

- `"type": "module"`，全 ESM，相对导入**必须带 `.js` 扩展名**。顶层 await 可用。
- 新端点：在 `src/endpoints/foo.js` 里 `export const router = express.Router()`，然后**在 `src/server-startup.js` 的 `setupPrivateEndpoints()` 里挂载**。挂在那里即自动获得登录 + CSRF 保护；需要管理员权限的再加 `requireAdminMiddleware`。
- **永远用 `request.user.directories.*`**（`getUserDirectories()` 映射 `USER_DIRECTORY_TEMPLATE`），不要硬编码 `./public/...` 或 `./data/...`。这是多用户数据隔离的关键。
- 日志用 `console.*`（`setupLogLevel()` 会按 `logging.minLogLevel` 打补丁），没有 winston/pino。每个路由自己 `try/catch` → `console.error` → `res.sendStatus(500)`，没有集中错误中间件。
- 写 JSON/配置文件用 `write-file-atomic` 的 `sync as writeFileAtomicSync`（与现有端点保持一致）。
- 出站 HTTP 用 `node-fetch`，`src/additional-headers.js` 里有共享 header 构造；代理由 `src/request-proxy.js` 全局接管，端点里不需要自己处理。
- 模块顶层**不要**调用 `getConfigValue` 之类依赖配置路径的代码（会被 import 时机坑到）——`src/plugin-loader.js` 顶层读配置是既有的例外。
- `public/lib.js` 里的库在浏览器中通过 `import { Handlebars } from '../lib.js'` 使用；新增 npm 依赖若要进 bundle，改 `public/lib.js`。

## 前端约定与规则

- `public/index.html` 用大量经典 `<script>`，加载顺序是承重的：jQuery/jQuery UI 等在前，`lib/eventemitter.js`、`scripts/i18n.js` 次之，最后才是 `script.js`（唯一的 module 入口，其余全部从它传递 import）。`script.js` 在模块求值时就执行 `$('#chat')`，任何 import `script.js` 的模块都需要 jQuery 与 DOM 已就绪。
- 全局 API 是 `globalThis.SillyTavern = { libs, getContext }`，由 `public/scripts/st-context.js` 的 `getContext()` 组装。扩展与 e2e 测试都通过它拿 `eventSource`、`executeSlashCommands`、`substituteParams`、`variables`、`SlashCommandParser`、`getWorldInfoNames` 等。
- 生命周期事件 `APP_INITIALIZED` / `APP_READY` 在 `public/scripts/events.js` 定义；`script.js` 的 `firstLoadInit()` 末尾依次 emit。e2e 测试用 `#preloader === null` 判断加载完成（`tests/frontend/frontent-test-utils.js`）。
- 模板：Handlebars，核心在 `public/scripts/templates/*.html`（`templates.js` 的 `renderTemplate[Async]`，默认会 sanitize + localize）；扩展用 `renderExtensionTemplate('name', 'id', data)` 读 `scripts/extensions/<name>/html/<id>.html`。
- **扩展生命周期靠 manifest 的 `hooks`**（1.19 起）：`"hooks": { "activate": "init", "clean": "..." }`，值是扩展 `js` 入口模块导出的函数名。`activateExtensions()` 按 `loading_order` 依次 `addExtensionScript` / `addExtensionStyle` 注入脚本样式，再通过**动态 `import()`** 调同名导出。没有声明 `activate` hook 的旧扩展仍然能用（`<script>` 顶层副作用就是初始化），但 `enable` / `disable` / `clean` 只在声明了对应 hook 时生效。参考 `public/scripts/extensions/quick-reply/index.js`（`export function init()`）。
- **加载器**：`showLoader()` / `hideLoader()` 已标记 `@deprecated`（`public/scripts/loader.js`，仅 thin wrapper）。新代码用 `public/scripts/action-loader.js` 的 `loader.show({ message, toastMode, slug, onStop })` → 返回 `ActionLoaderHandle`，`handle.hide()` 收尾；支持多层叠、可 `ToastMode.STATIC` 显示不可中断的进度提示。
- CSS 是手写并提交的普通 CSS，仓库里**没有** CSS 构建步骤：`public/css/*.css` + `public/style.css`（`@import` 汇总 + 根变量块）。唯一的 LESS 是 `quick-reply/style.less`，其 `style.css` 也一并提交、手工维护，没有 `lessc` 脚本。
- `public/css/st-tailwind.css` 名字有误导性：它不由任何构建生成，是手写的工具类，可编辑。
- `public/locales/*.json` 由 `.github/workflows/update-i18n.yaml` 手工触发并用外部 `generate.py` 重新生成。**不要手改 locale JSON**，改代码里的英文原文（`t\`...\`` 或 `data-i18n`）。
- 前端不写单测（没有任何 `public/` 下的 Jest 测试）。要验证前端逻辑，要么写 Playwright e2e，要么跑起 server 手测。

## 宏系统（新）与 e2e 测试模式

`public/scripts/macros/` 是 chevrotain 实现的词法/语法/求值引擎（`MacroLexer` → `MacroParser` → `MacroCstWalker` → `MacroRegistry` → `MacroEngine`，`MacroEnvBuilder` 构造环境），由 `macro-system.js` 的 `initRegisterMacros()` 注册核心宏。`power_user.experimental_macro_engine` **默认已改为 `true`**（1.19 起），旧 regex 版 `public/scripts/macros.js` 只在用户显式关闭时生效。

`tests/frontend/Macro*.e2e.js` 的做法值得照抄：Playwright 打开真实页面后，在 `page.evaluate()` 里用相对于页面的路径 `await import('/scripts/macros/engine/MacroEngine.js')`，直接测真实浏览器模块图，不 mock。注意 `public/scripts/macros/engine/MacroCstWalker.js` 从绝对路径 `/scripts/utils.js` 导入，因此这些模块在 Node/Jest 下无法加载。

1.19 还引入了 `public/scripts/message-formatter.js`：扩展可在 `BEFORE_REGEX` / `AFTER_REGEX` / `AFTER_MARKDOWN` 三个阶段注册消息文本转换钩子，**全部在 DOMPurify 之前执行**（没有 post-sanitize 阶段）。

## Gotchas

- **`default/` 是上游 master 副本，改了无效还会引发合并冲突**（`default/!DO-NOT-EDIT-THESE-FILES.txt`）。`post-install.js`（`postinstall`）负责同步且只补不覆盖。
- **`user.css` 不在 `public/css/` 了**：1.19 起实际文件在 `data/_css/user.css`，由 `src/middleware/userCss.js` 提供服务；错误页在 `data/_errors/`。启动时的 `migratePublicOverrides()` 会自动把旧位置的文件**移走并删除**。
- `data/` 是运行时用户数据（`_css`、`_errors`、`_storage` 的 node-persist、`_webpack` 缓存、`_uploads`、各用户目录），`config.yaml`、`plugins/`、`public/scripts/extensions/third-party/`、`dist/`、`backups/` 都在 `.gitignore` 里。
- `src/tokenizers/` 是二进制模型 blob，`jsconfig.json` 与 ESLint 都已排除，不要动。
- `fetch-patch.js` 会覆盖 `globalThis.fetch`，`server-main.js` 第一段 import 顺序有意义。
- 认证细节：session 是 `cookie-session`，密钥来自 data root 的 `cookie-secret.txt`；`enableUserAccounts: false` 时 `setUserDataMiddleware` 恒注入 `default-user`（admin），所以本地调试默认就是管理员且无需登录。
- 脚本化调用私有 API 需要同时带 **session cookie + `X-CSRF-Token`**：先 `GET /csrf-token`（会 `Set-Cookie`），再带两者发请求。只带 token 会 403，什么都不带会得到 404 的 HTML 页。
- 仓库根 `package.json` 的 `"rules"` 字段是死配置（真正的 lint 规则在 `.eslintrc.cjs`）。
- `plugins/` 目录有独立 `package.json` 且 `"type": "commonjs"`；plugin 加载支持 `.js`/`.cjs`（CommonJS）与 `.mjs`（ESM），只在 `enableServerPlugins: true` 时加载。
- `config.yaml` 新键会自动补齐，但**语义变更的手工处理不自动**：`enableForwardedWhitelist` 仍被 `src/middleware/whitelist.js` 读取（决定是否校验反代头），而头本身的开关已移到 `forwardedHeaders.{xRealIp,xForwardedFor,cfConnectingIp}`（`src/express-common.js`）。反代场景两者要配对。

## Style

`.editorconfig` + `.eslintrc.cjs`：4 空格缩进、单引号、必须有分号、多行尾逗号、`{ always }` 对象花括号、文件末尾换行、无行尾空格、UTF-8、LF。JSDoc 用于类型标注（`eslint-plugin-jsdoc`），代码通过 `jsconfig.json` 的 `checkJs` 做类型检查（`public/` 被排除出根 jsconfig）。`public/scripts/extensions/third-party/**` 已在 ESLint 忽略列表里。

## Contribution rules (CONTRIBUTING.md)

- PR 默认目标分支是 **`staging`**，只有文档 / GitHub Actions / 紧急热修才发到 `release`。
- 单个 PR 软上限 **200 行**改动。
- 提交信息、PR 描述、代码注释一律用**英文**（本地化文件除外）。
- 合并前必须 `npm run lint` 无报错。

## Fork 特有内容

本 fork 与上游的差异极少，同步时只需保留：

| 路径 | 内容 |
| --- | --- |
| `AGENTS.md` | 本文件 |
| `pm.sh` | `pm2 start ./start.sh --name "tavern"` |
| `set-git-ssh-key.sh` | 设置 git deploy key |
| `setup-nginx-sillytavern.sh` | Nginx 反代 + SSL 一键脚本 |
| `.github/workflows/job-close-stale.yml` | `schedule:` 被注释掉（不跑定时任务） |
| `package.json` `overrides.vectra.axios` | 把 vectra 的 axios 顶到 `^1.22.0` 修 CVE |

同步上游的步骤见 `UPGRADE-PLAN.md`；分支命名沿用 `syncYYYYMMDD`。
