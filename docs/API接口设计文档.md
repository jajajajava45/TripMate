# API 接口设计文档

**作品名称**：周末同行 TripMate
**赛事**：第二十届全国大学生软件创新大赛 · AI 融入日常
**文档版本**：v0.1（评审稿）
**编写日期**：2026-12-18
**配套文档**：`SRS_PRD.md`（需求）、`用户故事(1).md`（场景）、`系统架构设计文档.md`（分层与端云协同）
**状态**：待团队评审确认

---

## 1. 范围与定位

本文件定义 TripMate 的**端云接口**与**工具适配契约**，覆盖：

- 端侧 App / 手表 / 耳机 / 平板 与云端编排层之间的 HTTPS 与 WSS 接口；
- 云端编排层调用地图、天气、票务、住宿、日历、订单、支付的统一工具契约；
- 任务状态机、确认网关、溯源标签、记忆与审计在接口层的表达方式。

不在本文件范围：第三方服务自身的私有接口、真实支付渠道对接、运营后台接口。

**三条硬约束**（贯穿所有接口）：

1. 原始 L3 数据（截图、语音、聊天原文、证件号、支付凭据）不得出现在任何请求或响应体中，端侧只上报脱敏字段；
2. 任何 `write` 类工具调用必须携带一次性 `ConfirmationToken`，无令牌一律返回 `CONFIRMATION_REQUIRED`；
3. 任何价格、班次、天气、推荐理由必须携带 `source_meta`，`is_mock=true` 不得缺省或伪装为真实来源。

---

## 2. 通用约定

### 2.1 基础信息

| 项 | 值 |
| --- | --- |
| Base URL | `https://api.tripmate.local/v1`（演示环境，支持无外网 Mock） |
| 实时通道 | `wss://api.tripmate.local/v1/stream` |
| 编码 | `application/json; charset=utf-8` |
| 时间 | ISO 8601 带时区偏移，如 `2026-12-19T08:40:00+08:00` |
| 鉴权 | `Authorization: Bearer <device_jwt>`；令牌与设备绑定，`write` 类动作必须由手机端令牌发起 |

### 2.2 请求头

| 头 | 必需 | 说明 |
| --- | --- | --- |
| `Authorization` | 是 | 设备令牌，载荷含 `device_id`、`role`（`phone` / `watch` / `buds` / `tablet`） |
| `X-Thread-Id` | 视接口 | 当前行程线程 ID，用于日志与限流归并 |
| `Idempotency-Key` | `write` 类必需 | 形如 `{thread_id}:{action_id}`，24 小时内同键重复请求返回首次结果 |
| `If-Match-Version` | 状态写入必需 | 客户端看到的线程版本号，服务端版本不一致返回 `409 STATE_VERSION_CONFLICT` |
| `X-Client-Version` | 是 | 端侧版本，用于降级与兼容判断 |
| `X-Pi-Class` | 否 | 请求携带的最高数据分级，服务端据此二次校验字段 |

### 2.3 统一响应包

```json
{
  "ok": true,
  "data": {},
  "error": null,
  "trace": {
    "trace_id": "trc_9f2c1a",
    "thread_id": "trip-2026-wk48-hangzhou",
    "server_time": "2026-12-18T10:44:02+08:00",
    "duration_ms": 218
  }
}
```

失败时 `ok=false`，`data=null`：

```json
{
  "ok": false,
  "data": null,
  "error": {
    "code": "CONFIRMATION_REQUIRED",
    "message": "写入类调用缺少有效确认令牌",
    "detail": { "tool_id": "ticket.pay", "confirmation_id": "cfm_7781" },
    "retryable": false
  },
  "trace": { "trace_id": "trc_9f2c1b" }
}
```

### 2.4 错误码

