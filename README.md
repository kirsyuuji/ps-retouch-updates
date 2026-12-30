# Photoshop 修图插件更新

此仓库仅用于发布已签名的热更新包。适用于已安装兼容 5.x 宿主的 Photoshop 用户。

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
