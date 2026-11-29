---
name: linux-dmesg-triage
description: 从 dmesg 与系统日志中定位硬件报错、驱动异常与链路问题，输出可读的排查清单
when_to_use: 服务器出现硬件相关报错、掉盘、网卡闪断、MCE 错误，或需要确认测试后是否引入了新错误
allowed_tools: Bash Read
---

# dmesg 硬件问题排查

从内核日志里找出硬件层面的问题，区分「真错误」和「噪音」。

## 采集

```bash
# 完整内核日志（需要 root 或 dmesg_restrict=0）
sudo dmesg -T > dmesg.txt

# 如果被限制，用 journalctl
journalctl -k --since "24 hours ago" > dmesg.txt

# 硬件错误汇总（首选）
sudo ras-mc-ctl --summary 2>/dev/null
sudo ras-mc-ctl --errors  2>/dev/null | head -50
```

## 排查顺序

### 1. 先扫严重错误关键词

```bash
grep -iE 'mce|machine check|hardware error|BUG:|Oops|panic|I/O error|ata.*error|nvme.*error|link is down' dmesg.txt
```

出现 `MCE` / `Machine Check` **优先级最高**，这是 CPU/内存层面的硬件错误。

### 2. 分类看

| 关键词 | 含义 | 严重度 |
|---|---|---|
| `Machine Check Exception` | CPU/内存硬件错误 | 高 |
| `EDAC ... CE` | 可纠正 ECC 错误 | 中，看频率 |
| `EDAC ... UE` | 不可纠正 ECC 错误 | **高，立即停** |
| `I/O error` on `sdX`/`nvmeXnY` | 磁盘 IO 失败 | 高 |
| `link is down` / `Link is Up` 反复 | 网卡链路抖动 | 中 |
| `ataX: hard resetting link` | SATA 链路重置 | 中 |
| `nvme: controller is down` | NVMe 控制器异常 | 高 |
| `PCIe Bus Error` | PCIe 传输错误 | 中，看 AER |
| `Out of memory` | OOM | 中，通常不是硬件 |

### 3. 看是否有时间聚集

```bash
grep -iE 'error|fail' dmesg.txt | awk '{print $1,$2,$3}' | sort | uniq -c | sort -rn | head
```

集中在某个时间点，说明那次操作触发了问题，重点复现那个动作。

### 4. PCIe 链路状态

```bash
sudo lspci -vv 2>/dev/null | grep -E 'LnkSta:|LnkCap:|AER'
```

关注：

- `LnkSta` 的链路速度/宽度是否低于 `LnkCap`（降速/降宽说明链路有问题）
- `AER` 段的 `Correctable` / `Uncorrectable` 计数

### 5. 内存错误统计

```bash
sudo edac-util -v 2>/dev/null || sudo ras-mc-ctl --errors
```

## 区分「真问题」和「噪音」

**常见噪音，不要误报：**

- 开机时的 `ACPI BIOS Error` — 多数主板都有，不影响功能
- `firmware: failed to load ...` — 多数是可选固件
- USB 设备的枚举警告
- `nouveau`/第三方驱动的无害警告

**判断方法**：噪音通常在**每次开机都出现且内容相同**；真问题通常是**某次操作后新出现**。

## 输出格式

```markdown
## 严重问题（需立即处理）
1. [时间] 错误描述 — 涉及组件 — 建议

## 需要观察
1. ...

## 已排除的噪音
1. ... （说明为什么判定为噪音）

## 复现建议
（如果问题是可复现的，给出复现步骤）
```

## 诚实原则

- **只报日志里真实存在的东西**。不要把「可能」写成「确定」
- 找不到错误就明说「当前日志中未发现硬件错误」
- 不要为了让报告看起来完整而拼凑关联
