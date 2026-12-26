# VRchat-LocalCinema

> 面向 VRChat 观影场景的 Windows 本地视频媒体库与 HTTP 分享工具：导入视频、检测格式兼容性、必要时一键转码，再把链接交给支持 HTTP 视频播放的播放器；也可通过内置 EasyTier 与朋友组建虚拟局域网，互相共享媒体库。

![Version](https://img.shields.io/badge/version-1.7.4-orange.svg)
[![Tauri](https://img.shields.io/badge/Tauri-2.x-blue.svg)](https://tauri.app/)
[![License declaration](https://img.shields.io/badge/license%20declaration-MIT-blue.svg)](#许可证)

![](https://count.getloli.com/@FlandreSatori-VRchat-LocalCinema?name=FlandreSatori-VRchat-LocalCinema&theme=booru-jaypee&padding=6&offset=0&align=top&scale=1&pixelated=1&darkmode=auto)

---

## 目录

- [特性](#特性)
- [快速开始](#快速开始)
- [配置](#配置)
- [数据目录](#数据目录)
- [FAQ](#faq)
- [源码构建](#源码构建)
- [更新日志](CHANGELOG.md)
- [许可证](#许可证)

---

## 特性

| 能力 | 说明 |
|------|------|
| 媒体库 | 拖放导入视频文件与文件夹；自动记录标题、时长和封面信息 |
| 格式检测 | 检测容器、编码、位深、像素格式与音频参数是否支持 |
| 转码 | 可转码为 H.264 / H.265 / AV1 + AAC 的 MP4；支持分段转码 |
| 一键压制 | 源文件保留，产物自动入库为新卡片 |
| HTTP 分享 | 默认端口 `17001`，支持 GET、HEAD、Content-Length、Content-Type 和 Range 分段请求，按流读取 |
| 虚拟局域网联机 | 发现其他成员的共享视频并直接下载 |
| 公网隧道分享 | 观看方无需安装本程序或组网，直接在 VRChat / 浏览器打开链接即可 |
| 安全路由 | 不直接暴露文件系统路径，拦截路径遍历请求 |
| 便携使用 | 识别程序目录下的 `portable.dat` 或 `data/`，数据可随程序目录携带、备份和升级 |
| 托盘与启动 | 可设置关闭窗口时退出程序或隐藏到托盘，也可设置开机启动 |

---

## 快速开始

我是小白，完全不懂github，看这里→[小白请读我](https://github.com/FlandreSatori/VRchat-LocalCinema/blob/main/%E5%B0%8F%E7%99%BD%E8%AF%B7%E8%AF%BB%E6%88%91.md)

### 使用发布版

1. 下载 release

   - **base 包**未内置 FFmpeg、EasyTier 和 cloudflared（可按需选择自动下载）
   - **full 包**开箱即用

   解压到任意目录运行`VRchat-Localcinema.exe`

2. 在媒体库页面点击导入，或把视频文件拖进窗口。

3. 点击视频的复制链接按钮：
   - **本地模式**：如果使用此链接，房间内的每个玩家都需要运行本程序，并提前下载好相同的视频文件。
   - **局域网模式**：如果使用此链接，房间内的每个玩家都需要运行本程序，并在「EasyTier」页面加入相同房间名和密码的房间组建虚拟局域网。
   - **公网隧道模式**：观看方无需安装本程序、也无需组网，直接打开 HTTPS 链接即可。

4. 将链接粘贴到支持 HTTP 视频播放的播放器中（如浏览器），测试无误后可进 VRchat 播放。

默认地址形如：

```text
http://127.0.0.1:17001/视频文件名.mp4
```

### 不组网直接分享（公网隧道）

1. 在「HTTP 服务 → 公网隧道」启动 Cloudflare 快速隧道。
2. 等待状态变为「已连接」，在媒体库「复制链接」窗口选择「公网隧道」，分享生成的 HTTPS 播放链接。
3. 用完点击「停止隧道」。修改 HTTP 端口或停止 HTTP 服务也会关闭隧道。

如果申请临时地址时出现 `quick tunnel provisioning failed with status 429`，说明 Cloudflare 限制了创建请求。请稍后再试，避免连续重启，也可改用 EasyTier 组网。

---

## 配置

设置页面提供以下选项：

| 设置 | 默认值 | 说明 |
|------|--------|------|
| 监听模式 | 本地模式 | 本地模式监听 `127.0.0.1`；局域网模式监听 `0.0.0.0` |
| HTTP 端口 | `17001` | 可改为其他未被占用的 `1-65535` 端口，**需要保持所有人的端口相同** |
| 允许其他人查看我的媒体库 | 关闭 | 开启后自动添加入站防火墙放行规则（首次需管理员授权），关闭时阻止入站。 |
| 默认链接模式 | 本地模式 |  |
| 局域网地址（网卡） | 自动 | 组网运行时优先使用虚拟 IP，否则使用物理网卡；也可手动指定网卡 |
| 外部播放器 | 跟随系统默认 |  |
| FFmpeg / FFprobe | 自动查找 | 可留空，程序会依次查找内置目录和系统 `PATH`； |
| easytier-core / easytier-cli | 自动查找 | 可留空，程序会依次查找内置目录和系统 `PATH`； |
| cloudflared | 自动查找 | 可留空，程序会依次查找内置目录和系统 `PATH`； |
| 封面目录 | 数据目录下的 `thumbnails/` | 可指定封面缓存目录 |
| 一键压制默认参数 | CRF `28`、预设 `fast`、720P `4` / 1080P+ `8` Mbps | 设置一键压制默认画质、速度档位及视频峰值码率约束；峰值由编码器尽量控制，不是网络层绝对限速 |
| 开机启动 | 关闭 | 根据 Windows 启动项运行 |
| 关闭行为 | 退出程序 | 也可以选择隐藏到系统托盘 |
| 播放时禁用电源节流 | 开启 | 申请 Windows 电源节流豁免，避免窗口收进托盘后媒体供数被系统降速； |
| 媒体流读缓冲 | `256` KB | 影响播放供数的高级参数，不推荐修改； |

---

## 数据目录

程序有两种数据位置：

| 模式 | 判定 | 数据位置 |
|------|------|----------|
| 便携模式 | 程序目录存在 `portable.dat` 或 `data/` | `程序目录/data/` |
| 常规模式 | 不满足便携模式条件 | `%APPDATA%\VRchat-LocalCinema\` |

目录内容：

```text
data/
├── library.db       # SQLite 媒体库记录
├── settings.json    # 监听、播放器、关闭行为等设置
├── thumbnails/      # 自动或手动封面缓存
├── converted/       # 转码与一键压制产物（一键转码、分段转码与流媒体 MP4）
└── logs/            # 应用日志
```

备份或升级便携版时，请先关闭程序，再完整复制 `data/` 目录。升级程序文件不会替换原视频；恢复备份时也建议同时保留原视频所在位置，否则媒体库会显示文件丢失。

---

## FAQ

### 为什么VRchat观影房间里输入 `127.0.0.1` 链接后只有房主本人能看到视频？

当玩家的电脑加载VRchat房间时，其内包含的播放器是运行在玩家自己的电脑上的。

因此当房主设置了播放连接为本地链接（比如`http://127.0.0.1:17001/test.mp4`）时，播放器会在自己电脑上寻找对应的视频并播放。

⚠️未安装本程序或未下载并拖入视频的玩家无法播放。

### 那能否让公网或异地朋友在不提前下载视频文件的时候直接观影？

可以，但不推荐。详情见小白教程文档。

### 为什么封面或时长为空？

封面和时长提取依赖可执行的 FFmpeg/FFprobe。安装后加入系统 `PATH`，或在设置中分别选择 `ffmpeg.exe` 和 `ffprobe.exe`，再刷新媒体信息。

### 修改了视频源文件后会发生什么？

媒体库保存的是登记时的文件路径和元数据。移动或重命名源文件会导致条目标记为丢失。程序不会替你改动原文件。

### 同名文件可以同时导入吗？

不能。

### 为什么程序提示「运行在临时目录」并退出？

请把压缩包**完整解压**到固定目录。

---

## 源码构建

开发环境：

- Windows 10/11
- Node.js 22.12 或更高版本（当前 Vite 依赖要求；也支持 Node.js 20.19+）
- Rust 1.90 或更高版本，MSVC 工具链（以当前锁定依赖要求为准）
- Windows WebView2 Runtime

安装依赖并启动完整桌面应用：

```powershell
npm install
npx tauri dev
```

只预览前端界面：

```powershell
npm run dev
```

运行 Rust 测试：

```powershell
Set-Location src-tauri
cargo test
```

构建绿色便携版：

```powershell
Set-Location ..
powershell -File scripts\package-portable.ps1
```

---

## 许可证

本项目使用 MIT License。
