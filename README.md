---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: c3042b1d662a8e1bfabd471a5aaee73f_304876d0fd2611f1b7a2525400f8a581
    ReservedCode1: BDlgVXjxon0bg8ZAz0bmV+zjqcVTy+11WlSrxa1DyKXShJxK/aa6/t9O7YEgTZKAM1oR899X3to9RfHWzIxw7xuig2bZxp9HrHhjJev6LSS/v0RHVuYWCUslGU3rCjF1rVpcuhwUFcKXD1F6Ta98Dsi+VtwPzhpBtrUNTMbgjPizRLnnaAryY0RI1ko=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: c3042b1d662a8e1bfabd471a5aaee73f_304876d0fd2611f1b7a2525400f8a581
    ReservedCode2: BDlgVXjxon0bg8ZAz0bmV+zjqcVTy+11WlSrxa1DyKXShJxK/aa6/t9O7YEgTZKAM1oR899X3to9RfHWzIxw7xuig2bZxp9HrHhjJev6LSS/v0RHVuYWCUslGU3rCjF1rVpcuhwUFcKXD1F6Ta98Dsi+VtwPzhpBtrUNTMbgjPizRLnnaAryY0RI1ko=
---



# iDeskTodo

本地优先的待办清单：Windows 桌面端 + Android 原生端 + 纯静态 Web 版，数据默认只存在自己设备上。

- 官网：<https://ansonsongzi.github.io/idesktodo/>
- 仓库：<https://github.com/AnsonSongzi/idesktodo>
- 许可：[MIT](LICENSE)（Copyright © 2026 iDeskTodo）

本仓库同时承载三件事：官网首页、Web 版待办应用、以及桌面端 / 安卓端的下载入口（Release 资产）。

---

## 三端介绍

### 1. Windows 桌面端

Java 21 + Swing 自绘窗口，无 WebView、无第三方 jar。深色毛玻璃风格界面，红黄绿三圆点标题栏，数据目录固定为 `%APPDATA%\MarvisTodoMemo`。

Release 包用 jpackage 打成自包含 app-image（`iDeskTodo.exe` + 内置精简运行时，仅 `java.base`、`java.datatransfer`、`java.xml`、`java.prefs`、`java.desktop`、`java.logging`、`jdk.httpserver` 七个模块），双击即用，**无需另装 Java**。

> v1.4.2 为架构治理版本（界面、交互与接口不变）：图形框架向底层泄漏已全部剥离——`memo.data.*` 与 `memo.platform.*` 下不再出现任何 `java.awt` / `javax.swing` 引用（改造前 3 处），仅保留组合根 `memo.bootstrap.Main` 的 `java.awt.EventQueue` 启动投递，登记为架构白名单（D-12）永久豁免，门禁口径 `gui_leaks = 0`。界面线程调度与落盘调度改为端口注入：新增 `memo.domain.port.UiDispatcher`（`isUiThread` / `post` / `callAndWait`）与 `memo.domain.port.WriteScheduler`（`submit` / `drain` / `shutdown`），Swing 实现收敛到 `memo.ui.adapter.EdtDispatcher`（唯一持有 `SwingUtilities` 的类），平台实现 `memo.platform.concurrent.BackgroundWriteScheduler`（单守护线程、同 key 合并、异 key 保序串行），`WebServer` / `SingleInstance` / `TodoStore` / `NoteStore` 全部由组合根注入端口实例。**D-7 跨层收口**：新增 `memo.platform.json.WebJson`（含 `Num implements RawNumber`、`JsonEx`），`WebServer` 不再 import `memo.data.json.Json`（原 26 处引用、30 处调用全部替换），`platform → data` 逆向边由 1 条降为 0。行为与写入格式零变更：200 次连续编辑压测（异步与同步落盘逐字节一致、合并比 297/300、最后一次编辑不丢）、三条退出保存路径、20 并发 `/api/todos`（界面线程最大并发 1）、配对与设备注册、二次启动唤醒、冒烟 14 项，合计 `pass=48 / fail=0`；`/api/health`、`/api/pair`、`/api/todos`、`/api/workbench/manifest`、`/api/workbench/ping` 的路径、鉴权、返回结构与错误码（401 / 400 / 404 / 429 / 204）不变，仅版本字段升至 1.4.2；回滚到 1.4.1 / 1.4.0 / 1.3.4 仍可正常读取本版写出的数据。门禁 `layering-check -Stage W3 -Strict` PASS（`rules=1.3.0-W3`，84 类 / 21 包 / 20,059 行，逆向边 0、非法跨层 0、包级 SCC 0、领域层泄漏 0、`Json` 直调违例 0、GUI 泄漏 0）；`javac -Xlint:all` 全量 84 源编译 0 error（仅 1 条改造前既有告警，无新增）。桌面端版本号与 `/api/health` 的 `version` 同步升到 1.4.2；Windows 包 150 个文件、解压约 75.1 MiB。APK 本次未改动（仍 v1.2.0 / versionCode 3）。

