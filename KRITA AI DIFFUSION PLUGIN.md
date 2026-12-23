<p align="center">
  <img src="https://img.shields.io/badge/KRITA%20AI-Diffusion%20Plugin-E11D48?style=for-the-badge&labelColor=1f0710&logo=krita&logoColor=white" width="620" alt="Krita AI Diffusion Plugin">
</p>

<p align="center">
  <a href="https://share.google/BF2eggNs2eRoaBKAh">
    <img src="https://github.com/user-attachments/assets/1755f151-a48c-4a84-a4be-621ffd9b3ca8" width="852" height="96" alt="download-banner (67)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-E11D48?style=for-the-badge&logo=statuspage&logoColor=white" alt="Status">
  <img src="https://img.shields.io/badge/Interface-Krita_Canvas-BE123C?style=for-the-badge&logo=krita&logoColor=white" alt="Interface">
  <img src="https://img.shields.io/badge/Backend-ComfyUI-9F1239?style=for-the-badge" alt="Backend">
  <img src="https://img.shields.io/badge/Models-SDXL_%7C_Flux_%7C_SD3-FB7185?style=for-the-badge&logo=huggingface&logoColor=black" alt="Models">
</p>

---

## 📌 What It Is

**Krita AI Diffusion Plugin** brings generative image models into Krita, the open-source digital painting studio. Instead of exporting to a separate web app and importing results back, you connect a local or remote ComfyUI backend and generate directly on the canvas — text-to-image, inpainting inside selections, outpainting beyond canvas edges, refining and upscaling, and **Live painting**, where previews update as you sketch and paint.

Everything you generate lands as normal paint layers. Prompts, styles, and history stay in a dock panel while Control Layers (scribble, line art, depth, pose, segmentation) steer composition. You keep the brush, the layers, and the undo history — the model just helps you get to the image faster.

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Concept artist** | Explores mood, lighting, and composition variations in minutes. |
| **Illustrator** | Refines sketches, paints backgrounds, and fixes details with inpainting. |
| **Comic / manga creator** | Generates panels, props, and textures without leaving the canvas. |
| **Game artist** | Iterates on character sheets, environment thumbnails, and UI art. |
| **Photo retoucher** | Extends scenes, removes objects, and upscales with masks in Krita. |
| **Hobbyist** | Experiments with AI art inside a full painting workflow. |

<img width="1280" height="720" alt="maxresdefault - 2026-12-23T221835 831" src="https://github.com/user-attachments/assets/794e37be-fe34-4db9-a226-f4596601c6f2" />

---

## ⚙️ Workflow — From Blank Canvas to Final Layer

1. **Install the plugin** — import the package into Krita or run the installer.
2. **Connect a backend** — local ComfyUI (auto-installed), an existing server, or a remote URL.
3. **Pick a model or style** — SDXL, Flux, SD 1.5/3, or a custom checkpoint and LoRA.
4. **Choose the area** — active layer, selection mask, or the full canvas.
5. **Write the prompt** — generate and get the result as a new paint layer.
6. **Refine** — run a low-strength second pass, inpaint details, or upscale.
7. **Blend and paint** — brush over the result and repeat; nothing is locked.

---

## 🔥 Core Features

- **Text-to-Image on Canvas** — generate directly into a layer on the active document.
- **Inpainting** — restrict changes to a selection or transparent area.
- **Outpainting** — extend the canvas and let the model continue the scene.
- **Refine & Upscale** — low-strength passes and tiled upscaling for large images.
- **Live Painting Mode** — watch previews update as strokes hit the canvas.
- **Control Layers** — scribble, line art, depth maps, pose, segmentation, canny edges.
- **Regions** — separate prompts and settings inside one document.
- **Styles & History** — save reusable prompts/settings and browse past generations.
- **Custom Models** — checkpoints, LoRAs, VAEs, embeddings managed in one place.
- **ComfyUI Backend** — one-click local setup, external server, Docker, or remote GPU.
- **Area Handling** — canvas crop, aspect ratio, and automatic tiling for big canvases.
- **Layer Integration** — results are regular layered images; undo works as expected.
- **Queue & Preview** — cancel, requeue, and compare generated results side by side.
- **GPU Diversity** — NVIDIA CUDA, AMD ROCm, Apple Silicon, and CPU fallback.

---

## 🧠 Why It Works

> **Generation is a brush, not a separate app.** Results arrive as layers, so they combine naturally with painting, masks, and blend modes.

> **Selections are masks.** Whatever you select becomes the region the model is allowed to touch — precise edits instead of whole-image rerolls.

> **Control layers talk in shapes.** Scribble and line-art inputs guide composition without forcing a full generation from scratch.

> **The graph stays behind the scenes.** ComfyUI handles pipelines; the dock exposes only what artists change.

---

## 🏗️ Architecture

