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

Release 包用 jpackage 打成自包含 app-image（`iDeskTodo.exe` + 内置精简运行时，仅 `java.base`、`java.desktop`、`java.logging`、`jdk.httpserver` 四个模块），双击即用，**无需另装 Java**。

主要功能：

- 列表视图：卡片式清单，顶部显示未完成 / 逾期 / 全部三枚统计胶囊
- 甘特图视图：按计划开始到截止日期绘制横条，按天刻度、今天位置有竖线、逾期用警示色，缺日期的事项归入「未排期」
- 四档紧急程度：紧急 / 高 / 中 / 低（存储键 `urgent` / `high` / `normal` / `low`）
- 筛选（全部 / 未完成 / 已完成）、排序（到期 ↑ / 到期 ↓ / 紧急度）、关键词
- 收成屏幕左下角悬浮条：始终置顶、显示未完成数量、不压任务栏，点一下回原位置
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

### 2. Android 原生端

纯 Java + Android 系统 API，未引入 AndroidX / Kotlin / 任何第三方库。包名 `com.memocross.native`（保持历史包名，可覆盖安装不丢数据），显示名 iDeskTodo。

- 主界面：「今日 N 条 · 完成 M」+ 本地/联机状态 + 待办卡片列表 + 底部添加条
- 条目字段：标题、负责人、截止日期、优先级、标签、备注、完成备注
- 标记完成 / 恢复、删除二次确认
- 本机 SQLite（`memocross.db`），默认完全离线
- 设置页可填服务器地址与配对码开启联机同步；服务器不可达时提示「变更已存本机，联网后自动回传」
- v1.1.0 新增「PC 直连同步」：同一 Wi-Fi 下直连电脑端内置 Web 服务，填地址（如 `192.168.50.39:8788`）后可测试连接（显示电脑端名称与条目数）、拉取、推送、双向同步，并显示上次同步时间与结果；字段与 PC 端一致（`contact↔assignee`、`note↔remark`、`done↔status`、`urgent/high/normal/low↔hi/mid/low`），冲突按 `updated_at` 后写覆盖，同步前自动备份本机数据库；原有联机同步保留不变

系统要求：Android 7.0+（minSdk 24），targetSdk 34。

> 当前 Release 中的 APK 为 **debug 签名**构建（`iDeskTodo-debug.apk`，v1.1.0 / versionCode 2，210,784 字节，SHA256 `FD4B99F53D61AB10474F8BFF4E8831D785699BB431F7AA3FE2010B1DAEAC07DA`），适合自用与内部分发，未做应用商店签名。

### 3. Web 版

单文件纯静态应用（`web/index.html`），零外部依赖、零 CDN、不需要后端即可使用。

- 默认离线：数据写 `localStorage`，支持增删改查、优先级、完成状态、筛选、排序、搜索、JSON 导入导出
- 可选联机：填写 PC 端服务地址（默认 `http://127.0.0.1:8787`），调用 `GET /api/health`、`GET /api/todos`、`POST /api/todos` 与桌面端交换数据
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

Web 版按下面三个接口与 PC 端通信，PC 端服务默认监听 `http://127.0.0.1:8787`：

| 方法 | 路径 | 说明 | 期望返回 |
| --- | --- | --- | --- |
| GET | `/api/health` | 健康检查 | JSON 对象，可含 `ok` / `version` / `time` |
| GET | `/api/todos` | 拉取清单 | 数组，或 `{ "items": [...] }` / `{ "todos": [...] }` |
| POST | `/api/todos` | 回写单条 | 任意 JSON；HTTP 2xx 即视为成功 |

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

跨域要求：页面可能运行在 `file://` 或 GitHub Pages 域名下，与 `http://127.0.0.1:8787` 不同源。PC 端响应必须带 `Access-Control-Allow-Origin: *`，允许 `GET, POST, OPTIONS` 方法与 `Content-Type` 请求头，并正确应答 `OPTIONS` 预检，否则浏览器会拦截响应，页面只会显示连接失败。

---

## 下载资产命名（Release）

官网的下载按钮指向固定地址，发布新版本时保持文件名不变即可：

- PC：`https://github.com/AnsonSongzi/idesktodo/releases/latest/download/iDeskTodo-Windows-x64.zip`
- Android：`https://github.com/AnsonSongzi/idesktodo/releases/latest/download/iDeskTodo.apk`

发布时把同名文件上传到 Release 资产即可。当前 PC 包（v1.2.0）实测：`iDeskTodo-Windows-x64.zip` 26,294,196 字节（约 25.1 MiB），SHA256 `618085EE9F8B8EB88E41337B7ED58F29571FF6B2B639A8CA56A98AFA61ACECFF`；APK 实测：`iDeskTodo-debug.apk` 210,784 字节，SHA256 `FD4B99F53D61AB10474F8BFF4E8831D785699BB431F7AA3FE2010B1DAEAC07DA`（均已回填官网下载区）。PC 包根目录含独立启动器 `iDeskTodo.exe` 与 `创建快捷方式.cmd`，解压后双击即可启动并一键创建桌面 / 开始菜单快捷方式。

---

## 已知边界

- 安卓端为 debug 签名 APK
- 安卓端暂无可用于展示的真机界面截图，官网界面预览只放桌面端截图，未使用占位图
- PC 端 Web 接口为明文 HTTP 且**没有鉴权**：默认只监听 `127.0.0.1`；只有打开「允许手机访问（同一 Wi-Fi）」才会绑到 `0.0.0.0`，此时同一网段的任何设备都能读写待办，请在可信网络内使用，用完即关
- 手机端「PC 直连同步」依赖上面的开关，未开启时手机连不上，只会有中文提示，不会动本机数据；两端需在同一 Wi-Fi，且 Windows 防火墙需放行该端口
- 安卓端「PC 直连同步」已完成编译与静态自检，但当前无在线安卓设备，**未做真机联调**；旧「联机同步」链路未改
- 端口 `8787` 被其他程序占用时，服务会自动顺延到 8788 及之后；此时网页版里要填实际端口（设置面板可复制当前地址）
- PC 端个别环境（安全软件占用目标文件）下原子替换 `*.tmp → 目标` 会失败，1.2.0 起自动降级为覆盖写入，功能不受影响，`app.log` 会记一次「原子替换不可用，后续改用覆盖写入」
- 独立启动器为 C# 编译的 32/64 位通用 exe，只做「定位本体 + 转发参数 + 启动」，不含业务逻辑；本体目录缺失时弹窗提示
- Web 版尚未实现与桌面端 `todos.json` 文件直接读写（浏览器沙箱限制），只能通过 HTTP 接口交换

---

## License

[MIT](LICENSE) © 2026 iDeskTodo