> v1.4.1 为架构治理版本（界面、交互与接口不变）：新增应用服务层 `memo.app`（`AppServices` / `TodoService` / `NoteService` / `SettingsService` / `ExportService` / `MergeService` / `WebService` / `WorkbenchBridgeAdapter` / `PathDefaults` 等 12 类）与端口包 `memo.domain.spi`（`TodoRepository` / `NoteRepository` / `SettingsRepository` / `ExportPort` / `ExportResult` / `FilePathDefaults` / `LogSink`）、`memo.domain.log`，界面层不再直接 import `memo.data.*` 与 `memo.platform.*`：界面到数据层、界面到平台层的直达依赖边由 18 条降为 1 条（仅剩白名单 `platform → data` 的 `WebServer → Json`，留待 W3），逆向边 0、包级 SCC 0、domain 泄漏 0、`Json` 调用违例 0，`layering-check -Stage W2 -Strict` 通过。行为与写入格式零变更：HTTP / Bridge 17 项对照一致（差异仅版本号、配对 token、时间戳、新建 id），xlsx 全量与范围导出 9 个 zip 条目逐字节一致，退出落盘与合并语义一致，未知扩展字段与 `1.5000` 数字字面量、超长整数、嵌套结构原样保真，1.4.0 可读本版写出文件；EDT 内 HTTP 20/20、导出 216 ms、最大滞后 2 ms，`javac -Xlint:all` 0 error（仅 1 条既有告警）。桌面端版本号与 `/api/health` 的 `version` 同步升到 1.4.1；另修复打包遗漏（jar 内补齐 `memo/res` 两个图标资源）。APK 本次未改动（仍 v1.2.0 / versionCode 3）。

> v1.4.0 为架构治理版本（界面、交互与接口不变）：领域层 `memo.domain.model` 不再直接调用序列化工具实现，改由领域端口契约 `memo.domain.port.FieldCodec` / `RawRecord` 承接，`memo.data.json.JsonFieldCodec` 为唯一实现、由组合根 `memo.bootstrap.Main` 注入；`domain` 包对 `memo.data.*` 的 import 由 3 处降为 0，包级循环 `memo.data.json` 与 `memo.domain.model` 解散（包级 SCC 1→0、逆向依赖边 3→0）。写入格式零变更：三份真实数据文件（只读副本）往返后逐字节一致，未知扩展字段与数字字面量（`1.50`、`9007199254740993`、`-0.0`）原样保真，1.3.4 可直接读取本版写出的文件。接口回归：`/api/todos` 响应 9,538 字节与改造前完全一致，`/api/health`、`/api/workbench/manifest` 仅版本字段差异；xlsx 全量与范围导出 9 个条目内容一致（整文件差异仅 ZIP 时间戳）。门禁固化：`layering-rules` 新增「domain 禁止 import memo.data」「包级 SCC 判定」「D-12 白名单」「Json 调用违例清单」，`layering-check -Stage W1 -Strict` 通过（违例全 0）并作为发版前置检查；`javac -Xlint:all` 全量编译 0 error（仅 1 条既有告警）。桌面端版本号与 `/api/health` 的 `version` 同步升到 1.4.0，启动主类随分包布局调整为 `memo.bootstrap.Main`（jar manifest、`iDeskTodo.cfg` 的 `app.mainclass`、`.jpackage.xml` 同步更新）；Windows 包 150 个文件、解压约 75.1 MiB。APK 本次未改动（仍 v1.2.0 / versionCode 3）。

