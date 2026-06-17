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
                 quote_pending ←───────────────┐
                        │   追加报价             │
                        ↓                        │
               pending_approval          ┌──────┘
                        │  重新选报价    │ 追加报价
           ┌────────────┴────────────┐  │ (rejected → quote_pending)
           │                         │  │
           ↓ 审批通过                ↓  │
   分级审批条件满足 → ordered     rejected
           │              │       ↑    │
           │              │       │    │ 重新选定已有报价
           │              │       │    │ (rejected → pending_approval)
           │              │ 登记异常    │
           │              ↓            │
           │         exception         │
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
                                      └───────────────────┘
```

> **注意**：以上为正常业务路径。异常状态（`exception`）的前端入口限制与服务端实际允许路径存在差异，详见第七节。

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

系统存在 **4 种状态回退** 机制，是理解完整链路的关键：

1. **追加报价导致回退**
   - 在 `pending_approval` 或 `rejected` 状态下追加报价，状态被强制重置为 `quote_pending`
   - 代码：[server.js L324](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L324-L324)
   - 这也是驳回后"复活"的途径之一

2. **重新选定已有报价导致回退**
   - 在 `rejected` 状态下重新选定已有报价，状态直接回到 `pending_approval`
   - 选定报价会**清空该申请所有已有审批记录**（包括那条驳回记录）
   - 代码：[server.js L346-L349](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L346-L349)
   - 服务端 `select-quote` 接口不校验前置状态

3. **审批中重新选报价导致回退**
   - 在 `pending_approval` 状态下重新选定报价，状态保持 `pending_approval` 但所有审批记录被清空
   - 相当于审批进度被重置，需要重新走审批流程
   - 前端限制：已生成采购单（`request.orderId` 存在）时禁用选定按钮

4. **同角色重复审批覆盖**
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

异常登记在 `POST /api/orders/:id/exception` 中处理。需要特别注意**前端入口限制**与**服务端实际允许路径**的差异。

#### 7.1 登记异常的触发与状态联动

1. **无前置状态限制**：任何状态的采购单都可以登记异常，包括 `ordered`、`partially_received`、`received`
   - 服务端 `exception` 接口只校验订单是否存在，不校验订单状态
   - 代码：[server.js L446-L478](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L446-L478)

2. **状态双向联动**：登记异常后，`order.status` 和 `request.status` **同时**被设置为 `exception`
   - 代码：[server.js L469-L473](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L469-L473)

3. **异常可叠加登记**：同一采购单可以登记多条异常记录，每次登记都会刷新状态为 `exception`
   - 已处于 `exception` 状态的订单再次登记异常，状态不变但会新增一条 `exceptions` 记录

#### 7.2 前端入口限制（用户可见的操作边界）

前端根据状态控制各操作表单的显示与隐藏：

| 操作 | `exception` 状态下是否显示 | 判断依据 | 代码位置 |
|------|---------------------------|----------|----------|
| 追加报价 | 否 | `canQuote` 状态白名单 | [app.js L213](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/frontend/app.js#L213-L213) |
| 选定报价 | 否 | `request.orderId` 存在时按钮禁用 | [app.js L199](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/frontend/app.js#L199-L199) |
| 审批操作 | 否 | `canApprove` 仅 `pending_approval` | [app.js L261](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/frontend/app.js#L261-L261) |
| 登记收货 | 否 | `canReceive` 仅 `ordered` / `partially_received` | [app.js L307](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/frontend/app.js#L307-L307) |
| 登记异常 | 是 | 始终显示异常登记表单 | [app.js L335-L340](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/frontend/app.js#L335-L340) |

#### 7.3 服务端实际允许路径（接口级边界）

服务端各接口对 `exception` 状态的校验情况：

| 操作 | `exception` 状态下是否允许 | 校验位置 | 说明 |
|------|---------------------------|----------|------|
| 追加报价 | 否 | [server.js L295](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L295-L295) | 状态白名单不含 `exception`，返回 409 |
| 选定报价 | **是** | — | 服务端 `select-quote` 接口**不校验状态**，只要报价存在即可选定 |
| 审批操作 | 否 | [server.js L364](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L364-L364) | 仅 `pending_approval` 允许，返回 409 |
| 登记收货 | 否 | [server.js L406](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L406-L406) | 仅 `ordered` / `partially_received` 允许，返回 409 |
| 登记异常 | 是 | — | 不校验状态，可重复登记 |

> **关键发现**：选定报价接口在服务端**未做状态校验**。理论上，即使申请处于 `exception` 状态，只要它有报价且有 `orderId`，直接调用接口可将状态拉回 `pending_approval`。
> 但在实际业务中，`exception` 状态必然伴随 `orderId` 存在，此时即使回到 `pending_approval`，旧的 `orderId` 仍然保留，审批通过后 `createOrderIfReady` 会因已有订单而跳过生成新单。

#### 7.4 异常状态的实际影响范围总结

从业务视角看，异常登记对主申请的影响包括：

1. **状态标记**：主申请和采购单同步打上 `exception` 标签，前端以红色高亮显示
2. **收货锁定**：无法继续登记收货，需异常解决后才能恢复（但系统未提供恢复接口）
3. **报价锁定**：无法追加新的供应商报价
4. **统计维度**：计入"未关闭异常"看板指标
5. **不可自动恢复**：系统没有"关闭异常"或"异常解决"接口，`exception` 是事实上的单向终态
6. **数据保留**：已有的收货记录、审批记录、采购单信息均保留，不会因异常而被清除

### 八、驳回后的状态锁定与复活

#### 8.1 驳回锁定逻辑

- 审批驳回后状态变为 `rejected`
- `rejected` 状态下**不能直接审批**（审批接口要求状态为 `pending_approval`）
- 代码：[server.js L364-L366](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L364-L366)
- `rejected` 状态下通常没有 `orderId`（因为驳回发生在审批阶段，尚未生成采购单）

#### 8.2 复活途径一：追加报价

- `rejected` 状态下**允许追加报价**（报价接口的白名单包含 `rejected`）
- 追加报价后状态重置为 `quote_pending`，流程从报价阶段重新开始
- 代码：[server.js L295](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L295-L295)
- 前端：`canQuote` 白名单包含 `rejected`，所以追加报价表单在驳回状态下可见
  - 代码：[app.js L213](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/frontend/app.js#L213-L213)

#### 8.3 复活途径二：重新选定已有报价

- `rejected` 状态下，如果已有报价记录，可以**直接重新选定报价**回到 `pending_approval`
- 选定报价会**清空该申请所有已有审批记录**（包括那条驳回记录）
- 代码：[server.js L346-L349](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/backend/server.js#L346-L349)
- 服务端 `select-quote` 接口**不校验前置状态**，只要报价存在即可选定
- 前端：由于 `rejected` 状态下 `orderId` 通常为空，"选定报价"按钮保持可用
  - 代码：[app.js L199](file:///d:/project/work/work-r/rw-procure-代码理解-25/rw-procure-代码理解-25/frontend/app.js#L199-L199)

#### 8.4 两条复活途径的区别

| 维度 | 追加报价 | 重新选定已有报价 |
|------|----------|----------------|
| 目标状态 | `quote_pending` | `pending_approval` |
| 流程位置 | 回到报价阶段 | 直接进入审批阶段 |
| 是否需要新报价 | 是，需新增一条报价 | 否，使用已有报价 |
| 审批记录处理 | 保留（但状态变化后审批失效） | 清空全部审批记录 |
| 前端入口 | 追加报价表单 | 报价卡片上的"选定报价"按钮 |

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

| 终态 | 类型 | 是否可恢复 | 恢复途径 | 说明 |
|------|------|------------|----------|------|
| `received` | 正常终态 | 否 | - | 正常完成，可登记异常转入 `exception` |
| `exception` | 锁定终态 | 否（业务视角） | - | 服务端选定报价接口理论上可改写，但前端无入口且有旧订单残留问题，业务上视为锁定终态 |
| `rejected` | 伪终态（可复活） | 是 | 1. 追加报价 → `quote_pending`<br>2. 重新选定已有报价 → `pending_approval` | 两条复活路径，详见第八节 |
