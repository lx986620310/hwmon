# 硬件温度监控 · 下载站

纯静态页面，由 GitHub Pages 托管：`index.html` + `icon.png` + `window.png` + `versions.json` + 各版本安装包。

访问地址：https://lx986620310.github.io/hwmon/

## 版本管理

站点所有版本信息统一维护在 `versions.json`，页面会自动读取并渲染：

- 顶部导航、首屏和下载区的版本号、下载链接自动指向 `latest`
- 「版本记录」区显示每个版本的日期、更新内容、下载按钮和 SHA-256 校验码
- 旧版本安装包保留在仓库根目录，文件名带版本号（如 `hwmon-v1.0.zip`），不会覆盖
- 详细更新日志见 `CHANGELOG.md`

### 发布新版本步骤

1. 改好程序后打包为 `hwmon-vX.Y.zip`（例如 `hwmon-v1.1.zip`），上传到本仓库根目录。
2. 在 `versions.json` 的 `releases` 数组最前面新增一条记录，并把 `latest` 改成新版本号。
3. 用 `Get-FileHash -Algorithm SHA256 hwmon-vX.Y.zip`（PowerShell）算出校验码，填到 `sha256`。
4. 在 `CHANGELOG.md` 顶部补充本版本更新内容。
5. 提交到 `main` 分支，等待 1–2 分钟 GitHub Pages 自动更新。

> `versions.json` 字段说明：`version`（版本号，不带 v）、`codename`（可选，版本代号，如「小温」）、`date`（YYYY-MM-DD）、`file`（安装包文件名）、`size`（展示用大小）、`size_bytes`（字节数）、`sha256`（小写十六进制）、`notes`（更新要点字符串数组）。