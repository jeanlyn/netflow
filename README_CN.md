# NetFlow — 跨平台原生网络安全与流量监控客户端

<p align="center">
  <img src="resources/icon.png" alt="NetFlow Icon" width="96" height="96" />
</p>

<p align="center">
  <strong>轻量级、GPU 加速的原生网络流量与安全监控软件（支持 macOS / Windows / Linux）</strong><br/>
  原生 UI 渲染，无 Electron，无 WebView。
</p>

<p align="center">
  <a href="README.md"><strong>English</strong></a> ·
  <strong>简体中文</strong> ·
  <a href="https://github.com/jeanlyn/netflow/releases"><strong>版本下载</strong></a> ·
  <a href="CHANGELOG.md"><strong>更新日志</strong></a>
</p>

<p align="center">
  <a href="https://github.com/jeanlyn/netflow/releases"><img src="https://img.shields.io/github/v/release/jeanlyn/netflow?style=flat-square&color=0284c7" alt="Release" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-06b6d4?style=flat-square" alt="跨平台" />
  <img src="https://img.shields.io/badge/UI-EN%20%7C%20%E4%B8%AD%E6%96%87-7c3aed?style=flat-square" alt="中英双语" />
</p>

> 本仓库用于发布 **NetFlow** 官方安装包、更新日志与问题反馈。

---

## 界面预览

<p align="center">
  <img src="docs/screenshots/overview-dark-zh.png" alt="NetFlow 流量总览控制台" width="100%" />
</p>

<p align="center">
  <img src="docs/screenshots/menubar-strip.png" alt="透明底 macOS 菜单栏近 1 小时曲线 + 固定三位数双行速率" height="44" />
</p>

> 原生 macOS Metal 渲染 —— 独立安装包仅约 ~11 MB，后台静默 CPU 占用 `< 0.5%`；透明底 Retina `@2x` 菜单栏同时呈现近 1 小时双通道曲线与固定三位数双行速率，数字跳动不晃动。

---

## 核心特性

- **极致轻量的原生采集引擎**：零 `ps` 子进程创建，流式采集并内置 **Clash / Surge / Mihomo `198.18.0.0/15` TUN 代理去重**，确保上传下载统计与真实物理网卡一致，不重复翻倍。
- **生产域名防误操作护盾（Domain Shield）**：一键阻断/恢复生产域名，联动 `/etc/hosts`、独立 macOS `pf` anchor 与 Clash / Mihomo 内存热规则，支持分组管理与限时自动复锁。
- **隐私与敏感凭据访问守护**：实时监控 SSH 密钥、云凭据、Keychain、浏览器敏感数据及自定义目录的读取行为，溯源父应用与工作负载。
- **透明底菜单栏 & 非激活悬浮面板**：`63pt` 恒定宽度透明底菜单栏，点击弹出原生毛玻璃快速面板（支持流量监控 / 域名护盾双模式），**不会将后台主窗口顶到前台**。
- **类 Grafana 框选缩放与快捷时间筛选**：内置 `5分 / 15分 / 1时 / 今日 / 24时 / 7天 / 30天` 与自定义日历/时段选择；曲线图支持鼠标拖动框选局部放大。
- **持续高额上传 >100 MB 置顶弹窗与一键拦截**：支持一键终止进程、可逆冻结暂停（`SIGSTOP`/`SIGCONT`）、按应用粒度 IP/CIDR 白名单及 macOS `pf` 防火墙阻断目标 IP。
- **应用内签名增量更新 & 中英双语实时切换**：内置 Ed25519 + SHA-256 校验自动更新，支持 `中文 / EN` 一键切换与深浅色自适应。

---

## 功能截图

<table>
  <tr>
    <td width="64%" valign="top">
      <p align="center"><strong>应用流量排行与上传/下载去向详情</strong></p>
      <img src="docs/screenshots/apps-inspector-zh.png" alt="应用流量排行与去向详情" width="100%" />
    </td>
    <td width="36%" valign="top">
      <p align="center"><strong>菜单栏快速悬浮面板</strong></p>
      <img src="docs/screenshots/menubar-flyout-zh.png" alt="菜单栏快速悬浮面板" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="64%" valign="top">
      <p align="center"><strong>安全事件检测与实时活跃连接</strong></p>
      <img src="docs/screenshots/security-alerts.png" alt="安全事件与实时连接" width="100%" />
    </td>
    <td width="36%" valign="top">
      <p align="center"><strong>持续超额上传置顶告警与一键拦截</strong></p>
      <img src="docs/screenshots/upload-alert-popup-zh.png" alt="持续超额上传告警弹窗" width="100%" />
    </td>
  </tr>
</table>

---

## 下载与安装

前往 [**GitHub Releases**](https://github.com/jeanlyn/netflow/releases) 下载对应系统的安装包：

- **macOS（Apple Silicon / Intel）**：`netflow-<version>-arm64.dmg` / `netflow-<version>-amd64.dmg`（或 `NetFlow-v<version>-macos-*.app.zip`）
- **Windows（x64 / ARM64）**：`netflow-setup-<version>-amd64.exe` / `netflow-setup-<version>-arm64.exe`（安装版）或 `NetFlow-v<version>-windows-*-portable.zip`（便携版）
- **Linux（amd64 / arm64）**：`.deb`（Debian/Ubuntu）、`.rpm`（Fedora/RHEL）或 `netflow-<version>-linux-*.tar.gz`（含 `install.sh`）

所有构建产物均附带 `SHA256SUMS.txt` 校验文件。

### macOS 首次打开提示说明（Gatekeeper）

由于安装包采用本地 ad-hoc 签名（未经过 Apple 公证），首次打开可能提示 *“Apple 无法验证 ‘NetFlow’ 是否包含恶意软件”*：

**方式一：终端一键解除隔离属性（推荐）**
将 `NetFlow.app` 拖入 `/Applications`（应用程序）后执行：
```bash
xattr -cr /Applications/NetFlow.app
```

**方式二：系统设置手动放行（无需终端）**
1. 双击打开一次 `NetFlow.app`，弹出提示时点击 **完成**。
2. 打开 **系统设置 → 隐私与安全性**。
3. 下拉至 **安全性** 区域，找到 *“已阻止使用 ‘NetFlow’”*，点击 **仍要打开** 并通过触控 ID / 密码确认即可。

---

## 本地数据存储

所有监控数据仅保存在本机 `~/Library/Application Support/NetFlow/`，不上传任何云端服务器：

| 文件 | 用途 | 留存与占用 |
| --- | --- | --- |
| `history.json` | 48 小时分钟级（含目标去向）+ 30 天小时级历史流量归档 | 自动滚动裁剪，稳态约 5–15 MB |
| `settings.json` | 界面语言、主题、菜单栏样式、采样间隔、隐藏应用、安全策略 | < 4 KB |
| `exports/*.csv` | 用户主动导出的 UTF-8 BOM 流量报告（Excel 直接打开无乱码） | 按需生成 |
