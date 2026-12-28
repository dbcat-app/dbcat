<div align="center">

# DbCat

**A free, native database client for macOS, Windows and Linux. One app for 14 databases, built with Rust.**

[![Version](https://img.shields.io/github/v/release/dbcat-app/dbcat?color=blue&label=version)](https://github.com/dbcat-app/dbcat/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2012%2B%20%7C%20Windows%2010%2F11%20x64%20%7C%20Linux%20x64-lightgrey)](https://github.com/dbcat-app/dbcat/releases)
[![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20%7C%20Intel%20%7C%20x64-success)](https://github.com/dbcat-app/dbcat/releases)
[![Notarized](https://img.shields.io/badge/Apple-Notarized-green)](https://github.com/dbcat-app/dbcat/releases)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-orange)](https://www.rust-lang.org/)

[Website](https://dbcat.app) · [Download](#-download) · [Issues](https://github.com/dbcat-app/dbcat/issues) · [Releases](https://github.com/dbcat-app/dbcat/releases)

**English** | [简体中文](README.zh-CN.md)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/browse.webp"><img src="docs/screenshots/browse-light.webp" alt="Browsing a filtered customers table with the row details panel open" width="100%"></picture>

</div>

---

## ⚡ Why DbCat

Many database tools run on Electron, a WebView or the Java runtime, which makes them slow to start and heavy on memory. DbCat is written in native Rust and draws its UI directly on the GPU:

- 🦀 **Native, no browser inside**: no Electron, no WebView. It starts quickly and stays light.
- 🚀 **Smooth on large tables**: rows load page by page (300 per page), so a million-row table opens as easily as a small one ([measurements](https://dbcat.app/performance/)). Every database call runs on a background thread, and the UI stays responsive during slow queries.
- 🛡️ **Passwords stay in the system keychain**: database and SSH passwords and key passphrases are stored only in the macOS Keychain, Windows Credential Manager or the Linux system keyring. They are never written to config files or logs, and DbCat has no telemetry or tracking.
- 🚦 **Guardrails for production**: read-only connections and confirm-before-write. Edits are staged first, and you review the SQL before committing them in one go.
- 🎁 **Free for personal and commercial use**: no license key. If paid features are added later, what is free today stays free.

---

## 🗄️ Supported Databases

| Type | Database | Highlights |
| :--- | :--- | :--- |
| Relational | **MySQL** | 5.7 / 8.x; foreign keys, triggers, stored procedures; full and multi-schema backup & restore |
| Relational | **MariaDB** | 10.x / 11.x; sequences, CHECK constraints, account locking and roles |
| Relational | **TiDB** | MySQL-compatible distributed database · query plans, backup & restore |
| Relational | **PostgreSQL** | Multiple schemas, materialized views, extensions; full and multi-schema backup & restore |
| Relational | **CockroachDB** | PostgreSQL-compatible distributed database · query plans, backup & restore |
| Relational | **SQL Server** | T-SQL, schemas, Windows / Kerberos / Entra ID authentication |
| Embedded | **SQLite** | Local files, zero configuration |
| Embedded | **DuckDB** | Local .duckdb files · in-place editing |
| Analytical | **ClickHouse** | MergeTree table options, partition and sorting keys |
| Key-value | **Redis** | Key browser, six data types, console, Pub/Sub, ACL; standalone / Sentinel / Cluster |
| Key-value | **Valkey** | Same capabilities as Redis: key browser, console, Pub/Sub, ACL, Sentinel and Cluster |
| Document | **MongoDB** | Edit in place in Table / JSON / Tree views, mongosh-syntax queries, indexes and validation rules |
| Wide-column | **Cassandra** | CQL editor with tracing, backup & restore, roles |
| Wide-column | **ScyllaDB** | CQL-compatible, with the same features as Cassandra |

DbCat also opens CSV, TSV, JSON and Parquet files as tables you can query with SQL.

> More databases are on the way.

---

## ✨ Key Features

- **📊 Browse and edit tables in place**: paged loading opens million-row tables instantly; 13 filter operators and server-side sorting. Changes are staged, and you review the SQL before committing them in one go.
- **📝 Query editor**: context-aware completion for tables and columns, query parameters, multiple result sets, split view and query plans, with timeouts and row limits to keep you safe.
- **📐 Visual structure editor**: edit columns, indexes, foreign keys and triggers. DbCat generates the DDL for you to confirm before applying it.
- **🕸️ ER diagrams**: automatic layout of every table and foreign key in a database. Search to jump to a table, focus on related tables, and double-click to open one.
- **📦 Import, export and backup**: export to CSV / JSON / SQL and import from CSV. Full and multi-schema backup & restore for MySQL, MariaDB, TiDB, PostgreSQL, CockroachDB, SQL Server, SQLite and ClickHouse, plus backup & restore for MongoDB, Redis and Valkey.
- **📈 Charts**: turn a query result into a chart without leaving the editor.
- **🔁 Import your connections**: from TablePlus (macOS), DBeaver, or a Navicat export file, including SSH and TLS settings.
- **💬 AI assistant**: ask questions, get SQL and fix failed queries. Use Ollama or LM Studio on your computer, or your own Anthropic, OpenAI or compatible API key. By default, changes wait for your approval.
- **🤖 AI integration (MCP)**: a built-in MCP server you can add to Claude Code, Codex, Cursor, Claude Desktop and other AI tools with one click in Settings. AI tools launch DbCat in the background when they need it. It is off by default, and each connection is authorized separately (off / read-only / changes need approval / changes without approval). Changes proposed by AI show up in DbCat with the statement, the estimated number of affected rows and the reason, and run only after you approve them. Passwords never pass through the AI tool.
- **🔒 Secure connections**: SSH tunnels (password / private key / ssh-agent), SSL/TLS certificate verification, and color tags for production environments.
- **⌨️ Keyboard first**: `⌘P` (`Ctrl+P` on Windows and Linux) to open a table, `⌘K` (`Ctrl+K`) to switch databases, multiple tabs and split panes, and shortcuts for common actions.
- **🌐 Eight interface languages**: English, Simplified and Traditional Chinese, Japanese, Korean, German, French and Russian. DbCat follows your system language by default; switch it any time in Preferences.

---

## 🖼️ Screenshots

<table>
  <tr>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/ai.webp"><img src="docs/screenshots/ai-light.webp" alt="AI chat comparing revenue growth by region next to a query chart" width="100%"></picture><br><sub><b>AI assistant</b> answering from your data</sub></td>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/plan.webp"><img src="docs/screenshots/plan-light.webp" alt="Query with its execution plan" width="100%"></picture><br><sub><b>Query plan</b> with the time and rows of each step</sub></td>
  </tr>
  <tr>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/er.webp"><img src="docs/screenshots/er-light.webp" alt="ER diagram of the tables and foreign keys" width="100%"></picture><br><sub><b>ER diagram</b> with automatic layout</sub></td>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/chart.webp"><img src="docs/screenshots/chart-light.webp" alt="Query result shown as a chart" width="100%"></picture><br><sub><b>Charts</b> from query results</sub></td>
  </tr>
</table>

---

## 📥 Download

Supports macOS 12+, Windows 10/11 (x64) and Linux (x64: Ubuntu 22.04+, Debian 12+, Fedora, RHEL / Rocky / Alma 9+). macOS builds are notarized by Apple. DbCat updates itself on macOS and Windows, and through your package manager on Linux.

- 🍏 **[macOS · Apple Silicon](https://dbcat.app/download?arch=arm64&lang=en)**
- 💻 **[macOS · Intel](https://dbcat.app/download?arch=x86_64&lang=en)**
- 🪟 **[Windows (x64)](https://dbcat.app/download?os=windows&lang=en)**
- 🐧 **Linux (x64)**: [.deb](https://dbcat.app/download?os=linux&format=deb&lang=en) for Debian and Ubuntu, [.rpm](https://dbcat.app/download?os=linux&format=rpm&lang=en) for Fedora and RHEL
- Previous versions and release notes: [Releases](https://github.com/dbcat-app/dbcat/releases)

Or install from the command line:

```sh
# macOS with Homebrew
brew install --cask dbcat-app/tap/dbcat

# macOS without Homebrew
curl -fsSL https://dbcat.app/install.sh | sh

# Linux: adds the update source and installs DbCat (needs sudo)
curl -fsSL https://dbcat.app/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://dbcat.app/install.ps1 | iex
```

> **Platform notes**
> - **macOS**: built-in auto-update notifies you of new versions, upgrades in one click and picks the right build for your Mac's chip.
> - **Windows**: the installer is an unsigned beta. If SmartScreen appears, click "More info" → "Run anyway". It also updates itself (users on 0.7.0 or 0.7.1 need to install a newer version from the website once).
> - **Linux**: installing adds the DbCat update source, so new versions arrive with your system updates. ARM64, Arch and openSUSE are not supported yet.

---

## 💬 Feedback

- [GitHub Issues](https://github.com/dbcat-app/dbcat/issues)
- In the app: `Help → Report Issue…` in the menu bar, which pre-fills your app and OS versions.

This repository hosts releases and the issue tracker only; it does not contain source code.
