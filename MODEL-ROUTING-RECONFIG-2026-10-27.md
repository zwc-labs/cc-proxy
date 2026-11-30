# cc-proxy 路由模型重配置方案（2026-10-27）

承接上一轮（会话 3b0abcce：「两者一起做」= ①三档模型策略 ②匹配健壮性修复）。
本文给出实测依据、最终选型、已落地的代码改动与切换/回滚步骤。

## 0. TL;DR

| 档位 | 原配置 | 最终配置 | 变化 |
|---|---|---|---|
| L1 opus | `glm-5.3` | `glm-5.3` | 不变 |
| L2 sonnet | `glm-5.3-flash` | **`deepseek-v4-flash`** | 换 |
| L3 haiku | `EFundGPT-free` | `EFundGPT-free` | 不变 |
| L4 fable | `kimi-k3` | **`gpt-6.1-sol`（Responses 端点）** | 换 |

- fable 档必须走 Responses：该 profile 声明 `wire_api = "responses"`，
  请求 `POST /v1/responses`；Chat Completions 不作为回退路径。
- L2 是最高频档（2101 次），glm-5.3-flash 20k 上下文 TTFT 实测 10.5s（另一次 32.7s），
  换 deepseek-v4-flash 后 2.5s。
- 健壮性修复已落地并通过全量测试（354 passed）：日期后缀归一化、
  fallback 计数/告警、`/health` 暴露解析统计、启动期映射目标校验。
- 生产曾于 16:43 全量切到「opus=gpt-6.1-sol」，16:46 按最终决策回退 opus 并把
  fable 指向 gpt-6.1-sol；两轮都经影子实例验证，可一键回滚。

## 1. 运行态事实（本机实测）

- 进程：`/opt/homebrew/bin/cc-proxy`，launchd `com.zwc.cc-proxy`，
  监听 `127.0.0.1:11441`。
- 生产配置：`MODEL_CONFIG_PATH=/Users/zwc/.config/cc-proxy/config.toml`。
  仓库内 `config.toml` 是旧版，**不是**运行配置。
- 上游：`ESWITCH_URL=http://clawbot:11434`（oneapi/eswitch 网关）。
- 无热加载：改配置必须 `launchctl kickstart -k gui/501/com.zwc.cc-proxy`。
- 客户端（`~/.claude/settings.json` env）：
  - `ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-7[1m]`
  - `ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-4-6[1m]`
  - `ANTHROPIC_DEFAULT_HAIKU_MODEL=claude-haiku-4-5`
  - `ANTHROPIC_DEFAULT_FABLE_MODEL=claude-fable-5[1m]`、`GOAL_JUDGE_MODEL=claude-haiku-4-5`
- 实际调用量（改造前日志）：`glm-5.3-flash` 2101、`glm-5.3` 1848、
  `EFundGPT-free` 345、`kimi-k3` 0。L2 是最高频档位。

## 2. 实测延迟（2026-10-27，经 clawbot:11434）

单位：秒。短请求=16 token 上限；工具调用=带 `get_weather` 工具强制调用；
20k TTFT=约 2 万 token 上下文下的首 token 延迟（流式）。

| 模型 | 短请求 | 工具调用 | 20k TTFT（effort） |
|---|---|---|---|
| `deepseek-v4-flash` | 1.0–1.2 | **1.17** | **2.50 (high) / 6.31 (max)** |
| `glm-5.3` | 1.10 | 1.43 | 3.18 (high) / 8.20 (max) |
| `glm-5.3-flash`（原 L2） | 2.49–2.65 | 2.34 | 10.55 (high) / 7.72 (max)；另一次 32.7 |
| `deepseek-v4-pro` | 1.26–1.38 | 1.55 | 9.96 (max) |
| `gpt-6.1-sol` | 3.31（Responses 非流式） / 4.09（xhigh） | 3.97（Chat） | 8.16 (high) |
| `gpt-6-sol` | 1.76–2.27 | 2.53 | — |
| `qwen3.8-max` | 1.47–1.68 | 3.13 | 10.11 (high) |
| `minimax-m3` | 0.98–1.15 | 5.08 | — |
| `kimi-k3` | 2.12–2.56（content 为空） | 6.22 | — |
| `EFundGPT-free`（L3） | **0.31–0.41** | 1.59 | — |

结论：
1. **glm-5.3-flash 比 glm-5.3 更慢**（短请求 2.4x、20k TTFT 3–10x），却承担最高频的
   sonnet 档，是当前体验瓶颈，必换。
