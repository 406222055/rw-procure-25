# 采购协同台

`rw-procure` 是一个本地演示用的采购协同 Web 应用，覆盖采购申请、供应商报价、报价选定、审批、采购单生成、收货登记和异常记录。前后端都放在同一个项目里，后端用 Node.js 原生 HTTP 服务提供接口和静态页面，不需要安装第三方依赖。

## 目录结构

```text
rw-procure/
|-- backend/
|   |-- data.json
|   |-- schema.sql
|   `-- server.js
|-- frontend/
|   |-- app.js
|   |-- index.html
|   `-- styles.css
`-- README.md
```

## 启动方式

```bash
cd D:\project\rw-procure\backend
node server.js
```

启动后访问：

- 前端页面：http://localhost:5192
- 初始化接口：http://localhost:5192/api/bootstrap

如需更换端口：

```bash
$env:PORT=5195; node server.js
```

## 主要功能

- 采购申请：录入物品、品类、部门、申请人、数量、预算、需用日期和采购原因。
- 供应商报价：同一申请可追加多家供应商报价，记录单价、交付天数、质保和备注。
- 报价选定：选定报价后申请进入待审批，已生成采购单后不能再切换报价。
- 分级审批：采购金额达到 5000 元时需要部门负责人和财务审核都通过，金额低于 5000 元只需要部门负责人通过。
- 采购单：审批满足条件后自动生成采购单，保留供应商、数量、单价和总金额。
- 收货登记：支持部分收货和全部收货，收货数量不能超过采购数量。
- 异常记录：采购单可登记少发、破损、延期等异常，并同步影响申请和采购单状态。
- 看板统计：展示申请总数、待审批、待收货采购单、未关闭异常和已下单金额。

## 数据说明

演示数据保存在 `backend/data.json`，每次提交申请、追加报价、审批、收货或登记异常都会写回该文件。

`backend/schema.sql` 提供关系型数据库建表脚本，包含供应商、采购申请、供应商报价、审批、采购单、收货、异常和操作记录，并带有主键、索引、外键、约束和初始化供应商数据。

## 注意事项

- 当前版本用于本地演示和任务评审，没有登录鉴权和生产级并发控制。
- 前端和接口由同一个 Node 服务提供，不需要额外配置跨域。
- 如需重置演示数据，可以替换或恢复 `backend/data.json`。

---

## 状态机完整说明

### 一、状态枚举与数据结构分布

系统共定义 8 种状态，状态值同时存储在**主申请**和**采购单**两个数据结构中，审批和异常信息通过关联表体现：

| 状态值 | 显示标签 | 存储位置 | 说明 |
|--------|----------|----------|------|
| `quote_pending` | 待报价 | `requests.status` | 已提交申请，等待供应商报价 |
| `pending_approval` | 待审批 | `requests.status` | 已选定报价，等待审批通过 |
| `approved` | 已审批 | `requests.status` | 代码定义但实际不会停留，审批通过后直接跳转 `ordered` |
| `ordered` | 已下单 | `requests.status` / `orders.status` | 审批满足条件，自动生成采购单 |
| `partially_received` | 部分收货 | `requests.status` / `orders.status` | 部分货物已签收 |
| `received` | 已收货 | `requests.status` / `orders.status` | 全部货物已签收，正常终态 |
| `exception` | 有异常 | `requests.status` / `orders.status` | 登记异常，锁定终态 |
| `rejected` | 已驳回 | `requests.status` | 审批驳回，可复活终态 |

**关联数据结构**：
- `approvals` 表：通过 `role`（部门负责人 / 财务审核）+ `decision`（approved / rejected）记录审批结果
- `exceptions` 表：通过 `status`（open）记录未关闭异常
- `orders.receivedQuantity`：累计收货数量，用于判断部分/全量收货

### 二、状态流转全链路图

```
                     提交申请
                        ↓
                 quote_pending ←───────────┐
                        │   追加报价       │
                        ↓                  │
    重新选报价 → pending_approval          │ 追加报价
                        │                  │
           ┌────────────┴────────────┐     │
           │                         │     │
           ↓ 审批通过                ↓ 审批驳回
   分级审批条件满足 → ordered      rejected
           │              │           │
           │              │ 登记异常   │ 追加报价
           │              ↓           │
           │         exception        │
           │                          │
           ↓ 收货                     │
   partially_received ────┐           │
           │              │ 登记异常   │
           ↓ 收齐         ↓           │
       received       exception        │
           │                          │
           │ 登记异常                 │
           ↓                          │
       exception                      │
                                      │
                                      └──────────┘
