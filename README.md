# AcePlayer

A fast, minimal video player for Windows. 极简、轻快的 Windows 视频播放器。

**Download / 下载：** https://aceliu-bot.github.io/AcePlayer/ · [All releases / 所有版本](https://github.com/aceliu-bot/AcePlayer/releases)

## 在线更新如何工作

软件启动 4 秒后（或在 设置 → 关于 里点「检查更新」）读取本仓库的 Release 列表：

```
https://api.github.com/repos/aceliu-bot/AcePlayer/releases
```

- 只认 **非草稿、非预发布** 的 Release，标签为 `v1.2.3`（或 `win-v1.2.3`）。
- 附件必须叫 `AcePlayer-win64-v1.2.3.zip`（`installer\package.ps1` 打出来的包，文件名不能改）。
- 版本号比本机高就提示「更新到 v…」→ 下载 → 用 GitHub 提供的 SHA-256 校验 → 解压 → 运行包里的
  `Setup.exe /UPDATE` 覆盖安装并重新打开。播放记录和设置保留。
- 免安装版（不是安装目录里的 exe）不会自动更新，改为打开下载页。

## 发布新版本

1. 改版本号：`pubspec.yaml` 的 version、`lib/core/updater.dart` 的 `appVersion`、`installer/Installer.cs` 的 `Version`（打包脚本会核对三者一致）。
2. 编译并打包，得到 `PPS\dist\AcePlayer-win64-v版本.zip`。
3. 本仓库 **Releases → Draft a new release**：标签填 `v版本`，上传该 zip，不要勾 pre-release，发布。

## 下载页

仓库根目录的 `index.html`（配图在 `assets/`）是下载页，默认英文、可切中文。
页面读取本仓库 Releases，下载按钮直接指向最新的 `AcePlayer-win64-v*.zip`，并显示版本号和大小；
读取失败时按钮退回到 Releases 页面。

启用：仓库 **Settings → Pages → Deploy from a branch**，选 `main` / `/ (root)`，
地址为 `https://aceliu-bot.github.io/AcePlayer/`。
