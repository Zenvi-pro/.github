# Zenvi

**Local-first, AI-native video editing.**

Zenvi is an open-source video editor that runs on your machine — your footage, your compute, your privacy. Built-in AI agents handle the tedious parts of editing while you stay in creative control.

---

### How it works

Zenvi pairs a full non-linear editing timeline with AI agents that run locally. You edit video the traditional way — drag clips, cut, trim, add effects — or you describe what you want in plain language and let an agent do it. All processing happens on your hardware. Nothing is uploaded unless you choose to.

### What's inside

- **Timeline editor** — Unlimited tracks, keyframe animations, transitions, compositing, frame-accurate scrubbing, speed ramping, audio mixing
- **AI agents** — Media tagging, natural-language search, voice and music generation, face detection, animated educational videos (Manim), chat-driven editing
- **Multi-LLM** — Works with Ollama (fully offline), OpenAI, Anthropic Claude, and Google. Pick the model that fits your workflow and budget
- **Format support** — FFmpeg-based. Imports and exports most video, audio, and image formats. 70+ export presets including YouTube, 4K, and social media
- **Hardware acceleration** — VA-API, NVDEC, D3D9, D3D11, VideoToolbox
- **3D titles** — Blender 5.0+ integration for animated 3D title templates and effects

### Platforms

| | Format | Architecture |
|---|---|---|
| **Linux** | `.AppImage` `.deb` | x86_64 |
| **macOS** | `.dmg` | Intel, Apple Silicon |
| **Windows** | `.exe` | x86_64 |

---

### Repositories

| Repo | What it does |
|------|-------------|
| [`zenvi-core`](https://github.com/Zenvi-pro/zenvi-core) | The editor — UI, timeline, AI agents, packaging for all platforms |
| [`zenvi-backend`](https://github.com/Zenvi-pro/zenvi-backend) | Backend services for optional cloud features |
| [`flowcut-edge`](https://github.com/Zenvi-pro/flowcut-edge) | Edge-device processing pipeline |
| [`halftime`](https://github.com/Zenvi-pro/halftime) | Supporting tooling |

---

### Get started

**Download an installer** — [Latest release](https://github.com/Zenvi-pro/zenvi-core/releases/latest)

**Run from source:**
```bash
git clone https://github.com/Zenvi-pro/zenvi-core.git
cd zenvi-core
pip install -r requirements.txt
python3 src/launch.py
```

**Build docs:**
```bash
cd zenvi-core/doc && make html
```

---

### Contributing

We welcome contributions. Fork [`zenvi-core`](https://github.com/Zenvi-pro/zenvi-core), create a branch, and open a PR against `develop`.

**Report bugs:** [GitHub Issues](https://github.com/Zenvi-pro/zenvi-core/issues) or [zenvi.org/support](https://zenvi.org/support/)

---

### License

GPLv3. Zenvi builds on the work of [OpenShot](https://www.openshot.org/) and the [libopenshot](https://github.com/OpenShot/libopenshot) engine.

[zenvi.org](https://zenvi.org/) &middot; [Community](https://zenvi.org/community/) &middot; jashan@zenvi.pro
