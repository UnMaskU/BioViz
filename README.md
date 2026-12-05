# BioViz

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.19094116-blue.svg)](https://doi.org/10.5281/zenodo.19094116)

**BioViz** is an open-source MATLAB graphical application designed for preprocessing, interactive spatiotemporal visualization, and custom variable calculation of Vicon motion capture and force-plate data without requiring programming.

Built with MATLAB App Designer, BioViz converts exported data files into standardized `.xlsx` workbooks and integrates three core functional workflows into a unified interface:
1. **Force Plate Data Preprocessing:** Automated frequency detection and block-mean resampling for kinetic–kinematic temporal alignment.
2. **Interactive Multi-Dimensional Visualization:** Dual-axis time-series overlay (`Time Coordinate View`) and 2D/3D spatial trajectory rendering with `Axis Equal` (`Spatial Coordinate View`).
3. **Custom Calculation & Data Browsing:** Formula-based derivative/variable computation (`Data Calculation - Compute`) and real-time tabular inspection (`Data Calculation - Browse`).

---

## Requirements, Installation & Sample Data

- **Environment:** MATLAB **R2018b** or later (developed and tested on MATLAB R2018b; no additional MATLAB toolboxes required).
- **Entry File:** `vdata.mlapp`
- **Sample Data:** De-identified sample motion capture and force-plate files are provided in the `sample_data/` folder for quick testing.
- **Quick Start:**
  1. Clone or download this repository (`https://github.com/UnMaskU/BioViz`).
  2. Open MATLAB and set your **Current Folder** to the `BioViz` repository directory.
  3. Double-click `vdata.mlapp` or run `vdata` in the MATLAB Command Window to launch the GUI.

---

## User Guide & Workflows

### 1. Force Plate Data Preprocessing
Synchronizes high-frequency force-plate kinetic data with motion capture frame rates without manual resampling. When force-plate sampling frequency $f_2$ is an integer multiple $n$ of the motion capture sampling frequency $f_1$ ($f_2 = n \times f_1$), BioViz automatically detects $f_1$ and $f_2$, partitions the force data into blocks of length $n$, and computes the arithmetic mean of each block:

$$\mu = \frac{1}{n} \sum_{i=1}^{n} d_i$$

where $\mu$ is the resampled force value for each block and $d_i$ denotes the raw force-plate samples within that block.

**Steps:**
1. Switch to the **Force Plate Data Preprocessing** tab.
2. Click **Open File** and select the raw data file (e.g., from `sample_data/test.xlsx`).
3. Click **Process and Save** to automatically align the data and export a new `.xlsx` file.

![Force Plate Data Preprocessing](./image/image.png)
![Force Plate Data Preprocessing](./image/image-1.png)
![Force Plate Data Preprocessing](./image/image-2.png)

---

### 2. Interactive Multi-Dimensional Visualization

#### A. Time Coordinate View (Temporal Visualization)
Displays marker trajectories and force-plate signals on a unified time axis with amplitude scaling, offset adjustment, zooming, and panning.

- **Single-file multi-curve comparison & local zoom:**
  1. Load the `.xlsx` file in **Time Coordinate View** (e.g., from `sample_data/05.xlsx`), choose the target **Marker** and data sub-item (`X`, `Y`, `Z`), and click **Show Curve**.
  2. Adjust **Offset** and **Zoom(Y-Axis)** to equalize amplitudes for visual comparison.
  3. Enter a scaling factor under **Horizontal Axis - Zoom** and click **Apply** to inspect a specific frame window (e.g., frames `1` to `900`).
- **Dual Y-axis kinematic–kinetic comparison:**
  1. Check **Use Dual Y-Axis**.
  2. Assign the kinematic variable (e.g., marker Z-coordinate) to the left Y-axis and the kinetic variable (e.g., force-plate vertical force) to the right Y-axis.
  3. Use **Vertical Axis - Zoom** and drag the curve vertically with the mouse to align phase timing and peak events.

![Time Coordinate View](./image/image-3.png)
![Time Coordinate View](./image/image-4.png)
![Time Coordinate View](./image/image-5.png)
![Time Coordinate View](./image/image-6.png)
![Time Coordinate View](./image/image-7.png)


#### B. Spatial Coordinate View (Spatial Visualization)
Renders 2D planar projections (`X-Y`, `X-Z`, `Y-Z`) and 3D trajectories (`X-Y-Z`).

**Steps:**
1. Switch to the **Spatial Coordinate View** tab.
2. Select the target **Marker**, choose the coordinate projection (`X-Y`, `X-Z`, `Y-Z`, or `X-Y-Z`), and set **Start Frame** and **End Frame**.
3. Click **Show Curve** to render the trajectory.
4. Check **Hold On** to overlay multiple markers (e.g., `LANK`, `LPSI`, `LFHD`) or movement phases.
5. Use **Axis Equal** to preserve true spatial proportions, along with mouse drag/scroll for pan and zoom.

![Spatial Coordinate View](./image/image-8.png)
![Spatial Coordinate View](./image/image-9.png)
![Spatial Coordinate View](./image/image-10.png)

---

### 3. Custom Calculation & Data Browsing

#### A. Data Calculation - Compute
Computes user-defined secondary variables (such as velocity or acceleration) frame by frame and exports an updated `.xlsx` file.

**Example — Calculating Instantaneous Acceleration (from Frame 3 onward):**
1. Open the target `.xlsx` file in **Data Calculation - Compute** (e.g., from `sample_data/t01.xlsx`).
2. Under **Add Data Item**, enter a new variable name (e.g., `L3_acceleration`) and specify component names and units (e.g., `X`, `Y`, `Z` in `mm/s^2` or `m/s^2`), then click **Add**.
3. Under **Variable Name for Frame r**, select the marker and sub-item and click **Generate Variable Name** to obtain cell references (such as `app.RAW3{5+r,126}` for `X`, `app.RAW3{5+r,127}` for `Y`, and `app.RAW3{5+r,128}` for `Z`).
4. Enter the custom formula for each component, set the frame range (e.g., starting from frame `3` for second-order finite-difference acceleration), and click **Calculate**.
5. Click **Save File** to export the processed `.xlsx` workbook.

#### B. Data Calculation - Browse
- Click **Browse Data** (or open the **Data Calculation - Browse** tab) to inspect raw and newly calculated columns in a spreadsheet-style table for real-time verification.

![Custom Calculation and Data Browsing](./image/image-11.png)
![Custom Calculation and Data Browsing](./image/image-12.png)

---

## Citation & Related Publications

If you use **BioViz** in your research, please cite this repository and Zenodo archive (`https://doi.org/10.5281/zenodo.19094116`). BioViz has supported biomechanical analyses in published studies including:

- Zhou Q, Liu YF, Kang JG, Wang XP, Zhang K, Shan GB. *Biomechanical Analysis of Cycle-Tempo Effects on Motor Control Among Jump Rope Elites.* Bioengineering. 2025;12(2):162.
- Kang JG, Liu YF, Hao M, Shan GB. *Case report: Asymmetric and hierarchical control in world-record rope skipping—biomechanical insights into extreme speed performance.* Frontiers in Psychology. 2025;16:1697856.
- Li F, Li S, Zhang X, Shan G. *Biomechanical insights for developing evidence-based training programs: unveiling the kinematic secrets of the overhead forehand smash in badminton through novice-skilled player comparison.* Appl. Sci. 2023;13:12488.
- Shan G, Liu YF, Gorges T, Zhang X, Witte K. *Pilot study on the biomechanical quantification of effective offensive range and ball speed enhancement of the diving header in soccer: insights for skill advancement and application strategy.* Appl. Sci. 2024;14(2):946.
- Wang XP, Liu YF, Kong JG, Zhou Q, Zhang K, Chai ZM. *Biomechanical analysis of Peking Opera hat-wing technique.* Sci. Rep. 2026;16:29692. https://doi.org/10.1038/s41598-026-59747-6

---

## License

This project is released under the **MIT License**. See the `LICENSE` file for details.
