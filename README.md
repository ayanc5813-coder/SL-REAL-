# SR-REAL++: Spatial Reasoning with Visual Scene Graphs, Geometric Solvers, Episodic Memory, and Agentic Verification

<p align="center">
  <img src="assets/demo_banner.png" width="900">
</p>

<p align="center">
  <b>Research-grade Spatial Reasoning Framework for Visual Question Answering</b>
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Detection-green)
![GroundingDINO](https://img.shields.io/badge/GroundingDINO-OpenVocabulary-orange)
![Gradio](https://img.shields.io/badge/Gradio-LiveDemo-purple)
![License](https://img.shields.io/badge/License-MIT-brightgreen)

</p>

---

## Overview

SR-REAL++ is an advanced visual reasoning framework inspired by recent Spatial Reasoning research and extended with:

* Multi-model visual perception
* Scene graph generation
* Dual-path reasoning
* Geometric spatial reasoning
* Confidence-weighted consensus
* Agentic verification
* Episodic visual memory
* Multi-image reasoning
* Interactive Gradio dashboard

The system combines symbolic scene understanding with LLM reasoning to answer complex spatial and relational questions about images.

---

## Key Features

### Visual Perception

* YOLOv8 object detection
* GroundingDINO open-vocabulary detection
* Detection fusion
* SAM2 segmentation integration
* Object normalization pipeline

### Scene Understanding

* Geometric feature extraction
* Object centers
* Object areas
* Distance computation
* Relative positioning
* Scene graph construction

### Reasoning Engine

#### LOR (Logical Object Reasoning)

Handles:

* left/right
* above/below
* in front of
* relational reasoning
* graph traversal

#### DTR (Deterministic Spatial Reasoning)

Handles:

* closest object
* farthest object
* largest object
* smallest object
* geometric calculations
* distance-based reasoning

### Consensus Layer

Combines:

* LOR outputs
* DTR outputs

Produces:

* confidence-weighted answer selection

### Judge Model

Performs:

* answer verification
* consistency checks
* reasoning evaluation
* structured scoring

### Episodic Memory

Supports:

* scene storage
* scene retrieval
* temporal memory
* visual history lookup
* memory-based reasoning

### Multi-Image Reasoning

Supports:

* image comparison
* change detection
* object movement analysis
* scene evolution tracking

### Interactive Dashboard

Built using Gradio.

Includes:

* Scene QA
* Scene Graph Viewer
* Geometry Inspector
* Memory Explorer
* Multi-Image Comparison
* Benchmark Dashboard

---

## System Architecture

```text
                     Image
                       │
                       ▼
        ┌─────────────────────────┐
        │   YOLOv8 Detection      │
        └─────────────────────────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │ GroundingDINO Detection │
        └─────────────────────────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │     Detection Fusion    │
        └─────────────────────────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │      SAM2 Masks         │
        └─────────────────────────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │ Geometry Extraction     │
        └─────────────────────────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │  Scene Graph Builder    │
        └─────────────────────────┘
                       │
            ┌──────────┴──────────┐
            ▼                     ▼

      LOR Reasoner         DTR Solver

            └──────────┬──────────┘
                       ▼

                Consensus Layer

                       ▼

                 Judge Model

                       ▼

              Agentic Verifier

                       ▼

                 Final Answer
```

---

## Repository Structure

```text
sr_real_plus/

├── app.py
├── config.py

├── vision/
│   ├── yolo_detector.py
│   ├── grounding_detector.py
│   ├── fusion.py
│   ├── geometry.py
│   ├── relations.py
│   ├── scene_graph.py
│   ├── sam2_segmenter.py
│   └── mask_geometry.py

├── reasoning/
│   ├── router.py
│   ├── lor.py
│   ├── dtr.py
│   ├── dtr_solver.py
│   ├── multi_hop.py
│   ├── graph_query.py
│   ├── confidence_consensus.py
│   ├── judge.py
│   ├── judge_parser.py
│   └── judge_v2.py

├── memory/
│   ├── scene_memory.py
│   ├── retrieval.py
│   ├── temporal_graph.py
│   └── memory_manager.py

├── evaluation/
│   ├── benchmark.py
│   ├── benchmark_v2.py
│   └── metrics.py

├── ui/
│   └── gradio_app.py

└── assets/
```

---

## Installation

```bash
git clone https://github.com/yourusername/SR-REAL-PLUS.git

cd SR-REAL-PLUS

pip install -r requirements.txt
```

---

## Running the Gradio Dashboard

```bash
python ui/gradio_app.py
```

Open:

```text
http://localhost:7860
```

---

## Example Usage

```python
from sr_real_plus.app import SRREALPlus

system = SRREALPlus()

answer = system.answer(
    "sample.jpg",
    "Which object is closest to the table?"
)

print(answer)
```

---

## Example Questions

### DTR Questions

* Which object is closest to the table?
* Which object is farthest from the chair?
* What is the largest object?
* Which person occupies the most area?

### LOR Questions

* Who is sitting left of the table?
* Which object is above the pizza?
* What is next to the cup?
* Which person is between two chairs?

### Multi-Hop Questions

* Which object is left of the person who is closest to the table?
* What is above the object that is next to the cup?

---

## Evaluation Metrics

Implemented metrics:

* Accuracy
* Precision
* Recall
* F1 Score

Benchmark support:

* Spatial reasoning evaluation
* Scene graph evaluation
* Multi-hop reasoning evaluation
* Comparative reasoning evaluation

---

## Future Work

* Full SAM2 segmentation reasoning
* Temporal video reasoning
* Long-term episodic memory
* Visual RAG integration
* Autonomous planning agents
* Reinforcement learning for routing
* Graph Neural Network scene reasoning

---

## Acknowledgements

This project builds upon ideas from:

* SR-REAL
* YOLOv8
* GroundingDINO
* SAM2
* Gradio
* NetworkX
* OpenRouter LLMs

---

## License

MIT License

---

## Star the Repository

If you find this project useful, consider giving it a ⭐ on GitHub.
