# 目录感知差分还原工具设计

## 1. 背景与目标

目标是构建一个面向内外网隔离场景的通用差分还原工具：

- 内网侧基于“旧版本目录 + 新版本目录”生成一个尽量小的差分包。
- 外网侧基于“历史版本目录 + 差分包”恢复出最新版本目录。
- 工具核心面向代码库目录，但要兼容 `pdf`、图片、压缩包、可执行文件等普通文件。
- 输入允许是目录、`zip`、`tar`；核心差分对象始终是解包后的目录树。

该工具不依赖 Git，也不要求目录结构完全一致；目录中允许新增、删除、移动、修改文件。

## 2. 设计原则

- 目录优先：差分与还原都围绕目录树，而不是整库归档二进制流。
- 严格校验：生成和还原都必须带强校验，避免基线不一致导致错误恢复。
- 小包优先：对每个修改文件比较多种产物，选择体积更小的方案。
- 失败可追溯：所有关键动作都要有日志、统计信息和最终校验结果。
- 最小依赖：优先使用标准库，必要时引入有限的第三方库。

## 3. 范围边界

### 3.1 V1 范围

- 支持目录、`zip`、`tar` 作为输入。
- 支持普通文件和目录。
- 支持识别新增、删除、修改。
- 支持“完全相同内容”的重命名识别。
- 支持修改文件的两种存储策略：
  - 直接存放新文件
  - 生成文件级二进制 delta
- 支持还原到新目录，并做结果校验。
- 提供命令行和 PySide6 图形界面。

### 3.2 V1 暂不纳入

- Git 仓库专用优化。
- 模糊重命名识别（移动后又修改的大文件自动匹配）。
- 符号链接、硬链接、ACL、文件流等高级文件系统特性。
- 原地覆盖式还原；默认还原到新的输出目录。

## 4. 总体架构

系统拆分为 6 个层次：

1. 输入标准化层  
   把目录、`zip`、`tar` 统一转成临时工作目录。

2. 快照扫描层  
   递归扫描目录，生成标准化文件清单和目录清单，并计算校验信息。

3. 匹配与规划层  
   对比旧快照和新快照，输出新增、删除、修改、重命名结果，并为修改文件选择最优存储策略。

4. 补丁打包层  
   生成 `manifest.json`、负载文件、日志和统计信息，最终打成一个自定义扩展名的压缩包。

5. 补丁应用层  
   验证基线、复制工作目录、按顺序执行操作、输出最终目录、做完整校验。

6. 表现层  
   CLI 用于脚本化调用；PySide6 UI 用于桌面操作、日志查看和结果导出。

## 5. 推荐目录结构

```text
src/diff_restore/
  __init__.py
  app.py
  cli.py
  config.py
  logging_utils.py
  core/
    models.py
    hashing.py
    ignore_rules.py
    archive_io.py
    scanner.py
    matcher.py
    planner.py
    manifest_io.py
    package_writer.py
    package_reader.py
    applier.py
    validator.py
    delta/
      __init__.py
      base.py
      full_copy.py
      bsdiff_engine.py
  services/
    generate_service.py
    apply_service.py
  ui/
    main_window.py
    generate_widget.py
    apply_widget.py
tests/
  unit/
  integration/
  fixtures/
plans/
```

## 6. 数据模型

### 6.1 快照条目

每个文件条目至少包含：

- `relative_path`
- `entry_type`：`file` / `dir`
- `size`
- `mtime_ns`
- `sha256`
- `quick_fingerprint`：用于加速比较，可选

目录条目用于支持空目录和树校验。

### 6.2 补丁操作

V1 操作集合：

- `add_file`
- `delete_file`
- `modify_file`
- `rename_file`
- `add_dir`
- `delete_dir`

其中：

- `modify_file` 的内容模式为 `full_copy` 或 `binary_delta`
- `rename_file` 仅在“旧文件与新文件内容完全一致”时使用
- “移动且修改”的文件在 V1 中按 `delete_file + add_file/modify_file` 处理

### 6.3 Manifest 结构

```json
{
  "schema_version": "1.0",
  "package_id": "uuid",
  "created_at": "2026-03-11T12:00:00Z",
  "tool_version": "0.1.0",
  "base_snapshot": {
    "file_count": 1200,
    "dir_count": 95,
    "tree_hash": "sha256:..."
  },
  "target_snapshot": {
    "file_count": 1215,
    "dir_count": 96,
    "tree_hash": "sha256:..."
  },
  "options": {
    "ignore_patterns": [".git/", "__pycache__/"],
    "delta_engine": "bsdiff4",
    "min_delta_file_size": 65536
  },
  "operations": [
    {
      "op_id": "op-0001",
      "op_type": "modify_file",
      "path": "src/main.py",
      "source_path": "src/main.py",
      "content_mode": "binary_delta",
      "payload_path": "payload/delta/op-0001.patch",
      "old_sha256": "sha256:...",
      "new_sha256": "sha256:...",
      "old_size": 105001,
      "new_size": 105900
    }
  ],
  "stats": {
    "added_files": 5,
    "deleted_files": 2,
    "modified_files": 14,
    "renamed_files": 1,
    "package_size": 2345678
  }
}
```

## 7. 差分生成流程

### 7.1 输入标准化

- 如果输入是目录，直接作为工作目录。
- 如果输入是 `zip` 或 `tar`，先解包到临时目录。
- 所有输入路径统一转成相对路径并使用 `/` 存储。
- 拒绝绝对路径、`..`、软链接逃逸等危险路径。

