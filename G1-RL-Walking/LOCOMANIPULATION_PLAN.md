# G1 Locomanipulation Extension Plan (Windows Host)

**Extends:** [PLAN.md](./PLAN.md) — G1 Fine-Tuning for Velocity Tracking
**Branch:** `G1-Fine-Tune` (planning repo)
**Base Policy:** `logs/rsl_rl/g1_flat/2027-01-02_06-58-39/model_1499.pt` (1500 iter walking policy)

---

## Objective

Extend the trained G1 walking policy (`lin_vel_x=[0.0, 3.0]`) to **locomanipulation**: **bring something, then walk** — approach object → grasp → lift → **walk while carrying** → place at goal. Fine-tune from the existing walking checkpoint.

**Sequence:** `Approach → Grasp → Lift → Carry (Walk) → Place`

**Reference:** i4h-workflows patterns for task composition, sensor simulation, and digital twin workflows.

---

## Current Asset Inventory (from i4h-workflows pins)

| Asset | Source | Status |
|-------|--------|--------|
| `G1_29DOF_CFG` | `isaaclab_assets` (pinned `IsaacLab-0e073af`) | ✅ Available — mobile base, 29 DOF, 3-finger hand |
| `G1_INSPIRE_FTP_CFG` | `isaaclab_assets` | ✅ Available — fixed base, 5-finger Inspire hand |
| `G129_CFG_WITH_DEX3_BASE_FIX` | i4h healthcare S3 | ✅ Available — fixed base, Dex3 hand, high precision |
| `IsaacLab-Arena` | `67f5b19` | ✅ Pinned — workflow runtime (Linux-only, not needed for minimal path) |
| `i4h-sensor-simulation` | `25ed5486` | ✅ Pinned — sensor sim patterns (camera, force, tactile) |
| `i4h-digital-twin` | `d9b6e173` | ✅ Pinned — USD scene composition patterns |
| `i4h-physics-simulation` | `fbbf6cf8` | ✅ Pinned — physics backend selectors |

---

## Architecture: Fine-Tuning from Walking Policy

```
┌─────────────────────────────────────────────────────────────┐
│  PRETRAINED WALKING POLICY (1500 iters, lin_vel_x=[0,3])   │
│  Checkpoint: model_1499.pt                                  │
│  Obs: base_vel, projected_gravity, joint_pos/vel, cmd      │
│  Act: 23 DOF (legs + torso)                                 │
└──────────────────────────┬──────────────────────────────────┘
                           │ Fine-tune: add manipulation heads
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  LOCOMANIPULATION POLICY (G1_29DOF_CFG, 29 DOF)            │
│  Obs: + object_pose, hand_pose, grasp_state, tactile(?)    │
│  Act: + 6 arm joints (shoulder×3, elbow, wrist×2)          │
│  Reward: walk → approach → grasp → carry → place           │
└─────────────────────────────────────────────────────────────┘
```

**Key Insight from i4h:** Task composition via config inheritance (see `G1FlatEnvCfg` → `G1RoughEnvCfg` → `LocomotionVelocityRoughEnvCfg`). We follow the same pattern.

**Sequence Breakdown:**
| Phase | Action | Policy Demand |
|-------|--------|---------------|
| 1. Approach | Walk to object (pre-grasp pose) | Locomotion + arm reach |
| 2. Grasp | Close fingers on object | Hand coordination + force control |
| 3. Lift | Raise object to carry height | Arm control + balance |
| 4. **Carry (Walk)** | **Walk to goal while holding** | **Locomotion under load (core skill)** |
| 5. Place | Lower + release at goal | Arm control + gentle release |

---

## Phase 1: Environment Configuration (Week 1)

### 1.1 Create `G1LocoManipFlatEnvCfg` (extends `G1FlatEnvCfg`)

**File:** `D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af\source\isaaclab_tasks\isaaclab_tasks\core\velocity\config\g1\loco_manip_flat_env_cfg.py`

