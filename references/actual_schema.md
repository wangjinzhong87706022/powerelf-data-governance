# powerelf_data 数据库实际表结构

> 2026-07-08 实测记录。用于修正 skill 中过时的列名假设。

## 设备表 eq_equip_base

| 列名 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键（关联业务表 eq_id） |
| code | varchar(20) | 设备编码（如 606K215001） |
| name | varchar | 设备名称 |
| type_flag | int | 设备类型（1=水尺, 2=雨量, 3=渗压, 5=渗流, 7=GNSS, 8=摄像机, 9/11/13/14/20=其他） |
| category | varchar | 分类 |
| status | int | 状态 |
| deleted | bit(1) | 逻辑删除 |

**⚠️ 没有 `type` 列，用 `type_flag`。没有 `freq` 列，采集频率默认10分钟。**

## 业务表关联键映射

| 业务表 | 关联键 | 关联方式 | 检测字段 |
|--------|--------|----------|----------|
| st_rsvr_r | stcd (varchar) | `WHERE stcd = eq_code` | rz, inq, otq |
| st_pptn_r | stcd (varchar) | `WHERE stcd = eq_code` | p |
| st_percolation_r | stcd (varchar) | `WHERE stcd = eq_code` | percolation |
| st_pressure_r | eq_id (bigint) | `WHERE eq_id = equip.id` | ext_pressure, water_pressure, ext_temperature |
| st_pressure_r | stcd (varchar) | 备选 | 同上 |
| dsm_dfr_srvrds_srhrds | eq_id (int) | `WHERE eq_id = equip.id` | wgs84_total_h/x/y |
| dsm_dfr_srvrds_srhrds | st_id (bigint) | 备选 | 同上 |

**关键规则**：设备表的 `eq_code` 是字符串（如 "606K215001"），**不能**直接放在 `eq_id=...` 后面。MySQL 会把它当列名报 Unknown column 错误。必须用设备表的 `id`（bigint）做 eq_id 查询。

## db.py query() 签名

```python
def query(sql, db=DEFAULT_DB, host=DEFAULT_HOST, timeout=DEFAULT_TIMEOUT):
```

**不支持 `params` 参数**。必须用 f-string 拼接：
```python
# 正确
query(f"SELECT * FROM st_rsvr_r WHERE stcd='{code}' AND tm BETWEEN '{start}' AND '{end}'")
# 错误
query("SELECT * FROM st_rsvr_r WHERE stcd=? AND tm BETWEEN ? AND ?", params=[code, start, end])
```

## 卡滞检测特殊规则

雨量传感器是步进式读数（0.5mm 步进），连续相同值是**正常现象**。
- 对雨量站：建议 tolerance=0.5 或 min_consecutive=24，或在报告中注明
- 对其他类型：保持默认 tolerance=0.001, min_consecutive=5

## 设备类型分布（2026-07-08）

| type_flag | 数量 | 说明 |
|-----------|------|------|
| 1 | 2 | 水尺 |
| 3 | 4 | 渗压 |
| 7 | 2 | GNSS |
| 8 | 7 | 摄像机 |
| 9 | 44 | 其他 |
| 11 | 2 | 其他 |
| 13 | 3 | 其他 |
| 14 | 2 | 其他 |
| 20 | 62 | 其他 |
| **合计** | **128** | |

## 数据量参考（单日）

| 表 | 记录数 | 测点数 | 备注 |
|----|--------|--------|------|
| st_rsvr_r | ~1700 | 2 | 高频采集 |
| st_pptn_r | ~2000 | 7 | 小时级 |
| st_pressure_r | ~100 | 63 | 低频 |
| st_percolation_r | ~30 | 2 | 低频 |
| dsm_dfr_srvrds_srhrds | ~100 | 3 | 低频 |