### 7.2 快照扫描

- 按用户配置的忽略规则扫描目录。
- 先记录文件大小、mtime，再计算 `sha256`。
- 生成稳定排序的快照清单。
- 基于清单计算目录树哈希 `tree_hash`。

`tree_hash` 计算方式：

- 对条目按相对路径排序。
- 拼接 `entry_type + relative_path + size + sha256`。
- 对最终字节流做 `sha256`。

### 7.3 文件匹配

匹配顺序：

1. 旧路径和新路径相同且 `sha256` 相同：`unchanged`
2. 旧路径和新路径相同但 `sha256` 不同：`modify_file`
3. 在未匹配集合中，`sha256` 相同但路径不同：`rename_file`
4. 新集合剩余：`add_file`
5. 旧集合剩余：`delete_file`

V1 不做模糊重命名；这样规则清晰、错误率低、实现可控。

### 7.4 修改文件策略选择

对每个 `modify_file`：

1. 计算“直接存新文件”的负载大小。
2. 如果文件大于阈值且 delta 引擎可用，则生成临时 delta。
3. 比较 `delta_size` 和 `full_copy_size`。
4. 谁更小就选谁；如果差距不明显，优先 `full_copy`，降低还原复杂度。

推荐默认策略：

- 小于 `64 KB`：直接存新文件
- 大于等于 `64 KB`：尝试 `binary_delta`
- 如果 `delta_size >= full_copy_size * 0.95`：退回 `full_copy`

### 7.5 文件级 delta 引擎

V1 推荐使用 `bsdiff4`：

- Python 集成简单
- 可直接生成和应用二进制 patch
- 适合做“旧文件 -> 新文件”的离线补丁

同时保留 `DeltaEngine` 抽象，后续可替换为 `librsync` 或其他实现。

## 8. 补丁包格式

补丁包使用自定义扩展名 `.dfpkg`，底层使用 ZIP 容器。

包内结构：

```text
manifest.json
payload/
  full/
    op-0003.bin
    op-0007.bin
  delta/
    op-0001.patch
logs/
  generate.log
reports/
  summary.json
```

选择 ZIP 作为容器的原因：

- Python 标准库可直接读写
- 对文本文件和多数代码文件有额外压缩收益
- 分发简单，便于桌面端直接操作

## 9. 还原流程

### 9.1 基线校验

还原前必须重新扫描外网基线目录，并验证：

- `tree_hash` 与 `manifest.base_snapshot.tree_hash` 一致
- 所有将被引用的旧文件存在且哈希匹配

默认使用严格模式；基线不一致直接阻断还原。

### 9.2 安全应用

还原默认输出到“新目录”：

1. 准备输出临时目录
2. 把基线目录复制到输出临时目录
3. 应用 `rename_file`
4. 应用 `delete_file`
5. 创建新目录
6. 应用 `add_file`
7. 应用 `modify_file`
8. 清理空目录
9. 做最终目录校验
10. 校验通过后，将临时目录提升为正式输出目录

不在原目录直接改写，避免失败时污染基线。

### 9.3 输出格式

- 默认输出目录
- 可选再打包为 `zip` 或 `tar`

也就是说，压缩包支持位于输入输出层，而不是核心差分层。

## 10. UI 设计

### 10.1 生成补丁页

- 选择旧版本输入
- 选择新版本输入
- 配置忽略规则
- 配置最小 delta 阈值
- 配置输出 `.dfpkg`
- 预览统计结果
- 开始生成并查看日志

### 10.2 应用补丁页

- 选择基线输入
- 选择 `.dfpkg`
- 选择输出目录或输出压缩包
- 执行基线校验
- 开始还原并查看日志

### 10.3 日志与报告

- 展示文件总数、变更总数、补丁包大小
- 展示失败文件、回退策略、最终校验结果
- 支持导出文本日志

## 11. 异常处理与安全要求

- 拒绝路径穿越和非法归档条目
- 捕获单文件 delta 失败并自动回退到 `full_copy`
- 检测补丁包损坏、缺少 payload、manifest 版本不兼容
- 临时目录在任务结束后清理
- 关键阶段写结构化日志

## 12. 测试策略

### 12.1 单元测试

- 快照扫描
- 树哈希计算
- 匹配与重命名识别
- 策略选择
- ZIP/TAR 标准化
- Manifest 读写
- 基线校验

### 12.2 集成测试

- 纯代码目录：新增/删除/修改/重命名
- 包含二进制文件：`pdf`、`zip`、图片
- 目录输入生成补丁，目录输入应用补丁
- 压缩包输入生成补丁，目录输出还原
- 基线不一致阻断还原

### 12.3 人工验证

- 在 Windows 上用 PySide6 UI 走完整流程
- 验证大目录、多层目录、中文路径
- 验证日志与错误提示是否可理解

## 13. 风险与后续演进

### 13.1 当前已知风险

- 已压缩文件（如 `zip`、部分 `pdf`）做 binary delta 时收益可能不稳定
- 大文件生成 delta 可能耗时较高
- 仅做“完全一致重命名识别”时，移动且修改的文件无法复用旧路径

### 13.2 后续可选增强

- 模糊重命名识别
- 并行哈希和并行打包
- `librsync` 适配器
- 增量历史链管理
- 原地还原模式
