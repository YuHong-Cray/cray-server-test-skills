# Server Test Skills for Cray Code

**Skills that turn recurring server-test work into one-line instructions.**

Seven skills covering what a server test engineer actually does: BMC health checks, SEL log analysis,
storage benchmarks, kernel log triage, compatibility matrices, GPU stress, and network validation.

```bash
cray "check the health of this BMC"              # redfish-health
cray "what's wrong in this SEL log?"             # bmc-sel-analysis
cray "run a baseline on this NVMe drive"         # fio-baseline
cray "look for hardware errors in dmesg"         # linux-dmesg-triage
cray "plan the compatibility test for these DIMMs" # compat-matrix
cray "stress these GPUs for an hour"             # gpu-stress-validation
cray "measure the bandwidth on this NIC"         # network-perf-validation
```

---

## Install

Cray Code discovers skills automatically from `.cray/skills/`.

### User-level (available in every project)

```bash
git clone https://github.com/YuHong-Cray/cray-server-test-skills.git
mkdir -p ~/.cray/skills
cp -r cray-server-test-skills/*/ ~/.cray/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/YuHong-Cray/cray-server-test-skills.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.cray\skills"
Copy-Item cray-server-test-skills\*\* "$env:USERPROFILE\.cray\skills\" -Recurse
```

### Project-level (current project only)

```bash
mkdir -p .cray/skills
cp -r cray-server-test-skills/*/ .cray/skills/
```

---

## Skills

| Skill | What it solves | Requires |
|---|---|---|
| [`redfish-health`](redfish-health/SKILL.md) | BMC health, hardware inventory, SEL export, before/after diff | curl, jq |
| [`bmc-sel-analysis`](bmc-sel-analysis/SKILL.md) | Classify a large SEL into failure patterns | awk, grep |
| [`fio-baseline`](fio-baseline/SKILL.md) | Standardized storage benchmarks with comparable output | fio, jq |
| [`linux-dmesg-triage`](linux-dmesg-triage/SKILL.md) | Hardware errors in kernel logs, noise filtering | dmesg / journalctl |
| [`compat-matrix`](compat-matrix/SKILL.md) | Pairwise compatibility matrix instead of full enumeration | none |
| [`gpu-stress-validation`](gpu-stress-validation/SKILL.md) | GPU stress, throttling analysis, XID error triage | nvidia-smi |
| [`network-perf-validation`](network-perf-validation/SKILL.md) | NIC bandwidth, latency, link stability, RDMA | iperf3, ethtool |

---

## Why this pack exists

General-purpose coding agents do not know the details of server testing. Ask one to "benchmark the disk"
and you may get a `fio` command without `--direct=1`, so it measures the page cache instead of the drive.

These skills encode the judgement calls that come from test-floor experience:

- `fio-baseline` states that SSDs must be predrained, or a fresh drive reports inflated writes
- `linux-dmesg-triage` lists which messages are noise (`ACPI BIOS Error` appears on every board)
- `bmc-sel-analysis` warns that a single Critical event does not mean failed hardware
- `compat-matrix` uses pairwise combinations instead of enumeration, to keep 81 cases down to about 12
- `gpu-stress-validation` distinguishes thermal throttling from power throttling, because the fixes differ
- `network-perf-validation` notes that single-stream TCP cannot fill a high-latency link

These are not collected from documentation. They are what repeated test runs teach you.

---

## Compatibility

- Cray Code: >= 1.3.0
- OS: Linux / Windows (PowerShell)
- Format: Markdown with YAML frontmatter, so other agents with skill support can use them too

---

## Contributing

If you test servers for a living, your pitfalls are welcome here.

---

## License

MIT
