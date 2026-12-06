# StructAmpDiff Supplementary Results

These materials accompany the ICASSP 2027 submission *Structure-Amplitude Dual-Stream Diffusion for Non-Stationary Field Extrapolation*. The experiments use FY-4A satellite-derived global horizontal irradiance (GHI) fields over Hubei, China.

## Monthly Forecast Metrics

The table reports MAE, MAPE, WMAPE, RMSE, and SSIM for January, April, July, and October 2021 at forecast lead times of 60, 120, and 240 minutes. Lower values are better for the error metrics. Higher values are better for SSIM.

The first six model rows in each metric block retain the original table values. The supplementary clear-sky index persistence (smart persistence) results use 12 windows per month. The supplementary UniViP results use one fixed visualization window per month. Interpret each supplementary row on its own evaluation subset.

[![Monthly GHI forecast metrics by model, month, and lead time](./1%EF%BC%8C4%EF%BC%8C7%EF%BC%8C10monthly/monthly-metrics.png)](./1%EF%BC%8C4%EF%BC%8C7%EF%BC%8C10monthly/monthly-metrics.png)

## Forecast Visualization

The figure shows selected GHI forecast fields, including clear-sky index persistence and UniViP.

[![GHI forecast comparison including clear-sky index persistence and UniViP](./pic/Figure_4_with_CSI_persistence_and_UniViP.png)](./pic/Figure_4_with_CSI_persistence_and_UniViP.png)