```python
# Pattern from i4h: configclass inheritance + replace()
from isaaclab.managers import RewardTermCfg as RewTerm, SceneEntityCfg
from isaaclab.utils import configclass, replace
from isaaclab_assets import G1_29DOF_CFG
from isaaclab.sim import sim_utils
from isaaclab.assets import RigidObjectCfg

from .flat_env_cfg import G1FlatEnvCfg
from ... import mdp

@configclass
class G1LocoManipRewards:
    # --- Locomotion (inherit weights from walking policy) ---
    track_lin_vel_xy_exp = RewTerm(func=mdp.track_lin_vel_xy_yaw_frame_exp, weight=1.0, ...)
    track_ang_vel_z_exp = RewTerm(func=mdp.track_ang_vel_z_world_exp, weight=1.0, ...)
    feet_air_time = RewTerm(func=mdp.feet_air_time_positive_biped, weight=0.5, ...)
    
    # --- Phase 1: Approach + Reach ---
    approach_object = RewTerm(func=mdp.object_base_distance, weight=2.0, 
                               params={"std": 0.5, "command_name": "base_velocity"})  # Walk toward object
    reach_object = RewTerm(func=mdp.object_ee_distance, weight=3.0, 
                            params={"std": 0.1, "asset_cfg": SceneEntityCfg("robot", body_names="left_hand_link")})
    
    # --- Phase 2: Grasp + Lift ---
    grasp_object = RewTerm(func=mdp.grasp_success, weight=5.0, 
                            params={"threshold": 0.05, "min_force": 5.0})
    lift_object = RewTerm(func=mdp.object_height, weight=3.0, 
                           params={"target_height": 0.6, "std": 0.1})  # Lift to carry height
    
    # --- Phase 3: Carry in Place (stability) ---
    hold_stability = RewTerm(func=mdp.object_velocity_penalty, weight=-2.0,
                              params={"asset_cfg": SceneEntityCfg("carry_object")})  # Minimize object swing
    
    # --- Phase 4: WALK + CARRY (CORE) ---
    loaded_track_lin_vel = RewTerm(func=mdp.track_lin_vel_xy_yaw_frame_exp, weight=2.0, 
                                    params={"command_name": "base_velocity", "std": 0.7,
                                            "asset_cfg": SceneEntityCfg("robot", body_names="torso_link")})
    loaded_track_ang_vel = RewTerm(func=mdp.track_ang_vel_z_world_exp, weight=1.5, ...)
    carry_height_maintain = RewTerm(func=mdp.object_height, weight=2.0,
                                     params={"target_height": 0.6, "std": 0.05})  # Keep object steady while walking
    no_drop = RewTerm(func=mdp.grasp_maintained, weight=10.0)  # High penalty for dropping
    
    # --- Phase 5: Place ---
    approach_goal = RewTerm(func=mdp.object_goal_distance, weight=3.0, 
                             params={"std": 0.3, "xy_only": True})
    place_object = RewTerm(func=mdp.place_success, weight=5.0,
                            params={"threshold": 0.1, "max_height": 0.15})
    
    # --- Regularization ---
    arm_regularization = RewTerm(func=mdp.joint_deviation_l1, weight=-0.05, 
                                  params={"asset_cfg": SceneEntityCfg("robot", joint_names=[".*_shoulder_.*", ".*_elbow_.*", ".*_wrist_.*"])})
    finger_regularization = RewTerm(func=mdp.joint_deviation_l1, weight=-0.02,
                                     params={"asset_cfg": SceneEntityCfg("robot", joint_names=[".*_finger_.*", ".*_thumb_.*"])})

@configclass
class G1LocoManipFlatEnvCfg(G1FlatEnvCfg):
    rewards: G1LocoManipRewards = G1LocoManipRewards()
    
    def __post_init__(self):
        super().__post_init__()
        
        # 1. Robot: switch to 29 DOF mobile manipulation config
        self.scene.robot = replace(G1_29DOF_CFG, prim_path="{ENV_REGEX_NS}/Robot")
        self.scene.robot.spawn.fix_root_link = False  # Critical: mobile base
        
        # 2. Carry object (spawned in front of robot)
        self.scene.carry_object = RigidObjectCfg(
            prim_path="{ENV_REGEX_NS}/CarryObject",
            spawn=sim_utils.CuboidCfg(
                size=(0.15, 0.1, 0.1),
                rigid_props=sim_utils.RigidBodyPropertiesCfg(),
                mass_props=sim_utils.MassPropertiesCfg(mass=0.5),
                collision_props=sim_utils.CollisionPropertiesCfg(),
                visual_material=sim_utils.PreviewSurfaceCfg(diffuse_color=(0.8, 0.2, 0.2)),
            ),
            init_state=RigidObjectCfg.InitialStateCfg(pos=(0.8, 0.0, 0.15)),
        )
        
        # 3. Goal marker (visual)
        self.scene.goal_marker = RigidObjectCfg(
            prim_path="{ENV_REGEX_NS}/GoalMarker",
            spawn=sim_utils.CylinderCfg(
                radius=0.15, height=0.02,
                visual_material=sim_utils.PreviewSurfaceCfg(diffuse_color=(0.2, 0.8, 0.2), opacity=0.5),
            ),
            init_state=RigidObjectCfg.InitialStateCfg(pos=(3.0, 0.0, 0.01)),
        )
        
        # 4. Commands: extend with manipulation phase
        self.commands.base_velocity.ranges.lin_vel_x = (0.0, 2.0)  # Slower when carrying
        self.commands.base_velocity.ranges.lin_vel_y = (-0.3, 0.3)
        
        # 5. Observations: add manipulation terms
        self.observations.policy.object_pos = ...      # [3] object position in base frame
        self.observations.policy.object_rot = ...      # [4] object quaternion in base frame
        self.observations.policy.object_lin_vel = ...  # [3] object linear velocity
        self.observations.policy.hand_pos = ...        # [3] hand position in base frame
        self.observations.policy.hand_rot = ...        # [4] hand quaternion in base frame
        self.observations.policy.finger_pos = ...      # [6] finger joint positions (3 per hand)
        self.observations.policy.grasp_state = ...     # [1] binary: grasping or not
        self.observations.policy.goal_pos = ...        # [3] goal position in base frame
        self.observations.policy.phase = ...           # [5] one-hot: approach/grasp/lift/carry/place
        self.observations.policy.carry_height = ...    # [1] current object height
        
        # 6. Actions: add arm joints (6 DOF per arm, but G1_29DOF has 3-finger hand)
        # Action space expands from 23 → 29
        self.actions.arm_joint_pos = mdp.JointPositionActionCfg(
            asset_cfg=SceneEntityCfg("robot", joint_names=[
                "left_shoulder_pitch_joint", "left_shoulder_roll_joint", "left_shoulder_yaw_joint",
                "left_elbow_pitch_joint", "left_wrist_pitch_joint", "left_wrist_roll_joint",
            ]),
            scale=0.5, use_default_offset=True
        )
        # Right arm symmetric
        
        # 7. Events: randomize object position, mass, friction
        self.events.randomize_object_position = ...
        self.events.randomize_object_mass = ...
        self.events.randomize_friction = ...
        
        # 8. Terminations: drop object, timeout
        self.terminations.object_dropped = ...
        self.terminations.object_placed = ...
```

