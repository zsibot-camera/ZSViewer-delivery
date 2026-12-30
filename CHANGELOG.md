# Changelog

本文件遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 格式，
版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [2.1.7] - 2026-12-30

### Changed
- GUI 深度模型档位切换控件从“设备”页移到“深度”页底部；Orin、Thor、S100、
  S600、RV1126B 连接后统一在深度页显示（不支持切换的平台仍保留禁用原因提示），
  设备页仅保留当前档位只读摘要。

### Compatibility

- 与 2.1.6 相同：最低板端 SDK 为 Orin NX 深度档位 1.0.5+（ROS DDS 需 1.0.6）、
  S600 1.0.6、S100 1.0.5，AGX Thor 沿用 1.0.4+，RV1126B 沿用原 WebConsole +
  RTSP/深度链路。本版仅调整工具界面布局，不改变协议与板端依赖。

### Verified

- 主机全量测试 **168 passed**（新增深度页档位控件位置与全平台回归用例）。
- AGX Orin（L4T R39.2.2，ZSCamera SDK 1.0.6，三档 engine）真实双目流 GUI 验证：
  深度页底部显示“深度模型档位”，`available_tiers=light/balanced/performance`，
  切换到 `performance` 后彩色 30.6 fps / 816×544、深度 5.0 fps / 768×512
  （有效像素 97.7%）。
- 冻结包（Linux onedir）`zsviewer-cli --version` 输出 `ZSViewer 2.1.7`，
  深度页档位控件位置与禁用提示已通过 offscreen GUI 冒烟。

## [2.1.6] - 2026-12-28

### Added
- Orin 深度档位命令行控制：`--depth-tier-get` 查询当前/可用档位，`--depth-tier-set
  light|balanced|performance` 通过 UVDP v2 `depth.model.set` 热切换，成功打印
  JSON 后退出；`--depth-tier-timeout` 默认 30 s；`--auto-start/--auto-stop`
  自动切换并恢复板端工具流/ROS，`--src auto` 探测固定模型平台并明确拒绝
  （rc=2）。`--depth-tier-set` 在超时内对启动竞争返回的 `busy`/`not_started`
  自动重试。
- 支持 D-Robotics RDK S600 MCB（ZSCamera SDK UVDP v2）：`--src auto/orin/s100/s600/rv1126b`。
  `auto` 在通用 `D-Robotics/drobot` 判定之前检查 `device.model` 中的 `S600`
  （S600 与 S100 能力列表相同，不能仅靠 capabilities 区分）；手动 `--src s600`
  跳过探测。复用 UVDP v2 传输、解码与点云；窗口标题 `S600 RGB-D`，设备页/状态栏
  显示 S600，录制 `source=s600`、会话前缀 `s600_`。S600 下禁用 Orin SSH 板端模式、
  网络 OTA、深度档位热切换与 Flash 标定读写（`--calib-read/--calib-write`
  退出码 2，提示使用服务端 JSON 标定）；`--auto-start/--auto-stop` 仍仅 Orin。
- 单元测试补充：`tests/test_tier_control.py` 与 Orin 三档、S600、标定助手用例。

### Changed
- GUI 深度档位下拉框补充三档模型/性能悬停提示，`depth.model.set` 请求超时
  从 20 s 调整为 30 s，与板端 engine 加载耗时和 SDK 建议一致；切换期间及
  恢复/失败状态显示更明确。
- 文档补充 Orin 三档、Orin ROS DDS 接口、Flash 标定 GUI/CLI 流程与 S600
  适配说明：`README.md`、`docs/board-orin.md`、`docs/board-s600.md`、
  `docs/testing.md`、`docs/architecture.md`、`packaging/AI-INSTALL.md`。

### Fixed
- UVDP v2 左右目配对支持右目晚到：板端按 depth→left→right 发送、右目时间戳比左目
  晚约 60–121 µs 时，左目+深度先到不再立即判为缺右目；新增 50 ms 等待窗口
  （20 ms 时间戳容差），超时才按缺右目上报，避免误报 `right_missing`。

