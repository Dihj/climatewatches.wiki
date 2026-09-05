# ClimateWatches plotting functions

ClimateWatches provides plotting functions for station monitoring, spatial
climate maps, climatology, climate drivers, tropical cyclones, and disaster
impacts. The table below lists the 25 public plotting functions available in
the package. Private helper functions are not included here in this wiki document. 

## Installion
To install the python library climatewatches, user can do: 

```bash
pip install climatewatches
```

## Functions Guidelines

Every available argument is listed under **Parameters**.


| Module | Plotting function | Parameters | Description | Rendered plot example |
|---|---|---|---|---|
| `annual_analysis` | `annual_trend()` | **`file` **<br>`date_col="Date"`<br>`temp_col="Tmean"`<br>`rainfall_col="Rainfall"`<br>`date_format="%Y%m%d"`<br>`missing_values=-99.9`<br>`smooth=True`<br>`smooth_year=5`<br>`title="Climate trends"`<br>`output_file="annual_valueTrend.png"`<br>`show=True` | Plots annual mean temperature and annual total rainfall, with optional rolling-average trend lines. | ![Annual trend](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/annual_valueTrend.png) |
| `climatology` | `plot_precip_climatology_map()` | **`file` **<br>**`shapefile` **<br>`analysis="season"`<br>`timescale="ASO"`<br>`start_year=1991`<br>`end_year=2020`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Maps monthly or seasonal rainfall climatology calculated from a NetCDF dataset. | ![Climato](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Rainfall_Climatology_SEASON_ASO_fr.png) |
| `climatology` | `plot_temperature_climatology_map()` | **`file` **<br>**`shapefile` **<br>`analysis="season"`<br>`timescale="ASO"`<br>`start_year=1991`<br>`end_year=2020`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Maps monthly or seasonal mean-temperature climatology calculated from a NetCDF dataset. | ![Temperature climatology](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Temperature_Climatology_SEASON_SON_fr.png) |
| `climatology` | `plot_climatology_spatial_mean()` | **`file` **<br>**`shapefile` **<br>`analysis="season"`<br>`timescale="JJA"`<br>`selected_year=2025`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Plots spatially averaged rainfall totals against climatological percentile bands. | ![Spatial rainfall climatology](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Rainfall_bar_season_SON_fr.png) |
| `climatology` | `plot_diagram_ombro_one_point()` | **`rain_file` **<br>**`temp_file` **<br>**`latitude` **<br>**`longitude` **<br>`rain_var=None`<br>`temp_var=None`<br>`clim_years=(1991, 2020)`<br>`language="fr"`<br>`output_file=None`<br>`csv_file=None`<br>`show=True` | Creates a Walter-Lieth ombrothermic diagram for one grid point and saves its monthly summary as CSV. | ![Ombrothermic diagram](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Diagram_ombro_lat-15.72_lon46.32_fr.png) |
| `climatology` | `plot_composite_map()` | **`file` **<br>**`shapefile` **<br>**`selected_years` **<br>`analysis="season"`<br>`timescale="NDJ"`<br>`variable=None`<br>`reducer=None`<br>`clim_years=(1991, 2020)`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Maps anomalies for selected event years together with their composite mean anomaly. | ![Composite anomaly map](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/composite_map_rfe_SON_1991_1997_2015_fr.png) |
| `interannual_variability` | `plot_precip_interannual_variability()` | **`file` **<br>`analysis="season"`<br>`timescale="JFM"`<br>`language="fr"` | Plots monthly or seasonal interannual rainfall variability from station data. | ![Interannual rainfall variability](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Interannual_variability_precip_month_fevrier_en.png) |
| `interannual_variability` | `plot_temp_interannual_variability()` | **`file` **<br>`analysis="season"`<br>`timescale="JFM"`<br>`language="fr"` | Plots monthly or seasonal interannual temperature variability from station data. | ![Interannual temperature variability](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Interannual_variability_temperature_month_aout_fr.png) |
| `monitor_tc` | `plot_track_tc()` | **`file` **<br>**`start_date` **<br>**`end_date` **<br>`language="fr"`<br>`cyclone_names=None`<br>`timezone_offset=3`<br>`map_extent=None`<br>`basin_bounds=None`<br>`date_label_mode="daily"`<br>`date_label_hour_step=6`<br>`output_file=None`<br>`title=None`<br>`show=True` | Maps one or more tropical-cyclone tracks over a selected date range. | ![Tropical cyclone track](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/FYTIA_track.png) |
| `monitor_tc` | `temporal_evolution_tc()` | **`file` **<br>**`start_date` **<br>**`end_date` **<br>`language="fr"`<br>`cyclone_name=None`<br>`timezone_offset=3`<br>`gust_factor=1.25`<br>`output_file=None`<br>`title=None`<br>`show=True` | Plots the temporal evolution of cyclone intensity and translation speed. | ![Cyclone intensity evolution](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/evolution_fytia.png) |
| `monitor_tc` | `plot_all_tc_season()` | **`file` **<br>**`start_date` **<br>**`end_date` **<br>`language="fr"`<br>`timezone_offset=0`<br>`map_extent=None`<br>`basin_bounds=None`<br>`output_file=None`<br>`title=None`<br>`show=True` | Maps all tropical-cyclone tracks within a selected season or period. | ![Seasonal tropical cyclone tracks](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/EWETSE_FYTIA_GEZANI_track.png) |
| `monitoring_climate_driver` | `plot_climate_indices()` | **`sst_file` **<br>`soi_file=None`<br>`include_roni=True`<br>`include_oni=True`<br>`include_iod=True`<br>`include_siod=True`<br>`include_soi=True`<br>`variable="sst"`<br>`data_start="1950-01-01"`<br>`data_end="2026-07-01"`<br>`clim_start="1991-01-01"`<br>`clim_end="2020-12-01"`<br>`plot_start="1981-01-01"`<br>`plot_end="2026-12-31"`<br>`language="fr"`<br>`include_enso_shading=True`<br>`shading_index="RONI"`<br>`output_file=None`<br>`show=True` | Plots selected ocean-atmosphere climate indices, including RONI, ONI, IOD, SIOD, and optional SOI. | ![Ocean climate indices](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/ocean_indices_teleconnection_plot.png) |
| `monitoring_climate_driver` | `plot_sst_map_variability()` | **`sst_file` **<br>`target_start="2025-10-01"`<br>`target_end="2026-04-01"`<br>`clim_start="1991-01-01"`<br>`clim_end="2020-12-01"`<br>`months_of_interest=None`<br>`variable="sst"`<br>`domain_extent=None`<br>`central_longitude=140`<br>`boxes=None`<br>`selected_boxes=None`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Maps mean sea-surface temperature contours and SST anomalies for a target period. | ![SST variability map](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/sst_anomaly_contours_with_boxes_2026-08_2026-08_fr.png) |
| `monitoring_large_scale_param` | `plot_map_latest_sst()` | **`sst_file` **<br>**`anomaly_file` **<br>`time=None`<br>`domain_box=None`<br>`variable="sst"`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Maps SST anomalies as filled contours and absolute SST as contour lines. | ![Latest SST map](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/sst_anomaly_contours_with_boxes_2026-08_2026-08_fr.png) |
| `monitoring_large_scale_param` | `plot_map_latest_mslp()` | **`mslp_file` **<br>**`anomaly_file` **<br>`time=None`<br>`domain_box=None`<br>`variable="slp"`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Maps mean-sea-level-pressure anomalies as filled contours and absolute pressure as contour lines. | _Rendered plot._ |
| `monitoring_stn` | `plot_stn_temp_monitoring()` | **`file` **<br>`language="fr"`<br>`clim_years=(1991, 2020)`<br>`season_start_month=7`<br>`season_year=None`<br>`include_recent=False`<br>`output_file=None`<br>`show=True` | Plots daily station Tmin and Tmax against climatology for a monitoring season. | ![Station temperature monitoring](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Seasonal_Temperature_Mean_Tmin_Tmax_2025-2026_fr.png) |
| `monitoring_stn` | `plot_stn_precip_monitoring()` | **`file` **<br>`language="fr"`<br>`clim_years=(1991, 2020)`<br>`season_start_month=7`<br>`season_year=None`<br>`include_recent=True`<br>`output_file=None`<br>`show=True` | Plots daily and cumulative station rainfall against climatology for a monitoring season. | ![Station rainfall monitoring](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Seasonal_Rainfall_Cumulative_And_Daily_2024-2025_mg.png) |
| `monitoring_stn` | `plot_stn_monthly_monitoring()` | **`file` **<br>**`selected_month` **<br>**`selected_year` **<br>`language="fr"`<br>`clim_years=(1991, 2020)`<br>`output_file=None`<br>`show=True` | Plots station Tmin, Tmax, and rainfall for a selected calendar month. | ![Monthly station monitoring](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Monthly_Temperature_Rainfall_02_2026_fr.png) |
| `monitoring_stn` | `plot_monthly_interannual_variability()` | **`file` **<br>`zone="Rainfall"`<br>`season_name="ONDJFMA"`<br>`season_dict=None`<br>`language="fr"`<br>`output_file=None`<br>`show=True` | Plots July-to-June monthly rainfall totals with a seasonal standardized-anomaly panel. | ![Monthly interannual rainfall](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Variation_interannual_Rainfall_ONDJFMA_fr.png) |
| `spatial_map` | `plot_precip_map()` | **`file` **<br>**`shapefile` **<br>`analysis="month"`<br>`timescale=7`<br>`year=2026`<br>`language="fr"` | Maps cumulative rainfall for a selected month or cross-year season. | ![Cumulative rainfall map](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Rainfall_sum_month_05_2026.png) |
| `spatial_map` | `plot_temp_map()` | **`file` **<br>**`shapefile` **<br>`analysis="month"`<br>`timescale=7`<br>`year=2026`<br>`language="fr"` | Maps mean temperature for a selected month or cross-year season. | ![Mean temperature map](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Temperature_mean_month_08_2026.png) |
| `spatial_map` | `plot_precip_anomaly()` | **`file` **<br>**`shapefile` **<br>`analysis="month"`<br>`timescale=7`<br>`year=2026`<br>`clim_years=(1991, 2020)`<br>`language="fr"` | Maps standardized rainfall anomalies for a selected month or season. | ![Rainfall anomaly map](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Rainfall_Anomaly_season_8_2026.png) |
| `spatial_map` | `plot_temp_anomaly()` | **`file` **<br>**`shapefile` **<br>`analysis="month"`<br>`timescale=7`<br>`year=2026`<br>`clim_years=(1991, 2020)`<br>`language="fr"` | Maps standardized temperature anomalies for a selected month or season. | ![Temperature anomaly map](https://raw.githubusercontent.com/wiki/Dihj/climatewatches/images/Temperature_anomaly_month_8_2026.png) |

## Using the functions

All public plotting functions can be imported directly from `climatewatches`:

There are 2 methods to use it, first by importing the module: 

```python
import climatewatches.spatial_map as cm
rain = "./rainfall.nc"
shp = "./districts.shp"

cm.plot_precip_map(
    file=rain, 
    shapefile = shp, 
    analysis = "season", 
    timescale="OND", 
    year=2026, 
    language="mg"
)
```
Or by just calling it from the root library: 

```python
from climatewatches import plot_precip_map

plot_precip_map(
    file="rainfall.nc",
    shapefile="districts.shp",
    analysis="season",
    timescale="ONDJ",
    year=2026,
    language="en",
)
```

Output filenames are controlled by `output_file` where that parameter is
available; passing `None` skips saving in functions where `None` remains the
effective value. Functions without an `output_file` parameter generate a
filename from the selected analysis settings and save it in the current
working directory.
