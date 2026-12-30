# Humanoid Mobility — RL-Ready URDF & MuJoCo Package

Exported and organized from SOLIDWORKS (`ROBOT FIRA MOBILITY for STEP.SLDASM` → `Organized_URDF/humanoid_mobility.SLDASM`).

![Humanoid Mobility URDF Preview](humanoid_mobility_urdf_preview.png)

## Package Layout

```text
humanoid_mobility_urdf/
├── humanoid_mobility.urdf                     # Standalone RL-ready URDF (relative meshes, MuJoCo compiler tag, calibrated inertias, flat box soles)
├── humanoid_mobility_urdf_preview.png         # Isometric / orthographic CAD preview
├── humanoid_mobility_fk_articulation_check.png # Zero-pose & articulated stride FK verification
├── mjcf/
│   ├── humanoid_mobility.xml                  # Native MuJoCo MJCF model (freejoint, 15 PD actuators, IMU/foot sensors, home & stand keyframes)
│   └── scene.xml                              # Ready-to-simulate MuJoCo scene with ground plane & lighting
└── meshes/
    ├── visual/                                # 17 binary STLs in meters (*_visual.stl, decimated to ≤100k faces for MuJoCo compatibility)
    └── collision/                             # 17 pure-3D Quickhull convex STLs in meters (*_collision.stl)
```

## Coordinate Convention & Standing Pose

- **Convention**: ROS REP-103 / MuJoCo Z-up (`+X` Forward, `+Y` Left, `+Z` Up).
- **Root Link**: `torso_link` (origin at `BASE ELEK` chassis deck, centered on sagittal plane `Y = 0` and hip-yaw axis `X = 0`).
- **Standing Base Height (`q = 0`)**: `z = 0.364676 m` (both flat soles rest cleanly on `z = 0.000000 m`).
- **Whole-Robot Calibrated CoM (`q = 0`, soles at `z = 0`)**: `(-11.98, +1.15, +282.43) mm` — within `0.02 mm` of the foot support polygon center (`X ∈ [-67.04, +43.12] mm`).

![FK Articulation Check](humanoid_mobility_fk_articulation_check.png)

## Actuated Kinematics (15 DOFs + 1 Fixed Head Tilt)

