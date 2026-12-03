# CUAHSI Workshop: Reproducible Workflows with Open Water Data
**Final Assessment - Option 4B:** *How well does SWOT track the gage over its full record?*\
**Author:** Hunter Kunzelmann\
**Submission Date:** 12/03/2026

## Figure
![Figure Display Error: Run the notebook to generate a figure to display here.](output\SWOT_v_USGS_change-in-WSE.png)

The figure shows the change in water surface elevations measured by NASA SWOT satellites and a USGS river gage relative to a shared reference date.
- USGS gage height data is plotted in black with approval status signified by line type. Approved values are shown with a solid line and provisional ones are shown with a dashed line. The gap between them is due to the transition between approval statuses that occurred between the two measurements.
- SWOT water surface elevation data are plotted as individual markers for easier visual comparison with the USGS measurements. Reaches with suspect quality are plotted as filled green circles and those with degraded quality are plotted as unfilled red circles.

Based on the visualized data, it appears that SWOT tracks changes in water surface elevation fairly accurately, although less precisely and consistently than the USGS gage. Observations where the reach quality is degraded are typically less accurate than those where the reach quality is suspect. 

## Data Used
| Product | Data | Version/Approval Status | Accessed |
| --- | --- | --- | --- |
| NASA SWOT | Reach ID: 74210000331 | Collection: SWOT_L2_HR_RiverSP_D</br>SWORD Version: 17b | 2026-12-01 |
| USGS WDFN | Station ID: USGS-07374000<br/>Parameter Code: 00065 | Before 2025-01-20: Approved</br>On/After 2025-01-20: Provisional | 2026-12-01 |

## Data Procurement
| Product&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Tool/API Used | Reasoning |
| --- | --- | --- |
| NASA SWOT | [`earthaccess`](https://github.com/earthaccess-dev/earthaccess) | This Python library is required to retrieve SWOT data from NASA Earthdata APIs. |
| USGS WDFN | [`dataretrieval`](https://github.com/DOI-USGS/dataretrieval-python) | This Python package is required to retrieve gage data from USGS water data APIs. |

## Reproducing Results
This project uses [pixi](https://pixi.sh) to manage its Python environment, so every package version matches the one used to produce the results (all versions are pinned in [pixi.lock](pixi.lock)). To set up the project:
1. **Install pixi.** On Windows, run `powershell -ExecutionPolicy ByPass -c "irm -useb https://pixi.sh/install.ps1 | iex"` in PowerShell. On macOS/Linux, run `curl -fsSL https://pixi.sh/install.sh | sh`. Restart your terminal afterward so the `pixi` command is available.
2. **Clone this repository** and `cd` into its root folder.
3. **Install the environment** by running `pixi install`. This builds the exact environment from `pixi.lock` in a local `.pixi/` folder.
4. **Set your credentials.** Your Earthdata username and password are requested the first time the notebook runs and are saved to `~/.netrc` for later runs. If using a USGS API key, set the `API_USGS_PAT` environment variable (on Windows: `setx API_USGS_PAT "<your-key>"`, then restart your terminal/IDE). 
5. **Open the notebook** with `pixi run jupyter lab final_assessment_notebook.ipynb`, or open it in VS Code and select the interpreter in `.pixi/envs/default` as the kernel. To use the environment as a named Jupyter kernel instead, run `pixi run install-kernel` once.

The results were obtained by running each cell in [final_assessment_notebook.ipynb](final_assessment_notebook.ipynb) in the order they appear. Downloaded USGS data is saved to `cache/` and the figure to `output/`. Both folders are git-ignored, so a fresh clone downloads the data again.

## Strengths and Limitations
### Strengths:
- The SWOT mission allows for the collection of water surface elevation data along ungaged river reaches.
- USGS river gages continuously collect data at a 15-minute interval, accurately caputring the hydrologic response of streams to storm events.

### Limitations:
- SWOT can only collect data for rivers it observes during a satellite's pass over that river.
- USGS river gages can't be installed everywhere; stream accessibility, gage costs, and the sheer number of (especially small) streams are major constraints.


## Publishing Plan
If I were to publish this work, I would make sure to do so while adhering as closely to the FAIR data principles as possible:
- **Findable:** Both SWOT and USGS data and associated metadata are easily findable by both humans and computers via public agency databases.
- **Accessible:** Both databases are easy to access via free accounts/API keys.
- **Interoperable:** While they are not stored in the same coordinate systems or units, data from both SWOT and USGS databases are able to integrate with each other and standard workflows for analysis, storage, and processing.
- **Reusable:** The data I used is well described and documented, so it can be used to reproduce results or as the basis for future analyses.

If publishing the data, I would include copies of the USGS data used since approval status can change over time, as seen in the switch from Approved to Provisional in our figure. For the SWOT data, I would simply provide instructions for downloading the data and a citation to identify which version was used in case newer versions are released.