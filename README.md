![demo](docs/demo.gif)

# Server Test Skills for Cray Code

**给服务器测试工程师用的 Cray Code 技能包。**

包含 7 个技能，把日常服务器测试的重复动作变成一句话指令。

```bash
cray "帮我巡检这台 BMC 的健康状态"        # redfish-health
cray "分析这个 SEL 日志，看是什么问题"      # bmc-sel-analysis
cray "给这块 NVMe 跑个基线"                # fio-baseline
cray "看看 dmesg 里有没有硬件报错"          # linux-dmesg-triage
cray "规划一下这批新内存的兼容性测试"        # compat-matrix
```

---

## 安装

Cray Code 会从 `.cray/skills/` 目录自动发现技能。

### 用户级安装（所有项目可用）

```bash
git clone https://github.com/YuHong-Cray/cray-server-test-skills.git
mkdir -p ~/.cray/skills
cp -r cray-server-test-skills/*/ ~/.cray/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/YuHong-Cray/cray-server-test-skills.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.cray\skills"
Copy-Item cray-server-test-skills\*\* "$env:USERPROFILE\.cray\skills\" -Recurse
```

### 项目级安装（只对当前项目生效）

```bash
mkdir -p .cray/skills
cp -r cray-server-test-skills/*/ .cray/skills/
```

---

## 技能清单

| 技能 | 解决什么问题 | 依赖 |
|---|---|---|
| [`redfish-health`](redfish-health/SKILL.md) | BMC 巡检、硬件清单、SEL 导出、前后基线比对 | curl, jq |
| [`bmc-sel-analysis`](bmc-sel-analysis/SKILL.md) | 从大量 SEL 日志里归类故障模式 | awk, grep |
| [`fio-baseline`](fio-baseline/SKILL.md) | 标准化存储性能测试，结果可跨机器比对 | fio, jq |
| [`linux-dmesg-triage`](linux-dmesg-triage/SKILL.md) | 内核日志里的硬件错误排查 | dmesg / journalctl |
| [compat-matrix](compat-matrix/SKILL.md) | 兼容性测试矩阵设计与覆盖度跟踪 | 无 |
| [gpu-stress-validation](gpu-stress-validation/SKILL.md) | GPU 压力测试、降频分析与掉卡排查 | nvidia-smi |
| [
etwork-perf-validation](network-perf-validation/SKILL.md) | 网卡带宽、延迟、链路稳定性与 RDMA | iperf3, ethtool |

---

## 为什么需要这个技能包

通用 AI 编程 Agent 不懂服务器测试的细节。你问它「测一下磁盘性能」，它可能给你一个
没有 `--direct=1` 的 fio 命令，测出来的全是 page cache。

这些技能里写的是**踩过坑的经验**：

- `fio-baseline` 里明确写了 SSD 要先预热，否则空盘测试结果虚高
- `linux-dmesg-triage` 里列了哪些是噪音（`ACPI BIOS Error` 每台机器都有）
- `bmc-sel-analysis` 里强调「单次 Critical 不等于硬件坏」
- `compat-matrix` 用两两组合替代穷举，解决组合爆炸

**这些不是从文档里抄的，是测试现场积累出来的判断。**

---

## 兼容性

- Cray Code: >= 1.3.0
- 操作系统：Linux / Windows（PowerShell）
- 技能格式：标准 Markdown + YAML frontmatter，其他支持 Skills 的 Agent 也能用

---

## 贡献

如果你也是服务器测试工程师，欢迎贡献你踩过的坑。

---

## License

MIT
