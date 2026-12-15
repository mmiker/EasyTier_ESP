# EasyTier_ESP 编译与部署记录（脱敏版）

本文记录一次将 EasyTier 的 ESP32 客户端组件
[`easytier-esp`](https://cnb.cool/myqfeng/qteasytier/easytier-esp)（v0.1.0，commit `e75c08a`，LGPL-3.0）
在 Windows + ESP-IDF 6.1.1 环境下编译、烧录并接入 EasyTier 网络的完整过程与排障结论。
**所有 WiFi 凭据、EasyTier 网络名/密钥、私有 IP 与节点地址均已脱敏。**

## 1. 环境

| 项目 | 说明 |
| --- | --- |
| 目标板 | ESP32-S3-N16R8（16 MB Flash、8 MB PSRAM，WiFi 2.4 GHz），板载 CH343 USB 转串口（COM3） |
| 上位机 | Windows；ESP-IDF v6.1.1（`esp-15.2.0_20251204` 统一工具链）；原有的 v5.2.2 仅用于对照实验 |
| 组件工程 | 克隆自上游仓库，C++20，唯一公开 API 为 `et::Inst`（RAII，TOML 配置） |
| 网络 | ESP 通过 2.4 GHz WiFi 接入局域网；上位机运行 EasyTier（QtEasyTier / qtet-daemon） |

## 2. ESP-IDF 环境准备

- 原机仅有 ESP-IDF v5.2.2，不满足组件 `>= 6.1` 要求；安装官方源码包 **v6.1.1**。
- GitHub 直连不稳定，安装工具链时设置乐鑫镜像变量后再执行 `install.bat esp32s3`：

```bat
set IDF_TOOLS_PATH=D:\Espressif
set IDF_GITHUB_ASSETS=dl.espressif.com/github_assets
cd /d <IDF_DIR>
install.bat esp32s3
```

- 注意不要同时启动两个 `idf_tools.py install` 进程（会互相抢占下载文件导致反复卡住）。
- 编译前用 `export.bat` 激活环境；IDF 6.1 统一工具链下 `tools/check_stack_usage.py` 默认查找
  `xtensa-esp32s3-elf-objdump`，需要改用 `xtensa-esp-elf-objdump(.exe)` 的副本才能读取 `.su` 数据。

## 3. 编译

```bat
set IDF_TOOLS_PATH=D:\Espressif
cd /d D:\Espressif\frameworks\esp-idf-v6.1.1 && export.bat
cd /d <PROJECT_DIR>
idf.py set-target esp32s3
idf.py build
```

| 构建形态 | 固件大小 | 说明 |
| --- | --- | --- |
| 无 `main/easytier.toml`（仅 WiFi 示例路径） | 0xCE1C0 = 844,224 B | 仓库默认状态；组件零错误零警告 |
| 内嵌 `main/easytier.toml`（完整组网路径） | 0xE5420 = 939,040 B | 验证 `EMBED_TXTFILES`、配置解析与组网路径可正常链接 |

本板配置修正（写入被 `.gitignore` 忽略的本机 `sdkconfig`）：

- Flash 容量由默认 2 MB 改为 **16 MB**（板子实际为 16 MB，否则启动告警 `Detected size(16384k) larger than ...`）。
- 分区表改为 `single_app_large`，app 分区 0x177000（约 1.53 MB），带 TOML 时余量约 39%。

任务栈静态检查（`idf.py -DEASYTIER_STACK_USAGE=ON build`）结果：

| 任务 | 预算 (B) | 最坏帧 (B) | 最大单帧 (B) |
| --- | --- | --- | --- |
| io | 6144 | 64 | ~2 KiB |
| data | 8192 | 64 | ~2.1 KiB |
| proto | 10240 | 64 | 4,624（`run_proto_task`） |

> 构建会自动把 `dependencies.lock` 里的 IDF 版本从 6.1.0 更新到 6.1.1；提交前用
> `git checkout -- dependencies.lock` 还原，保持工作树干净。

## 4. 宿主侧离线验证

在没有上板前先做了宿主机侧协议/配置验证（临时程序，未放进仓库）：

- 70 项检查全部通过：TOML 解析/校验（MTU 越界、类型错误、非法 peer/IPv6、未知字段忽略、NUL 处理）、
  结构校验、IPv4/CIDR 工具、`PeerManagerHeader` 16 字节线格式、端序、protobuf varint/未知字段/截断检测、
  握手四种结果（Ok / SharedNode / SelfPeer / DigestMismatch）、Ping/Pong。
- 加密与密钥派生：用 Rust 标准库 `DefaultHasher`（SipHash-1-3）生成黄金向量，组件的
  `SipHash13`、`derive_key_128`、`secret_digest` 输出 11/11 行完全一致。
- 对照上游 EasyTier 源码核对协议常量：握手 MAGIC/VERSION、`HandshakeRequest` 字段号、
  `RpcPacket`、路由同步消息字段与 packed 语义一致。

## 5. 烧录与首次启动

```bat
idf.py -p COM3 flash
idf.py -p COM3 monitor
```

首次带配置启动后即可看到：

```
I (417) et_example: EasyTier-ESP example starting
I (597) et_example: config: instance=... hostname=... network=<NETWORK_NAME>
I (607) ET.NETIF: virtual netif up: ip=... prefix=24 mtu=1380
I (627) et_example: easytier started, peer_id=...
... wifi:connected with <WIFI_SSID> ...
I (3597) et_example: got ip: <ESP_LAN_IP>
I (5017) ET.TASKSe.PROTO: slot 0 tcp connected (gen=2)
I (5237) ET.TASKSe.PROTO: handshake ok, peer=...
I (5237) ET.TASKSe.PROTO: network ready: 3 reachable peer(s)
I (5237) et_example: network ready, virtual ip=<ESP_VIP>/24
I (15167) et_example: status: state=ready ... direct=1 routes=4 dropped=0 err=0x0
```

## 6. 关键排障记录

### 6.1 上电后反复 Brownout（欠压复位）

**现象**：板子启动到 `phy_init` 射频初始化瞬间就复位，形成约 0.5 s 一次的重启环：

```
I (498) phy_init: phy_version ...
W (498) phy_init: failed to load RF calibration data (0x1102), falling back to full calibration
E BOD: Brownout detector was triggered
```

**排查实验**：

| 实验 | 结果 |
| --- | --- |
| 默认 BOD 档位 7（ESP32-S3 上 7 = **2.44 V，是最低/最宽松档**，不是最高） | 仍复位 |
| 档位 5（2.67 V） | 仍复位 |
| 关闭软件 BOD | 触发硬件 `rst:0xf (BROWNOUT_RST)`，仍复位 |
| 官方 `wifi/getting_started/station` 例程（IDF 6.1.1 与 5.2.2 各一份） | 同样复位（16/17、14/15 次） |
| 关闭 RF 校准（`ESP_PHY_RF_CAL_NONE` 无效，空 `phy_init` 分区会强制全量校准）、降 TX 功率、CPU 80 MHz、关 USB PHY | 均无效 |

**结论**：射频上电瞬间 3.3 V 轨被拉低到 2.44 V 以下，是板子供电问题而非固件/组件问题。
**解决**：改为**两路 USB Type-C 同时供电**后不再欠压，WiFi 正常连接并写入校准数据。

### 6.2 公共共享节点只通控制面不通数据面

**现象**：ESP 连接到某公共共享节点（shared node）后握手成功、OSPF 路由同步正常
（`shared node handshake ok ... (relay)`、`state=ready routes=5`、`dropped=0`），但主机 ping 虚拟 IP 100% 丢包，
ESP 侧抓日志显示根本没有收到入站 `Data` 帧。

**隔离方法**：

1. 临时在 ESP 的 I/O 与数据面加日志（验证后已全部还原），确认入站 Data 帧为 0。
2. 用本机 QtEasyTier 自带 FFI 起两个**纯上游 Rust 客户端**节点，只连接该公共节点并互 ping：同样 0/4；
   换成另一个公共共享节点后同一对节点 4/4 通（平均 62 ms）。
3. 把 ESP 的 peer 换到实测可中继的公共共享节点后，主机 ping 立即通，日志出现完整
   `rx frame Data → DeliverLocal → netif out → 回复` 流程。

**结论**：该公共节点不转发数据（或策略限制），组件本身没问题。换用可中继的公共节点即可。

### 6.3 局域网直连

为进一步降低延迟与外部依赖，在上位机局域网内提供直连入口：

1. 临时通过 QtEasyTier daemon 的 FFI 起了一个带监听的本地节点验证通过后删除。
2. 给 QtEasyTier 主实例加监听：
   - `easytier-config.toml` 顶层加 `listeners = ["tcp://0.0.0.0:11010"]`；
   - 同时注意 GUI 启动实际读取的是 `qtet-daemon.sock.json` 里持久化的 base64 `cfg_str`，
     需同步在该 TOML 文本中加上同一行，再重启 QtEasyTier（改前已做备份）。
3. ESP 的 `main/easytier.toml` 配置双入口：局域网主机 `tcp://<LAN_HOST_IP>:11010` 为主，
   公共共享节点 `tcp://<PUBLIC_SERVER>:11010` 兜底。

**验证结果**：

- 主实例监听 `0.0.0.0:11010`；ESP `slot 0` 同网络握手成功（`handshake ok, peer=<HOST_PEER_ID>`），
  `slot 1` 连公共节点作兜底；`state=ready direct=2 routes=6 dropped=0`。
- 主机侧看到 ESP 从 Wi-Fi 地址直连：`remote=tcp://<ESP_LAN_IP>:<port> net=<NETWORK_NAME>`，
  路由 `esp32-s3 / <ESP_VIP>/24 next_hop=... cost=1`。
- 主机 ping `<ESP_VIP>`：全部成功，0 丢失。

**延迟说明**：实测 RTT 约 38–160 ms 且有周期性波动，与 WiFi AP beacon interval（102.4 ms）吻合，
是 ESP32 WiFi 默认 modem-sleep 所致。若在应用中需要更低延迟，可在连上 WiFi 后调用
`esp_wifi_set_ps(WIFI_PS_NONE);`（功耗会上升）。

## 7. 最终配置示例（脱敏）

`main/easytier.toml`（该文件被 `.gitignore` 忽略，**不要提交到仓库**）：

```toml
instance_name = "esp32-demo"
hostname = "esp32-s3"
ipv4 = "10.144.144.10/24"

[network_identity]
network_name = "<NETWORK_NAME>"
network_secret = "<NETWORK_SECRET>"

[[peer]]
uri = "tcp://<LAN_HOST_IP>:11010"

[[peer]]
uri = "tcp://<PUBLIC_SERVER>:11010"

[flags]
mtu = 1380
enable_encryption = true
```

WiFi 凭据通过 `idf.py menuconfig` 写入 Kconfig `EXAMPLE_WIFI_SSID` / `EXAMPLE_WIFI_PASSWORD`
（同样落在被忽略的 `sdkconfig` 中）。修改 `main/easytier.toml` 后必须重新执行
`idf.py reconfigure`（`main/CMakeLists.txt` 在配置阶段判断文件是否存在并 `EMBED_TXTFILES`）。

## 8. 复现步骤速查

```bat
:: 1) 环境
set IDF_TOOLS_PATH=D:\Espressif
cd /d <IDF_DIR> && export.bat
cd /d <PROJECT_DIR>

:: 2) 配置（WiFi 用 menuconfig，EasyTier 用 main/easytier.toml）

:: 3) 构建并烧录（不自动打开串口监控）
idf.py set-target esp32s3
idf.py reconfigure
idf.py build
idf.py -p COM3 flash
idf.py -p COM3 monitor
```

预期日志流程：`EasyTier-ESP example starting` → `virtual netif up` → `easytier started` →
WiFi 连接并拿到 IP → `got ip` → `tcp connected` → `handshake ok` / `shared node handshake ok` →
`network ready` → 每 10 秒一行 `status: state=ready ... dropped=0`。

## 9. 结论

- `easytier-esp` v0.1.0 在 ESP-IDF v6.1.1 / ESP32-S3-N16R8 上编译通过（零警告零错误），
  烧录、启动、WiFi 连接、握手、OSPF 路由同步、AES-GCM 数据面、虚拟网卡 ping 全部验证通过。
- 上板验证中的两个卡点均为环境/网络侧问题：板卡射频峰值电流导致欠压（需可靠供电），
  以及某个公共共享节点不中继数据（换可用节点或局域网直连）。
- 经验：凭据只写入 `.gitignore` 忽略的 `main/easytier.toml` 与 `sdkconfig`，仓库保持干净。
