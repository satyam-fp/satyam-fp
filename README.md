# Satyam Kumar 👋

🚀 **Chief AI Officer @ [Mixar](https://mixar.app)** | 🤖 **Building an AI-native fork of Blender**

> I build hard AI systems — then automate the path from idea to a verified release.

At Mixar, I work across 3D ML, native desktop systems, agentic backends, and GPU infrastructure. I designed and shipped the production Blender agent — past 10,000 user interactions — and my standing obsession is engineering leverage: if a workflow is slow, fragile, or repetitive, I turn it into a system.

---

## ⚙️ Current Obsession: The Automated Ship Loop

I'm building a QA harness that drives the real Mixar desktop app like a user and follows work through its agentic backend. It can click, type, drag, drop files, cross native windows, operate custom-drawn 3D interfaces, wait on agent and GPU work, and verify the result inside Blender.

- **Semantic interaction** — targets operators, properties, and custom UI surfaces instead of hard-coded screen coordinates
- **Full-system coverage** — follows real actions through desktop UI, WebSockets, agent execution, GPU jobs, and assets returning to Blender
- **State + vision** — combines machine-readable assertions with targeted screenshots, so a green test also has to look right
- **Replayable by default** — every important workflow and regression becomes an isolated scenario that can run repeatedly

The goal is a self-improving development harness that turns fragile manual QA into an automated ship loop — and unlocks up to **10× faster shipping** across one of the hardest surfaces to test: a native 3D desktop application connected to a large agentic backend.

---

## Current Projects

- **Mixie — the Blender Agent** — LangGraph supervisor + specialist lanes with in-lane self-verification, past **10,000 user interactions** in production
- **Agent Insights** — LLM-judged analytics over every agent session: reconstructed chats, session profiles, retention
- **Director** — Native C++ camera-directing workspace driving Seedance 2.5 scene-to-video
- **Automated Ship Loop** — Semantic desktop E2E, full agent/GPU execution, state assertions, and visual verification for Mixar
- **Scene Reconstruction Pipeline** — Single image → full 3D scene in Blender, using VGGT (geometry), SAM 3 (segmentation), SAM3D (per-object 3D reconstruction), MoGe (monocular geometry), and Claude VLM (semantic labeling)
- **Seam Prediction Model** — ML model for automated UV unwrapping
- **Scene-AST** — Structured scene representation for better 3D context retrieval with LLMs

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

## 🌱 What I'm Doing

- **Shipping the agent** — Evolving the production Blender agent: deterministic Classifier-v2 routing, in-lane self-verification, cross-session memory
- **Automating the ship loop** — Turning native UI, agent execution, GPU work, and visual QA into one replayable development harness
- **Building in AI** — Shipping AI/ML features at Mixar to make 3D content creation more intuitive and efficient
- **Scene Reconstruction R&D** — Combining VGGT, SAM3D, and MoGe into a unified pipeline that turns a single photo into an editable Blender scene
- **Reading papers** — 3D computer vision, mesh generation, PBR texture generation, monocular depth/geometry estimation, LLM reasoning, and agentic workflows
- **Building agents** — Making autonomous systems reliable enough to create inside a complex 3D desktop application

---

## 📫 Connect

- 🐦 **Twitter/X**: [@_satyam_ai](https://x.com/_satyam_ai)
- 📧 **Email**: [satyam@mixar.app](mailto:satyam@mixar.app)
- 🌐 **Portfolio**: [satyam-fp.github.io](https://satyam-fp.github.io)
- 🧩 **Mixar**: [mixar.app](https://mixar.app)

---

## 💡 Random Facts

- IIT Graduate
- Believe in shipping fast over perfect
- Coffee-powered

---

<p align="left">
  <sub>⚡ <em>Ship fast. Learn faster.</em></sub>
</p>

## 🛠️ Recent Velocity

<!-- RECENT-VELOCITY:START -->
- 🚀 Shipped Tachyon Sprint, a browser racing game (Rust + Bevy → WebAssembly/WebGPU) with 8-car races, ghost time trials and online private rooms. It was built mostly by agents on Tachyon, my agent-first game-dev harness, and is live on play.mixar.app.
- 🚀 Built Tachyon's multiplayer stack: 3 Rust crates (net / rooms / sync), 110 tests, and simulation that gives byte-identical results natively and in WebAssembly across 73 test vectors.
- 🔧 Cut Sprint's time-to-menu from 19.9 s to under 0.2 s and its first-visit load from 11–18 s to 2.6–5 s; static draw parts went from 2,762 to 77.
- 🚀 Shipped Patangbazi: rooftop kite fighting on phones, with sky and wind from your live local weather, tilt steering, and friend rooms with chat and voice (play.mixar.app/patangbazi).
- 🚀 Built agent pipelines that write whole 3D cars as Blender Python, judged each round by fresh agents and rendered on Daytona spot-GPU fleets. 9 cars are live at play.mixar.app/cars. Open-sourced gt-car-from-scratch (3,809-line script, 13★) and race-car-from-code (a 1.4M-triangle car from one script).
- 🔧 Built retopo-pipeline, which turns high-poly cars into 200k / 100k / 30k-triangle game LODs. All 9 cars passed every gate, for $46 of spot GPU time.
- 🚀 Merged 140 PRs in the Mixar app and backend since August: World Compiler (prompt or photo → verified 3D scene), parallel scene tabs with per-tab undo (10-tab stress test, zero cross-tab leaks), Godot + Unreal engine bridges, crash reporting with crash-safe session restore, and MCP access for outside AI assistants.
- 📚 Teaching a 354-muscle body to move with no motion capture (GPU sim + PPO). It rolls at 0.53 m/s so far; walking is next.
<!-- RECENT-VELOCITY:END -->

## 📦 Past Projects

<!-- PAST-PROJECTS:START -->

### May – Aug 2026
- 🚀 Rebuilt the Mixar Blender agent from scratch and took it to production — a LangGraph supervisor with specialist lanes (modeling, environment, texturing, terrain, generation) that classifies, plans, builds, and verifies its own 3D work in a live Blender session. Now past 10,000 user interactions.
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
