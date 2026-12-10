# 日迹

日迹是一款 Windows 本地工作日志。一天可以写多条记录，用日期、标签、待办和全文搜索找回进展。无需账号，断网也能写作、查找和备份。

## [⬇ 下载最新版日迹（Windows 完整版 ZIP）](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Windows-x64.zip)

适用于 Windows 10 / 11 x64。第一次使用只需下载这一个文件。

右键点击下载的 ZIP，选择「全部解压」，再打开 `Riji` 文件夹，双击 **日迹.exe**。请保留整个文件夹。

![日迹浅色阅读界面，使用内置示例记录](images/reading.png)

## 第一次使用

点「写一条」开始记录，也可以先点「浏览示例记录」。退出示例后，示例中的改动会消失。想从开始菜单打开日迹，可以双击「日迹设置.exe」添加入口。

<details>
<summary>其他下载格式、文件校验和运行要求</summary>

- [7z 完整版](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Windows-x64.7z) 与 ZIP 内容相同，体积更小，需要支持 7z 的解压工具。
- [SHA-256 校验值](https://github.com/wuhe1564920376/Riji/releases/latest/download/SHA256SUMS.txt) 用于核对下载文件是否完整。
- 请将日迹解压到可写的文件夹。完整包已附带 Node.js，还需要 .NET Framework 4.8 和 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
- 日迹主程序和更新工具目前未做 Windows 代码签名。请核对发布地址和校验值。GitHub 自动生成的 Source code 压缩包仅含发布页资料。

</details>

## 写作与回顾

- 按 **Ctrl + N** 写一条，**Ctrl + Enter** 保存，**Ctrl + K** 搜索。
- 使用富文本、模板、图片、附件和参考链接。勾选待办，或给常用记录加星。
- 用日历按天回顾，按标签筛选，也可以只搜索标题或正文。搜索不包含附件内部文字。
- 点 **Aa** 收起格式工具，展开编辑区即可专注写作。支持浅色、深色和跟随系统，封面可选雾山、雾林、雪峰或纯色。

![日迹深色写作界面，使用内置示例记录](images/writing.png)

## 已经在用日迹？

从 0.13.0 起，打开 **设置与备份 → 软件更新 → 检查更新**，发现新版后选择「立即更新并重启」即可。日迹会验证更新包签名、保存草稿并备份。无法确认草稿已保存时，升级会暂停。

默认每 24 小时最多自动检查一次，可在设置中关闭。发现新版后也可以明天再提醒或跳过该版本。

[查看版本更新说明](https://github.com/wuhe1564920376/Riji/releases/latest)

<details>
<summary>旧版或在线更新失败时，如何手动升级？</summary>

如果你使用 0.11.0、0.12.0，或暂时无法在线更新，可以手动升级。

1. 保存草稿，关闭日迹和日迹设置。
2. 下载[仅供已有版本升级的更新包](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Update-Windows-x64.zip)，解压到单独的临时文件夹。更新包无法单独运行日迹。
3. 双击「更新日迹.exe」，选择原来的「日迹.exe」，确认版本和目录。升级后继续使用原入口。

升级备份保存在原目录的 `data/program-backups`。发布页中的 `.sig` 文件供日迹自动验证更新，无需手动下载。

如果运行组件不匹配，请使用页首的完整版。先关闭主窗口，在「日迹设置.exe」中停止后台服务。保留旧目录，将完整版解压到新位置，把旧目录的整个 `data` 文件夹复制到新目录的「日迹.exe」旁。核对记录和附件后，再切换开始菜单入口。

</details>

## 数据与隐私

记录、草稿、附件和备份都在程序目录的 `data` 文件夹中，没有云同步或应用级加密。建议定期在「设置与备份」完整导出 JSON，另存到其他磁盘。Markdown 导出只包含已保存且未移入回收站的记录，附件仅列出文件名。需要保留附件和草稿时，请选择完整 JSON 导出。

开启启动检查或手动检查时，日迹会向 GitHub 查询公开版本信息。确认更新后会下载更新包和签名。更新过程不发送日志、附件、草稿或本机文件路径。GitHub 会收到正常网络请求信息，如 IP 地址。主动打开外部链接时，由系统浏览器访问相应网站。

分享给别人时，请转发本页或下载原始发布包。**不要把自己用过的日迹文件夹打包发送。**

第三方组件及许可见发布包中的 `THIRD_PARTY_NOTICES.md`。反馈问题可使用 [Issues](https://github.com/wuhe1564920376/Riji/issues)，请先移除截图和描述中的私人信息。
