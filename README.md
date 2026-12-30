# 修图 · Photoshop AI 插件

在 Photoshop 中框选区域，用提示词和参考图编辑。结果会按任务记录回贴到原文档的新图层，支持多文档并发、前后对比和校色。使用外部模型需自行配置服务商账号，可能产生费用。

**正式版 5.0.16**　[发布页](https://github.com/kirsyuuji/ps-retouch-updates/releases/tag/v5.0.16) · [更新记录](./CHANGELOG.md) · [反馈问题](https://github.com/kirsyuuji/ps-retouch-updates/issues/new/choose)

## 选择下载

| 使用场景 | 文件 | 操作 |
| --- | --- | --- |
| Windows · Photoshop 2026 | **[Windows 完整包](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/PS-Retouch-5.0.16-Windows.zip)** | 完整解压后运行 Install.bat |
| macOS · Photoshop 2026 | **[macOS 完整包](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/PS-Retouch-5.0.16-macOS.zip)** | Finder 手动安装，尚未在 Mac 真机验证 |
| 已安装兼容版本 | [签名热更新包](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Yingxiu-5.0.16.yxupdate) | 设置 → 读取更新包，选择 .yxupdate 文件 |
| 可选预设 · 48 条 | [人像与 COS 精修预设](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Retouch-Presets-COS-v1.json) | 设置 → 更多设置 → 导入预设 |

首次安装请选择对应系统的完整包。GitHub 自动生成的 Source code 压缩包仅是发布仓库的快照。

## 首次安装

先保存作品并完全退出 Photoshop，解压对应系统的 ZIP。若目标位置有同名插件，请先确认版本，避免合并覆盖。

- **Windows**　双击 Install.bat。脚本检测 Photoshop 2026 默认安装目录，写入时可能需要管理员确认。自定义安装路径可按包内说明手动复制。
- **macOS**　在 Finder 按 ⇧⌘G，前往 `/Applications/Adobe Photoshop 2026/Plug-ins/`，将解压出的整个 `Syuuji-AI-4` 文件夹复制进去。自定义路径请选择相应版本的 Plug-ins 目录。可参考 [UXP 手动安装说明](https://battleaxe.co/help/manual-install-uxp)。

安装完成后应能找到 `Plug-ins/Syuuji-AI-4/manifest.json`。重开 Photoshop，选择「插件 → 修图」。在设置里选择服务商，填写自己的密钥，测试并保存。先在测试文档中框选小范围，确认实际取图区域，写提示词或选预设生成。

## 更新与数据

- 打开「设置 → 检查更新」并确认安装。已有「读取更新包」的版本也可用上表的签名包。无需逐版升级。
- 更新前请保存设置并处理待回贴结果。更新会重载面板，沿用本机已保存的密钥和自定义配置。
- 使用云端模型时，提示词、实际取图范围及所选参考图会发送给所选服务商。非标准画幅可能包含选区周边像素。背景图仅在本机使用。
- [在线更新清单](./latest.json) · [历史签名包](./CHANGELOG.md#签名包下载)

## 5.0.16 更新摘要

- 切换页面时复用预设列表并保留滚动位置。
- 主题色同步导航、生成和确认按钮、预设选中项与当前进度。背景图按面板比例适配，文字与控件有独立底色。
- 默认更新源连接失败时尝试 GitHub API 和 jsDelivr。继续要求安装前确认与签名验证。

## 可选预设包

预设包独立于插件更新。建议选择「仅导入预设」保留当前界面偏好。同系列相同正文会跳过。

| 系列 | 数量 | 示例 |
| --- | ---: | --- |
| 人像 | 8 | 粉底分界、舞台双色光、美瞳融合 |
| 妆发 | 8 | 假发消塑料光、发缝遮网、贴面饰品 |
| 材质 | 16 | 丝绒去压印、建模贴花、道具露芯、黑化钢 |
| 修瑕 | 6 | 隐形吊线、固定夹、半透明纱边 |
| 场景 | 5 | 棚布折线、透视接续、风雪积附 |
| 特效 | 5 | 符文反射、逆光尘埃、呼吸白雾 |

## 问题反馈

请附上 Photoshop 版本、插件版本、复现步骤和脱敏后的报错。请勿公开密钥、客户图片、账号信息或含私人路径的日志。

## 第三方说明

部分取图范围计算代码来自 [PSBananaUXP](https://github.com/LiuYangArt/PSBananaUXP)，采用 ISC 许可。

Copyright (c) LiuYang

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
