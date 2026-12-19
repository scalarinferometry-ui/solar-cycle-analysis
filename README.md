# Solar cycle analysis

How long is the solar cycle, and how much does its length change?

![Monthly and 13-month smoothed sunspot number, 1749 to 2026](figures/sunspot_series.png)

## Data

I used the monthly mean total sunspot number (version 2.0) from SILSO, from January 1749 to November 2026. That is 3,335 months.

Source: WDC-SILSO, Royal Observatory of Belgium, Brussels, DOI: [10.24414/qnza-ac80](https://doi.org/10.24414/qnza-ac80). The data is under the CC BY-NC 4.0 licence. The file I used is in [`data/`](data/).

## What I did

Everything is in [`solar_cycle.ipynb`](solar_cycle.ipynb).

1. Smoothed the monthly data with the 13-month running mean that SILSO uses.
2. Took the FFT of the monthly data (after subtracting the mean) to find the main period.
3. Found the minima of the smoothed curve with `scipy.signal.find_peaks`. One cycle goes from one minimum to the next, and the maximum is the highest point in between. Cycle 1 starts at the 1755 minimum.

## Results

- The strongest period in the FFT is **11.1 years**. The peak is broad. Power is above half of the maximum from 10.7 to 11.1 years, and there is another peak at 9.9 years (44% of the maximum). So the cycle doesn't have one fixed length.
- The 24 complete cycles are **11.0 ± 1.2 years** long on average. The shortest is cycle 2 (9.0 years) and the longest is cycle 4 (13.6 years).
- The peak smoothed sunspot number goes from **81** (cycle 6, in the Dalton Minimum) to **285** (cycle 19, in 1958). The average is 178. Cycle 25 started in December 2019 and peaked at 160.9 in October 2024.
- Stronger cycles rise faster. Rise time and peak height have a correlation of **r = −0.74** (25 cycles). This is called the Waldmeier effect.
- A cycle's length and the next cycle's peak have a correlation of **r = −0.70** (24 pairs). So long cycles seem to be followed by weaker ones.

![Length, strength and rise time of each cycle](figures/cycle_variation.png)

The table of all cycles is in [`results/cycles.csv`](results/cycles.csv) and the numbers are in [`results/summary.json`](results/summary.json).

My dates are close to the official SILSO ones. For example, I get cycle 1 starting at 1755.1, cycle 19 peaking at 1958.2 with 285.0, and cycle 25 starting at 2019.96.

## Limitations

- Only 24 complete cycles, so the uncertainty is big and the correlations could partly be chance.
- The data is about 277 years long, so near 11 years the FFT points are about 0.45 years apart. The period can't be known better than that.
- The ~90 year Gleissberg cycle can't be measured because the data only covers 2 or 3 of them.
- Data before about 1850 is less reliable. Cycle 4 is also debated. Some papers say there may be a short "lost" cycle hidden in it around 1793.
- The minimum dates depend on my smoothing and peak-finding settings and can move by a few months.

## Next

- Compare my dates with the official SILSO list of minima and maxima.
- Try a wavelet transform to see how the period changes with time.
- Compare the north and south hemisphere sunspot numbers.

## Running it

The notebook works in Google Colab or any Python 3 with numpy, pandas, scipy and matplotlib. It downloads the latest SILSO data, and uses the saved copy if the download fails.

There is also a GitHub Actions workflow ([`.github/workflows/run-notebook.yml`](.github/workflows/run-notebook.yml)) that runs the notebook when it changes and saves the results in the repo. It can also be started from the Actions tab.