```

### 三、各状态合法前置条件与跃迁操作

| 操作 | 触发入口 | 允许的前置状态 | 目标状态 | 代码位置 |
|------|----------|----------------|----------|----------|
| 提交采购申请 | 前端表单 `POST /api/requests` | (初始) | `quote_pending` | [server.js L252-L286](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L252-L286) |
| 追加供应商报价 | 详情页表单 `POST /api/requests/:id/quotes` | `quote_pending`、`pending_approval`、`rejected` | `quote_pending` | [server.js L288-L331](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L288-L331) |
| 选定报价 | 报价卡片按钮 `POST /api/requests/:id/select-quote` | 任意（需存在对应报价） | `pending_approval` | [server.js L333-L355](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L333-L355) |
| 审批通过 | 审批表单 `POST /api/requests/:id/approve` | `pending_approval` | 满足条件→`ordered`，否则保持 `pending_approval` | [server.js L357-L397](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L357-L397) |
| 审批驳回 | 审批表单 `POST /api/requests/:id/approve` | `pending_approval` | `rejected` | [server.js L386-L389](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L386-L389) |
| 登记收货 | 采购单卡片 `POST /api/orders/:id/receive` | `ordered`、`partially_received` | 收齐→`received`，否则→`partially_received` | [server.js L399-L444](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L399-L444) |
| 登记异常 | 采购单卡片 `POST /api/orders/:id/exception` | 任意（订单存在即可） | `exception` | [server.js L446-L478](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L446-L478) |

### 四、状态回退场景

系统存在 **3 种状态回退** 机制，是理解完整链路的关键：

1. **追加报价导致回退**
   - 在 `pending_approval` 或 `rejected` 状态下追加报价，状态被强制重置为 `quote_pending`
   - 代码：[server.js L324](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L324-L324)
   - 这也是驳回后"复活"的唯一途径

2. **重新选定报价导致回退**
   - 重新选定报价会**清空该申请所有已有审批记录**，状态回到 `pending_approval`
   - 代码：[server.js L349](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L349-L349)
   - 前端限制：已生成采购单（`request.orderId` 存在）时禁用选定按钮

3. **同角色重复审批覆盖**
   - 同一角色（部门负责人/财务审核）对同一申请重复审批时，会**删除之前同角色的审批记录**后插入新记录
   - 代码：[server.js L375](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L375-L375)
   - 数据库约束：`uq_approval_role (request_id, role)` 保证单条记录

### 五、分级审批角色匹配规则

审批通过后，系统在 `canCreateOrder` 函数中判断是否满足下单条件：

**金额阈值**：5000 元
- 总金额 **≥ 5000 元**：需要 `["部门负责人", "财务审核"]` 两个角色都审批通过
- 总金额 **< 5000 元**：仅需要 `["部门负责人"]` 审批通过

**角色匹配依据**（数据结构体现）：
- `approvals.role` 字段值必须精确匹配 `"部门负责人"` 或 `"财务审核"`
- `approvals.decision` 必须为 `"approved"`
- 代码判断：`requiredRoles.every(role => approvals.some(a => a.role === role && a.decision === "approved"))`
- 代码位置：[server.js L189-L198](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L189-L198)

**自动下单触发**：
- 每次审批通过后调用 `createOrderIfReady` 检查
- 满足条件则自动生成采购单，状态跃迁为 `ordered`
- 代码位置：[server.js L200-L225](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L200-L225)

### 六、收货登记：部分/全量区分

收货操作在 `POST /api/orders/:id/receive` 中处理：

**判断逻辑**：
```
order.receivedQuantity + 当前收货数量 === order.quantity
    → 全量收货 → status = "received"
    → 部分收货 → status = "partially_received"
