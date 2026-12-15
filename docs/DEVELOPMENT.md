# 开发者文档

本文件只面向维护者。普通使用者请阅读仓库根目录的 [README.md](../README.md) 或《PDF批量加水印·使用说明.pdf》。

---

## 目录结构

```text
文档添加水印/
├── README.md                         ← 公开使用者说明
├── CHANGELOG.md                      ← 版本变更记录
├── LICENSE                           ← MIT 许可证
├── PDF批量加水印.exe                 ← Windows 成品（gitignore，由 CI/本地构建生成）
├── PDF批量加水印·使用说明.pdf        ← 随发布提供的 PDF 手册
├── pdf_watermark.py                  ← 核心加水印 CLI；GUI 也复用其路径/渲染逻辑
├── pptx_to_pdf.ps1                   ← PPTX 转 PDF 辅助脚本
├── docs/
│   ├── DEVELOPMENT.md                ← 本文件
│   └── screenshot.png                ← README 界面截图
├── watermark_app/
│   ├── app_main.py                   ← pywebview 入口与 Python API
│   ├── ui.html                       ← 界面、状态机、实时预览
│   ├── fonts/wm.ttc                  ← 打包用中文字体
│   ├── theme_*.svg                   ← 四套主题图标源文件
│   ├── build.bat / preview.bat       ← Windows 打包 / 源码预览
│   ├── build_mac.sh                  ← macOS 打包
│   ├── build_icon.py / build_icons.py
│   ├── build_version.py              ← Windows 版本信息
│   ├── build_manual.py               ← 生成 PDF 使用说明
│   ├── build_bat.py                  ← 生成 bat（GBK + CRLF）
│   └── check_*.py                    ← 验收脚本
└── .github/workflows/release.yml     ← 打 tag 自动构建并发布
```

源码命名约定：

- `build_*`：生成或打包。
- `check_*`：验收与回归。
- `theme_*`：主题资源。
- bat 文件名保持英文，避免编码问题。

---

## 本地开发

### Python 环境

依赖：`pymupdf`、`pillow`、`pywebview`、`pythonnet`、`clr_loader`、`pyinstaller`。

生成 PDF 手册还需要 `reportlab`。

```bash
python -m pip install pymupdf pillow pywebview pythonnet clr_loader pyinstaller reportlab
```

### Windows

- 预览界面：双击 `watermark_app/preview.bat`。它用本机 Python 运行源码，读取最新 `ui.html`，关窗即结束，不生成产物。
- 重新打包：双击 `watermark_app/build.bat`。它会清理残留进程、重建图标与雪碧图、PyInstaller 打包、复制到根目录并执行自检。
- 生成 PDF 手册：`python watermark_app/build_manual.py`。

### macOS

```bash
python3 watermark_app/build_icon.py
bash watermark_app/build_mac.sh
```

产物位于 `watermark_app/dist/PDF批量加水印.app`。云端发布时会进一步压缩为 `PDF批量加水印-macOS.zip`。

---

## 关键实现约定

### 渲染层

- 使用 PIL 预渲染水印层 PNG，再通过 PyMuPDF `insert_image` 写入 PDF。
- 不使用 `Shape.finish(morph=...)` 旋转：部分阅读器不支持，会让文字变水平。
- 不单独依赖 `finish(fill_opacity=...)`：透明度必须在生成水印层时处理。

### GUI 与 CLI 同源

- GUI 不重写水印算法，只组装与 argparse 同构的 `types.SimpleNamespace`，再调用 `pdf_watermark.build_watermark_layer()` 和 `add_watermark()`。
- 输出路径统一由 `pdf_watermark.build_output_path()` 决定，GUI 的 `start()` 也使用同一函数。
- 输出后缀为空时安全回退到 `_带水印`，绝不输出与源文件相同的路径。
- 修改 `pdf_watermark.py` 后，必须同步到：
  `C:\Users\HB\.workbuddy\skills\pdf-watermark\scripts\pdf_watermark.py`。

### 文件勾选语义

- 新加入的文件默认勾选。
- “待处理”只统计已勾选且尚未处理的文件。
- “开始处理”只处理已勾选的真实文件，不再在未勾选时回退处理全部文件。
- 取消勾选后，行标签显示“未选”，底部计数归零，开始按钮禁用。

这套状态由 `watermark_app/check_ui_state.py` 与 `check_exe_cdp.py` 回归。

### pywebview 注意事项

- `Api` 类只能使用私有属性 `self._window`。公开 `self.window` 会让 pywebview 注入时递归进入 WinForms COM，导致后端方法全部暴露失败。
- 前端必须使用 `let HAS_API` 并监听 `pywebviewready`，还要保留轮询兜底；`const HAS_API = !!window.pywebview.api` 在解析期求值，打包后恒为 false。
- Python 侧必须注册 `document.drop` 才能拿到 `pywebviewFullPath`；JavaScript 拿不到拖入文件的真实路径。
- 绑定函数必须写 `window.addFiles = addFiles;`，不能写成箭头函数，否则会无限递归爆栈。
- `create_window(background_color=...)` 只是首帧前的垫底色，修改主题底色时要同步修改。

