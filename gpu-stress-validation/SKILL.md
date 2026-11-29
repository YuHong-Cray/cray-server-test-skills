---
name: gpu-stress-validation
description: 对 AI 服务器进行 GPU 压力与稳定性验证，记录功耗、温度、降频与错误情况
when_to_use: 需要验证 GPU 服务器在高负载下的稳定性、检查散热是否足够，或排查 GPU 掉卡与性能衰减
allowed_tools: Bash Read Write
---

# GPU 压力与稳定性验证

验证 GPU 服务器能否在长时间高负载下稳定运行。

## 必须先确认的事

1. **GPU 型号与数量**：`nvidia-smi -L`
2. **驱动与 CUDA 版本**：`nvidia-smi` 顶部
3. **测试时长**：短测 10 分钟，稳定性测建议 4 小时以上
4. **是否有 BMC 访问**：功耗和温度从 BMC 侧看更准

## 步骤 1：基线快照

测试前记录：

```bash
nvidia-smi -q > gpu-before.txt
nvidia-smi --query-gpu=index,name,temperature.gpu,power.draw,clocks.sm,clocks.max.sm,memory.used,memory.total \
  --format=csv > gpu-baseline.csv
```

同时从 BMC 侧记录整机功耗基线。

## 步骤 2：压测工具选择

| 工具 | 适用场景 | 特点 |
|---|---|---|
| `gpu-burn` | 通用压测 | 简单，满载稳定 |
| `stress-ng --gpu` | 系统级压测 | 可与其他负载组合 |
| 训练脚本 | 贴近真实场景 | 最真实，但需要数据和环境 |
| `dcgmproftester` | 精确指标 | 需要 DCGM |

**推荐**：先用 `gpu-burn` 跑满载基线，再用真实推理/训练负载做场景验证。

```bash
# gpu-burn：跑 3600 秒，校验比对
./gpu_burn 3600
```

**注意**：`gpu-burn` 默认会做结果校验，校验失败说明计算出现错误，这比性能下降更严重。

## 步骤 3：监控采集

**每 10 秒采样一次，持续整个测试周期**：

```bash
while true; do
  nvidia-smi --query-gpu=timestamp,index,temperature.gpu,power.draw,\
utilization.gpu,clocks.sm,memory.used --format=csv,noheader
  sleep 10
done >> gpu-monitor.csv
```

## 步骤 4：结果判读

### 关键指标与阈值

| 指标 | 正常 | 需要警惕 |
|---|---|---|
| GPU 温度 | 持续 < 85°C | 接近或超过 88°C |
| SM 时钟 | 接近 `max_sm` | 明显低于最大值 = 降频 |
| 功耗 | 接近 TDP | 远低于 TDP = 被限制 |
| ECC 错误 | 0 | 任何 Uncorrectable 都算失败 |

### 降频判断（最重要）

```bash
# 对比实际时钟与最大时钟
nvidia-smi --query-gpu=clocks.sm,clocks.max.sm --format=csv
```

如果实际时钟长期只有最大值的 70% 以下，说明散热或供电不足。

**必须区分两种降频：**
- **温度降频**：GPU 太热，属于散热问题
- **功耗降频**：撞到 TDP 上限，属于供电/策略问题

看 `nvidia-smi -q -d PERFORMANCE` 里的降频原因。

### 错误检查

```bash
nvidia-smi -q | grep -A 5 "ECC Errors"
dmesg | grep -iE 'nvrm|xid|gpu'
```

**XID 错误要特别关注**，常见：
- `XID 79`：GPU 掉卡，通常与物理连接或供电有关
- `XID 48`：ECC 错误
- `XID 13`：非法内存访问

## 输出格式

```markdown
## 测试条件
GPU: <型号> × <数量>   驱动: <版本>   时长: <小时>

## 结果
| 指标 | 起始 | 稳定期 | 判定 |
|---|---|---|---|
| 平均温度 | ... | ... | ✅/⚠️/❌ |
| SM 时钟 | ... | ... | ... |
| 平均功耗 | ... | ... | ... |

## 降频分析
原因: 温度 / 功耗 / 无

## 错误
ECC: ...    XID: ...
```

## 常见坑

- **只测单卡不测全卡**：多卡机器的发热是叠加的，必须全部满载
- **忽略风扇策略**：BMC 的风扇策略可能让 GPU 过热保护
- **不记录环境温度**：同一个测试在不同机房结果不同
- **跑太短**：GPU 的热堆积需要时间，10 分钟测不出稳定性问题
