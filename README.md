# 修图 · Photoshop AI 插件

在 Photoshop 中框选区域，用提示词和参考图编辑。结果会按任务记录回贴到原文档的新图层，支持多文档并发、前后对比和校色。使用外部模型需自行配置服务商账号，可能产生费用。

**正式版 5.0.16**　[发布页](https://github.com/kirsyuuji/ps-retouch-updates/releases/tag/v5.0.16) · [更新记录](./CHANGELOG.md) · [反馈问题](https://github.com/kirsyuuji/ps-retouch-updates/issues/new/choose)

## 选择下载

| 使用场景 | 文件 | 操作 |
| --- | --- | --- |
| 第一次安装，Windows + Photoshop 2026 | **[下载 Windows 完整版 ZIP](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/PS-Retouch-5.0.16-Windows.zip)** | 完整解压，运行 Install.bat |
| 已安装，设置中有「读取更新包」 | [下载签名热更新包](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Yingxiu-5.0.16.yxupdate) | 保留 .yxupdate 后缀，在面板内读取 |
| Windows 正式版 5.0.9 至 5.0.12 连不上更新服务 | **[下载 Windows 离线救援包 ZIP](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Windows-Offline-5.0.16.zip)** | 完整解压，运行 Update.bat |
| 只需要额外的 48 条预设 | [下载人像与 COS 精修预设](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Retouch-Presets-COS-v1.json) | 设置 → 更多设置 → 导入预设 |

可联网的已有用户直接在「设置 → 检查更新」中确认安装，无需逐版升级。GitHub 自动生成的 Source code 压缩包仅是发布仓库的快照。首次安装请选上表第一项。

## 首次安装

1. 保存作品，完全退出 Photoshop。将完整版 ZIP 解压到本地。
2. 双击 **Install.bat**。脚本检测 Photoshop 2026 的默认安装目录，写入程序目录时 Windows 可能要求管理员确认。
3. 重新打开 Photoshop，在「插件」菜单中打开「修图」。到设置页核对版本，再选择服务商，填写自己的密钥，测试并保存。
4. 在测试文档中框选区域，确认首页的实际取图范围，再输入提示词或选择预设生成。

自定义安装路径可按包内《安装说明》手动复制整个 Syuuji-AI-4 文件夹。安装后应能找到 `Plug-ins/Syuuji-AI-4/manifest.json`。本次只提供 Windows 安装包。

## 更新与离线修复

- 更新前保存设置并处理待回贴结果。插件会重载面板，沿用已保存的密钥和自定义配置。
- 若 5.0.9 至 5.0.12 无法联网，先保存作品并退出 Photoshop。解压救援包，用原 Windows 账号运行 **Update.bat**，核对目标版本及目录后输入 **Y**。重开 PS 确认版本。需要回退时使用「设置 → 更多设置 → 回退版本」。
- 救援包只处理匹配的已安装版本。新版有「读取更新包」时，直接选用签名包。不要删除 Adobe UXP 数据目录。
- 离线安装仅表示安装时无需联网。生图时插件会向所选服务商发送提示词、实际取图范围及所选参考图。非标准画幅可能包含选区周边像素。背景图仅在本机使用。
- [SHA-256 校验值](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/SHA256SUMS.txt) · [在线更新清单](./latest.json) · [历史签名包](./CHANGELOG.md#签名包下载)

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
