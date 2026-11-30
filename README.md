# Option 4B: How well does SWOT track gage height over its full record?
Author: Hunter Kunzelmann
Date: 2026-12-03

## Required Credentials
- **NASA Earthdata Login:** Data obtained by NASA's Surface Water and Ocean Topography (SWOT) mission is retrieved using the `earthaccess` package and requires an Earthdata account. If you do not already have an account, you can (register for free here)[https://urs.earthdata.nasa.gov/home].
- **USGS WDFN API Key:** While not strictly required, an API key for the USGS Water Data for the Nation (WDFN) database drastically increases request limits. Data is retrieved using the `dataretrieval` package. If you do not already have an API key, you can (generate one for free here)[https://api.waterdata.usgs.gov/signup/]

## Required Dependencies
- All packages installed in the `open-water-data` environment provided by CUAHSI for this course.
- `pyarrow` for reading and writing .parquet files in a cache to limit server requests.


## Option Details
- All times are UTC. Gage height is in feet above the gage's own datum; SWOT water surface elevation is in meters above the EGM2008 geoid. The course helpers return NWM times in UTC without a time zone and USGS times with one: label both as UTC before you plot or merge them.
- Mississippi River at Baton Rouge, LA (USGS-07374000), SWOT reach 74210000331 (SWORD v17b, about 380 m from the gage, on a river about 780 m wide), July 2023 to October 2026. About 165 passes; about 150 have a reach quality flag (`reach_q`) of 0 or 1.
- **Coordinate reference system:** to measure the gage-to-reach distance in meters, use UTM zone 15 (EPSG:32615). A UTM zone is a 6°-wide band of longitude: zone = floor((longitude + 180) / 6) + 1, and its EPSG code in the northern hemisphere is 32600 + zone. Don't reuse EPSG:32610 from the Skagit example.
**Your figure must show:** SWOT water surface elevation change and USGS gage height change at each pass over the whole period, both in meters, with low-quality passes filtered or marked.
- **Watch for:** more than three years of 15-minute gage height won't come back in one request (Session 5), so split the period into shorter requests and combine them. The most recent values are provisional: record the approval status in your README. As in option 2A, say which `reach_q` threshold you used.

## Figure
The figure produced by running the code in the Jupyter notebook displays <One sentence on what the figure shows.> (Optional bonus: your answer to the question.)

## Data Used
| Product | Data  | Version | Accessed |
| --- | --- | --- | --- |
| NASA SWOT | 2 | 1 | 2026-11-29 |
| USGS WDFN | 2 | 1 | 2026-11-29 |

## Data Procurement
<For each product: the tool or API you used, and one sentence on why it fits this question.>

## Reproducing Results
<Environment, any login or key needed (by variable name only), steps that aren't in the code, and the order to run the files.>

## Strengths and Limitations
<1-2 limitations and/or strengths of the products you used for the question you are answering.>

## Publishing Plan
<Describe how you would publish this work (you don't publish it for this assessment), as in Module 1:
- For each dataset you downloaded: would you include a copy of the values you used, or give instructions to download them plus a citation? Why? Say whether that product can change between downloads.
- What derived data you would provide and what might you name the file(s). For example, the values in your figure.>