# STM32Cube_FW_G4 — STM32CubeMX 离线固件包（From Local 可用）

STM32G4 系列（含 STM32G431）的 STM32CubeMX 离线固件包，**官方原版**，MD5 与 CubeMX 内置更新索引一致，可直接用于
`Help → Manage embedded software packages → From Local...` 安装。

## 下载

到 [Releases](../../releases) 页面下载（单个文件 >100MB，因此放在 Release 附件而不是仓库里）：

| 文件 | 说明 | MD5 |
|---|---|---|
| `stm32cube_fw_g4_v160.zip` | 基础包 STM32Cube_FW_G4 V1.6.0（HAL/LL + CMSIS + 示例） | `705d954a97fbe058b40b5ef87ac34050` |
| `stm32cube_fw_g4_v163.zip` | 补丁包，把 V1.6.0 升级到 V1.6.3 | `e448f6500f4edef1b848ecdaa55dd538` |

## 安装步骤（必须按顺序）

1. 打开 STM32CubeMX → `Help → Manage embedded software packages`
2. 点 `From Local...` → 选 **`stm32cube_fw_g4_v160.zip`** → 接受许可 → 等待解压
3. 再点 `From Local...` → 选 **`stm32cube_fw_g4_v163.zip`** → 接受许可
4. 完成后 Repository 下出现 `STM32Cube_FW_G4_V1.6.3`，在 `STMicroelectronics → STM32G4` 中可见已安装

> 注意：`v163` 是补丁包，**不能单独安装**，必须先装 `v160` 基础包。

## 为什么自制的 zip 不行

CubeMX 的 `From Local...` 会先算 zip 的 MD5，再与内置索引 `STM32UpdaterDefinitions.xml` 中的
`ReleaseMD5` / `PatchMD5` 比对；MD5 对不上就转去按 CMSIS-Pack 解析，找不到 `.pdsc` 就报
`This file is either corrupted or not a recognized package`。因此只有 ST 官方原包能通过校验。

## 来源

ST 官方下载中心：
- https://sw-center.st.com/packs/resource/firmware/stm32cube_fw_g4_v160.zip
- https://sw-center.st.com/packs/resource/firmware/stm32cube_fw_g4_v163.zip
