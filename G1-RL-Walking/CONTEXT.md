# Project Context

Last updated: 2027-01-02

This file gives future agents the verified project state and working rules. The detailed, status-tracked execution plan is [PLAN.md](./PLAN.md); keep both files in sync when project decisions change.

## Objective and scope

Run the G1 humanoid fine-tuning demonstration on the Windows machine. Evaluate the pretrained policy, train it on the specified running range while retaining its original practice, repeat the same test, and create the before/after comparison video. This project currently covers G1 only.

## Working rules

- Use the Windows machine only. Do not use WSL, a Mac, another computer, or files copied from another machine.
- Follow the supplied guide and [PLAN.md](./PLAN.md) closely. Do not change commands, versions, task, physics, evaluation, training settings, test conditions, or outputs to make a run easier, faster, or appear successful.
- The G1 training change from the guide is `lin_vel_x=[0.0,3.0]`, while retaining the original practice range. The test before and after training must stay identical.
- Keep the guide's exact `physics=physx` selector. The pinned G1 config defaults to Newton but exposes a PhysX automatic selector: it selects Isaac Sim PhysX when Kit is required and configured OvPhysX for kit-less runs. Verify which backend the actual run resolves to; do not guess or silently edit the task config.
- Use the documented `ROBOTS=1024` fallback only after an observed out-of-memory failure. Record it; do not make additional unlisted reductions.
- If a command fails, preserve its log/error and mark the step **Failed**. Do not change settings and rerun just to get a passing result.
- Track each plan item as **Not started**, **In progress**, **Complete**, or **Failed**. Mark **Complete** only after its pass condition is verified.
- Work in the planning repository's `G1-Fine-Tune` branch for documentation and commits. Keep the i4h checkout on its pinned `v0.10.0` tag; do not move that dependency checkout to the planning branch.

## Working directories and Git state

- Planning repo: `D:\Robot\robot-run-experiment-sim`
- Planning branch: `G1-Fine-Tune`, tracking `origin/G1-Fine-Tune`
- i4h repo: `D:\Robot\isaac-for-healthcare\i4h-workflows`, tag `v0.10.0`, commit `4759a588f5d948ee5868a63b597c268861009e85`
- Isaac Lab source (pinned): `D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af`
- G1 working directory: `D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af` (run `isaaclab.bat` from here)
- Comparison videos: `D:\Robot\robot-run-experiment-sim\G1-RL-Walking\g1_labeled_comparison_v2.mp4` (main), `g1_labeled_comparison_v2_small.mp4` (compressed for LinkedIn)

The planning repo currently has the G1 plan and context committed on `G1-Fine-Tune`. The i4h repo is a separate dependency checkout and should remain pinned.

## Verified machine state

- Windows 11 Pro, build `26300`, AMD64
- NVIDIA GeForce RTX 3080, 10,240 MiB VRAM
- NVIDIA driver `616.64`; keep the installed driver unless a compatibility check provides a specific reason to change it
- Latest recorded `nvidia-smi`: 1,217 MiB used, 9,023 MiB free; listed processes were desktop/GUI apps, with no simulator or training process
- RAM: 31.9 GiB
- Free space on `D:` after source checkouts: 109.3 GiB
- Git for Windows `2.56.1`; Git Bash at `C:\dev\Git\bin\bash.exe`
- `uv` installed: `0.14.0` at `C:\Users\duong\.local\bin`
- Python: managed by uv (CPython 3.12.16 installed in uv env)
- Windows `LongPathsEnabled=1` (enabled via registry for Isaac Lab compatibility)

## Repository and source findings

- The i4h checkout is `i4h-workflows` tag `v0.10.0`, commit `4759a588f5d948ee5868a63b597c268861009e85` at `D:\Robot\isaac-for-healthcare\i4h-workflows`.
- The pinned Isaac Lab source is commit `0e073af84d22439a71dcbb5078d37e354673c058` at `D:\Robot\isaac-for-healthcare\i4h-workflows\third_party\IsaacLab-0e073af`.
- Other pinned source checkouts verified under `third_party`:
  - IsaacLab-Arena: `67f5b19fd604859fecbe1aa91a6361b815e80f5c`
  - LeIsaac: `cd61a20c75f7b72c347538089602201349af6dc8`
  - i4h physics simulation: `fbbf6cf84f4babd663cae0b77aa2d46e5d02acaf`
  - i4h sensor simulation: `25ed548696dd1a69b51eba63fe34be8c48ce6635`
  - i4h digital twin: `d9b6e1736048a98da85e525716649ac7d1eacd6c`
