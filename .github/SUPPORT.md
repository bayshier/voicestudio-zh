# 支持

## 在哪里获得帮助

| 渠道 | 最适合 |
|---|---|
| [Discord](https://discord.gg/bzQavDfVV9) —— `#help` | 安装配置问题、快速提问、分享结果 |
| [GitHub Issues](https://github.com/debpalash/VoiceStudio/issues) | Bug 与功能请求 —— 请使用模板；并附上诊断包（Settings → About → "Save diagnostic bundle"） |
| [GitHub Discussions](https://github.com/debpalash/VoiceStudio/discussions) | 设计问题、想法、展示与分享 |
| 安全问题 | **绝不要创建公开 issue** —— 请参阅 [SECURITY.md](SECURITY.md) 了解私下报告方式 |

## 卸载 / 移除所有数据

VoiceStudio 完全在本地运行 —— 没有什么需要停用，只需删除文件夹。
`scripts/uninstall.sh`（macOS/Linux）或 `scripts\uninstall.ps1`
（Windows）会先以试运行方式列出每个 VoiceStudio 文件夹及其大小，
并在加上 `--yes` 后删除它们。完整的各平台路径列表见
[docs/install/uninstall.md](../docs/install/uninstall.md)。

## 我们支持的模型来源

VoiceStudio 建立在这样的理念之上：它所运行的一切都是**开放且人人可用**
的：免费、公开、来源与许可可验证的模型
（Hugging Face 仓库、官方项目发布），这样整个社区都能
使用、测试和调试同一个东西。

**我们不支持私下出售、付费墙限制或受限访问的模型文件。** 私下交付的模型
无法被验证、复现或分享 —— 它不符合本项目的目标，涉及此类模型的
issue 将被礼貌地关闭。作为一条通用的安全规则，绝不要运行任何模型
归档中捆绑的可执行文件。

## 提交 bug 之前

1. 更新到最新版本（如果你跟进预览版，则更新到 `main`）—— 修复会持续发布。
2. 运行应用内自检：**Settings → About → Run self-check**。
3. 搜索已有的 issue；在已有的 issue 上添加 👍 并补充你的细节，而不是开一个重复的 issue。

## 响应预期

本项目是一个开源项目，在自动化分诊（triage）
机器人的协助下维护：issue 通常会在数小时内完成分诊，每份报告都会得到
经人工审核的回复。附带诊断包的可复现报告会得到最快的修复。
