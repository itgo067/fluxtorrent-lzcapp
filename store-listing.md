# FluxTorrent 懒猫微服商店上架资料

> 版本：v1.0（2026-08-14）
> 对应包：`cloud.lazycat.app.fluxtorrent` v1.0.0
> 元数据已同步写入 `package.yml`（name / description / usage / locales），本文档是完整的商店展示与审核配套资料。

---

## 一、应用名称

| 语言 | 名称 |
|---|---|
| 默认 / en | FluxTorrent |
| zh | FluxTorrent |

说明：品牌名不翻译，与上游项目（https://github.com/jodacame/fluxtorrent）保持一致。

## 二、一句话简介（Tagline）

- **中文**：粘贴 magnet，立即在任何播放器里边下边看。
- **English**: Paste a magnet, watch instantly in any player.

## 三、应用描述（商店详情页）

### 中文版

把 magnet 链接秒变可拖动进度的 HTTP 流：粘贴链接即可在任意播放器（mpv、VLC、Infuse、Kodi、Stremio）中立即播放，无需等待整个文件下载完成。

**核心特性**

- **即粘即播**：magnet / infohash 一键添加，秒级起播，支持 HTTP Range 拖动进度，播放器随意快进不卡顿
- **有界内存缓存**：纯内存环形缓冲（上限可调），看完自动释放，小内存机器也跑得稳；也可切换磁盘模式保留下载文件
- **PT 友好**：自动识别私有 tracker 种子，智能做种到目标分享率/时长后自动释放，进度持久化，重启继续，避免 H&R 封号
- **按来源规则**：根据 tracker / 索引器 / 名称匹配规则，支持拒绝、优先、强制磁盘/内存、持续做种、单任务连接数限制
- **客户端零改动接入**：完整兼容 TorrServer、Stremio、torrent2http 的 API，现有播放器和前端直接改地址即用
- **现代化中文界面**：任务表格、详情面板、实时统计（WebSocket）、深色主题、移动端自适应，内置使用指南
- **全可视**：一眼看清每个任务是在线播放还是分享中、命中了哪条规则、来源做种数、以及谁在播放（播放器 + IP）
- **网络控制**：全局下载/上传限速、连接数限制、DHT / IPv6 / µTP 开关、强制加密头（绕过运营商封杀）、闲置断开超时

**规格**

- 单容器运行，内存镜像级占用，空闲时极轻量
- 已转发 BT 入站端口 42069（TCP/UDP），保证节点连通性
- 设置与做种进度持久化于应用数据目录

### English version

Turn a magnet link into a seekable HTTP stream instantly — paste a magnet/infohash and play in any player (mpv, VLC, Infuse, Kodi, Stremio) without waiting for the full download.

**Highlights**

- **Instant streaming**: paste a link, press play, seek freely — HTTP Range support means players can scrub without stalling
- **Bounded RAM cache**: pure in-memory ring buffer with a configurable cap, released when you finish watching; optional disk mode to keep files
- **Private-tracker friendly**: auto-detects private torrents and seeds them to your target ratio/time, then releases; progress persists across restarts
- **Per-source rules**: reject / prefer / force disk / force RAM / keep-seeding with ratio & time targets, plus per-torrent connection caps
- **Drop-in compatible**: speaks the TorrServer, Stremio and torrent2http APIs — existing clients just re-point, no changes
- **Modern web UI**: sortable torrent table, detail tabs, live stats over WebSocket, dark theme, mobile-responsive, built-in guide
- **Full visibility**: streaming vs sharing at a glance, which rule matched, seeder counts, and exactly which player (and IP) is watching
- **Network control**: global speed caps, connection limits, DHT / IPv6 / µTP toggles, forced header encryption, idle disconnect timeout

## 四、使用须知（usage，首次访问展示）

### 中文

在首页粘贴 magnet 链接或 infohash，点击播放即可，流地址可用于任意播放器。

- 默认为**内存播放模式**：停止播放后任务会被自动释放，重启后下载进度不保留。需要保留文件、做种和续播，请在「设置 → 存储」中切换为「保存到磁盘」
- 已转发 BT 入站端口 42069（TCP/UDP）以获得更好的节点连通性
- 本应用不含任何内容源、tracker 或索引器。请仅下载和分享你有权使用的内容，并遵守所在地区的法律法规

### English

Paste a magnet link or infohash on the main page and press play — the stream URL works in any player.

- Default **RAM streaming mode**: torrents are released when playback stops and progress does not survive restarts. To keep files, seed and resume, switch to "Save to disk" in Settings → Storage
- BitTorrent incoming port 42069 (TCP/UDP) is forwarded for better peer connectivity
- This app ships with no content, trackers or indexers. Only download and share content you have the rights to, and comply with local laws