```

**同步更新**：
- 收货后 `order.status` 和 `request.status` 同步更新为同一状态
- 代码位置：[server.js L435-L439](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L435-L439)

**约束条件**：
- 仅 `ordered` 和 `partially_received` 状态允许收货
- 收货数量不能超过剩余未收数量：`receivedQuantity + quantity > quantity` 时报错
- 代码位置：[server.js L406-L408](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L406-L408)、[L421-L423](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L421-L423)

### 七、异常登记对主申请状态的影响

异常登记在 `POST /api/orders/:id/exception` 中处理，是理解状态锁定的核心：

**影响范围**：
1. **状态联动**：登记异常后，`order.status` 和 `request.status` **同时**被设置为 `exception`
   - 代码：[server.js L469-L473](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L469-L473)

2. **无前置状态限制**：任何状态的采购单都可以登记异常，包括 `ordered`、`partially_received`、`received`

3. **操作锁定**：
   - 异常状态下无法继续收货（收货要求 `ordered` 或 `partially_received`）
   - 异常状态下无法追加报价（报价要求 `quote_pending`、`pending_approval`、`rejected`）
   - 系统未提供"关闭异常"或"异常解决"的接口

4. **终态属性**：`exception` 是事实上的**锁定终态**，一旦进入无法恢复

### 八、驳回后的状态锁定与复活

**驳回锁定逻辑**：
- 审批驳回后状态变为 `rejected`
- `rejected` 状态下**不能直接审批**（审批接口要求状态为 `pending_approval`）
- 代码：[server.js L364-L366](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L364-L366)

**复活途径**：
- `rejected` 状态下**允许追加报价**（报价接口的白名单包含 `rejected`）
- 追加报价后状态重置为 `quote_pending`，流程重新开始
- 代码：[server.js L295](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L295-L295)

### 九、数据写入点汇总

每次状态跃迁涉及的数据写入：

| 操作 | requests | quotes | approvals | orders | receipts | exceptions | events |
|------|----------|--------|-----------|--------|----------|------------|--------|
| 提交申请 | ✅ 新增 | - | - | - | - | - | ✅ 新增 |
| 追加报价 | ✅ 更新 status | ✅ 新增 | - | - | - | - | ✅ 新增 |
| 选定报价 | ✅ 更新 selectedQuoteId、status | - | ✅ **清空**该申请记录 | - | - | - | ✅ 新增 |
| 审批通过 | ✅ 可能更新 status、orderId | - | ✅ 先删后增 | ✅ 满足条件时新增 | - | - | ✅ 新增 |
| 审批驳回 | ✅ 更新 status | - | ✅ 先删后增 | - | - | - | ✅ 新增 |
| 登记收货 | ✅ 同步 status | - | - | ✅ 更新 receivedQuantity、status | ✅ 新增 | - | ✅ 新增 |
| 登记异常 | ✅ 同步 status | - | - | ✅ 更新 status | - | ✅ 新增 | ✅ 新增 |

### 十、终态总结

| 终态 | 是否可恢复 | 恢复途径 | 说明 |
|------|------------|----------|------|
| `received` | 否 | - | 正常完成，可登记异常转入 `exception` |
| `exception` | 否 | - | 锁定终态，无恢复接口 |
| `rejected` | 是 | 追加报价 → `quote_pending` | 伪终态，可通过追加报价复活 |