> v1.3.4 修复「导出 Excel 的『计划』页排版错乱」：①D 列「紧急程度」文字垂直不居中、看着像沉底——根因是正文左对齐样式用的是 `vertical="top"`，整行文字贴顶，而「紧急程度」按垂直居中排，同一行出现明显高低落差；本版把表头与全部正文样式的 `vertical` 统一为 `center`，并给表头补上 `wrapText="1"`。②备注（J 列）内容过宽、向右溢出压到 K / L 列——根因是列宽完全由 `XlsxExport` 里写死的数组决定（计划页 J 列只有 30 字符宽），换行文本排不下时行高不增长、文字越出列边界，相邻列恰好为空，看起来就是压列；本版删除硬编码列宽，改按内容自适应计算（中文等全角字符按 2 倍宽度计、每列加 2 个字符内边距，最短 8、最长 40），行高按每格实际显示行数动态给（基准 18、每多一行 +15、上限 180），长备注在列内换行不再越界。③表尾「合计」「导出范围」两行改为横向合并占满 10 列并排除在列宽自适应之外，避免跨行长文本把「序号」列撑到 40 宽。首行冻结、表头加粗带底色、原有配色与边框保持不变，两张表名称与字段顺序数量不变，`todos.json` 一字未改。实测（隔离数据目录 + 21 条真实待办）：openpyxl 校验全部数据单元格 `vertical=center`、表头 `center/center/wrap=True`、长文本列 wrap 且列宽落在 8~40；LibreOffice 渲染「计划」页逐格核对无越界。桌面端版本号与 `/api/health` 的 `version` 同步升到 1.3.4，`javac -Xlint:all` 零错误零告警（49 个源文件），APK 本次未改动（仍 v1.2.0 / versionCode 3）。

> v1.3.3 修复「顶部灵动岛不显示」：根因是灵动岛开关（`settings.json` 的 `island_enabled`）被关闭后没有可见的恢复入口——收起态胶囊的「×」热区与展开箭头仅隔 2px，鼠标移入又自动展开，点箭头极易误关；旧版设置面板也没有灵动岛开关，只能靠托盘右键菜单。本版收起态不再绘制/响应「×」（只允许展开态关闭），关闭键与箭头间距 2px→10px，设置面板新增「顶部灵动岛」开关（与托盘菜单共用 `applyIslandEnabled()`）；并对旧版误关配置做一次性自愈（`island_enabled=false` 且从无 `island_close_recover` 键时恢复为开启并写 `island_close_recover=true`，只改 `settings.json`，`todos.json` 不动），此后用户主动关闭不再自动打开。实测启动 / 最小化 / 任务栏还原 / 关到托盘 / 托盘唤起五态，灵动岛窗口均 `Visible=True`、`TOPMOST=True`、199×34 @(151,1)。桌面端版本号与 `/api/health` 的 `version` 同步升到 1.3.3，APK 本次未改动（仍 v1.2.0 / versionCode 3）。

> v1.3.2 修复最小化不可用问题：点标题栏黄色最小化按钮后窗口真正收起到任务栏（`Frame.state=ICONIFIED`，任务栏出现 iDeskTodo 图标），点任务栏图标即可还原到最小化前的位置与尺寸；移除了此前用隐藏窗口冒充最小化的做法，主窗口保持普通窗口类型，不使用 UTILITY / `WS_EX_TOOLWINDOW`，毛玻璃与透明外观不变。桌面端版本号与 `/api/health` 的 `version` 同步升到 1.3.2，APK 本次未改动（仍 v1.2.0 / versionCode 3）。

主要功能：

