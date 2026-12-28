<div align="center">

# DbCat

**免费、原生的 macOS、Windows 与 Linux 数据库客户端，一个应用连接 14 种数据库，用 Rust 编写**

[![Version](https://img.shields.io/github/v/release/dbcat-app/dbcat?color=blue&label=version)](https://github.com/dbcat-app/dbcat/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2012%2B%20%7C%20Windows%2010%2F11%20x64%20%7C%20Linux%20x64-lightgrey)](https://github.com/dbcat-app/dbcat/releases)
[![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20%7C%20Intel%20%7C%20x64-success)](https://github.com/dbcat-app/dbcat/releases)
[![Notarized](https://img.shields.io/badge/Apple-Notarized-green)](https://github.com/dbcat-app/dbcat/releases)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-orange)](https://www.rust-lang.org/)

[官方网站](https://dbcat.app) · [下载](#-下载) · [问题反馈](https://github.com/dbcat-app/dbcat/issues) · [更新日志](https://github.com/dbcat-app/dbcat/releases)

[English](README.md) | **简体中文**

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/browse.webp"><img src="docs/screenshots/browse-light.webp" alt="筛选客户表并打开行详情面板" width="100%"></picture>

</div>

---

## ⚡ 为什么选择 DbCat

不少数据库工具基于 Electron、WebView 或 Java 运行时，启动慢、占内存。DbCat 用 Rust 原生编写，界面由 GPU 直接绘制：

- 🦀 **原生，不套浏览器**：没有 Electron 与 WebView，启动快、占用少。
- 🚀 **大表也不卡**：分页按需取数（每页 300 行），百万行的表打开起来和小表一样轻松（[实测数据](https://dbcat.app/zh/performance/)）；所有数据库调用都在后台线程执行，慢查询期间界面照常响应。
- 🛡️ **密码只进系统钥匙串**：数据库、SSH 的密码与私钥口令只保存在 macOS 钥匙串、Windows 凭据管理器或 Linux 系统密钥环中；不写入配置文件，不出现在日志里，不内置任何统计或追踪。
- 🚦 **生产库护栏**：只读连接、写前确认，数据修改先暂存、预览 SQL 后一次提交。
- 🎁 **个人与商用都免费**：不需要许可证。以后即使增加付费功能，现在免费的功能也会一直免费。

---

## 🗄️ 支持的数据库

| 类型 | 数据库 | 支持说明 |
| :--- | :--- | :--- |
| 关系型 | **MySQL** | 5.7 / 8.x；外键、触发器、存储过程；整库与多 Schema 备份恢复 |
| 关系型 | **MariaDB** | 10.x / 11.x；序列、CHECK 约束、账户锁定与角色 |
| 关系型 | **TiDB** | 兼容 MySQL 的分布式库 · 执行计划、备份恢复 |
| 关系型 | **PostgreSQL** | 多 Schema、物化视图、扩展；整库与多 Schema 备份恢复 |
| 关系型 | **CockroachDB** | 兼容 PostgreSQL 的分布式库 · 执行计划、备份恢复 |
| 关系型 | **SQL Server** | T-SQL、Schema、Windows / Kerberos / Entra ID 认证 |
| 嵌入式 | **SQLite** | 本地文件，零配置 |
| 嵌入式 | **DuckDB** | 本地 .duckdb 文件 · 就地编辑 |
| 分析型 | **ClickHouse** | MergeTree 表选项、分区与排序键 |
| 键值型 | **Redis** | 键浏览、六种数据类型、控制台、Pub/Sub、ACL；单机 / 哨兵 / 集群 |
| 键值型 | **Valkey** | 与 Redis 能力一致：键浏览、控制台、Pub/Sub、ACL、哨兵与集群 |
| 文档型 | **MongoDB** | 表格 / JSON / 树三种视图就地编辑，mongosh 语法查询，索引与校验规则 |
| 宽列 | **Cassandra** | 带追踪的 CQL 编辑器、备份与还原、角色权限 |
| 宽列 | **ScyllaDB** | 兼容 CQL，功能与 Cassandra 一致 |

还能把 CSV、TSV、JSON 与 Parquet 文件当作表打开，直接用 SQL 查询。

> 更多数据库正在陆续加入。

---

## ✨ 主要功能

- **📊 表格浏览与就地编辑**：分页加载，百万行表秒开；13 种过滤条件、服务端排序；改动先暂存，预览 SQL 后一次提交。
- **📝 查询编辑器**：按上下文补全表和列，支持查询参数、多结果集、分屏对照与执行计划；超时与行数上限保护。
- **📐 可视化结构设计**：编辑列、索引、外键与触发器，变更先生成 DDL 供确认。
- **🕸️ ER 关系图**：自动布局整库的表与外键，可搜索定位、只看相关表，双击打开表。
- **📦 导入导出与备份**：CSV / JSON / SQL 导出、CSV 导入；MySQL、MariaDB、TiDB、PostgreSQL、CockroachDB、SQL Server、SQLite 与 ClickHouse 整库与多 Schema 备份恢复，以及 MongoDB、Redis 与 Valkey 备份恢复。
- **📈 图表**：查询结果可以直接画成图表，不用离开编辑器。
- **🔁 导入已有连接**：支持 TablePlus（仅 macOS）、DBeaver 与 Navicat 导出文件，SSH 与 TLS 设置一并带入。
- **💬 AI 助手**：提问、写 SQL、修复出错的查询。可用本机的 Ollama 或 LM Studio，也可用你自己的 Anthropic、OpenAI 或兼容接口的密钥；默认情况下，修改要经你批准才执行。
- **🤖 AI 接入（MCP）**：内置 MCP 服务器，在设置里一键添加到 Claude Code、Codex、Cursor、Claude Desktop 等 AI 工具，AI 工具需要时会在后台自动启动 DbCat。默认关闭，每个连接单独授权（关闭 / 只读 / 修改需审批 / 修改免审批）；AI 提出的修改在 DbCat 里展示语句、预计影响行数与理由，由你批准后执行，密码不经过 AI 工具。
- **🔒 安全连接**：SSH 隧道（密码 / 私钥 / ssh-agent）、SSL/TLS 证书校验，生产环境可用颜色标记。
- **⌨️ 键盘优先**：`⌘P`（Windows 与 Linux 上为 `Ctrl+P`）快速打开表、`⌘K`（`Ctrl+K`）切换数据库，多标签与分屏，常用操作都有快捷键。
- **🌐 8 种界面语言**：简体中文、繁体中文、英文、日文、韩文、德文、法文与俄文；默认跟随系统语言，可在偏好设置中切换。

---

## 🖼️ 截图

<table>
  <tr>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/ai.webp"><img src="docs/screenshots/ai-light.webp" alt="AI 对话按地区比较收入增长，旁边是查询图表" width="100%"></picture><br><sub><b>AI 助手</b>：根据你的数据回答问题</sub></td>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/plan.webp"><img src="docs/screenshots/plan-light.webp" alt="查询与执行计划" width="100%"></picture><br><sub><b>执行计划</b>：每一步的耗时与行数</sub></td>
  </tr>
  <tr>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/er.webp"><img src="docs/screenshots/er-light.webp" alt="表与外键的 ER 关系图" width="100%"></picture><br><sub><b>ER 关系图</b>：自动布局</sub></td>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/chart.webp"><img src="docs/screenshots/chart-light.webp" alt="查询结果画成图表" width="100%"></picture><br><sub><b>图表</b>：由查询结果生成</sub></td>
  </tr>
</table>

---

## 📥 下载

支持 macOS 12+、Windows 10/11 (x64) 与 Linux（x64：Ubuntu 22.04+、Debian 12+、Fedora、RHEL / Rocky / Alma 9+）。macOS 安装包已通过 Apple 公证。macOS 与 Windows 版内置自动更新，Linux 版随系统更新。

- 🍏 **[macOS · Apple 芯片版](https://dbcat.app/download?arch=arm64&lang=zh)**
- 💻 **[macOS · Intel 版](https://dbcat.app/download?arch=x86_64&lang=zh)**
- 🪟 **[Windows 版 (x64)](https://dbcat.app/download?os=windows&lang=zh)**
- 🐧 **Linux 版 (x64)**：Debian 与 Ubuntu 用 [.deb](https://dbcat.app/download?os=linux&format=deb&lang=zh)，Fedora 与 RHEL 用 [.rpm](https://dbcat.app/download?os=linux&format=rpm&lang=zh)
- 历史版本与更新说明：[Releases](https://github.com/dbcat-app/dbcat/releases)

或用命令行安装：

```sh
# macOS（Homebrew）
brew install --cask dbcat-app/tap/dbcat

# macOS（不用 Homebrew）
curl -fsSL https://dbcat.app/install.sh | sh

# Linux：添加更新源并安装 DbCat（需要 sudo）
curl -fsSL https://dbcat.app/install.sh | sh
```

```powershell
# Windows（PowerShell）
irm https://dbcat.app/install.ps1 | iex
```

> **平台说明**
> - **macOS**：内置自动更新，有新版本时提示一键升级，并自动匹配你的 Mac 芯片。
> - **Windows**：未签名 Beta 安装包；若弹出 SmartScreen 提示，点「更多信息」→「仍要运行」；内置自动更新（0.7.0 / 0.7.1 用户需从官网手动安装一次新版）。
> - **Linux**：安装时会添加 DbCat 的更新源，以后随系统更新。暂不支持 ARM64、Arch 和 openSUSE。

---

## 💬 反馈

- [GitHub Issues](https://github.com/dbcat-app/dbcat/issues)
- 应用内：菜单栏 `帮助 → 报告问题…`，会预填版本号与系统版本。

本仓库只用于发布版本与问题反馈，不包含源代码。