| # | Joint Name | Parent → Child | Type | Axis | Limits (rad) | Effort (N·m) | Velocity (rad/s) | Actuator |
|---:|---|---|---|---|---|---:|---:|---|
| 1 | `left_hip_yaw_joint` | `torso_link` → `left_hip_yaw_link` | revolute | `[0, 0, 1]` | `[-0.7854, +0.7854]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 2 | `left_hip_roll_joint` | `left_hip_yaw_link` → `left_hip_roll_link` | revolute | `[1, 0, 0]` | `[-0.1200, +0.5236]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 3 | `left_hip_pitch_joint` | `left_hip_roll_link` → `left_thigh_link` | revolute | `[0, 1, 0]` | `[-1.5708, +0.6700]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 4 | `left_knee_pitch_joint` | `left_thigh_link` → `left_shank_link` | revolute | `[0, 1, 0]` | `[-0.0500, +2.0944]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 5 | `left_ankle_pitch_joint` | `left_shank_link` → `left_ankle_pitch_link` | revolute | `[0, 1, 0]` | `[-1.0472, +0.7000]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 6 | `left_ankle_roll_joint` | `left_ankle_pitch_link` → `left_foot_link` | revolute | `[1, 0, 0]` | `[-0.6109, +0.6109]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 7 | `right_hip_yaw_joint` | `torso_link` → `right_hip_yaw_link` | revolute | `[0, 0, 1]` | `[-0.7854, +0.7854]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 8 | `right_hip_roll_joint` | `right_hip_yaw_link` → `right_hip_roll_link` | revolute | `[1, 0, 0]` | `[-0.5236, +0.1200]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 9 | `right_hip_pitch_joint` | `right_hip_roll_link` → `right_thigh_link` | revolute | `[0, 1, 0]` | `[-1.5708, +0.6700]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 10 | `right_knee_pitch_joint` | `right_thigh_link` → `right_shank_link` | revolute | `[0, 1, 0]` | `[-0.0500, +2.0944]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 11 | `right_ankle_pitch_joint` | `right_shank_link` → `right_ankle_pitch_link` | revolute | `[0, 1, 0]` | `[-1.0472, +0.7000]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 12 | `right_ankle_roll_joint` | `right_ankle_pitch_link` → `right_foot_link` | revolute | `[1, 0, 0]` | `[-0.6109, +0.6109]` | 10.0 | 4.50 | Dynamixel XH540-W270 |
| 13 | `left_shoulder_pitch_joint` | `torso_link` → `left_arm_link` | revolute | `[0, 1, 0]` | `[-2.6180, +2.6180]` | 6.0 | 6.60 | Dynamixel MX-64AT |
| 14 | `right_shoulder_pitch_joint` | `torso_link` → `right_arm_link` | revolute | `[0, 1, 0]` | `[-2.6180, +2.6180]` | 6.0 | 6.60 | Dynamixel MX-64AT |
| 15 | `head_pan_joint` | `torso_link` → `head_pan_link` | revolute | `[0, 0, 1]` | `[-1.5708, +1.5708]` | 2.5 | 5.76 | Dynamixel MX-28AT |
| — | `head_tilt_joint` | `head_pan_link` → `head_tilt_link` | fixed | `[0, 1, 0]` | locked | — | — | Manual M4 wingnut hinge |

## Mass & Inertia Calibration Audit

Original source assembly parts were left completely untouched. Analytical Steiner (Parallel Axis Theorem) calibration was applied to correct:
1. **5 duplicate right-leg `Free Horn XH-540` instances** removed during assembly organization.
2. **All 12 Dynamixel XH540-W270 servos** calibrated to `165.0 g` at their true geometric CoM & scaled SPD inertia (fixing both the missing `165 g` overrides on the 5 mirrored right-leg `MirrorXH-540*.SLDASM` servos and the off-center `(0,0,0)` CoM overrides on the 7 non-mirrored `XH-540.SLDASM` servos).
3. **2 shoulder pitch servos (`ID 2` / MX-64AT)** calibrated from default-density `70.5 g` to datasheet `126.0 g`.
4. **Uncalibrated aluminum brackets** (`Thigh Upper Bracket` ×2, `TILT` ×2, `BASE KAMERA` ×1) scaled from default `1000 kg/m³` to `6061 Alloy` (`2700 kg/m³`).

- **Total Calibrated Mass**: `5.1129 kg` (raw deduplicated CAD: `4.5715 kg`).
- **Left/Right Symmetry Verified**: `< 0.000001 kg` mass error, `0.0006 mm` CoM error, `6.8e-9 kg·m²` inertia tensor error across all mirrored leg/arm link pairs.
- **Inertia Validity**: All 17 links strictly positive-definite (SPD) and satisfy the principal-axis triangle inequality ($I_1 + I_2 > I_3$).

## Foot Collision Geometry for RL

Both `left_foot_link` and `right_foot_link` use exact flat-bottomed rectangular sole boxes (`size="0.110154 0.080000 0.006000"`, `origin="-0.016780 ±0.007750 -0.031000"`, bottom face at `z = -0.034000 m`) for jitter-free flat contact in MuJoCo / MJX. Convex hull meshes (`left_foot_link_collision.stl`, `right_foot_link_collision.stl`) are also kept in `meshes/collision/` if needed.

## Quick Start (MuJoCo / MJX / PyBullet)

### 1. Clone the Repository

```bash
git clone https://github.com/IBNURASYDIN/humanoid_mobility_urdf.git
cd humanoid_mobility_urdf
```

### 2. Simulate in MuJoCo

```bash
pip install mujoco
```

```python
import time
import mujoco
import mujoco.viewer

# Option 1: Load the ready-to-simulate MJCF scene (includes floor, actuators, IMU, keyframes)
model = mujoco.MjModel.from_xml_path("mjcf/scene.xml")
data = mujoco.MjData(model)
mujoco.mj_resetDataKeyframe(model, data, model.key("stand").id)

with mujoco.viewer.launch_passive(model, data) as viewer:
    while viewer.is_running():
        step_start = time.time()
        mujoco.mj_step(model, data)
        viewer.sync()
        dt = model.opt.timestep - (time.time() - step_start)
        if dt > 0:
            time.sleep(dt)

# Option 2: Load the standalone URDF directly
# urdf_model = mujoco.MjModel.from_xml_path("humanoid_mobility.urdf")
```

Or launch directly with the MuJoCo interactive viewer CLI:

```bash
python -m mujoco.viewer --mjcf=mjcf/scene.xml
```

### 3. Simulate in PyBullet

```python
import pybullet as p
import pybullet_data

p.connect(p.GUI)
p.setAdditionalSearchPath(pybullet_data.getDataPath())
p.setGravity(0, 0, -9.81)
p.loadURDF("plane.urdf")
robot = p.loadURDF("humanoid_mobility.urdf", basePosition=[0, 0, 0.365])
```
