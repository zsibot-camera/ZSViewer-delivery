# ZSViewer

统一 RGB-D 查看 / 录制 / 点云工具，支持 NVIDIA Jetson（Orin NX / AGX Thor）、
D-Robotics RDK S100P 与 RV1126B 板端。

本仓库是 ZSViewer 的**独立交付仓库**，只存放交付文档与发布包，不包含源码历史。
源码在内部 GitLab（`camera/ZSViewer`）维护，本仓库不接受源码 PR。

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
zsviewer --src auto --host 192.168.1.100  # GUI：自动识别 Orin/Thor、S100、RV1126B
zsviewer-cli --no-gui --host 192.168.1.100 --duration 10   # 无界面录制
zsviewer-cli --src s100 --host 192.168.1.100 --no-gui        # 手动指定 S100
zsviewer-cli --version
```

界面支持 RGB / 深度 / 点云多视图、画面最大化与缩略图排列、深度距离调节、拍照与数据集录像。
Orin/Thor/RV1126B 的彩色流由板端硬件校正，工具端不做二次去畸变；S100 的彩色流为
板端原始输出（未校正），深度由板端 Horizon BPU 模型输出（`u16_mm_zlib` 毫米）。

## 设备连接

- 设备需运行 ZSCamera SDK 的板端服务，通过 UVDP（TCP，默认 9600）提供
  left / right / depth / meta 流。
- 支持 Orin NX、AGX Thor、S100 与 RV1126B；具体可用流和标定来源以固件实际提供的
  服务为准。
- `--src auto` 通过 UVDP v2 空订阅 `HELLO` 的 `device.model` / `capabilities`
  自动识别 S100（`hb_dnn`/`jpu`/`bpu`），探测失败保持原 Orin 回退；也可用
  `--src s100` 显式指定。
- Orin/Thor/RV1126B 标定参数默认从模组 Flash 读取；Flash 为空时界面留空，不影响
  其他功能。S100 标定由板端服务端 JSON 提供，禁用 Flash 标定读写、Orin SSH
  板端模式切换、网络 OTA 与深度档位热切换；2.1.5 适用于 ZSCamera SDK 1.0.5。
- S100 公开包不包含标定文件与 Horizon `.hbm` 模型；当前 S100 双目模组需先完成
  正式标定，未标定前深度/点云数值不能作为精度验收依据。

## 版本与支持

- 当前版本见 `VERSION`，变更见 `CHANGELOG.md`。
- 问题反馈请附：ZSViewer 版本、操作系统、设备型号/固件版本、复现步骤与日志。

## 开源与许可

- 本仓库只发布交付文档与二进制包，不包含源码；源码在内部 GitLab 维护。
- 二进制包含 PyQt5（GPLv3 或 Riverbank 商业许可），按 **GPLv3** 分发。
  Corresponding Source 获取方式见 [`SOURCE-OFFER.md`](SOURCE-OFFER.md)。
- 第三方组件与许可见 `NOTICE` 与包内 `licenses/`。

## 相关仓库

- [ZSCamera_sdk](https://github.com/zsibot-camera/ZSCamera_sdk) — 统一相机与双目深度 SDK
- [nvidia-jetson-camera-drivers](https://github.com/zsibot-camera/nvidia-jetson-camera-drivers) — NVIDIA Jetson 相机驱动与深度 SDK
- [d-robotics-camera-drivers](https://github.com/zsibot-camera/d-robotics-camera-drivers) — D-Robotics RDK 相机驱动与 SDK
- [RDK S100P 平台文档](https://github.com/zsibot-camera/ZSCamera_sdk/blob/main/docs/platform-s100.md) — S100 板端部署与已知限制