| code | HTTP | 含义 | 端侧处理 |
| --- | --- | --- | --- |
| `INVALID_ARGUMENT` | 400 | 参数校验失败 | 修正后重试 |
| `UNAUTHENTICATED` | 401 | 令牌无效或过期 | 重新认证 |
| `PERMISSION_DENIED` | 403 | 权限未授予（相册/麦克风/日历/位置） | 关闭对应功能，**不换路径绕过，不反复索取** |
| `THREAD_NOT_FOUND` | 404 | 线程不存在或已删除 | 回到列表 |
| `CONFIRMATION_REQUIRED` | 409 | 写入类动作缺确认令牌 | 展示确认卡片 |
| `CONFIRMATION_EXPIRED` | 409 | 令牌过期或已作废 | 提示重新发起，不自动重试 |
| `STATE_VERSION_CONFLICT` | 409 | 版本冲突 | 拉取最新版本后合并或提示 |
| `STATE_TRANSITION_INVALID` | 422 | 非法状态跃迁（如 `candidate` 直接到 `booked`） | 提示当前状态 |
| `CONSTRAINT_VIOLATION` | 422 | 约束不可满足 | 展示 `violations`，不静默降级 |
| `TOOL_TIMEOUT` | 504 | 适配器超时 | 使用缓存并标注“数据可能过期” |
| `TOOL_UNAVAILABLE` | 503 | 熔断中 | 降级为只读/本地规则 |
| `SOURCE_UNVERIFIED` | 422 | 输出缺少来源标签 | 编排层拒绝返回该结论 |
| `PI_CLASS_BREACH` | 422 | 请求体含禁止上云的 L3 字段 | 拒绝并记录审计 |
| `RATE_LIMITED` | 429 | 超过限流 | 按 `retry_after_sec` 退避 |

### 2.5 数据对象

**`SourceMeta`**（溯源标签，随任何数据返回）

```json
{
  "source_id": "src-ticket-20261218-0031",
  "source_type": "real | mock | cache | device_local | user_input",
  "source_name": "票务适配器",
  "retrieved_at": "2026-12-18T10:31:00+08:00",
  "confidence": 0.92,
  "is_mock": true,
  "evidence_snippet": "G7501 二等座 余 27 张 ¥120",
  "staleness": "fresh | cached | expired"
}
```

**`TripThread`**

```json
{
  "thread_id": "trip-2026-wk48-hangzhou",
  "version": 12,
  "state": "locked",
  "title": "杭州两日",
  "members": [
    { "member_id": "m_lin", "display_name": "林晓", "role": "initiator" },
    { "member_id": "m_zhe", "display_name": "阿哲", "role": "member" },
    { "member_id": "m_man", "display_name": "小满", "role": "member" }
  ],
  "constraints": {
    "budget_per_person": 600,
    "currency": "CNY",
    "days": 2,
    "window": { "start": "2026-12-19T08:40:00+08:00", "end": "2026-12-20T19:20:00+08:00" },
    "avoid": ["高强度徒步"],
    "prefer": ["小吃", "夜景", "茶馆"]
  },
  "current_candidate_id": "cand_b",
  "created_at": "2026-12-16T22:10:00+08:00",
  "updated_at": "2026-12-18T10:44:02+08:00"
}
```

**状态枚举**（与架构文档 5.1 一致）
`inspiration` · `constraint_aligned` · `candidate` · `locked` · `booked` · `in_progress` · `disrupted` · `re_planned` · `settled` · `remembered`

**`Candidate`**

```json
{
  "candidate_id": "cand_b",
  "key": "B",
  "title": "西湖慢逛 + 河坊街小吃",
  "summary": "湖滨到河坊街一条线走完，晚上回湖滨看灯",
  "match_score": 4.6,
  "price_per_person": 612,
  "feasible": false,
  "violations": [
    {
      "rule": "budget_exceeded",
      "severity": "warn",
      "detail": "人均超出上限 ¥12",
      "amount": 12,
      "source_ref": "src-ticket-20261218-0031"
    }
  ],
  "match_reason": [
    { "preference": "避开高强度徒步", "evidence": "九溪步道售票页标注强度中", "source_ref": "src-map-20261218-0007" },
    { "preference": "偏好小吃", "evidence": "群语音 ASR 提取“想吃好的”", "source_ref": "src-voice-20261217-0002" }
  ],
  "timeline": [
    { "day": 1, "time": "08:40", "title": "杭州东站", "meta": "高铁 G7501 · ¥120/人", "cost": 120, "source_ref": "src-ticket-20261218-0031", "pending_action_id": "act_pay_ticket" }
  ],
  "budget_breakdown": [
    { "item": "高铁往返", "per_person": 120, "pending": true },
    { "item": "住宿 1 晚", "per_person": 246 },
    { "item": "餐饮", "per_person": 145 },
    { "item": "市内交通", "per_person": 61 },
    { "item": "门票", "per_person": 40 }
  ],
  "source_refs": ["src-ticket-20261218-0031", "src-map-20261218-0007", "src-weather-20261218-0002"]
}
```

