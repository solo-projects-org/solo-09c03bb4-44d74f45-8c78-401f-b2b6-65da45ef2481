# GSB 双盲对阵 API（Double-Blind Match Evaluation）

纯 Python 标准库实现的双盲模型对阵评测服务，无需第三方依赖。支持 Docker Compose 一键启动。

## 模型

- 登记模型名 `m`；全局正精度参数 `λ > 0`，强度 `θ_m` 与左席偏置 `γ` 相互独立，先验
  `θ_m, γ ~ N(0, 1/λ)`（即精度 λ、方差 1/λ）。
- 左席模型 `i` 胜右席模型 `j` 的概率：
  `P(i 胜 j) = sigmoid(θ_i − θ_j + γ)`。
- 每场对局带正权 `w`（默认 1）；批量录入的胜场数按加权伯努利单元聚合。
- 由负对数后验的 MAP（带 Armijo 回溯的 Newton）求 `θ、γ`，在 MAP 处取负对数后验
  Hessian（含 λ 先验项）并求逆作为高斯协方差：
  - `γ = 0` 去偏胜率 `p̂(i,j) = sigmoid(θ_i − θ_j)`；
  - 分差标准差 `σ(i,j) = sqrt(Σ_ii + Σ_jj − 2Σ_ij)`（θ_i−θ_j 的后验标准差）。
- 派单时选 `σ` 最大的无序对；并列时取名字字典序更小的一对。种子经 SHA-256 混合
  确定性决定左右席位与 A/B 匿名标签（2000 个种子左席率 0.5 ± 0.03）。

## 启动

```bash
docker compose up --build        # 监听宿主 8000；容器内另监听 8080/5000
curl http://127.0.0.1:8000/health
```

或直接运行（Python 3.11，仅标准库）：

```bash
python3 -I server.py             # PORT=8000 EXTRA_PORTS=8080,5000
```

自检（题面基准场景，需要服务已在 8000 运行）：

```bash
python3 selftest.py              # 或 BASE_URL=http://host:8000 python3 selftest.py
```

## HTTP 接口（主契约；同时提供大量同义路径与字段别名）

所有请求/响应均为 JSON。错误返回 `{"ok":false,"error":<code>,"message":...}`，
冲突为 `409`，非法输入为 `400`，未找到为 `404`；任何拒收都不改变原状态。

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | 健康检查 |
| POST | `/api/models` | 登记模型：`{"names":["a","b","c"]}` 或 `{"name":"a"}`；可带 `"lambda":1` |
| GET | `/api/models` | 已登记模型 |
| PUT/POST | `/api/config` | 设 λ：`{"lambda":1}`（别名 `lam`/`precision`）；必须为正有限数 |
| GET | `/api/config` | 当前 λ |
| POST | `/api/import` | 按轮导入：`{"round":"r1","matches":[...]}` |
| POST | `/api/rounds/{round}/matches` | 路径指定轮号导入 |
| POST | `/api/import` 的 `{"rounds":[{...},{...}]}` | 多轮原子批量导入 |
| POST | `/api/withdraw` | 撤回整轮：`{"round":"r2"}`（零漂移：从剩余轮次重建聚合） |
| DELETE | `/api/rounds/{round}` | 同上 |
| GET | `/api/estimate` | 全量后验：`theta`、`gamma`、`win_rates`、`pairs`（含 `win_rate`/`std`）、`covariance`、`hessian`、`max_std_pair` |
| GET | `/api/pairs?left=a&right=c`（或 `pair=a,c`） | 单对指标 |
| POST | `/api/blind/orders` | 派盲单：可选 `{"seed":123}`；返回 `ticket_id`/`seed`/`pair`/`left_model`/`right_model`/`left`(标签)/`right`(标签)/`contestants` |
| GET | `/api/blind/orders` | 工单列表 |
| GET | `/api/blind/orders/{id}` | 工单详情 |
| POST | `/api/blind/orders/{id}/reveal` | 揭晓入账：`{"winner":"A"|"B"|"left"|"right"|<模型名>,"round":"r3"}`，权重固定 1 |
| POST | `/api/blind/orders/{id}/void` | 作废：`{"reason":"..."}` |
| POST | `/api/blind/seat` | 仅试算种子席位：`{"seed":s,"pair":["a","c"]}` |
| POST | `/api/reset` | 清空全部状态（测试隔离用） |
| POST | `/api/pair-logins` | 按批登记异名对：`{"batch":"m1","pairs":[{"u":"a","v":"b","score":2,"weight":1}, ...]}`；`score` 为 `u−v` 机评分、`weight` 正有限（默 1） |
| DELETE | `/api/pair-logins/{batch}` | 撤已登记批（仅撤该批；已撤批号永不复活） |
| GET | `/api/calibration?u=a&v=b` | 机评校准：`u` 胜 `v` 的校准胜率、标准误与斜率 |

> 兼容写法：登记异名对也可走 `POST /api/import` 并带 `pair_logins` 列表；单条
> `{"u":..,"v":..,"score":..,"weight":..}`、`{"batch":..,"pairs":[..]}`、
> `{"batches":[..]}`、以及每行自带 `batch` 的裸列表均可。同一批号再次提交返回
> 409（整请求原子，不改变原状态）；已撤批号再提交同样 409（不复活）。

### 机评校准模型

- 每条工单在派单时锁定机评分差 `A−B`（派单或揭晓时以 `score_diff` 给出），
  揭晓按签把票配对入池；作废或撤轮即从池中剔除该票（撤轮后重导不复活已撤轮的票）。
- 已登记异名对按批写入 `(u, v)` 的有序分数：`u` 胜 `v` 记 `y=1`，`z = score(u) − score(v)`；
  机评权均值 `μ` 取各批加权分数的均值（撤批即零漂移移除）。
