<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="yuanshi233 · Systems Engineering · Rust, Linux and Computer Architecture" />
</p>

# 你好，我是 yuanshi

我做 **Rust 基础设施、自托管软件和 Linux 设备集成**，也用 Logisim 做处理器设计。从服务的启动与退出，到文件上传中断后的恢复，再到 CPU 的顺序提交，我喜欢把系统的关键行为做成可以复现和验证的结果。

[公开仓库](https://github.com/yuanshi233?tab=repositories) · [收藏项目](https://github.com/yuanshi233?tab=stars)

## 精选项目

### Linux Printer · SCX-4521F

把一台 **ARMv7 玩客云**和 USB 多功能打印机接到局域网。打印用 CUPS 和 IPP，扫描用 SANE 和 AirSane，服务发现用 Avahi。设备可在无人值守时启动自检并保留报告。

**真机记录** · Windows 和 WSL 已通过直连 IPP 实际出纸，Windows 已通过 eSCL 取到平板扫描图，两页 ADF 扫描已合并为 PDF。手机端发现与出纸仍待实测。

[源码与部署说明](https://github.com/yuanshi233/Linux-Printer-SCX-4521F) · [真机验收清单](https://github.com/yuanshi233/Linux-Printer-SCX-4521F/blob/main/docs/acceptance-checklist.md)

### Superscalar16

在 **Logisim Evolution** 里构建的 16 位乱序超标量处理器。实现双取指、寄存器重命名、保留站、分布式 ROB 和双 CDB。

**可运行电路** · 指令可以乱序执行，结果按全局序列号提交。处理器在分支预测失败后恢复寄存器映射，Load 可从更早的待提交 Store 转发数据。主电路带演示程序和状态输出。

[源码与仿真说明](https://github.com/yuanshi233/Superscalar16) · [Logisim 电路](https://github.com/yuanshi233/Superscalar16/blob/master/Superscalar16_impl.circ)

## Aster 基础设施

### AsterForge <sub>· 公开 Fork</sub>

Aster 服务共用的 **Rust 运行时**。覆盖组件注册、健康检查、配置重载和关停顺序，也提供定时任务、运行时租约、邮件发件箱和审计日志等可复用组件。产品仓库负责自己的业务规则和 API。

[GitHub 仓库](https://github.com/yuanshi233/AsterForge) · [运行时与 Crate 文档](https://forge.docs.astercosm.com/)

### AsterDrive <sub>· 公开 Fork</sub>

**Rust + React 自托管文件服务**，支持个人与团队空间、本地文件系统、S3 兼容存储和远端节点。上传可按文件大小和存储策略走直传、可续传分片、预签名或对象存储多段上传。

**部署与互操作** · SQLite 开箱可用，也支持 PostgreSQL 和 MySQL。WebDAV 可限制账户可访问的根目录，WOPI 可接入外部 Office 编辑服务。

[GitHub 仓库](https://github.com/yuanshi233/AsterDrive) · [部署与产品文档](https://drive.astercosm.com/)

## 工程工作流

[**yuanshi233-config**](https://github.com/yuanshi233/yuanshi233-config) 是我的个人 Agent 配置。工程契约和执行流程集中维护，脚本负责安装、校验和同步 Codex 与 Claude Code 的加载入口。[阅读工程工作流](https://github.com/yuanshi233/yuanshi233-config/blob/main/engineering-workflow.md)

| 场景 | 项目里使用的工具 |
| --- | --- |
| 服务端与存储 | Rust、SQLite、PostgreSQL、MySQL、S3 |
| 界面与协议 | TypeScript、React、WebDAV、WOPI |
| 设备与交付 | Debian / Armbian、CUPS、SANE、Docker、GitHub Actions |
| 体系结构与验证 | Logisim Evolution、Python、Java |