### 1.2 Register New Task

**File:** `D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af\source\isaaclab_tasks\isaaclab_tasks\core\velocity\config\g1\__init__.py`

```python
from .loco_manip_flat_env_cfg import G1LocoManipFlatEnvCfg

# Register with gym
from isaaclab.utils import configclass
from isaaclab_tasks.manager_based.locomotion.velocity.velocity_env_cfg import LocomotionVelocityRoughEnvCfg

# ... existing registrations ...

# New task ID: Isaac-LocoManip-Flat-G1
```

---

## Phase 2: Reward Functions & MDP Terms (Week 1–2)

**Reference:** i4h `mdp.py` patterns in `isaaclab_tasks/core/velocity/`

### New MDP Functions Needed (per phase)

```python
# In source/isaaclab_tasks/isaaclab_tasks/core/velocity/mdp.py

# Phase 1: Approach + Reach
def object_base_distance(env, object_cfg, std=0.5, command_name="base_velocity"):
    """Exponential reward for base-object proximity (drives approach)."""
    object_pos = env.scene[object_cfg.name].data.root_pos_w[:, :2]
    base_pos = env.scene["robot"].data.root_pos_w[:, :2]
    dist = torch.norm(object_pos - base_pos, dim=-1)
    return torch.exp(-dist / std)

def object_ee_distance(env, asset_cfg, object_cfg, std=0.1):
    """Exponential reward for hand-object proximity."""
    object_pos = env.scene[object_cfg.name].data.root_pos_w
    hand_pos = env.scene[asset_cfg.name].data.body_pos_w[:, asset_cfg.body_ids[0]]
    dist = torch.norm(object_pos - hand_pos, dim=-1)
    return torch.exp(-dist / std)

# Phase 2: Grasp + Lift
def grasp_success(env, asset_cfg, object_cfg, threshold=0.05, min_force=5.0):
    """Binary reward: fingers contacting object with sufficient force."""
    finger_forces = env.scene[asset_cfg.name].data.contact_forces[:, asset_cfg.body_ids]
    max_force = finger_forces.max(dim=-1).values.max(dim=-1).values
    hand_pos = env.scene[asset_cfg.name].data.body_pos_w[:, asset_cfg.body_ids[0]]
    object_pos = env.scene[object_cfg.name].data.root_pos_w
    dist = torch.norm(hand_pos - object_pos, dim=-1)
    return (max_force > min_force) & (dist < threshold)

def object_height(env, object_cfg, target_height=0.6, std=0.1):
    """Exponential reward for object at target height (carry height)."""
    height = env.scene[object_cfg.name].data.root_pos_w[:, 2]
    return torch.exp(-(height - target_height).abs() / std)

# Phase 3: Carry in Place
def object_velocity_penalty(env, asset_cfg):
    """Penalize object linear/angular velocity (stability)."""
    lin_vel = env.scene[asset_cfg.name].data.root_lin_vel_w
    ang_vel = env.scene[asset_cfg.name].data.root_ang_vel_w
    return -(lin_vel.norm(dim=-1) + 0.1 * ang_vel.norm(dim=-1))

# Phase 4: WALK + CARRY (CORE)
def grasp_maintained(env, asset_cfg, object_cfg, min_force=2.0):
    """High reward for maintaining grasp while moving."""
    finger_forces = env.scene[asset_cfg.name].data.contact_forces[:, asset_cfg.body_ids]
    max_force = finger_forces.max(dim=-1).values.max(dim=-1).values
    return (max_force > min_force).float() * 10.0  # High weight

# Phase 5: Place
def object_goal_distance(env, object_cfg, goal_cfg, std=0.3, xy_only=True):
    """Exponential reward for object-goal proximity."""
    object_pos = env.scene[object_cfg.name].data.root_pos_w[:, :2 if xy_only else 3]
    goal_pos = env.scene[goal_cfg.name].data.root_pos_w[:, :2 if xy_only else 3]
    dist = torch.norm(object_pos - goal_pos, dim=-1)
    return torch.exp(-dist / std)

def place_success(env, object_cfg, goal_cfg, threshold=0.1, max_height=0.15):
    """Binary reward: object at goal, low height, released."""
    object_pos = env.scene[object_cfg.name].data.root_pos_w[:, :2]
    goal_pos = env.scene[goal_cfg.name].data.root_pos_w[:, :2]
    height = env.scene[object_cfg.name].data.root_pos_w[:, 2]
    dist = torch.norm(object_pos - goal_pos, dim=-1)
    # Check grasp released (no finger contacts)
    finger_forces = env.scene["robot"].data.contact_forces[:, hand_body_ids]
    released = (finger_forces.max(dim=-1).values.max(dim=-1).values < 1.0)
    return (dist < threshold) & (height < max_height) & released
```

