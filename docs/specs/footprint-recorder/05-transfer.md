# 05 离线导出与隔离接入

[返回索引](README.md) · [观测字典](04-observations.md) · [导出流程](07-experience.md) · [验证计划](../../plans/footprint-recorder/02-validation.md)

## 拟定的文件协议 v1

首版导出一个 ZIP，含 UTF-8 无 BOM 的 `records.jsonl` 和 `records.sha256`。前者每行一个 JSON 对象，以 LF 结束。后者为前者完整字节的 SHA-256 小写十六进制加 LF，供传输校验。以下是可单独解析的完整合成数据流，两次观测恰在同一毫秒，坐标仅用于演示。

```jsonl
{"type":"header","format":"enroute-footprint","version":1}
{"type":"device","device_id":"00000000-0000-4000-8000-000000000001","platform":"android","sdk_int":null}
{"type":"source","source_id":"00000000-0000-4000-8000-000000000002","kind":"recorder","crs":"wgs84"}
{"type":"session","session_id":"00000000-0000-4000-8000-000000000003","device_id":"00000000-0000-4000-8000-000000000001","source_id":"00000000-0000-4000-8000-000000000002","app_version":"0.1","policy_version":"balanced-v1","boot_id":null}
{"type":"event","event_id":"00000000-0000-4000-8000-000000000004","session_id":"00000000-0000-4000-8000-000000000003","kind":"start","time_ms":1800000000000,"detail":"{}"}
{"type":"point","session_id":"00000000-0000-4000-8000-000000000003","sequence":1,"timestamp_ms":1800000000123,"elapsed_ns":null,"longitude":0.01,"latitude":0.02,"provider":"gps","accuracy_m":6,"altitude_m":null,"speed_mps":0,"bearing_deg":null}
{"type":"point","session_id":"00000000-0000-4000-8000-000000000003","sequence":2,"timestamp_ms":1800000000123,"elapsed_ns":null,"longitude":0.01001,"latitude":0.02,"provider":"network","accuracy_m":32,"altitude_m":null,"speed_mps":null,"bearing_deg":null}
{"type":"end","counts":{"device":1,"source":1,"session":1,"event":1,"point":2},"ranges":[{"session_id":"00000000-0000-4000-8000-000000000003","first":1,"last":2}]}
```

`type` 为文件标记，其余业务列按字典原名输出，整数须无损解析。v1 导出快照内全部设备、来源、会话、事件及点，按表和各自主键升序排列。末行 `counts` 按类型统计去重前的物理数据行数，含重复行，排除首尾两行。`ranges` 按每个会话的唯一序号集给出首末序号，空会话两端为 `null`。末行只封闭文件，采集中的会话可继续写入。

## 写出与回放

1. 用同一个只读快照流式导出至私有临时文件，关闭后复读校验，再复制到用户指定的新文件并核对。断电或取消时保留上次成功副本。未完成包缺少有效尾部或摘要，应拒收并重新导出。
2. 后续导入先限制解压大小与条目名，再检查摘要、头尾、版本、字段、外键、行数和范围。未知版本或类型先隔离，保留原包，待显式迁移后再验。乱序记录暂存后按键重排。用每个会话的 `1..last` 减去实际唯一序号集报告缺号，缺号包留在暂存区等待补齐。测量停顿可能并无缺号。
3. 校验物理行数后，在包内及与目标库之间按原主键逻辑去重。同键同值只计一次，同键异值列出差异并隔离整包。采集时疑似双投的两条记录序号不同，保留两条及关联事件。通过后事务合并到独立观测库，中断回滚，原包可幂等重放。未来同步按会话确认连续提交序号及缺口，事件按标识单独确认。超时重发原键，接收方提交后再确认。

ZIP 含精确行踪，默认不加密。仅向用户所选位置写出，建议另存加密离线副本，定期在空库演练恢复并逐键核对。换机后保留历史身份，新安装另建设备和会话。未来联网另设认证与加密传输，默认关闭。

## 与当前 EnRoute 的边界

现有 [csv_loader.py](../../../apps/api/src/enroute_api/footprints/csv_loader.py) 要求 CSV 含 11 个必需列。

```csv
dataTime,locType,longitude,latitude,heading,accuracy,speed,distance,isBackForeground,stepType,altitude
```

加载器将 `dataTime` 截为整数秒，[store.py](../../../apps/api/src/enroute_api/footprints/store.py) 要求严格升序且用 `timestamp_seconds` 作主键。`POST /api/footprints/snapshot` 用于查询。新记录走独立导入路径，保留毫秒和复合键，禁止挪秒写入旧表或跨来源直接累加里程。

按[仓库说明](../../../README.md)，旧链路统一到 WGS84，`Asia/Shanghai` 跨日首点距离为零且有前点时按两点球面距离补算，已有正值保留。区域汇总把相邻点之间的全部时间和当前点距离归给当前点最细匹配区域，间隔无时长上限，跨上海日界按时长比例拆分。未来接入先验证坐标转换、来源选择与距离口径，再单独生成区域统计和展示数据。

隔离导入期间旧库只读。未来发布到 `visual_tiles` 时仅标脏受影响且已存在的瓦片时间键，保留其余 ready 行。缺行保持缺失，等显式构建产生非空结果。禁止清表、请求时全量重建或用导入触发全局重算。
