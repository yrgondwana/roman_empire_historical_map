# Roman Empire at Its Peak (117 AD): Actual Historical Boundary Map

This Jupyter notebook maps the Roman Empire at its greatest extent, under Emperor Trajan in 117 AD, using the **real historical boundary polygon** rather than modern country outlines.

![Roman Empire at peak extent, 117 AD](roman_empire_117ad_actual.png)

*World context: the same boundary at global scale.*
![The Roman Empire (117 AD) in world context](roman_empire_117ad_world_view.png)

## Why this project exists
A common shortcut for mapping an ancient empire is to shade in today's countries: Algeria, Germany, the UK and so on. That overstates Rome badly. The Romans held only a coastal strip of North Africa, England and Wales but not Scotland, and the lands west of the Rhine but not Germany as a whole.

This notebook avoids that by loading a boundary polygon drawn from historical research, so only land that was actually under Roman control is shaded. Modern country borders are drawn faintly in the background for orientation only.

## What the notebook produces

| Output                              | Description                                                                |
|---                                  |---                                                                         |
| `roman_empire_117ad_actual.png`     | Main map, zoomed on the Mediterranean world, at 300 DPI                    |
| `roman_empire_117ad_world_view.png` | Optional world-scale view showing how much of the globe the empire covered |

The main map includes:
- The Roman boundary, filled with a repeating **S·P·Q·R** (*Senatus Populusque Romanus*) pattern and a large central watermark in place of a flat colour fill
- Province labels in Latin (Britannia, Gallia, Hispania, Dacia, Aegyptus and others), placed by hand at approximate positions
- Seven marked cities: Roma, Carthago, Alexandria, Antioch, Londinium, Lutetia (Paris) and Byzantium
- A stats panel and a legend
- A dark theme with a gold and parchment palette

## Key figures (computed in the notebook)
|                               |                                    |
|---                            |---                                 |
| Area                          | about 4.89 million km²             |
| Share of Earth's land surface | about 3.3%                         |
| Bounding box (lon/lat)        | −9.5° to 43.8° E, 22.9° to 55.2° N |

The area is computed after reprojecting the polygon to an equal-area projection (Mollweide, `ESRI:54009`), so it is not distorted by latitude.

The population (about 60–100 million) and province count (40+) shown in the map's stats panel are hard-coded from general historical estimates. They do not come from the boundary data.

## Data sources
- **Roman Empire boundary (117 AD):** the Ancient World Mapping Center (AWMC) extent polygon, accessed through the [`sfsheath/roman-maps`](https://github.com/sfsheath/roman-maps) GitHub repository (`roman_empire_ad_117_extent.geojson`). AWMC is at the University of North Carolina at Chapel Hill; its data is derived from the *Barrington Atlas of the Greek and Roman World*. More at [awmc.unc.edu/gis-data](https://awmc.unc.edu/gis-data/).
- **Modern-country basemap:** [Natural Earth](https://www.naturalearthdata.com/) 10m admin-0 countries, loaded from [`nvkelso/natural-earth-vector`](https://github.com/nvkelso/natural-earth-vector). It is used for context only, never to define Roman territory.

Both datasets are downloaded from GitHub when the notebook runs, so you need an internet connection. Please check each source repository for its licence and attribution terms before reusing the data or the maps.

## How to run
1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install geopandas matplotlib pandas numpy
   ```
3. Open `roman_empire_actual_boundary_1.ipynb` in Jupyter or JupyterLab and choose **Kernel → Restart & Run All**.

The notebook was developed with Python 3.13, geopandas 1.0.1, matplotlib 3.10 and pandas 2.2. Cell 5, the optional world view, can be skipped.

## Notebook structure
1. Install dependencies and import libraries
2. Download the AWMC boundary and the Natural Earth basemap
3. Compute area and share of land in an equal-area projection
4. Draw the main Mediterranean map
5. *(Optional)* Draw the world-scale comparison view

## Limitations
- The map is a snapshot of one year, 117 AD. Rome's borders shifted often, and some conquests under Trajan, such as Mesopotamia and Armenia, were given up almost immediately by his successor Hadrian.
- The boundary is only as precise as the source polygon. Frontier zones, client kingdoms and areas of loose control are simplified into a single edge.
- Province label positions and city coordinates were placed by hand for readability, not taken from a dataset.
- The population and province figures in the stats panel are approximate general estimates.

## Possible extensions
The same approach works for other empires, using a different boundary dataset for each period. For post-antiquity periods, the [`aourednik/historical-basemaps`](https://github.com/aourednik/historical-basemaps) project offers world snapshots by year, but its entries need checking against the historical record before you trust them.
