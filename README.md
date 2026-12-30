# 修图 · Photoshop AI 插件

在 PS 中框选要修改的地方，输入要求或选用预设。生成结果会回贴到原文档的新图层。

**免费开源** · 189 条预设 · 多图参考 · 前后对比 · 跨文档并发

## 下载 5.1.3 · Photoshop 2026

| 下载完整包 | 退出 Photoshop，解压后安装 |
| --- | --- |
| **[Windows x64 · R2](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/PS-Retouch-5.1.3-Windows-R2.zip)** | 双击 `Install.bat`。找不到 PS 时用 `Choose-PS.bat` 选择 `Photoshop.exe` |
| **[macOS](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/PS-Retouch-5.1.3-macOS.zip)** | 将 `Syuuji-AI-4` 文件夹复制到 Photoshop 的 `Plug-ins` 目录。尚未在 Mac 真机验证 |

**旧版升级**　在「设置 → 检查更新」确认更新。Windows 显示「待安装」时，还需安装上方 R2 完整包。已装 5.1.3 完整版无需重装。

[安装与回退](./docs/INSTALL.md) · [面板图解](./docs/GUIDE.md) · [更新记录](./CHANGELOG.md)

## 第一次修图

1. 打开「插件 → 修图 → 设置」，填入服务商的 API Key，测试并保存模型。
2. 在画布框选区域，输入修改要求或选择预设，核对取图范围后点「生成」。
3. 在对比区左右移动鼠标查看效果，回到新图层继续调整。

> **示例**　淡化袖口的杂乱压痕，保留布料织纹、接缝和原有光影。

插件使用云端模型，服务商可能收费。生成会发送提示词、取图范围内的图像和参考图。特殊画幅可能包含选区周边像素。

[反馈问题](https://github.com/kirsyuuji/ps-retouch-updates/issues/new/choose) · [QQ 群 1132524469](./docs/ui/qq.png) · [MIT 许可](./LICENSE) · [第三方许可](./THIRD-PARTY-NOTICES.md)