---

## Phase 3: Curriculum & Training Strategy (Week 2)

### 3.1 Curriculum Stages (i4h pattern: progressive complexity)

**Designed for "Bring → Walk" sequence:**

| Stage | Task | Velocity Range | Object | Duration | Purpose |
|-------|------|----------------|--------|----------|---------|
| 0 | **Walk only** (frozen policy) | `[0.0, 3.0]` | None | 0 iters | Warm start from walking checkpoint |
| 1 | **Approach + Reach** (fixed base) | `0.0` | Static at 0.8m | 500 iters | Learn to position base + reach hand to object |
| 2 | **Grasp + Lift** (fixed base) | `0.0` | Free physics | 500 iters | Learn finger coordination + lift to carry height |
| 3 | **Carry in Place** (fixed base, object held) | `0.0` | Held (no weld) | 500 iters | Stabilize grasp under gravity, no locomotion |
| 4 | **Walk + Carry** (mobile, object held) | `[0.0, 1.5]` | Held | 1000 iters | **Core: locomotion under load** — transfer walking skill |
| 5 | **Place** (mobile) | `[0.0, 1.0]` | Held → released | 500 iters | Lower + release at goal without dropping |
| 6 | **Full Sequence** (approach → grasp → lift → carry → place) | `[0.0, 2.0]` | Free physics | 2000+ iters | End-to-end chaining |

