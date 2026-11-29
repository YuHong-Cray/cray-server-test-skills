---
name: fio-baseline
description: 为服务器存储部件跑标准化 fio 基线测试，记录 IOPS/延迟/带宽并生成可比对的结果
when_to_use: 需要验证 NVMe/SSD/HDD 的读写性能、做部件兼容性性能对比，或建立某机型的性能基线
allowed_tools: Bash Read Write
---

# fio 存储性能基线

跑一套标准化的 fio 测试，产出**可跨机器、跨部件比对**的结果。

## 必须先问清楚的三件事

不要拿到"测一下磁盘性能"就直接跑。先确认：

1. **测试对象**：是整块盘（`/dev/nvme0n1`）还是文件（`./testfile`）？
   - 裸设备测的是硬件上限，含缓存影响
   - 文件测的是文件系统叠加后的实际表现
   - **两者结果不能直接比较**
2. **是否会破坏数据**：裸设备测试会覆盖数据，务必确认是空盘或可清空的盘
3. **机型的已有基线**：如果同型号有历史数据，用同样的参数复现，否则结果没法比

## 标准测试序列

### 1× 顺序读

```bash
fio --name=seqread --filename=$TARGET --direct=1 --rw=read \
    --bs=128k --iodepth=32 --ioengine=libaio --numjobs=1 \
    --size=1G --runtime=60 --time_based --group_reporting \
    --output-format=json --output=seqread.json
```

### 2× 顺序写

```bash
fio --name=seqwrite --filename=$TARGET --direct=1 --rw=write \
    --bs=128k --iodepth=32 --ioengine=libaio --numjobs=1 \
    --size=1G --runtime=60 --time_based --group_reporting \
    --output-format=json --output=seqwrite.json
```

### 3× 4K 随机读（IOPS 关键指标）

```bash
fio --name=randread --filename=$TARGET --direct=1 --rw=randread \
    --bs=4k --iodepth=64 --ioengine=libaio --numjobs=4 \
    --size=1G --runtime=60 --time_based --group_reporting \
    --output-format=json --output=randread.json
```

### 4× 4K 随机写

```bash
fio --name=randwrite --filename=$TARGET --direct=1 --rw=randwrite \
    --bs=4k --iodepth=64 --ioengine=libaio --numjobs=4 \
    --size=1G --runtime=60 --time_based --group_reporting \
    --output-format=json --output=randwrite.json
```

### 5× 混合读写 70/30（贴近数据库负载）

```bash
fio --name=mixed --filename=$TARGET --direct=1 --rw=randrw \
    --rwmixread=70 --bs=4k --iodepth=64 --ioengine=libaio --numjobs=4 \
    --size=1G --runtime=60 --time_based --group_reporting \
    --output-format=json --output=mixed.json
```

## 结果提取

```bash
jq -r '.jobs[0] | {
  name: .jobname,
  read_iops: .read.iops,
  write_iops: .write.iops,
  read_bw_MBps: (.read.bw / 1024),
  write_bw_MBps: (.write.bw / 1024),
  read_lat_us: (.read.lat_ns.mean / 1000),
  write_lat_us: (.write.lat_ns.mean / 1000)
}' *.json
```

## 结果判读（重要的坑）

- **必须用 `--direct=1`**：否则测的是 page cache，不是磁盘
- **必须先预热**：SSD 有 SLC 缓存，空盘跑出来的写入速度会虚高。跑前先写满一遍盘
- **`numjobs` 影响结论**：4 队列和 1 队列测出的 IOPS 不能混谈
- **温度影响 NVMe 性能**：长时间压测会触发降速，看 `mean` 之外还要看 `max`
- **虚拟化环境不可直接比较**：云主机的 IOPS 有上限，和物理机不是一回事

## 输出格式

```markdown
## 测试条件
对象: <设备或文件>  文件系统: <fs>  工具版本: <fio --version>

| 场景 | IOPS | 带宽 MB/s | 平均延迟 μs | P99 延迟 μs |
|---|---|---|---|---|
| 128K 顺序读 | ... | ... | ... | ... |
| 128K 顺序写 | ... | ... | ... | ... |
| 4K 随机读 | ... | ... | ... | ... |
| 4K 随机写 | ... | ... | ... | ... |
| 4K 混合 70/30 | ... | ... | ... | ... |

## 与基线对比
（如果用户提供了历史基线，指出差异超过 10% 的项）
```

## 安全提示

裸设备测试前**必须**确认目标盘不承载数据：

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE
mount | grep "$TARGET"
```
