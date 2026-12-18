# SCE 520 – Tennessee Eastman Process project
Activities 1 and 2 (Term 261)

## Contents
- SCE520_Activity1.ipynb: normal-data-only dynamic PCA detector, training/calibration/independent testing.
- SCE520_Activity2.ipynb: explicit Ricker-inspired PI/ratio/cascade controller and six scenarios.
- SCE520_Activity1_results/: actual Colab outputs, raw runs, alarm scores, model summary, fault metrics, figures, settings and environment.
- SCE520_Activity2_results/: actual Colab outputs, raw runs, controller pairings, performance and valve limits, figures and environment.

## Reproduce
1. Open each notebook in Google Colab and connect to a CPU runtime. For exact simulator revision used in the submitted runs, replace the first installation cell with:
   `!pip -q install "git+https://github.com/jkitchin/tennessee-eastman-profbraatz.git@9a6c8e5fcef4a2850778704e7793c87b0a187005"`
2. Run cells from top to bottom. Activity 1 data generation takes approximately 10 minutes; Activity 2 main scenarios approximately 3–4 minutes (runtime dependent). Ensure quick test/pilot passes.
3. Download each result ZIP from the final cells. The exported pip_freeze.txt records the original installed environment; Python 3.13.18 was used for the Activity 1 quick test. Seeds, time steps and experiments are in the notebooks and settings/status files.
4. Compare regenerated metrics with the included exports. Small numerical differences may occur on other software versions/platforms. No manual alteration was made to the original Colab result CSVs; two compact report plots were derived from Activity 2 data.

## Main findings
- Activity 1: 26/26 simulations completed, 18/20 fault scenarios detected at least once, mean FDR 55.98%, observed FAR 0/229 normal/pre-fault samples. IDV 03 and 15 missed.
- Activity 2: 6/6 scenarios completed without shutdown; IDV 01 pressure reached 2990.36 kPa and purge saturated, so pressure regulation was inadequate despite override action.
- This is an adapted reproduction, not a claim of identical Ricker tuning or economic optimality. Activity 3 is not part of this repository.

## References
- Downs and Vogel (1993): https://doi.org/10.1016/0098-1354(93)80018-I
- Russell, Chiang and Braatz (2000): https://doi.org/10.1016/S0169-7439(00)00058-7
- Ricker (1996): https://doi.org/10.1016/0959-1524(96)00031-5
- Simulator: https://github.com/jkitchin/tennessee-eastman-profbraatz

