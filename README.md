<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="yuanshi233 · Systems Engineering · Rust, Linux and Computer Architecture" />
</p>

<p align="center">
  <a href="https://github.com/yuanshi233?tab=repositories"><img src="https://img.shields.io/badge/Repositories-16-0F1E23?style=flat-square&labelColor=12302A&color=0F1E23" alt="16 public repositories" /></a>
  <a href="https://github.com/yuanshi233?tab=stars"><img src="https://img.shields.io/badge/Starred-Projects-0F1E23?style=flat-square&labelColor=12302A&color=0F1E23" alt="Starred projects" /></a>
  <img src="https://img.shields.io/badge/Focus-Rust%20%C2%B7%20Linux%20%C2%B7%20CPU-0F1E23?style=flat-square&labelColor=12302A&color=0F1E23" alt="Focus: Rust, Linux, CPU" />
</p>

<h2 align="center">你好，我是 yuanshi</h2>

<p align="center">
  做 <b>Rust 基础设施</b>、<b>自托管软件</b>和 <b>Linux 设备集成</b>，也用 Logisim 设计处理器。<br />
  从服务的启动与退出，到上传中断后的恢复，再到 CPU 的顺序提交，<br />
  我喜欢把系统的关键行为做成可以复现、可以验证的结果。
</p>

<br />

| 方向 | 我在做的事 | 代表项目 |
| :-- | :-- | :-- |
| 🦀 **运行时与服务** | 组件生命周期、配置重载、关停顺序、审计日志 | AsterForge |
| 🗄️ **自托管存储** | 分片续传、存储策略、S3 与远端节点、WebDAV / WOPI | AsterDrive |
| 🖨️ **Linux 设备** | ARMv7 板卡上的打印、扫描和服务发现，真机验收 | Linux Printer |
| 🧠 **体系结构** | 乱序超标量 CPU、寄存器重命名、ROB、分支恢复 | Superscalar16 |

---

## ◆ 精选项目

### 🖨️ [Linux Printer · SCX-4521F](https://github.com/yuanshi233/Linux-Printer-SCX-4521F)

<img src="https://img.shields.io/badge/Shell-12302A?style=flat-square&logo=gnubash&logoColor=A2ECD5" alt="Shell" /> <img src="https://img.shields.io/badge/Armbian-12302A?style=flat-square&logo=debian&logoColor=A2ECD5" alt="Armbian" /> <img src="https://img.shields.io/badge/CUPS%20%C2%B7%20SANE%20%C2%B7%20Avahi-12302A?style=flat-square" alt="CUPS, SANE, Avahi" /> <img src="https://img.shields.io/badge/License-MIT-12302A?style=flat-square" alt="MIT" />

把一台 **ARMv7 玩客云**和 USB 多功能打印机接到局域网。打印走 CUPS 和 IPP，扫描走 SANE 和 AirSane，服务发现用 Avahi。设备可在无人值守时启动自检并保留报告，仓库带 Bash CI 和 CodeQL。

| 真机状态 | 场景 |
| :-: | :-- |
| ✅ | Windows 与 WSL 直连 IPP 实际出纸 |
| ✅ | Windows 通过 eSCL 取得平板扫描图 |
| ✅ | 两页 ADF 扫描合并为 PDF |
| ⏳ | 手机端发现与出纸，待实测 |

