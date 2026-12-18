Activity 2 reproduction instructions
Run SCE520_Activity2.ipynb on Google Colab in order.
The notebook installs the specified TEP simulator. The manual mode is used with the adapted explicit controller.
control_loops.csv lists the Ricker-inspired loop pairings. data/ contains simulation trajectories, valve commands and status.
control_performance.csv contains MAE, IAE, maximum deviation and final error. valve_limits.csv contains command constraints.
The implementation differs from Ricker's original tuning, feedforward lookup and overrides; see notebook discussion.