- 由配对单做 `y` 对 `z` 的 OLS：`ȳ − α·(z̄ − μ)` 为校准胜率，`se = sqrt(SSE/(n·(n−1)))`；
  `z` 为常值时 `α` 取 0（校准胜率回到 `ȳ`）。
- `n < 2` 返回 409（配对池不足）；未登记模型返回 404；非法分数/权/批号返回 400 且保持原态。
  `α`/校准值对 `z` 的整体平移与整体缩放（`±1e9`、`1e-170…1e170`）不变，反查互补
  （`校准(u,v) + 校准(v,u) = 1`，`se` 相同）。

### 校准基准场景（a,b）

```bash
curl -s -X POST localhost:8000/api/reset -d '{}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/models -d '{"names":["a","b"],"lambda":1}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/pair-logins -H 'Content-Type: application/json' -d '{
  "batch":"m1","pairs":[{"u":"a","v":"b","score":2,"weight":1},{"u":"b","v":"a","score":-5,"weight":3}]}'
curl -s localhost:8000/api/calibration?u=a\&v=b
```

3 张 `(a,b)` 盲单，`A−B` 依次为 1、2、6，揭晓胜负 `b、a、a`；再登记
`m2 = {(a,b): 1e20}` 后撤批。`μ = 4.25`，回归得校准胜率 `0.845238…`、标准误
`0.251976…`（均 ≤1e-5）；反查 `(b,a)` 为 `0.154762…`。

别名路径还包括 `/estimate`、`/state`、`/posterior`、`/dispatch`、`/tickets`、
`/orders`、`/matches`、`/register`、`/lambda` 等；请求字段兼容
`left_model/left_name/l/home/左`、`right_model/.../r/away/右`、
`left_wins/lw/左胜`、`right_wins/rw/右胜`、`winner/outcome/result/胜方`、
`count/n/games/times`、`w/weight/权重` 等多种写法；裸列表体配合 `?round=` 也可导入。

### 对局条目写法

```json
{"left":"a","right":"b","left_wins":4}                 // a 居左，左胜 4 场（w=1）
{"left":"b","right":"a","right_wins":4}               // b 居左，右胜 4 场
{"left":"a","right":"c","winner":"left","count":2,"w":1}
{"pair":["a","c"],"winner":"a"}                       // winner 可直接是模型名
```

## 题面基准场景（λ=1，a/b/c）

```bash
curl -s -X POST localhost:8000/api/reset -d '{}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/models -d '{"names":["a","b","c"],"lambda":1}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/import -H 'Content-Type: application/json' -d '{
  "round":"r1","matches":[
    {"left":"a","right":"b","left_wins":4},
    {"left":"b","right":"a","left_wins":4},
    {"left":"b","right":"c","left_wins":2}]}'
curl -s -X POST localhost:8000/api/import -H 'Content-Type: application/json' -d '{
  "round":"r2","matches":[{"left":"a","right":"b","left_wins":1e20}]}'
curl -s -X POST localhost:8000/api/withdraw -H 'Content-Type: application/json' -d '{"round":"r2"}'
curl -s localhost:8000/api/estimate | python3 -m json.tool
curl -s -X POST localhost:8000/api/blind/orders -H 'Content-Type: application/json' -d '{"seed":1}'
```

撤回 r2 后（r2 的 1e20 仅在撤回时被精确移除——撤回按剩余轮次重建聚合，杜绝
`4 + 1e20` 浮点吸收后相减的漂移）：

- `sigmoid(θ_a − θ_c) = 0.5801647…` → **0.580165**（误差 2.8e-7 ≤ 1e-5）
- `std(θ_a − θ_c) = 1.1805197…` → **1.180520**（误差 3.4e-7 ≤ 1e-5）
- 三对中 `(a,c)` 分差标准差最大（a-b 0.7754、b-c 1.1190、a-c 1.1805），派单选中 **a,c**。

## 已验证的性质

- 拆批、换序、单场展开：θ 与全部胜率差异 ~1e-16（≤ 1e-9）。
- 席位与胜负同时翻转：θ 与 γ=0 去偏胜率不变（γ 精确反号），差异 ~1e-16。
- `w` 与 `λ` 同乘 `1e-180 … 1e180`（含端点与 16 个扫描因子）：θ/胜率差异 ≤ 2.3e-16。
- 2000 个顺序/随机/字符串/服务端种子的左席率均在 0.483–0.497（要求 0.5 ± 0.03）。
- 32 模型、500 轮、20 万局：派单/估计中位延迟约 90–110 ms，且 2 万→20 万延迟比 1.00
  （聚合单元数由模型对数封顶，与总局数无关）；服务进程峰值 RSS ≈ 48 MiB（≤ 64 MiB）。
- 重复揭晓/重复作废/揭晓已作废工单 → 409 且状态不变；未知工单 → 404；非法胜者 → 400；
  λ≤0 或非法批次 → 400 且原状态保留。

## 实现要点

- 只维护按 `(左模型, 右模型, 胜负)` 聚合的活跃单元（32 模型时至多 ~1984 个），
  MAP/Hessian/求逆复杂度只依赖模型数；每轮另存聚合单元用于整轮零漂移撤回。
- 数值全部使用 float64 稳定 sigmoid、部分主元 Gauss-Jordan 求逆、Armijo 回溯 Newton
  加末端 Newton 抛光；对 1e-180/1e180 尺度与 1e20 极端权值均不溢出、不崩溃。
- 单进程多线程 HTTP 服务（`ThreadingHTTPServer`），状态由可重入锁保护；
  同一进程在 8000（主）、8080、5000 三个端口提供相同接口。
