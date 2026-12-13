<p align="center">
  <img src="assets/app-icon.png" width="88" height="88" alt="声迹" />
</p>

<h1 align="center">声迹</h1>

<p align="center"><strong>让开会，回到讨论。</strong></p>

<p align="center"><sub>Mac 上的会议录音与纪要 · 公开测试版 1.0.0（59） · macOS 26 或更高版本</sub></p>

<p align="center">
  <a href="https://github.com/Treeylin/Shengji/releases/download/v1.0.0-build.59/Shengji-demo.mp4" title="观看声迹演示视频">
    <img src="assets/demo-poster.webp" alt="声迹演示视频封面：点截图旁的时间，听听原话。" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Treeylin/Shengji/releases/download/v1.0.0-build.59/Shengji-demo.mp4">▶ 观看演示视频</a>　1 分 18 秒，约 30 MB
</p>

开会时用悬浮条截下正在讲解的页面，或者写一句自己的想法。会后点截图或笔记旁的时间，就能回听当时的解释。声迹会区分说话人、生成逐字稿，并整理结论与待办。

录一整段音不难，难的是会后把它变成能用的东西。声迹把截图、笔记和语音转成的句子挂在同一条音轨上，回听时不拖进度条，点那行文字就行。

## 一场会议会留下什么

| 会上 | 会后 |
| --- | --- |
| ⇧⌘S 截下正在讲的页面 | 点截图旁的时间，回听当时的解释 |
| ⇧⌘J 写两句判断 | 笔记挂在自己的时间点上，和录音分开查看 |
| 给关键处标一颗星 | 用「只听重点」回顾相关讨论 |
| 结束录音，本机自动转写 | 逐字稿按说话人分段，点句子回听 |

## 主要能力

| 能力 | 说明 |
| --- | --- |
| 截图挂时间 | 悬浮条截下整屏画面，自动记下当前的音轨位置。截的是鼠标所在的整块屏幕，注意避开敏感通知。 |
| 随手记 | ⇧⌘J 写两句判断，时间以开始输入为准；会后逐条回看，不必在录音里找。 |
| 区分说话人 | 逐字稿按说话人分段，连续发言合成自然段；可改名、更正归属，点句子回听。 |
| AI 纪要 | 结论、待办和待确认分块整理，每条带发言时间，点击定位原文。本机模型与云端服务都可。 |
| 声纹与术语 | 征得本人同意后可记住声音；术语可确认原文、补充别称、更正写法。识别结果仍需核对。 |
| 归档与接入 | 逐字稿和纪要可同步成 Obsidian Markdown；MCP 供外部 AI 读取，可选只读或读写。 |
| 会议声音 | 参加飞书会议时可接入会议声音；也支持麦克风现场收音，以及导入已有的录音文件。 |

## AI 纪要

<p align="center">
  <img src="assets/shot-minutes.webp" alt="AI 纪要：结论与待办，每条都带发言时间" width="100%" />
</p>

纪要会把通篇内容拆成结论、待办和仍有疑问的部分。每一条都带着原来的发言时间，点一下就定位到逐字稿里的那句话；原音轨还在时直接播放。

首次使用需要下载本机纪要模型，约 1.11 GB。也可以用「设置 → 转写与纪要」接入自己的云端服务，填 API 地址和 Key 即可。

## 下载