### Notes
- 当前 `config/s600_linktest.conf` 为无标定模组链路验证配置，深度为 stub 640×352
  占位值；生产需 S600 原生 `.hbm` 模型与正式标定。S600 FSYNC 依赖 RTC PPS，
  当前板卡固件上电未置位 `RTC_CTRL.PPSTRIGER_EN`，重启后需重新置位（见
  ZSCamera SDK `docs/platform-s600.md`）。
- 开发阶段经 USB ADB 转发约 18 MB/s，默认 q85 码流约 22+ MB/s，可能因隧道带宽
  不足丢帧；正式验证应走以太网或临时降 JPEG 质量。
- 2.1.6 发布资产包含 S600 识别/配对修复；生产深度仍需 S600 专用 `.hbm` 与正式
  标定，发布包仅含工具端，不包含板端模型/驱动。

### Compatibility

- 最低板端 SDK：S600 需 ZSCamera SDK 1.0.6（UVDP v2 + S600 profile）；Orin NX
  深度档位 CLI 需 1.0.5+（`HELLO_ACK.capabilities` 含 `depth.model`）；ROS DDS
  `/calibration` 与 `get_depth_tier`/`set_depth_tier` 需 1.0.6；S100 需 1.0.5，
  AGX Thor 沿用 1.0.4+，RV1126B 沿用原 WebConsole + RTSP/深度链路。
- Orin Flash 标定 GUI/CLI 需板端存在 `/home/nvidia/fh_ota_run/fh_protocol.py` 与
  `fh_transport.py`，以及板端 sudo 密码（界面填写或 `--pw-env`）；S100/S600 使用
  服务端 JSON 标定，不支持该入口。

### Verified
- 单元测试 167 passed（含 Orin 三档、S600 与标定助手用例）；RDK S600 MCB V0p2 + 双 OG02D10（无标定）：
  `--src auto` 识别 `s600`；快照 `640x352` 深度有效 100%、`stamp_delta=0`；
  临时 q60 低码率录制 5 秒 151/151 三元组完整配对、left/right/depth 各 151 文件、
  零丢帧、深度有效 100%；10 秒原始抓包左/右/深度 30.10/30.00/30.00 fps、
  fid 无跳变、右-左时间戳差 avg 82.7 µs max 121 µs。
- Orin NX（JetPack 6.2 / L4T R36.4.3）标定读写 GUI 实际 Qt 运行验证：助手
  `fh_calib_cli.py` SHA-256 校验通过；读取 Flash 槽 A seq 3 CRC `0x1F1C749A`
  并落盘；通过 GUI“写入设备”写入槽 B seq 4 CRC `0x7EDB2186`，同步
  `/home/nvidia/work/depth_sdk/config/stereo_calibration.json` 并生成
  `.bak-20261228_171943` 备份；再次写入槽 A seq 5 CRC `0x2D513C99` 后回读一致；
  29 个标定字段与 Flash 记录一致；空密码返回明确错误；写入确认框与结果文案符合
  预期，完成后板端恢复 ROS 模式且配置目录未变。

## [2.1.5] - 2026-12-21

### Added
- 支持 D-Robotics RDK S100P（ZSCamera SDK UVDP v2）：`--src auto/orin/s100/rv1126b`，
  `auto` 通过空订阅 UVDP v2 `HELLO` 探测 `HELLO_ACK`/`META` 的 `device.model` 与
  `capabilities`（`hb_dnn`/`jpu`/`bpu`）识别 S100，探测失败保持原 Orin 回退；
  手动 `--src s100` 跳过探测。S100 复用 `OrinTcpSource` 的 UVDP v2 传输、
  配对、深度解码与点云，界面标题/日志/设备状态/标定面板显示 S100，录制
  `source=s100`、会话前缀 `s100_`。S100 下禁用 Orin 板端模式 SSH 切换、网络 OTA、
  深度档位热切换、Flash 标定读写（`--calib-read/--calib-write` 退出码 2 并提示
  使用服务端 JSON 标定）；`--auto-start/--auto-stop` 仍仅 Orin。详见
  `docs/board-s100.md`。
