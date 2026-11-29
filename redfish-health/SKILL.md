---
name: redfish-health
description: 通过 Redfish API 采集服务器健康状态、硬件清单与日志，用于兼容性与稳定性测试的前置检查
when_to_use: 需要确认 BMC 是否可达、采集整机硬件清单、导出 SEL 日志，或在测试前后做健康基线比对
allowed_tools: Bash Read Write
---

# Redfish 健康巡检

用 Redfish 对一台 BMC 做标准化巡检：连通性 → 硬件清单 → 健康状态 → 日志导出。
产出的 JSON 可直接用于测试前后的基线比对。

## 前置

确认以下三项，缺一项就停下来问用户：

1. **BMC 地址**：形如 `192.168.1.100`，不要带 `https://`
2. **凭据**：用户名与密码
3. **固件版本**（可选但建议）：`/redfish/v1/Managers/1` 可取

## 执行步骤

### 1. 连通性检查

```bash
curl -sk -u "$BMC_USER:$BMC_PASS" \
  "https://$BMC_HOST/redfish/v1" | jq '{Version, Vendor}'
```

失败时按顺序排查：

| 现象 | 排查方向 |
|---|---|
| 连接超时 | 网络不通或 BMC 未上电；先 `ping` |
| 401 | 凭据错误，或账号被锁定 |
| 404 | BMC 固件过旧不支持 Redfish；试 `/redfish/v1/` 带尾斜杠 |
| SSL 错误 | BMC 自签证书，用 `-k` 跳过校验 |

**注意**：`-k` 跳过证书校验仅用于内网测试环境，不要用在生产。

### 2. 硬件清单

```bash
for ep in Systems Processors Memory Storage; do
  curl -sk -u "$BMC_USER:$BMC_PASS" \
    "https://$BMC_HOST/redfish/v1/Systems/1/$ep" \
    -o "inventory-$ep.json"
done
```

如果 `Processors` 返回空，尝试 `/redfish/v1/Systems/1/Processors/1`。
部分厂商（尤其早期 AMI BMC）需要逐实例取。

### 3. 健康状态汇总

```bash
curl -sk -u "$BMC_USER:$BMC_PASS" \
  "https://$BMC_HOST/redfish/v1/Systems/1" \
  | jq '{Status, PowerState, Boot: .Boot.BootSourceOverrideTarget}'
```

状态判读：

- `Status.Health` 为 `OK` / `Warning` / `Critical` 三级
- `Warning` 需要看具体是哪个组件，不能只看总状态

### 4. 导出 SEL 日志

```bash
curl -sk -u "$BMC_USER:$BMC_PASS" \
  "https://$BMC_HOST/redfish/v1/Managers/1/LogServices/Log1/Entries" \
  | jq -r '.Members[]."@odata.id"' > sel-index.txt

while read -r uri; do
  curl -sk -u "$BMC_USER:$BMC_PASS" "https://$BMC_HOST$uri" \
    | jq -r '[.Created, .Severity, .Message] | @tsv'
done < sel-index.txt > sel.tsv
```

日志路径在不同厂商间差异大，常见替代：

- `/redfish/v1/Managers/1/LogServices/SEL/Entries`
- `/redfish/v1/Systems/1/LogServices/EventLog/Entries`

## 基线比对

测试前后各跑一次，用 `jq` 比对：

```bash
jq -S . before.json > before.sorted
jq -S . after.json  > after.sorted
diff before.sorted after.sorted
```

**关键**：比对前先过滤掉时间戳和计数器字段（`Created`、`ElapsedMinutes` 等），
否则每次都会显示差异，掩盖真实变化。

## 输出要求

巡检结束后给用户一份三行摘要：

```
Redfish 版本: ...
整机健康: OK / Warning（具体组件: ...）
SEL 新增条目: N 条（严重级别: ...）
```

不要把完整 JSON 贴进对话，写到文件里并给出路径。
