# Localtype 下载与安装帮助

把口语草稿和零散想法整理成清楚的 AI 提示词。选中文字，即可优化、预览并复制或替换结果；也可按计划或目标任务整理需求。

## 下载测试版（Windows 0.6.3 / Mac M 系列 0.6.3）

| 你的电脑 | 下载 |
|---|---|
| Windows x64 | [下载安装器](https://github.com/newwying/localtype-downloads/releases/download/v0.6.3/Localtype-0.6.3-Windows-x64-Setup.exe) |
| Mac M 系列 | [下载安装包与安装必看](https://github.com/newwying/localtype-downloads/releases/download/v0.6.3/Localtype-0.6.3-macOS-AppleSilicon-with-guide.zip) |

Windows x64 与 Mac M 系列现提供 0.6.3。Mac Intel 本轮暂未提供，旧版仍可从历史发布下载。

**Mac 安装前先阅读 [安装必看](https://newwying.github.io/localtype-downloads/guides/mac-arm/安装必看.html)。遇到系统拦截时，先点“完成”或“取消”，不要点“移到废纸篓”。**

<details><summary>其他下载格式</summary>

- [Windows 安装器与离线指南](https://github.com/newwying/localtype-downloads/releases/download/v0.6.3/Localtype-0.6.3-Windows-x64-with-guide.zip)
- [Windows 0.6.3 文件校验清单](https://github.com/newwying/localtype-downloads/releases/download/v0.6.3/SHA256SUMS.txt)
- [Mac 0.6.3 文件校验清单](https://github.com/newwying/localtype-downloads/releases/download/v0.6.3/SHA256SUMS-macOS-AppleSilicon.txt)
- [仅 Mac DMG](https://github.com/newwying/localtype-downloads/releases/download/v0.6.3/Localtype-0.6.3-macOS-AppleSilicon.dmg)

</details>

## 开始使用

打开软件后跟随内置引导，连接自己的 AI 工具账号，再选中文字试一次优化。

0.6.3：AI CLI 登录失效时，悬浮窗直接提示并提供“重新登录”按钮；Mac 改善先回到其他应用选好文字、再点悬浮窗“优化”或“替换”时偶尔读不到选中文字或替换失败的问题。0.6.2：修复 Antigravity 指定模型时优化失败，推理强度改由所选模型决定；所用模型已不在 agy 列表时提醒；修复偶发“第一次失败、重试成功”；替换前的核对更宽容；先问再优化与优化历史改进；设置页按标签页保存。Mac 修复替换时偶尔用旧剪贴板内容覆盖前文、网页输入框里结果插在原文后面的问题；点 Dock 图标可唤出悬浮窗。0.6.0：启发增强可以“先问再优化”——遇到需要你拍板的点先问几道选择题，答完再生成提示词（默认关闭，在悬浮窗“＋”菜单开启）；更新 7 个内置模板及计划、目标模式规则，4 个不常用模板默认隐藏，可在设置中重新启用。0.5.1 起：新增 Claude Code 连接方式，Qwen Code、Kimi Code（实验性）。0.5.0 起：用 API 密钥直接连接 OpenAI、Gemini、Claude、DeepSeek、通义千问、Kimi 等，无需安装 CLI。0.4.16 起：应用内一键更新，Mac 升级保留辅助功能权限。0.4.15 起：内置安装与 AI CLI 调用自动使用系统代理，“测试当前模型”更准确，结果框内可再次优化，新增诊断报告。

0.4.11 已支持旧内置模型预设精简与恢复；自建或改过的配置保留。在模型页可“恢复升级前预设”。

[Windows English guide](https://newwying.github.io/localtype-downloads/guides/windows/Start%20here.html) · [Mac English guide](https://newwying.github.io/localtype-downloads/guides/mac-arm/Start%20here.html) · [Windows 安装帮助](https://newwying.github.io/localtype-downloads/guides/windows/先看这里.html) · [更新说明](https://github.com/newwying/localtype-downloads/releases/tag/v0.6.3)

当前为测试版。Windows 未进行发布者代码签名，首次下载或运行可能被系统拦截；先核实来源与文件校验，再按安装帮助处理。Windows 0.6.3 已实测从 0.6.2 覆盖安装保留配置、模板与历史（应用内更新机制已于 0.4.16 实测），并通过 Windows 原生界面验收；其他 API 厂商只用模拟服务端测试，Qwen Code、Kimi Code 尚未实测。Mac 0.6.3 使用自建证书签名，未经 Apple 公证，首次打开可能被系统拦截。Mac 0.6.3 在 GitHub 云端 Mac（macOS 15）上构建并用同一证书签名，通过自动测试，以及在云端 Chrome 输入框里读取选中文字、替换并核对的端到端测试；本版未在 Mac 实机上手动验证，0.6.2 已在 Mac M 系列实测覆盖升级保留配置、模板、历史与辅助功能权限；终端、IDE 等其他输入应用和其他 macOS 版本尚未逐一验证。首次使用或更新后，请按应用内提示检查辅助功能权限。

## 问题与建议

[提交问题](https://github.com/newwying/localtype-downloads/issues/new?template=bug.yml) · [提交建议](https://github.com/newwying/localtype-downloads/issues/new?template=feature.yml)

需要登录 GitHub，提交内容会公开。请勿附带账号凭据、私人提示词或未经检查的日志。

联系邮箱：wuyu_29@qq.com（复制后自行发送）。

本仓库用于软件分发、安装帮助与反馈，不包含软件源码。软件及文档版权归其权利人所有，公开下载不代表授予源码或再分发许可。
