# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

One C++17 code base for two papers: **OKVIS2-X** (T-RO 2025, visual-inertial SLAM with optional depth, LiDAR and GNSS, plus dense occupancy submaps) and **FindAnything** (ICRA 2026, arXiv 2504.08603, open-vocabulary object-centric mapping on top of it). Plain CMake project; the ROS 2 wrapper is optional.

## Build

```bash
# supereight2 has an SSH URL in .gitmodules; without a GitHub key use HTTPS
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init --recursive
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_ROS2=OFF -DHAVE_LIBREALSENSE=OFF ..   # USE_NN and USE_COLIDMAP default to ON
make -j2
```

- `USE_NN=ON` needs LibTorch (`Torch_DIR`) and downloads about 1.4 GB of networks into `<source>/build/` **at configure time**. The downloads have time limits of 60 to 500 s; files already there with the right hash are kept. Each configure renames `esam-model-original.pt` to `esam-model.pt` and `stereo-indoor-sigma.pt` to `depth-model.pt`, so a second configure downloads those two again.
- The build folder must be `<source>/build`: the apps load `small_voc.yml.gz` and the `.pt` files from the folder of the executable.
- `USE_COLIDMAP=ON` (colour and segment ids in the map) is required for FindAnything.
- Tests: `-DBUILD_TESTS=ON` (googletest submodule).

## Run

`build/okvis2x_app_language_synchronous <okvis2.yaml> <se2.yaml> <dataset>/ <output dir>` is FindAnything on a recorded sequence (`config/replica`). It needs CUDA (`torch::kCUDA` is hard-coded in `VisionLanguageProcessor.cpp`) and a display (`cv::imshow`; use Xvfb when headless). Other apps: `okvis2x_app_synchronous` (depth or LiDAR), `okvis2x_app_snetwork_synchronous`, `okvis2x_app_depthfusion_synchronous`, `okvis_app_synchronous` (no mapping).

Output: `okvis2-slam*_trajectory.csv`, `mesh_kf*.ply` (one mesh per submap, vertices carry the segment id), `objectMap*.csv` (per segment: size, box, 768-value CLIP feature).

## Architecture

- `okvis_frontend` / `okvis_ceres` / `okvis_multisensor_processing`: `ThreadedSlam` is the estimator; `XDatasetReader` feeds images, depth and RGB from an EuRoC-like folder (`cam<i>`, `depth0`, `rgb<i>`, where `i` is the index of the RGB camera in the config).
- `okvis_deep_learning/VisionLanguageProcessor`: runs eSAM (mask proposals) and Mask-CLIP (dense features) per frame, filters the masks with NMS, and passes both on.
- `SubmappingInterface` integrates depth and segment ids into supereight2 submaps; `okvis_mapping/ObjectMapping` renders the known segments into the current view, matches or splits the eSAM masks against them, and keeps a pixel-weighted mean feature per segment (Eq. 1 and 2 of the paper).
- `eval/findanything/replica_eval_sem.py`: labels each segment with the closest class text embedding (`text_queries.zip`) and compares with the ConceptGraphs ground truth clouds. `mrecall` is the paper's mAcc, `fmiou` its f-mIoU; `all` pools the eight scenes.

## Docker (replication)

- `Dockerfile`: app, networks and evaluation (CUDA 12.6, LibTorch 2.7.1 from the pip wheel). `docker/Dockerfile.data`: Habitat-Sim image that makes the stereo Replica sequences on the CPU.
- `docker/fetch_replica.py`, `docker/fetch_groundtruth.py`: public inputs. `docker/make_groundtruth.py`: stand-in clouds from the Semantic-NeRF renderings, used when Google Drive refuses the authors' archive. `docker/make_stereo.py`: stand-in for `tools/replica-imap-stereo.py` (see its docstring). `docker/run_demo.py`: runs the scenes, evaluates, prints `[demo] RESULT: PASS|FAIL`.
- Usage is in the header of `Dockerfile`.

`docker/per_class.py` repeats the evaluation on the CPU for each class (`ALIGN_FRAME=0` for upstream versions of 23 December 2026 or later).