---

## 3. 接口总览

| 分组 | 方法 | 路径 | 说明 | 关联需求 |
| --- | --- | --- | --- | --- |
| 线程 | POST | `/threads` | 新建行程线程 | FR-18 |
| 线程 | GET | `/threads` | 列表（分状态） | — |
| 线程 | GET | `/threads/{thread_id}` | 详情（含当前状态与版本） | FR-18 |
| 线程 | GET | `/threads/{thread_id}/versions` | 版本历史与回滚点 | FR-18、FR-20 |
| 感知 | POST | `/threads/{thread_id}/perception-events` | 上报脱敏线索 | FR-01–FR-04、FR-22 |
| 感知 | GET | `/threads/{thread_id}/sources` | 线索与偏好画像 | FR-04、FR-21 |
| 感知 | DELETE | `/threads/{thread_id}/sources/{source_id}` | 删除单条来源 | FR-04、FR-23 |
| 约束 | PUT | `/threads/{thread_id}/constraints` | 写入约束集 | FR-05 |
| 方案 | POST | `/threads/{thread_id}/candidates:generate` | 生成候选方案 | FR-06、FR-07 |
| 方案 | GET | `/threads/{thread_id}/candidates` | 候选列表 | FR-06 |
| 方案 | POST | `/threads/{thread_id}/candidates/{candidate_id}:select` | 锁定方案 | FR-10、FR-18 |
| 行程包 | POST | `/threads/{thread_id}/itinerary` | 生成可执行行程包与写入草稿 | FR-10、FR-11 |
| 确认 | POST | `/confirmations` | 创建确认请求（服务端生成） | FR-12–FR-15 |
| 确认 | GET | `/confirmations/{confirmation_id}` | 查询确认详情 | FR-12 |
| 确认 | POST | `/confirmations/{confirmation_id}:approve` | 用户确认，换取令牌并执行 | FR-12–FR-15 |
| 确认 | POST | `/confirmations/{confirmation_id}:reject` | 用户取消，作废令牌 | FR-12、FR-14 |
| 工具 | POST | `/tools/{tool_id}:invoke` | 只读/占位工具调用 | FR-08、FR-09 |
| 工具 | GET | `/tools/catalog` | 工具目录与契约 | FR-08–FR-10 |
| 扰动 | POST | `/threads/{thread_id}/disruptions` | 注入扰动事件 | FR-19 |
| 扰动 | GET | `/threads/{thread_id}/impact-reports/{report_id}` | 影响报告与替代方案 | FR-19 |
| 扰动 | POST | `/threads/{thread_id}/impact-reports/{report_id}/alternatives/{alt_id}:adopt` | 采纳替代 | FR-20 |
| 结算 | POST | `/threads/{thread_id}/settlement` | 生成 AA 清单与对账差异 | FR-24 |
| 记忆 | POST | `/memory-cards` | 写入长期记忆（需确认） | FR-23、FR-25 |
| 记忆 | GET / DELETE | `/memory-cards`、`/memory-cards/{id}` | 查看 / 删除 | FR-23 |
| 审计 | GET | `/threads/{thread_id}/decision-logs` | 决策日志 | FR-18–FR-21 |
| 多端 | POST | `/devices` | 注册设备与通道 | FR-16 |
| 多端 | GET | `/devices` | 设备与在线状态 | FR-16 |
| 权限 | GET / PATCH | `/permissions` | 权限查询与撤回 | FR-22 |
| 实时 | WSS | `/stream` | 状态、提醒、确认结果推送 | FR-16、FR-17 |