- 设备页新增“深度档位”下拉框：通过 UVDP v2 `depth.model.get` /
  `depth.model.set` 查询并热切换 `light` / `balanced` / `performance` 三档；
  切换只暂停板端深度推理，彩色/采集不中断，成功后档位写入板端配置持久化。
  未配置的档位置灰并标注“未配置”，板端用 `--model` 固定模型时禁用切换；
  旧固件返回 `restart_required` 时提示“已保存，需重启生效”。需板端 SDK
  声明 `depth.model` 能力（HELLO_ACK capabilities），不支持时禁用入口。

### Compatibility

- 最低板端 SDK：S100 需 ZSCamera SDK 1.0.5（UVDP v2，能力含 `hb_dnn`/`jpu`/`bpu`），
  Orin NX / AGX Thor 仍兼容 SDK 1.0.4+x，RV1126B 沿用原 WebConsole + RTSP/深度链路。
- 本版 Linux 资产为 x86_64；Windows 资产随本 Release 一并提供（若发布页缺失则以
  `AI-INSTALL.md` 说明为准）。

### Verified

- 单元测试 139 passed；S100 实测自动识别 `s100`、彩色 1920×1280 JPEG 30 fps、
  深度 640×352 `u16_mm_zlib` 15 fps、快照深度有效 100%、3 秒录制 46 帧/44.8 MB
  （临时借用标定，仅验证链路与格式）。
- Orin NX / AGX Thor / RV1126B 既有测试用例回归通过；S100 路径不执行 Orin SSH
  板端模式切换，不读写 Flash 标定，不调用 OTA/深度档位切换。

## [2.1.4] - 2026-11-23

### Fixed
- 点云复位状态的相机系修正为 **X 右、Y 下、Z 前**（OpenCV/ROS 光学系）。
  2.1.1 把 X 方向镜像成了“X 左”（当时误称与光学系一致），导致复位后轴标
  X 朝左、HUD/`camera_to_world`/PCD/PLY 的 x 符号全部相反。现在反投影、
  轨道投影、轴标、HUD 与导出统一翻正；同一深度图的点云仍与校正 RGB 逐像素
  重合、画面不镜像，导出的 x 符号随之更正（下游按相机系读取的 x 会变号）。

## [2.1.3] - 2026-11-18

### Added
- 板端模式自动切换：连接 Orin 时通过 SSH 调用 SDK deb 的
  `sudo -n zscamera-mode tool`，把板子从 ROS `source:=local` 切到 UVDP 工具流；
  关闭窗口后调用 `auto-ros` 恢复 ROS，板端 idle timer（30 s 无客户端）兜底。
  链路断开时每 15 s 重试切 tool；板子重启/不可达（ssh rc=255/124）不计入
  失败，恢复后自动重连；只有板端缺脚本/无权限等确定性失败连续 3 次才停用。
- `--no-board-mode-switch`：关闭上述隐式切换；`--auto-start`/`--auto-stop`
  保留为显式开关，语义改为 `tool`/`auto-ros`。

### Changed
- `--auto-start`/`--auto-stop` 不再调用旧版 `orin_stream_start.sh`/
  `orin_stream_stop.sh`（UVDP v1 bridge，与 v2 客户端不兼容），改为
  `zscamera-mode`；无界面模式同样更新。

## [2.1.2] - 2026-11-17

### Fixed
- 重新构建发布包：2.1.1 的发布资产未包含 UVDP v2 直连代码，连接 ZSCamera SDK
  1.0.1 时会在 5 秒 HELLO 超时后被服务端断开；2.1.2 从 2.1.1 源码重新构建，
  连接日志应出现 `(UVDP v2)`。源码功能无变更。

## [2.1.1] - 2026-11-17

### Changed
- 点云相机坐标系改为 **X 左、Y 下、Z 前**（与 OpenCV/ROS 光学系一致，也是用户
  约定的相机系）：反投影、轨道投影、轴标、HUD、`camera_to_world` 换算以及
  PCD/PLY 导出全部统一到同一约定，界面点云与导出文件同系、左右不再镜像。
