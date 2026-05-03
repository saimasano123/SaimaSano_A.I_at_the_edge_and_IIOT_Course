# Lab 03 – Edge Computing Video Analytics for Real-Time Traffic Monitoring

**Course:** ITAI 3377 – AI at the Edge & IIoT Environments  
**Instructor:** Professor Sitaram Ayyagari  
**Semester:** Spring 2026

---

## Assignment Overview

This was a case study analysis of the **Liverpool Smart Pedestrians Project**, a real-world edge computing deployment that used existing CCTV infrastructure to monitor pedestrian, vehicle, and cyclist movement in real time — without storing or transmitting any personal data.

## What Was Required

- Read and analyze the Liverpool Smart Pedestrians Project case study
- Write a structured report covering:
  - **Introduction & Objectives** – what problem the project solved and why
  - **Methodology** – how the system was designed and tested
  - **Technology & Implementation** – hardware (NVIDIA Jetson TX2), object detection (YOLO V3), and tracking (SORT algorithm)
  - **Validation & Performance** – accuracy results (~69%) and real-world testing
  - **Lessons Learned & Reflection** – insights on privacy-preserving edge AI

## Files Included

| File | Description |
|------|-------------|
| `A03_SaimaSano_ITAI_3377.docx` | Full case study analysis report |

## Key Concepts Covered

- Edge computing architecture and on-device processing
- Object detection using YOLO V3 in PyTorch
- Multi-object tracking with Kalman filters (SORT algorithm)
- Privacy-preserving AI — processing video without storing images
- IoT data integration using MQTT, LoRaWAN, and HTTP protocols
