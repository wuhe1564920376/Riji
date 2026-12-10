# 日迹

日迹是一款 Windows 本地工作日志。一天可以写多条记录，用日期、标签、待办和全文搜索找回进展。无需账号，断网也能写作、查找和备份。

**[下载 Windows x64 完整版 ZIP](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Windows-x64.zip)** · [所有版本和更新说明](https://github.com/wuhe1564920376/Riji/releases)

**0.13.1 更新**　打开日迹更快，深色主题启动时不再闪白。修复了导出 Markdown 后提示连接错误、需要重启的问题。使用 0.13.0 时，可在「设置与备份 → 软件更新」里检查并安装新版。

![日迹浅色阅读界面，使用内置示例记录](images/reading.png)

## 选择下载包

| 使用场景 | 下载 |
| --- | --- |
| 第一次使用，推荐 Windows 自带解压 | [完整 ZIP](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Windows-x64.zip) |
| 第一次使用，想少下载一些，能解压 7z | [完整 7z](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Windows-x64.7z) |
| 已有兼容的日迹正式版 | [小更新包](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Update-Windows-x64.zip) |
| 检查下载文件是否完整 | [SHA-256 校验值](https://github.com/wuhe1564920376/Riji/releases/latest/download/SHA256SUMS.txt) |

请从上表或 [Releases](https://github.com/wuhe1564920376/Riji/releases/latest) 下载。GitHub 自动生成的 Source code 压缩包只有本发布页的文件。

## 第一次打开

1. 在 Windows 10 或 11 x64 上，将完整包解压到一个可写的文件夹。
2. 双击文件夹中的 **日迹.exe**。请保留整个文件夹。
3. 点击「写一条」开始。想先试用，可以点击「浏览示例记录」。退出示例后，示例中的改动会消失。
4. 如需开始菜单入口，双击「日迹设置.exe」即可添加。

需要 .NET Framework 4.8 和 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。完整包已附带 Node.js。日迹主程序和更新工具目前未做 Windows 代码签名，下载时请核对发布地址和校验值。

## 写作与回顾

- 按 **Ctrl + N** 写一条，**Ctrl + Enter** 保存，**Ctrl + K** 搜索。
- 使用富文本、模板、图片、附件和参考链接。勾选待办，或给常用记录加星。
- 用日历按天回顾，按标签筛选，也可以只搜索标题或正文。搜索不包含附件内部文字。
- 点 **Aa** 收起格式工具，展开编辑区即可专注写作。支持浅色、深色和跟随系统，封面可选雾山、雾林、雪峰或纯色。

![日迹深色写作界面，使用内置示例记录](images/writing.png)

## 更新已有版本

**已经在用 0.11.0 或 0.12.0？** 请先[下载小更新包](https://github.com/wuhe1564920376/Riji/releases/latest/download/Riji-Update-Windows-x64.zip)，按下面的手动升级步骤安装一次。首次安装请选择页面顶部的完整包。

从 **0.13.0** 起，日迹默认在启动时检查更新，每 24 小时最多自动查询一次。可在「设置与备份 → 软件更新」里关闭，也可随时手动检查。

- 有新版时，选择 **立即更新并重启**、明天提醒或查看详情。详情中可跳过这个版本。
- 只有确认后才会下载。下载期间可以取消。日迹先验证签名和版本，再保存草稿、备份、安装并重新打开。未能确认草稿已保存时，安装会暂停。
- 更新备份保存在原目录的 `data/program-backups`。建议把重要记录另存一份到其他磁盘。
- 发布页中的 `.sig` 文件供客户端验证更新包，无需手动打开。更新包签名独立于 Windows 可执行文件的代码签名。

### 手动升级

1. 保存草稿，关闭日迹和日迹设置。
2. 把小更新包解压到**单独的临时文件夹**。运行 **更新日迹.exe**，选择原来的 **日迹.exe**。
3. 确认版本和目录。更新完成后继续使用原入口。

如果运行组件不匹配，请改用完整包。先关闭主窗口，在「日迹设置.exe」中停止后台服务。保留旧目录，把完整包解压到新位置，将旧版的整个 `data` 文件夹复制到新目录的「日迹.exe」旁。检查日志和附件后，再切换开始菜单入口。

## 数据与隐私

记录、草稿、附件和备份都在程序目录的 `data` 文件夹中，没有云同步或应用级加密。建议定期在「设置与备份」完整导出 JSON，另存到其他磁盘。Markdown 导出只包含已保存且未移入回收站的记录，附件仅列出文件名。需要保留附件和草稿时，请选择完整 JSON 导出。

开启启动检查或手动检查时，日迹会向 GitHub 查询公开版本信息。确认更新后会下载更新包和签名。更新过程不发送日志、附件、草稿或本机文件路径。GitHub 会收到正常网络请求信息，如 IP 地址。主动打开外部链接时，由系统浏览器访问相应网站。

分享给别人时，请转发本页或下载原始发布包。**不要把自己用过的日迹文件夹打包发送。**

第三方组件及许可见发布包中的 `THIRD_PARTY_NOTICES.md`。反馈问题可使用 [Issues](https://github.com/wuhe1564920376/Riji/issues)，请先移除截图和描述中的私人信息。
