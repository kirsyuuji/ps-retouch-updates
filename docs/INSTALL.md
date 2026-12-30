# 安装与回退 · 5.1.3

[返回首页](../README.md) · [面板图解](./GUIDE.md)

保存作品并退出 Photoshop 2026。按系统下载一个完整包，解压整个 ZIP。

## [Windows x64 · R2](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/PS-Retouch-5.1.3-Windows-R2.zip)

双击 `Install.bat`，看到 `Done` 后重开 PS。找不到安装目录时，运行 `Choose-PS.bat`，选择 Photoshop 2026 的 `Photoshop.exe`。

若系统限制脚本，在有安装权限的情况下可按下方步骤手动复制。目标目录是 `Photoshop.exe` 同级的 `Plug-ins`。原生组件没有 Windows 发布者签名，请勿关闭系统防护。

## [macOS](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/PS-Retouch-5.1.3-macOS.zip)

在 Finder 按 ⇧⌘G，前往 `/Applications/Adobe Photoshop 2026/Plug-ins/`。自定义安装时打开对应版本的 `Plug-ins` 目录，按下方步骤复制。尚未在 Mac 真机验证。

## 手动复制

1. 如果已有 `Syuuji-AI-4`，确认是本插件后，先把旧文件夹移出 `Plug-ins` 备份，避免合并覆盖。
2. 复制完整的 `Syuuji-AI-4` 文件夹，确认路径为 `Plug-ins/Syuuji-AI-4/manifest.json`。
3. 重开 PS，在「插件 → 修图 → 设置」确认显示 **v5.1.3**，没有「待安装」字样。

## 更新与回退

- **旧版升级**　先处理待回贴任务，再点「设置 → 检查更新」。Mac 确认更新后重载面板。Windows 若显示「待安装」，请继续下载并安装 R2。已保存的密钥、预设和偏好会保留。
- **离线更新**　点「读取更新包」，选择[签名文件](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/Yingxiu-5.1.3.yxupdate)。它只更新面板和脚本。首次安装请使用上面的完整包。
- **回退**　退出 PS。用 BAT 升级的用户运行 `Rollback.bat`，手动安装的用户移出新版再放回备份。首次安装没有旧版可恢复。
- **快捷键**　Windows 用户输入后点击面板空白处，再按 B 或 V。若无反应，悬停设置页版本号，反馈时附上 F 编号、系统和 PS 版本。
