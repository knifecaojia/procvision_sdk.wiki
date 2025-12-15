# ProcVision Algorithm SDK Wiki

欢迎使用 ProcVision Algorithm SDK 文档！本 Wiki 为使用 SDK 开发视觉算法提供全面的指南和参考。

## 📚 文档索引

### 入门指南
- [概述](概述)
- [快速入门](快速入门)

### 核心概念
- [核心概念](核心概念)
  - [BaseAlgorithm 生命周期](BaseAlgorithm%20生命周期)
  - [Session 状态管理](Session%20状态管理)
  - [manifest.json 配置](manifest.json%20配置)
  - [共享内存图像传输](共享内存图像传输)

### API 参考
- [API参考](API参考)
  - [BaseAlgorithm API](BaseAlgorithm%20API)
    - [__init__ 方法](__init__%20方法)
    - [setup 与 teardown 方法](setup%20与%20teardown%20方法)
    - [生命周期钩子方法](生命周期钩子方法)
    - [get_info 方法](get_info%20方法)
    - [pre_execute 方法](pre_execute%20方法)
    - [execute 方法](execute%20方法)
  - [Session API](Session%20API)
    - [Session 初始化](Session%20初始化)
    - [会话ID (id)](会话ID%20(id))
    - [上下文 (context)](上下文%20(context))
    - [获取状态 (get)](获取状态%20(get))
    - [设置状态 (set)](设置状态%20(set))
    - [删除状态 (delete)](删除状态%20(delete))
    - [检查键存在性 (exists)](检查键存在性%20(exists))
  - [共享内存图像读取API](共享内存图像读取API)

### CLI 工具
- [CLI工具参考](CLI工具参考)
  - [init 命令](init%20命令)
  - [validate 命令](validate%20命令)
  - [run 命令](run%20命令)
  - [package 命令](package%20命令)

### 最佳实践
- [开发最佳实践](开发最佳实践)
  - [错误处理](错误处理)
  - [日志记录](日志记录)
  - [诊断信息发布](诊断信息发布)
  - [性能优化](性能优化)
  - [多PID支持](多PID支持)

### 高级主题
- [高级主题](高级主题)
  - [通信协议详解](通信协议详解)
  - [心跳与超时机制](心跳与超时机制)
  - [生产级Runner规范](生产级Runner规范)

### 故障排除与附录
- [故障排除](故障排除)
- [附录](附录)

---

## 🚀 快速链接

- **代码仓库**: [GitHub 仓库](https://github.com/yourorg/algorithm-sdk)
- **问题反馈**: [提交问题](https://github.com/yourorg/algorithm-sdk/issues)
- **最新版本**: [版本发布](https://github.com/yourorg/algorithm-sdk/releases)

## 📝 贡献指南

欢迎贡献！在提交 Pull Request 之前，请阅读贡献指南。

## 📄 许可证

本项目使用仓库中指定的许可证条款。
