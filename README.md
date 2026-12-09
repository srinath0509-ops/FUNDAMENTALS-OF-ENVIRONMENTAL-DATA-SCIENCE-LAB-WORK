# FUNDAMENTALS-OF-ENVIRONMENTAL-DATA-SCIENCE-LAB-WORK
## Experiment 1 
- Creating a Dummy Repository in Github and initializing a Readme file.
- 
## Experiment 2
# LINE PLOTS AND SCATTER PLOTS

## Aim
To visualize and analyze environmental and geographical datasets using Line Plots and Scatter Plots with Python's Matplotlib library.

## Tools
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Pooch

## Datasets Used

### 1. Weather Dataset( For Line Plot)
- Source: NOAA Weather Station, Millbrook, New York.
- Period: 2016–2018.
- Used for visualizing:
  - Daily minimum, maximum, and mean temperatures.
  - Daily precipitation.
  - Soil moisture at different depths.

### 2. Earthquake Dataset (For Scatter plot)
- Used for visualizing earthquake locations.
- Longitude and latitude represent geographical coordinates.
- Earthquake depth is represented using color mapping.
- Earthquake magnitude is represented using marker size.

## Experiments Performed

### 1. Line Plots
- Created daily temperature plots.
- Visualized daily precipitation.
- Compared soil moisture at different depths.
- Used multiple subplots to display different weather variables.

### 2. Scatter Plots
- Plotted earthquake locations using longitude and latitude.
- Used `log10(depth)` to represent earthquake depth through colors.
- Used `magnitude**4 / 100` to determine marker sizes.
- Added a color bar to represent depth values.

