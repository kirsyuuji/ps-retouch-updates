# Photoshop 修图插件更新

**当前版本 5.0.16**　[下载 5.0.16](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.16.yxupdate) · [历次更新与历史包](./CHANGELOG.md) · [更新清单](./latest.json)

适用于已安装兼容 5.x 宿主的 Photoshop 用户。打开插件的「设置 → 检查更新」，核对版本后确认安装。处理完生成任务和待回贴结果、保存设置后再更新。面板会重载，保留已保存的密钥和自定义配置。无需逐版安装。

5.0.13 起也可点击「读取更新包」加载下载好的 `.yxupdate` 文件。5.0.9 至 5.0.12 请用联网检查。5.0.7 和 5.0.8 的更新入口在设置页或更多设置中。

## 5.0.16 更流畅的切页和统一配色

在「设置 → 主题色」调整生成按钮、页面导航和选中项的颜色。切换页面会复用已加载的预设。若默认更新源无法连接，新版会自动尝试备用线路，仍需确认后才安装。

**旧版本提示**　如果 5.0.9 至 5.0.12 提示无法连接更新地址，请先换网络重试。Windows 正式版也可联系发布者获取离线更新工具。不要清空插件数据或密钥。

## 5.0.15 新增背景图

在「设置 → 背景图」导入图片即可自动压缩并居中铺满。插件按图片亮度调节遮罩，文字与按钮有独立底色。图片仅保存在本机，不会随生图上传或写入导出的预设。点击「移除」可恢复纯色背景。

## 独立预设包

[下载人像与 COS 精修包 v1](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Retouch-Presets-COS-v1.json) · [查看 JSON](./Retouch-Presets-COS-v1.json)

共 48 条新增预设。预设包和插件可分别更新，安装程序更新不会自动导入这个包。浏览器若显示文本，请将原文件另存为 JSON。

| 系列 | 数量 | 示例 |
| --- | ---: | --- |
| 人像 | 8 | 粉底分界、舞台双色光、美瞳融合 |
| 妆发 | 8 | 假发消塑料光、发缝遮网、贴面饰品 |
| 材质 | 16 | 丝绒去压印、建模贴花、道具露芯、黑化钢 |
| 修瑕 | 6 | 隐形吊线、固定夹、半透明纱边 |
| 场景 | 5 | 棚布折线、透视接续、风雪积附 |
| 特效 | 5 | 符文反射、逆光尘埃、呼吸白雾 |

5.0.8 及以上版本可在「设置 → 更多设置 → 导入预设」选择 JSON，默认只合并预设，不更改界面参数。重复导入会跳过同系列相同正文。

5.0.7 也可从「偏好设置 → 导入备份」读取，但旧版会同时应用字号 10、控件高度 25 和校色强度 75%。建议先更新。请勿用「读取更新包」导入预设。

## 5.0.8

在 5.0.7 的「设置 → 关于与更新」中点击「检查更新」，核对版本后确认安装。也可以下载 [5.0.8 签名包](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.8.yxupdate)，使用「读取更新包」。

- 设置页常用区只留字号、版本和更新操作，校色、预设备份、本地更新及地址设置移到「更多设置」。
- 变更字号会同步调整按钮、输入框、图标及预设列表。窄面板或大字号下，系列和分类使用下拉选择。
- 内置系列合并为我的、人像、修瑕、妆发、材质、特效、场景。保留手改内容和自建系列，实际分类数量可能更多。
- 新增 28 条材质预设，覆盖建模表面、COS 道具、服装和硬表面。服装去皱保留原织纹、接缝和受力褶线。

## 5.0.7

在 5.0.6 中下载 [5.0.7 更新包](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.7.yxupdate)，保留文件后缀 `.yxupdate`。处理完生成任务后，进入「设置 → 关于 → 读取更新包」并选择文件。验证签名后，面板会重新加载。

5.0.7 默认从以下清单检查更新。可在「设置 → 关于与更新」中更换地址、关闭启动检查或手动检查。检查时不发送密钥、图片或提示词。发现新版后，用户确认才下载安装。网络不可用时仍可读取本地包。

```text
https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/latest.json
```

- 参考图按编号发送，支持调整顺序与模型上限。关闭参考后保留选择，普通生成不带参考图。
- 预设与界面偏好可单独备份。退出 Photoshop 时清空会话草稿、余额缓存、参考图和临时回图。
- 模板工作流需填写实际应用节点。修复本机免密服务的保存逻辑。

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
