# 🎨 PDF 批量加水印

> 离线、免费、双击即用。给 PDF 批量加上**你自己的**文字水印，不上传文件，不改原文件。

[⬇️ 下载最新版](https://github.com/HongBing5/PDF-watermark/releases/latest) · [📖 使用说明](PDF批量加水印·使用说明.pdf) · [🐛 反馈问题](https://github.com/HongBing5/PDF-watermark/issues)

当前版本：**v1.1**（首个正式版）｜ Windows 🪟 + macOS 🍎 ｜ MIT 开源协议

![界面预览](docs/screenshot.png)

---

## ✨ 为什么用它

在线加水印要上传文件，专业软件要逐页操作，几十份资料很费时。这个工具把流程压缩成四步：**选文件 → 写文字 → 看预览 → 点处理**，全部在本机完成。

- ✍️ **文字随便写**：姓名、机构、版权声明、日期都行
- 🖋️ **两种风格**：浮雕双色（深浅底都看得清）/ 普通浅灰（低调不打扰）
- 📂 **批量处理**：多选文件或整个文件夹拖进来，勾选谁就处理谁
- 👀 **实时预览**：改参数立刻看到效果，支持翻页和 1:1 原尺寸
- 💾 **不动原文件**：成品存成 `原文件名_带水印.pdf`，放在源文件旁边
- 🔒 **隐私优先**：不联网处理、不上传、不登录、无广告

---

## 📥 下载与安装

打开 [Releases 页面](https://github.com/HongBing5/PDF-watermark/releases/latest)，按系统下载：

| 系统 | 下载文件 | 用法 |
|---|---|---|
| Windows 10/11 | `PDF批量加水印.exe` | 双击运行 |
| macOS（Apple 芯片） | `PDF批量加水印-macOS.zip` | 解压后双击 App |

首次打开若被系统拦截：Windows 点「更多信息」→「仍要运行」；macOS 右键 App →「打开」。程序未做代码签名，这是正常提示，不是病毒。

> 需要 WebView2？Win11 和较新的 Win10 自带；若白屏，去微软官网装「Microsoft Edge WebView2 Runtime」即可。

---

## 🚀 三步上手

1. **选文件**：点「PDF 文件」/「整个文件夹」，或直接把文件拖进窗口。
2. **调参数**：输入水印文字，选风格，右边预览满意即可。
3. **点处理**：成品自动出现在原文件旁边，例如 `课件.pdf → 课件_带水印.pdf`。

小提示：取消勾选的文件会显示「未选」，不参与处理；「输出文件名」留空会自动用 `_带水印`，绝不会覆盖原文件。

---

## 🎛️ 参数速查

| 参数 | 作用 |
|---|---|
| 水印文字 / 字号 / 角度 | 决定"写什么、多大、多斜"，30° 最常用 |
| 水平 / 垂直间距 | 决定疏密，页面越大间距可适当加大 |
| 白字 / 描边透明度 | 浮雕模式的明暗强度 |
| 普通透明度 / 灰度 | 普通模式的深浅，背景越浅灰度可越深 |
| 输出文件名 | 追加在原文件名后，留空 = `_带水印` |

内置四套预设（通用 / 大页面 / 浅色背景 / 古风浅底），调好的参数也能存成自己的预设，保存在本机。

---

## 🙋 常见问题

<details>
<summary>支持 Word / PPT / 图片吗？</summary>

目前只处理 PDF，请先把 Word/PPT 另存为 PDF 再导入。
</details>

<details>
<summary>会覆盖原文件吗？</summary>

不会。默认加 `_带水印` 后缀，即使把后缀清空也会自动回退，绝不覆盖。
</details>

<details>
<summary>取消勾选后为什么没处理？</summary>

只有勾选的文件会处理，这是设计行为，计数和按钮状态都会同步更新。
</details>

<details>
<summary>打开是白屏 / 水印显示方框？</summary>

白屏装 WebView2；方框说明字体异常，程序已打包微软雅黑，改回默认字体即可。
</details>

<details>
<summary>macOS Intel 芯片能用吗？</summary>

目前只提供 Apple 芯片（M 系列）版本，Intel 需求可在 Issues 反馈。
</details>

---

## 🔐 隐私与数据

PDF 只在本机读写，不上传任何服务器。无登录、无广告、无行为遥测。启动约 3 秒会向 GitHub 发起一次公开的版本检查，仅用于点亮「新版本」提示，不含你的文件；离线时静默跳过。预设保存在本机 `presets.json`。

---

## ☕ 赞赏与致谢

如果这个工具帮你省了时间，欢迎请作者喝杯咖啡 ☕ —— [爱发电主页](https://ifdian.net/a/hongbing5)

> 软件永久免费，打赏完全自愿，不影响任何功能。你的支持会用于后续维护、测试设备和新工具的开发 💛

感谢每一位反馈问题、提出建议和分享给朋友的人，工具因你们而更好 ⭐

---

## 📚 开发者资料

- 源码构建、发版流程、踩坑记录：[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)
- 版本变更记录：[CHANGELOG.md](CHANGELOG.md)
- 开源协议：[MIT License](LICENSE) —— 可自由使用、修改和分发，商业用途亦可，保留版权声明即可。

项目地址：[HongBing5/PDF-watermark](https://github.com/HongBing5/PDF-watermark) · Made with 💜 by HongBing
