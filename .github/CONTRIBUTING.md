# 为 VoiceStudio 做贡献

感谢你有兴趣改进 VoiceStudio！本指南涵盖你入门所需的一切。

## 快速链接

| | |
|---|---|
| 💬 **聊天** | [Discord](https://discord.gg/bzQavDfVV9) |
| 🐛 **Bug** | [GitHub Issues](https://github.com/debpalash/VoiceStudio/issues) |
| 🏷️ **适合新手的 issue** | [筛选后的列表](https://github.com/debpalash/VoiceStudio/labels/good%20first%20issue) |
| 📋 **路线图** | [docs/ROADMAP.md](../docs/ROADMAP.md) |

---

> **在提交你的第一个 PR（pull request）之前：先签署 CLA。** 除非符合
> [CLA 检查器政策](#contribution-licensing)的豁免条件，否则请先签署一次
> [贡献者许可协议](CLA-1.0.md)。只需一分钟：在
> [贡献许可](#contribution-licensing) 一节的
> [签署 issue (#2586)](https://github.com/debpalash/VoiceStudio/issues/2586) 上发布那一行文字，你的签名即覆盖
> 你未来的贡献。签署之前打开的 PR 会被转为草稿，其重量级 CI 会被跳过，评审机器人
> 会等待；当你签署后，CI 会自动重新运行，PR 被标记为就绪（你自己设为草稿的
> PR 会保持草稿，直到你手动标记）。未签署的
> PR 无法合并，除非维护者在人工评审后应用 `cla-override` 标签。其他所有非豁免的人类
> 提交作者和共同作者也必须签署，检查才能通过。
>
> **使用 AI 编程智能体？** 先把
> [智能体 PR 指南](AGENT_PR_GUIDE.md) 交给它。

---

## 添加 TTS 或 ASR 引擎

新引擎是按**具名岗位**招募的，而不是加入某个列表 —— 门槛、当前的岗位地图
以及树外（out-of-tree）路径见 [docs/engine-acceptance.md](../docs/engine-acceptance.md)。
在提出提案之前先读它；尤其是许可证检查，会让大多数提案止步于此。

## 开发环境搭建

### 前置条件

- [Git](https://git-scm.com/)
- `curl`（macOS 和 Linux 上 Bun / uv / rustup 安装单行命令所使用）
- [Node.js 22](https://nodejs.org/)，22.12.0 或更高版本（Electron 开发和校验脚本）。CI 运行 Node 22，`.nvmrc` 为 nvm、fnm 和 Volta 固定该版本；更新的主版本会改变某些错误消息，并让在 CI 上通过的测试失败。
- [Bun](https://bun.sh/)（前端包管理器）
- [uv](https://docs.astral.sh/uv/)（Python 环境管理器）
- [ffmpeg](https://ffmpeg.org/)（音频/视频处理）
- [Rust / Cargo](https://rustup.rs/)（`native/desktop-bridge` 及其引入的 Rust 模块）
- Python 3.11+（`pyproject.toml` 中的 `requires-python`；由 `uv` 自动管理）

Linux 桌面开发需要原生辅助库。在 Debian 或
Ubuntu 上，安装 CI 所使用的相同软件包：

```bash
sudo apt-get update
sudo apt-get install -y \
  libasound2-dev libxdo-dev libxtst-dev libx11-dev libxkbcommon-dev \
  libwayland-dev libssl-dev pkg-config build-essential curl
```

Fedora 和 Arch 的软件包参见
[Linux 源码构建指南](../docs/install/linux.md#building-from-source)。

### 克隆并运行

```bash
git clone https://github.com/debpalash/VoiceStudio.git
cd VoiceStudio
bun run dev
```

这会安装源码依赖（对于外部后端或 Intel Mac，会跳过本地 API 设置），
并启动带热重载的 Electron。supervisor 负责管理后端启动；不要启动第二个后端。
参见 [Electron 设置](../electron/README.md)。

如需截图，请使用 [README media](../docs/media/electron/README.md) 中描述的、
持续维护的 Electron 截图脚本。要分享可运行的应用，请使用发行版安装程序或
`bun run dist`；源码用户应克隆包含其锁文件的仓库，并遵循上面的设置命令。

仅用 CPU 的 Linux/Windows 主机自动选择 CPU wheel；参见
[CPU 设置与覆盖](../electron/README.md#running-without-a-gpu)。
为计算变体重新生成 `uv.lock` 时，请保留无关软件包的版本：NumPy 在 Python 3.12
Linux/Windows 上保持 2.0.2，在其他平台保持 2.2.6。用 `tests/test_cpu_install.py`
校验两份冻结的 CPU/CUDA 导出；升级 NumPy 需要单独的兼容性评审。

```bash
bun run build       # build Electron
bun run start       # launch the built Electron app
bun run dist        # package locally without publishing
bun run smoke-test  # packaged startup, first-run consent, and native bridge
bun run smoke-test -- --install  # also install and start the managed backend
bun run dev:web     # maintained Electron renderer in a browser + backend
```

`bun run dev:web` 会同时启动两个服务：

| 服务 | URL | 作用 |
|---------|-----|---|
| **后端** | `localhost:3900` | FastAPI 服务器 —— TTS、ASR、说话人分离、配音流水线 |
| **前端** | `localhost:3901` | 由 Vite 在浏览器中提供的 Electron 渲染进程 |

`bun run dev` 为每个 checkout 保留一个桌面开发实例：再次启动它会停止先前的
开发应用及其开发服务器（仅限本 checkout，绝不会影响已安装的 VoiceStudio 或
另一个项目），而不是以 "Port 3902 is already in use" 报错失败。要并行运行
两个实例，请用 `VOICESTUDIO_ALLOW_MULTIPLE_INSTANCES=1` 加上各自的端口启动
第二个，例如 `VOICESTUDIO_UI_PORT=3912 VOICESTUDIO_ELECTRON_PROXY_PORT=3913`。

在 macOS 上，开发启动会协调 bundle 的准备，并在主进程重启之间保留每个活动
开发服务器的品牌化 Electron bundle。未使用的 bundle 会在后续启动时移除；清理
失败不会阻止有效的缓存 bundle 启动。当所有持有者退出时（包括崩溃之后），
原生 OS 锁会自动释放。启动器通过完整路径调用 `/bin/cp`、
`/usr/bin/plutil` 和 `/usr/bin/codesign`，因此 `PATH` 中排在 `/bin` 前面的
GNU coreutils 不会破坏它；并且只有在存在已保存的账户登录或账户功能开启时，
应用才会访问 Keychain。

编辑主进程文件会重启 Electron。每个开发实例会在其 user-data 文件夹中记录
进程 ID，替代实例在获取单实例锁之前会等待前一个实例退出，最多 20 秒，
因此重启不会结束开发会话。打包构建从不等待。

产品构建从 `config/app.json` 读取应用名称、应用 ID 以及后端/Web/Electron
开发端口。请修改该清单，而不是把新的默认值复制进启动器或运行时模块。

后端通过 `scripts/dev-backend.mjs`（即 `dev:api` 脚本）运行：uvicorn 命令
没有变化，但如果后端**死亡**（OOM 被杀、硬崩溃），包装脚本会在开发栈关闭前
打印一个带边框的退出横幅，包含退出码/信号以及 `omnivoice.log` 的最后 20 行
—— 这样原因就不会随终端滚走。同一次死亡也会在后端下次启动时作为崩溃通知
显示在 UI 中（参见
[docs/install/troubleshooting.md §14c](../docs/install/troubleshooting.md)）。

### 清理本地开发环境与应用数据

清理前请关闭 VoiceStudio 及其后端/开发服务器。在 checkout 目录中：

```bash
bun clean --dry-run       # list exact paths without deleting
bun clean                # permanently delete the listed state
bun run clean:all        # equivalent command
make clean:all DRY_RUN=1 # Make preview; omit DRY_RUN=1 to delete
```

直接运行 `make` 仍然会启动发布流程；清理必须显式选择。
对 Make 而言，任何非空的 `DRY_RUN` 值都会启用预览模式，除非它恰好是
`0`、`false` 或 `no` 之一；`true`、`yes`、不熟悉的值以及多个词
（例如 `false 0`）都会进入预览。

该脚本需要 Git 和 Node，但不需要安装任何项目依赖。它会移除项目的
`node_modules`、Python 虚拟环境（包括由 `pyvenv.cfg` 标识的自定义名称）、
工具缓存、Electron/原生/移动端构建产物、测试报告、日志以及 checkout 本地的
运行时数据。它还会移除默认的 VoiceStudio Electron 配置目录、OmniVoice
后端数据和持久化设置。
**这会删除这些位置中保存的声音、项目、生成的音频、账户会话和受管引擎。**
这些默认配置目录与已安装的 VoiceStudio 及其他源码 checkout 共享。

受版本控制的文件、根目录 `.env` 文件、Git 元数据、智能体配置、研究用
克隆和嵌套 Git 仓库会被保留。符号链接目标永远不会被跟随。共享的
Hugging Face 缓存（包括 Windows 的 `%LOCALAPPDATA%/OmniVoice/hf_cache`）、
全局包管理器缓存、其他应用的配置目录、已安装的应用、手机/模拟器数据
和 OS 钥匙串条目都被排除在外。自定义的外部数据/运行时/模型位置也会被排除；
如有需要请单独检查和移除它们。预览会准确列出将被移除的内容。
删除失败会返回非零退出码。之后运行 `bun run dev` 重新安装项目依赖。

### 已退役的桌面端（Tauri）

Tauri 在 v0.5.3 之后已停止演进，不再接受进一步开发或向后移植。
桌面端贡献请使用 Electron，并在那里复现桌面端 bug。
现有用户应遵循 [迁移指南](../docs/electron-migration.md)。
Tauri 外壳及其旧版 UI 入口点已被移除。Electron 所使用的共享模块
和原生辅助程序仍保持维护。

---

## 项目结构

```
VoiceStudio/
├── backend/                 # Python FastAPI server
│   ├── api/                 # Route handlers
│   ├── core/                # Config, prefs, constants
│   ├── engines/             # Engines in their own module (lazy-registered)
│   └── services/            # TTS engines, ASR, dubbing, audio DSP
│       └── tts_backend.py   # ← Multi-engine TTS registry
├── electron/                # The only desktop and web UI
│   └── src/
│       ├── main/            # Electron main process (IPC, updater, runtime)
│       ├── preload/         # Narrow renderer bridges
│       ├── renderer/src/    # App shell, features, shadcn ui/, i18n catalog
│       └── shared/          # Legacy modules the renderer still imports (being retired, #2603)
├── native/                  # Rust desktop helper used by Electron
├── deploy/                  # Dockerfile, compose, install worker
├── docs/                    # User, install, release and design docs
├── scripts/                 # Build, release and CI helper scripts
└── tests/                   # Repo-wide pytest suite (CI: tests/ + backend/tests/)
```

---

## 如何贡献

### Bug 报告

打开一个 [issue](https://github.com/debpalash/VoiceStudio/issues/new)，包含：

1. **发生了什么**与**你期望什么**的对比
2. **复现步骤**
3. **操作系统、GPU 和 Python 版本**（可在 设置 → 日志 中找到）
4. **错误日志**（设置 → 日志 → 复制相关行）

### PR

**每位贡献者最多同时打开两个 PR。** 除非你是所有者、成员或协作者，否则
同时打开的 PR 不得超过两个。第三个（包括你重新打开的）会被自动关闭并附上
评论（`.github/workflows/pr-limit.yml`）；
等你某个已打开的 PR 被合并或关闭后，再重新打开或重新提交它。
把相关的小修复合并到一个 PR 中，而不是开很多个。

1. **Fork** 仓库，并从最新的 `main` 创建分支。在你 fork 的克隆中，用 `git remote add upstream https://github.com/debpalash/VoiceStudio.git` 添加一次本仓库，然后执行 `git fetch upstream` 和 `git switch -c <branch> upstream/main`
2. **保持与 `main` 同步**：每次推送前，把最新的 `main` 合并进你的分支。`main` 要求分支保持最新，因此落后的 PR 无法合并，且更新后必须重新运行 CI
3. **保持 PR 聚焦** —— 每个 PR 只做一项功能或修复。**同时最多打开 2 个 PR**（已强制执行，见上文）；等一个落地后再开下一个。每个 PR 都会消耗 CI 资源，并在合并前被阅读
4. **优先面向用户的修复**：有对应 issue 或可复现失败的 bug 优先。对于新的元测试、CI 政策或纯工具类改动，先开一个 issue，让维护者说明是否需要
5. **推送前运行测试**：
   ```bash
   # Packaging tests use Electron dependencies, including electron-builder.
   bun install --frozen-lockfile

   # Backend tests (the same two runs as CI; -n auto runs tests/ in parallel,
   # optional locally, it is about 4x faster on 4 cores)
   uv run pytest tests/ -q -n auto
   uv run pytest backend/tests/ -q

   # Frontend build check
   bun run check:electron
   ```
6. **写一个清晰的 PR 标题** —— 它将成为 squash 合并的提交消息
7. **添加 changelog 片段**（如果用户会注意到该改动）：在 `changelog.d/<PR#>.<type>.md` 中写一行（参见 [`changelog.d/README.md`](../changelog.d/README.md)）。不要直接编辑 `CHANGELOG.md`，这样你的 PR 永远不会与他人冲突
8. **不要**在 PR 描述中包含本机统计信息、文件路径或私有系统信息

### 添加新的 TTS 引擎

VoiceStudio 的 TTS 后端是一个插件注册表。添加一个新引擎大约需要 50 行代码：

1. 打开 `backend/services/tts_backend.py`
2. 创建一个继承 `TTSBackend` 的类：

```python
class MyEngineBackend(TTSBackend):
    id = "my-engine"
    display_name = "My Engine (description)"

    @classmethod
    def is_available(cls) -> tuple[bool, str]:
        try:
            import my_engine  # noqa: F401
            return True, "ready"
        except ImportError:
            return False, "my_engine not installed. pip install my-engine"

    @property
    def sample_rate(self) -> int:
        return 24000

    @property
    def supported_languages(self) -> list[str]:
        return ["en", "zh"]

    def generate(self, text: str, **kw) -> torch.Tensor:
        # ... call your engine, return [1, num_samples] tensor
```

3. 在文件底部注册它：文件内的类放入 `_REGISTRY`；
   位于独立 `backend/engines/<name>` 模块中的引擎放入
   `_LAZY_REGISTRY`，形如 `"id": ("engines.<name>", "ClassName")`
4. 在 `docs/features.yaml` 的 `tts_engines` 下添加相同的 id，并附上其 README
   字符串（`readme:`）或文档页面（`doc:`）—— Python 测试套件和相关
   文档 PR 会在只读任务中运行 `python scripts/check-docs-drift.py`，以标记缺失的
   注册表 id；只有每日/手动维护任务拥有 issue 写入权限，
   用于维护滚动更新的 docs-drift issue
5. 之后它会出现在 设置 → TTS 引擎 中

---

## 代码风格

### Python（后端）

- **格式化工具**：我们不全局强制某一种 —— 与你正在编辑的文件风格保持一致
- **日志**：使用 `logger.warning()` / `logger.error()`，绝不要用裸 `print()`
- **异常**：避免裸 `except: pass` —— 捕获具体的异常
- **类型提示**：为公共 API 函数和类方法添加类型提示

### JavaScript/React（前端）

- **组件**：使用带 hooks 的函数式组件
- **状态**：`electron/src/shared/store/` 中的 Zustand slice
- **品牌资产**：复用 [`docs/branding.md`](../docs/branding.md) 中的标准标志、配色、命名和兼容性规则；不要临时重绘或重命名运行时标识符
- **CSS**：Tailwind v4 工具类 + `electron/src/renderer/src/components/ui/` 中的 shadcn/ui 基础组件，主题由 `electron/src/renderer/src/styles/`（`globals.css`、`t3-theme.css`）中的 token 定义。优先使用工具类；只有当工具类无法表达时（`@keyframes`、伪元素、库生成 DOM 上的样式钩子），才添加或扩展同目录的 `.css` 文件。
- **命名**：组件用 `PascalCase`，hooks 和工具函数用 `camelCase`

### Rust（共享原生辅助程序）

- **格式**：提交前运行 `cargo fmt`
- **范围**：`native/desktop-bridge` 及其引入的模块；不要恢复已归档的 Tauri 外壳。

---

## 前端文件结构与大小限制

前端代码保持模块化，这样一次编辑只需加载一个小文件，而不是一个 1900 行的
文件。规则如下：

- **大小上限：**每个组件文件（`.jsx`/`.tsx`）**建议 300 行**、**硬性 500 行**。
  超过 500 行的必须拆分。
- **页面是轻量的编排者。** `electron/src/renderer/src/features/<feature>/`
  中的页面（从 `electron/src/renderer/src/routes/` 路由而来）只是布局 + 路由 +
  组合功能组件的状态接线 —— 不允许内联超过约 50 行的子组件。
- **一个文件一个组件。** 把 `foo.tsx` + `foo.test.tsx` 放在一起，置于
  `electron/src/renderer/src/features/` 下的功能文件夹中（例如 `features/settings/`、
  `features/dub/`）。优先使用工具类 + shadcn 进行样式化（见上面的 CSS 规则）。
- **共享部分放在子文件夹**中：功能文件夹内的子文件夹，或当多个功能共用时
  放在 `electron/src/renderer/src/components/`。新 UI 绝不放入
  `electron/src/shared/`。
- **在评审中执行，而非由 lint 执行：** `bun run lint`（oxlint）没有
  `max-lines` 规则，因此由评审者执行这些上限。

---

## 提交消息

写清晰、简洁的消息。PR 标题会成为 squash 合并的提交。

```
good: fix: prevent CUDA OOM during concurrent transcription + TTS
good: feat: add CosyVoice 3 TTS backend adapter
good: docs: add platform compatibility matrix to README

bad:  fixed stuff
bad:  update
bad:  WIP
```

用真实身份提交（你的 GitHub noreply 地址即可）。当 PR 提交的作者、提交者，
或 `Co-authored-by:`/`Signed-off-by:` 邮箱是占位符（`test@local`、
`you@example.com`、`mergetest`、主机名风格的 `*.local`）、是 AI 智能体、或在
哈希黑名单上，或者在提交消息或 PR 描述中致谢了 AI 智能体时，
`commit-identity` PR 检查（`scripts/check_commit_identities.py`）会失败。
只修复被列出那些提交的身份：`git rebase -i origin/main`，把每个被列出的提交
标记为 `edit`，并在每个暂停点运行 `git commit --amend --no-edit --reset-author`
和 `git rebase --continue`（一刀切的 `--exec` 也会接管其他人的提交）；修复
智能体致谢则需改写提交消息（`git rebase -i`，然后 `reword`）并编辑 PR 描述。

---

## 测试

原生调用超时测试应在开始其较短的测试时限之前，与已确认的 worker 进入同步，
并在清理时 join 已释放的 worker。单独覆盖延迟启动的情况，以免 runner 调度
被误认为原生调用超时，或把工作泄漏到后续测试中。

共享的 React 测试会先等待 `cleanupReact()`，再重置持久化状态并释放 JSDOM。
把延迟的焦点恢复保留在同一作用域内；只推进当前的假定时器 tick，
而不是刷新无关的未来定时器。

```bash
# Packaging tests in tests/ load the installed Electron tooling.
bun install --frozen-lockfile

# Run the backend suites CI runs (kept separate: backend/tests is isolated)
uv run pytest tests/ -q
uv run pytest backend/tests/ -q

# Run a specific test file
uv run pytest tests/test_app_version.py -q

# Electron desktop validation, from the repository root
bun run check:electron

# Desktop UI tests: launch the real (unpackaged) app against a fake backend.
# CI runs these on macOS, Windows and Linux. On Linux without a display,
# prefix the last command with `xvfb-run -a`. Failures leave a Playwright
# trace and screenshot in electron/test-results/.
bun run --cwd electron build
bun run --cwd electron test:desktop-ui

# The bundled `voicestudio` command, built as installers build it (needs uv).
# CI runs this on all three systems (Release smoke on macOS and Linux, Desktop UI on Windows).
node electron/tests/cli-bundle-smoke.mjs

# Offline renderer smokes (what CI runs): start the smoke server, then the runner.
# New *-smoke.mjs files are classified automatically (chromium = runs here,
# *-real-smoke = needs a live backend, _electron = drives the real app);
# `node --test electron/tests/smoke-inventory.test.mjs` fails on an unclassified one.
OMNIVOICE_PORT=3999 bun run --cwd electron smoke:server &
OMNIVOICE_PORT=3999 VOICESTUDIO_UI_URL=http://localhost:3912 PLAYWRIGHT_CHANNEL=chromium \
  node electron/tests/run-renderer-smokes.mjs [name-filter ...]

# UI crawler (the "UI crawler (n/3)" CI jobs, VOICESTUDIO_CRAWL_SHARD=n/3), against the same smoke server:
# clicks every enabled button on every route, then the buttons a filled-in form
# enables, then one level into each dialog, while API writes answer normally,
# with 500, with a network error, or with broken JSON. It fails on a spinner
# left after requests settle, a button still greyed out after its write failed,
# a failed write with no visible feedback, an uncaught error, or a
# console.error. Fix the button; KNOWN_FINDINGS stays empty. A request pending
# for 30 s (a hung backend or dev server) stops that fault mode at once with one
# "stalled" finding naming the click or screen that started it.
OMNIVOICE_PORT=3999 VOICESTUDIO_UI_URL=http://localhost:3912 \
  VOICESTUDIO_CRAWL_MODES=http-500 VOICESTUDIO_CRAWL_ROUTES=/clone \
  node electron/tests/ui-crawler.mjs

# Shared native helper, when changed
cargo check --manifest-path native/desktop-bridge/Cargo.toml
```

### 缓存的本地检查（Dagger，可选）

[Dagger](https://docs.dagger.io/install) 在容器中运行前端测试、移动端
token 检查和两个后端 pytest 测试套件，其步骤按内容缓存，
因此在无关编辑后重新运行只需几秒。它需要 Docker。
首次运行会下载容器镜像和依赖（与 CI 一样）；之后你的代码和结果
都留在自己的机器上。CI 不变：`ci.yml` 仍是关卡。

该模块有自己的依赖锁文件 `.dagger/uv.lock`；根目录的 Python
锁文件不会更新它。刷新模块依赖时，使用与 `dagger.json` 引擎版本
匹配的 SDK，并让生成的 `.dagger/sdk/` 目录保持未跟踪状态。
`tests/test_dependency_security_floors.py` 会对照已评审的安全修复检查
两个锁文件。

```bash
dagger call check             # all of the above, in parallel
dagger call check --git=.git  # also run tests that read real git history
                              # (in a linked worktree: --git=$(git rev-parse --git-common-dir))
dagger call frontend-tests    # or: mobile-tokens, python-tests
```

---

## 代码评审是什么样

每个 PR 在人工查看之前会先经过两个 AI 评审者：

- **CodeRabbit** 会发布简短的折叠摘要（无图表）、行内发现，以及针对项目
  硬性规则的警告模式合并前检查（配置在 `.coderabbit.yaml` 中）。针对
  发现项、失败 CI 和合并冲突的收尾修复提示已禁用。
- **Greptile** 使用相同的项目评分标准进行评审，并会从其评论上的 👍/👎
  反应中学习 —— 用反应来训练它。

两者都是建议性的，不是关卡：由 CI 和维护者的批准来决定。打开 PR 几分钟后
收到详细的机器人评论不必惊讶 —— 对正确的予以处理，对错误的在回复中
反驳。

**提交与 PR 约定：**使用带 scope 的 conventional-commit 风格
（`fix(dub): …`、`feat(setup): …`），并在标题或正文中关联 issue
（`Closes #N` / `Refs #N`）。

### 使用 AI 智能体贡献 <a id="contributing-with-ai-agents"></a>

这里的许多贡献是用 Claude Code、Cursor 及类似智能体构建的 —— 欢迎，
但质量门槛与手写 PR 相同（真实 bug、正确的修复、回归测试；见下文的质量关卡）。

你以自己的名义、用自己的 git 身份提交智能体辅助的工作。不要在提交或 PR 描述中
致谢智能体：不要为 AI 智能体写 `Co-authored-by:` trailer，不要
"Generated with …" 行，不要智能体会话或分享链接（claude.ai、chatgpt.com），
也不要 `Claude-Session:` trailer。携带这些内容的 PR
会被 `commit-identity` 检查判为失败。作为人的共同作者是受欢迎的，
包括名字与某个智能体同名的（例如 Claude、Jules 或 Devin）。已知的智能体
邮箱地址仍会被阻止。身份工作流运行基线分支的策略并发布
`Commit identity policy`；在你的 PR 中修改检查器或工作流也无法绕过它。

每个 head 提交只保留一个打开的 PR。CLA 检查会拒绝重复的 head，因为
GitHub 提交状态按 SHA 共享，即使 PR 描述或作者不同。关闭重复项，
并在保留的那个 PR 上评论 `recheck`，然后重新运行其受信任的
身份工作流。

一个实用建议：这个代码库很大，每个会话都向你的智能体重新解释
它会快速消耗上下文和 token。持久记忆层可以解决这个问题 ——
智能体可以回忆架构、约定和你过去的发现，而不是每次都重新阅读代码树。
[**memxt**](https://github.com/debpalash/memxt)
（100% 本地、基于 MCP、由本项目维护者构建）正是为此而生；
任何 MCP 记忆服务器都可以。把它与仓库的智能体 skill 搭配使用 ——
`npx skills add debpalash/VoiceStudio` —— 让你的智能体从第一个提示词起
就知道项目的硬性规则。

## 你的 PR 必须通过的质量关卡

仅文档和仅测试的改动在 PR 和推送到 `main` 时会跳过运行时测试、桌面/移动端
构建和 Docker 镜像重建。必需的
`Tests (backend + frontend)` 检查会报告显式跳过，以便分支保护
仍然有效。混合改动、工作流/构建配置、依赖和捆绑应用图标仍会运行其
正常检查，对 UI crawler 工具链的改动（`.github/scripts/ci_scope.py` 中的
`CI_HARNESS`）也是如此，因此 crawler 任务会检查自己的改动；未知或被截断的
变更列表会运行所有检查。手动运行和计划审计仍为完整运行。CLA、提交身份
和机密扫描仍会运行。当 PR 的打开者尚未签署 CLA 时也适用相同的跳过
（见 [贡献许可](#contribution-licensing)）。提交仅测试的 PR 前，先在本地
运行受影响的测试。Docker Hub 概览编辑仍通过小型
`dockerhub-description.yml` 工作流发布，不重建镜像。

- **Gallery pin：** 修改 `omnivoice-gallery` 子模块的 PR 必须沿 gallery 的 `main`
  向前推进它（`.github/workflows/gallery-pin.yml`）。
  如果在一个本不打算改动 gallery 的 PR 上失败，说明 checkout
  中有过期的子模块：运行 `git submodule update omnivoice-gallery`，
  并把该改动从提交中移除。
- **来自 fork 的首次 CI 运行：** 来自 fork 的 PR 在 CI 开始前会等待
  维护者批准（`external-pr` 环境）。
  本仓库中的分支会立即开始。
- **必需检查：** `Tests (backend + frontend)` 是 `main` 要求的一项 CI 状态。
  它会等待 `ci.yml` 中的每个任务，并在其中任何一个失败时失败，
  因此 UI crawler、Desktop UI 或 release smoke 变红也会阻止合并。
- **Release smoke：** 每个可能影响桌面应用的 PR 都会像发布时那样在 Linux 和
  macOS 上打包它，但不含安装程序或签名凭据：`electron-builder --dir`
  （它会构建捆绑的 `voicestudio` 命令和原生辅助程序）、发布的打包契约、
  glibc 下限和 bundle 签名检查、打包启动冒烟测试（在 Linux 上通过
  `voicestudio` 入口，即 AppImage 启动它的方式）以及
  `electron/tests/cli-bundle-smoke.mjs`。
- **Install smoke：** 三系统安装（`install-smoke.yml`，每个系统 6-10 分钟）仅在
  PR 触及影响安装的文件时运行：清单和锁文件、安装器脚本、
  Electron 打包、运行时设置代码（`electron/src/main/` 的设置、运行时、
  wheel 预取和 pypi 镜像模块；`backend/services/sidecar_*.py`、`media_tools.py`、
  `endpoint_race.py`）、`deploy/install-worker/` 或工作流本身，且不会为仅文档或
  仅测试的改动运行。推送到 `main` 使用相同的路径列表和仅文档/仅测试跳过规则；
  手动运行总会执行它。较新的推送会取消被取代的 PR 运行。
  `tests/test_install_smoke_workflow.py` 保持该路径列表完整。
- **CI 范围：** 对于某个 PR，如果其每个改动文件都是 `backend/`
  （`backend/assets/` 除外）、`omnivoice/`、`docs/` 或 `mobile/` 下的*编辑或新增*，
  `tests/` 或 `scripts/` 下的 Python 文件
  （桌面构建运行或随附的脚本除外：`freeze_cli.py`、
  `smoke_windows_rocm.py`、`check_glibc_floor.py`），
  根目录的 `*.md`、`Makefile`，或 `ci.yml` 和
  `electron-*.yml` 以外的工作流，则仅 Electron 的任务（UI crawler、Desktop UI、
  Linux 原生包、release smoke、`Tests (Electron)` 和 `Electron renderer smokes`）
  会被跳过。任何其他路径（包括 `pyproject.toml`、`uv.lock`、`package.json`、
  `bun.lock` 和共享测试夹具）、任何不是纯编辑或新增的文件（**删除、重命名**、
  复制或类型变更）、3,000 个或更多文件，以及对 `main` 的每次推送都会运行完整
  矩阵；检测失败时也是如此。被跳过的任务在 PR 中显示为 skipped。如果将来
  开启合并队列（需要组织持有的仓库；见
  `docs/RELEASING.md` → Merge queue），队列运行会对队列提交相对其基线
  应用相同规则（300 个文件或更多则运行一切）。该规则就是
  `.github/workflows/ci.yml` 中的 `changes` 任务。
- **Nix 构建范围：** 可选的 flake 工作流在 PR、main 推送和合并组上使用共享的
  `.github/scripts/ci_scope.py` 检测器。仅文档和仅测试的编辑，包括内联测试和
  `docs/install/nix.md`，会产生显式的成功跳过。运行时/混合改动、
  flake/配置/锁文件、捆绑 logo、许可证数据和共享运行时 CI 工具链仍会构建；
  未知、失败或被截断的变更检测会运行构建。合并组保留该软件包的移动端
  排除项和无关的 `.github/` 排除项；Nix 工作流本身始终符合条件。显式的
  手动/发布事件仍为完整运行，现有的未签署 CLA 拦截仍然有效。
- **移动端产物：** 当首次尝试失败且运行未被取消时，上传会在十秒后
  重试一次。两次尝试使用相同的产物名称和输入；重试失败仍会使任务失败，
  且 pass-cache 标记在最终上传后仍会保留。原生测试绝不会因上传失败
  而被跳过。
- **成功运行缓存（pass cache）：** 当确切输入已经通过时，`ci.yml` 中的重量级任务
  （Python 测试、Electron 任务、UI crawler、Desktop UI、release smoke、smokes）
  以及 `mobile.yml` 中的任务（iOS、Android 及其推理测试）会跳过其步骤，
  并且仍然算通过。每个任务会对其读取文件的 git 条目（模式、内容和路径）进行哈希，
  再加上其工作流文件和 `.github/actions/ci-pass`；
  绿色运行会在最后一步于该键下保存一个空的缓存标记。只有 PR 和合并队列运行
  会跳过；推送到 `main`、手动运行、发布以及 CLA、身份和安全检查始终完整运行，
  且 `main` 的运行会保存 PR 复用的标记。每个任务在其 `ci-pass` 步骤旁
  列出其输入；当任务开始读取这些输入之外的新文件时，请在那里添加。
  要强制执行完整运行，请在分支上使用 **Run workflow**。
  `tests/test_ci_pass_cache.py` 检查该门控。移动端 pass 键还包括共享诊断策略、
  目的地和黄金事件夹具。两个 iOS pass 键只排除 Android 实现/构建子树；
  iOS、共享契约、原生固定版本和资源生成器输入仍会使它们失效。
  此缓存仅对 PR 和合并组运行复用先前的绿色结果；缓存绝不会跳过 main 推送、
  手动验证或发布构建。iOS 截图巡览在截屏前会等待可点击的原生标签页、
  其选中状态及其目的地。导航失败会记录一次测试失败并停止该巡览，
  而不是收集上一页的截图；它从不重试点击。
  `Security` 工作流以相同方式工作：对于只编辑 `docs/` 或 `mobile/` 下文件
  或 Markdown 的 PR，CodeQL、bandit 和依赖审计会被跳过，而机密扫描
  始终运行（规则：其自身的 `changes` 任务）。
  `main` 上的 Docker 镜像构建会跳过仅触及 `docs/`、`mobile/`、
  `changelog.d/` 或 `CHANGELOG.md` 的合并。
- **已关闭的 PR 会停止其 CI：** 合并或关闭 PR 会取消其排队和运行中的 PR 工作流
  （`.github/workflows/cancel-closed-pr-runs.yml`）；
  仓库并发任务上限为 20，因此它们只会拖慢别人。
  维护者可以从 Actions 标签页对整个仓库运行相同的清理
  （`cancel-closed-pr-runs`，默认 dry run）。该扫描在四分钟的工作预算内
  增量请求取消，为在五分钟任务上限之前发出最后一次有界请求留出时间。
  已接受的请求并不证明取消已完成；HTTP 409 拒绝会报告为 skipped。
  有上限的搜索使用有界的 30 天恢复窗口。发现饱和或被截断、
  查找失败以及取消失败的请求会在保留符合条件的部分进度后返回非零结果；
  不会发出强制取消。缺少行的短搜索会针对延迟取消进行一次有界重扫；
  即使新到达者增加了合计 ID 数，重试自身的计数也必须覆盖其报告的
  总数。未解决的总数保持不完整。
  每个日窗口都会对照其自身报告的总数进行检查，因此其他位置的新到达者
  无法掩盖被截断的窗口；其重试计入窗口预算。关闭事件清理和仓库扫描都会在
  每次原本符合条件的取消之前，重新分页列出仓库的打开 PR：
  提交关联 API 可能遗漏一个 SHA 已在默认分支上的打开 PR。
  打开的 head/merge SHA、关联的 PR 编号，或匹配的 head 仓库
  和分支都会保留该运行，包括 head 已前进的重新打开 PR。
  每次刷新需要连续两次完整的匹配归属清单，限制为三次读取、每次最多十页；
  重复的 PR 编号或不稳定的清单会保留该候选并报告检查不完整，
  同时后续候选仍可检查。仅外观的 PR 更新不影响这一身份比较。
  缺少归属证据或打开/关闭查找不完整会保留该运行。正向的打开 PR 匹配
  可以在没有分支元数据的情况下保留一个运行；否则必须有其 head 仓库和分支，
  即使它列出了 PR 编号。缓存的关闭记录绝不会绕过此刷新。
  运行必须早于最初已知的最早关联 PR 关闭时间，
  从而保护由任一关闭事件启动的工作。
  直接清理仅在所请求 PR 自身关闭记录的 API 响应明确表示已关闭且
  `merged: false` 时，才将其用于空的提交关联。已合并或未知的合并状态
  不能提供该回退；仅凭空结果永远不能授权仓库范围的清理。
- **跨平台一致性（硬性规则）：** 任何在默认模式下发布的内容都必须在 macOS、
  Windows 和 Linux 上行为一致。平台特定的*实现*没问题；平台分歧的*默认行为*
  是 P0。仅限平台的功能必须放在显式选择加入之后（设置开关、环境变量
  或 CLI 标志）。
- **i18n —— 每个 locale（硬性规则）：** 每个面向用户的字符串都要经过
  `t('...')`，并且该键必须存在于目录的**每个**文件中：
  `electron/src/renderer/src/i18n/locales/`（由
  `tests/test_locale_parity.py` 和 `bun run --cwd electron locale:check` 检查，
  后者还会在某个 `en.json` 键没有任何代码引用时报错；请从每个 locale 中
  删除它，或者在代码动态构建该键时为其添加前缀到
  `electron/tests/locale-source-keys.mjs` 的 `ALLOWED_PREFIXES`）。要翻译；
  不要把英文复制到非英文 locale 中。CI 会在 `tests/test_no_hardcoded_cjk.py`
  允许列表之外出现硬编码 CJK 时失败（为合法的功能性 CJK 在 `_ALLOWED_FILES`
  中补充并附上理由）。
- **DB schema 变更**必须通过带经过测试的升级路径的 alembic 迁移 —— 现有的
  `omnivoice_data/` 必须无需手动步骤即可继续工作。
- **引擎向后兼容：** 已安装的引擎（磁盘上的模型权重）不得要求重新安装
  或重新下载。
- **Local-first（本地优先）：** 不新增出站调用，并且应用必须在拒绝所有提示的
  情况下完全离线工作。唯一被许可的例外是：
  - **由用户启动的首次运行设置：** 当找不到可用的副本时，从 GitHub
    （`zackees/ffmpeg_bins`）下载经过 SHA-256 校验的固定版本
    ffmpeg/ffprobe（`backend/services/media_tools.py`）；在受限网络上
    选择下载端点的 huggingface.co 与 hf-mirror.com 可达性探测，当用户已设置端点时
    跳过（`backend/services/endpoint_race.py`）；依赖安装时下载
    `uv.lock` 中固定的软件包，来源为锁定的 URL，或用户选择的区域镜像，
    或 Auto 区域选定的镜像（包括在确认源站临时故障后进行保留哈希的
    PyPI 故障转移），其中包括并行的多连接 wheel 预取
    （`electron/src/main/wheel-prefetch.ts`；所有者于 2026-10-27 批准）；
    Auto 区域的速度检查，它从 files.pythonhosted.org 和
    mirrors.aliyun.com 读取某个锁定 wheel 的开头（各一次范围请求，
    带超时，不重试），并在任何存疑时保留 PyPI
    （`electron/src/main/pypi-mirror.ts`）；用户点击的设置连接检查，
    通过设置代理从受影响软件包的固定 URL 请求 256 KiB，
    限制在 15 秒内，且不上传；以及 Hugging Face 模型下载
    （以安装状态或用户显式操作为前提）。
  - **用户明确选择的 Windows ROCm 设置**（所有者于 2026-10-26 批准；
    2026-11-09 扩展）：来自 `repo.radeon.com` 和
    `stable.repo.amd.com/rocm/whl-next/` 的匹配 AMD SDK 与 PyTorch wheel，
    来自 OpenNMT/CTranslate2 GitHub Releases 的固定 HIP CTranslate2 归档，
    以及本仓库用 `.github/workflows/ct2-rocm-windows.yml` 构建并在自己的
    GitHub Releases 上发布的 HIP CTranslate2 wheel。每个产物的 SHA-256 都在
    `scripts/windows-rocm-recipe.json` 中固定，并在使用前校验。这个可选
    安装器让其他所有软件包保持其已安装（锁定）版本，只对新增内容
    使用常规包索引；校验以及可选的本地模型冒烟测试从不获取模型或使用网络。
    VC++ Redistributable 是手动前置条件；选择加入的 Windows ROCm
    源码设置会在本地检查它，缺失时停止。
  - **为用户已选择的现有 Python 修复依赖**
    （所有者于 2026-11-09 批准）：在用户审阅计划并确认后，
    从 PyPI 向该解释器 `pip install` 列出的缺失软件包
    （`electron/src/main/ipc.ts`）。
  - **由用户启动的可选引擎安装**（所有者于 2026-11-07 批准）：
    在可选引擎上点击 Install 或 Repair 会从 GitHub 获取其上游源码
    （先浅克隆分支末端，再检出已评审的提交，若克隆或检出失败则
    使用该提交的源码归档），以及引擎所需的任何辅助源码（以 GitHub 归档形式，
    固定提交）：CosyVoice 的 Matcha-TTS、PyWorld 和 World；当引擎需要
    未安装的版本时，从 `astral-sh/python-build-standalone` GitHub Releases
    （或区域镜像）获取由 uv 管理的 Python；其 Python 包
    来自 PyPI 或用户选择的镜像；主机的 PyTorch 构建来自
    `download.pytorch.org`（`cu128` 或 `cpu`；在 Linux AMD 主机上，支持
    ROCm 的引擎使用发布其 Torch 版本的 ROCm 索引，用户设置的
    `OMNIVOICE_TORCH_INDEX` 会替换它），uv 也可能从该索引解析其他软件包；
    以及对于在安装期间获取权重的引擎，其 Hugging Face 权重
    固定为已评审的修订（`backend/services/sidecar_install.py`）。跳过该步骤的引擎
    会在首次使用时下载权重，属于上面的 Hugging Face 模型下载。Torch 固定
    到确切的版本；其他软件包遵循引擎自身的要求
    （精确、范围或不固定）。任何内容都不做哈希固定。检查
    引擎是否已安装不会下载任何内容。
  - **用户打开或启用的 Gallery：** 来自 jsDelivr 的社区 gallery 清单
    及其 GitHub 托管的预览（`backend/api/routers/community.py`）；
    语音预览 gallery 来自 `omnivoice-gallery` GitHub Releases 的签名下载，
    且仅在设置中启用之后（`backend/services/gallery.py`）。
  - **配音演示视频，仅在用户于 Dub 演示卡片中点击 Download 时**
    （所有者于 2026-11-21 批准）：五段约 10 MB 的片段，
    在 `backend/assets/samples/demo/dubbing/demo_assets.json` 中固定 sha256 和大小，
    来自 `debpalash/omnivoice-gallery` 的 `dub-demo-v1` 预发布
    （`backend/services/demo_assets.py`）。安装或启动时不获取任何内容；
    离线时，卡片显示内置的海报静帧。
  - **针对 GitHub Releases 的打包应用更新检查**，以及从同一发行版后台
    下载找到的更新（默认开启；设置 → 更新 → 自动下载更新 可将其关闭，
    关闭后下载会等待用户）（`electron/src/main/updater.ts`）。
  - **yt-dlp 更新**，来自 PyPI，仅在用户点击更新时
    （`backend/services/media_tools.py`）。
  - **VoiceStudio Cloud 账户功能，仅在用户开启之后**
    （首次运行设置或 设置 → 账户；默认关闭，跳过即为关闭）：
    从 `app.voicestudio.sh/auth/app` 开始的浏览器登录（仪表板
    负责登录和批准），在 `app.voicestudio.sh/auth/app/token` 进行的
    一次性代码交换，在 `id.voicestudio.sh` 进行的 token 刷新和吊销，
    以及位于 `appapi.voicestudio.sh` 的账户 API，全部
    由 Electron 主进程发起（`electron/src/main/account/`，端点和客户端 ID 在
    `config/account.json` 中），
    并且，仅在用户同时开启云同步之后，从后端与
    `appapi.voicestudio.sh/v1/sync` 进行设置同步
    （`backend/services/cloud_sync/`），后端只能使用主进程发放的
    token 进行调用。关闭任一开关都会立即停止所有请求；退出登录或
    关闭账户功能会发送一次尽力而为的 token 吊销，并
    始终在此设备上忘记会话，即使离线也是如此（退出登录最多等待
    网络 5 秒）。
    在开启账户功能并登录期间，应用还会发送周期性
    签到（`POST appapi.voicestudio.sh/v1/account/app-check`：仅应用名称、
    应用版本和操作系统），以便服务器知道你使用的应用和
    版本；它不授予任何权限，并会在退出登录或
    关闭账户功能时立即停止。
  - 以预填充的 GitHub Issue URL 形式在用户浏览器中打开的 bug 报告。
  - **手机端内容报告，仅在用户于生成结果的 Report 表单中点击 Send 时：**
    `appapi.voicestudio.sh/v1/content-reports`，包含原因、可选注释和键入的
    文本、应用版本和模型；不含音频、账户或设备标识符
    （`mobile/contract/SPEC.md` → Reporting generated content；
    Google Play 的 AI 生成内容政策所要求）。
  - Supermetry 分析，仅在首次运行同意提示中回答 yes 之后，该提示
    在全新安装的运行时设置之前询问，以便统计设置阶段和失败代码
    （`backend/core/analytics.py`，白名单的无内容元数据）。
  - 向 Supermetry 应用 intake 发送的自动失败报告
    （`https://app.supermetry.com/api/public/v1/app-events`，或所有者配置的
    打包目标 `https://app.voicestudio.sh/api/public/v1/app-events`，
    所有者于 2026-11-16 设置），当配置了构建/运行时应用
    凭据时使用前者，否则使用相同的现有公共事件端点，
    且仅在单独的 **自动错误报告** 选择加入之后（所有者于
    2026-11-14 批准）。默认关闭，包括对现有分析用户也是如此；元数据
    遵循 `config/diagnostics.json`。Electron 主进程负责桌面端上传，即使
    设置/后端失败；源码/Docker 和两个原生手机端各自负责
    其同意。发布 CI 仅从 GitHub Actions Secrets 接收应用 ID 和
    ingest key，绝不接收公共仓库变量或记录的值；
    fork 构建不会收到上游应用凭据。
    `SUPERMETRY_APP_HOST` 是显式的、默认未设置的运维方
    覆盖项；任何其他生产主机都需要所有者批准和文档说明。
    单独的 `diagnostics.sessionPings` 构建标志默认仍为关闭，且
    仍需要诊断同意。撤回会停止投递并使排队的报告失效。
    不上传音频、文本、异常消息、日志、用户路径、凭据、截图
    或崩溃转储；见 `docs/electron-privacy.md`。
  - GitHub star 数（无凭据或 referrer，显示期间每 20 分钟
    刷新一次）。

  添加到这个清单需要所有者批准。绝不要记录或持久化机密信息或
  绝对主目录路径。
- **安全姿态：** 后端提供 loopback HTTP —— 把每个
  query/path/form 参数都当作敌意输入。用户选择的文件系统目标
  在 Electron 主进程中授权（原生保存对话框），绝不通过 HTTP 参数。
- **CI 供应链：** `.github/workflows/` 中的每个远程 action 都固定
  到完整的 40 字符提交 SHA，并带 `# vX.Y.Z` 尾随注释
  （`tests/test_actions_pinned.py`）；Dependabot 每周更新固定版本。形状
  检查无法证明某个 pin *就是*其注释所指的提交，因此每周的
  `action-pin-verify.yml` 运行会解析每一对不同的 action/label
  （`scripts/verify_action_pins.py`）；用
  `VOICESTUDIO_VERIFY_ACTION_PINS=1 uv run pytest tests/test_workflow_action_pins.py` 在本地复现。

## 贡献许可 <a id="contribution-licensing"></a>

VoiceStudio 采用 **AGPL-3.0-only**，维护者还提供
**商业许可证**（见 [LICENSE-NOTICE.md](../LICENSE-NOTICE.md)）。在 PR 可以合并之前，
每位非豁免的人类贡献者 —— 打开者、提交作者和共同作者 ——
需签署一次 [贡献者许可协议](CLA-1.0.md)。
[检查器](scripts/cla_check.py) 会豁免其配置的维护者和
机器人账户 ID。你保留自己的版权。该协议允许
维护 VoiceStudio 的公司 Yupcha Softwares Private Limited
在 AGPL-3.0 应用和商业构建中发布你的作品。作为回报，公司承诺：当你的贡献
出现在公开的 VoiceStudio 仓库中时，它将继续以
AGPL-3.0 或其他 OSI 认可的许可证在该处提供（CLA 第 4 节）。AI 智能体不能作为
共同作者（见 [使用 AI 智能体贡献](#contributing-with-ai-agents)）；
提交工作的人为其签署。

对于未签署的 PR，每日 CLA 提醒会启动 3 天的等待期，
显示其 UTC 截止时间，并在中途发送一次提醒。
签署只需一分钟。截止时间过后，维护者可以在不使用该贡献的情况下
独立处理底层 issue。PR 保持打开，
截止时间之后仍欢迎签署。计时器在提醒首次检测到未签署贡献者时
开始；PR 上已经显示的截止时间（在此变更之前为 14 天）保留其日期。

当打开 PR 的人尚未签署时，CLA 检查会将其拦住：它会把 PR 转为草稿
（CodeRabbit 和 Greptile 会跳过草稿）并在评论中说明，
附上签署步骤和给你的 AI 编程智能体的提示。CI 会跳过其重量级任务，
必需的 `Tests (backend + frontend)` 检查会报告 "CLA not signed yet"。
CLA、CLA gate、提交身份和机密扫描检查仍会运行。一旦你签署 —— 在
PR 上或签署 issue 上 —— 检查会将 PR 标记为可评审
（除非你自己将其设为草稿），并重新运行它跳过的 CI。
在签署之前标记就绪会将其退回草稿。如果 CI 尚无法
重启（仍有运行在进行），评论会说明；之后评论
`recheck` 重试。维护者、机器人和已签署的打开者永远不会被拦住。

当仍有人需要签署时，**CLA** 检查会在你的 PR 上评论。
要签署，请将以下内容作为新评论发布，独占一行：

```text
I have read the VoiceStudio CLA 1.0 and I hereby sign it.
```

签名覆盖你先前和未来的贡献。CLA 检查
会识别其他需要签署的人或需要人工评审的情况。
新贡献者可以先签署：在打开 PR 之前，将同一行发布到
[签署 issue (#2586)](https://github.com/debpalash/VoiceStudio/issues/2586)，
或者如果你愿意，直接发布到 PR 上。如果维护者
把你的 PR 折叠进另一个 PR，同一签名仍然适用。
如果 PR 包含 `Supersedes #N`，其 CLA 检查也会覆盖
PR #N 的非豁免人类打开者、提交作者和共同作者。
以前贡献过但没有打开的 PR？将
同一行发布到 [标记为 `cla` 的 issue](https://github.com/debpalash/VoiceStudio/issues?q=label%3Acla)。如果检查列出了某个无法关联到
GitHub 账户的提交，要么把该提交邮箱添加到你的账户（设置 → 邮箱），要么
用账户上的邮箱重写这些提交（`git commit --amend
--reset-author`，或交互式 rebase）并再次推送。评论 `recheck` 可在
不推送的情况下运行检查。作为工作的一部分贡献？你的雇主
先签署 [Corporate CLA](CCLA-1.0.md)，你自己仍需签署 CLA。
添加 `Signed-off-by:` 行（DCO）值得赞赏，但不能
替代 CLA。

---

## 需要帮助？

- **卡在设置上？** 在 [Discord #help](https://discord.gg/bzQavDfVV9) 中提问
- **不确定从哪里开始？** 看看 [适合新手的 issue](https://github.com/debpalash/VoiceStudio/labels/good%20first%20issue)
- **想讨论较大的改动？** 在编码前开一个 [discussion](https://github.com/debpalash/VoiceStudio/discussions) 或 Discord 线程

感谢你的贡献！🎙️