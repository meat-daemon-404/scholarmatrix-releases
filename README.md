# 学术星轨 ScholarMatrix · 桌面版官方发布仓库

本仓库为 **学术星轨（ScholarMatrix）** Windows 桌面客户端的官方发行版下载与版本追踪仓库。

## 📥 下载与安装

- **最新稳定版**：前往右侧 [**Releases**](https://github.com/meat-daemon-404/scholarmatrix-releases/releases) 页面下载最新安装包（如 `ScholarMatrix-Setup-1.0.0.exe`，NSIS 安装程序，约 97 MB）。
- **在线网页版**：[https://scholarmatrix.pages.dev](https://scholarmatrix.pages.dev)
- **产品主页**：[https://scholarmatrix.pages.dev/land/](https://scholarmatrix.pages.dev/land/)

## 💻 系统要求

| 项目 | 最低配置 | 推荐配置 |
| :--- | :--- | :--- |
| **操作系统** | Windows 10 64-bit (1903+) | Windows 10 / 11 64-bit (22H2+) |
| **处理器** | x86_64 双核处理器 | x86_64 四核及以上处理器 |
| **内存 (RAM)** | 4 GB | 8 GB 及以上（大批量文献并发解析） |
| **磁盘空间** | 300 MB 可用空间 | 1 GB 及以上（用于本地文献缓存与索引） |

## ✨ 核心特性

1. **学术文献 PDF 智能解析**：本地高速解析 PDF 全文结构、图表与参考文献锚点（DOI / arXiv）。
2. **多文献横向对比矩阵**：跨多篇论文自动提取研究方法、实验数据集、核心指标与局限性，生成结构化对比表。
3. **跨文档证据链问答**：所有 AI 回答严格绑定原文段落与页码证据锚点，拒绝无出处的学术幻觉。
4. **本地优先与隐私可控（BYOK）**：文献数据与解析缓存保存在本地，支持配置自有大模型 API Key（Bring Your Own Key）。

## 🔒 安装包完整性校验

下载完成后，建议在 PowerShell 中校验安装包 SHA-256 哈希值是否与 Release 页面公布的一致：

```powershell
Get-FileHash .\ScholarMatrix-Setup-1.0.0.exe -Algorithm SHA256
```

> **Windows SmartScreen 提示说明**：若首次运行安装包时弹出 Windows Defender SmartScreen「已保护你的电脑」提示，请确认安装包来源于本仓库官方 Releases 后，点击 **「更多信息」→「仍要运行」** 完成安装。

## 📬 问题反馈

如在安装或使用桌面版过程中遇到崩溃、白屏或解析异常，请在本仓库 [**Issues**](https://github.com/meat-daemon-404/scholarmatrix-releases/issues) 中提交反馈，并附上操作系统版本与复现步骤。

> 源码主仓暂为私有，开源计划将随版本演进另行公布。
