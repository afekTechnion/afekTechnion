# Hi, I'm Afek 👋

M.Sc. Data Science student at the **Technion – Israel Institute of Technology**, interested in computer vision, deep learning and signal processing.

## Research

### Shift equivariance of NMS-free real-time object detectors
**Question:** what does end-to-end (NMS-free) inference cost in stability when the input moves by a single pixel? A pre-registered, inference-only study on COCO that compares the one-to-one and one-to-many heads of one released YOLO26 checkpoint.
**Result:** the NMS-free head is less shift-equivariant, with a 15–27% larger shift-induced AP range on YOLO26-N and YOLOv10-N, and the instability is locked to the network's downsampling periods.
[Code, protocol and results](https://github.com/afekTechnion/Shift-Equivariance-of-NMS-Free-Real-Time-Detectors) · PyTorch, Ultralytics, COCO

### Fast solvers for diffusion-based speech restoration (in progress)
**Question:** a Technion Speech Processing course project that reproduces and analyses a fast solver for interpolating-SDE diffusion models (Interspeech 2026) on the public SGMSE+ model, and asks where the fast solver loses quality and whether that loss can be fixed without retraining.
**Result so far:** the quality collapse at high noise injection is caused by the amount of injected noise, and moving the sampling start point with a Tweedie estimate (2 extra network calls) improves SI-SDR by about 4 dB.
Code to be published · PyTorch, SGMSE+, VoiceBank-DEMAND

## Engineering projects

| Project | Description | Stack |
| --- | --- | --- |
| [Video-Retrieval-Augmented-Generation-System](https://github.com/afekTechnion/Video-Retrieval-Augmented-Generation-System) | PinPoint AI: semantic search, chat, summaries and quizzes over video lectures with timestamped sources | Whisper, ChromaDB, Gemini, Streamlit |
| [Connect-Four](https://github.com/afekTechnion/Connect-Four) | Dockerized multiplayer Connect Four with an AI engine service, PostgreSQL and unit, integration, security and end-to-end tests | Python, Docker, PostgreSQL |

## Earlier projects (high school)

Built on my own during high school.

- [Stock-Price-Forecast](https://github.com/afekTechnion/Stock-Price-Forecast) – client-server app that forecasts stock price trends with RNN and LSTM models (TensorFlow/Keras, Tkinter)
- [Tic-tac-toe](https://github.com/afekTechnion/Tic-tac-toe) – two-player MS-DOS game with VGA graphics and mouse input (x86 Assembly)

## Tech

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
