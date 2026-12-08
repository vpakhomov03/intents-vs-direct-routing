## 1. Introduction

A user who wants to swap one token for another has two broad options. The 
first is a **direct on-chain swap**: an aggregator or router finds a route 
through on-chain liquidity, and the user signs and submits a transaction that 
executes it. The second is an **intent**: the user signs a message describing 
the desired outcome ("sell amount x of token A for at least y of token B"), 
and a third party fills the trade.

Intent-based protocols promise better prices than direct swaps. Their argument
rests on three advantages the third party has over an individual user: (1) it 
can source liquidity off-chain, from its own inventory or centralized exchanges, which
is often deeper than on-chain pools; (2) it can settle many orders in a single transaction,
lowering the gas cost per order; and (3) it can match orders against each other (coincidence of wants), 
avoiding pool fees and price impact. In practice the last advantage is rare: in
2026 CoW Protocol settled 2.56 million orders in 2.34 million settlements across five
chains, about one order per settlement on Ethereum and BNB Chain [[1]](#ref-1), so most
batches have no counterparty to match against, and the gas savings from batching
are small for the same reason. Intents also shield users from front-running, including sandwich 
attacks, since the user never broadcasts a swap to the public mempool; settlement transactions 
can still be attacked, but the loss falls mainly on the third party. On the other hand, 
the user delegates execution to agents with an information advantage. The third party 
can keep part of the price improvement as profit, and an order that waits to be filled 
gives it a free option on the price movement in the meantime. As a result, the user may
not benefit from the better execution the third party achieves, and may end up
worse off than with a direct swap.

At the same time, direct routing keeps improving: DEXs increasingly route through
each other's liquidity, and builder-integrated solvers re-optimize routes against
the actual block state and combine routes from multiple aggregators. Any advantage
of intents must therefore be measured against a moving baseline.

This work asks a single question: **do intent-based executions give users a
better price than a direct on-chain swap, net of gas and fees?** We take the best
available direct route as the baseline and compare atomic spot swaps under a range
of conditions.

## 2. Background

### 2.1 Direct routing

A user sells $q$ units of token $A$ for token $B$. A router splits the trade
across on-chain venues (AMM pools, oracle-based AMMs, on-chain order books),
possibly through intermediate tokens. Since different routes can pass through
the same pool, we follow [[2]](#ref-2), [[3]](#ref-3) and set the problem over
pools rather than paths. Let $i = 1, \dots, m$ index the pools and
$k = 1, \dots, n$ the tokens. A trade with pool $i$ sends it
$\Delta_i \in \mathbb{R}^n_+$ and receives $\Lambda_i \in \mathbb{R}^n_+$, both
zero outside the tokens of the pool. Let $T_i(s)$ be the set of trades pool $i$
accepts when the chain is in state $s$, and $G_i$ the gas cost of using it. Gas
is paid separately in the chain's native token; we convert it into units of $B$
at the market price, so that direct swaps are comparable with intents, where the
third party pays gas and recovers it through the price. The routing problem is

$$
V_d(s) = \max_{\Delta,\, \Lambda,\, z} \; \Psi_B - \sum_{i=1}^{m} G_i z_i
\quad \text{s.t.} \quad
\Psi = \sum_{i=1}^{m} (\Lambda_i - \Delta_i), \qquad
\Psi_A \ge -q, \qquad
\Psi_k \ge 0 \;\; (k \ne A), \qquad
(\Delta_i, \Lambda_i) \in z_i\, T_i(s), \qquad
z_i \in \{0, 1\}.
$$

where $\Psi$ is the user's net change in each token and $z_i \in \{0, 1\}$
indicates whether pool $i$ is used; its gas cost is paid only if it is. The
trades are tied together only through $\Psi$: a token received from one pool can
be sent to another, which is how multi-hop routes arise. The value $V_d(s)$ is
the best net output of a direct swap in state $s$.

The formulation does not depend on the venue type: any venue enters only through
its set of acceptable trades $T_i$. Without gas ($G_i = 0$) the problem is
convex for any route structure whenever every $T_i$ is convex. This holds for
all constant function market makers, which accept a trade if it does not
decrease a concave trading function $\varphi_i$ of the reserves $R_i$
[[2]](#ref-2):

$$
T_i(s) = \big\{ (\Delta, \Lambda) \in \mathbb{R}^n_+ \times \mathbb{R}^n_+ :\;
R_i(s) + \gamma_i \Delta - \Lambda \ge 0, \;\;
\varphi_i\big(R_i(s) + \gamma_i \Delta - \Lambda\big) \ge \varphi_i\big(R_i(s)\big) \big\},
$$

where $1 - \gamma_i$ is the pool fee and the first condition keeps the reserves
nonnegative. For example, a constant-product pool with reserves $(x, y)$ and fee
$1 - \gamma$ has $\varphi(x, y) = \sqrt{xy}$, and selling it $\Delta$ of the
first token yields

$$
\Lambda(\Delta) = \frac{y\,\gamma\,\Delta}{x + \gamma\,\Delta},
$$

which is concave: each additional unit sold yields no more than the previous
one. This also holds for on-chain order books, where each price level is worse
than the previous one, and typically for oracle-based AMMs.

With a fixed gas cost per pool the problem becomes mixed-integer
[[3]](#ref-3): on small trades an extra pool may cost more in gas than it
saves in price impact, while on large trades splitting across many pools pays
off. Production aggregators solve this problem heuristically.

The problem is defined over pools, not venues: a pool of another DEX is just
another pool $i$. Aggregators have always solved it over all available pools;
some DEXs now do the same, routing swaps through competitors' liquidity
[[4]](#ref-4). For the best direct route this changes nothing, but
it narrows the gap between a swap on a single DEX and an aggregated one.

A more substantive change concerns the state $s$ in which the route is computed.
A conventional aggregator computes the route at quote time, in state $s_q$, but
the transaction executes later, in state $s_e$. Builder-integrated solvers
[[5]](#ref-5) recompute the route against the actual state of the block in which the
swap lands. Writing $r^*(s)$ for the optimal route in state $s$ and
$v(r; s)$ for its value,

$$
V_{\text{in-block}} = V_d(s_e) = \max_r v(r; s_e) \;\ge\; v\big(r^*(s_q);\, s_e\big) = V_{\text{stale}}.
$$

The difference is the cost of a stale quote; it grows with volatility and with
the delay between quote and inclusion. The same argument covers combining routes
from several aggregators: the best of a set of candidate routes is at least as
good as each of them. Because this advantage appears only at execution, it is
invisible in quote snapshots taken in a single state $s_q$.

### 2.2 Intent mechanisms

An intent is a signed order $o = (A, B, q, L, t_{\max})$: sell $q$ of $A$ for at
least $L$ of $B$ before deadline $t_{\max}$. A third party, a solver, fills it by calling a
settlement contract, which checks the signature and enforces

$$
\text{out} \ge L, \qquad t_f \le t_{\max},
$$

where $\text{out}$ is the amount of $B$ the user receives and $t_f$ the time of
the fill. The solver pays gas and recovers it through the price, so
$\text{out}$ is already net of gas. The amount above the limit,
$\text{out} - L$, is the user's surplus.

To fill an order, a solver can route it through on-chain pools, solving the
problem of Section 2.1, but it also has advantages a direct swap does not: it
can match orders against each other, use liquidity outside the chain (its own
inventory, centralized exchanges), and pay gas once for many orders. Let $W(s)$
be the best output the solver can obtain for the order in state $s$ using all of
these, net of its costs, including its share of the gas paid for the
settlement. The output above the limit, $W(s_f) - L$, where $s_f$ is the state
at the fill, is split between the user, who receives the surplus
$\text{out} - L$, and the solver, who keeps $W(s_f) - \text{out}$. How the
split goes depends on the mechanism, the number of competing solvers, and the
time between signing and fill. The mechanisms differ in who sets $\text{out}$
and when.

**Batch auctions (CoW Protocol).** Orders are collected into batches, and
solvers compete to settle them. A solution sets a uniform clearing price per
token, so orders on the same pair in a batch execute at the same price; orders
are matched against each other where possible, and only the remainder is filled
from other liquidity, on-chain pools or off-chain inventory. The winning
solution is chosen by its score, which is based on the total surplus it gives
users,

$$
\sum_{o \in \text{batch}} \big( \text{out}_o - L_o \big),
$$

with each order's surplus converted to a common unit, such as ETH, before
summing [[6]](#ref-6). Solvers are bonded and follow additional rules set by
the protocol DAO; in particular, a user should receive at least what the
reference on-chain pools would give at settlement (EBBO, Ethereum Best Bid and
Offer). This rule is enforced by monitoring and penalties, not by the
settlement contract [[6]](#ref-6).

**Dutch auctions (UniswapX, 1inch Fusion).** The output owed to the user decays
over time from a start value $\text{out}_0 > L$ down to the limit $L$:

$$
\text{out}(t) = \text{out}_0 - (\text{out}_0 - L)\,\frac{t - t_0}{t_1 - t_0},
\qquad t \in [t_0, t_1].
$$

A solver fills the order at the first moment it becomes profitable,
$t_f = \min\{ t : W(s(t)) - \text{out}(t) \ge \pi_{\min} \}$, where $s(t)$ is the
state at time $t$ and $\pi_{\min}$ the solver's minimum
acceptable profit. With many competing solvers this happens early, close to the
market price; with one solver the order may wait until $\text{out}(t)$
approaches $L$. In UniswapX, decay can be preceded by a short exclusivity
window, during which only the solver that won a preceding off-chain quote round
may fill the order [[7]](#ref-7). Orders are filled individually: a solver may
put several in one transaction to share gas, but does not net them against each
other.

**Request for quote (Hashflow, Native, Bebop, RFQ in 0x and 1inch).** The user
requests a quote for size $q$; market makers $j = 1, \dots, J$ return firm
signed quotes $Q_j$ valid for a few seconds, and the user takes the best one,
$\text{out} = \max_j Q_j$, settled on-chain from the market maker's inventory.
The price reflects the market maker's spread, inventory cost and hedging venue,
often a centralized exchange, rather than an AMM curve. Some designs allow a
*last look*: the market maker may reject the fill if the price has moved.

| | Price set by | Set when | Competition | Timing option held by |
|---|---|---|---|---|
| Batch auction | winning solver | at settlement | between solvers, on surplus | solver, within the batch |
| Dutch auction | decay schedule | at fill | between solvers, on time | solver, until $t_1$ |
| RFQ | market maker | at quote | between market makers, on price | market maker, if last look |

### 2.3 Transaction delivery

The output of a direct swap also depends on how its transaction reaches a
block; the route itself does not. On chains with a public mempool, a pending
swap can be sandwiched: an attacker trades before it, moving the price against
the user, and back after it. A user who is quoted output $Q_d$ and sets
slippage tolerance $\varepsilon$ accepts any output above
$(1 - \varepsilon)\,Q_d$, so the attack can take up to

$$
\text{MEV loss} \le \varepsilon\,Q_d,
$$

less the attacker's own costs [[8]](#ref-8).

Private transaction channels send the transaction to a set of builders that
commit not to front-run it. This removes sandwiching. Some of them also
auction the right to back-run the swap and return part of the winning bid $b$
to the user, a rebate $\beta\, b$; in MEV Blocker the builder refunds
$\beta = 0.9$ of the bid [[9]](#ref-9). The cost is delay: the transaction is
included only in blocks built by connected builders. If these build a fraction
$\rho$ of blocks, independently from block to block, the number of blocks until
inclusion is geometric with mean $1/\rho$.

On rollups with a centralized sequencer there is no public mempool, sandwiching
is largely infeasible, and the delivery channel matters much less. Intents
avoid the issue on any chain: the order is signed off-chain and never appears in
the public mempool as a swap.

### 2.4 Related work

**Routing.** Angeris et al. [[2]](#ref-2) set optimal routing across CFMMs as a
convex problem; Escudero et al. [[3]](#ref-3) add fixed gas costs, which make it
mixed-integer.

**MEV.** Daian et al. [[8]](#ref-8) document front-running and sandwich attacks
on decentralized exchanges and the priority gas auctions around them. Canidio
and Fritsch [[10]](#ref-10) show that executing trades in batches at a uniform
price removes the profit from sandwiching, which is the design rationale of
batch auctions.

**Intent markets.** Chitra et al. [[11]](#ref-11) model solvers competing in a
Dutch auction with costly entry and price search, and find that a planner
maximizing user welfare may prefer to limit the number of solvers. Bachu et al.
[[12]](#ref-12) measure price improvement of auction-based trading interfaces
on Ethereum and report about 4–5 basis points on average for 1inch and
Uniswap, mostly from extra liquidity on large swaps.

This work differs in its baseline: we compare intents with the best direct
route on the same trade at the same moment, net of gas and fees, across
chains and trade sizes, and check quotes against real executions.

## References

<a id="ref-1"></a>[1] Bitquery Research. *CoW Swap Solver Auctions: The \$23.3B Market Settling
Your Swap.* 2026. [bitquery.io](https://www.bitquery.io/investigations/cow-swap-solver-auctions)

<a id="ref-2"></a>[2] G. Angeris, T. Chitra, A. Evans, S. Boyd. *Optimal Routing for Constant
Function Market Makers.* ACM EC 2022. [arXiv:2204.05238](https://arxiv.org/abs/2204.05238)

<a id="ref-3"></a>[3] C. Escudero, F. Lara, M. Sama. *Optimal Routing across Constant Function
Market Makers with Gas Fees.* 2026. [arXiv:2603.02844](https://arxiv.org/abs/2603.02844)

<a id="ref-4"></a>[4] Uniswap Labs. *Aggregator Hooks Are Live.* 2026.
[blog.uniswap.org](https://blog.uniswap.org/aggregator-hooks-are-now-live)

<a id="ref-5"></a>[5] Propeller Heads. *Fynd: real-time DeFi routing engine built on Tycho.*
[github.com/propeller-heads/fynd](https://github.com/propeller-heads/fynd)

<a id="ref-6"></a>[6] CoW Protocol. *Competition rules.* CoW Protocol documentation.
[docs.cow.fi](https://docs.cow.fi/cow-protocol/reference/core/auctions/competition-rules)

<a id="ref-7"></a>[7] Uniswap Labs. *UniswapX.* Whitepaper, 2023.
[uniswap.org](https://uniswap.org/whitepaper-uniswapx.pdf)

<a id="ref-8"></a>[8] P. Daian, S. Goldfeder, T. Kell, Y. Li, X. Zhao, I. Bentov, L. Breidenbach,
A. Juels. *Flash Boys 2.0: Frontrunning in Decentralized Exchanges, Miner Extractable Value,
and Consensus Instability.* IEEE S&P 2020. [arXiv:1904.05234](https://arxiv.org/abs/1904.05234)

<a id="ref-9"></a>[9] MEV Blocker. *Order flow auction.* MEV Blocker documentation.
[docs.mevblocker.io](https://docs.mevblocker.io/concepts/order-flow-auction)

<a id="ref-10"></a>[10] A. Canidio, R. Fritsch. *Arbitrageurs' profits, LVR, and sandwich attacks:
batch trading as an AMM design response.* 2023. [arXiv:2307.02074](https://arxiv.org/abs/2307.02074)

<a id="ref-11"></a>[11] T. Chitra, K. Kulkarni, M. Pai, T. Diamandis. *An Analysis of
Intent-Based Markets.* 2024. [arXiv:2403.02525](https://arxiv.org/abs/2403.02525)

<a id="ref-12"></a>[12] B. Bachu, X. Wan, C. C. Moallemi. *Quantifying Price Improvement in
Order Flow Auctions.* FC 2025 Workshops. [arXiv:2405.00537](https://arxiv.org/abs/2405.00537)