- 列表视图：卡片式清单，顶部显示未完成 / 逾期 / 全部三枚统计胶囊
- 甘特图视图：按计划开始到截止日期绘制横条，按天刻度、今天位置有竖线、逾期用警示色，缺日期的事项归入「未排期」
- 四档紧急程度：紧急 / 高 / 中 / 低（存储键 `urgent` / `high` / `normal` / `low`）
- 筛选（全部 / 未完成 / 已完成）、排序（到期 ↑ / 到期 ↓ / 紧急度）、关键词
- 收成屏幕左下角悬浮条：始终置顶、显示未完成数量、不压任务栏，点一下回原位置
- 顶部灵动岛：屏幕顶部独立置顶胶囊（199×34），显示「N 项待办 · M 逾期」，鼠标移入自动展开，可勾选、打开主窗、完成全部；最小化 / 关到托盘后仍显示。开关在「设置 → 顶部灵动岛」与托盘右键菜单（v1.3.3 起收起态不响应「×」，避免误关）
- 托盘常驻、单实例（重复启动前置已有窗口）
- 五种显示设置：界面缩放 70%~150%、窗口不透明度 30%~100%、字号 12~20、文字颜色、滚轮平滑滚动
- 导出 Excel（xlsx）
- 数据保存「临时文件 + 原子替换」，文件损坏先备份再重建，无改动不落盘

运行要求：Windows 10 / 11（64 位）。解压后双击 `iDeskTodo\iDeskTodo.exe`，无需安装 Java。

桌面端内置 Web 联动服务（JDK `com.sun.net.httpserver`，默认仅监听 `127.0.0.1`）：

- 默认端口 `8787`，可在「设置 → Web 联动」里改端口、启停、复制地址、一键打开网页版
- 端口被占用时自动向后顺延（8788 / 8789 …）并写回设置，`app.log` 会记录一行提示
- 配置持久化在 `settings.json` 的 `web_enabled` / `web_port` 两个新键，旧键不受影响
- v1.1.0 新增「允许手机访问（同一 Wi-Fi）」开关（默认关闭）：关闭时仍只绑 `127.0.0.1`；开启后改绑 `0.0.0.0`，枚举本机 IPv4 并直接在设置面板显示手机应填的地址（如 `192.168.50.39:8788`），可一键复制；关掉开关立即停止对局域网暴露。状态写入 `settings.json` 新增键 `lan_access_enabled`，旧键全部保留
- 通过接口写入时，先按原有机制备份 `todos.json`（`todos.backup-YYYYMMDD_HHmmss.json`，最多保留 50 个），再走原子保存
- v1.3.0 新增配对码机制（`settings.json` 新键 `pair_code` / `paired_devices`）：
  - 首次启动随机生成 6 位数字配对码并持久化；设置面板「Web 联动」直接显示，提供「复制」与「重新生成」，重新生成后旧配对码与全部已配对设备立即失效
  - 新增匿名接口 `POST /api/pair`（请求体 `{"code":"6 位码","device":"设备名"}`），校验通过返回该设备 `token`；配对码错误返回 401 与剩余次数 `remaining`，连续错 5 次锁定 60 秒（429 + `retryAfter=60`），锁定期间即使配对码正确也拒绝
  - 已配对设备持久化设备名、token、配对时间，设置面板列出清单并支持单台「解除配对」，解除后该 token 立即失效
  - `GET` / `POST /api/todos` 必须携带 `X-Pair-Token` 或 `Authorization: Bearer`，缺失或失效返回 401（`needPair=true`）；`/api/health` 仍匿名可访问，只返回服务名、版本、条目数，不泄露待办内容
  - CORS 预检允许头新增 `X-Pair-Token`、`Authorization`；原有 `Access-Control-Allow-Origin: *`、`GET, POST, OPTIONS` 与其余逻辑保持不变

### 2. Android 原生端

纯 Java + Android 系统 API，未引入 AndroidX / Kotlin / 任何第三方库。包名 `com.memocross.native`（保持历史包名，可覆盖安装不丢数据），显示名 iDeskTodo。