---

## 4. 接口明细

### 4.1 新建行程线程

`POST /threads`

```json
{
  "title": "杭州两日",
  "members": [{ "display_name": "林晓", "role": "initiator" }, { "display_name": "阿哲" }, { "display_name": "小满" }],
  "constraints": {
    "budget_per_person": 600,
    "days": 2,
    "window": { "start": "2026-12-19T08:40:00+08:00", "end": "2026-12-20T19:20:00+08:00" },
    "avoid": ["高强度徒步"],
    "prefer": ["小吃", "夜景"]
  }
}
```

响应 `data`：`TripThread`（`state=inspiration`，`version=1`）。

> 约束缺失时先建线程再补，接口不因缺字段拒绝创建；`state` 只有在约束校验通过后才进入 `constraint_aligned`。

### 4.2 上报感知事件（端侧 → 云端）

`POST /threads/{thread_id}/perception-events`

**请求**（只允许脱敏字段）

```json
{
  "events": [
    {
      "event_id": "evt_ocr_01",
      "source_type": "screenshot_ocr",
      "extracted_fields": { "place": "杭州九溪烟树", "budget_hint": 600, "days": 2 },
      "confidence": 0.93,
      "pi_class": "L1",
      "processed_on": "device",
      "needs_review": false
    },
    {
      "event_id": "evt_asr_02",
      "source_type": "voice_asr",
      "extracted_fields": { "prefer": ["想吃好的"], "avoid": ["太累"] },
      "confidence": 0.88,
      "pi_class": "L1",
      "processed_on": "device",
      "needs_review": false
    }
  ]
}
```

**响应**

```json
{
  "ok": true,
  "data": {
    "accepted": 2,
    "rejected": 0,
    "preference_profile": {
      "destinations": ["杭州"],
      "budget": { "min": 500, "max": 700, "currency": "CNY" },
      "prefer": ["小吃", "夜景", "茶馆"],
      "avoid": ["高强度徒步"],
      "time_window": { "start": "...", "end": "..." },
      "members": 3,
      "source_count": 5,
      "confidence": 0.86
    },
    "state": "inspiration"
  }
}
```

**约束**

- 请求体命中 L3 字段（原始 `image_base64`、`audio_base64`、`raw_text`、`id_number`、`card_number`）时返回 `PI_CLASS_BREACH`，不落库；
- `confidence < 0.7` 或 `needs_review=true` 的事件**不进入约束求解**，只在 `sources` 中标记“待确认”。

### 4.3 约束集写入

`PUT /threads/{thread_id}/constraints`

```json
{
  "budget_per_person": 600,
  "avoid": ["高强度徒步"],
  "prefer": ["小吃", "夜景"],
  "window": { "start": "2026-12-19T08:40:00+08:00", "end": "2026-12-20T19:20:00+08:00" },
  "members": 3
}
```

**响应失败示例（约束冲突不静默过滤）**

```json
{
  "ok": false,
  "error": {
    "code": "CONSTRAINT_VIOLATION",
    "message": "存在无法同时满足的约束",
    "detail": {
      "violations": [
        { "rule": "budget_vs_window", "detail": "620–780 元区间外无法覆盖两日住宿", "severity": "blocker" }
      ]
    }
  }
}
```

### 4.4 生成候选方案

`POST /threads/{thread_id}/candidates:generate`

```json
{ "count": 3, "weights": { "time": 0.25, "budget": 0.25, "effort": 0.15, "weather": 0.15, "member_fit": 0.20 } }
```

**响应 `data`**

```json
{
  "thread_id": "trip-2026-wk48-hangzhou",
  "version": 11,
  "state": "candidate",
  "candidates": [ /* Candidate[]，按 match_score 降序 */ ],
  "degraded": false,
  "tool_errors": []
}
```

- 单个工具失败时 `degraded=true` 并在 `tool_errors` 说明，仍返回可用候选；
- 时延预算 ≤ 5s，超时返回 `TOOL_TIMEOUT` 并附缓存候选（`source_meta.staleness="cached"`）。

