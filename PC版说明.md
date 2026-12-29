# iDeskTodo PC 版（Windows x64）

## 当前版本

| 项 | 值 |
|---|---|
| 版本 | **1.4.2** |
| 文件名 | `iDeskTodo-Windows-x64.zip` |
| 字节数 | 26,242,268（约 25.0 MB，150 个文件，解压约 75.1 MB） |
| SHA256 | `6F7D3077AEA563C58213674EF9D8ED8CE557E3B40274BF4B7AB3EAEC70B3E399` |
| jar 大小 | 456,675 字节（197 个 class + 2 个应用图标资源） |
| 运行环境 | Windows 10 / 11 x64，免安装（自带精简 JRE 21） |
| 数据目录 | `%APPDATA%\MarvisTodoMemo`（`todos.json` / `notes.json` / `settings.json` / `app.log`） |

## 安装与升级

1. 解压 `iDeskTodo-Windows-x64.zip`，得到 `iDeskTodo` 目录。
2. 双击根目录 `iDeskTodo.exe` 启动；需要快捷方式可运行 `创建快捷方式.cmd`。
3. **升级**：退出 iDeskTodo 后，用新包内容覆盖旧目录即可；`%APPDATA%\MarvisTodoMemo` 不必清理，数据自动沿用。

## 1.4.2 更新日志（W3：图形框架依赖剥离 + 平台层 JSON 收口）

- **数据层 / 平台层零 GUI 框架依赖**：`memo.data.*` 与 `memo.platform.*` 下不再出现任何 `java.awt` / `javax.swing` 引用；唯一保留项是组合根 `memo.bootstrap.Main` 的 `java.awt.EventQueue`（启动投递，属架构白名单永久豁免）。门禁口径 `gui_leaks = 0`。
- **界面线程调度改为端口注入**：新增领域端口 `memo.domain.port.UiDispatcher`，Swing 实现 `memo.ui.adapter.EdtDispatcher` 收敛全部 EDT 判断与投递逻辑；`WebServer`、`SingleInstance` 改为持有端口实例，不再直接调用 `SwingUtilities`。HTTP 线程回调界面、二次启动唤醒界面的时序与 1.4.1 一致。
- **落盘调度改为端口注入**：新增 `memo.domain.port.WriteScheduler`，平台实现 `memo.platform.concurrent.BackgroundWriteScheduler`（单守护线程、同 key 合并、异 key 串行）。`TodoStore` / `NoteStore` 由组合根注入后台调度器，同文件连续编辑合并写盘，退出前统一 flush，最后一次编辑不丢。
- **平台层 JSON 自持**：新增 `memo.platform.json.WebJson`（含 `Num implements RawNumber`、`JsonEx`），`WebServer` 不再依赖 `memo.data.json.Json`，D-7 跨层逆向边清零；请求解析、数值归一化、错误体输出与 1.4.1 语义一致。
- **接口契约零变化**：`/api/health`、`/api/pair`、`/api/todos`、`/api/workbench/manifest`、`/api/workbench/ping` 的路径、鉴权、返回结构与错误码（401 / 400 / 404 / 429 / 204）不变；`/api/health` 与 `manifest` 的版本字段升至 `1.4.2`。
- **行为等价验收**：200 次连续编辑压测（异步与同步落盘逐字节一致、合并比 297/300）、三条退出保存路径、20 并发 `/api/todos`（界面线程最大并发 1）、配对与设备注册、二次启动唤醒、冒烟 14 项，全部通过（汇总 pass=48 / fail=0）。
- **门禁**：`layering-check.ps1 -Stage W3 -Strict` PASS（`rules=1.3.0-W3 classes=84 packages=21 inversions=0 cross=0 cycles=0 domain_leaks=0 json_calls=0 gui_leaks=0`）；`javac -Xlint:all` 全量 84 源零 error，告警仅 1 条既有 `RoundedPanel.java:39 [this-escape]`。
- 界面、交互、导出排版与 1.4.1 保持一致；数据文件写入格式未变。

## 校验

```powershell
Get-FileHash .\iDeskTodo-Windows-x64.zip -Algorithm SHA256
# 期望：6F7D3077AEA563C58213674EF9D8ED8CE557E3B40274BF4B7AB3EAEC70B3E399
```

## 说明

- 本版为内部架构治理版本，不含可见功能变化，重点是清除 GUI 框架向数据层 / 平台层的泄漏，为 W4 拆分上帝类做准备。
- 数据回滚安全：因写入格式未变，若换回 1.4.1 / 1.4.0 / 1.3.4 亦可正常读取本版写出的数据文件。
- 本地已用本包替换至 1.4.2 并通过校验：安装目录与发布包 150 个文件逐字节一致，`todos.json` / `notes.json` / `settings.json` 三份用户数据未变。线上 GitHub Release v1.4.2 待本批次发布。
