---
subject: Mathematics of Portfolios
type: MOC
exam_date: 2026-05-21
status: seeding
confidence: 1
tags:
  - moc
  - mathematics-of-portfolios
  - exam
domain: Finance & Markets
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA311` in its frontmatter (plus `course_name`, and `course_unit` where the course had chapters), so this page is the course index. Concept folders holding its notes:

- `07 Finance & Markets/Actuarial Science/` (7)
- `07 Finance & Markets/Asset Pricing/` (9)
- `07 Finance & Markets/Interest Rate Models/` (1)
- `07 Finance & Markets/Portfolio Theory/` (14)
- `07 Finance & Markets/Risk Measures/` (5)
- `07 Finance & Markets/Utility Theory/` (9)

```base
views:
  - type: table
    name: "MA311 notes"
    filters:
      and:
        - 'note.course_code == "MA311"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative

%% Write 4–6 lines in your own words. How do these ideas build on each other? This paragraph is the most important section for Smart Connections queries — prose outperforms bullet lists. %%

The subject begins with **how investors think**: utility functions formalise preferences over wealth, and risk aversion determines whether an investor prefers a sure thing or a gamble. From there, **stochastic dominance** gives us a way to rank risky investments without specifying a utility function. Once we can describe preferences, we ask how to **measure risk** numerically — through variance, VaR, TVaR, and expected shortfall. With a risk measure in hand, **portfolio theory** asks how to combine assets to maximize return per unit of risk, leading to the Markowitz model and the capital market line. **Asset pricing models** (CAPM, APT, single-index) then explain how equilibrium returns arise when all investors optimize simultaneously. Finally, **ruin theory** applies probability to the insurer's surplus process — a separate but related strand that asks how long you survive before losses exceed reserves, with chain ladder methods used to estimate those reserves.

---

## Concept map

### Utility theory

%% foundational — must understand before portfolio theory %%

- [[Utility function]] → [[Expected utility]]
- [[Non-satiation]]
- [[Risk aversion]] — covers risk-averse / neutral / seeking (U''(x) condition)
- [[Absolute Risk Aversion]] — ARA = −U''(x)/U'(x)
- [[Relative Risk Aversion]]
- [[Prospect Theory]] (PG): gains and losses, loss aversion, distorted probabilities

### Stochastic dominance

%% ranks portfolios without specifying utility — links to utility theory %%

- [[First-order stochastic dominance]] — FA(x) ≤ FB(x) for all x
- [[Second-order stochastic dominance]] — integral condition

### Risk measures

%% quantify downside — used in portfolio construction and regulation %%

- [[Variance and semi-variance]]
- [[Shortfall probability]]
- [[Expected shortfall]]
- [[Value at Risk]] — VaR: discrete vs continuous definition
- [[Tail Value at Risk]] — TVaR: ES when L = VaR percentile
- [[Coherent Risk Measure]]: not taught; why VaR fails subadditivity and TVaR does not

### Portfolio theory

%% core of the course — builds on utility and risk measures %%

- [[Diversification]]: $\sigma_P^2=\frac1N\overline{\sigma^2}+(1-\frac1N)\overline c$
- [[Portfolio expected return]]
- [[Portfolio variance]]
- [[Markowitz model]]: mean-variance optimization with riskless asset
- [[Efficient frontier]]: a hyperbola in the plane $(\sigma,\mu)$; [[Minimum variance portfolio]]: $w\propto V^{-1}\mathbf 1$
- [[Risk-free asset]] and [[Two-fund separation theorem]]: everyone holds the same risky portfolio
- [[Sharpe ratio]]: slope of the line; [[Sortino ratio]]: only the downside (not in the slides)
- [[Optimal risky portfolio]]: maximize Sharpe ratio, solve Zi system
- [[Capital market line]]: $E(Rp) = RF + \sigma p · (E(Rm)−RF)/ \sigma m$

- [[Constantly Rebalanced Portfolio]] and [[Kelly Criterion & Risk Parity]] (not in the slides): growth and sizing

### Asset pricing

%% equilibrium models — require portfolio theory as foundation %%

- [[Arbitrage Pricing Theory]] — E(Ri) = λ0 + λ1·bi1 + λ2·bi2
- [[Arbitrage portfolio]] — construction when asset is off the APT plane
- [[CAPM]] — derived from APT with Rm as single factor
- [[Beta (CAPM)]]: $\operatorname{Cov}(R_i,R_M)/\sigma_M^2$; Blume and Vasicek adjustments
- [[Zero-Beta CAPM]] (PG): no risk-free asset, and other relaxed assumptions
- [[Security market line]] — E(Ri) = RF + βi·(E(Rm)−RF)
- [[Single-index model]] — Ri = αi + βi·Rm + εi
- [[Factor model]]: several indices, $V=B\Sigma_IB^T+D$
- [[Fama-French Three-Factor Model]]: market, size, value; estimated in the lab
- [[Efficient Market Hypothesis]]

