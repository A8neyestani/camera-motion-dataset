[README.md](https://github.com/user-attachments/files/36518880/README.md)
# camera-motion-dataset
Experimental datasets for evaluating adaptive camera motion compensation and vision-based structural displacement measurement, including laboratory recordings, experimental metadata, and measurement results under stationary and dynamic conditions.
# Adaptive Camera Motion Compensation and Displacement Validation

**Experimental dataset and results — IEEE I²MTC 2027** 
> [!WARNING]
> It will be available once the preprint is published.

Arman Neyestani · Francesco Picariello · Antonino Iannuzzo · Lino Cusano · Mauro D’Arco

This repository companion contains the recordings and processed experimental data supporting the manuscript *Adaptive Camera Motion Compensation and Displacement Validation for Vision-Based Structural Monitoring*. It is a scoped data release, not the software implementation.

![Experimental setup and tracking regions](Processed_Results/Paper_Results/figures/figure_03_experimental_setup.png)

## Data organization

```text
Raw_Data/
  A_Calibration/
  B_Baseline/
  C_Camera_Motion/
  D_Target_Motion/
  E_Simultaneous_Motion/
Processed_Results/
  Calibration/
  B_Baseline/
  C_Camera_Motion/
  D_Target_Motion/
  E_Simultaneous_Motion/
  Paper_Results/
```

- **Raw_Data:** original 14 MP4 recordings (one calibration, 13 experimental), plus available original shaker command logs, plans and acquisition metadata.
- **Processed_Results:** calibration solution and diagnostics; full frame-wise CSVs, summaries, run configurations, interactive HTML dashboards, figures and nominal reference reconstructions for the 13 experimental recordings. Each recording has Features, Markers and Hybrid outputs.
- **Paper_Results:** the eight actual article figures, numerical tables as reported, and a per-recording/mode availability table calculated from original summaries.

System-generated visualization videos are intentionally excluded to reduce size. The original input videos are retained unmodified.

## Experimental conditions

Camera: SVPRO global-shutter USB camera, saved recordings 1920 × 1080 at approximately 59.7 frames/s. Calibration: 9 × 6 checkerboard inner corners, nominal 23 mm spacing; 18 fitted views; reprojection RMS approximately 0.31 px. The nominal fiducial side length is 66.5 mm. See [camera specifications](Raw_Data/CAMERA_SPECIFICATIONS.md).

A: checkerboard calibration. The thirteen B–E recordings contain 45,691 frames per mode. Commands in the table are nominal peak values, not independently measured amplitudes.

| Recording | Target command | Camera command | Frames | Processed data |
|---|---|---|---:|---|
| [B01](Raw_Data/B_Baseline/B01/) | Stationary | Stationary | 1,850 | [Results](Processed_Results/B_Baseline/B01/) |
| [B02](Raw_Data/B_Baseline/B02/) | Stationary | Stationary | 2,748 | [Results](Processed_Results/B_Baseline/B02/) |
| [C01](Raw_Data/C_Camera_Motion/C01/) | Stationary | 1°, 1 Hz | 2,474 | [Results](Processed_Results/C_Camera_Motion/C01/) |
| [C02](Raw_Data/C_Camera_Motion/C02/) | Stationary | 2°, 1 Hz | 2,860 | [Results](Processed_Results/C_Camera_Motion/C02/) |
| [C03](Raw_Data/C_Camera_Motion/C03/) | Stationary | 1°, 3 Hz | 3,396 | [Results](Processed_Results/C_Camera_Motion/C03/) |
| [D01](Raw_Data/D_Target_Motion/D01/) | 0, 0.5, 1, 2 mm and back | Stationary | 3,659 | [Results](Processed_Results/D_Target_Motion/D01/) |
| [D02](Raw_Data/D_Target_Motion/D02/) | 2 mm, 1 Hz | Stationary | 5,319 | [Results](Processed_Results/D_Target_Motion/D02/) |
| [D02-03MM](Raw_Data/D_Target_Motion/D02-03MM/) | 3 mm, 1 Hz | Stationary | 3,289 | [Results](Processed_Results/D_Target_Motion/D02-03MM/) |
| [D03](Raw_Data/D_Target_Motion/D03/) | 2 mm, 3 Hz | Stationary | 2,328 | [Results](Processed_Results/D_Target_Motion/D03/) |
| [E01](Raw_Data/E_Simultaneous_Motion/E01/) | 0, 0.5, 1, 2 mm and back | 1°, 0.25 Hz | 5,494 | [Results](Processed_Results/E_Simultaneous_Motion/E01/) |
| [E02](Raw_Data/E_Simultaneous_Motion/E02/) | 2 mm, 1 Hz | 1°, 1 Hz | 4,540 | [Results](Processed_Results/E_Simultaneous_Motion/E02/) |
| [E03](Raw_Data/E_Simultaneous_Motion/E03/) | 3 mm, 1 Hz | 1°, 1 Hz | 4,453 | [Results](Processed_Results/E_Simultaneous_Motion/E03/) |
| [E04](Raw_Data/E_Simultaneous_Motion/E04/) | 2 mm, 3 Hz | 1°, 3 Hz | 3,281 | [Results](Processed_Results/E_Simultaneous_Motion/E04/) |

## Key reported findings

![Camera-only suppression](Processed_Results/Paper_Results/figures/figure_04_camera_motion_suppression.png)

- In the three camera-only tests, RMS of the same two target centers decreased by 99.30–99.69% on matched frames after geometric correction.
- Stationary-target reference fitting and independent target consistency checks are distinct; 3,081 Hybrid measurements were withheld (6.7% of 45,691 frames).
- At nominal 2 mm and 1 Hz, approximate Hybrid amplitudes were 2.064 mm with stationary camera and 2.047 mm with moving camera. These are indicative comparisons, not absolute accuracy estimates.

![Structural response](Processed_Results/Paper_Results/figures/figure_06_structural_response.png)

See [article results](Processed_Results/Paper_Results/README.md) for all paper figures and CSV tables and [processed results](Processed_Results/README.md) for original artifact descriptions.

## Using the dataset

1. Inspect the experimental condition and obtain the corresponding original video, command log if available, and acquisition metadata.
2. Use the camera calibration NPZ and verify that the frame size and optical settings match. The calibration report provides the fitting evidence.
3. Use the original run configuration to retrieve the reference and target ROI definitions and settings. The starting undistorted image documents the scene.
4. Use the full monitoring CSV and summary from the required mode. Use only accepted measurements for calculations, retain invalid frames in time-series analyses, and compare modes on matched frames where appropriate.
5. The supplied time-aligned reference CSVs are useful for timestamp alignment and comparisons with nominal commands, but **are not independent ground truth**. No shared trigger or independent measured encoder trajectory is available. See the [synchronization documentation](Processed_Results/REFERENCE_SYNC_README.md).

The reported calibrated approximate millimetre values assume the nominal fiducial dimensions and plane geometry; no independent displacement uncertainty or repeatability validation is supplied.

## Citation and distribution

Please cite the associated I²MTC 2027 manuscript when using this dataset. Final proceedings metadata and DOI should be added when assigned. No license is assigned here without author approval; confirm the distribution license and publication permissions before sharing publicly.

**Large-file note:** original MP4s exceed GitHub's ordinary individual-file limits. Use Git LFS (and check applicable quota) or a research data archive with persistent links. Download the folder structure intact; no output videos need to be recreated for accessing the numeric results. Source paths and original run metadata have been preserved in raw/processed artifacts; review any local machine paths before public release.
