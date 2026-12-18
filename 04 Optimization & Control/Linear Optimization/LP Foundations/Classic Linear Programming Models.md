---
title: "Classic Linear Programming Models"
domain: "Optimization & Control"
course: "Linear Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Tema 2. Formulación de problemas de programación lineal"
unit: "LP Foundations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Modelación de problemas de optimización (Ejemplos 1-10); Tema 2; Problemas C01-C10"
tags: [deterministic-optimization, linear-programming, modeling]
---
## Definition
Most applied LPs are instances of a few recurring **model patterns**. Formulating means recognizing the pattern, then fixing the four ingredients: indices and parameters, decision variables (with units), constraints, and the objective. The patterns below are the ones the course drilled (Tema 2, Módulo 2).

## Properties
### Product mix
Choose production levels $x_j$ of products $j$ that use resources $i$:
$$\max\sum_jp_jx_j\quad\text{s.t.}\quad\sum_ja_{ij}x_j\le b_i\ (\forall i),\quad x\ge0 .$$
The shadow price of resource $i$ is the value of one more unit of it (see [[Sensitivity Analysis (LP)]]).

### Blending (mixtures)
Decide amounts $x_{ij}$ of ingredient $i$ in product $j$. Quality specifications are **ratio constraints**, which must be linearized before they fit an LP. "At least 20% of ingredient $i$ in product $j$" is
$$x_{ij}\ge0.2\sum_kx_{kj}\iff x_{ij}-0.2\sum_kx_{kj}\ge0 .$$
Writing it as $\frac{x_{ij}}{\sum_kx_{kj}}\ge0.2$ would be nonlinear. Supply limits are $\sum_jx_{ij}\le S_i$, and profit is revenue $\sum_jp_j\sum_ix_{ij}$ minus ingredient cost $\sum_ic_i\sum_jx_{ij}$.

### Multiperiod production and inventory
With production $x_t$, inventory $I_t$ and demand $d_t$, the **balance equation** links the periods:
$$I_{t-1}+x_t-d_t=I_t,\qquad I_t\ge0,$$
plus capacity $x_t\le C_t$. Minimize $\sum_t(c_tx_t+h_tI_t)$, where $h_t$ is the holding cost. Demand "met on time" is exactly $I_t\ge0$. Backlogging adds a variable for negative stock.

### Workforce or shift scheduling (covering)
Let $x_k$ be the number of workers starting shift $k$. Each period's requirement must be covered by every shift that is on duty in it:
$$\min\sum_kx_k\quad\text{s.t.}\quad\sum_{k\text{ covers }t}x_k\ge r_t\ (\forall t).$$
For 8-hour shifts starting every 4 hours, period $t$ is covered by the shifts starting at $t$ and at $t-1$ (cyclically). The variables should be integers; the LP often returns integers anyway, but this is not guaranteed.

### Cutting stock
Enumerate the **cutting patterns** $p$ (how many pieces of each width one stock roll yields) and let $x_p$ be the number of rolls cut with pattern $p$:
$$\min\sum_px_p\quad\text{s.t.}\quad\sum_pa_{wp}x_p\ge D_w\ (\forall w),$$
where $a_{wp}$ is the number of pieces of width $w$ in pattern $p$. Minimizing trim loss instead of rolls can give a different answer when surplus pieces count as waste.

### Multiperiod investment (cash flow)
Let $x_j$ be the amount put into project $j$ and $y_t$ the cash left in the bank in year $t$. Each year's **cash balance** is: money available (last year's bank balance with interest, plus returns of earlier investments) equals money invested this year plus money banked. Maximize the cash at the horizon.

### Multi-stage production (process networks)
When a product can be sold or processed further (raw material → intermediate → premium product), define one variable per flow: units sold at each stage and units sent to further processing. Link them with yield equations. Labour and material limits apply across stages.

<!-- ADDED: canonical, not in course sources -->
### Modeling checklist
- State each variable's units and time index.
- Check every constraint's units on both sides.
- Make sure each "at least / at most / exactly" phrase became one constraint.
- Check the sign of every variable.
- Validate on the solution: binding constraints should make economic sense.

## Examples
**Shift scheduling (course Ejemplo 7).** Six 4-hour periods need at least $5,7,15,7,12,9$ officers, and 8-hour shifts start at the beginning of each period. With $x_k$ officers starting in period $k$:
$$\min\sum_{k=1}^6x_k\ \text{ s.t. }\ x_6+x_1\ge5,\ x_1+x_2\ge7,\ x_2+x_3\ge15,\ x_3+x_4\ge7,\ x_4+x_5\ge12,\ x_5+x_6\ge9 .$$
Adding the three disjoint constraints for periods 1, 3 and 5 (pairs $(x_6,x_1)$, $(x_2,x_3)$, $(x_4,x_5)$) gives $\sum x_k\ge5+15+12=32$. The integer solution $x=(0,7,8,0,12,5)$ is feasible with $32$ officers, so it is optimal.

## See also
[[Linear Programming]], [[Feasible Region]], [[Sensitivity Analysis (LP)]], [[Binary Variable Modeling Techniques]], [[Minimum-Cost Flow Problem]], [[Problem-Solving Cycle for Mathematical Modeling]]
