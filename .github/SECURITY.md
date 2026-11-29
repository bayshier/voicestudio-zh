# 安全政策

## 支持的版本

| 版本 | 是否支持 |
|---------|-----------|
| 最新的 0.5.x 版本（以及 `main`） | ✅ 所有修复（包括安全修复）都会合并到这里 |
| 较早的版本，包括最终的 Tauri 构建（≤ 0.5.3） | ❌ 不提供回溯移植 —— 请升级（[Tauri 迁移指南](../docs/electron-migration.md)） |

## 模型供应链

VoiceStudio 仅支持来自**公开、可验证来源**的模型（Hugging
Face 仓库、官方项目发布）。私下出售或受限访问的模型文件
不受支持：来自私有来源的归档可能携带任何内容
（捆绑的可执行文件、被修改的配置），而且没有其他人能够验证或
复现它。请将任何私下分发的模型文件视为不可信的
下载，并且绝不要运行与模型归档捆绑在一起的可执行文件。

## 报告漏洞

**请勿为安全漏洞创建公开 issue。**

请改为通过以下渠道之一私下报告：

1. **GitHub Security Advisories**（首选）—— [报告漏洞](https://github.com/debpalash/VoiceStudio/security/advisories/new)
2. **电子邮件** —— 请将详情发送至 **security@voicestudio.sh**

### 应包含的内容

- 漏洞的描述
- 复现步骤
- 潜在影响
- 建议的修复方案（如果你有的话）

### 响应时间表

| 阶段 | 时间 |
|------|----------|
| 确认 | **48 小时**内 |
| 初步评估 | **5 个工作日**内 |
| 修复或缓解措施 | **30 天**内（严重漏洞）、**90 天**内（非严重漏洞） |
| 公开披露 | 在修复版本发布之后，与报告者协调进行 |

### 适用范围

VoiceStudio 默认**100% 在本地**运行。主要的攻击面是：

- **网络暴露** —— 如果用户在没有反向代理的情况下绑定到 `0.0.0.0`
- **模型下载** —— 通过 HTTPS 从 Hugging Face Hub 获取
- **依赖供应链** —— Python/npm 软件包
- **文件处理** —— 由 FFmpeg、torchaudio 等处理的音频/视频上传

### 不在适用范围内

- 上游依赖（PyTorch、FFmpeg 等）中的漏洞 —— 请向上游报告
- 需要物理接触机器的问题
- 社会工程学攻击

## 自动化扫描

每次发往 `main` 的 pull request 与推送都会运行 [`.github/workflows/security.yml`](workflows/security.yml)：

- **gitleaks** —— 密钥扫描（一旦发现凭据泄露就让 CI 失败）
- **CodeQL** —— Python + JavaScript/TypeScript 静态分析 → Security 选项卡
- **bandit** —— Python 静态分析 → Security 选项卡
- **pip-audit** / **bun audit** —— 依赖公告检查（仅报告）

pull request 在创建时还会由 **CodeRabbit** 和 **Greptile**
GitHub Apps 进行审查。

## 源码归档

GitHub 的源码 ZIP 和 tarball 会通过
`.gitattributes`（`export-ignore`）省略 `tests/test_scam_guard.py`。这个仅存在于仓库中的审核测试包含
被复制的诈骗命令与编码命令示例，当它以源文本形式分发时可能触发杀毒软件的
启发式检测。Git 克隆与 CI 会保留该测试
及其完整覆盖率；审核脚本和应用程序/构建文件仍保留在
源码归档中。请克隆仓库以运行完整的测试套件。

这一打包上的预防措施并不能确定是哪个文件导致了杀毒软件的
判定，也不能保证扫描结果干净。请针对归档中的
具体文件核实任何已报告的检测结果，并在做出
更改后重新扫描新生成的归档。

### 手动执行 VirusTotal 检查

运行 `make virustotal` 可创建并上传 **已提交的 HEAD** 源码 ZIP，
使用与 GitHub 相同的归档排除规则。如果要检查
未来的源码下载包，请先提交更改。要检查已有的 ZIP、安装程序或单个
公开脚本，请改用 `make virustotal FILE=/path/to/file`。本地改动与
未跟踪的文件不会包含在默认归档中。

如需远程扫描，请设置仓库的 Actions secret `VIRUSTOTAL_API_KEY`，
并手动触发 [VirusTotal 工作流](workflows/virustotal.yml)：

```bash
gh workflow run virustotal.yml --repo debpalash/VoiceStudio --ref main
```

该工作流必须首先合并到默认分支。它扫描
所选分支已提交的源码 ZIP，保持 API 调用串行，并将
报告链接和厂商结果添加到 Actions 运行摘要中，即使检测结果
导致任务失败也会如此。本地的 `make virustotal` 无法读取仓库的 Actions secret；
它使用下文所述的本地提示/环境变量。

该命令会在隐藏提示中要求你输入 API key 而不保存它，或者从环境变量中
读取 `VIRUSTOTAL_API_KEY`。请从你的
[VirusTotal 账户](https://docs.virustotal.com/reference/getting-started)获取密钥；
绝不要提交该密钥，也不要将其粘贴到 issue 中。需要 Python 3.11+、Git 和 Make
（如果你的 Python 可执行文件名为 python，请使用 `make virustotal PYTHON=python`）。

上传内容会进入 VirusTotal 的共享数据集：请仅将此命令用于公开的
源码/产物，切勿用于录音、模型、用户数据或私有文件。这是
供维护者手动使用的工具；应用程序、自动 CI 和发布流程从不调用它。
[公共 API 条款](https://docs.virustotal.com/reference/public-vs-premium-api)
将使用限制为每分钟 4 次请求、每天 500 次，并排除商业产品
或服务，以及不会贡献新文件的业务工作流。当这些条款不覆盖你的用途时，
请使用适当的付费许可。

该工具将请求间隔设为 16 秒，在文件超过 32 MiB 时会自动请求
[大文件上传 URL](https://docs.virustotal.com/reference/files-upload-url)，
并以流式方式上传最大 650 MiB 的文件。
VirusTotal 旧版 HTTP 表单 `www.virustotal.com/_ah/upload/` URL 会在上传前
于本地升级为 HTTPS；凭据和文件绝不会通过
HTTP 发送。其他来源和重定向仍会被拒绝。它会打印 SHA-256、报告 URL、
分析 ID 和被标记的厂商标签，并最多等待 10 分钟以获取结果。
退出状态为 0 表示分析完成且无标记，1 表示恶意或
可疑检测，2 表示错误或分析结论不确定/仍在进行中。
超时以及不受支持的引擎并不能证明文件是安全的。
如果只需上传，请运行 `python3 scripts/virustotal.py FILE --no-wait`；其
成功退出仅表示上传已被接受，并不表示已完成一次干净的扫描。

## 面向用户的安全最佳实践

- **未经认证时，不要把 VoiceStudio 暴露到回环接口（loopback）之外。** 该 API 在回环接口上默认不进行认证。在开放远程访问之前，请按 [API 认证](../docs/api-auth.md) 中所述设置 `OMNIVOICE_API_KEY`（或为局域网访客启用应用内共享 PIN），并通过反向代理或 Tailscale 等私有网络使用 TLS。
- **浏览器访问仅限于 VoiceStudio 自身的界面。** 其他网站无法向本地 API 发送请求，并且请求必须通过 `localhost`、IP 地址或已配置的主机名（`OMNIVOICE_ALLOWED_HOSTS`）访问它；请参阅 [API 认证](../docs/api-auth.md#requests-from-other-websites-and-host-names)。
- **URL 导入仅获取公开地址。** 仅当你需要从自己网络中的服务器导入时，才设置 `OMNIVOICE_ALLOW_PRIVATE_URL_IMPORTS=1`。
  每个受保护的操作在开始前都会验证其实际生效的解析器钩子；
  与之无关的后台线程仍保留正常的网络访问能力。
- **保持你的安装为最新版本。** 桌面应用通过内置更新程序检查更新，在后台下载并验证更新（可在 Settings → Updates 中关闭该功能），并在重启或退出时安装更新。
- **审查模型来源。** 只从可信的 Hugging Face 仓库下载模型。
