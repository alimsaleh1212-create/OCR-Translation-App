1. Overview

A specialized full-stack application for English/Arabic OCR and Translation, optimized for 2026 hardware constraints.

    Core Value: High-accuracy handwriting recognition with a "Never-Fail" execution path.

    Hardware Philosophy: Deploy separate inference engines (GPU/CPU) but share a single set of model weights.

2. Tech Stack (2026 Standards)

    Frontend: Angular 19+ (Tailwind CSS v4, Signals-based state management).

    Backend: FastAPI (Python 3.12+).

    Inference Orchestrator: vLLM v1.x (Separate CUDA and CPU-env containers).

    OCR Model: deepseek-ai/DeepSeek-OCR-2 (3B parameters).

    Translation Model: Qwen/Qwen2.5-7B-Instruct.

3. Core Features & Logic
Feature 1: GUI Hardware Mode Toggle

The Angular UI must feature a "Hardware Preference" toggle with two states:

    GPU First (Default): The backend attempts to use the vllm-gpu engine. If unreachable/unhealthy, it transparently falls back to vllm-cpu.

    CPU Only: The backend skips the GPU check and routes all requests directly to vllm-cpu.

    UI Requirement: Display a "Current Engine" badge (e.g., ⚡ GPU / 🐌 CPU) to keep the user informed.

Feature 2: High-Resolution OCR Workflow

    Pre-processing: Backend converts PDF pages to 300 DPI images (using pdf2image).

    Prompting: Uses the 2026 DeepSeek layout prompt: <image>\n<|grounding|>Convert the document to markdown.

    Output Naming: Files strictly follow: output/{pdffilename}_ocr_{yyyymmddhhmm}.txt.

Feature 3: Standalone Translation

    Support for .txt file uploads.

    User-defined source_lang and target_lang dropdowns.

    Uses a smaller 1.5B or 7B Qwen model to ensure CPU translations finish in <10 seconds.

4. Hardware Architecture (No-Crash Strategy)
The "Shared Volume" Pattern

To avoid duplicating the 3B/7B models, we use a shared Docker Volume:

    Host Path: ./hub

    Container Path: /root/.cache/huggingface

    Both vllm-gpu and vllm-cpu containers mount this same path.

Backend Routing Logic
5. Directory & Docker Structure
Plaintext

/
├── backend/
│   ├── app/
│   │   ├── services/
│   │   │   ├── engine_router.py   # Logic for Ping & Switch
│   │   │   └── ocr_engine.py      # vLLM OpenAI-Compatible Client
│   │   └── main.py
│   └── Dockerfile
├── frontend/
│   ├── src/app/components/hardware-toggle/ # New Toggle Component
│   └── tailwind.config.js (RTL enabled)
├── models/                         # Shared volume for weights
└── docker-compose.yml              # GPU/CPU/Backend/Frontend

6. Implementation Instructions (For Antigravity Agent)

    Step 1: Container Setup

        Create a docker-compose.yml with four services: frontend, backend, vllm-gpu (profile: gpu), and vllm-cpu (profile: cpu/default).

        Use vllm/vllm-openai:latest for GPU and vllm/vllm-cpu-env:latest for CPU.

    Step 2: Service Discovery

        Implement a get_active_endpoint() function in the FastAPI backend that respects the frontend toggle and verifies engine health via GET /v1/models.

    Step 3: Frontend Signals

        Use Angular Signals to track the hardwareMode state.

        Ensure all API calls include a header or query param: ?mode=gpu_first or ?mode=cpu_only.

    Step 4: PDF Handling

        Ensure poppler-utils is installed in the backend Dockerfile to allow pdf2image to function.