- 主界面：「今日 N 条 · 完成 M」+ 本地/联机状态 + 待办卡片列表 + 底部添加条
- 条目字段：标题、负责人、截止日期、优先级、标签、备注、完成备注
- 标记完成 / 恢复、删除二次确认
- 本机 SQLite（`memocross.db`），默认完全离线
- 设置页可填服务器地址与配对码开启联机同步；服务器不可达时提示「变更已存本机，联网后自动回传」
- v1.1.0 新增「PC 直连同步」：同一 Wi-Fi 下直连电脑端内置 Web 服务，填地址（如 `192.168.50.39:8788`）后可测试连接（显示电脑端名称与条目数）、拉取、推送、双向同步，并显示上次同步时间与结果；字段与 PC 端一致（`contact↔assignee`、`note↔remark`、`done↔status`、`urgent/high/normal/low↔hi/mid/low`），冲突按 `updated_at` 后写覆盖，同步前自动备份本机数据库；原有联机同步保留不变
- v1.2.0 补齐配对并调整设置页顺序：「PC 直连同步」分区置顶，「联机同步」下移为「联机同步（旧版服务器模式）」。PC 直连分区含电脑地址、6 位配对码、设备名称（默认取设备名，可改）、测试连接、配对并同步、立即同步、连接状态、上次同步时间与结果、解除配对；先 `POST /api/pair` 用配对码换 token 并持久化到 SharedPreferences（键 `pc.token`），之后拉取/推送自动带 `Authorization: Bearer`。配对码错误、未开局域网访问、连不上、超时、401、非 200、JSON 异常均给中文提示，不崩溃、不破坏本机数据，同步前仍自动备份；解除配对只清本机 token，电脑端记录需在设置面板单独删除

系统要求：Android 7.0+（minSdk 24），targetSdk 34。

> 当前 Release 中的 APK 为 **debug 签名**构建（`iDeskTodo-debug.apk`，v1.2.0 / versionCode 3，214,880 字节，SHA256 `2A6D60DC14CCB301E1271A535B7F05EF5DCFAB22B827FD2B3C10839B5EABA562`），沿用原 debug 签名，可覆盖安装且不丢数据；适合自用与内部分发，未做应用商店签名。本版本仅完成编译与静态自检（`aapt2 dump badging` 校验 versionName 1.2.0 / versionCode 3），未做真机联调。

### 3. Web 版

单文件纯静态应用（`web/index.html`），零外部依赖、零 CDN、不需要后端即可使用。

- 默认离线：数据写 `localStorage`，支持增删改查、优先级、完成状态、筛选、排序、搜索、JSON 导入导出
- 可选联机：填写 PC 端服务地址（默认 `http://127.0.0.1:8787`），先用电脑端「设置 → Web 联动」里的 6 位配对码调 `POST /api/pair` 换 token，再带 token 调 `GET /api/todos`、`POST /api/todos` 交换数据
- v1.3.0 起连接面板新增 6 位配对码、设备名称、「配对」「解除配对」与配对状态；token 存 `localStorage`，拉取 / 推送自动附加 `X-Pair-Token`；未配对时提示先配对，不白屏、不清空本地数据，遇到 401 自动清除失效 token 并提示重新配对
- 支持手动「拉取 / 推送 / 双向同步」，以及自动轮询开关（10 / 30 / 60 秒）
- 连接失败只在顶部状态与日志里提示，不影响本地离线使用

---

## 目录结构

```
idesktodo-repo/
├─ index.html                 # 官网首页（Hero / 功能 / 界面预览 / 下载 / Web 入口 / 更新日志 / FAQ）
├─ web/
│  └─ index.html              # Web 版待办应用（单文件，内含 CSS 与 JS）
├─ assets/
│  ├─ logo-1024.png           # 品牌 logo 1024×1024
│  ├─ logo-512.png            # 512×512
│  ├─ logo-256.png            # 256×256
│  ├─ icon-192.png            # PWA 尺寸图标
│  ├─ apple-touch-icon.png    # 180×180
│  ├─ favicon-32.png          # 32×32
│  ├─ favicon-16.png          # 16×16
│  ├─ favicon.ico             # 多尺寸 ico
│  └─ screenshots/            # 桌面端真实界面截图（验收截图，未做合成）
│     ├─ desktop-list.png
│     ├─ desktop-gantt.png
│     ├─ desktop-priority.png
│     ├─ desktop-new-dialog.png
│     ├─ desktop-settings.png
│     └─ desktop-empty.png
├─ .nojekyll                  # 关闭 GitHub Pages 的 Jekyll 处理，避免以 _ 开头的路径被忽略
├─ LICENSE                    # MIT，版权年 2026
└─ README.md
```

