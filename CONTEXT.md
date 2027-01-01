# Project Context

Last updated: 2027-01-01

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
- i4h repo: `D:\Robot\isaac-for-healthcare`, tag `v0.10.0`, commit `4759a588f5d948ee5868a63b597c268861009e85`
- Planned local G1 kit: `D:\Robot\robot-learning\kit`
- Planned G1 working directory: `D:\Robot\robot-learning\kit\g1`
- Whole-demo command runs from the kit root: `bash g1/run_all.sh 2>&1 | tee g1.log`
- Expected comparison clip: `D:\Robot\robot-learning\kit\g1\compare\g1_before_after.mp4`

The planning repo currently has the G1 plan and context committed on `G1-Fine-Tune`. The i4h repo is a separate dependency checkout and should remain pinned.

## Verified machine state

- Windows 11 Pro, build `26300`, AMD64
- NVIDIA GeForce RTX 3080, 10,240 MiB VRAM
- NVIDIA driver `616.64`; keep the installed driver unless a compatibility check provides a specific reason to change it
- Latest recorded `nvidia-smi`: 1,217 MiB used, 9,023 MiB free; listed processes were desktop/GUI apps, with no simulator or training process
- RAM: 31.9 GiB
- Free space on `D:` after source checkouts: 109.3 GiB
- Git for Windows `2.56.1`; Git Bash at `C:\dev\Git\bin\bash.exe`
- `uv` is not installed/on PATH. `python` and `python3` resolve to WindowsApps aliases; no usable Python install was found.
- Windows `LongPathsEnabled=0`. The pinned Isaac Lab Windows instructions say to enable long-path support before cloning. It has not been changed.

## Repository and source findings

- The i4h checkout is `i4h-workflows` tag `v0.10.0`, commit `4759a588f5d948ee5868a63b597c268861009e85`.
- The pinned Isaac Lab source is commit `0e073af84d22439a71dcbb5078d37e354673c058` at `third_party\IsaacLab-0e073af`.
- Other pinned source checkouts verified under `D:\Robot\isaac-for-healthcare\third_party`:
  - IsaacLab-Arena: `67f5b19fd604859fecbe1aa91a6361b815e80f5c`
  - LeIsaac: `cd61a20c75f7b72c347538089602201349af6dc8`
  - i4h physics simulation: `fbbf6cf84f4babd663cae0b77aa2d46e5d02acaf`
  - i4h sensor simulation: `25ed548696dd1a69b51eba63fe34be8c48ce6635`
  - i4h digital twin: `d9b6e1736048a98da85e525716649ac7d1eacd6c`
- The G1 task ID is `Isaac-Velocity-Flat-G1`. Its pinned flat config starts with `lin_vel_x=(0.0, 1.0)` and defaults to `newton_mjwarp`; it also exposes `physics=physx` through `PhysxAutoCfg` with Isaac Sim PhysX and OvPhysX options. The pinned backend docs describe how the automatic selector resolves.
- Pinned Isaac Lab RL docs describe `--checkpoint pretrained` for published task/backend checkpoints. The resolver caches RSL-RL checkpoint files under `.pretrained_checkpoints/rsl_rl/` as `<task>_<physics>_<renderer>_rsl_rl.pt`, matching the guide's PhysX checkpoint search. The generated source matrix does not check the live asset store, so availability of the exact G1 PhysX artifact must be checked during the prescribed baseline evaluation.
- The repo README documents Ubuntu 22.04/24.04 and a 16 GB VRAM minimum. This host has 10 GB. The Isaac Lab release has Windows instructions, but this does not establish that the full i4h setup and the G1 workflow work natively on Windows.
- The i4h `setup.sh` uses Bash and defaults to syncing all declared project environments. It has not been run. The third-party source checkouts are read-only source snapshots; official setup patches, Python environments, simulator packages, checkpoints, and model assets have not been installed or downloaded.
- The full default setup is not compatible with the Windows host as configured: it includes `arena`, `tasks/openpi_pi0`, `tools/mimic`, `tools/dataset`, `tools/cosmos`, and `tools/annotator`, whose uv `environments` declarations list Linux only. uv documents that this setting limits the supported resolution platforms; excluding those projects would violate the full-setup rule. See [uv environment settings](https://docs.astral.sh/uv/reference/settings/#environments).

## Current status and blockers

Completed: Windows configuration checks, exact i4h release checkout, pinned source checkout verification, and read-only source inspection. The source review also confirmed the guide's `physics=physx` selector and `--checkpoint pretrained` cache path pattern.

Failed, step 3: the guide and pinned task source do not specify the G1 `measure` test contract needed to reproduce the same before/after test. The original kit is unavailable on this Windows-only start; do not invent the target test conditions, metric, or video details.

Failed, step 4: the required full i4h setup includes projects whose uv manifests restrict supported environments to Linux. Do not use a project subset, change manifests, or switch hosts to bypass this.

Not started: dependency setup, simulator launch, pretrained baseline evaluation, training, after evaluation, video recording, and comparison. No local kit files have been created and no setup command has been attempted.

The original `robot-learning-kit.zip` is not present on this Windows machine, and it must not be copied from another machine. The guide names `measure` and `video` modes but leaves their exact G1 test conditions, metrics, and recording arguments to the missing scripts. Keep this as a recorded blocker rather than creating a substitute test.

## Next action

The required full setup and exact G1 test cannot proceed under the current Windows-only and no-shortcut rules. Do not run `./setup.sh`, create substitute test scripts, or start a simulation. Keep [PLAN.md](./PLAN.md) and this file updated if new source evidence changes either blocker.
