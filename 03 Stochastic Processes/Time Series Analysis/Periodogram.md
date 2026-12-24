---
title: "Periodogram"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 6 - ACF, PACF, correlacion cruzada y analisis espectral"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-06 slides, notebook N3, propuesta section 6; Shumway and Stoffer, Time Series Analysis and Its Applications"
tags: [models-tda, time-series, spectral-analysis]
---

## Definition
For observations $y_1,\dots,y_N$ (mean removed), the **periodogram** at the Fourier frequencies $f_j=j/N$, $j=0,1,\dots,\lfloor N/2\rfloor$, is
$$
I(f_j)=\frac1N\left\lvert\sum_{t=1}^{N}y_t\,e^{-2\pi i f_j t}\right\rvert^2 ,
$$
the squared modulus of the [[Discrete Fourier Transform|discrete Fourier transform]] of the series, scaled by $1/N$. Frequency $f$ is measured in cycles per observation, up to the Nyquist frequency $0.5$; the corresponding **period** is $1/f$ observations. A peak at $f_j$ means a cycle of period $1/f_j$ carries much of the series' variance.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Variance decomposition
By Parseval's identity for the DFT, $\sum_t y_t^2=\frac1N\sum_{j=0}^{N-1}\lvert d_j\rvert^2$ with $d_j$ the DFT coefficients, so the periodogram ordinates add up to $N$ times the sample variance (each frequency in $(0,0.5)$ counted twice, once for $f_j$ and once for $1-f_j$). The periodogram is therefore an analysis of variance by frequency.

### Relation to the autocovariance
<!-- ADDED: canonical, not in course sources -->
Expanding the squared modulus gives
$$
I(f_j)=\sum_{\lvert h\rvert<N}\hat\gamma(h)\,e^{-2\pi i f_j h},\qquad j\neq0,
$$
the Fourier transform of the sample [[Autocovariance function|autocovariance function]]. Its population counterpart is the spectral density $S(f)=\sum_h\gamma(h)e^{-2\pi i f h}$, so the periodogram estimates the spectrum. For white noise $S(f)=\sigma^2$ is flat.

### Not a consistent estimator
For each fixed frequency, $2I(f_j)/S(f_j)$ is approximately $\chi^2_2$ whatever $N$ is, so the periodogram's variance does not shrink as $N$ grows. **Welch's method** splits the series into overlapping segments, applies a window to each, and averages their periodograms: smaller segments give a smoother estimate with coarser frequency resolution.

### Leakage and windows
If a cycle does not fit a whole number of times in the sample, its power spills into neighbouring frequencies (spectral leakage). Tapering with a window such as Hann reduces leakage. Trends also put large power near $f=0$, so the series is detrended first.

### Software
`scipy.signal.periodogram(x, fs=1.0, window='hann', detrend='constant')` returns frequencies and power; `fs` is the number of observations per time unit (with monthly data and `fs=1`, frequencies are in cycles per month). `scipy.signal.find_peaks` with a `prominence` threshold locates the dominant peaks.

## Examples
Monthly CO2 with the STL trend removed: the Hann-windowed periodogram has prominent peaks at periods $11.95$ and $5.98$ months, the annual cycle and its first harmonic. The same 12-month period appears as spikes at lags 12, 24 and 36 in the [[Autocorrelation Function|ACF]]. A common mistake is confusing frequency with period: $f=1/12$ is one cycle every 12 months.

## See also
[[Discrete Fourier Transform]], [[Fourier Series]], [[Autocorrelation Function]], [[Autocovariance function]], [[White Noise]], [[Time Series - Trend and Seasonal Decomposition]], [[Fourier Transform]]
