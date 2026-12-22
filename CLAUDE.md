# CLAUDE.md

Guidance for working in this repository.

## What this is

Python API and Open3D viewer for RH20T (ICRA 2024, "RH20T: A Comprehensive Robotic Dataset for Learning
Diverse Skills in One-Shot"): seven robot configurations (Flexiv, UR5, Franka, KUKA) recorded with 8-10
calibrated RGB-D cameras, joint angles, TCP pose, force/torque, audio and, in Cfg 7, fingertip tactile data.
There is no build step and no test suite. The paper's ACT policies are not in this repository.

## Layout

- `configs/configs.json`: one entry per configuration (record fields, force sensor offset, gravity, tool-camera matrix, axis alignment).
- `rh20t_api/configurations.py`: loads it; per-robot TCP and gripper converters; `update_offset` tares the force sensor.
- `rh20t_api/extract.py`: MP4 video to JPG (color) and 16-bit PNG (depth; the video holds the low and the high byte one above the other).
- `rh20t_api/scene.py`: `RH20TScene`, lazy loader with interpolated getters. `rh20t_api/online.py`: `RH20TOnline`, raw robot data to camera frame.
- `visualize.py`, `utils/`: point clouds per frame (`--preprocess`), then playback with robot model, force arrows, trajectory.

## Run without Docker

`pip install -r requirements.txt`, then `python visualize.py --scene_folder S --cache_folder C --preprocess`, then the same
without `--preprocess`. Both need an X server, because `pynput` connects to it at import.

## Docker (CPU only)

    docker build -t rh20t_api:demo .
    mkdir -p data out && chmod 777 data out
    docker run --rm -v "$PWD/data:/data" rh20t_api:demo docker/demo/fetch_data.sh
    docker run --rm -v "$PWD/data:/data:ro" -v "$PWD/out:/out" rh20t_api:demo

- `docker/demo/fetch_sample.py`: reads only the first MB of the official archives; no account. Leaves out human demonstrations and calibration photographs.
- `check_data.py`: loader, Table III rates, frame conversion against the released files, forward kinematics.
- `check_cloud.py`: extracts a 640x360 scene, runs `visualize.py --preprocess`, compares the cameras.
- `check_view.py`, `view_scene.py`: play the scene as published, then with two repairs in memory.
- `summarize.py`: verdict per criterion and `[demo] RESULT`.

## Known faults

- One `RH20TScene` cannot serve both pose/force and joint/gripper getters: they share `_base_aligned_timestamps`, so the second family fails with `TypeError` (issue 17). `visualize.py` stops at its first frame for this reason.
- `get_trans_mat` in `visualize.py` divides by the z component of a displacement: the viewer stops when the gripper stands still or moves horizontally.
- `RH20TOnline` loads `calib/*/tcp.npy` without the robot's converter: wrong for Franka (rotation vector read as Euler angles) and KUKA (millimetres).
- KUKA angles A and C are exchanged (issue 33, pull request 34), also in the released files.
- `convert_scene` stops at a camera folder without `color.mp4`; `convert_rh20t` hides that error.
- The 320x180 release has another layout: `cam_*/color/{color.mp4,timestamps.npy}`, plain-array time stamps, separate archives. `docker/demo/common.py` rearranges it.