### 4.5 锁定方案

`POST /threads/{thread_id}/candidates/{candidate_id}:select`

```json
{ "expected_version": 11, "note": "第二个，但别太早" }
```

响应 `data`：`{ "version": 12, "state": "locked", "locked_snapshot_ref": "snap_v12", "pending_confirmations": 2 }`

- 锁定**不等于**支付，状态最多到 `locked`；
- 版本不一致返回 `STATE_VERSION_CONFLICT`，附当前版本摘要。

### 4.6 生成可执行行程包

`POST /threads/{thread_id}/itinerary`

```json
{ "expected_version": 12, "write_targets": ["ticket", "hotel", "calendar"] }
```

响应 `data`

```json
{
  "itinerary_id": "itn_0012",
  "timeline": [/* 与候选一致的时间轴，含 source_ref */],
  "budget": { "per_person": 612, "total": 1836, "currency": "CNY" },
  "order_drafts": [
    { "draft_id": "drf_ticket_01", "tool_id": "ticket.pay", "amount": 360, "status": "pending_confirmation", "confirmation_id": "cfm_7781" }
  ],
  "calendar_draft": { "draft_id": "drf_cal_01", "status": "pending_confirmation", "confirmation_id": "cfm_7782" },
  "state": "locked"
}
```

> 三者（时间轴、预算、订单草稿）必须一致：`budget.total` 等于草稿金额与未下单项目之和，不一致时编排层拒绝返回。

### 4.7 确认请求与确认闸门

**创建**（由服务端在拦截写入类调用时生成，端侧只读）

`POST /confirmations`（内部调用，端侧令牌不可调用）

```json
{
  "thread_id": "trip-2026-wk48-hangzhou",
  "action_id": "act_pay_ticket",
  "action_type": "payment",
  "priority": "P0",
  "tool_id": "ticket.pay",
  "params": { "train": "G7501", "seat": "二等座", "quantity": 3 },
  "summary": {
    "action": "支付高铁票 3 张 · G7501",
    "targets": ["林晓", "阿哲", "小满"],
    "amount": { "per_person": 120, "total": 360, "currency": "CNY" },
    "consequence": "扣款后如需退订需再次确认并可能产生手续费",
    "source_meta": { "source_name": "票务适配器", "is_mock": true, "retrieved_at": "2026-12-18T10:31:00+08:00" }
  },
  "ttl_seconds": 120,
  "voice_readback": true
}
```

**确认** `POST /confirmations/{confirmation_id}:approve`

```json
{ "device_id": "phone-01", "method": "tap | voice", "voice_readback_confirmed": { "amount": 360, "targets": 3 } }
```

响应

```json
{
  "ok": true,
  "data": {
    "confirmation_token": "ctk_1f9a...",
    "expires_at": "2026-12-18T10:46:02+08:00",
    "execution": { "status": "succeeded", "tool_id": "ticket.pay", "result_ref": "ord_5521" },
    "state": "booked"
  }
}
```

**取消** `POST /confirmations/{confirmation_id}:reject`

```json
{ "reason": "user_cancelled", "device_id": "phone-01" }
```

响应：`{ "status": "rejected", "token_revoked": true, "external_side_effects": 0 }`

**网关规则**

| 规则 | 说明 |
| --- | --- |
| 单次使用 | 令牌一次有效，执行后立即作废 |
| 默认不勾选 | 接口不提供 `prechecked` 字段，端侧不得预选 |
| 取消不重试 | `rejected` 后同 `action_id` 不再自动重建，需用户主动发起 |
| 超时作废 | 超过 `ttl` 返回 `CONFIRMATION_EXPIRED`，不执行“迟到即执行” |
| 语音必须复述 | `method=voice` 时 `voice_readback_confirmed` 必填，金额或对象不一致直接拒绝 |

### 4.8 工具调用（编排层 → 适配器）

`POST /tools/{tool_id}:invoke`

```json
{
  "thread_id": "trip-2026-wk48-hangzhou",
  "action_id": "act_query_ticket",
  "params": { "destination": "杭州", "date": "2026-12-19", "members": 3 },
  "confirmation_token": null
}
```

