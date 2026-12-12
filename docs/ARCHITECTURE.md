# RID 系统架构设计

- 文档编号：RID-SYS-ARCH-001
- 版本：0.1
- 主控：ESP32-S31

## 1. 架构原则

- **双链路、同一数据模型**：广播链路与网络链路并行，使用统一 RID Snapshot。
- **法规 profile 独立**：GB、FAA Standard UA、FAA Broadcast Module、EU DRI 分开编码。
- **数据源可追溯**：每个字段携带 source、sample time、validity 和 accuracy。
- **实时任务隔离**：广播定时器不依赖 LTE、DNS、TLS 或文件系统响应。
- **飞控优先**：RID 不参与飞行控制闭环；飞控决定安全动作。
- **安全默认开启**：普通用户不能关闭运行中的识别发送或删除强制日志。

## 2. 系统框图

    飞控 / MAVLink 2 ─┐
    独立 GNSS + 1PPS ─┼─> 数据接入与源管理 ─> 统一 RID 数据模型
    遥控器 / GCS 位置 ─┘                              │
                                                     v
                                           法规 Profile / 字段映射
                                             /       |       \
                                            v        v        v
                                       BLE 广播  Wi-Fi 广播  网络队列
                                                               |
                                                               v
                                                          LTE Cat.1 bis

    防拆/电源/温度检测 ─> 健康与安全监督 ─> 状态机 ─> 飞控状态/告警 + LED/蜂鸣器
    统一 RID 数据模型 ─> 滚动日志 / 事件日志
    授权配置 APP / 工厂工具 ─> 身份与配置安全管理 ─> 数据模型和法规 Profile

## 3. 硬件组成

| 子系统 | 功能 | 主要接口 |
|---|---|---|
| ESP32-S31-WROOM-1U | 主控、BLE、Wi-Fi、协议处理、安全功能 | UART/SPI/GPIO/USB |
| LTE Cat.1 bis 模组 | 网络式 RID 上报 | UART/USB、SIM/eSIM、LTE 天线 |
| GNSS 接收机 | 独立定位、UTC、1PPS、备用数据源 | UART、1PPS、GNSS 天线 |
| 外部 NOR Flash | 运行日志、离线发送队列 | SPI/QSPI |
| 电源管理 | 宽压输入、3.8 V modem rail、3.3 V MCU rail | 电源输入、ADC |
| 状态指示 | 运行/故障/网络/篡改状态 | LED、蜂鸣器 |
| 防拆检测 | 外壳开启、安装脱离、封签回路 | GPIO/ADC |
| 天线系统 | BLE/Wi-Fi、LTE、GNSS | 2.4 GHz、LTE、GNSS RF |

## 4. 软件分层

    Application
      RID State Machine
      Profile Manager (GB / FAA / EU)
      Flight Data Aggregator
      Network Session Manager
      Health & Tamper Supervisor
      Configuration / OTA Manager

    Protocol
      Normalized RID Snapshot
      GB 46750 Encoder
      ASTM / OpenDroneID Adapter
      EU DRI Adapter
      BLE Advertisement Packer
      Wi-Fi Broadcast Packer
      UOM Network Adapter (official interface pending)

    Services
      Persistent TX Queue
      Flight Log Store
      Time Service
      Identity & Credential Store
      Diagnostics / Event Log
      Firmware Update Service

    Drivers / HAL
      ESP32-S31 Wi-Fi / BLE
      UART / MAVLink
      GNSS / PPS
      LTE Modem
      SPI NOR
      Power / ADC
      Tamper / LED / Buzzer

## 5. 核心数据流

### 5.1 数据接入

1. FC UART 解析 MAVLink 2 数据，校验帧、system/component ID、消息时间戳。
2. 独立 GNSS 接收机输出位置、地速、航迹角、UTC、精度和 1PPS。
3. GCS/遥控器通过明确的消息接口提供操控站位置；不得以飞行器位置代替。
4. Source Manager 对每个数据源执行新鲜度、有效位、精度和一致性检查。
5. 生成统一 RIDSnapshot，所有发送链路使用同一份带时间戳的数据快照。

### 5.2 广播链路

- 由高优先级周期任务按 1 Hz 或更快节拍运行。
- 每个 tick 读取最新完整快照，选择 profile，生成完整报文并交给 BLE/Wi-Fi driver。
- 若快照字段无效，使用 profile 规定的 unknown 编码，不复用过期位置伪装实时位置。
- 广播失败计数、射频状态和实际发送时间写入健康监测。

### 5.3 网络链路