---

## 验收脚本

在 `watermark_app/` 目录下运行：

```bash
python check_ui_state.py       # 无头 Edge 验证前端状态机
python check_contrast.py       # 四套主题 WCAG 2.1 对比度
python check_cli_parity.py     # CLI 与 exe 后端逐像素比对
python check_exe_cdp.py        # 打包后 CDP 端到端验收
```

`check_exe_cdp.py` 会启动根目录 exe，验证页面加载、后端方法、真实预览、文件勾选状态、取消勾选后的计数归零以及拖拽链路，并把截图写入其输出目录。

exe 也支持隐藏自检：

```bash
PDF批量加水印.exe --selftest
```

结果写入同级 `selftest.log`。

---

## 写 bat / ps1 的规则

禁止直接用普通文本写入工具生成 bat/ps1，否则容易产生 UTF-8 + LF，导致 cmd 中文乱码或命令解析错乱。

- `.bat`：必须由 `build_bat.py` 写成 **GBK + CRLF**。
- `.ps1`：必须写成 **UTF-8 带 BOM + CRLF**（PowerShell 5.1 无 BOM 会按 GBK 读取）。
- 改完 bat 模板后重跑 `python watermark_app/build_bat.py`。

---

## 发版标准动作

版本号采用两段式 `v主.次`，例如 `v1.1`。当前 `v1.1` 是**首个正式版**——之前的 v1.0/v1.1/v1.2/v1.3 都是未公开的练习草稿，已连同 Release 与 tag 一并删除，不算正式版本。

每次发版必须同步两处：

1. `watermark_app/ui.html` 中的 `const APP_VER = "1.1";`
2. `watermark_app/build_version.py` 中 `FIELDS["@VER@"] = "1.1"`，并同步 `@VER_TUPLE@`

然后执行：

```bash
python watermark_app/build_version.py
python watermark_app/build_manual.py

git add -A
git commit -m "release: v1.1"
git push origin main

git tag -d v1.1 2>/dev/null || true
git push origin :refs/tags/v1.1 2>/dev/null || true
git tag v1.1
git push origin v1.1
```

`release.yml` 会自动构建 Windows `.exe` 与 macOS `.app`，并上传到同名 GitHub Release。
Release 介绍页正文来自 `docs/RELEASE_BODY.md`，发版前按需更新该文件；
不要在 workflow 里打开 `generate_release_notes`，它会整段覆盖自定义正文。

注意：

- tag 必须指向包含最新 `.github/workflows/release.yml` 的提交，否则云端会执行旧 workflow。
- **正文兜底**：实测 `softprops/action-gh-release@v2` 配置 `body_path` + `generate_release_notes: false` 时仍可能建出空正文 Release。发版后务必用 API 检查并补齐：
  `PATCH /repos/HongBing5/PDF-watermark/releases/{id}`，body 取 `docs/RELEASE_BODY.md` 内容。
- 本机推送 GitHub 常遇到代理故障：`127.0.0.1:7897` 握手失败、直连 git 21 秒超时、系统代理的 CONNECT 被 502 拒。可用兜底方案：GitHub REST API 直接建 blob/tree/commit 并更新 `refs/heads/main` 与创建 tag（token 取自 `git credential fill`，用 `ProxyHandler({})` 直连 API）。之后本地 `git fetch origin main tag vX.X` + `git reset --soft <sha>` + `git reset --mixed HEAD` 同步。
- 新仓库需要在网页端开启 Actions 权限：Settings → Actions → General → Allow all actions and reusable workflows。
- 云端 Release 资产名中的中文在 API 返回里可能被转成 ASCII 文件名（`PDF.exe`），但 `label` 保留中文，网页显示与下载正常，不代表文件损坏。

---

## CI 已修复的坑

1. Windows 云端控制台是 cp1252，脚本里的中文 print 会触发 `UnicodeEncodeError`。workflow 顶层已设置 `PYTHONUTF8=1` 与 `PYTHONIOENCODING=utf-8`，关键脚本也做了 stdout reconfigure。
2. macOS 上传 Release 失败需要 `permissions: contents: write`。
3. 发版流程拆成 `build-win`、`build-mac`、`release` 三个 job，避免两个平台同时创建 Release 报 422。
4. macOS 云端没有 Windows 字体，`build_icon.py` 已补 macOS 中文字体路径；`build_mac.sh` 取 ico 最大帧再转 icns。
5. CI 依赖版本需与本地保持一致：Python 3.13、pywebview 6.2.1、pythonnet、clr_loader、pymupdf、pillow、pyinstaller。

---

## 构建产物清理

发布后可清理以下可重建文件：

```text
watermark_app/build/
watermark_app/dist/
watermark_app/_parity/
watermark_app/_verify/
watermark_app/_icon_preview.png
watermark_app/*.spec
selftest.log
```

验收脚本会自行创建所需目录，删除这些目录不影响下次运行。
