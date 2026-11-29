<!--
第一次提交 pull request？除非符合 CLA 检查器的豁免政策，否则请签署一次
Contributor License Agreement（贡献者许可协议），在创建 PR 之前或之后均可：
https://github.com/debpalash/VoiceStudio/issues/2586
你的签名将覆盖你未来的贡献。其他所有非豁免的人类提交作者与共同作者
也必须在合并前签署。如果本 pull request 包含 `Supersedes #N`，
则同样包括 PR #N 中非豁免的人类发起人、提交作者与共同作者。
在发起人签署之前，CLA 检查会让该 pull request 保持草稿状态，其重负载 CI
也会继续等待。签署后会重启 CI，并将该 pull request 标记为可供审查；
唯一例外是你自己设为草稿的那个：它会保持草稿状态，直到你将其标记为就绪。
-->

<details>
<summary>使用 AI 智能体？把这段交给它</summary>

```text
Before changing anything, read https://github.com/debpalash/VoiceStudio/blob/main/.github/AGENT_PR_GUIDE.md and follow every step in it. Finish every step before you ask for review.
```

</details>

## 概述

<!-- 简要描述本 PR 做了什么。 -->

## 变更

<!-- 列出本 PR 中的关键变更。 -->

-

## 类型

<!-- 勾选适用的一项。 -->

- [ ] 🐛 缺陷修复
- [ ] ✨ 新功能
- [ ] ♻️ 重构
- [ ] 📝 文档
- [ ] 🧪 测试
- [ ] 🔧 CI / 构建
- [ ] 🚀 发布准备

## 测试

<!-- 你是如何测试这些变更的？ -->

-

## 检查清单

- [ ] 我已在本地测试过
- [ ] 每一位非豁免的人类提交作者都已签署 [CLA](https://github.com/debpalash/VoiceStudio/blob/main/.github/CLA-1.0.md)（**CLA** 检查会告诉你具体做法）
- [ ] 我已更新相关文档（如适用）
- [ ] 用户可见的变更：我已添加一行 `changelog.d/<PR#>.<type>.md` 片段（不是 `CHANGELOG.md`）
- [ ] 本 PR 中没有本机路径、日志或个人环境信息
- [ ] 受维护的版本文件已同步（如属 owner 要求的版本号提升）：根目录 `package.json`、`pyproject.toml`、`backend/core/version.py` 以及各 lockfile
- [ ] 如果本 PR 改变了运行时行为，`tests/fixtures/omnivoice_data/` 的回归夹具仍能在 `smoke-matrix` CI 任务（macOS + Windows + Linux）上顺利加载并通过

## 发布节奏

VoiceStudio 采用 **continuous-to-main** 发布模式——没有候选版本，也没有浸泡窗口。
每个合并的 PR 都会立即成为滚动源码（`main`）和 Docker `:latest` 的一部分。
Electron 产物演练用于验证桌面安装包，但不进行实际发布。
版本号提升需要 owner 批准；通过验证的发布从 `main` 打标签，
并按照[发布清单](../docs/RELEASING.md)显式发布。
希望获得稳定性的用户可安装 Electron 发布版，或将 Docker 固定到 `:stable`。
