# AdaptiGraph-sim

从 [AdaptiGraph](https://github.com/Boey-li/AdaptiGraph) 提取的仿真环境与数据采集代码。保留原有 FleX / PyBullet / Pymunk 环境，不包含 GNN 模型、训练、模型预测、在线物性识别或真实机器人控制。

当前后端仍是 FleX / Pymunk，尚未接入 MPM。

## 支持的环境

| 场景 | 物理后端 | 交互方式 |
| --- | --- | --- |
| 绳索 `rope` | FleX | xArm6 圆柱推杆推动 |
| 颗粒 `granular` | FleX | xArm6 平推板推动 |
| 布料 `cloth` | FleX | xArm6 夹爪抓取、拖动 |
| 箱子 `box` | Pymunk（独立二维分支） | 圆形推杆推动刚体 |

FleX 负责柔性物体与接触仿真；PyBullet 负责加载机器人、求解逆运动学及提供连杆位姿，机器人网格和位姿再同步到 FleX。

## 目录

```text
.
├── LICENSE
├── README.md
├── .gitignore
├── install_pyflex.sh
├── requirements-sim.txt
├── requirements-box.txt
├── PyFleX/                  # 保留原有底层库、C++ 场景和资产
└── src/
    ├── config/data_gen/     # rope / granular / cloth / box.yaml
    └── sim/
        ├── assets/xarm/     # URDF、机器人和工具网格、许可证
        ├── sim_env/         # 环境、相机、场景参数、机器人辅助代码
        ├── data_gen/        # 随机交互与数据保存
        └── utils.py
```

`PyFleX` 作为第三方依赖整体保留（旧 `bindings/build` 缓存除外）。其中的原生示例和文档不属于 AdaptiGraph 神经网络训练模块。不要直接删除 `bindings/scenes` 中暂时不用的场景：Python 使用固定场景编号，修改注册顺序会改变编号含义。

## 环境准备（后续手动执行）

本次整理没有安装环境、编译 PyFleX、下载模型或下载资产。下列命令是后续准备环境时的说明，不代表已运行验证。

原项目的 PyFleX 构建流程面向 Linux、NVIDIA GPU、Docker、NVIDIA Container Toolkit、Conda 和 CUDA。Windows 原生环境不能直接运行该 Bash/Linux 构建流程；WSL2/Linux 及显卡兼容性应在实际配置环境时验证。Python 3.9 是原作者测试版本，下面的依赖清单不是经过本次运行验证的版本锁文件。

创建并激活兼容的 Python 环境后，在仓库根目录执行：

```bash
python -m pip install -r requirements-sim.txt
bash install_pyflex.sh
source ~/.bashrc
```

`source ~/.bashrc` 让当前终端加载安装脚本追加的 `PYFLEXROOT`、`PYTHONPATH` 和 `LD_LIBRARY_PATH`；如启动配置切换了 Conda 环境，请重新激活用于本项目的环境，再运行仿真。

安装脚本会拉取 Docker 镜像、编译 PyFleX，并修改当前用户的 `~/.bashrc`。请仅在决定安装环境时运行。它使用启动时的仓库根目录定位 `PyFleX`，因此不要从其他目录启动。

需要箱子环境时，另行安装：

```bash
python -m pip install -r requirements-box.txt
```

箱子环境不需要 PyFleX，但使用 Pyglet/Pygame 的窗口与绘图功能，需要可用的图形环境。纯仿真入口不需要 PyTorch、DGL、GroundingDINO、SAM、RealSense SDK 或 xArm 真机 SDK。

## 运行 FleX 场景

必须从 `src/` 启动，以保持原有机器人 URDF 和配置的相对路径可用：

```bash
cd src
# 单个 episode，不保存轨迹文件
python -m sim.data_gen.data_gen --config config/data_gen/rope.yaml --debug

# 单个 episode，并保存轨迹
python -m sim.data_gen.data_gen --config config/data_gen/rope.yaml --debug --save
```

将配置替换为 `cloth.yaml` 或 `granular.yaml` 可切换场景。`--debug` 表示单进程执行一个 episode，并不自动打开窗口。可视窗口由配置中的 `headless: False` 控制；即使 `headless: True`，原采集流程仍会进行离屏渲染。

去掉 `--debug` 后按 `n_episode`、`n_worker` 批量采集。原脚本按 `n_episode // n_worker` 分组，建议设置 `n_worker: 1` 开始，批量采集时让 episode 数可被 worker 数整除。

## 运行箱子场景

先将 `src/config/data_gen/box.yaml` 中的 `n_episode` 改为所需数量（例如 `1`），再执行：

```bash
cd src
python -m sim.data_gen.data_gen_box --config config/data_gen/box.yaml
```

箱子入口没有 `--debug` / `--save` 开关，会按配置运行并保存输出。

## 修改环境

- `src/config/data_gen/*.yaml`：相机分辨率、是否显示窗口、机器人自由度、动作与采样配置、episode 和 worker 数。
- `src/sim/sim_env/scenes.py`：绳索、颗粒、布料的几何和材料随机化参数。
- `src/sim/sim_env/flex_scene.py`：物体类型到 FleX 原生场景编号的映射。
- `src/sim/sim_env/flex_env.py`：工作台、机器人、动作执行和环境状态。
- `src/sim/sim_env/cameras.py`：虚拟相机及内外参。
- `src/sim/assets/xarm/`：机器人与工具的 URDF 和网格。

原环境使用缩放坐标；例如机器人加载时使用 `globalScaling=10.0`。后续修改尺寸或接入 MPM 时，需要显式统一长度、时间、质量及相机深度单位。

## 输出数据

默认输出目录为仓库根目录下的 `sim_data/`，由配置中的 `dataset.folder` 控制（相对于 `src/`）。

FleX 场景输出：

```text
sim_data/<rope|cloth|granular>/
├── cameras/{intrinsic,extrinsic}.npy
└── <episode>/
    ├── property_params.pkl
    ├── 00.h5
    └── ...
```

HDF5 包含 `info`、`action`、`positions`、`eef_states`、`observations/color` 和 `observations/depth`。`00.h5` 对应初始状态，其后文件对应交互轨迹。箱子分支单独保存图像和 `box_states.npy`、`eef_states.npy`、`box_com.npy`。

原数据不包含 MPM 应力、变形梯度或塑性内部状态；未来需要这些监督字段时，应在相应物理后端生成并扩展保存格式。

## 来源与许可证

上游论文：Kaifeng Zhang, Baoyu Li, Kris Hauser, Yunzhu Li, **AdaptiGraph: Material-Adaptive Graph-Based Neural Dynamics for Robotic Manipulation**, RSS 2024。

- [上游代码](https://github.com/Boey-li/AdaptiGraph)
- [项目与论文](https://robopil.github.io/adaptigraph/)

保留根目录 `LICENSE`、xArm 资产许可证，以及 PyFleX/NVIDIA 和其他第三方代码、库中的版权及许可声明。第三方组件遵循各自条款，不能将根目录许可证视作覆盖所有组件。
