# G1 Humanoid Fine-Tuning: From Unable to Walk to Walking at 3 m/s

## Overview

This project demonstrates fine-tuning a Unitree G1 humanoid robot policy using Reinforcement Learning (RL) to extend its walking velocity range from **0-1 m/s** (baseline) to **0-3 m/s** (fine-tuned), while retaining the original walking skills.

**Live Demo:** https://duongphanhao.github.io/robot-run-experiment-sim/

---

## Problem → Solution

| Before Training (Baseline) | After Training (Fine-Tuned) |
|----------------------------|----------------------------|
| Velocity range: **0-1 m/s** | Velocity range: **0-3 m/s** |
| Robot falls immediately | Walks stably at up to 3 m/s |
| Episode length: ~40 steps | Episode length: ~220 steps |
| Cannot walk | Walks stably at max velocity |

---

## Technical Stack

| Component | Details |
|-----------|---------|
| **Robot** | Unitree G1 (37 DoF) |
| **Simulator** | Isaac Sim 6.2 (PhysX via OvPhysX / Isaac Sim PhysX) |
| **Framework** | Isaac Lab 3.0 (commit `0e073af`) |
| **RL Library** | RSL-RL (PPO) |
| **AI Support** | NVIDIA NIM Microservices |
| **Checkpoint Hosting** | Hugging Face Hub (`DuongPhanHoai/g1-walking-policy`) |

---

## Training Pipeline

### 1. Baseline Training (Original Range: 0-1 m/s)
```bash
# 200 iterations, ~4 minutes
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx \
  --num_envs 50 --max_iterations 200
```
- Checkpoint: `model_199.pt`
- Video: `g1_before_training.mp4` (falls immediately)

### 2. Fine-Tuning (Extended Range: 0-3 m/s)
```bash
# 1500 iterations from baseline, ~29 minutes
uv run --extra isaacsim --extra rsl_rl --extra ovphysx python -m isaaclab train \
  --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx \
  --num_envs 50 --checkpoint logs/rsl_rl/g1_flat/.../model_199.pt --max_iterations 1500
```
- Checkpoint: `model_1698.pt` (uploaded to Hugging Face Hub)
- Video: `g1_after_training_final.mp4` (walks at 3 m/s)

### 3. Comparison Video
Side-by-side: [Baseline (cannot walk) vs Fine-tuned (walks at 3 m/s)](https://duongphanhao.github.io/robot-run-experiment-sim/)

---

## Key Results

| Metric | Baseline (200 iters) | Fine-Tuned (1500 iters) |
|--------|---------------------|------------------------|
| Velocity Range | 0-1 m/s | **0-3 m/s** |
| Episode Length | ~40 steps | **~220 steps** |
| Velocity Error | ~1.8 | **~1.3** |
| Base Contact | 100% (falls) | **Stable walking** |
| Training Time | 4 min | **29 min** |

---

## Real Robot Deployment

See [Deploy to Real G1 Robot](https://duongphanhao.github.io/robot-run-experiment-sim/#real-robot-deploy) section for:
- Hardware requirements (G1 EDU, Jetson Orin, LiDAR, Camera)
- Model export (ONNX) and deployment
- Command interfaces (joystick, keyboard, ROS 2 Twist)
- Sim2Real gaps and safety checklist
- Estimated cost: ~$17,000+

---

## Checkpoint Access

Model hosted on Hugging Face Hub:
```bash
from huggingface_hub import hf_hub_download
checkpoint_path = hf_hub_download(
    repo_id="DuongPhanHoai/g1-walking-policy",
    filename="model_1698.pt",
    local_dir="./checkpoints",
)
```
[🤗 Hugging Face Hub](https://huggingface.co/DuongPhanHoai/g1-walking-policy)

---

## Repository Structure

```
robot-run-experiment-sim/
├── G1-RL-Walking/           # Main experiment results
│   ├── index.html           # Live demo with videos & deployment guide
│   ├── g1_before_after_comparison.mp4  # Side-by-side comparison
│   ├── g1_before_training.mp4          # Baseline (cannot walk)
│   ├── g1_after_training_final.mp4     # Fine-tuned (walks at 3 m/s)
│   ├── PROGRESSHISTORY.md              # Detailed execution log
│   ├── PLAN.md                         # Experiment plan
│   └── CONTEXT.md                      # Context & decisions
├── .github/workflows/pages.yml         # GitHub Pages auto-deploy
└── .secrets/                           # Local tokens (gitignored)
```

---

## Quick Start (Windows)

```powershell
# 1. Enable long paths
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name LongPathsEnabled -Value 1 -PropertyType DWORD -Force

# 2. Install uv
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 3. Train baseline
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --num_envs 50 --max_iterations 200

# 4. Fine-tune (extend velocity range)
# Edit flat_env_cfg.py: lin_vel_x = (0.0, 3.0)
uv run --extra isaacsim --extra rsl-rl --extra ovphysx python -m isaaclab train --rl_library rsl_rl --task Isaac-Velocity-Flat-G1 physics=physx --num_envs 50 --checkpoint logs/.../model_199.pt --max_iterations 1500
```

---

## AI Support

**AI Support:** NVIDIA NIM Microservices  
**Repository:** [GitHub Repository](https://github.com/DuongPhanHoai/robot-run-experiment-sim)

---

## Quick Links

- **Live Demo:** https://duongphanhao.github.io/robot-run-experiment-sim/
- **GitHub Repository:** https://github.com/DuongPhanHoai/robot-run-experiment-sim
- **Hugging Face Checkpoints:** https://huggingface.co/DuongPhanHoai/g1-walking-policy
- **GitHub Actions:** https://github.com/DuongPhanHoai/robot-run-experiment-sim/actions
- **G1-RL-Walking Details:** ./G1-RL-Walking/

---

## License

Apache-2.0