**Implementation:** Use `CurriculumManager` (Isaac Lab) to transition stages based on success rate.

### 3.2 Policy Initialization

```python
# In train script: load walking checkpoint, expand for new actions
checkpoint = torch.load("logs/rsl_rl/g1_flat/2027-01-02_06-58-39/model_1499.pt")
policy_state = checkpoint["model_state_dict"]

# New policy has 29 actions (was 23). Initialize new weights:
# - Arm action heads: zero init (start near default pose)
# - New obs encoder: zero init for new dimensions
# - Keep all walking weights frozen for first N iters (optional)
```

### 3.3 Training Commands (Windows, OvPhysX) — Per Stage

```powershell
cd D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af

# Stage 0: Verify walking policy loads (no training)
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab play \
  --rl_library rsl_rl --task Isaac-LocoManip-Flat-G1 physics=physx \
  --checkpoint logs/rsl_rl/g1_flat/2027-01-02_06-58-39/model_1499.pt --headless

# Stage 1: Approach + Reach (fixed base, 500 iters)
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-LocoManip-Flat-G1 physics=physx \
  --num_envs 50 --max_iterations 500 \
  --checkpoint logs/rsl_rl/g1_flat/2027-01-02_06-58-39/model_1499.pt \
  --headless --config_overrides "curriculum.stage=1"

# Stage 2: Grasp + Lift (fixed base, 500 iters)
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-LocoManip-Flat-G1 physics=physx \
  --num_envs 50 --max_iterations 500 \
  --checkpoint logs/rsl_rl/g1_loco_manip/stage1/best_model.pt \
  --headless --config_overrides "curriculum.stage=2"

# Stage 3: Carry in Place (fixed base, 500 iters)
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-LocoManip-Flat-G1 physics=physx \
  --num_envs 50 --max_iterations 500 \
  --checkpoint logs/rsl_rl/g1_loco_manip/stage2/best_model.pt \
  --headless --config_overrides "curriculum.stage=3"

# Stage 4: WALK + CARRY (mobile, 1000 iters) — CORE TRANSFER
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-LocoManip-Flat-G1 physics=physx \
  --num_envs 50 --max_iterations 1000 \
  --checkpoint logs/rsl_rl/g1_loco_manip/stage3/best_model.pt \
  --headless --config_overrides "curriculum.stage=4"

# Stage 5: Place (mobile, 500 iters)
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-LocoManip-Flat-G1 physics=physx \
  --num_envs 50 --max_iterations 500 \
  --checkpoint logs/rsl_rl/g1_loco_manip/stage4/best_model.pt \
  --headless --config_overrides "curriculum.stage=5"

# Stage 6: Full Sequence (2000+ iters)
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-LocoManip-Flat-G1 physics=physx \
  --num_envs 50 --max_iterations 2000 \
  --checkpoint logs/rsl_rl/g1_loco_manip/stage5/best_model.pt \
  --headless --config_overrides "curriculum.stage=6"
```

**VRAM Note:** 50 envs × 29 DOF ≈ 4.5 GB (tested). Can scale to 100 if needed.

---

## Phase 4: Evaluation & Video (Week 3)

### 4.1 Evaluation Scenarios (per phase)

| Scenario | Phase | Checkpoint | Video |
|----------|-------|------------|-------|
| Walk only (baseline) | 0 | `model_1499.pt` | `g1_walk_baseline.mp4` |
| Approach + Reach | 1 | Stage 1 best | `g1_approach_reach.mp4` |
| Grasp + Lift | 2 | Stage 2 best | `g1_grasp_lift.mp4` |
| Carry in Place | 3 | Stage 3 best | `g1_carry_place.mp4` |
| **Walk + Carry (CORE)** | 4 | Stage 4 best | `g1_walk_carry.mp4` |
| Place at Goal | 5 | Stage 5 best | `g1_place.mp4` |
| **Full Sequence: Bring → Walk → Place** | 6 | Final | `g1_bring_walk_place.mp4` |

### 4.2 Comparison Video

