# 修图 · Photoshop AI 插件

在 Photoshop 里框选一块区域，写下修改要求，结果会自动回贴到原文档的新图层。内置 189 条常规预设，支持多图参考、前后对比和跨 PSD 并发。

**免费开源** · [MIT 许可](./LICENSE) · [5.1.3 正式版](https://github.com/kirsyuuji/ps-retouch-updates/releases/tag/v5.1.3) · [更新记录](./CHANGELOG.md) · [反馈问题](https://github.com/kirsyuuji/ps-retouch-updates/issues/new/choose)

## 下载与安装

**Windows 5.1.3** 修复了输入提示词后快捷键失效的问题。点击插件面板空白处，即可继续用 B、V 等快捷键修图。

| Photoshop 2026 | 完整包 | 如何安装 |
| --- | --- | --- |
| Windows x64 | **[下载 5.1.3 · R2](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/PS-Retouch-5.1.3-Windows-R2.zip)** | 完整解压，退出 PS，双击 `Install.bat` |
| macOS | **[下载 5.1.3](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/PS-Retouch-5.1.3-macOS.zip)** | 退出 PS，用 Finder 复制插件文件夹。尚未在 Mac 真机验证 |

**已安装旧版？** 在「设置 → 检查更新」确认安装 5.1.3。插件会校验签名，保留已保存的密钥、预设和偏好。

- **Windows**　面板更新后，点「下载完整包」从 GitHub 保存 ZIP。若看到「待安装」，再次点「检查更新」即可继续。保存作品、退出 PS，解压后运行 `Install.bat`。已安装 5.1.3 完整版的用户无需重装。
- **macOS**　确认热更新，面板重载后即可使用。Mac 使用系统焦点处理，不需要 Windows 原生组件。
- **网络不通**　可使用「读取更新包」选择[签名文件](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.1.3/Yingxiu-5.1.3.yxupdate)，或直接下载上表的完整包。Windows 的签名文件只更新面板和脚本，仍需完整包安装原生组件。

<details>
<summary>Windows 安装失败、找不到 Photoshop 或无法运行 BAT</summary>

1. 先解压整个 ZIP，保留目录结构。R2 会检查系统注册信息和常用安装位置。选择自定义路径时运行 `Choose-PS.bat`，选中 Photoshop 2026（27.x）的 `Photoshop.exe`。
2. 如果系统不允许运行脚本，在安装授权允许的前提下可手动安装。退出 PS，打开 `Photoshop.exe` 同级的 `Plug-ins`。已有同名插件时，确认其 ID 为 `com.syuuji.ai.studio4`，将旧文件夹移到该目录之外备份。
3. 将完整包里的整个 `Syuuji-AI-4` 复制到 `Plug-ins`，检查 `Plug-ins/Syuuji-AI-4/manifest.json`，重新打开 PS 确认版本。手动回退时请移出新版，再放回备份。不要合并文件夹或关闭系统防护。

</details>

<details>
<summary>快捷键仍无反应，或需要回退</summary>

Windows 完整安装后，将鼠标悬停在版本号上。正常时会显示「Windows 原生焦点组件已连接 · 主线程已响应」。如果显示兼容模式，请在反馈中附上 F 编号、操作系统和 PS 版本。原生组件没有 Windows 发布者签名，请勿关闭系统安全防护。

用 BAT 升级时，安装器会备份原插件。要恢复上个版本，退出 PS，双击完整包里的 `Rollback.bat`。首次安装没有旧版可回退。

</details>

<details>
<summary>Mac 安装路径与面板未显示时的检查方法</summary>

在 Finder 按 ⇧⌘G，前往 `/Applications/Adobe Photoshop 2026/Plug-ins/`，将解压出的整个 `Syuuji-AI-4` 文件夹复制进去。使用自定义安装路径时，打开对应 Photoshop 版本的 Plug-ins 文件夹。

重开 Photoshop 前，确认能找到 `Plug-ins/Syuuji-AI-4/manifest.json`，避免多套一层文件夹。已有同名插件时先核对版本，并将旧文件夹移至 Plug-ins 以外的目录备份，避免合并覆盖。GitHub 自动生成的 Source code 压缩包是仓库快照，首次安装请下载表中的完整包。

</details>

## 第一次修图

1. **连接模型**　重开 Photoshop，进入「插件 → 修图 → 设置」。选择服务商，填入自己的 API Key，点「测试」，选好模型后保存。
2. **框选并生成**　在画布上选中要改的部位。回到首页，核对生成按钮下方的取图范围，输入要求或挑选预设，点「生成」。
3. **对比结果**　回图后在对比区左右移动鼠标，查看修改前后。结果在新图层上，可以继续用蒙版修边。

> **试试衣服去皱**　只淡化袖口和前襟的杂乱压痕，保留肘部受力褶、布料织纹、接缝和原有光影。

插件免费。当前使用云端模型，服务商可能收费。生成时会发送提示词、实际取图范围内的图像和选中的参考图。特殊画幅可能带入选区周边像素，请先确认素材授权。

## 面板导览

| 首页 · 直接改图 | 参考 · 按需开启 |
| :--- | :--- |
| <img src="./docs/ui/home.png" width="360" alt="首页的模型、提示词、生成和选区尺寸"> | <img src="./docs/ui/refs.png" width="360" alt="开启参考图后可导入图片或取选区"> |
| 顶栏可以切换参考、预设、校色和分辨率。清空提示词后可撤销。 | 导入、拖放、粘贴图片，或点「取选区」。关闭参考后，本次生成不发送参考图。 |

<details>
<summary><strong>预设</strong>　6 个系列，189 条常规预设，支持自定义与排序</summary>

<img src="./docs/ui/presets.png" width="360" alt="预设分类、天气标签和底部当前提示词">

选择系列和类型，或直接搜索。点标签追加，再点一次取消。底部「当前提示词」可以继续修改，也能直接生成。常用写法可存为自己的预设，排序支持常用、A–Z 和 Z–A。

| 系列 | 条数 | 适合处理 |
| --- | ---: | --- |
| 人像 | 37 | 皮肤纹理、肤色统一、自然精修 |
| 修瑕 | 25 | 路人、穿帮和边缘瑕疵 |
| 妆发 | 28 | 发际线、碎发和妆面细节 |
| 材质 | 51 | 衣料去皱、金属质感和 COS 道具 |
| 特效 | 29 | 火焰、冰霜和粒子 |
| 场景 | 19 | 雨雪、薄雾和环境光 |

另有 [48 条人像与 COS 精修预设](https://github.com/kirsyuuji/ps-retouch-updates/releases/download/v5.0.16/Retouch-Presets-COS-v1.json)。在「设置 → 更多设置 → 导入预设」选择 JSON，再选「仅导入预设」保留当前界面偏好。

</details>

<details>
<summary><strong>参考图</strong>　多图编号、取选区和历史记录</summary>

- 从 PS 取参考时，先框住参考素材，点「取选区」，再回到原图框选要修改的位置。
- 点击缩略图可选用或取消，用箭头调整发送顺序。可以写「参考图 1 的色调，参考图 2 的布料纹理，保留原图构图」。
- 当前可发送的数量和体积显示在缩略图下方。收起参考栏会保留本次会话的参考记录，点「清空」可提前移除，退出 PS 后清除。

</details>

<details>
<summary><strong>生成与回贴</strong>　前后对比、校色和跨文档任务</summary>

<img src="./docs/ui/compare.png" width="360" alt="移动分隔线对比生成前后，下方显示本次任务">

- 一次点击提交一个任务，最多同时处理三个任务。等待期间可以框选其他部位，也可以切换 PSD。请保留原文档，尽量避免在任务进行时裁切或缩放画布。
- 插件根据任务记录回贴。模型仍可能改变边缘、比例或颜色，建议放大检查。需要校色时选中回图图层，点击顶栏半圆图标，匹配下方图像的颜色与明度。
- 展开「本次任务」查看记录。若已生成但回贴失败，优先选「重试回贴」或「另存」，避免重复计费。退出 PS 前请处理需要保留的结果。

</details>

<details>
<summary><strong>设置</strong>　服务商、外观、备份与 GitHub 热更新</summary>

<img src="./docs/ui/settings.png" width="360" alt="服务商配置、字号、背景、主题色、检查更新和更多设置">

- **服务商**　按接口选择自动、Chat 图像编辑或 MJ 图片引导，具体模型以服务商返回为准。MJ 可能重构原有画面。
- **外观**　字号会带动控件尺寸调整。可更换主题色、背景色和背景图，背景图只在本机使用。
- **更多设置**　可调校色强度，导入或导出预设与偏好。导出的 JSON 不含 API Key。
- **更新**　保存配置、处理待回贴任务后，点「检查更新」。含原生组件的升级请按发布说明使用完整包。

</details>

<details>
<summary><strong>RunningHub</strong>　选择工作流并配置节点</summary>

<img src="./docs/ui/workflow.png" width="360" alt="RunningHub 工作流名称、ID 和配置节点入口">

在设置中选择 RunningHub 并配置密钥，选择或添加工作流。按实际工作流填写原图、提示词和可选参考图节点。核对名称与 ID 后保存。需要在首页继续编辑工作流提示词时，点「追加」。

</details>

以上截图来自 5.0.16 离线演示，示例图用于说明操作。**本地 ComfyUI 工作流桥接**已列入后续计划，当前版本尚未接入。

## 交流与反馈

**QQ 群 1132524469** · 你想修出怎样的人生　｜　[GitHub 项目](https://github.com/kirsyuuji/ps-retouch-updates) · [提交问题](https://github.com/kirsyuuji/ps-retouch-updates/issues/new/choose)

<details>
<summary>扫码进群，获取热更新包与版本通知</summary>

<img src="./docs/ui/qq.png" width="232" alt="QQ群二维码，群号 1132524469">

反馈时请附系统、Photoshop 和插件版本，以及复现步骤。请遮挡密钥、账号、客户照片与私人路径。

</details>

## 开源许可

本项目的原创插件代码与文档采用 [MIT 许可证](./LICENSE)。允许使用、修改、分发和商用，分发副本或实质部分时须保留版权与许可声明。PSBananaUXP 和 TweetNaCl.js 沿用各自的[第三方许可](./THIRD-PARTY-NOTICES.md)。

<details>
<summary>查看面板与核心代码</summary>

解压 Windows 完整包，在 `Source/Focus.cpp` 查看焦点组件源码，编译方法见 `Source/BUILD.md`。`Syuuji-AI-4/bootstrap.js` 负责加载与验签。

进入解压后的 `Syuuji-AI-4` 目录，使用 Node.js 读取 `factory.yxupdate` 中的面板与宿主代码。以下命令只打印源码。

```sh
node -e "const pkg=JSON.parse(require('fs').readFileSync('factory.yxupdate','utf8')); console.log(JSON.parse(pkg.body).ui)"
node -e "const pkg=JSON.parse(require('fs').readFileSync('factory.yxupdate','utf8')); console.log(JSON.parse(pkg.body).core)"
```

</details>