- 网络任务独立于广播任务。
- 发送前将 RID 样本写入持久化队列；服务端确认后标记完成。
- 断网时队列保留；重连后按官方接口要求重传。
- 对同一采样样本使用稳定消息 ID，防止重传产生重复飞行样本。
- UOM Adapter 只封装已取得的官方报文与鉴权规则；当前不预设私有字段或 URL。

### 5.4 日志链路

- Flight Log 与 Network TX Queue 分区或逻辑隔离，避免重传队列耗尽日志空间。
- Flight Log 建议 1 Hz 记录；关键事件立即追加。
- 每条记录包含序号、时间、快照、数据源状态、链路结果和 CRC。
- 采用追加写、分段校验、掉电恢复；普通 APP 不开放删除命令。

## 6. 数据源优先级与降级

建议默认优先级（可按飞控平台调整）：

1. 飞控提供且有效的融合位置/速度（与飞控导航解算保持一致）。
2. 独立 GNSS 的有效位置/速度。
3. 若两者均不可用，按 profile 编码为未知并置位故障，不允许无限期保持旧位置。

位置源选择不等于对数据做盲目融合。若 FC 与独立 GNSS 差异超过阈值，记录 POSITION_SOURCE_MISMATCH，依据两侧精度、年龄和健康状态选择单一可信源。

起飞点在满足定位质量门限时锁存。操控站位置必须来自 GCS/遥控器或适用规则允许的替代位置。

## 7. 状态机

| 状态 | 含义 | 主要行为 |
|---|---|---|
| BOOT | 上电初始化 | 加载安全配置、初始化硬件 |
| SELF_TEST | 自检 | 检查存储、GNSS、广播、LTE、防拆、时钟 |
| UNBOUND | 未完成身份绑定 | 仅允许受控配置/工厂测试，不作为已合规设备运行 |
| READY_GROUND | 已绑定、地面待命 | 监测飞控和移动状态，准备广播/网络 |
| ACTIVE | 运行识别活动 | 持续广播、网络发送、记录日志 |
| DEGRADED | 部分链路/数据源降级 | 保持可用链路，告警并记录故障 |
| RID_FAIL | 关键 RID 功能失效 | 输出飞控联锁/告警状态 |
| TAMPERED | 防拆触发 | 锁定身份状态、记录事件、按要求上报 |
| MAINTENANCE | 授权维护 | 受控诊断和签名升级，不开放关闭运行识别的绕过路径 |

状态转换需由明确事件驱动，不允许通过 APP 指令直接将 ACTIVE 切换为 DISABLED。

## 8. 故障处置矩阵

| 故障 | RID 行为 | 飞控接口建议 |
|---|---|---|
| 上电时身份未绑定 | 不进入 READY | 禁止起飞 |
| 自检发现广播不可用 | RID_FAIL，告警 | 禁止起飞 |
| 飞行中广播失败 | 持续尝试恢复、记录、告警 | 依据法规/飞控安全策略执行悬停、返航或降落 |
| LTE 断网 | 本地广播继续、缓存网络数据 | 网络降级告警，不阻塞飞行控制 |
| GNSS 失锁 | 切换有效数据源；无有效源则按协议发 unknown | 导航故障由飞控处理 |
| FC UART 断开 | 使用独立 GNSS 维持可用字段，状态降级 | 告警；不由 RID 直接操纵飞行 |
| 日志存储故障 | 置关键故障并告警 | 起飞前按适用规则禁止起飞 |
| 防拆触发 | 写入安全事件、锁定绑定、尝试上报 | 维护/重新绑定流程 |
| 电压跌落 | 掉电保护，必要时写入最后事件 | 不得复位干扰飞控 |

## 9. 时间与调度

- GNSS UTC + 1PPS 为首选绝对时间源。
- 网络授时只作为辅助，不能在没有误差评估的情况下覆盖高质量 GNSS 时间。
- 广播与网络消息使用同一采样时刻；编码时不得把发送时刻冒充测量时刻。
- 内部数据采集目标 5–10 Hz；法规最小发送节拍 1 Hz。
- 广播任务最高优先级；数据汇聚次之；网络、日志和 APP 通信不得阻塞广播。

## 10. 安全边界

- 私钥不以明文保存在可导出的普通文件系统中。
- 设备身份和用户登记字段分开存储，变更需授权。
- OTA 必须验签并防回滚。
- 防拆事件具备单调计数/锁存机制，掉电重启不能自动清除。
- 日志读取应有权限控制，导出文件需包含设备身份、时间范围和完整性校验。
