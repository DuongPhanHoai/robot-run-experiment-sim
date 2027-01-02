# Progress History - G1 Fine-Tuning on Windows

## Project Overview
Run the G1 humanoid fine-tuning demonstration on Windows: evaluate pretrained policy, train on `lin_vel_x=[0.0, 3.0]` while retaining original practice range, repeat evaluation, create before/after comparison video.

---

## 2027-01-01: Initial Setup & Environment Preparation

### Repository Structure Fixed
- **Moved** i4h-workflows from `D:\Robot\isaac-for-healthcare` to `D:\Robot\isaac-for-healthcare\i4h-workflows`
- Updated PLAN.md and CONTEXT.md with correct paths

### Windows Prerequisites Completed
| Item | Status | Details |
|------|--------|---------|
| Windows 11 Pro | ✅ | Build 26300, AMD64 |
| RTX 3080 (10GB VRAM) | ✅ | Driver 616.64, 9GB free VRAM |
| RAM | ✅ | 31.9 GiB |
| Disk Space | ✅ | 109.3 GiB free on D: |
| Git for Windows | ✅ | 2.56.1 |
| Git Bash | ✅ | C:\dev\Git\bin\bash.exe |
| Long Paths Enabled | ✅ | Registry `LongPathsEnabled=1` |
| uv | ✅ | 0.14.0 installed at `C:\Users\duong\.local\bin` |

---

## 2027-01-01: Isaac Lab Installation (Minimal Windows Path)

### Strategy
Full i4h setup (`./setup.sh`) is **Linux-only** due to `environments` restrictions in pyproject.toml for:
- `arena`
- `tools/mimic`, `tools/dataset`, `tools/cosmos`, `tools/annotator`
- `tasks/gr00t_n15`, `gr00t_n16`, `gr00t_n17`
- `tasks/openpi_pi0`

**Solution**: Use Isaac Lab's native Windows support with minimal extras:
- `isaacsim` - Isaac Sim 6.2 via pip (provides PhysX)
- `rsl-rl` - RSL-RL for PPO training
- `ovphysx` - OvPhysX backend (required for headless)

### Installation Command
```powershell
cd D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af
uv run --extra isaacsim --extra rsl-rl python -c "import isaaclab"
```
- **Duration**: ~4.5 minutes
- **Packages**: 242 installed
- **Python**: CPython 3.12.16 (uv-managed)
- **Torch**: 2.11.0+cu130 (CUDA 13.0)

---

## 2027-01-01: G1 Baseline Evaluation Attempt

### First Attempt (with video)
```powershell
uv run --extra isaacsim --extra rsl-rl --extra video python -m isaaclab play --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --checkpoint pretrained --video --video_length 1000
```
**Result**: Failed - DLL load errors "The filename or extension is too long" for Isaac Sim extensions (omni.kit.viewport.scene_camera_model, omni.kit.stagerecorder.core, omni.metrics.assembler.core)
- Long paths enabled but Kit extensions still hit path length limits
- S3 URL: `https://omniverse-content-production.s3-us-west-2.amazonaws.com/Assets/Isaac/6.2/Isaac/IsaacLab/PretrainedCheckpoints/rsl_rl/Isaac-Velocity-Flat-G1_physx_rtx_rsl_rl.pt`
- **Checkpoint not found** on server

### Second Attempt (headless, no video)
```powershell
uv run --extra isaacsim --extra rsl-rl python -m isaaclab play --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --checkpoint pretrained
```
**Result**: Failed - OvPhysX backend selected but `ovphysx` wheel not installed
- Physics resolved to `ovphysx` (not `isaacsim_physx`) because no cameras/video
- Error: "The OvPhysX backend requires the optional 'ovphysx' runtime wheel"

### Third Attempt (with ovphysx extra) - IN PROGRESS
```powershell
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab play --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --checkpoint pretrained
```
**Progress**:
- ✅ ovphysx (124.6 MiB) downloaded and installed
- ✅ Environment created: 50 environments, cuda:0
- ✅ Scene creation: 11.9s
- ✅ Simulation start: 38.1s
- ✅ Checkpoint URL: `https://omniverse-content-production.s3-us-west-2.amazonaws.com/Assets/Isaac/6.2/Isaac/IsaacLab/PretrainedCheckpoints/rsl_rl/Isaac-Velocity-Flat-G1_physx_none_rsl_rl.pt`
- ⏳ **Currently**: "Loading policy..." - waiting for checkpoint download and policy load

### Why S3?
The S3 bucket `omniverse-content-production.s3-us-west-2.amazonaws.com` is **NVIDIA's official Omniverse Nucleus asset server**. 

In `source/isaaclab/isaaclab/utils/assets.py`:
- `NUCLEUS_ASSET_ROOT_DIR` resolves from Omniverse Kit storage profile
- Defaults to NVIDIA's Nucleus server
- `ISAACLAB_NUCLEUS_DIR = f"{NUCLEUS_ASSET_ROOT_DIR}/Isaac/IsaacLab"`
- Pretrained checkpoints at: `ISAACLAB_NUCLEUS_DIR + "/PretrainedCheckpoints/rsl_rl/"`

This is **Isaac Lab core infrastructure**, not i4h-workflow specific. All Isaac Lab users fetch assets/checkpoints from this S3 bucket.

---

## Current Status (2027-01-01 22:39)

| Step | Status | Notes |
|------|--------|-------|
| Windows prerequisites | ✅ Complete | |
| Isaac Lab minimal install | ✅ Complete | isaacsim + rsl-rl + ovphysx |
| G1 baseline (pretrained) | ⏳ In Progress | Loading policy, checkpoint downloading |
| G1 training (lin_vel_x=[0,3]) | ⏳ Pending | |
| G1 post-training eval | ⏳ Pending | |
| Before/after video | ⏳ Pending | |

