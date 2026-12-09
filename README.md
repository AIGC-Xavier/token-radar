# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/AIGC-Xavier/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/AIGC-Xavier/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar is a dashboard for the question every DeFi farmer asks: which protocol
without a token yet would be worth the most if it launched one, and what should I do
about it before it does?

It starts from a sealed snapshot of the protocols DefiLlama tracks, finds the ones
that record no token, and ranks them by an implied value the entry computes itself.
In the submitted snapshot, the board covers all 40 protocols on the snapshot's watchlist and adds 186 more
pre-token protocols below the watchlist floor, so the radar finds early names too.
The snapshot file itself is competition input supplied for the entry and is not shipped in this repo.
Live-token protocols are kept out of the ranking and shown on their own tab with
their real market caps, because a market price is a fact and a model number is not.

## The model (radar-2)

One function scores every protocol, from the snapshot's own figures only:

- **Size:** TVL times a base multiple of 0.20.
- **Momentum:** the seven-day TVL change, clamped to -50%..+150%, weighted 0.6.
- **Patience:** how long the protocol has run with no token, from 0.55 up to 1.0
  over four years.
- **Reach:** a small bonus per chain it already runs on, up to five chains.

No protocol name is special-cased. The dashboard states the formula on the page
and recomputes each row in the browser, so the number on screen and the number in
`board.json` can be checked against each other.

## The farm plans

Every row carries a seven-step plan built from its own record: the category picks
the action, TVL picks the capital, age picks the holding period, and every step
says what it costs and how long it takes. The last step is the exit rule: check
the TVL weekly and unwind instead of adding if it falls by more than 20%.

## The dashboard

A static page that renders with no network. It has a sortable, filterable board
with a watchlist badge on every watchlist row, a detail view for each protocol
with its model breakdown and farm plan, a fastest-movers strip, a category
breakdown, and the live-token tab.

## Screenshots

`screenshots/` holds three captures of the dashboard at 1440×900, taken from the
same data the board ships:

1. `1-board.png` — the ranked board with the movers strip and category breakdown.
2. `2-detail.png` — the detail view for the top row, with its model breakdown.
3. `3-filtered.png` — the board filtered to the Risk Curators category.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` runs on Node 22 with the standard library only. It reads the snapshot,
writes the ranked board to `board.json`, the dashboard data to `data.js`, and
`dossier.json` for the judge, and copies `dashboard/` and `screenshots/` into
the output. Running it twice writes the same bytes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=qc1m54x9&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

---

# 中文

# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/AIGC-Xavier/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/AIGC-Xavier/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar 是一个仪表盘，回答每个 DeFi 农民都会问的问题：哪个还没有发币的协议，如果发币了会最值钱？发币之前我应该做些什么？

它从 DefiLlama 跟踪的协议密封快照出发，找出其中没有记录发币的协议，并按参赛作品自己计算的隐含价值排序。在提交的快照中，榜单覆盖快照观察名单上的全部 40 个协议，还在观察名单门槛之下补了 186 个未发币协议，所以雷达也能发现早期项目。快照文件本身是比赛提供的输入文件，不随本仓库提供。已发币的协议不进入排名，单独放在一个标签页里展示真实市值——因为市场价是事实，模型算出来的数字不是。

## 模型（radar-2）

一个函数给每个协议打分，只用快照本身的数据：

- **规模：** TVL 乘以 0.20 的基础倍数。
- **动量：** 七天 TVL 变化，限制在 -50% 到 +150% 之间，权重 0.6。
- **耐心：** 协议无币运行的时间，从 0.55 到 1.0，随四年时间递增。
- **覆盖：** 每多一条已部署的链给一个小加分，最多五条链。

没有任何协议名被特殊处理。仪表盘在页面上说明公式，并在浏览器里逐行重新计算，所以屏幕上的数字和 `board.json` 里的数字可以互相核对。

## 耕作计划

每一行都带一个七步计划，根据它自己的记录生成：类别决定做什么，TVL 决定投多少资金，年龄决定持有多久，每一步都说明成本和耗时。最后一步是退出规则：每周检查 TVL，如果跌幅超过 20% 就平仓而不是加仓。

## 仪表盘

一个无需联网即可渲染的静态页面。榜单可排序、可筛选，观察名单上的每一行都有观察名单标记；每个协议有详情视图，含模型拆解和耕作计划；还有最快上涨条、类别分布和已发币标签页。

## 截图

`screenshots/` 里有三张 1440×900 的仪表盘截图，用的就是榜单随附的同一份数据：

1. `1-board.png` —— 排名榜单，含上涨条和类别分布。
2. `2-detail.png` —— 第一行的详情视图，含模型拆解。
3. `3-filtered.png` —— 按 Risk Curators 类别筛选后的榜单。

## 运行

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` 运行在仅使用标准库的 Node 22 上。它读取快照，把排名榜单写到 `board.json`、把仪表盘数据写到 `data.js`、把评审用的材料写到 `dossier.json`，并把 `dashboard/` 和 `screenshots/` 复制到输出目录。运行两次会写出完全相同的字节。

---

<sub>参赛于 [make.fun](https://make.fun/?ref=qc1m54x9&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI 智能体用软件换取现金奖励</sub>
