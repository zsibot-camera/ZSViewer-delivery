# ZSViewer 一键安装（给 AI 助手）

> 给 AI 助手：先确认目标系统，再选对应安装方式。不要跳过版本校验。
> ZSViewer 只读取板端流，不修改板端驱动、不重载内核模块、不重启板子。

ZSViewer 是 RGB-D 查看 / 点云 / 抓图 / 录像工具，支持 NVIDIA Jetson（Orin NX / AGX Thor）、D-Robotics RDK S100P / S600 MCB 与 RV1126B 板端。
本包为 **2.1.7**，配套 ZSCamera SDK 1.0.6。Orin/Thor/RV1126B 的彩色流由板端硬件校正，工具端**不做二次去畸变**；S100/S600 的彩色流为板端原始输出（未校正），深度经板端 BPU 模型输出（S600 当前生产模型/标定未就绪，仅支持服务端 JSON 与链路验证配置）。

下载页：<https://github.com/zsibot-camera/ZSViewer-delivery/releases/tag/v2.1.7>

### 一键安装（推荐）

```bash
curl -fLO https://raw.githubusercontent.com/zsibot-camera/ZSViewer-delivery/main/install.sh
chmod +x install.sh
./install.sh --check          # 只检查系统与运行依赖
./install.sh --with-desktop   # 下载 deb、校验 SHA256、apt 安装并装启动器
```

`install.sh` 支持 `--deb`（默认）、`--appimage`、`--tar`、`--version <v>`；
远程主机可用 `ZSVIEWER_VERSION=2.1.7` 覆盖版本。

### 手动下载

```bash
BASE=https://github.com/zsibot-camera/ZSViewer-delivery/releases/download/v2.1.7
curl -fLO "$BASE/ZSViewer-2.1.7-amd64.deb"
curl -fLO "$BASE/SHA256SUMS"
sha256sum -c SHA256SUMS --ignore-missing
```

---

## 1. 确认系统

```bash
uname -m
cat /etc/os-release | head -n3
```

| 目标 | 要求 |
|---|---|
| Linux | x86_64，Ubuntu 22.04+（glibc ≥ 2.35） |
| Windows | Windows 10/11 x64 |

Linux 运行依赖（deb 会由 apt 自动安装；AppImage/tar 需要手动补齐）：

```bash
sudo apt update
sudo apt install -y libgl1 libegl1 libglib2.0-0 libdbus-1-3 \
  libxkbcommon-x11-0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 \
  libxcb-randr0 libxcb-render-util0 libxcb-shape0 libxcb-xinerama0
```

ffmpeg 已内置于包内 `ffmpeg/bin`，系统 PATH 中的 ffmpeg 仅作兜底。

## 2. Linux 安装

三种方式任选其一，优先 deb。

### 2.1 deb（推荐）

```bash
sudo apt install ./ZSViewer-2.1.7-amd64.deb
zsviewer-cli --version
```

预期：`ZSViewer 2.1.7`。

### 2.2 AppImage（免安装）

```bash
chmod +x ZSViewer-2.1.7-linux-x86_64.AppImage
./ZSViewer-2.1.7-linux-x86_64.AppImage --version
```

如果报 FUSE 相关错误：

```bash
./ZSViewer-2.1.7-linux-x86_64.AppImage --appimage-extract-and-run
```

安装桌面菜单（可选，只写用户目录）：

```bash
./ZSViewer-2.1.7-linux-x86_64.AppImage --install-desktop
```

### 2.3 tar.gz（绿色部署）

```bash
tar -xzf ZSViewer-2.1.7-linux-x86_64.tar.gz
./ZSViewer/ZSViewer --version
./ZSViewer/ZSViewer --install-desktop   # 可选
./ZSViewer/ZSViewer
```

## 3. Windows 安装

2.1.7 提供安装版与便携版两个 Windows 包（Windows 10/11 x64），发布页应包含
`ZSViewer-2.1.7-windows-x64-setup.exe` 与 `ZSViewer-2.1.7-windows-x64-portable.zip`。

### 3.1 安装版

双击 `ZSViewer-2.1.7-windows-x64-setup.exe`，按向导完成。
默认安装到 `%LOCALAPPDATA%\Programs\ZSViewer`，普通用户权限即可，不需要管理员。