- 点云默认与“前视/重置”不再使用与 RGB 逐像素重合的平面点阵视角：打开后即
  正对场景的 **3D 透视前视**（近大远小、能看出纵深），前视/重置同样回到该
  视角。平面相机视角仅保留为内部投影实现（`CloudView.camera`），界面不再
  暴露；点云颜色仍取自校正 RGB。
- 点云画布左键**双击 = 重置**：回到 3D 前视并切回相机坐标系（轴标 X 朝左、
  Y 朝下、Z 指向屏幕内），同时清除已选中的点，避免 reset 后残留 HUD；与视图
  菜单“重置”行为一致。原双击适配视图改为该行为（`F` 键仍做适配）。
- 点云坐标面板改为只在点击选中点时显示：未选中（包括仅悬停）不再弹出 HUD，
  点云窗格保持干净；`Ctrl+C` 也只复制已选中点的坐标。
- Orin 数据源改走 UVDP v2：连接后立即发 `HELLO`（proto 2，带 CRC32C），按 64 字节
  头解析 `msg_type`/`stream_id`/`pixel_format`，深度支持 `u16_mm_zlib`（板端默认，
  768x512 从 768 KB 压到约 325 KB），META 改用 v2 的 `streams` + `calibration.data`，
  `left_K`/`right_K`/`depth_K` 在客户端按板端同款 P1/P2 缩放公式推导。v1 兼容解析
  路径移除。实测单客户端 left 30.4 / right 30.4 / depth 6.5 fps、6.2 MB/s。
- 修复拖动后点云“不是点云”的问题：此前旋转绕相机原点进行，点云转到侧面
  会被近平面裁掉、画面撕裂成斜切照片。现在一拖动就切到 CloudCompare 式
  轨道相机（围绕场景中心），`fit` 预先算好轨道参数，旋转后点云完整留在
  视野内（实测 768×512 深度旋转 0°→69°，可见点保持 100%）。
- 点云默认 3D 前视取景：按深度图尺寸与 12 万点显示预算（768×512 即
  stride=2）降采样，`fit` 按点云包围盒取景；RGBA 合并后走展平索引写入，
  768×512 深度单帧渲染约 15 ms。
- 修复光栅化颜色未随深度排序同步重排的问题：此前每个像素可能拿到另一个点
  的颜色，RGB 点云表现为彩色噪点。
- 点云视图重做（参考 CloudCompare）：实时画布改为透视轨道相机，支持左键旋转、
  右键/Shift 平移、滚轮缩放、双击重置，以及前视/顶视/右视/左视/等轴预设；
  新增深色渐变背景、地面网格、XYZ 轴标、可选 EDL 深度增强。
- 点云悬停/单击默认显示**世界系 XYZ（Z 上）**（米）与像素坐标：X 右、Y 前、
  Z 上，地面 Z=0；可在视图菜单切回相机系（X 左、Y 下、Z 前）。单击固定选中点、
  换帧后按采样像素续定位，`Ctrl+C` 复制当前 HUD 坐标，`Esc` 取消选中。
  PCD 导出仍保持相机系，避免破坏下游。
- 点云新增 RGB/深度伪彩配色切换（`C` 键或视图菜单），状态栏显示当前配色；
  校正彩色与深度尺寸不同时按深度像素直接映射取色，不再整帧 resize。
- 点云渲染拆分为共享核心 `pointcloud.py`（反投影/投影/光栅化）；实时画布用
  透视取景，`--snapshot` 拼图保留原正交缩放取景与点数，公式只维护一份。
- 光栅化越界像素不再裁剪到画布边界，消除边缘拖尾。
- 彩色画面显示板端原始分辨率（工具展示优先）；板端发布原始彩色
  （`color.rectified=false`）且 META 带 `calibration` 时，点云取色先按标定
  在客户端 remap 到深度校正网格（如 Thor 1920×1280 → 768×512），
  与板端 VPI 校正几何一致；板端已校正流仍直接取色。
