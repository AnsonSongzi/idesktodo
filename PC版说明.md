# iDeskTodo PC 版（Windows x64）

## 当前版本

| 项 | 值 |
|---|---|
| 版本 | **1.4.1** |
| 文件名 | `iDeskTodo-Windows-x64.zip` |
| 字节数 | 26,337,205 |
| SHA256 | `543729E23EC08C2D25AECBEFD8A931635E8AF5F99FEA717683C24B5536D03168` |
| 运行环境 | Windows 10 / 11 x64，免安装（自带精简 JRE 21） |
| 数据目录 | `%APPDATA%\MarvisTodoMemo`（`todos.json` / `notes.json` / `settings.json` / `app.log`） |

## 安装与升级

1. 解压 `iDeskTodo-Windows-x64.zip`，得到 `iDeskTodo` 目录。
2. 双击根目录 `iDeskTodo.exe` 启动；需要快捷方式可运行 `创建快捷方式.cmd`。
3. **升级**：退出 iDeskTodo 后，用新包内容覆盖旧目录即可；`%APPDATA%\MarvisTodoMemo` 不必清理，数据自动沿用。

## 1.4.1 更新日志（W2：应用服务层落地与跨层直达收敛）

- 新增应用服务层 `memo.app`：`AppServices` 作为组合根装配，`TodoService` / `NoteService` / `SettingsService` / `ExportService` / `MergeService` / `WebService` 承接界面调用，`Main` 不再直接持有数据实现。
- 新增跨层端口包 `memo.domain.spi`（`TodoRepository` / `NoteRepository` / `SettingsRepository` / `ExportPort` / `ExportResult` / `FilePathDefaults` / `LogSink`）与 `memo.domain.log.Logs`，界面层不再直接依赖 `memo.data.*`、`memo.platform.*`。
- 界面到数据层、界面到平台层的直接依赖边均归零（`ui→data` = 0、`ui→platform` = 0），包级循环依赖 = 0。
- 界面侧旧调用路径已统一收敛到 `memo.app`；`WebServer.Bridge` 等对外接口签名保持不变，实现迁至 `WorkbenchBridgeAdapter`，旧实现路径可回退。
- **行为与写入格式零变更**：`/api/health`、`/api/workbench/manifest` 的版本字段升至 `1.4.1`，接口路径、鉴权方式、返回结构不变；xlsx 导出、退出落盘、待办合并语义与 1.4.0 逐项等价。
- 界面、交互、导出排版与 1.4.0 保持一致。

## 校验

```powershell
Get-FileHash .\iDeskTodo-Windows-x64.zip -Algorithm SHA256
# 期望：543729E23EC08C2D25AECBEFD8A931635E8AF5F99FEA717683C24B5536D03168
```

## 说明

- 本版为内部架构治理版本，不含可见功能变化，重点是让界面层通过应用服务层访问能力，为后续 W3~W4 重构打基础。
- 数据回滚安全：因写入格式未变，若换回 1.4.0 / 1.3.4 亦可正常读取本版写出的数据文件。
- 本地已替换至 1.4.1 并完成启动冒烟；线上 GitHub 仓库与本页 Release v1.4.1 同步分发。
- 本版同时修复打包遗漏：jar 内补齐 `memo/res` 两个应用图标资源（1.4.1 首版内测包曾缺失）。
