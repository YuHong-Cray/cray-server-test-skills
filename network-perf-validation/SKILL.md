---
name: network-perf-validation
description: 验证服务器网卡性能与链路稳定性，覆盖带宽、延迟、丢包与 RDMA 场景
when_to_use: 需要测网卡吞吐、排查链路闪断、验证多网卡配置，或做 RDMA/RoCE 相关测试
allowed_tools: Bash Read Write
---

# 网卡性能与链路验证

测清楚服务器的网络能力：**带宽够不够、延迟稳不稳、链接会不会断**。

## 测试前必须确认

1. **网卡型号与数量**：`lspci | grep -i ethernet`
2. **链路速率**：`ethtool <iface> | grep Speed`
3. **测试拓扑**：两台机器直连？还是过交换机？
4. **是否 RoCE/RDMA**：`ibv_devices` 有没有设备

**拓扑极其重要**：过交换机和直连的结果不能比。

## 步骤 1：链路状态基线

```bash
for if in $(ls /sys/class/net | grep -v lo); do
  echo "=== $if ==="
  ethtool $if | grep -E 'Speed|Duplex|Link detected'
  ip -s link show $if | tail -4
done
```

关键检查：
- **Speed 是否符合预期**（100G 网卡跑在 10G 就是问题）
- **`Link detected: yes`**
- **RX/TX errors 和 dropped 是否为 0**

## 步骤 2：带宽测试（iperf3）

### 单流 TCP

```bash
# 服务端
iperf3 -s

# 客户端
iperf3 -c <server_ip> -t 60 -P 1
```

### 多流 TCP（压满带宽）

```bash
iperf3 -c <server_ip> -t 60 -P 8
```

### UDP 测试（UDP 没有拥塞控制，更接近极限）

```bash
iperf3 -c <server_ip> -u -b 0 -t 60
```

`-b 0` 表示不限速，用来找上限。

## 步骤 3：延迟测试

```bash
# 基础 RTT
ping -c 100 -i 0.01 <server_ip>

# 关注：平均值、最大延迟、是否有丢包
```

**重点看最大延迟**，平均值好看但偶发 100ms 尖峰，说明链路有问题。

## 步骤 4：链路稳定性（长时间）

```bash
# 每 5 秒记录一次链路状态，跑 1 小时
for i in $(seq 720); do
  date +%s
  ip -s link show <iface> | tail -4
  sleep 5
done > link-stability.log
```

**判读**：如果 RX/TX errors 在增长，或者 `Link detected` 出现过 `no`，说明物理链路有问题。

## 步骤 5：RDMA 测试（如果有）

```bash
# 查看设备
ibv_devices
ibv_devinfo

# 带宽测试
ib_write_bw -d <dev> --report_gbits

# 延迟测试
ib_write_lat -d <dev>
```

**RoCE 常见坑**：
- 需要 PFC/ECN 配置，不然会丢包重传
- MTU 不一致导致性能异常
- 需要确认 GID index 选对（v1/v2）

## 结果判读

| 场景 | 合理结果 |
|---|---|
| 25G 网卡 TCP 单流 | 约 20-23 Gbps |
| 25G 网卡 TCP 多流 | 约 23-24 Gbps |
| 100G 网卡 TCP 多流 | 约 90-95 Gbps |
| 内网延迟 | < 0.3 ms |

**不要期望跑满线速**：TCP 有协议开销，能到 90-95% 就是正常的。

## 输出格式

```markdown
## 测试条件
网卡: <型号> × <数量>   链路: <速率>   拓扑: 直连 / 过交换机

## 带宽
| 场景 | 结果 | 线速占比 |
|---|---|---|
| TCP 单流 | ... | ... |
| TCP 8流 | ... | ... |

## 延迟
平均: ... 最大: ... 丢包: ...

## 稳定性
1小时测试期间: 链路中断 N 次，错误计数增长 ...

## 问题
...
```

## 常见坑

- **TCP 窗口限制单流带宽**：高延迟链路上单流跑不满是正常的，要用多流
- **CPU 单核瓶颈**：iperf3 单线程可能吃不满 CPU，多流才能压满
- **不测反向**：A→B 和 B→A 结果可能不对称，两边都要测
- **忽略 MTU**：MTU 9000 和 1500 的性能差异很大，必须记录