响应

```json
{
  "ok": true,
  "data": {
    "tool_id": "ticket.query",
    "category": "read",
    "is_mock": true,
    "items": [{ "train": "G7501", "depart": "08:40", "price": 120, "seats_left": 27 }],
    "source_meta": { "source_id": "src-ticket-20261218-0031", "source_type": "mock", "retrieved_at": "2026-12-18T10:31:00+08:00", "confidence": 0.92, "is_mock": true },
    "duration_ms": 412
  }
}
```

**工具契约字段**（`GET /tools/catalog` 返回）

| 字段 | 说明 |
| --- | --- |
| `tool_id` | 如 `map.route`、`weather.forecast`、`ticket.query`、`hotel.query`、`calendar.freebusy`、`order.query`、`pay.execute` |
| `category` | `read` / `placeholder` / `write` |
| `requires_confirmation` | `write` 恒为 `true` |
| `is_mock` | 演示实现必须为 `true`，且响应中同步标注 |
| `input_schema` / `output_schema` | JSON Schema |
| `timeout_ms` | 默认 3000，票务/住宿 5000 |
| `retry` | `{ "max_attempts": 2, "backoff_ms": 500 }` |
| `idempotency_key` | `thread_id + action_id`，写入类必须命中同一键 |
| `pi_class` | 该工具可处理的数据分级上限 |

**工具错误**

| 场景 | 返回 |
| --- | --- |
| 权限未授予 | `403 PERMISSION_DENIED`，不换路径重试 |
| `write` 无令牌 | `409 CONFIRMATION_REQUIRED`，状态置 `suspended` |
| 超时 | `504 TOOL_TIMEOUT`，进入缓存回退 |
| 熔断 | `503 TOOL_UNAVAILABLE`，`retry_after_sec` 给出恢复窗口 |

### 4.9 扰动与重规划

`POST /threads/{thread_id}/disruptions`

```json
{
  "type": "weather | transport_delay | ticket_sold_out | booking_cancelled | member_dropout | budget_overrun | permission_changed",
  "detail": { "weather": "中雨", "window": "12:00–18:00" },
  "detected_by": "device | tool | user",
  "source_meta": { "source_name": "天气服务", "is_mock": true, "retrieved_at": "2026-12-19T09:12:00+08:00" }
}
```

响应 `data`：`{ "state": "disrupted", "impact_report_id": "imp_0031", "affected_nodes": 4, "requires_adoption": true }`

`GET /threads/{thread_id}/impact-reports/{report_id}`

```json
{
  "impact_report_id": "imp_0031",
  "reason_chain": [
    { "node": "九溪步道", "impact": "户外段无法进行", "severity": "high", "source_ref": "src-weather-..." },
    { "node": "门票预约", "impact": "不可退改", "severity": "medium", "source_ref": "src-order-..." },
    { "node": "返程高铁", "impact": "延误 40 分钟", "severity": "medium", "source_ref": "src-ticket-..." }
  ],
  "alternatives": [
    {
      "alternative_id": "alt_1",
      "title": "室内茶馆 + 博物馆",
      "diff": "替换 2 个站点，其余不变",
      "extra_cost_per_person": 0,
      "requires_confirmation": ["message_send"]
    },
    {
      "alternative_id": "alt_2",
      "title": "推迟到周日早出发",
      "diff": "改签 G7501 → G7503",
      "extra_cost_per_person": 15,
      "requires_confirmation": ["ticket_change", "message_send"]
    }
  ],
  "original_state_ref": "snap_v12"
}
```

`POST .../alternatives/{alt_id}:adopt`

```json
{ "expected_version": 14, "adopt_confirmed_changes_only": true }
```

响应：新版本行程，`state=re_planned`；未采纳时共享行程保持原状态，原快照可回溯。

### 4.10 结算与记忆

`POST /threads/{thread_id}/settlement`

```json
{ "include_photo_clusters": true, "include_receipts": true }
```

响应