### Interest rates (PG)

- [[Accumulated Value under Random Interest Rates]]: fixed against independent rates; lognormal model

### Ruin theory and reserving

%% actuarial strand — more standalone, but uses probability foundations %%

- [[Ruin Theory]] and [[Collective Risk Model]]
- [[Surplus process]] — U(t) = u + ct − S(t)
- [[Aggregate claims process]]
- [[Adjustment coefficient]] — λ + cR = λ·Mx(R)
- [[Lundberg's inequality]] — ψ(u) ≤ e^(−Ru)
- [[Probability of ruin]]
- [[Chain ladder method]] — development factors and reserve estimation
- [[Inflation-adjusted chain ladder]]
- [[Average Cost Per Claim method]]

---

## Key dependency chains

These are the sequences to study in order — each arrow means "must understand before":

```
Utility function → ARA/RRA → Risk preferences
Prior knowledge: PDF/CDF/Expectation/Variance (from Probability Theory)

Portfolio E[R] / Var → Markowitz model → Optimal risky portfolio → CML
Stochastic dominance: parallel strand, uses CDF directly

APT → (set factor = Rm) → CAPM → SML
Single-index model: parallel to APT, same β intuition

Surplus process → Adjustment coefficient → Lundberg's inequality → ψ(u)
Chain ladder: independent — data-driven, no probability model needed
```

---

## Exam focus

%% Fill this as you study. What themes keep appearing in past papers? What does your lecturer emphasise? What are you finding hardest? %%

**High priority** — appeared in revision questions:

- ARA calculation from U(x)
- VaR and TVaR for discrete distributions
- Optimal portfolio weights (solving the Zi system)
- APT plane: finding λ values and checking dominance
- Single-index model: α, residuals, σ²
- Adjustment coefficient and Lundberg bound
- Chain ladder development factors and reserves

**Likely on exam but not in revision questions:**

- Inflation-adjusted chain ladder
- Average Cost Per Claim method
- CML derivation

**Computer labs** (Excel): returns and semi-variance; minimum variance portfolio with and without short sales (Solver); Fama-French regressions. The lab test counted for 30 %.

## **Known weak spots:**

**Exam format reminders:**

- 120 minutes, open book (restricted), formula sheet provided
- Mock exam and past papers on Moodle

---

## Open questions

## %% Things you don't understand yet — ask Ollama or your lecturer %%

**Which definition of TVaR and expected shortfall do the exams use?** The slides define both as $E[\max(L-X,0)]$, and explain them in words as the mean loss in the worst cases, which is another number. [[Expected shortfall]] and [[Tail Value at Risk]] give both.

**Errors found in the course material** (the notes state the correct version):

- [ ] Section 1: a caption takes VaR as the final value of the portfolio, and not as the loss. Example 10 cites Example 7 and uses the data of Example 8.
- [ ] Section 2: the investor who borrows is called "risk-seeking"; it is one with low risk aversion ([[Two-fund separation theorem]]).
- [ ] Section 3: $\sigma_i^2$ instead of $\sigma_m^2$ in one formula of beta; the arbitrage of the SML has specific risk ([[Security market line]]).
- [ ] Section 4: 61,779 parameters for 350 shares; $350+350+61{,}075=61{,}775$.
- [ ] Section 5: $\lambda_1$ with the wrong index; low book-to-market is called riskier, against the deck's own result; a gain of £400 in the exercise is £4.
- [ ] Section 6: the table of the compound Poisson process lacks $t$; in the triangle, 1515 should be 2515, and 2240 should be 2440.
- [ ] Problem sheets: sheet 1, question 5 has $-W-0.04W^2$, which is decreasing (probably $W-0.04W^2$); sheet 3, question 2 prints a mean of 5.77 and it is 4.69; sheet 7 prints a variance of 3,000,000 and it is 300,000.
- [ ] PG lectures: 0.0952 is $\sigma$ and not $\sigma^2$ (week 4); $\tau$ is not the tax rate on gains (week 7); expected utility does not say that the greater expected value is chosen (week 8).

Not transcribed: the original papers in the folder (Markowitz, Sharpe, Lintner, Mossin, Fama and French) were not read in full. The proofs in the notes are standard.
