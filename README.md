# 智阅矩阵（学术星轨 ScholarMatrix）· 官方客户端发行与热更新仓库

[![Latest Release](https://img.shields.io/github/v/release/meat-daemon-404/scholarmatrix-releases?color=00b894&label=Latest%20Release)](https://github.com/meat-daemon-404/scholarmatrix-releases/releases/latest)
[![Web Workspace](https://img.shields.io/badge/Web_Workspace-scholarmatrix.pages.dev-F38020?logo=cloudflare)](https://scholarmatrix.pages.dev)
[![Platforms](https://img.shields.io/badge/Platforms-Windows_x64_%7C_Android_%7C_macOS_%7C_Linux-0984e3)](https://github.com/meat-daemon-404/scholarmatrix-releases/releases)

> **[智阅矩阵 ScholarMatrix](https://scholarmatrix.pages.dev)**（学术文献 AI 结构化精读、跨文档对比矩阵、选刊掠夺性风险雷达与 [PAT-HOT](https://pat-hot.pages.dev) 科研情报联动工作台）的 **Windows 桌面安装包、Android 移动端 APK 与跨平台自动更新清单（`latest.json`）官方分发仓库**。

## 下载与安装通道

| 平台 | 发行物形态 | 下载入口 | 运行要求 |
| :--- | :--- | :--- | :--- |
| **Web 云端工作台（免安装）** | PWA 响应式网页端 | <https://scholarmatrix.pages.dev> | Chrome / Edge / Safari / Firefox 现代浏览器 |
| **Windows 桌面版** | `ScholarMatrix-Setup-1.0.0.exe` (NSIS 安装包) | [下载 Windows 1.0.0](https://github.com/meat-daemon-404/scholarmatrix-releases/releases/download/v1.0.0/ScholarMatrix-Setup-1.0.0.exe) | Windows 10 / 11 (64-bit)，支持本地 PDF 缓存与系统托盘常驻 |
| **Android 移动端** | `ScholarMatrix-1.0.1.apk` | [下载 Android 1.0.1](https://github.com/meat-daemon-404/scholarmatrix-releases/releases/download/v1.0.1/ScholarMatrix-1.0.1.apk) | Android 9.0 (API 28) 及以上 |
| **自动更新清单** | `latest.json` | [下载最新清单](https://github.com/meat-daemon-404/scholarmatrix-releases/releases/latest/download/latest.json) | 7 个安装包入口和 1 个移动端网页更新包 |

客户端用 `latest.json` 检查更新。桌面版与移动版可能分批发布：手动下载时，在 `platforms` 中查找对应平台的 `file`。若条目指定了 `tag`，请在该版本的发行页下载；否则使用最新发行页。

- Windows：`windows`；Android：`android`；移动端网页更新包：`webbundle`。
- macOS：`macos-arm64`、`macos-x64`。
- Linux：`linux-appimage`、`linux-deb`、`linux-targz`。

## 客户端核心特性

1. **本地优先 PDF 文献库 + 云端 D1/R2 多端增量同步**：在桌面端拖入 PDF 即可完成章节结构化切分、公式/表格提取、跨文献对比矩阵生成与带原文页码锚点（`[p.X]`）的证据链问答。
2. **选刊助手与掠夺性期刊确定性拦截**：结合 OpenAlex / Crossref 实时指标与确定性风险词表后置闸门，识别预警期刊与高契合度投稿目标。
3. **PAT-HOT 多学科热点直连**：一键订阅 [PAT-HOT](https://pat-hot.pages.dev) 11 个学科频道的每日最新预印本与期刊热点，支持 `?add=` 深链一键入库与一次性绑定码画像联动。

## 安装包完整性校验（SHA-256）

下载安装包后，建议在终端校验文件 SHA-256 指纹是否与 Release 页面公布的校验值一致：

```powershell
# Windows PowerShell
Get-FileHash .\ScholarMatrix-Setup-1.0.0.exe -Algorithm SHA256
```

```bash
# macOS / Linux
shasum -a 256 ScholarMatrix-Setup-1.0.0.exe
```

## 问题反馈与支持

如在安装、自动更新或跨端同步过程中遇到问题，请直接在本仓库提交 [GitHub Issue](https://github.com/meat-daemon-404/scholarmatrix-releases/issues)。