站内链接全部为相对路径（如 `web/index.html`、`assets/logo-256.png`），因此部署在 `https://<user>.github.io/idesktodo/` 这样的子路径下也能正常打开。

---

## 本地运行

### 看官网

直接双击 `index.html`，或起一个静态服务器：

```powershell
# 仓库根目录执行
python -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/
```

### 用 Web 版

打开 <http://127.0.0.1:8000/web/index.html> 即可；不连 PC 端就是纯本地清单。

### Web 版对接 PC 端接口

Web 版按下面四个接口与 PC 端通信，PC 端服务默认监听 `http://127.0.0.1:8787`（v1.3.0 起 `/api/todos` 需要配对 token）：

| 方法 | 路径 | 说明 | 鉴权 | 期望返回 |
| --- | --- | --- | --- | --- |
| GET | `/api/health` | 健康检查 | 匿名 | JSON：`ok` / `name` / `version` / `count`，不含待办内容 |
| POST | `/api/pair` | 配对码换 token | 匿名 | 成功 200 `{ ok, token, device, server, version }`；码错 401 + `remaining`；连错 5 次 429 + `retryAfter` |
| GET | `/api/todos` | 拉取清单 | 需 token | `{ "items": [...] }`（兼容数组 / `todos` 键） |
| POST | `/api/todos` | 回写单条 / 批量 | 需 token | `{ ok, received, applied, skipped, count }` |

token 通过 `X-Pair-Token: <token>` 或 `Authorization: Bearer <token>` 传入；缺失或失效返回 401：

```json
{
  "ok": false,
  "error": "未配对或 token 已失效，请先在设置页用 6 位配对码完成配对",
  "needPair": true
}
```

配对示例：

```
POST /api/pair
{"code":"135790","device":"Android测试机"}

HTTP 200
{
  "ok": true,
  "token": "0715faecc765c7074d5c39f91edecdfa86db96186b23eced",
  "device": "Android测试机",
  "server": "iDeskTodo",
  "version": "1.4.2"
}
```

`POST /api/todos` 请求体字段与桌面端 `todos.json` 条目一致：

```json
{
  "id": "w1a2b3c",
  "title": "整理官网文案",
  "contact": "张三",
  "note": "以使用说明为准",
  "start_date": "2026-12-15",
  "due_date": "2026-12-18",
  "done": false,
  "priority": "high",
  "created_at": 1765800000,
  "updated_at": 1765800000,
  "done_note": "",
  "done_at": 0
}
```

字段说明：

- `id`：字符串，客户端生成的唯一标识
- `title` / `contact` / `note`：字符串，空串合法
- `start_date` / `due_date`：`yyyy-MM-dd` 字符串，空串表示未设置
- `done`：布尔
- `priority`：`urgent`（紧急）/ `high`（高）/ `normal`（中）/ `low`（低），小程序端若传中文标签也能识别
- `created_at` / `updated_at`：epoch 秒
- `done_note` / `done_at`：可选，完成后才有意义

同步策略：以 `updated_at` 做「后写覆盖」，拉取时服务端更新才覆盖本地；本地改动进入待推送队列，推送成功后出队。服务端返回字段名若为 `assignee` / `due` / `remark` / `prio` 等别名，Web 版会自动映射到上表字段。

跨域要求：页面可能运行在 `file://` 或 GitHub Pages 域名下，与 `http://127.0.0.1:8787` 不同源。PC 端响应必须带 `Access-Control-Allow-Origin: *`，允许 `GET, POST, OPTIONS` 方法与 `Content-Type, X-Pair-Token, Authorization` 请求头（v1.3.0 起带 token 必须放行后两个头），并正确应答 `OPTIONS` 预检，否则浏览器会拦截响应，页面只会显示连接失败。

---

## 下载资产命名（Release）

官网的下载按钮指向固定地址，发布新版本时保持文件名不变即可：

