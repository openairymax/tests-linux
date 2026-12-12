# 集成测试设计

> **子仓**：`tests-linux/`
> **组件**：`integration/`（尚未落地；0.0.5 只有 `unit/`）
> **[SC] 依赖**：`kernel/include/uapi/linux/airymax/*.h`
> **协同组件**：`kernel/`、`system/`、`cloudnative/`
> **设计文档**：`docs/docs-linux/10-architecture/07-directory-structure.md` §4.8

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

License: GPL-2.0-only

---

## 1. 设计目标

集成测试要回答单元测试回答不了的三件事：

1. 内核真的发布了某个观测节点；
2. 节点的权限与字段和契约一致；
3. 用户态工具读同一节点得出的结论与节点本身一致。

这三条都需要特权环境与真实镜像内的节点。0.0.5 不另建一套跑不出
结论的集成测试，而是把它们分别落在门禁上：

| 断言 | 门禁 |
|------|------|
| 节点名、权限与字段 | `kernel-obs`、`kernel-debugfs` |
| 计量节点可读可解析 | `mem-obs`、`token-obs` |
| 认知三相数据面与守卫 | `cognition-flow`、`cognition-thinkdual` |
| 单元用例真实执行 | `tests-linux` |

## 2. 测试矩阵（0.0.5）

| 层 | 入口 | 覆盖对象 | 状态 |
|----|------|----------|------|
| 单元 | `unit/test_ipc_magic` | A-IPC 头 magic 与长度 | 已实现 |
| 单元 | `unit/test_log_ring_uapi` | 日志环契约 | 已实现 |
| 单元 | `unit/test_superv_uapi` | 监督面契约 | 已实现 |
| 单元 | `unit/test_error_codes` | 故障码取值 | 已实现 |
| 集成 | `integration/` | — | 未落地（目录不存在） |

## 3. 集成层为何尚未落地

`integration/` 需要三件事同时成立，缺任一条都会写成「跑不出结论
却记绿」的测试：

1. **特权环境**：加载模块、挂真实 `/proc/airy` 与 `/sys/airy`；
2. **同批签名**：被测模块与镜像内核同批构建并签名（见
   `module-signature` 门禁）；
3. **注入通道**：0.0.5 的观测面全部是只读 0444，没有
   `/proc/airy/inject` 这类注入节点。没有注入就只能验证「读得到」，
   验证不了故障裁决。

因此故障裁决面由内核侧 KUnit（`kernel-kunit`、`kernel-obs`）承担，
不在 `tests-linux/` 内重复一套加载真实模块的测试。

## 4. 用例注册

单元用例以 `add_test()` 注册，构建目录固定在源码树外：

```cmake
add_test(NAME test_ipc_magic COMMAND test_ipc_magic)
set_tests_properties(test_ipc_magic PROPERTIES LABELS "unit")
```

门禁 `tests-linux` 先 `headers_install` 导出 UAPI 头，再以
`-DAIRY_HDR_ROOT=…` 出树构建，最后要求四个契约用例全部在 CTest 下
真实执行。

## 5. 测试环境

| 环境 | 用途 | 说明 |
|------|------|------|
| 开发机 | 快速单测 | 任一带 glibc 的 Linux |
| GitHub 流水线 | 出树构建、ctest 与门禁 | 标准 openEuler 容器 |
| QEMU | 内核启动与节点可见性 | x86_64 / aarch64 / riscv64 |

## 6. 与故障注入的关系

0.0.5 不做故障注入：观测面是只读的，写入口只有各 `/dev/airy_*` 的
ioctl 与系统调用，而它们校验的参数面属于 `kernel-policy` 门禁。注入
通道要等特权测试环境落地后与集成层一起设计，不预先放一个写节点。

## 7. IRON-9 同源关系

| 层级 | 实体 | 说明 |
|------|------|------|
| `[SC]` | 全部 [SC] 头文件 | 跨内核/用户态共享 |
| `[IND]` | 测试实现 | agent-linux 专属 |

## 8. 当前实现状态

- 已实现：`unit/` 的四个契约用例，由门禁 `tests-linux` 构建并全跑
- 未落地：`integration/` 子目录与加载真实模块的用例
- 未落地：特权测试容器与注入通道

本文第 3 节之后的矩阵与流程描述的是集成层落地后的形态，不是现状。

## 9. 变更历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.1.1 | 2026-07-20 | 初始设计文档；测试矩阵与流程草案 |
| 0.0.5 | 2026-12-12 | 去掉指向不存在模块与被删内核侧循环的用例；写明集成层未落地的判据 |