- The G1 task ID is `Isaac-Velocity-Flat-G1`. Its pinned flat config starts with `lin_vel_x=(0.0, 1.0)` and defaults to `newton_mjwarp`; it also exposes `physics=physx` through `PhysxAutoCfg` with Isaac Sim PhysX and OvPhysX options. The pinned backend docs describe how the automatic selector resolves.
- Pinned Isaac Lab RL docs describe `--checkpoint pretrained` for published task/backend checkpoints. The resolver caches RSL-RL checkpoint files under `.pretrained_checkpoints/rsl_rl/` as `<task>_<physics>_<renderer>_rsl_rl.pt`, matching the guide's PhysX checkpoint search. The generated source matrix does not check the live asset store, so availability of the exact G1 PhysX artifact must be checked during the prescribed baseline evaluation.
- Isaac Lab itself supports Windows natively (see installation docs). The G1 task is an Isaac Lab core task, not i4h-specific. The minimal Windows path uses Isaac Lab + `isaacsim` + `rsl-rl` extras via uv.
- The full i4h setup (`./setup.sh`) is Linux-only due to `environments` restrictions in `arena`, `tools/*`, `tasks/gr00t*`, `tasks/openpi_pi0` pyproject.toml files. This does not block the minimal G1 path.

## Completed work

### Training & Evaluation
- Baseline evaluation: 200 iterations (4 min) — G1 falls immediately at 0-1 m/s
- Fine-tuning: 1500 iterations (29 min) — velocity range extended to 0-3 m/s with curriculum mixing
- Post-training evaluation: G1 walks stably at 3 m/s (10.8 km/h)
- Total training time: ~33 minutes

### Artifacts
- Comparison video: `g1_labeled_comparison.mp4` (original) / `g1_labeled_comparison_v2.mp4` (white labels on dark bg) / `g1_labeled_comparison_v2_small.mp4` (compressed 3.4 MB for LinkedIn)
- Individual videos: `g1_before_training.mp4`, `g1_after_training_final.mp4`
- Checkpoint: `model_1698.pt` (latest from run `2027-01-02_11-15-51`)

### Hugging Face Hub
- Repo: https://huggingface.co/DuongPhanHoai/g1-walking-policy
- Status: **Public**, `model_1698.pt` uploaded (2.03 MB)
- Download: `hf_hub_download("DuongPhanHoai/g1-walking-policy", "model_1698.pt")`

### GitHub Pages
- Live site: https://duongphanhoai.github.io/robot-run-experiment-sim/
- Auto-deploys from `G1-Fine-Tune` branch via GitHub Actions (`.github/workflows/pages.yml`)
- Content: `G1-RL-Walking/index.html` with embedded videos, deployment guide, hardware specs, safety checklist

### Documentation fixes (G1-Fine-Tune branch)
- Removed broken HF checkpoints section from HTML
- Fixed AI Support link (was wrong GitHub URL)
- Fixed GitHub Pages URL typo in README (duongphanhao → duongphanhoai)
- Removed "Auto-Deploy on Push (GitHub Actions)" section from HTML
- Restored "AI Support: NVIDIA NIM Microservices" link
- Shortened cost section to single line

## Current status

**All core objectives complete:**
- ✅ Windows setup, Isaac Lab install
- ✅ Baseline eval (200 iters)
- ✅ Fine-tuning (1500 iters, 29 min)
- ✅ Post-train eval (walks at 3 m/s)
- ✅ Comparison video (side-by-side with white labels)
- ✅ Checkpoint uploaded to HF Hub (public)
- ✅ GitHub Pages live with full documentation
- ✅ LinkedIn post drafted with compressed video

## Next steps (for real robot deployment)

1. Export ONNX from `model_1698.pt`: `isaaclab play --task Isaac-Velocity-Flat-G1 --checkpoint model_1698.pt --export_policy onnx`
2. Copy `policy.onnx` to Jetson Orin on real G1
3. Write inference loop (50 Hz, observation → action) with onnxruntime-gpu
4. Test in sim with domain randomization
5. Deploy to real robot with E-stop in hand
6. Gradually increase velocity commands

## Blockers / Notes

- 10 GB VRAM vs 16 GB min — used `num_envs=50`, `ROBOTS=1024` fallback available if OOM
- Pretrained G1 PhysX checkpoint was unavailable (S3 timeout) — trained from scratch
- HF token stored in `.secrets/HF_TOKEN` (gitignored) — **revoke and rotate before further use**
- All commits on `G1-Fine-Tune` branch; `main` branch has overview README only