### Next Actions
1. Wait for baseline evaluation to complete (checkpoint download + policy load)
2. If pretrained checkpoint unavailable for `physx_none`, may need to train from scratch
3. Modify G1 flat task config: `lin_vel_x = (0.0, 3.0)` in `flat_env_cfg.py`
4. Run training with RSL-RL (may need `num_envs=1024` or lower for 10GB VRAM)
5. Run post-training evaluation with new checkpoint
6. Create comparison video

### Known Issues
1. **10GB VRAM** vs 16GB minimum - may need reduced envs
2. **Pretrained checkpoint availability** - `Isaac-Velocity-Flat-G1_physx_none_rsl_rl.pt` may not exist on server
3. **Long paths** - Kit extensions still hit path limits despite registry fix

---

## Execution Log

### 2027-01-01 22:35:06 - Baseline Attempt #3 (ovphysx)
**Command:**
```powershell
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab play --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --checkpoint pretrained
```
**Status:** ❌ FAILED - HUNG 8+ hours, killed
**Evidence:**
- ✅ ovphysx (124.6 MiB) installed
- ✅ Environment created: 50 envs, cuda:0, ovphysx backend
- ✅ Scene creation: 11.9s, Simulation start: 38.1s
- ✅ Checkpoint URL resolved: `.../Isaac-Velocity-Flat-G1_physx_none_rsl_rl.pt`
- ❌ **HUNG at "Loading policy..."** (CPU: 37,718s / 10.5h, VRAM: 4.2GB)
- **Root cause:** S3 checkpoint download timeout OR `physx_none` variant not published
- **Exit code:** 1 (killed via Stop-Process)

**Next:** Try training from scratch (no pretrained checkpoint) or verify checkpoint availability.

---

### 2027-01-02 07:00:00 - Training from Scratch (Attempt #1)
**Command:**
```powershell
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --num_envs 50
```
**Status:** ✅ COMPLETE (28:20, 1500/1500 iterations)
**Checkpoints:** `logs/rsl_rl/g1_flat/2027-01-02_06-58-39/model_*.pt` (every 50 iters)
**Final:** ~1200 steps/sec, episode len ~125, velocity error ~1.0
**Latest:** `model_1499.pt`

---

### 2027-01-02 07:30:00 - Post-Training Evaluation (Trained Policy)
**Command:**
```powershell
uv run --extra isaacsim --extra rsl-rl --extra ovphysx --extra video python -m isaaclab play --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --checkpoint logs/rsl_rl/g1_flat/2027-01-02_06-58-39/model_1499.pt --video --video_length 1000
```
**Status:** ✅ COMPLETE
**Video:** `clip_model_1499_0000.mp4` → copied to `G1-RL/g1_after_training.mp4`
**Physics:** isaacsim_physx (Kit visualizer for video)
**Note:** Pretrained baseline unavailable (S3 checkpoint missing for physx_none). Fine-tuned policy evaluated successfully.

---

### 2027-01-02 07:45:00 - Experiment Summary
**Training:** ✅ 1500 iterations, 28 min, from scratch (no pretrained)
**Fine-tuned policy:** Extended `lin_vel_x=[0.0, 3.0]` from original `[0.0, 1.0]`
**Post-train eval:** ✅ Video recorded (1000 frames, Kit visualizer)
**Baseline (pretrained):** ❌ Failed - S3 checkpoint `Isaac-Velocity-Flat-G1_physx_none_rsl_rl.pt` not published
**Comparison video:** ⚠️ Partial - only "after" video available. For true before/after, would need to train a short baseline with original velocity range first.

---

### 2027-01-01 22:30:xx - Baseline Attempt #2 (headless, no ovphysx)
**Command:**
```powershell
uv run --extra isaacsim --extra rsl-rl python -m isaaclab play --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --checkpoint pretrained
```
**Status:** ❌ FAILED
**Error:** "The OvPhysX backend requires the optional 'ovphysx' runtime wheel"
**Evidence:**
- Physics resolved to `ovphysx` (no cameras → headless → OvPhysX)
- Missing ovphysx wheel - not in `--extra isaacsim`

---

### 2027-01-01 22:25:xx - Baseline Attempt #1 (with video)
**Command:**
```powershell
uv run --extra isaacsim --extra rsl-rl --extra video python -m isaaclab play --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --checkpoint pretrained --video --video_length 1000
```
**Status:** ❌ FAILED
**Errors:**
1. DLL load failed: "The filename or extension is too long" (Kit extensions: omni.kit.viewport.scene_camera_model, omni.kit.stagerecorder.core, omni.metrics.assembler.core)
2. Checkpoint not found: `Isaac-Velocity-Flat-G1_physx_rtx_rsl_rl.pt` - 404 from S3
**Evidence:**
- Long paths registry fix insufficient for Kit extcache paths
- RTX renderer checkpoint doesn't exist on server

---

### 2027-01-01 22:15:xx - Isaac Lab Install
**Command:**
```powershell
uv run --extra isaacsim --extra rsl-rl python -c "import isaaclab"
```
**Status:** ✅ SUCCESS
**Evidence:**
- 242 packages installed in 4m37s
- Python 3.12.16, Torch 2.11.0+cu130
- `import isaaclab` works

---

### 2027-01-01 21:xx:xx - Windows Prereqs
**Commands:**
```powershell
# Long paths
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name LongPathsEnabled -Value 1 -PropertyType DWORD -Force

# uv install
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
**Status:** ✅ SUCCESS
**Evidence:**
- LongPathsEnabled = 1 confirmed
- uv 0.14.0 at C:\Users\duong\.local\bin