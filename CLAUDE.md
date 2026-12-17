# CLAUDE.md

## What this is

Coxgraph (IROS 2021): multi-robot collaborative, globally consistent, online dense reconstruction.
Adapted from Voxgraph to several robots. Each robot (client) builds voxblox TSDF submaps from a
dense point cloud and a VIO pose. It sends the submaps to the server as compact *mesh packs*
(mesh plus trajectory), and the server recovers them to TSDF. Inter-robot loop closures from a
pose-graph back end ("map fusion" messages) are checked against the dense submaps. A pose graph
over submaps and client frames is then optimized, and the result is a globally consistent mesh.

ROS 1 Melodic (Ubuntu 18.04), C++14, catkin_simple.

## Packages in this repo

- `coxgraph/`: the main package.
  - `coxgraph_client_node`: per-robot client. It wraps a voxgraph mapper, keeps the submaps and
    serves them on request (`src/client/`).
  - `coxgraph_server_node`: the server (`src/server/`). It has a `ClientHandler` per robot,
    a `GlobalTfController` that holds the client-to-mission frames, a `SubmapCollection`, a
    `PoseGraphInterface` and `ServerVisualizer` (Open3D 0.10 plus a voxblox mesh). It provides
    these services: `get_final_global_mesh` (file_path; writes `global_mesh_*.ply` and
    trajectories), `get_pose_history` and `need_to_fuse`.
  - `tsdf_recover_node`: rebuilds a TSDF submap from a mesh pack (`include/coxgraph/map_comm/`).
  - `launch/euroc/run_experiment_euroc.launch`: the EuRoC Machine Hall experiment. It starts
    3 VINS agents, 3 clients, pose_graph_backend (2 agents) and the server.
  - `config/`: server, client, TSDF and EuRoC/VINS configs.
- `coxgraph_mod/`: `vio_interface` library, for plugging another SLAM front end into Coxgraph.
- `coxgraph_msgs/`: messages (MapFusion, MeshWithTrajectory, ...) and services.
- `coxgraph_ssh.rosinstall`: about 30 dependencies. The forks by LXYYY are voxgraph, voxblox,
  cblox, vins_client_server, pose_graph_backend and aslam_cv2. The rest are ethz-asl catkin
  wrappers.

## Build (native)

See README: Ubuntu 18 + ROS Melodic + OpenCV 3 + Open3D 0.10. Then run `wstool merge
coxgraph_ssh.rosinstall`, and
`catkin build coxgraph vins_client_server pose_graph_backend image_undistort`.

## Docker (replication)

- `Dockerfile`: `ros:melodic-perception-bionic`. It builds Open3D v0.10.0 from source (C++,
  no GUI). It clones the dependencies from `docker/coxgraph.rosinstall`, an HTTPS copy of the
  upstream file with every repo pinned to a commit. Then it runs `catkin build` with 3 jobs.
- `docker/run_demo.sh` (the default CMD) runs `run_experiment_euroc.launch` headless with
  MH_01_easy and MH_02_easy at 0.3x. When the bags have finished, it calls
  `get_final_global_mesh`. `docker/summarize.py` then counts the map-fusion messages and the
  mesh vertices, and prints `[demo] RESULT: PASS|FAIL`.
- `docker/coxgraph.rosinstall` leaves out `pcl_catkin`, which would build PCL 1.9.1 and forked
  geometry2/perception_pcl from source. The system PCL 1.8 / `ros-melodic-pcl-ros` is used
  instead. `docker/patch_deps.sh` removes the `xfeatures2d` requirement from opencv3_catkin
  and leaves out aslam_cv2's SURF+FREAK pipeline. Ubuntu's opencv_contrib has no non-free
  xfeatures2d.
- `docker/eval_ate.py <out> <data>` (host python3 + numpy) compares `opt_c0/1.txt` with the
  EuRoC ground truth. It reports the ATE for each client and a joint ATE that uses one rigid
  transform for both clients, which checks the map fusion.
- `docker/xterm` replaces xterm: the upstream launch files use `launch-prefix="xterm -e"` for
  the server and the back end. Xvfb is started for the Open3D visualizer.
- `docker/fetch_euroc.sh <data>` downloads the EuRoC bags. It uses `remote_zip.py` (HTTP range
  extraction from the ETH Research Collection) and `asl_to_bag.py`.

```
docker build --progress=plain -t osrr/zju3dv__coxgraph:demo .
docker/fetch_euroc.sh <data>
docker run --rm --cpus=3 -v <data>:/data:ro osrr/zju3dv__coxgraph:demo
```
