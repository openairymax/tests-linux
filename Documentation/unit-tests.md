# 单元测试设计

> **子仓**：`tests-linux/`
> **组件**：`unit/`
> **可编译入口**：`unit/test_ipc_magic.c`、`unit/test_log_ring_uapi.c`、`unit/test_superv_uapi.c`、`unit/test_error_codes.c`
> **[SC] 依赖**：`kernel/include/uapi/linux/airymax/{ipc,security_types,log_types,log_ring,superv,error}.h`
> **设计文档**：`docs/docs-linux/10-architecture/07-directory-structure.md` §4.8

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

License: GPL-2.0-only

---

## 1. 设计目标

单元测试验证 [SC] 共享契约头文件的契约一致性，确保用户态（agentrt）
与内核态（agent-linux）使用同一套常量、布局与类型。

| 测试 | 范围 | 状态 |
|------|------|------|
| `test_ipc_magic` | [SC] `ipc.h` magic + 消息头布局 + Badge | ✅ 已实现 |
| `test_log_ring_uapi` | [SC] `log_types.h` + `log_ring.h` 日志 ABI | ✅ 已实现 |
| `test_superv_uapi` | [SC] `superv.h` 故障通道与裁决契约 | ✅ 已实现 |
| `test_error_codes` | [SC] `error.h` 错误码与故障码子空间 | ✅ 已实现 |
| `test_lsm_types` | [SC] `lsm_types.h` Agent 安全上下文 | ⏳ 1.0.1 |
| `test_memory_types` | [SC] `memory_types.h` 内存层级 | ⏳ 1.0.1 |
| `test_cognition_types` | [SC] `cognition_types.h` Q16.16 + 阶段 | ⏳ 1.0.1 |

## 2.1 test_ipc_magic 测试项

| 测试函数 | 断言数 | 验证内容 |
|----------|--------|----------|
| `test_ipc_magic_value` | 2 | `AIRY_IPC_MAGIC == 0x41524531u` 与字符表示 'ARE1' |
| `test_ipc_header_size` | 3 | `AIRY_IPC_HDR_SIZE == 128` 与 `sizeof(struct)` 一致 |
| `test_ipc_header_offset` | 10 | 关键字段偏移（magic/opcode/flags/trace_id/.../crc32） |
| `test_badge_layout` | 5 | `AIRY_BADGE_COMPILE` 与本地实现 + 分解对称性 + mask 完整性 |
| `test_badge_extremes` | 7 | 边界值（全零 / 最大值） |
| `test_ipc_opcodes` | 4 | `AIRY_IPC_OP_*` 常量 |
| `test_cap_perms` | 7 | `AIRY_CAP_PERM_*` 权限位 + 不重叠验证 |
| `test_ipc_flags` | 4 | `AIRY_IPC_FLAG_*` 常量 |
| `test_header_init` | 5 | 构造完整消息头并验证字段 |

总断言数：**47 项**

## 2.2 test_log_ring_uapi 测试项

验证日志守护与内核生产者共享的 ABI：`AIRY_LOG_MAGIC`（`0x414C4F47` 'ALOG'）、
`struct airy_log_record` 的 128 字节定长与 64 字节对齐、共享头索引偏移、
几何查询与通知 ioctl 编码。任一处漂移，两侧就会对同一块 mmap 内存给出不同解释。

## 2.3 test_superv_uapi 测试项

验证 macro_d 与内核之间的监督契约：设备路径 `/dev/airy_superv` 与
`AIRY_SUPERV_ABI`、裁决命令布局、裁决动作枚举、故障事件定长布局、
ioctl 编码取值，以及一次完整命令的编码/解码往返。

## 2.4 test_error_codes 测试项

错误码按子系统划分数值子空间，调用方只返回 `-AIRY_E*`，归因依赖数值落在哪一段。
用例逐段检查 POSIX/IPC/Capability/config/sched/memory/cognition/log/object/sys/enc
各段的边界、段内互异与段间有序不重叠；`AIRY_FAULT_*` 故障码单独成段，
与错误码空间不相交。

## 3. 测试输出示例

```
=== AirymaxOS [SC] ipc.h 契约测试 ===
编译时间戳: Jul 20 2026 23:42:00

[PASS] unit/test_ipc_magic.c:62 AIRY_IPC_MAGIC == 0x41524531u ('ARE1')
[PASS] unit/test_ipc_magic.c:73 AIRY_IPC_MAGIC 字符表示 == 'ARE1'
...

=== 测试结果: 47/47 通过 ===
[OK] test_ipc_magic 全部断言通过
```

## 4. CTest 集成

`tests-linux/CMakeLists.txt` 通过 `enable_testing()` 启用 CTest，
`unit/CMakeLists.txt` 为每个用例注册一条 `add_test()`，标签与描述集中登记：

```cmake
add_executable(test_ipc_magic test_ipc_magic.c)
# ... 其余三个目标同上

foreach(tgt IN ITEMS test_ipc_magic test_log_ring_uapi test_superv_uapi test_error_codes)
	target_compile_definitions(${tgt} PRIVATE _GNU_SOURCE)
	add_test(NAME ${tgt} COMMAND ${tgt})
endforeach()

set_tests_properties(test_ipc_magic PROPERTIES
	LABELS "unit;sc;ipc"
	DESCRIPTION "[SC] ipc.h 的 AIRY_IPC_MAGIC 与消息头布局")
```

运行测试：

```bash
cd tests-linux/build
ctest --output-on-failure
```

或仅运行 `test_ipc_magic`：

```bash
ctest -R test_ipc_magic --output-on-failure
```

## 5. 测试标签

每个测试通过 `LABELS` 属性分类：

| 标签 | 含义 |
|------|------|
| `unit` | 单元测试 |
| `sc` | [SC] 契约测试 |
| `ipc` | A-IPC 相关 |
| `lsm` | LSM 相关 |
| `mem` | 内存相关 |
| `cog` | 认知相关 |

按标签过滤运行：

```bash
ctest -L sc --output-on-failure    # 仅运行 [SC] 契约测试
ctest -L unit --output-on-failure  # 仅运行单元测试
```

## 6. 测试宏

四个用例共用 `unit/airy_test.h` 中的断言宏与计数器：

```c
#define AIRY_TEST(cond, msg)  ...
```

- 通过：打印 `[PASS]` 到 stdout
- 失败：打印 `[FAIL]` 到 stderr，立即返回 `EXIT_FAILURE`

断言与汇总只有这一份实现：失败即退出的语义不会因用例不同而分叉。

## 7. IRON-9 同源关系

| 层级 | 实体 | 说明 |
|------|------|------|
| `[SC]` | `ipc.h` 全部常量与结构 | 与 agentrt 共享 |
| `[IND]` | 测试实现本身 | agent-linux 专属 |

agentrt 用户态有对应的 `airytests` 工具（ecosystem/airytests），
两者通过 [SC] 共享契约，但测试实现完全独立。

## 8. 变更历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.1.1 | 2026-07-20 | 初始最小可编译实现：test_ipc_magic（47 项断言） |
| 0.0.5 | 2026-12-10 | 用例增至四个：新增 log_ring/superv/error 契约测试，断言宏统一到 airy_test.h |
