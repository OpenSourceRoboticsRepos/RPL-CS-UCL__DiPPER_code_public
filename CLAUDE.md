# CLAUDE.md

DiPPeR (ICRA 2024, arXiv 2310.07842): a 2D path planner that denoises a whole path with a diffusion model
conditioned on a 100x100 maze image, the start and the goal.

## Layout
- `diffusion_policy_2D_planner_training_example_FiLM_goal_condition.ipynb`: dataset, network, training, inference.
- `ROS/diffusion_2d_planner`: ROS 1 global planner plugin (C++) and Python service; `src/diffusion/model.py` holds the
  `diffusion_planner` class, which works without ROS.
- `ROS/2D_Trajectory_data_generator`: ROS 1 maze generator (Kruskal) and trajectory generator (move_base GlobalPlanner).
- Weights (335 MB) and an example dataset (3.6 GB zip) are on Hugging Face, see `README.md`.

## Conventions
- 0.1 m per pixel, origin (-5, -5) m. Dataset images: 0 free, 100 wall, row 0 at y = -5 m.
- Dataset waypoints are 0.05 m apart; `path_steps` must be a multiple of 4 (two downsampling levels).
- `plan()` asks for 1000 denoising steps, but the schedule has 100 and diffusers 0.11.1 caps it at 100. Newer versions refuse.

## Docker (added by the replication)
- `Dockerfile`: Python 3.9, PyTorch 1.12.1+cu116, no ROS. Usage in its header.
- `docker/fetch_weights.sh`: download and check the released model.
- `docker/run_demo.sh`: plan on new mazes (`MAPS`, `PAIRS`, `REPEATS`, `MODE`, `SEED`), then check the paths.
- `docker/mazes.py`: mazes from the authors' generator (ROS imports stubbed), start/goal sampling, reference path length.
- `docker/plan_mazes.py`: calls the authors' `plan()` and saves the paths.
- `docker/check_paths.py`: collision check from the saved paths.
  Prints two criteria; the exit code uses the second one (75 % free, not reached) only with `STRICT=1`.
- `docker/test_variants.py`: other input scales, schedules and numbers of waypoints.
- `docker/test_server_map.py`: what the ROS server passes to the network, tested on the CPU without ROS.
