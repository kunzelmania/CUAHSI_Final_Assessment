# CUAHSI Workshop: Reproducible Workflows with Open Water Data
**Final Assessment - Option 4B:** *How well does SWOT track the gage over its full record?*
**Author:** Hunter Kunzelmann
**Submission Date:** 12/03/2026

## Required Dependencies
- All packages installed in the `open-water-data` environment provided by CUAHSI for this course.
- The `pyarrow` package, for reading and writing .parquet files to and from a cache to limit server requests and preserve version history.

These are pinned in [`pixi.toml`](pixi.toml) and [`pixi.lock`](pixi.lock) (Windows, Linux, and macOS). With [pixi](https://pixi.sh) installed, run from the repo root:
```
pixi install        # recreate the exact environment from pixi.lock
pixi run lab        # open the notebook in JupyterLab
```
Other tasks: `pixi run run-notebook` runs the notebook top to bottom, and `pixi run install-kernel` registers the environment as a Jupyter kernel. In VS Code, you can also pick `.pixi/envs/default` as the notebook's kernel.

## Figure
The figure produced by running the code in the Jupyter notebook displays the change in water surface elevation relative to the first observation of the specified time frame.
- Based on the visualized data, it appears that SWOT tracks changes in water surface elevation fairly accurately, although less precisely and consistently than the USGS gage. Observations where the reach quality is degraded are typically less accurate than those where the reach quality is suspect. 

## Data Used
| Product | Data | Version/Approval Status | Accessed |
| --- | --- | --- | --- |
| NASA SWOT | Reach ID: 74210000331 | Collection: SWOT_L2_HR_RiverSP_D</br>SWORD Version: 17b | 2026-12-01 |
| USGS WDFN | Station ID: USGS-07374000<br/>Parameter Code: 00065 | Before 2025-01-20: Approved</br>On/After 2025-01-20: Provisional | 2026-12-01 |

## Data Procurement
| Product | Tool/API Used | Reasoning |
| --- | --- | --- |
| NASA SWOT | `earthaccess` package | This package is required for accessing SWOT data from NASA's Earthdata database. |
| USGS WDFN | `dataretrieval` package | This package is required for accessing gage data from the WDFN database. |

## Reproducing Results
The results were obtained by running the cells in the order they appear in the Jupyter notebook using the `open-water-data` environment provided by CUAHSI for this workshop. Required credentials are as follows:
- **NASA Earthdata Login:** Accessing data obtained by NASA's Surface Water and Ocean Topography (SWOT) mission requires an Earthdata account. If you do not already have an account, you can (register for free here)[https://urs.earthdata.nasa.gov/home].
- **USGS WDFN API Key:** While not strictly required, an API key for the USGS Water Data for the Nation (WDFN) database drastically increases request limits. If you do not already have an API key, you can (generate one for free here)[https://api.waterdata.usgs.gov/signup/].

## Strengths and Limitations
- **Strengths:** good
- **Limitations:** bad

## Publishing Plan
<Describe how you would publish this work (you don't publish it for this assessment), as in Module 1:
- For each dataset you downloaded: would you include a copy of the values you used, or give instructions to download them plus a citation? Why? Say whether that product can change between downloads.
- What derived data you would provide and what might you name the file(s). For example, the values in your figure.>