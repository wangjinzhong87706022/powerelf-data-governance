# MAD 异常检测算法详解

## 算法原理

MAD（Median Absolute Deviation）是一种稳健的异常值检测方法，不受极端值影响。

### 数学定义

```
MAD = median(|Xi - median(X)|)

Modified Z-score = 0.6745 * (Xi - median) / MAD
```

其中 0.6745 是正态分布下的归一化因子（使 MAD 与标准差在正态分布下一致）。

### 伪代码

```python
def detect_outliers(data, windowSize, threshold):
    results = [False] * len(data)

    for i in range(len(data)):
        # 确定窗口范围
        halfWindow = windowSize // 2
        start = max(0, i - halfWindow)
        end = min(len(data), i + halfWindow + 1)
        window = data[start:end]

        # 计算中位数
        median = sorted(window)[len(window) // 2]

        # 计算 MAD
        absDeviations = sorted([abs(x - median) for x in window])
        mad = absDeviations[len(absDeviations) // 2]

        # 异常判定
        if mad > 0:
            modified_z_score = 0.6745 * abs(data[i] - median) / mad
            if modified_z_score > threshold:
                results[i] = True
        else:
            # MAD=0 时退化为与中位数的绝对差判断
            if abs(data[i] - median) > 0:
                results[i] = True

    return results
```

## 自适应窗口设计

### 原始实现的问题

```java
// 原始代码：windowSize = businessData.size()
// 窗口等于全量数据 → 退化为全局 MAD
// 无法捕捉局部异常（如某小时的突变被整天的数据稀释）
```

### 改进方案

```
windowSize = min(max(N * 0.15, 10), 50)

N < 10:     window = N（数据太少，只能全局）
N = 10:     window = 10
N = 100:    window = 15
N = 200:    window = 30
N = 333:    window = 50
N > 333:    window = 50（固定上限，避免计算量过大）
```

选择 15% 的理由：
- 水利数据通常每小时采集一次，一天 24 个点
- 15% ≈ 3-4 小时的窗口，能捕捉小时级异常
- 下限 10 保证小样本的统计意义
- 上限 50 限制计算复杂度

## 分指标阈值选择

### 依据

| 指标 | 日常波动范围 | 典型标准差 | 推荐阈值 | 理由 |
|------|-------------|-----------|----------|------|
| 水位(rz) | ±0.1m | ~0.05m | 3.0 | 变化平缓，3σ足够 |
| 雨量(p) | 0-50mm/h | 高度偏态 | 5.0 | 零膨胀分布，需要更高容忍 |
| 渗压 | ±0.5kPa | ~0.2kPa | 4.0 | 中等波动 |
| GNSS | ±0.5mm | ~0.2mm | 3.5 | 缓慢变化 |
| 流量 | ±10% | 变化大 | 4.0 | 受闸门操作影响 |

### 阈值校准方法

```
如果有历史正常数据:
  1. 对正常数据计算 MAD
  2. 统计正常数据中被误判为异常的比例（误报率）
  3. 调整阈值使误报率 < 1%

推荐:
  阈值 = 3.0 → 误报率约 0.3%（正态分布下）
  阈值 = 4.0 → 误报率约 0.01%
  阈值 = 5.0 → 误报率约 0.0001%
```

## 变化率检测补充

MAD 的局限：只检测绝对偏差，对"缓慢但持续的偏移"不敏感。

```
补充检测:
  changeRate = |Xi - Xi-1| / |Xi-1|

  if changeRate > 阈值:
    标记为"可疑"

  阈值:
    水位: 5%（日变化通常 < 1%）
    渗压: 3%
    GNSS: 2%
    流量: 10%
    雨量: 不适用（可突变）
```

## 与原始实现的对比

| 方面 | 原始实现 | 改进后 |
|------|----------|--------|
| 窗口大小 | 全量数据 | 15%数据量（10-50） |
| 阈值 | 全部=5 | 分指标3.0-5.0 |
| 归一化 | 无 | 0.6745因子 |
| 变化率检测 | 无 | 补充检测 |
| 综合判定 | 仅MAD | MAD+变化率交叉验证 |
