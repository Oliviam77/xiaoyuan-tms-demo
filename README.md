> **👉 在线预览：https://oliviam77.github.io/xiaoyuan-tms-demo/**
>
> 仓库里保存的是源码，GitHub 不会执行仓库里的 HTML；要看能点能填的原型，请打开上面这个链接。

# 虾远 TMS 原型（可交互演示）

单文件 HTML 原型，打开 `index.html` 即可运行，**无需构建、无需后端**。数据全部来自内置 mock 层，演示用（已脱敏）。

## 怎么跑

直接双击 `index.html`，或用任意静态服务器：

```bash
python -m http.server 8000
# 然后打开 http://localhost:8000/index.html
```

页面用 **hash 路由**，地址栏形如 `index.html#peer/staff.html`。首次进入默认落在 `index.html`（货柜与订单）。

## 目录里有什么

这个项目把 25 个页面打包进了**一个** `index.html`：

| 位置 | 说明 |
|---|---|
| `<script id="bundle">` | 一个 JSON：`pages[]`（每个页面的 HTML）+ `assets{}`（所有 JS / CSS 源码）+ `media{}`（图片 base64） |
| 页面加载器 | 读 hash → 从 bundle 取出对应页面 → 写入 iframe 的 `srcdoc` |
| `mock-api.js` | 拦截 `window.fetch`，按路径返回假数据（放在每个页面 `<head>` 最前面） |
| `mock-data.js` | 全部演示数据（柜子、订单、库存、打单、承运商…） |

想改代码，**不建议直接手改 `index.html`**（里面是转义过的 JSON）。可行做法是把 `assets` 里的源码拆出来改，再用脚本对 bundle 做定点替换。

## 主要页面

- `index.html` — 货柜与订单（柜子列表 / 详情 / 订单表 / 航线追踪）
- `inventory/index.html` — 库存管理
- `ship123/index.html` — 末端打单
- `peer/staff.html` — 同行预报与集包（员工端）
- `peer/manual.html` — 手动预报（员工端）
- `peer/import.html` — Excel 批量导入（员工端）
- `tools/carrier-contacts.html` — 承运商联系电话
- `tools/outbound-plan.html` — 出库计划（海运/铁路/特快空运/经济空运/卡航）
- `agents/`、`admins/`、`search/` — 代理商、管理员、查询类页面

## 数据说明

本仓库为**公开演示**，所有客户信息均已替换为虚构数据：

- 客户ID、订单号、柜号、BL 号 → 重新生成的假值（保持格式与关联关系）
- 收件人、地址、邮编、邮箱、电话 → 虚构
- 货物描述 → 通用品类

结构与条数保持原样（库存 160 条 / 柜子 40 个 / 打单 20 条），用于演示交互与信息密度。

## 已知限制（原型阶段）

- 无真实后端，所有写操作只存在内存或 `sessionStorage`，刷新即还原
- Excel 导入不解析真实 xlsx，按文件名生成演示行
- 上传类操作（面单 / 文件包）不会真正落盘