```json
{
  "settlement_id": "stl_0007",
  "aa_summary": [{ "member": "林晓", "paid": 620, "share": 612, "delta": 8 }],
  "discrepancies": [
    { "type": "duplicate_charge", "amount": 60, "merchant": "景区停车场", "action_draft": "drf_refund_01", "status": "pending_confirmation" }
  ],
  "travelogue_draft_ref": "doc_0031",
  "state": "settled"
}
```

`POST /memory-cards`

```json
{
  "type": "preference",
  "value": { "prefer": ["小吃"], "avoid": ["高强度徒步"] },
  "purpose": "下次出游规划",
  "consent": { "granted": true, "confirmation_id": "cfm_9102" },
  "source_ref": "src-voice-20261217-0002"
}
```

- 无有效 `confirmation_id` 返回 `409 CONFIRMATION_REQUIRED`（记忆类 P2）；
- `DELETE /memory-cards/{id}` 级联删除关联 `source_ref`，删除后新会话不再参与推荐。

### 4.11 决策日志

`GET /threads/{thread_id}/decision-logs?limit=50&before=2026-12-18T10:00:00+08:00`

```json
{
  "items": [
    {
      "log_id": "log_0031",
      "actor": { "type": "user", "member_id": "m_lin", "device_id": "phone-01" },
      "action": "payment_confirm",
      "object": { "tool_id": "ticket.pay", "targets": 3 },
      "amount": 360,
      "source_meta": { "source_name": "票务适配器", "is_mock": true },
      "decision": "approved",
      "state_before": "locked",
      "state_after": "booked",
      "version": 13,
      "timestamp": "2026-12-18T10:44:02+08:00"
    }
  ]
}
```

> 日志字段不含 L3 原始内容；仅供审计与“为什么改成这样”的追问。

### 4.12 设备与实时通道

`POST /devices`：`{ "device_id": "watch-01", "role": "watch", "capabilities": ["haptic", "glance"] }`

`WSS /stream`：连接后发送 `SyncEnvelope`，端侧按 `type` 分发，`ack_required=true` 时必须回 ACK。

```json
{
  "event_id": "evt_9931",
  "thread_id": "trip-2026-wk48-hangzhou",
  "version": 14,
  "type": "state | alert | confirm | memory | tool_result",
  "payload": { "state": "disrupted", "summary": "降雨可能影响九溪段，建议改室内", "severity": "medium" },
  "pi_class": "L1",
  "source": { "source_id": "src-weather-...", "retrieved_at": "2026-12-19T09:12:00+08:00" },
  "device_id": "phone-01",
  "ack_required": true,
  "created_at": "2026-12-19T09:12:03+08:00"
}
```

**通道与粒度（服务端按场景路由）**

| 场景 | 通道 | 允许载荷 |
| --- | --- | --- |
| 静止/室内 | 手机 | 完整卡片、金额、来源 |
| 骑行/步行 | 手表 + 耳机 | 摘要、金额与对象、确认入口；**禁止全屏弹窗** |
| 多人查看 | 平板 | 时间轴与方案对比，无支付凭据 |
| 未响应 | 手机降级提醒 | 延后一次，单次扰动提醒 ≤ 2 次 |

**禁止推送到手表/耳机**：证件号、支付凭据、完整聊天原文、`pi_class=L3` 的任何字段。

---

## 5. 关键流程时序（接口视角）

### 5.1 碎片 → 方案

```text
端侧 App           云端编排                工具层
  │  POST /perception-events (脱敏)          │
  │─────────────────────►│                   │
  │                      │ POST /tools/map.route:invoke
  │                      │──────────────────►│
  │                      │◄── items + source_meta
  │  POST /candidates:generate              │
  │─────────────────────►│                   │
  │◄── 3 个候选 + violations + source_refs   │
```

### 5.2 锁定 → 支付确认

```text
端侧  │ POST :select (expected_version=11) → version=12 state=locked
服务端│ 拦截 ticket.pay → 生成 confirmation (cfm_7781, ttl=120s)
端侧  │ 弹窗 + 语音复述「¥360，三人」→ POST cfm_7781:approve (method=tap|voice)
服务端│ 发放一次性 ctk → 执行 → state=booked → 写决策日志
端侧  │ 取消路径：POST cfm_7781:reject → external_side_effects=0
```

