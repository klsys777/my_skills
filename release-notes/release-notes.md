---
name: release-notes
description: 检查 DEVICE_SW_VERSION 是否更新，并在更新时简要说明上一次更新到这一次的改动。Use when the user invokes this skill, asks about DEVICE_SW_VERSION, 软件版本, 版本号, 版本更新, or 版本说明.
disable-model-invocation: true
---

# 检查 DEVICE_SW_VERSION

调用时检查 DEVICE_SW_VERSION 是否更新；如果更新，用软件版本发布公告的口径说明上一次更新到这一次的改动。

版本号简单说明"1.2.3"：1是大版本改动，2是新功能增加或是中幅度优化和重构，3时小幅度优化和重构。

## 位置

- 项目名称：仓库根目录 `README.md` 的一级标题；没有则用仓库目录名
- 版本宏：`User/ethercat/ecat_def.h` 中的 `DEVICE_SW_VERSION`、`DEVICE_SW_VERSION_LEN`
- CoE 对象：`0x100A`（`User/ethercat/coeappl.c`）

## 步骤

1. 读取工作区 `DEVICE_SW_VERSION` 与 `DEVICE_SW_VERSION_LEN`。`DEVICE_SW_VERSION_LEN` 必须等于版本字符串长度（不含 `\0`），例如 `"1.2.3"` 对应 `0x5`。
2. 用 git 找出上一次版本：
   - 若工作区版本与 `HEAD` 不同：上一次版本 = `HEAD` 中的 `DEVICE_SW_VERSION`。改动范围 = 该版本对应提交之后到当前工作区（含未提交改动）。
   - 若工作区版本与 `HEAD` 相同：在 `User/ethercat/ecat_def.h` 的历史中找到当前版本首次出现的提交，上一次版本 = 该提交之前的版本。改动范围 = 上一次版本对应提交之后，到当前版本首次出现的提交（含该提交）。
3. 比较当前版本与上一次版本：
   - 相同：报告未更新，写明当前版本即可。
   - 不同：视为已更新。以该范围内的 `git diff` 为准，提交信息仅作参考，提炼功能层面的变化。

PowerShell 可用：

```powershell
git show HEAD:User/ethercat/ecat_def.h | Select-String "DEVICE_SW_VERSION"
git log -p -- User/ethercat/ecat_def.h
```

## 输出

默认简体中文。按发布公告写，只给读者看版本与功能变化：

未更新：

```
<项目名称>

当前版本：
未更新
```

已更新：

```
<项目名称>

软件版本 *.*.* 已发布（上一次版本：*.*.*）

*.*.* → *.*.* 改动
- 内容
```

按产品更新日志的风格撰写，只列功能变化，不展开说明。

- 先按产品功能合并改动，同一功能只写一条，原则上不超过 35 个字。
- 用产品用语写清升级后有什么不同，不写底层术语、实现细节或操作步骤。
- 忽略纯内部改动和未发生变化的内容，不推断未经证实的效果。

`DEVICE_SW_VERSION_LEN` 仅在与字符串长度不符时指出应改的长度。

不要为了说明版本去改代码或提交，除非用户另外要求。
