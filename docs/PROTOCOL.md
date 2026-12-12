# RID 协议与数据模型

- 文档编号：RID-SYS-PROTO-001
- 版本：0.1
- 重点：GB 46750-2025 数据包、字段编码、国际 profile 分离。

## 1. 设计原则

1. 先生成规范化 RIDSnapshot，再按地区 profile 编码。
2. 不把法规字段模型与 BLE/Wi-Fi/LTE 传输实现耦合。
3. 所有动态字段保留测量时间、数据来源、有效性和精度。
4. 未知/无效字段必须使用相应协议规定的 unknown 编码，禁止用 stale 值冒充实时值。
5. 中国 GB 46750、FAA Standard UA、FAA Broadcast Module、EU DRI 是不同 profile，不能用一个 payload 代替全部市场要求。

## 2. 规范化数据模型

逻辑数据结构建议如下（仅用于内部模型，不是任何监管链路的线上报文）：

    identity:
      module_serial: manufacturer-assigned
      uas_product_id: GB/T 41300 identifier
      uas_registration_mark: registration suffix
      operator_id: market-specific
      uas_category: micro | light | small | medium | large
      operation_category: open | specific | certified | undefined

    position:
      latitude_deg: number
      longitude_deg: number
      geodetic_altitude_m: number
      relative_altitude_m: optional number
      barometric_altitude_m: optional number
      ground_speed_mps: number
      track_deg_true: number
      vertical_speed_mps: number
      coordinate_system: WGS84 | CGCS2000
      horizontal_accuracy_m: optional number
      vertical_accuracy_m: optional number
      speed_accuracy_mps: optional number

    remote_station:
      position_type: takeoff | remote_station
      latitude_deg: optional number
      longitude_deg: optional number
      geodetic_altitude_m: optional number

    flight:
      state: ground | airborne | emergency
      emergency: boolean
      sample_time_unix_ms: integer
      time_accuracy_ms: optional number

    quality:
      source: fc | gnss | gcs
      valid: boolean
      age_ms: integer
      flags: list

## 3. 中国 GB 46750-2025 报文格式

### 3.1 数据包头

| 字段 | 长度 | 说明 |
|---|---:|---|
| 数据类型 | 1 byte | 固定 0xFF |
| 版本号 | 1 byte | 标准描述高 3 bit 固定 001；低位版本取值描述需结合标准原文进一步核实 |
| 数据长度 | 1 byte | 数据内容项长度，1–200 |
| 数据标识 | 3+N bytes | 内容标志位；扩展位指示后续标识字节 |
| 数据内容项 | 可变 | 按标识位顺序依次编码 |

**版本字段待澄清项**：标准表 1 对版本号写明高 3 位固定为 001，同时将后续位的有效值描述为 0–63；按 1 byte 中剩余 5 bit 的数学范围只能表示 0–31。实现前必须以标准正式解释或主管部门发布的补充协议确认，不在固件中猜测或硬编码有歧义的编码。

### 3.2 数据标识位

每个标识字节最高位对应本组第一个数据项，最低位为扩展标志位。

| 标识字节 | 位 | 数据项 | 必选 |
|---|---|---|---|
| 第 1 字节 | 0x80 | 001 唯一产品识别码 | M |
| 第 1 字节 | 0x40 | 002 实名登记标志 | M |
| 第 1 字节 | 0x20 | 003 运行类别 | O |
| 第 1 字节 | 0x10 | 004 无人机分类 | M |
| 第 1 字节 | 0x08 | 005 遥控站位置类型 | M |
| 第 1 字节 | 0x04 | 006 遥控站位置 | M |
| 第 1 字节 | 0x02 | 007 遥控站高度 | M |
| 第 1 字节 | 0x01 | 后续标识字节 | 扩展 |
| 第 2 字节 | 0x80 | 008 无人机位置 | M |
| 第 2 字节 | 0x40 | 009 航迹角 | M |
| 第 2 字节 | 0x20 | 010 地速 | M |
| 第 2 字节 | 0x10 | 011 相对高度 | O |
| 第 2 字节 | 0x08 | 012 垂直速度 | O |
| 第 2 字节 | 0x04 | 013 大地高度 | M |
| 第 2 字节 | 0x02 | 014 气压高度 | O |
| 第 2 字节 | 0x01 | 后续标识字节 | 扩展 |
| 第 3 字节 | 0x80 | 015 运行状态 | M |
| 第 3 字节 | 0x40 | 016 坐标系类型 | M |
| 第 3 字节 | 0x20 | 017 水平精度 | M |
| 第 3 字节 | 0x10 | 018 垂直精度 | M |
| 第 3 字节 | 0x08 | 019 速度精度 | M |
| 第 3 字节 | 0x04 | 020 时间戳 | M |
| 第 3 字节 | 0x02 | 021 时间戳精度 | M |
| 第 3 字节 | 0x01 | 后续标识字节 | 扩展 |