### 5.3 扰动 → 重规划

```text
工具/端侧 │ POST /disruptions (weather)
服务端    │ 构建影响图 → GET impact-report (reason_chain + alternatives)
端侧      │ 手表震动 + 耳机播报（低打扰），手机展示影响卡片
端侧      │ POST alternatives/alt_1:adopt (expected_version=14) → state=re_planned
          │ 未采纳：共享行程保持 v14 不变，原快照可回溯
```

---

## 6. 非功能约定

| 项 | 约定 |
| --- | --- |
| 时延预算 | 端侧解析 ≤ 2s（本接口不承载）；`candidates:generate` ≤ 5s；`disruptions` 至影响报告 ≤ 3s |
| 幂等 | 所有 `write` 类接口基于 `Idempotency-Key`，24 小时去重，重复请求返回首次结果，不二次扣款 |
| 重试 | 仅 `retryable=true` 且非资金类的请求允许自动重试，最多 2 次，退避 500ms 起 |
| 限流 | 单设备 60 次/分钟，`candidates:generate` 10 次/分钟；超限 `429` |
| 离线 | 端侧缓存最近一版候选与行程；恢复网络后按 `version` 补写，令牌过期则丢弃写入 |
| 审计 | 所有确认、写入、状态迁移落 `decision-logs`，保留期 `[待团队确认]` |
| 兼容 | 破坏性变更升主版本；状态枚举只增不改，未知状态端侧降级显示原文 |

---

## 7. 安全边界检查表（评审用）

| 检查点 | 接口层保障 |
| --- | --- |
| 原始截图/语音不上云 | `/perception-events` 只接受 `extracted_fields`，命中 L3 字段返回 `PI_CLASS_BREACH` |
| 未确认不产生外部副作用 | `write` 工具必须令牌；`reject` 返回 `external_side_effects=0` |
| Mock 不得伪装 | `is_mock` 在 `ToolResult` 与 `SourceMeta` 双重标注，缺失时编排层返回 `SOURCE_UNVERIFIED` |
| 取消后不重试 | 同一 `action_id` 在 `rejected` 后需新请求，服务端不自动重建 |
| 手表/耳机不泄露敏感 | `/stream` 按 `role` 裁剪载荷，L3 字段在路由层剥离 |
| 权限撤回立即生效 | `PATCH /permissions` 后相关 `read` 工具返回 `PERMISSION_DENIED`，不换路径 |

---

## 8. 需求追踪

| FR | 对应接口 |
| --- | --- |
| FR-01–FR-04 | `POST /perception-events`、`GET /sources`、`DELETE /sources/{id}` |
| FR-05–FR-07 | `PUT /constraints`、`POST /candidates:generate` |
| FR-08–FR-10 | `POST /tools/{tool_id}:invoke`、`POST /itinerary` |
| FR-11–FR-15 | `POST /confirmations`、`:approve`、`:reject` |
| FR-16–FR-17 | `WSS /stream`、`POST /devices` |
| FR-18–FR-20 | `GET /versions`、`POST /disruptions`、`.../alternatives/{id}:adopt` |
| FR-21 | 所有响应中的 `source_meta`、`GET /decision-logs` |
| FR-22 | `PI_CLASS_BREACH`、`GET/PATCH /permissions` |
| FR-23–FR-25 | `POST /memory-cards`、`DELETE /memory-cards/{id}`、模板复用 |

---

## 9. 待团队确认项

1. `ConfirmationToken` TTL（本稿 120s）与语音确认的时限；
2. `/candidates:generate` 的权重是否对外开放由用户调整；
3. 决策日志与行程状态的保留周期；
4. 演示环境是否统一走 `is_mock=true` 的单一套适配器；
5. 平板共享视图是否需要独立的只读令牌与短链。

---

> 本文档为评审稿，接口字段与状态机以 `系统架构设计文档.md` 第 5、6、8 章为准；如有冲突，先改架构文档再改本文件。
