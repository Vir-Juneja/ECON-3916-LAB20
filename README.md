# ECON-3916-LAB20
# Decomposing Economic Time Series

## Objective
I analyzed economic time series to identify seasonal patterns, test for stationarity, and detect structural breaks in economic growth.

## Methodology
- Retrieved monthly U.S. retail sales (RSXFSN) and real GDP (GDPC1) data from FRED using fredapi.
- Applied classical multiplicative decomposition to separate retail sales into trend, seasonal, and residual components.
- Applied robust STL decomposition to log-transformed retail sales to reduce the influence of outliers.
- Compared the residual standard deviations from classical decomposition and STL.
- Used the Augmented Dickey-Fuller (ADF) and KPSS tests to assess GDP stationarity before and after first-differencing.
- Applied the PELT algorithm using ruptures to identify structural breaks in quarterly GDP growth.
- Implemented a seasonal_index() function using pandas to reproduce classical seasonal factors and examine changes in seasonal patterns over time.

## Key Findings
- The retail sales dataset contained [YOUR VALUE] months of observations, while the GDP dataset began in 1990.
- December had a seasonal factor of [YOUR VALUE], while [YOUR MONTH] had the lowest seasonal factor of [YOUR VALUE].
- Robust STL produced a residual standard deviation of [YOUR VALUE], compared with [YOUR VALUE] for classical decomposition.
- The ADF and KPSS tests indicated [YOUR RESULT, LEVELS] for GDP in levels and [YOUR RESULT, DIFFERENCE] after first-differencing.
- Using the PELT algorithm with a [YOUR COST MODEL] cost model and a penalty of [YOUR VALUE], I identified structural breaks in quarterly GDP growth at [YOUR DATES].
- My seasonal_index() function produced a December seasonal factor of [YOUR VALUE] for 2000–2009 and [YOUR VALUE] for 2015–2024. This comparison allowed me to examine how holiday spending patterns changed over time.
