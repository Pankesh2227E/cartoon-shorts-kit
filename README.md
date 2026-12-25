# Cartoon Shorts Kit (`v1.1.1.1`)

**Open-source, 100% free (MIT License) Blender Cycles + AI Agent production skill** for creating viral **2D stickman characters in lush stylized-3D worlds** (YouTube Shorts / Reels / TikTok, 9:16 vertical, 1080x1920) on **$0 free cloud GPUs** (Google Colab T4 / Kaggle T4 x2).

## Two Editions (Releases)

Download the release that matches your workflow from the **[Releases](../../releases)** page:

| Release | File | Best For |
| :--- | :--- | :--- |
| **`v1.1.1.1-manual`** | `Cartoon_Shorts_Kit_Manual_v1.1.1.1.zip` | **Real humans on their own computer** driving a local coding AI agent (**Antigravity, OpenCode, Claude Code, Cursor, Codex**) + uploading to Google Colab / Kaggle GPU manually. |
| **`v1.1.1.1-muse`** | `Cartoon_Shorts_Kit_MetaMuse_v1.1.1.1.zip` | **Meta Muse autonomous workflow** with built-in `MUSE_ORCHESTRATION.md` (2-question intake, 1-tab Colab monitoring, section-split resume, and automatic Drive cleanup). |

## What's Inside

- **Alpha-Card Stylized-3D Foliage (`scripts/foliage_kit.py` + `textures/foliage/`):** Real branching oak trunks with curved alpha-cutout leaf cards (spring/summer/autumn/winter), shared-mesh instancing (`scatter_instanced_forest`) so 6,000+ trees cost 1x BVH memory, 12-tri grass clumps (`transparent_max_bounces=24` anti-black-grass fix), star-cup daffodils, and a smooth rolling painted countryside vista hill.
- **Full-Scene Stylized Props (`scripts/world_props_kit.py`):** Low-poly rounded beveled cars & vans (clearcoat paint, glass windshields, headlights, wheels), fluffy layered sheep, drooping bluebells, plush interior armchair, and `build_forest_corridor_cam()` for unbroken opening camera pushes.
- **Selective Ink & 2D/3D Contrast (`scripts/cinematic_v2.py`):** Bold cartoon outlines stay strictly on the 2D stickmen and hero props—never muddying leaves, grass, flowers, or hills.
- **UV-Safe Instancing-Aware Budget Gate (`scripts/scene_budget_check.py`):** Gates `unique_tris <= 350,000` (not instanced duplicates) and preserves all UV maps during decimation.
- **Broadcast Narration & Captions (`scripts/voice_engine_v3.py`):** Line-by-line `edge-tts` / `kokoro` TTS with natural pauses, `-14.1 LUFS` broadcast EQ, and 1–2 word burned-in captions.
- **Zero-Stall Cloud GPU Rendering (`render_cloud_gpu.ipynb`):** Local `/tmp` rendering with per-section Google Drive sync, `SAMPLES=8` default with a 3-frame speed parachute, and instant section resume.
- **10x Token-Saver Visual Gate (`scripts/make_contact_sheet.py`):** Stitches 21 local CPU preview stills into a single labeled 3x7 contact sheet before spending GPU time.

## Quick Start

1. Download either the **Manual** or **Meta Muse** ZIP from **Releases**.
2. Unzip it into your workspace or skill directory.
3. Read `START_HERE.md` inside the folder and point your AI agent (Antigravity, OpenCode, Claude Code, or Meta Muse) at `rick-style-short/SKILL.md`.

## License

Released under the [MIT License](LICENSE) — completely free for personal and commercial use.
