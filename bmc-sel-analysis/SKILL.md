---
name: bmc-sel-analysis
description: 分析 BMC 系统事件日志（SEL），归类错误模式并给出可能的故障组件
when_to_use: 拿到 SEL 日志后需要判断是内存/电源/温度/PCIe 哪类问题，或需要从大量日志里找根因
allowed_tools: Bash Read
---

# SEL 日志分析

把一大段 BMC 系统事件日志（SEL）归类成可读的故障画像。

## 支持的输入

- `ipmitool sel elist` 的文本输出
- Redfish 导出的 `sel.tsv`
- 用户直接粘贴的日志片段

拿不到日志时，先教用户导出：

```bash
# Linux IPMI
ipmitool sel elist > sel.txt

# Windows
ipmitool.exe sel elist > sel.txt
```

## 分析步骤

### 1. 先看总量和时间跨度

```bash
wc -l sel.txt
head -1 sel.txt; tail -1 sel.txt
```

判断两件事：

- 日志是否被环形缓冲区覆盖（填满后会滚动丢最旧的）
- 时间跨度是否覆盖用户关心的测试窗口

### 2. 按严重级别分组

```bash
grep -ci 'critical' sel.txt
grep -ci 'warning'  sel.txt
grep -ci 'info'     sel.txt
```

### 3. 按传感器类型归类

常见传感器与对应组件：

| 传感器前缀 | 组件 | 典型问题 |
|---|---|---|
| `CPU*_TEMP` / `CPU*_PROCHOT` | CPU | 散热不足、降频 |
| `DIMM*` / `MEM*` | 内存 | ECC 错误、条子不兼容 |
| `PSU*` / `PWR*` | 电源 | 掉电、供电不足 |
| `FAN*` | 风扇 | 转速异常、停转 |
| `NIC*` / `LAN*` | 网卡 | 链路闪断 |
| `HDD*` / `NVMe*` | 存储 | 掉盘、介质错误 |
| `PCIE*` / `Riser*` | PCIe | 链路训练失败 |

### 4. 找重复模式

```bash
# 去掉时间戳后统计重复事件
awk '{$1=$2=$3=""; print}' sel.txt | sort | uniq -c | sort -rn | head -20
```

**重复出现的事件比单次 Critical 更值得警惕**，通常意味着持续性问题。

### 5. 找时间聚集

```bash
awk '{print substr($0,1,10)}' sel.txt | sort | uniq -c | sort -rn | head
```

如果大量事件集中在某几分钟，说明那段时间发生了触发事件，重点看那个窗口。

## 输出格式

给用户的报告固定三段：

```
## 概览
总事件 N 条，时间范围 ... ~ ...
Critical: N | Warning: N | Info: N

## 主要问题
1. [组件] 问题描述，出现 N 次，首次出现在 ...
2. ...

## 建议排查顺序
1. 先查 ...，因为 ...
2. 再查 ...，因为 ...
```

## 判读规则

- **单次 Critical 不等于硬件坏**：先确认是否对应一次已知的测试动作（如重启、拔电）
- **ECC 错误要看是否可纠正**：Correctable 可以观察，Uncorrectable 必须停下来
- **不要臆测根因**：日志只能说明"什么被记录下来"，不等于"什么坏了"
- **找不到证据就说找不到**：不要为了让报告完整而编造关联
