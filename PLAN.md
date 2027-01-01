# Robot Skill Fine-Tuning Plan (Windows Host)

## Goal

Use the Windows machine as the sole host to build and run the G1 and Franka cube demonstrations from the procedure in this plan. For each demo, evaluate the pretrained policy, train on its weak spot while retaining the old practice cases, repeat the same evaluation, and make a side-by-side video.

The original instructions target Ubuntu and Bash. This plan honors the request to work in Windows: use native Windows Isaac Sim/Isaac Lab where compatible, and check or adapt the kit's shell scripts before installing the full dependency set. WSL is not part of this plan.

## Status key

- **Not started** — work has not begun.
- **In progress** — work has begun but the pass condition is not met.
- **Complete** — verified or finished.
- **Failed** — attempted and did not pass; record the error and next action.

**Overall status: In progress.** Windows preflight and read-only repository/source inspection have started. The requested i4h release and its pinned task sources are checked out. No package setup, simulator install, demo kit creation, or demo run has started.

## Configuration and current status

| Item | Planned value / source | Status | Notes |
| --- | --- | --- | --- |
| Execution host | Windows 11 Pro, build `26300`, AMD64 | **Complete** | Checked on this machine. Work remains Windows-only; WSL and another computer are out of scope. |
| Workspace for repository | `D:\Robot\isaac-for-healthcare` | **Complete** | Main repo is checked out here from `D:\Robot`. |
| Repository release | `i4h-workflows`, tag `v0.10.0`, commit `4759a588f5d948ee5868a63b597c268861009e85` | **Complete** | `git describe --tags --exact-match` and `git rev-parse HEAD` verified the release; root checkout is clean. |
| Isaac Lab pin | Commit `0e073af84d22439a71dcbb5078d37e354673c058` | **Complete** | Pinned source checkout verified under `third_party\IsaacLab-0e073af`. It has not been installed or patched by the official setup. |
| Isaac Sim target | `6.2.0.0` | **Complete** | Declared by the v0.10.0 repo; not installed or launched. |
| Additional pinned source checkouts | IsaacLab-Arena, LeIsaac, i4h physics, sensor simulation, digital twin | **Complete** | Exact commits are recorded in the read-only source scan below. These are source-only checkouts, not installed dependencies. |
| Host GPU | NVIDIA GeForce RTX 3080, 10,240 MiB | **Complete** | Latest full `nvidia-smi`: 1,217 MiB used and 9,023 MiB free; only desktop/GUI processes listed, no simulator or training process. Below the i4h README's 16 GB Isaac Sim minimum. Recheck before each demo. |
| NVIDIA driver | `616.64` currently installed | **Complete** | Latest `nvidia-smi` check. Keep the existing driver; do not downgrade to the Linux driver version in the guide. Isaac Sim 6.2 lists Windows `595.97` as tested; Isaac Lab 3.0 lists Windows `580.88` or newer. Run the Isaac Sim compatibility checker before training. [Isaac Sim requirements](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/requirements.html), [Isaac Lab 3.0 requirements](https://docs.nvidia.com/isaaclab/3.0/isaac-lab/installation). |
| Free disk | `D:` drive | **Complete** | `109.3 GiB` free after checking out the source repos; the guide asks for about `100 GB`. Recheck before dependency installation because setup and model/asset caches also use disk. |
| System RAM | `31.9 GiB` | **Complete** | Observed on this machine. |
| Git | Git for Windows `2.56.1` | **Complete** | `git --version` succeeded. |
| `uv` | Required by the repo setup | **Not started** | Not found on PATH. Do not start setup until the Windows compatibility gate is resolved. |
| Python | Setup-managed Python 3.11/3.12 | **Not started** | No usable Python installation found; `python` and `python3` resolve only to WindowsApps aliases. The repo says `uv` installs per-project Python versions. |
| Git Bash | `C:\dev\Git\bin\bash.exe` | **Complete** | Present, but Bash availability alone does not make Linux-only setup work on Windows. |
| Windows long paths | Isaac Lab Windows docs require `LongPathsEnabled=1` before cloning | **Not started** | Checked value is `0`. No registry or machine setting has been changed. The source clones are already present; follow the Windows prerequisite before further setup. |
| Local demo kit | Create under `D:\Robot\robot-learning\kit` from this guide | **Not started** | The original `robot-learning-kit.zip` is not available on this Windows machine, and the user requires starting here without copying from a Mac or other machine. The precise script/checkpoint details still need to be established from the guide and pinned sources. |
| G1 task | `Isaac-Velocity-Flat-G1` | **Complete** | Task ID and base configuration found in the pinned Isaac Lab source. |
| G1 physics backend | PhysX, as required by the guide | **In progress** | Pinned G1 flat config explicitly sets `self.sim.physics.default` to `newton_mjwarp`. The intended PhysX override for this task must be established before making the local kit; do not silently alter the config. |
| G1 training range | `lin_vel_x=[0.0, 3.0]` | **In progress** | Pinned flat task starts at `(0.0, 1.0)`. The guide specifies the extended range and keeping old cases in practice, but the unavailable kit leaves the exact mixed distribution and training settings unresolved. |
| Franka task | `IsaacContrib-Lift-Cube-Franka` | **Complete** | Task ID found in pinned Isaac Lab source. Franka config selects the PhysX asset variant. |
| Cube weak spot | Far-corner positions using `pose_range.x` and `pose_range.y` | **In progress** | Pinned base ranges are x `(-0.1, 0.1)` and y `(-0.25, 0.25)`. The guide does not specify the exact far-corner coordinates or the exact mixture with the original distribution; do not guess these. |
| Pretrained checkpoints and exact evaluation settings | As used by the supplied kit | **Not started** | The kit is unavailable here. Exact checkpoint file/source, evaluation arguments, and success metric have not yet been established from the supplied guide and pinned sources. |
| Expected G1 clip | `kit/g1/compare/g1_before_after.mp4` | **Not started** | Expected output path from the guide. |
| Expected cube clip | `kit/cube/compare/cube_before_after.mp4` | **Not started** | Expected output path from the guide. |

## Repository and task source scan (read-only)

**Status: Complete for source inspection.** No project environments, simulator packages, pretrained checkpoints, or model assets have been installed or downloaded. The main checkout is at `D:\Robot\isaac-for-healthcare`; the pinned source repositories below are present beneath its `third_party` directory. These were fetched to the exact pins for inspection only. The normal `third_party/setup.sh` patches, LFS assets, Python environments, and full `./setup.sh` have not been run.

| Source checkout | Verified commit | What it supplies / scan result |
| --- | --- | --- |
| `i4h-workflows` | `4759a588f5d948ee5868a63b597c268861009e85` (`v0.10.0`) | README describes i4h clinical workflows and the setup stack. It lists Ubuntu 22.04/24.04 and a 16 GB VRAM minimum; its workflow catalog is not the exact G1 velocity-run or Franka cube-lift demo in this guide. |
| `IsaacLab-0e073af` | `0e073af84d22439a71dcbb5078d37e354673c058` | Contains both matching generic RL task families. G1 flat task is registered as `Isaac-Velocity-Flat-G1`, starts with `lin_vel_x=(0.0, 1.0)`, and sets the default backend to Newton MJWarp. Franka cube task is registered as `IsaacContrib-Lift-Cube-Franka`; its base object reset ranges are x `(-0.1, 0.1)`, y `(-0.25, 0.25)`, and its Franka asset Physics variant is `physx`. |
| `IsaacLab-Arena-67f5b19` | `67f5b19fd604859fecbe1aa91a6361b815e80f5c` | i4h's Isaac Lab workflow runtime dependency. |
| `leisaac-cd61a20` | `cd61a20c75f7b72c347538089602201349af6dc8` | Pinned LeIsaac source dependency. |
| `i4h-physics-simulation` | `fbbf6cf84f4babd663cae0b77aa2d46e5d02acaf` | i4h numerical/physics simulation source dependency. |
| `i4h-sensor-simulation` | `25ed548696dd1a69b51eba63fe34be8c48ce6635` | i4h sensor simulation source dependency. |
| `i4h-digital-twin` | `d9b6e1736048a98da85e525716649ac7d1eacd6c` | i4h digital twin source dependency. |

The repo's `setup.sh` defaults to syncing every declared project environment and the third-party setup contains source patches in addition to checkouts. Keep following the guide's full setup if a Windows-compatible route is established; do not prune projects to make the install easier. The i4h repo documents Ubuntu hosts, while the user's run target is Windows, so the exact native Windows path remains an unresolved compatibility gate.

Task source locations for audit:

- G1 registration/config: `D:\Robot\isaac-for-healthcare\third_party\IsaacLab-0e073af\source\isaaclab_tasks\isaaclab_tasks\core\velocity\config\g1\__init__.py` and `flat_env_cfg.py`.
- Franka registration/config: `D:\Robot\isaac-for-healthcare\third_party\IsaacLab-0e073af\source\isaaclab_tasks\isaaclab_tasks\contrib\lift\config\franka\__init__.py` and `joint_pos_env_cfg.py`; base cube reset ranges are in `contrib\lift\lift_env_cfg.py`.

## Working locations and command roots

Keep the repository checkout and the custom demo kit in separate folders. Paths below are on the Windows `D:` drive:

| Purpose | Absolute path | Relative path / commands run here |
| --- | --- | --- |
| Current planning workspace | `D:\Robot\robot-run-experiment-sim` | Current directory for this `PLAN.md`. From here, the i4h checkout is `..\isaac-for-healthcare`. |
| i4h repository checkout | `D:\Robot\isaac-for-healthcare` | `..\isaac-for-healthcare` relative to this workspace. Run repository setup, `git`, and repo validation commands from this directory. |
| Local demo kit root | `D:\Robot\robot-learning\kit` | Create the G1 and cube scripts on this Windows machine. Run whole-demo commands from here so `g1\` and `cube\` resolve correctly. Logs `g1.log` and `cube.log` will be written here. |
| G1 step-by-step directory | `D:\Robot\robot-learning\kit\g1` | Run individual G1 `ev`/`train`/`compare` commands from here. |
| Cube step-by-step directory | `D:\Robot\robot-learning\kit\cube` | Run individual cube `ev`/`train`/`compare` commands from here. |

Do not run `./setup.sh` from the planning workspace or the kit directory. It belongs to `D:\Robot\isaac-for-healthcare`; it has not been run. Do not run `g1/run_all.sh` or `cube/run_all.sh` from the repository root; those commands belong to the kit root, which has not been created yet. Run setup only after the compatibility gate passes.

## Compatibility gate

**Status: In progress.** The source review established that i4h v0.10.0 documents Ubuntu 22.04/24.04, not Windows, and lists 16 GB VRAM as the Isaac Sim minimum. Its setup flow is Bash and syncs every declared environment by default. Isaac Lab 3.0 documentation lists Windows 11 x64 support, but that does not establish that the full i4h setup, Newton/PhysX task mix, or the unavailable custom kit works unchanged on Windows. This host has 10 GB VRAM. No dependencies have been installed and no compatibility command has been attempted.

Before large downloads, establish a Windows-native route for the pinned simulator, task trainer, pretrained checkpoint retrieval, evaluation, and video generation. Use Git for Windows Bash only for scripts whose commands, dependencies, and paths are compatible with Windows. If the kit's orchestration needs a PowerShell translation, preserve command order, arguments, environment values, settings, and effects. Do not silently switch to WSL, alter the release pin, change task/backend settings, or start a Linux-only setup. If the source and exact guide cannot establish the required behavior, keep the dependent step **Not started**; if an approved compatibility attempt fails, mark it **Failed** and record the blocker.

Sources: [i4h v0.10.0 README](https://github.com/isaac-for-healthcare/i4h-workflows/blob/v0.10.0/README.md), [v0.10.0 release](https://github.com/isaac-for-healthcare/i4h-workflows/releases/tag/v0.10.0), [pinned third-party setup](https://github.com/isaac-for-healthcare/i4h-workflows/blob/v0.10.0/third_party/setup.sh), [Isaac Lab 3.0 installation](https://docs.nvidia.com/isaaclab/3.0/isaac-lab/installation).

## Execution rule: follow the plan and supplied guide

- Follow the documented order, working directories, versions, commands, flags, checkpoint roles, physics backend, evaluation procedure, and output paths. Do not skip setup, baseline evaluation, training, after evaluation, video recording, or comparison.
- Since the original custom scripts are unavailable here, create local scripts that implement only the sequence and settings stated in the supplied guide. Resolve unspecified values from the exact pinned source/configuration; do not guess, substitute a different task, or change the experiment. If a required detail cannot be established, stop at that step and record what is missing.
- Do not change experiment settings, test conditions, checkpoints, training ranges, or scripts to make a run finish sooner or appear successful. Keep the before and after evaluations identical.
- For G1, add the specified `lin_vel_x=[0.0,3.0]` practice while retaining the original cases. For the cube, add the far-corner positions while retaining the original cases. Keep `physics=physx`.
- The guide's `ROBOTS=1024` setting is an OOM contingency only. Use it only after an observed out-of-memory failure, record it in the run notes, and do not reduce the count further or make other unlisted changes without approval.
- On Windows, a shell-to-PowerShell translation is acceptable only when Windows requires it and it preserves the same command order, arguments, environment values, working directories, and effects. Do not change the experiment to fit a shortcut. If a required behavior cannot be preserved, stop and report the issue before changing the method.
- If a command fails, mark that step **Failed**, preserve its log and error, and report what happened. Do not silently alter settings or rerun changed commands to produce a passing result; reruns must use the documented settings or an approved, recorded change.

## Detailed steps

### 1. Preflight the Windows machine

**Status: In progress — system, GPU, driver, disk, Git, and Git Bash checked; `uv` is absent and long paths are disabled.**

1. Confirm this is Windows 11 x64. **Checked:** Windows 11 Pro build `26300`, AMD64.
2. In PowerShell, check free space on `D:` and confirm at least 100 GB is available before starting large downloads. **Checked:** 109.3 GiB free after the source checkouts.
3. Run `nvidia-smi`. Record GPU name, total/used/free VRAM, driver version, and processes using the GPU. **Latest check:** RTX 3080, 10,240 MiB total, driver `616.64`, 1,217 MiB used, 9,023 MiB free; only Windows desktop/GUI processes are listed. Repeat immediately before training to record active GPU processes.
4. Check `git --version`, `uv --version`, and whether Git for Windows Bash is installed. **Checked:** Git `2.56.1`; `uv` not found; Git Bash at `C:\dev\Git\bin\bash.exe`. The pinned Isaac Lab Windows instructions require long-path support before cloning. **Checked:** `LongPathsEnabled=0`; it has not been changed. The official instruction is in `third_party\IsaacLab-0e073af\docs\source\isaaclab\installation.rst`.
5. Record system RAM and available storage. **Checked:** 31.9 GiB RAM. Do not install or downgrade a driver based only on the guide; first compare the observed version with the pinned software requirements.

**Pass condition:** Windows version, GPU, driver, free VRAM, disk space, RAM, Git, `uv`, Git Bash, and long-path state are recorded. The observations are recorded; preflight remains **In progress** until required tooling and path compatibility are resolved without changing the machine outside the agreed Windows plan.

### 2. Clone the exact i4h release

**Status: Complete**

The exact v0.10.0 checkout already exists at `D:\Robot\isaac-for-healthcare`. Do not clone over it or repeat the download. `git checkout v0.10.0` has been run in this repository; `git describe --tags --exact-match` reports `v0.10.0`, `git rev-parse HEAD` reports `4759a588f5d948ee5868a63b597c268861009e85`, and the working tree is clean. The six additional pinned source checkouts are listed under “Repository and task source scan.”

For a read-only recheck from PowerShell:

```powershell
Set-Location D:\Robot\isaac-for-healthcare
git checkout v0.10.0
git describe --tags --exact-match
git rev-parse HEAD
git -C .\third_party\IsaacLab-0e073af rev-parse HEAD
```

**Repository command root:** `D:\Robot\isaac-for-healthcare` (Git Bash equivalent: `/d/Robot/isaac-for-healthcare`). Setup is not the next command until the Windows compatibility gate passes.

**Pass condition:** Met for the source checkout and verified pins. Package/setup status remains tracked by steps 4–5.

### 3. Create the local Windows demo kit from the supplied procedure

**Status: Not started**

1. Create `D:\Robot\robot-learning\kit\g1` and `D:\Robot\robot-learning\kit\cube` on this Windows machine. All working files and generated outputs stay on this machine.
2. Use the supplied guide as the specification for the local scripts: `env`, `ev`, `train`, `compare`, and `run_all` for each demo. Preserve the same phase order, checkpoints, measurement/video modes, Physics setting, training ranges, and output paths.
3. Find any values the guide does not state (such as the exact Isaac Lab task IDs, pretrained checkpoint URLs, or evaluation arguments) in the pinned Isaac Lab/i4h source and configuration. Record the source for each value.
4. Do not invent a missing task, checkpoint, test condition, seed, or success criterion. If the exact intended value cannot be established from the supplied guide or pinned source, mark this step **Failed** with the missing detail and report it before continuing.
5. Implement the local orchestration so it runs the same steps and writes the guide's logs and comparison videos. Use Windows-compatible shell/PowerShell syntax only as an execution translation; preserve command order, settings, and effects.
6. Keep the whole-demo working directory at `D:\Robot\robot-learning\kit`. For step-by-step runs, use `D:\Robot\robot-learning\kit\g1` or `D:\Robot\robot-learning\kit\cube`.

**Pass condition:** Both local demo folders contain scripts implementing the documented sequence, every non-obvious setting has a pinned-source reference, and the Windows execution commands are documented. Before creating scripts, establish the G1 PhysX override, exact pretrained checkpoint source, evaluation arguments/metric, and cube far-corner range plus baseline/practice mixture from the supplied guide or pinned source. If a value is unavailable, do not invent it; record the blocker and stop before running that demo.

### 4. Resolve Windows setup compatibility before installing dependencies

**Status: In progress — pinned source and setup scripts inspected; Windows support and the G1 PhysX path remain unresolved.**

1. **Done for source review:** from `D:\Robot\isaac-for-healthcare`, inspected the tagged README, `setup.sh`, third-party pins, and relevant Isaac Lab task configs. The repository documents Ubuntu 22.04/24.04 only; its setup defaults to syncing all component environments and applies source patches.
2. **Not run:** do not execute the full `./setup.sh` until the native Windows path is established. Do not prune or replace setup components to save time, disk, or downloads.
3. Determine whether Isaac Sim 6.2, the pinned Isaac Lab commit and task backends, the checkpoint downloader, and video path work on this native Windows host. Git Bash alone is not evidence of Linux dependency availability.
4. If Windows requires a shell translation, keep command order, arguments, environment values, paths, and effects identical. Do not make a behavior-changing wrapper or config edit.
5. Record any dependency that cannot run natively on Windows. If source review cannot establish an exact compatible path, stop here with the gate unresolved. If an approved compatibility attempt fails, mark it **Failed** and record the error before downloading the rest of the stack.

**Pass condition:** A documented Windows-native dependency path exists for both demos, including simulator, trainer, checkpoint evaluation, and video generation, with the guide's exact PhysX requirement. This condition is not met yet.

### 5. Install the required dependencies

**Status: Not started — depends on step 4 passing**

1. Verify Git and `uv` from the Windows preflight.
2. If the compatibility gate passes, open Git Bash at `/d/Robot/isaac-for-healthcare` and run the guide's exact command: `./setup.sh`. Do not run this Bash command in PowerShell. Do not start it until step 4 establishes that its dependencies work on Windows.
3. Let the pinned setup select its Python environments and install the dependencies and third-party checkouts it specifies. Do not omit components or substitute versions to save time or disk.
4. Confirm the resulting Isaac Sim and Isaac Lab versions/pins against the guide.
5. Let the kit's prescribed evaluation download the pretrained checkpoint and assets. Do not substitute another checkpoint or source.
6. Capture setup output and recheck free disk space when setup finishes.

**Pass condition:** Required Python environments, simulator, checkpoints, and assets are present, and their versions match the pinned configuration.

### 6. Extract/configure the kit and smoke-check the simulator

**Status: Not started — depends on steps 3–5 passing**

1. From `D:\Robot\robot-learning\kit`, set the locally created scripts' expected repository and simulator paths in their Windows-compatible environment configuration.
2. Confirm both G1 and cube tasks select `physics=physx`; do not use a backend that triggers the `soft_contact_margin` failure noted in the guide.
3. Run the Windows `isaac-sim.compatibility_check.bat` and record its report. If it reports a driver or hardware issue, record the result before changing the driver.
4. Launch Isaac Sim and confirm it opens with the installed GPU. This is only a simulator startup check, not a task evaluation; do not change the demo's environment count or count this as a baseline result.
5. Note that the first video in the prescribed demo can take several minutes. Check logs for continued progress before treating the delay as a hang.

**Pass condition:** The compatibility checker completes and Isaac Sim opens. Run task evaluation and recording only in the prescribed demo sequence.

### 7. Check GPU availability before each demo

**Status: Not started — repeat before G1 and cube**

1. Run `nvidia-smi` immediately before starting a demo.
2. Confirm there is enough free VRAM and no other training or simulator job is using the GPU.
3. Run only one demo at a time. Do not start cube training until G1 has finished and its outputs are saved.

**Pass condition:** GPU use is recorded and no competing training job is running.

### 8. Run the G1 weak-spot demo

**Status: Not started — depends on steps 3–7 passing**

**Whole-demo working directory:** `D:\Robot\robot-learning\kit`. The intended sequence is pretrained measurement, fine-tuning, the same measurement after training, before/after video recording, and comparison. First check that `g1/run_all.sh` performs exactly these steps. Run the supplied orchestrator if it is compatible; otherwise run the checked Windows equivalents one at a time.

In Git Bash, the guide's whole-demo command is run from that kit root:

```bash
bash g1/run_all.sh 2>&1 | tee g1.log
```

If using a PowerShell wrapper, keep the same working directory and write output to `g1.log` there.

For step-by-step troubleshooting, change directory to `D:\Robot\robot-learning\kit\g1` first. The following logical sequence is from the guide and must be adapted to the inspected kit paths:

1. In `kit\g1`, evaluate `before` using the pretrained checkpoint in `measure` mode. Allow the script to download the checkpoint if it is not cached. Save the baseline metrics and log.
2. Train with PhysX and the G1 practice range `lin_vel_x=[0.0,3.0]`. Keep the original practice range mixed into training so the policy retains its previous walking skill.
3. Locate the newest `logs\rsl_rl\...\model_*.pt` checkpoint using numeric ordering, not a fragile alphabetical sort. Locate the pretrained PhysX checkpoint under `.pretrained_checkpoints`.
4. Evaluate `after` with the newly trained checkpoint in the same `measure` mode and same test settings as step 1. Save the post-training metrics and log.
5. Record the `before` video using the pretrained checkpoint and the `after` video using the new checkpoint.
6. Run the comparison script to create `kit\g1\compare\g1_before_after.mp4`.
7. If GPU memory runs out, stop and preserve the error. Only then use the guide's documented `ROBOTS=1024` fallback if the kit supports it; record this setting and make no further unlisted reductions.

For a full run, change back to `D:\Robot\robot-learning\kit` and capture terminal output in `g1.log` with `Tee-Object` or the compatible Git Bash `tee`. Keep the terminal session open; `tmux` is Linux-only and is not used in this Windows plan. Allow about one hour as an estimate. The run is complete only when it prints `ALLDONE` and the comparison MP4 exists.

**Pass condition:** Baseline and after measurements are recorded, both videos use the intended checkpoints, `ALLDONE` is printed, and the comparison MP4 exists.

### 9. Run the Franka cube weak-spot demo

**Status: Not started — depends on G1 completion and steps 3–7 passing**

**Whole-demo working directory:** `D:\Robot\robot-learning\kit`.

In Git Bash, the guide's whole-demo command is run from that kit root:

```bash
bash cube/run_all.sh 2>&1 | tee cube.log
```

If using a PowerShell wrapper, keep the same working directory and write output to `cube.log` there.

For step-by-step troubleshooting, change directory to `D:\Robot\robot-learning\kit\cube` first.

1. Confirm G1 has exited and its logs and MP4 are saved. Run `nvidia-smi` again before cube.
2. Evaluate the pretrained cube task in `before` / `measure` mode. Save baseline metrics and log.
3. Train with PhysX, adding the far-corner cube positions through the kit's `pose_range.x` and `pose_range.y` settings. Keep the old cube position distribution mixed into practice.
4. Locate the newest training checkpoint and the pretrained PhysX checkpoint using the kit's expected paths.
5. Evaluate the new checkpoint in the same `after` / `measure` setup used for the baseline comparison.
6. Record before and after videos with their corresponding checkpoints and produce `kit\cube\compare\cube_before_after.mp4`.
7. If GPU memory runs out, stop and preserve the error. Only then use the guide's documented `ROBOTS=1024` fallback if the kit supports it; record this setting and make no further unlisted reductions.

Capture output in `cube.log`. Allow about one hour as an estimate. Wait several minutes for the first video if logs show progress. The run is complete only when it prints `ALLDONE` and the comparison MP4 exists.

**Pass condition:** Baseline and after measurements are recorded, both videos use the intended checkpoints, `ALLDONE` is printed, and the comparison MP4 exists.

### 10. Final artifact and configuration review

**Status: Not started — depends on steps 8–9 passing**

1. From `D:\Robot\robot-learning`, verify `kit\g1\compare\g1_before_after.mp4` and `kit\cube\compare\cube_before_after.mp4` are playable and show side-by-side comparisons.
2. Verify `g1.log` and `cube.log` contain `ALLDONE` and no later error invalidated the run.
3. Record the pretrained checkpoint, final training checkpoint, robot count, physics backend, training range/pose range, and evaluation settings used for each run.
4. Update each step's status in this file and note any deviations or memory reductions.

**Pass condition:** Both clips, logs, checkpoints, and final settings are accounted for.

## Status update rule

Update a step to **In progress** when work starts, **Complete** only after its pass condition is met, and **Failed** when an attempted command errors. If a prerequisite is missing, leave the step **Not started** and record the missing prerequisite. Add the command/error and next action so the plan remains a useful run record.
