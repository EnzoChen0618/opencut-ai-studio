# OpenCut AI Studio 🎬

OpenCut AI Studio is a high-fidelity web prototype for a next-generation
AI-powered video generation and non-linear editing studio.

It explores how an **AI Orchestrator** can unify story planning,
AI video generation (T2V / I2V), and professional timeline editing
into a single creative workflow.

---

## ✨ Key Features

### 🧠 AI Orchestrator
- Conversational control via natural language prompts
- Visual node-based workflow from storyboard to generation
- Agent-style side panel for guided creation

### 🧪 Generation Lab
- Multi-modal inputs (Character + Scene reference)
- Image-to-Video workflow with text prompt control
- Designed for future diffusion / video model integration

### 🎞️ Professional Timeline
- Multi-track video (V1) and audio (A1)
- Scrubbing, zooming, cutting, linking
- Embedded real-time preview window

### 🎛️ Advanced Control (Comfy-style Canvas)
- Dual-mode canvas: Orchestrator View / Node Canvas View
- Custom workflow nodes inspired by ComfyUI

---

## 🛠 Tech Stack

- HTML5  
- Tailwind CSS (CDN)  
- Vanilla JavaScript (ES6+)  
- Font Awesome (CDN)

> Single-file architecture, no build step, no framework.

---

## 🚀 Quick Start

### Option 1: Open Directly
Open `index.html` in a browser.

### Option 2: Local Server (Recommended)

```bash
python3 -m http.server 8000
# or
npx serve .
