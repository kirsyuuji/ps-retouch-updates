# Photoshop 修图插件更新记录

适用于已安装兼容 5.x 宿主的用户。推荐使用最新签名包，旧版本供查阅。各版本包含完整面板和核心，无需依次安装。降级和覆盖安装受宿主版本检查限制。

## 5.0.16 · 页面切换、全局主题色与更新线路

[下载 Windows 完整版 ZIP](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/PS-Retouch-5.0.16-Windows.zip) · [下载签名热更新包](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Yingxiu-5.0.16.yxupdate) · [下载 Windows 离线救援包 ZIP](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Windows-Offline-5.0.16.zip)

- 切换页面时取消淡入等待。预设内容没有变化时直接复用列表，保留滚动位置，减少重复排版和配置序列化。没有选区或文档变化时跳过重复界面刷新。
- 设置中的「生成键」改为「主题色」，沿用已选颜色。生成、导航、确认按钮、预设选中项、参考图选框、滑块和当前任务进度统一配色。小字与选中区域采用同色系高对比度配色，成功、警告、错误和删除保留含义明确的颜色。
- 默认更新线路不可用时，依次尝试 GitHub API 和 jsDelivr。下载中断也会尝试换线。备用清单可能有缓存延迟。自定义地址不转发到这些备用服务。更新继续保留用户确认、包签名、目标版本及插件兼容性校验。
- 如果网络完全不可用，5.0.13 及以上可用「设置 → 读取更新包」加载已下载的签名包。5.0.9 至 5.0.12 缺少本地选包按钮，可换网络后重试，或[下载 Windows 离线救援包 ZIP](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Windows-Offline-5.0.16.zip)。请勿删除插件数据目录。

## 5.0.15 · 自定义背景图

- 在「设置 → 背景图」点击「导入图片」。导入后可以更换或移除，移除会恢复之前选好的背景色。原文件不会改变。
- 图片按比例居中铺满面板，超出部分自动裁切。面板变宽、变窄或跨屏时重新适配。按图片明暗和纹理调整遮罩，提示词、选区、进度和预设有独立深色底。生成按钮保留自选颜色。
- 支持 JPG、JPEG、JFIF、PNG、WebP、BMP、GIF、AVIF，实际可解码格式取决于当前 WebView。动图只取静态画面。单个源文件最大 32 MiB、4800 万像素。背景副本自动压缩为 JPEG，最长边不超过 1600 像素，大小不超过 350 KiB。
- 背景图保存在本机插件数据目录，重载后可用。它不会作为参考图上传，也不写入预设备份。更换失败时保留原有背景。

## 5.0.14 · 跨屏适配与回贴对比

- 面板根据可见区域和显示缩放调整布局，窄屏工具栏可换行，矮窗口可滚动。字号仍由用户设置。
- 首页和预设页的生成按钮高度加倍，可自定义背景色与生成键颜色。排序菜单增加左右留白。
- 鼠标离开插件时尝试将键盘焦点交回 Photoshop，输入法组词期间延后释放。插件不会模拟 Delete 或直接删除图层。
- 回贴成功后，在生成按钮下方左右移动鼠标查看同一范围的回贴前后画面。最近三个文档各保留一组会话缩略图，重载面板后清除。

## 5.0.13 · 重载、预设排序与任务控制

- 设置页新增重载按钮，恢复「读取更新包」。本地包经验证且用户确认后才安装。
- 预设支持常用、A–Z、Z–A 排序。常用次数按成功添加记录，中文按拼音排列，正文顺序不变。
- 生成按钮改用高亮色，阻止回车、空格误触生成。停止任务时中断本地等待，可重新提交。远端仍可能继续处理和计费。
- 改进 Nano Banana 3 渠道名识别，区分服务繁忙和模型额度不足。切换渠道后需手动提交。

## 5.0.12 · 智能画幅

- 参照 [PSBananaUXP](https://github.com/LiuYangArt/PSBananaUXP/tree/f36a2de0c724587324f46123c66f0a4836850025) 按模型支持的比例选择相近画幅。整图需要补边时使用临时画布，导出后恢复。
- 鼠标移到首页取图提示可查看坐标与比例。非标准画幅可能会读取选区周边像素，回贴保留原选区蒙版。
- 按真实上传范围计算居中位置，处理奇数像素补边。等比缩放能避免插件拉伸，模型重绘仍可能改变主体轮廓。

## 5.0.11 · 自动回贴

- 比例不符时自动等比居中。优先利用周边余量，不足时只放大到覆盖原选区。取消回贴方式选择弹窗。
- 回贴后复测图层边界。文档关闭、画布变化或置入失败时保留当前会话回图，可重试或另存，无需再次生成。

## 5.0.10 · 位置校正与入口调整

- 改用等比完整居中并复测智能对象边界，可能露边时提供手动选择。此处弹窗已于 5.0.11 移除。
- 「参考」移到「预设」左侧。关闭启动时自动查询，保留手动检查更新。

## 5.0.9 · 参考图与设置精简

- 支持在同一窗口混选多种格式的参考图，跳过不支持的文件。符合限制的 PNG、JPEG、WebP 保留原编码，需缩小或转换时使用 PNG。
- 原图按需转换到 sRGB 并以 PNG 上传。返回图片格式由服务商决定。回贴增加缩放与位置检查。
- 控件高度跟随字号。移除读取 API 文档入口，精简余额、地址与更新设置。5.0.9 至 5.0.12 可使用「检查更新」，5.0.13 起恢复手动读取本地包。

## 签名包下载

[下载 5.0.16](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.16.yxupdate) · [下载 5.0.15](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.15.yxupdate) · [下载 5.0.14](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.14.yxupdate) · [下载 5.0.13](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.13.yxupdate) · [下载 5.0.12](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.12.yxupdate) · [下载 5.0.11](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.11.yxupdate) · [下载 5.0.10](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.10.yxupdate) · [下载 5.0.9](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.9.yxupdate) · [下载 5.0.8](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.8.yxupdate) · [下载 5.0.7](https://raw.githubusercontent.com/kirsyuuji/ps-retouch-updates/main/Yingxiu-5.0.7.yxupdate)
