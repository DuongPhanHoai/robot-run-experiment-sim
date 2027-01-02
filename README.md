# Robot Run Experiment Sim

This repository contains G1 humanoid robot fine-tuning experiments using Isaac Lab and Reinforcement Learning.

## Projects

| Project | Description | Status | Live Demo |
|---------|-------------|--------|-----------|
| **[G1-RL-Walking](./G1-RL-Walking/)** | Fine-tune G1 from unable to walk → walking at 3 m/s | ✅ Complete | [Live Demo](https://duongphanhoai.github.io/robot-run-experiment-sim/) |
| **G1-RL-Bring** | Bring object and walk (enhancement) | 🚧 Planned | — |

---

## G1-RL-Walking (Complete)

**Purpose:** Train Unitree G1 from **unable to walk** → **walking at 3 m/s**

| Stage | Velocity Range | Iterations | Time | Outcome |
|-------|---------------|------------|------|---------|
| Baseline | 0-1 m/s | 200 | 4 min | Falls immediately |
| Fine-tuned | 0-3 m/s | 1,500 | 29 min | Walks stably at 3 m/s |

**Key Results:**
- Episode length: 40 → 220 steps
- Velocity error: 1.8 → 1.3
- Stable walking at 3 m/s

**Artifacts:**
- [Live Demo](https://duongphanhoai.github.io/robot-run-experiment-sim/) — Side-by-side comparison video
- [Hugging Face Checkpoint](https://huggingface.co/DuongPhanHoai/g1-walking-policy) — `model_1698.pt`
- [GitHub Pages](https://duongphanhoai.github.io/robot-run-experiment-sim/) — Full results & deployment guide

---

## G1-RL-Bring (Planned)

**Enhancement:** Bring object + walk

| Feature | Status |
|---------|--------|
| Object detection & grasping | 🔄 Design |
| Whole-body coordination | 🔄 Design |
| Navigation with payload | 🔄 Design |

---

## Quick Links

- [G1-RL-Walking Details](./G1-RL-Walking/)
- [Live Demo](https://duongphanhoai.github.io/robot-run-experiment-sim/)
- [Hugging Face Checkpoints](https://huggingface.co/DuongPhanHoai/g1-walking-policy)
- [GitHub Actions](https://github.com/DuongPhanHoai/robot-run-experiment-sim/actions)

---

## AI Support

**AI Support:** NVIDIA NIM Microservices  
**Repository:** [GitHub Repository](https://github.com/DuongPhanHoai/robot-run-experiment-sim)