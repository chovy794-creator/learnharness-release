# LearnHarness 中文定制版

适用于 Windows x64 的社区版本，基于 [LearnHarness](https://github.com/amosblomqvist/learnharness) 修改，与上游独立发布。

## 下载

进入 [最新正式版](https://github.com/chovy794-creator/learnharness-release/releases/latest)，在 Assets 中下载文件名以 `-x64-setup.exe` 结尾的主程序。安装包未做代码签名，安装前可用 PowerShell 的 Get-FileHash 与同版 SHA256SUMS.txt 比对。

- 主程序包含数学输入、数学草稿本、化学实验室及 Obsidian 导出。
- 首次设置可以暂时跳过。需要 AI 时，请连接自己的 ChatGPT、Gemini CLI 或配置自己的 API Key。各服务按所用账号的方案计费。使用前请确认本机已登录哪个账户。
- C++ 和 Gemini CLI 辅助工具请下载同版 Extras 压缩包，完整解压后阅读「先读我.txt」。可以单独选择其中一项。C++ 以本机权限运行，运行前请核对代码。Ask AI 会将引用的代码和对话发送给所选模型。
- 如果旧版更新器指向其他仓库，请先手动安装本版。从本版起，「设置 → 通用 → 检查更新」访问此公开仓库的正式 Release，无需配置 GitHub 令牌。

## 对应源码

请下载每次正式发布附带的 **LearnHarness-Source-版本.zip**，其中包含本次修改的源码、构建说明和许可证。GitHub 自动生成的 Source code 仅包含发布仓库自身文件。原始项目和本版遵循 AGPL-3.0-only，第三方组件按其各自许可证发布。
