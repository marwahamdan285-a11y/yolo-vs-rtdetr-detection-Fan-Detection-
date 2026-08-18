# Real-Time Object Detection & Segmentation: YOLO vs RT-DETR

Supervised project comparing **YOLO** and **RT-DETR** for real-time fan detection, with added instance segmentation and a live-camera demo.

## Overview
This project implements, trains, and compares two state-of-the-art detection architectures on a custom dataset:
- **YOLO (yolo26n-seg)** — used for both detection and segmentation
- **RT-DETR (rtdetr-l)** — transformer-based real-time detector

Both models were trained on the same custom dataset and `data.yaml` using [Ultralytics](https://github.com/ultralytics/ultralytics).

## Dataset
- Custom fan-detection dataset recorded and labeled by the author, hosted on **Roboflow**, exported in YOLO format.
- 🔗 [Dataset on Roboflow Universe](https://universe.roboflow.com/marwas-workspace-ubcih/fan-j1u6p)

## Contents
| File | Description |
|---|---|
| `Fan_Detection.ipynb` | Main notebook: data prep, YOLO training, RT-DETR training, evaluation, visualizations, and live-camera detection (side-by-side YOLO vs RT-DETR) |

> **Note:** Trained model weights (`best.pt`) are not included in this repo due to size. Links can be added once hosted (e.g. Google Drive, Roboflow, Hugging Face).

## Features
- Side-by-side training/evaluation comparison between YOLO and RT-DETR
- Segmentation with YOLO
- Real-time live-camera detection running both models simultaneously (built for Google Colab)
- Visualizations for metrics, predictions, and confusion matrices

## How to Run
1. Open `Fan_Detection.ipynb` in Google Colab.
2. Run the cells in order (dataset download → training → evaluation → live demo).
3. For the live-camera section, allow browser camera access when prompted.

## Tech Stack
- Python, PyTorch, Ultralytics (YOLO & RT-DETR)
- OpenCV
- Google Colab

## Author
Marwa — Computer Science student, Data Analysis & Data Science track, Beni-Suef University
