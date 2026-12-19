# Solar cycle analysis

**Question:** How long is the solar cycle, and how much does its length vary?

![Monthly and 13-month smoothed sunspot number, 1749 to 2026](figures/sunspot_series.png)

## Data

Monthly mean total sunspot number, version 2.0, January 1749 to November 2026 (3,335 months).

Source: WDC-SILSO, Royal Observatory of Belgium, Brussels, DOI: [10.24414/qnza-ac80](https://doi.org/10.24414/qnza-ac80). The data are shared under the CC BY-NC 4.0 licence. A copy of the file used is in [`data/`](data/).

## Method

All the steps are in [`solar_cycle.ipynb`](solar_cycle.ipynb), with a short explanation before each one.

1. **Smoothing.** I applied SILSO's standard 13-month running mean, with half weight on the first and last month, to remove month-to-month noise.
2. **Fourier transform.** I took the FFT of the monthly series, after subtracting its mean, to find the period that carries the most power.
3. **Cycle by cycle.** I found the minima of the smoothed curve with `scipy.signal.find_peaks`. Each cycle runs from one minimum to the next, and its maximum is the highest smoothed value in between. Cycle 1 starts at the 1755 minimum.

## Results

**Main period.** The strongest Fourier period is **11.1 years**. The peak is broad: power stays above half the maximum from 10.7 to 11.1 years, and there is a second strong peak at 9.9 years (44% of the maximum). A single fixed period would give one narrow spike, so the cycle length is not constant.

**Cycle length.** The 24 complete cycles last **11.0 ± 1.2 years** on average (mean ± standard deviation). The shortest is cycle 2 (9.0 years) and the longest is cycle 4 (13.6 years).

**Cycle strength.** Peak smoothed sunspot numbers range from **81** (cycle 6, during the Dalton Minimum) to **285** (cycle 19, in 1958), with a mean of 178. The current cycle 25 began in December 2019 and peaked at 160.9 in October 2024.

**Strong cycles rise faster.** Rise time from minimum to maximum and peak height have a correlation of **r = −0.74** across 25 cycles. This is the known Waldmeier effect.

**Long cycles are followed by weaker ones.** A cycle's length and the next cycle's peak have a correlation of **r = −0.70** across 24 pairs.

![Length, strength and rise time of each cycle](figures/cycle_variation.png)

The full table of cycle dates, lengths and peaks is in [`results/cycles.csv`](results/cycles.csv). The numbers above are in [`results/summary.json`](results/summary.json).

These cycle dates match SILSO's official ones closely. For example, cycle 1 starts at 1755.1, cycle 19 peaks at 1958.2 with 285.0, and cycle 25 starts at 2019.96.

## Limitations

- **Few cycles.** With only 24 complete cycles, every statistic has a large uncertainty, and correlations from about 24 points can arise by chance.
- **Spectral resolution.** About 277 years of data gives a frequency spacing of 1/277 cycles per year. Near 11 years, neighbouring points in the spectrum are about 0.45 years apart, so the main period is only known to roughly that precision.
- **Long periods are poorly constrained.** The record covers only two or three cycles of the suggested ~90-year Gleissberg modulation, so the FFT cannot measure it.
- **Early data are less reliable.** Before about 1850 there were fewer observers, and the monthly values have larger errors. Cycle 4's long length is debated: some studies suggest a short "lost" cycle hidden in its declining phase around 1793.
- **Method choices.** Minimum dates depend on the smoothing and the peak-finding settings, and can move by a few months.

## Next steps

- Compare these cycle dates with SILSO's official list of minima and maxima.
- Use a wavelet transform to see how the period changes over time.
- Compare the northern and southern hemisphere sunspot numbers.

## Re-running

The notebook runs on Google Colab or any Python 3 setup with numpy, pandas, scipy and matplotlib. It downloads the newest data from SILSO and falls back to the saved copy if the download fails.

A GitHub Actions workflow ([`.github/workflows/run-notebook.yml`](.github/workflows/run-notebook.yml)) runs the notebook whenever it changes and saves the outputs back into the repo. You can also start it by hand from the **Actions** tab.
