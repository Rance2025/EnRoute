# 04 原始观测与关系字典

[返回索引](README.md) · [采集策略](03-capture.md) · [文件样例](05-transfer.md) · [派生记录](06-tracks.md)

建议 v1 采用以下 SQLite 逻辑结构。`INTEGER` 为有符号 64 位整数，`REAL` 为有限双精度数，`TEXT` 为非空文本。带 `?` 的列允许 `NULL`，其余必填。标识符使用 `TEXT`，新生成的身份用随机 UUID，避免依赖硬件序列号。外键随每个连接开启校验。

## 身份与会话

| 表 | 主键 | 其余字段 |
| --- | --- | --- |
| `device` | `device_id` | `platform TEXT`，`sdk_int INTEGER?` |
| `source` | `source_id` | `kind TEXT`，`crs TEXT` |
| `session` | `session_id` | `device_id`、`source_id` 外键，`app_version TEXT`，`policy_version TEXT`，`boot_id TEXT?` |

设备标识对应安装实例，平台信息取首次登记值，系统变化另记事件。来源标识对应一种采集或导入渠道及其坐标系，可跨多个会话。坐标系用 `wgs84`、`gcj02` 或 `unknown`，坐标系变更时新建来源。保留原始坐标，未知坐标系暂缓空间计算。会话只绑定一个设备和一个来源，`session_id` 在所有来源间全局唯一。`policy_version` 为起始策略，后续变更见事件。

## `point` 观测表

| 列 | 类型 | 含义与校验 |
| --- | --- | --- |
| `session_id` | TEXT | 引用会话 |
| `sequence` | INTEGER | 会话内从 1 开始的序号 |
| `timestamp_ms` | INTEGER | UTC Unix 纪元毫秒，正数 |
| `elapsed_ns` | INTEGER? | 自本次系统启动以来的测量时间，纳秒，非负 |
| `longitude`、`latitude` | REAL | 度，分别在闭区间 ±180、±90 内 |
| `provider` | TEXT? | 实际定位提供方，如 `gps` |
| `accuracy_m` | REAL? | 水平精度半径，米，非负 |
| `altitude_m` | REAL? | WGS84 椭球高，米，可为负，基准不明则空 |
| `speed_mps` | REAL? | 对地速度，米每秒，非负 |
| `bearing_deg` | REAL? | 行进方向，正北顺时针度数，范围 `[0,360)` |

`timestamp_ms` 取来源真实测量时间，是唯一业务时间轴。缺失、坐标越界或必填项非法时隔离输入并记原因，禁止以当前时间补值。可选量先看来源有效标志，如 `hasSpeed()`，再查范围。无效量置空并计入诊断，保留有效的零值。测量质量低但格式有效的点仍保存。`received_at`、推断状态、距离和修订均不写回观测。

`elapsed_ns` 可用来检查同一设备、同一已确认 `boot_id` 内的间隔和时钟跳变，包含深睡时间。无法确认启动期则留空启动标识，仅在已知连续的会话内使用单调时间。校时引发的 UTC 倒退保留原值并记事件。

## 写入与检索

复合主键为 `(session_id, sequence)`。单写者按接纳顺序给有效点分配序号，在同一事务提交点与本地进度。未提交事务可携原键重试，对外只发布已提交记录。重放沿用文件原键。暂停后恢复、进程重启、系统重启均开新会话，旧会话保留最后提交位置。

同会话不同回调可能交付同一测量。若实际 `provider`、测量毫秒、坐标和非空 `elapsed_ns` 全部相同，仍分别编号保存，用 `suspected_duplicate` 事件关联首个序号和后续序号。主动与被动是订阅路径，事件中可注明两条路径。缺少单调时间时保留两点待核，仅同毫秒不足以判重。文件重传另按原键处理。

按主键升序扫描导出。另建 `(timestamp_ms ASC, session_id ASC, sequence ASC)` 索引，时间并列时稳定排序，倒序扫描取最近点。来源查询经 `session(source_id, device_id)` 连接。迟到点只改变回放顺序。

## 独立记录

`event` 以 `event_id` 为主键，含会话外键、`kind TEXT`、`time_ms INTEGER?` 与 `detail TEXT`（JSON 对象文本）。策略变更、故障、开始和结束分别成行，发生时刻未知则留空。首版运动摘要仅在内存辅助切档，策略事件保留触发原因。日后若要持久化，传感器摘要与健康数据各用独立表，按会话、区间、指标、单位、值及来源版本关联，健康数据另行授权。文件版本见导出篇，数据库迁移以 SQLite `user_version` 独立管理。
