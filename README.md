# AdaptiGraph-sim

Simulation environments and data collection code extracted from [AdaptiGraph](https://github.com/Boey-li/AdaptiGraph). This repository retains the original FleX / PyBullet / Pymunk environments. It does not include GNN models, training, learned dynamics prediction, online material identification, or real-robot control.

The current physics backends are FleX and Pymunk. MPM has not been integrated.

## Supported environments

| Scene | Physics backend | Interaction |
| --- | --- | --- |
| Rope (`rope`) | FleX | Pushing with an xArm6 cylindrical tool |
| Granular material (`granular`) | FleX | Pushing with an xArm6 flat tool |
| Cloth (`cloth`) | FleX | Grasping and dragging with an xArm6 gripper |
| Boxes (`box`) | Pymunk (independent 2D environment) | Pushing rigid bodies with a circular pusher |

FleX simulates deformable objects and contact. PyBullet loads the robot, solves inverse kinematics, and provides link poses. Robot meshes and poses are then synchronized with FleX.

## Directory structure

```text
.
├── AGENTS.md                # English-language documentation and comment policy
├── LICENSE
├── README.md
├── .gitignore
├── install_pyflex.sh
├── requirements-sim.txt
├── requirements-box.txt
├── PyFleX/                  # Bundled libraries, C++ scenes, and assets
└── src/
    ├── config/data_gen/     # rope / granular / cloth / box.yaml
    └── sim/
        ├── assets/xarm/     # URDF files, robot/tool meshes, and licenses
        ├── sim_env/         # Environments, cameras, scenes, and robot helpers
        ├── data_gen/        # Random interactions and data storage
        └── utils.py
```

`PyFleX` is retained as a complete third-party dependency, except for the stale `bindings/build` cache. Its native examples and documentation are not part of AdaptiGraph's neural-network training modules. Do not remove apparently unused scenes from `bindings/scenes` without checking the registration order: Python selects scenes by fixed numeric IDs, so changing the order changes their meaning.

## Environment setup

The simulation-only reorganization did not install an environment, compile PyFleX, or download models or assets. The commands below are setup instructions for future use; they have not been validated by running the simulator as part of this reorganization.

The upstream PyFleX build workflow targets Linux with an NVIDIA GPU, Docker, NVIDIA Container Toolkit, Conda, and CUDA. Native Windows cannot run this Bash/Linux workflow directly. WSL2/Linux and GPU compatibility must be verified when configuring the actual environment. Python 3.9 was tested upstream. The dependency manifests below are not runtime-validated version locks.

Create and activate a compatible Python environment, then run these commands from the repository root:

```bash
python -m pip install -r requirements-sim.txt
bash install_pyflex.sh
source ~/.bashrc
```

`source ~/.bashrc` loads the `PYFLEXROOT`, `PYTHONPATH`, and `LD_LIBRARY_PATH` entries added by the installer into the current shell. If your shell startup configuration changes the active Conda environment, reactivate the environment intended for this project before running a simulation.

The installation script pulls a Docker image, compiles PyFleX, and modifies the current user's `~/.bashrc`. Run it only when you are ready to install the environment. It locates `PyFleX` relative to the working directory at launch, so run it from the repository root.

For the optional box environment, install its separate dependencies:

```bash
python -m pip install -r requirements-box.txt
```

The box environment does not require PyFleX, but its Pyglet/Pygame window and drawing operations require a working graphics environment. The simulation entry points do not require PyTorch, DGL, GroundingDINO, SAM, the RealSense SDK, or the xArm hardware SDK.

## Running FleX scenes

Launch from `src/` so the original relative paths to robot URDF files and configuration files remain valid:

```bash
cd src
# Run one episode without saving trajectory files.
python -m sim.data_gen.data_gen --config config/data_gen/rope.yaml --debug

# Run one episode and save its trajectories.
python -m sim.data_gen.data_gen --config config/data_gen/rope.yaml --debug --save
```

Use `cloth.yaml` or `granular.yaml` to select another scene. `--debug` runs one episode in a single process; it does not automatically open a window. The configuration setting `headless: False` controls the visible window. Even with `headless: True`, the original data collection pipeline still performs offscreen rendering.

Without `--debug`, collection uses the configured `n_episode` and `n_worker` values. The original script divides work using `n_episode // n_worker`. Start with `n_worker: 1`, and use an episode count divisible by the worker count for batch collection.

## Running the box scene

First set `n_episode` in `src/config/data_gen/box.yaml` to the desired count, such as `1`, then run from `src/`:

```bash
cd src
python -m sim.data_gen.data_gen_box --config config/data_gen/box.yaml
```

The box entry point has no `--debug` or `--save` flags. It runs according to the configuration and saves its output.

## Modifying environments

- `src/config/data_gen/*.yaml`: camera resolution, window visibility, robot degrees of freedom, action and sampling settings, and episode/worker counts.
- `src/sim/sim_env/scenes.py`: geometry and randomized material parameters for rope, granular material, and cloth.
- `src/sim/sim_env/flex_scene.py`: mapping from object types to native FleX scene IDs.
- `src/sim/sim_env/flex_env.py`: work surface, robot, action execution, and environment state.
- `src/sim/sim_env/cameras.py`: virtual cameras and their intrinsic/extrinsic parameters.
- `src/sim/assets/xarm/`: robot and tool URDF files and meshes.

The original environments use scaled coordinates; for example, the robot is loaded with `globalScaling=10.0`. When changing dimensions or integrating MPM, explicitly reconcile length, time, mass, and camera depth units.

## Output data

The default output directory is `sim_data/` under the repository root. It is controlled by `dataset.folder` in the configuration, whose path is resolved relative to `src/`.

FleX scenes produce:

```text
sim_data/<rope|cloth|granular>/
├── cameras/{intrinsic,extrinsic}.npy
└── <episode>/
    ├── property_params.pkl
    ├── 00.h5
    └── ...
```

The HDF5 output contains `info`, `action`, `positions`, `eef_states`, `observations/color`, and `observations/depth`. `00.h5` stores the initial state; subsequent files store interaction trajectories. The box pipeline separately saves images and `box_states.npy`, `eef_states.npy`, and `box_com.npy`.

The original data does not contain MPM stresses, deformation gradients, or plastic internal state. If these supervision fields are needed, generate them in the corresponding physics backend and extend the storage format.

## Sources and licenses

Upstream paper: Kaifeng Zhang, Baoyu Li, Kris Hauser, Yunzhu Li, **AdaptiGraph: Material-Adaptive Graph-Based Neural Dynamics for Robotic Manipulation**, RSS 2024.

- [Upstream code](https://github.com/Boey-li/AdaptiGraph)
- [Project and paper](https://robopil.github.io/adaptigraph/)

Retain the root `LICENSE`, the xArm asset license, and the copyright and license notices bundled with PyFleX/NVIDIA and other third-party code and libraries. Third-party components remain subject to their own terms; the root license does not override them.