2. deepseek-v4-flash 延迟全面优于它，工具调用稳定。
3. kimi-k3 有空 content 现象（cc-proxy 有 empty-text guard 兜底）、工具调用 6.2s，
   不再适合承载 fable 档。
4. EFundGPT-free 是唯一 0.3s 级模型，适合机械任务/裁判，保留。

## 3. 能力与价格参考（外部数据，方向性）

Artificial Analysis Intelligence Index（v4.3.2，经 felloai 引述）：

| 模型 | AA 指数 | 官方价（输入/输出，USD/1M） |
|---|---|---|
| **GPT-6.1 Sol** | **51.8** | $2 / $10 |
| DeepSeek V4.1 Flash | 45.1 | $0.30 / $1.20（峰值），$0.15 / $0.60（低谷） |
| GLM-5.3 | 44.8 | $1.40 / $4.40 |
| GLM-5.3-Flash | 41.8 | $0.15 / $0.50 |
| GPT-6 Luna | 38.1 | $0.10 / $0.50 |
| DeepSeek V4 Pro | 36.0 | $1.32 / $3.96（峰值） |

来源：
- https://felloai.com/cs/glm-vs-other-ai/
- https://glm-ai.chat/comparison/glm-ai-vs-deepseek/
- https://www.datalearner.com/leaderboards/external/aa-quality-index

注意：不同榜单口径差异大（AA v4.0/v4.3.2、Neura、厂商自述），只能做方向判断；
网关实际计费也可能与官方价不同，以上价格仅作相对比较。

## 4. 最终选型

### L1 opus → 保持 `glm-5.3`
- 与 deepseek-v4-flash 能力基本持平（44.8 vs 45.1），`reasoning_replay=false`
  不膨胀上下文；是主会话方案/评审层的稳定基线。
- 高难任务可由客户端切到 fable 档获得 gpt-6.1-sol 的更强推理。

### L2 sonnet → `deepseek-v4-flash`
- 能力 45.1 vs 41.8（+3.3）；20k TTFT 2.5s vs 10.5s；工具调用 1.17s vs 2.34s。
- 单价约为 glm-5.3-flash 的 2 倍，但它是高频档，延迟收益直接落在每个 subagent 上。

### L3 haiku → 保持 `EFundGPT-free`
- 0.3s 级延迟 + 免费额度，适合机械任务与裁判。

### L4 fable → `gpt-6.1-sol`（Responses）
- 能力：AA 51.8，比 glm-5.3 高 7 分，是当前网关可用的最高档。
- 实测：短请求 1.37s（线上）/ 3.3–4.1s（影子，含冷启动）；20k TTFT 8.16s@high。
- 成本：$2/$10；fable 档调用量低，成本影响可控。
- 端点：必须 `POST /v1/responses`，由 profile 的 `wire_api = "responses"` 保证；
  `reasoning.effort` 由 `[providers.gpt.effort_map]` 映射；`xhigh` 并到 `max`（客户端最高档=上游最高档）。
- 已验证：非流式、流式、工具调用、多轮工具回环、thinking 历史、
  xhigh effort 下返回 thinking（来自 reasoning summary）。

### 思考模式 → GPT effort（2026-10-27 第二轮新增）

实测网关 `gpt-6.1-sol` 的真实白名单并不稳定：部分后端只接受
`low / medium / high / xhigh / max`（`none`、`minimal` 直接 400），
另一些后端接受 `none` 但回显 `high`。因此**永不发送 `none`**，"关闭思考"落到最低档。

Responses 路径的 effort 优先级：`output_config.effort` > thinking budget > 旧兜底 `max`。

| Claude Code 思考模式 | 发送的 `reasoning.effort` |
|---|---|
| `disabled` | `low`（summary 置空 → 不产生 thinking 块） |
| budget < 4096 | `low` |
| 4096–9999 | `medium` |
| 10000–19999 | `high` |
| ≥ 20000 / ultrathink | `max` |
| `adaptive` / budget 0 | `high` |
| 无 thinking 字段 | 不发 `reasoning`（保持旧 wire 形状） |
| 显式 `output_config.effort` | 优先；gpt 的 `xhigh` 映射为 `max`（客户端最高=上游最高） |

日志新增四个字段便于核对：`inbound_effort`、`thinking_budget`、
`reasoning_effort`、`reasoning_summary`。

### 未采用
- `kimi-k3`（6.2s 工具调用 + 空 content）、`minimax-m3`（5.1s）、
  `qwen3.8-max`（3.1s 工具调用 / 10.1s TTFT，无优势）、`deepseek-v4-pro`
  （AA 36 且 9.96s TTFT）。
