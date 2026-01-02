Smart AI GIMP 
AI-GIMP Suite

A modular Python bridge bringing modern AI capabilities directly into GIMP 2.10+.Supercharge your image editing workflow with powerful, on-demand tools: background removal, super-resolution upscaling, object detection, and more all accessible from within GIMP. 

Why Smart AI GIMP?

GIMP is incredibly powerful and free, but lacks built-in modern AI features.
This suite adds seamless AI plugins without leaving your familiar workspace.
Everything runs via a lightweight Python FastAPI backend, easy to extend with new models.

FeaturesBackground Removal — One-click clean cutouts using U²-Net
Super-Resolution Upscaling — Sharpen and enlarge images with Real-ESRGAN
Object Detection — Highlight and select objects via YOLO
Modular design — Easy to add new AI tools (inpainting, style transfer, etc.)
FastAPI backend — Local server for model inference (GPU optional)
GIMP Python plugins — Native menu integration and batch processing support

Tech StackPython 3 + FastAPI — Backend server for AI inference
U²-Net, Real-ESRGAN, YOLOv8 — State-of-the-art open models
PyTorch — Model runtime (CPU/GPU)
GIMP Python-Fu — Frontend plugins that call the API
Requests — Simple communication between GIMP and backend

Quick Start

git clone https://github.com/redacted-actual/Smart-AI-GIMP.git
cd Smart-AI-GIMP

# Install backend dependencies
cd backend
pip install -r requirements.txt

# Start the FastAPI server
uvicorn main:app --reload

# Copy plugins to your GIMP plugins folder
# Linux: ~/.config/GIMP/2.10/plug-ins/
# Windows: %APPDATA%\GIMP\2.10\plug-ins\
# macOS: ~/Library/Application Support/GIMP/2.10/plug-ins/

# Restart GIMP → New AI tools appear in the menu!

- Redacted