- PC：`https://github.com/AnsonSongzi/idesktodo/releases/latest/download/iDeskTodo-Windows-x64.zip`
- Android：`https://github.com/AnsonSongzi/idesktodo/releases/latest/download/iDeskTodo.apk`

发布时把同名文件上传到 Release 资产即可。当前 PC 包（v1.4.2）实测：`iDeskTodo-Windows-x64.zip` 26,242,268 字节（约 25.0 MiB，150 个文件，解压约 75.1 MiB），SHA256 `6F7D3077AEA563C58213674EF9D8ED8CE557E3B40274BF4B7AB3EAEC70B3E399`；APK 实测：`iDeskTodo-debug.apk` 214,880 字节（v1.2.0 / versionCode 3），SHA256 `2A6D60DC14CCB301E1271A535B7F05EF5DCFAB22B827FD2B3C10839B5EABA562`（均已回填官网下载区）。PC 包根目录含独立启动器 `iDeskTodo.exe` 与 `创建快捷方式.cmd`，解压后双击即可启动并一键创建桌面 / 开始菜单快捷方式。

### 三步配对（手机 / 网页 ↔ 电脑）

1. 电脑端「设置 → Web 联动」：开启 Web 联动；手机同步时再打开「允许手机访问（同一 Wi-Fi）」。面板上会显示 6 位配对码与手机应填地址（如 `192.168.50.39:8788`），两者都可一键复制。
2. 手机端「设置 → PC 直连同步」填电脑地址 + 配对码 + 设备名（默认取设备名，可改），点「配对并同步」；网页版在同一位置填配对码点「配对」。此时用 `POST /api/pair` 换 token，并持久化到本机（SharedPreferences / localStorage）。
3. 之后手机点「立即同步」、网页点「拉取 / 推送 / 双向同步」即可，token 自动携带。怀疑泄露就在电脑端「重新生成」配对码（全部设备需重配），或对单台设备「解除配对」（仅该 token 失效）。

---

## 已知边界

- 安卓端为 debug 签名 APK
- 安卓端暂无可用于展示的真机界面截图，官网界面预览只放桌面端截图，未使用占位图
- PC 端 Web 接口为明文 HTTP，v1.3.0 起已用 6 位配对码 + token 鉴权：默认只监听 `127.0.0.1`；只有打开「允许手机访问（同一 Wi-Fi）」才会绑到 `0.0.0.0`，此时同一网段设备必须先用配对码换到 token 才能读写待办，`/api/health` 仍匿名（仅服务名 / 版本 / 条目数）。建议在可信网络内使用，用完即关
- 配对码为 6 位数字，暴力猜测受「连续错 5 次锁定 60 秒」限制，但该计数保存在进程内存中，重启桌面端会清零；token 与配对码明文存放在 `%APPDATA%\MarvisTodoMemo\settings.json`，属于本机自用级安全，不适用于多人共享或不可信网络
- 手机端「PC 直连同步」依赖上面的开关，未开启时手机连不上，只会有中文提示，不会动本机数据；两端需在同一 Wi-Fi，且 Windows 防火墙需放行该端口
- 安卓端「PC 直连同步」已完成编译与静态自检，但当前无在线安卓设备，**未做真机联调**；旧「联机同步」链路未改
- 端口 `8787` 被其他程序占用时，服务会自动顺延到 8788 及之后；此时网页版里要填实际端口（设置面板可复制当前地址）
- PC 端个别环境（安全软件占用目标文件）下原子替换 `*.tmp → 目标` 会失败，1.2.0 起自动降级为覆盖写入，功能不受影响，`app.log` 会记一次「原子替换不可用，后续改用覆盖写入」
- 独立启动器为 C# 编译的 32/64 位通用 exe，只做「定位本体 + 转发参数 + 启动」，不含业务逻辑；本体目录缺失时弹窗提示
- Web 版尚未实现与桌面端 `todos.json` 文件直接读写（浏览器沙箱限制），只能通过 HTTP 接口交换

---

## License

[MIT](LICENSE) © 2026 iDeskTodo
*（内容由AI生成，仅供参考）*
*（内容由AI生成，仅供参考）*