M = 必选，O = 可选。数据内容必须严格按照已置位数据标识的顺序发送。

### 3.3 数据项编码表

下表是编码器实现基线。长度、字节序、缩放和 unknown 值均应以 GB 46750-2025 表 3 为准。

| ID | 字段 | 长度 | 编码与单位 | 不可用值/说明 |
|---:|---|---:|---|---|
| 001 | 唯一产品识别码 | 20 B | ASCII 字节串，按标准定义顺序发送 | 2024-01-01 前生产且无产品识别码的机型按标准以序列号填充 |
| 002 | 实名登记标志 | 8 B | ASCII，实名登记号码后 8 位 | 未填写以 NULL 填充 |
| 003 | 运行类别 | 1 B | 0 未定义；1 开放；2 特定；3 审定 | 4–15 预留 |
| 004 | 无人机分类 | 1 B | 0 微型；1 轻型；2 小型；3 中型；4 大型 | 5–15 预留 |
| 005 | 遥控站位置类型 | 1 B | 0 起飞点；1 遥控站 | 2–15 预留 |
| 006 | 遥控站位置 | 8 B | 小端；经度 int32 ×10⁷，纬度 int32 ×10⁷ | 不可用按标准 0xFFFFFFFF |
| 007 | 遥控站高度 | 2 B | 小端；(高度 m + 1000) × 2，0.5 m 分辨率 | 0 |
| 008 | 无人机位置 | 8 B | 小端；经度 int32 ×10⁷，纬度 int32 ×10⁷ | 不可用按标准 0xFFFFFFFF |
| 009 | 航迹角 | 2 B | 小端；真北顺时针，角度 ×10，0.1° | 0xFFFF |
| 010 | 地速 | 2 B | 小端；m/s ×10，0.1 m/s | 0xFFFF |
| 011 | 相对高度 | 2 B | 小端；(高度 m + 9000) × 2，0.5 m | 0 |
| 012 | 垂直速度 | 1 B | 最高位表示下降方向；幅值 ×2，0.5 m/s | 0xFF |
| 013 | 大地高度 | 2 B | 小端；(高度 m + 1000) × 2，0.5 m | 0 |
| 014 | 气压高度 | 2 B | 小端；(高度 m + 1000) × 2，0.5 m | 0 |
| 015 | 运行状态 | 1 B | 0 未报告；1 地面；2 空中；3 紧急；4 RID 失效非紧急；5 RID 失效且紧急 | 6–15 预留 |
| 016 | 坐标系类型 | 1 B | 0 WGS-84；1 CGCS2000 | 2–15 预留 |
| 017 | 水平精度 | 1 B | 95% 置信度的 NACp 对应等级 | 0 未知/≥18.52 km |
| 018 | 垂直精度 | 1 B | 95% 置信度的 GVA 对应等级 | 0 未知/≥150 m |
| 019 | 速度精度 | 1 B | 95% 置信度的 NACv 对应等级 | 0 未知/≥10 m/s |
| 020 | 时间戳 | 6 B | Unix 时间，毫秒，小端 uint48 | 0 |
| 021 | 时间戳精度 | 1 B | 0 >0.5 s/未知；1 ≤0.5 s；…；8 ≤10 ms | 9–15 预留 |

### 3.4 精度等级编码