- Orin 右目改为按已匹配左目时间戳配对（深度时间戳偏移时不再误取相邻
  立体对的右目）；预览左右目改用独立解码线程，深度三元组复用预览已解码
  的左目帧，消除 1920×1280 JPEG 串行/重复解码造成的帧率损失。
- Orin 深度预览与三元组解耦：链路丢弃左目帧时，深度窗格仍按裸深度包刷新；
  点云与录制继续使用严格配对的三元组。断开连接时等待预览/维护线程退出，
  避免 1920×1280 JPEG 解码过程中关闭程序触发 abort。
- 标定入口兼容新 SDK 的 `calibration.data` 包装布局（`P1/P2/K/D/R1/R2`
  在 `data` 内），旧 bridge 的平铺布局保持不变。

## [2.1.0] - 2026-11-11

### Added
- `--install-desktop` / `--uninstall-desktop`：AppImage 与 tar.gz 可在用户目录
  （`~/.local/bin`、`~/.local/share/applications`）安装启动器和桌面菜单项，
  不需要 root；deb 仍使用 `/usr/bin/zsviewer` 软链。
- 窗口标题和状态栏显示工具版本（`ZSViewer <ver> — <模式>`、`v<ver>`），
  便于现场确认客户端版本。

### Changed
- 移除「畸变矫正」开关：Orin/Thor 板端改为发布 VIC 硬件校正后的
  1920×1280 彩色流（深度仍为 768×512），工具与 ROS 直接使用板端校正帧，
  不再做客户端二次去畸变，显示/点云/录像几何保持一致。
- 预览缩放改用平滑（bilinear）滤波，消除 1920×1280 画面缩到窗格时的
  摩尔纹和锯齿；「存图」仍保存原始分辨率。
- 画面最大化时，主画面放大并保留边距，其余已开启画面缩为右侧竖排缩略图，
  点击缩略图的「□」可切换主画面。
- 不再默认连接固定 IP：`--host` 默认为空，启动后在界面输入 IP 并回车即可连接；
  无界面/旧界面模式仍要求显式 `--host`。
- 深度距离设置取消 10 m 上限，可直接输入更大的毫米值。
- 实时点云与快照共用同一投影/光栅化实现，保证与 RGB、深度图像方向一致。
- 标定参数默认从模组 Flash 自动读取；Flash 为空或读取异常时界面保持空白，
  不弹出错误、不影响其他功能。
- 连接状态区分链路与数据：只有收到板端 META 才显示「在线」；TCP 建链后 5 秒
  仍无数据会提示「已连接但无数据（检查 IP/端口/固件）」，避免连到错误 IP
  （如隧道/网关）时误判设备正常。

## [2.0.0] - 2026-11-09

### Added
- 独立仓库与 `src/zsviewer/` 包结构（按常量、采集、录制、快照、GUI 分层）。
- 内置 ffmpeg/ffprobe（BtbN LGPL，锁定 dated tag + SHA256）。
- Linux AppImage / deb / tar.gz 与 Windows Inno Setup / 便携 zip。
- venv 安装器改为消费 Release wheel，快捷方式名 `ZSViewer (Venv)`。
- `--version` 参数；冻结版用户数据目录（Linux `~/ZSViewer`、
  Windows `%LOCALAPPDATA%\ZSViewer`、便携 `exe_dir/data`）。
- CI（Linux 3.10/3.11 + Windows）与 tag 触发的 draft Release 流水线。

### Changed
- 单文件 `ZSViewer.tool` 重构为模块化 Python 包，不再提供旧单文件入口。
- PyQt5 改为惰性导入，`--help/--version/--no-gui` 不再依赖图形栈。
- 日志兼容无控制台窗口，并写入轮转文件。

## [1.0.0] - 2026-11-05

### Added
- RV1126B 双目 RGB-D 预览、深度、点云、拍照、数据集录像与网络 OTA。
- Orin 双目 RGB-D 采集（UVDP/TCP 9600）、自动启停流与 Flash 标定读写。
- 单文件版本与 Linux/Windows 安装脚本。