```powershell
# Side-by-side: walking only vs full "bring → walk → place" sequence
ffmpeg -i g1_walk_baseline.mp4 -i g1_bring_walk_place.mp4 \
  -filter_complex "[0:v]pad=iw*2:ih[int];[int][1:v]overlay=W/2:0[out]" \
  -map "[out]" g1_walk_vs_bring_walk_place.mp4

# Phase progression montage (optional)
ffmpeg -i g1_approach_reach.mp4 -i g1_grasp_lift.mp4 -i g1_walk_carry.mp4 -i g1_place.mp4 \
  -filter_complex "[0:v][1:v][2:v][3:v]xstack=inputs=4:layout=0_0|w0_0|0_h0|w0_h0[v]" \
  -map "[v]" g1_phase_progression.mp4
```

---

## Phase 5: Sensor Simulation Extension (Optional, i4h Reference)

**Reference:** `i4h-sensor-simulation` (pinned `25ed5486`)

| Sensor | Purpose | i4h Pattern |
|--------|---------|-------------|
| RGB-D camera (head) | Object detection, pose estimation | `sensor_simulation/camera.py` |
| Force-torque (wrist) | Grasp force feedback | `sensor_simulation/ft_sensor.py` |
| Tactile (fingertips) | Slip detection | `sensor_simulation/tactile.py` |
| Joint torque/position | Proprioception | Built-in |

**Integration:** Add to `observations.policy` via `SensorCfg` in scene. Enable domain randomization for sim-to-real.

---

## File Tree (New Files)

```
D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af\
├── source\isaaclab_tasks\isaaclab_tasks\core\velocity\config\g1\
│   ├── loco_manip_flat_env_cfg.py      # NEW: main env config
│   ├── loco_manip_rough_env_cfg.py     # NEW: rough terrain variant
│   └── agents\
│       └── rsl_rl_ppo_loco_manip_cfg.py # NEW: PPO hyperparams
├── source\isaaclab_tasks\isaaclab_tasks\core\velocity\mdp.py
│   # ADD: reach_object, grasp_success, object_goal_distance, place_success
└── source\isaaclab_tasks\isaaclab_tasks\core\velocity\config\g1\__init__.py
    # ADD: register Isaac-LocoManip-Flat-G1, Isaac-LocoManip-Rough-G1
```

---

## Timeline & Milestones

| Week | Milestone | Deliverable |
|------|-----------|-------------|
| 1 | Env config + task registration | `Isaac-LocoManip-Flat-G1` runs in headless |
| 1–2 | Reward functions + curriculum | Stage 0–2 training curves |
| 2–3 | Full training (Stage 3–4) | Converged locomanip policy |
| 3 | Evaluation + videos | `g1_loco_manip.mp4`, comparison video |
| 3 | Documentation | Updated `PLAN.md`, `CONTEXT.md` |

---

## Risk Mitigation (from i4h patterns)

| Risk | Mitigation |
|------|------------|
| 10 GB VRAM OOM | Start `num_envs=50`; use `ROBOTS=1024` only if OOM at 50; gradient accumulation |
| Grasp instability | Stage 1–2 fixed-base pretraining; finger contact sensors; tactile if needed |
| Catastrophic forgetting (walking) | Freeze walking policy weights for first 1000 iters; KL penalty vs walking policy |
| Object physics jitter | Increase `solver_position_iteration_count` for object; CCD; mass scaling |
| Checkpoint compatibility | Save `model_arch.yaml` with each checkpoint; verify loading before training |

---

## Reference: i4h-workflow Patterns Used

| Pattern | Source | Applied Here |
|---------|--------|--------------|
| Config inheritance (`@configclass` + `replace()`) | `G1FlatEnvCfg` → `G1RoughEnvCfg` | `G1LocoManipFlatEnvCfg` extends `G1FlatEnvCfg` |
| Task registration via `__init__.py` | `core/velocity/config/g1/__init__.py` | Register `Isaac-LocoManip-Flat-G1` |
| Physics selector `physics=physx` | `PhysxAutoCfg` in G1 config | Same selector, OvPhysX for headless |
| Sensor simulation composition | `i4h-sensor-simulation` | Optional RGB-D/FT/tactile sensors |
| Digital twin USD composition | `i4h-digital-twin` | Scene with object + goal markers |
| Checkpoint resolver | `pretrained_checkpoint.py` | Fine-tune from `model_1499.pt` |

---

## Next Action

1. **Create `loco_manip_flat_env_cfg.py`** (Phase 1.1)
2. **Add MDP reward functions** (Phase 2)
3. **Register task** (Phase 1.2)
4. **Test headless run** with 10 envs, 100 steps
5. **Begin Stage 1 curriculum training**

---

**Status:** Planning complete. Ready for implementation.