# 硬件温度监控 · 下载站

纯静态页面，由 GitHub Pages 托管：`index.html` + `icon.png` + `window.png` + `versions.json` + 各版本安装包。

访问地址：https://lx986620310.github.io/hwmon/

## 版本管理

站点所有版本信息统一维护在 `versions.json`，页面会自动读取并渲染：

- 顶部导航、首屏和下载区的版本号、下载链接自动指向 `latest` 的安装程序（`installer` 字段，缺省回退到 `file`）
- 「版本记录」区显示每个版本的日期、更新内容、下载按钮和 SHA-256 校验码（优先显示安装程序的 `installer_sha256`）
- 当前版本提供 Windows 安装程序 `hwmon-v1.3.0-setup.exe`：安装到 Program Files、创建快捷方式与开机自启任务、注册卸载程序
- 旧版本安装包保留在仓库根目录，文件名带版本号（如 `hwmon-v1.0.zip`），不会覆盖
- 详细更新日志见 `CHANGELOG.md`

### 发布新版本步骤

1. 改好程序后打包为 `hwmon-vX.Y.zip`（供客户端一键更新使用），用安装程序源码 `hwmon-installer-src\Installer.cs` 重新编译 Setup.exe（`/S` 支持静默安装）并上传到本仓库根目录。
2. 在 `versions.json` 的 `releases` 数组最前面新增一条记录，并把 `latest` 改成新版本号；`installer` 填 Setup 文件名，`file` 填 ZIP 文件名。
3. 用 `Get-FileHash -Algorithm SHA256`（PowerShell）算出两个文件的校验码，分别填到 `sha256` 与 `installer_sha256`。
4. 在 `CHANGELOG.md` 顶部补充本版本更新内容。
5. 提交到 `main` 分支，等待 1–2 分钟 GitHub Pages 自动更新。

> `versions.json` 字段说明：`version`（版本号，不带 v）、`codename`（可选，版本代号，如「小温」）、`date`（YYYY-MM-DD）、`file`（客户端更新 ZIP 文件名）、`size`、`size_bytes`、`sha256`（ZIP 校验值）、`installer`（网站下载的 Setup.exe）、`installer_size`、`installer_size_bytes`、`installer_sha256`、`notes`（更新要点字符串数组）。