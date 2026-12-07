<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="yuanshi233 · Systems Engineering · Rust, Linux and Computer Architecture" />
</p>

<div align="center">

[![Repositories](https://img.shields.io/badge/Repositories-16-0F1E23?style=flat-square&labelColor=12302A&color=0F1E23)](https://github.com/yuanshi233?tab=repositories)
[![Stars](https://img.shields.io/badge/Starred-Projects-0F1E23?style=flat-square&labelColor=12302A&color=0F1E23)](https://github.com/yuanshi233?tab=stars)
![Focus](https://img.shields.io/badge/Focus-Rust%20·%20Linux%20·%20CPU-0F1E23?style=flat-square&labelColor=12302A&color=0F1E23)

</div>

<h2 align="center">👋 你好，我是 yuanshi</h2>

<p align="center">
  做 <b>Rust 基础设施</b>、<b>自托管软件</b>和 <b>Linux 设备集成</b>，也用 Logisim 设计处理器。<br />
  从服务的启动与退出，到上传中断后的恢复，再到 CPU 的顺序提交，<br />
  我喜欢把系统的关键行为做成可以复现、可以验证的结果。
</p>

<br />

## 🎯 我在做什么

<table>
<tr>
<td width="50%" valign="top">

### 🦀 运行时与服务
组件生命周期、配置重载、关停顺序、审计日志

**→** [AsterForge](https://github.com/yuanshi233/AsterForge)

</td>
<td width="50%" valign="top">

### 🗄️ 自托管存储
分片续传、存储策略、S3 与远端节点、WebDAV / WOPI

**→** [AsterDrive](https://github.com/yuanshi233/AsterDrive)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🖨️ Linux 设备
ARMv7 板卡上的打印、扫描和服务发现，真机验收

**→** [Linux Printer](https://github.com/yuanshi233/Linux-Printer-SCX-4521F)

</td>
<td width="50%" valign="top">

### 🧠 体系结构
乱序超标量 CPU、寄存器重命名、ROB、分支恢复

**→** [Superscalar16](https://github.com/yuanshi233/Superscalar16)

</td>
</tr>
</table>

---

## ✨ 精选项目

### 🖨️ [Linux Printer · SCX-4521F](https://github.com/yuanshi233/Linux-Printer-SCX-4521F)

<div>
  <img src="https://img.shields.io/badge/Shell-12302A?style=flat-square&logo=gnubash&logoColor=A2ECD5" alt="Shell" />
  <img src="https://img.shields.io/badge/Armbian-12302A?style=flat-square&logo=debian&logoColor=A2ECD5" alt="Armbian" />
  <img src="https://img.shields.io/badge/CUPS%20·%20SANE%20·%20Avahi-12302A?style=flat-square" alt="CUPS, SANE, Avahi" />
  <img src="https://img.shields.io/badge/License-MIT-12302A?style=flat-square" alt="MIT" />
  <img src="https://img.shields.io/github/stars/yuanshi233/Linux-Printer-SCX-4521F?style=flat-square&logo=github&logoColor=A2ECD5&labelColor=12302A&color=0F1E23" alt="Stars" />
</div>

<br />

把一台 **ARMv7 玩客云**和 USB 多功能打印机接到局域网。打印走 CUPS 和 IPP，扫描走 SANE 和 AirSane，服务发现用 Avahi。设备可在无人值守时启动自检并保留报告。

#### 🎯 真机验收状态

<table>
<tr><td>✅ Windows 与 WSL 直连 IPP 实际出纸</td></tr>
<tr><td>✅ Windows 通过 eSCL 取得平板扫描图</td></tr>
<tr><td>✅ 两页 ADF 扫描合并为 PDF</td></tr>
<tr><td>⏳ 手机端发现与出纸（待实测）</td></tr>
</table>

**📚 相关资源**  
[源码与部署](https://github.com/yuanshi233/Linux-Printer-SCX-4521F) · [真机验收清单](https://github.com/yuanshi233/Linux-Printer-SCX-4521F/blob/main/docs/acceptance-checklist.md) · [风险登记](https://github.com/yuanshi233/Linux-Printer-SCX-4521F/blob/main/docs/risk-register.md) · [网络打印指南](https://github.com/yuanshi233/Linux-Printer-SCX-4521F/blob/main/docs/network-printing.md)

---

### 🧠 [Superscalar16](https://github.com/yuanshi233/Superscalar16)

<div>
  <img src="https://img.shields.io/badge/Logisim%20Evolution-12302A?style=flat-square" alt="Logisim Evolution" />
  <img src="https://img.shields.io/badge/Python-12302A?style=flat-square&logo=python&logoColor=A2ECD5" alt="Python" />
  <img src="https://img.shields.io/badge/Java-12302A?style=flat-square&logo=openjdk&logoColor=A2ECD5" alt="Java" />
  <img src="https://img.shields.io/badge/16--bit-Out--of--Order-12302A?style=flat-square&labelColor=1A3A30" alt="16-bit out-of-order" />
  <img src="https://img.shields.io/github/stars/yuanshi233/Superscalar16?style=flat-square&logo=github&logoColor=A2ECD5&labelColor=12302A&color=0F1E23" alt="Stars" />
</div>

<br />

在 **Logisim Evolution** 里构建的 16 位乱序超标量处理器，配套汇编器、ISA 测试和运行脚本。

```text
╭──────────╮   ╭──────────╮   ╭─────────────╮   ╭─────────╮   ╭──────╮   ╭──────────╮
│ FETCH ×2 │──▶│ RENAME   │──▶│ RESERVATION │──▶│ EXECUTE │──▶│ CDB  │──▶│ ROB      │
│          │   │   (RAT)  │   │  STATIONS   │   │  UNITS  │   │  ×2  │   │  RETIRE  │
╰──────────╯   ╰──────────╯   ╰─────────────╯   ╰─────────╯   ╰──────╯   ╰──────────╯
```

#### ⚡ 核心特性

- **乱序执行与顺序提交** — 指令按数据依赖执行，结果按全局序列号提交
- **寄存器重命名 (RAT)** — 消除 WAW 和 WAR 冒险，提升指令级并行度
- **分支恢复** — 预测失败后恢复寄存器映射和 ROB 状态
- **Store-to-Load 转发** — Load 可从更早的待提交 Store 直接取数据
- **可运行电路** — 主电路带演示程序和状态输出，可在 Logisim 里单步调试

**📚 相关资源**  
[源码与仿真](https://github.com/yuanshi233/Superscalar16) · [Logisim 电路](https://github.com/yuanshi233/Superscalar16/blob/master/Superscalar16_impl.circ) · [设计文档](https://github.com/yuanshi233/Superscalar16/tree/master/doc) · [汇编器说明](https://github.com/yuanshi233/Superscalar16/blob/master/doc/汇编器使用说明.md)

---

## 🏗️ Aster 基础设施

> 以下两个仓库是公开 Fork，上游为 [AsterCommunity](https://github.com/AsterCommunity)。

<table>
<tr>
<td width="50%" valign="top">

### 🦀 [AsterForge](https://github.com/yuanshi233/AsterForge)

<div>
  <img src="https://img.shields.io/badge/Rust-94.9%25-12302A?style=flat-square&logo=rust&logoColor=A2ECD5" alt="Rust 94.9%" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-12302A?style=flat-square" alt="Apache-2.0" />
</div>

<br />

Aster 服务共用的 **Rust 运行时**。负责组件注册、健康检查、配置重载和关停顺序，并提供定时任务、运行时租约、邮件发件箱和审计日志等可复用组件。

**核心能力**
- 组件生命周期管理
- 配置热重载与验证
- 优雅关停与依赖顺序
- 定时任务与异步调度
- 审计日志与事件总线

[GitHub 仓库](https://github.com/yuanshi233/AsterForge) · [运行时文档](https://forge.docs.astercosm.com/)

</td>
<td width="50%" valign="top">

### 🗄️ [AsterDrive](https://github.com/yuanshi233/AsterDrive)

<div>
  <img src="https://img.shields.io/badge/Rust-68.5%25-12302A?style=flat-square&logo=rust&logoColor=A2ECD5" alt="Rust 68.5%" />
  <img src="https://img.shields.io/badge/TypeScript-30.9%25-12302A?style=flat-square&logo=typescript&logoColor=A2ECD5" alt="TypeScript 30.9%" />
  <img src="https://img.shields.io/badge/License-MIT-12302A?style=flat-square" alt="MIT" />
</div>

<br />

**Rust + React 自托管文件服务**，支持个人与团队空间、本地文件系统、S3 兼容存储和远端节点。

**核心能力**
- 按策略选择直传、分片续传或多段上传
- SQLite / PostgreSQL / MySQL 多数据库
- WebDAV 限制可访问根目录
- WOPI 接入 Office 编辑服务
- 远端节点与存储分层

[GitHub 仓库](https://github.com/yuanshi233/AsterDrive) · [部署文档](https://drive.astercosm.com/)

</td>
</tr>
</table>

---

## ⚙️ 工程工作流

**[yuanshi233-config](https://github.com/yuanshi233/yuanshi233-config)** 是我的个人 Agent 配置。工程契约和执行流程集中维护，脚本负责安装、校验和同步 Codex 与 Claude Code 的加载入口。

[阅读工程工作流 →](https://github.com/yuanshi233/yuanshi233-config/blob/main/engineering-workflow.md)

---

## 🛠️ 技术栈

<details open>
<summary><b>服务端与存储</b></summary>
<br />
<img src="https://img.shields.io/badge/Rust-12302A?style=for-the-badge&logo=rust&logoColor=A2ECD5" alt="Rust" />
<img src="https://img.shields.io/badge/SQLite-12302A?style=for-the-badge&logo=sqlite&logoColor=A2ECD5" alt="SQLite" />
<img src="https://img.shields.io/badge/PostgreSQL-12302A?style=for-the-badge&logo=postgresql&logoColor=A2ECD5" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MySQL-12302A?style=for-the-badge&logo=mysql&logoColor=A2ECD5" alt="MySQL" />
<img src="https://img.shields.io/badge/Amazon_S3-12302A?style=for-the-badge&logo=amazons3&logoColor=A2ECD5" alt="S3" />
</details>

<details open>
<summary><b>界面与协议</b></summary>
<br />
<img src="https://img.shields.io/badge/TypeScript-12302A?style=for-the-badge&logo=typescript&logoColor=A2ECD5" alt="TypeScript" />
<img src="https://img.shields.io/badge/React-12302A?style=for-the-badge&logo=react&logoColor=A2ECD5" alt="React" />
<img src="https://img.shields.io/badge/WebDAV-12302A?style=for-the-badge" alt="WebDAV" />
<img src="https://img.shields.io/badge/WOPI-12302A?style=for-the-badge" alt="WOPI" />
</details>

<details open>
<summary><b>设备与交付</b></summary>
<br />
<img src="https://img.shields.io/badge/Debian-12302A?style=for-the-badge&logo=debian&logoColor=A2ECD5" alt="Debian" />
<img src="https://img.shields.io/badge/Armbian-12302A?style=for-the-badge&logo=debian&logoColor=A2ECD5" alt="Armbian" />
<img src="https://img.shields.io/badge/CUPS-12302A?style=for-the-badge" alt="CUPS" />
<img src="https://img.shields.io/badge/SANE-12302A?style=for-the-badge" alt="SANE" />
<img src="https://img.shields.io/badge/Docker-12302A?style=for-the-badge&logo=docker&logoColor=A2ECD5" alt="Docker" />
<img src="https://img.shields.io/badge/GitHub_Actions-12302A?style=for-the-badge&logo=githubactions&logoColor=A2ECD5" alt="GitHub Actions" />
</details>

<details open> 
<summary><b>体系结构与验证</b></summary>
<br />
<img src="https://img.shields.io/badge/Logisim_Evolution-12302A?style=for-the-badge" alt="Logisim Evolution" />
<img src="https://img.shields.io/badge/Python-12302A?style=for-the-badge&logo=python&logoColor=A2ECD5" alt="Python" />
<img src="https://img.shields.io/badge/Java-12302A?style=for-the-badge&logo=openjdk&logoColor=A2ECD5" alt="Java" />
</details>

---

<p align="center">
  <sub>Reproducible · Verifiable · From runtime to silicon</sub>
</p>