## 五、关键词 / 标签

**中文**：种子转在线播放、magnet 播放、边下边播、BT 流媒体、PT 做种、私有 tracker、TorrServer 替代、Stremio、Kodi、视频串流、影音工具

**English**: torrent streaming, magnet to HTTP, seekable stream, watch while downloading, private tracker seeding, TorrServer alternative, Stremio, Kodi, media server, P2P streaming

## 六、建议分类

影音播放 / 下载工具 / 网络工具

## 七、截图清单（审核必填）

建议从已部署的中文版实例（https://fluxtorrent.mint.heiyu.space）重新截取，仓库 `docs/screenshots/` 下的旧图为西/英文界面。

| 序号 | 内容 | 说明 | 状态 |
|---|---|---|---|
| 1 | 资源库主界面（有任务） | 展示在线播放/分享状态、速度、规则标记 | 待截取 |
| 2 | 任务详情页 | 文件、来源、tracker、播放者标签页 | 待截取（可参考 `docs/screenshots/detail.png`） |
| 3 | 按来源规则编辑器 | 规则匹配与动作 | 待截取（可参考 `docs/screenshots/rules.png`） |
| 4 | 设置页（含帮助指南） | 存储/做种/网络分区 | 待截取（可参考 `docs/screenshots/settings.png`） |
| 5 | 移动端界面 | 证明移动端自适应，无需 unsupported_platforms | 待截取（可参考 `docs/screenshots/mobile.png`） |

图标：`lazycat/icon.png`（256×256 PNG，<200KB，已随包构建）。

## 八、审核红线自查表

| # | 规则 | 状态 | 说明 |
|---|---|---|---|
| 1 | 资料完备（logo/名称/描述/截图，多语言） | ⚠️ 部分 | logo、名称、描述、usage 中英双语已就绪；截图待重截（见七） |
| 2 | 可安装可加载 | ✅ | release 包已用 `lzc-cli app install` 在盒子 mint 实装验证：容器 healthy、UI/健康检查正常（2026-08-14） |
| 3 | 质量稳定 | ✅ | 无崩溃；容器健康检查通过 |
| 4 | 启动/响应 < 5 分钟 | ✅ | 秒级启动（单二进制 ~25MB） |
| 5 | 特殊场景适配 | ✅ | 无硬件依赖；应用内无更新提示 |
| 6 | 真实应用场景 | ✅ | 影音串流工具，非开发库/中间件 |
| 7 | 数据持久化 | ⚠️ 待实测 | 设置/做种进度存 `/lzcapp/var/fluxtorrent/config`，下载文件存 `.../downloads`；dev `project deploy` 会重置数据（已实测），**提交前需用正式 `app install` 实测升级后数据保留** |
| — | 免密登录（2026-04 起强制） | ✅ | 应用默认无认证开放，由平台外层鉴权把关，无登录页 |
| — | 不含违规内容 | ✅ | 不内置任何内容源/tracker/索引器，属通用工具，usage 含版权提示 |

## 九、发布前检查清单

- [x] release 包镜像更新为含中文 UI 的版本（走路径 B：本地构建 → 推阿里云 ACR → `copy-image` 得到 `registry.lazycat.cloud/u34886459/mint13/fluxtorrent:64e6eec5ae7d2d7d`，2026-08-14）
  - 路径 A：上游发布新版后 `lzc-cli appstore copy-image ghcr.io/jodacame/fluxtorrent:<tag> --arch amd64`
  - 路径 B：本地构建镜像推公网 registry 后 copy-image（本次采用；`lazycat/Dockerfile` 的 ARG 覆盖 + 阿里云 ACR `mint13/fluxtorrent:1.0.0-amd64`）
- [x] 更新 `lzc-manifest.yml` release 分支镜像地址并 `lzc-cli project build -o cloud.lazycat.app.fluxtorrent.lpk`
- [x] 解包验证：`tar -xf` 检查 package/manifest/icon，无 GHCR/embed 残留
- [x] `lzc-cli app install` 安装 release 包，实测：启动正常、容器 healthy、健康检查通过、中文 UI 已嵌入（2026-08-14）
- [ ] 实测**升级后数据保留**（红线 7）：添加任务/改设置 → `app install` 重装或升级 → 确认 `/lzcapp/var/fluxtorrent` 数据仍在
- [ ] 截取中文版截图 5 张（见七）
- [ ] `lzc-cli appstore publish ./cloud.lazycat.app.fluxtorrent.lpk` 提交审核

## 十、联系方式与链接

- 主页 / 反馈：https://github.com/jodacame/fluxtorrent
- 许可证：Apache-2.0
- 作者：jodacame
