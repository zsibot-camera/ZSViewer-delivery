# ZSViewer

统一 RGB-D 查看 / 录制 / 点云工具，支持 NVIDIA Jetson（Orin NX / AGX Thor）、
D-Robotics RDK S100P / S600 MCB 与 RV1126B 板端。

本仓库是 ZSViewer 的**独立交付仓库**，只存放交付文档与发布包，不包含源码历史。
源码在内部 GitLab（`camera/ZSViewer`）维护，本仓库不接受源码 PR。

当前版本：**2.1.7**（2026-12-30）。本版将“深度模型档位”切换控件从设备页移到
深度页底部；Orin、Thor、S100、S600、RV1126B 连接后统一在深度页显示（不支持切换
的平台保留禁用原因提示），设备页仅保留当前档位只读摘要。配套 ZSCamera SDK 1.0.6
（三档深度热切换、ROS 2 DDS `/calibration` 与档位服务）不变；最低板端 SDK 与
平台差异见下文“兼容性”。

## AI 一键安装

客户侧 AI 助手可直接阅读 [`AI-INSTALL.md`](AI-INSTALL.md)，按步骤选择资产、
校验并安装；人类用户按下面的“下载 / 安装”操作即可。

## 下载

从 [Releases](https://github.com/zsibot-camera/ZSViewer-delivery/releases) 下载当前版本：

| 平台 | 资产 |
|---|---|
| Linux | `ZSViewer-<v>-linux-x86_64.AppImage` / `ZSViewer-<v>-amd64.deb` / `ZSViewer-<v>-linux-x86_64.tar.gz` |
| Windows | `ZSViewer-<v>-windows-x64-setup.exe` / `ZSViewer-<v>-windows-x64-portable.zip` |
| 通用 | `zsviewer-<v>-py3-none-any.whl` / `zsviewer-<v>.tar.gz`（sdist） |
| 文档 | `AI-INSTALL.md` / `SHA256SUMS` |

每个 Release 附带 `SHA256SUMS`，下载后请校验：

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## 安装

- **deb**：`sudo apt install ./ZSViewer-<v>-amd64.deb`，安装后可直接运行 `zsviewer`。
- **AppImage**：`chmod +x ZSViewer-*.AppImage && ./ZSViewer-*.AppImage`。
- **AppImage / tar.gz 安装启动器**：运行一次
  `./ZSViewer-*.AppImage --install-desktop`（tar.gz 用解压目录里的
  `zsviewer-cli --install-desktop`）。只写用户目录 `~/.local/bin` 和
  `~/.local/share/applications`，不需要 root；`--uninstall-desktop` 可移除。
- **Windows 便携版**：解压后运行 `ZSViewer.exe`，数据写入 `data/`。
- **Windows 安装包**：普通用户安装到 `%LOCALAPPDATA%\Programs\ZSViewer`。
- **Python wheel**（Python 3.10+）：
  `python3 -m pip install ./zsviewer-<v>-py3-none-any.whl`，入口为 `zsviewer`
  与 `zsviewer-cli`。

## 运行

```bash
zsviewer                                  # GUI：在顶部输入设备 IP 并回车连接
zsviewer --src auto --host 192.168.1.100  # GUI：自动识别 Orin/Thor、S100、S600、RV1126B
zsviewer-cli --no-gui --host 192.168.1.100 --duration 10   # 无界面录制
zsviewer-cli --src s100 --host 192.168.1.100 --no-gui        # 手动指定 S100
zsviewer-cli --src s600 --host 192.168.1.100 --no-gui        # 手动指定 S600
zsviewer-cli --src orin --host 192.168.1.100 --depth-tier-get
zsviewer-cli --src orin --host 192.168.1.100 --depth-tier-set balanced
zsviewer-cli --version
```

Orin NX 深度档位支持 `light` / `balanced` / `performance`，可通过 GUI 深度页底部
“深度模型档位”下拉框或 CLI `--depth-tier-get`/`--depth-tier-set` 切换（所有平台
连接后控件位置一致；不支持热切换的平台禁用并显示原因；设备页仅保留当前档位只读
摘要；切换默认 30 s 超时，`--auto-start --auto-stop` 可自动切换板端工具流/ROS，
并在结束后恢复 ROS）。Orin Flash 标定通过“标定”页或 CLI `--calib-read` /
`--calib-write`（可选 `--calib-sync-sdk`）读写模组 UVC1 A/B slot，密码通过界面
填写或 `--pw-env` 指向环境变量传入，不进入 argv。

界面支持 RGB / 深度 / 点云多视图、画面最大化与缩略图排列、深度距离调节、拍照与数据集录像。
Orin/Thor/RV1126B 的彩色流由板端硬件校正，工具端不做二次去畸变；S100/S600 的
彩色流为板端原始输出（未校正），深度由板端 Horizon BPU 模型输出（`u16_mm_zlib`
毫米；S600 `s600_linktest.conf` 为 stub 占位值）。

## 设备连接

- 设备需运行 ZSCamera SDK 的板端服务，通过 UVDP（TCP，默认 9600）提供
  left / right / depth / meta 流。
- 支持 Orin NX、AGX Thor、S100、S600 与 RV1126B；具体可用流和标定来源以固件实际
  提供的服务为准。
- `--src auto` 通过 UVDP v2 空订阅 `HELLO` 的 `device.model` / `capabilities`
  自动识别：先按 `device.model` 中的 `S600` 判定 S600（S600 与 S100 能力列表相同，
  不能只靠 capabilities 区分），再按 `hb_dnn`/`jpu`/`bpu` 识别 S100，探测失败保持
  原 Orin 回退；也可用 `--src s600` / `--src s100` 显式指定。S600 右目晚到配对等待
  50 ms（时间戳容差 20 ms），避免板端 depth→left→right 顺序下误报 `right_missing`。
- Orin/Thor/RV1126B 标定参数默认从模组 Flash 读取；Flash 为空时界面留空，不影响
  其他功能。Orin NX 2.1.6+ 支持通过标定页/CLI 读写 Flash 并可选原子同步 SDK 配置
  JSON（生成备份）；需板端存在 `/home/nvidia/fh_ota_run/fh_protocol.py` 与
  `fh_transport.py`，以及板端 sudo 密码。
- S100/S600 标定由板端服务端 JSON 提供，禁用 Flash 标定读写（`--calib-read/
  --calib-write` 退出码 2）、网络 OTA、深度档位热切换与 Orin SSH 板端模式切换。
- S100 公开包不包含标定文件与 Horizon `.hbm` 模型；当前 S100 双目模组需先完成
  正式标定，未标定前深度/点云数值不能作为精度验收依据。
- S600 当前模组无正式标定，链路验证使用 `s600_linktest.conf`（深度为 stub 占位，
  不用于精度验收）；生产深度需 S600 原生 `.hbm` 模型与正式标定。S600 FSYNC 依赖
  板卡 MCU RTC PPS（`RTC_CTRL.PPSTRIGER_EN` 需运行时置位，重启丢失），详见
  ZSCamera SDK 包内 `docs/platform-s600.md`。经 USB ADB（约 18 MB/s）传输高码率
  可能因隧道带宽丢帧，正式验证请走以太网或降低 JPEG 质量。

### 兼容性

- 最低板端 SDK：S600 需 ZSCamera SDK 1.0.6（UVDP v2 + `s600` profile）；Orin NX
  深度档位 CLI 需 1.0.5+（`HELLO_ACK.capabilities` 含 `depth.model`）；ROS 2 DDS
  `/calibration` 与 `get_depth_tier`/`set_depth_tier` 需 1.0.6；S100 需 1.0.5；
  AGX Thor 沿用 1.0.4+；RV1126B 沿用原 WebConsole + RTSP/深度链路。
- Orin Flash 标定 GUI/CLI 需板端 `fh_protocol.py`/`fh_transport.py` 与 sudo 密码；
  S100/S600 使用服务端 JSON 标定，不支持该入口。
- Windows / Linux 资产（deb、AppImage、tar.gz、wheel/sdist、setup.exe、
  portable.zip）由同一 2.1.7 源码构建；Windows 资产由发布工作流生成并加入
  `SHA256SUMS`。

## 版本与支持

- 当前版本见 `VERSION`，变更见 `CHANGELOG.md`。
- 问题反馈请附：ZSViewer 版本、操作系统、设备型号/固件版本、复现步骤与日志。

## 开源与许可

- 本仓库只发布交付文档与二进制包，不包含源码；源码在内部 GitLab 维护。
- 二进制包含 PyQt5（GPLv3 或 Riverbank 商业许可），按 **GPLv3** 分发。
  Corresponding Source 获取方式见 [`SOURCE-OFFER.md`](SOURCE-OFFER.md)。
- 第三方组件与许可见 `NOTICE` 与包内 `licenses/`。

## 相关仓库

- [ZSCamera_sdk](https://github.com/zsibot-camera/ZSCamera_sdk) — 统一相机与双目深度 SDK、平台文档与发布包
- [nvidia-jetson-camera-drivers](https://github.com/zsibot-camera/nvidia-jetson-camera-drivers) — NVIDIA Jetson 相机驱动与深度 SDK
- [d-robotics-camera-drivers](https://github.com/zsibot-camera/d-robotics-camera-drivers) — D-Robotics RDK 相机驱动与 SDK
- RDK S100P / S600 MCB 板端部署与已知限制见 ZSCamera SDK 1.0.6 包内
  `docs/platform-s100.md`、`docs/platform-s600.md`。