- `gpt-6-sol` / `gpt-6-luna`：作为 gpt-6.1-sol 的降级备选，暂不启用。

## 5. 代码改动（已落地，未提交）

1. **新增 `src/model_resolution.rs`**
   - 解析顺序：profile 直通（剥 `[1m]`）→ 精确映射 → 结构后缀归一化
     （`-YYYYMMDD` / `-latest` / Bedrock `-vN:M`，可连续剥）→ 默认模型兜底。
   - 每次解析分类计数；`normalized`/`fallback` 首次出现打 WARN（含 inbound、
     matched、upstream 字段），后续降为 debug，避免刷日志。
   - 进程级统计：`profile_hits` / `mapping_hits` / `normalized_hits` / `fallbacks`
     + 出问题的 inbound 名称（各上限 64 条，防内存膨胀）。
2. **单次解析**：`routes/messages.rs` 解析一次后把结果传给 chat/responses 转换器
   （新增 `convert_request_with_model`），避免同一请求被计数两次。
3. **`/health` 增强**：返回 `config`（default_model/model_profiles/providers/mapping_keys）
   和 `model_resolution` 统计，运维可直接判断「改的哪份配置、有没有静默降级」。
4. **启动校验**（`config.rs`）：
   - `[models.mapping]` 的目标必须能解析到 model profile，否则 panic（此前写错值
     会绕过 effort/thinking 处理、到请求期才 4xx）；
   - 映射 key 若与 profile 名/别名同名（永远不会命中）打 WARN。
5. **测试**：新增 14 个用例（归一化、兜底计数、启动校验、端到端 dated id），
   合计 354 passed；clippy 无告警。

## 6. 验证结果

| 场景 | 结果 |
|---|---|
| `cargo test` | 354 passed / 0 failed |
| `cargo clippy --all-targets` | 无 warning / error |
| 生产配置影子实例 :11442 | 原三档路由正确；dated id 归一化命中；未知模型 fallback=1 且 WARN 带字段 |
| 首版草案影子实例 :11443 | opus → gpt-6.1-sol（Responses），已验证流式/工具/多轮回环/thinking |
| 终版草案影子实例 :11443 | opus → glm-5.3；sonnet → deepseek-v4-flash；fable → gpt-6.1-sol（Responses）；haiku → EFundGPT-free |
| 线上四档（:11441） | opus 1.45s / sonnet 1.11s / fable 1.37s / haiku 0.52s，全部 200 |
| 计数准确性 | 每请求各计 1 次（修复前 2 次） |
| 重启后日志 | 零 ERROR；唯一 WARN 来自 24-token 测试触发的 empty-text guard（预期行为） |

## 7. 切换步骤

```bash
# 0) 备份
cd /Users/zwc/.config/cc-proxy
cp config.toml "config.toml.bak-$(date +%Y%m%d-%H%M)"
cp /opt/homebrew/bin/cc-proxy "/opt/homebrew/bin/cc-proxy.bak-$(date +%Y%m%d-%H%M)"

# 1) 安装新二进制（含健壮性修复）
install -m 755 /Users/zwc/Project/cc-proxy/target/release/cc-proxy /opt/homebrew/bin/cc-proxy

# 2) 切换配置（草案：opus=glm-5.3、sonnet=deepseek-v4-flash、fable=gpt-6.1-sol）
cp config.toml.draft-20261027 config.toml

# 3) 重启（无热加载）
launchctl kickstart -k gui/501/com.zwc.cc-proxy

# 4) 验证
curl -s http://127.0.0.1:11441/health | python3 -m json.tool
tail -f /Users/zwc/.local/state/cc-proxy/cc-proxy.out.log
```

验证要点：
- `/health` 出现 `config` 与 `model_resolution` 两块，`model_profiles=9`；
- opus 请求日志出现 `OpenAI request built ... model=glm-5.3`；
- sonnet 请求日志出现 `OpenAI request built ... model=deepseek-v4-flash`；
- fable 请求日志出现 `Responses request built ... model=gpt-6.1-sol`；
- `model_resolution.fallbacks` 保持 0。

回滚：还原两个 `.bak-*` 文件后再次 `kickstart -k`。

## 8. 风险与待决

1. **fable 走 Responses 首次投产**：此前生产只用 Chat Completions（gpt-5.6-luna 零调用）。
   已覆盖流式/工具/多轮回环/thinking，长期稳定性观察首日日志。