- 水平精度（95%）：0 未知/≥18.52 km；1 <18.52 km；2 <7.41 km；3 <3.70 km；4 <1852 m；5 <926 m；6 <556 m；7 <185 m；8 <92.6 m；9 <30 m；10 <10 m；11 <3 m；12 <1 m。
- 垂直精度（95%）：0 未知/≥150 m；1 <150 m；2 <45 m；3 <25 m；4 <10 m；5 <3 m；6 <1 m。
- 速度精度（95%）：0 未知/≥10 m/s；1 <10 m/s；2 <3 m/s；3 <1 m/s；4 <0.3 m/s。
- 时间戳精度：0 >0.5 s/未知；1 ≤0.5 s；2 ≤0.4 s；3 ≤0.3 s；4 ≤0.2 s；5 ≤0.1 s；6 ≤50 ms；7 ≤20 ms；8 ≤10 ms。

### 3.5 编码实现约束

- 所有数值编码前检查 NaN、Inf、越界和无效标志。
- 经纬度必须明确经度在前、纬度在后；负经纬度使用有符号数编码。
- 高度必须明确参考面，不能混用大地高度、气压高度和起飞点相对高度。
- 航迹角使用真北顺时针，不可将机头航向直接当作地面航迹角。
- 地速与垂直速度单位统一为 m/s。
- 时间戳为 Unix 毫秒，不是毫秒计数器或 UTC 字符串。
- 数据标识位、长度和内容项必须一致；解码器发现不一致时拒绝报文并记录错误。
- 对完整报文建立黄金测试向量；至少覆盖正常值、负经纬度、边界值、unknown、扩展位和截断报文。

## 4. 广播承载

### 4.1 中国 GB Profile

GB 46750-2025 要求至少使用 BLE 5.0 及以上广播模式或 Wi-Fi 广播模式之一。产品架构目标为两种都实现，实际发射功率、方向图和接收性能以分类要求及实验室测量为准。

- BLE：优先评估 BLE 5 Extended Advertising，以单次完整承载标准报文；必须验证接收端兼容性和真实广播 payload 长度。
- Wi-Fi：评估符合标准定义的 Wi-Fi 广播承载方式；具体使用 Beacon/其他管理帧方式必须验证芯片 SDK 能力、接收端兼容性和监管认可。
- 不得仅因 SoC 支持 Wi-Fi 6/BLE 5.4 就认为协议已实现；协议封装、广播 API 和接收端兼容性均需验证。

### 4.2 美国 ASTM / FAA Profile

ASTM F3411-22a 定义广播和网络 Remote ID 的消息格式、传输方法及性能要求。FAA Part 89 引用相应广播规范。实现时应使用经许可获取的标准全文和合适的协议实现进行逐字段验证。

必须将以下 profile 分开：
- FAA Standard UA：包括控制站位置和高度、UA 位置和高度、速度、时间标记、紧急状态等。
- FAA Broadcast Module：包括模块序列号、UA 位置和高度、速度、起飞点位置和高度、时间标记等。

不得把 GB 报文直接塞进 ASTM 广播帧，也不得将 Standard UA 字段集合误用到 Broadcast Module。

### 4.3 欧盟 Direct RID Profile

按照 EU 2019/945 和适用的 EN 4709-002 要求实现。至少支持操作者注册信息、唯一序列号、时间、位置、高度、航迹角、地速、远程驾驶员位置/起飞点和紧急状态。需实测现有移动设备接收兼容性，不能仅验证自研接收器。

## 5. 网络承载

### 5.1 中国 UOM Adapter

定义软件接口，但不预设具体报文：

    typedef struct {
        bool (*init)(const rid_network_config_t *cfg);
        rid_net_status_t (*connect)(void);
        rid_net_status_t (*send)(const rid_snapshot_t *snapshot,
                                 const rid_message_meta_t *meta);
        rid_net_status_t (*poll_ack)(rid_ack_t *ack);
        void (*disconnect)(void);
    } rid_network_adapter_t;

以上为软件接口草案，不是 UOM 官方 API。实际实现须在取得 UOM 正式对接资料后完成。

### 5.2 网络队列

每个待发消息至少保存：
- device ID / module serial；
- monotonic message sequence；
- sample timestamp；
- profile version；
- payload 或可重建的规范化 snapshot；
- send attempt count；
- ACK state；
- CRC/integrity tag。

重传应保持原始采样时间与消息 ID。服务端确认后才能回收队列记录。

## 6. 版本兼容

- 每个 profile 有独立 profile_id 和 profile_version。
- 数据模型增加字段时不得改变已有字段语义。
- 新版本必须向后兼容或显式拒绝不支持的版本。
- 固件升级与 profile 配置分开签名、审计和回滚。
