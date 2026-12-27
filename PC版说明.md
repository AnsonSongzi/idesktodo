# iDeskTodo PC 版（Windows x64）

## 当前版本

| 项 | 值 |
|---|---|
| 版本 | **1.4.0** |
| 文件名 | `iDeskTodo-Windows-x64.zip` |
| 字节数 | 26,321,760 |
| SHA256 | `A19841D46D4E7FF90ED4F062B2645CB8056E6D613E301F6C5229470AF24D5592` |
| 运行环境 | Windows 10 / 11 x64，免安装（自带精简 JRE 21） |
| 数据目录 | `%APPDATA%\MarvisTodoMemo`（`todos.json` / `notes.json` / `settings.json` / `app.log`） |

## 安装与升级

1. 解压 `iDeskTodo-Windows-x64.zip`，得到 `iDeskTodo` 目录。
2. 双击根目录 `iDeskTodo.exe` 启动；需要快捷方式可运行 `创建快捷方式.cmd`。
3. **升级**：退出 iDeskTodo 后，用新包内容覆盖旧目录即可；`%APPDATA%\MarvisTodoMemo` 不必清理，数据自动沿用。

## 1.4.0 更新日志

- 领域层（`memo.domain.model`）不再依赖序列化实现（`memo.data.json`），改由 `memo.domain.port.FieldCodec` / `RawRecord` 端口承接，`memo.data.json.JsonFieldCodec` 为唯一实现，由 `memo.bootstrap.Main` 组合根注入。
- 解散包级循环依赖 `memo.data.json` ⇄ `memo.domain.model`；领域层对 `memo.data.*` 的 import 归零。
- **写入格式零变更**：三类数据文件往返后与原文件逐字节一致，未知扩展字段原样保留，旧版本可直接读取本版写出的文件。
- `/api/health`、`/api/workbench/manifest` 的版本字段升至 `1.4.0`，接口路径、鉴权方式、返回结构不变。
- 界面、交互、导出排版与 1.3.4 保持一致。

## 校验

```powershell
Get-FileHash .\iDeskTodo-Windows-x64.zip -Algorithm SHA256
# 期望：A19841D46D4E7FF90ED4F062B2645CB8056E6D613E301F6C5229470AF24D5592
```

## 说明

- 本版为内部架构治理版本，不含可见功能变化，重点是消除领域层与存储实现的耦合，为后续 W2~W4 的重构打基础。
- 数据回滚安全：因写入格式未变，若换回 1.3.4 亦可正常读取本版写出的数据文件。