2. **思考块来源**：gpt provider 的 `reasoning_field` 为空，thinking 来自 Responses 的
   reasoning summary；若上游不返回 summary，客户端看不到思考内容（不影响结果）。
3. **GPT `none` 不可用**：网关多后端校验不一致，部分后端对 `none`/`minimal` 返回 400。
   代码已保证永不发送这两个值；"关闭思考"表现为 `low`（仍可能产生少量 reasoning tokens，
   但不会返回 thinking 块）。
4. **Chat 路径未改**：glm/deepseek 仍只认 `output_config.effort`，thinking budget
   不参与降档（保持旧行为）；如需与 Responses 路径统一，是独立改动。
5. **成本**：L2 单价约为 glm-5.3-flash 的 2 倍；fable 档单价 $2/$10，调用量低。
6. **EFundGPT effort 被压低**：`high → low`，`GOAL_JUDGE_MODEL=claude-haiku-4-5`
   走 haiku 档时裁判只拿到 low effort；如需提升可改 `high → medium`（未改，独立决策）。
7. **死键**：`claude-opusplan` / `opusplan` 实际不会作为模型名传入；
   `claude-sonnet-4-7` 等键当前零命中——保留无害，可后续清理。
8. 本次改动未 git commit（按约定不主动提交）。

## 9. 执行记录

### 第一轮（16:43）：opus → gpt-6.1-sol
- 备份：`config.toml.bak-20261027-164356`、`cc-proxy.bak-20261027-164356`；
- 新二进制 9,201,424 bytes，配置 md5 `bf016beb…`；
- kickstart 后 PID 86328，四档验证通过（opus 走 Responses）。

### 第二轮（16:46，最终版）：opus 回退 glm-5.3，fable → gpt-6.1-sol
- 备份：`config.toml.bak-20261027-164626`（二进制未变，沿用第一轮安装版本）；
- 新配置 md5 `ad80f1b23f5305ec54a0c6ae5f5def72`，9 个 profile 名称唯一；
- kickstart 后 PID 92147，`state=running`；
- 线上实测：
  - opus → `glm-5.3`（Chat）1.45s，thinking+text；
  - sonnet → `deepseek-v4-flash` 1.11s；
  - fable → `gpt-6.1-sol`（Responses）1.37s；
  - haiku → `EFundGPT-free` 0.52s；
  - `/health.model_resolution`：mapping_hits=4、fallbacks=0。
- 回滚命令：
  ```bash
  cd /Users/zwc/.config/cc-proxy
  cp config.toml.bak-20261027-164626 config.toml
  launchctl kickstart -k gui/501/com.zwc.cc-proxy
  ```
- 观察项（首日）：`/health` 的 `fallbacks` 是否保持 0；日志中 `Responses` 相关
  WARN/ERROR；fable 档长上下文的 TTFT。

### 第三轮（17:02）：思考模式 → GPT effort 映射
- 备份：`config.toml.bak-20261027-170238`、`cc-proxy.bak-20261027-170238`；
- 配置变更仅为注释（记录 `none`/`minimal` 不可用），数值未变；
- 代码：新增 `effort_from_thinking`，Responses 路径按 thinking budget 分档；
  disabled 固定最低档并关闭 summary；日志新增 effort 四字段；
- 测试：360 passed、clippy 零告警；
- kickstart 后 PID 14741，`state=running`；
- 线上实测（fable）：
  - `thinking.disabled` → `reasoning_effort=low`、无 summary、响应仅 text；
  - budget 16000 → `high`；
  - budget 2048 + `output_config.effort=xhigh` → `xhigh`；
  - opus / sonnet 路由与 effort 未受影响；
  - 重启后零 WARN/ERROR。
- 回滚：还原 `cc-proxy.bak-20261027-170238`（配置可保留，仅注释差异）后 kickstart。

### 第四轮（17:11，方案 C）：gpt 的 xhigh 并入 max
- 变更：仅配置 `[providers.gpt.effort_map] xhigh = "max"`，二进制未变；
- 影子 :11443 验证：显式 xhigh→`max`；budget 32000→`max`；16000→`high`；
  disabled→`low`；2048→`low`（全部 200）；
- kickstart 后 PID 24402；
- 线上：fable + `output_config.effort=xhigh` → 日志 `reasoning_effort=Some("max")`；
  opus / sonnet 路由正常；
- 回滚：`cp config.toml.bak-20261027-170238 config.toml` 后 kickstart
  （该备份仍是 `xhigh = "xhigh"`）。