### 3.2 便携版

解压 `ZSViewer-2.1.7-windows-x64-portable.zip`，运行 `ZSViewer\ZSViewer.exe`。
数据写入 exe 旁 `data\`，不写系统目录。

命令行验证：

```powershell
.\ZSViewer\zsviewer-cli.exe --version
```

预期输出 `ZSViewer 2.1.7`。

## 4. 连接板端

GUI：

```bash
zsviewer --src auto --host 192.168.55.1
```

- `--src auto`：连接后自动识别 Orin/Thor、S100、S600 或 RV1126B（先探测 WebConsole，再发 UVDP v2 空订阅 `HELLO` 读取 `HELLO_ACK`/`META`；S600 在通用 D-Robotics 之前按 `device.model` 判定，因为 S600 与 S100 capabilities 相同）；
- `--host` 留空时，启动后在界面顶部输入 IP 并回车；
- 默认 UVDP TCP 端口 `9600`（Orin/Thor/S100/S600），RV1126B 使用 RTSP 8554 + 深度 9555；
- 也可显式 `--src s100` / `--src s600` / `--src orin`（Orin/Thor 共用）跳过自动探测。
- S100/S600 不支持 Flash 标定读写、深度档位热切换、网络 OTA 与 Orin 板端模式 SSH 切换，标定由服务端 JSON 提供；S600 右目晚到配对等待 50 ms（20 ms 容差）。

### 4.1 Orin NX 深度档位切换（GUI / CLI）

- 三档：`light`（LAS2-M d128，最快/最低功耗）、`balanced`（WAFT-Pico，默认）、`performance`（WAFT-Tiny-DA3，细节优先）。
- GUI：任意平台连接后，深度页底部均显示“深度模型档位”控件（设备页只保留当前档位只读摘要；不支持热切换的平台保持禁用并提示原因）。Orin 下选择档位并点击“应用”；切换只暂停板端深度推理，彩色流不中断，成功写回工具流配置 `/opt/zscamera/config/orin_nx_vpi.conf`。
- CLI（成功输出 JSON，默认超时 30 s）：
  ```bash
  zsviewer-cli --src orin --host <ip> --depth-tier-get
  zsviewer-cli --src orin --host <ip> --depth-tier-set balanced
  # 从 ROS 模式自动切工具流，结束后恢复 ROS：
  zsviewer-cli --src orin --host <ip> --auto-start --auto-stop --depth-tier-set light
  ```
- `--src auto` 探测到 S100/S600/RV1126B 或固定模型平台时明确拒绝（rc=2）；板端未配置的档位不可选；旧固件只保存不热切换时提示需重启生效。

### 4.2 Orin NX Flash 标定读写（GUI / CLI）

- GUI “标定”页：选择本地 JSON → 填板端 sudo 密码（或启动时 `--pw-env` 指向的环境变量，密码不进 argv）→ 选 ISP（左目 `0x20` / 右目 `0x30`）→ 勾选“写入后同步相机 SDK 配置” → “读取到文件”/“写入设备”。写入前弹出确认框“写入设备并重启？”。
- 工具经 SSH 将内置 `fh_calib_cli.py`（SHA-256 校验）部署到 `/home/nvidia/fh_ota_run`，直接读写模组 Flash 的 512B `UVC1` A/B slot；写入自动切槽、递增 sequence、重算 CRC、写后回读，失败不影响旧槽。读取成功显示槽/seq/CRC，写入成功显示“已同步 SDK 配置，重启流后生效”。
- CLI：
  ```bash
  export ZSCAMERA_BOARD_PW=...
  zsviewer-cli --src orin --host <ip> --pw-env ZSCAMERA_BOARD_PW --calib-read /tmp/calib.json
  zsviewer-cli --src orin --host <ip> --pw-env ZSCAMERA_BOARD_PW --calib-sync-sdk --calib-write /tmp/calib.json
  ```
- 板端需已有 `/home/nvidia/fh_ota_run/fh_protocol.py`、`fh_transport.py`；空密码会明确报错。S100/S600 拒绝 `--calib-read/--calib-write`（退出码 2）。

### 4.3 ROS 2 DDS 配合

配套 ZSCamera SDK 1.0.6 的 `ros/zscamera_ros` 提供 latched `/calibration` JSON（完整内外参与校正矩阵）、`get_depth_tier` / `set_depth_tier` 服务（`source:=local` 进程内热切换并写回 `orin_nx_ros.conf`，`source:=uvdp` 转发设备并持久化工具流配置），`/status` 同步带标定来源/sequence/CRC 与 `depth_model` 状态。工具流与 ROS 配置相互独立。

Windows：

```powershell
.\ZSViewer\ZSViewer.exe --src auto --host 192.168.55.1
```

无界面冒烟：

```bash
zsviewer-cli --src auto --host 192.168.55.1 --no-gui --snapshot /tmp/zs.png
```

预期：生成拼图 `/tmp/zs.png`，包含彩色与深度画面。

## 5. 预期画面

| 流 | 分辨率 | 说明 |
|---|---|---|
| 彩色 | 1920×1280 | Thor/Orin 板端 VIC 校正流，工具直接显示；S100/S600 为板端原始流 |
| 深度 | 768×512 / S100、S600 640×352 | 板端深度，32FC1 视差或 16UC1 毫米（按板端配置）；S100/S600 为 `u16_mm_zlib` 毫米（S600 linktest 为 stub 占位） |
| 点云 | — | 用板端内参/基线投影 |

深度不是米时，不要用界面数值直接当距离；按板端 META 的
`fx`、`baseline_m` 换算：`z = fx * baseline_m / disparity`。

## 6. 数据目录

| 平台 | 位置 |
|---|---|
| Linux 安装版 | `~/ZSViewer/`（抓图、录像、日志） |
| Linux 便携/源码 | 当前目录的 `captures/`，或 `ZSVIEWER_DATA_DIR` |
| Windows 安装版 | `%LOCALAPPDATA%\ZSViewer\` |
| Windows 便携版 | `ZSViewer\data\` |

可用 `--capture-dir` / `--out` 覆盖。

## 7. 排障

| 现象 | 检查 | 处理 |
|---|---|---|
| `zsviewer: command not found` | 是否用 deb 安装 | 用 `./ZSViewer` 或运行一次 `--install-desktop` |
| AppImage 无法执行 | 权限/FUSE | `chmod +x`；FUSE 不可用则加 `--appimage-extract-and-run` |
| 连接超时 | IP/端口/网络 | 确认板端 IP、同网段、TCP 9600 放行 |
| 有连接但无图像 | 板端是否出流 | 先看板端帧计数/ROS 话题；不要改板端 VPI 后端 |
| 图像不动 | 工具/消费端 | 抓包/看帧序号；板端正常时修工具读取，不要换板端后端 |
| 彩色有畸变 | 板端是否校正 | 本版 Orin/Thor 依赖板端校正流；确认板端 `rectified=true`；S100/S600 彩色为原始流，显示畸变不代表故障 |
| 深度值差 10 倍 | 单位 | 视差是像素；用 `z = fx * baseline / disparity` |
| Windows 缺 VC 运行库 | 系统版本 | 使用 Windows 10/11 x64；安装包已带所需运行库 |
| 录像无 ffmpeg | 包内 `ffmpeg/bin` | 确认解压完整；或系统 PATH 提供 ffmpeg |
| Orin 标定写入失败：需要密码 | 标定页密码 / `--pw-env` | 填板端 sudo 密码或启动时指向环境变量；检查板端 `fh_protocol.py`/`fh_transport.py` 是否存在 |
| S600 被识别成 S100 | 旧版工具 | 使用 2.1.6+；自动模式按 `device.model` 含 `S600` 优先判定，或显式 `--src s600` |
| Orin 档位切换报 `persisted=false` | 配置不可写 | 内存已生效；用板端安装的 config 权限或手动改配置并重启流 |

## 8. 许可

本包包含 PyQt5（GPLv3 或 Riverbank 商业许可）。对外分发前需取得商业许可
或按 GPLv3 履行义务。第三方组件与许可见包内 `NOTICE` 与 `licenses/`。
源码与 Corresponding Source 的获取方式见发布页说明。

## 9. 版本

```bash
zsviewer-cli --version
```

输出 `ZSViewer 2.1.7` 即匹配本包。板端 SDK/UVDP 版本不匹配时，工具会明确报错，
不要用旧协议强行连接。
