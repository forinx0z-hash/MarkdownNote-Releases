# MarkdownNote Desktop

Windows 上的本地 Markdown 阅读器和编辑器。双击文件直接阅读，需要修改时点击「编辑」。文件留在原来的目录，不必导入笔记仓库。

**[下载 Windows x64 免费版](https://github.com/forinx0z-hash/MarkdownNote-Releases/releases/latest)** · [所有版本](https://github.com/forinx0z-hash/MarkdownNote-Releases/releases) · [首批用户试用与反馈（欢迎参与）](https://github.com/forinx0z-hash/MarkdownNote-Releases/issues/1) · [所有问题](https://github.com/forinx0z-hash/MarkdownNote-Releases/issues)

## 第一次使用

1. 在发布页的 **Assets** 中下载以 `windows-x64-setup.exe` 结尾的安装包。普通安装无须下载 `.sig` 或 `latest.json`。如系统缺少 WebView2，安装时需要联网。
2. 右键单击任意 `.md` 文件，选择「打开方式」→「选择其他应用」→「MarkdownNote Desktop」，选中始终使用此应用。
3. 双击文件默认只读。编辑后按 **Ctrl+S** 保存，或选择「另存为」。外部文件没有自动草稿或历史快照。

## 阅读与写作

- 从「最近打开」找回文件，默认显示 5 项，可展开查看更多。
- 使用大纲、分屏预览、源码与富文本编辑，阅读含公式、Mermaid 图表、脚注或 Frontmatter 的文档。
- 打开本地文件夹作为仓库，可以管理多篇笔记、收藏和历史版本。删除文件不会经过回收站，请为重要文档保留备份。
- 超过 3 MiB 的文件使用源码模式，超过 15 MiB 时只读预览前 2 MiB。

## 隐私与更新

文档在本机处理。打开带有远程图片的文档时，图片服务器可能收到请求。应用启动时会向 GitHub 检查版本，你可以选择是否下载和安装。应用内更新通过签名校验。首次安装请核对本仓库发布页列出的 SHA-256。

反馈时请注明应用版本、Windows 版本和复现步骤，避免上传私人笔记、个人信息或密钥。

本仓库仅分发桌面安装包和更新信息。GitHub 自动生成的 Source code 压缩包只包含此发布仓库的内容。第三方许可见安装目录中的 `THIRD-PARTY-NOTICES.txt`。
