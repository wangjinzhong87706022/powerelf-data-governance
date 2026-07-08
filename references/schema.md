# 数据库表结构

数据治理引擎涉及的输入表（原始监测表）和输出表（治理记录表）。

---

## 输入表：原始监测数据

### st_rsvr_r — 水库水情

| 字段 | 类型 | 说明 |
|------|------|------|
| eq_id | bigint | 设备ID |
| tm | datetime | 采集时间 |
| rz | decimal(8,3) | 水位(m) |
| inq | decimal(10,3) | 入库流量(m³/s) |
| otq | decimal(10,3) | 出库流量(m³/s) |

### st_river_r — 河道水位

| 字段 | 类型 | 说明 |
|------|------|------|
| eq_id | bigint | 设备ID |
| tm | datetime | 采集时间 |
| z | decimal(8,3) | 水位(m) |

### st_pptn_r — 雨量

| 字段 | 类型 | 说明 |
|------|------|------|
| eq_id | bigint | 设备ID |
| tm | datetime | 采集时间 |
| p | decimal(5,1) | 雨量(mm) |

### st_pressure_r — 渗压

| 字段 | 类型 | 说明 |
|------|------|------|
| eq_id | bigint | 设备ID |
| tm | datetime | 采集时间 |
| ext_pressure | decimal(11,5) | 外部压力(kPa) |
| water_pressure | decimal(11,5) | 水压力(kPa) |

### st_percolation_r — 渗流

| 字段 | 类型 | 说明 |
|------|------|------|
| eq_id | bigint | 设备ID |
| tm | datetime | 采集时间 |
| percolation | decimal(11,5) | 渗流量 |

### dsm_dfr_srvrds_srhrds — GNSS位移

| 字段 | 类型 | 说明 |
|------|------|------|
| eq_id | bigint | 设备ID |
| tm | datetime | 采集时间 |
| wgs84_delta_h | double | 高程变化量(mm) |
| wgs84_delta_x | double | X方向变化量(mm) |
| wgs84_delta_y | double | Y方向变化量(mm) |

---

## 输出表：治理记录

### eq_data_anomaly_record — 数据异常记录

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| equipment_code | varchar | 设备编码 |
| data_anomaly_datetime | datetime | 异常数据时间 |
| whether_fix | tinyint | 是否已修复 |
| fix_data_content | json | 修复数据内容 |
| table_name | varchar | 来源业务表名 |
| create_time | datetime | 创建时间 |
| update_time | datetime | 更新时间 |
| creator | varchar | 创建人 |
| updater | varchar | 更新人 |

**注意：此表无 `deleted` 字段，不做逻辑删除。**

### eq_data_missing_record — 数据缺失记录

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| equipment_code | varchar | 设备编码 |
| data_missing_datetime | datetime | 缺失数据时间 |
| data_missing_count | int | 缺失数据条数 |
| whether_add | tinyint | 是否已增补 |
| filled_data_content | json | 填充数据内容 |
| table_name | varchar | 来源业务表名 |
| time_period_id | tinyint | 时间段ID |
| create_time | datetime | 创建时间 |
| update_time | datetime | 更新时间 |
| creator | varchar | 创建人 |
| updater | varchar | 更新人 |

**注意：此表无 `deleted` 字段，不做逻辑删除。**

### eq_equip_offline_record — 设备离线记录

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| equipment_code | varchar | 设备编码 |
| offline_start_date | date | 离线开始日期 |
| offline_start_time | time | 离线开始时间 |
| offline_end_time | time | 离线结束时间 |
| total_offline_duration | int | 累计离线时长(秒) |
| time_period_id | tinyint | 时间段ID |
| create_time | datetime | 创建时间 |
| update_time | datetime | 更新时间 |
| creator | varchar | 创建人 |
| updater | varchar | 更新人 |

**注意：此表无 `deleted` 字段，不做逻辑删除。**

### eq_equip_anomaly_record — 设备异常记录

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| equipment_code | varchar | 设备编码 |
| anomaly_start_date | date | 异常开始日期 |
| anomaly_start_time | time | 异常开始时间 |
| anomaly_end_time | time | 异常结束时间 |
| total_anomaly_duration | int | 累计异常时长(秒) |
| create_time | datetime | 创建时间 |
| update_time | datetime | 更新时间 |
| creator | varchar | 创建人 |
| updater | varchar | 更新人 |

**注意：此表无 `deleted` 字段，不做逻辑删除。**

---

## 统计表

### stats_data_collection_daily — 每日采集统计

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| tm | date | 统计日期 |
| table_name | varchar | 来源业务表名 |
| collection_data_number | int | 采集数据条数 |

### stats_data_missing_daily — 每日缺失统计

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| tm | date | 统计日期 |
| table_name | varchar | 来源业务表名 |
| missing_data_number | int | 缺失数据条数 |

### stats_data_anomaly_daily — 每日异常统计

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| tm | date | 统计日期 |
| table_name | varchar | 来源业务表名 |
| anomaly_data_number | int | 异常数据条数 |

---

## 配置表

### dg_equip_offline — 离线阈值配置

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| st_type | varchar | 站类型编码 |
| tm | int | 离线阈值(分钟) |
| frequency | int | 采集频率(分钟) |

站类型与阈值对照：

| st_type | 站类型 | tm(阈值min) | frequency(采集频率min) |
|---------|--------|------------|----------------------|
| SP | 水位站 | 360 | -- |
| GN | GNSS站 | 60 | 60 |
| EL | 闸门站 | 60 | 60 |
| ZS | 雨量站 | 60 | 60 |
| WQ | 水质站 | 60 | 60 |
| PP | 渗压站 | 60 | 60 |
| DP | 渗流站 | 60 | 60 |
| DD | 位移站 | 60 | 60 |
| YZ | 墒情站 | 60 | 60 |
| ZG/RR/ZQ/TT/BB/MM/SS/DC | 其他站类型 | 0(不检测) | -- |

---

## 关联表

### eq_business_equip_relation — 设备-业务映射

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| business_table | varchar | 业务表名 |
| eq_id | bigint | 设备ID |
| st_id | bigint | 测站ID |
| st_type | varchar | 站类型 |
| frequency | int | 采集频率(分钟) |
| offline_threshold | int | 离线阈值(分钟) |

### eq_equip_base — 设备基础信息

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| name | varchar | 设备名称 |
| code | varchar | 设备编码 |
| type_flag | varchar | 设备类型标识 |
| status | tinyint | 设备状态(0=离线/1=在线/2=异常) |
| st_base_id | bigint | 所属测站ID |
| manufacturer | varchar | 厂商名称 |