| 平台 | 版本 | 文件 | 大小 |
| --- | --- | --- | --- |
| macOS · Apple 芯片 | 1.0.0（59） | [Shengji-1.0.0-build59-macOS-arm64.dmg](https://github.com/Treeylin/Shengji/releases/download/v1.0.0-build.59/Shengji-1.0.0-build59-macOS-arm64.dmg) | 约 308 MB |
| | | [SHA256SUMS.txt](https://github.com/Treeylin/Shengji/releases/download/v1.0.0-build.59/SHA256SUMS.txt) | 校验单，下载后先核对 |
| | | [发布页](https://github.com/Treeylin/Shengji/releases/tag/v1.0.0-build.59) | 全部文件与本版说明 |

- **系统要求**　Apple 芯片的 Mac，macOS 26 或更高版本。暂无 Intel Mac 与 Windows 版本。
- **磁盘**　安装盘约 308 MB，建议预留至少 4 GB 供安装和可选模型使用，录音另占空间。
- **签名**　本版使用本地签名，未经 Apple 公证。公司管理的电脑可能不允许安装，请先确认设备政策。

## 安装

1. 下载安装盘和校验单，放在同一个文件夹。
2. 需要核对时，在该文件夹打开终端：

   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```

   显示 `OK` 即一致。校验失败请停下，重新下载。
3. 双击安装盘，把「声迹」拖进「应用程序」，复制完成后推出安装盘。
4. 首次打开若被系统拦下：确认来源与校验值后，到「系统设置 → 隐私与安全性」点「仍要打开」，再按系统提示确认。

更细的说明和常见拦截处理，见[安装与首次使用](FIRST-RUN.md)。

## 开始使用

1. 征得参会人同意。点「新录音 → 开始录音」，按需授权。
2. 截图按 ⇧⌘S，记笔记按 ⇧⌘J。截取的是鼠标所在的整块屏幕，注意避开敏感通知。
3. 点「结束并保存」，默认在本机自动转写。点一句话回听。需要纪要时，到「设置 → 转写与纪要」选模型。
4. 从「AI 纪要」核对结论与待办，点蓝色引用定位原文。分享前请复核姓名、数字和截止时间。

## 资料与权限

基础转写无需注册或 API Key。下载离线模型需要联网，之后可在本机生成纪要。云端转写会发送音轨，云端纪要会发送逐字稿、个人笔记和截图分析文字。启用发图时还会发送画面。外部服务可能收费，请先确认资料可用于该服务。

Obsidian 归档与 MCP 接入均可选。MCP 只读配置仍允许读取资料，读写配置还允许修改数据。只向可信客户端提供满足任务需要的权限。

## 常见问题

<details>
<summary>支持 Intel Mac 或 Windows 吗？</summary>

暂不支持。当前版本只提供 Apple 芯片 Mac 的安装包，需要 macOS 26 或更高版本。
</details>

<details>
<summary>必须要联网或填 API Key 吗？</summary>

不需要。录音和基础转写在本机完成，内置 SenseVoice。下载本机纪要模型需要联网一次。云端转写和云端纪要属于可选配置，要自己提供服务商和 Key。
</details>

<details>
<summary>录音会上传吗？</summary>

默认不上传。选择云端转写才会发送音轨，选择云端纪要会发送逐字稿、个人笔记和截图分析文字；允许发图时，画面也会发送给所选服务。费用与数据处理由该服务决定。
</details>

<details>
<summary>安装时提示无法验证开发者怎么办？</summary>

先确认来源和 SHA256 校验值，再用 [Apple 官方说明](https://support.apple.com/zh-cn/102445) 里的步骤打开。受管设备请联系管理员，不要为此关闭全局安全保护。
</details>

<details>
<summary>能和 Obsidian 或其他 AI 一起用吗？</summary>

可以。在「归档与集成」选定 Obsidian 文件夹后，逐字稿和纪要会存成 Markdown；也可以在「模型与扩展」里复制 MCP 配置，粘贴到支持本机 stdio MCP 的客户端。先选只读，按需要再授予读写权限。
</details>

## 文档

| 文档 | 内容 |
| --- | --- |
| [产品介绍与使用指南](GUIDE.md) | 适用场合、完整流程、模板与集成 |
| [安装与首次使用](FIRST-RUN.md) | 下载、校验、首次启动与模型选择 |
| [本版说明](RELEASE-NOTES.md) | 1.0.0（59）的变化与已知限制 |
| [第三方组件](THIRD-PARTY.md) | 随包分发的开源组件与署名 |
| [校验值](SHA256SUMS.txt) | 安装包的 SHA256 |

## 反馈

遇到问题时，请到 [Issues](https://github.com/Treeylin/Shengji/issues) 说明芯片型号、系统版本和构建号，附上脱敏后的现象描述。请勿上传真实录音、截图、API Key 或个人设置。

<p align="center"><sub>声迹 1.0.0（59） · 公开测试版 · 2026</sub></p>