[源码与部署说明](https://github.com/yuanshi233/Linux-Printer-SCX-4521F) · [真机验收清单](https://github.com/yuanshi233/Linux-Printer-SCX-4521F/blob/main/docs/acceptance-checklist.md) · [风险登记](https://github.com/yuanshi233/Linux-Printer-SCX-4521F/blob/main/docs/risk-register.md)

### 🧠 [Superscalar16](https://github.com/yuanshi233/Superscalar16)

<img src="https://img.shields.io/badge/Logisim%20Evolution-12302A?style=flat-square" alt="Logisim Evolution" /> <img src="https://img.shields.io/badge/Python-12302A?style=flat-square&logo=python&logoColor=A2ECD5" alt="Python" /> <img src="https://img.shields.io/badge/Java-12302A?style=flat-square&logo=openjdk&logoColor=A2ECD5" alt="Java" /> <img src="https://img.shields.io/badge/16--bit-Out--of--Order-12302A?style=flat-square&labelColor=1A3A30" alt="16-bit out-of-order" />

在 **Logisim Evolution** 里构建的 16 位乱序超标量处理器，配套汇编器、ISA 测试和运行脚本。

```text
FETCH ×2 ──▶ RENAME (RAT) ──▶ RESERVATION STATIONS ──▶ EXECUTE ──▶ CDB ×2 ──▶ ROB ──▶ RETIRE
```

- 指令乱序执行，结果按全局序列号顺序提交
- 分支预测失败后恢复寄存器映射
- Load 可从更早的待提交 Store 转发数据
- 主电路带演示程序和状态输出

[源码与仿真说明](https://github.com/yuanshi233/Superscalar16) · [Logisim 电路](https://github.com/yuanshi233/Superscalar16/blob/master/Superscalar16_impl.circ) · [设计文档](https://github.com/yuanshi233/Superscalar16/tree/master/doc)

---

## ◆ Aster 基础设施

> 以下两个仓库是公开 Fork，上游为 [AsterCommunity](https://github.com/AsterCommunity)。

### 🦀 [AsterForge](https://github.com/yuanshi233/AsterForge) <sub>· Fork</sub>

<img src="https://img.shields.io/badge/Rust-94.9%25-12302A?style=flat-square&logo=rust&logoColor=A2ECD5" alt="Rust 94.9%" /> <img src="https://img.shields.io/badge/License-Apache--2.0-12302A?style=flat-square" alt="Apache-2.0" />

Aster 服务共用的 **Rust 运行时**。负责组件注册、健康检查、配置重载和关停顺序，并提供定时任务、运行时租约、邮件发件箱和审计日志等可复用组件。业务规则和 API 留在各产品仓库。

[GitHub 仓库](https://github.com/yuanshi233/AsterForge) · [运行时与 Crate 文档](https://forge.docs.astercosm.com/)

### 🗄️ [AsterDrive](https://github.com/yuanshi233/AsterDrive) <sub>· Fork</sub>

<img src="https://img.shields.io/badge/Rust-68.5%25-12302A?style=flat-square&logo=rust&logoColor=A2ECD5" alt="Rust 68.5%" /> <img src="https://img.shields.io/badge/TypeScript-30.9%25-12302A?style=flat-square&logo=typescript&logoColor=A2ECD5" alt="TypeScript 30.9%" /> <img src="https://img.shields.io/badge/License-MIT-12302A?style=flat-square" alt="MIT" />

**Rust + React 自托管文件服务**，支持个人与团队空间、本地文件系统、S3 兼容存储和远端节点。

| 能力 | 细节 |
| :-- | :-- |
| 上传 | 按文件大小和存储策略选择直传、可续传分片、预签名或对象存储多段上传 |
| 数据库 | SQLite 开箱可用，也支持 PostgreSQL 和 MySQL |
| 协议 | WebDAV 可限制账户可访问的根目录；WOPI 接入外部 Office 编辑服务 |

[GitHub 仓库](https://github.com/yuanshi233/AsterDrive) · [部署与产品文档](https://drive.astercosm.com/)

---

## ◆ 工程工作流

[**yuanshi233-config**](https://github.com/yuanshi233/yuanshi233-config) 是我的个人 Agent 配置。工程契约和执行流程集中维护，脚本负责安装、校验和同步 Codex 与 Claude Code 的加载入口。

[阅读工程工作流 →](https://github.com/yuanshi233/yuanshi233-config/blob/main/engineering-workflow.md)

## ◆ 工具箱

| 场景 | 工具 |
| :-- | :-- |
| 服务端与存储 | <img src="https://img.shields.io/badge/Rust-12302A?style=flat-square&logo=rust&logoColor=A2ECD5" alt="Rust" /> <img src="https://img.shields.io/badge/SQLite-12302A?style=flat-square&logo=sqlite&logoColor=A2ECD5" alt="SQLite" /> <img src="https://img.shields.io/badge/PostgreSQL-12302A?style=flat-square&logo=postgresql&logoColor=A2ECD5" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/MySQL-12302A?style=flat-square&logo=mysql&logoColor=A2ECD5" alt="MySQL" /> <img src="https://img.shields.io/badge/S3-12302A?style=flat-square&logo=amazons3&logoColor=A2ECD5" alt="S3" /> |
| 界面与协议 | <img src="https://img.shields.io/badge/TypeScript-12302A?style=flat-square&logo=typescript&logoColor=A2ECD5" alt="TypeScript" /> <img src="https://img.shields.io/badge/React-12302A?style=flat-square&logo=react&logoColor=A2ECD5" alt="React" /> <img src="https://img.shields.io/badge/WebDAV-12302A?style=flat-square" alt="WebDAV" /> <img src="https://img.shields.io/badge/WOPI-12302A?style=flat-square" alt="WOPI" /> |
| 设备与交付 | <img src="https://img.shields.io/badge/Debian%20%2F%20Armbian-12302A?style=flat-square&logo=debian&logoColor=A2ECD5" alt="Debian / Armbian" /> <img src="https://img.shields.io/badge/CUPS-12302A?style=flat-square" alt="CUPS" /> <img src="https://img.shields.io/badge/SANE-12302A?style=flat-square" alt="SANE" /> <img src="https://img.shields.io/badge/Docker-12302A?style=flat-square&logo=docker&logoColor=A2ECD5" alt="Docker" /> <img src="https://img.shields.io/badge/GitHub%20Actions-12302A?style=flat-square&logo=githubactions&logoColor=A2ECD5" alt="GitHub Actions" /> |
| 体系结构与验证 | <img src="https://img.shields.io/badge/Logisim%20Evolution-12302A?style=flat-square" alt="Logisim Evolution" /> <img src="https://img.shields.io/badge/Python-12302A?style=flat-square&logo=python&logoColor=A2ECD5" alt="Python" /> <img src="https://img.shields.io/badge/Java-12302A?style=flat-square&logo=openjdk&logoColor=A2ECD5" alt="Java" /> |

<br />

<p align="center"><sub>Reproducible · Verifiable · From runtime to silicon</sub></p>
