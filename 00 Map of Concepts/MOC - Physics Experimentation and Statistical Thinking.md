---
subject: Physics Experimentation and Statistical Thinking
type: MOC
course_code: F1008
course_name_es: "Experimentación física y pensamiento estadístico"
domain: Probability & Statistics
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - physics
  - experimental-statistics
---
> [!note] One-page overview
> A foundations course on measuring, built on two experiments. The laboratory part is summarised here and has no notes of its own. The links go to the statistics and mathematics that are already in the vault.

## Concept narrative

A measurement is a value, a unit and an **uncertainty**: $(47.0\pm0.5)$ mm. Without the third part it cannot be compared with anything. The course follows the uncertainty along the whole path: it is read from the instrument or estimated from repeated measurements, propagated through the formulas, reduced with a least-squares line, and used at the end to decide if a result agrees with the theory.

| Question | Tool |
|---|---|
| How much do repeated measurements vary? | standard deviation $s$ |
| How well do I know their mean? | standard error $s/\sqrt N$ |
| How does it pass to a computed quantity? | propagation of uncertainties |
| Does the result agree with an accepted value? | $z$ or $t$ test |

Repeating makes the standard error smaller, not $s$. And no number of repetitions removes a systematic error, such as a ruler that starts at 1.3 mm.

## Concept map

### Stage I: Data and their uncertainties
- **Random** against **systematic** (the effect), and **type A** against **type B** (how it is evaluated: with statistics or by other means). Independent contributions add in quadrature
- **Precise** is repeatable, **accurate** is close to the true value
- **Propagation**, for independent and small uncertainties ([[Partial Derivative]], [[Tangent Plane and Linear Approximation]]):
$$
\Delta F=\sqrt{\left(\frac{\partial f}{\partial X}\Delta X\right)^2+\left(\frac{\partial f}{\partial Y}\Delta Y\right)^2}
$$
- Sums add the absolute uncertainties in quadrature, and products and quotients the relative ones. For a power, $\dfrac{\Delta F}{\lvert F\rvert}=\lvert n\rvert\dfrac{\Delta X}{\lvert X\rvert}$: the area of a hole has twice the relative uncertainty of its diameter
- [[Normal distribution]], [[Central Limit Theorem (CLT)]], [[Sampling Distribution of the Sample Mean]]: why $\bar x\pm s/\sqrt N$ covers about 68% and $\pm1.96$ covers 95%
- [[Confidence Interval]]; with few data, [[Student's t distribution]]. Comparing with an accepted value: [[Classical Hypothesis Testing]], [[One-Sample t-Test]]

### Stage II: Physical constants by least squares
- [[Simple Linear Regression and Least Squares]]: slope $a_0=S_{XY}/S_{XX}$, intercept $b_0=\bar Y-a_0\bar X$, and uncertainty of the slope $s_{a_0}=s/\sqrt{S_{XX}}$ with $s^2=\text{SSE}/(N-2)$
- With $N$ equally spaced points over a range $L$, $s_{a_0}\approx\dfrac sL\sqrt{\dfrac{12}{N}}$. Doubling the range is worth four times as many points
- If each point has its own uncertainty, weight it with $1/\sigma_i^2$
- **Linearise first**: for a pendulum $T=2\pi\sqrt{L/g}$, so $T^2$ against $L$ is a line of slope $m=4\pi^2/g$, and $g=4\pi^2/m$ with $\Delta g/g=\Delta m/m$

### Fluids for the two experiments
- **Continuity** $A_1v_1=A_2v_2$ and **Bernoulli**: see [[MOC - Conservation Laws]]
- **Torricelli**: $v=\sqrt{2gh}$ for a hole at depth $h$. As the tank empties, $h$ falls and so does the flow

### Challenge: Mariotte bottle, a constant flow without a pump
- A closed bottle with an air tube whose lower end is at a height $H$ over the hole. The pressure at that end is atmospheric while it is under water, so $v=\sqrt{2gH}$ does not depend on the level
- When the level falls below the end of the tube, the bottle becomes an ordinary tank and $v=\sqrt{2gh}$. The experiment is to see both regimes in $h(t)$: first a straight line, then a parabola
- The design variables are $H$ (speed) and the hole (flow $Q=av$)

## Key dependency chains

```text
instrument + repetition -> uncertainty -> propagation -> comparison with theory (z or t)
model -> linearise -> least squares -> slope and its uncertainty -> physical constant
Bernoulli -> Torricelli -> Mariotte -> constant flow
```

## Exam focus

- **Is it the desired value?** 50 lenses with mean 3.05 mm and $s=0.34$ mm, against 3.20 mm: $z=\dfrac{3.05-3.20}{0.34/\sqrt{50}}=-3.12$. It is beyond $\pm1.96$, so the difference is significant at 5%.
- **Pendulum**: $L=(1.000\pm0.002)$ m and $T=(2.007\pm0.005)$ s give $g=(9.80\pm0.05)$ m/s². The period dominates, because it is squared.
- **Why time ten oscillations**: the uncertainty of the stopwatch is divided by 10.
- **Mariotte bottle** with $H=10$ cm, a hole of 4 mm and a bottle 10 cm wide: $v=1.40$ m/s, $Q=17.6$ mL/s, and the level falls $2.24$ mm/s. Without viscosity or contraction of the jet, so the real flow is lower.

## Open questions

- [ ] The numbers of Raúl's own two experiments are not in the material. The pendulum and bottle examples here use invented data.
- [ ] Four assignment pages of the course could not be downloaded.

## Glossary (ES → EN)

| Español | English |
|---|---|
| incertidumbre, error experimental | uncertainty |
| apreciación del instrumento | instrument resolution |
| cifras significativas | significant figures |
| mínimos cuadrados | least squares |
| ajuste pesado | weighted fit |
| caudal | volumetric flow rate |
| botella de Mariotte | Mariotte bottle |
