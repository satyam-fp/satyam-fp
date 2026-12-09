# Satyam Kumar

**Head of AI @ [Mixar](https://mixar.app)** · founding team (joined pre-funding; now $140K ARR and 16,000+ users) · Bengaluru

I architect production agents and build the evals that measure them. Mixar's agent has run **61,490 turns for 5,380+ users** (Jul–Dec 2026, median $0.22 and 88 s per turn); blind-judged routing on production traffic cut wrong destinations from **22.4% to 4.2%**. I conceived **Tachyon**, a game engine built for agents, where **274 agents** built a browser racing game and two test games in ten days, held to judges that never saw the code they scored.

---

## Current work

- **Mixar's production agent** — LangGraph supervisor and specialist lanes driving a live Blender session; routing v2 scored against blind-judged gold; in-lane verification; LLM-judged review of every session (Agent Insights)
- **Tachyon** — agent-first game engine on Bevy; [Tachyon Sprint](https://play.mixar.app) is live
- **Cars built by code** — agents write whole 3D cars as Blender Python, judged each round; method open-sourced in [gt-car-from-scratch](https://github.com/satyam-fp/gt-car-from-scratch)
- **Learn to Move** — a 354-muscle body learning to move with no motion capture (GPU sim + PPO)

---

## 🛠 Tech Stack

**ML & 3D**
<p>
  <img src="https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/-Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/-Computer%20Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/-3D%20Vision-FF6F00?style=flat-square" />
  <img src="https://img.shields.io/badge/-Diffusion%20Models-8A2BE2?style=flat-square" />
  <img src="https://img.shields.io/badge/-Segmentation-00897B?style=flat-square" />
  <img src="https://img.shields.io/badge/-Blender-F5792A?style=flat-square&logo=blender&logoColor=white" />
  <img src="https://img.shields.io/badge/-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" />
</p>

**Engineering**
<p>
  <img src="https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/-WebSockets-010101?style=flat-square" />
  <img src="https://img.shields.io/badge/-E2E%20Automation-2E8B57?style=flat-square" />
  <img src="https://img.shields.io/badge/-Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" />
</p>

---

## 📫 Connect

- 🐦 **Twitter/X**: [@_satyam_ai](https://x.com/_satyam_ai)
- 📧 **Email**: [satyam.kr1501@gmail.com](mailto:satyam.kr1501@gmail.com)
- 🌐 **Portfolio**: [satyam-fp.github.io](https://satyam-fp.github.io)
- 🧩 **Mixar**: [mixar.app](https://mixar.app)

---

## 🛠️ Recent Velocity

<!-- RECENT-VELOCITY:START -->
- 🚀 Shipped Tachyon Sprint, a browser racing game (Rust + Bevy → WebAssembly/WebGPU) with 8-car races and ghost time trials, live on play.mixar.app and public within a week of its first commit. It was built on Tachyon, the agent-first game engine I conceived: 274 agents in ten days built it and two test games, including judges that never saw the code they scored.
- 🔧 Cut Sprint's time-to-menu from 19.9 s to under 0.2 s and its first-visit load from 11–18 s to 2.6–5 s; static draw parts went from 2,762 to 77.
- 🚀 Shipped Patangbazi: rooftop kite fighting on phones, with sky and wind from your live local weather, tilt steering and friend rooms (play.mixar.app/patangbazi).
- 🚀 Built agent pipelines that write whole 3D cars as Blender Python, judged each round by fresh agents and rendered on Daytona spot-GPU fleets. 9 cars are live at play.mixar.app/cars. Open-sourced gt-car-from-scratch (3,809-line script, 13★) and race-car-from-code (a 1.4M-triangle car from one script).
- 🔧 Built retopo-pipeline, which turns high-poly cars into 200k / 100k / 30k-triangle game LODs. All 9 cars passed every gate, for $46 of spot GPU time.
- 🚀 Merged 140 PRs in the Mixar app and backend since August: World Compiler (prompt or photo → verified 3D scene), parallel scene tabs with per-tab undo (10-tab stress test, zero cross-tab leaks), Godot + Unreal engine bridges, crash reporting with crash-safe session restore, and MCP access for outside AI assistants.
- 📚 Teaching a 354-muscle body to move with no motion capture (GPU sim + PPO). It rolls at 0.53 m/s so far; walking is next.
<!-- RECENT-VELOCITY:END -->

## 📦 Past Projects

<!-- PAST-PROJECTS:START -->

### May – Aug 2026
- 🚀 Rebuilt the Mixar Blender agent from scratch and took it to production — a LangGraph supervisor with specialist lanes (modeling, environment, texturing, terrain, generation) that classifies, plans, builds, and verifies its own 3D work in a live Blender session. (By Dec 2026: 61,490 turns from 5,380+ users.)
- 🚀 Shipped Classifier v2: the LLM extracts typed facts, a deterministic resolver owns routing — reviewable, unit-testable, and validated in shadow mode against prod traffic before the switch.
- 🚀 Built in-lane verification: deterministic geometry checks → geometric gate → VLM judge with bounded fix loops, so lanes catch floating, misplaced, or mis-scaled geometry before the user sees it.
- 🚀 Built Agent Insights: an analytics product over every agent session — turn-aware trace decoding, reconstructed chats, LLM-judged sentiment and session profiles, retention analytics, and a team review workflow.
- 🚀 Shipped Director: a native C++ camera-directing workspace (draggable timeline, camera gates, handheld noise, trajectory overlay) driving Seedance 2.5 scene-to-video — clay renders steer the generated camera.
- 🚀 Landed Gaussian-splat worlds: World Labs (Marble) generation through the platform queue + native 3DGS rendering in the app (.spz / 3DGS .ply, render-ready cameras).
- 🔧 Hardened production: task-wide ECS protection so deploys can't kill live turns, WebSocket keepalive fixes, Redis-backed cancellation with explicit reasons, and a perf sweep from single-query credit gating to GPU-queue wake-on-submit.
- 📚 Went deep on Blender's C++ internals (DNA/RNA/BKE, custom editor spaces, GPU immediate-mode drawing) and LangGraph checkpoint/interrupt semantics at production scale.

### Aug 2026
- 🚀 Built a semantic GUI QA harness that drives the real Mixar desktop app end to end: native and temporary windows, custom-drawn Blender surfaces, agent turns, GPU jobs, and generated assets returning to the scene.
- 🔧 Combined real clicks, typing, drags, and file drops with state assertions and targeted screenshots; isolated every scenario behind a clean reload so failures are replayable instead of contaminating the next test.
- 🚀 Built a 3D-to-video pipeline on top of LTX-2 (22B open-weight video diffusion). Blender renders depth + cryptomatte + a first-frame style anchor; the runner stacks IC-LoRA adapters and generates per shot. Geometry and camera come from the 3D scene; material and light come from the prompt. ~80s per 5s clip on a single RTX 6000.
- 🔧 Tuned the baseline empirically: mapped which LoRA stacks help vs. degrade the 22B distilled checkpoint, identified the 128-divisible resolution constraint (compound stride through VAE, IC-LoRA reference downscale, and patchifier), found the 121-frame single-clip coherence ceiling, and debugged attention-mask semantics that were wiping out background geometry.


### Apr 2026
- 🚀 Built a self-scaling GPU orchestration layer — spin up any number of GPU VMs and they auto-register, advertise services, and start receiving routed workloads with zero frontend or backend deploys. Routes 6 GPU services across 6–22 GB VRAM budgets with 4 priority levels. Think Kubernetes-lite for GPU inference.
- 🚀 Built a real-time GPU fleet dashboard from scratch with per-worker health tracking, job lifecycle metrics, and live queue stats across all 6 services.
- 🔧 Implemented VRAM-aware job dispatching on a 2s loop with 3-attempt exponential backoff (5s–120s), dead-letter queue for credit refunds, and timeout handling for stuck jobs.
- 🔧 Optimized queue throughput by pipelining 8 Redis ops per stats query and batch-loading jobs via MGET. Fixed race conditions in GLB uploads and hardened reliability with duplicate completion prevention and automatic pruning of offline workers.

### March 2026
- [Shipping] Built SeamNet, a GNN-based edge classifier for seam prediction on 3D meshes using PyG TransformerConv — achieved 96.4% train F1 on 72 meshes.
- [Shipping] Scaled training to 38k objects over 100k steps, reaching 0.600 val F1 and 0.618 test F1 across 776 unseen meshes.
- [Learning] Explored PyTorch Geometric's TransformerConv with learned edge projections for mesh-based classification tasks.
- [Refining] Eliminated NaN instabilities in training by adding edge projection normalization and switching to BCEWithLogitsLoss on raw logits.
- [Refining] Tuned generalization with regularization experiments (dropout, weight decay, connectivity loss) and added mixed precision support.

### Feb 2026
- [Shipping] Built a complete AI Scene Creation Pipeline (VGGT → SAM3 → VLM → Blender) that converts single images into full 3D blockout scenes.
- [Shipping] Integrated SAM3D for 3D object reconstruction and MoGe for monocular depth estimation into the scene pipeline.
- [Learning] Adopted SAM3D (PyTorch3D convention) and MoGe for geometry-aware 3D reconstruction from 2D images.
- [Refining] Fixed EXIF orientation handling, improved ground plane detection with a hybrid camera-extrinsics approach, and resolved multi-frame segmentation for non-overlapping inputs.

### Feb 2026
- 🚀 Shipped end-to-end scene reconstruction using SAM3D — single image to full 3D Blender scene with per-object mesh recovery, pose estimation, and semantic labeling via Claude VLM.
- 🚀 Integrated MoGe monocular geometry estimation into the pipeline, enabling pointmap sharing across models and eliminating redundant depth computation.
- 📚 Adopted SAM3D's PyTorch3D coordinate conventions and voxel-based shape representation, wiring up a multi-model inference stack (MoGe + DiNO ViT-L + diffusion) on Blackwell GPU.
- 🔧 Added depth map debug visualizations, streamlined the Makefile, and implemented `--frames` parameter parsing for selective multi-frame processing.

### Feb 2026
- 🚀 Released gh-profile-updater — a Claude Code plugin that generates impact-driven GitHub profile READMEs from git activity, with automated PR creation and velocity archiving.
- 🚀 Built auto-clone support so the plugin works without a pre-existing local copy of the profile repo.
- 🔧 Hardened plugin schema and marketplace metadata for reliable discovery and installation.
<!-- PAST-PROJECTS:END -->

<!---
satyam-fp/satyam-fp is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