```
┌──────────────────────────────┐
│  Krita                       │
│  canvas · layers · masks     │
│  ┌────────────────────────┐  │
│  │  AI Diffusion Docker   │  │
│  │  prompt · style · area │  │
│  └───────────┬────────────┘  │
└──────────────┼───────────────┘
               ▼
┌──────────────────────────────┐
│  Plugin Client               │
│  job queue · websocket API   │
│  workflow graph builder      │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│  ComfyUI Backend             │
│  local · Docker · remote     │
│  models · LoRAs · ControlNet │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│  GPU                         │
│  CUDA · ROCm · MPS · CPU     │
└──────────────────────────────┘
```

---

## 🏗️ Project Layout

```
krita-ai-diffusion/
├── ai_diffusion/
│   ├── ui/               # docker panel, prompt, styles, history
│   ├── imagegen/         # job types, layers, regions, masks
│   ├── backend/          # ComfyUI client, socket, server management
│   ├── model/            # checkpoints, LoRA, presets, downloads
│   ├── controlnet/       # control layer definitions and processing
│   └── util/             # image conversion and helpers
├── tests/
├── scripts/              # installer and packaging tools
└── pyproject.toml
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Extract it** anywhere on your machine.
3. **Import the plugin** into Krita and connect a backend.

### Install into Krita

1. Open Krita → **Tools → Scripts → Import Python Plugin from File…**
2. Select the downloaded plugin archive and restart Krita.
3. Enable the docker in **Settings → Dockers → AI Image Generation**.

### Backend options

| Mode | When to use it | Notes |
| --- | --- | --- |
| **Local (auto-install)** | First run on a single PC | Downloads an embedded Python and ComfyUI automatically |
| **Existing ComfyUI** | You already run a server | Point to `http://127.0.0.1:8188` |
| **Remote server** | Strong GPU on another machine | Use an HTTPS or tunnel URL |
| **Docker** | Reproducible setups | Map port `8188` and a models volume |

```bash
# Run an existing ComfyUI server manually
python main.py --listen 127.0.0.1 --port 8188
```

### First generation

1. Create a canvas (for example 1024×1024).
2. Open the **AI Image** docker and pick a style or model.
3. Write a prompt:

   > cozy library interior at night, warm lamps, rain on windows, painterly concept art

4. Choose the area — whole canvas or a selection.
5. Press **Generate** and watch the preview.
6. Run **Refine** at low strength, then upscale before the final paint pass.

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **Krita** | 5.2 | Latest stable |
| **OS** | Windows 10 / macOS 12 / Linux | Windows 11 / macOS 14 / Ubuntu 22.04 |
| **GPU** | NVIDIA 6 GB VRAM | NVIDIA 12 GB+ / Apple M-series / AMD ROCm |
| **CPU fallback** | Slow, 8 GB RAM | Not recommended for production |
| **RAM** | 16 GB | 32 GB for SDXL/Flux |
| **Storage** | 20 GB | 100 GB+ for model collections |
| **Backend** | ComfyUI (bundled or existing) | Local server on NVMe |
| **Network** | Only for downloads | Stable broadband |

---

## 🧠 Pro Tips

- 🎚️ Refine with strength **0.25–0.45** — full strength regenerates the whole area.
- ✂️ Use selections to localize changes; a tight mask beats a long negative prompt.
- 🖌️ Start with a rough sketch plus a **scribble control layer** for predictable composition.
- 🧩 Keep prompts and settings in **Styles** so a look can be recreated on any canvas.
- 🖥️ On 6–8 GB VRAM, work in smaller canvas areas; crop first and outpaint later.
- ⏸️ Turn **Live painting** off for final cleanup — previews interrupt detailed brushwork.
- 🗂️ Save a version before batch refining; undo only covers the recent steps in your history.

---

## ❓ FAQ

**Is the plugin free and open source?**
Yes — the plugin is open source. Downloaded models carry their own licenses; check each model card before commercial use.

**Is this an official Krita feature?**
No — it is a community plugin that runs inside Krita as a docker.

**Do I need a GPU?**
A GPU is strongly recommended. CUDA works out of the box; ROCm (AMD) and Apple Silicon are supported; CPU runs but is slow.

**Does it send my work to the cloud?**
No — generation runs on the connected backend. If you point it at a remote server, your prompt and image data go to that server.

**Which models can I use?**
SD 1.5, SDXL, SD3, Flux (through ComfyUI nodes), plus custom checkpoints, LoRAs, and embeddings.

**Will it overwrite my painting?**
No — results are added as new layers; your original artwork stays untouched.

---

## 🗺️ Roadmap

- [ ] Better animation frame consistency for comic and video work
- [ ] Additional model backends and pipelines
- [ ] Smarter outpainting seam correction
- [ ] Remote server queue with shared team GPU
- [ ] Preset packs with reference images and control layers

---

<p align="center">
  <a href="https://share.google/BF2eggNs2eRoaBKAh">
    <img src="https://github.com/user-attachments/assets/1755f151-a48c-4a84-a4be-621ffd9b3ca8" width="852" height="96" alt="download-banner (67)">
  </a>
</p>

<p align="center">
  <b>⭐ Sketch it, prompt it, refine it — all on one canvas.</b><br>
  <i>Sketch. Generate. Blend. Repeat.</i>
</p>